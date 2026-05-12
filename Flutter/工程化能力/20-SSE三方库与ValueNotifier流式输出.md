# Flutter SSE 三方库 + ValueNotifier 流式输出实战

这篇文档只干一件事：**用现成的 SSE 三方库拉数据，用 ValueNotifier 拼文本并刷新到屏幕上**。不讲协议原理，只讲操作步骤。

---

## 一、先看最终效果

你点击"发送"按钮后：
1. 屏幕立刻出现 "正在输入…"
2. 文字一个字一个字往外"蹦"
3. 全部接收完毕后，"正在输入…"消失

背后只做两件事：
- **SSE 三方库**：替你管好连接、解析 `data:` 前缀、按行分割
- **ValueNotifier**：像个"传声筒"，数据来了就通知 UI 刷新

---

## 二、第一步：pubspec.yaml 加依赖

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_client_sse: ^2.0.3
```

然后终端执行：
```bash
flutter pub get
```

**为什么选 `flutter_client_sse`**：
- 它专门为 Flutter 设计，Android/iOS/Web 都能跑
- 自动处理 `data: ` 前缀解析，你不需要自己写字符串分割
- 内置断线检测，接口挂了会在 `onError` 里抛出，不会默默卡住

**如果后期这个库编译报错**：删掉它，换成 `eventsource` 包，下面的 `SSEClient.subscribeToSSE` 改成 `EventSource.connect`，其余逻辑一模一样。

---

## 三、第二步：SSE 三方库建立连接

```dart
import 'package:flutter_client_sse/flutter_client_sse.dart';

class SseRepository {
  Stream<String> chatStream(String question) {
    return SSEClient.subscribeToSSE(
      method: SSERequestType.POST,
      url: 'https://api.example.com/chat',
      header: {'Content-Type': 'application/json'},
      body: {'question': question},
    )
    .map((event) => event.data ?? '')   // 提取 data 字段
    .where((chunk) => chunk.isNotEmpty) // 过滤空包
    .handleError((e) => throw '连接失败: $e');
  }
}
```

**这段代码返回什么**：一个 `Stream<String>`，每次后端吐一个字，这个流就 emit 一个字。你不需要关心字节解码、换行符分割、`data:` 前缀去掉——三方库全帮你做了。

**如果后端接口是 GET**：把 `method: SSERequestType.POST` 改成 `GET`，`body` 删掉即可。

---

## 四、第三步：ValueNotifier 拼接文本

```dart
import 'package:flutter/foundation.dart';

class ChatController {
  // 两个喇叭：一个播文字，一个播加载状态
  final ValueNotifier<String> text = ValueNotifier('');
  final ValueNotifier<bool> loading = ValueNotifier(false);

  // 用 StringBuffer 做内部拼接，避免频繁创建 String 对象
  final StringBuffer _buffer = StringBuffer();
  StreamSubscription? _subscription;

  void send(String question) {
    _buffer.clear();
    text.value = '';          // 清空上一次的内容
    loading.value = true;     // 显示"正在输入"

    final stream = SseRepository().chatStream(question);

    _subscription = stream.listen(
      (chunk) {
        if (chunk == '[DONE]') {
          loading.value = false;
          return;
        }
        _buffer.write(chunk);              // O(1) 追加，不创建中间对象
        text.value = _buffer.toString();   // 只把最终结果抛给 ValueNotifier
      },
      onError: (e) {
        _buffer.writeln();
        _buffer.write('[错误: $e]');
        text.value = _buffer.toString();
        loading.value = false;
      },
      onDone: () => loading.value = false,
    );
  }

  void dispose() {
    _subscription?.cancel();
    text.dispose();
    loading.dispose();
  }
}
```

**关键点**：
- 为什么内部用 `StringBuffer`，外部再用 `ValueNotifier<String>`？
  - `StringBuffer` 内部是可变 buffer，追加时是均摊 O(1)，不会频繁分配内存。
  - 如果直接用 `text.value += chunk`，Dart 的 `String` 是不可变的，每次 `+=` 都会创建新 String 并把旧内容全部拷贝一遍。几百字的回复就是几百次 O(N) 拷贝，明显不划算。
  - 所以策略是：`StringBuffer` 负责高效拼接，`ValueNotifier` 负责通知 UI 刷新。

---

## 五、第四步：页面展示

```dart
import 'package:flutter/material.dart';

class ChatPage extends StatefulWidget {
  const ChatPage({super.key});

  @override
  State<ChatPage> createState() => _ChatPageState();
}

class _ChatPageState extends State<ChatPage> {
  final _controller = ChatController();

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('AI 流式聊天')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            // 文本展示区
            Expanded(
              child: Container(
                width: double.infinity,
                padding: const EdgeInsets.all(12),
                decoration: BoxDecoration(
                  color: Colors.grey[200],
                  borderRadius: BorderRadius.circular(8),
                ),
                child: ValueListenableBuilder<String>(
                  valueListenable: _controller.text,
                  builder: (_, content, __) {
                    return Text(
                      content.isEmpty ? '等待发送…' : content,
                      style: const TextStyle(fontSize: 16, height: 1.5),
                    );
                  },
                ),
              ),
            ),
            const SizedBox(height: 12),
            // 按钮区：根据 loading 状态自动变灰
            ValueListenableBuilder<bool>(
              valueListenable: _controller.loading,
              builder: (_, isLoading, __) {
                return SizedBox(
                  width: double.infinity,
                  child: ElevatedButton(
                    onPressed: isLoading
                        ? null
                        : () => _controller.send('讲个 Flutter 笑话'),
                    child: Text(isLoading ? '接收中…' : '发送'),
                  ),
                );
              },
            ),
          ],
        ),
      ),
    );
  }
}
```

**运行起来后，页面变化过程**：
1. 初始显示 "等待发送…"
2. 点击按钮 → 文字清空 → 按钮变灰显示 "接收中…"
3. 后端每吐一个字，文本区就更新一次，肉眼看到"打字机"效果
4. 收到 `[DONE]` → 按钮恢复可点击

---

## 六、数据流转图（Mermaid）

```mermaid
graph TD
    A[用户点击发送] --> B[ChatController.send]
    B --> C[text.value = '']
    B --> D[loading.value = true]
    D --> E[UI 按钮变灰]
    E --> F[SSEClient.subscribeToSSE 建立连接]
    F --> G[后端吐第一个字: '你']
    G --> H[_buffer.write('你')]
    H --> H2[text.value = _buffer.toString()]
    H2 --> I[ValueListenableBuilder 刷新]
    I --> J[屏幕显示: '你']
    J --> K[后端吐第二个字: '好']
    K --> L[_buffer.write('好')]
    L --> L2[text.value = _buffer.toString()]
    L2 --> M[屏幕显示: '你好']
    M --> N{收到 [DONE]?}
    N -->|否| K
    N -->|是| O[loading.value = false]
    O --> P[UI 按钮恢复]
```

---

## 七、后端接口要返回什么格式？

SSE 三方库只认这种格式：

```text
data: {"chunk": "你"}

data: {"chunk": "好"}

data: {"ValueListenableBuilder": "！"}

data: [DONE]
```

如果你的后端不是标准 SSE 格式（比如直接返回纯文本流），`flutter_client_sse` 可能解析失败。此时有两个选择：

**选择 A：让后端改成 SSE 格式**（推荐，标准做法）

Node.js 示例：
```javascript
res.setHeader('Content-Type', 'text/event-stream');
res.setHeader('Cache-Control', 'no-cache');
res.write('data: {"chunk": "你"}\n\n');
res.write('data: {"chunk": "好"}\n\n');
res.write('data: [DONE]\n\n');
res.end();
```

**选择 B：后端不改，改用 Dio 原生 stream 自己解析**

如果后端只是普通的 `res.write("你")`，没有 `data:` 前缀，请参考同目录下 `19-流式输出与SSE实战.md` 中的 Dio 流式响应章节。

---

## 八、完整可运行代码（单文件版）

如果你不想分文件，直接创建一个 `main.dart` 就能跑（记得替换 `url`）：

```dart
import 'dart:async';
import 'package:flutter/material.dart';
import 'package:flutter_client_sse/flutter_client_sse.dart';

void main() => runApp(const MaterialApp(home: ChatPage()));

class SseRepository {
  Stream<String> chatStream(String question) {
    return SSEClient.subscribeToSSE(
      method: SSERequestType.POST,
      url: 'https://api.example.com/chat',
      header: {'Content-Type': 'application/json'},
      body: {'question': question},
    ).map((e) => e.data ?? '').where((c) => c.isNotEmpty);
  }
}

class ChatController {
  final text = ValueNotifier('');
  final loading = ValueNotifier(false);
  final StringBuffer _buffer = StringBuffer();
  StreamSubscription? _sub;

  void send(String q) {
    _buffer.clear();
    text.value = '';
    loading.value = true;
    _sub = SseRepository().chatStream(q).listen(
      (c) {
        if (c == '[DONE]') { loading.value = false; return; }
        _buffer.write(c);
        text.value = _buffer.toString();
      },
      onError: (e) {
        _buffer.writeln();
        _buffer.write('[错误: $e]');
        text.value = _buffer.toString();
        loading.value = false;
      },
      onDone: () => loading.value = false,
    );
  }

  void dispose() {
    _sub?.cancel();
    text.dispose();
    loading.dispose();
  }
}

class ChatPage extends StatefulWidget {
  const ChatPage({super.key});
  @override
  State<ChatPage> createState() => _ChatPageState();
}

class _ChatPageState extends State<ChatPage> {
  final _ctrl = ChatController();

  @override
  void dispose() {
    _ctrl.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('SSE 流式输出')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          children: [
            Expanded(
              child: Container(
                width: double.infinity,
                padding: const EdgeInsets.all(12),
                decoration: BoxDecoration(
                  color: Colors.grey[200],
                  borderRadius: BorderRadius.circular(8),
                ),
                child: ValueListenableBuilder<String>(
                  valueListenable: _ctrl.text,
                  builder: (_, v, __) => Text(
                    v.isEmpty ? '等待发送…' : v,
                    style: const TextStyle(fontSize: 16),
                  ),
                ),
              ),
            ),
            const SizedBox(height: 12),
            ValueListenableBuilder<bool>(
              valueListenable: _ctrl.loading,
              builder: (_, loading, __) => SizedBox(
                width: double.infinity,
                child: ElevatedButton(
                  onPressed: loading ? null : () => _ctrl.send('你好'),
                  child: Text(loading ? '接收中…' : '发送'),
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## 九、常见问题

### Q1：文字没有逐字出现，而是一次性跳出来？

先确认后端真的在分段返回。在 `listen((c) => ...)` 里加 `print(DateTime.now())`，如果时间戳完全一样，说明后端是一次性返回的，不是 SSE 流式。

### Q2：`flutter_client_sse` 编译报错？

执行 `flutter pub upgrade`，如果还报错，在 `pubspec.yaml` 里换成：
```yaml
eventsource: ^0.4.0
```
然后把 `SSEClient.subscribeToSSE` 改成：
```dart
EventSource.connect(url).listen((event) => event.data ?? '');
```
业务逻辑（ValueNotifier 拼接）完全不需要改。

### Q3：怎么加上 Bearer Token 认证？

```dart
header: {
  'Content-Type': 'application/json',
  'Authorization': 'Bearer $token',
}
```

### Q4：页面关掉后还在后台接收数据？

已经在 `dispose()` 里调用了 `_sub?.cancel()`，页面销毁时连接会断开。如果你用了 `GetX` 或 `Riverpod`，把 `dispose` 逻辑放到 `onClose()` 或 `AutoDispose` 里。
