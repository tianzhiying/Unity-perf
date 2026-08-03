# 内存层极致优化:GC 内部机制、结构布局、缓存友好

现代 CPU 上,**等内存的时间远大于算术时间**:L1 命中 ~4 周期,主存未命中 ~200+ 周期。内存密集型代码的极致优化本质上是"让数据按 CPU 喜欢的方式躺好"。

## 一、成本模型(先建立正确直觉)

| 操作 | 量级 | 推论 |
|------|------|------|
| 分配一个小对象(GC 快路径) | ~10ns,指针碰撞 | 分配本身不贵,**贵在事后回收与堆碎片** |
| Gen0 回收 | 与**存活对象数**成正比 | 大量分配但立即死亡的对象相对便宜;活过一轮被提升的对象才是毒药 |
| Gen2 / Full GC | 毫秒级停顿 | 中年对象(活几秒的缓存/事件闭包)最伤:反复被提升又死亡 |
| 引用类型对象头 | 64 位下 16B 起(header+方法表指针) | `class Point{float x,y;}` 实际 24B+,数组还要逐个解引用 |
| L1/L2/主存访问 | 4 / 12 / 200+ 周期 | 顺序访问(预取器友好)比随机跳转快一个量级 |

.NET 特有堆区(服务端/工具链适用):
- **LOH(大对象堆)**:≥85KB 的数组直接进 LOH,不压缩、Gen2 才回收 → 反复 new 大数组必然碎片化。修法:ArrayPool 租借,或一次分配复用。
- **POH(Pinned Object Heap,.NET 5+)**:需要长期 pin 的 buffer 用 `GC.AllocateArray<T>(pinned: true)`,避免 pin 普通堆对象阻碍压缩。
- Unity(Boehm GC):无分代、不压缩,堆扩容后几乎不归还 OS → 更要控制**峰值**分配;分代直觉("短命对象便宜")在 Unity 不适用,但"零分配"纪律通杀两边。增量 GC(2019.1 起默认开)只摊薄停顿、不减总量。

## 二、struct 布局控制

```csharp
// ✗ 自动布局 + 乱序字段:padding 浪费
struct Bad  { byte a; double b; byte c; int d; }   // 24B(a 后补 7B,c 后补 3B)
// ✓ 按大小降序排列
struct Good { double b; int d; byte a; byte c; }   // 16B —— 数组场景省 33% 内存带宽

[StructLayout(LayoutKind.Sequential, Pack = 4)]     // 显式控制;网络/文件二进制布局必须显式
struct Packet { /* ... */ }

// 验证工具:Unsafe.SizeOf<T>()(托管真实大小)/ sizeof(T)(unsafe 上下文)
```

要点:
- 数组化的 struct(百万级)每省 1 字节 = 省 1MB 带宽,布局优化在这里收益最大。
- `bool` 占 1B 但常引发 padding,大规模数据可合并为位标志(`byte flags`)。
- **auto layout(class 与默认 struct)运行时可能重排**——依赖内存布局(互操作/序列化/overlap)必须 `LayoutKind.Sequential/Explicit`。
- `LayoutKind.Explicit` + `FieldOffset` 可做 union(如 float/int 位重解释;更现代:`BitConverter.SingleToInt32Bits`/`Unsafe.As`)。

## 三、AoS → SoA(数据导向设计的核心一招)

```csharp
// ✗ AoS(结构数组):按属性批处理时,每个元素把不相关字段也拖进缓存
class Unit { public Vector3 pos; public float hp; public int state; public string name; }
List<Unit> units;                       // 还叠加对象头 + 指针跳转

// ✓ SoA(数组结构):只扫用到的列,顺序访问,预取器全速
struct Units {
    public Vector3[] pos;               // 位置系统只碰这两列
    public float[]   hp;
    public int[]     state;
    public string[]  name;              // 冷数据隔离,不污染缓存
}
// 收益来源:缓存行利用率 100% + 消灭指针跳转;也是 SIMD 化(L4)的前置条件
// Unity 对应物:ECS 的 Archetype chunk / NativeArray —— 同一思想的工程化
```

适用判断:**批量、同质、按列处理**的数据(单位/粒子/订单/行情)。零散业务对象不要 SoA 化(可读性代价不值)。

冷热分离的一般化:热字段(每帧碰)与冷字段(偶尔碰)拆开存,热结构越小,单缓存行装的元素越多。

## 四、假共享(false sharing)——多线程性能的隐形杀手

多个线程写**同一 64B 缓存行内的不同变量**,缓存一致性协议导致该行在核间反复失效,并行反而比串行慢:

```csharp
// ✗ 并行计数:counts 相邻元素挤在同一缓存行,8 线程互相踩
long[] counts = new long[8];
Parallel.For(0, 8, i => { for (…) counts[i]++; });

// ✓ 每线程隔离到独立缓存行
[StructLayout(LayoutKind.Explicit, Size = 64)]
struct PaddedLong { [FieldOffset(0)] public long Value; }
PaddedLong[] counts = new PaddedLong[8];
// 或:线程内局部变量累加,结束时一次性写回(最优,顺便消掉一致性流量)
```

识别信号:并行加速比远低于核数、甚至负加速,且无锁竞争 → 查共享写入的内存布局。

## 五、分配策略进阶(在 unity-performance 的池化之上)

- **分级 buffer 策略**:≤512B 用 `stackalloc`;中等用 `ArrayPool<T>.Shared` 租还;超大长命用一次性预分配 + 复用。写成统一工具方法,团队不用每次决策。
- **struct 集合直接持有**:`List<StructItem>` 优于 `List<ClassItem>`(连续内存、无对象头);注意 `list[i].Field = x` 编译不过(返回副本),用 `CollectionsMarshal.AsSpan(list)[i].Field = x`(.NET 5+)或数组。
- **对象复用的"重置"陷阱**:池化对象忘清引用字段 → 旧引用被池扣住不放 = 托管泄漏。池的 Release 路径必须显式清引用字段。
- **string 去重**:配置/协议里海量重复字符串,加载期做手动去重表(Dictionary<string,string> 归一),常能省几十 MB;`string.Intern` 慎用(进程级不回收)。

## 六、验证手段

- 布局:`Unsafe.SizeOf<T>()` 断言写进单测,防后人加字段破坏布局。
- 缓存行为:BenchmarkDotNet `[HardwareCounters(CacheMisses)]`(Windows,需管理员);Unity 侧用规模缩放法旁证(数据量×4 耗时>×4 → 缓存出界)。
- GC 行为:`dotnet-counters` / `GC.GetAllocatedBytesForCurrentThread()` 前后差值断言零分配(可写进单测:执行热函数,断言分配增量 == 0)。
