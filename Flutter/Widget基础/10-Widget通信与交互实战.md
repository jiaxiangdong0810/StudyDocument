# Widget 通信与交互实战

Flutter 的 Widget 树本质上是一个声明式的 UI 描述层。组件之间的通信、生命周期的把控、以及条件渲染的决策，决定了应用的性能与可维护性。本文从工业级实战视角，梳理 Widget 交互中的核心问题与最佳实践。

---

## 1. StatefulWidget 生命周期：交互的时序基础

理解生命周期是掌握组件通信的前提——只有在正确的时机订阅数据、响应参数变化、释放资源，才能避免内存泄漏和状态错乱。

### 完整生命周期

```mermaid
graph TD
    A[createState] --> B[initState]
    B --> C[didChangeDependencies]
    C --> D[build]
    D --> E{setState / 父 Widget 重建}
    E -->|配置变化| F[didUpdateWidget]
    E -->|依赖变化| C
    F --> D
    E -->|主动触发| D
    D --> G{Widget 树移除}
    G --> H[deactivate]
    H --> I[dispose]

```

### 各阶段职责与实战代码

```dart
class UserProfile extends StatefulWidget {
  final String userId;
  final VoidCallback? onRefresh;

  const UserProfile({super.key, required this.userId, this.onRefresh});

  @override
  State<UserProfile> createState() => _UserProfileState();
}

class _UserProfileState extends State<UserProfile> {
  late final UserRepository _repository;
  User? _user;
  bool _loading = true;

  // 1. 初始化：只执行一次
  @override
  void initState() {
    super.initState();
    _repository = UserRepository();
    _loadData();
  }

  // 2. 依赖变化：InheritedWidget、Theme、MediaQuery 更新时触发
  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    // 例如：根据当前 Theme 动态调整缓存策略
    final brightness = Theme.of(context).brightness;
    _repository.updateCachePolicy(brightness);
  }

  // 3. 配置变化：父 Widget 传入新的参数（key 相同、类型相同）
  @override
  void didUpdateWidget(UserProfile oldWidget) {
    super.didUpdateWidget(oldWidget);
    // 关键判断：只有 userId 变化才重新加载，避免不必要的请求
    if (widget.userId != oldWidget.userId) {
      _loadData();
    }
    // 注意：不要在这里创建新的 Controller，旧的需要 dispose
  }

  // 4. 构建 UI
  @override
  Widget build(BuildContext context) {
    if (_loading) return const Center(child: CircularProgressIndicator());
    return Column(
      children: [
        Text(_user?.name ?? ''),
        ElevatedButton(
          onPressed: widget.onRefresh, // 使用父组件传入的回调
          child: const Text('刷新'),
        ),
      ],
    );
  }

  // 5. 异步操作后必须检查 mounted
  Future<void> _loadData() async {
    setState(() => _loading = true);
    final user = await _repository.fetch(widget.userId);
    // mounted 检查：防止异步回调时 Widget 已从树中移除
    if (!mounted) return;
    setState(() {
      _user = user;
      _loading = false;
    });
  }

  // 6. 销毁：逆序释放资源
  @override
  void dispose() {
    _repository.dispose();
    super.dispose();
  }
}
```

### 生命周期踩坑清单

| 踩坑点 | 错误示范 | 正确做法 |
|--------|----------|----------|
| `didUpdateWidget` 里重建 Controller | 每次父 Widget 重建都 `dispose()` + `new` | 对比旧值，仅变化时重建，且先 dispose 旧的 |
| 异步回调后未检查 `mounted` | `setState(() => data = result)` | `if (mounted) setState(...)` |
| `initState` 里用 `context` | `Theme.of(context)` 报错 | 移入 `didChangeDependencies` |
| `dispose` 顺序错误 | 先 `super.dispose()` 再释放资源 | 先释放自己的资源，最后调 `super.dispose()` |

---

## 2. 父子组件传递参数：三种通信范式

### 2.1 自上而下：构造函数传参

这是最常见、最显式的数据流向。Dart 3.x 推荐全部使用命名参数，提升可读性。

```dart
// 父组件
class Parent extends StatelessWidget {
  const Parent({super.key});

  @override
  Widget build(BuildContext context) {
    return const ChildCard(
      title: '订单详情',
      amount: 199.9,
      isUrgent: true,
    );
  }
}

// 子组件：使用 required 明确必传项
class ChildCard extends StatelessWidget {
  final String title;
  final double amount;
  final bool isUrgent;

  const ChildCard({
    super.key,
    required this.title,
    required this.amount,
    this.isUrgent = false, // 默认值
  });

  @override
  Widget build(BuildContext context) {
    return ListTile(
      title: Text(title),
      subtitle: Text('¥$amount'),
      trailing: isUrgent ? const Icon(Icons.priority_high, color: Colors.red) : null,
    );
  }
}
```

### 2.2 自下而上：回调函数传参

子组件通过回调将事件或数据回传给父组件。这是 Flutter 中替代"子调父"的首选方案。

```dart
// 父组件持有状态，通过回调接收子组件事件
class Parent extends StatefulWidget {
  const Parent({super.key});

  @override
  State<Parent> createState() => _ParentState();
}

class _ParentState extends State<Parent> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return CounterButton(
      count: _count,
      // 传递回调：子组件点击时触发父组件状态更新
      onIncrement: () => setState(() => _count++),
    );
  }
}

// 子组件：接收回调并触发
class CounterButton extends StatelessWidget {
  final int count;
  final VoidCallback onIncrement;

  const CounterButton({
    super.key,
    required this.count,
    required this.onIncrement,
  });

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: onIncrement,
      child: Text('点击了 $count 次'),
    );
  }
}
```

**Dart 3 Records 用于多值回调：**

```dart
// 子组件定义：返回多个值的回调
class FilterPanel extends StatelessWidget {
  final void Function((DateTime, DateTime) range) onDateRangeChanged;

  const FilterPanel({super.key, required this.onDateRangeChanged});

  void _apply() {
    final start = DateTime.now().subtract(const Duration(days: 7));
    final end = DateTime.now();
    onDateRangeChanged((start, end)); // Record 语法
  }

  @override
  Widget build(BuildContext context) => ElevatedButton(onPressed: _apply, child: const Text('应用'));
}

// 父组件解构
FilterPanel(
  onDateRangeChanged: ((start, end)) {
    print('范围：$start 至 $end');
  },
)
```

### 2.3 跨层共享：InheritedWidget

当数据需要穿透多层 Widget 传递给深层子节点时，逐层传参会形成"prop drilling"。`InheritedWidget` 提供了一种依赖注入式的解决方案。

```dart
// 定义共享数据
class AppConfig extends InheritedWidget {
  final String apiBaseUrl;
  final String appVersion;

  const AppConfig({
    super.key,
    required this.apiBaseUrl,
    required this.appVersion,
    required super.child,
  });

  // 判断依赖的组件是否需要重建
  @override
  bool updateShouldNotify(AppConfig oldWidget) {
    return apiBaseUrl != oldWidget.apiBaseUrl ||
           appVersion != oldWidget.appVersion;
  }

  // 静态访问方法
  static AppConfig of(BuildContext context) {
    return context.dependOnInheritedWidgetOfExactType<AppConfig>()!;
  }

  // 只读取不注册依赖（不会触发重建）
  static AppConfig read(BuildContext context) {
    return context.getInheritedWidgetOfExactType<AppConfig>()!;
  }
}

// 任意深层子节点消费
class DeepChild extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final config = AppConfig.of(context);
    return Text('当前版本：${config.appVersion}');
  }
}
```

> **注意**：`dependOnInheritedWidgetOfExactType` 会注册依赖关系，当 `InheritedWidget` 重建时，当前 Widget 也会被标记为需要重建。如果只需要读取一次，使用 `getInheritedWidgetOfExactType`。

---

## 3. 父子组件调用：突破树结构的边界

Flutter 推崇"数据向下，事件向上"的单向数据流。但在某些场景（如父组件需要触发子组件的滚动、表单验证）中，确实需要反向调用。

### 3.1 GlobalKey：直接获取子组件 State

```dart
class Parent extends StatefulWidget {
  const Parent({super.key});

  @override
  State<Parent> createState() => _ParentState();
}

class _ParentState extends State<Parent> {
  // 创建 GlobalKey，类型参数是子组件的 State
  final GlobalKey<_ChildFormState> _formKey = GlobalKey();

  void _submit() {
    // 直接调用子组件的方法
    final isValid = _formKey.currentState?.validate() ?? false;
    if (isValid) {
      final data = _formKey.currentState?.getData();
      print('提交数据：$data');
    }
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 将 GlobalKey 绑定到子组件
        ChildForm(key: _formKey),
        ElevatedButton(onPressed: _submit, child: const Text('提交')),
      ],
    );
  }
}

class ChildForm extends StatefulWidget {
  const ChildForm({super.key});

  @override
  State<ChildForm> createState() => _ChildFormState();
}

class _ChildFormState extends State<ChildForm> {
  final _controller = TextEditingController();

  bool validate() => _controller.text.isNotEmpty;
  String getData() => _controller.text;

  @override
  Widget build(BuildContext context) {
    return TextField(controller: _controller, decoration: const InputDecoration(labelText: '输入内容'));
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }
}
```

**GlobalKey 的性能代价**：
- 每个 `GlobalKey` 都会创建一个对应的 `Element`，且该 `Element` 不会被复用。
- 大量使用 `GlobalKey` 会增加 Element 树的复杂度，影响重建性能。
- **建议**：仅在表单验证、动画控制器、跨树通信等必要场景使用，优先用回调替代。

### 3.2 状态提升（Lifting State Up）：推荐做法

将需要共享的状态和操作方法提升到公共父组件，子组件只负责展示和触发回调。

```dart
// 将状态和控制权上提到父组件，子组件变为纯展示
class Parent extends StatefulWidget {
  const Parent({super.key});

  @override
  State<Parent> createState() => _ParentState();
}

class _ParentState extends State<Parent> {
  final _controller = TextEditingController();

  bool get _isValid => _controller.text.isNotEmpty;

  void _submit() {
    if (_isValid) print('提交：${_controller.text}');
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        TextField(
          controller: _controller,
          decoration: const InputDecoration(labelText: '输入内容'),
        ),
        ElevatedButton(
          onPressed: _isValid ? _submit : null, // 父组件控制按钮可用状态
          child: const Text('提交'),
        ),
      ],
    );
  }
}
```

### 3.3 Notification：冒泡通知

适用于子组件向任意上层组件发送通知，而不需要知道具体父组件是谁。

```dart
// 定义通知
class DeleteItemNotification extends Notification {
  final String itemId;
  DeleteItemNotification(this.itemId);
}

// 子组件发送通知
class SwipeableItem extends StatelessWidget {
  final String itemId;
  const SwipeableItem({super.key, required this.itemId});

  @override
  Widget build(BuildContext context) {
    return ListTile(
      title: Text('Item $itemId'),
      trailing: IconButton(
        icon: const Icon(Icons.delete),
        onPressed: () {
          // 向上冒泡通知
          DeleteItemNotification(itemId).dispatch(context);
        },
      ),
    );
  }
}

// 父组件监听通知
class ItemList extends StatelessWidget {
  final List<String> items;
  final void Function(String id) onDelete;

  const ItemList({super.key, required this.items, required this.onDelete});

  @override
  Widget build(BuildContext context) {
    return NotificationListener<DeleteItemNotification>(
      onNotification: (notification) {
        onDelete(notification.itemId);
        return true; // true：阻止冒泡；false：继续向上冒泡
      },
      child: ListView.builder(
        itemCount: items.length,
        itemBuilder: (context, index) => SwipeableItem(itemId: items[index]),
      ),
    );
  }
}
```

### 三种反向调用方案对比

| 方案 | 耦合度 | 适用场景 | 性能影响 |
|------|--------|----------|----------|
| **GlobalKey** | 高（直接引用 State） | 表单验证、动画控制 | 创建独立 Element，避免滥用 |
| **状态提升** | 低（数据驱动） | 大多数场景首选 | 无额外开销 |
| **Notification** | 中（松耦合冒泡） | 列表项操作、深层事件上报 | 冒泡有轻微遍历开销 |

---

## 4. 控制子组件展示：条件渲染与性能权衡

在 Flutter 中，"展示/隐藏"不只是 `if/else` 那么简单。不同的方式对布局、渲染、状态保持的影响截然不同。

### 4.1 条件渲染：插入与移除

```dart
class _MyState extends State<MyPage> {
  bool _showDetail = false;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        ElevatedButton(
          onPressed: () => setState(() => _showDetail = !_showDetail),
          child: Text(_showDetail ? '收起' : '展开'),
        ),
        // 方式1：if 语句，完全移除 Widget 及其 State
        if (_showDetail) const DetailPanel(),
        // 方式2：三元运算符
        _showDetail ? const DetailPanel() : const SizedBox.shrink(),
      ],
    );
  }
}
```

**特点**：Widget 从树中移除时，对应的 `State` 会执行 `deactivate` → `dispose`。再次展示时重新 `createState` → `initState`，状态不保留。

### 4.2 Visibility：精细控制可见性

```dart
Visibility(
  visible: _showDetail,
  // 保持占位（空间还在，但不绘制）
  maintainState: true,      // 保留 State 对象，不触发 dispose
  maintainAnimation: true,  // 保留 AnimationController
  maintainSize: true,       // 布局时仍占空间（相当于 opacity: 0）
  maintainInteractivity: false, // 隐藏时是否响应点击
  child: const DetailPanel(),
)
```

### 4.3 Offstage：布局但不可见

```dart
Offstage(
  offstage: !_showDetail, // true = 隐藏
  child: const DetailPanel(),
)
```

**特点**：`Offstage` 隐藏的 Widget 仍会参与布局计算，只是最终不绘制。适合需要提前测量尺寸、或频繁切换显示状态的场景。

### 4.4 Opacity：透明度控制

```dart
Opacity(
  opacity: _showDetail ? 1.0 : 0.0,
  child: const DetailPanel(),
)
```

**特点**：Widget 仍在树中，仍响应点击（opacity 为 0 时点击事件穿透行为较复杂）。通常用于淡入淡出动画，配合 `AnimatedOpacity` 使用。

### 4.5 AnimatedSwitcher：带过渡动画的切换

```dart
AnimatedSwitcher(
  duration: const Duration(milliseconds: 300),
  transitionBuilder: (child, animation) {
    return FadeTransition(opacity: animation, child: child);
  },
  child: _showDetail
      ? const DetailPanel(key: ValueKey('detail'))
      : const PlaceholderCard(key: ValueKey('placeholder')),
)
```

**关键点**：`AnimatedSwitcher` 通过 `key` 识别不同的子 Widget。没有 `key` 时，即使 Widget 类型变化，Flutter 也可能认为只是同一 Widget 的重建，从而跳过过渡动画。

### 方案对比与选型

| 方案 | 是否保留 State | 是否参与布局 | 是否响应点击 | 适用场景 |
|------|----------------|--------------|--------------|----------|
| `if / 三元` | 否（重新 init） | 否 | 否 | 低频切换，释放资源 |
| `Visibility` | 可配置 | 可配置 | 可配置 | 需要灵活控制的场景 |
| `Offstage` | 是 | 是 | 否 | 频繁切换，需保持尺寸 |
| `Opacity` | 是 | 是 | 是（有穿透问题） | 淡入淡出动画 |
| `AnimatedSwitcher` | 是 | 是 | 是 | 需要过渡动画的切换 |

---

## 5. 弹窗实现：showDialog 与 showModalBottomSheet

弹窗是组件通信的特殊场景——它在当前页面之上构建新的路由，涉及上下文传递、数据回传和状态同步。

### 5.1 showDialog：居中对话框

```dart
class HomePage extends StatelessWidget {
  const HomePage({super.key});

  Future<void> _showConfirmDialog(BuildContext context) async {
    // await 等待弹窗关闭后的返回值
    final result = await showDialog<bool>(
      context: context,
      barrierDismissible: false, // 点击遮罩不关闭
      builder: (dialogContext) {
        return AlertDialog(
          title: const Text('确认删除'),
          content: const Text('此操作不可撤销，是否继续？'),
          actions: [
            TextButton(
              onPressed: () => Navigator.of(dialogContext).pop(false),
              child: const Text('取消'),
            ),
            TextButton(
              onPressed: () => Navigator.of(dialogContext).pop(true),
              child: const Text('删除', style: TextStyle(color: Colors.red)),
            ),
          ],
        );
      },
    );

    if (result == true) {
      print('执行删除');
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: ElevatedButton(
          onPressed: () => _showConfirmDialog(context),
          child: const Text('删除账户'),
        ),
      ),
    );
  }
}
```

### 5.2 showModalBottomSheet：底部面板

```dart
Future<void> _showFilterSheet(BuildContext context) async {
  final filter = await showModalBottomSheet<Map<String, dynamic>>(
    context: context,
    isScrollControlled: true, // 允许内容高度超过半屏
    shape: const RoundedRectangleBorder(
      borderRadius: BorderRadius.vertical(top: Radius.circular(16)),
    ),
    builder: (sheetContext) {
      return DraggableScrollableSheet(
        expand: false,
        initialChildSize: 0.6,
        builder: (context, scrollController) {
          return FilterContent(
            scrollController: scrollController,
            onApply: (filter) => Navigator.of(context).pop(filter),
          );
        },
      );
    },
  );

  if (filter != null) {
    print('应用筛选：$filter');
  }
}
```

### 5.3 弹窗内的状态管理

弹窗的 `builder` 中创建的是新上下文，如果弹窗内部有交互式状态（如单选、输入），使用 `StatefulBuilder` 可以在不新建 Widget 的情况下管理局部状态。

```dart
showDialog<void>(
  context: context,
  builder: (context) {
    String selectedOption = 'A';

    return StatefulBuilder(
      builder: (context, setState) {
        return AlertDialog(
          content: Column(
            mainAxisSize: MainAxisSize.min,
            children: ['A', 'B', 'C'].map((opt) {
              return RadioListTile<String>(
                title: Text('选项 $opt'),
                value: opt,
                groupValue: selectedOption,
                onChanged: (value) {
                  // 这里的 setState 是 StatefulBuilder 提供的局部刷新
                  setState(() => selectedOption = value!);
                },
              );
            }).toList(),
          ),
          actions: [
            TextButton(
              onPressed: () => Navigator.pop(context, selectedOption),
              child: const Text('确定'),
            ),
          ],
        );
      },
    );
  },
);
```

### 5.4 弹窗通信要点

```mermaid
sequenceDiagram
    participant Parent as 父页面
    participant Dialog as 弹窗 (新路由)
    participant Child as 弹窗内部组件

    Parent->>Dialog: showDialog / showModalBottomSheet
    Dialog->>Child: builder 构建内容
    Child->>Dialog: Navigator.pop(context, result)
    Dialog-->>Parent: await 返回 result
    Parent->>Parent: 根据 result 更新状态
```

> **注意**：弹窗内使用 `Navigator.pop` 时，确保传入的是弹窗自己的 `context`（即 `builder` 参数里的 `context`），而不是父页面的 `context`，否则可能关闭整个页面。

---

## 6. 页面导航传参与返回结果

`Navigator` 是 Flutter 中管理页面栈的核心 API。页面间的数据传递分为"前进传参"和"返回收参"两个阶段。

### 6.1 构造函数传参：最直观的方式

```dart
// 页面 A：跳转时直接传入参数
Navigator.of(context).push(
  MaterialPageRoute(
    builder: (context) => DetailPage(
      articleId: '12345',
      title: 'Flutter 性能优化',
    ),
  ),
);

// 页面 B：通过构造函数接收
class DetailPage extends StatelessWidget {
  final String articleId;
  final String title;

  const DetailPage({super.key, required this.articleId, required this.title});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(title)),
      body: Text('文章 ID：$articleId'),
    );
  }
}
```

### 6.2 通过 RouteSettings 传参：解耦路由与页面

当使用命名路由或需要统一路由管理时，可以通过 `settings.arguments` 传参。

```dart
// 跳转时包装参数
Navigator.of(context).pushNamed(
  '/detail',
  arguments: {
    'articleId': '12345',
    'title': 'Flutter 性能优化',
  },
);

// 页面内提取参数
class DetailPage extends StatelessWidget {
  const DetailPage({super.key});

  @override
  Widget build(BuildContext context) {
    // ModalRoute.of 获取当前路由的配置信息
    final args = ModalRoute.of(context)!.settings.arguments as Map<String, dynamic>;
    final articleId = args['articleId'] as String;
    final title = args['title'] as String;

    return Scaffold(
      appBar: AppBar(title: Text(title)),
      body: Text('文章 ID：$articleId'),
    );
  }
}
```

**Dart 3 优化：使用 Sealed Class 替代 Map，获得类型安全**

```dart
// 定义路由参数类
sealed class RouteArgs {}

final class DetailArgs extends RouteArgs {
  final String articleId;
  final String title;
  DetailArgs({required this.articleId, required this.title});
}

// 使用时类型安全
Navigator.of(context).pushNamed('/detail', arguments: DetailArgs(articleId: '123', title: '优化'));

final args = ModalRoute.of(context)!.settings.arguments;
if (args is DetailArgs) {
  print(args.articleId); // 有完整代码补全和类型检查
}
```

### 6.3 接收返回结果：await Navigator.push

```dart
class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  String? _selectedAddress;

  Future<void> _selectAddress() async {
    // await 等待页面 B 关闭，获取返回值
    final result = await Navigator.of(context).push<String>(
      MaterialPageRoute(builder: (context) => const AddressListPage()),
    );

    // result 为 null 表示用户直接返回，没有选择
    if (result != null) {
      setState(() => _selectedAddress = result);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(_selectedAddress ?? '暂未选择地址'),
            ElevatedButton(
              onPressed: _selectAddress,
              child: const Text('选择地址'),
            ),
          ],
        ),
      ),
    );
  }
}

// 页面 B：返回时携带数据
class AddressListPage extends StatelessWidget {
  const AddressListPage({super.key});

  @override
  Widget build(BuildContext context) {
    final addresses = ['北京市朝阳区', '上海市浦东新区', '深圳市南山区'];

    return Scaffold(
      appBar: AppBar(title: const Text('选择地址')),
      body: ListView.builder(
        itemCount: addresses.length,
        itemBuilder: (context, index) {
          return ListTile(
            title: Text(addresses[index]),
            onTap: () {
              // 关闭当前页面并返回选中的地址
              Navigator.of(context).pop(addresses[index]);
            },
          );
        },
      ),
    );
  }
}
```

### 6.4 导航传参的核心流程

```mermaid
graph LR
    A[页面 A] -- push / arguments --> B[页面 B]
    B -- pop result --> A
    A -- setState --> A[更新 UI]
```

---

## 质量自检清单

- [ ] 生命周期各阶段是否只做了该阶段的事？（initState 不访问 `context`，dispose 逆序释放）
- [ ] 父子通信是否优先使用了构造函数 + 回调，而非 GlobalKey？
- [ ] 条件渲染方案是否考虑了 State 保留需求？（频繁切换用 `Offstage`，彻底移除用 `if`）
- [ ] 弹窗内是否使用了正确的 `context` 调用 `Navigator.pop`？
- [ ] 页面传参是否避免了裸 `Map<String, dynamic>`，使用了类型安全的封装类？
- [ ] 异步操作后是否检查了 `mounted`？
