# 语言专属硬规则(C#/Unity · Go · C++ · Java · Lua)

通用四支柱之外,每种语言各有"违反必出事"的硬规则。本文只收硬规则与热路径纪律,不是语言教程。

## §1 C# / Unity

**0GC 条款(日常写码版,系统性治理切 csharp-zero-gc 技能)**:

1. **[铁律] 热路径(Update/战斗/UI 刷新/网络收发)帧内 GC Alloc = 0B**。五大分配源默认排查:字符串拼接、LINQ、闭包捕获(要求 static lambda 或显式 state)、临时集合(走三级 buffer:`stackalloc` ≤512B → ArrayPool/ListPool → 常驻预分配)、装箱(接口收 struct、枚举当字典键、`params`)。
2. **[铁律] struct 传参**:>16B 的 struct 用 `in` 传;热路径接口调用 struct 走泛型约束(`where T : IEffect`)不走接口参数(装箱)。
3. **[铁律] Unity API 纪律**:循环外缓存 `GetComponent`/`Camera.main`;物理用 NonAlloc 系;`tag` 比较用 `CompareTag`;禁热路径 `Find`/`SendMessage`;协程 `yield` 对象缓存复用,新代码优先 UniTask/Awaitable。
4. **[默认] 属性只做 O(1) 无副作用取值**;有 IO/计算的改方法名(`Load…`/`Calc…`)。
5. **[默认] `readonly struct` + `readonly` 字段默认写法**;可变 struct 禁作为字典值/属性返回(拷贝语义坑)。
6. **[默认] 异常只用于异常**:预期内失败(找不到/校验不过)走 `bool TryXxx(out)` 或 Result 型返回;热路径 try/catch 可以有,throw 不许有。
7. **事件/委托订阅必须成对退订**(Unity 里 OnEnable/OnDisable 对称),否则泄漏 + 幽灵回调;`async void` 只允许出现在事件处理器,其余一律 `async UniTask/Task`。

## §2 Go

1. **[铁律] error 逐个处理**:`_ =` 丢弃 error 必须带注释说明为何安全;`errors.Is/As` 判定,错误包装用 `fmt.Errorf("ctx: %w", err)` 保链;禁用 panic 做业务控制流(panic 只留给不可恢复的编程错误,边界统一 recover 记日志)。
2. **[铁律] goroutine 有主人**:每个 `go` 出去的协程必须能回答"谁等它结束、怎么通知它退出"(`context` 取消 + `WaitGroup`/`errgroup`);裸 `go func(){}()` 无退出机制 = 泄漏,打回。
3. **[铁律] 共享数据要么走 channel 转移所有权,要么锁住**;map 并发读写直接 panic——高读低写用 `sync.RWMutex`,分片降争用;`-race` 进 CI。
4. **[默认] 热路径控逃逸**:高 QPS 路径返回值优先值类型/传入指针填充,避免返回新指针逃逸到堆;`sync.Pool` 复用请求级临时对象(buffer、编解码器);`pprof` allocs 是验收口径。
5. **[默认] 接口在使用方定义、保持小**(1-3 个方法);接受接口,返回具体类型。
6. **[默认] 切片陷阱防御**:函数保留传入切片时显式 copy(共享底层数组坑);`append` 结果必须接收;大数组切小片长期持有会栓住整块内存,copy 出来。
7. defer 释放紧跟获取写;循环内 defer 警惕堆积(函数级作用域)。

## §3 C++

1. **[铁律] 所有权显式**:资源一律 RAII;`unique_ptr` 默认,`shared_ptr` 只在真共享所有权时用(且热路径禁按值拷贝——原子引用计数);**裸 `new/delete` 在业务代码零容忍**,裸指针只表达"借用、不拥有"。
2. **[铁律] 热路径零堆分配**:预分配 + `reserve` + 对象池/arena(帧分配器:帧初 reset、帧内 bump 指针分配、禁个别释放);容器复用 `clear()` 不重建。
3. **[铁律] 生命周期红线**:`string_view`/`span`/迭代器/引用不得指向可能改容量的容器或已亡临时;返回引用的函数要能一句话证明被引对象活得更久。
4. **[默认] 值语义优先 + 移动**:传参只读用 `const&`(小对象按值),接管所有权按值收 + `std::move`;实现移动构造的类型遵守 rule of five/zero。
5. **[默认] const 正确性全量**:成员函数能 const 就 const;`constexpr` 能编译期算的编译期算。
6. **[默认] 编译期防线**:`-Wall -Wextra -Werror -Wshadow`;`clang-tidy` 进 CI;越界高危区用 `at()`/断言,Debug 开 sanitizer(ASan/UBSan)跑测试。
7. 虚函数在百万级热循环内改具体类型分派/CRTP(patterns §3 热路径豁免);头文件用前置声明减编译耦合,但循环依赖要真拆(cohesion §2)。

## §4 Java

1. **[铁律] 热路径避开自动装箱**:`List<Integer>`/`Map<Long,V>` 在高频路径改原始类型数组或原始类型集合库(fastutil/Eclipse Collections);拆装箱在循环里是隐形分配大户。
2. **[铁律] 可变共享状态并发纪律**:优先不可变(record/final 字段);共享容器用 `java.util.concurrent` 系,禁裸 HashMap 并发;锁的粒度与顺序文档化,禁嵌套锁无序获取。
3. **[默认] GC 治理思路与 C# 同构**:高频临时对象(请求上下文、编解码 buffer)池化/ThreadLocal 复用;字符串循环拼接用复用的 `StringBuilder(cap)`;Stream 链禁入热路径(用 for),低频代码随意;验收看 GC 日志/JFR 分配剖析,不靠感觉。
4. **[默认] 资源 try-with-resources 全覆盖**;异常分层:受检异常在边界转运行时+上下文,禁空 catch,禁用异常做控制流。
5. **[默认] 集合初始化给容量**;`equals/hashCode` 成对且用不可变字段;作为 HashMap 键的对象字段禁再改。
6. API 面纪律:返回集合不可变包装或拷贝,禁把内部集合裸交出去(防外部改内脏)。

## §5 Lua(游戏脚本/热更,LuaJIT/xlua 场景)

1. **[铁律] 禁新增全局变量**:一律 `local`;模块用 `local M = {} … return M` 收口;项目应启用全局访问检查(strict.lua / `_ENV` 元表拦截),拼写错变量名静默成全局是 Lua 第一大坑。
2. **[铁律] 帧内零新建**:Lua 也有 GC——热路径(每帧回调、战斗逻辑)禁新建 table/闭包/字符串:table 池化或复用(`table.clear`/手动清字段);回调闭包在初始化期创建一次持有引用,禁在 Update 里现写匿名函数;字符串拼接用 `table.concat` 或 `string.format` 一次成型,禁循环 `..`。
3. **[铁律] 跨语言桥接(xlua/tolua ↔ C#)是天价调用**:热路径禁每帧多次跨界——批量打包一次传;跨界传 table/字符串有编组成本,高频数据走数值参数或共享 buffer;C# 侧回调 Lua 与 Lua 调 C# 的委托/函数引用缓存复用,禁每次现取。
4. **[默认] 数组遍历用数值 for 或 `ipairs`**,禁对数组用 `pairs`(顺序不保证且 LuaJIT 无法编译 `pairs` 热循环);数组保持下标连续无空洞(置 nil 打洞会把长度运算与遍历同时搞坏——用 swap-remove 或标记法)。
5. **[默认] 频繁访问的库函数/表字段提升为 local**(`local sqrt = math.sqrt`),热循环内的多级点查(`a.b.c.d`)提出循环。
6. **[默认] 热更纪律**:可热更模块禁在 load 期把函数引用复制给别人长期持有(热更后旧引用不更新)——跨模块调用走 `M.func()` 表查形式;模块级状态与逻辑分离,热更只换逻辑表,状态表保留迁移。
7. 错误处理:边界(网络回调、UI 事件入口)统一 `pcall`/`xpcall`+traceback 上报,内层逻辑不层层 pcall(吞错 + 分配);`error` 带上下文字符串在冷路径预制。

## §6 跨语言协作条款(客户端 C#/Lua ↔ 服务器 Go/C++/Java)

1. **协议是唯一契约**:字段命名、单位、取值范围以协议定义为准,各端生成/映射,禁手抄字段;协议变更走"新增字段 + 版本容忍",禁改旧字段语义(cohesion §3)。
2. **时间统一毫秒 UTC 时间戳整数**过协议;显示时区只在表现层换算。
3. **金额/资源数量用整数最小单位**(分/铜板),禁浮点过协议;随机种子、逻辑帧号等确定性数据用整型。
4. 各端错误码共享一张表(生成物),禁魔法数字错误码散落。
