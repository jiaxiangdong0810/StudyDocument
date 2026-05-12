# 网络层设计与 Dio 实践

Flutter 应用的网络层就像一座城市的供水系统：用户（UI）只关心打开水龙头有没有水，但背后需要水库（服务器）、净水厂（数据转换）、输水管道（HTTP 连接）和应急备用方案（缓存/重试）协同工作。Dio 是目前最成熟的"输水管道"，但会接管道不等于能设计出不会爆管、易于检修的供水系统。

---

## 1. 网络层架构设计原则

### 分层职责：快递分拣中心模型

想象一下你在网上买东西：
- **UI Layer（你）**：只关心"货到了没"，不关心快递怎么运
- **Repository Layer（区域仓库）**：决定从本地仓库发货还是从厂家调货，处理退换货逻辑
- **Data Source Layer（物流公司）**：只负责"把包裹从 A 运到 B"，不管里面是什么
- **Network Layer（高速公路系统）**：处理收费站（认证）、修路绕行（重试）、交通事故（错误处理）

```
┌─────────────────────────────────────────────────────────────┐
│                      UI Layer                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │    Widget    │  │   Bloc/      │  │   Provider   │      │
│  │              │  │   Riverpod   │  │              │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
├─────────────────────────────────────────────────────────────┤
│                   Repository Layer                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  UserRepository  │  OrderRepository  │  ...         │   │
│  │  - 业务逻辑聚合    │  - 数据转换        │              │   │
│  │  - 缓存策略        │  - 错误映射        │              │   │
│  └─────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│                    Data Source Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  ApiService  │  │  LocalCache  │  │   Socket     │      │
│  │  (Dio封装)    │  │  (Hive/SP)   │  │  (WebSocket) │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
├─────────────────────────────────────────────────────────────┤
│                    Network Layer (Dio)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Interceptor │  │  Transformer │  │   Adapter    │      │
│  │  (拦截器链)   │  │  (数据转换)   │  │  (适配器)    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

**为什么这样分层**：
- **UI Layer** 只关心状态和展示，不直接依赖 Dio。如果某天换掉 Dio，UI 代码一行不改。
- **Repository** 封装业务逻辑，决定数据从网络还是缓存获取。它是"仓库管理员"。
- **Data Source** 只负责原始数据获取，无业务逻辑。它是"物流公司"。
- **Network Layer** 处理通用横切关注点（日志、认证、重试）。它是"高速公路系统"。

### 本文档代码分层速查

后文的每个代码块都会落在下面这张表里的某一层，方便你对号入座：

| 章节 | 所属层级 | 项目目录示例 |
|------|---------|------------|
| 第3~4节（Dio 配置、拦截器） | **Network Layer** | `lib/core/network/` |
| 第5节（AppException） | **跨层契约** | `lib/core/exceptions/`（被所有层引用） |
| 第5节（ErrorInterceptor） | **Network Layer** | `lib/core/network/` |
| 第6节（ApiService） | **Data Source Layer** | `lib/data/datasource/` |
| 第6节（ImageRepository 并发限流） | **Data Source Layer** | `lib/data/repository/` 或 `lib/data/datasource/` |
| 第7节（OrderRepository） | **Repository Layer** | `lib/domain/repository/` |
| 第9节（UI 错误处理） | **UI Layer** | `lib/presentation/pages/` |

---

## 2. 为什么选 Dio？——第三方库选型评估

Dart 生态有两个主流 HTTP 方案：官方 `http` 包和社区 `dio` 包。

| 维度 | Dio | `http` 包 |
|------|-----|-----------|
| **维护频率** | 社区驱动，更新活跃（GitHub 16k+ stars），但曾因作者精力问题短暂停滞 | Google 官方维护，稳定但迭代慢 |
| **功能丰富度** | 内置拦截器、请求取消、文件上传/下载、FormData、BaseOptions | 极简 API，需自行封装所有高级功能 |
| **平台兼容性** | 支持 iOS/Android/Web/Windows/macOS/Linux，但 Web 端部分功能受限 | 全平台支持，无功能差异 |
| **替代成本** | 中等——拦截器、请求取消等逻辑需重写 | 低——但意味着你要从零造轮子 |

**选型结论**：
- 如果你的项目只需要简单 GET/POST，用 `http` 更轻量。
- 但生产级应用几乎必然需要拦截器（认证、日志）、错误重试、文件上传、请求取消——这些 Dio 都内置了。重复造轮子的成本远高于引入 Dio。
- **风险对冲**：Repository 层面向接口编程，Data Source 层封装 Dio。未来如果 Dio 停止维护，只需替换 `ApiService` 内部实现，上层无感知。

---

## 3. Dio 核心配置（Network Layer）

### 基础配置

```dart
import 'package:dio/dio.dart';

class DioClient {
  late final Dio _dio;

  DioClient() {
    _dio = Dio(BaseOptions(
      baseUrl: 'https://api.example.com',
      connectTimeout: const Duration(seconds: 10),  // TCP 握手超时：太短在弱网易失败
      receiveTimeout: const Duration(seconds: 15),  // 数据接收超时：大文件下载需要更长
      sendTimeout: const Duration(seconds: 10),     // 数据发送超时：上传大文件需单独设置
      contentType: Headers.jsonContentType,         // 默认 content-type，减少手动设置
      responseType: ResponseType.json,              // 统一按 JSON 解析，避免每层都转
    ));

    _setupInterceptors();
  }

  void _setupInterceptors() {
    _dio.interceptors.addAll([
      // 顺序很关键：请求日志 -> 认证 -> 重试 -> 错误处理 -> 响应日志
      LoggerInterceptor(),
      AuthInterceptor(tokenRepo: TokenRepository()),
      RetryInterceptor(dio: _dio),
      ErrorInterceptor(),
    ]);
  }

  Dio get dio => _dio;
}
```

### 关键配置解析

| 配置项 | 推荐值 | 原因 |
|--------|--------|------|
| `connectTimeout` | 10s | TCP 连接建立超时。5G 环境下 3s 够用，但电梯、地下室等弱网场景需要更宽容 |
| `receiveTimeout` | 15s | 数据接收超时。下载 10MB 的 PDF 报表时，10s 可能不够 |
| `sendTimeout` | 10s | 数据发送超时。上传头像时够用，但上传视频需单独调大 |
| `persistentConnection` | true | HTTP/1.1 Keep-Alive，复用 TCP 连接，减少反复握手的开销 |

### 底层连接池配置：不是 Dio 没有，而是藏得深

Dio 本身不写 Socket，它底层用的是 Dart 的 `HttpClient`。Dart 的 `HttpClient` 和 OkHttp 一样有连接池，只是 Dio 默认没暴露出来。

```dart
import 'dart:io';
import 'package:dio/io.dart';

dio.httpClientAdapter = IOHttpClientAdapter(
  createHttpClient: () {
    final client = HttpClient();
    // 同一域名最多同时保持几个 TCP 连接
    client.maxConnectionsPerHost = 6;
    return client;
  },
);
```

**但这里有个关键认知陷阱**：`maxConnectionsPerHost = 6` 控制的是**TCP 连接数**，不是**同时发起的 HTTP 请求数**。

- 如果服务端支持 **HTTP/2**：一个 TCP 连接上可以并行跑几十个请求（多路复用），这时候 `maxConnectionsPerHost` 限制的是连接数，请求本身几乎不受限。
- 如果是 **HTTP/1.1**：一个 TCP 连接同一时间只能处理一个请求（管道化除外），第 7 个请求必须等前 6 个的连接释放或新建连接。

所以：
- **控制 TCP 连接复用** → 配 `maxConnectionsPerHost`（像 OkHttp 那样）。
- **控制应用层同时发多少个请求**（如图片瀑布流只并发 3 个）→ 必须自己写队列（如第 8 节的 `ConcurrentQueue`）。

Dart `HttpClient` 的 `maxConnectionsPerHost` 默认值没有官方文档明确说明，实测在不同平台表现不一。显式设置是生产环境的最佳实践。

---

## 4. 拦截器设计（Network Layer）

拦截器就像快递分拣中心的流水线工人，每个工人只做一件事，按顺序传递包裹。

### 为什么拦截器链必须按这个顺序？

1. **Logger 在最前**：记录原始请求，方便调试时看到"发出去的是什么"
2. **Auth 次之**：给请求贴上"身份证"（Token），后面的工人都能看到已认证的请求
3. **Retry 中间**：运输途中出车祸（网络错误）时，自动重新发货
4. **Error 最后**：所有运输问题到这里统一归类，翻译成用户听得懂的话

### 日志拦截器

```dart
import 'dart:developer';
import 'package:dio/dio.dart';

class LoggerInterceptor extends Interceptor {
  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    final buffer = StringBuffer()
      ..write('→ REQUEST ${options.method} ${options.uri}\n')
      ..write('  Headers: ${options.headers}\n')
      ..write('  Body: ${options.data}');
    log(buffer.toString());
    handler.next(options);
  }

  @override
  void onResponse(Response response, ResponseInterceptorHandler handler) {
    log('← RESPONSE [${response.statusCode}] ${response.requestOptions.uri}');
    handler.next(response);
  }

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) {
    log('✗ ERROR [${err.response?.statusCode}] ${err.requestOptions.uri}: ${err.message}');
    handler.next(err);
  }
}
```

### 认证拦截器：自动续期的门禁系统

```dart
import 'package:dio/dio.dart';

class AuthInterceptor extends Interceptor {
  final TokenRepository _tokenRepo;
  // 独立的 Dio 实例用于刷新 Token，避免触发当前拦截器链导致死循环
  late final Dio _refreshDio;

  AuthInterceptor({required TokenRepository tokenRepo})
      : _tokenRepo = tokenRepo {
    _refreshDio = Dio(BaseOptions(baseUrl: 'https://api.example.com'));
  }

  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) async {
    // 跳过不需要认证的接口（如登录、注册），用 extra 标记比单独维护 URL 列表更灵活
    if (options.extra['skipAuth'] == true) {
      handler.next(options);
      return;
    }

    final token = await _tokenRepo.getAccessToken();
    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
    }
    handler.next(options);
  }

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) async {
    // 401 = 令牌过期，尝试静默刷新，对业务层完全透明
    if (err.response?.statusCode == 401) {
      final refreshed = await _tryRefreshToken();
      if (refreshed) {
        // 刷新成功，用新 Token 重试原请求，业务层无感知
        final response = await _retryRequest(err.requestOptions);
        handler.resolve(response);
        return;
      }
      // 刷新失败（如 refreshToken 也过期），触发登出
      _onAuthFailed();
    }
    handler.next(err);
  }

  Future<bool> _tryRefreshToken() async {
    try {
      final refreshToken = await _tokenRepo.getRefreshToken();
      final response = await _refreshDio.post('/auth/refresh', data: {
        'refreshToken': refreshToken,
      });
      await _tokenRepo.saveTokens(response.data);
      return true;
    } catch (_) {
      return false;
    }
  }

  Future<Response> _retryRequest(RequestOptions options) async {
    final token = await _tokenRepo.getAccessToken();
    options.headers['Authorization'] = 'Bearer $token';
    return _refreshDio.fetch(options);
  }

  void _onAuthFailed() {
    // 通过事件总线或全局状态管理通知 UI 跳转登录页
    // 例如：eventBus.fire(AuthExpiredEvent());
  }
}
```

**关键设计**：
- `extra['skipAuth']` 标记免认证接口。为什么用 `extra` 而不是单独的方法？因为 Dio 的请求配置里 `extra` 就是设计来传递"元信息"的，拦截器可以读取，且不会发送到服务端。
- 401 时自动刷新 Token 并重试，对业务层透明——用户正在刷列表，Token 过期了，列表自动刷新成功，用户完全无感知。
- **独立 Dio 实例刷新 Token**：这是生产环境最重要的防坑点。如果用同一个 Dio 实例，刷新请求也会经过 AuthInterceptor，如果逻辑写错就会无限循环。

### Token 刷新状态流转图

```mermaid
graph TD
    A[发起业务请求] --> B{Token 有效?}
    B -->|是| C[附加 Authorization]
    B -->|否 / 未携带| D[服务端返回 401]
    D --> E[AuthInterceptor 捕获 401]
    E --> F[调用 /auth/refresh]
    F --> G{刷新成功?}
    G -->|是| H[保存新 Token]
    H --> I[重试原请求]
    I --> J[业务层拿到正常响应]
    G -->|否| K[触发 AuthExpiredEvent]
    K --> L[UI 跳转登录页]
```

### 重试拦截器：智能补发系统

```dart
import 'package:dio/dio.dart';

class RetryInterceptor extends Interceptor {
  final Dio dio;
  final int maxRetries;
  final Set<DioExceptionType> retryableErrors;

  RetryInterceptor({
    required this.dio,
    this.maxRetries = 3,
    this.retryableErrors = const {
      DioExceptionType.connectionTimeout,
      DioExceptionType.sendTimeout,
      DioExceptionType.receiveTimeout,
      DioExceptionType.connectionError,
    },
  });

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) async {
    final attempts = err.requestOptions.extra['retryCount'] as int? ?? 0;

    if (attempts < maxRetries && retryableErrors.contains(err.type)) {
      // 指数退避：1s, 2s, 4s。为什么不用固定间隔？
      // 因为网络抖动通常是暂时的，瞬间重试容易撞墙。指数退避给服务端恢复时间，也避免惊群效应。
      final delay = Duration(seconds: 1 << attempts);
      await Future.delayed(delay);

      err.requestOptions.extra['retryCount'] = attempts + 1;

      try {
        final response = await dio.fetch(err.requestOptions);
        handler.resolve(response);
        return;
      } catch (e) {
        // 重试仍失败，继续传递给下一个拦截器（ErrorInterceptor）做最终处理
      }
    }
    handler.next(err);
  }
}
```

---

## 5. 错误处理体系（跨层契约 + Network Layer）

### 错误类型定义：为什么用 Sealed Class？

在 Dart 3 之前，我们只能用普通 class + `if/else` 判断错误类型。现在用 `sealed class`，配合 `switch` 表达式，编译器会强制你处理所有分支，漏掉一种错误类型就编译不过。

```dart
sealed class AppException implements Exception {
  final String message;
  final int? code;

  const AppException(this.message, {this.code});
}

class NetworkException extends AppException {
  const NetworkException(String message) : super(message);
}

class ServerException extends AppException {
  const ServerException(String message, {int? code}) : super(message, code: code);
}

class AuthException extends AppException {
  const AuthException(String message) : super(message, code: 401);
}

class ValidationException extends AppException {
  final Map<String, List<String>>? fieldErrors;
  const ValidationException(String message, {this.fieldErrors}) : super(message, code: 422);
}
```

### 错误拦截器：翻译官

```dart
import 'package:dio/dio.dart';

class ErrorInterceptor extends Interceptor {
  @override
  void onError(DioException err, ErrorInterceptorHandler handler) {
    final exception = _mapDioError(err);
    // 把 Dio 的技术错误翻译成业务错误，上层只认识 AppException
    handler.next(DioException(
      requestOptions: err.requestOptions,
      type: err.type, // 必须保留原始类型，否则 Dio 内部状态机可能异常
      error: exception,
      message: exception.message,
    ));
  }

  AppException _mapDioError(DioException err) {
    switch (err.type) {
      case DioExceptionType.connectionTimeout:
      case DioExceptionType.sendTimeout:
      case DioExceptionType.receiveTimeout:
        return const NetworkException('连接超时，请检查网络');
      case DioExceptionType.connectionError:
        return const NetworkException('网络连接失败，请确认网络设置');
      case DioExceptionType.badResponse:
        return _mapHttpError(err.response!);
      default:
        return const NetworkException('网络异常，请稍后重试');
    }
  }

  AppException _mapHttpError(Response response) {
    final data = response.data;
    final message = data?['message'] ?? '服务器繁忙，请稍后重试';

    return switch (response.statusCode) {
      401 => AuthException(message),
      403 => ServerException('权限不足', code: 403),
      422 => ValidationException(
          message,
          fieldErrors: data?['errors']?.cast<String, List<String>>(),
        ),
      >= 500 => ServerException(message, code: response.statusCode),
      _ => ServerException(message, code: response.statusCode),
    };
  }
}
```

---

## 6. API 服务封装（Data Source Layer）

你可能会问：为什么不直接把 `T.fromJson` 写死到 `ApiService` 里？因为 `ApiService` 是通用基础设施，它不应该知道业务层的 `User`、`Order` 长什么样。用 `parser` 回调把"怎么解析"的决定权交给调用方，这就是**依赖反转**。

```dart
import 'package:dio/dio.dart';

class ApiService {
  final Dio _dio;

  ApiService(this._dio);

  Future<T> get<T>(
    String path, {
    Map<String, dynamic>? queryParameters,
    required T Function(dynamic json) parser,
  }) async {
    final response = await _dio.get(path, queryParameters: queryParameters);
    return parser(response.data);
  }

  Future<T> post<T>(
    String path, {
    Object? body, // 用 body 代替 data，避免参数名和 Dio 的 data 冲突
    required T Function(dynamic json) parser,
  }) async {
    final response = await _dio.post(path, data: body);
    return parser(response.data);
  }
}

// Repository 层使用：ApiService 不需要知道 User 是什么
class UserRepository {
  final ApiService _api;

  UserRepository(this._api);

  Future<User> getUser(String id) async {
    return _api.get(
      '/users/$id',
      parser: (json) => User.fromJson(json),
    );
  }

  Future<List<Order>> getUserOrders(String userId) async {
    return _api.get(
      '/users/$userId/orders',
      parser: (json) => (json as List).map((e) => Order.fromJson(e)).toList(),
    );
  }
}
```

### 请求取消机制：防止幽灵回调

想象用户快速切换了三个页面，每个页面都发起请求。如果前两个请求在页面销毁后才返回，而你的回调里调用了 `setState`，就会抛出 `setState() called after dispose()` 异常。即便不调用 `setState`，无意义的请求也在浪费用户流量和电量。

```dart
import 'package:dio/dio.dart';

class CancellableApiService {
  final Dio _dio;
  final _cancelTokens = <String, CancelToken>{};

  CancellableApiService(this._dio);

  Future<T> get<T>(
    String path, {
    String? tag, // 用 tag 标识请求，如 'user_profile'
    required T Function(dynamic json) parser,
  }) async {
    // 同一标签的新请求自动取消上一个，避免竞态条件
    if (tag != null) {
      _cancelTokens[tag]?.cancel('Request superseded by new one');
      _cancelTokens[tag] = CancelToken();
    }

    try {
      final response = await _dio.get(
        path,
        cancelToken: tag != null ? _cancelTokens[tag] : null,
      );
      return parser(response.data);
    } finally {
      // 无论成功失败，请求结束后清理 Token，避免内存泄漏
      if (tag != null) _cancelTokens.remove(tag);
    }
  }

  // 页面 dispose 时调用，优雅取消
  void cancel(String tag) {
    _cancelTokens[tag]?.cancel('Cancelled by user navigation');
    _cancelTokens.remove(tag);
  }
}
```

### 请求取消状态流转图

```mermaid
graph TD
    A[用户进入页面A] --> B[发起请求 'profile']
    B --> C[存储 CancelToken]
    C --> D[用户快速切换到页面B]
    D --> E[发起新请求 'profile']
    E --> F[取消旧请求 'profile']
    F --> G[旧请求回调被拦截]
    G --> H[旧 Widget 已 dispose，不会崩溃]
    E --> I[页面B拿到最新数据]
    I --> J[用户退出页面B]
    J --> K[调用 cancel]
    K --> L[清理 CancelToken，无内存泄漏]
```

---

## 7. Repository 模式实战（Repository Layer）

为什么要给 Repository 定义接口？就像你买电脑时关注"能不能玩游戏"，而不关注"显卡是哪个厂家"。接口定义了能力契约，具体实现可以替换——这在写单元测试时尤其重要，你可以 mock 一个 `FakeOrderRepository`，无需发起真实网络请求。

```dart
// 定义接口：能力契约
abstract class IOrderRepository {
  Future<List<Order>> getOrders();
  Future<Order> createOrder(CreateOrderRequest request);
}

class OrderRepository implements IOrderRepository {
  final ApiService _api;
  final CacheManager _cache;

  OrderRepository(this._api, this._cache);

  @override
  Future<List<Order>> getOrders() async {
    // 先读缓存，让用户瞬间看到内容（骨架屏都不用）
    final cached = await _cache.getOrders();

    // 同时发起网络请求刷新数据
    _api.get('/orders', parser: (json) {
      final orders = (json as List).map((e) => Order.fromJson(e)).toList();
      _cache.setOrders(orders); // 异步更新缓存，不阻塞 UI
      return orders;
    }).then((freshOrders) {
      // 通知 UI 层更新（通过 Riverpod/Bloc 的状态通知机制）
    }).catchError((e) {
      // 网络错误时静默处理，用户仍能看到缓存数据，体验不中断
      log('Background refresh failed: $e');
    });

    return cached ?? [];
  }

  @override
  Future<Order> createOrder(CreateOrderRequest request) async {
    // 写操作不走缓存，直接网络，确保数据一致性
    return _api.post(
      '/orders',
      body: request.toJson(),
      parser: Order.fromJson,
    );
  }
}
```

---

## 8. 性能优化实战（Data Source Layer）

### 场景：图片列表并发限流

你有一个 100 张图片的瀑布流列表，如果同时发起 100 个请求，会导致：
1. 浏览器/客户端并发连接数受限（通常 6-8 个），后面的请求排队
2. 服务端被瞬间洪峰冲垮
3. 大量请求超时，用户体验极差

**解决方案**：用队列控制并发数，就像银行办理业务，只有 3 个窗口开放，其他人排队。

```dart
import 'dart:async';
import 'dart:collection';
import 'package:dio/dio.dart';

/// 并发队列：控制同时进行的请求数量
class ConcurrentQueue {
  final int maxConcurrent; // 同时最多跑几个，如 3
  final _queue = Queue<_QueuedTask>();
  int _running = 0;

  ConcurrentQueue({this.maxConcurrent = 3});

  Future<T> add<T>(Future<T> Function() task) {
    final completer = Completer<T>();
    _queue.add(_QueuedTask(task, completer));
    _processQueue();
    return completer.future;
  }

  void _processQueue() {
    while (_running < maxConcurrent && _queue.isNotEmpty) {
      _running++;
      final item = _queue.removeFirst();
      item.task().then((value) {
        item.completer.complete(value);
      }).catchError((error) {
        item.completer.completeError(error);
      }).whenComplete(() {
        _running--;
        _processQueue(); // 一个任务完成，唤醒下一个
      });
    }
  }
}

class _QueuedTask {
  final Future Function() task;
  final Completer completer;
  _QueuedTask(this.task, this.completer);
}

// 在图片加载中使用
class ImageRepository {
  final Dio _dio;
  final _queue = ConcurrentQueue(maxConcurrent: 3);

  ImageRepository(this._dio);

  Future<List<int>> downloadImage(String url) async {
    // 加入队列，超过 3 个会自动排队
    return _queue.add(() async {
      final response = await _dio.get<List<int>>(
        url,
        options: Options(responseType: ResponseType.bytes),
      );
      return response.data!;
    });
  }
}
```

### 其他优化要点速查

| 优化点 | 做法 | 原因 |
|--------|------|------|
| 连接池 | `HttpClient` 配置 `maxConnectionsPerHost` | 复用 TCP 连接，减少握手开销 |
| 压缩 | 服务端开启 Gzip，Dio 自动处理 | 减少传输数据量，节省流量和时间 |
| 缓存策略 | HTTP 缓存头 + 本地持久化 | 减少重复请求，提升响应速度 |
| 请求合并 | 防抖/节流搜索请求 | 避免输入过程中频繁发起请求 |

---

## 9. 错误处理速查（UI Layer）

```dart
// UI 层统一处理：就像医院分诊台，根据病情（错误类型）送不同科室
Future<void> loadOrders(WidgetRef ref, BuildContext context) async {
  try {
    final orders = await ref.read(orderRepositoryProvider).getOrders();
    // 正常展示
  } on NetworkException catch (e) {
    // 网络问题 → 显示重试按钮 + 提示
    showRetryDialog(context, message: e.message);
  } on AuthException catch (e) {
    // 身份问题 → 跳转登录页
    context.go('/login');
  } on ValidationException catch (e) {
    // 表单问题 → 字段级错误展示
    formKey.currentState?.invalidateField(e.fieldErrors);
  } on ServerException catch (e) {
    // 服务端问题 → 通用错误提示
    showToast(context, e.message);
  }
}
```

**核心原则**：
- 网络层只抛出 `AppException`，业务层不感知 Dio。如果将来换掉 Dio，UI 代码一行不改。
- 错误信息用户可读，不暴露"SocketException""StatusCode 500"等技术细节。
- 可恢复错误（网络超时）提供重试机制，不可恢复错误（认证失败）引导用户操作。

---

## 10. 面试通关

1. **为什么 Dio 的拦截器顺序很重要？如果 Logger 放在 Error 后面会怎样？**
   - Logger 放在 Error 后面会记录到已被 ErrorInterceptor 包装后的错误，丢失原始 DioException 信息，不利于排查根因。

2. **Token 刷新时为什么要用独立的 Dio 实例？**
   - 避免拦截器循环：如果复用同一个 Dio 实例，刷新请求又会经过 AuthInterceptor，若逻辑有误会无限触发 401 -> 刷新 -> 401。

3. **Repository 模式相比直接调用 Dio 的好处是什么？**
   - 解耦：UI 不依赖网络库；可测试：可以 mock Repository；缓存策略：统一控制数据从哪来；错误映射：统一翻译为业务错误。

4. **指数退避重试的数学原理是什么？为什么不用固定间隔？**
   - 指数退避（1s, 2s, 4s, 8s）给服务端恢复时间，避免所有客户端在同一时刻重试造成"惊群效应"。固定间隔在分布式系统中容易引发重试风暴。

5. **为什么 `ApiService` 用 `parser` 回调而不是泛型 `T.fromJson`？**
   - Dart 泛型在运行时会被擦除，`T.fromJson` 无法在运行时调用。parser 回调将序列化逻辑推迟到调用方，既保持了类型安全，又实现了通用封装。
