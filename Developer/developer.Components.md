# UI 组件

> [← 返回索引](developer.index.md)

> **视角**：本文站在使用者一侧，介绍 15 个现成组件的构造方式、关键 API 与已核实的行为细节（源码基线 26.7.0）。本文回答了某个组件怎么构造、关键 API 有哪些、渲染契约里 visible 与 font 各管什么、共享行为与不变量踩线了会怎样。每节先给一段可照抄的短例，再补细节与特殊情况。快速定位请直接跳到文末的[组件快速参考](#组件快速参考)。

---

## 渲染契约

每个组件的绘制都经由 `extractRenderState(GuiGraphicsExtractor, int, int, float)` 这一个入口，随后各自在方法开头做守卫再画出自己。**`visible = false` 的组件既不会进入绘制，也会在命中检查中被跳过**（各组件守卫的可见性分支作用于绘制侧，`InteractionManager.hovering` 的 `isVisible` 检查作用于命中侧）。

**独立问题：未赋 `font` 的文本类组件静默不画。** 绘制文本的组件在守卫里还会检查 `font == null`——`Screen` 从未设置字体时（`init()` 里未链 `.font(font)`），组件直接跳过整个绘制，不崩溃、不抛异常，只是文字连同底色一起消失。症状：标签位置一片空白、`font.width(...)` 量出的文本宽为 0；修复见 [使用指南](developer.UsageGuide.md) 开篇的字体提示（在 `init()` 创建组件时用 `.font(font)` 传入 `Screen` 的字体）。这条**不是**所有组件的统一首行——`ProgressBar`、`Slider`、`Toggle`、`SelectBox` 等只查 `if (!visible) return;`，`Button`、`TextBox` 才是 `if (!visible || font == null) return;`；守卫随组件而异，要核实就打开对应源码的 `extractRenderState` 看首行。

事件遵循「命中且消费才排他」：组件只在自己的几何范围内处理 `mouseClicked` 等事件，返回 `true` 表示本事件由它消费，父容器与其他组件不再收到。组件的父类归属（谁继承 `Element`、谁继承 `TooltippingElement`、谁继承 `FocusableElement`、谁继承 `OverlayElement`）见[核心概念](developer.CoreConcepts.md)的「元素与组件层次」一节，与本文文末速查表的「继承自」列一致。

**颜色模式**：带配色的组件都通过构造参数注入一个颜色 record（如 `ButtonColors`），并提供 `blue()` 默认值——换肤时替换整个 record 即可。**事件模式**：点击、悬停、拖动都由框架按命中分发，你只需要覆盖自己关心的方法。

---

## Button

按钮是最常用的可点击组件，点击时执行一个动作：

```java
Button btn = new Button("Click me", 120, 30)
    .action(() -> System.out.println("Clicked!"));
```

关键 API：`.action(Runnable)` 注册点击回调；`.text()` 读取当前文案；`.setEnabled(boolean)` 切换可用状态（禁用时忽略点击并清除悬停/按下态）。构造重载支持 `Component`/`String` 文案与自定义 `ButtonColors`（record 字段：`bg, border, text, hoverBg, hoverBorder, pressBg, pressBorder, disabledText`，默认 `ButtonColors.blue()`）。

细节：`mouseClicked` 只在 `enabled`、`visible` 且为左键时接受按下；动作实际发生在 `mouseReleased`——**按下后仍悬停才触发**，把指针拖出按钮再松开不会误触。

---

## Toggle

开关表示布尔状态，尺寸固定 30×14：

```java
Toggle toggle = new Toggle(0, 0)
    .on(true)
    .onChange(() -> System.out.println("Toggled!"));
```

关键 API：`.on(boolean)` 设置状态；`.isOn()` 读取状态；`.onChange(Runnable)` 在状态翻转时回调。构造重载 `Toggle(int x, int y[, ToggleColors])`，颜色默认 `ToggleColors.blue()`。

细节：点击后组件自己翻转状态再调用 `onChange`，你不需要在回调里手动改回。

---

## SelectBox

复选框表示选中与否，尺寸固定 9×9：

```java
SelectBox box = new SelectBox()
    .onClick(() -> System.out.println("Now: " + box.isSelected()));
```

关键 API：`.onClick(Runnable)` 注册回调；`.isSelected()` 读取选中态。构造重载 `SelectBox([SelectBoxColors])`，颜色默认 `SelectBoxColors.blue()`。

细节：点击时组件先翻转内部选中位，再执行 `onClick`——回调里读到的 `isSelected()` 已经是新值。

---

## Slider

值滑块把连续值收进轨道，高度固定 16（轨道 4、滑块 8×16）：

```java
Slider slider = new Slider(240)
    .steps(10)
    .onChanged(v -> System.out.println("Volume: " + v));
```

关键 API：`.value(float)` / `.value()` 读写当前值（写入时自动钳制）；`.steps(int)` 设置离散步数；`.nonlinear(boolean)` 切换非线性映射（适配音量这类感知曲线）；`.onChanged(Consumer<Float>)` 在值变化时回调。构造重载 `Slider(int width[, SliderColors])`，颜色默认 `SliderColors.blue()`。

细节：滑块按下期间会带 `BLOCK_HOVER | BLOCK_RIGHT` 两枚额外 `pressFlags`——拖动时暂停其他元素的悬停、并拦下右键——flag 语义与拦截时机见[元素系统](../Contributor/contributor.ElementSystem.md)，本文不复制整表。

---

## Stepper

数字步进器带 −/＋ 按钮和可编辑读数，高度固定 22：

```java
Stepper stepper = new Stepper(120)
    .mode(Stepper.Mode.PERCENT)
    .range(0, 100)
    .suffix("%");
```

关键 API：`.mode(Mode)` 在 `FREE`（自由步进）、`PERCENT`（百分比钳制）、`FIXED`（固定标签档位）之间切换；`.value(double)` / `.range(double, double)` / `.step(double)` 设定值与范围；`.fixedLabels(String...)`、`.suffix(String|Component)` 定制读数外观；`.onChanged(Consumer<Double>)` 回调；`.displayFormatter(Function<Double, String>)` 自定义格式化；`.allowInput(boolean)` 开关直接键入。构造重载 `Stepper(int w[, SpinColors])`，颜色默认 `SpinColors.blue()`。

细节：`FIXED` 模式由 `fixedLabels` 提供档位文本，此时 `.allowInput(true)` 不生效——档位只能逐档切换，不能键入任意值。

---

## TextBox

单行文本输入框，自带光标、选择、撤销与输入法支持：

```java
TextBox input = new TextBox(200, 24)
    .placeholder("Enter name...")
    .maxLength(32)
    .onChanged(v -> System.out.println(v))
    .onEnter(() -> submit());
```

关键 API：`.text(String)` / `.text()` 读写正文；`.placeholder(String|Component)` 占位提示（失焦且为空时显示）；`.maxLength(int)` 限制长度；`.onChanged(Consumer<String>)` 每次正文变化回调；`.onEnter(Runnable)` 回车回调；`.focus()` 主动聚焦。构造重载 `TextBox(int w, int h[, TextBoxColors])`。

细节：撤销栈上限 `MAX_UNDO = 50`，超出后丢弃最旧记录；输入法预编辑文本经 `preeditUpdated(PreeditEvent)` 组装成浮层，确认上屏后才写入正文；右键菜单提供剪切/复制/粘贴，三项都会正确进出撤销栈。

---

## AutoCompleteBox

带候选下拉的文本输入框，在 TextBox 能力之上加过滤与键盘选择：

```java
AutoCompleteBox ac = new AutoCompleteBox(200, 24)
    .dataset(List.of("apple", "apricot", "banana"))
    .onSelected(v -> System.out.println("Picked: " + v))
    .onChanged(v -> System.out.println(v));
```

关键 API：`.dataset(List<String>)` 提供候选池；`.onChanged(Consumer<String>)` 文本变化；`.onSelected(Consumer<String>)` 从下拉选中后回调；`.onEnter(Runnable)`、`.maxLength(int)` 同 TextBox；`.isOpen()`、`.filteredItems()` 查询下拉状态。

细节与特殊情况见[特殊行为](#特殊行为)一节——下拉何时打开、渲染上限与撤销上限都在那里成段说明。

---

## SelectDropdown

下拉选择器：收起时是一个 22 高的按钮，展开后把选项列表推成浮层面板：

```java
SelectDropdown dd = new SelectDropdown(160)
    .options("Option 1", "Option 2", "Option 3")
    .selected(0)
    .maxVisible(6)
    .onChanged(i -> System.out.println("Index: " + i));
```

关键 API：`.options(List<String>|Component...)` 设置选项；`.selected(int)` 预设选中项；`.selectedIndex()` / `.selectedText()` 读取结果；`.onChanged(Consumer<Integer>)` 选中回调；`.maxVisible(int)` 按行数限制面板高度（每行 20px，默认 160px 即 8 行）、`.maxDropdownHeight(int)` 按像素限制；`.isOpen()` 查询展开态；`.toggle()` / `.close()` 开合。

细节：`SelectDropdown` 本体继承 `TooltippingElement`；**内部的 `DropPanel` 才是 `OverlayElement`**，面板随选择、再次点击按钮或点击面板外区域而关闭，并自动把选中项滚进可见区。构造重载 `SelectDropdown(int w[, DropdownColors])`，颜色默认 `DropdownColors.blue()`。

---

## ListView

通用可滚动列表，行的画法由子类决定：

```java
ListView<String> list = new ListView<>(200, 300)
    .items(List.of("Row 1", "Row 2", "Row 3"))
    .onSelected(i -> System.out.println("Selected row: " + i));
```

关键 API：`.items(List<T>)` / `.items()` 读写数据（写入整体替换列表）；`.itemHeight(int)` 行高；`.onSelected(Consumer<Integer>)` 行选中回调；`.selectedIndex()` 读取当前行；悬停/选中高亮、滚动条与滚轮滚动由组件自带。要定制行的外观，继承后覆写 `protected void drawRow(T item, int idx, boolean sel, boolean hov, ...)`。构造重载 `ListView(int w, int h[, ListViewColors])`，颜色默认 `ListViewColors.blue()`。

---

## ItemList

可编辑的 ListView——在可滚动列表之上加了行内添加、去重与复制：

```java
ItemList<String> list = new ItemList<>(200, 300)
    .items(new ArrayList<>(List.of("Item 1")))
    .dedupe(true)
    .onAdd(name -> System.out.println("Add: " + name))
    .onDuplicate(name -> System.out.println("Duplicate: " + name))
    .onChange(lv -> System.out.println("Size: " + lv.items().size()));
```

关键 API：`.dedupe(boolean)` 开启同名去重；`.onAdd(Consumer<String>)`、`.onDuplicate(Consumer<String>)` 回调新增与复制；`.onChange(Consumer<ListView<T>>)` 在任何列表变化后触发；`.renderer(BiConsumer<T, StackPanel>)` 把每行内容的排布交给你（行容器是一个 `StackPanel`）。其余滚动、选中能力继承自 ListView。构造 `ItemList(int w, int h)`。

细节：`ItemList` 继承 `ListView`——它的类注释写明它是「可编辑的 ListView」，与「ItemView 的列表」无关（那个语义请用 `ListView<ItemView>` 自行组合）。

---

## ItemView

物品格，渲染一个 Minecraft 物品并带悬停名称提示：

```java
ItemView slot = new ItemView(Items.DIAMOND_SWORD)
    .count(1)
    .decorations(true);

ItemView stackSlot = new ItemView(playerStack, ItemView.Size.SMALL)
    .item(anotherStack);   // .item(...) setter 可在构造后换内容
```

关键 API：构造四选——`ItemView(Item item)`、`ItemView(ItemStack stack)`（均默认 `Size.LARGE`），或带尺寸的 `ItemView(Item item, Size size)`、`ItemView(ItemStack stack, Size size)`；尺寸枚举 `Size.SMALL = 18`、`Size.LARGE = 26`；换内容的 setter `.item(Item)` 与 `.item(ItemStack)`（与构造等价，均标脏）；`.count(int)` 右下角数量；`.contextMenu(MenuMode)` 设右键菜单模式——`SIMPLE`（仅物品名称）、`ADVANCED`（完整 tooltip 行）、`CUSTOM`（名称 + `customMenuLine(...)` 追加的自定义行）；`.decorations(boolean)`、`.bgColor(int)`、`.hoverColor(int)` 控制外观。

细节与特殊情况：**创建 `ItemView` 的屏幕必须运行在游戏内**——组件从 `ItemStack` 取渲染与提示数据，非游戏内环境拿不到物品实例会直接报错（`ItemView` 的 javadoc 警告原文即此意）。菜单模式默认 `SIMPLE`；`ADVANCED` 模式经 `getTooltipLines(...)` 取完整信息。

---

## Tooltip

提示气泡是**单例**，任何 `TooltippingElement` 子类都能挂提示，你通常不需要手动 `new Tooltip`：

```java
button.tooltip("Click to save");                 // 任意 TooltippingElement 上直接挂
Tooltip.show(x, y, "Manual tip");                 // 手动定位显示
Tooltip.cursor(mx, my, viewportW, viewportH);     // 每帧喂光标，驱动悬停提示
```

关键 API：实例侧 `.tooltip(String|Component|Supplier<Component>)` 挂提示、`.dismissTooltip()` 关闭；静态侧 `Tooltip.show(x, y, ...)`、`Tooltip.showAt(cursorX, cursorY, ...)`、`Tooltip.hide()`、`Tooltip.cursor(int x, int y, int vw, int vh)`（屏幕每帧调用一次）、`Tooltip.track(TooltippingElement<?>, Font)`；`Tooltip` 自身继承 `Element`（不是 `OverlayElement`），并提供 `.expand(ExpandDir)` 控制展开方向。

细节：`Tooltip.cursor` 只在目标元素 `isVisible()` 且通过 `Element.isHit` 时才选中它——所以隐藏元素不会弹提示；每个组件示例里「挂 tooltip」用的都是 `.tooltip(...)` 方法，而不是构造一个 `Tooltip`。

---

## ContextMenu

右键菜单继承 `OverlayElement`，常用 builder 构造后 `.show(x, y)`：

```java
ContextMenu menu = ContextMenu.builder(font)
    .item("Copy", () -> copy())
    .item("Delete", () -> delete(), true)       // 第三个参数是 enabled
    .maxHeight(260)
    .build();

// 在 mouseClicked 里：
if (btn == 1) { menu.show((int) mx, (int) my); return true; }
```

关键 API：静态 `ContextMenu.builder(Font)` → `.item(String|Component, Runnable[, enabled[, closeOnClick[, bgColor]]])`、`.colors(...)`、`.maxHeight(int)` → `.build()`；实例侧 `.items(List<MenuItem>)`、`.addItem(String|Component, Runnable[, enabled])`、`.maxHeight(int)`、`.font(Font)`、`.show(int, int)`、`.hide()`；`MenuItem` 是 record `(text, action, enabled, closeOnClick, bgColor)`。颜色默认 `ContextMenuColors.blue()`。

细节：菜单展示宽度按最长项计算，高度受 `maxHeight` 钳制；右键点击菜单外部区域会关闭它——这属于 `OverlayElement` 的外部关闭语义，覆盖层类型对照见[覆盖层](developer.Overlays.md)。

---

## MessageFlyout

消息浮条（toast）同样继承 `OverlayElement`，向当前激活的 `InteractionManager` 推送：

```java
new MessageFlyout()
    .type(0xFF4CAF50)                  // 边框色（类型指示色）
    .message("Saved successfully!")
    .autoDismiss(3000)                 // 3 秒后自动关闭
    .addAction(new Button("Undo", 60, 16).action(() -> undo()))
    .show();
```

关键 API：`.type(int)` 边框指示色（读写对偶 `type()`）；`.message(String|Component)` / `.message()`；`.bgColor(int)`、`.textColor(int)`；`.autoDismiss(long ms)`（0 表示不自动关闭）；`.onDismiss(Runnable)` 关闭回调；`.addAction(Element<?>)` 附加动作按钮；`.show()` / `.show(String|Component)` 推送到 `InteractionManager.active`。文本最大宽度钳制在 260px。

细节：多个浮条同时 `.show()` 时按覆盖层规则叠放，互不打断对方的自动关闭计时；按 ESC 或点击浮条的关闭区域立即触发 `onDismiss`。

---

## ProgressBar

进度条只读展示 0–1 的完成度：

```java
ProgressBar bar = new ProgressBar(200, 16)
    .progress(0.65f)
    .fill(0xFF4CAF50);
```

关键 API：`.progress(float)` / `.progress()` 读写进度（内部钳制到 0–1）；`.fill(int)` 填充色；`.background(int)` 底色。构造三选：`ProgressBar(int w, int h)`、`ProgressBar(int w)`、`ProgressBar(int w, int h, int accent)`。

细节：组件继承 `Element`，没有点击交互；`extractRenderState` 开头同样以 `if (!visible) return;` 守卫，隐藏后既不绘制也不参与命中。

---

## 特殊行为

几条跨组件的共享行为，各给一段说明与出处；语义见[核心概念](developer.CoreConcepts.md)与[元素系统](../Contributor/contributor.ElementSystem.md)，本节只摘使用侧最常撞到的部分。

### `visible(false)` 既不绘制，也挡命中

把 `visible` 置 `false` 会同时关掉两条路径：绘制侧，各组件 `extractRenderState` 开头守卫先查可见性（`if (!visible) return;` 或与 `font == null` 的合取，`Button`、`SelectBox`、`Slider`、`Toggle`、`ProgressBar`、`SelectDropdown` 首行都拦 `!visible`），`LayoutElement` 还会按 `isVisible()` 跳过子元素；命中侧，`InteractionManager.hovering` 在 `el == null || !el.isVisible()` 时直接返回 `false`，`HitTest` 遍历同样剔除不可见节点。可见性按子树生效——隐藏父级后子元素不会穿透父级的隐藏，所以整棵子树会一起消失且点不到。要核实某处守卫，打开该组件的 `extractRenderState` 看首行即可；语义概述见[核心概念](developer.CoreConcepts.md)的「字体、可见性与外边距」。

### AutoCompleteBox 的下拉只在有匹配时打开

`showDropdown()` 首行是 `if (filtered.isEmpty()) return;`，零匹配时根本不会置 `open`——打了字却不弹下拉，通常是当前输入没有命中任何候选项。列表本身也有上限：`filter()` 收集到 20 条即 `break`，面板高度封顶 `MAX_DD_H = 150`，列表看起来被截断即源于此。调试时回调或日志里读 `isOpen()` 与 `filteredItems()`，空列表就能解释现象。撤销栈上限另有常量 `MAX_UNDO = 50`。

### TextBox 的撤销有界，输入法走预编辑

撤销历史最多保留 50 步（`MAX_UNDO = 50`），`pushUndo` 超限时移除最旧记录——连续编辑后按撤销回不到最开头，是这个上限在起作用；该上限是组件内常量，链式 API 不暴露。中文等 IME 输入经 `preeditUpdated(PreeditEvent)` 拼装为浮层文本，候选确认后才写入正文并触发 `onChanged`，所以在候选未确认时看不到 `onChanged` 回调。要核对实现，读 `pushUndo` 的裁剪循环与 `preeditUpdated` 即可。

### Slider 拖动期间接管悬停与右键

`Slider.pressFlags()` 返回 `CAPTURE_DRAG | CAPTURE_RELEASE | BLOCK_HOVER | BLOCK_RIGHT`：按下期间 InteractionManager 按这四位拦截，拖动时指针扫过的按钮不再闪悬停，右键也不会被下游当成普通点击。其他组件默认 `pressFlags` 只含捕获按下/抬起两枚（`CAPTURE_DRAG | CAPTURE_RELEASE`），各自按需追加。flag 的完整语义、叠加与清除时机见[元素系统](../Contributor/contributor.ElementSystem.md)，需要整表时读那一页。

---

## 不变量

写自定义组件或改布局时，两条不变量及其违反后果如下：

1. **组件不得绕过 `markDirty` 直接改字段。** 所有链式 setter 在改完状态后调用 `markDirty()`；你若把 `width = 100` 这类裸赋值写进组件，dirty 标志不会置位，惰性布局就不会重跑——自身与整条父链的测量/排列全部失效，界面停留在旧几何。需要裸赋值时手动补 `markDirty()`；传播规则的权威在[布局系统](../Contributor/contributor.LayoutSystem.md)。
2. **自定义命中只覆写 `shapeHit`，不覆写 `isHit`。** `Element.isHit` 把形状命中与祖先裁剪边界组合成统一谓词，是分发、外部关闭、块查询共用的门；你覆写它就丢掉裁剪语义——滚动区外误命中、覆盖层外部关闭判错。组件只需判定该点是否落在自身形状内，树搜索与分层由框架完成；H0/H1/L1/H3/L3/H5 分层的权威在[交互引擎](../Contributor/contributor.InteractionManager.md)与[元素系统](../Contributor/contributor.ElementSystem.md)。

---

## 组件快速参考

| 组件 | 继承自 | 尺寸 | 关键 API |
|------|--------|------|---------|
| `Button` | `Element` | W×H | `.action(Runnable)`、`.setEnabled(boolean)`、`.text()` |
| `Toggle` | `TooltippingElement` | 30×14 | `.on(boolean)`、`.isOn()`、`.onChange(Runnable)` |
| `SelectBox` | `TooltippingElement` | 9×9 | `.onClick(Runnable)`、`.isSelected()` |
| `Slider` | `TooltippingElement` | W×16 | `.value(float)`、`.steps(int)`、`.nonlinear(boolean)`、`.onChanged(Consumer<Float>)` |
| `Stepper` | `FocusableElement` | W×22 | `.mode(Mode)`、`.value(double)`、`.range(double,double)`、`.fixedLabels(String...)`、`.allowInput(boolean)` |
| `TextBox` | `FocusableElement` | W×H | `.text(String)`、`.placeholder(...)`、`.maxLength(int)`、`.onChanged(Consumer<String>)`、`.onEnter(Runnable)`、`.focus()` |
| `AutoCompleteBox` | `FocusableElement` | W×H | `.dataset(List<String>)`、`.onSelected(Consumer<String>)`、`.onChanged(...)`、`.isOpen()`、`.filteredItems()` |
| `SelectDropdown` | `TooltippingElement` | W×22 | `.options(...)`、`.selected(int)`、`.onChanged(Consumer<Integer>)`、`.maxVisible(int)`、`.isOpen()`、`.toggle()`（内部 `DropPanel extends OverlayElement`） |
| `ListView<T>` | `TooltippingElement` | W×H | `.items(List<T>)`、`.itemHeight(int)`、`.onSelected(Consumer<Integer>)`、`.selectedIndex()`、覆写 `drawRow(...)` |
| `ItemList<T>` | `ListView<T>` | W×H | `.renderer(BiConsumer<T,StackPanel>)`、`.dedupe(boolean)`、`.onAdd(...)`、`.onDuplicate(...)`、`.onChange(...)` |
| `ItemView` | `TooltippingElement` | 18 / 26 | `ItemView(Item)` / `ItemView(ItemStack)` / 带 `Size` 重载、`.item(Item)`、`.count(int)`、`.contextMenu(MenuMode)`、`.decorations(boolean)` |
| `Tooltip` | `Element` | 自动 | 静态 `show/showAt/hide/cursor/track`；实例侧用任意元素的 `.tooltip(...)`（单例，勿自行 `new`） |
| `ContextMenu` | `OverlayElement` | 自动 | `ContextMenu.builder(font).item(...).maxHeight(260).build()`、`.addItem(...)`、`.show(int,int)` |
| `MessageFlyout` | `OverlayElement` | 自动 | `.type(int)`、`.message(...)`、`.autoDismiss(long)`、`.onDismiss(Runnable)`、`.addAction(...)`、`.show()` |
| `ProgressBar` | `Element` | W×H | `.progress(float)`、`.fill(int)`、`.background(int)` |

尺寸列中 `W×H` 表示构造时给定宽高；「18 / 26」对应 `ItemView.Size.SMALL / LARGE`；「自动」表示组件按内容自测尺寸。

---

## 相关文档

- [核心概念](developer.CoreConcepts.md) — 链式 API、元素层次结构、纯文本 `Text`、字体与可见性
- [布局容器](developer.Layout.md) — StackPanel / Canvas / EntryRow 排列子组件
- [交互与事件](developer.Interaction.md) — 输入转发、悬停检测、焦点与键盘
- [常见使用模式](developer.QuickStart.md#常见使用模式) — 组合这些组件的完整示例
- [覆盖层](developer.Overlays.md) — ContextMenu、MessageFlyout、下拉面板背后的推送规则
- [架构: 元素系统](../Contributor/contributor.ElementSystem.md) — pressFlags、markDirty 的内部实现
