# 保底反模式清单(审查兜底用——地板,不是天花板)

本清单是审查时的**兜底对照表**:保证不漏掉这些确定性问题,产出中可直接引用编号(如 #8、A3)。它**不限制**你给出清单之外的发现与更优方案——算法层尤其如此,你的算法储备远比 A 组表大,遇到重计算逻辑必须主动建模(见 SKILL.md 第三节)。

## A 组:算法与冗余计算反模式(量级收益最大,先看)

| # | 反模式 | 问题 | 修法 |
|---|--------|------|------|
| A1 | 嵌套循环配对/查找(对每个 a 遍历全部 b) | O(n²),规模一涨就崩 | 一方建 Dictionary/HashSet 索引,降到 O(n);索引容器预分配复用,别为算法引入每帧分配 |
| A2 | 热路径 `List.Contains`/`Find`/`IndexOf` 当成员测试 | O(n) 线性扫 × 调用次数 | n>~16 换 HashSet/Dictionary;或维护有序+二分 |
| A3 | 每帧重算不变的结果(路径/属性汇总/字符串/布局) | 白烧 CPU | **缓存 + 脏标记**:输入没变直接用上次结果;事件驱动失效,别轮询比对 |
| A4 | 同一帧内重复调用同一昂贵函数(重复 GetComponent/重复排序/重复距离计算) | 帧内冗余 | 帧内缓存(局部变量/帧号戳);把结果沿调用链传下去,别各算各的 |
| A5 | 少量变化触发全量处理(一个道具变了重刷整个背包) | 增量问题全量解 | 增量更新:只处理变化项(脏列表/事件携带变更集) |
| A6 | 每帧全量排序,或全排序只为取最大/前 K | 排序滥用 | Top-1 线性扫;Top-K 用堆;近似有序数据用插入维护 |
| A7 | 重复构建相同内容(同参数字符串/同结果集合/同查询) | 结果级冗余 | 结果去重表(键→缓存),命中直接复用——注意配容量上限与失效策略 |
| A8 | 高频轮询低频事件(每帧检查"任务完成没") | 轮询浪费 | 改事件/回调驱动;必须轮询的降频(0.2-0.5s tick) |
| A9 | 正向逐个判定(每个 x 对全体 y 调一次判定函数) | 判定被调 n×m 次 | **反转遍历方向**:先把"可行集"一次性预计算成 HashSet/位集,x 侧 O(1) 查;可行集随源数据变化置脏重算 |
| A10 | 小整数域集合用 List/HashSet(手牌/槽位/索引标记,值域 ≤64) | 分配 + 哈希开销 | **位集化**:`ulong` 位运算做交/并/差/包含,全 O(1) 零分配(值域 ≤32 用 `uint`;更大用 `Span<ulong>` 分段) |
| A11 | 重搜索(回溯/穷举)无记忆化无剪枝,且多个入口各自独立重跑 | 指数级重复子问题 × 入口数 | 记忆化缓存子问题结果 + 上下界剪枝;**整体结果缓存挂在数据修改的唯一收口点置脏**(所有增删改收拢到一个入口),多个调用方共享一份结果 |
| A12 | 只看重函数的单次成本,不算调用链总账(刷新链层层嵌套,A 调 B、B 末尾又调 C、C 内部再来一遍 A) | 单次成本 × 隐性倍数——一次用户操作实际把重函数跑了 5~8 遍 | **以"一次用户操作"为审计单位**:追出重函数的全部入口与嵌套关系,算出一次操作的总执行遍数;修法=级联刷新收敛到统一入口(脏标记驱动),保证一次操作最多执行一遍 |

**A 组与 0GC 的兼顾铁律**:算法优化引入的辅助结构(索引字典、缓存表、堆)必须预分配 + 复用 + 设上限,不许把"O(n²) 问题"修成"每帧 new Dictionary 问题"——耗时和 GC Alloc 两列同时验收。

## B 组:API 用法与分配反模式

| # | 反模式 | 问题 | 修法 |
|---|--------|------|------|
| 1 | Update 里 `GetComponent` / `Camera.main`(旧版) / `FindObjectOfType`;以及热路径按**拼接字符串名**查子物体(`Transform.Find($"card_{i}")`/`GetAnchor($"...")` 类封装,插值分配+逐名线性比较) | 每帧/每事件查找开销 | Awake/Start 缓存引用;查找类 API 只许初始化时用;按名查找改**(枚举,index) 直取序列化数组**,零分配零比较 |
| 2 | 热路径 LINQ / `foreach` 接口类型集合 | 隐藏 GC 分配 | for 循环 + List/数组;LINQ 只许非热路径 |
| 3 | 热路径字符串拼接 / `$""` 插值 | 每帧字符串分配 | 缓存不变文本;StringBuilder 复用;数字用无分配格式化 |
| 4 | lambda 捕获外部变量 / 每帧 `new` 委托 | 闭包类分配 | 缓存委托;静态 lambda;避免热路径订阅/退订 |
| 5 | 值类型装箱(object 参数、非泛型容器、字符串拼 int) | 装箱分配 | 泛型 API;enum 字典键配 comparer(老运行时) |
| 6 | `Instantiate`/`Destroy` 高频对象(子弹/飘字/特效) | 分配+GC+Awake 开销 | `UnityEngine.Pool.ObjectPool<T>` 对象池 |
| 7 | `Physics.Raycast` 等返回数组的重载 | 每次分配数组 | NonAlloc 重载 / 预分配 buffer / RaycastCommand 批量 |
| 8 | `renderer.material` 取材质 | 悄悄实例化材质副本(泄漏+破合批) | `sharedMaterial` 或 `MaterialPropertyBlock` |
| 9 | Animator/Shader 用字符串设参 | 每次哈希字符串 | `Animator.StringToHash` / `Shader.PropertyToID` 缓存 int |
| 10 | `tag == "xxx"` / 访问 `.tag` | 字符串分配+比较 | `CompareTag("xxx")` |
| 11 | `Vector3.Distance` 只为比大小 | 白算开方 | `sqrMagnitude` 比平方 |
| 12 | 成百上千 MonoBehaviour 各自空/小 Update | 引擎↔托管逐个调用开销 | Manager 统一驱动;不需要时移除 Update |
| 13 | `new WaitForSeconds` 在协程循环里 | 每轮分配 | 缓存 yield 对象;或换 Awaitable/UniTask |
| 14 | 每帧 `SetActive` 开关整棵 UI | 触发重建+Awake | 见 ui-ugui-tmp.md(Canvas 开关/CanvasGroup) |
| 15 | `Resources.Load` 同步加载大资源 / 一次性同步 Instantiate 一大波 | 主线程卡死/BigJank | Addressables 异步 + 预加载;批量实例化用 `InstantiateAsync` 分帧集成(2022.3.20+) |
| 16 | 日志调用的参数里有插值/`string.Join`/LINQ 投影 | **参数在调用前急切求值**——日志开关关着,分配和计算也照样发生 | 日志方法加 `[Conditional("宏")]`(整个调用连参数求值一起被编译期剔除);做不到就调用点 `#if` 包裹;禁止在日志参数里做集合投影 |
| 17 | 反射访问私有成员当兜底(`GetField(NonPublic)`)/热路径反射 | 慢 + 字段改名静默失效 + AOT 裁剪风险 | 数据层暴露显式初始化/访问接口(契约走明面);确需动态的,启动期缓存 delegate 或用 Source Generator |
| 18 | `async void` + `Task.Delay` 驱动 Unity 对象的时序逻辑 | 三重风险:await 后对象可能已销毁(退桌/切场景)→ NRE;`Task.Delay` 不受 `Time.timeScale` 影响,与 DOTween/动画时长错拍;async void 异常无人接 | 协程 + 缓存的 Wait 对象 + 销毁守卫;或 UniTask + `GetCancellationTokenOnDestroy()`;底线是每个 `await` 之后补存活检查(`this != null` / IsValid)再碰 Unity 对象 |
| 19 | `Animator.Rebind()` 当"重置动画"用(每次播放/每阶段调一次);**同族形态:`animator.enabled = false→true` 翻转当重置**(重新启用同样触发重绑定与默认值重置,成本同级) | Rebind 是 Animator 最贵调用之一:重建全部绑定缓存并把受控属性打回默认值——常迫使调用方再写"保存→恢复"补偿逻辑(附带临时数组分配),贵上加贵 | 在 AnimatorController 里加显式 Idle/Reset 空状态,用 `Play("Idle", 0, 0f)` 归位(`Play(stateHash, layer, 0f)` 本身即可从头强播,多数场景连重置都不需要);Rebind 仅限骨骼/绑定结构真的变化后 |
| 20 | 轮询等待无超时无失效防护(`while(!cond) await Delay/yield`,cond 依赖 normalizedTime/回调置位的标志) | "永动机"泄漏:对象销毁(lambda 内 NRE 被 Task 吞)、Animator 被 disable 后 normalizedTime 冻结、tween 被 Kill 后 OnComplete 永不来——条件永不满足,循环每 N ms 空转到进程退出 | **逐个等待点审计"条件永不满足的路径"**;封装统一等待工具:判 null + 判 enabled/activeInHierarchy + 超时兜底三件套;能事件驱动的(TaskCompletionSource/Animation Event/OnComplete 回调)不轮询 |
| 21 | 一次性超时/延时闭包无代际守卫、成功路径不撤销(请求-响应超时兜底、DelayCall、进房/加载类超时,以及可重复触发的等待协程) | 三症:①成功后超时闭包仍存活满时长(持捕获引用不放);②新一轮同类操作与旧闭包互相污染——旧超时闭包命中时拿旧参数误判新操作失败;③重复触发叠多个等待协程/任务,条件满足瞬间齐放行(重复发协议/重复回调);另有"同 msgId 互斥静默丢弃后续请求"导致点击无反馈 | **代际号守卫**:自增 seq,闭包捕获当次 seq,触发时与当前不等即忽略;**成功路径显式撤销**超时闭包(Cancel/Dispose);**同类等待唯一句柄**:启动前停掉上一个(缓存 Coroutine/CTS 字段);互斥丢弃必须给 UI 反馈或改覆盖式 |
| 22 | 关键帧(启动/登录/切场景/进房)上的同步系统调用:显式 `PlayerPrefs.Save()`、读系统剪贴板(`GUIUtility.systemCopyBuffer`)、`SystemInfo.deviceUniqueIdentifier` 等 JNI 平台 API 反复调用、同步文件 IO | 这些帧本来就是最拥挤的(加载+UI 构建+网络回包),同步刷盘/JNI/剪贴板(iOS 可阻塞数百 ms 且弹隐私提示)再叠上去,直接加长用户可感的关键时刻 | 进程内不变的值(设备 ID 等)静态缓存一次;显式 Save/刷盘删掉(交给引擎生命周期)或挪到空闲帧;剪贴板等系统资源延迟到真正消费时再读;**审计方法:列出关键帧调用链,逐个排查其中的同步系统调用** |
| 23 | 单例 `Instance` getter 的隐式实例化副作用被裸访问(MonoSingleton 类:无实例时 new GameObject + AddComponent + 全套事件/消息注册) | "读一下状态"的语境意外创建整个系统——常发生在最拥挤的帧;更隐蔽的形态:**文件里已有人立了 `HasInstance()` 守卫规矩(甚至带注释),但其他调用点没有遵守** | 读取语境一律 `HasInstance()` 守卫后再访问(无实例时的语义等价值直接返回);**发现守卫模式后必须 grep 同类调用点全量核对一致性——"守卫存在"≠"守卫被遵守"** |
| 24 | 网络消息/大数据对象整体存进成员字段,后续只读其中一两个标量(登录回包/全量配置推送存字段只为查个 bool) | 大对象随宿主终身滞留无法 GC(还可能阻碍消息对象池回收),Mono 堆只升不降,这类滞留直接抬终身水位 | 消费完立即提取所需标量存独立字段,大对象引用置 null;审计方法:每个消息类型的字段化存储都问"存整个对象是为了读什么?" |
