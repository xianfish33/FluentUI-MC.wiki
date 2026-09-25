# 使用指南

> [← 返回索引](developer.index.md)

> **视角**：本文写给用 FluentUI 构建界面的开发者——你要把框架接进自己的模组，从零搭出第一个可用的 Screen，并逐步加上组件、布局、事件和覆盖层。本文回答了工程怎么接依赖、第一个 Screen 怎么搭、常用组件和容器怎么选怎么排、回调怎么接、覆盖层和模态怎么开。

前置：动手前先过一遍 [快速开始](developer.QuickStart.md)（依赖坐标与最小可运行 Screen 全码都在那边）。本文偏「完整功能路径」。

---

## 1. 把框架接进工程

FluentUI 发布在 GitHub Packages，版本列表见[发布页](https://github.com/xianfish33/FluentUI-MC/packages/3207233)。GitHub Packages 的 Maven 仓库读取时需要凭据：先申请一个勾选了 `read:packages` 的 personal access token，再在你的 `build.gradle` 里加上仓库与依赖：

```groovy
repositories {
    maven {
        url 'https://maven.pkg.github.com/xianfish33/FluentUI-MC'
        credentials {
            username = "你的 GitHub 用户名"
            password = "你的 personal access token"
        }
    }
}

dependencies {
    modImplementation "xianfish.fluentui:fluentui:${project.fluentui_version}"
}
```

`fluentui_version` 填发布页上的版本号，当前是 `26.7.0`。

配置好之后，所有 UI 类都在 `xianfish.fluentui.client.ui.*` 包下，可以直接 import。

---

## 2. 创建你的第一个屏幕

框架约定：**每个界面由一个 `FluentScreen` 子类承载**。`FluentScreen` 基类本身不保存元素树和交互对象——这三个是子类的惯例字段，由你在 `init()` 里创建并接线：

> **别忘赋字体**：在 `init()` 里建好 `root` 之后，给要显示文字的组件链上 `.font(font)`（把 `Screen` 自带的字体交给它）。漏掉这一步**不崩溃也不报错**——文本组件在 `extractRenderState` 开头查到 `font == null` 就整个跳过绘制，界面文字静默消失。

| 字段 | 职责 |
|------|------|
| `root` | 界面的根容器（元素树），所有组件挂它下面 |
| `overlays` | 覆盖层管理器，tooltip / 对话框走它 |
| `interactionManager` | 交互管理器，把屏幕输入路由进元素树 |

一个最小但完整的骨架如下（输入转发方法见后文说明）：

```java
public class MyScreen extends FluentScreen {
    private LayoutElement<?> root;
    private OverlayManager overlays;
    private InteractionManager interactionManager;

    public MyScreen() {
        super(Component.literal("My Screen"));
    }

    @Override protected void init() {
        // 1. 建根容器并摆到屏幕中央
        StackPanel root = new StackPanel(Orientation.VERTICAL)
            .size(400, 300)
            .topLeft(width / 2 - 200, height / 2 - 150);
        this.root = root;

        // 2. 挂上第一个组件（.font(font) 必须给——否则按钮文字静默不画）
        root.add(new Button("Click Me", 200, 24)
            .font(font)
            .action(() -> System.out.println("Clicked!")));

        // 3. 创建覆盖层管理器与交互管理器，把前两者交给它
        overlays = new OverlayManager();
        interactionManager = new InteractionManager(root, overlays);
    }

    @Override public void extractRenderState(GuiGraphicsExtractor e, int mx, int my, float d) {
        Tooltip.cursor(mx, my, width, height);
        boolean blocked = interactionManager != null && interactionManager.isMouseBlocked(mx, my);
        int fmx = blocked ? -999 : mx;
        int fmy = blocked ? -999 : my;
        root.extractRenderState(e, fmx, fmy, d);
        overlays.renderOverlay(e, mx, my, d);
    }

    @Override public void tick() {
        if (interactionManager != null) interactionManager.tick();
    }
}
```

还有样板代码你照抄即可：

1. **7 个输入转发方法**（`mouseClicked`/`mouseReleased`/`mouseDragged`/`mouseScrolled`/`keyPressed`/`charTyped`/`preeditUpdated`）——没有它们元素收不到任何输入，完整代码在 [快速开始](developer.QuickStart.md)，原样抄进你的 Screen。
2. **`extractRenderState` 里被鼠标阻挡时把坐标打到 `-999` 的守卫**（上面骨架已包含）——覆盖层阻挡鼠标时，根树元素按 `-999` 哨兵坐标参与命中判定，视为光标不在界面上，防止点击穿透对话框、命中后层按钮。

打开屏幕：

```java
Minecraft.getInstance().setScreen(new MyScreen());
```

**组件怎么写是链式的**：`new Button("Save", 120, 24).action(...).setEnabled(isValid).margin(...)` 一路点下去，每个 setter 返回组件本身。两条铁律——始终调 setter（`.width(100)`），永远不要直接写 protected 字段（`width = 100`）；直写会跳过 dirty 标记、破坏惰性布局。链式 API 与元素层次的完整规则见 [核心概念](developer.CoreConcepts.md)。

---

## 3. 常用组件速览

这一节只列最常打交道的组件；每个组件的全部构造重载与方法以 [UI 组件](developer.Components.md) 为准，那里列全。

**按钮**——`action` 接点击回调，`setEnabled(false)` 禁用（变灰且不响应点击）：

```java
new Button("Save", 120, 24)
    .action(() -> saveConfig())
    .setEnabled(isValid);
```

**文本框**——`onChanged` 接收**一个参数**（新值）的 `Consumer<String>`；`focus()` 让它进屏即聚焦：

```java
new TextBox(200, 20)
    .text("")
    .placeholder(Component.translatable("ui.name"))
    .maxLength(100)
    .onChanged(v -> updatePreview(v))
    .onEnter(() -> submit())
    .focus();
```

**开关**——`Toggle` 尺寸固定（30×14），`onChange` 在状态翻转时触发；回调里回读 `isOn()`：

```java
Toggle toggle = new Toggle(0, 0)
    .on(true)
    .onChange(() -> applyDarkMode(toggle.isOn()));
```

**滑块**——`steps` 设离散步数，`onChanged` 拿到当前浮点值：

```java
new Slider(200)
    .value(0.5f)
    .steps(10)
    .nonlinear(true)
    .onChanged(v -> setVolume(v));
```

**复选框**——`SelectBox` 是单选框样式的布尔开关，`onClick` 接切换回调：

```java
new SelectBox()
    .onClick(() -> toggleFeature());
```

---

## 4. 用容器排布局

组件不会自行排列——你需要一个容器把它们组织起来。三个内置容器覆盖绝大多数界面形状，选型细节与全部容器 API 见 [布局容器](developer.Layout.md)；容器内部的测量与排列公式归 [布局系统](../Contributor/contributor.LayoutSystem.md)。

**StackPanel**——把子元素排成一行或一列，`spacing` 控间距，`OverflowMode.SCROLL` 开滚动（超出部分滚轮可滚）：

```java
// 垂直布局
StackPanel panel = new StackPanel(Orientation.VERTICAL)
    .size(400, 300)
    .spacing(8)
    .overflow(OverflowMode.SCROLL)
    .scrollbar(true);

panel.add(new Button("Button 1", 200, 24));
panel.add(new Button("Button 2", 200, 24));

// 水平布局
StackPanel row = new StackPanel(Orientation.HORIZONTAL)
    .spacing(8)
    .centered(true);

row.add(new Button("Left", 100, 24));
row.add(new Button("Right", 100, 24));
```

**Canvas**——放弃自动排列，按坐标或锚点自由摆放：

```java
Canvas canvas = new Canvas(400, 300);
canvas.add(child, 10, 20);                     // 指定坐标
canvas.add(child, Anchor.CENTER);              // 锚点定位
canvas.add(child, Anchor.BOTTOM_RIGHT, -8, -8); // 锚点 + 偏移
```

**EntryRow**——设置行的标准形状：左标签右控件。`left()`/`right()` 按调用顺序分左右两列，行高自动取两列较高者（至少 20px），右列过宽会被压缩到默认上限 260px，始终贴右对齐：

```java
new EntryRow(380, 120)
    .left(new Text("Volume", 120).font(font))   // Text 实现见 developer.CoreConcepts.md
    .right(new Slider(240).value(0.8f).onChanged(v -> saveVolume(v)));
```

---

## 5. 接事件回调

界面的价值在于响应操作，框架把输入收敛成三类回调，你在构造组件时挂上去即可。

**点击回调**——按钮最直接的反应入口：

```java
new Button("Click Me", 120, 24)
    .action(() -> {
        // 点击时执行
        System.out.println("Button clicked!");
    });
```

**值变化回调**——文本与数值控件在值改动时通知你；注意 `TextBox.onChanged` 与 `Slider.onChanged` 都是**单参数** lambda（拿到的直接是新值）：

```java
new TextBox(200, 20)
    .onChanged(v -> validateForm());   // v = 最新文本

new Slider(200)
    .onChanged(value -> setVolume(value));
```

**键盘输入**——键盘事件只发给当前聚焦的元素，即 `FocusableElement` 子类（如 `TextBox`）。没聚焦任何东西时，按键不会进元素树：

```java
TextBox input = new TextBox(200, 20)
    .focus()
    .onEnter(() -> submit());   // 按 Enter 时执行
```

点击事件的路由优先级（先分发给谁、由谁消费）属于交互引擎内部，见 [交互引擎](../Contributor/contributor.InteractionManager.md)；调试点击失灵时按那篇的顺序查。

---

## 6. 工具提示与覆盖层

覆盖层是盖在根界面之上的浮层：tooltip、下拉、对话框都走同一套系统。**四象限模型与遮罩/关闭语义的权威讲解在 [覆盖层](developer.Overlays.md)**，本节只给最常见的用法。

**静态工具提示**——`tooltip(String)` 属于 `TooltippingElement` 一族，`TextBox`、`Slider`、`Toggle`、`SelectBox` 等都有（`Button` 是轻量叶子组件，没有该方法）：

```java
new TextBox(200, 20).tooltip("最多 100 个字符");
```

**动态工具提示**——`tooltip(Supplier<Component>)` 在每次展示前求值。注意不要在构建表达式里引用尚未赋值的变量，先建再挂：

```java
Slider slider = new Slider(200);
slider.tooltip(() -> Component.literal("Volume: " + (int)(slider.value() * 100) + "%"));
```

**模态对话框**——对话框就是一个带背景的容器，经 `InteractionManager.active.overlays()` 推入覆盖层树。全参形态是 `push(el, anchor, blocksMouse, dismissOnOutsideClick)`，无锚点时 `anchor` 传 `null`；下面用全参指定「挡鼠标 + 点外部不自动关闭」，由对话框自己的按钮负责关闭：

```java
StackPanel dialog = new StackPanel(Orientation.VERTICAL)
    .size(300, 150)
    .bgColor(0xFF1E1E1E);

dialog.add(new Text("Delete this item?", 280).font(font));   // Text 实现见 developer.CoreConcepts.md
dialog.add(new StackPanel(Orientation.HORIZONTAL)
    .spacing(8)
    .add(new Button("Yes", 100, 24).action(() -> { deleteItem(); closeDialog(dialog); }))
    .add(new Button("No", 100, 24).action(() -> closeDialog(dialog))));

InteractionManager.active.overlays().push(dialog, null, true, false);   // 挡鼠标；点外部不关

// 关闭即从覆盖层移除：
// InteractionManager.active.overlays().remove(dialog);
```

单参 `overlays().push(el)` 的默认是「不挡鼠标、点外部自动关闭」，适合 tooltip 式轻浮层；要哪种组合、以及「点击落点如何在覆盖层间分配」的完整语义，见 [覆盖层](developer.Overlays.md)。

---

## 7. 不变量 / 别碰

- **只调 setter，永远别直写字段**：`width = 100` 这类直写会跳过 `markDirty()`，界面停在旧布局上——链式 API 的完整规则以 [核心概念](developer.CoreConcepts.md) 为准。
- **7 个输入转发方法一个都不能缺**：缺任何一个，对应输入就进不了元素树（「点了没反应」多半出在这里）；清单与写法以 [快速开始](developer.QuickStart.md) 为准，本文不复制。
- **`init()` 必须把三件套接齐**：`root`、`overlays`、`interactionManager` 都要在 `init()` 里创建，并把前两者交给 `InteractionManager`——漏建 `overlays` 则 tooltip/对话框无处可推，漏建 `interactionManager` 则全界面无交互。谁拥有这三件套的完整解释见 [根树与层级系统](../Contributor/contributor.RootTreeAndLayers.md)。
- **`.tooltip(...)` 只挂在 `TooltippingElement` 一族**：`Button` 是轻量叶子组件，没有该方法——挂不上的时候先到 [UI 组件](developer.Components.md) 查这个组件的继承关系，别硬编。

### 连带影响

- 框架升级时，**输入转发方法签名、`overlays().push` 入口、容器 API** 任何一处变更都会直接编译报在你的 Screen 子类里——对应说明分别见 [快速开始](developer.QuickStart.md)、[覆盖层](developer.Overlays.md)、[布局容器](developer.Layout.md)，按报错定位到那一篇核对。
- 本文示例引用的组件行为（`onChanged` 单参签名、`EntryRow` 左右列规则、tooltip 归属等）以 [UI 组件](developer.Components.md) 与 [布局容器](developer.Layout.md) 为准；这两页更新时以它们为准，本文只保留「从零到完整功能」的用法主线。

---

## 8. 相关文档

- [核心概念](developer.CoreConcepts.md) — 链式 API、元素层次、字体与脏标记
- [快速开始](developer.QuickStart.md) — 最小 Screen 全码与 7 个输入转发方法
- [布局容器](developer.Layout.md) — 全部容器的选型与 API
- [UI 组件](developer.Components.md) — 每个组件的构造重载与方法一览
- [覆盖层](developer.Overlays.md) — 四象限、overlays().push 入口与关闭语义
- [布局系统](../Contributor/contributor.LayoutSystem.md) — 测量/排列公式与惰性布局机制（贡献者视角）
