# 交互引擎

> [← 返回索引](contributor.index.md)

> **视角**：本文写给要修改或排查输入路由的贡献者——所有鼠标、键盘、焦点与覆盖层事件都从 `InteractionManager` 这一个入口进入框架。本文回答了一次点击按什么优先级依次流过捕获、挂起、外部关闭、覆盖层与根树，命中检测 H0/H1/L1/H3/L3/H5 各层各管什么、该覆写哪一层，焦点与鼠标捕获的状态由谁持有和清除。

---

## InteractionManager

**整个框架的单一事件入口点**。`Screen` 仅转发事件；所有路由逻辑都在这里。

```java
public class InteractionManager {
    private final LayoutElement<?> root;        // 根元素树
    private final OverlayManager overlays;      // 覆盖层系统（借用引用）
    private Focusable focusedTarget;            // 当前焦点（单一目标）
    private Element<?> pressOwner;              // 当前按下目标
    private Element<?> mouseCapture;            // 拖拽捕获所有者
    private int suspendLevel;                   // 全局挂起计数器
    public static InteractionManager active;    // 全局单例
}
```

### 初始化

在 Screen 子类中:

```java
@Override protected void init() {
    overlays = new OverlayManager();
    interactionManager = new InteractionManager(root, overlays);
}

// 将所有输入事件转发给 interactionManager
@Override public boolean mouseClicked(double mx, double my, int btn) {
    return interactionManager != null && interactionManager.mouseClicked(mx, my, btn);
}
```

---

## 碰撞检测 (H0/H1/L1/H3/L3/H5)

碰撞检测按从简单到复杂的层次分层:

| 层级 | 方法 | 描述 |
|------|------|------|
| **H0** | `Element.rectHit(el, mx, my)` | 纯几何矩形命中。**不可覆盖。** |
| **H1** | `el.shapeHit(mx, my)` | 有效形状命中。**唯一可覆盖的点。** 默认 = H0。用于动画几何形状。 |
| **L1** | `Element.isHit(el, mx, my)` | 形状命中 **∩** 祖先裁剪边界。统一谓词，用于分发门控、外部关闭和块查询。 |
| **H3** | `HitTest.hitOrder/hitPath/topmost` | 单树搜索。`hitOrder` = 广度优先（所有命中，自上而下）。`hitPath` = 深度优先（根→最深）。`topmost` = 路径终点。 |
| **L3** | `topmostAnywhere(mx, my)` | 全 UI 搜索：先覆盖层树（topmostInTree），再根树。 |
| **H5** | `OverlayTree.anyNode(predicate)` | 布尔 DFS 组合器，用于块/存在查询。 |

**关键不变量**: `isHit` = `shapeHit(mx, my) && isMouseWithinClipBounds(mx, my)`。裁剪边界检查沿父元素链向上查找 `HIDDEN` 或 `SCROLL` 容器，并验证点在其边界内。

---

## 鼠标分发优先级

`mouseClicked` 按固定优先级顺序处理（第一个 `true` 获胜）:

```
0. BLOCK_RIGHT 守卫        — 如果 pressOwner 有 BLOCK_RIGHT，右键事件不再派发
1. mouseCapture            — 被捕获元素获得所有事件（忽略碰撞检测）
2. suspendLevel > 0        — 跳过所有内容，返回 false
3. dismissOverlaysOutside  — 在分发前通知覆盖层外部交互
4. L3 最高命中             — 整个 UI 的单次碰撞检测（工具提示关闭遍历）
5. 覆盖层树 DFS            — 根反向顺序，子优先，元素优先然后 blocksMouse 吸收
6. 焦点转移                — 命中焦点元素 → 获取焦点；未命中焦点族 → 取消焦点
7. 根元素树                — HitTest.hitOrder 分发，在首次命中时消费
8. 按下/捕获簿记
```

**mouseReleased / mouseDragged / mouseScrolled** 遵循相同的主干: 捕获 → 挂起 → 关闭 → 覆盖层 DFS → 根。关键区别: 覆盖层 DFS `guard` 是纯命中门控（released/dragged/scrolled 没有 blocksMouse 吸收）。

---

## 焦点系统

```java
public interface Focusable {
    boolean isFocused();
    void defocus();  // "放弃与位置无关的事件接收权"
}
```

- **单一目标**: 任何时候最多一个 `focusedTarget`
- **点击外部取消焦点**: 点击焦点族外部触发 `defocus()`
- **焦点族**: `FocusableElement.focusFamily` 是一个 `Set<Element<?>>`（基于标识）。族内的元素被点击时不会触发取消焦点。用于: TextBox 的上下文菜单、AutoCompleteBox 的下拉菜单。
- **键盘路由**: `keyPressed` / `charTyped` / `preeditUpdated` 仅发送给 `focusedTarget`（如果仍处于焦点状态）
- **无注册表**: 焦点通过 `setFocusTarget` / `clearFocusTarget` 设置/清除，使用标识比较

---

## 鼠标捕获

拖拽操作的两阶段激活:

```java
// 阶段 1: 请求（在 mouseClicked 中）
InteractionManager.active.requestMouseCapture(this);  // pendingCapture = this

// 阶段 2: 激活（在下一次 mouseClicked 命中时）
// mouseCapture 变为激活状态，捕获坐标被记录
```

捕获期间:

- `mouseClicked`, `mouseDragged`, `mouseScrolled` 直接发送给捕获所有者（无碰撞检测）
- `mouseReleased` 发送给捕获所有者然后自动释放
- 合成 `mouseEntered/mouseExited` 事件基于光标是否在捕获所有者边界内生成

查询 API: `isMouseCaptured()`, `mouseCaptureOwner()`, `captureStartX/Y()`, `captureDeltaX/Y()`, `captureDX/DY()`。

---

## 相关文档

- [元素系统](contributor.ElementSystem.md) — pressFlags 位标志定义
- [覆盖层系统](contributor.OverlaySystem.md) — 覆盖层 DFS 分发
- [根树与层级系统](contributor.RootTreeAndLayers.md) — 输入流水线
- [Developer: 交互与事件](../Developer/developer.Interaction.md) — 只想把 Screen 输入转发进来的使用侧口径
