# 元素系统

> [← 返回索引](contributor.index.md)

---

> **视角**：本文写给需要修改元素基类行为、按下位标志（pressFlags）或容器事件分发的贡献者与维护者。本文回答了 `Element` 核心字段各管什么、pressFlags 每个位由谁在什么时机检查、`removeFromParent()` 与 `setParent()` 差在哪、改一个 setter 会波及谁。

前置：[项目概述](contributor.Overview.md)（类层次图见那篇，本文复述元素侧）。

## Element 基类

`Element<T extends Element<T>>` 是所有 UI 对象的根类。自界定泛型让每个链式 setter 返回具体的子类型，于是 `.width(80).height(20).margin(m)` 可以一气呵成地写下去。所有组件与容器最终都落到这一个类上，所以它的字段与方法是全框架的公共词汇。

### 核心字段

下面这段字段声明按源码顺序排列，注释说明各自的默认值与职责，其中 `dirty` 默认为 `true`——新元素创建时即视为需要布局：

```java
protected int x, y, width, height;    // 几何信息（相对于父元素）
protected Margin margin;               // 外边距（参与父元素的布局计算，Margin.NONE）
protected Element<?> parent;           // 父元素引用（由 LayoutElement.addChild 设置）
protected boolean visible = true;      // 可见性（隐藏 = 不渲染、不命中）
protected boolean dirty = true;        // 惰性布局标志（出生即脏）
protected int zIndex = 0;              // 同一父元素内的绘制/命中顺序
protected Font font;                   // 文本渲染字体（null = 多数组件不渲染文本）
protected Element<?> pressOwner;       // 分发期间最深层的按下目标（记在容器上）
```

`dirty` 之所以默认为 `true`，是因为构造期往往还没设置尺寸，第一次 `layout()` 必须真正跑一遍 `measure()` 与 `arrange()`，之后才由 `clearDirty()` 复位。

### 关键方法

方法表列出各方法被调用后的效果；其中 `layout()` 是布局流水线的唯一入口，完整机制归 [布局系统](contributor.LayoutSystem.md) 权威，此处只给出签名与一句话职责：

| 方法 | 用途 |
|------|------|
| `font(Font)` | 设置字体（链式 API）。注意它**不**触发 markDirty——换字体不改变几何。 |
| `size(w, h)` / `width(w)` / `height(h)` | 设置尺寸并调用 `markDirty()` |
| `margin(Margin)` | 设置外边距并调用 `markDirty()` |
| `visible(boolean)` | 显示/隐藏整个子树，并调用 `markDirty()` |
| `zIndex(int)` | 设置父元素内的绘制/命中顺序，不触发重排（绘制时按值排序） |
| `markDirty()` | 置 `dirty = true` 后沿父链向上冒泡，父容器也随之变脏 |
| `layout()` | 当 `dirty` 为真时依次执行 `measure()`、`arrange()`、`clearDirty()` |
| `measure()` | 抽象方法：测量自身所需尺寸 |
| `arrange()` | 默认空实现：安排子元素位置 |
| `extractRenderState(...)` | 抽象方法：绘制此元素 |
| `mouseClicked/Released/Dragged/Scrolled(...)` | 输入回调，默认返回 `false`，返回 `true` 表示消费 |
| `mouseEntered/mouseExited/mouseMoved(...)` | 悬停回调 |
| `tick()` | 每帧钩子，默认空实现 |

除了方法，还有两组关键的静态判定。`rectHit` 是不可覆写的矩形命中，命中链的 H0 层建立在它之上；真正允许子类定制形状的唯一覆写点是 `shapeHit`，最终的 `isHit` 等于 `shapeHit` 的结果再与裁剪区判定 `isMouseWithinClipBounds` 相与。命中链的完整层级归 [交互引擎](contributor.InteractionManager.md)。

### removeFromParent 与 setParent 的区别

`setParent(...)` 只改写 `parent` 这个反向引用，不会让原容器的 `children` 列表变化；`removeFromParent()` 则在父容器是 `LayoutElement` 时把它从 `children` 列表里真正摘除，再把 `parent` 置空。典型问题是元素迁入覆盖层树之后旧容器仍在绘制它——原因正是只调了 `setParent`：旧容器仍持有该子元素，渲染时照常绘制。因此把元素从布局树迁往覆盖层时，必须走 `removeFromParent()` 让旧宿主停止绘制，再由 `OverlayTree.push` 接管归属。

### UIPoint 锚点定位

`Element` 上定义了 `record UIPoint(int x, int y)`，并提供 `tl()`、`tr()`、`bl()`、`br()`、`center()` 五个便捷方法返回左上、右上、左下、右下、中心锚点，供需要相对某个矩形取参考点的调用方（例如 Canvas 的锚点摆放）使用。

## pressFlags：按下后的行为由位标志声明

每个元素可以用一组位标志声明按下期间输入事件的去向，InteractionManager 据此路由。这组位定义在 `Element`，语义如下：

```java
public static final int CAPTURE_DRAG    = 1 << 0;  // 拖拽继续送给 pressOwner，即使光标已移出
public static final int CAPTURE_RELEASE = 1 << 1;  // 鼠标松开仍路由给 pressOwner（默认开）
public static final int CAPTURE_SCROLL  = 1 << 2;  // 预留：按下期间滚轮跟随 pressOwner
public static final int BLOCK_HOVER     = 1 << 3;  // 按下期间屏蔽悬停（isMouseBlocked 返回真）
public static final int BLOCK_RIGHT     = 1 << 4;  // 按下期间拦截右键（btn == 1 直接消费）
```

默认值由 `pressFlags()` 返回 `CAPTURE_DRAG | CAPTURE_RELEASE`——普通元素按下后拖拽与松开都跟人，但不屏蔽悬停也不碰右键。位本身只是声明，真正决定「什么情况检查哪一位」的是 InteractionManager，对应关系是：**按下瞬间**，它在记录 pressOwner 的同时调用 `pressOwner.pressFlags()` 把位快照到自己身上；**右键分发前**，路由层检查 `BLOCK_RIGHT`——若当前有 pressOwner、位为真且按钮是右键，就直接消费不往下传；**悬停判定**时，它在 `isMouseBlocked` 里检查 `BLOCK_HOVER`——位为真则整只鼠标视为被阻断，其他元素收不到悬停；**拖拽分发**时检查 `CAPTURE_DRAG` 把事件交给 pressOwner，**松开分发**时检查 `CAPTURE_RELEASE` 并在处理后清零位。`CAPTURE_SCROLL`（`1 << 2`）目前只有定义：`mouseScrolled` 的分发路径并不读取它，所以按下期间的滚轮并不因这个位改道——改滚动捕获语义的人要先补上消费端。

以 Slider 为例看一次完整的覆写。滑条既要手指跟着拖、又不希望拖动途中冒出悬停态与右键菜单，所以它覆写为四个位的并集：

```java
@Override public int pressFlags() {
    return CAPTURE_DRAG | CAPTURE_RELEASE | BLOCK_HOVER | BLOCK_RIGHT;
}
```

于是用户按住滑条拖动时，拖拽与松开都归滑条（CAPTURE 两位），同时 `isMouseBlocked` 因 BLOCK_HOVER 返回真让别处悬停熄火，右键也在分发前被挡下不会误开上下文菜单。若要确认某个位的实际效果，在对应分发行下断点比读声明更快——位的声明在 Element，消费全在 InteractionManager。

## LayoutElement 容器

`LayoutElement<T extends LayoutElement<T>> extends Element<T>`（98 行）在元素之上增加子元素管理与滚动，是所有布局容器的共同父类。

```java
protected final List<Element<?>> children;             // 子元素列表
protected float scrollX, scrollY;                      // 当前滚动位置
protected float targetScrollX, targetScrollY;          // 平滑滚动目标
protected OverflowMode overflowMode = OverflowMode.VISIBLE;  // VISIBLE | HIDDEN | SCROLL
```

`addChild` 把子元素加入 `children`、调用 `setParent` 并 `markDirty`，三步缺一不可——少了 markDirty 父容器不会重排，少了 setParent 子元素拿不到父链。滚动采用「目标值 + 每帧追赶」的模型：`scrollTo`/`scrollBy` 只改 `targetScrollX/Y`，真正的位移在 `tick()` 里以 `scroll += (target - scroll) * 0.3` 逼近，残差小于 0.01 时直接吸附到目标，因此平滑滚动由该模型自动提供，组件无需额外实现。`overflow(v)` 改裁剪模式时同样会 markDirty。

渲染与事件也由容器统一收口。`extractRenderState` 先确保自己 `layout()`，再按 `zIndex` 排序遍历子元素、跳过不可见者。事件走 `dispatchToTopmost`：先用 `HitTest.hitOrder()` 得到自顶向下的候选序列，分发给第一个消费者，第一个返回 `true` 的获胜，后续候选不再收到——按下目标 `pressOwner` 也在 `mouseClicked` 里先清空再记为最深层命中者。

## Margin：外边距的三种写法

外边距参与父元素的布局计算（测量时把 margin 计入占用空间）。三种构造方式覆盖常见场景：

```java
element.margin(Margin.all(8));                        // 所有边 8px
element.margin(Margin.symmetric(4, 8));               // 上下 4px，左右 8px
element.margin(new Margin(top, right, bottom, left)); // 各边独立设置
```

## 不变量

- **setter 才是几何变更的唯一入口**：`width`/`height`/`size`/`margin`/`visible` 等 setter 都会调用 `markDirty()`；直接给字段赋值会跳过脏标记，父容器不会重排，界面停留在旧几何上。这条同样写在 [布局系统](contributor.LayoutSystem.md) 的不变量里，两处必须一致。
- **`markDirty()` 沿父链冒泡、`layout()` 单点执行**：脏标记传播到根为止，实际执行重排的只有 `Element.layout()` 一个入口（源码中不存在 `layoutElement()` 这样的方法，也不应自行添加）。
- **`CAPTURE_SCROLL` 没有消费端**：位已定义（`1 << 2`）但 InteractionManager 滚轮路径不读取它，该位目前不产生任何效果；若要补上消费端，需同时更新本文。
- **命中链 H0 不可覆写**：`rectHit` 是静态方法，子类只能覆写 `shapeHit`，最终 `isHit` 还要叠裁剪判定——削弱这一点会动摇整条命中链的根（命中链语义见 [交互引擎](contributor.InteractionManager.md)）。
- **`onOutsideInteraction()` 只响应明确输入**：点击、松开、拖拽、滚轮落在浮层外时由 InteractionManager 调用，悬停有意不触发；把悬停也接进来会破坏「先关闭后分发」的时序。

## 改动波及

- 改 `pressFlags()` 的默认位，全部组件的按下行为一起变——BLOCK 位一开，InteractionManager 的右键与悬停判定立刻改道。
- 改 `markDirty()` 或 `layout()` 的语义，会波及三种容器的测量排列与所有组件的尺寸，详见 [布局系统](contributor.LayoutSystem.md)。
- 改 `removeFromParent()` 的摘除条件，会波及覆盖层推入路径：迁移元素时若不再摘除，旧容器会继续绘制已迁出的子元素（渲染与输入的两棵树如何分工见 [根树与层级系统](contributor.RootTreeAndLayers.md)）。
- 改 `dispatchToTopmost` 的「首个消费者获胜」规则，会波及嵌套容器内的点击目标选择与 `pressOwner` 记录，下游行为由 [交互引擎](contributor.InteractionManager.md) 描述。
- 改 `OverlayElement.close()`（含 `releasePressOwnerIfOwnerIs` 的按下清理），会波及 SelectDropdown 等覆盖层组件的关闭时序，详见 [覆盖层系统](contributor.OverlaySystem.md)。

## 相关文档

- [布局系统](contributor.LayoutSystem.md) — 脏标记流水线、坐标系统与容器的完整机制。
- [交互引擎](contributor.InteractionManager.md) — 命中链、事件分发、焦点与捕获的权威说明。
- [覆盖层系统](contributor.OverlaySystem.md) — OverlayElement 生命周期如何扩展元素模型。
- [项目概述](contributor.Overview.md) — 继承层次总图与组件清单。
- [Developer: 核心概念](../Developer/developer.CoreConcepts.md) — 只想在界面里摆放控件时的使用侧入口
