# 布局容器

> [← 返回索引](developer.index.md)
>
> **视角**：本文写给要组织界面结构的开发者——先弄清三个容器各自解决什么问题、什么时候用哪个，再看怎么搭、怎么算尺寸。本文回答了 StackPanel / Canvas / EntryRow 分别适合什么场景、OverflowMode 三档怎么选、EntryRow 的行高与右列宽度怎么定、StackPanel 开滚动后滚轮与裁剪的行为是什么。

前置：走完 [快速开始](developer.QuickStart.md)，读过 [核心概念](developer.CoreConcepts.md) 的元素层次与 setter 规则。

---

## 三个容器怎么选

框架提供三个布局容器，分别对应一类排布需求。**StackPanel** 把子元素沿一个方向依次排成一行或一列，子元素只需要给尺寸、不需要坐标——设置页分组、按钮行、表单列都用它。**Canvas** 在自己的边界内给子元素绝对坐标或九点锚点——浮动徽标、不规则摆位、装饰层用它。**EntryRow** 把一行拆成左右两列：左边放标签文字、右边放控件——任何"名称在左、控件在右"的设置行用它，行高与右列限宽由容器计算。

选型可以按一句话来：**线性排列用 StackPanel，自由定位用 Canvas，两列设置行用 EntryRow**；三者都是 `LayoutElement`，可以互相嵌套（例如 StackPanel 的一格里放一条 EntryRow）。容器内部的 measure/arrange 何时触发、如何向上冒泡，见 [布局系统](../Contributor/contributor.LayoutSystem.md)。

---

## StackPanel：线性排列

StackPanel 沿主轴依次摆放可见子元素：主轴方向由 `orientation` 决定，子元素间距由 `spacing` 决定，交叉轴上可选择居中。下面搭一个可滚动的纵向面板，装两个按钮和一个输入框——这是设置页最常见的骨架：

```java
StackPanel vstack = new StackPanel(Orientation.VERTICAL)
    .size(300, 400)
    .spacing(8)
    .bgColor(0x80000000)            // 半透明背景；0 表示不画
    .overflow(OverflowMode.SCROLL)  // 开滚动：裁剪 + 滚轮 + 平滑动画
    .scrollbar(true);               // 再显示右侧滚动条

vstack.add(new Button("First", 200, 24).font(font));
vstack.add(new Button("Second", 200, 24).font(font));
vstack.add(new TextBox(200, 20).placeholder("Enter text...").font(font));
```

面板定死 300×400 并开滚动，子元素只给宽高、由面板自上而下排队，间距 8px；文本组件要 `.font(font)` 才渲染（见 [核心概念](developer.CoreConcepts.md)）。常用属性一览：

| 方法 | 默认值 | 作用 |
|------|--------|------|
| `orientation(Orientation)` | 构造时指定 | 主轴方向（VERTICAL / HORIZONTAL） |
| `direction(StackDirection)` | 随 orientation（垂直为 TOP_TO_BOTTOM） | 正向 / 反向排队 |
| `spacing(int)` | `0` | 子元素之间的间距 |
| `centered(boolean)` | `false` | 子元素在交叉轴上居中 |
| `autoWidth(boolean)` / `autoHeight(boolean)` | `false` | 尺寸改为随内容总和 |
| `bgColor(int)` | `0x80000000` | 背景色（0 = 不画） |
| `scrollbar(boolean)` | `false` | `overflow=SCROLL` 时显示滚动条 |

### 滚动与裁剪的行为

开滚动（`OverflowMode.SCROLL`）之后 StackPanel 接管三件事。**滚轮**：每格滚动把目标滚动量推进 20 像素（`targetScroll ∓ v×20`，夹在 0 到可滚上限之间），实际显示位置由 `tick()` 里的弹簧插值逐渐追上目标——所以滚轮手感是缓动的，而 `tick()` 断了滚轮就完全不动（Screen 必须转 `interactionManager.tick()`，见 [快速开始](developer.QuickStart.md)）。**裁剪**：`overflow` 为 `HIDDEN` 或 `SCROLL` 时容器开剪刀把绘制裁进自己边界，被裁掉的部分既看不见也点不中；`VISIBLE` 不裁，子元素可以画出容器外。**滚动条**：宽 4px、最短 16px，悬停变亮、可拖拽，仅在 `SCROLL` 且内容溢出时出现。

---

## Canvas：自由定位

Canvas 不排队——每个子元素用坐标或锚点落位，适合角落徽标、重叠装饰与不规则布局。下面分别演示三种落位方式：

```java
Canvas canvas = new Canvas(400, 300);

canvas.add(new Button("Top-Left", 100, 24), 10, 10);                          // 指定坐标
canvas.add(new Button("Center", 100, 24), Anchor.CENTER);                     // 锚点居中
canvas.add(new Button("Bottom-Right", 100, 24), Anchor.BOTTOM_RIGHT, -10, -10); // 锚点 + 偏移
```

第一个孩子钉在 (10,10)；第二个按锚点居中；第三个贴右下角再往内收 10px。可用锚点共九个：`TOP_LEFT`、`TOP_CENTER`、`TOP_RIGHT`、`CENTER_LEFT`、`CENTER`、`CENTER_RIGHT`、`BOTTOM_LEFT`、`BOTTOM_CENTER`、`BOTTOM_RIGHT`。`canvas.show()` / `canvas.hide()` 会递归切换所有子元素的可见性。

---

## EntryRow：标签 + 控件行

EntryRow 是设置页的标准一行：先 `.left(...)` 放标签，再 `.right(...)` 放控件。注意 `left` / `right` 在实现上都只是 `addChild`——**列的归属由添加顺序决定**：第 1 个孩子是左列、第 2 个是右列，所以务必先 left 后 right，调反了两列会互换。下面造一行"分辨率"设置项：

```java
EntryRow row = new EntryRow(300, 120)       // 整行宽 300，左列占位宽 120
    .left(new Text("Resolution", 120))      // Text 配方与 font 说明见 [核心概念](developer.CoreConcepts.md)
    .right(new SelectDropdown(160)
        .options("1920x1080", "2560x1440", "3840x2160")
        .selected(0)
        .onChanged(i -> changeResolution(i)))
    .maxRightWidth(260);                    // 覆盖右列宽度上限（默认即 260）
```

左列是一行静态文字（用核心概念里的 `Text`，它自带字体回退）；右列是下拉框；`maxRightWidth(260)` 与默认值相同，仅作示例——想放宽右列上限就传更大的数。

### 行高与右列宽度怎么算

先用中文把规则说清楚。**行高**取三者最大：保底 20 像素、左列高度、右列高度——行永远装得下两列里更高的那个，也永远不低于 20（一行普通控件的高度）。**列间距**固定 8 像素（源码常量 `GAP`）。**右列宽度**受两道限制：先不能越过可用宽度（按下面公式算出的 `avail`），再不能超过 `maxRightWidth`（默认 260，`.maxRightWidth(v)` 覆盖）；算出后右列贴右缘摆放，左右两列都在行内垂直居中。公式如下：

```
height = max(20, max(lh, rh))                          // 行高：保底 20，再取两列较高者
avail  = leftWidth + (fullWidth - leftWidth - GAP)     // 可用宽度（GAP = 8；化简即 fullWidth − GAP）
w      = min(min(rw, avail), maxRightW)                // 右列宽：先卡可用宽，再卡上限（默认 260）
```

`lh` / `rh` 是左右两个孩子的高度，`rw` 是右列的固有宽度。measure / arrange 流水线、坐标与滚动的完整公式体系见 [布局系统](../Contributor/contributor.LayoutSystem.md)——改公式请以那篇为基准同步。

---

## OverflowMode 与滚动

OverflowMode 回答一个问题：**子元素画出容器边界时怎么办**。语义如下——行为细节已在上面 StackPanel 一节展开：

```java
stackPanel.overflow(OverflowMode.VISIBLE);  // 默认：不裁剪，子元素自由溢出
stackPanel.overflow(OverflowMode.HIDDEN);   // 裁剪：溢出部分看不见也点不中
stackPanel.overflow(OverflowMode.SCROLL);   // 裁剪 + 滚轮（每格 20px 目标量）+ 平滑滚动 + 可选滚动条
```

平滑滚动依赖每帧 `tick()` 推进插值（Screen 转 `interactionManager.tick()`，见 [快速开始](developer.QuickStart.md)）；滚动条样式与拖拽行为属于 StackPanel（4px 宽、最短 16px）。输入如何命中到被裁剪的子元素、命中链的层次见 [交互引擎](../Contributor/contributor.InteractionManager.md)；浮层挡住容器时的输入走向（模态/被动）见 [覆盖层与浮动元素](developer.Overlays.md)。

---

## 不变量

- EntryRow 先 `.right` 后 `.left` → 左右列互换：容器按**添加顺序**认列，不按方法名。
- EntryRow addChild 超过两个 → 第 3 个孩子不参与排布：measure/arrange 只读索引 0 和 1，它会叠在原点没人管。
- 开了 `SCROLL` 但 Screen 忘转 `interactionManager.tick()` → 滚轮完全不动：目标量在变，但显示位置的插值永远不推进。
- `overflow` 停在 `VISIBLE` 却期待裁剪 → 子元素画出容器外且溢出部分照样可点。
- 直接给 `width` / `height` 字段赋值 → 布局不动：改尺寸必须走 setter（见 [核心概念](developer.CoreConcepts.md) 的 setter 不变量）。

### 连带影响

- EntryRow 的 `GAP`、默认 `maxRightW`、行高保底这些真值一旦调整，本文公式段与 [布局系统](../Contributor/contributor.LayoutSystem.md) 的 EntryRow 段必须同步——那篇给公式的完整叙述，本文是使用者口径。
- StackPanel 的滚轮步长（20px）、裁剪条件（`HIDDEN | SCROLL`）改动 → 本文"滚动与裁剪的行为"与 OverflowMode 一节的数字、条件句过期。
- OverflowMode 语义改动 → 牵动命中链的裁剪边界判定，[交互引擎](../Contributor/contributor.InteractionManager.md) 的对应描述要一起改。
- 文内示例一律使用 [核心概念](developer.CoreConcepts.md) 的 `Text`；该配方的构造签名变化时，本篇 EntryRow 示例要跟着改。

---

## 相关文档

- [UI 组件](developer.Components.md) — 在布局里使用现成控件
- [常见使用模式](developer.QuickStart.md#常见使用模式) — 设置页、表单等完整的布局组合示例
- [架构: 布局系统](../Contributor/contributor.LayoutSystem.md) — measure/arrange 流水线与公式推导
