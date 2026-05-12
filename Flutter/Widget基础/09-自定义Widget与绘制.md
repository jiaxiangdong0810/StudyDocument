# 自定义 Widget 与绘制

当标准 Widget 无法满足需求时，需要下沉到 CustomPainter 甚至 RenderObject 层级。理解绘制的底层机制，是实现高性能自定义 UI 的基础。

---

## 1. 三层自定义方案对比

| 层级 | 适用场景 | 复杂度 | 性能 | 代表类 |
|------|----------|--------|------|--------|
| **Composition** | 组合现有 Widget | 低 | 中 | 自定义 StatelessWidget |
| **CustomPainter** | 自定义 2D 绘制 | 中 | 高 | CustomPainter + CustomPaint |
| **RenderObject** | 自定义布局/渲染 | 高 | 最高 | RenderBox + SingleChildRenderObjectWidget |

---

## 2. CustomPainter：2D 绘制的利器

### 核心机制

```dart
class MyPainter extends CustomPainter {
  final double progress;
  
  MyPainter(this.progress) : super(repaint: AnimationController);
  // repaint 参数：监听动画，自动触发重绘
  
  @override
  void paint(Canvas canvas, Size size) {
    // Canvas 是 Engine 提供的底层绘制接口
    final paint = Paint()
      ..color = Colors.red
      ..strokeWidth = 2
      ..style = PaintingStyle.stroke;
    
    // 绘制圆形
    canvas.drawCircle(
      Offset(size.width / 2, size.height / 2),
      size.width / 2 * progress,
      paint,
    );
    
    // 绘制路径
    final path = Path()
      ..moveTo(0, size.height)
      ..lineTo(size.width / 2, 0)
      ..lineTo(size.width, size.height)
      ..close();
    canvas.drawPath(path, paint);
  }
  
  @override
  bool shouldRepaint(covariant MyPainter old) {
    // 返回 true：触发重绘；false：复用上一帧
    return old.progress != progress;
  }
}
```

### 使用 CustomPaint

```dart
CustomPaint(
  painter: MyPainter(animation.value), // 背景层
  foregroundPainter: MyOverlayPainter(), // 前景层
  size: Size(200, 200), // 固定尺寸
  child: Container(), // 可选：作为绘制参考或 touch target
)
```

### 绘制坐标系与裁剪

```dart
void paint(Canvas canvas, Size size) {
  // 保存当前状态
  canvas.save();
  
  // 1. 裁剪区域
  canvas.clipRect(Rect.fromLTWH(0, 0, size.width, size.height));
  
  // 2. 坐标变换
  canvas.translate(size.width / 2, size.height / 2);
  canvas.rotate(math.pi / 4);
  canvas.scale(0.5);
  
  // 3. 绘制
  canvas.drawRect(Rect.fromLTWH(-50, -50, 100, 100), paint);
  
  // 恢复状态（重要：避免影响其他绘制）
  canvas.restore();
}
```

### 性能优化

```dart
class OptimizedPainter extends CustomPainter {
  // 缓存 Path 对象，避免每帧重建
  late final Path _cachedPath;
  
  OptimizedPainter() {
    _cachedPath = Path()..addOval(Rect.fromCircle(center: Offset.zero, radius: 100));
  }
  
  @override
  void paint(Canvas canvas, Size size) {
    // 使用 cached Path
    canvas.drawPath(_cachedPath, paint);
  }
  
  @override
  bool shouldRepaint(covariant OptimizedPainter old) => false;
}
```

---

## 3. 实战：绘制进度环

```dart
class CircularProgressPainter extends CustomPainter {
  final double progress; // 0.0 ~ 1.0
  final Color backgroundColor;
  final Color progressColor;
  final double strokeWidth;
  
  CircularProgressPainter({
    required this.progress,
    required this.backgroundColor,
    required this.progressColor,
    required this.strokeWidth,
  });
  
  @override
  void paint(Canvas canvas, Size size) {
    final center = Offset(size.width / 2, size.height / 2);
    final radius = math.min(size.width, size.height) / 2 - strokeWidth / 2;
    
    // 背景圆环
    final bgPaint = Paint()
      ..color = backgroundColor
      ..style = PaintingStyle.stroke
      ..strokeWidth = strokeWidth
      ..strokeCap = StrokeCap.round;
    
    canvas.drawCircle(center, radius, bgPaint);
    
    // 进度弧
    final progressPaint = Paint()
      ..color = progressColor
      ..style = PaintingStyle.stroke
      ..strokeWidth = strokeWidth
      ..strokeCap = StrokeCap.round;
    
    canvas.drawArc(
      Rect.fromCircle(center: center, radius: radius),
      -math.pi / 2, // 从顶部开始
      2 * math.pi * progress, // 根据进度计算角度
      false,
      progressPaint,
    );
  }
  
  @override
  bool shouldRepaint(covariant CircularProgressPainter old) {
    return old.progress != progress;
  }
}
```

---

## 4. 自定义布局：RenderObject 入门

### 最小 RenderBox 实现

```dart
// 1. 定义 RenderObject
class RenderCenter extends RenderBox {
  RenderBox? _child;
  
  set child(RenderBox? value) {
    if (_child != null) dropChild(_child!);
    _child = value;
    if (_child != null) adoptChild(_child!);
  }
  
  @override
  void performLayout() {
    if (_child == null) {
      size = constraints.smallest;
      return;
    }
    
    // 给子节点宽松约束
    _child!.layout(constraints.loosen(), parentUsesSize: true);
    
    // 自身尺寸：优先使用约束，否则包裹子节点
    size = constraints.constrain(_child!.size);
    
    // 计算子节点居中位置
    final childParentData = _child!.parentData as BoxParentData;
    childParentData.offset = Offset(
      (size.width - _child!.size.width) / 2,
      (size.height - _child!.size.height) / 2,
    );
  }
  
  @override
  void paint(PaintingContext context, Offset offset) {
    if (_child != null) {
      final childParentData = _child!.parentData as BoxParentData;
      context.paintChild(_child!, offset + childParentData.offset);
    }
  }
  
  @override
  void setupParentData(RenderBox child) {
    if (child.parentData is! BoxParentData) {
      child.parentData = BoxParentData();
    }
  }
}

// 2. 定义 Widget
class CenterSingleChild extends SingleChildRenderObjectWidget {
  const CenterSingleChild({super.key, super.child});
  
  @override
  RenderObject createRenderObject(BuildContext context) => RenderCenter();
  
  @override
  void updateRenderObject(BuildContext context, RenderCenter renderObject) {
    // 属性更新逻辑
  }
}
```

### 自定义多子节点布局

```dart
// 实现一个等分布局：所有子节点等分父节点空间
class RenderEqualDivide extends RenderBox
    with ContainerRenderObjectMixin<RenderBox, FlexParentData> {
  
  @override
  void setupParentData(RenderBox child) {
    if (child.parentData is! FlexParentData) {
      child.parentData = FlexParentData();
    }
  }
  
  @override
  void performLayout() {
    final childCount = this.childCount;
    if (childCount == 0) {
      size = constraints.smallest;
      return;
    }
    
    // 计算每个子节点的尺寸
    final divideWidth = constraints.maxWidth / childCount;
    final childConstraints = BoxConstraints.tightFor(
      width: divideWidth,
      height: constraints.maxHeight,
    );
    
    // 布局所有子节点
    var currentLeft = 0.0;
    var child = firstChild;
    while (child != null) {
      child.layout(childConstraints, parentUsesSize: true);
      
      final parentData = child.parentData as FlexParentData;
      parentData.offset = Offset(currentLeft, 0);
      currentLeft += divideWidth;
      
      child = parentData.nextSibling;
    }
    
    size = constraints.biggest;
  }
  
  @override
  void paint(PaintingContext context, Offset offset) {
    var child = firstChild;
    while (child != null) {
      final parentData = child.parentData as FlexParentData;
      context.paintChild(child, offset + parentData.offset);
      child = parentData.nextSibling;
    }
  }
}
```

---

## 5. 手势与绘制的结合

### 自定义可绘制画布

```dart
class DrawingBoard extends StatefulWidget {
  @override
  State<DrawingBoard> createState() => _DrawingBoardState();
}

class _DrawingBoardState extends State<DrawingBoard> {
  final List<List<Offset>> _strokes = [];
  List<Offset> _currentStroke = [];
  
  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onPanStart: (details) {
        setState(() {
          _currentStroke = [details.localPosition];
          _strokes.add(_currentStroke);
        });
      },
      onPanUpdate: (details) {
        setState(() {
          _currentStroke.add(details.localPosition);
        });
      },
      child: CustomPaint(
        painter: DrawingPainter(_strokes),
        size: Size.infinite,
      ),
    );
  }
}

class DrawingPainter extends CustomPainter {
  final List<List<Offset>> strokes;
  
  DrawingPainter(this.strokes);
  
  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = Colors.black
      ..strokeWidth = 3
      ..strokeCap = StrokeCap.round
      ..strokeJoin = StrokeJoin.round;
    
    for (final stroke in strokes) {
      if (stroke.length < 2) continue;
      
      final path = Path();
      path.moveTo(stroke[0].dx, stroke[0].dy);
      
      for (int i = 1; i < stroke.length; i++) {
        path.lineTo(stroke[i].dx, stroke[i].dy);
      }
      
      canvas.drawPath(path, paint);
    }
  }
  
  @override
  bool shouldRepaint(covariant DrawingPainter old) => true;
}
```

---

## 6. 分层绘制优化

### RepaintBoundary 的本质

```dart
// 将动画隔离在独立的 Layer 中
Column(
  children: [
    const Header(), // 静态，不重建
    RepaintBoundary(
      child: AnimatedWidget(), // 动画变化只触发此层重绘
    ),
    const Footer(), // 静态，不重建
  ],
)
```

**原理**：`RepaintBoundary` 创建独立的 `OffsetLayer`，子树的绘制结果被缓存为 `PictureLayer`。当子树需要重绘时，只更新对应的 Layer，不影响父层。

### 显式控制 Layer

```dart
class LayerPainter extends CustomPainter {
  @override
  void paint(Canvas canvas, Size size) {
    // 使用 saveLayer 创建新的绘制层
    canvas.saveLayer(
      Rect.fromLTWH(0, 0, size.width, size.height),
      Paint(),
    );
    
    // 在此层内绘制
    canvas.drawRect(...);
    canvas.drawCircle(...);
    
    // 恢复层（合并到父层）
    canvas.restore();
  }
  
  @override
  bool shouldRepaint(covariant CustomPainter old) => false;
}
```

---

## 7. 调试绘制问题

### 可视化边界

```dart
// 在 main.dart 中开启
debugPaintSizeEnabled = true;      // 显示布局边界
debugPaintBaselinesEnabled = true; // 显示基线
debugPaintLayerBordersEnabled = true; // 显示 Layer 边界
```

### 性能图层

```dart
// DevTools 中的 Performance Overlay 显示：
// - UI Thread：Widget 构建、布局、绘制
// - GPU Thread：光栅化、Shader 编译

// 代码中开启
MaterialApp(
  showPerformanceOverlay: true,
)
```

---

## 8. 实战选择指南

```
需要自定义绘制？
├── 简单几何图形 → CustomPainter + drawCircle/drawRect/drawPath
├── 复杂路径动画 → CustomPainter + PathMetric
├── 大量粒子效果 → CustomPainter + 批量绘制（减少 drawCall）
└── 3D 效果 → 直接使用原生平台视图（PlatformView）

需要自定义布局？
├── 单个子节点特殊定位 → SingleChildRenderObjectWidget
├── 多子节点特殊排布 → MultiChildRenderObjectWidget
├── 现有布局的组合 → 无需 RenderObject，用 Widget 组合
└── 需要控制内部绘制 → 自定义 RenderObject

性能优化检查清单：
□ 是否缓存了不变的 Path/Paint 对象？
□ shouldRepaint 是否正确实现，避免不必要的重绘？
□ 动画部分是否用 RepaintBoundary 隔离？
□ 是否使用了 save/restore 管理绘制状态？
□ 复杂绘制是否考虑分帧处理（compute / isolate）？
```
