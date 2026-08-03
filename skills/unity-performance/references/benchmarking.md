# 基准测量方法论:没有数字就没有优化

微优化的直觉错误率极高:JIT 分层编译、死代码消除、CPU 乱序执行、缓存预热都会让"手写秒表"得出完全错误的结论。本文规定唯一可信的测量方式。

## 一、.NET 侧:BenchmarkDotNet(唯一标准)

```csharp
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

[MemoryDiagnoser]                 // 必开:输出 Allocated 列(每次调用分配字节)
[DisassemblyDiagnoser]            // 可选:输出 JIT 生成的汇编,验证内联/向量化是否真发生
public class ParseBench
{
    private string _input = "12345,67890,11111";

    [Benchmark(Baseline = true)]  // 基线:被替换的旧实现
    public int Split() { var parts = _input.Split(','); int s = 0; foreach (var p in parts) s += int.Parse(p); return s; }

    [Benchmark]                   // 候选:新实现
    public int SpanParse()
    {
        int s = 0; ReadOnlySpan<char> rest = _input;
        while (true) {
            int c = rest.IndexOf(',');
            s += int.Parse(c < 0 ? rest : rest[..c]);
            if (c < 0) return s;
            rest = rest[(c + 1)..];
        }
    }
}
// Release 配置运行:BenchmarkRunner.Run<ParseBench>();
```

读结果的纪律:
- 看 **Mean + Ratio(相对基线)+ Allocated**,忽略单次绝对值;误差列(StdDev)大于差异本身 → 结论无效。
- **返回值必须被使用**(return 或 `Consume`),否则死代码消除会把被测代码整个删掉,测出"0.0001ns"的假神话。
- 参数化用 `[Params(10, 1000, 100000)]`:很多优化只在某个规模区间成立(如 stackalloc 小 buffer 赢、大 buffer 反输)。
- 装了 DisassemblyDiagnoser 后,验证关键假设:是否内联(callq 消失)、是否向量化(出现 vmovups/vpaddd 等)、边界检查是否消除(无 cmp+jae 对)。

## 二、Unity 侧:Performance Testing 包 + ProfilerMarker

Unity 里跑不了 BenchmarkDotNet,标准替代:

```csharp
// com.unity.test-framework.performance 包
[Test, Performance]
public void PathfindBench()
{
    Measure.Method(() => Pathfinder.Find(map, a, b))
        .WarmupCount(10)          // 预热:跳过 JIT/首次缓存未命中
        .MeasurementCount(50)
        .IterationsPerMeasurement(100)
        .GC()                     // 记录每次 GC 分配
        .Run();
}
```

- 结论必须来自 **IL2CPP 真机 Player**(编辑器是 Mono + 编辑器开销,数据只能当方向参考);CI 里可作为性能回归门禁(阈值断言)。
- 快速手测(无包依赖)用 `ProfilerMarker` 包住新旧实现各跑 N 万次,在 Profiler 里对比——精度低于上面,只用于粗筛。
- Burst 代码基准注意 `CompileSynchronously = true`,否则首轮测的是未优化版本。

## 三、常见测量陷阱清单

| 陷阱 | 表现 | 规避 |
|------|------|------|
| Debug 配置测性能 | 一切结论作废(无优化+边界检查全开) | Release / IL2CPP Master |
| 没预热 | 首次含 JIT/缓存冷,新实现被冤枉 | 框架自带 warmup;手测先空跑 |
| 死代码消除 | 快得离谱(ns 级) | 消费返回值 |
| 常量折叠 | 输入是编译期常量,被整段预计算 | 输入来自字段/参数,不是字面量 |
| 测的规模和生产不符 | 小数据赢大数据输(或反之) | [Params] 覆盖真实规模 |
| 单次运行下结论 | 受调度/降频噪声支配 | 多次取统计量;笔记本插电+高性能电源计划 |
| 微基准赢、真实场景无感 | 该函数根本不在热点上 | 回到 profiler:先确认占比,再优化 |

## 四、性能回归防线(把"极致"守住)

优化完成不是结束——没有防线,三个月后一次顺手重构就还回去了:

1. 关键热点函数的基准写成**可重复执行的测试**(BenchmarkDotNet 项目 / Unity Performance Test),入库。
2. CI 定期跑,与基线比较,劣化超阈值(如 15%)报警。
3. 热点函数头注释标明:「此函数为性能热点,修改需重跑 XxxBench,基线:均值 X ns / 0 B」——给未来的维护者(包括 AI)立警示牌。
