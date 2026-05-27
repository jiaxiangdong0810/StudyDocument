# 重建的真相 —— BuildOwner 与帧调度

## 先说结论

`setState` 只是发了一张**"加班申请单"**，真正决定"什么时候开工、按什么顺序开工"的是 `BuildOwner`。它手里攥着一份 `dirtyElements` 名单，等到屏幕刷新信号（vsync）一来，才按"从深到浅"的顺序批量重建。一帧内哪怕你调了 100 次 `setState`，也只会重建一次。

## 生活类比：调度室的排班逻辑

想象你是一家装修公司的项目经理：

- 客户白天随时打电话改需求（`setState`）
- 你不会接到一个电话就派工人去现场，而是记在一张**待处理清单**上（`dirtyElements`）
- 每天晚上统一排班，按**楼层从深到浅**派单（`buildScope` 按 `depth` 排序）
- 第二天早上工人统一开工（`drawFrame` 帧信号）

如果客户一天打了 10 个电话，你不会派 10 趟工人，而是合并成一次统一施工。

## 核心原理：BuildOwner 的调度机制

### 第一步：markNeedsBuild —— 加入脏列表

当你调用 `setState` 时，最终走到 `Element.markNeedsBuild()`：

```dart
// framework.dart（精简核心逻辑）
void markNeedsBuild() {
  // 如果已经标记过了，直接返回，避免重复入队
  if (_dirty) return;
  _dirty = true;
  // 把自己注册到 BuildOwner 的脏列表里
  owner!._dirtyElements.add(this);
  // 请求下一帧，确保调度器会触发 drawFrame
  owner!.scheduleBuildFor(this);
}
```

**关键点**：`_dirty` 布尔值是一个"闸门"，防止同一帧内多次 `setState` 导致同一个 Element 重复入队。

### 第二步：BuildOwner 的结构 —— 脏列表与注册表

```dart
class BuildOwner {
  // 当前帧所有需要重建的 Element
  final List<Element> _dirtyElements = <Element>[];

  // GlobalKey 的注册表，用于跨树查找 Element
  final Map<GlobalKey, Element> _globalKeyRegistry = <GlobalKey, Element>{};

  void scheduleBuildFor(Element element) {
    // 请求调度一帧（如果还没请求的话）
    // 最终走到 SchedulerBinding.scheduleFrame()
  }
}
```

`BuildOwner` 是整个 Widget 树的"大管家"：
- 管重建调度（`_dirtyElements`）
- 管 GlobalKey 的跨树寻人（`_globalKeyRegistry`）
- 管焦点（FocusManager，暂不展开）

### 第三步：buildScope —— 按深度排序，逐个重建

帧信号到来时，`WidgetsBinding.drawFrame()` 调用 `buildOwner.buildScope()`：

```dart
// framework.dart（核心逻辑，极度精简）
void buildScope(Element context, [VoidCallback? callback]) {
  // 1. 先按深度排序（子节点深，父节点浅）
  _dirtyElements.sort((Element a, Element b) => a.depth - b.depth);

  // 2. 逐个重建
  for (int i = 0; i < _dirtyElements.length; i++) {
    final Element element = _dirtyElements[i];
    if (element._dirty) {
      // 调用 performRebuild()
      // StatefulElement 会触发 State.build()
      element.rebuild();
    }
  }

  // 3. 清空脏列表
  _dirtyElements.clear();
}
```

**为什么要按 `depth` 排序？**

因为父节点重建时，可能会重新 `build()` 出新的子 Widget。如果先重建父节点，父节点的 `build()` 产生的脏子节点会被**追加到 `_dirtyElements` 列表尾部**。由于列表已经按深度排好序，这些新追加的子节点深度一定大于当前索引，自然会在后面被处理。

如果反过来先处理子节点，子节点重建完后父节点又重建，可能导致子节点的重建成果被父节点新 `build()` 出的 Widget 覆盖，做了无用功。

### 第四步：performRebuild —— 真正生成新 Widget

对于 `StatefulElement` 来说，`rebuild()` 最终会调用：

```dart
// framework.dart
void performRebuild() {
  // 先清脏标记
  _dirty = false;
  // 执行 State.build()，生成新的 Widget
  final Widget built = state.build(this);
  // 拿着新 Widget 去和旧的孩子做 diff
  _child = updateChild(_child, built, slot);
}
```

这里有三棵树协作的核心：`build()` 产生新 Widget（蓝图），`updateChild()` 决定 Element 是复用还是重建（详见第 6 篇）。

## 状态流转图

```mermaid
graph TD
    A[用户点击] -->|setState| B[State 修改数据]
    B -->|markNeedsBuild| C{Element._dirty?}
    C -->|已标记| D[直接返回]
    C -->|未标记| E[Element._dirty = true]
    E -->|add| F[BuildOwner._dirtyElements]
    F -->|scheduleFrame| G[等待 vsync]
    G -->|drawFrame| H[BuildOwner.buildScope]
    H -->|sort by depth| I[performRebuild]
    I -->|build| J[新 Widget]
    J -->|updateChild| K[三棵树协作]
    K --> L[布局与绘制]


```

## 实战验证：观察 dirtyElements 的调度

你可以通过一个小实验验证"批量重建"：

```dart
class _BatchRebuildDemoState extends State<BatchRebuildDemo> {
  int _counter = 0;

  void _increment() {
    // 连续调用 3 次 setState
    setState(() => _counter++);
    setState(() => _counter++);
    setState(() => _counter++);
    // 最终结果只会 +3，但 build 只会执行 1 次（同一帧内）
  }

  @override
  Widget build(BuildContext context) {
    print('build 执行了，counter=$_counter');
    return Text('$_counter');
  }
}
```

控制台只会打印一次 `build 执行了`，证明三次 `setState` 被合并为一次 `buildScope`。

## 边界认知

- **Frame vs Build**：不是每次 `setState` 都对应一帧。如果两帧之间多次调用，合并为一次重建。
- **BuildOwner 不等于 PipelineOwner**：`BuildOwner` 只管 Widget → Element 的重建；`PipelineOwner` 管 RenderObject 的布局与绘制。两者在 `drawFrame()` 中先后执行，互不干扰。
- **`buildScope` 的 callback 参数**：如果你调用 `BuildOwner.buildScope(context, () { ... })`，这个 callback 会在重建**之前**执行，常用于强制让 InheritedWidget 先更新。

## 小结

- `setState` 只做两件事：改数据 + `markNeedsBuild()`。
- `BuildOwner` 是重建的"调度室"，负责收集、排序、批量执行重建。
- 按 `depth` 排序是性能关键：确保父节点重建产生的新脏子节点能被后续处理。
- 重建完成后，才进入 `PipelineOwner` 的布局与绘制阶段。

理解了调度室的工作逻辑，下一步我们来拆解调度室里最核心的算法 —— **diff 与复用**。
