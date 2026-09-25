# 常见实现模式

> [← 返回索引](contributor.index.md)
>
> **视角**：要向框架**添加新组件、写自定义容器、扩展开层与碰撞**的贡献者——本文说明新代码该长什么样、按什么流程落进框架。本文回答了添加组件的完整可执行步骤、自定义布局容器的实现契约、碰撞该覆写哪个方法、覆盖层浮层怎么推怎么关、组件内动画怎么接。

前置：[元素系统](contributor.ElementSystem.md)（基类字段与事件签名）、[布局系统](contributor.LayoutSystem.md)（measure/arrange 契约）。

---

## 添加新组件

框架里每加入一个控件都走同一条流水线。**[`Button`](../../src/client/java/xianfish/fluentui/client/ui/component/Button.java) 就是按这三步（带配色的再仿 record）落进 `component` 包的**（空 `measure`、绘制方法、事件方法、配色 record 一应俱全）。

### 步骤

1. **选择基类**：
   - `Element<T>` — 简单组件（无工具提示、无焦点）
   - `TooltippingElement<T>` — 需要工具提示
   - `FocusableElement<T>` — 需要键盘输入
   - `OverlayElement<T>` — 需要覆盖层生命周期

2. **实现必要方法**：
   - `measure()` — 测量自身尺寸；固定尺寸留空实现（`Button` 即如此）
   - `extractRenderState()` — 绘制组件，入口处做 `visible`/`font` 空值守卫，并先调 `layout()`
   - 事件方法 — 按需覆写 `mouseClicked`、`mouseReleased`、`mouseDragged`、`mouseScrolled`、`mouseEntered`、`mouseMoved`、`mouseExited`（签名以 [元素系统](contributor.ElementSystem.md) 为准）

3. **添加到 component 包**：`xianfish.fluentui.client.ui.component`

带配色的组件再仿照 `Button` 定义一个 `XxxColors` record 并提供 `blue()` 默认配色工厂，构造函数给出「带 colors / 不带 colors」两组重载（`String` 与 `Component` 各一份）。

### 示例

下面这个色板组件把三步走完：固定尺寸所以 `measure` 留空；绘制在 `extractRenderState` 里完成；点击与悬停走事件方法。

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

**特殊情况：悬停动画有两种驱动方式**。本例用 `mouseEntered`/`mouseExited` 事件驱动 `hoverAnim`，这两个回调由交互引擎在光标进出时派发；`Button`、`ItemView` 则选择在 `extractRenderState` 里按帧轮询 `InteractionManager.hovering(...)`，状态变化时再 `animate`/`set`。两种都成立——事件驱动写法短，轮询驱动对「程序性改状态」更稳。选择依据是同族组件——与哪一族的观感一致就采用哪一种。

---

## 创建自定义布局容器

内置容器不够用时，继承 `LayoutElement` 写自己的容器——**契约是 `measure` 只算尺寸、`arrange` 只摆位置、绘制交给子元素递归完成**，公式细节见 [布局系统](contributor.LayoutSystem.md)。下面的骨架按此契约写成，`children` 是 `LayoutElement` 的受保护子列表，`child.layout()` 用于在读尺寸前把子元素算稳：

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

**特殊情况**：`autoWidth`/`autoHeight` 不打开时，容器保持构造时给的尺寸，`measure` 只读不写。`measure` 里之所以要先 `child.layout()`，是因为子元素可能刚被改过还没重排，不先算稳读到的是旧尺寸。机制细节对照 [布局系统](contributor.LayoutSystem.md)。

---

## 扩展碰撞检测

自定义命中形状（圆角矩形、开关门限之类）时，覆写 `shapeHit`：

```java
@Override public boolean shapeHit(double mx, double my) {
    int ax = getAbsoluteX(), ay = getAbsoluteY();
    // 检查点是否在圆角矩形内
    return isInsideRoundedRect(mx, my, ax, ay, width, height, cornerRadius);
}
```

**重要**：`shapeHit` 是 **H1——唯一允许覆写的命中点**，且只涉及「形状」，不涉及裁剪与树。`isHit` 是**静态**的 L1 统一谓词（形状命中 ∩ 祖先裁剪链），它内部经由 `shapeHit` 取值——你覆写 `shapeHit` 后，分发门控、外部关闭、阻断判定**自动**采用你覆写后的新形状，不存在也不需要「覆盖 `isHit`」——它是静态方法，本就无法覆写。完整分层表（H0/H1/L1/H3/L3 各管什么）见 [交互引擎](contributor.InteractionManager.md)。

改完后点「圆角外、外接矩形内」的角落自测：组件应当毫无反应。

---

## 添加新的覆盖层类型

继承 `OverlayElement` 创建自定义浮层。注意 **`OverlayElement` 不是布局容器**（它直接挂在 `Element` 下，没有子列表），所以内容面板以字段持有、手动挂坐标链、事件手动转发：

```java
public class CustomPopup extends OverlayElement<CustomPopup> {
    private StackPanel content;

    public CustomPopup() {
        // 必须给尺寸：默认构造是 0×0，浮层永远命中不到
        super(200, 150);
        content = new StackPanel(Orientation.VERTICAL)
            .size(200, 150)
            .bgColor(0xFF1E1E1E);
        content.setParent(this); // 只挂回指：坐标链与裁剪链经此走到浮层本体
    }

    @Override
    public void extractRenderState(GuiGraphicsExtractor e, int mx, int my, float d) {
        if (!visible || font == null) return; // font 为空时守卫直接跳过绘制
        content.extractRenderState(e, mx, my, d);
    }

    @Override public boolean mouseClicked(double mx, double my, int btn) {
        if (Element.isHit(content, mx, my)) {
            // StackPanel（LayoutElement）收到后会按 HitTest 自己递归分发给命中的子控件
            return content.mouseClicked(mx, my, btn);
        }
        return false;
    }
}
```

使用方式：先摆位置再推入；`overlays().push` 的全参形式依次是 `anchor`、`blocksMouse`、`dismissOnOutsideClick`，这里传 `null, true, true`，表示「挡鼠标（模态幕布）+ 点外部自动关闭」：

```java
CustomPopup popup = new CustomPopup().font(font);
popup.setPos(x, y);
InteractionManager.active.overlays().push(popup, null, true, true);
```

`OverlayElement` 基类只提供 `dismissOnOutsideClick` 开关、`pushToActiveManager`/`removeFromActiveManager` 自挂载与 `close()` 关闭钩子，**不规定浮层何时推入**——各子类在自己的 `show()`/`open()`/`close()` 里决定（参照 `ContextMenu` 的写法：显示时先 `removeFromParent()` 脱离旧布局宿主再推入，关闭时 `removeFromActiveManager()` 卸载）。内容之所以不用 `addChild`，是因为 `OverlayElement` 没有子列表可加；坐标靠 `setParent` 的回指链换算，事件靠你收到后转发（`LayoutElement` 一侧会递归）。自测时推入浮层，点击内容里的按钮应有响应，点击浮层外应按 `dismissOnOutsideClick` 关闭。

---

## 自定义动画效果

组件内做动效的模式是「`Animator` 字段 + 状态变化时 `animate`/`to` + 绘制时 `get()`”，骨架如下（这是结构示意，真实缩放绘制需自行补全，或在覆写里组合 `super.extractRenderState(...)`）：

```java
public class AnimatedButton extends Button {
    private Animator scaleAnim = new Animator();

    public AnimatedButton(String text, int w, int h) {
        super(text, w, h);
    }

    @Override
    public void extractRenderState(GuiGraphicsExtractor e, int mx, int my, float d) {
        layout();
        float scale = 1.0f + scaleAnim.get() * 0.1f; // 缩放 1.0 ~ 1.1
        // 应用缩放绘制
        // ...
    }

    @Override public void mouseEntered(double mx, double my) {
        scaleAnim.to(1f, 200, Easing.EASE_OUT_CUBIC);
    }

    @Override public void mouseExited() {
        scaleAnim.to(0f, 200, Easing.EASE_OUT_CUBIC);
    }
}
```

### 缓动函数

可选的缓动曲线、各自形状与默认值的**取值表见 [Developer: 动画](../Developer/developer.Animation.md)**，本文不另立一份会漂移的副本；`Animator` 的时间源与懒更新机制（为什么必须每帧 `get()`）见 [动画系统](contributor.Animation.md)。

---

## 不变量

- **命中只覆写 `shapeHit`**：`rectHit`（H0）不可覆写，`isHit`（L1）是静态谓词——绕过它们另写一套命中判断，会与分发门控、外部关闭、阻断判定脱节。
- **添加组件的三步落点不变**：新组件必须进 `component` 包、必须继承四类基类之一、必须过 `measure`/`extractRenderState` 契约——不要发明第五种基类或把组件散落到其他包。
- **`OverlayElement` 不长子列表**：不要为了「方便」给它加 `addChild`；浮层的内容组织方式（字段持有 or 推入布局容器）是全框架一致的约定。
- **本文不养缓动表**：曲线取值只链 [Developer: 动画](../Developer/developer.Animation.md)，防止两份表漂移。

### 连带影响

- **改 `measure`/`arrange`/`layout` 契约**，本文全部示例与所有按此流程添加的组件一起失效，[布局系统](contributor.LayoutSystem.md) 的公式章也要同步。
- **改 `shapeHit`/`isHit` 的语义或分层命名**，波及本文「扩展碰撞检测」一节与 [交互引擎](contributor.InteractionManager.md) 的分层表；所有覆写过 `shapeHit` 的组件（如 `SelectDropdown` 的下拉面板）行为也随之变化。
- **改 `OverlayElement` 的推入/关闭钩子**（`pushToActiveManager`、`close`、`dismissOnOutsideClick`），波及 `CustomPopup` 示例与 `ContextMenu`、`SelectDropdown`、`AutoCompleteBox`、`MessageFlyout` 等全部浮层子类。
- **改 `Animator` 机制**，波及本文动画示例与所有持字段的组件，机制细节见 [动画系统](contributor.Animation.md)。

## 相关文档

- [元素系统](contributor.ElementSystem.md) — Element 基类定义与事件签名
- [布局系统](contributor.LayoutSystem.md) — measure/arrange 契约与容器公式
- [交互引擎](contributor.InteractionManager.md) — 碰撞分层权威（H0/H1/L1/H3/L3）
- [动画系统](contributor.Animation.md) — Animator 机制与不变量
- [Developer: 常见使用模式](../Developer/developer.QuickStart.md#常见使用模式) — 用户向模式（配对阅读，别走错门）
- [Developer: 动画](../Developer/developer.Animation.md) — 缓动曲线取值表
- [UI 组件](../Developer/developer.Components.md) — 现成控件的构造与事件；只想用框架搭界面时看用户向的两篇
