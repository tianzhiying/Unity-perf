# 测量与定位工作流(一切优化的前置)

## 工具矩阵

| 工具 | 打开方式 | 用来回答什么问题 |
|------|---------|----------------|
| Unity Profiler | Window > Analysis > Profiler | 这一帧时间花在哪?谁在分配 GC? |
| Profile Analyzer(包) | Package Manager 安装 | 优化前后两份录制的统计对比(均值/中位数/离群帧) |
| Memory Profiler(包) | Package Manager 安装 | 内存被什么占着?两个时间点之间涨了什么?(泄漏定位) |
| Frame Debugger | Window > Analysis > Frame Debugger | 这一帧画了哪些 DrawCall?为什么没合批? |
| Physics Debugger | Window > Analysis > Physics Debugger | 碰撞体分布/哪些物体在参与物理 |
| RenderDoc / Xcode GPU / AGI | 外部工具 | GPU 内部真相(带宽/Overdraw/着色器耗时),Unity Profiler 的 GPU 模块不可靠时用 |

## 标准采数据流程

1. **真机 + Development Build + Autoconnect Profiler** 打包(编辑器数据只能用于粗定位,不作为结论)。
2. 复现问题场景,录制 ≥300 帧,保存 `.raw` 数据(优化前基线,复测要对比)。
3. CPU Usage 模块按 **Time ms 排序**找耗时,按 **GC Alloc 排序**找分配。切 **Timeline 视图**看主线程/渲染线程/Job 线程的等待关系。
4. 结论必须落到具体函数:`XxxSystem.Update() 4.2ms, 1.2KB/帧` 这样的形式,才算定位完成。

**WARNING**:Deep Profile 自身开销巨大(全函数插桩),只用于短时间定位小段代码,数据绝对值不可信,只看相对占比。

## CPU 瓶颈 vs GPU 瓶颈(最重要的一次分流)

看主线程 Timeline 末尾在等什么:

| 表现 | 判定 | 方向 |
|------|------|------|
| `Gfx.WaitForPresentOnGfxThread` 占比高 | GPU 干不完,CPU 在等 | GPU 瓶颈 → engine-rendering.md |
| `WaitForTargetFPS` 占比高 | 达到了目标帧率在等垂直同步 | 没有瓶颈(或预算还有富余) |
| 用户脚本/引擎模块把帧撑满 | CPU 瓶颈 | csharp-hotpath.md / 对应系统 |
| 渲染线程 `Gfx.*` 满载但 GPU 空闲 | DrawCall 提交太多(CPU 侧渲染瓶颈) | 合批/GPU Resident Drawer |

快速旁证:把渲染分辨率减半(`Screen.SetResolution` 或 URP Render Scale=0.5),帧率大涨 → GPU 瓶颈;几乎不变 → CPU 瓶颈。

## 常驻插桩:ProfilerMarker

给自己的系统热点加标记,零成本(Release 下自动剥离),让 Profiler 里能看到业务名字而不是一坨 `Update()`:

```csharp
using Unity.Profiling;

static readonly ProfilerMarker s_SimMarker = new("Game.BattleSim");

void Update()
{
    using (s_SimMarker.Auto())
    {
        // 被测代码
    }
}
```

配合 `ProfilerRecorder` 可以在运行时自读指标(帧时间/GC/DrawCall)做性能水位监控与自动化性能测试断言。

## 内存泄漏定位(Memory Profiler 双快照)

1. 进入怀疑场景前拍快照 A;玩一段/反复开关界面后回到同状态拍快照 B。
2. 用 **Compare Snapshots**,按 Diff 排序:涨的是托管对象(C# 泄漏,常见:静态集合越积越多、事件订阅没退)还是 Native 资源(Texture/Mesh 没卸载、AssetBundle 没 Unload)。
3. 托管泄漏看 **Path to Root**(谁引用着它不放);资源泄漏检查 Addressables Release / `Resources.UnloadUnusedAssets` / 材质实例(`renderer.material`)。

常见"假泄漏":Mono/IL2CPP 堆只涨不还给 OS 是正常行为,关注 **Reserved vs Used** 的差值和趋势,而不是绝对值。

## 帧预算参考(按目标机型)

| 平台/目标 | 帧预算 | 建议给逻辑留 | 给渲染留 |
|----------|--------|-------------|---------|
| 移动 30FPS | 33.3ms | ~15ms | ~15ms(留发热余量,实际按 22ms 总预算规划) |
| 移动 60FPS | 16.6ms | ~7ms | ~7ms |
| PC/主机 60FPS | 16.6ms | ~8ms | ~8ms |

移动端注意 **热节流**:开局流畅后 10 分钟掉帧多半是发热降频,不是代码突然变慢。用 Adaptive Performance 包(三星 GameSDK 等)读热状态动态降质量,或整体把稳定预算按 70% 规划。

## 验收口径

每次优化提交必须能回答:
- 优化点的 **前后帧时间**(同场景同录制方式)
- **GC Alloc/帧** 前后对比(热路径目标 0B)
- 如涉及渲染:**SetPass Calls / Batches** 前后对比(Game 视图 Stats 或 Profiler Rendering 模块)
