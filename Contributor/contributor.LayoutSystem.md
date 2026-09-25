# 布局系统

> [← 返回索引](contributor.index.md)

---

> **视角**：本文写给需要修改测量/排列逻辑、脏标记传播或三种容器（StackPanel、Canvas、EntryRow）行为的贡献者与维护者。本文回答了一次重排从哪里触发到哪里结束、坐标怎么换算、改哪个方法会波及谁、哪些写法绝对禁止。

前置：[元素系统](contributor.ElementSystem.md)（`Element` 字段与 setter 定义在那里，dirty/setter/measure-arrange 机制以本文为权威）。

## 惰性布局流水线

布局系统要界定的是界面何时重新计算几何，规则是——**只有脏元素才重排**。一次完整的重排从状态变更开始，经 `markDirty()` 沿父链冒泡，最终由 `layout()` 收口执行测量与排列：

```
状态变更 → markDirty() → Element.layout() → measure() + arrange() + clearDirty()
```

这条链上有四个关键点，每一条都是后文不变量的来源。第一，`markDirty()` 沿父元素链向上冒泡，所以动一个孙子，它的所有祖先容器都会重新测量。第二，`layout()` 只在 `dirty == true` 时执行，干净的子树每帧被调用也只是空转一次比较。第三，链式 setter（`width()`、`height()`、`size()`、`margin()`、`visible()` 等）在赋值后自动调用 `markDirty()`——这是正常写代码就触发重排的原因。第四，也因此有了那条红线：**永远不要绕过 setter 直接写入 `width = ...`**——直接改字段不会置脏，祖先容器不会重新测量，界面就停在旧布局上。整个方法名是 `layout()`；源码里不存在 `layoutElement()` 这样的方法。

测量与排列的分工是：`measure()` 计算元素自身所需尺寸，`arrange()` 确定各子元素的摆放位置。`LayoutElement.layout()` 先执行自身的三步，再对每个子元素递归调用 `layout()`；脏标记沿父链冒泡，因此需要变更的元素都会重排，未标脏的子树不会重复计算。

## 坐标系统

同一个 `(x, y)` 有两个坐标空间，写错空间是布局 bug 的头号来源。**相对坐标** `x/y` 是元素相对其父元素左上角的位置，通过 `topLeft(x, y)` 或 `setPos(x, y)` 设置，`arrange()` 阶段安排的就是它。**绝对坐标** `getAbsoluteX()`/`getAbsoluteY()` 沿父元素链累加位置、并减去链上每个 `LayoutElement` 祖先的滚动偏移，渲染与碰撞检测用的都是绝对值。换算公式如下：

```
绝对 X = x + parent.x + grandparent.x + ... − Σ(链中 LayoutElement.scrollX)
```

（`scrollY` 同理作用于纵轴。）理解这个公式就能解释「父容器滚动后子元素命中区域跟着动」——因为 `isHit` 用的绝对坐标里扣掉了滚动量。

锚点定位由 `Element` 上的 `record UIPoint(int x, int y)` 支持，并附带 `tl()`、`tr()`、`bl()`、`br()`、`center()` 五个便捷方法（细节见 [元素系统](contributor.ElementSystem.md#uipoint-锚点定位)）；Canvas 的锚点摆放会消费它们。

## OverflowMode 与滚动

容器用 `OverflowMode` 决定子元素超出边界时怎么办。三种模式的行为与用途分别是：

| 模式 | 行为 |
|------|------|
| `VISIBLE` | 不裁剪，子元素可以溢出绘制 |
| `HIDDEN` | 用剪刀（scissor）裁剪，溢出部分既画不出也点不到 |
| `SCROLL` | 裁剪 + 平滑滚动 + 可选滚动条 |

裁剪的触发条件是「HIDDEN 或 SCROLL」二选一——StackPanel 在 `extractRenderState` 里用 `overflowMode == HIDDEN || overflowMode == SCROLL` 决定是否 `enableScissor`，命中侧的 `isMouseWithinClipBounds` 用同一条件保证被裁掉的区域不可命中。滚动要动起来还需要每帧推进：`Screen.tick()` 调 `InteractionManager.tick()`，后者对根树与覆盖层树全部节点调用 `tick()`（不看可见性），滚动插值就在各容器的 `tick()` 里完成（机制见 [元素系统](contributor.ElementSystem.md) 的滚动模型一节）。

## StackPanel：线性堆叠

StackPanel（221 行）把子元素沿主轴依次排开，是最常用的容器。下面的构建器覆盖了它几乎全部可调项：

```java
new StackPanel(Orientation.VERTICAL)
    .orientation(Orientation.HORIZONTAL)     // 主轴方向
    .direction(StackDirection.TOP_TO_BOTTOM) // LTR / RTL / BTT
    .spacing(8)                              // 子元素之间的间距
    .centered(true)                          // 交叉轴居中
    .autoWidth(true) / .autoHeight(true)     // 尺寸 = 内容总和
    .overflow(OverflowMode.SCROLL)           // 启用滚动
    .scrollbar(true, 0x40FFFFFF)            // 自定义滚动条颜色
    .bgColor(0x80000000)                     // 背景色 (0 = 无)
    .add(child);
```

测量时，StackPanel 沿主轴累加每个子元素的 margin、尺寸与 spacing 得到总长（首个子元素不计 spacing），交叉轴取子元素的最大值；启用 `autoWidth`/`autoHeight` 时该轴尺寸直接覆盖为内容总量，否则 `width <= 0` 的轴会取内容尺寸。排列时按 `direction` 决定正向或反向游走（`TOP_TO_LEFT`/`BOTTOM_TO_TOP` 对应反向），`centered(true)` 把子元素在交叉轴上居中。方向、间距、auto 系列与 `centered` 的 setter 都会 `markDirty`；`bgColor`/`scrollbar` 只影响观感、不触发重排。

滚动条宽 4 像素（`SB_W = 4`），长度按比例计算且最小 16 像素，悬停与拖拽时提亮颜色，仅在 `overflow == SCROLL` 且内容溢出时绘制。滚轮步进是每次 `±v × 20` 写入 `targetScrollX`/`targetScrollY` 并夹紧在合法范围，随后由 tick 插值追上。对照参考：ListView 的滚动条最小高为 20、滚轮步进为 `va × 30` 并带 120ms 缓动——两组取值刻意不同，改动时不要把它们对齐。

## Canvas：自由定位

Canvas（68 行）不做自动布局，`measure()` 为空实现，不替子元素计算尺寸；子元素的摆放位置由调用方通过 `add` 的参数给定，Canvas 按该坐标放置。四个 `add` 重载覆盖从最简到最精确的摆放方式：

```java
Canvas c = new Canvas(w, h);
c.add(child);                              // 放置在 (0,0)
c.add(child, x, y);                        // 指定坐标
c.add(child, Anchor.CENTER);               // 锚点定位
c.add(child, Anchor.BOTTOM_RIGHT, -8, -8); // 锚点 + 偏移（先 child.layout() 再换算）
```

锚点共 9 个位置：`TOP_LEFT / TOP_CENTER / TOP_RIGHT / CENTER_LEFT / CENTER / CENTER_RIGHT / BOTTOM_LEFT / BOTTOM_CENTER / BOTTOM_RIGHT`，带偏移的重载会先调用 `child.layout()` 取到尺寸，再按锚点换算出左上角坐标并 `setPos`。`visible(v)` 会把可见性传播给所有子元素；`measure()` 是空实现——Canvas 不会替你算尺寸，宽高要么构造时给、要么外层容器定。

有一处与 StackPanel 刻意不同：Canvas 的 `extractRenderState` 按**添加顺序**绘制子元素（后加的盖先加的），而不是像 `LayoutElement` 默认那样按 `zIndex` 排序。需要真正的浮在最上层时，请经 `overlays().push` 推入覆盖层，机制见 [覆盖层系统](contributor.OverlaySystem.md)。

## EntryRow：标签 + 控件行

EntryRow（41 行）是设置页最常见的「左标签、右控件」两列行。`left()` 与 `right()` 看似两个槽位，实现上都只是 `addChild`——真正的区分发生在 `arrange()`：children 索引 0 被当左列、索引 1 被当右列。所以它假定「先 left 后 right」的添加顺序，乱序添加会左右互换：

```java
new EntryRow(fullWidth, leftWidth)
    .left(labelElement)         // 左列（索引 0，标签）
    .right(controlWidget)       // 右列（索引 1，控件）
    .maxRightWidth(320);        // 覆盖最大右列宽度（默认 260）
```

两列的几何按下面两步算出。**测量**：行高取 `max(20, max(左列高, 右列高))`，即最矮不低于 20 像素。**排列**：左列贴左垂直居中；右列先算可用宽 `avail = leftWidth + (fullWidth − leftWidth − GAP)`（其中 `GAP = 8`），再把右列宽夹到 `w = min(min(右列固有宽, avail), maxRightW)`（`maxRightW` 默认 260），最后右对齐摆放——控件因此永远贴右、又不会宽到压过标签列。

## 不变量

- **永远不要绕过 setter 直接写入 `width = ...`**：`width`/`height`/`size`/`margin`/`visible` 等 setter 才调用 `markDirty()`，直接改字段会跳过脏标记、丢掉重排，父容器继续用旧几何摆放子元素。
- **重排只有一个入口**：`Element.layout()` 在 `dirty` 时执行 `measure() → arrange() → clearDirty()`；任何绕开它的手动重算都会与惰性机制冲突。源码没有 `layoutElement()` 方法。
- **脏标记必须沿父链冒泡**：`markDirty()` 置位自身后递归父级；截断冒泡会让祖先容器漏测，孙子变了而父容器不重排。
- **裁剪条件是 HIDDEN ∥ SCROLL**：渲染（StackPanel 的 `extractRenderState`）与命中（`isMouseWithinClipBounds`）共用它；只改一边会让「看不见但仍能点到」或反之的不一致。
- **EntryRow 按 children 索引分列**：0 为左、1 为右，依赖添加顺序；改 `left()`/`right()` 的实现或索引约定必须同步排列逻辑。

## 改动波及

- 改 `markDirty()` 或 `layout()` 的触发条件，三种容器与全部 15 个组件的重排时机一起变，元素侧的字段语义（[元素系统](contributor.ElementSystem.md)）也要跟着核对。
- 改 StackPanel 的测量/排列公式，会影响所有用它做表单与工具栏的界面；滚动步进（±v×20）与滚动条最小长（16）改动会单独波及滚动手感。
- 改坐标换算（`getAbsoluteX/Y` 的累加或滚动扣除），会同时影响渲染定位与 `isHit` 命中——命中链根在 [交互引擎](contributor.InteractionManager.md)。
- 改 EntryRow 的 `GAP`、`maxRightW` 默认值（260）或索引约定，会波及所有设置页的两列对齐。
- 改 `OverflowMode` 的裁剪语义，会波及 StackPanel 渲染、命中裁剪与 `Canvas` 上叠放的可滚动面板（两棵树的绘制顺序见 [根树与层级系统](contributor.RootTreeAndLayers.md)）。

## 相关文档

- [元素系统](contributor.ElementSystem.md) — `Element`/`LayoutElement` 基类、setter 与 pressFlags 的定义处。
- [交互引擎](contributor.InteractionManager.md) — 布局得到的几何如何进入碰撞检测与事件分发。
- [覆盖层系统](contributor.OverlaySystem.md) — 需要浮在布局之上的内容该走 `overlays().push` 而非 Canvas 叠放。
- [Developer: 动画](../Developer/developer.Animation.md) — Animator 可以驱动数值属性做补间；布局本身不提供动画 API，尺寸变化仍走脏标记重排。
- [Developer: 常见使用模式](../Developer/developer.QuickStart.md#常见使用模式) — 设置页、表单、可拖拽面板等整页布局范例。
- [Developer: 布局容器](../Developer/developer.Layout.md) — 只想在界面里摆放控件时的使用侧口径
