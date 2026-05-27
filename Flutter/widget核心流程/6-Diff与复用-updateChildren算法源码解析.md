# Diff 与复用 —— updateChildren 算法源码解析

## 先说结论

Flutter 的列表 diff 不是 React Fiber 的链表遍历，而是一场**"双指针贪心算法"**：先从头尾两端"对暗号"，能对上就直接复用；对不上的中间部分再用 `Key` 做"点名册"查找。这套算法的复杂度接近 O(N)，且不需要额外的哈希表遍历全部元素，是工程实践与性能的高度平衡。

## 生活类比：新旧团队的人员重组

假设公司重组，新老两个团队要对人员安排：

1. **先对队首**：老团队第一个是小王，新团队第一个也是小王 → 原地不动。
2. **再对队尾**：老团队最后一个是小李，新团队最后一个也是小李 → 原地不动。
3. **中间乱了**：老团队中间有老张、老赵、老孙，新团队中间要老赵、老张、新招的小刘。
4. **点名册上场**：把老员工按工号（Key）建一张表，新员工按顺序查表找人，找到就调到对应位置，找不到就招新人。
5. **清理冗余**：点名册上没被点到的老员工，办理离职（deactivate）。

## 核心原理：updateChild 与 updateChildren

### 单节点：updateChild

`updateChild` 是 diff 的"原子操作"，负责**一个**旧 Element 和**一个**新 Widget 的匹配：

```dart
// framework.dart（核心判定逻辑）
Element? updateChild(Element? child, Widget? newWidget, Object? slot) {
  if (newWidget == null) {
    // 新 Widget 为空，销毁旧 Element
    if (child != null) deactivateChild(child);
    return null;
  }
  if (child != null) {
    // 核心判定：类型和 Key 都相同，就复用
    if (child.widget == newWidget) return child; // 极端情况：同一个 Widget 实例
    if (Widget.canUpdate(child.widget, newWidget)) {
      child.update(newWidget); // 复用 Element，更新 Widget 引用
      return child;
    }
    // 对不上，销毁旧的，创建新的
    deactivateChild(child);
  }
  return inflateWidget(newWidget, slot); // 创建全新 Element
}
```

`Widget.canUpdate()` 的判定极简，却也极关键：

```dart
static bool canUpdate(Widget oldWidget, Widget newWidget) {
  return oldWidget.runtimeType == newWidget.runtimeType
      && oldWidget.key == newWidget.key;
}
```

**注意**：这里只比较 `runtimeType`，不是 `==`。所以两个 `Text` 实例，只要 Key 一样，就认为是同类可复用，内容不同走 `update()` 即可。

### 多节点：updateChildren

列表 diff 的复杂度来自"多对多"。Flutter 的 `updateChildren` 用了一套经典的双指针策略：

```dart
// framework.dart（极度精简，保留核心逻辑）
List<Element> updateChildren(
  List<Element> oldChildren,
  List<Widget> newWidgets,
) {
  // 双指针初始化
  int newChildrenTop = 0;
  int oldChildrenTop = 0;
  int newChildrenBottom = newWidgets.length - 1;
  int oldChildrenBottom = oldChildren.length - 1;

  final List<Element> newChildren = <Element>[];

  // === 阶段 1：从头扫描，能对上就复用 ===
  while ((oldChildrenTop <= oldChildrenBottom) &&
         (newChildrenTop <= newChildrenBottom)) {
    final Element oldChild = oldChildren[oldChildrenTop];
    final Widget newWidget = newWidgets[newChildrenTop];
    if (!Widget.canUpdate(oldChild.widget, newWidget)) break;
    newChildren.add(updateChild(oldChild, newWidget, null)!);
    oldChildrenTop++;
    newChildrenTop++;
  }

  // === 阶段 2：从尾扫描，能对上就复用 ===
  while ((oldChildrenTop <= oldChildrenBottom) &&
         (newChildrenTop <= newChildrenBottom)) {
    final Element oldChild = oldChildren[oldChildrenBottom];
    final Widget newWidget = newWidgets[newChildrenBottom];
    if (!Widget.canUpdate(oldChild.widget, newWidget)) break;
    // 先不急着放，尾部匹配的结果最后倒序插入
    oldChildrenBottom--;
    newChildrenBottom--;
  }

  // === 阶段 3：中间部分建立"点名册" ===
  // 把剩余的旧 Element 按 Key 放入 Map，ValueKey / ObjectKey / GlobalKey 都能当索引
  final Map<Key, Element> oldKeyedChildren = <Key, Element>{};
  while (oldChildrenTop <= oldChildrenBottom) {
    final Element oldChild = oldChildren[oldChildrenTop];
    if (oldChild.widget.key != null) {
      oldKeyedChildren[oldChild.widget.key!] = oldChild;
    } else {
      // 没有 Key 的旧节点，没人认领，直接销毁
      deactivateChild(oldChild);
    }
    oldChildrenTop++;
  }

  // === 阶段 4：按新列表顺序，查表找人 ===
  while (newChildrenTop <= newChildrenBottom) {
    final Widget newWidget = newWidgets[newChildrenTop];
    Element? oldChild;
    if (newWidget.key != null) {
      oldChild = oldKeyedChildren.remove(newWidget.key);
      // 如果找到了，可能还需要从旧位置"移动"到新位置
      if (oldChild != null) {
        // 先更新位置信息（slot），再 update
        // 这里的 slot 在真实源码中更复杂，原理是更新 parentData
      }
    }
    // 找到了就 update，找不到就 inflateWidget
    newChildren.add(updateChild(oldChild, newWidget, null)!);
    newChildrenTop++;
  }

  // === 阶段 5：清理点名册上剩余的人 ===
  for (final Element element in oldKeyedChildren.values) {
    deactivateChild(element);
  }

  return newChildren;
}
```

## 流程图：双指针 diff

```mermaid
graph TD
    A[新列表 + 旧列表] -->|头部指针| B{canUpdate?}
    B -->|Yes| C[复用 Element
更新位置]
    B -->|No| D[停止头部扫描]
    C --> B
    D -->|尾部指针| E{canUpdate?}
    E -->|Yes| F[复用 Element
暂存结果]
    E -->|No| G[停止尾部扫描]
    F --> E
    G --> H[中间旧节点建 Key 映射表]
    H --> I[按新列表顺序遍历]
    I -->|Key 匹配| J[从 Map 取出复用]
    I -->|Key 不存在| K[inflateWidget 新建]
    J --> L[加入新 children]
    K --> L
    H --> M[无 Key 的旧节点直接销毁]
    L --> N[Map 剩余节点全部销毁]

```

## Key 的实战策略

| Key 类型 | 适用场景 | 注意点 |
|---------|---------|--------|
| `ValueKey<T>` | 列表项有唯一业务 ID（如用户 ID、订单号） | T 要正确实现 `==` 和 `hashCode` |
| `ObjectKey` | 用对象实例本身做标识 | 对象引用变化会导致不复用 |
| `UniqueKey` | 强制不复用，每次都新建 | 用在需要强制刷新的场景，列表中慎用 |
| `GlobalKey` | 跨树复用、保状态、获取 RenderObject | 全局唯一，滥用会导致 Element 无法释放 |

### 一个经典的列表错位实验

```dart
class _KeyDemoState extends State<KeyDemo> {
  List<String> items = ['A', 'B', 'C'];

  void _shuffle() {
    setState(() {
      items.shuffle();
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        ElevatedButton(onPressed: _shuffle, child: Text('打乱')),
        // 实验 1：不带 Key，State 会错位！
        ...items.map((e) => StatefulItem(text: e)),
        // 实验 2：带 ValueKey，State 会跟随 Widget！
        // ...items.map((e) => StatefulItem(key: ValueKey(e), text: e)),
      ],
    );
  }
}

class StatefulItem extends StatefulWidget {
  final String text;
  const StatefulItem({super.key, required this.text});

  @override
  State<StatefulItem> createState() => _StatefulItemState();
}

class _StatefulItemState extends State<StatefulItem> {
  late Color color = Colors.primaries[widget.text.codeUnitAt(0) % Colors.primaries.length];

  @override
  Widget build(BuildContext context) {
    return Container(
      color: color,
      padding: EdgeInsets.all(16),
      child: Text(widget.text, style: TextStyle(color: Colors.white)),
    );
  }
}
```

**现象**：
- **不带 Key**：打乱后，颜色留在原来的位置，文字跟着跑。因为 Element 按位置复用，旧的 State 没动。
- **带 `ValueKey`**：打乱后，颜色和文字一起移动。因为 `updateChildren` 通过 Key 找到了对应的旧 Element，实现了**状态跟随 Widget**。

## GlobalKey 的跨树复用原理

`GlobalKey` 不只是"全局查找"，它还支持**跨树复用 Element**：

```dart
// 老树上持有 GlobalKey 的 Element 被移除时
element.deactivate(); // 进入 Inactive 状态，但不销毁

// 新树上出现相同 GlobalKey 的 Widget 时
element.activate(newParent, newSlot); // 从 Inactive 激活，挂到新树上
```

这意味着 `GlobalKey` 能让一个 StatefulWidget 的 State 在完全不同的位置（甚至不同路由）间"搬家"而不丢失。

**代价**：`GlobalKey` 会在 `BuildOwner` 的 `_globalKeyRegistry` 中注册，生命周期与 App 一致。如果滥用（比如动态生成大量 GlobalKey），会造成内存泄漏。

## 边界认知

- **为什么不用最长公共子序列（LCS）？** LCS 是 O(N²)，列表长时太慢。Flutter 的场景假设"大部分列表操作是增删和尾部变化"，双指针贪心在真实业务中表现足够好。
- **中间部分如果没有 Key 会怎样？** 所有无 Key 的旧节点会被直接销毁，无 Key 的新节点会新建 Element。性能代价大，且 State 一定丢失。
- **`const Widget` 能替代 Key 吗？** 不能。`const` 解决的是"同一个 Widget 实例复用"问题，而 Key 解决的是"不同实例但逻辑同一性"的复用问题。两者互补。

## 小结

- diff 的核心是 `canUpdate(runtimeType + key)`。
- `updateChildren` 采用**双指针贪心**：头尾匹配 → 中间 Key 映射 → 查表复用。
- 列表必须加 Key，否则按位置复用会导致状态错位。
- `GlobalKey` 支持跨树复用，但滥用会内存泄漏。

diff 算法决定了 Element 的生死与去留，而这些 Element 的**生命周期状态**（mount、activate、deactivate、unmount）才是三棵树真正开始协作的时刻。下一篇，我们深入 Element 的生命周期。
