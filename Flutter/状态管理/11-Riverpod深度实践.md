# Riverpod 深度实践

Riverpod 不是 Provider 的简单升级，而是对 Flutter 状态管理的重新设计。它的核心优势在于**编译期安全**和**自动依赖追踪**，从根本上消除了 Provider 的运行时错误。

---

## 1. 核心设计：为什么 Riverpod 更安全

### Provider 的问题

```dart
// Provider：运行时可能崩溃
Widget build(BuildContext context) {
  final counter = context.watch<Counter>(); // 忘记包裹 Provider → 运行时异常
  return Text('${counter.count}');
}
```

### Riverpod 的编译期保证

```dart
// Riverpod：未定义直接编译错误
final counterProvider = StateProvider<int>((ref) => 0);

class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider); // 编译器知道 provider 存在
    return Text('$count');
  }
}
```

**实现原理**：Riverpod 的 Provider 是**全局可引用的顶级变量**，编译器能在静态分析阶段验证其存在性。而 Provider 包依赖 `BuildContext` 运行时查找，无法编译期验证。

---

## 2. Provider 类型与选型

```
┌─────────────────────────────────────────────────────────────┐
│                      Provider 类型矩阵                       │
├───────────────┬─────────────────┬───────────────────────────┤
│     类型      │    适用场景     │         特征              │
├───────────────┼─────────────────┼───────────────────────────┤
│ Provider      │ 不可变对象/服务 │ 只读，无状态通知          │
├───────────────┼─────────────────┼───────────────────────────┤
│ StateProvider │ 简单可写状态    │ 支持 .notifier 修改       │
├───────────────┼─────────────────┼───────────────────────────┤
│ FutureProvider│ 异步一次性数据  │ 自动处理 loading/error    │
├───────────────┼─────────────────┼───────────────────────────┤
│ StreamProvider│ 实时数据流      │ 持续监听，自动取消        │
├───────────────┼─────────────────┼───────────────────────────┤
│ StateNotifier │ 复杂业务逻辑    │ 强制不可变，方法驱动      │
├───────────────┼─────────────────┼───────────────────────────┤
│ AsyncNotifier │ 异步+复杂逻辑   │ StateNotifier + 异步支持  │
└───────────────┴─────────────────┴───────────────────────────┘
```

### 2.1 Provider：服务与配置

```dart
// 常量配置
final apiBaseUrlProvider = Provider<String>((ref) => 'https://api.app.com');

// 服务实例（单例）
final dioProvider = Provider<Dio>((ref) {
  final baseUrl = ref.watch(apiBaseUrlProvider); // 自动依赖
  return Dio(BaseOptions(baseUrl: baseUrl));
});

// 使用
final dio = ref.read(dioProvider); // 不监听变化，只获取实例
```

**为什么用 `read` 获取服务**：服务实例通常不会在运行时替换，无需监听变化。用 `read` 避免不必要的 widget 重建。

### 2.2 StateProvider：简单状态

```dart
final selectedTabProvider = StateProvider<int>((ref) => 0);
final searchQueryProvider = StateProvider<String>((ref) => '');

// 使用
class HomePage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final tab = ref.watch(selectedTabProvider);
    
    return BottomNavigationBar(
      currentIndex: tab,
      onTap: (index) => ref.read(selectedTabProvider.notifier).state = index,
      items: [...],
    );
  }
}
```

**适用边界**：只存简单值类型（int, String, bool）。复杂对象用 StateNotifier。

### 2.3 FutureProvider：异步数据

```dart
final userProvider = FutureProvider<User>((ref) async {
  final dio = ref.watch(dioProvider);
  final response = await dio.get('/user/me');
  return User.fromJson(response.data);
});

// 使用：自动处理 loading/error/success
class ProfilePage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final userAsync = ref.watch(userProvider);
    
    return userAsync.when(
      loading: () => const CircularProgressIndicator(),
      error: (err, stack) => ErrorView(err.toString()),
      data: (user) => UserProfile(user),
    );
  }
}
```

**自动刷新机制**：

```dart
final userProvider = FutureProvider<User>((ref) async {
  // 监听其他 provider，变化时自动重新执行
  final userId = ref.watch(selectedUserIdProvider);
  
  final dio = ref.read(dioProvider);
  return await dio.get('/users/$userId');
});
```

### 2.4 StreamProvider：实时数据流

```dart
final messagesProvider = StreamProvider<List<Message>>((ref) {
  final chatId = ref.watch(currentChatIdProvider);
  final repo = ref.read(chatRepositoryProvider);
  
  return repo.watchMessages(chatId); // 返回 Stream
});

// 使用与 FutureProvider 相同
final messages = ref.watch(messagesProvider);
return messages.when(
  loading: () => LoadingIndicator(),
  error: (e, _) => ErrorView(e),
  data: (list) => MessageList(list),
);
```

**生命周期管理**：Riverpod 自动处理 Stream 订阅和取消，无需手动 dispose。

---

## 3. StateNotifier：复杂业务逻辑

### 为什么不用 ChangeNotifier

| 特性 | ChangeNotifier | StateNotifier |
|------|---------------|---------------|
| 状态可变 | 是（可随意修改字段） | 否（必须通过 state =） |
| 通知方式 | notifyListeners() | 自动通知（state setter） |
| 线程安全 | 需手动保证 | 强制单线程 |
| 测试性 | 需监听变化 | 直接读取 state |

StateNotifier 通过**强制不可变**避免意外修改，通过**单一 state 出口**简化调试。

### 基础用法

```dart
// 定义状态（不可变）
@immutable
class CartState {
  final List<Item> items;
  final double total;
  
  const CartState({this.items = const [], this.total = 0});
  
  CartState copyWith({List<Item>? items, double? total}) =>
    CartState(items: items ?? this.items, total: total ?? this.total);
}

// 定义 Notifier
class CartNotifier extends StateNotifier<CartState> {
  CartNotifier() : super(const CartState());
  
  void addItem(Item item) {
    final newItems = [...state.items, item];
    final newTotal = newItems.fold(0.0, (sum, i) => sum + i.price);
    
    state = state.copyWith(items: newItems, total: newTotal);
  }
  
  void removeItem(String itemId) {
    final newItems = state.items.where((i) => i.id != itemId).toList();
    state = state.copyWith(
      items: newItems,
      total: newItems.fold(0.0, (sum, i) => sum + i.price),
    );
  }
}

// 注册 Provider
final cartProvider = StateNotifierProvider<CartNotifier, CartState>((ref) {
  return CartNotifier();
});

// 使用
class CartPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final cart = ref.watch(cartProvider);      // 监听状态变化
    final notifier = ref.read(cartProvider.notifier); // 读取操作接口
    
    return Column(
      children: [
        Text('Total: ${cart.total}'),
        ElevatedButton(
          onPressed: () => notifier.addItem(item),
          child: Text('Add'),
        ),
      ],
    );
  }
}
```

### AsyncNotifier：异步业务逻辑

```dart
class LoginNotifier extends AsyncNotifier<User> {
  @override
  Future<User> build() async {
    // 初始化：检查本地缓存的登录状态
    final prefs = await SharedPreferences.getInstance();
    final token = prefs.getString('token');
    if (token != null) return _validateToken(token);
    throw UnauthorizedException();
  }
  
  Future<void> login(String email, String password) async {
    state = const AsyncLoading(); // 进入 loading
    
    try {
      final authService = ref.read(authServiceProvider);
      final user = await authService.login(email, password);
      
      await _saveToken(user.token);
      state = AsyncData(user); // 成功
    } catch (e, stack) {
      state = AsyncError(e, stack); // 失败
    }
  }
  
  Future<void> logout() async {
    await _clearToken();
    state = const AsyncError(UnauthorizedException());
  }
}

final authProvider = AsyncNotifierProvider<LoginNotifier, User>(LoginNotifier.new);

// 使用
class LoginPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final authState = ref.watch(authProvider);
    
    return authState.when(
      data: (user) => HomePage(user),
      loading: () => LoadingScreen(),
      error: (e, _) => LoginForm(
        onSubmit: (e, p) => ref.read(authProvider.notifier).login(e, p),
      ),
    );
  }
}
```

---

## 4. 自动依赖追踪原理

```dart
final configProvider = Provider<Config>((ref) => Config());

final apiClientProvider = Provider<ApiClient>((ref) {
  final config = ref.watch(configProvider); // 建立依赖关系
  return ApiClient(baseUrl: config.baseUrl);
});

final userProvider = FutureProvider<User>((ref) async {
  final client = ref.watch(apiClientProvider); // 链式依赖
  return await client.fetchUser();
});
```

**依赖图**：

```
configProvider ───→ apiClientProvider ───→ userProvider
      │                     │                   │
      │                     │                   │
      └─ 变化时自动重建 ────┴─ 变化时自动重建 ───┘
```

**实现机制**：

```dart
// Riverpod 内部简化逻辑
class ProviderElement {
  final _dependencies = <ProviderElement>[];
  final _dependents = <ProviderElement>[];
  
  void watch(ProviderElement dependency) {
    _dependencies.add(dependency);
    dependency._dependents.add(this);
  }
  
  void onChange() {
    // 递归通知所有依赖者重建
    for (final dependent in _dependents) {
      dependent.markNeedsRebuild();
    }
  }
}
```

---

## 5. 依赖注入与测试

### Provider Override

```dart
void main() {
  test('购物车逻辑测试', () {
    final container = ProviderContainer(
      overrides: [
        // 注入 Mock 服务
        dioProvider.overrideWithValue(MockDio()),
        // 注入测试初始状态
        cartProvider.overrideWith((ref) => CartNotifier.test(items: [mockItem])),
      ],
    );
    
    final cart = container.read(cartProvider.notifier);
    cart.addItem(newItem);
    
    expect(container.read(cartProvider).items.length, 2);
  });
}
```

### Widget 测试

```dart
testWidgets('登录流程集成测试', (tester) async {
  final container = ProviderContainer(
    overrides: [
      authServiceProvider.overrideWithValue(MockAuthService()),
    ],
  );
  
  await tester.pumpWidget(
    UncontrolledProviderScope(
      container: container,
      child: MaterialApp(home: LoginPage()),
    ),
  );
  
  // 执行登录
  await tester.enterText(find.byType(TextField).first, 'test@email.com');
  await tester.tap(find.byType(ElevatedButton));
  await tester.pumpAndSettle();
  
  // 验证状态
  final authState = container.read(authProvider);
  expect(authState.value?.email, 'test@email.com');
});
```

---

## 6. 性能优化

### 6.1 选择性监听

```dart
// 优化前：整个列表重建
final cart = ref.watch(cartProvider);
Text('Total: ${cart.total}');

// 优化后：只监听 total，购物车内容变化不触发重建
final total = ref.watch(cartProvider.select((c) => c.total));
Text('Total: $total');
```

### 6.2 使用 ProviderScope 隔离

```dart
// 列表项独立状态，不互相影响
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    return ProviderScope(
      overrides: [
        currentItemProvider.overrideWithValue(items[index]),
      ],
      child: const ItemTile(), // 每个 item 有自己的 scope
    );
  },
)
```

### 6.3 避免不必要监听

```dart
// 错误：在 build 中使用 read 后 watch
Widget build(BuildContext context, WidgetRef ref) {
  final service = ref.read(serviceProvider); // 获取服务
  final data = ref.watch(dataProvider);      // 监听数据
  
  // service 可能在 data 变化后失效，但不会被重建
  return Container();
}

// 正确：需要保持依赖关系时全部使用 watch
Widget build(BuildContext context, WidgetRef ref) {
  final service = ref.watch(serviceProvider); // 如果 service 可能变化
  final data = ref.watch(dataProvider);
  return Container();
}
```

---

## 7. 最佳实践总结

| 场景 | 推荐方案 | 示例 |
|------|----------|------|
| 服务/配置 | `Provider` + `read` | `final dio = ref.read(dioProvider)` |
| 简单 UI 状态 | `StateProvider` | `StateProvider<int>((ref) => 0)` |
| 异步一次性数据 | `FutureProvider` | 用户资料、配置加载 |
| 实时数据流 | `StreamProvider` | WebSocket、Firebase |
| 复杂业务逻辑 | `StateNotifier` | 购物车、表单验证 |
| 异步+业务逻辑 | `AsyncNotifier` | 登录、支付流程 |
| 派生计算值 | `Provider` + `watch` | 过滤列表、统计信息 |

**代码组织**：

```
lib/
├── main.dart
├── app.dart
├── features/
│   └── auth/
│       ├── providers/
│       │   ├── auth_provider.dart      # AsyncNotifier
│       │   └── auth_service_provider.dart # 服务注入
│       ├── models/
│       │   └── user.dart
│       └── views/
│           └── login_page.dart
└── core/
    └── providers/
        └── dio_provider.dart
```

---

## 8. 常见陷阱

```dart
// 陷阱1：在异步操作后继续使用 ref
void onPressed(WidgetRef ref) async {
  final data = await fetchData();
  // 危险：如果 widget 已卸载，ref 可能无效
  ref.read(provider.notifier).update(data);
}

// 修正：检查 mounted
void onPressed(BuildContext context, WidgetRef ref) async {
  final data = await fetchData();
  if (!context.mounted) return;
  ref.read(provider.notifier).update(data);
}

// 陷阱2：忘记监听依赖导致数据不刷新
final userProvider = FutureProvider((ref) async {
  final dio = ref.read(dioProvider); // 应该用 watch
  return dio.get('/user');
});

// 陷阱3：在 build 中调用 state 修改
Widget build(BuildContext context, WidgetRef ref) {
  ref.read(counterProvider.notifier).state++; // 会导致无限重建
  return Container();
}
```
