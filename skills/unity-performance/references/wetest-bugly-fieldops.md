# 真机验收与线上治理:WeTest(PerfDog)+ Bugly/CrashSight

开发期 Profiler 只能证明"我机器上没问题"。完整的性能体系是三层:

```
开发期:Unity Profiler / Memory Profiler          → 归因到函数/资源(见 profiling.md)
验收期:PerfDog 真机基线 + 云真机低端机矩阵        → 量化达标判定(本文 §1-2)
线上期:Bugly/CrashSight 崩溃·ANR·OOM + PerfSight 性能大盘 → 真实用户的问题回流(本文 §3-4)
```

三层互相回流:PerfDog 发现症状 → 回 Profiler 归因;线上 Top 堆栈 → 云真机复现 → 归因 → 修复 → PerfDog 复测。**只做第一层的优化是自嗨。**

## §1 PerfDog 指标口径(读报告前必须统一的语言)

| 指标 | 精确定义(官方口径) | 怎么用 |
|------|-------------------|--------|
| FrameTime | 两帧画面间隔耗时 | 波形比均值重要:均值 33ms 但锯齿状 = 体感卡 |
| **Jank** | 单帧同时满足:>前三帧平均耗时 2 倍 **且** >83.33ms(两倍电影帧 1000/24×2) | 体感小卡顿计数,报告按 次/10分钟 |
| **BigJank** | 同上,但 >125ms(三倍电影帧) | 体感严重卡顿,验收重点盯这个 |
| Stutter(卡顿率) | Jank 累计时长占总时长比 | 横向对比版本/机型 |
| Avg(FPS)/Var(FPS)/Drop(FPS) | 均值/方差/掉帧次数 | Var 大 = 不稳,比 Avg 低更伤体感 |
| CPU Usage(App/Total) | 未归一化占用;**Normalized** 按当前频率归一 | 降频严重的手机必看 Normalized,否则"CPU 不高却卡"会误判 |
| Memory(Android) | **PSS 口径**,与 Java API/meminfo 一致 | 和 Unity Profiler 的托管堆不是一回事:PSS = 托管+Native+图形驱动+so,OOM 看这个 |
| Memory(iOS) | Footprint/Real Memory | iOS Jetsam 按 Footprint 杀进程 |
| 电池温度/电流 | 发热与功耗 | 温度爬坡曲线决定 30 分钟后的降频掉帧(热节流,见 profiling.md) |

## §2 验收基线与用法纪律

**示例基线(30FPS 中重度手游,立项时按品类和机型档校准后固化成表,不要拿来直接用)**:

| 指标 | 低端机(如骁龙 680 档) | 中高端 |
|------|----------------------|--------|
| Avg(FPS) | ≥ 27 | ≥ 29(30 帧目标) |
| BigJank(/10min) | ≤ 5 | ≤ 2 |
| PSS 峰值 | ≤ 1.2GB(4GB 机) | ≤ 1.8GB |
| 电池温度 | 30 分钟 ≤ 42℃ | 同左 |
| 首屏/进战斗加载 | ≤ 25s / ≤ 8s | ≤ 15s / ≤ 5s |

纪律:
1. **固定脚本采集**:同机型、同场景路线、同时长(≥10min,含热节流爬坡段),否则版本对比无意义。
2. **低端机一票否决**:验收矩阵必含目标用户占比高的低端档;高端机数据不能代表大盘。
3. **每版本跑、趋势入库**:PerfDog 数据导出存档,版本间对比找劣化;有条件接 PerfDog Service/API 进 CI,把基线断言做成发版门禁(与本技能 references/benchmarking.md 的基准防线同思想)。
4. **症状→归因回流表**:

| PerfDog 现象 | 大概率原因 | 回哪个参考归因 |
|--------------|-----------|---------------|
| 周期性 Jank,间隔规律 | GC.Collect | csharp-hotpath.md(分配清零) |
| 进场景/开界面 BigJank | 同步加载/Instantiate 峰值/Shader 编译 | engine-rendering.md §5(异步加载/InstantiateAsync/预热) |
| CPU App 高 + 帧率低 | 逻辑热点 | profiling.md 决策树 |
| GPU Usage 高 + FPS 低 | 渲染瓶颈 | engine-rendering.md §1-2 |
| PSS 持续爬升不回落 | 资源/托管泄漏 | profiling.md Memory Profiler 双快照 |
| 前 10 分钟正常后掉帧 + 温度高 | 热节流 | engine-rendering.md §6 画质分级/Adaptive Performance |

WeTest 平台的深度性能分析(源自与 Unity 官方合作的 UPA 能力)可在云真机上给出函数级耗时、GC 分配归因、资源冗余(重复纹理/网格)、Overdraw——相当于"云端 Profiler",本地复现不了的机型专属问题用它。**UPA/Bugly 官方发表的具体优化判据与案例已整编成 [tencent-optimization-playbook.md](tencent-optimization-playbook.md)**(内存三分法、CPU 归因四分法、卡顿 200ms 判据、OOM 五维度),深度报告解读按那份手册执行。

## §3 Bugly / CrashSight:接入要点(Unity)

定位:Bugly(免费,国内)与 CrashSight(同源商业版,多端/主机/出海)同一套治理方法论。能力:Native Crash / C# 异常 / ANR / NativeOOM 监控 / 崩溃现场内存信息(PSS/VSS/VRAM/Footprint)。

**接入三条铁律**:

1. **符号表没传 = 上报的是废数据**。il2cpp 的 `libil2cpp.sym.so` 在出包目录 `Temp/StagingArea` 下,**每次出正式包必须归档并上传**(Android so 的 mapping、iOS dSYM 同理);内测包把 Player 设置 IL2CPP Stacktrace Information 调到 "Method Name, File Name and Line Number"(正式包权衡包体与还原精度)。没有符号表,Native 崩溃栈是一串地址,C# 行号还原不出来。
2. **C# 未捕获异常必须注册上报**(SDK 的 log/exception 回调)。il2cpp 下 C# 异常通常**不闪退**,于是没人管——但逻辑已经坏了(按钮没反应/数据错乱都是它)。治理上把 C# 异常当独立指标看,目标趋零。
3. **上报打标签**:版本号、渠道、场景 ID、玩法阶段作为自定义 key 上报。没有标签的崩溃只能按堆栈聚合;有标签才能回答"是不是新玩法引起的""是不是特定机型"。

## §4 治理闭环(拿到数据后怎么优化)

**口径先行**:设备崩溃率(受影响设备/联网设备)与次数崩溃率二选一定死,别混用。行业常用门槛:崩溃率 0.1%-0.5% 区间,精品线奔 0.1%;C# 异常率单独设目标。

**Top-N 治理法**(每版本固定动作):按堆栈聚合排序,头部 10-20 条通常覆盖 80% 受影响设备;逐条建单、修复、下版本验证消失。分类修法:

| 类型 | 特征 | 修法方向 |
|------|------|---------|
| Native Crash | so 栈,常见空指针/野指针/第三方 SDK | 符号还原到 C# 行 → 多为跨线程访问 Unity API、Native 插件参数错;插件崩溃圈版本对比 |
| C# 未捕获异常 | NullReference/IndexOutOfRange 聚合 | 按堆栈修;高频路径加防御 + TryGet 模式(见 csharp-hotpath.md) |
| **ANR** | 主线程 >5s 无响应(输入)/前台服务 20s/广播 10s | ANR trace 看主线程栈:同步 IO/锁等待/Binder 调用/死循环;主线程只留渲染与轻逻辑,重活走 Job/后台线程(jobs-burst-dots.md) |
| **OOM** | 低内存机型聚集,崩溃现场 PSS 逼近上限 | 立机型分档内存预算(PSS 口径);资源侧压纹理/卸载(engine-rendering.md §4);响应 `Application.lowMemory` 主动释放缓存池/降质;iOS 盯 Footprint |
| 线上卡顿上报 | 卡顿栈聚合(SDK 卡顿监控开启后) | 按堆栈圈场景 → PerfDog+云真机复现 → Profiler 归因 |

**发布防线**:内测崩溃率达标才准发;发版后 24h/72h 盯新增 Top(配告警阈值);崩溃率、C# 异常率、BigJank 基线三条曲线进版本健康看板。PerfSight(线上性能大盘)补充按机型分布的 FPS/卡顿/内存/温度,圈出重灾机型做专项——低端机专项的立项依据就从这来。
