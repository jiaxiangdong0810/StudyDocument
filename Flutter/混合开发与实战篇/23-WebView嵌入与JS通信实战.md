# WebView 嵌入与 JS 通信实战

> 前置阅读：[22-FlutterBoost 混合路由实战](22-FlutterBoost混合路由实战.md)
>
> 本文假设你的项目已经具备混合路由能力，现在需要解决「Flutter 页面里如何稳定地内嵌 H5，并且让两者互相通信」的问题。

---

## 1. 场景与问题

你的电商 App 支付环节用的是一套成熟的 H5 支付页（因为支付渠道多、风控逻辑复杂，短期内不会重写为 Flutter）。用户在 Flutter 订单确认页点击「去支付」，需要内嵌打开这个 H5 支付页。

如果只是看 `webview_flutter` 的官方示例，你可能会写出这样的代码：

```dart
// ❌ 这样写的问题：一个裸 WebView，没有任何工程化考虑
WebViewController controller = WebViewController()
  ..loadRequest(Uri.parse('https://pay.example.com/order?id=123'));

return WebViewWidget(controller: controller);
```

**在真实项目中，这么写会遇到四个坑**：

1. **登录态断裂**：H5 支付页需要读取用户的登录 Cookie，但 WebView 默认是空的，打开后跳转到了登录页，用户体验极差。
2. **JS 通信裸奔**：Flutter 需要告诉 H5「用户选择了微信支付」，H5 支付完成后需要告诉 Flutter「支付成功，订单号是 456」。如果没有统一的通信协议，两端会各自用 `window.postMessage` 和 `runJavaScript` 乱发消息。
3. **返回键地狱**：用户在 H5 支付页里点了几个步骤（选银行 → 输密码 → 确认支付），按手机返回键时，应该先在 H5 历史记录里回退，而不是直接把整个 Flutter 页面关掉。
4. **白屏焦虑**：H5 加载慢的时候，页面上什么都不显示，用户以为卡死了。

本文的目标就是解决这四个问题，给出一套可直接落地的 WebView 工程化封装。

---

## 2. 能干啥

封装完成后，你的 WebView 组件会具备这些能力：

| 能力 | 说明 |
|------|------|
| 登录态同步 | 打开 H5 前自动注入 App 的登录 Cookie，H5 无需再次登录 |
| 双向类型安全通信 | Flutter ↔ H5 传参使用 JSON 协议，带方法名和回调 ID，告别裸字符串 |
| 返回键智能处理 | H5 有历史记录时先退 H5，无历史记录时再退 Flutter 页面 |
| 加载感知 | 提供加载中、加载失败、加载完成三种状态，UI 层可响应式更新 |
| 生命周期安全 | WebView 在页面销毁时正确释放资源，防止内存泄漏 |

### 选型评估

| 库 | 维护频率 | 平台兼容性 | 替代成本 | 结论 |
|----|---------|-----------|---------|------|
| webview_flutter (官方) | 高（Google 维护） | Android WebView / iOS WKWebView | 低 | ✅ 首选 |
| flutter_inappwebview | 高 | 额外支持 WebRTC、文件选择等高级功能 | 中 | 需要高级功能时选用 |
| flutter_webview_plugin | 低（已停止维护） | - | - | ❌ 不推荐 |

**结论**：常规 H5 嵌入场景用官方 `webview_flutter` 足够。如果 H5 里需要调用相机、上传文件、播放 WebRTC 视频，再考虑 `flutter_inappwebview`。

---

## 3. 如何干：完整实现

### 3.1 目录结构

```
lib/
├── feature/
│   └── payment/
│       ├── payment_page.dart           # 支付页（Flutter）
│       └── widgets/
│           └── payment_webview.dart    # 封装后的 WebView 组件
├── platform/
│   └── webview/
│       ├── app_webview.dart            # WebView 封装层
│       ├── js_bridge.dart              # JS 通信协议
│       └── cookie_manager.dart         # Cookie 同步工具
└── main.dart
```

### 3.2 JS 通信协议设计

在乱发字符串之前，先约定一个最小可用的通信协议。这个协议类似于一个简化版的 JSON-RPC：

```dart
// platform/webview/js_bridge.dart

/// JS 通信的消息格式
sealed class JsMessage {
  final String method;
  final Map<String, dynamic>? params;
  final String? callbackId;

  const JsMessage({required this.method, this.params, this.callbackId});
}

/// H5 调用 Flutter 的消息
final class JsMessageFromWeb extends JsMessage {
  const JsMessageFromWeb({
    required super.method,
    super.params,
    super.callbackId,
  });
}

/// Flutter 调用 H5 的消息
final class JsMessageToWeb extends JsMessage {
  const JsMessageToWeb({
    required super.method,
    super.params,
    super.callbackId,
  });
}

/// JS Bridge 控制器
class JsBridge {
  final _callbacks = <String, Completer<dynamic>>{};
  final _handlers = <String, Future<dynamic> Function(Map<String, dynamic>?)>{};
  int _callbackIdCounter = 0;

  /// 注册一个方法处理器：当 H5 调用这个方法时，执行对应的逻辑
  void registerHandler(
    String method,
    Future<dynamic> Function(Map<String, dynamic>? params) handler,
  ) {
    _handlers[method] = handler;
  }

  /// 调用 H5 的方法，返回一个 Future 等待 H5 的回调
  Future<dynamic> callHandler(
    WebViewController controller,
    String method, {
    Map<String, dynamic>? params,
  }) {
    final callbackId = 'flutter_${_callbackIdCounter++}';
    final completer = Completer<dynamic>();
    _callbacks[callbackId] = completer;

    final message = JsMessageToWeb(
      method: method,
      params: params,
      callbackId: callbackId,
    );

    _dispatchToWeb(controller, message);
    return completer.future;
  }

  /// 处理 H5 发来的消息
  Future<void> handleMessageFromWeb(String jsonString) async {
    try {
      final map = jsonDecode(jsonString) as Map<String, dynamic>;
      final method = map['method'] as String;
      final params = map['params'] as Map<String, dynamic>?;
      final callbackId = map['callbackId'] as String?;

      final handler = _handlers[method];
      if (handler == null) {
        debugPrint('JsBridge: 未注册的方法 $method');
        return;
      }

      final result = await handler(params);

      // 如果有 callbackId，说明 H5 在等回调
      if (callbackId != null) {
        // 这里需要通过 WebViewController 把结果发回 H5
        // 具体实现见下文 AppWebView
      }
    } catch (e) {
      debugPrint('JsBridge: 消息解析失败 $e');
    }
  }

  /// 处理 H5 对 Flutter 调用的回调结果
  void handleCallback(String callbackId, dynamic result) {
    final completer = _callbacks.remove(callbackId);
    if (completer != null && !completer.isCompleted) {
      completer.complete(result);
    }
  }

  void _dispatchToWeb(WebViewController controller, JsMessageToWeb message) {
    final json = jsonEncode({
      'method': message.method,
      'params': message.params,
      'callbackId': message.callbackId,
    });
    controller.runJavaScript('window.flutterBridge.onMessage($json)');
  }
}
```

### 3.3 Cookie 同步

```dart
// platform/webview/cookie_manager.dart
import 'package:webview_flutter/webview_flutter.dart';

class AppCookieManager {
  /// 在打开 H5 前注入登录态 Cookie
  static Future<void> syncAuthCookies(String domain) async {
    final cookieManager = WebViewCookieManager();

    // 从 App 的登录模块获取 Token
    final authToken = await _getAppAuthToken();

    // 注入 Cookie，H5 后续请求会自动带上
    await cookieManager.setCookie(
      WebViewCookie(
        name: 'auth_token',
        value: authToken,
        domain: domain,
        path: '/',
      ),
    );

    // 如有必要，注入其他业务 Cookie
    final userId = await _getUserId();
    await cookieManager.setCookie(
      WebViewCookie(
        name: 'user_id',
        value: userId,
        domain: domain,
        path: '/',
      ),
    );
  }

  static Future<String> _getAppAuthToken() async {
    // 从本地存储或状态管理中获取
    return 'your_auth_token_here';
  }

  static Future<String> _getUserId() async {
    return '12345';
  }
}
```

**为什么要在 Dart 层注入 Cookie，而不是让 H5 自己读本地存储？**

因为 H5 的 `localStorage` 和 App 的 `SharedPreferences`/`Keychain` 是两个独立的存储空间，互不相通。通过 `WebViewCookieManager.setCookie` 注入后，H5 发起的 HTTP 请求会自动在 Header 里带上这些 Cookie，H5 开发者完全无感知。

### 3.4 WebView 封装层

```dart
// platform/webview/app_webview.dart
import 'package:webview_flutter/webview_flutter.dart';
import 'package:webview_flutter_android/webview_flutter_android.dart';
import 'package:webview_flutter_wkwebview/webview_flutter_wkwebview.dart';

class AppWebView extends StatefulWidget {
  final String url;
  final JsBridge jsBridge;
  final VoidCallback? onPageFinished;
  final ValueChanged<WebResourceError>? onWebResourceError;

  const AppWebView({
    super.key,
    required this.url,
    required this.jsBridge,
    this.onPageFinished,
    this.onWebResourceError,
  });

  @override
  State<AppWebView> createState() => _AppWebViewState();
}

class _AppWebViewState extends State<AppWebView> {
  late final WebViewController _controller;
  var _canGoBack = false;
  var _isLoading = true;
  var _hasError = false;

  @override
  void initState() {
    super.initState();

    // 平台特定初始化
    late final PlatformWebViewControllerCreationParams params;
    if (WebViewPlatform.instance is WebKitWebViewPlatform) {
      params = WebKitWebViewControllerCreationParams(
        allowsInlineMediaPlayback: true,
        mediaTypesRequiringUserAction: const <PlaybackMediaTypes>{},
      );
    } else {
      params = const PlatformWebViewControllerCreationParams();
    }

    _controller = WebViewController.fromPlatformCreationParams(params)
      ..setJavaScriptMode(JavaScriptMode.unrestricted)
      ..setNavigationDelegate(
        NavigationDelegate(
          onPageStarted: (url) {
            setState(() {
              _isLoading = true;
              _hasError = false;
            });
          },
          onPageFinished: (url) async {
            final canGoBack = await _controller.canGoBack();
            setState(() {
              _isLoading = false;
              _canGoBack = canGoBack;
            });
            widget.onPageFinished?.call();
          },
          onWebResourceError: (error) {
            setState(() {
              _isLoading = false;
              _hasError = true;
            });
            widget.onWebResourceError?.call(error);
          },
          onNavigationRequest: (request) {
            // 拦截特定 URL 协议，比如支付宝/微信支付的跳转
            if (request.url.startsWith('alipays://') ||
                request.url.startsWith('weixin://')) {
              _launchExternalApp(request.url);
              return NavigationDecision.prevent;
            }
            return NavigationDecision.navigate;
          },
        ),
      )
      ..addJavaScriptChannel(
        'FlutterApp',
        onMessageReceived: (message) {
          // H5 通过 window.FlutterApp.postMessage() 发送消息
          widget.jsBridge.handleMessageFromWeb(message.message);
        },
      );

    // Android 特有配置
    if (_controller.platform is AndroidWebViewController) {
      AndroidWebViewController.enableDebugging(true);
      (_controller.platform as AndroidWebViewController)
          .setMediaPlaybackRequiresUserGesture(false);
    }

    _loadUrl();
  }

  Future<void> _loadUrl() async {
    final uri = Uri.parse(widget.url);
    await AppCookieManager.syncAuthCookies(uri.host);
    await _controller.loadRequest(uri);
  }

  Future<void> _launchExternalApp(String url) async {
    // 使用 url_launcher 打开外部 App
    // await launchUrl(Uri.parse(url));
  }

  /// 供外部调用：处理返回键
  Future<bool> handleBackPress() async {
    if (await _controller.canGoBack()) {
      await _controller.goBack();
      return false; // 消耗返回事件，不关闭 Flutter 页面
    }
    return true; // 允许关闭 Flutter 页面
  }

  @override
  Widget build(BuildContext context) {
    if (_hasError) {
      return const Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(Icons.error_outline, color: Colors.red, size: 48),
            SizedBox(height: 16),
            Text('页面加载失败，请检查网络后重试'),
          ],
        ),
      );
    }

    return Stack(
      children: [
        WebViewWidget(controller: _controller),
        if (_isLoading)
          const Center(child: CircularProgressIndicator()),
      ],
    );
  }
}
```

### 3.5 H5 侧的 JS Bridge 代码

Flutter 封装好了，H5 侧也需要一小段代码来对接。这段代码通常由 H5 开发同学引入，Flutter 侧在文档里告知对方即可：

```javascript
// H5 页面引入的 bridge.js
(function() {
  // H5 调用 Flutter
  window.callFlutter = function(method, params) {
    return new Promise((resolve) => {
      const callbackId = 'web_' + Date.now();
      
      // 把回调暂存起来，等 Flutter 回传结果
      window.flutterCallbacks = window.flutterCallbacks || {};
      window.flutterCallbacks[callbackId] = resolve;
      
      const message = JSON.stringify({
        method: method,
        params: params,
        callbackId: callbackId
      });
      
      // 通过 Flutter 注册的 JavaScriptChannel 发送
      if (window.FlutterApp) {
        window.FlutterApp.postMessage(message);
      }
    });
  };
  
  // Flutter 调用 H5 的入口
  window.flutterBridge = {
    onMessage: function(message) {
      // H5 根据 method 分发处理
      if (message.method === 'getPaymentResult') {
        // 假设 H5 把支付结果传给 Flutter
        const result = { status: 'success', orderId: '456' };
        
        // 如果有 callbackId，需要回调给 Flutter
        if (message.callbackId) {
          window.callFlutter('callback', {
            callbackId: message.callbackId,
            result: result
          });
        }
      }
    }
  };
})();
```

### 3.6 完整的通信时序

```mermaid
sequenceDiagram
    participant F as Flutter PaymentPage
    participant W as AppWebView
    participant H as H5 支付页

    Note over F,H: 阶段 1：打开页面 + Cookie 注入
    F->>W: 传入支付 URL
    W->>W: syncAuthCookies(domain)
    W->>H: 加载 H5 页面（带 Cookie）
    H-->>W: 页面加载完成
    W-->>F: onPageFinished

    Note over F,H: 阶段 2：H5 调用 Flutter
    H->>H: 用户点击「确认支付」
    H->>W: window.FlutterApp.postMessage({method: 'pay'})
    W->>F: jsBridge.handleMessageFromWeb()
    F->>F: 唤起原生支付 SDK
    F-->>W: 支付结果
    W->>H: runJavaScript('callback') 回传结果

    Note over F,H: 阶段 3：Flutter 调用 H5
    F->>W: jsBridge.callHandler('getPaymentResult')
    W->>H: window.flutterBridge.onMessage()
    H-->>W: 返回支付结果
    W-->>F: Completer.complete(result)
```

### 3.7 业务层如何使用

```dart
// feature/payment/payment_page.dart
class PaymentPage extends StatefulWidget {
  final String orderId;

  const PaymentPage({super.key, required this.orderId});

  @override
  State<PaymentPage> createState() => _PaymentPageState();
}

class _PaymentPageState extends State<PaymentPage> {
  final _jsBridge = JsBridge();
  final _webviewKey = GlobalKey<_AppWebViewState>();

  @override
  void initState() {
    super.initState();

    // 注册 H5 可能调用的 Flutter 方法
    _jsBridge.registerHandler('pay', (params) async {
      final amount = params?['amount'] as String?;
      
      // 唤起原生支付（如支付宝/微信 SDK）
      final result = await _invokeNativePayment(amount);
      
      // 把结果传回 H5
      return {'status': result ? 'success' : 'fail'};
    });

    _jsBridge.registerHandler('closePage', (_) async {
      if (mounted) Navigator.of(context).pop();
      return null;
    });
  }

  Future<bool> _invokeNativePayment(String? amount) async {
    // 实际项目中调用支付 SDK
    return true;
  }

  @override
  Widget build(BuildContext context) {
    return WillPopScope(
      // 关键：拦截返回键，交给 WebView 处理
      onWillPop: () async {
        final webview = _webviewKey.currentState;
        if (webview != null) {
          return await webview.handleBackPress();
        }
        return true;
      },
      child: Scaffold(
        appBar: AppBar(title: const Text('支付')),
        body: AppWebView(
          key: _webviewKey,
          url: 'https://pay.example.com/order?id=${widget.orderId}',
          jsBridge: _jsBridge,
          onWebResourceError: (error) {
            ScaffoldMessenger.of(context).showSnackBar(
              SnackBar(content: Text('加载失败: ${error.description}')),
            );
          },
        ),
      ),
    );
  }
}
```

---

## 4. 这么干的好处

### 4.1 登录态不再断裂

以前我们的 H5 页面每次打开都要重新登录，用户吐槽「你们的 App 怎么跟网页版一样难用」。接入 Cookie 注入后，H5 页面直接把 Flutter App 当成浏览器，无缝复用登录态。

### 4.2 返回行为符合直觉

之前最被吐槽的 Bug 是：用户在 H5 支付页里选好了银行，按了一下返回，整个支付页直接关闭了，选好的银行信息全丢了。现在 `handleBackPress` 会先判断 H5 能不能 `goBack`，能就先退 H5 历史记录，不能才关闭 Flutter 页面。

### 4.3 通信可追踪

使用带 `callbackId` 的 JSON 协议后，两端通信有了明确的「请求-响应」对应关系。出问题的时候看日志就能知道是哪一端没有回传回调，而不是在茫茫多的 `console.log` 里找线索。

---

## 5. 常见错误与边界认知

### ❌ 错误 1：忘记处理 `onNavigationRequest` 里的外部协议

```dart
// 错误：允许 WebView 直接跳转 alipays://
// 结果：Android 上无反应，iOS 上直接崩溃
```

**正确做法**：拦截 `alipays://`、`weixin://` 等协议，用 `url_launcher` 唤起外部 App。

### ❌ 错误 2：在 `initState` 里直接 `loadRequest` 而不注入 Cookie

```dart
// 错误：Cookie 还没注入完就加载页面
_controller.loadRequest(Uri.parse(url));
```

**正确做法**：先 `syncAuthCookies`，等 Future 完成后再 `loadRequest`。如果 Cookie 注入和页面加载并行，可能出现 Cookie 还没生效 H5 就已经发起请求的情况。

### ❌ 错误 3：WebView 没有正确释放

```dart
// 错误：StatefulWidget 销毁时不管 WebView
```

**正确做法**：在 `dispose` 里清理资源。虽然 `WebViewController` 本身没有显式的 `dispose` 方法，但如果使用了自定义的 `PlatformWebViewController`，需要确认平台实现是否有资源清理逻辑。

### ❌ 错误 4：JS 通信传了循环引用的对象

```dart
// 错误：传了一个包含循环引用的对象
_jsBridge.callHandler(controller, 'setData', params: complexObject);
```

**正确做法**：JS 通信的 `params` 必须是可 `jsonEncode` 的基础类型，传之前自己做一遍序列化检查。

### 边界认知：这个方案不适用于什么场景？

| 不适用场景 | 原因 | 替代方案 |
|-----------|------|----------|
| H5 需要调用大量原生能力（相机、蓝牙、定位） | 每加一个能力就要改一次 Bridge，成本高 | 用 flutter_inappwebview，它内置了更多原生 API 桥接 |
| H5 只是展示静态内容，没有交互 | WebView 太重，启动慢 | 用 `flutter_html` 或把内容转成 Flutter Widget |
| 需要离线包能力 | 官方 webview_flutter 不支持离线包加载 | 自研 WebView 离线包方案，或引入腾讯 X5 内核 |

---

**下一篇**：[24-状态管理工程化实战](24-状态管理工程化实战.md)
