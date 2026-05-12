# Flutter SSE 流式输出实战：从接口配置到页面渲染

这篇文档不讲设计哲学，只回答四个实际问题：
1. **Dio 怎么配 SSE？**（Dio 不行的话用什么？）
2. **数据从哪返回？**
3. **怎么拼成完整文本？**
4. **怎么展示到页面上？**

---

## 一、Dio 配置 SSE：只需改一行

Dio 完全可以实现 SSE。**核心秘诀：把 `ResponseType` 改成 `stream`**。默认 Dio 会等接口全部返回后才给你数据，改成 stream 后，来一个字节就给你一个字节。

### 1.1 最小可运行代码

```dart
import 'package:dio/dio.dart';
import 'dart:convert';

final dio = Dio();

// 发起 SSE 请求
Future<void> requestSSE() async {
  final response = await dio.post(
    'https://api.example.com/chat',
    data: {'question': '你好'},
    options: Options(
      responseType: ResponseType.stream, // ← 关键：改为流式接收
      headers: {'Accept': 'text/event-stream'},
    ),
  );

  // response.data 现在是 ResponseBody，里面有个 stream
  final stream = response.data.stream as Stream<List<int>>;

  // 把字节流转成字符串，再按行读取
  await for (final line in stream
      .transform(utf8.decoder)    // 字节 → 字符串
      .transform(const LineSplitter())) { // 按行分割
    print('收到原始数据: $line');
  }
}
```

**运行后你会看到什么**：接口不会等全部内容生成完才返回，而是每隔几百毫秒打印一行数据，就像打字机一样逐行吐出来。

### 1.2 Dio 不能实现的情况

Dio 实现 SSE 有一个前提：**接口返回的是标准 SSE 格式**。如果你的后端接口返回的是纯文本流（比如直接 `response.write("hello")`），没有 `data: ` 前缀，Dio 的 stream 模式照样能收，只是解析逻辑更简单。

**Dio 真正搞不定的场景**：
- 后端要求 `EventSource` 特定的 HTTP 握手（极少见）
- 需要浏览器环境内置的 `EventSource.onmessage` 自动重连机制

**结论**：Flutter 里 99% 的 SSE 场景，Dio 都能搞定。如果实在不行，改用 `http` 包的 `send()` 方法，原理一模一样，也是拿到 `StreamedResponse` 后读 stream。

---

## 二、数据从哪返回？长什么样？

### 2.1 返回位置

数据不在 `response.data` 的字符串里，而在 **`response.data.stream`** 里。因为 `responseType: ResponseType.stream`，`response.data` 的类型变成了 `ResponseBody`。

```dart
// 错误：这样拿不到流式数据
final text = response.data.toString(); // 这会报错或拿到空对象

// 正确：从 stream 里读
final ResponseBody responseBody = response.data;
final Stream<List<int>> byteStream = responseBody.stream;
```

### 2.2 SSE 数据长什么样？

假设你问 AI "你好"，后端返回的原始数据可能是这样：

```text
data: {"content": "你"}

data: {"content": "好"}

data: {"content": "！"}

data: [DONE]
```

注意：
- 每行以 `data: ` 开头
- 每两条数据之间有个空行（`\n\n`）
- 最后可能有个 `[DONE]` 表示结束

### 2.3 解析代码：把原始数据变成可用的字符串

```dart
Stream<String> parseSSEStream(Stream<List<int>> byteStream) async* {
  await for (final line in byteStream
      .transform(utf8.decoder)
      .transform(const LineSplitter())) {

    if (line.startsWith('data: ')) {
      final jsonStr = line.substring(6); // 去掉 "data: " 前缀

      if (jsonStr == '[DONE]') {
        print('流式输出结束');
        break;
      }

      // 解析 JSON，提取 content 字段
      final map = jsonDecode(jsonStr) as Map<String, dynamic>;
      final content = map['content'] as String? ?? '';
      yield content; // 把每个字/词吐出去
    }
  }
}
```

**使用方式**：
```dart
final stream = response.data.stream as Stream<List<int>>;
await for (final chunk in parseSSEStream(stream)) {
  print('收到内容: $chunk'); // 依次打印：你、好、！
}
```

---

## 三、怎么拼成完整文本？

流式输出的特点是：先收到 "你"，再收到 "好"，再收到 "！"。你需要一个「容器」把它们拼起来。

### 3.1 最简单的方式：StringBuffer

```dart
class ChatState {
  final StringBuffer _buffer = StringBuffer();
  String get fullText => _buffer.toString();

  void append(String chunk) {
    _buffer.write(chunk);
  }

  void clear() {
    _buffer.clear();
  }
}
```

### 3.2 完整拼接流程

```dart
Future<void> chat() async {
  final chatState = ChatState();
  chatState.clear();

  final response = await dio.post(
    'https://api.example.com/chat',
    data: {'question': '你好'},
    options: Options(responseType: ResponseType.stream),
  );

  final stream = response.data.stream as Stream<List<int>>;

  await for (final chunk in parseSSEStream(stream)) {
    chatState.append(chunk);
    print('当前完整内容: ${chatState.fullText}');
  }
}
```

运行后 `chatState.fullText` 的变化过程是：
1. `"你"`
2. `"你好"`
3. `"你好！"`

---

## 四、怎么展示到页面上？

上面的代码只能打印到控制台，现在要让它出现在手机屏幕上。

### 4.1 方案一：setState（最简单，适合新手）

```dart
import 'package:flutter/material.dart';
import 'package:dio/dio.dart';
import 'dart:convert';

class ChatPage extends StatefulWidget {
  const ChatPage({super.key});

  @override
  State<ChatPage> createState() => _ChatPageState();
}

class _ChatPageState extends State<ChatPage> {
  final Dio _dio = Dio();
  String _displayText = '';
  bool _isLoading = false;

  Future<void> _sendMessage() async {
    setState(() {
      _displayText = '';
      _isLoading = true;
    });

    final response = await _dio.post(
      'https://api.example.com/chat',
      data: {'question': '讲个笑话'},
      options: Options(responseType: ResponseType.stream),
    );

    final stream = response.data.stream as Stream<List<int>>;

    await for (final line in stream
        .transform(utf8.decoder)
        .transform(const LineSplitter())) {
      if (line.startsWith('data: ')) {
        final content = line.substring(6);
        if (content == '[DONE]') break;

        // 关键：每收到一个字，就刷新页面
        setState(() {
          _displayText += content;
        });
      }
    }

    setState(() => _isLoading = false);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('AI 聊天')),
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
                child: Text(_displayText, style: const TextStyle(fontSize: 16)),
              ),
            ),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: _isLoading ? null : _sendMessage,
              child: Text(_isLoading ? '接收中...' : '发送'),
            ),
          ],
        ),
      ),
    );
  }
}
```

**这段代码做了什么**：
1. 点击按钮 → 发起 Dio 请求，`responseType: ResponseType.stream`
2. 每收到一行 `data: xxx` → 用 `setState` 把 `_displayText` 更新到页面上
3. 用户看到的是文字一个字一个字「蹦」出来的效果

### 4.2 方案二：StreamBuilder（更优雅，推荐）

`setState` 虽然简单，但把网络和 UI 揉在一起了。更好的做法是把网络层包装成一个 `Stream`，让 `StreamBuilder` 自动刷新。

```dart
class ChatRepository {
  final Dio _dio = Dio();

  Stream<String> sendMessage(String question) async* {
    final response = await _dio.post(
      'https://api.example.com/chat',
      data: {'question': question},
      options: Options(responseType: ResponseType.stream),
    );

    final stream = response.data.stream as Stream<List<int>>;

    await for (final line in stream
        .transform(utf8.decoder)
        .transform(const LineSplitter())) {
      if (line.startsWith('data: ')) {
        final content = line.substring(6);
        if (content == '[DONE]') break;
        yield content; // 把每个片段吐给 StreamBuilder
      }
    }
  }
}
```

```dart
class ChatPage2 extends StatefulWidget {
  const ChatPage2({super.key});

  @override
  State<ChatPage2> createState() => _ChatPage2State();
}

class _ChatPage2State extends State<ChatPage2> {
  final _repository = ChatRepository();
  Stream<String>? _stream;
  final StringBuffer _buffer = StringBuffer();

  void _startChat() {
    _buffer.clear();
    setState(() {
      _stream = _repository.sendMessage('讲个笑话');
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('StreamBuilder 方案')),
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
                child: _stream == null
                    ? const Text('点击按钮开始')
                    : StreamBuilder<String>(
                        stream: _stream,
                        builder: (context, snapshot) {
                          // 关键：StreamBuilder 的 snapshot 只给最新片段
                          // 所以需要一个 StringBuffer 把历史内容存起来
                          if (snapshot.hasData) {
                            _buffer.write(snapshot.data);
                          }
                          return Text(
                            _buffer.toString(),
                            style: const TextStyle(fontSize: 16),
                          );
                        },
                      ),
              ),
            ),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: _startChat,
              child: const Text('发送'),
            ),
          ],
        ),
      ),
    );
  }
}
```

**StreamBuilder 的关键陷阱**：`snapshot.data` 永远只有**最新一个片段**，不是累积后的完整文本。所以必须在 `StreamBuilder` 外面套一个 `StringBuffer`（或放在 State 里），每次收到新片段就 `write` 进去。

### 4.3 方案三： ValueNotifier（性能最好，推荐用于生产）

`setState` 会刷新整个页面，`StreamBuilder` 会重建整个 `builder` 里的 Widget。如果页面复杂，用 `ValueNotifier` 只刷新文本区域，性能更好。

```dart
class ChatPage3 extends StatefulWidget {
  const ChatPage3({super.key});

  @override
  State<ChatPage3> createState() => _ChatPage3State();
}

class _ChatPage3State extends State<ChatPage3> {
  final _repository = ChatRepository();
  final ValueNotifier<String> _textNotifier = ValueNotifier('');
  bool _isLoading = false;

  Future<void> _sendMessage() async {
    _textNotifier.value = '';
    setState(() => _isLoading = true);

    final stream = _repository.sendMessage('讲个笑话');
    await for (final chunk in stream) {
      _textNotifier.value += chunk;
    }

    setState(() => _isLoading = false);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('ValueNotifier 方案')),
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
                // ValueListenableBuilder 只刷新 Text，其他 Widget 不动
                child: ValueListenableBuilder<String>(
                  valueListenable: _textNotifier,
                  builder: (context, text, _) {
                    return Text(text, style: const TextStyle(fontSize: 16));
                  },
                ),
              ),
            ),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: _isLoading ? null : _sendMessage,
              child: Text(_isLoading ? '接收中...' : '发送'),
            ),
          ],
        ),
      ),
    );
  }

  @override
  void dispose() {
    _textNotifier.dispose();
    super.dispose();
  }
}
```

---

## 五、常见问题排查

### 5.1 文字没有流式效果，等了很久才一次性显示

**原因**：后端没有真的用流式返回，而是等全部内容生成完后才一次性 `response.write()`。

**排查方法**：在 Dio 的 `await for` 循环里加 `print(DateTime.now())`，如果所有打印时间戳都一样，说明是后端问题。

**后端怎么改**（以 Node.js 为例）：
```javascript
res.setHeader('Content-Type', 'text/event-stream');
res.setHeader('Cache-Control', 'no-cache');

const words = ['你', '好', '！'];
for (const word of words) {
  res.write(`data: {"content": "${word}"}\n\n`);
  await new Promise(r => setTimeout(r, 100)); // 每 100ms 发一个字
}
res.write('data: [DONE]\n\n');
res.end();
```

### 5.2 收到的数据是乱码

**原因**：没有 `utf8.decoder` 转换，直接读了字节流。

**解决**：确保加了 `.transform(utf8.decoder)`。

### 5.3 怎么知道流式输出结束了？

标准 SSE 接口会返回 `data: [DONE]`，我们在解析代码里判断：
```dart
if (content == '[DONE]') break;
```

如果你的后端不返回 `[DONE]`，可以改成监听 `stream` 的 `onDone`：
```dart
stream.listen(
  (chunk) { /* 处理数据 */ },
  onDone: () { print('流结束了'); },
);
```

### 5.4 Dio 报错 "DioException [bad response]: The request returned an invalid status code of 200"

**原因**：Dio 的某些拦截器或 `validateStatus` 配置与流式响应冲突。

**解决**：
```dart
options: Options(
  responseType: ResponseType.stream,
  validateStatus: (status) => true, // 允许所有状态码
),
```

---

## 六、快速复制清单

如果你现在就要跑起来，按这个顺序复制代码：

1. **`pubspec.yaml` 加依赖**：
```yaml
dependencies:
  flutter:
    sdk: flutter
  dio: ^5.4.0
```

2. **复制 `ChatRepository`**（方案二里的网络层封装）
3. **复制 `ChatPage3`**（方案三，ValueNotifier 版）
4. **把 `https://api.example.com/chat` 换成你的真实接口**
5. **运行，点击按钮，看文字是不是一个字一个字蹦出来**

如果文字没有逐字出现，先在后端接口的 `await for` 里加 `print`，确认后端真的在逐段返回数据。
