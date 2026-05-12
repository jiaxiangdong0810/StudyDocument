# 路由与导航 Navigator 2.0

Navigator 2.0（声明式导航）将路由从命令式操作（push/pop）转变为状态驱动的声明式描述。配合 Router 和深度链接，实现 URL 与页面栈的双向同步。

---

## 1. Navigator 1.0 vs 2.0

### 1.0 命令式的问题

```dart
// 命令式：直接操作导航栈
Navigator.push(context, MaterialPageRoute(builder: (_) => DetailPage()));
Navigator.pop(context);

// 问题：
// 1. 无法同步 URL（Web 支持差）
// 2. 深层导航代码分散在回调中
// 3. 状态与 UI 不一致风险
```

### 2.0 声明式的核心思想

```
状态 (List<Page>) → RouterDelegate → 导航栈
                        ↑
                    用户操作
                        ↓
              setNewRoutePath → 更新状态
```

**关键转变**：路由栈是状态的函数。改变状态，UI 自动同步。

---

## 2. Navigator 2.0 核心组件

```
┌─────────────────────────────────────────────────────────────┐
│                     Navigator 2.0 架构                       │
├───────────────┬─────────────────────────────────────────────┤
│  Router       │ 顶层入口，协调解析器和委托器                 │
├───────────────┼─────────────────────────────────────────────┤
│  RouteInformationParser  │ 解析 URL → RouteInformation       │
├───────────────┼─────────────────────────────────────────────┤
│  RouterDelegate          │ 管理 Page 列表，响应导航状态变化    │
├───────────────┼─────────────────────────────────────────────┤
│  BackButtonDispatcher    │ 处理返回按钮（Android/Web）         │
├───────────────┼─────────────────────────────────────────────┤
│  Page         │ 不可变的路由配置，对应一个页面               │
└───────────────┴─────────────────────────────────────────────┘
```

### 2.1 Page：路由配置

```dart
// Page 是 Navigator 2.0 的核心，不可变配置对象
MaterialPage(
  key: ValueKey('home'),      // 唯一标识，决定 Element 复用
  child: HomePage(),
  arguments: {'tab': 0},      // 传递参数
)

// 自定义 Page 实现转场动画
class FadePage extends Page {
  final Widget child;
  
  const FadePage({required this.child, super.key});
  
  @override
  Route createRoute(BuildContext context) {
    return PageRouteBuilder(
      settings: this,
      pageBuilder: (_, __, ___) => child,
      transitionsBuilder: (_, anim, __, child) {
        return FadeTransition(opacity: anim, child: child);
      },
    );
  }
}
```

### 2.2 RouteInformationParser：URL 解析

```dart
// 定义路由配置类
@immutable
class AppRoute {
  final String path;
  final Map<String, String> params;
  final Map<String, String> query;
  
  const AppRoute.home() : path = '/', params = const {}, query = const {};
  const AppRoute.detail(String id) : path = '/detail', params = {'id': id}, query = const {};
  const AppRoute.settings() : path = '/settings', params = const {}, query = const {};
}

class AppRouteInformationParser extends RouteInformationParser<AppRoute> {
  @override
  Future<AppRoute> parseRouteInformation(RouteInformation routeInformation) async {
    final uri = Uri.parse(routeInformation.location ?? '/');
    
    switch (uri.path) {
      case '/':
        return const AppRoute.home();
      case '/detail':
        return AppRoute.detail(uri.queryParameters['id'] ?? '');
      case '/settings':
        return const AppRoute.settings();
      default:
        return const AppRoute.home(); // 404 回退
    }
  }
  
  @override
  RouteInformation? restoreRouteInformation(AppRoute configuration) {
    // 状态 → URL 的反向映射
    switch (configuration.path) {
      case '/':
        return const RouteInformation(location: '/');
      case '/detail':
        return RouteInformation(
          location: '/detail?id=${configuration.params['id']}',
        );
      default:
        return null;
    }
  }
}
```

### 2.3 RouterDelegate：导航状态管理

```dart
class AppRouterDelegate extends RouterDelegate<AppRoute>
    with ChangeNotifier, PopNavigatorRouterDelegateMixin<AppRoute> {
  
  @override
  final GlobalKey<NavigatorState> navigatorKey = GlobalKey();
  
  // 核心：Page 列表，声明式描述当前导航栈
  final List<Page> _pages = [];
  
  AppRouterDelegate() {
    _pages.add(_buildPage(const AppRoute.home()));
  }
  
  @override
  AppRoute get currentConfiguration {
    // 从当前 Page 列表还原路由配置
    if (_pages.isEmpty) return const AppRoute.home();
    
    final key = _pages.last.key as ValueKey<String>?;
    return switch (key?.value) {
      'home' => const AppRoute.home(),
      'detail' => AppRoute.detail(_detailId ?? ''),
      'settings' => const AppRoute.settings(),
      _ => const AppRoute.home(),
    };
  }
  
  @override
  Widget build(BuildContext context) {
    return Navigator(
      key: navigatorKey,
      pages: List.unmodifiable(_pages), // 声明式页面栈
      onPopPage: (route, result) {
        if (!route.didPop(result)) return false;
        _pages.removeLast();
        notifyListeners();
        return true;
      },
    );
  }
  
  @override
  Future<void> setNewRoutePath(AppRoute configuration) async {
    // 外部路由变化（如浏览器地址栏输入）触发
    switch (configuration.path) {
      case '/':
        _pages..clear()..add(_buildPage(configuration));
      case '/detail':
        if (_pages.length == 1) {
          _pages.add(_buildPage(configuration));
        } else {
          _pages.last = _buildPage(configuration);
        }
      case '/settings':
        _pages.add(_buildPage(configuration));
    }
    notifyListeners();
  }
  
  // 导航操作 API
  void pushDetail(String id) {
    _detailId = id;
    _pages.add(_buildPage(AppRoute.detail(id)));
    notifyListeners();
  }
  
  void pushSettings() {
    _pages.add(_buildPage(const AppRoute.settings()));
    notifyListeners();
  }
  
  void pop() {
    if (_pages.length > 1) {
      _pages.removeLast();
      notifyListeners();
    }
  }
  
  Page _buildPage(AppRoute route) {
    return MaterialPage(
      key: ValueKey('${route.path}_${route.params['id']}'),
      child: switch (route.path) {
        '/' => const HomePage(),
        '/detail' => DetailPage(id: route.params['id']!),
        '/settings' => const SettingsPage(),
        _ => const HomePage(),
      },
    );
  }
}
```

---

## 3. 与 Riverpod 集成

将 RouterDelegate 作为 Riverpod 状态管理，实现全局导航控制。

```dart
// 导航状态
@immutable
class NavigationState {
  final List<AppRoute> stack;
  
  const NavigationState({this.stack = const [AppRoute.home()]});
  
  NavigationState push(AppRoute route) =>
    NavigationState(stack: [...stack, route]);
  
  NavigationState pop() =>
    stack.length > 1 ? NavigationState(stack: stack.sublist(0, stack.length - 1)) : this;
  
  NavigationState replace(AppRoute route) =>
    NavigationState(stack: [...stack.sublist(0, stack.length - 1), route]);
}

// Notifier 管理
class NavigationNotifier extends StateNotifier<NavigationState> {
  NavigationNotifier() : super(const NavigationState());
  
  void push(AppRoute route) => state = state.push(route);
  void pop() => state = state.pop();
  void replace(AppRoute route) => state = state.replace(route);
  void reset() => state = const NavigationState();
}

final navigationProvider = StateNotifierProvider<NavigationNotifier, NavigationState>((ref) {
  return NavigationNotifier();
});

// RouterDelegate 监听 Riverpod
class RiverpodRouterDelegate extends RouterDelegate<AppRoute>
    with ChangeNotifier, PopNavigatorRouterDelegateMixin<AppRoute> {
  
  RiverpodRouterDelegate(this._ref) {
    // 监听导航状态变化，触发重建
    _ref.listen(navigationProvider, (_, __) => notifyListeners());
  }
  
  final Ref _ref;
  
  @override
  GlobalKey<NavigatorState> get navigatorKey => GlobalKey<NavigatorState>();
  
  @override
  AppRoute get currentConfiguration {
    final stack = _ref.read(navigationProvider).stack;
    return stack.last;
  }
  
  @override
  Widget build(BuildContext context) {
    final stack = _ref.watch(navigationProvider).stack;
    
    return Navigator(
      key: navigatorKey,
      pages: stack.map((route) => _buildPage(route)).toList(),
      onPopPage: (route, result) {
        if (!route.didPop(result)) return false;
        _ref.read(navigationProvider.notifier).pop();
        return true;
      },
    );
  }
  
  @override
  Future<void> setNewRoutePath(AppRoute configuration) async {
    // 深度链接处理
    _ref.read(navigationProvider.notifier).push(configuration);
  }
}

// 使用
class MyApp extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return MaterialApp.router(
      routerDelegate: RiverpodRouterDelegate(ref),
      routeInformationParser: AppRouteInformationParser(),
    );
  }
}

// 任意位置导航
void onProductTap(WidgetRef ref, String productId) {
  ref.read(navigationProvider.notifier).push(AppRoute.detail(productId));
}
```

---

## 4. 路由守卫与权限控制

```dart
class AuthRouterDelegate extends RouterDelegate<AppRoute>
    with ChangeNotifier, PopNavigatorRouterDelegateMixin<AppRoute> {
  
  AuthRouterDelegate(this._ref) {
    _ref.listen(authProvider, (_, __) => notifyListeners());
  }
  
  final Ref _ref;
  
  @override
  Widget build(BuildContext context) {
    final authState = _ref.watch(authProvider);
    final navState = _ref.watch(navigationProvider);
    
    // 根据认证状态过滤页面
    final pages = navState.stack.map((route) {
      if (_requiresAuth(route) && !authState.isAuthenticated) {
        return _buildPage(const AppRoute.login());
      }
      return _buildPage(route);
    }).toList();
    
    return Navigator(
      key: navigatorKey,
      pages: pages,
      onPopPage: (route, result) {
        if (!route.didPop(result)) return false;
        _ref.read(navigationProvider.notifier).pop();
        return true;
      },
    );
  }
  
  bool _requiresAuth(AppRoute route) {
    return switch (route.path) {
      '/profile' || '/orders' || '/checkout' => true,
      _ => false,
    };
  }
  
  // 登录后重定向
  void _redirectAfterLogin() {
    final intendedRoute = _ref.read(intendedRouteProvider);
    if (intendedRoute != null) {
      _ref.read(navigationProvider.notifier).replace(intendedRoute);
    }
  }
}
```

---

## 5. 深度链接处理

```dart
// 处理外部传入的链接（推送、扫码、分享）
class DeepLinkHandler {
  final Ref _ref;
  
  DeepLinkHandler(this._ref);
  
  void handle(Uri uri) {
    final route = _parseUri(uri);
    
    switch (uri.pathSegments.first) {
      case 'product':
        _ref.read(navigationProvider.notifier).push(
          AppRoute.detail(uri.queryParameters['id']!),
        );
      case 'profile':
        if (!_ref.read(authProvider).isAuthenticated) {
          // 保存目标路由，登录后跳转
          _ref.read(intendedRouteProvider.notifier).state = 
            AppRoute.profile();
          _ref.read(navigationProvider.notifier).push(const AppRoute.login());
        } else {
          _ref.read(navigationProvider.notifier).push(const AppRoute.profile());
        }
    }
  }
  
  AppRoute _parseUri(Uri uri) {
    // app://product?id=123 → /detail?id=123
    return switch (uri.pathSegments.first) {
      'product' => AppRoute.detail(uri.queryParameters['id'] ?? ''),
      'profile' => const AppRoute.profile(),
      _ => const AppRoute.home(),
    };
  }
}

// AndroidManifest.xml / Info.plist 配置 URL Scheme
// 应用启动时处理启动链接
void main() {
  final container = ProviderContainer();
  
  // 获取启动时的深度链接
  final initialUri = await getInitialUri();
  if (initialUri != null) {
    container.read(deepLinkHandlerProvider).handle(initialUri);
  }
  
  // 监听后续链接
  uriLinkStream.listen((uri) {
    container.read(deepLinkHandlerProvider).handle(uri);
  });
}
```

---

## 6. Web 支持优化

```dart
class WebRouterDelegate extends RouterDelegate<AppRoute>
    with ChangeNotifier, PopNavigatorRouterDelegateMixin<AppRoute> {
  
  @override
  Future<void> setNewRoutePath(AppRoute configuration) async {
    // 浏览器前进/后退触发
    // 支持浏览器历史记录同步
    if (configuration.path == '/404') {
      _pages.add(_buildPage(const NotFoundPage()));
    } else {
      _updateStack(configuration);
    }
    notifyListeners();
  }
  
  @override
  Future<bool> popRoute() {
    // 拦截返回按钮
    if (_pages.length > 1) {
      _pages.removeLast();
      notifyListeners();
      return Future.value(true);
    }
    return Future.value(false); // 退出应用
  }
}
```

---

## 7. 实践总结

| 场景 | 推荐方案 |
|------|----------|
| 简单应用 | `go_router`（封装好的 Navigator 2.0） |
| 复杂权限控制 | 自定义 RouterDelegate + Riverpod |
| Web 应用 | 必须 Navigator 2.0，支持浏览器历史 |
| 深度链接 | RouteInformationParser + DeepLinkHandler |

**关键原则**：
1. 路由是状态的函数，所有导航操作都是状态变更
2. Page 的 `key` 决定 Element 复用，必须唯一且稳定
3. 深层导航通过 `List<Page>` 表达，而非嵌套 push
