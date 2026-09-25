# 覆盖层系统

> [← 返回索引](contributor.index.md)
>
> **视角**：本文写给要改动覆盖层推入、弹出与渲染逻辑的贡献者——覆盖层是一棵与根树并列的多根森林，所有权在 Screen，`InteractionManager` 只借引用做路由。本文回答了 `OverlayNode` 上各字段（`blocksMouse`、`dismissOnOutsideClick`、`primaryClass`）如何决定模态与外部关闭行为，同类替换与重新推送各做了什么，覆盖层在渲染和输入两条流水线里各排在根树的哪一侧。

---

## OverlayTree

一个**多根森林**结构的覆盖层元素集合。每个节点用元数据包装一个 `Element`：

```java
public static final class OverlayNode {
    public final Element<?> element;
    public OverlayNode parent;                      // 可变（用于同类替换）
    public final List<OverlayNode> children;
    public final Class<?> primaryClass;             // 同类替换的快照
    public final boolean blocksMouse;               // 模态: 吸收事件
    public final boolean dismissOnOutsideClick;     // 外部交互时自动关闭
}
```

### 关键行为

- **添加顺序 = 视觉堆叠**：最后添加的根 = 最顶层。子元素继承父元素的堆叠位置。
- **同类替换**：如果 `child` 和 `anchor` 是同一个运行时类，`child` 替换 `anchor` 并继承 anchor 的子元素（用于更新下拉菜单内容而不丢失嵌套工具提示）。
- **重新推送 = 移动**：如果 `child` 已在树中，它会先被分离然后重新插入。

---

## OverlayManager

由 `Screen` 拥有。包装 `OverlayTree` + 推送/移除 + 渲染入口点。

```java
public final class OverlayManager {
    private final OverlayTree tree;
    public OverlayTree tree() { return tree; }
    public OverlayNode push(Element<?> child, ...) { ... }
    public boolean remove(Element<?> el) { ... }
    public void renderOverlay(GuiGraphicsExtractor e, int mx, int my, float d) { ... }
}
```

`InteractionManager` 仅借用引用进行路由——它**不**拥有或管理覆盖层生命周期。组件侧的完整分层关系如下：

```
组件 (Tooltip / SelectDropdown / AutoCompleteBox / OverlayElement)
  │  经 InteractionManager.active.overlays() 取借用引用
  ▼
OverlayManager          ← 所有权：Screen；增删入口 push/remove；渲染入口 renderOverlay
  ▼
OverlayTree             ← 纯数据结构：多根森林、索引、遍历算法

InteractionManager      ← 仅输入路由：分发 / 清扫 / 命中（overlays.tree().…）
```

---

## 覆盖层生命周期

```
show()/open()  →  removeFromParent()  →  pushToActiveManager(blocksMouse)
                                               ↓
                                         open = true
                                               ↓
                                     [参与输入 DFS / 外部关闭 / tickAll / renderOverlay]
                                               ↓
close()        →  visible = false, open = false, releasePressOwnerIfOwnerIs(this)
                                               ↓
overlays().remove  →  从树中分离 + 递归清理索引
```

---

## blocksMouse 与模态语义

| `blocksMouse` | `dismissOnOutsideClick` | 行为 | 示例 |
|---------------|------------------------|------|------|
| `false` | `false` | 被动：对输入透明，不自动关闭 | Tooltip |
| `false` | `true` | 透明，外部交互时自动关闭 | MessageFlyout |
| `true` | `false` | 模态：吸收事件，不自动关闭 | Dialog（有关闭按钮） |
| `true` | `true` | 模态：吸收事件，外部交互时自动关闭 | ContextMenu |

**渲染**：覆盖层树在根树**之后**渲染（先根，然后按添加顺序渲染覆盖层，父元素优先）。覆盖层始终显示在元素树之上。

**输入**：覆盖层在根树**之前**分发（反向顺序：最新覆盖层优先）。`blocksMouse=true` 的节点吸收未消费的事件，阻止它们到达更低的覆盖层或根树。

---

## 相关文档

- [交互引擎](contributor.InteractionManager.md) — 覆盖层 DFS 分发细节
- [根树与层级系统](contributor.RootTreeAndLayers.md) — 渲染/输入流水线中的覆盖层
- [元素系统](contributor.ElementSystem.md) — OverlayElement 基类
- [Developer: 覆盖层与浮动元素](../Developer/developer.Overlays.md) — 四象限的使用者口径
