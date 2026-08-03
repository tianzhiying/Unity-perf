# 零分配架构模式库(结构性替换,治反弹)

逐点修分配会随新代码反弹;把高频形态固化成下面这些**全项目统一的模式**,新代码自然长在零分配轨道上。

## §1 池族:统一入口 + 泄漏防护

全项目只允许一套池 API(自建静态门面包住各类池),禁止散装 new:

```csharp
public static class Pools
{
    // GameObject 池:UnityEngine.Pool.ObjectPool<T>,加载期用 InstantiateAsync 批量预热
    // 集合池:ListPool<T>/DictionaryPool<K,V>/HashSetPool<T>(官方,using 归还)
    // 字节池:ArrayPool<byte>.Shared(网络/IO)
    // 自定义结构池:环形缓冲(固定容量,覆盖写,免归还——适合帧级临时数据)
}
```

铁律(每条都是踩过坑的):
- **上限必设**:`maxSize` 防峰值把池撑成常驻内存炸弹;超限直接销毁而不是入池。
- **归还清引用**:Release 回调里把对象的引用字段置 null,否则池扣住旧对象图 = 托管泄漏(Memory Profiler 里表现为"池持有一切")。
- **泄漏计数**:Debug 构建下统计 Get/Release 差值,场景切换时断言归零——漏还的池对象是最难查的"慢性泄漏"。
- **预热在加载期**:运行期首次 Get 触发的 new 会打破 0B 承诺;加载屏把预估峰值数量灌满。

## §2 三级 Buffer 策略(临时内存的统一答案)

按大小与生命周期三分,写成全项目 helper,代码里不再出现裸 `new T[]`:

| 级 | 手段 | 适用 | 注意 |
|----|------|------|------|
| 1 | `stackalloc`(Span) | ≤512B、当前栈帧内用完 | 别放循环里反复大额 stackalloc;async 方法用不了 → 同步核心提出去 |
| 2 | `ArrayPool<T>.Shared` 租还 / 集合池 | KB~MB 级、跨几帧 | 租出的数组长度 ≥ 请求值,用 Span 切到实际长度;finally 必还 |
| 3 | 预分配常驻 + 复用 | 大且生命周期长(帧缓冲、路径点、网格数据) | 配 double buffer 防读写撕裂(见 §6) |

```csharp
// 模板:对外 API 一律收 Span,内部按级选存储
public static int ParsePacket(ReadOnlySpan<byte> data, ref PacketBuffer outBuf) { … }
```

## §3 零分配事件与回调

C# `event`/`Action` 组播每次 `+=`/`-=` 都分配新委托数组,lambda 捕获再加闭包——事件密集的游戏代码是分配大户。替换模式按场景选:

```csharp
// A. 接口回调 + 预分配列表(最通用):
public interface IDamageListener { void OnDamage(in DamageEvent e); }
// 订阅方实现接口,总线持有 List<IDamageListener>(池化);struct 事件用 in 传参零拷贝
// 广播:for 循环直调接口 —— 无委托、无装箱、退订用倒序遍历或延迟移除

// B. struct 消息 + 泛型静态通道(类型即路由,查表都省了):
public static class Channel<T> where T : struct {
    static readonly List<IChannelListener<T>> listeners = new(64);
    public static void Publish(in T msg) { for (int i = 0; i < listeners.Count; i++) listeners[i].On(in msg); }
}

// C. 必须用委托时:缓存成字段,一次分配终身复用;
//    捕获需求改成 (target, state) 显式参数 —— 静态 lambda + 泛型 state 免闭包:
RunDeferred(static (self, dmg) => self.Apply(dmg), this, damage);

// D. 帧同步/重系统:环形命令队列 —— struct 命令写入 ring buffer,消费端 switch 分发,
//    整条链路零对象;天然可录制回放(帧同步刚需)
```

## §4 字符串体系(0GC 最大的单一来源)

分层解决,目标:**运行期不产生任何新 string**:

1. **不变文本**:全部预生成(配置表/本地化表加载期实例化一次)。
2. **数字文本**:启动期生成 `string[] numberCache = ["0".."9999"]` 一类缓存表(伤害/金币/倒计时直接查表);超范围走 TMP `SetText("{0}", n)` 内置格式化或 `char[]` + `SetCharArray`。
3. **组合文本**(名字+等级等):模板 + ZString 拼进池化 buffer;UI 侧配脏检查(值没变不重建)。
4. **日志**:Release 热路径日志必须编译期剔除(`[Conditional("DEBUG")]`),否则字符串插值在 Release 照样分配——`if (log) Log($"{x}")` 不够,插值在判断前就执行。
5. **字符串比较/键**:热路径 string 键一律 ID 化(启动期 hash/查表转 int);协议字段名禁止运行期字符串匹配。

## §5 序列化与网络包(全 Span 链路)

- 收包:`ReadOnlySpan<byte>` 切片直读(`BinaryPrimitives.ReadInt32LittleEndian` 族),结构化数据 `MemoryMarshal.Cast/Read` 直接映射 struct——**零拷贝零解析**;发包:`IBufferWriter<byte>`/池化 buffer 直写。
- 不想手写读写器 → MemoryPack(零编码,见 libraries.md);**热路径禁 JSON/反射式序列化**(每次解析都是分配风暴);配置表用二进制格式加载期一次解入 struct 数组。
- 粘包缓冲、重发队列全部环形缓冲;`byte[]` 只在池里存在。

## §6 帧数据结构(L3 级的骨架)

- **Double buffer**:上一帧结果读、当前帧写,交换引用零拷贝零分配;解决"边遍历边修改"催生的临时集合。
- **SoA struct 数组 + 世代 ID**:实体引用用 `(index, generation)` 替代对象引用——免生命周期纠缠(悬空引用变 ID 失效),数据连续可进 Job/Burst(unity-performance 五·二节 L2 布局收益同源)。
- **NativeArray/NativeList 复用**:与 Job 交界的数据用 Persistent 分配一次,Clear 复用;TempJob 严格 4 帧内 Dispose。
- **异步**:async 方法只有真正挂起(await 未完成任务)才分配状态机箱——同步完成路径配 `ValueTask`/UniTask 是零分配;规则:热路径 async 必须大概率同步完成,否则改轮询/回调。

## §7 扫尾:清完自己后还有尖刺

- **第三方 SDK 分配**:Profiler 圈出后隔离——降调用频率、结果缓存、挪到加载期;选型期就把"热路径零分配"列为 SDK 准入条件。
- **主动 GC 窗口**:分配已压到极低后,在加载屏/结算/暂停主动 `GC.Collect()` 清账;L3 场景 `GarbageCollector.GCMode = Disabled` 进战斗、出战斗恢复 + 收集,配内存水位监控做保险丝(超水位强制恢复 GC)。
- **验收**:压测 N 分钟 `GC.CollectionCount(0)` 增量为 0(或仅出现在预期窗口);内存曲线平稳不爬坡。
