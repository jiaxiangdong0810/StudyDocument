# 常用 Widget 深度解析

Flutter SDK 提供 100+ 基础 Widget，但 80% 的 UI 由 20% 的核心 Widget 构建。理解这些 Widget 的底层机制和适用边界，比死记硬背 API 更重要。

---

## 1. Container：不是简单的 div

### 为什么 Container 能组合那么多功能

```dart
// Container 本质是语法糖，组合了多个 Widget
class Container extends StatelessWidget {
  final BoxConstraints? constraints;
  final EdgeInsetsGeometry? padding;
  final Decoration? decoration;
  final Widget? child;
  
  @override
  Widget build(BuildContext context) {
    Widget? current = child;
    
    // 1. 应用 padding
    if (padding != null) {
      current = Padding(padding: padding!, child: current);
    }
    
    // 2. 应用 decoration（背景、边框、阴影）
    if (decoration != null) {
      current = DecoratedBox(decoration: decoration!, child: current);
    }
    
    // 3. 应用 constraints
    if (constraints != null) {
      current = ConstrainedBox(constraints: constraints!, child: current);
    }
    
    // ... 还有 margin、transform 等
    return current!;
  }
}
```

### 性能陷阱

```dart
// 陷阱1：不必要的 Container 嵌套
Container( // 外层无实际作用
  child: Container(
    padding: EdgeInsets.all(8),
    child: Text('A'),
  ),
)
// 优化：删除外层，或改用 const SizedBox

// 陷阱2：频繁变化的属性导致整个 Container 重建
class _MyState extends State<MyWidget> {
  double _opacity = 1.0;
  
  Widget build(BuildContext context) {
    return Container(
      // 问题：只有 opacity 变化，但整个 Container 树都重建
      color: Colors.red, // 静态
      padding: EdgeInsets.all(8), // 静态
      child: Opacity(opacity: _opacity, child: Text('Fade')), // 变化
    );
  }
}

// 优化：静态部分提取为 const
class _MyState extends State<MyWidget> {
  static const _container = Container(
    color: Colors.red,
    padding: EdgeInsets.all(8),
  );
  
  Widget build(BuildContext context) {
    return _container.copyWith(
      child: Opacity(opacity: _opacity, child: Text('Fade')),
    );
  }
}
// 或更优雅：只包裹变化部分
AnimatedOpacity(
  opacity: _opacity,
  child: const Container(...), // const 保持不变
)
```

---

## 2. Row/Column：Flex 布局的双生子

### MainAxisAlignment 的算法本质

```dart
// Row 的 performLayout 核心逻辑
void performLayout() {
  final children = <RenderBox>[];
  double totalFlex = 0;
  
  // 第1轮：处理非 Expanded/Flexible 的子节点
  for (final child in this.children) {
    if (child is! Flexible) {
      child.layout(constraints.loosen(), parentUsesSize: true);
      children.add(child);
    } else {
      totalFlex += child.flex;
    }
  }
  
  // 第2轮：计算剩余空间
  final usedWidth = children.fold(0.0, (sum, c) => sum + c.size.width);
  final remaining = constraints.maxWidth - usedWidth;
  
  // 第3轮：按 flex 分配剩余空间
  for (final child in flexibleChildren) {
    final flexWidth = remaining * child.flex / totalFlex;
    child.layout(
      BoxConstraints.tightFor(width: flexWidth),
      parentUsesSize: true,
    );
  }
  
  // 第4轮：应用 MainAxisAlignment
  final freeSpace = constraints.maxWidth - children.fold(0.0, (sum, c) => sum + c.size.width);
  
  double leadingSpace;
  double betweenSpace;
  
  switch (mainAxisAlignment) {
    case MainAxisAlignment.start:
      leadingSpace = 0;
      betweenSpace = 0;
    case MainAxisAlignment.center:
      leadingSpace = freeSpace / 2;
      betweenSpace = 0;
    case MainAxisAlignment.spaceBetween:
      leadingSpace = 0;
      betweenSpace = children.length > 1 ? freeSpace / (children.length - 1) : 0;
    case MainAxisAlignment.spaceEvenly:
      leadingSpace = betweenSpace = freeSpace / (children.length + 1);
    // ...
  }
}
```

### Expanded vs Flexible 的本质区别

```dart
// Expanded 继承自 Flexible，但 fit = FlexFit.tight
class Expanded extends Flexible {
  const Expanded({
    super.flex = 1,
    super.child,
  }) : super(fit: FlexFit.tight); // 强制填满分配的空间
}

// Flexible 默认 fit = FlexFit.loose
// 子节点可以小于分配的空间
Flexible(
  flex: 1,
  fit: FlexFit.loose, // 默认值
  child: Container(width: 50), // 可以小于分配的空间
)
```

| 场景 | 推荐 | 原因 |
|------|------|------|
| 子节点必须占满剩余空间 | `Expanded` | tight 约束，强制填满 |
| 子节点可自适应，但不超过分配空间 | `Flexible` | loose 约束，子节点自行决定 |
| 列表项等分布局 | `Expanded` + `flex` | 精确控制比例 |

---

## 3. Stack：绝对定位的哲学

### Positioned 的实现原理

```dart
// Positioned 通过 ParentData 传递位置信息
class Positioned extends ParentDataWidget<StackParentData> {
  final double? left;
  final double? top;
  final double? right;
  final double? bottom;
  final double? width;
  final double? height;
  
  @override
  void applyParentData(RenderObject renderObject) {
    final parentData = renderObject.parentData as StackParentData;
    
    // 将位置信息写入 RenderObject 的 parentData
    if (parentData.left != left) {
      parentData.left = left;
      // 标记需要重新 layout
      targetParent.markNeedsLayout();
    }
    // ... 其他属性同理
  }
}
```

### fit 属性对非 Positioned 子节点的影响

```dart
Stack(
  fit: StackFit.loose, // 默认值
  children: [
    Container(color: Colors.red), // 尺寸为 0x0（宽松约束下的最小尺寸）
  ],
)

Stack(
  fit: StackFit.expand, // 强制子节点填满 Stack
  children: [
    Container(color: Colors.red), // 填满 Stack 尺寸
  ],
)
```

### 常见模式

```dart
// 模式1：底部浮层
Stack(
  children: [
    Content(), // 底层内容
    Positioned(
      left: 0, right: 0, bottom: 0,
      child: BottomSheet(), // 底部固定
    ),
  ],
)

// 模式2：右上角徽标
Stack(
  children: [
    Avatar(),
    Positioned(
      right: 0, top: 0,
      child: Badge(),
    ),
  ],
)

// 模式3：居中覆盖
Stack(
  alignment: Alignment.center,
  children: [
    Image.network(url), // 底层图片
    CircularProgressIndicator(), // 居中加载
  ],
)
```

---

## 4. ListView：懒加载的极限

### 为什么 ListView.builder 能处理 10万+ 数据

```dart
// ListView.builder 只构建可见项
ListView.builder(
  itemCount: 100000,
  itemBuilder: (context, index) {
    // 只有可见的项才会调用此函数
    return ListTile(title: Text('Item $index'));
  },
)

// 对比：ListView(children: ...) 一次性构建所有子项
// 内存 O(n) vs O(visible)，10万项直接 OOM
```

### 预加载机制

```dart
ListView.builder(
  cacheExtent: 250.0, // 视口外 250px 内的 item 也会构建
  // 默认值基于屏幕尺寸
  // 增大：更多预加载，更流畅，更多内存
  // 减小：更少预加载，更省内存，可能卡顿
)
```

### 保持滚动位置的关键

```dart
ListView.builder(
  key: const PageStorageKey('list'), // 跨页面保持滚动位置
  // 或使用 ScrollController 精确控制
  controller: ScrollController(
    initialScrollOffset: savedOffset,
    keepScrollOffset: true,
  ),
)
```

---

## 5. GestureDetector：手势识别的优先级

### 手势竞技场（Gesture Arena）

```dart
// 多个手势检测器竞争时，只有胜者响应
GestureDetector(
  onTap: () => print('outer'), // 通常不会触发
  child: Container(
    color: Colors.red,
    child: GestureDetector(
      onTap: () => print('inner'), // 触发
      child: const SizedBox(width: 100, height: 100),
    ),
  ),
)
```

**竞技场规则**：
1. 手势开始时，所有候选者进入竞技场
2. 第一个声明胜利的手势胜出
3. 默认行为：子节点优先（命中测试从子到父）

### 改变竞争行为

```dart
// 父节点优先：在子节点未声明前抢占
GestureDetector(
  behavior: HitTestBehavior.opaque, // 命中测试不透明
  onTap: () => print('outer'),
  child: Container(
    color: Colors.red,
    child: GestureDetector(
      behavior: HitTestBehavior.translucent, // 允许穿透
      onTap: () => print('inner'),
      child: const SizedBox(width: 100, height: 100),
    ),
  ),
)
```

| behavior | 含义 | 场景 |
|----------|------|------|
| `deferToChild` | 仅在子节点命中时响应（默认） | 按钮等 |
| `opaque` | 强制响应，阻止子节点检测 | 遮罩层 |
| `translucent` | 响应但允许子节点也响应 | 水波纹效果 |

---

## 6. InheritedWidget：跨树数据传递

### 为什么 Theme.of(context) 能获取数据

```dart
// InheritedElement 的核心机制
class InheritedElement extends ProxyElement {
  // 记录依赖此 InheritedWidget 的子节点
  final Map<Element, Object?> _dependents = HashMap<Element, Object?>();
  
  // 子节点调用 dependOnInheritedWidgetOfExactType 时注册
  InheritedWidget dependOnInheritedElement(InheritedElement ancestor) {
    _dependents[ancestor] = null; // 注册依赖
    return ancestor.widget as InheritedWidget;
  }
  
  // 数据变化时通知所有依赖者重建
  void notifyDependent(InheritedWidget oldWidget, Element dependent) {
    dependent.didChangeDependencies(); // 触发重建
  }
}
```

### 何时触发重建

```dart
class MyModel extends InheritedWidget {
  final int count;
  
  // 返回 true 时，依赖的子节点会重建
  bool updateShouldNotify(MyModel old) => count != old.count;
}

// 使用
dependOnInheritedWidgetOfExactType<MyModel>() // 会注册依赖
getInheritedWidgetOfExactType<MyModel>()      // 只读，不注册依赖
```

---

## 7. 选择指南

```
需要布局？
├── 线性排列 → Row/Column
│   ├── 子节点需要占满 → Expanded
│   └── 子节点可自适应 → Flexible
├── 重叠排列 → Stack
│   └── 需要精确定位 → Positioned
├── 滚动列表 → ListView
│   ├── 数据量大 → ListView.builder
│   └── 需要分隔线 → ListView.separated
├── 网格布局 → GridView
└── 复杂自定义 → CustomMultiChildLayout

需要装饰？
├── 背景色/边框/圆角/阴影 → Container.decoration
├── 渐变背景 → DecoratedBox
├── 遮罩/模糊 → BackdropFilter
└── 裁剪 → ClipRRect / ClipPath

需要交互？
├── 点击 → GestureDetector / InkWell
├── 拖动 → Draggable / DragTarget
├── 缩放/旋转 → InteractiveViewer
└── 滑动删除 → Dismissible

需要状态管理？
├── 局部状态 → StatefulWidget
├── 跨组件数据 → InheritedWidget / Provider / Riverpod
└── 全局状态 → Riverpod / Bloc
```

---

## 8. 性能黄金法则

```dart
// 1. const 构造
const Text('Fixed') // Widget 树 diff 时直接跳过

// 2. 拆分大 build 方法
class Parent extends StatelessWidget {
  Widget build(BuildContext context) {
    return Column(
      children: [
        const StaticHeader(), // 不重建
        ChangingContent(),    // 只有这里重建
      ],
    );
  }
}

// 3. 列表优化
ListView.builder(
  itemExtent: 80, // 固定高度，避免 layout 计算
  prototypeItem: const ListItem(), // 复用尺寸
)

// 4. 图片优化
Image.network(
  url,
  cacheWidth: 200, // 限制解码尺寸，减少内存
  cacheHeight: 200,
)

// 5. 避免不必要的 Repaint
RepaintBoundary(
  child: AnimatedWidget(), // 动画限制在此边界内
)
```
