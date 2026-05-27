# Widget 树 —— 为什么它只是一张"设计蓝图"

## 先说结论

Widget 不是手机屏幕上那个看得见摸得着的按钮或文字。它是一份**轻到可以随便丢弃的"配置说明书"**。Flutter 的高性能秘诀，恰恰在于它把"画什么"和"怎么画"彻底解耦：Widget 只负责说"我要一个蓝色按钮"，真正测量尺寸、分配位置、调用 GPU 绘制的是 RenderObject。

## 生活类比：建筑蓝图

想象你要盖一栋楼：

- **Widget** = 建筑蓝图。轻、薄、纸质，设计师可以随意修改、复印、丢弃，但它本身不能住人。
- **Element** = 钢筋骨架。它是蓝图的"现场实例"，有记忆（StatefulElement 里存着 State）、有生命周期（挂载、更新、卸载）。
- **RenderObject** = 实体房间。它有真实的长宽高（Size），有在地球上的经纬度（Offset），你走进去能摸到墙。

Flutter 的聪明之处：每次需求变更（`setState`），设计师直接扔掉旧蓝图、拿出新蓝图（创建新的 Widget 对象），但施工队不会拆了整栋楼重建——他们对比新旧蓝图，只调整需要改的地方。

## 核心原理：轻量与不可变

### 1. `@immutable` 的约束

Widget 类被标记为 `@immutable`，这意味着它的所有字段都必须是 `final`。一旦创建，内容不可更改。

```dart
// framework.dart 中 Widget 的核心定义（精简版）
@immutable
abstract class Widget {
  const Widget({ this.key });
  final Key? key;

  // 核心职责：知道自己该创建哪种 Element
  @factory
  Element createElement();

  // 判断新旧 Widget 是否"足够像"以复用 Element
  static bool canUpdate(Widget oldWidget, Widget newWidget) {
    return oldWidget.runtimeType == newWidget.runtimeType
        && oldWidget.key == newWidget.key;
  }
}
```

代码很短，但藏着两个最重要的设计哲学：

- `createElement()`：Widget 是"工厂"，只负责生产对应的 Element，自己不参与渲染。
- `canUpdate()`：对比两份蓝图是否"同类同标识"。如果是，Flutter 会直接让旧 Element 拿着新 Widget 的配置去更新，而不是销毁重建。

### 2. 为什么"轻"如此重要？

在命令式 UI 框架（如 Android View / iOS UIView）中，一个 View 对象往往同时承担三份工作：存储配置、保存状态、直接操作 GPU。这使得 View 很"重"，创建和销毁成本极高。

Flutter 的做法是职能分离：

| 角色 | 重量 | 职责 | 更新策略 |
|------|------|------|----------|
| Widget | 极轻 | 描述配置 | 每次状态变更直接重建（扔掉旧的） |
| Element | 中等 | 状态管理与生命周期 | 尽量复用，必要时销毁 |
| RenderObject | 最重 | 布局、绘制、命中测试 | 能不改就不改 |

因为 Widget 极轻，创建成本≈分配内存+赋值几个 `final` 字段。帧率 60fps 下每帧重建几百个 Widget 也毫无压力。

## 实战验证：Widget 真的被"扔掉"了吗？

下面的代码证明：每次 `setState` 后，`Text` Widget 是一个全新的对象，但 `BuildContext`（即 Element）始终不变。

```dart
class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key});

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  int _counter = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: _CounterText(count: _counter),
      ),
      floatingActionButton: FloatingActionButton(
        // 点击触发重建，但注意 FloatingActionButton 本身是 const，不会被重建
        onPressed: () => setState(() => _counter++),
        child: const Icon(Icons.add),
      ),
    );
  }
}

class _CounterText extends StatelessWidget {
  const _CounterText({required this.count});
  final int count;

  @override
  Widget build(BuildContext context) {
    // 每次 setState，这里打印的 hashCode 都会变，证明 Widget 是全新的
    print('Widget hashCode: $hashCode');
    // 但 context 的 hashCode 永远不变，证明 Element 被复用了
    print('Element hashCode: ${context.hashCode}');
    return Text('点击次数: $count');
  }
}
```

**运行后点击按钮的日志：**

```
flutter: Widget hashCode: 123456789   // 第一次 build
flutter: Element hashCode: 987654321
flutter: Widget hashCode: 234567890   // 点击后，全新的 Widget 对象
flutter: Element hashCode: 987654321  // Element 没变！
```

这就是"扔蓝图、保骨架"的完美体现。旧 Widget 被 GC 回收，但 Element 稳如泰山。

## 三棵树的第一层对应关系

当你写下 `runApp(MyApp())` 时，Flutter 内部发生了如下映射：

```mermaid

graph TD

    A[MyApp Widget] -->|createElement| B[MyApp Element]
    B -->|mount| C[RenderView RenderObject]

    D[Scaffold Widget] -->|createElement| E[Scaffold Element]
    E -->|通过子节点间接持有| F[RenderObject?]

```

注意：`Scaffold` 作为一个组合型 Widget，它本身不直接对应一个 RenderObject，而是通过其子节点（如 `AppBar`、`Body`）间接影响 RenderObject 树。这印证了 Widget 的"声明式"本质——它只是描述结构，不直接持有渲染实体。

## 常见误区

**误区 1：在 Widget 里定义可变变量**

```dart
// ❌ 错误：Widget 必须是 immutable
class BadWidget extends StatelessWidget {
  String text = '初始值'; // 运行时不会报错，但违背设计契约

  @override
  Widget build(BuildContext context) => Text(text);
}
```

正确做法：可变状态应放在 `State` 类里，或交给状态管理方案。

**误区 2：害怕 build 方法执行太多次**

很多新手试图用复杂的缓存逻辑去阻止 Widget 重建。实际上，**重建 Widget 几乎是 Flutter 里最便宜的操作**。真正需要保护的是 Element 和 RenderObject 的频繁销毁重建。下一章你会看到，Element 的复用机制 `canUpdate` 正是为此而生。

## 小结

- Widget 是**不可变的配置说明书**，不是 UI 实体。
- 每次状态更新，Flutter 会创建全新的 Widget 树，但通过 `canUpdate()` 尽可能复用旧的 Element 树。
- 因为 Widget 极轻，"频繁重建"不是性能瓶颈；真正昂贵的是 RenderObject 的布局与绘制。
- 理解这一点，你就迈出了从"写 Flutter"到"懂 Flutter"的第一步。

下一章，我们将进入 Element 树——那根承载着所有记忆与生命的"钢筋骨架"。
