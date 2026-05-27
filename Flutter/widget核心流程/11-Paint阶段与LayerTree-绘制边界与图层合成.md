# Paint 阶段与 Layer Tree —— 绘制边界与图层合成

## 先说结论

绘制不是直接在屏幕上涂鸦，而是先生成一系列"绘图指令"（Picture），再把指令封装到 **Layer Tree** 中。`isRepaintBoundary` 决定了哪些 RenderObject 能拥有自己的 Layer，从而把重绘范围限制在最小子树内。没有 Repaint Boundary，任何一个叶子节点的颜色变化都会导致整棵树重新绘制；滥用 Repaint Boundary，则会因为 Layer 过多而撑爆 GPU 内存。

## 生活类比：印刷厂的分色制版

想象一家大型印刷厂：

1. **设计师画图（paint）**：每个设计师（RenderObject）在透明胶片（Canvas）上画画，用的都是矢量指令（"从这里到那里画一条红线"），而不是直接喷墨。
2. **分色制版（Layer Tree）**：印刷厂把不同设计师的胶片按层级叠在一起。有些设计师的内容经常变（如动画按钮），就单独做一块版（独立的 Layer）；有些内容万年不动（如背景图），就和其他不动的内容合并成一块版。
3. **重印策略（Repaint Boundary）**：如果某个小标签的文字改了，印刷厂只需要重印那一块版，其他版不动。这就是 Repaint Boundary 的意义——**把变化隔离在最小范围内**。

**核心纪律**：Layer 不是 RenderObject。RenderObject 负责"画什么"，Layer 负责"怎么叠"。

## 核心原理：从 markNeedsPaint 到 flushPaint

### markNeedsPaint 的冒泡逻辑

和 `markNeedsLayout` 类似，`markNeedsPaint` 也会向上冒泡，但它的边界是 `isRepaintBoundary`：

```dart
// render_object.dart（核心逻辑示意）
void markNeedsPaint() {
  if (_needsPaint || owner == null) return;
  
  // 如果自己是 Repaint Boundary，到此为止，把自己加入脏列表
  if (isRepaintBoundary) {
    _needsPaint = true;
    owner!._nodesNeedingPaint.add(this);
    owner!.requestVisualUpdate();
    return;
  }
  
  // 否则向上冒泡
  _needsPaint = true;
  final RenderObject? parent = this.parent as RenderObject?;
  parent?.markNeedsPaint();
}
```

**关键差异**：
- `markNeedsLayout` 的边界是 `Relayout Boundary`，由 `parentUsesSize` 决定。
- `markNeedsPaint` 的边界是 `isRepaintBoundary`，由 RenderObject 自身属性决定。
- 一个节点可以同时是 Relayout Boundary 和 Repaint Boundary，也可以是其中一种，或都不是。

### flushPaint：按深度排序执行绘制

```dart
// pipeline_owner.dart（flushPaint 核心逻辑）
void flushPaint() {
  // 按 depth 从小到大排序：父节点先画，子节点后画
  _nodesNeedingPaint.sort((a, b) => a.depth - b.depth);
  
  for (final RenderObject node in _nodesNeedingPaint) {
    if (node._needsPaint && node.owner == this) {
      // PaintingContext 负责管理 Canvas 和 Layer 栈
      final PaintingContext context = PaintingContext(
        node.layer!, // Repaint Boundary 一定有自己的 Layer
        node.paintBounds,
      );
      node._paintWithContext(context, Offset.zero);
      context.stopRecordingIfNeeded();
    }
  }
  _nodesNeedingPaint.clear();
}
```

**为什么绘制也要按 depth 排序？** 因为后画的会覆盖先画的（Painter's Algorithm）。父节点先画背景，子节点后画前景，这样才能形成正确的遮挡关系。

### paint() 的本质：记录指令，而非直接渲染

```dart
// 一个极简的 RenderBox 绘制示例
class SimpleRedBox extends RenderBox {
  @override
  void paint(PaintingContext context, Offset offset) {
    // 不是直接画到屏幕，而是记录一条绘图指令
    context.canvas.drawRect(
      offset & size, // 矩形区域
      Paint()..color = Colors.red, // 红色画笔
    );
    
    // 如果有子节点，继续画子节点
    if (child != null) {
      context.paintChild(child!, offset);
    }
  }
}
```

**关键认知**：`context.canvas` 在这里不是真正的屏幕，而是一个**指令记录器**（DisplayListBuilder / SkCanvas）。所有 `drawRect`、`drawText`、`drawPath` 调用都被序列化到一块内存中，形成 `Picture`。

### PaintingContext 与 Layer 的推入弹出

当遇到 Repaint Boundary 时，`PaintingContext` 会创建一个新的 `OffsetLayer` 或 `PictureLayer`：

```dart
// painting_context.dart（核心逻辑示意）
void paintChild(RenderObject child, Offset offset) {
  if (child.isRepaintBoundary) {
    // 子节点是绘制边界，停止当前录制，把子节点单独成一个 Layer
    stopRecordingIfNeeded();
    
    final OffsetLayer childLayer = OffsetLayer(offset: offset);
    _appendLayer(childLayer);
    
    // 子节点自己管理自己的 PictureLayer
    child._paintWithContext(
      PaintingContext(childLayer, child.paintBounds),
      Offset.zero,
    );
  } else {
    // 非边界，直接在当前 Canvas 上画
    child._paintWithContext(this, offset);
  }
}
```

## Layer Tree 的结构

Layer Tree 是一棵独立的树，与 RenderObject 树是**一对多**的关系：

```mermaid

graph TD
    A[TransformLayer<br/>对应 RenderView] --> B[OffsetLayer<br/>RepaintBoundary A]
    A --> C[OffsetLayer<br/>RepaintBoundary B]
    B --> D[PictureLayer<br/>绘制指令集合 1]
    C --> E[PictureLayer<br/>绘制指令集合 2]
    C --> F[TextureLayer<br/>平台视图/视频]


```

| Layer 类型 | 作用 | 来源 |
|---|---|---|
| `TransformLayer` | 根节点，承载全局变换（如屏幕缩放） | `RenderView.compositeFrame()` |
| `OffsetLayer` | 位置偏移，对应 Repaint Boundary | `PaintingContext.paintChild()` |
| `PictureLayer` | 真正的绘图指令集合 | `PaintingContext.stopRecordingIfNeeded()` |
| `TextureLayer` | 外部纹理（视频、相机、PlatformView） | `RenderTextureBox` |
| `ShaderMaskLayer` | 着色器遮罩 | `ShaderMask` Widget |
| `ColorFilterLayer` | 颜色滤镜 | `ColorFiltered` Widget |

## Repaint Boundary 的内存代价

```dart
// 在 Widget 树中插入绘制边界
RepaintBoundary(
  child: AnimatedWidget(...), // 频繁变化的动画组件
)
```

**好处**：动画组件的重绘不会导致父级和兄弟节点重绘。

**代价**：每个 Repaint Boundary 至少多创建一个 `OffsetLayer` 和一个 `PictureLayer`。Layer 是 GPU 显存中的对象，过多会导致：
- 合成阶段（Composite）CPU 开销增加（需要遍历更多节点）。
- GPU 显存占用上升。
- 极端情况下，Layer Tree 本身变成性能瓶颈。

**经验法则**：
- 动画区域（如滚动列表的 item、频繁闪烁的指示器）建议加 `RepaintBoundary`。
- 静态背景、不常更新的文本区域不需要加。
- `ListView.builder` 的 item 默认不是 Repaint Boundary，如果 item 内部有动画，需要手动包裹。

## 实战验证：观察 Layer Tree

Flutter DevTools 目前没有直接展示 Layer Tree 的工具，但你可以通过以下方式间接验证 Repaint Boundary 的效果：

```dart
// 在 Dart 代码中强制打印 Layer 树（debug 模式）
void debugDumpLayerTree() {
  // 需要在渲染完成后调用
  final RenderView renderView = WidgetsBinding.instance.renderView;
  debugPrint(renderView.layer?.toStringDeep() ?? 'No layer');
}
```

**实验设计**：
1. 创建一个 `Column`，里面放两个 `Container`。
2. 给第一个 `Container` 包裹 `RepaintBoundary`，第二个不包。
3. 在第一个 `Container` 内部放一个每秒钟切换颜色的 `AnimatedContainer`。
4. 用 DevTools Performance 观察：第二个 `Container` 的 `Paint` 事件不应该出现——因为 Repaint Boundary 把变化隔离了。

## 流程图：Paint 阶段的完整链路

```mermaid
sequenceDiagram
    participant RO as RenderObject (叶子)
    participant Parent as RenderObject (父)
    participant Pipe as PipelineOwner
    participant PC as PaintingContext
    participant Layer as Layer Tree
    
    Note over RO: 颜色/内容变化
    RO->>Parent: markNeedsPaint() 向上冒泡
    Parent->>Pipe: isRepaintBoundary = true<br/>加入 _nodesNeedingPaint
    Pipe->>Pipe: requestVisualUpdate()
    
    Note over Pipe: 下一帧 VSync
    Pipe->>Pipe: flushPaint()
    Pipe->>PC: 创建 PaintingContext<br/>绑定到 RepaintBoundary 的 Layer
    PC->>RO: paint(context, offset)
    RO->>PC: canvas.drawRect(...) 记录指令
    PC->>Layer: stopRecordingIfNeeded()<br/>生成 PictureLayer
    Layer->>Pipe: 等待 compositeFrame
```

## 边界认知

- **`isRepaintBoundary` 和 `RepaintBoundary` Widget 是什么关系？** `RepaintBoundary` Widget 创建的 `RenderRepaintBoundary` 重写了 getter `isRepaintBoundary => true`。你也可以自定义 `RenderObject` 并重写这个 getter。
- **为什么 `Opacity` 动画建议包 `RepaintBoundary`？** 因为 `Opacity` 变化会触发 `markNeedsPaint`，如果不隔离，父级也会跟着重绘。但 `Opacity` Widget 内部其实已经通过 `RenderAnimatedOpacity` 做了优化（它属于 Repaint Boundary 吗？不完全是，它会使用 `OpacityLayer`，而 `OpacityLayer` 的合成开销很小）。更准确的说法是：频繁变化的自定义绘制区域需要 RepaintBoundary。
- **Layer Tree 和 RenderObject 树的节点是一一对应吗？** 不是。只有 `isRepaintBoundary == true` 的 RenderObject 才会创建独立的 Layer 子树。非边界节点的绘制指令会被合并到父级边界节点的 `PictureLayer` 中。
- **`PictureLayer` 占多大内存？** 取决于绘制指令的复杂度。画一个纯色矩形只需要几十字节；画一个复杂 Path 并带阴影模糊，可能产生几十 KB 的 DisplayList。这也是为什么阴影（Shadow/BoxShadow）在 Flutter 中性能敏感的原因。

## 小结

- 绘制阶段生成的是**指令**（Picture），不是像素。真正的像素生成在 GPU 光栅化阶段完成。
- `markNeedsPaint` 向上冒泡到 `isRepaintBoundary` 为止。
- `PaintingContext` 是指令记录的桥梁，遇到 Repaint Boundary 时会创建新的 Layer。
- Layer Tree 是 RenderObject 树的"裁剪版"，只有绘制边界节点才有资格成为独立 Layer。
- Repaint Boundary 是性能优化的**双刃剑**：用得好减少重绘面积，滥用增加 GPU 内存和合成开销。

---

下一篇我们将跨越 Layer Tree，进入 **GPU 光栅化与 Impeller 引擎**，看这些矢量指令如何变成屏幕上的像素，以及 Skia 和 Impeller 在架构哲学上的根本差异。