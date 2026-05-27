# Gesture 与 Hit-Test —— 事件如何反向穿透 Render 树

## 先说结论

触摸事件的分发不是 Widget 树的责任，而是 **RenderObject 树通过 Hit-Test 完成**的。Hit-Test 从根 `RenderView` 开始**深度优先递归**，每个节点通过 `hitTest()` 判断是否被击中；被击中的节点加入 `HitTestResult` 列表。事件随后沿列表**从叶子向根**分发（冒泡机制）。`GestureDetector` 不是事件的"接收器"，而是 `GestureArena` 中的"参赛者"——多个手势识别器竞争同一事件流，通过 `accept` / `reject` 决出唯一胜者。

## 生活类比：快递分拣与小区门禁

想象一个大型小区的快递投递流程：

1. **总门禁（RenderView）**：快递（触摸事件）先到小区总门禁。门卫检查包裹地址是否在小区范围内（`hitTest` 根节点）。
2. **楼栋门禁（父 RenderObject）**：进入小区后，依次经过各楼栋门禁。每栋楼检查地址是否在本栋（`hitTestChildren` 递归向下）。
3. **户门口（子 RenderObject）**：最终到达具体户门口。户主签收（`hitTestSelf` 返回 true，把自己加入签收列表）。
4. **投诉处理部（GestureArena）**：同一户可能有多个人声称包裹是自己的（多个 GestureDetector 重叠）。投诉处理部观察一段时间（竞争期），看谁证据确凿，最后只允许一个人签收（`accept`），其他人自动退件（`reject`）。
5. **逆向通知（事件冒泡）**：签收后，物业按"户 → 楼栋 → 小区"的反向顺序通知相关方（事件从叶子向根分发）。

**核心纪律**：快递路径是"根 → 叶"，但通知路径是"叶 → 根"。Widget 树不参与路径计算，只参与最终的通知处理。

## 核心原理：Hit-Test 的向下递归

### RenderBox 的 hitTest 协议

```dart
// render_box.dart（核心逻辑示意）
bool hitTest(BoxHitTestResult result, { required Offset position }) {
  // 1. 快速排除：如果触摸点不在我的尺寸范围内，直接返回 false
  if (!size.contains(position)) {
    return false;
  }
  
  // 2. 先让子节点尝试签收（深度优先）
  if (hitTestChildren(result, position: position) || hitTestSelf(position)) {
    // 3. 如果有子节点或自己被击中，把自己加入结果列表
    result.add(BoxHitTestEntry(this, position));
    return true;
  }
  
  return false;
}
```

**关键细节**：
- `hitTestChildren` 先执行：子节点有优先权，因为子节点在视觉上覆盖父节点。
- `hitTestSelf` 后执行：如果子节点都没被击中，才检查父节点自己是否被击中。
- `result.add(...)` 在递归返回**之后**执行：确保列表顺序是"根 → 叶"（先加父，后加子？不，实际上因为递归先深入子节点，子节点先 add，然后父节点再 add，所以最终列表顺序是"根在前、叶在后"？让我再想想...）

实际上：
- `hitTestChildren` 递归调用子节点的 `hitTest`。
- 子节点的 `hitTest` 会先 `result.add` 子节点自己，然后返回 true。
- 父节点在 `hitTestChildren` 返回 true 后，再 `result.add` 自己。
- 所以 `HitTestResult` 中的顺序是：**根 → ... → 父 → 子 → 孙**（从根到叶）。
- 但事件分发时，是从列表的**末尾**开始向前遍历（即从叶到根）。

### 自定义 Hit-Test：以 IgnorePointer 为例

```dart
// render_proxys_box.dart（IgnorePointer 的 RenderObject）
class RenderIgnorePointer extends RenderProxyBox {
  bool ignoring = true;
  
  @override
  bool hitTest(BoxHitTestResult result, { required Offset position }) {
    // 如果忽略事件，直接返回 false，不加入 HitTestResult
    // 子节点也收不到事件，因为父节点的 hitTest 返回 false 时
    // 上层不会继续向这个分支投递
    return !ignoring && super.hitTest(result, position: position);
  }
}
```

**`IgnorePointer` vs `AbsorbPointer` 的本质区别**：
- `IgnorePointer`：`hitTest` 返回 false，自己不被击中，子节点也收不到事件（因为事件根本不会进入这个子树）。
- `AbsorbPointer`：`hitTest` 返回 true（自己被击中），但 `hitTestChildren` 返回 false（子节点被拦截）。事件被父节点"吸收"，不向下传递。

### Hit-Test 与三棵树的关系

```mermaid
graph TD
    A[触摸事件] -->|进入| B[RenderView<br/>根节点]
    B -->|hitTestChildren| C[RenderObject A]
    B -->|hitTestChildren| D[RenderObject B]
    C -->|hitTestChildren| E[RenderObject C]
    C -->|hitTestSelf| F[C 被击中]
    D -->|hitTestSelf| G[B 被击中]
    
    F -->|加入列表| H[HitTestResult<br/>根→A→C]
    G -->|加入列表| I[HitTestResult<br/>根→B]
    
    H -->|事件分发<br/>逆向遍历| J[C 处理事件]
    J -->|不拦截| K[A 处理事件]
    K -->|不拦截| L[RenderView 处理事件]
```

## GestureArena：多手势竞争的裁判机制

### 为什么需要竞技场？

一个触摸点可能同时落在多个 `GestureDetector` 上（如一个按钮在外部有一个滑动手势容器）。Android/iOS 原生系统通常由父视图决定是否拦截事件，但 Flutter 采用了更灵活的策略：**让所有感兴趣的手势识别器同时观察事件流，通过竞争决定胜出者**。

### 竞技场生命周期

```dart
// gesture_binding.dart / gesture_arena.dart（核心逻辑示意）
class GestureArenaManager {
  // 每个指针 ID 对应一个竞技场
  final Map<int, GestureArena> _arenas = {};
  
  void close(int pointer) {
    // 当所有手势识别器都"表态"后，关闭竞技场
    final GestureArena arena = _arenas[pointer]!;
    arena.isOpen = false;
    _resolve(pointer, arena);
  }
  
  void _resolve(int pointer, GestureArena arena) {
    if (arena.winner != null) return;
    
    // 策略：如果有且只有一个识别器 claim 胜利，它就是 winner
    // 否则根据优先级或持有策略决定
    final List<GestureArenaMember> members = arena.members;
    if (members.length == 1) {
      arena.winner = members.first..acceptGesture(pointer);
    } else {
      // 多个竞争者：等待更多事件或超时
    }
  }
}
```

### 常见手势识别器的竞争行为

| 手势识别器 | 竞争策略 | 典型场景 |
|---|---|---|
| `TapGestureRecognizer` | 立即 claim，但容易被长按/滑动逼退 | 按钮点击 |
| `LongPressGestureRecognizer` | 延迟 claim，等待超时 | 长按复制 |
| `VerticalDragGestureRecognizer` | 在滑动距离超过阈值时 claim | 列表滚动 |
| `HorizontalDragGestureRecognizer` | 同上，方向不同 | 轮播图滑动 |
| `ScaleGestureRecognizer` | 双指距离变化时 claim | 图片缩放 |

**典型冲突案例**：
- `ListView`（垂直拖拽）里嵌套 `TabBarView`（水平拖拽）。
- 解决方案：`TabBarView` 的拖拽识别器通常设置 `gestureSettings.touchSlop` 较小，或在 `GestureDetector` 上用 `behavior: HitTestBehavior.translucent` 配合 `RawGestureDetector` 自定义竞技场行为。

## 事件分发的完整链路

```mermaid
sequenceDiagram
    participant Screen as 屏幕
    participant Binding as GestureBinding
    participant Render as RenderObject 树
    participant Arena as GestureArena
    participant Widget as GestureDetector
    
    Screen->>Binding: PointerDownEvent
    Binding->>Render: hitTest()
    Render->>Render: 深度优先递归
    Render->>Binding: HitTestResult（根→叶）
    
    Binding->>Widget: 沿 HitTestResult 逆向分发<br/>PointerDownEvent
    Widget->>Arena: 注册手势识别器<br/>（TapGestureRecognizer 等）
    
    Screen->>Binding: PointerMoveEvent
    Binding->>Widget: 分发 PointerMoveEvent
    Widget->>Arena: 更新手势状态
    
    Note over Arena: 竞争期
    Arena->>Arena: 识别器 A  claim 胜利
    Arena->>Widget: acceptGesture()
    Arena->>Widget: 其他识别器 rejectGesture()
    
    Widget->>Widget: onTap() 回调触发
```

## 实战验证：自定义竞争行为

通过 `RawGestureDetector` 可以精确控制手势竞技场的参与者和策略：

```dart
// 自定义一个只允许垂直滑动的竞技场
RawGestureDetector(
  gestures: {
    VerticalDragGestureRecognizer: GestureRecognizerFactoryWithHandlers<
      VerticalDragGestureRecognizer>(
      () => VerticalDragGestureRecognizer(),
      (VerticalDragGestureRecognizer instance) {
        instance
          ..onDown = (details) => print('Vertical down')
          ..onUpdate = (details) => print('Vertical update')
          ..onEnd = (details) => print('Vertical end');
      },
    ),
  },
  // behavior 控制 Hit-Test 行为
  behavior: HitTestBehavior.opaque,
  child: Container(width: 200, height: 200, color: Colors.blue),
)
```

**实验设计**：
1. 创建一个蓝色 `Container`，外层包 `GestureDetector(onTap: ...)`。
2. 在蓝色 `Container` 上再放一个红色 `Container`，包 `GestureDetector(onTap: ...)`。
3. 点击红色区域：只有红色容器的 `onTap` 触发。因为 Hit-Test 先找到红色容器（子节点），事件分发从叶子开始，红色容器的 TapGestureRecognizer 先 claim 胜利，竞技场的 winner 确定后，蓝色容器的识别器被 reject。
4. 如果把红色容器的 `GestureDetector` 换成 `IgnorePointer`，点击红色区域：蓝色容器的 `onTap` 触发。因为红色容器被从 Hit-Test 中剔除。

## 边界认知

- **Hit-Test 是在 PointerDownEvent 时执行一次，还是每帧都执行？** 只在 `PointerDownEvent` 时执行一次，生成 `HitTestResult` 后缓存起来。后续的 `PointerMove`、`PointerUp` 都沿用这个结果列表分发。这意味着：手指按下去后，即使下方 Widget 的位置变了（如动画移开），事件仍然发给最初命中的那棵树。
- **为什么 `Listener` 比 `GestureDetector` 响应更快？** `Listener` 直接接收原始 `PointerEvent`，不参与 GestureArena 竞争。`GestureDetector` 需要等待竞技场决议（如区分 Tap 和 LongPress 需要时间），所以有延迟。
- **Hit-Test 和 RenderObject 树的 `depth` 有关系吗？** 没有直接关系。Hit-Test 是几何位置（`Offset` + `Size`）驱动的，不是树深度驱动的。但通常子节点在视觉上覆盖父节点，所以几何递归和树深度递归方向一致。
- **如何拦截所有子事件？** 重写 `RenderObject` 的 `hitTestSelf` 返回 true，且 `hitTestChildren` 返回 false。这就是 `AbsorbPointer` 的原理。如果 `hitTest` 直接返回 false，则是 `IgnorePointer` 的行为。
- **Flutter 的事件分发和浏览器 DOM 的事件冒泡有什么区别？** 浏览器是"捕获阶段 + 冒泡阶段"，且可以在任意节点 `stopPropagation`。Flutter 只有 Hit-Test（一次性的路径计算）和事件沿路径分发，没有显式的 `stopPropagation`。如果想阻止事件向上传递，只能在 GestureArena 中让自己的识别器 `accept`，或在自己的 `PointerEvent` 回调中不继续传递（但 Flutter 没有内置的停止冒泡 API，需要自定义 RenderObject 实现）。

## 小结

- 触摸事件的 Hit-Test 发生在 **RenderObject 树**，不是 Widget 树。Widget 树只负责最终的事件响应回调。
- `hitTest()` 的顺序是**根 → 叶**（深度优先），事件分发的顺序是**叶 → 根**（逆向遍历）。
- `GestureArena` 解决多手势重叠冲突，通过竞争机制（claim/accept/reject）确保同一事件流只有一个获胜者。
- `IgnorePointer`（hitTest 返回 false）和 `AbsorbPointer`（hitTest 返回 true 但拦截子节点）是控制事件穿透的核心工具。
- 理解 Hit-Test 和 Arena，是排查"为什么点击没反应"、"为什么滑动被拦截"等交互 Bug 的关键。

---

到这里，第三阶段的五篇内容全部完成。你已经完整掌握了 Flutter 渲染流水线从 **VSync 帧调度 → Layout 布局计算 → Paint 绘制指令 → GPU 光栅化 → 触摸事件分发** 的全链路机制。至此，你具备了从源码层面解释任何 Flutter 渲染与交互问题的能力，这也是资深 Flutter 工程师的核心竞争力之一。