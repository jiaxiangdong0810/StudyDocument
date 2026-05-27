# 三棵树协作 —— Element 生命周期与 RenderObject 的挂载

## 先说结论

Element 不是简单的"传话筒"，它有一套完整的生命周期状态机：`mount` → `activate` → `update` → `deactivate` → `unmount`。每一次 `setState` 触发重建，本质上都是这套生命周期在三棵树之间的**协作演出**——Widget 提供新剧本，Element 决定演员去留，RenderObject 负责实际的舞台搭建与拆除。

## 生活类比：舞台剧演员的上下场

- **`mount`**：演员首次登台，化妆、穿戏服、站到指定位置（Element 创建，RenderObject 挂载）。
- **`activate`**：演员临时下场休息，下一幕还需要他， standby（进入 Inactive，被缓存）。
- **`update`**：导演改了剧本，演员换套衣服继续演，不换人（复用 Element，更新 Widget 配置）。
- **`deactivate`**：演员这场戏结束了，下台进入后台等候区（从树上移除，进入 `_InactiveElements`）。
- **`unmount`**：后台等候区满员或确认不再需要，演员彻底离开剧组（销毁 Element，释放 RenderObject）。

## 核心原理：Element 的五个关键时刻

### 1. mount —— 三棵树的首次会师

当一个全新的 Widget 需要变成屏幕上的像素时，Flutter 会调用 `inflateWidget()`，进而触发 `Element.mount()`：

```dart
// framework.dart（极度精简）
void mount(Element? parent, Object? newSlot) {
  // 1. 建立父子关系
  _parent = parent;
  _slot = newSlot;
  _depth = parent != null ? parent.depth + 1 : 1;

  // 2. 如果是 StatefulWidget，创建 State
  if (widget is StatefulWidget) {
    _state = (widget as StatefulWidget).createState();
    _state!._element = this;
    _state!._widget = widget as StatefulWidget;
  }

  // 3. 如果是 RenderObjectWidget，创建 RenderObject
  if (widget is RenderObjectWidget) {
    _renderObject = (widget as RenderObjectWidget).createRenderObject(this);
    attachRenderObject(newSlot); // 挂到 RenderTree 上
  }

  // 4. 子节点递归挂载
  _firstChild?.mount(this, slot);
}
```

**三棵树状态**：
- Widget 树：已有配置（蓝图）。
- Element 树：新建骨架，与 Widget 绑定。
- RenderObject 树：新建实体，通过 `attachRenderObject()` 接入父 RenderObject。

### 2. update —— 旧瓶装新酒

当 `canUpdate` 返回 true 时，Element 被复用，走 `update()`：

```dart
void update(covariant Widget newWidget) {
  // 1. 更新 Widget 引用
  _widget = newWidget;

  // 2. 如果是 StatefulElement，更新 State 的 widget 引用
  if (this is StatefulElement) {
    state._widget = newWidget as StatefulWidget;
    // 注意：这里不会重建 State，只是换了配置
  }

  // 3. 如果是 RenderObjectElement，更新 RenderObject 的配置
  if (this is RenderObjectElement) {
    widget.updateRenderObject(this, renderObject);
    // 例如：Container 的 color 变了，这里只更新 paint，不重建 RenderObject
  }

  // 4. 重建子树（ComponentElement 会调用 performRebuild）
  if (this is ComponentElement) {
    performRebuild();
  }
}
```

**三棵树状态**：
- Widget 树：新实例替换旧实例（但旧实例被 GC，因为 Widget 不可变且轻量）。
- Element 树：复用旧骨架，只换身上的"配置标签"。
- RenderObject 树：保留旧实体，通过 `updateRenderObject()` 修改属性（如颜色、约束）。如果属性影响布局，会触发 `markNeedsLayout()`。

### 3. deactivate —— 进入后台等候区

当 `canUpdate` 返回 false，或者 Widget 被移除时，旧 Element 会 `deactivate()`：

```dart
void deactivate() {
  // 1. 从父节点断开
  if (_parent != null) _parent!._removeChild(this);

  // 2. 标记为 inactive，放入全局缓存队列
  _inactiveElements.add(this);

  // 3. 递归让子节点也 deactivate
  visitChildren((child) => child.deactivate());
}
```

**关键点**：`deactivate` 不是销毁，而是"下台休息"。Element 和 RenderObject 都还活着，只是暂时不在树上。这是 `GlobalKey` 能跨树复用的根基——因为对象没被销毁，状态还在。

### 4. activate —— 从后台被叫回来

当另一个地方出现了相同 `GlobalKey` 的 Widget，`BuildOwner` 会找到这个 Inactive 的 Element，调用 `activate()`：

```dart
void activate(Element newParent, Object? newSlot) {
  // 1. 重新建立父子关系
  _parent = newParent;
  _slot = newSlot;

  // 2. 从 Inactive 队列移除
  _inactiveElements.remove(this);

  // 3. 重新挂载 RenderObject（如果存在）
  attachRenderObject(newSlot);

  // 4. 递归激活子节点
  visitChildren((child) => child.activate(this, child._slot));
}
```

**三棵树状态**：
- Widget 树：新 Widget 的配置。
- Element 树：旧骨架重新上岗，连旧 State 都原封不动。
- RenderObject 树：旧实体重新挂到新的父 RenderObject 上。

### 5. unmount —— 彻底离开剧组

帧结束时，`_InactiveElements` 中没有被复用的 Element，会被统一 `unmount()`：

```dart
void unmount() {
  // 1. 如果持有 GlobalKey，从注册表注销
  if (widget.key is GlobalKey) {
    owner!._globalKeyRegistry.remove(widget.key);
  }

  // 2. 如果是 RenderObjectElement，销毁 RenderObject
  if (this is RenderObjectElement) {
    widget.disposeRenderObject(this);
    _renderObject!.detach(); // 从 RenderTree 移除
    _renderObject!.dispose();
  }

  // 3. 如果是 StatefulElement，销毁 State
  if (this is StatefulElement) {
    state.dispose();
    _state = null;
  }

  // 4. 标记为已卸载
  _parent = null;
  _widget = null;
}
```

**三棵树状态**：
- Widget 树：旧配置早就被 GC（Widget 是不可变的临时对象）。
- Element 树：骨架销毁，State 释放。
- RenderObject 树：实体销毁，GPU 资源释放。

## 状态机流转图

```mermaid

stateDiagram-v2
    [*] --> Active: mount
    Active --> Active: update（复用）
    Active --> Inactive: deactivate（从树移除）
    Inactive --> Active: activate（GlobalKey 复用）
    Inactive --> [*]: unmount（帧尾清理）

    note right of Active
      持有 State 和 RenderObject
      参与 Build / Layout / Paint
    end note

    note right of Inactive
      在 _InactiveElements 队列中等待
      对象仍存活，可被 GlobalKey 找回
    end note
```

## 三棵树在生命周期中的协作时序

```mermaid
sequenceDiagram
    participant W as Widget 树
    participant E as Element 树
    participant RO as RenderObject 树

    %% mount 阶段
    Note over W,E,RO: 【首次创建】mount
    W->>E: inflateWidget(newWidget)
    E->>RO: createRenderObject()
    E->>RO: attachRenderObject(slot)
    RO->>RO: 接入父 RenderObject

    %% update 阶段
    Note over W,E,RO: 【重建复用】update
    W->>E: update(newWidget)
    E->>RO: updateRenderObject()
    alt 属性影响布局
        RO->>RO: markNeedsLayout()
    else 属性只影响绘制
        RO->>RO: markNeedsPaint()
    end

    %% deactivate 阶段
    Note over W,E,RO: 【移除旧节点】deactivate
    E->>E: 从父 Element 移除
    E->>RO: detach()（从 RenderTree 移除）
    E->>E: 加入 _InactiveElements

    %% activate 阶段
    Note over W,E,RO: 【GlobalKey 复用】activate
    E->>E: 从 _InactiveElements 移除
    E->>RO: attachRenderObject(newSlot)
    RO->>RO: 接入新父 RenderObject

    %% unmount 阶段
    Note over W,E,RO: 【彻底销毁】unmount
    E->>RO: disposeRenderObject()
    RO->>RO: dispose()
    E->>E: state.dispose()
    E->>E: 释放引用，等待 GC
```

## 实战验证：监听生命周期

你可以通过重写生命周期钩子来观察三棵树的协作：

```dart
class LifecycleObserver extends StatefulWidget {
  final String name;
  const LifecycleObserver({super.key, required this.name});

  @override
  State<LifecycleObserver> createState() => _LifecycleObserverState();
}

class _LifecycleObserverState extends State<LifecycleObserver> {
  @override
  void initState() {
    super.initState();
    print('[${widget.name}] initState —— Element mount 完成，State 首次创建');
  }

  @override
  void didUpdateWidget(covariant LifecycleObserver oldWidget) {
    super.didUpdateWidget(oldWidget);
    print('[${widget.name}] didUpdateWidget —— Element update，Widget 被复用');
  }

  @override
  void deactivate() {
    print('[${widget.name}] deactivate —— Element 从树移除，进入 Inactive');
    super.deactivate();
  }

  @override
  void dispose() {
    print('[${widget.name}] dispose —— Element unmount，State 销毁');
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    print('[${widget.name}] build —— Element 执行 rebuild');
    return Text(widget.name);
  }
}
```

**实验步骤**：
1. 在一个 `Column` 中放入 `LifecycleObserver(name: 'A')`。
2. 点击按钮把 A 换成 B：观察 `A.deactivate` → `B.initState` → `B.build`。
3. 点击按钮把 B 换回 A（不带 Key vs 带 `ValueKey('A')`）：
   - **不带 Key**：`B.deactivate` → `A.initState`（A 被重建，状态丢失）。
   - **带 Key**：`B.deactivate` → `A.activate` → `A.didUpdateWidget`（A 被复用，状态保留）。

## 边界认知

- **`deactivate` 后一定 `unmount` 吗？** 不一定。如果有 `GlobalKey` 复用，`deactivate` 后可能走 `activate`。只有帧尾 `_InactiveElements` 中没被领走的才会 `unmount`。
- **RenderObject 在 `deactivate` 时就销毁了吗？** 没有。`deactivate` 只调用 `RenderObject.detach()`，把它从 RenderTree 摘下，但对象还在。直到 `unmount` 时才 `dispose()`。
- **`initState` 里能拿到 `context.size` 吗？** 不能。`mount` 时 RenderObject 刚创建，还没参与布局。尺寸在首次 `performLayout()` 后才能确定，应在 `WidgetsBinding.instance.addPostFrameCallback` 中读取。

## 小结

- Element 有完整的状态机：`mount` → `activate/update` → `deactivate` → `unmount`。
- `mount` 和 `unmount` 是三棵树的**创建与销毁**时刻；`update` 是**复用与更新**时刻。
- `deactivate` 不等于销毁，它是 Flutter 复用机制的缓存池。理解这一点，才能正确使用 `GlobalKey`。
- RenderObject 的 `attach/detach` 跟随 Element 的生命周期，但 `dispose` 只发生在 `unmount`。

三棵树的"骨架"和"实体"已经讲透，接下来进入 RenderObject 最硬核的部分 —— **布局协议**。
