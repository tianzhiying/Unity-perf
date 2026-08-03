# C# 代码级优化:热路径零 GC

热路径定义:每帧或高频执行的代码——Update/LateUpdate/FixedUpdate、协程循环体、UI 刷新、网络收发包、对象生成销毁高峰。**这些位置的目标是 GC Alloc = 0 B/帧**。非热路径(初始化、低频回调)不必按本文标准苛求,可读性优先。

## 一、GC 分配源完整清单(逐条识别)

### 1. 装箱(boxing)
值类型转 object / 接口引用时发生,最隐蔽的分配源:

```csharp
// ✗ 装箱的常见姿势
object o = 42;                          // 显式
string s = "hp:" + 10;                  // int 装箱再 ToString
Debug.Log(someInt);                     // 参数是 object
enumDict[MyEnum.A] = 1;                 // 老 Mono 运行时 enum 键默认 comparer 装箱
struct 实例调用未重写的 Equals/GetHashCode; // 走 object 基类装箱
IEnumerable ie = someList;              // List<T> 转非泛型接口

// ✓ 修法
泛型 API / 具体类型;字符串用缓存或 StringBuilder;
enum 字典键:现代 .NET 4.x/IL2CPP 运行时 EqualityComparer<TEnum>.Default 已无装箱,
但老项目请自定义 IEqualityComparer<TEnum>(int 强转比较)。
```

### 2. 闭包与委托

```csharp
// ✗ lambda 捕获局部变量 → 每次调用分配闭包类 + 委托
button.onClick.AddListener(() => Attack(target));   // 每次 new
list.Sort((a, b) => a.cost - b.cost);               // 每帧调用则每帧分配

// ✓ 修法
static readonly Comparison<Item> s_ByCost = (a, b) => a.cost - b.cost; // 无捕获→缓存一次
// 需要携带数据时:实现 IComparer<T> 的可复用类实例,数据做字段
// 订阅/退订不要放热路径;C# 9+ 可用 static lambda 强制编译器拦截意外捕获
```

### 3. LINQ 与迭代器

热路径**禁用** LINQ(`Where/Select/Any/First/ToList` 全都分配枚举器/委托/结果容器),`yield return` 方法每次调用分配状态机。改 for 循环 + 复用 List。
`foreach` 本身对 List/数组/Dictionary 等具体类型无分配(struct 枚举器);但对 `IEnumerable<T>`/`IList<T>` **接口引用** foreach 会装箱枚举器 → 热路径参数尽量收具体类型。

### 4. 字符串

```csharp
// ✗ 每帧: text.text = "Gold: " + gold;  或 $"Gold: {gold}"
// ✓ 修法(按场景选):
if (gold != _lastGold) { _lastGold = gold; _sb.Clear(); _sb.Append("Gold: ").Append(gold); label.SetText(_sb); }
// TMP 专用零分配:label.SetText("Gold: {0}", gold);  // TMP 内置格式化,不产生 string
// 大量拼接场景可引入 ZString 库(Cysharp,零分配 StringBuilder)
// 比较用 string.Equals(a, b, StringComparison.Ordinal),避免文化敏感比较的开销
```

### 5. Unity API 的隐藏分配

| API | 问题 | 替代 |
|-----|------|------|
| `Physics.RaycastAll/OverlapSphere` | 每次返回新数组 | `RaycastNonAlloc/OverlapSphereNonAlloc` + 预分配 buffer |
| `GetComponents<T>()` | 返回新数组 | `GetComponents(List<T>)` 复用列表重载 |
| `Mesh.vertices/triangles` | 每次访问拷贝整个数组 | `GetVertices(List<Vector3>)` / Advanced Mesh API |
| `gameObject.tag` / `name` | 每次访问分配字符串 | `CompareTag()`;name 缓存 |
| `Input.touches` | 分配数组 | `Input.GetTouch(i)` + `touchCount`,或新 Input System |
| `Animator.SetFloat("Speed",v)` | 每次哈希字符串 | `static readonly int SpeedId = Animator.StringToHash("Speed")` |
| `material.SetColor("_Color",c)` | 同上 + 材质实例化 | `Shader.PropertyToID` + MaterialPropertyBlock |
| `Camera.main` | 2020.2 起已内部缓存,但仍有查找语义 | 初始化缓存引用(跨版本安全) |
| `transform` 链式深访问 | 每级属性调用有开销 | 热路径缓存 `Transform` 引用;批量读写位置用 `Transform.GetPositionAndRotation` / jobs 的 TransformAccessArray |

### 6. 对象生命周期:池化

高频 `Instantiate/Destroy`(子弹、飘字、特效、列表项)= 分配 + Awake/OnDestroy 开销 + GC 压力。用官方 `UnityEngine.Pool`:

```csharp
using UnityEngine.Pool;

ObjectPool<Bullet> _pool;
void Awake() => _pool = new ObjectPool<Bullet>(
    createFunc: () => Instantiate(bulletPrefab),
    actionOnGet: b => b.gameObject.SetActive(true),
    actionOnRelease: b => b.gameObject.SetActive(false),
    actionOnDestroy: b => Destroy(b.gameObject),
    defaultCapacity: 32, maxSize: 256);

// 临时容器也别 new:框架自带静态池,用完必须还
using (ListPool<Enemy>.Get(out var tmp)) { /* tmp 用完自动归还 */ }
// 同族:DictionaryPool / HashSetPool / GenericPool;byte[] 等用 System.Buffers.ArrayPool<T>.Shared
```

池化验收:预热(加载期填充,2022.3.20+ 用批量 `Object.InstantiateAsync` 异步铺,见 engine-rendering.md §5)+ 上限(防峰值撑爆)+ 归还路径全覆盖(漏还=泄漏)。

### 7. 协程与异步

```csharp
// ✗ while(true){ yield return new WaitForSeconds(0.1f); }   // 每轮分配
// ✓ 缓存: var wait = new WaitForSeconds(0.1f); while(true){ yield return wait; }
// yield return 0 / new WaitForEndOfFrame() 同理;yield return null 无分配

// 前沿方案(择一,别混用):
// Unity 6+: Awaitable —— 官方池化 async/await,替代协程,支持 Awaitable.NextFrameAsync()、
//           Awaitable.BackgroundThreadAsync() 切后台线程算重活再切回主线程
// Unity 2021+ 通用: UniTask(Cysharp)—— 零分配 async/await,PlayerLoop 驱动,生态最成熟
// 两者都解决了协程的两大痛:每帧枚举器开销 + 无返回值/异常传播
```

## 二、结构与数据布局

- **struct vs class**:小型、短命、成组处理的数据用 struct(免 GC + 缓存友好);≤16B 传值,更大的配 `in` 参数 + `readonly struct`(防御性拷贝消除)。避免可变大 struct 到处拷贝。
- **Span<T> / stackalloc**:临时小 buffer 用 `Span<byte> tmp = stackalloc byte[64]` 零堆分配;切片解析(网络包/字符串)用 `ReadOnlySpan<char>` + `slice` 替代 Substring。IL2CPP 与新 Mono 均支持。
- **数组的数组 vs 二维数组**:`T[][]`/一维展开 比 `T[,]` 快(后者走边界检查更慢的路径)。
- **缓存局部性**:大规模同质数据用 SoA(结构数组拆成多数组)+ 顺序遍历,比对象图随机跳转快一个量级——这正是 ECS 的理论基础,见 jobs-burst-dots.md。
- **避免热路径异常控制流**:try/catch 本体免费,`throw` 极贵;字典先 `TryGetValue` 不要 catch KeyNotFound。

## 三、Update 架构

数千个 MonoBehaviour 各自 Update 时,引擎→托管的逐个调用开销本身就吃掉数毫秒(与函数体无关)。规模化对象(单位/子弹/buff)改 **Manager 模式**:

```csharp
// 单一 UnitSystem.Update() 里 for 遍历 List<Unit> 调 unit.Tick(dt)
// 收益:一次跨界调用;可分帧(每帧只处理 1/N);可按距离降频;后续可平移到 Job
```

配套:看不见的对象停更(`OnBecameInvisible` 或自管理可见性);低优先级逻辑用时间片轮转;`Application.targetFrameRate` 明确设置(移动端默认 30)。

## 四、GC 策略本身

- **控峰值优先于控均值**(腾讯 UPA 口径):Unity 的 Mono/Boehm 内存池只升不降,**峰值就是终身占用**——一次性的集中分配尖峰会永久抬高内存水位。低端机上"均值健康、峰值超标"照样 OOM。
- **先大后小的分配顺序**(UPA 官方防碎片策略):Mono 池无压缩,小碎片先占坑会把池切碎,后来的大对象装不下只能继续扩容。加载期先把大块(对象池、大数组、常驻缓存)一次性分配到位,再让小分配填缝。
- **Incremental GC**(Player Settings,现代版本默认开):把单次 Stop-The-World 切成多帧小步,治"尖刺"不治"总量"——分配总量还是要靠上面手段压。
- 加载屏/结算屏等停顿无感处主动 `GC.Collect()`,把债在用户不敏感时还掉。
- `GarbageCollector.GCMode = Disabled` 仅限竞速关卡等极端场景,必须配合零分配纪律与恢复点。

## 五、IL2CPP 与编译期

- 移动端发布用 **IL2CPP**(AOT,比 Mono 快且是 iOS 唯一选择);C++ Compiler Configuration 用 Master。
- **代码裁剪**(Managed Stripping Level=High)减包体加载快,配 `[Preserve]`/link.xml 保反射用到的类型。
- 密封类(`sealed`)帮助 IL2CPP 去虚拟化;避免热路径接口调用/虚调用(无法内联)。
- 泛型值类型实参会生成特化代码(快),引用类型共享代码(略慢)——热路径泛型优先值类型约束。
