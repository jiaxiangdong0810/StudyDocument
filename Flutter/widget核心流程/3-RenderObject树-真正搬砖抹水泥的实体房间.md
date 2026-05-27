# RenderObject 树 —— 真正搬砖抹水泥的"实体房间"

## 先说结论

RenderObject 是三棵树中唯一真正"落地"的对象。它知道自己在屏幕上的具体位置和尺寸，负责回答**"我在哪、我多大、我长什么样"**这三个终极问题。如果说 Widget 是蓝图、Element 是项目经理，那么 RenderObject 就是施工队——唯一真正和 GPU 打交道、把像素刷到屏幕上的人。

## 生活类比：从蓝图到实体建筑

- **Widget（蓝图）**：设计师说"客厅要 30 平米，朝南"。
- **Element（项目经理）**：他记住这个需求，协调各个工种。
- **RenderObject（施工队）**：瓦工砌墙分出 30 平米，电工布线，油漆工刷漆。最终你走进去，摸到的是 RenderObject 的成果。

关键区别：你可以换掉设计师（新 Widget）和项目经理（Element 复用），但只要墙的位置和尺寸没变，瓦工（RenderObject）根本懒得动。

## 核心原理：RenderObject 的职责

### 1. 三大核心职责

RenderObject 只做三件事，但件件重量级：

- **布局（Layout）**：`performLayout()`，在自己的约束（Constraints）下计算尺寸（Size）。
- **绘制（Paint）**：`paint()`，把内容画到屏幕上（实际上是生成绘制指令）。
- **命中测试（Hit-test）**：`hitTest()`，判断触摸点是否落在自己体内。

```dart
// rendering/object.dart 中 RenderObject 的核心骨架（精简版）
abstract class RenderObject extends AbstractNode with DiagnosticableTreeMixin {
  // 父节点施加的约束（由上层传入，只读）
  Constraints get constraints => _constraints;

  // 自己的尺寸（计算得出，子节点可能依赖）
  Size? get size => _size;

  // 布局入口
  void performLayout();

  // 绘制入口
  void paint(PaintingContext context, Offset offset);

  // 标记需要重新布局
  void markNeedsLayout() {
    // 如果已经是 dirty，直接返回；否则向上冒泡到 PipelineOwner
    if (_needsLayout) return;
    _needsLayout = true;
    if (owner != null) {
      owner!._nodesNeedingLayout.add(this); // 注册到 PipelineOwner 的布局队列
      owner!.requestVisualUpdate();         // 请求下一帧刷新
    }
  }
}
```

关键点：

- `constraints` 是**父亲给的**，你只能服从。
- `size` 是**自己算出来的**，父亲可以用它来决定你的位置。
- `markNeedsLayout()` 不是立即布局，而是把任务丢给 `PipelineOwner`，等待批量处理。

### 2. 布局协议：Box vs Sliver

Flutter 中有两种主流布局协议：

- **BoxProtocol**（盒子协议）：绝大多数组件（`Column`、`Row`、`Stack`、`Container`）。约束是 `BoxConstraints`（最小/最大宽高），输出一个 `Size`。
- **SliverProtocol**（滑动协议）：只用于滚动场景（`ListView`、`CustomScrollView`）。约束是 `SliverConstraints`（滚动偏移、剩余空间等），输出 `SliverGeometry`。

本章先聚焦 BoxProtocol，因为它是理解 Flutter 布局的根基。

### 3. 黄金公式：Constraints down, Sizes up, Parent sets position

这是 Flutter 布局体系的灵魂，也是面试必考点。

| 阶段 | 方向 | 含义 |
|------|------|------|
| Constraints down | 自上而下 | 父节点把自己的约束（maxWidth/maxHeight）传给子节点 |
| Sizes up | 自下而上 | 子节点根据约束计算自己的尺寸，返回给父节点 |
| Parent sets position | 自上而下 | 父节点根据子节点的尺寸，决定子节点在自己坐标系中的偏移（offset） |

```mermaid
graph LR
    A[父 RenderObject] -->|1. Constraints down| B[子 RenderObject]
    B -->|2. Sizes up| A
    A -->|3. Parent sets position| B
```

**生活类比：**
父亲给孩子一张纸（Constraints），说"你写的东西不能超过这张纸的大小"。孩子写完文章（计算 Size），把纸还回来。父亲看完文章长度后，决定把这篇文章放在书的第几页第几行（设置 Offset）。

## 实战验证：观察布局流程

下面是一个自定义 RenderBox，它会在控制台打印布局约束和最终尺寸，帮你直观看到公式的运作：

```dart
class _DebugRenderBox extends RenderBox {
  @override
  void performLayout() {
    // 父亲给的约束：比如 BoxConstraints(0.0 <= w <= 393.0, 0.0 <= h <= 852.0)
    print('constraints: $constraints');

    // 子节点没有（叶子节点），直接根据约束确定自己的尺寸
    // 这里选择尽可能大，但不超过父亲给的限制
    size = constraints.biggest;

    print('size: $size');
  }

  @override
  void paint(PaintingContext context, Offset offset) {
    // 在 (offset.dx, offset.dy) 的位置画一个红框
    // 注意：offset 是父亲帮我们算好的，不是我们自己定的
    final paint = Paint()..color = Colors.red;
    context.canvas.drawRect(offset & size, paint);
  }
}

class DebugBox extends SingleChildRenderObjectWidget {
  const DebugBox({super.key});

  @override
  RenderObject createRenderObject(BuildContext context) => _DebugRenderBox();
}
```

**使用场景：**

```dart
class MyPage extends StatelessWidget {
  const MyPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        // Center 会给子节点一个 "松散约束"
        // 即 minWidth=0, minHeight=0, maxWidth/maxHeight=可用空间
        child: DebugBox(),
      ),
    );
  }
}
```

**日志输出：**

```
flutter: constraints: BoxConstraints(0.0<=w<=393.0, 0.0<=h<=852.0)
flutter: size: Size(393.0, 852.0)
```

如果把 `Center` 换成 `SizedBox(width: 100, height: 100)`：

```
flutter: constraints: BoxConstraints(w=100.0, h=100.0)
flutter: size: Size(100.0, 100.0)
```

这就是 **Constraints down, Sizes up** 的真实体现：你的尺寸不是自己随便定的，而是"戴着镣铐跳舞"——在父亲给的约束范围内选择最合适的 size。

## 深入：PipelineOwner 的批量调度

RenderObject 不会自己主动布局或绘制。所有的刷新请求都会被汇集到一个叫 `PipelineOwner` 的"总指挥"那里，在每一帧统一调度。

```mermaid

sequenceDiagram
    participant E as Element
    participant R as RenderObject
    participant PO as PipelineOwner
    participant GPU as GPU

    E->>R: 子节点变化，调用 markNeedsLayout()
    R->>PO: 注册到 _nodesNeedingLayout 队列
    Note over PO: 等待 drawFrame 信号
    PO->>R: flushLayout()：按深度优先执行 performLayout()
    R->>R: 计算自身 size，调用子节点 layout()
    PO->>R: flushPaint()：执行 paint()，生成 Layer
    PO->>GPU: 提交 Layer Tree，光栅化
```

**为什么要批量调度？**

假设一个父节点下有 10 个子节点都标记了 `markNeedsLayout`。如果立即执行，父节点可能被连续触发 10 次布局。而 `PipelineOwner` 会按树深度排序，确保**子节点先布局、父节点后布局**，并且每个节点最多只执行一次。

## RenderObject 与 Layer Tree

RenderObject 树和 Layer 树并非一一对应。RenderObject 在 `paint()` 时会把绘制结果放入 Layer，但只有当 RenderObject 是 **Repaint Boundary**（重绘边界）时，才会创建一个新的 `OffsetLayer`。

```dart
// 判断是否构成重绘边界
bool get isRepaintBoundary => false; // 默认不是

@protected
void paint(PaintingContext context, Offset offset) {
  if (isRepaintBoundary) {
    context.stopRecordingIfNeeded();
    context.addLayer(OffsetLayer()..offset = offset); // 新建 Layer
  }
  // ... 实际绘制
}
```

**为什么要分层？**

想象你在 Photoshop 里画画。如果所有内容都在一个图层，改一笔就要重画整个画布。分成多个图层后，只改变了的那个图层即可。`RepaintBoundary` 就是 Flutter 的"图层"概念，但滥用会增加内存（每个 Layer 都有额外开销）。

## 常见误区

**误区 1：在 `performLayout` 里读取 `size`**

`size` 是在 `performLayout` **内部**赋值的，赋值前读取会得到旧值或 null。

```dart
// ❌ 错误
@override
void performLayout() {
  print(size); // 可能是 null 或旧值
  size = constraints.biggest;
}
```

**误区 2：在布局时修改兄弟节点的约束**

RenderObject 布局时只能访问自己的子节点，不能"越级"去改兄弟节点。所有约束必须严格遵循父到子的单向传递。

**误区 3：滥用 `markNeedsPaint` 解决布局问题**

`markNeedsPaint` 只触发重绘，不触发重新布局。如果你改了会影响尺寸的数据，必须调用 `markNeedsLayout()`（它内部会自动连带标记 paint）。

## 小结

- RenderObject 是三棵树中唯一**真正落地**的对象，负责布局、绘制和命中测试。
- 布局遵循黄金公式：**Constraints down, Sizes up, Parent sets position**。
- `PipelineOwner` 批量调度布局与绘制，确保每帧每个节点最多只计算一次。
- RenderObject 通过 `isRepaintBoundary` 影响 Layer Tree 的结构，是性能优化的关键杠杆。

理解了 RenderObject，你就打通了三棵树的最后一公里。下一章，我们将把 Widget、Element、RenderObject 串联起来，完整走一遍 **`setState` 后的全链路更新流程**——从用户点击到 GPU 刷新，一个像素都不放过。
