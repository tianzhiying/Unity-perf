# Job System / Burst / ECS:把重计算搬离主线程并 SIMD 化

适用场景:大量**同质**计算——批量射线/寻路、程序化网格生成、大规模单位模拟、粒子/布料自定义模拟、图像/数据处理。单次小计算不值得 Job 化(调度本身有开销,阈值经验值:主线程耗时 > 0.5ms 且可并行才考虑)。

## 一、C# Job System(多线程,不碰线程原语)

```csharp
using Unity.Jobs;
using Unity.Collections;
using Unity.Burst;
using Unity.Mathematics;

[BurstCompile]
struct DistanceJob : IJobParallelFor
{
    [ReadOnly] public NativeArray<float3> positions;
    public float3 origin;
    public NativeArray<float> distances;   // 每个 index 只写自己的槽位 → 天然无竞争

    public void Execute(int i) => distances[i] = math.distance(positions[i], origin);
}

// 调度(主线程):
var job = new DistanceJob { positions = pos, origin = o, distances = dist };
JobHandle h = job.Schedule(pos.Length, 64);   // 64 = 每批 item 数
// …主线程可以先干别的…
h.Complete();                                  // 需要结果处再等待
```

要点:
- 数据只进 **NativeArray/NativeList 等 Unity.Collections 容器**(非托管内存,可安全跨线程),`Allocator.TempJob`(≤4帧)/`Persistent` 按生命周期选,**用完必须 Dispose**(泄漏会被 Safety 检查报)。
- `[ReadOnly]` 标注只读数据可让多 Job 并行读;依赖链用 `JobHandle` 串(`job2.Schedule(dep: h1)`),不要 Complete 了再排下一个。
- **不要当帧立即 Complete**:Schedule 后让它和渲染并行跑,LateUpdate 或下一帧再取结果,才吃到并行收益。
- Transform 批量操作用 `IJobParallelForTransform` + `TransformAccessArray`。

### 引擎自带的批量 Job API(不用自己写 Job 也能吃并行)

| API | 替代 | 场景 |
|-----|------|------|
| `RaycastCommand.ScheduleBatch` | 循环 Physics.Raycast | 每帧几十上百条射线(视野/子弹/落点) |
| `OverlapSphereCommand` 等(2022.2+) | 循环 Overlap | 批量范围查询 |
| `NavMeshQuery`(实验) | 同步寻路 | 批量寻路 |
| Physics 的 Multithreaded solver | — | Project Settings 里直接开 |

## 二、Burst 编译器(SIMD + 无 GC 的原生代码)

给 Job(或 `[BurstCompile]` 静态方法)启用 Burst:LLVM 把 IL 编成针对目标 CPU 的向量化原生码,数学密集代码常见 **10-100×** 提速,移动端同样生效(ARM NEON)。

约束(HPC# 子集):
- 只能用**非托管类型**:struct、基元、NativeContainer、`Unity.Mathematics` 的 float3/float4x4 等——**不能用**托管对象、class、string、常规数组、装箱、异常 throw(受限)。
- 数学统一用 `Unity.Mathematics`(`math.xxx`),它按 SIMD 设计,别在 Burst 代码里用 `Mathf`/`Vector3`(能编译但吃不满向量化)。
- 随机数用 `Unity.Mathematics.Random`(值类型,可复现,每线程一个实例)。
- 调试:Jobs > Burst > Inspector 看生成汇编;`[BurstCompile(CompileSynchronously = true)]` 保证首次调用就是优化版。
- 非 Job 也能用:`[BurstCompile]` 静态方法 + 函数指针(`BurstCompiler.CompileFunctionPointer`),适合把单个数学重函数原地提速。

## 三、ECS / DOTS(Entities 1.x)——最大规模时的终极手段

面向数据布局(SoA + Archetype chunk 连续内存)+ 全 Job 化 + Burst,支撑万级以上活动实体(弹幕、RTS 大军、群落模拟)。

采用判断(诚实评估,别为用而用):
- ✅ 上万同质实体、逻辑规整、团队能接受全新编程模型 → 值得
- ⚠️ 几百上千实体 → 用上面 Manager + Job + Burst 的"混合模式"通常就够,改造成本低得多
- ❌ 常规玩法/UI/流程逻辑 → 不要 ECS 化

混合模式(最常用的前沿实践):**GameObject 表现层 + ECS/Job 计算层**——逻辑数据放 NativeArray 跑 Burst Job,结果每帧回写少量 Transform/动画参数。配套渲染走 Entities Graphics 或 BatchRendererGroup(见 engine-rendering.md 的 GPU Resident Drawer,同一套底层)。

## 四、主线程调度技巧(不 Job 化时的兜底)

- **分帧(time-slicing)**:大任务切片,每帧只跑固定预算:
```csharp
IEnumerator BuildLevel() {
    var t = Time.realtimeSinceStartupAsDouble;
    foreach (var cell in cells) {
        Place(cell);
        if (Time.realtimeSinceStartupAsDouble - t > 0.004) {  // 每帧最多 4ms
            yield return null;
            t = Time.realtimeSinceStartupAsDouble;
        }
    }
}
```
- **后台线程**:纯计算(不碰 UnityEngine API)可 `Task.Run` / Unity 6 `Awaitable.BackgroundThreadAsync()` 甩到线程池,算完 `Awaitable.MainThreadAsync()` 切回主线程应用结果。
- **降频**:非关键系统按 0.1-0.5s 间隔 tick(AI 决策、寻路重算),配合插值表现。
