# 编译器层技巧:JIT / IL2CPP 的行为与操纵(含 unsafe 最后手段)

目标:让编译器为热点生成最优机器码。每条技巧都注明适用运行时(.NET JIT / Unity IL2CPP / Unity Mono)。

## 一、内联(inlining)

小函数调用的开销不在 call 本身,而在**阻断了跨函数优化**(寄存器分配/边界检查消除/常量传播都止步于函数边界)。

```csharp
using System.Runtime.CompilerServices;

[MethodImpl(MethodImplOptions.AggressiveInlining)]   // 提示而非命令;方法体过大/分支过多时 JIT 仍会拒绝(dotnet/runtime#41692)
public static float Sq(float x) => x * x;

[MethodImpl(MethodImplOptions.NoInlining)]           // 反向:冷的大函数禁止内联,防止撑爆热函数代码体积
static void ThrowHelper() => throw new InvalidOperationException();
```

- 适用:.NET ✅ / IL2CPP ✅(转成 C++ 内联提示,通常更激进)/ Mono ⚠️ 弱。
- **抛异常路径外提**是标准姿势:热函数里 `if (bad) ThrowHelper();`——含 throw 的方法 JIT 几乎不内联(throw 展开的代码量大,拉高调用方体积),把它挪进独立冷函数,热函数就能内联了(BCL 全库的 ThrowHelper 模式)。
- 验证:BenchmarkDotNet 的 DisassemblyDiagnoser 看 call 是否消失。

## 二、去虚拟化(devirtualization)

虚调用/接口调用无法内联且多一次间接跳转:

```csharp
// 手段按强度排序:
// 1. sealed:类默认写 sealed(JIT/IL2CPP 都能借此把虚调用变直接调用)
public sealed class FastPath : IHandler { … }

// 2. 泛型 + 约束替代接口参数 —— 值类型实参会生成专用代码,接口调用完全消失:
static int Sum<T>(ReadOnlySpan<int> data, T op) where T : struct, IOp
    => … op.Apply(…) …;   // T 是 struct 时:零虚调用、可内联、无装箱
// 这是 BCL/高性能库的核心模式("策略 struct");.NET ✅ / IL2CPP ✅(AOT 特化)

// 3. 热循环外做一次类型判定,循环内走具体类型分支(手动去虚):
if (handler is FastPath fp) { for (…) fp.Handle(x); }
else                        { for (…) handler.Handle(x); }
```

## 三、边界检查消除(bounds check elimination)

托管数组每次索引都隐含 `if (i >= arr.Length) throw`。JIT 能在**可证明安全**的形态下消除它:

```csharp
// ✓ 能消除:0..Length 的正向 for,循环内不改 arr 引用
for (int i = 0; i < arr.Length; i++) sum += arr[i];

// ✗ 不能消除(每次访问都检查):
for (int i = 0; i < count; i++) sum += arr[i];        // count 与 arr.Length 关系 JIT 不可证
for (int i = arr.Length - 1; i >= 0; i--) …           // 反向(新 JIT 部分可以,别赌)
sum += arr[i] + arr[i + 1];                            // 复合索引

// 修法:先切 Span 把范围固化,再按标准形态遍历
var s = arr.AsSpan(0, count);
for (int i = 0; i < s.Length; i++) sum += s[i];
```

- .NET JIT ✅ 识别这些模式;IL2CPP ⚠️ 有自己的检查生成,靠形态消除不可靠 → 用下面的显式裁剪。

### IL2CPP 专属:Il2CppSetOption 显式裁剪(Unity 极致杀招)

```csharp
using Unity.IL2CPP.CompilerServices;   // 需要把 Il2CppSetOptionAttribute.cs 从 IL2CPP 安装目录拷入工程(官方文档做法)

[Il2CppSetOption(Option.NullChecks, false)]          // 裁掉自动空检查
[Il2CppSetOption(Option.ArrayBoundsChecks, false)]   // 裁掉数组边界检查
[Il2CppSetOption(Option.DivideByZeroChecks, false)]
public static class HotMath
{
    // 只放"索引与空引用已在外部被证明安全"的热函数
}
```

**纪律**:只标注在窄范围热点(方法/类级,绝不全局);被裁剪的方法内所有索引/引用必须有外部保证,越界后果是内存踩踏而非异常。数值重活优先考虑 Burst(自带激进优化),Il2CppSetOption 用于 Burst 进不去的托管热路径。

## 四、分支优化

```csharp
// 1. 分支消除(branchless)——仅对"随机、不可预测"的热分支值得做:
int max = a > b ? a : b;                       // JIT 通常已生成 cmov,先看汇编再动手
uint mask = (uint)((x - threshold) >> 31);     // 手工位技巧:仅在证明 cmov 未生成时用
// Math.Min/Max/Clamp 用 BCL 版本(已是最优实现+可向量化)

// 2. 让分支可预测(比消除更常用):对数据预排序/分桶,同类元素连续处理,
//    分支预测器命中率→99%,常比 branchless 更快且可读。

// 3. 冷热分离:异常/日志/罕见分支的“重代码”提取到 NoInlining 冷函数,
//    热路径代码体积小 → icache 命中高 + 可内联。
```

## 五、函数指针与其他 C# 9+ 工具

```csharp
// delegate*:无对象头、无闭包、调用即 call —— 热回调表的终极形态
unsafe delegate*<int, int, int> op = &Add;      // static 方法才能取
int r = op(1, 2);                                // ≈直接调用;.NET ✅ / IL2CPP ✅(Unity 2021.2+,unmanaged 扩展调用约定支持有限)
static int Add(int a, int b) => a + b;

// [SkipLocalsInit]:跳过大 stackalloc 的清零(默认 initlocals 会 memset)
// 仅 .NET 5+ 可用(System.Runtime.CompilerServices);Unity 托管代码无此特性,
// Burst 代码里用等价的 Unity.Burst.CompilerServices.SkipLocalsInitAttribute
[SkipLocalsInit]
static void Parse() { Span<byte> buf = stackalloc byte[4096]; /* 全量覆写前不读 */ }

// ref 返回/ref 局部变量:大 struct 免拷贝穿透访问
ref var slot = ref grid[Index(x, y)];  slot.hp -= dmg;   // 无 24B+ 来回拷贝
// readonly struct + in 参数:消除防御性拷贝(非 readonly struct 的 in 反而更慢,注意)
```

## 六、unsafe:最后手段(L5)

进入条件:L2-L4 做完仍差最后一截,且该函数有完备测试覆盖。

```csharp
// 典型正当用途 1:重解释批量数据(网络包→struct 数组),零拷贝:
ReadOnlySpan<Quote> quotes = MemoryMarshal.Cast<byte, Quote>(packetBytes);

// 典型正当用途 2:绕过重复边界检查的指针扫描:
unsafe {
    fixed (float* p = data) {
        float* end = p + data.Length;
        for (float* cur = p; cur < end; cur++) sum += *cur;
    }
}

// 工具箱:Unsafe.As / Unsafe.Add / MemoryMarshal.GetReference / GetArrayDataReference
// fixed buffer(struct 内嵌定长数组):public unsafe fixed byte Name[32]; —— 互操作/网络包布局
```

**纪律**:unsafe 代码必须——① 封装在最小函数内,对外暴露安全签名(收 Span 而不是指针);② 注释写清安全前提;③ 保留安全实现对照(单测里互相验证结果一致);④ 先确认 Span/MemoryMarshal 的安全 API 做不到,再上指针(90% 的场景安全 API 已同速)。

## 七、AOT 环境禁忌(IL2CPP / NativeAOT)

- ❌ `Reflection.Emit`、表达式树 `.Compile()`、运行时泛型实例化新组合 → 直接崩或落回解释器。替代:**Source Generator**(编译期生成,序列化/映射器的现代标准解法)。
- 反射本身能用但慢且阻碍裁剪:热路径的反射访问改 Source Generator 或启动期缓存 `delegate*`/Delegate。
- 泛型 + 值类型在 AOT 下按组合膨胀代码体积:极热的用,普遍撒会拖慢编译与包体。
