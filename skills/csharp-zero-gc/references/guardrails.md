# 0GC 防线:让清零成果不被日常提交蚕食

清零是一次性投入,防线是长期资产。三道防线由内到外:编写期(Analyzer)→ 提交期(CI 断言)→ 评审期(清单)。

## §1 编写期:Roslyn Analyzer 分级报警

- **Microsoft.Unity.Analyzers**(官方,随 VS/VSCode Unity 插件):UNT 系列规则含性能类(如 UNT0028 用 NonAlloc 物理 API、UNT0022 SetPositionAndRotation、字符串 tag 比较等),全项目开启。
- **堆分配分析器**(Heap Allocation Analyzer / ClrHeapAllocationAnalyzer 系):在 IDE 里给每处隐式分配画波浪线——HAA 系列规则覆盖:闭包捕获、params 数组、装箱、枚举器装箱、隐式字符串转换、new 引用类型。这是"看得见分配"的最重要工具。
- **分级策略(EditorConfig 按目录)**:热路径程序集/目录(战斗、核心循环)把分配类规则设 **error**(编不过),普通玩法代码设 warning,编辑器/工具代码 none——0GC 纪律只压给承诺了 0GC 的代码,避免全员反感导致规则被整体关掉。

```ini
# 热路径目录 .editorconfig 示例(规则 ID 以所装分析器实际文档为准)
[*.cs]
dotnet_diagnostic.HAA0301.severity = error   # 闭包捕获
dotnet_diagnostic.HAA0101.severity = error   # params 隐式数组
dotnet_diagnostic.HAA0601.severity = error   # 值类型装箱
```

## §2 提交期:CI 分配断言(防回归的核心)

**EditMode 单测模板——纯逻辑函数的分配断言**:

```csharp
[Test]
public void BattleTick_ZeroAlloc()
{
    var sim = BattleSimFixture.Create();
    sim.Tick(0.033f);                                   // 预热:首帧允许惰性初始化分配
    long before = GC.GetAllocatedBytesForCurrentThread();
    for (int i = 0; i < 100; i++) sim.Tick(0.033f);
    long delta = GC.GetAllocatedBytesForCurrentThread() - before;
    Assert.AreEqual(0, delta, $"BattleTick 产生了 {delta}B 分配");
}
```

**PlayMode / Performance Testing 断言——整帧级**:

```csharp
[UnityTest, Performance]
public IEnumerator MainLoop_ZeroAlloc()
{
    yield return LoadBattleSceneAndWarmup();            // 预热若干帧,池灌满
    using (Measure.Scope("MainLoop"))
    {
        // com.unity.test-framework.performance 的 GC() 采样,断言 GC.Alloc SampleGroup == 0
    }
}
// 或朴素版:记录 GC.CollectionCount(0),跑 600 帧,断言未增加
```

纪律:
- **预热后再计数**(首帧惰性初始化的一次性分配是允许的,别让它把断言弄成红噪声)。
- 每个承诺 L2/L3 的系统**至少一条分配断言**,新系统合入时同步交断言——这是 SKILL.md 输出规范第 3 条的落点。
- 断言测试要跑在 **IL2CPP CI 目标**上至少每日一次(Mono 与 IL2CPP 的分配行为偶有差异,如某些泛型/枚举器路径)。
- 阈值断言(如 ≤64B)只作为过渡期妥协,必须带 TODO 和到期日,否则阈值会一路涨回去。

## §3 评审期:PR 清单(热路径改动逐条过)

1. 有没有新的 `new`(对象/数组/集合)进热路径?走的哪级 buffer/池?
2. lambda 有没有捕获?(要求 `static` lambda 或显式 state 传参)
3. 有没有 LINQ / `foreach` 接口类型 / `params` 调用?
4. 字符串:有没有拼接/插值/ToString?日志有没有 `[Conditional]`?
5. 装箱:值类型有没有走 object/接口/非泛型 API?枚举有没有当字典键(老运行时)?
6. 池对象归还路径全覆盖了吗?异常路径(try/finally)也还吗?引用字段清了吗?
7. async 新增点:大概率同步完成吗?用的 UniTask/Awaitable 还是 Task?
8. 事件订阅:有没有运行期 `+=` 匿名方法?退订对称吗?
9. 第三方调用:这个 SDK 函数在 Profiler 里干净吗(查过一次就够,记录在案)?
10. 防线:本改动对应的分配断言/Analyzer 覆盖在哪?

## §4 运行期兜底:线上水位监控

- 帧分配采样:Development/内测构建里用 `ProfilerRecorder("GC.Alloc")` 或 `GC.GetAllocatedBytesForCurrentThread` 差值按场景聚合上报——0GC 承诺在真实玩家路径上是否成立,靠这个闭环(接 wetest-bugly-fieldops.md 的线上体系)。
- GC 关闭窗口(L3)必须配**内存水位保险丝**:超水位强制恢复 GC 并上报事件——宁可掉一次帧,不可 OOM 闪退。
- 每版本对比:分配断言数量、Profiler Top20 分配点、Mono 峰值三条曲线进版本健康看板——0GC 是持续状态,不是里程碑。
