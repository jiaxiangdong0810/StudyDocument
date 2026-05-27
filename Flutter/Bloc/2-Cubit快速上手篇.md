# 第二篇：Cubit 快速上手篇

> 第一篇我们建立了心智模型，这一篇开始动手写代码。目标是让你能在 30 分钟内把 Cubit 接入真实页面，而不是只会写 `CounterCubit`。

---

## 学习目标

读完本篇后，你应该能够：

1. 独立编写一个完整的 `Cubit`，包含状态类、业务方法和 `emit` 调用，且状态不可变。
2. 在 Widget 树中正确使用 `BlocProvider`、`BlocBuilder`、`BlocListener` 和 `BlocConsumer`，并能说出它们的分工差异。
3. 根据页面复杂度，在 `context.read`、`context.watch`、`context.select` 之间做出正确选择。
4. 为用户登录、表单提交等真实业务场景设计合理的状态类（含 `Initial / Loading / Success / Failure` 空状态）。

---

## Cubit 最小可用示例

### CounterCubit 完整代码

Cubit 的核心就三件事：**定义状态**、**写业务方法**、**用 `emit` 通知外界**。

```dart
import 'package:flutter_bloc/flutter_bloc.dart';

// 1. 定义状态：一个不可变的计数器状态
class CounterState {
  final int count;

  const CounterState({required this.count});

  // 为什么需要 copyWith：状态不可变，每次变更必须创建新对象
  CounterState copyWith({int? count}) {
    return CounterState(count: count ?? this.count);
  }
}

// 2. 定义 Cubit：持有状态，并提供业务方法
class CounterCubit extends Cubit<CounterState> {
  // 构造函数里给状态一个初始值
  CounterCubit() : super(const CounterState(count: 0));

  void increment() {
    // emit 的本质：把新状态放到一个"广播站"里，所有订阅者都能收到
    emit(state.copyWith(count: state.count + 1));
  }

  void decrement() {
    emit(state.copyWith(count: state.count - 1));
  }
}
```

### 调用示例

```dart
void main() {
  final cubit = CounterCubit();

  // 监听状态变化（相当于"订阅报纸"）
  cubit.stream.listen((state) {
    print('收到新状态：${state.count}');
  });

  cubit.increment(); // 输出：收到新状态：1
  cubit.increment(); // 输出：收到新状态：2
  cubit.decrement(); // 输出：收到新状态：1

  cubit.close(); // 用完记得关，避免内存泄漏
}
```

### emit() 的本质：按门铃通知全家

想象你家住复式楼，楼下有人敲门。你不需要跑到每个房间喊"有人来了"，只需要按一下门铃，全楼的人都听见——**`emit(state)` 就是这个门铃**。

在 Cubit 内部，每次 `emit` 会把新状态塞进一个 `StreamController` 里。所有通过 `BlocBuilder` 或 `stream.listen` 挂上去的 Widget，就像房间里装了门铃接收器，自动收到通知，然后决定要不要重建。

关键点：**门铃只负责"通知"，不负责"告诉每个人该做什么"**。UI 收到通知后，自己决定怎么刷新。

### 状态不可变：快递单号一旦打印不能涂改

假设你寄了一个快递，快递员把单号 `SF12345` 打印出来贴在包裹上。这时候你发现地址写错了，正确的做法是什么？

- **错误做法**：拿笔把单号涂改成 `SF12346`，继续用同一张单子。——这就是直接修改 `state.count = 1`，Dart 不会报错，但 Cubit 内部比较引用时发现"还是那张纸"，认为状态没变，UI 不刷新。
- **正确做法**：重新打印一张新单号 `SF12346`，旧单子作废。——这就是 `state.copyWith(count: 1)`，创建一个新对象，引用变了，Cubit 认为"来了新包裹"，UI 重建。

`copyWith` 的完整实现已经在上面给出。它的逻辑很简单：**传了新值就用新值，没传就保留原值**，保证旧状态不被污染。

---

## 在 Widget 树中接入 Cubit

### BlocProvider：在 Widget 树上挂一个篮子

`BlocProvider` 的作用，就像在客厅墙上挂了一个公共篮子，里面放着一个 Cubit 实例。子孙 Widget 随时能伸手进去拿，不需要一层一层通过构造函数传下来。

```dart
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: BlocProvider(
        // create 只执行一次，保证整棵树用同一个 Cubit
        create: (_) => CounterCubit(),
        child: CounterPage(),
      ),
    );
  }
}
```

为什么放在 `home` 外面而不是 `CounterPage` 里面？因为如果你以后要在 `AppBar` 或 `Drawer` 里读取计数，它们和 `CounterPage` 是兄弟关系，拿不到页面内部提供的东西。挂在更高的节点上，子孙都能拿到。

### BlocBuilder / BlocListener / BlocConsumer 分工对比

这三个 Widget 名字很像，但职责完全不同。选错会导致"页面该刷新的时候没刷"或者"该弹 Toast 的时候没弹"。

| Widget | 职责 | 是否重建 UI | 典型场景 |
|--------|------|------------|---------|
| `BlocBuilder` | 状态变了，就重建一部分 Widget | 是 | 显示计数、更新列表、切换 loading 态 |
| `BlocListener` | 状态变了，执行一次副作用 | 否 | 弹 Toast、跳转页面、打日志 |
| `BlocConsumer` | 上面两者的合体：既监听副作用，又重建 UI | 是（仅 builder 部分） | 登录页：失败时弹错误提示，成功时跳转首页 |

用一个类比来区分：

- `BlocBuilder` 像墙上的电子钟，时间变了，数字自动跳——只负责"显示"。
- `BlocListener` 像闹钟，到点了响一次——只负责"提醒"，不改变墙面装饰。
- `BlocConsumer` 像带闹钟的电子钟，既能看时间，到点了也能响——两者都要。

```dart
BlocConsumer<CounterCubit, CounterState>(
  // listener 负责副作用：状态变了，执行一次动作
  listener: (context, state) {
    if (state.count == 10) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('恭喜，数到 10 了！')),
      );
    }
  },
  // builder 负责 UI：状态变了，重建这部分界面
  builder: (context, state) {
    return Text('当前计数：${state.count}');
  },
)
```

### context.read / watch / select：三种订报纸的方式

假设你想了解新闻，有三种订阅方式：

| 方法 | 类比 | 行为 | 适用场景 |
|------|------|------|---------|
| `context.read<T>()` | 去报亭买一份今天的报纸 | 拿一次，不持续监听 | 按钮的 `onPressed` 里调用 Cubit 方法 |
| `context.watch<T>()` | 订全年报纸，每天送到家 | 持续监听，状态变了重建当前 Widget | 需要随状态变化的展示区域 |
| `context.select<T, R>()` | 只订体育版，其他版面不看 | 只听某一部分字段的变化，字段没变不重建 | 大状态对象中，只关心其中一个字段 |

```dart
// read：只拿一次，不监听变化
ElevatedButton(
  onPressed: () {
    // 为什么用 read：按钮点击是一次性动作，不需要重建按钮本身
    context.read<CounterCubit>().increment();
  },
  child: Text('加一'),
)

// watch：持续监听，状态变了重建 Text
Text('${context.watch<CounterCubit>().state.count}')

// select：只听 count 字段，其他字段变了不重建
Text(
  '${context.select((CounterCubit c) => c.state.count)}',
)
```

`select` 的价值在复杂状态对象里特别明显。假设 `UserState` 有 `name`、`avatar`、`level` 三个字段，如果头像组件用 `watch`，名字变了它也会重建——白白浪费。用 `select` 只监听 `avatar`，才能精准控制刷新范围。

---

## 状态类的设计模式

### 写法一：普通类 + 手写 copyWith + == / hashCode

最基础的做法，不依赖任何第三方库，适合快速原型或状态字段很少的场景。

```dart
class LoginState {
  final String email;
  final String password;
  final bool isLoading;
  final String? error;
  final bool isSuccess;

  const LoginState({
    this.email = '',
    this.password = '',
    this.isLoading = false,
    this.error,
    this.isSuccess = false,
  });

  LoginState copyWith({
    String? email,
    String? password,
    bool? isLoading,
    String? error,
    bool? isSuccess,
  }) {
    return LoginState(
      email: email ?? this.email,
      password: password ?? this.password,
      isLoading: isLoading ?? this.isLoading,
      error: error, // 注意：这里不用 ??，因为要支持"把 error 设为 null"
      isSuccess: isSuccess ?? this.isSuccess,
    );
  }

  @override
  bool operator ==(Object other) =>
      identical(this, other) ||
      other is LoginState &&
          runtimeType == other.runtimeType &&
          email == other.email &&
          password == other.password &&
          isLoading == other.isLoading &&
          error == other.error &&
          isSuccess == other.isSuccess;

  @override
  int get hashCode =>
      email.hashCode ^
      password.hashCode ^
      isLoading.hashCode ^
      error.hashCode ^
      isSuccess.hashCode;
}
```

手写 `==` 和 `hashCode` 的目的是让 Cubit 能判断"两个状态是否相等"。如果 `emit` 了一个和当前状态完全一样的对象，Cubit 会跳过通知，避免不必要的 UI 重建。

### 写法二：引入 equatable

手写 `==` 和 `hashCode` 很啰嗦，字段一多容易写错。`equatable` 帮你自动生成。

```dart
import 'package:equatable/equatable.dart';

class LoginState extends Equatable {
  final String email;
  final String password;
  final bool isLoading;
  final String? error;
  final bool isSuccess;

  const LoginState({
    this.email = '',
    this.password = '',
    this.isLoading = false,
    this.error,
    this.isSuccess = false,
  });

  LoginState copyWith({
    String? email,
    String? password,
    bool? isLoading,
    String? error,
    bool? isSuccess,
  }) {
    return LoginState(
      email: email ?? this.email,
      password: password ?? this.password,
      isLoading: isLoading ?? this.isLoading,
      error: error,
      isSuccess: isSuccess ?? this.isSuccess,
    );
  }

  // equatable 只需要你告诉它"哪些字段参与比较"
  @override
  List<Object?> get props => [email, password, isLoading, error, isSuccess];
}
```

**为什么需要 equatable？** 想象你面前有两杯水，肉眼看起来一模一样。你怎么判断它们是否"相等"？

- 没有 equatable：你要自己检查"水位高度、温度、透明度、有没有杂质"——对应手写 `==`。
- 有了 equatable：你只需说"这两杯水，比水位、比温度、比透明度"，它自动帮你逐项检查。

### 写法三：引入 freezed

当状态类变得复杂（比如有联合类型、需要 `when` / `map` 模式匹配），`freezed` 能大幅减少样板代码。

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'login_state.freezed.dart';

@freezed
class LoginState with _$LoginState {
  const factory LoginState({
    @Default('') String email,
    @Default('') String password,
    @Default(false) bool isLoading,
    String? error,
    @Default(false) bool isSuccess,
  }) = _LoginState;
}
```

**什么时候值得引入 freezed？**

- 状态字段超过 5 个，手写 `copyWith` 容易遗漏。
- 需要联合状态（如 `LoginState.initial()`、`LoginState.loading()`、`LoginState.success()`）。
- 团队已经配置了代码生成流程（`build_runner`）。

**什么时候不值得？**

- 个人小项目，状态类只有两三个字段，引入 `build_runner` 反而拖慢开发节奏。
- 团队对代码生成有抵触，或者 CI 环境配置复杂。

### 空状态设计：快递物流状态

真实业务中，一个页面往往经历"什么都没做 → 正在加载 → 成功 → 失败"的完整生命周期。用快递物流来类比：

| 状态 | 类比 | UI 表现 |
|------|------|---------|
| `Initial` | 快递刚下单，还没揽收 | 表单空白，按钮可点击 |
| `Loading` | 快递运输中 | 按钮转圈，输入框禁用 |
| `Success` | 快递已签收 | 跳转首页，或显示成功提示 |
| `Failure` | 快递异常退回 | 按钮恢复，输入框下方显示红色错误文案 |

在 Cubit 里，你可以把四个状态放在同一个 `LoginState` 类里（用 `isLoading` / `error` / `isSuccess` 区分），也可以用 `freezed` 定义成四个互斥的联合状态。前者简单直接，后者类型安全——选型取决于团队偏好和复杂度。

---

## 核心代码实战：用户登录页

下面是一个完整的登录页实现，覆盖状态定义、Cubit 业务逻辑、UI 接入。代码按功能分块，每块不超过 40 行。

### LoginState

```dart
import 'package:equatable/equatable.dart';

class LoginState extends Equatable {
  final String email;
  final String password;
  final bool isLoading;
  final String? error;
  final bool isSuccess;

  const LoginState({
    this.email = '',
    this.password = '',
    this.isLoading = false,
    this.error,
    this.isSuccess = false,
  });

  LoginState copyWith({
    String? email,
    String? password,
    bool? isLoading,
    String? error,
    bool? isSuccess,
  }) {
    return LoginState(
      email: email ?? this.email,
      password: password ?? this.password,
      isLoading: isLoading ?? this.isLoading,
      error: error,
      isSuccess: isSuccess ?? this.isSuccess,
    );
  }

  @override
  List<Object?> get props => [email, password, isLoading, error, isSuccess];
}
```

### LoginCubit

```dart
import 'package:flutter_bloc/flutter_bloc.dart';

class LoginCubit extends Cubit<LoginState> {
  LoginCubit() : super(const LoginState());

  void emailChanged(String value) {
    // 用户正在输入，清空之前的错误提示，提升体验
    emit(state.copyWith(email: value, error: null));
  }

  void passwordChanged(String value) {
    emit(state.copyWith(password: value, error: null));
  }

  Future<void> submit() async {
    // 为什么先 emit loading：让用户立刻看到按钮转圈，感知到操作被接收
    emit(state.copyWith(isLoading: true, error: null));

    try {
      // 模拟网络请求
      await Future.delayed(const Duration(seconds: 2));

      if (state.email.isEmpty || state.password.isEmpty) {
        throw Exception('邮箱和密码不能为空');
      }

      // 登录成功
      emit(state.copyWith(isLoading: false, isSuccess: true));
    } catch (e) {
      // 失败时把错误信息写进状态，UI 通过 BlocListener 弹提示
      emit(state.copyWith(isLoading: false, error: e.toString()));
    }
  }
}
```

### LoginPage

```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';

class LoginPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // 为什么在这里提供 Cubit：LoginPage 是入口，子孙都需要访问登录状态
    return BlocProvider(
      create: (_) => LoginCubit(),
      child: Scaffold(
        appBar: AppBar(title: Text('用户登录')),
        body: _LoginForm(),
      ),
    );
  }
}

class _LoginForm extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // BlocConsumer 同时处理"UI 重建"和"副作用（弹提示、跳转）"
    return BlocConsumer<LoginCubit, LoginState>(
      listener: (context, state) {
        if (state.isSuccess) {
          // 登录成功，跳转到首页
          Navigator.of(context).pushReplacementNamed('/home');
        }
        if (state.error != null) {
          // 为什么用 ScaffoldMessenger：保证 SnackBar 能正确挂载到当前页面
          ScaffoldMessenger.of(context).showSnackBar(
            SnackBar(content: Text(state.error!)),
          );
        }
      },
      builder: (context, state) {
        return Padding(
          padding: const EdgeInsets.all(16.0),
          child: Column(
            children: [
              TextField(
                onChanged: (value) {
                  // read 足够：只需要调用一次方法，不需要监听状态变化
                  context.read<LoginCubit>().emailChanged(value);
                },
                decoration: InputDecoration(
                  labelText: '邮箱',
                  // 有错误时标红输入框，提升视觉反馈
                  errorText: state.error != null && state.email.isEmpty
                      ? '请输入邮箱'
                      : null,
                ),
              ),
              const SizedBox(height: 16),
              TextField(
                obscureText: true,
                onChanged: (value) {
                  context.read<LoginCubit>().passwordChanged(value);
                },
                decoration: InputDecoration(
                  labelText: '密码',
                  errorText: state.error != null && state.password.isEmpty
                      ? '请输入密码'
                      : null,
                ),
              ),
              const SizedBox(height: 24),
              SizedBox(
                width: double.infinity,
                child: ElevatedButton(
                  onPressed: state.isLoading
                      ? null // loading 时禁用按钮，防止重复提交
                      : () => context.read<LoginCubit>().submit(),
                  child: state.isLoading
                      ? const SizedBox(
                          height: 20,
                          width: 20,
                          child: CircularProgressIndicator(strokeWidth: 2),
                        )
                      : const Text('登录'),
                ),
              ),
            ],
          ),
        );
      },
    );
  }
}
```

---

## 工作原理（Mermaid 流程图）

用户输入邮箱时，整个数据流是这样运转的：

```mermaid
flowchart LR
    A[用户输入邮箱] -->|onChanged| B[调用 LoginCubit.emailChanged]
    B -->|emit newState| C[Cubit 内部的 Stream]
    C -->|广播新状态| D[BlocBuilder / BlocConsumer]
    D -->|对比新旧状态| E{状态是否相等？}
    E -->|是| F[跳过重建]
    E -->|否| G[调用 builder 重建 UI]
    G --> H[输入框更新，错误提示清空]
```

关键点：

1. **emit 不是立刻刷新 UI**，而是把新状态推进 Stream。Stream 的调度由 Flutter 框架统一处理，通常在当前帧结束或下一帧开始时触发重建。
2. **BlocBuilder 内部自动做了 `==` 比较**。如果 `emit` 了一个和旧状态相等的新对象（引用和内容都一样），它不会重建——这就是为什么状态必须不可变且正确实现 `==`。
3. **listener 和 builder 的触发时机一致**，但 listener 不返回 Widget，所以不会引起布局变化，适合执行副作用。

---

## 常见错误与边界认知

### 误区一：在 Cubit 里直接修改状态字段

```dart
// 错误：直接修改当前状态的对象属性
state.email = 'new@example.com';
emit(state); // Cubit 发现引用没变，认为状态没更新，UI 不刷新
```

**边界认知**：`state` 对象一旦创建就不能改。Dart 的 `final` 关键字在编译期帮你拦住一部分，但集合类型（List、Map）还是可能被偷偷修改。养成习惯：任何变更都走 `copyWith`。

### 误区二：在 `build` 方法里用 `context.watch` 调用 Cubit 方法

```dart
// 错误：watch 会导致每次状态变化都重建这个 Widget，
// 如果这行代码在 build 里，还会触发无限循环
context.watch<LoginCubit>().submit();
```

**边界认知**：`watch` 的目的是"监听并重建"，不是"拿实例调方法"。调方法用 `read`，展示数据用 `watch` 或 `select`，职责要分清。

### 误区三：把 `BlocProvider` 放在会重建的 Widget 内部

```dart
// 错误：每次 setState 都会创建新的 Cubit，状态丢失
class BadPage extends StatefulWidget {
  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => LoginCubit(), // 父 Widget 一重建，这里就执行一次
      child: ...,
    );
  }
}
```

**边界认知**：`BlocProvider` 应该放在重建频率低的节点（如 `MaterialApp` 的 `home`、路由页顶层、或 `State` 的 `initState` 里用变量持有）。如果必须放在动态区域，用 `BlocProvider.value` 传入外部已创建的实例。

### 误区四：忽略 `error` 状态的清空时机

很多新手在登录失败后，错误提示一直挂在页面上，即使用户已经开始重新输入。

**边界认知**：在 `emailChanged` 和 `passwordChanged` 里主动 `emit(state.copyWith(error: null))`，让用户感受到"系统已经知道我在改了，错误提示可以撤了"。这是细节，但直接影响用户体验。

---

## 最佳实践 checklist

在继续阅读第三篇（Bloc 事件驱动深度篇）之前，请确认以下技能已掌握：

- [ ] 能独立写出包含 `copyWith` 的不可变状态类，并解释为什么不能用 `state.field = newValue`。
- [ ] 能在 Widget 树中正确放置 `BlocProvider`，知道它和 `BlocProvider.value` 的区别。
- [ ] 能根据场景选择 `BlocBuilder`、`BlocListener` 或 `BlocConsumer`，不在 `listener` 里返回 Widget。
- [ ] 能区分 `context.read`、`context.watch`、`context.select`，不在 `build` 里用 `watch` 调方法。
- [ ] 能为表单类页面设计 `Initial / Loading / Success / Failure` 状态流转，并在 Cubit 里正确处理错误清空时机。
- [ ] 理解 `emit` 后 UI 不是立刻刷新，而是经过 Stream 调度，且 BlocBuilder 内部会自动做相等比较来跳过不必要的重建。

---

## 本篇小结

Cubit 是 Bloc 家族里最轻量的成员，它砍掉了 Event 层，让状态变更直接通过方法调用触发。对于绝大多数 Flutter 页面来说，Cubit 完全够用——它的学习成本远低于 Bloc，但收益（业务逻辑解耦、状态可追溯、可单元测试）是立竿见影的。

记住三个核心动作：

1. **定义状态**：用 `final` 字段 + `copyWith` 保证不可变。
2. **写 Cubit**：在方法里做业务判断，最后用 `emit` 发射新状态。
3. **接入 UI**：`BlocProvider` 挂上去，`BlocConsumer` 监听 + 重建，`context.read` 调方法。

下一篇，我们将进入 Bloc 的完整事件驱动模型，理解 Event 层的价值，以及什么时候必须从 Cubit 升级到 Bloc。
