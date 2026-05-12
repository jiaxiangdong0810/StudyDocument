# Widget 分类与状态管理

Flutter 的 Widget 体系分为 StatelessWidget 和 StatefulWidget 两大类。理解它们的生命周期差异、State 的持久化机制，以及 Key 的正确使用，是构建可靠 UI 的基础。

---

## 1. StatelessWidget：无状态组件

### 基本结构

```dart
class Greeting extends StatelessWidget {
  final String name;
  
  const Greeting({super.key, required this.name});

  @override
  Widget build(BuildContext context) {
    return Text('Hello, $name');
  }
}
```

### 特性

- **不可变**：所有字段必须是 `final`，Widget 创建后不可修改
- **轻量级**：没有 State 对象，内存占用小
- **重建成本低**：父组件重建时，子组件可被 `const` 优化跳过

### 适用场景

```dart
// 纯展示型组件：只依赖传入参数和 Theme
class IconButton extends StatelessWidget {
  final IconData icon;
  final VoidCallback onPressed;
  
  const IconButton({required this.icon, required this.onPressed});

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onPressed,
      child: Icon(icon, color: Theme.of(context).primaryColor),
    );
  }
}
```

---

## 2. StatefulWidget：有状态组件

### 双类结构

```dart
// Widget 部分：不可变配置，负责创建 State
class Counter extends StatefulWidget {
  final int initialValue;
  
  const Counter({super.key, this.initialValue = 0});

  @override
  State<Counter> createState() => _CounterState();
}

// State 部分：可变状态，持有业务逻辑和 UI 状态
class _CounterState extends State<Counter> {
  late int _count;

  @override
  void initState() {
    super.initState();
    _count = widget.initialValue; // 从 Widget 读取初始值
  }

  void _increment() {
    setState(() => _count++); // 标记需要重建
  }

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: _increment,
      child: Text('Count: $_count'),
    );
  }
}
```

### 为什么分离 Widget 和 State

```
┌─────────────────────────────────────────────────────────────┐
│                     StatefulWidget                           │
│  ┌──────────────┐              ┌──────────────┐            │
│  │   Counter    │ ──create──→  │  _CounterState│            │
│  │  (配置容器)   │              │  (状态持有者) │            │
│  ├──────────────┤              ├──────────────┤            │
│  │ - key        │              │ - _count     │            │
│  │ - initialVal │              │ - context    │            │
│  │ - createState│              │ - widget     │            │
│  └──────────────┘              │ - build()    │            │
│         │                      └──────────────┘            │
│         │                             │                    │
│         │  重建时更新引用               │  长期存活          │
│         └────────────────────────────→│                    │
│                                       │                    │
│  新 Counter(initial: 10)              │  State 保持        │
│         │                             │  _count 不重置     │
│         └────────────────────────────→│                    │
└─────────────────────────────────────────────────────────────┘
```

**分离的好处**：
- Widget 可频繁重建，State 保持稳定
- 位置不变时，即使父 Widget 传入新配置，State 也能保留
- 支持动画、表单等需要持续状态的场景

---

## 3. State 生命周期

```
┌─────────────────────────────────────────────────────────────┐
│                      State 生命周期                          │
├─────────────────────────────────────────────────────────────┤
│  createState()                                              │
│       │                                                     │
│       ▼                                                     │
│  ┌──────────────┐                                           │
│  │  initState() │ ← 初始化：订阅、控制器、初始计算            │
│  └──────┬───────┘                                           │
│         │                                                   │
│         ▼                                                   │
│  ┌──────────────┐                                           │
│  │   didChange  │ ← 父 Widget 重建，传入新配置                │
│  │Dependencies │   处理依赖变化（如 InheritedWidget）          │
│  └──────┬───────┘                                           │
│         │                                                   │
│         ▼                                                   │
│  ┌──────────────┐     ┌──────────────┐                      │
│  │    build()   │ ←←← │  setState()  │ ← 用户交互            │
│  └──────┬───────┘     └──────────────┘                      │
│         │                                                   │
│         │ ←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←       │
│         │              didUpdateWidget()                    │
│         │              (Widget 配置变化，但类型相同)           │
│         ▼                                                   │
│  ┌──────────────┐                                           │
│  │   dispose()  │ ← 销毁：取消订阅、释放控制器                │
│  └──────────────┘                                           │
└─────────────────────────────────────────────────────────────┘
```

### 各阶段实践

```dart
class _UserProfileState extends State<UserProfile> {
  late final UserController _controller;
  StreamSubscription? _subscription;

  @override
  void initState() {
    super.initState();
    // 初始化：创建控制器
    _controller = UserController(widget.userId);
    // 订阅数据流
    _subscription = _controller.stream.listen(_onData);
  }

  @override
  void didUpdateWidget(UserProfile oldWidget) {
    super.didUpdateWidget(oldWidget);
    // 处理配置变化
    if (widget.userId != oldWidget.userId) {
      _subscription?.cancel();
      _controller.dispose();
      _controller = UserController(widget.userId);
      _subscription = _controller.stream.listen(_onData);
    }
  }

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    // 依赖的 InheritedWidget 变化时调用
    final theme = Theme.of(context);
    // 基于新 theme 调整
  }

  @override
  Widget build(BuildContext context) {
    return StreamBuilder(
      stream: _controller.stream,
      builder: (context, snapshot) {
        return UserCard(snapshot.data);
      },
    );
  }

  void _onData(User user) {
    if (mounted) { // 检查是否仍在树中
      setState(() {});
    }
  }

  @override
  void dispose() {
    // 清理资源：必须调用，防止内存泄漏
    _subscription?.cancel();
    _controller.dispose();
    super.dispose();
  }
}
```

### mounted 检查的重要性

```dart
void _loadData() async {
  final data = await api.fetch();
  
  // 危险：异步操作后 Widget 可能已被移除
  setState(() => _data = data); // 可能抛出异常
  
  // 正确：检查 mounted
  if (mounted) {
    setState(() => _data = data);
  }
}
```

---

## 4. InheritedWidget：依赖注入

### 实现全局状态共享

```dart
class AppTheme extends InheritedWidget {
  final ThemeData theme;
  final VoidCallback onToggle;

  const AppTheme({
    super.key,
    required this.theme,
    required this.onToggle,
    required super.child,
  });

  // 判断依赖的 Widget 是否需要重建
  @override
  bool updateShouldNotify(AppTheme oldWidget) {
    return theme != oldWidget.theme;
  }

  // 静态方法简化访问
  static AppTheme of(BuildContext context) {
    return context.dependOnInheritedWidgetOfExactType<AppTheme>()!;
  }
}
```

### 使用方式

```dart
// 在 Widget 树高层提供
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return AppTheme(
      theme: _theme,
      onToggle: _toggleTheme,
      child: MaterialApp(
        theme: _theme,
        home: HomePage(),
      ),
    );
  }
}

// 在任意子节点消费
class ThemedText extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final appTheme = AppTheme.of(context);
    return Text(
      'Themed',
      style: appTheme.theme.textTheme.bodyLarge,
    );
  }
}
```

### 依赖通知机制

```dart
// 注册依赖关系
final theme = context.dependOnInheritedWidgetOfExactType<AppTheme>();

// Framework 做的事情：
// 1. 找到最近的 AppTheme 祖先 Element
// 2. 将当前 Element 加入 AppTheme 的 _dependents 列表
// 3. AppTheme 重建时，通知所有 _dependents 重建
```

---

## 5. Key 的作用

### Key 类型对比

```dart
// 1. ValueKey：基于值的标识
ListTile(key: ValueKey(user.id), title: Text(user.name))

// 2. ObjectKey：基于对象身份的标识
AnimatedListItem(key: ObjectKey(item))

// 3. UniqueKey：每次创建都不同
Widget build() => Container(key: UniqueKey()); // 慎用，强制重建

// 4. GlobalKey：跨树访问
final _formKey = GlobalKey<FormState>();
Form(key: _formKey, child: ...)
_formKey.currentState?.validate();
```

### 列表中的 Key 使用

```dart
// 问题：无 Key 时列表项无法保持状态
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    return CheckboxListTile(
      // 删除第一项后，原第二项复用了第一个 Element
      // 但显示的数据变了，勾选状态却还保留
      value: _checked[index],
      title: Text(items[index]),
    );
  },
)

// 解决：使用 Key 标识列表项身份
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    final item = items[index];
    return CheckboxListTile(
      key: ValueKey(item.id), // Framework 根据 Key 匹配 Element
      value: item.isChecked,
      title: Text(item.name),
    );
  },
)
```

### GlobalKey 的使用场景

```dart
class _LoginPageState extends State<LoginPage> {
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();

  void _submit() {
    // 通过 GlobalKey 访问 FormState
    if (_formKey.currentState?.validate() ?? false) {
      // 验证通过
    }
  }

  @override
  Widget build(BuildContext context) {
    return Form(
      key: _formKey,
      child: Column(
        children: [
          TextFormField(
            controller: _emailController,
            validator: (v) => v?.contains('@') ?? false ? null : '邮箱格式错误',
          ),
          ElevatedButton(
            onPressed: _submit,
            child: Text('登录'),
          ),
        ],
      ),
    );
  }
}
```

**GlobalKey 的代价**：
- 创建全局查找表，增加内存开销
- 破坏组件封装，应谨慎使用
- 优先使用回调或状态管理传递数据

---

## 6. Widget 选型决策树

```
是否需要状态？
    │
    ├── 否 → StatelessWidget
    │         └── 能否 const 优化？
    │               ├── 是 → const MyWidget()
    │               └── 否 → MyWidget()
    │
    └── 是 → StatefulWidget
              │
              ├── 状态是否简单？
              │     ├── 是 → 直接 State + setState
              │     └── 否 → 状态管理方案
              │
              └── 状态作用范围？
                    ├── 单个 Widget → State 内部管理
                    ├── 父子间传递 → Callback + ValueNotifier
                    ├── 跨多个页面 → Riverpod / BLoC
                    └── 全局状态 → Provider / InheritedWidget
```

---

## 7. 常见陷阱

### 陷阱 1：在 build 中创建 State

```dart
// 错误：每次 build 都创建新 Controller
Widget build(BuildContext context) {
  final controller = AnimationController(...); // 泄漏！
  return AnimatedBuilder(...);
}

// 正确：在 initState 中创建
class _MyWidgetState extends State<MyWidget> {
  late AnimationController _controller;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(...);
  }
  
  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }
}
```

### 陷阱 2：setState 在构建期调用

```dart
// 错误：在 build 中直接调用 setState
Widget build(BuildContext context) {
  if (someCondition) {
    setState(() {}); // 抛出异常：构建期间不能标记脏状态
  }
  return Container();
}

// 正确：使用 post frame callback
@override
void initState() {
  super.initState();
  WidgetsBinding.instance.addPostFrameCallback((_) {
    setState(() {
      // 第一帧渲染后执行
    });
  });
}
```

### 陷阱 3：dispose 后使用 State

```dart
void _loadData() async {
  final data = await fetch();
  if (mounted) { // 必须检查
    setState(() => _data = data);
  }
}
```
