# 第三篇：Bloc 事件驱动深度篇

## 学习目标

- 理解 Event 的语义化设计原则，能写出自解释的 Event 命名
- 掌握新版 `on<Event>` API 的用法，理解它与旧版 `mapEventToState` 的区别
- 理解 `Transition` 和 `Change` 的本质，能用 `BlocObserver` 做全局调试和埋点
- 完成一个带字段校验、跨字段校验、分步提交的复杂表单 Bloc

---

## Event 的设计艺术

### 命名要「说人话」

Event 是用户意图的载体。一个好的 Event 名字应该像餐厅服务员复述订单：「3 号桌加了一份红烧肉」，而不是「来个肉」。

| 差的命名 | 好的命名 | 为什么 |
|---------|---------|--------|
| `increment` | `CounterIncrementPressed` | 好的命名包含了「谁」和「做了什么」，一眼就能看出是在计数器上加号按钮被按下了 |
| `load` | `UserProfileLoadRequested` | 差的命名太泛，好的命名精确到「用户资料」和「请求加载」这两个关键信息 |
| `submit` | `LoginFormSubmitted` | 好的命名限定了范围（登录表单），而不是所有页面的提交都叫 submit |

### 空事件 vs 带参数事件

不是所有事件都需要带数据：

```dart
// 空事件：用户点击刷新按钮，不需要额外信息
class PostListRefreshPressed extends PostEvent {}

// 带参数事件：用户修改了搜索关键词，需要把关键词传进来
class PostListSearchChanged extends PostEvent {
  final String keyword;
  PostListSearchChanged(this.keyword);
}
```

这就像餐厅点餐：
- 「再加一碗米饭」——不需要说加什么，服务员就知道（空事件）
- 「这份红烧肉不要香菜」——必须告诉服务员具体需求（带参数事件）

### Event 为什么也要 Equatable

Event 虽然不直接参与 UI 重建，但它会进入事件队列。如果两个 Event 被认为是「同一个」，框架可能会做去重或合并优化。

```dart
abstract class PostEvent extends Equatable {
  const PostEvent();

  @override
  List<Object?> get props => [];
}

class PostListRefreshPressed extends PostEvent {
  const PostListRefreshPressed();
}

class PostListSearchChanged extends PostEvent {
  final String keyword;
  const PostListSearchChanged(this.keyword);

  @override
  List<Object?> get props => [keyword]; // 关键词不同，就是不同的事件
}
```

**快递单号类比**：Event 就像寄快递时的「寄件联」，Equatable 的 `props` 就是单号上的关键信息（收件地址、物品类型）。两张寄件联如果关键信息一样，快递公司就知道是同一批货，可以合并运输。

---

## 从 mapEventToState 到 on<Event> 的演进

### 旧版 API：mapEventToState + yield

在 `flutter_bloc` 8.0 之前，处理事件的写法是这样的：

```dart
class CounterBloc extends Bloc<CounterEvent, CounterState> {
  CounterBloc() : super(CounterState(0));

  @override
  Stream<CounterState> mapEventToState(CounterEvent event) async* {
    if (event is CounterIncrementPressed) {
      yield CounterState(state.count + 1); // yield 发射一个新状态
    } else if (event is CounterDecrementPressed) {
      yield CounterState(state.count - 1);
    }
  }
}
```

**旧版的问题**：
1. **类型不安全**：`mapEventToState` 接收的是 `CounterEvent`，你需要手动 `is` 判断具体类型
2. **所有事件挤在一个函数里**：10 个事件就有 10 个 `if-else`，代码像面条一样越拉越长
3. **并发控制困难**：默认所有事件串行执行，如果想让某些事件并行或丢弃，需要手动操作 Stream

### 新版 API：on<Event> + emit

8.0 之后的写法：

```dart
class CounterBloc extends Bloc<CounterEvent, CounterState> {
  CounterBloc() : super(CounterState(0)) {
    // 每个事件类型注册一个独立的处理器
    on<CounterIncrementPressed>(_onIncrement);
    on<CounterDecrementPressed>(_onDecrement);
  }

  void _onIncrement(
    CounterIncrementPressed event,
    Emitter<CounterState> emit,
  ) {
    emit(CounterState(state.count + 1));
  }

  void _onDecrement(
    CounterDecrementPressed event,
    Emitter<CounterState> emit,
  ) {
    emit(CounterState(state.count - 1));
  }
}
```

**新版的优势**：
1. **类型安全**：`on<CounterIncrementPressed>` 确保只有这个类型的事件会进入 `_onIncrement`
2. **代码分散到多个函数**：每个事件一个处理函数，不再挤在一个大函数里
3. **并发控制**：`on` 支持 `transformer` 参数，一行代码就能实现防抖、节流、丢弃等策略

### emit 的边界

`emit` 虽然好用，但有两个禁区：

1. **不能在 Bloc 构造函数里直接 emit**
   - 错误：`CounterBloc() : super(CounterState(0)) { emit(CounterState(1)); }`
   - 后果：构造函数还没走完就 emit，框架会抛异常
   - 正确：延迟到第一个事件触发时再 emit，或者用 `add` 添加一个初始化事件

2. **不能在 EventHandler 之外调用 emit**
   - 错误：在 Bloc 里写一个普通方法，方法内部直接 `emit(...)`
   - 后果：`emit` 只能在 `on<Event>` 注册的回调里使用，否则运行时报错
   - 正确：所有状态变更都必须由 Event 驱动，即使是内部方法也要通过 `add` 触发事件

这就像餐厅后厨的规定：
- 厨师只能在「收到订单后」才开始做菜，不能自己凭空上菜
- 厨师只能在「厨房操作台」上切菜，不能跑到前台去切

---

## Transition 与 Change

### Transition 是「完整的故事」

每次状态变更，Bloc 内部都会产生一个 `Transition` 对象，它记录了「从哪里来、因为什么、到了哪里」：

```dart
class Transition<Event, State> {
  final State currentState;  // 变更前的状态
  final Event event;         // 导致变更的事件
  final State nextState;     // 变更后的状态
}
```

这就像快递的物流跟踪记录：
- `currentState`：包裹当前在上海中转站
- `event`：「发往北京」的调度指令
- `nextState`：包裹已到达北京分拣中心

### Change 是「简化版」

`Change` 只记录状态的前后变化，不记录事件：

```dart
class Change<State> {
  final State currentState;
  final State nextState;
}
```

### onTransition vs onChange

| 方法 | 知道事件吗 | 适用场景 |
|------|-----------|---------|
| `onTransition` | 是 | 调试日志、埋点分析（需要知道用户做了什么操作） |
| `onChange` | 否 | 状态持久化、状态审计（只关心结果，不关心原因） |

### BlocObserver 实战：全局监控

`BlocObserver` 就像餐厅总部派驻的巡视员，所有分店（Bloc）的每一笔订单（Transition）他都能看到。

```dart
class AppBlocObserver extends BlocObserver {
  @override
  void onCreate(BlocBase bloc) {
    super.onCreate(bloc);
    print('Bloc 创建：${bloc.runtimeType}');
  }

  @override
  void onTransition(Bloc bloc, Transition transition) {
    super.onTransition(bloc, transition);
    // 调试：打印完整的状态流转故事
    print('=== Transition ===');
    print('Bloc: ${bloc.runtimeType}');
    print('事件: ${transition.event}');
    print('前状态: ${transition.currentState}');
    print('后状态: ${transition.nextState}');

    // 埋点：把用户关键操作上报到分析平台
    if (transition.event is LoginFormSubmitted) {
      Analytics.track('user_login_attempt', {
        'email': (transition.currentState as LoginState).email,
      });
    }
  }

  @override
  void onError(BlocBase bloc, Object error, StackTrace stackTrace) {
    super.onError(bloc, error, stackTrace);
    // 全局错误监控：所有 Bloc 的未捕获异常都会汇总到这里
    CrashReporter.report(error, stackTrace);
  }

  @override
  void onClose(BlocBase bloc) {
    super.onClose(bloc);
    print('Bloc 销毁：${bloc.runtimeType}');
  }
}

// 在 main.dart 中注册
void main() {
  Bloc.observer = AppBlocObserver();
  runApp(MyApp());
}
```

**为什么需要全局 Observer？**
- 调试时：不用在每个 Bloc 里写 `print`，一处配置，全局生效
- 生产环境：统一收集错误、统一埋点，不污染业务代码

---

## 核心代码实战：复杂表单（带校验与分步提交）

### 场景描述

做一个用户注册向导，分三步：
1. 填写账号信息（邮箱 + 密码）
2. 填写个人资料（昵称 + 手机号）
3. 确认并提交

每步都有字段级校验，第二步的手机号需要和第一步的邮箱做跨字段唯一性校验。

### 事件定义

```dart
abstract class WizardEvent extends Equatable {
  const WizardEvent();
  @override
  List<Object?> get props => [];
}

// 第一步：账号信息变更
class WizardEmailChanged extends WizardEvent {
  final String email;
  const WizardEmailChanged(this.email);
  @override
  List<Object?> get props => [email];
}

class WizardPasswordChanged extends WizardEvent {
  final String password;
  const WizardPasswordChanged(this.password);
  @override
  List<Object?> get props => [password];
}

// 第二步：个人资料变更
class WizardNicknameChanged extends WizardEvent {
  final String nickname;
  const WizardNicknameChanged(this.nickname);
  @override
  List<Object?> get props => [nickname];
}

class WizardPhoneChanged extends WizardEvent {
  final String phone;
  const WizardPhoneChanged(this.phone);
  @override
  List<Object?> get props => [phone];
}

// 步骤导航
class WizardStepSubmitted extends WizardEvent {
  const WizardStepSubmitted();
}

class WizardStepBackPressed extends WizardEvent {
  const WizardStepBackPressed();
}

// 最终提交
class WizardFormSubmitted extends WizardEvent {
  const WizardFormSubmitted();
}
```

### 状态定义

```dart
class WizardState extends Equatable {
  final int currentStep;      // 当前步骤：0, 1, 2
  final int totalSteps;       // 总步骤数：3

  // 第一步字段
  final String email;
  final String password;

  // 第二步字段
  final String nickname;
  final String phone;

  // 校验错误：key 是字段名，value 是错误信息
  final Map<String, String?> errors;

  final bool isLoading;
  final String? submitError;
  final bool isSuccess;

  const WizardState({
    this.currentStep = 0,
    this.totalSteps = 3,
    this.email = '',
    this.password = '',
    this.nickname = '',
    this.phone = '',
    this.errors = const {},
    this.isLoading = false,
    this.submitError,
    this.isSuccess = false,
  });

  WizardState copyWith({
    int? currentStep,
    int? totalSteps,
    String? email,
    String? password,
    String? nickname,
    String? phone,
    Map<String, String?>? errors,
    bool? isLoading,
    Object? submitError = _sentinel,
    bool? isSuccess,
  }) {
    return WizardState(
      currentStep: currentStep ?? this.currentStep,
      totalSteps: totalSteps ?? this.totalSteps,
      email: email ?? this.email,
      password: password ?? this.password,
      nickname: nickname ?? this.nickname,
      phone: phone ?? this.phone,
      errors: errors ?? this.errors,
      isLoading: isLoading ?? this.isLoading,
      submitError: submitError == _sentinel
          ? this.submitError
          : submitError as String?,
      isSuccess: isSuccess ?? this.isSuccess,
    );
  }

  // 辅助方法：获取某个字段的错误
  String? errorFor(String field) => errors[field];

  // 辅助方法：当前步骤是否可以通过校验
  bool get isCurrentStepValid {
    switch (currentStep) {
      case 0:
        return errors['email'] == null && errors['password'] == null;
      case 1:
        return errors['nickname'] == null && errors['phone'] == null;
      default:
        return true;
    }
  }

  @override
  List<Object?> get props => [
        currentStep, totalSteps, email, password,
        nickname, phone, errors, isLoading, submitError, isSuccess,
      ];
}

const Object _sentinel = Object();
```

### Bloc 实现

```dart
class WizardBloc extends Bloc<WizardEvent, WizardState> {
  WizardBloc() : super(const WizardState()) {
    on<WizardEmailChanged>(_onEmailChanged);
    on<WizardPasswordChanged>(_onPasswordChanged);
    on<WizardNicknameChanged>(_onNicknameChanged);
    on<WizardPhoneChanged>(_onPhoneChanged);
    on<WizardStepSubmitted>(_onStepSubmitted);
    on<WizardStepBackPressed>(_onStepBackPressed);
    on<WizardFormSubmitted>(_onFormSubmitted);
  }

  void _onEmailChanged(WizardEmailChanged event, Emitter<WizardState> emit) {
    final newErrors = Map<String, String?>.from(state.errors);

    if (event.email.isEmpty) {
      newErrors['email'] = '邮箱不能为空';
    } else if (!event.email.contains('@')) {
      newErrors['email'] = '邮箱格式不正确';
    } else {
      newErrors['email'] = null; // 清除错误
    }

    // 跨字段校验：如果邮箱变了，清除之前的提交错误
    emit(state.copyWith(
      email: event.email,
      errors: newErrors,
      submitError: null,
    ));
  }

  void _onPasswordChanged(
    WizardPasswordChanged event,
    Emitter<WizardState> emit,
  ) {
    final newErrors = Map<String, String?>.from(state.errors);

    if (event.password.length < 8) {
      newErrors['password'] = '密码至少 8 位';
    } else if (!RegExp(r'[A-Z]').hasMatch(event.password)) {
      newErrors['password'] = '密码需包含大写字母';
    } else {
      newErrors['password'] = null;
    }

    emit(state.copyWith(password: event.password, errors: newErrors));
  }

  void _onNicknameChanged(
    WizardNicknameChanged event,
    Emitter<WizardState> emit,
  ) {
    final newErrors = Map<String, String?>.from(state.errors);

    if (event.nickname.trim().isEmpty) {
      newErrors['nickname'] = '昵称不能为空';
    } else if (event.nickname.length > 20) {
      newErrors['nickname'] = '昵称不能超过 20 字';
    } else {
      newErrors['nickname'] = null;
    }

    emit(state.copyWith(nickname: event.nickname, errors: newErrors));
  }

  void _onPhoneChanged(WizardPhoneChanged event, Emitter<WizardState> emit) {
    final newErrors = Map<String, String?>.from(state.errors);

    if (!RegExp(r'^1[3-9]\d{9}$').hasMatch(event.phone)) {
      newErrors['phone'] = '请输入有效的手机号';
    } else {
      newErrors['phone'] = null;
    }

    emit(state.copyWith(phone: event.phone, errors: newErrors));
  }

  void _onStepSubmitted(
    WizardStepSubmitted event,
    Emitter<WizardState> emit,
  ) {
    // 先校验当前步骤
    if (!state.isCurrentStepValid) {
      // 有错误时不允许前进
      return;
    }

    if (state.currentStep < state.totalSteps - 1) {
      emit(state.copyWith(currentStep: state.currentStep + 1));
    }
  }

  void _onStepBackPressed(
    WizardStepBackPressed event,
    Emitter<WizardState> emit,
  ) {
    if (state.currentStep > 0) {
      emit(state.copyWith(currentStep: state.currentStep - 1));
    }
  }

  Future<void> _onFormSubmitted(
    WizardFormSubmitted event,
    Emitter<WizardState> emit,
  ) async {
    // 最终提交前再全量校验一次
    if (!state.isCurrentStepValid || state.currentStep != state.totalSteps - 1) {
      emit(state.copyWith(submitError: '请完成所有步骤'));
      return;
    }

    emit(state.copyWith(isLoading: true, submitError: null));

    try {
      // 模拟跨字段唯一性校验：邮箱和手机号不能已被注册
      await Future.delayed(Duration(seconds: 1));

      // 模拟后端返回重复错误
      if (state.email == 'taken@example.com') {
        throw Exception('该邮箱已被注册');
      }

      emit(state.copyWith(isLoading: false, isSuccess: true));
    } catch (e) {
      emit(state.copyWith(isLoading: false, submitError: e.toString()));
    }
  }
}
```

### UI 页面

```dart
class WizardPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => WizardBloc(),
      child: Scaffold(
        appBar: AppBar(title: Text('用户注册')),
        body: BlocConsumer<WizardBloc, WizardState>(
          listenWhen: (p, c) => !p.isSuccess && c.isSuccess,
          listener: (context, state) {
            Navigator.of(context).pushReplacement(
              MaterialPageRoute(builder: (_) => HomePage()),
            );
          },
          builder: (context, state) {
            return Column(
              children: [
                // 步骤指示器
                Stepper(
                  currentStep: state.currentStep,
                  onStepTapped: null, // 禁止直接点击跳转，必须通过校验
                  controlsBuilder: (context, details) {
                    return Row(
                      children: [
                        if (state.currentStep > 0)
                          TextButton(
                            onPressed: () => context
                                .read<WizardBloc>()
                                .add(WizardStepBackPressed()),
                            child: Text('上一步'),
                          ),
                        ElevatedButton(
                          onPressed: state.isCurrentStepValid
                              ? () => context
                                  .read<WizardBloc>()
                                  .add(state.currentStep == state.totalSteps - 1
                                      ? WizardFormSubmitted()
                                      : WizardStepSubmitted())
                              : null,
                          child: state.isLoading
                              ? SizedBox(
                                  width: 16,
                                  height: 16,
                                  child: CircularProgressIndicator(
                                    strokeWidth: 2,
                                  ),
                                )
                              : Text(state.currentStep == state.totalSteps - 1
                                  ? '提交注册'
                                  : '下一步'),
                        ),
                      ],
                    );
                  },
                  steps: [
                    Step(
                      title: Text('账号信息'),
                      isActive: state.currentStep == 0,
                      content: _buildStep1(context, state),
                    ),
                    Step(
                      title: Text('个人资料'),
                      isActive: state.currentStep == 1,
                      content: _buildStep2(context, state),
                    ),
                    Step(
                      title: Text('确认提交'),
                      isActive: state.currentStep == 2,
                      content: _buildStep3(context, state),
                    ),
                  ],
                ),
                if (state.submitError != null)
                  Padding(
                    padding: EdgeInsets.all(16),
                    child: Text(
                      state.submitError!,
                      style: TextStyle(color: Colors.red),
                    ),
                  ),
              ],
            );
          },
        ),
      ),
    );
  }

  Widget _buildStep1(BuildContext context, WizardState state) {
    return Column(
      children: [
        TextField(
          onChanged: (v) =>
              context.read<WizardBloc>().add(WizardEmailChanged(v)),
          decoration: InputDecoration(
            labelText: '邮箱',
            errorText: state.errorFor('email'),
          ),
        ),
        TextField(
          onChanged: (v) =>
              context.read<WizardBloc>().add(WizardPasswordChanged(v)),
          decoration: InputDecoration(
            labelText: '密码',
            errorText: state.errorFor('password'),
          ),
          obscureText: true,
        ),
      ],
    );
  }

  Widget _buildStep2(BuildContext context, WizardState state) {
    return Column(
      children: [
        TextField(
          onChanged: (v) =>
              context.read<WizardBloc>().add(WizardNicknameChanged(v)),
          decoration: InputDecoration(
            labelText: '昵称',
            errorText: state.errorFor('nickname'),
          ),
        ),
        TextField(
          onChanged: (v) =>
              context.read<WizardBloc>().add(WizardPhoneChanged(v)),
          decoration: InputDecoration(
            labelText: '手机号',
            errorText: state.errorFor('phone'),
          ),
          keyboardType: TextInputType.phone,
        ),
      ],
    );
  }

  Widget _buildStep3(BuildContext context, WizardState state) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Text('邮箱：${state.email}'),
        Text('昵称：${state.nickname}'),
        Text('手机号：${state.phone}'),
        SizedBox(height: 16),
        Text('请确认信息无误后提交'),
      ],
    );
  }
}
```

### 设计要点

1. **字段级实时校验**：用户每输入一个字符就触发校验，即时反馈
2. **错误隔离**：用 `Map<String, String?>` 存储错误，每个字段独立，互不影响
3. **步骤校验关卡**：`WizardStepSubmitted` 先检查 `isCurrentStepValid`，不通过就不让前进
4. **最终全量校验**：`_onFormSubmitted` 里再次校验，防止用户通过其他途径跳过步骤
5. **跨字段影响**：邮箱变更时清除 `submitError`，避免旧错误信息误导用户

---

## 工作原理（Mermaid 流程图）

### Bloc 完整事件流转

```mermaid
graph TD
    A[用户点击按钮] -->|add Event| B[Event 进入队列]
    B -->|按顺序取出| C[EventHandler 处理]
    C -->|业务逻辑| D[调用 emit]
    D -->|生成 Transition| E{状态是否变化?}
    E -->|是| F[Stream 广播新状态]
    E -->|否| G[跳过，不通知]
    F -->|BlocBuilder 收到| H[对比 buildWhen]
    H -->|满足条件| I[重建 UI]
    H -->|不满足| J[跳过重建]

    style D fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#ff9,stroke:#333,stroke-width:2px
```

### Cubit vs Bloc 流程对比

```mermaid
graph LR
    subgraph Cubit["Cubit 流程（无 Event）"]
        C1[用户操作] --> C2[直接调用 Cubit 方法]
        C2 --> C3[emit 新状态]
    end

    subgraph Bloc["Bloc 流程（有 Event）"]
        B1[用户操作] --> B2[add Event]
        B2 --> B3[EventHandler 处理]
        B3 --> B4[emit 新状态]
    end

    C3 --> S[Stream 广播]
    B4 --> S
    S --> UI[UI 重建]

    style Cubit fill:#e1f5e1,stroke:#333
    style Bloc fill:#e1e5f5,stroke:#333
```

Bloc 和 Cubit 的区别就像「自助点餐机」和「人工点餐」：
- **Cubit**：你直接在屏幕上点（调用方法），系统立刻响应
- **Bloc**：你告诉服务员要什么（add Event），服务员录入系统（EventHandler），后厨再做菜（emit）。多了一层，但每笔订单都有记录，出了问题可以追溯。

---

## 常见错误与边界认知

1. **Event 命名太随意**
   - 错误：`class A extends Event {}`、`class DoIt extends Event {}`
   - 后果：代码可读性差，团队协作时别人完全看不懂这个事件是干嘛的
   - 正确：`class UserProfileSaveButtonPressed extends UserEvent {}`

2. **在 EventHandler 里做耗时操作不设置 loading 状态**
   - 错误：`_onSubmit` 里直接 `await api.call()`，不 emit loading
   - 后果：UI 卡住，用户疯狂点击按钮，触发重复请求
   - 正确：emit `isLoading: true` → await → emit `isLoading: false`

3. **混淆 `onChange` 和 `onTransition`**
   - 错误：在 `onChange` 里试图读取 `transition.event`
   - 后果：编译错误，`Change` 里没有 `event` 字段
   - 正确：需要事件信息时用 `onTransition`，只需要状态结果时用 `onChange`

4. **EventHandler 里捕获了所有异常但不处理**
   - 错误：`try { ... } catch (e) { print(e); }`
   - 后果：异常被吞掉，UI 永远卡在 loading 态，用户不知道发生了什么
   - 正确：捕获异常后 emit 错误状态，让 UI 展示错误信息和重试按钮

5. **用同一个 Bloc 处理完全不相关的业务**
   - 错误：一个 `UserBloc` 既管登录、又管资料修改、又管密码重置
   - 后果：状态类膨胀到几十字段，`copyWith` 参数长到吓人
   - 正确：按业务边界拆分 `LoginBloc`、`ProfileBloc`、`PasswordBloc`

---

## 最佳实践 checklist

- [ ] Event 命名采用 `名词 + 动词过去式` 格式，如 `LoginButtonPressed`
- [ ] Event 类继承 `Equatable`，`props` 包含所有字段
- [ ] 使用新版 `on<Event>` API，不再写 `mapEventToState`
- [ ] 每个 Event 对应一个独立的处理函数，不挤在一个大函数里
- [ ] 所有状态变更通过 `emit` 完成，不在 Bloc 里直接修改状态对象
- [ ] 异步操作前后分别 emit loading 和 result 状态
- [ ] 用 `BlocObserver` 做全局日志和埋点，不在业务代码里写 print
- [ ] 副作用（导航、弹窗）放在 `listener` 里，配合 `listenWhen` 过滤
- [ ] 复杂表单用 `Map<String, String?>` 存储字段级错误，避免一个错误覆盖全部
- [ ] 跨步骤/跨字段校验在 EventHandler 里统一处理，不在 UI 里分散判断
- [ ] 最终提交前做全量校验，防止用户绕过前端步骤校验
