# Flutter 布局系统：Constraints 机制

Flutter 布局的核心是一条规则：**Constraints down, Sizes up, Parent sets position**。理解这套约束传递机制，是排查布局溢出、实现复杂 UI 的根本。

---

## 1. 核心机制：约束传递

```
┌─────────────────────────────────────────────────────────────┐
│                        Parent                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  1. 向子节点传递 tinypng/最小宽高）        │   │
│  │     constraints: BoxConstraints(                    │   │
│  │       minWidth: 0,    maxWidth: 300,                │   │
│  │       minHeight: 0,   maxHeight: 400,               │   │
│  │     )                                               │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↓                                  │
│                        Child                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  2. 子节点根据约束计算 Size                          │   │
│  │     - 必须在 [min, max] 范围内                       │   │
│  │     - 子节点决定自己的实际尺寸                        │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↑                                  │
│  3. Parent 根据子节点 Size 决定其位置（offset）             │
└─────────────────────────────────────────────────────────────┘
```

### 代码层面的约束传递

```dart
// RenderObject 的 performLayout 是约束传递的核心
void performLayout() {
  // 从 parent 接收约束
  final BoxConstraints constraints = this.constraints;
  
  // 向下传递约束给子节点，获取子节点尺寸
  child!.layout(constraints.tighten(width: 100), true);
  
  // 子节点尺寸确定后，决定自己的尺寸
  size = constraints.constrain(Size(100, child!.size.height));
  
  // 设置子节点位置（parent 的绝对权力）
  (child!.parentData as BoxParentData).offset = Offset(10, 20);
}
```

---

## 2. BoxConstraints 详解

### 约束类型矩阵

| 场景 | minWidth | maxWidth | minHeight | maxHeight | 典型 Widget |
|------|----------|----------|-----------|-----------|-------------|
| 严格固定 | 100 | 100 | 100 | 100 | `SizedBox` |
| 宽松约束 | 0 | ∞ | 0 | ∞ | `Center`, `ListView` |
| 宽度扩展 | 屏幕宽 | 屏幕宽 | 0 | ∞ | `Column`（宽度填满）|
| 高度扩展 | 0 | ∞ | 屏幕高 | 屏幕高 | `Row`（高度填满）|
| 零约束 | 0 | 0 | 0 | 0 | `OverflowBox` 子节点 |

### 约束的运算

```dart
// tighten：收紧约束，固定某一边
final tight = constraints.tighten(width: 100);
// 结果：minWidth=maxWidth=100, minHeight=0, maxHeight=原值

// enforce：用另一约束限制当前约束
final enforced = constraints.enforce(BoxConstraints(
  maxWidth: 200,
));

// loosen：放松为宽松约束
final loose = constraints.loosen();
// 结果：所有 min 设为 0

// isTight：是否已固定尺寸
final isFixed = constraints.isTight; // true 当 min==max
```

---

## 3. 常见布局场景的本质

### 场景一：Column 在 Row 中为什么撑不开

```dart
// 问题代码：为什么红色 Container 没占满高度？
Row(
  children: [
    Column(
      children: [
        Container(color: Colors.red, child: Text('A')),
      ],
    ),
  ],
)
```

**约束分析**：
1. `Row` 给子节点的是 **高度宽松约束**（minHeight=0, maxHeight=∞）
2. `Column` 收到高度宽松约束，传给子节点时依然是宽松的
3. `Container` 在宽松高度下，按子节点 `Text` 的高度决定自身高度
4. 结果：`Container` 高度 = `Text` 高度，而非撑满

**解决方案**：
```dart
Row(
  children: [
    IntrinsicHeight( // 让子节点感知 Row 的实际高度
      child: Column(
        children: [
          Expanded( // 或 Expanded 占满可用空间
            child: Container(color: Colors.red),
          ),
        ],
      ),
    ),
  ],
)
```

### 场景二：ListView 嵌套的 Overflow

```dart
// 错误：Column 中直接放 ListView
Column(
  children: [
    Text('Header'),
    ListView.builder(...), // 报错：高度无限
  ],
)
```

**原因**：`Column` 给子节点的是 **高度宽松约束**，而 `ListView` 需要有限高度来计算可见项。无限高度 + 无限滚动 = 无法计算。

**解决方案**：
```dart
Column(
  children: [
    Text('Header'),
    Expanded( // 让 ListView 占用剩余有限空间
      child: ListView.builder(...),
    ),
  ],
)

// 或固定高度
SizedBox(
  height: 200,
  child: ListView.builder(...),
)
```

### 场景三：为什么 CustomPaint 尺寸不对

```dart
CustomPaint(
  painter: MyPainter(),
  child: Container(width: 100, height: 100), // 仅影响 painter 的 size 获取
)
```

**约束传递**：
1. `CustomPaint` 如果没有 child，且没有指定 size，会使用父约束的 tight 尺寸
2. 如果有 child，`CustomPaint` 尺寸由 child 决定（遵循约束规则）
3. `painter` 的 `size` 参数是 `CustomPaint` 的最终尺寸，不是 child 尺寸

---

## 4. 单子节点 vs 多子节点布局

### 单渲染对象委托（SingleChildRenderObjectWidget）

```dart
class RenderMyWidget extends RenderBox {
  @override
  void performLayout() {
    // 单个子节点
    if (child != null) {
      // 向下传递约束
      child!.layout(constraints.loosen(), parentUsesSize: true);
      
      // 根据子节点尺寸决定自身尺寸
      size = constraints.constrain(child!.size);
      
      // 设置子节点位置
      (child!.parentData as BoxParentData).offset = Offset.zero;
    } else {
      size = constraints.smallest;
    }
  }
}
```

### 多渲染对象委托（MultiChildRenderObjectWidget）

```dart
class RenderMyColumn extends RenderBox {
  @override
  void performLayout() {
    var currentY = 0.0;
    var maxWidth = 0.0;
    
    // 纵向布局：宽度收紧，高度宽松
    for (final child in children) {
      child.layout(
        BoxConstraints(
          minWidth: constraints.minWidth,
          maxWidth: constraints.maxWidth,
          minHeight: 0,
          maxHeight: double.infinity,
        ),
        parentUsesSize: true,
      );
      
      // 定位子节点（parent 的权力）
      (child.parentData as BoxParentData).offset = Offset(0, currentY);
      currentY += child.size.height;
      maxWidth = math.max(maxWidth, child.size.width);
    }
    
    // 自身尺寸：高度累加，宽度取最大
    size = constraints.constrain(Size(maxWidth, currentY));
  }
}
```

---

## 5. 布局边界（Layout Boundary）

### 优化原理

```dart
// 当子树的约束不变时，父节点重建不会触发子树 layout
RenderObject.markNeedsLayout() {
  if (_constraints == null || 
      !parent!.constraints.isTight) {
    // 向上冒泡，父节点需要重新 layout
    parent!.markNeedsLayout();
  }
  // 如果约束是 tight 的，子树可以复用上一次的 layout
}
```

**实战应用**：
```dart
// RepaintBoundary 隔离绘制，LayoutBuilder 可隔离布局
RepaintBoundary(
  child: LayoutBuilder(
    builder: (context, constraints) {
      // 这里的布局变化不会触发外部重建
      return Container(...);
    },
  ),
)
```

---

## 6. 调试布局问题

### 可视化约束

```dart
// 在 Widget 树外包裹，查看约束传递
LayoutBuilder(
  builder: (context, constraints) {
    debugPrint('Constraints: $constraints');
    return child;
  },
)
```

### 常见溢出错误

| 错误信息 | 原因 | 解决 |
|---------|------|------|
| `BoxConstraints forces width of X but width was Y` | 子节点尺寸超出父约束 | 使用 `Expanded` 或 `Flexible` |
| `RenderBox was not laid out` | 忘记给 RenderObject 设置 size | 检查 `performLayout` 是否设置了 size |
| `Vertical viewport was given unbounded height` | 可滚动组件在宽松约束下 | 用 `Expanded` 或固定高度包裹 |
| `An InputDecorator...cannot have an unbounded width` | TextField 在横向宽松约束下 | 用 `Expanded` 或固定宽度包裹 |

---

## 7. 布局速查

```
约束传递方向：
┌───────────────────────────────────────┐
│  Root (Screen size)                   │
│    ↓ tight(width, height)             │
│  Scaffold                             │
│    ↓ loose(width, height)             │
│  Center                               │
│    ↓ tighten(width, height) → 0..max  │
│  Container                            │
│    ↓ ...                              │
└───────────────────────────────────────┘

关键 Widget 的约束行为：
┌──────────────────┬─────────────────────────────────────────┐
│ Widget           │ 对子节点的约束                          │
├──────────────────┼─────────────────────────────────────────┤
│ Center           │ 宽松约束（0..parent）                   │
│ Padding          │ 父约束减去 padding                      │
│ ConstrainedBox   │ 与父约束取交集                          │
│ SizedBox         │ tighten 为固定尺寸（但受限于父约束）    │
│ Expanded         │ 剩余空间的 tight 约束                   │
│ Flexible         │ 剩余空间的宽松约束                      │
│ ListView         │ 宽度收紧，高度宽松（或反之）            │
│ Stack            │ 宽松约束（子节点自行决定）              │
└──────────────────┴─────────────────────────────────────────┘
```

**核心原则**：当遇到布局问题时，问自己——
1. 父节点给子节点传递了什么约束？
2. 子节点在这个约束下决定的尺寸是什么？
3. 子节点决定的位置是否符合预期？
