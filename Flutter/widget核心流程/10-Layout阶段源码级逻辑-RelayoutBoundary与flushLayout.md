# Layout 阶段源码级逻辑 —— Relayout Boundary、markNeedsLayout 与 flushLayout

## 先说结论

`markNeedsLayout()` 不是"立即重新布局"，而是做两件事：**向上冒泡到最近的 Relayout Boundary**，同时**向下标记整棵子树为 dirty**，等待下一帧 `PipelineOwner.flushLayout()` 统一调度。真正的布局计算 `performLayout()` 遵循"父节点先执行、子节点后执行"的深度优先顺序——因为父节点必须先把约束（Constraints）发下去，子节点才能据此答题（Size）。

## 生活类比：装修队的施工通知单

想象一栋楼要重新装修：

1. **某户主说"我要改隔断"**（子 RenderObject 内容变化，需要重新布局）。
2. **户主贴通知单**（`markNeedsLayout()`）：检查这户改动会不会影响整栋楼的承重结构？
   - **会影响**（`parentUsesSize: true`）：通知单向上传递，直到物业（Relayout Boundary）备案。物业会在第二天早上统一处理这栋楼。
   - **不影响**（`parentUsesSize: false`）：通知单只贴在这户和它的子房间门口，不影响楼上楼下。
3. **第二天早上开工**（`flushLayout`）：施工队按楼层从低到高（depth 从小到大）施工。先处理一楼的布局和尺寸，再处理二楼——因为二楼的布局依赖一楼的楼板尺寸。

**核心纪律**：施工顺序绝对不能乱。必须先确定楼板尺寸（父 size），才能决定二楼怎么隔（子 layout）。

## 核心原理：markNeedsLayout 的冒泡与拦截

### 向上冒泡

当一个 RenderObject 的内容变化（如 `Text` 内容改变），它会调用 `markNeedsLayout()`：

```dart
// render_object.dart（核心逻辑示意）
void markNeedsLayout() {
  // 已经是 dirty，或者还没挂载到树里，直接返回
  if (_needsLayout || owner == null) return;
  
  // 情况 A：我自己就是 Relayout Boundary
  if (_relayoutBoundary == this) {
    _needsLayout = true;
    owner!._nodesNeedingLayout.add(this); // 加入 PipelineOwner 的脏列表
    owner!.requestVisualUpdate(); // 申请一帧 VSync
    return;
  }
  
  // 情况 B：我不是边界，继续向上冒泡
  _needsLayout = true;
  final RenderObject parent = this.parent! as RenderObject;
  parent.markNeedsLayout(); // 递归向上
}
```

**关键细节**：
- `owner` 就是 `PipelineOwner`。如果还没挂载（`owner == null`），说明不在渲染树中，无需处理。
- `requestVisualUpdate()` 会向系统申请下一帧 VSync 信号，确保脏列表不会被无限期搁置。
- 冒泡的终点一定是 `_relayoutBoundary == this` 的节点，或者树的根节点（`RenderView`）。

### Relayout Boundary 的建立时机

Relayout Boundary 不是在 `markNeedsLayout` 时创建的，而是在父节点调用子节点的 `layout()` 方法时**预先划定**的：

```dart
// render_object.dart（layout 方法核心示意）
void layout(Constraints constraints, { bool parentUsesSize = false }) {
  // ... 省略缓存命中判断 ...
  
  // 划定布局边界：
  // 如果父节点不用我的 size，或者我就是根节点，那我自己就是边界
  _relayoutBoundary = (parentUsesSize || parent == null)
      ? (parent?._relayoutBoundary ?? this)
      : this;
  
  // 执行真正的布局计算
  performLayout();
  
  // 标记 layout 完成
  _needsLayout = false;
}
```

**一张图看懂边界判定**：

```mermaid
graph TD
    A[父 RenderObject] -->|parentUsesSize: true| B[子 A]
    A -->|parentUsesSize: false| C[子 B]
    
    B -->|继承父边界| D[Relayout Boundary = 根]
    C -->|自己成为边界| E[Relayout Boundary = 子 B]
   
    
```

在这个图中：
- `子 A` 的 size 影响父节点，所以 `子 A` 不是边界，布局变化要向上冒泡。
- `子 B` 的 size 不影响父节点（`parentUsesSize: false`），所以 `子 B` 自己就是 Relayout Boundary。`子 B` 内部的任何布局变化，都不会导致 `父 RenderObject` 重新 layout。

### flushLayout：按深度排序的批量施工

```dart
// pipeline_owner.dart（flushLayout 核心逻辑）
void flushLayout() {
  // 不断处理，直到脏列表为空
  while (_nodesNeedingLayout.isNotEmpty) {
    // 1. 按 depth 从小到大排序：父节点必须排在子节点前面
    final List<RenderObject> nodes = _nodesNeedingLayout;
    _nodesNeedingLayout = <RenderObject>[];
    nodes.sort((a, b) => a.depth - b.depth);
    
    // 2. 依次执行布局
    for (final RenderObject node in nodes) {
      if (node._needsLayout && node.owner == this) {
        node._layoutWithoutResize();
      }
    }
  }
}
```

**为什么必须按 `depth` 排序？**
因为在 RenderObject 树中，父节点的 `depth` 一定小于子节点（根节点 depth = 0，逐层 +1）。父节点必须先 layout，才能给子节点下发正确的 `constraints`。如果子节点先 layout，它会拿到过时的父约束。

### _layoutWithoutResize：无约束变化的快速重排

```dart
// render_object.dart
void _layoutWithoutResize() {
  // 执行子类重写的布局逻辑
  performLayout();
  
  // 布局完成，清除 dirty 标记
  _needsLayout = false;
  
  // 如果 size 变了，且父节点依赖我的 size，父节点已经被标记 dirty
  // 这里主要触发 markNeedsPaint 等后续操作
}
```

`_layoutWithoutResize` 意味着"约束和上帧一样，但内部状态变了，需要重新算一遍尺寸和子节点位置"。它跳过了 `layout()` 方法开头的约束对比和 Relayout Boundary 重新计算。

## 流程图：从 markNeedsLayout 到 flushLayout

```mermaid
sequenceDiagram
    participant Child as Text (子节点)
    participant Parent as Column (父节点)
    participant Root as RenderView (根)
    participant Pipe as PipelineOwner
    
    Note over Child: 文字内容变化
    Child->>Child: markNeedsLayout()
    Child->>Parent: 向上冒泡<br/>parent.markNeedsLayout()
    Parent->>Root: 继续冒泡<br/>（parentUsesSize: true）
    Root->>Pipe: _relayoutBoundary == this<br/>加入 _nodesNeedingLayout
    Pipe->>Pipe: requestVisualUpdate()<br/>申请下一帧 VSync
    
    Note over Pipe: 下一帧铃响
    Pipe->>Pipe: flushLayout()
    Pipe->>Pipe: 按 depth 排序
    Pipe->>Root: _layoutWithoutResize()
    Root->>Parent: layout() 下发 constraints
    Parent->>Child: layout() 下发 constraints
    Child->>Child: performLayout()<br/>计算新 size
    Parent->>Parent: performLayout()<br/>读取 child.size，计算 offset
    Root->>Root: performLayout()<br/>确定最终尺寸
```

## 实战验证：打印 depth 与 relayoutBoundary

你可以通过以下代码，直观看到 Relayout Boundary 和 depth 的关系：

```dart
// 在任意 Widget 的 build 中，通过 GlobalKey 获取 RenderObject
final RenderBox? renderBox = globalKey.currentContext?.findRenderObject() as RenderBox?;
if (renderBox != null) {
  print('depth: ${renderBox.depth}');
  print('relayoutBoundary: ${renderBox.debugRelayoutBoundary}');
}
```

**实验设计**：
1. 在一个 `Column` 里放 `Text('A')` 和 `Container(child: Text('B'))`。
2. 给 `Container` 外层包一个 `Align`，设置 `alignment: Alignment.topLeft`。
3. 观察发现：`Align` 的 `parentUsesSize` 为 true（它需要知道子节点尺寸来居中），所以 `Text('B')` 的 `relayoutBoundary` 会向上传递到 `Align` 甚至更高。
4. 如果把 `Align` 换成 `OverflowBox`，`OverflowBox` 对子节点设置 `parentUsesSize: false`，此时 `Text('B')` 自己就是 Relayout Boundary。

## 边界认知

- **`markNeedsLayout` 会向下传播吗？** 不会主动向下。`markNeedsLayout` 只向上冒泡到 Relayout Boundary。但父节点在 `performLayout` 中调用 `child.layout()` 时，如果子节点的 constraints 变了，子节点在 `layout()` 方法内部会触发自己的 `performLayout()`——这是一种"被动向下"的重新布局。
- **为什么 `performLayout` 里不能调用 `setState`？** 因为 `setState` 会触发 BuildOwner 重建 Widget Tree，而当前正处于 PipelineOwner 的 layout 阶段。Flutter 会在开发模式下断言报错（"Build scheduled during frame" 或类似的布局递归错误）。
- **`flushLayout` 的 while 循环在什么情况下会执行多轮？** 理论上正常流程一轮就够了。但如果在 `performLayout` 中违规调用了 `markNeedsLayout`（开发模式断言失败），或者有 size 变化导致父节点需要重新 layout（但父节点已经处理过了），这些极端情况会让新节点进入脏列表，while 循环继续处理。生产环境应避免此类情况。

## 小结

- `markNeedsLayout()` 是**记小本本 + 向上冒泡**的过程，真正的计算延迟到下一帧。
- Relayout Boundary 在 `layout()` 中划定，`parentUsesSize: false` 时子节点自成边界。
- `flushLayout()` 按 `depth` 从小到大排序，确保父节点先于子节点执行 `performLayout()`。
- 布局的物理依赖关系决定了顺序：**父节点的 size 和 offset 计算，是子节点 layout 的前提输入**。

---

下一篇我们将进入 **Paint 阶段与 Layer Tree**，探索 `markNeedsPaint` 如何工作、什么是 Repaint Boundary、以及 Layer 树如何与 RenderObject 树协同，把视觉指令转化为 GPU 可理解的图层结构。