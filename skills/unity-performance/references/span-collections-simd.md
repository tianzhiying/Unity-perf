# Span 体系、集合内部机制、SIMD 与并发

## 一、Span 体系:零拷贝的统一语言

```csharp
// 核心心法:所有"一段连续内存"的 API 都收 ReadOnlySpan<T>/写 Span<T>,
// 调用方爱传数组/切片/栈内存/池内存都行,全程零拷贝零分配。

// 解析(替代 Substring/Split 全家):
ReadOnlySpan<char> line = raw;
int comma = line.IndexOf(',');
int id = int.Parse(line[..comma]);                    // 直接在切片上 Parse,无子串分配

// 格式化(替代 ToString+拼接):
Span<char> buf = stackalloc char[32];
value.TryFormat(buf, out int written);                 // 数字→字符零分配

// string.Create:一次分配、原地写入的字符串构造
string s = string.Create(len, state, (span, st) => { /* 直接填 span */ });

// 集合互通:
Span<int> sl = CollectionsMarshal.AsSpan(list);        // List<T> 的底层数组(.NET 5+;期间不得增删)
ref var v = ref CollectionsMarshal.GetValueRefOrNullRef(dict, key);   // 字典免二次查找改值(.NET 6+)
```

限制与规避:`Span<T>` 是 ref struct——不能进字段/async/lambda 捕获;需要"存起来"的场景用 `Memory<T>`(可存字段,用时 `.Span` 取)。Unity:Span 全可用(2021.2+),CollectionsMarshal 需 .NET 版本对齐,不可用时退 List→数组。

## 二、集合内部机制与选型

| 事实 | 优化动作 |
|------|---------|
| List/Dictionary/StringBuilder 扩容 = 新数组 + 全量拷贝(翻倍) | **凡是能预估容量的,构造时给 capacity**——最便宜的优化,一行改动 |
| Dictionary 查找 = 哈希 + 桶链扫描;字符串键每次算哈希 | 热路径字典键优先 int/enum;字符串键考虑预哈希或换 ID |
| `dict[key]` 不存在抛异常 | `TryGetValue` 一次查找;"查-改"用 GetValueRefOrNullRef 免两次 |
| HashSet.Contains O(1) vs List.Contains O(n) | n>~16 的成员测试换 HashSet;但 n 很小(≤8)时 List 线性扫更快(缓存友好+无哈希) |
| struct 枚举器:List/Dictionary/HashSet 的 foreach 无分配;**接口引用后装箱** | 热路径不要把集合升型成 IEnumerable<T> 再遍历 |
| 只读热查找表(.NET 8+) | `FrozenDictionary/FrozenSet`:构建慢、查找比 Dictionary 快(专为读优化);启动构建一次 |
| 队列高吞吐场景 | 环形缓冲(数组+头尾指针)替代 Queue<T>;多生产者用 Channel<T> |
| 排序 | `Span.Sort`/Array.Sort 原地排;避免 OrderBy(分配整套 LINQ 管道);Top-K 用堆而不是全排 |

## 三、SIMD 向量化(L4)

一条指令算 4/8/16 个数。**前置条件:数据已 SoA 连续排列**(见 memory-gc-internals.md),否则 gather 开销吃掉全部收益。

### 路线 A:可移植 SIMD(.NET 服务端/工具首选)

```csharp
using System.Numerics;

// Vector<T>:宽度随硬件(AVX2=8×float,NEON=4×float),一套代码全平台
public static float SumSimd(ReadOnlySpan<float> data)
{
    var acc = Vector<float>.Zero;
    int i = 0, w = Vector<float>.Count;
    for (; i <= data.Length - w; i += w)
        acc += new Vector<float>(data.Slice(i, w));
    float sum = Vector.Dot(acc, Vector<float>.One);    // 水平求和
    for (; i < data.Length; i++) sum += data[i];        // 标量尾巴
    return sum;
}
// .NET 7+ 更细控制:Vector128/256/512<T> 跨平台 API(Shuffle/Blend 等都有可移植版)
```

先查 BCL:`Span.IndexOf/SequenceEqual/Fill`、`TensorPrimitives`(.NET 8+,点积/距离/激活函数全向量化)——BCL 已向量化的别手写。

### 路线 B:硬件 intrinsics(x86 Sse/Avx、Arm AdvSimd)

极限场景(特定 shuffle/饱和运算)才用;每架构写一份 + 标量兜底,维护成本高。`Vector128.IsHardwareAccelerated` 分发。**IL2CPP/Mono 不可用。**

### 路线 C:Unity → Burst(唯一正解)

Unity 托管代码里手写 Vector<T> 基本不会向量化。数值重活进 `[BurstCompile]` Job + `Unity.Mathematics`(float4/math.xxx),Burst 自动向量化 + 各平台 SIMD(含 NEON)。写法要点:内层循环无分支或用 `math.select`、数据 NativeArray 连续、循环次数独立可并行 → 看 Burst Inspector 确认出了向量指令。

## 四、并发与异步的性能面

```csharp
// 无锁计数/累加:
Interlocked.Increment(ref count);                      // 比 lock 快,但高竞争下缓存行乒乓仍贵
// → 更优:每线程本地累加,最后合并(彻底消除共享写;假共享见 memory-gc-internals.md)

// 细粒度自旋场景:lock(Monitor) 已很优(自旋+升级);SpinLock 仅限极短临界区且测过确实赢
// 读多写少:ReaderWriterLockSlim 常输给 lock —— 先测;不可变快照(volatile 引用整体替换)常是更快解

// 并行循环的正确姿势:
Parallel.For(0, n, () => 0L,                            // 线程本地状态
    (i, _, local) => local + Work(i),
    local => Interlocked.Add(ref total, local));        // 只在收尾同步一次
// 任务粒度:单元 <1μs 就要手动分块(Partitioner.Create),否则调度开销占主导

// 异步热路径:
// ValueTask:高频且大概率同步完成的接口用 ValueTask<T> 免 Task 分配(只许 await 一次)
// 极限:IValueTaskSource 池化(参考 Kestrel);Unity 场景直接用 UniTask/Awaitable(已做完这层)
// async 方法里的 Span → 编译不过:同步核心提成非 async 方法收 Span,async 壳只做 IO
```

线程数纪律:CPU 密集并行度 = 物理核数(超了纯换上下文);Unity 主循环外的并行用 Job System 而不是自开线程(与引擎工作线程打架)。

## 五、字符串与解析极致(高频 IO/协议场景)

- 全链路 `ReadOnlySpan<char>`/`Utf8Parser`(字节直解,免 Encoding 往返);.NET 8+ 可用 `ISpanParsable<T>`。
- 输出侧:`IBufferWriter<byte>` + `Utf8Formatter` 直写缓冲;插值字符串在 .NET 6+ 有 handler 优化,但热路径仍首选 TryFormat 进池化 buffer。
- 比较一律 `StringComparison.Ordinal`(默认文化敏感比较慢一个量级);`OrdinalIgnoreCase` 优于 ToLower 后比较(后者分配)。
- 海量小字符串场景考虑驻留表/`string` 换 `int` ID 化(哈希一次,处处比 int)。
