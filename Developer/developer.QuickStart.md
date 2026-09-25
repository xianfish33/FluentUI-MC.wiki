# 快速开始

> [← 返回索引](developer.index.md)
>
> **视角**：本文写给第一次把 FluentUI 接进自己模组的开发者——你要的是"从零到屏幕亮起来"的最短闭环，跑通之后把常见界面拼出来，不是 API 全览。本文回答了依赖怎么加、一个最小 `FluentScreen` 由哪几块拼起来、Screen 子类必须自己转发哪 7 个输入方法、哪些事基类已经替你做完，以及设置页、表单、模态对话框、动态列表这类常见界面各怎么拼。

前置：会基本的 Fabric/Gradle 模组开发即可。跑通之后先读下文[常见使用模式](#常见使用模式)。

---

## 最小可用路径

一个基本的的 FluentUI 界面需要四样东西或操作：依赖、一个 `FluentScreen` 子类、一个放进根容器的组件、一次 `setScreen`。

### 第一步：添加依赖

FluentUI 发布在 GitHub Packages，版本列表见[发布页](https://github.com/xianfish33/FluentUI-MC/packages/3207233)。GitHub Packages 的 Maven 仓库读取时需要凭据：先申请一个勾选了 `read:packages` 的 personal access token，再把仓库与依赖坐标写进 `build.gradle`：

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

`fluentui_version` 填发布页上的版本号，当前是 `26.7.0`。开发期也可以沿用 Fabric Loom 的文件依赖方式，坐标以你项目里 `fluentui_version` 的实际取值为准。

### 第二步：第一个 Screen

下面这份骨架可以直接抄进你的模组——它包含 `init()` 装配、全部 7 个输入转发、渲染与每帧 tick 三类必须覆写的方法：

```java
public class MyScreen extends FluentScreen {
    private LayoutElement<?> root;
    private OverlayManager overlays;
    private InteractionManager interactionManager;

    public MyScreen() {
        super(Component.literal("My Screen"));
    }

    @Override protected void init() {
        // 1. 元素树的根：整个界面的组件都挂在它下面
        StackPanel root = new StackPanel(Orientation.VERTICAL)
            .size(400, 300)
            .spacing(8)
            .topLeft(width / 2 - 200, height / 2 - 150);  // 屏幕居中
        this.root = root;

        // 2. 放进第一个组件；.font(font) 把 Screen 的字体交给它——文本组件没有字体不渲染
        root.add(new Button("Click Me", 200, 24)
            .font(font)
            .action(() -> System.out.println("Clicked!")));

        // 3. 浮层表与交互管理器：必须在 root 之后创建
        overlays = new OverlayManager();
        interactionManager = new InteractionManager(root, overlays);
    }

    // --- 输入转发：7 个方法缺一不可（逐条症状见下文）---
    @Override public boolean mouseClicked(double mx, double my, int btn) {
        return interactionManager != null && interactionManager.mouseClicked(mx, my, btn);
    }
    @Override public boolean mouseReleased(double mx, double my, int btn) {
        return interactionManager != null && interactionManager.mouseReleased(mx, my, btn);
    }
    @Override public boolean mouseDragged(double mx, double my, int btn, double dx, double dy) {
        return interactionManager != null && interactionManager.mouseDragged(mx, my, btn, dx, dy);
    }
    @Override public boolean mouseScrolled(double mx, double my, double ha, double va) {
        return interactionManager != null && interactionManager.mouseScrolled(mx, my, ha, va);
    }
    @Override public boolean keyPressed(int keyCode, int scanCode, int mods) {
        return (interactionManager != null && interactionManager.keyPressed(keyCode, scanCode, mods))
            || super.keyPressed(keyCode, scanCode, mods);
    }
    @Override public boolean charTyped(char chr) {
        return (interactionManager != null && interactionManager.charTyped(chr)) || super.charTyped(chr);
    }
    @Override public boolean preeditUpdated(PreeditEvent ev) {
        return (interactionManager != null && interactionManager.preeditUpdated(ev)) || super.preeditUpdated(ev);
    }

    // --- 渲染 ---
    @Override public void extractRenderState(GuiGraphicsExtractor e, int mx, int my, float d) {
        Tooltip.cursor(mx, my, width, height);
        boolean blocked = interactionManager != null && interactionManager.isMouseBlocked(mx, my);
        int fmx = blocked ? -999 : mx;   // 模态幕布后面时，根树不该再响应悬停/点击
        int fmy = blocked ? -999 : my;
        root.extractRenderState(e, fmx, fmy, d);
        overlays.renderOverlay(e, mx, my, d);  // 浮层画在根树之上
    }

    @Override public void tick() {
        if (interactionManager != null) interactionManager.tick();  // 推进滚动弹簧、浮层动画等每帧状态
    }
}
```

`root`、`overlays`、`interactionManager` 三个字段由**你的子类**持有，`FluentScreen` 基类并不持有它们。装配顺序有讲究：先有元素树 `root` 和浮层表 `overlays`，才能 `new InteractionManager(root, overlays)`（它会把自己登记为全局 `InteractionManager.active`，组件靠这个单例查悬停与焦点）。渲染里 `Tooltip.cursor` 负责喂 tooltip 定位，`isMouseBlocked` 命中模态幕布时把根树坐标挪出屏外，浮层则始终用真实坐标绘制。

需要一行静态文字时写 `new Text("...", 120)`——`Text` 不是框架内置类，其实现配方见 [核心概念](developer.CoreConcepts.md) 的 Text 一节，把那个类抄进你的工程即可。

### 第三步：打开屏幕

在模组任何位置调用：

```java
Minecraft.getInstance().setScreen(new MyScreen());
```

屏幕亮起、按钮可点，最小闭环就完成了。下面两节解释这份骨架里"为什么必须是这 7 个方法"以及"哪些不用你管"。

### Screen 集成检查清单

创建新的 `FluentScreen` 子类时，逐项核对：

- [ ] `init()`：创建根 `LayoutElement`、`OverlayManager`、`InteractionManager` 三个字段（`FluentScreen` 不替你持有它们）
- [ ] 输入转发：全部 7 个方法（`mouseClicked`、`mouseReleased`、`mouseDragged`、`mouseScrolled`、`keyPressed`、`charTyped`、`preeditUpdated`）转发给 `interactionManager`——可直接复制的完整代码见上文骨架
- [ ] 渲染：`extractRenderState` 依次调用 `Tooltip.cursor` → `root.extractRenderState` → `overlays.renderOverlay`
- [ ] Tick：`tick()` 调用 `interactionManager.tick()`
- [ ] 背景：需要自定义背景时覆盖 `extractBackground`（`FluentScreen` 默认已提供全景 + 模糊）

---

## 七个输入转发方法（全库清单）

Minecraft 把输入回调打到你的 `Screen` 子类上，而框架真正的事件入口是 `InteractionManager`——命中链、焦点转移、浮层分发都发生在它内部（分发算法见 [交互引擎](../Contributor/contributor.InteractionManager.md)，本文只说明 Screen 应转发给谁、不转发的后果）。你的子类必须覆写并转发下面 7 个方法；每条都给出签名、转发目标与漏转症状，症状都可以按描述亲手复现。

### 1. mouseClicked：鼠标按下

签名 `boolean mouseClicked(double mx, double my, int btn)`，原样转给 `interactionManager.mouseClicked(mx, my, btn)`。**不转发的症状**：界面上一切点击失效——按钮按下去毫无反应、右键菜单弹不出来、浮层"点外面关闭"不触发。

### 2. mouseReleased：鼠标松开

签名 `boolean mouseReleased(double mx, double my, int btn)`，原样转给 `interactionManager.mouseReleased(mx, my, btn)`。**不转发的症状**：按钮的 `action` 永不执行（它在松开时才跑），按住时的按下高亮卡住不恢复，一切"按下—抬起"配对的交互断在半路。

### 3. mouseDragged：鼠标拖拽

签名 `boolean mouseDragged(double mx, double my, int btn, double dx, double dy)`，原样转给 `interactionManager.mouseDragged(mx, my, btn, dx, dy)`。**不转发的症状**：`Slider` 拖不动数值、StackPanel 的滚动条拖不住，凡是按住拖动的交互全部失灵。

### 4. mouseScrolled：滚轮

签名 `boolean mouseScrolled(double mx, double my, double ha, double va)`，原样转给 `interactionManager.mouseScrolled(mx, my, ha, va)`。**不转发的症状**：设了 `overflow(OverflowMode.SCROLL)` 的 StackPanel 滚轮翻不动内容（容器收不到滚轮事件，目标滚动量不会更新）。

### 5. keyPressed：按键

签名 `boolean keyPressed(int keyCode, int scanCode, int mods)`，转给 `interactionManager.keyPressed(keyCode, scanCode, mods)`，且必须保留 `|| super.keyPressed(...)` 兜底。**不转发的症状**：焦点在 `TextBox` 时退格、回车、方向键全部无效——字符可能还能进，但编辑键不动。丢掉 `|| super` 还会连带丢失原版 Screen 的默认按键行为（例如 ESC 退出）。

### 6. charTyped：字符输入

签名 `boolean charTyped(char chr)`，转给 `interactionManager.charTyped(chr)` 并保留 `|| super.charTyped(chr)`。**不转发的症状**：`TextBox` 聚焦时键盘敲不出任何字符，输入框像被禁用一样。

### 7. preeditUpdated：输入法组字

签名 `boolean preeditUpdated(PreeditEvent ev)`，转给 `interactionManager.preeditUpdated(ev)` 并保留 `|| super.preeditUpdated(ev)`。**不转发的症状**：用中文等输入法在 `TextBox` 里组字时预编辑串不显示——打拼音看不到候选过程，只有纯英文输入能绕过去。键盘这三个方法（5–7）都写成 `interactionManager` 优先、`super` 兜底的形状：框架没消费时把事件还给原版处理。

---

## 基类已经做完的事：这些不必自己转发

`FluentScreen` 已经替你接好了三件事，子类不要再转发、也不要随手覆写掉它们：

- **`mouseMoved(double, double)`**：基类把它转给 `InteractionManager.updateHover`——悬停的 enter/exit/move 由这一条一级驱动，鼠标一动就刷新悬停归属。你不需要转发它；若因特殊需求覆写，必须调用 `super.mouseMoved(...)`，否则悬停高亮与 tooltip 会整体失灵。
- **`isTextInputFocused()`**：查询当前焦点是否文本输入的辅助方法，需要时直接调用即可；它是读状态的工具，不是转发项。
- **`extractBackground(...)`**：非游戏内画全景加模糊、游戏内模糊世界——默认背景已经处理好，除非你要换成自定义背景，否则不必覆写。

---

## 不变量与注意（用错会怎样）

- 键盘三个方法（`keyPressed` / `charTyped` / `preeditUpdated`）必须保留 `|| super...` 兜底；丢掉 `super` 会让 ESC 退出等原版默认按键行为一起失效。
- 7 个转发都要判 `interactionManager != null`：`init()` 跑完之前事件就可能到达，裸调 `interactionManager.xxx` 会直接空指针崩溃。
- 不要自己转发 `mouseMoved`（基类已接 `updateHover`）；覆写又不调 `super` 的结果是悬停体系整条断掉。
- `root`、`overlays`、`interactionManager` 三个字段是子类的责任：少建一个，或先建 `interactionManager` 后建 `root`，交互从第一帧起就是死的。
- 示例里的 `new Text(...)` 不是框架内置组件——实现配方见 [核心概念](developer.CoreConcepts.md)，其他文档出现的 `Text` 都指那一份。

## 改动波及

- `InteractionManager` 的入口方法增删或改签名（例如 Minecraft 升级调整了 Screen 回调），本文的 7 方法清单与骨架代码要同步修改。
- `FluentScreen` 若再预置新的输入处理，上面"不必自己转发"的清单要更新，避免子类重复接线造成双分发。
- 悬停仲裁、四象限（模态幕布）、命中链的行为变化不影响"转发给谁"，但会改变你观察到的漏转症状落在哪一层——那些机制见 [交互引擎](../Contributor/contributor.InteractionManager.md) 与 [覆盖层与浮动元素](developer.Overlays.md)，本文不复制它们的表述。

---

## 常见使用模式

最小闭环跑通之后，这一节把真实界面拼出来——每个模式先给一段可照抄的短例，再补取值默认、易踩点与去向说明；骨架装配与 7 个输入转发的完整代码见上文骨架。碰撞分层、覆盖层树等内部机制不在此展开，需要时按文内链接跳到对应页；本节是这些模式整页示例的出处。

### 构建设置页面

一个设置页面由标题、若干「标签 + 控件」行和一枚保存按钮组成，下面是完整骨架：

```java
public class SettingsScreen extends FluentScreen {
    private StackPanel root;
    private OverlayManager overlays;
    private InteractionManager interactionManager;

    public SettingsScreen() { super(Component.literal("Settings")); }

    @Override protected void init() {
        root = new StackPanel(Orientation.VERTICAL)
            .size(400, 300)
            .topLeft(width / 2 - 200, height / 2 - 150)
            .overflow(OverflowMode.SCROLL)
            .scrollbar(true);

        // 标题（纯文本）
        root.add(new Text(Component.literal("Settings")));

        // 音量滑块
        root.add(new EntryRow(380, 120)
            .left(new Text("Volume"))
            .right(new Slider(240).value(0.8f).onChanged(v -> saveVolume(v))));

        // 启用开关
        root.add(new EntryRow(380, 120)
            .left(new Text("Dark Mode"))
            .right(new Toggle(0, 0).on(isDarkMode).onChange(() -> toggleDark())));

        // 保存按钮
        root.add(new Button("Save", 200, 24)
            .action(() -> { saveAll(); close(); }));

        overlays = new OverlayManager();
        interactionManager = new InteractionManager(root, overlays);
    }

    private void close() { Minecraft.getInstance().setScreen(null); }

    // 转发共 7 个，此处示范 mouseClicked；其余 6 条照上文清单
    @Override public boolean mouseClicked(double mx, double my, int btn) {
        return interactionManager != null && interactionManager.mouseClicked(mx, my, btn);
    }
}
```

**细节与特殊情况**：

- `root`、`overlays`、`interactionManager` 三个字段要写在你自己的屏幕里。`FluentScreen` 本身不持有这三个字段，它只提供默认背景（全景 + 模糊）和 `mouseMoved` 悬停驱动，字段由谁创建、谁销毁属于所有权模型；若在 `FluentScreen` 里找不到现成的 `root` 字段，打开它的源文件看暴露的成员即可。所有权的完整说明见[根树与层级系统](../Contributor/contributor.RootTreeAndLayers.md)。
- `EntryRow` 把标签放左、控件放右时，按 `left(...)`、`right(...)` 的添加顺序归入左右两侧；尺寸规则见[布局容器](developer.Layout.md)的 EntryRow 一节。
- 改了滑块值、切了开关，布局却没更新：链式 setter（`.value(...)`、`.on(...)`）已经替你调用 `markDirty()`，只有绕过 setter 直接给字段赋值才会漏标——裸赋值必须手动补 `markDirty()`，规则见[布局系统](../Contributor/contributor.LayoutSystem.md)。

---

### 表单验证

带验证逻辑的表单把「输入 → 校验 → 启用提交」串在 `onChanged` 上：

```java
StackPanel form = new StackPanel(Orientation.VERTICAL)
    .size(300, 200)
    .spacing(8);

TextBox nameInput = new TextBox(200, 20)
    .placeholder("Enter name...")
    .onChanged(v -> validateForm());

TextBox emailInput = new TextBox(200, 20)
    .placeholder("Enter email...")
    .onChanged(v -> validateForm());

Button submitBtn = new Button("Submit", 100, 24)
    .action(() -> submitForm());

form.add(new EntryRow(280, 80).left(new Text("Name")).right(nameInput));
form.add(new EntryRow(280, 80).left(new Text("Email")).right(emailInput));
form.add(submitBtn);

// 验证逻辑
private void validateForm() {
    boolean valid = !nameInput.text().isEmpty() && emailInput.text().contains("@");
    submitBtn.setEnabled(valid);
}
```

**细节与特殊情况**：

- 校验失败时希望提交按钮变灰：`setEnabled(false)` 让按钮忽略点击并渲染禁用态，你只需在每次 `onChanged` 里重算 `valid`；按钮还能点，就确认你调用的是 `setEnabled` 而不是只改了颜色字段。
- 在 `onChanged` 回调里改其它元素的尺寸时，改尺寸的链式 setter 自动 `markDirty()`，但回调里直接赋值给字段不会重算布局；表单高度卡住，就对可疑赋值点检查它是否走了 setter（见[布局系统](../Contributor/contributor.LayoutSystem.md)）。

---

### 模态对话框

对话框就是一个普通面板，经 `InteractionManager.active.overlays()` 的全参 `push` 推成模态——挡鼠标、点外部不关：

```java
StackPanel dialog = new StackPanel(Orientation.VERTICAL)
    .size(300, 150)
    .bgColor(0xFF1E1E1E);

dialog.add(new Text("Delete this item?"));
dialog.add(new StackPanel(Orientation.HORIZONTAL)
    .spacing(8)
    .add(new Button("Yes", 100, 24).action(() -> { deleteItem(); closeDialog(); }))
    .add(new Button("No", 100, 24).action(() -> closeDialog())));

// 全参：blocksMouse=true 吸收事件，dismissOnOutsideClick=false 不自动关闭
InteractionManager.active.overlays().push(dialog, null, true, false);
```

确认框这样推是为了挡住底下输入、只随自己的按钮关闭；两个开关的取值与全参语义见[覆盖层](developer.Overlays.md)。

提示类浮层则相反：单参 `overlays().push(el)` 推入即带 `dismissOnOutsideClick=true`，外部的明确输入会路由到浮层的 `onOutsideInteraction()` 钩子让它收起自己，`OverlayElement` 的该标志默认也为 `true`；外部关闭跑在点击分发之前（分发中诞生的浮层免疫本次关闭），顺序细节见[交互引擎](../Contributor/contributor.InteractionManager.md)。

---

### 动态列表

运行时增删条目，关键是每次改动后触发重新布局：

```java
StackPanel list = new StackPanel(Orientation.VERTICAL)
    .size(300, 400)
    .spacing(4)
    .overflow(OverflowMode.SCROLL)
    .scrollbar(true);

// 动态添加项目
void addItem(String item) {
    list.add(new Button(item, 280, 24)
        .action(() -> { /* 处理项目点击 */ }));
    list.markDirty();  // 触发重新布局
}

// 删除项目
void removeItem(int index) {
    if (index < list.children().size()) {
        list.children().remove(index);
        list.markDirty();
    }
}
```

**细节与特殊情况**：

- 增删的是 `children()` 列表本身而不是某个元素的属性时：`add(...)` 与链式属性 setter 都会自动标脏，直接操作 `children()` 集合不会，所以示例在删除后手动调用 `list.markDirty()`；列表多一行空白或少一行，打印 `list.isDirty()`，若改动后仍为 `false` 说明绕过了标脏路径，标脏如何沿父链传播见[布局系统](../Contributor/contributor.LayoutSystem.md)。
- 条目很多需要滚动：`overflow(OverflowMode.SCROLL)` 配合 `scrollbar(true)` 让容器自己管理滚动偏移，你不需要手动裁剪；滚动条不出现，就确认两个开关都已设置，语义详见[布局容器](developer.Layout.md)。

---

### 可拖拽面板

面板在标题栏按下后接管鼠标，拖动期间跟随光标：

```java
public class DraggablePanel extends StackPanel {
    private boolean dragging;
    private double dragOffsetX, dragOffsetY;

    public DraggablePanel(int w, int h) {
        super(Orientation.VERTICAL);
        size(w, h);
    }

    @Override public boolean mouseClicked(double mx, double my, int btn) {
        if (btn == 0 && inTitleBar(mx, my)) {
            InteractionManager.active.requestMouseCapture(this);
            dragOffsetX = mx - getAbsoluteX();
            dragOffsetY = my - getAbsoluteY();
            dragging = true;
            return true;
        }
        return super.mouseClicked(mx, my, btn);
    }

    @Override public boolean mouseDragged(double mx, double my, int btn, double dx, double dy) {
        if (dragging) {
            setPos((int) (mx - dragOffsetX), (int) (my - dragOffsetY));
            return true;
        }
        return super.mouseDragged(mx, my, btn, dx, dy);
    }

    @Override public boolean mouseReleased(double mx, double my, int btn) {
        if (dragging) { dragging = false; return true; }
        return super.mouseReleased(mx, my, btn);
    }

    private boolean inTitleBar(double mx, double my) {
        int ax = getAbsoluteX(), ay = getAbsoluteY();
        return mx >= ax && mx <= ax + width && my >= ay && my <= ay + 30;  // 30px 标题栏
    }
}
```

**细节与特殊情况**：

- 光标拖出面板边界还要继续拖时，`requestMouseCapture(this)` 把后续拖动/抬起事件定向给你，不再走常规命中分发；拖到一半松手但面板还在跟，检查 `mouseReleased` 里是否清掉了 `dragging`——捕获何时被内部释放（例如属主不可见时自动清除）的规则在[交互引擎](../Contributor/contributor.InteractionManager.md)。
- 标题栏区域要随内容变化时，把 `inTitleBar` 换成你自己的几何判断即可，命中形状的职责边界见下一节「碰撞检测覆盖」；改了判断却点不中，临时打印 `getAbsoluteX/Y` 与宽高，核对坐标系。

---

### 自定义组件

继承 `Element` 实现一个色块组件，固定尺寸不需要测量：

```java
public class ColorSwatch extends Element<ColorSwatch> {
    private int color;
    private Animator hoverAnim = new Animator();
    private Runnable onClick;

    public ColorSwatch(int color, int size) {
        super(size, size);
        this.color = color;
    }

    public ColorSwatch onClick(Runnable r) { this.onClick = r; return this; }

    @Override protected void measure() {}  // 固定尺寸，无需测量

    @Override
    public void extractRenderState(GuiGraphicsExtractor e, int mx, int my, float d) {
        if (!visible || font == null) return;
        int ax = getAbsoluteX(), ay = getAbsoluteY();
        float hov = hoverAnim.get();
        int borderColor = Colors.lerp(0xFF555555, 0xFF3B82F6, hov);
        e.fill(ax - 1, ay - 1, ax + width + 1, ay + height + 1, borderColor);
        e.fill(ax, ay, ax + width, ay + height, color);
    }

    @Override public boolean mouseClicked(double mx, double my, int btn) {
        if (btn == 0 && Element.isHit(this, mx, my)) {
            if (onClick != null) onClick.run();
            return true;
        }
        return false;
    }

    @Override public void mouseEntered(double mx, double my) {
        hoverAnim.to(1f, 120, Easing.EASE_OUT_CUBIC);
    }

    @Override public void mouseExited() {
        hoverAnim.to(0f, 120, Easing.EASE_OUT_CUBIC);
    }
}
```

**细节与特殊情况**：

- 组件尺寸固定、不参与父级重算时，`measure()` 留空即可，父容器按构造时给的宽高排列它；父级重排后色块位置不对，确认尺寸变更走的是 `size(...)` 等链式 setter（会标脏），而不是裸字段赋值——裸赋值跳过标脏的后果与排查方式见[布局系统](../Contributor/contributor.LayoutSystem.md)。
- 悬停/点击需要动画与回调时，`mouseEntered`/`mouseExited` 驱动 `Animator`，`mouseClicked` 用 `Element.isHit` 复核形状后消费事件并返回 `true`；没点中却触发了回调，`isHit` 内部先做形状命中再做裁剪边界检查，组成细节见[交互引擎](../Contributor/contributor.InteractionManager.md)。

---

### 自定义布局容器

当线性排列满足不了你时，继承 `LayoutElement` 自己实现测量与排列：

```java
public class MyLayout extends LayoutElement<MyLayout> {
    private boolean autoWidth, autoHeight;

    @Override protected void measure() {
        // 计算子元素所需的总尺寸
        int totalWidth = 0;
        int maxHeight = 0;
        for (Element<?> child : children) {
            if (!child.isVisible()) continue;
            child.layout();
            totalWidth += child.getWidth() + child.getMargin().horizontal();
            maxHeight = Math.max(maxHeight, child.getHeight() + child.getMargin().vertical());
        }
        if (autoWidth) width = totalWidth;
        if (autoHeight) height = maxHeight;
    }

    @Override protected void arrange() {
        // 定位子元素
        int cursor = 0;
        for (Element<?> child : children) {
            if (!child.isVisible()) continue;
            Margin m = child.getMargin();
            child.setPos(cursor + m.left(), m.top());
            cursor += child.getWidth() + m.horizontal();
        }
    }
}
```

**细节与特殊情况**：

- 需要实现 StackPanel 未提供的排列算法时，惰性布局把工作分成两步——`measure()` 计算元素自身所需尺寸，`arrange()` 确定每个子元素的摆放位置，两者都由 `layout()` 在标脏后调用；两个阶段都要跳过 `!child.isVisible()` 的子元素，否则隐藏的子元素仍占了空间，检查你的 `measure()`/`arrange()` 是否都有可见性跳过，照示例即可。
- 子元素增删后容器尺寸没变时，容器的 `dirty` 沿父链传播后才会重跑测量与排列，裸改 `children` 不标脏；调用了 `child.layout()` 仍不对，打印容器 `isDirty()`，标脏传播见[布局系统](../Contributor/contributor.LayoutSystem.md)。

---

### 碰撞检测覆盖

覆盖 `shapeHit` 实现自定义命中形状（例如圆角矩形）：

```java
@Override public boolean shapeHit(double mx, double my) {
    int ax = getAbsoluteX(), ay = getAbsoluteY();
    // 检查点是否在圆角矩形内
    return isInsideRoundedRect(mx, my, ax, ay, width, height, cornerRadius);
}
```

**细节与特殊情况**：

- **不变量**：只覆盖 `shapeHit`（H1 层），**绝不覆盖 `isHit`（L1 层）**。`isHit` 把「形状命中」与「祖先裁剪边界检查」组合成统一谓词；你一旦覆写它，裁剪语义就丢了。
- 你的组件是圆形、圆角或带缺口的形状时，分发、悬停、外部关闭都经由 `isHit` → `shapeHit` 这条链，自定义形状只需判定该点是否落在组件自身形状内，裁剪与树搜索由框架补上；滚动区域外仍算命中，确认你没有覆写 `isHit`——打开 `Element.isHit` 的实现即可看到它在形状命中之后还做裁剪边界检查。各层（H0/H1/L1/H3/L3/H5）的完整定义在[交互引擎](../Contributor/contributor.InteractionManager.md)。
- 改了 `shapeHit` 却没效果时，命中查询每次实时调用 `shapeHit`、不缓存，也不需要标脏；先核对坐标（`getAbsoluteX/Y`）再核对几何公式。

---

## 相关文档

- [核心概念](developer.CoreConcepts.md) — 元素层次、链式 API 规则、静态文本 `Text` 的实现配方
- [布局容器](developer.Layout.md) — StackPanel / Canvas / EntryRow 的排列与尺寸规则
- [UI 组件](developer.Components.md) — 15 个现成组件的构造与关键 API
- [交互与事件](developer.Interaction.md) — 输入转发、悬停与焦点的使用者口径
- [覆盖层与浮动元素](developer.Overlays.md) — 推送覆盖层与模态开关对照
- [常见实现模式（Contributor）](../Contributor/contributor.CommonPatterns.md) — 内部实现视角的同名模式集
- [交互引擎](../Contributor/contributor.InteractionManager.md) — 命中分层与分发优先级（H0/H1/L1/H3/L3/H5）
