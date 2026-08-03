# UGUI / TextMeshPro 专项优化

UI 卡顿的根源几乎只有一个:**Canvas 重建(rebuild)**。任何一个 Graphic 变脏(位置/尺寸/颜色/文本/enable 变化),它所在的整个 Canvas 就要重新合并网格。Profiler 里的铁证:`Canvas.SendWillRenderCanvases`(布局+顶点重建)和 `Canvas.BuildBatch`(合批)耗时高。

## 一、Canvas 拆分(第一原则)

**按"变化频率"拆 Canvas,把动的和静的隔离**:

```
HUD Canvas(静态框架:底图、边框 — 几乎不变)
├─ 子 Canvas:血条/蓝条(每帧变)
├─ 子 Canvas:飘字/伤害数字(高频生灭)
└─ 子 Canvas:小地图(定频变)
```

- 嵌套 Canvas 会切断变脏传播:子 Canvas 内变化不再触发父 Canvas 重建。
- 不要走极端:每个 Canvas 是一次独立合批/绘制,拆太碎 DrawCall 反涨。经验:按变化频率分 2-4 层。
- **隐藏 UI 用 `canvas.enabled = false` 或 CanvasGroup.alpha=0(+ blocksRaycasts=false),不要 SetActive(false)**:SetActive 重新激活时触发整棵重建 + Awake/OnEnable,是"开界面卡一下"的主因之一。彻底不用的界面才 SetActive/销毁。

## 二、重建触发源清单(逐条排查)

| 触发源 | 说明 | 修法 |
|--------|------|------|
| 每帧改 Text/Image | 变脏→整 Canvas 重建 | 脏检查:值没变不写(`if (v==_last) return;`) |
| 用动画/代码每帧动 UI 元素位置 | Transform 变化触发布局 | 动的元素隔离到子 Canvas;纯位移动画尽量动整个 Canvas 的 RectTransform |
| Layout Group(V/H/Grid)+ ContentSizeFitter | 任何子元素变化引发整组布局重算,嵌套时代价指数级 | 运行时界面禁用布局组件:摆好后 disable,或做界面时就写死锚点;动态列表自己算坐标 |
| `LayoutRebuilder.ForceRebuildLayoutImmediate` 滥用 | 强制同步重建 | 只在真正需要的一帧调用一次 |
| 每帧 `SetActive` 切换元素 | 重建+生命周期回调 | 改 `enabled`/alpha/scale=0 |
| 运行时 `SetParent` 换父提层级/挪容器(比牌高亮、结算演出把头像挂到顶层再挂回) | 新旧**两棵**子树的 Canvas 都置脏级联重建,且常发生在特效最重的结算帧;逐人串行演出 = 每人两次全量 rebuild | 子 Canvas `overrideSorting + sortingOrder` 原地提层;或只移动一个代理高亮框,不动元素本体层级 |
| 逐 Image 用透明色当"隐藏"语义(把 color 置 alpha=0/hideColor,大面积状态切换类元素尤甚) | 透明 Graphic 仍在注册表/Raycast 列表/重建参与(cullTransparentMesh 只省网格渲染不省这些);状态切换时照样置脏重建 | 隐藏语义改 `image.enabled = false`(组件级,无 OnEnable/OnDisable 生命周期链);仅需 tween 渐隐的元素才走 color/alpha;整组隐藏用 CanvasGroup |
| Animator 挂在 UI 上 | Animator 即使值不变也每帧写属性→每帧变脏 | UI 动画换 Tween 库(DOTween 等,只在动的时候写值) |

## 三、Raycast 与事件

- **默认关闭 Raycast Target**:Image/Text/RawImage 创建时默认勾选,而 95% 的元素不需要接收点击。全项目审计一遍(可写编辑器脚本批量关),GraphicRaycaster 遍历成本与勾选数量成正比。
- 装饰性整屏 UI 层加 `CanvasGroup.blocksRaycasts = false` 一刀切。
- 多余的 GraphicRaycaster 组件删掉(每个射线检测都遍历自己 Canvas 下所有 Raycast Target)。

## 四、滚动列表(背包/排行榜/聊天)

长列表**必须虚拟化(循环复用)**:只实例化可视区 + 缓冲的格子(~视口数+2 行),滚动时回收出屏格子改数据复用。直接铺几百个 cell = 打开卡死 + 内存爆炸 + 滚动重建风暴。
- 自研:监听 `ScrollRect.onValueChanged`,按 content 偏移算首个可见索引,搬运格子改锚点坐标。
- 现成:LoopScrollRect / EnhancedScroller / UGUI 之外的方案均可,关键是"复用"语义。
- 配合:格子内组件引用在获取时缓存(cell 上挂 View 脚本持有引用,禁止 `transform.Find` 每次找)。

## 五、TextMeshPro

- **零分配改文本**:`tmp.SetText("HP {0}/{1}", hp, maxHp)`(TMP 内置格式化,不产生 string);纯数字变化绝不 `"" + n`。
- 高频跳数字(伤害/金币滚动)可维护 `char[]` 用 `SetCharArray`,或加脏检查限频(每 0.1s 刷一次视觉上无差别)。
- 字体图集:动态字体(Dynamic)在生僻字多时反复重排图集造成卡顿——中文项目**常用字预烘焙静态图集 + fallback 动态字体**兜底;图集尺寸按需(4096 起步的中文图集内存可观,监控 Memory Profiler)。
- `enableWordWrapping`/`Auto Size` 有额外布局成本,列表格子里能关就关(Auto Size 二分搜索字号,尤其贵)。
- Outline/Underlay 等材质效果增加顶点/像素成本,大量小文本共享同一材质预设,避免逐文本改材质属性(会实例化材质,破合批)。

## 六、UI 渲染成本(GPU 侧)

- **Overdraw 是 UI 的 GPU 大头**:全屏半透明底图层层叠(伪模糊/暗角/遮罩)在移动端非常贵。用 Overdraw 视图检查;能用不透明就不透明;看不见的底层界面直接 `canvas.enabled=false` 而不是被盖着继续画。
- 空 Image 当点击区:用重写 `Rectangle`/空 Graphic(只参与 Raycast 不出顶点)方案,别铺透明 Image。
- `Mask` 组件基于模板缓冲,每个 Mask 两次 DrawCall 且打断合批;列表裁剪用 **RectMask2D**(纯 shader 裁剪,便宜)。
- UI 图集:同一界面的小图入同一 SpriteAtlas,减少纹理切换;九宫格(9-slice)代替大图拉伸。
- 相机空间 Canvas 比 Overlay 有额外矩阵成本;不需要 3D 混排就用 Screen Space - Overlay。

## 七、验收清单(UI 专项 Review 时逐条过)

1. Profiler 中 `Canvas.SendWillRenderCanvases` < 1ms(移动端)
2. 动态元素与静态框架不同 Canvas
3. 全项目 Raycast Target 勾选数 = 实际可交互元素数
4. 运行时无 enable 状态的 Layout Group / ContentSizeFitter
5. 长列表全部虚拟化
6. 文本更新全部走 SetText/脏检查,Profiler UI 部分 GC Alloc = 0
7. 隐藏界面 = canvas.enabled false,而非被盖住继续渲染
8. Mask → RectMask2D(除非确需不规则遮罩)
