# 核心概念

> [← 返回索引](developer.index.md)
>
> **视角**：本文写给已经把界面跑起来、想弄懂框架怎么组织的开发者——先看清类的层次，再学怎么用链式 API 搭界面，最后拿到静态文本的抄用配方。本文回答了元素与组件的继承层次长什么样、链式 setter 为什么必须用、静态文本该抄哪份实现（框架没有内置文本组件）、一个元素能接哪些输入回调、这些回调由谁调用。

前置：走完 [快速开始](developer.QuickStart.md) 的最小闭环。

---

## 元素与组件层次

框架里每一个可见对象都是 `Element` 的实例，它自带几何（位置、宽高）、外边距、可见性、字体与输入回调。需要装子元素的容器再分出 `LayoutElement` 一支；需要悬停提示的控件继承 `TooltippingElement`，其中要收键盘的再下沉到 `FocusableElement`；要走"弹出—点外关闭"生命周期的浮层继承 `OverlayElement`。现成组件挂在对应能力的基类下，自定义组件时按同样的规矩选父类：

```
Element<T>                                几何、命中、输入回调
├── LayoutElement<T>                       持有 children、滚动、zIndex 排序
│   ├── StackPanel                         一行/一列线性排列
│   ├── Canvas                             自由定位 + 9 锚点
│   └── EntryRow                           左标签、右控件的两列行
├── TooltippingElement<T>                  悬停弹出 tooltip
│   ├── Toggle / Slider / SelectBox        开关、滑块、复选
│   ├── ListView<T> ── ItemList<T>         可滚动列表 → 可增删列表
│   ├── ItemView                           Minecraft 物品格
│   ├── SelectDropdown                     下拉选项
│   └── FocusableElement<T>                焦点 + 键盘/IME 输入
│       ├── TextBox                        带输入法的文本框
│       ├── Stepper                        数字步进器
│       └── AutoCompleteBox                自动补全输入框
├── OverlayElement<T>                      浮层生命周期（开/关/点外关闭）
│   ├── ContextMenu                        右键菜单
│   └── MessageFlyout                      Toast 通知
├── Button / Tooltip / ProgressBar         直接继承 Element 的独立组件
```

自定义组件按能力选父类：`LayoutElement` 持有 children，`TooltippingElement` 提供悬停提示，`FocusableElement` 承接键盘输入，`OverlayElement` 管理浮层的开/关与点外关闭，缺哪项能力就选哪个基类。`Tooltip` 与 `ProgressBar` 直接继承 `Element`，`SelectDropdown` 继承 `TooltippingElement`，`ItemList` 继承 `ListView`。

---

## 链式 API

看清层次之后，搭界面就靠链式 API：`Element` 上修改状态的方法都返回自身（自界定泛型把它转成具体子类型），所以能一路点下去。下面这段把一个按钮的文案、动作、外边距、层级一次配好，并演示禁用：

```java
Button save = new Button("保存", 120, 24)
    .action(() -> doSomething())
    .margin(Margin.symmetric(4, 8))
    .zIndex(10);
save.setEnabled(false);   // setEnabled 返回 void，是单独调用的状态开关，接不进链上
```

链上的每个方法都返回 `save` 自己，才能连着写；`setEnabled` 只改状态、不返回值，必须单独一句。需要一行静态文字时用 `new Text("音量", 120)`（实现配方见下一节），它同样能接 `.margin(...)`、`.zIndex(...)` 这类 `Element` 链式方法。

改尺寸、边距、可见性只走 setter、不要碰字段——这条规则的完整说法放在下面"setter 不变量"一节，链式写法本身就是走 setter。

---

## 静态文本：Text 配方（全库权威）

框架**没有内置任何静态文本组件**：源码中没有对应的类声明，画一行静态文字的正确做法是自己写一个继承 `Element` 的小类，用元素的 `font` 字段调用绘制接口。下面这份实现是全库统一的配方：其他文档里的 `new Text(...)` 都指它，本文内部也直接使用它；要改构造签名，所有引用处都要跟着改。

绘制接口不是臆造的：`Button` 画按钮文字用的就是 `GuiGraphicsExtractor` 的 `e.text(font, 文本, x, y, color)`——先 `font.width(...)` 量出文字宽度做水平居中，再调 `e.text(...)`；`ListView` 画行文字同样调 `e.text(...)`，传的是 `String`。`Text` 照这条真实路径实现：

```java
public class Text extends Element<Text> {
    private String content;
    private int color = 0xFFFFFFFF;

    public Text(String content, int width) {
        super(width, 9);   // 高度先按默认行高给，measure() 在有字体时校正
        this.content = content;
    }

    public Text color(int c) { color = c; return this; }

    @Override protected void measure() {
        if (font == null) font = net.minecraft.client.Minecraft.getInstance().font;
        height = font.lineHeight;   // 行高以实际字体为准
    }

    @Override public void extractRenderState(GuiGraphicsExtractor e, int mx, int my, float d) {
        if (!visible || font == null) return;   // 与 Button 同款守卫：没字体不画
        layout();
        e.text(font, content, getAbsoluteX(), getAbsoluteY(), color);
    }
}
```

`measure()` 在字体缺失时回退到游戏默认字体再按 `font.lineHeight` 定高——这个回退与 `MessageFlyout` 的做法一致，所以 `new Text("Resolution", 120)` 不额外 `.font(font)` 也能画。`extractRenderState` 顶部的守卫照抄 `Button` 开头的模式；`measure()` 本身可空——如果你在构造器里就把宽高定死了，留一个空实现也可以。用法与普通组件相同：`root.add(new Text("标题", 200))`。

---

## setter 不变量（使用侧）

**规则**：改宽高、尺寸、外边距、可见性时，一律调链式 setter：`.width(...)`、`.height(...)`、`.size(...)`、`.margin(...)`、`.visible(...)`，不要直接给字段赋值（`width = 100` 这种写法）。这些 setter 在改值的同时会把元素标脏（`markDirty`）并沿父链冒泡，下一帧布局才重新测量排列；直接写字段跳过标脏。

**用错会怎样**：字段值确实变了，但界面保持不变——直到其他操作恰好把该子树标脏，尺寸才更新为新值。排查"改了宽高没反应"时先检查是不是绕过了 setter。

布局引擎内部如何冒泡、何时重排、坐标怎么换算，机制细节见 [布局系统](../Contributor/contributor.LayoutSystem.md)，本文不重复那些实现细节。

---

## 字体、可见性与外边距

大多数组件在 `font == null` 时整个 `extractRenderState` 直接返回——连背景带文字一起不画（`Button.extractRenderState` 开头就是这个守卫）。构建时用 `.font(font)` 把 Screen 的字体交给要显示文字的元素；`MessageFlyout`、上一节的 `Text` 这类组件会在内部回退到游戏默认字体。自定义组件照抄 `if (!visible || font == null) return;` 开头。换字体不改几何，所以 `font()` 不触发重排——这与 setter 不变量不冲突（见 [元素系统](../Contributor/contributor.ElementSystem.md)）。

可见性与层级各管一件事：`.visible(false)` 隐藏整个子树（不渲染、不参与命中）；`.zIndex(n)` 只在**同一个父元素内**比较——越高画得越晚、显示越靠上、命中越优先，跨父元素想置顶请改用浮层（见 [覆盖层与浮动元素](developer.Overlays.md)）。

外边距参与父容器的测量与排列（StackPanel 会把子元素的 margin 计入间距）：`Margin.all(8)` 四边 8px，`Margin.symmetric(4, 8)` 上下 4 左右 8，`new Margin(top, right, bottom, left)` 各边独立。

---

## 输入回调：元素能接什么、谁来调

每个 `Element` 都可以覆写下面这些输入回调（真实清单如下）：

- 按下 / 抬起 / 拖拽 / 滚轮：`mouseClicked`、`mouseReleased`、`mouseDragged`、`mouseScrolled`，均返回 `boolean`，返回 `true` 表示消费本次输入。
- 悬停进出与移动：`mouseEntered`、`mouseMoved`、`mouseExited`。
- 浮层外部交互：`onOutsideInteraction`，在元素挂在浮层树上、且一次**明确交互**（按下/抬起/拖拽/滚轮）落在它命中区之外时被调用，"点外面关闭"就靠它；纯悬停不触发。

**谁调用它们（只到这一层）**：`Screen` 子类先把 Minecraft 的输入转发给 `InteractionManager`——7 个转发方法、各自漏转的症状、基类已代办的边界，清单见 [快速开始](developer.QuickStart.md)；`InteractionManager` 再按命中链与焦点把上面这些回调派给树上的元素——分发顺序与命中链见 [交互引擎](../Contributor/contributor.InteractionManager.md)。本文不展开分发算法。

---

## 不变量

- 静态文本没有内置组件：写框架里不存在的文本标签类直接编译失败；抄本文的 `Text` 配方，或在自己工程里维护同名类。
- 尺寸/边距/可见性绕过 setter 直写字段 → 字段变了、布局不动，直到其他操作标脏后才更新。
- 文本元素忘 `.font(font)`（且组件自身无回退）→ 组件隐形：`font == null` 守卫直接跳过整个绘制。
- `zIndex` 拿去跨父比较 → 不生效；同父内才排序，跨层置顶改用浮层。
- 把 `setEnabled` 这类返回 `void` 的方法接进链 → 编译错误；它单独调用。

### 连带影响

- `Text` 配方是全库静态文本的单一权威：改它的构造签名或绘制方式，会波及所有写 `new Text(...)` 的文档与示例（含 [布局容器](developer.Layout.md) 的 EntryRow 示例）。
- 继承层次图与源码类声明一一对应；给新组件换基类时，本图与 [UI 组件](developer.Components.md) 的组件表要同步，否则"选父类"的指导会指向错误能力。
- setter 不变量依赖 [布局系统](../Contributor/contributor.LayoutSystem.md) 的 `markDirty` 机制——那边改了标脏时机，本文的使用侧表述要跟着改。
- `Element` 的回调清单若增删，本文"输入回调"一节与 [快速开始](developer.QuickStart.md) 的转发清单要一起对齐。

---

## 相关文档

- [快速开始](developer.QuickStart.md) — 7 个输入转发方法与最小闭环
- [布局容器](developer.Layout.md) — 用本文的概念组织界面
- [UI 组件](developer.Components.md) — 现成组件的构造器与事件
- [架构: 元素系统](../Contributor/contributor.ElementSystem.md) — Element 内部字段与实现细节
- [架构: 布局系统](../Contributor/contributor.LayoutSystem.md) — 惰性布局的冒泡机制与 measure/arrange 公式
- [架构: 交互引擎](../Contributor/contributor.InteractionManager.md) — 输入分发优先级与命中链标签表
