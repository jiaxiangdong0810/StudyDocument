# RenderObject 布局协议 —— Constraints down, Sizes up, Parent sets position

## 先说结论

Flutter 的布局系统是一套**"先自上而下发试卷，再自下而上交答卷，最后老师批分排座位"**的严谨协议。`RenderBox` 用 `BoxConstraints` 发试卷，`Size` 是答卷，`offset` 是座位号。任何自定义布局（包括 `Row`、`Column`、`Stack`）底层都在遵守这套协议。

## 生活类比：考场发卷、交卷、排座位

想象一个严格的考场：

1. **发试卷（Constraints down）**：老师（父 RenderObject）给每个学生（子 RenderObject）发一张试卷，上面写明"最低要考 60 分，最高不能超过 100 分"（`minWidth`、`maxWidth`、`minHeight`、`maxHeight`）。
2. **学生答题（performLayout）**：学生拿到试卷后，在允许的分数范围内，自己决定考多少分（确定自己的 `Size`）。
3. **交答卷（Sizes up）**：学生把考好的分数交回给老师。
4. **排座位（Parent sets position）**：老师根据所有学生的分数（Size），决定每个学生坐在教室的哪个位置（`offset`）。

**核心纪律**：学生不能自己选座位，座位完全由老师决定。

## 核心原理：BoxProtocol 的三步法

### 第一步：Constraints down —— 父节点给约束

父节点通过 `layout(constraints, parentUsesSize: ...)` 调用子节点：

```dart
// render_box.dart（精简示意）
void layout(Constraints constraints, { bool parentUsesSize = false }) {
  // 1. 如果约束没变，且不需要重新布局，直接返回
  if (_constraints == constraints && !_needsLayout) return;

  // 2. 记录约束
  _constraints = constraints;
  _needsLayout = false;

  // 3. 执行实际的布局计算
  performLayout();

  // 4. 标记 parentUsesSize，影响 Relayout Boundary
  _parentUsesSize = parentUsesSize;
}
```

`BoxConstraints` 的四种形态：

```dart
// 紧身约束：必须刚好这么大（如 SizedBox）
BoxConstraints.tight(Size(100, 100)) // minW=maxW=100, minH=maxH=100

// 宽松约束：最小为 0，最大给上限（如 Center 给子节点的约束）
BoxConstraints.loose(Size(200, 200)) // minW=minH=0, maxW=maxH=200

// 扩张约束：无限大（如 ListView 主轴方向）
BoxConstraints(minWidth: 0, maxWidth: double.infinity)

// 零约束：强迫子节点必须为零（极少见）
BoxConstraints.tight(Size.zero)
```

### 第二步：Sizes up —— 子节点确定尺寸

子节点在 `performLayout()` 中，根据约束计算自己的 `size`：

```dart
// 一个极简的自定义 RenderBox
class SimpleRenderBox extends RenderBox {
  @override
  void performLayout() {
    // 读取父节点给的约束
    final BoxConstraints constraints = this.constraints;

    // 在约束范围内决定自己的尺寸
    // 比如：我想占满可用宽度，高度固定 50
    size = constraints.constrain(Size(constraints.maxWidth, 50));
    // constrain() 的含义：
    // 如果 maxWidth 是 300，height 50 都没超限，最终 Size(300, 50)
    // 如果 maxWidth 是 100，最终 Size(100, 50)（被父约束 clamp 了）
  }
}
```

**为什么尺寸必须向上汇报？** 因为父节点要根据所有子节点的尺寸之和，才能决定自己的尺寸，以及每个子节点的偏移。

### 第三步：Parent sets position —— 父节点设置位置

父节点在 `performLayout()` 中，根据子节点的 `size`，调用 `parentData.offset`：

```dart
class RenderCustomColumn extends RenderBox
    with ContainerRenderObjectMixin<RenderBox, BoxParentData> {

  @override
  void performLayout() {
    double currentY = 0;
    double maxWidth = 0;

    // 1. 先给每个子节点下发约束（Constraints down）
    RenderBox? child = firstChild;
    while (child != null) {
      // 让子节点在宽度不限、高度不限的宽松约束下自行决定尺寸
      child.layout(BoxConstraints(maxWidth: constraints.maxWidth), parentUsesSize: true);

      // 2. 读取子节点交上来的尺寸（Sizes up）
      final Size childSize = child.size;
      maxWidth = math.max(maxWidth, childSize.width);

      // 3. 给子节点排座位（Parent sets position）
      // 这里的 parentData 是 BoxParentData，里面存 offset
      (child.parentData as BoxParentData).offset = Offset(0, currentY);
      currentY += childSize.height;

      child = childAfter(child);
    }

    // 4. 最后确定自己的尺寸
    size = constraints.constrain(Size(maxWidth, currentY));
  }
}
```

**核心代码注释**：
- `child.layout(..., parentUsesSize: true)`：告诉子节点"我会用到你的 size，所以你的 size 变化时要通知我"。
- `(child.parentData as BoxParentData).offset = ...`：父节点**唯一**合法设置子节点位置的方式。子节点自己无权决定 `offset`。
- `constraints.constrain(Size(...))`：最后父节点自己的尺寸也要被**自己的父节点**给的约束限制。

## 流程图：约束与尺寸的传递

```mermaid
graph TD
    A[父 RenderObject
收到 constraints] -->|1. layout
下发 constraints| B[子 RenderObject A]
    A -->|1. layout
下发 constraints| C[子 RenderObject B]

    B -->|2. performLayout
计算 size| D[子 A size]
    C -->|2. performLayout
计算 size| E[子 B size]

    D -->|3. 读取 size| F[父 RenderObject
计算总尺寸 + offset]
    E -->|3. 读取 size| F

    F -->|4. 设置 offset| G[子 A offset]
    F -->|4. 设置 offset| H[子 B offset]
    F -->|5. constrain| I[父 size]

  
```

## parentUsesSize 与 Relayout Boundary

这是布局性能优化中最关键的两个概念。

### parentUsesSize

```dart
child.layout(constraints, parentUsesSize: true);  // 默认值
child.layout(constraints, parentUsesSize: false); // 性能优化关键
```

| 值 | 含义 | 影响 |
|---|---|---|
| `true` | 父节点的布局依赖子节点的 size | 子节点 size 变化 → 父节点必须重新布局 |
| `false` | 父节点的布局不依赖子节点的 size | 子节点 size 变化 → 父节点**无需**重新布局 |

**什么时候可以设为 false？**

- `Stack` 的子节点：每个子节点都是绝对定位（`Positioned`），父节点不关心子节点具体多大。
- `OverflowBox` 的子节点：允许溢出，父节点尺寸与子节点无关。
- 自定义容器，如果子节点的尺寸不影响父节点的尺寸和排列。

### Relayout Boundary（布局边界）

当 `parentUsesSize == false` 时，Flutter 会自动在这对父子之间建立**布局边界**。布局边界的作用是：子树的布局变化不会向上冒泡。

```mermaid
graph TD
    A[根 RenderView] -->|parentUsesSize: true| B[Column]
    B -->|parentUsesSize: true| C[Row]
    C -->|parentUsesSize: false| D[Container]
    D -->|parentUsesSize: true| E[Text]


```

在这个例子中：
- 如果 `Text` 内容变了，`Text` 的 size 变了。
- `Container` 因为 `parentUsesSize: false`，它的 size 不依赖 `Text`，所以 `Container` 不需要重新布局。
- `Container` 与 `Row` 之间形成了 **Relayout Boundary**，`Text` 的布局变化被拦截在 `Container` 子树内部，不会传递到 `Row`、`Column` 或根节点。

**为什么这是性能第一道防线？**

因为它把布局的重新计算限制在最小子树范围内。如果没有 Relayout Boundary，任何一个叶子节点的内容变化，都会导致整棵树的 `performLayout` 被重新执行。

## sizedByParent —— 连答卷都不用自己写

有一类特殊的 RenderObject，它的尺寸**完全由父节点决定**，自己不需要计算。比如 `Expanded`（在 Row/Column 中）：

```dart
class RenderExpandedBox extends RenderBox {
  @override
  bool get sizedByParent => true; // 尺寸由父节点分配

  @override
  void performResize() {
    // 父节点会直接设置 size，这里什么都不用做
    // size 在 layout() 中由 constraints 直接决定
    size = constraints.smallest; // 或者 constraints.biggest，取决于父节点策略
  }

  @override
  void performLayout() {
    // 子节点布局仍然要走
    if (child != null) {
      child!.layout(constraints);
      (child!.parentData as BoxParentData).offset = Offset.zero;
    }
  }
}
```

`sizedByParent == true` 时，父节点通过 `constraints` 就直接确定了子节点的 `size`，子节点连 `performLayout()` 中的尺寸计算都省了。

## 实战验证：手写一个 CustomCenter

通过自定义布局，验证 Constraints down → Sizes up → Parent sets position：

```dart
class CustomCenter extends SingleChildRenderObjectWidget {
  const CustomCenter({super.key, super.child});

  @override
  RenderObject createRenderObject(BuildContext context) => RenderCustomCenter();
}

class RenderCustomCenter extends RenderBox
    with RenderObjectWithChildMixin<RenderBox> {

  @override
  void performLayout() {
    // 1. Constraints down：把父节点给的宽松约束传给子节点
    // （允许子节点最大用到 constraints.maxWidth / maxHeight）
    if (child != null) {
      child!.layout(
        BoxConstraints(
          maxWidth: constraints.maxWidth,
          maxHeight: constraints.maxHeight,
        ),
        parentUsesSize: true,
      );

      // 2. Sizes up：读取子节点决定的尺寸
      final Size childSize = child!.size;

      // 3. Parent sets position：把子节点放在正中央
      (child!.parentData as BoxParentData).offset = Offset(
        (constraints.maxWidth - childSize.width) / 2,
        (constraints.maxHeight - childSize.height) / 2,
      );
    }

    // 4. 自己的尺寸占满父节点给的约束
    size = constraints.biggest;
  }
}
```

**验证方法**：
- 把 `CustomCenter` 放进一个 `SizedBox(width: 300, height: 300)`。
- 子节点放一个 `Text('Hello')`。
- 用 `Flutter Inspector` 查看 `Text` 的 `offset`，确认它在 (150 - textWidth/2, 150 - textHeight/2)。

## 边界认知

- **子节点能突破父节点的 `maxWidth` 吗？** 不能。`constraints.constrain()` 会强制 clamp。如果你发现某个 Widget 尺寸"超标"，一定是因为某个父节点给了 `double.infinity` 或宽松的约束。
- **`performLayout()` 能调用几次？** 理论上每帧只能被调用一次（如果 dirty）。如果在 `performLayout` 里又触发了 `markNeedsLayout`，Flutter 会抛出异常，提示布局递归。
- **为什么 `Row` 里不能放 `Expanded` 和 `Text` 混排时出问题？** 因为 `Row` 给 `Expanded` 的是 `tight` 约束（剩余空间），给普通子节点的是 `loose` 约束。如果 `Row` 的主轴是 `double.infinity`（比如在 `Column` 里没限制宽度），`Expanded` 会拿到无限约束，而 `Expanded` 要求 tight 约束，冲突导致报错。

## 小结

- 布局协议三步走：**Constraints down → Sizes up → Parent sets position**。
- `BoxConstraints` 是父节点给子节点的"试卷"，子节点必须在范围内作答。
- `parentUsesSize: false` 是性能利器，能自动建立 Relayout Boundary，阻断布局向上传递。
- `sizedByParent: true` 表示子节点连尺寸都不用自己算，完全服从父节点分配。
- 自定义布局的核心是重写 `performLayout()`，在约束范围内决定自己和子节点的尺寸与位置。

走到这里，你已经完整掌握了 Flutter 三棵树从创建、更新、diff、布局的全链路机制。接下来可以进入第三阶段 —— **绘制、Layer Tree 与 GPU 光栅化**。
