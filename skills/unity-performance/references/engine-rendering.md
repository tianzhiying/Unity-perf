# 引擎侧优化:渲染 / 物理 / 资产内存(含 Unity 6 前沿特性)

## 一、DrawCall 与合批(CPU 侧渲染瓶颈)

优先级从高到低,现代管线(URP/HDRP)按这个顺序上手段:

1. **SRP Batcher**(URP/HDRP 默认开,确认别被关):按 Shader 变体合并 setup,要求材质用兼容 Shader(properties 进 CBUFFER)。Frame Debugger 里看 "SRP Batch" 分组确认生效。
2. **GPU Resident Drawer**(Unity 6,前沿首选):在 **URP/HDRP Asset 的 Rendering 区**开启(URP 要求渲染路径为 Forward+ 或 Deferred+;HDRP 无此要求),并在 Graphics 设置把 BatchRendererGroup Variants 设为 Keep All、确认 SRP Batcher 开启。底层走 `BatchRendererGroup`,把 GameObject 静态几何的绘制数据常驻 GPU、自动实例化合并,**大场景 CPU 渲染提交开销最高可省 ~50%**(官方口径 up to 50%),不用改代码、不用手摆 instancing。注意:仅覆盖 MeshRenderer(蒙皮网格/粒子/VFX Graph 不支持)、与 Static Batching 二选一评估。
3. **GPU Occlusion Culling**(Unity 6,与上者配套):运行时用上一帧深度做 Hi-Z 测试,在 GPU 上剔除被挡住的物体,**不用烘焙**,动态场景也生效;治 Overdraw 和无效 DrawCall。传统烘焙式 Occlusion Culling 仍适用于固定结构的室内关卡。
4. **GPU Instancing**:同网格同材质大量重复(草/树/弹幕)勾 Enable Instancing;程序化海量绘制直接 `Graphics.RenderMeshInstanced` / `RenderMeshIndirect`。
5. **Static Batching**:老手段,合并静态网格,费内存(顶点复制);与 GPU Resident Drawer 二选一评估。
6. **图集与材质收敛**:UI/精灵进 SpriteAtlas;场景材质数收敛(材质换皮用 MaterialPropertyBlock 而不是复制材质)。

验收指标:Stats/Profiler 的 **SetPass Calls**(最贵,换 Shader 状态)和 **Batches**。

## 二、GPU 负载(GPU 瓶颈时)

- **分辨率是第一杠杆**:移动端原生分辨率渲染常是浪费。前沿方案 **STP(Spatial-Temporal Post-processing,Unity 6)**:时空升采样,用历史帧 + 运动矢量从低分辨率重建高清画面(类 FSR2/DLSS 思路,跨平台),URP/HDRP 中把 Render Scale 降到 0.5-0.77 + STP 升采样,GPU 省 30-50% 而画质接近原生;不支持 STP 的老管线用 FSR1 或动态分辨率(Dynamic Resolution + Frame Timing Manager 按 GPU 压力自动调)。
- **Overdraw**:半透明堆叠(特效/UI 全屏图)是移动端头号 GPU 杀手。RenderDoc/编辑器 Overdraw 视图检查;特效粒子控制面积与层数;UI 见 ui-ugui-tmp.md。
- **Shader**:移动端避免逐像素重计算(能顶点做的顶点做/查 LUT);变体爆炸用 Shader Variant Collection + 剥离(变体多→内存大+加载卡+首次使用编译卡顿,配 warmup);`shader_feature` 优于 `multi_compile`。
- **光照**:实时光≤1 主光,其余烘焙;Unity 6 用 **Adaptive Probe Volumes(APV)** 替代手摆 Light Probe(自动布置、按需流送);阴影距离/级联砍到够用;移动端慎用实时点光阴影。
- **后处理**:移动端 Bloom/DoF/SSAO 逐项评估,常常一个 Bloom 顶半个场景的 GPU 时。

## 三、物理

| 配置 | 建议 |
|------|------|
| Fixed Timestep | 默认 0.02(50Hz);对精度不敏感的游戏调 0.0333 直接省 1/3 物理开销;**绝不能小于渲染帧时间**(死亡螺旋:一帧内补跑多次物理→更卡→补更多) |
| Layer Collision Matrix | 把不需要互撞的层全部取消勾选,这是零成本大收益项 |
| 碰撞体 | 动态物体禁用 MeshCollider(用 Box/Capsule/Sphere 组合);Convex MeshCollider 也贵 |
| Auto Sync Transforms | 关(默认已关);避免"改 Transform→立刻物理查询"的同步风暴 |
| Raycast | 都带 LayerMask 和 maxDistance;批量走 RaycastCommand(见 jobs-burst-dots.md) |
| Rigidbody | 静止物休眠正常工作(别每帧施加微小力弄醒它);移动静态物体要挂 kinematic Rigidbody 而不是裸 Collider |

## 四、资产与内存(加载/包体/驻留)

- **纹理**:移动端统一 ASTC(画质/体积平衡,iOS/Android 通吃);UI 大图 ASTC 6x6 起试;开 Mipmap(3D)关 Mipmap(纯 UI);Max Size 按实际显示尺寸砍——**内存杀手 90% 是没压缩/超尺寸纹理**。
- **网格**:Mesh Compression 开;Read/Write 关(不关=内存双份);骨骼数/顶点数按机型分级(LOD Group,配合上面剔除体系)。
- **音频**:长 BGM 用 Streaming + Vorbis;短音效 Decompress on Load / ADPCM;别让 4MB 的 wav 以 PCM 驻留。
- **加载体系(前沿标准做法)**:**Addressables** 全面替代 Resources —— 异步加载(`LoadAssetAsync` + await)、引用计数卸载(`Release`)、远端热更、按标签分组预热。`Resources/` 目录会全量进包且启动建索引,存量项目逐步迁移。
- **卸载纪律**:场景切换 `Resources.UnloadUnusedAssets()`(有卡顿,放加载屏);Addressables 谁 Load 谁 Release;`renderer.material`/`meshFilter.mesh` 产生的实例要手动 Destroy(或一开始就用 sharedXxx/MaterialPropertyBlock)。
- **包体**:Managed Stripping High + 纹理压缩 + 音频压缩 + Build Report(Editor.log / Build Report Inspector)按体积排序逐项砍。

## 五、启动与场景切换

- 场景异步加载 `SceneManager.LoadSceneAsync` + `allowSceneActivation` 控制激活时机;大场景拆 Additive 子场景流式进出。
- **异步实例化 `Object.InstantiateAsync`(2022.3.20f1+ / Unity 6)**:实例化重 Prefab 不再卡主线程——快照原对象后大部分工作异步做,只把最终集成(integration)与 Awake 留在主线程,且集成阶段可用 `AsyncInstantiateOperation.SetIntegrationTimeMS()` 限定每帧预算(分帧集成):

```csharp
// 批量重载:一次异步实例化 N 个(生怪潮/铺列表/预热池),支持 parent/positions/rotations 参数
AsyncInstantiateOperation<Enemy> op = Object.InstantiateAsync(enemyPrefab, 20, parent, positions, rotations);
op.SetIntegrationTimeMS(2f);          // 主线程集成每帧最多 2ms,把峰值摊平
yield return op;                       // 协程等待;也可 op.completed 回调 / WaitForCompletion() 同步兜底
Enemy[] enemies = op.Result;
// 场景切走可 op.Cancel();加载屏里预热对象池、进场景铺怪首选此 API,
// 治"生成一波怪 BigJank 一下";与 Addressables 组合:LoadAssetAsync 拿 prefab → InstantiateAsync 铺量
```

  注意:Awake/OnEnable 仍在主线程按集成节奏触发——Prefab 上挂着重 Awake 逻辑的话,异步化只摊峰值不减总量,重初始化仍要自己延迟/分帧。
- Shader 预热(`ShaderVariantCollection.WarmUp`)放加载屏,治"首次放技能卡一下"。
- 对象池预热(优先用上面的批量 InstantiateAsync)、JIT/元数据初始化(IL2CPP 首访类型)集中在加载期做。

## 六、画质分级与自适应(移动端出厂标配)

- `QualitySettings.SetQualityLevel` + 自定义分级表:按机型(SystemInfo 显存/芯片)映射到 低/中/高,控制:分辨率(Render Scale)、阴影、后处理、特效密度、目标帧率。
- **Adaptive Performance** 包(三星 GameSDK 等):运行时读设备热状态/瓶颈提示,发热降频前主动降质量保帧率,避免热节流硬掉帧。
- 用 `FrameTimingManager` 采线上真实帧时间,配合远端配置动态调整分级表——把优化闭环延伸到线上。
