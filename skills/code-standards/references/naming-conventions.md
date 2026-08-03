# 命名与风格:五语言驼峰细则速查

命名的唯一目的是**让读者不点进定义就知道它是什么、什么单位、往哪个方向**。格式(大小写)交给下表一次定死,剩下的功夫全花在语义上。

## §1 四语言大小写速查表

大驼峰 = PascalCase(`PlayerState`),小驼峰 = camelCase(`playerState`),全大写蛇形 = UPPER_SNAKE(`MAX_RETRY`)。

| 元素 | C# | Go | C++ [默认] | Java |
|------|-----|-----|------|------|
| 类型(类/结构/枚举/接口) | 大驼峰;接口加 `I` 前缀(`IDamageable`) | 大驼峰(导出)/小驼峰(包内);接口惯用 `-er` 后缀(`Reader`) | 大驼峰 | 大驼峰;接口不加前缀 |
| 方法/函数 | 大驼峰 | 大驼峰(导出)/小驼峰(包内) | 小驼峰(成员与自由函数统一) | 小驼峰 |
| 局部变量/参数 | 小驼峰 | 小驼峰,短作用域可极短(`i`,`ok`,`ctx`) | 小驼峰 | 小驼峰 |
| 私有字段 | `_` + 小驼峰(`_hpCurrent`);Unity 序列化字段项目常用 `m_` 或裸小驼峰,跟项目 | 小驼峰 | `_` 后缀或 `m` 前缀,跟项目定一种 | 小驼峰 |
| 公共字段/属性 | 大驼峰(属性);公共可变字段本身违规,见 cohesion | 大驼峰(导出即公共) | 小驼峰;能封装就别公共 | 小驼峰 + getter/setter |
| 常量 | 大驼峰(`MaxRetryCount`)或跟项目 UPPER_SNAKE | 大/小驼峰(Go 不用 UPPER_SNAKE) | `kMaxRetry`(k 前缀)或 UPPER_SNAKE,跟项目 | UPPER_SNAKE |
| 枚举成员 | 大驼峰 | 类型前缀+大驼峰(`ColorRed`)或 iota 组 | `kPascal` 或 UPPER_SNAKE | UPPER_SNAKE |
| 泛型参数 | `T` 或 `T` 前缀语义名(`TState`) | 小写单词或单字母(1.18+) | `T`/语义大驼峰 | 单大写字母(`T`,`K`,`V`) |
| 文件名 | 大驼峰=主类型名,一文件一主类型 | 全小写蛇形(`rate_limit.go`) | 跟项目(小写蛇形常见) | 大驼峰=公共类名 |
| 包/命名空间/模块 | 大驼峰命名空间 | **全小写单词,禁下划线禁驼峰**(`ratelimit`) | 小写命名空间 | 全小写点分 |
| 宏(仅 C++) | — | — | UPPER_SNAKE,且能不用宏就不用 | — |

**[铁律] 同一仓库同一元素只允许一种写法**。表格是无项目约定时的默认;项目已有约定(尤其 C++ 和 Unity 序列化字段)以项目为准,但必须全仓一致。

### §1.1 Lua 速查(游戏脚本/热更场景,[默认] 驼峰系)

Lua 无强制社区大小写标准(标准库全小写,开源库 snake_case 居多),游戏团队普遍走驼峰系以与宿主 C# 对齐——无项目约定时按下表:

| 元素 | 写法 | 示例 |
|------|------|------|
| "类"/模块表 | 大驼峰,文件名 == 模块名 | `BattleUnit.lua` → `local BattleUnit = {}` |
| 模块内函数/方法 | 小驼峰;公开方法用 `:` 定义,静态用 `.` | `function BattleUnit:takeDamage(dmg)` |
| 局部变量/参数 | 小驼峰 | `local hpCurrent` |
| 私有约定 | `_` 前缀(Lua 无真私有,前缀即契约,外部访问打回) | `self._stateMap` |
| 常量 | UPPER_SNAKE,集中在模块头部或 Const 表 | `local MAX_RETRY = 3` |
| 全局 | **禁新增全局**;确需全局入口的白名单大驼峰,其余一律 `local` | 见 language-hard-rules Lua 节 |
| 事件/协议名 | 与 C#/服务器侧字面一致,不换风格 | 跨语言符号以定义方为准 |

- **[铁律] 每个文件头 `local` 化用到的库函数**(`local ipairs = ipairs` 等按项目惯例)前,先确认项目是否已有统一头模板,有就用模板。
- 布尔/函数语义、单位入名、禁无信息词等 §2 全部规则对 Lua 同样生效。

## §2 语义规则(比大小写重要十倍)

1. **[铁律] 名字含单位与坐标系**:`timeoutMs`/`delaySec`、`speedMetersPerSec`、`posWorld`/`posLocal`、`sizeBytes`。历史上大量线上事故是"毫秒当秒传"——单位进名字,类型系统之外的最后防线。
2. **[铁律] 布尔名读作疑问句且语义为正**:`isReady`/`hasLoaded`/`canAttack`;禁双重否定(`notDisabled`)。函数返回布尔同理(`IsAlive()` 不叫 `CheckAlive()`——`Check` 不知道返回什么)。
3. **[铁律] 函数名 = 动词 + 宾语,且诚实**:`LoadConfig()` 就不许顺手改全局状态;有副作用要在名字里体现(`LoadAndCacheConfig`)。取值无副作用用名词/Get,昂贵操作禁伪装成属性(C# 属性内做 IO 是评审打回项)。
4. **[默认] 对称词配对用**:`Open/Close`、`Begin/End`、`Acquire/Release`、`Push/Pop`、`Add/Remove`——不许 `Open/Destroy` 混搭,配对不对称说明生命周期设计有问题。
5. **[默认] 禁无信息词**:`data`、`info`、`manager`、`util`、`helper`、`process()`、`handle()`、`doStuff()`。`Manager` 泛滥 = 职责没想清,先回 cohesion §1 拆职责再命名。允许的例外:领域惯用语(如 Unity 的 `GameManager` 若项目已成惯例)。
6. **[默认] 缩写规则**:全仓统一的领域缩写白名单(如 `HP`、`CD`、`UI`、`Id`)可用;两个字母以上的缩写在驼峰中只首字母大写(`HttpClient` 不是 `HTTPClient`,Go 例外:Go 惯例 `HTTPClient`/`ID` 全大写,跟 Go 官方风格)。私造缩写(`calcDmgMul`)打回,写全 `CalcDamageMultiplier`。
7. **[默认] 作用域越大名字越长**:循环变量 `i` 合法;跨文件的导出符号必须自解释;全局常量把上下文写全(`BattleMaxUnitCount` 而非 `MaxCount`)。
8. **[默认] 集合名用复数或量词**:`players`、`pendingTaskQueue`;`playerList` 这种"类型入名"仅在同时存在 `playerSet`/`playerMap` 需区分时用。
9. **[默认] 名字不记历史**:`NewLoginPanelV2Final` 打回;版本与新旧交给 git,当前代码里只有"现在正确的那一个名字"。被替代的旧实现要么删除要么进 `Legacy` 命名空间/目录隔离。

## §3 高频判例(评审直接引用)

| 反例 | 判 | 修 |
|------|-----|-----|
| `float delay = 3;` | 单位缺失 | `float delaySec = 3f;` 或 TimeSpan/Duration 类型 |
| `bool flag`, `int temp` | 无信息 | 写它真正代表的状态:`bool isReconnecting` |
| `GetPlayer()` 内部会创建玩家 | 名不副实 | `GetOrCreatePlayer()` |
| `Update2()`, `NewUpdate()` | 历史入名 | 删旧留一个 `Update()` |
| `ProcessData(Data data)` | 双重无信息 | 按真实语义:`ApplyRewardDrop(RewardDrop drop)` |
| C# `public int hp;` | 大小写+封装双违规 | `public int Hp { get; private set; }` 或私有 `_hp` |
| Go 包名 `myUtils` | 包名驼峰+util | 按职责拆成 `retry`、`clock` 等小写包 |
| C++ 成员 `int count` 与局部 `count` 同名遮蔽 | 遮蔽 | 成员统一 `count_`,开 `-Wshadow` |
| Java 常量 `maxRetry` | 常量小驼峰 | `MAX_RETRY`,且挪到语义归属的类里 |

## §4 风格条款(formatter 之外的部分)

- **[铁律] 全仓强制 formatter**:`dotnet format`(或 IDE + .editorconfig)、`gofmt`/`goimports`、`clang-format`、`spotless/google-java-format`。格式争论一律终结于工具配置,评审不讨论空格。
- **[默认] 声明就近初始化**,变量在首次使用处附近声明;C++ 一律直接初始化,禁"先声明后赋值"的裸变量。
- **[默认] 早退优先**:卫语句在函数头部把非法/边界情况 return 掉,主逻辑保持零缩进层级增长;`else` 后接 `return` 的 `else` 删掉。
- **[默认] 一行一件事**:禁逗号表达式串多个副作用、禁嵌套三元;链式调用每步有名字可读(LINQ/Stream 热路径本身受限,见 language-hard-rules)。
