# 前沿零分配库选型(2025-2026 生态)

## 引库纪律(先读这个)

1. **先官方后三方**:UnityEngine.Pool / Awaitable / Unity.Collections 能满足就不引库。
2. **AOT/IL2CPP 兼容是硬门槛**:凡依赖运行时 Emit 的库直接排除;Source Generator 方案(编译期生成)是 AOT 友好的标志。
3. **热路径库必须源码可控**(能读能改能锁版本),SDK 级黑盒不进热路径。
4. 引入前跑一个**最小基准**验证"宣称的零分配"在你的 Unity 版本 + IL2CPP 下成立(方法见 unity-performance 的 references/benchmarking.md)。

## 选型总表(Cysharp 系为主,均为 MIT、源生成器路线、Unity 支持)

| 库 | 替换谁 | 零分配原理 | 关键约束 | 适用判断 |
|----|--------|-----------|---------|---------|
| **UniTask** | 协程 / Task | 自研 PlayerLoop 驱动 + struct-based awaiter + IValueTaskSource 池化,全链路 0B | async 方法签名换 UniTask;取消用 CancellationToken 纪律 | 异步重度项目标配;Unity 6 前唯一完整方案 |
| **Awaitable**(官方,Unity 6/2023.1+) | 协程 | 官方池化 awaitable + 后台线程切换 API | 功能面窄于 UniTask(无 WhenAll 丰富算子等) | 新项目、想零依赖时;复杂异步编排仍选 UniTask |
| **ZString** | string.Format / StringBuilder / 插值 | struct 构建器写入池化 utf16/utf8 buffer,TryFormat 直写 | 最终 `.ToString()` 仍产 1 个 string——终点是 TMP.SetText 重载才是全零 | 组合文本多(聊天/描述/富文本)的项目 |
| **ZLinq**(2025) | System.Linq | struct 链式枚举器(ValueEnumerable),链再长也 0B;附 LINQ to Span/SIMD/Tree | 引用类型链上 `foreach` 语义有差异处需按文档;Drop-in 靠 Source Generator | 团队离不开 LINQ 表达力、又要热路径达标时——比"全队戒 LINQ"现实 |
| **MemoryPack** | JSON/protobuf-net/BinaryFormatter | 零编码:内存布局即线格式,序列化≈memcpy;Incremental Source Generator 生成读写器 | 版本容忍规则要按文档设计(字段增删);跨语言不如 protobuf | 存档/网络/配置表二进制化;C# 两端(客户端+C#服务器)收益最大 |
| **LitMotion** | DOTween/自写 Tween | 数据面 NativeArray + Job System + Burst,调度零托管分配 | API 风格与 DOTween 不同,迁移有成本;回调仍要守 §3 委托纪律 | UI/演出动画密集且 DOTween 分配已上 Profiler Top 时 |
| **R3** | UniRx/事件流 | UniRx 后继,重写的 Observable,大幅降低分配与时序 bug | 响应式范式本身有学习成本;热路径仍优先 patterns §3 的裸模式 | 已用 UniRx 的项目升级路径;新项目按需 |
| **Unity.Collections** | List/Dictionary(与 Job 交界处) | NativeArray/NativeList/NativeHashMap 非托管内存,GC 不可见 | 手动 Dispose;托管对象放不进去 | 数据进 Job/Burst 的一切场景(unity-performance) |
| **System.Buffers**(内建) | new byte[] | ArrayPool 租还 | 忘还=池失效退化;长度≥请求值要切片 | 所有临时 byte/char buffer |

## 组合建议(按项目画像)

- **常规手游(L2 目标)**:UniTask + ZString + UnityEngine.Pool + ArrayPool,四件套覆盖 90% 分配源;LINQ 热路径手工 for 化即可,不必引 ZLinq。
- **重逻辑/帧同步(局部 L3)**:上面四件 + MemoryPack(帧命令/快照序列化)+ SoA/NativeCollections 骨架(patterns §6);逻辑帧内禁一切第三方黑盒。
- **UI/演出重度**:+ LitMotion 替换 DOTween;文本走 ZString→TMP.SetText 链路。
- **已有 UniRx 存量**:迁 R3 时顺手把高频流改 patterns §3 裸事件——响应式糖不进热路径。

## 版本与维护现状(2026 中)

Cysharp 全家桶(UniTask/ZString/ZLinq/MemoryPack/R3)维护活跃、Unity 与 .NET 双端支持、全部走 UPM/NuGet 安装;MemoryPack 需要较新 Unity(源生成器要求,2022.3 系以上为宜)。引入任一库时,以官方 README 当前版本要求为准——本表是选型地图,不是版本锁定依据。
