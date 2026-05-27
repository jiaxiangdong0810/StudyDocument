# 自定义 RenderObject 实战 —— 从蓝图到实体房间

## 先下结论

当你发现 `Column`、`Wrap`、`GridView` 甚至 `CustomPaint` 都无法表达某种空间关系时，**自定义 RenderObject 是你最后的、也是最精确的武器**。它不需要反射、不需要黑魔法，本质上是向 Flutter 框架注册一套你自己的"砌墙规则"：告诉子节点"你可以长多宽"，子节点告诉你"我实际占了多少地"，最后由你决定"每块砖贴在哪里"。

如果你只是想做"倾斜45度的卡片"或"带阴影的边框"，请用 `Transform` 或 `CustomPaint`；只有当你需要**重新决定子元素在二维空间中的排列规则**时，才值得动用 RenderObject。

---

## 原理：三棵树如何"注册"一套新布局

### 生活类比

想象你要装修一个异形客厅：

- **Widget（设计蓝图）**：你画了一张草图，说"这里要做一个弧形照片墙"。草图本身不能住人，但它可以被复印多份（Widget 是不可变的，每次重建都是一张新草图）。
- **Element（工头/项目经理）**：工头拿到草图，去现场比对。如果上次也是弧形照片墙，他就告诉瓦工"继续用原来的骨架，只换颜色"；如果上次是书架，他就拆了骨架，让瓦工重新砌。
- **RenderObject（瓦工）**：真正拿尺子量墙、拿砖块砌墙的人。瓦工只听工头的指令，不关心设计草图改了几版。

自定义 RenderObject，就是**招聘一个会特殊砌墙手艺的瓦工**，并让工头知道"这个项目必须用他"。

### 三棵树的协作链路

自定义布局不是只写一个类，而是需要 Widget、Element、RenderObject 三层配合：

```mermaid
sequenceDiagram

    participant U as 开发者
    participant W as TagsFlow(Widget)
    participant E as MultiChildRenderObjectElement
    participant R as RenderTagsFlow

    U->>W: 在 build 方法中使用 TagsFlow(children: [...])
    W->>E: 框架调用 createElement() 生成 Element
    E->>R: 框架调用 createRenderObject() 生成 RenderBox
    E->>E: mount() 将 Element 挂到 Element 树
    E->>R: attach() 将 RenderObject 挂到 Render 树
    Note over R: VSync 信号到来
    R->>R: PipelineOwner 调用 performLayout()
    loop 遍历子节点链表
        R->>R: child.layout(约束, parentUsesSize: true)
        R->>R: 记录子节点尺寸与偏移
    end
    R->>R: 确定自身 size
    R->>R: PipelineOwner 调用 paint()
    R->>R: 遍历子节点，按 offset 绘制
```

### 为什么 Element 层"似乎不见了"？

你可能发现上面的代码里我们只写了 Widget 和 RenderObject，没有写 Element。这是因为 `MultiChildRenderObjectWidget` 已经帮我们自带了一个 `MultiChildRenderObjectElement`。只要你的布局规则**不依赖 BuildContext 之外的额外状态**，就不需要自定义 Element。框架会在 `mount()` 时自动把子 Widget 递归创建成子 Element，再把子 Element 的 RenderObject 挂到你的 RenderObject 下。

这是 Flutter 设计的高明之处：**布局规则（RenderObject）与生命周期管理（Element）解耦**。

---

## 核心协议：Constraints down, Sizes up, Parent sets position

在动手写代码前，必须刻进脑子里的是 Flutter 布局协议的十六字真言：

> **Constraints down. Sizes up. Parent sets position.**

把它翻译成瓦工语言：

1. **Constraints down（约束向下传）**：瓦工师傅对徒弟说"这面墙最宽 3 米，最高 2.8 米，你在这个范围内自由发挥"。
2. **Sizes up（尺寸向上报）**：徒弟砌完后说"我用了宽 1 米、高 0.5 米"。
3. **Parent sets position（父节点定位置）**：瓦工师傅根据所有徒弟报上来的尺寸，决定"你贴东墙、他贴西墙"，并把最终位置写进 `parentData.offset`。

```mermaid
graph LR
    A[父 RenderBox<br/>performLayout] -->|1. 给出约束<br/>BoxConstraints| B[子 RenderBox<br/>layout]
    B -->|2. 汇报尺寸<br/>Size| C[父 RenderBox]
    C -->|3. 计算并写入<br/>parentData.offset| D[子 RenderBox<br/>位置确定]
```

这里有一个极易踩的坑：**如果父节点需要读取子节点的 `size`，必须在 `child.layout()` 时传入 `parentUsesSize: true`**。否则，框架会认为父节点不关心子节点尺寸，可能跳过子节点的精确测量（子节点会进入"快速路径"，直接复用旧尺寸），此时你读到的 `child.size` 可能是过时的，甚至在断言模式下直接报错。

---

## 实战：实现一个标签云（TagsFlow）

假设产品经理甩给你一张图：一排标签，从左到右依次排列，排满一行自动换行，行间距 8，标签间距 8。Flutter 自带的 `Wrap` 当然可以完成，但我们要**从零写一个 RenderObject**，以此展示完整链路。

### 第一步：定义 Widget（设计蓝图）

```dart
import 'package:flutter/rendering.dart';
import 'package:flutter/widgets.dart';
import 'dart:math' as math;

/// 标签云 Widget：子元素从左到右流动，自动换行。
class TagsFlow extends MultiChildRenderObjectWidget {
  const TagsFlow({super.key, required super.children});

  @override
  RenderObject createRenderObject(BuildContext context) {
    return RenderTagsFlow();
  }
}
```

`MultiChildRenderObjectWidget` 是 Flutter 为"多子节点自定义布局"准备的基类。它有两个职责：
1. 在 `createRenderObject()` 中生成我们的瓦工（RenderTagsFlow）。
2. 在 `createElement()` 中生成 `MultiChildRenderObjectElement`，由它负责把 `children` 递归挂载。

### 第二步：定义 ParentData（位置便签纸）

每个子 RenderBox 在被 layout 后，需要一个地方记录"你爸爸让你站在哪儿"。这个位置信息不能存在子节点自己身上（因为子节点可能被多个父节点复用概念，虽然实际不会），Flutter 把它存在 `parentData` 里：

```dart
/// 标签云子节点的位置数据
class TagsFlowParentData extends ContainerBoxParentData<RenderBox> {
  // 继承自 ContainerBoxParentData，自带 Offset offset 字段
}
```

`ContainerBoxParentData` 已经内置了 `Offset offset`，我们直接继承即可。如果你需要额外信息（如跨行标记、缩放比例），可以在这里加字段。

### 第三步：核心 RenderBox（瓦工师傅）

```dart
class RenderTagsFlow extends RenderBox
    with
        ContainerRenderObjectMixin<RenderBox, TagsFlowParentData>,
        RenderBoxContainerDefaultsMixin<RenderBox, TagsFlowParentData> {
  @override
  void setupParentData(RenderBox child) {
    // 确保每个子节点都挂上了我们的位置便签纸
    if (child.parentData is! TagsFlowParentData) {
      child.parentData = TagsFlowParentData();
    }
  }

  @override
  void performLayout() {
    // 1. Constraints down：先看清甲方给的预算（可用空间）
    final width = constraints.maxWidth;
    var x = 0.0;      // 当前绘制光标 X
    var y = 0.0;      // 当前绘制光标 Y
    var rowHeight = 0.0;
    const gap = 8.0;  // 标签间距与行间距

    // 2. 遍历子节点链表（不是 List，是双向链表！）
    var child = firstChild;
    while (child != null) {
      // 让子节点在"宽度不限高"的松散约束下自行测量
      child.layout(BoxConstraints(maxWidth: width), parentUsesSize: true);
      final childSize = child.size;

      // 换行判断：当前行剩余空间不够，且不是行首
      if (x + childSize.width > width && x > 0) {
        x = 0;
        y += rowHeight + gap;
        rowHeight = 0;
      }

      // Parent sets position：把坐标写进子节点的"便签纸"
      (child.parentData as TagsFlowParentData).offset = Offset(x, y);

      x += childSize.width + gap;
      rowHeight = math.max(rowHeight, childSize.height);
      child = childAfter(child);
    }

    // 3. Sizes up：向父节点汇报自己总共占了多少地
    final totalHeight = y + rowHeight;
    size = constraints.constrain(Size(width, totalHeight));
  }

  @override
  void paint(PaintingContext context, Offset offset) {
    // 默认绘制：遍历每个子节点，按 parentData.offset + offset 绘制
    defaultPaint(context, offset);
  }

  @override
  bool hitTestChildren(BoxHitTestResult result, {required Offset position}) {
    return defaultHitTestChildren(result, position: position);
  }
}
```

#### 代码设计意图（注释之外的"为什么"）

- **为什么用 `ContainerRenderObjectMixin`？**
  Flutter 的 RenderObject 子节点不是 `List<RenderBox>`，而是**双向链表**（`firstChild` → `nextSibling` → ...）。这个 Mixin 帮你管理 `attach`、`detach`、`reorder` 时链表的维护，否则你手动处理指针会疯掉。

- **为什么 `performLayout` 里必须调用 `constraints.constrain(...)`？**
  这是契约。父节点给你的 `constraints` 规定了你的最小/最大宽高，你汇报的 `size` 必须落在这个范围内。`constrain()` 就是做裁剪的，防止你"超标用地"。

- **`defaultPaint` 做了什么？**
  它会遍历子节点链表，取出每个 `child.parentData.offset`，加上传入的 `offset`（通常来自父节点的坐标系偏移），然后调用 `context.paintChild(child, childOffset)`。如果你需要给子节点加旋转、裁剪，就得自己重写 `paint`，逐个 `paintChild`。

### 第四步：使用示例

```dart
class TagsDemo extends StatelessWidget {
  const TagsDemo({super.key});

  @override
  Widget build(BuildContext context) {
    final tags = ['Flutter', 'Dart 3', 'RenderObject', '性能优化', 'Impeller'];

    return Scaffold(
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: TagsFlow(
          children: tags.map((t) {
            return Container(
              padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
              decoration: BoxDecoration(
                color: Colors.blue.shade100,
                borderRadius: BorderRadius.circular(16),
              ),
              child: Text(t),
            );
          }).toList(),
        ),
      ),
    );
  }
}
```

---

## 进阶：让布局支持 Relayout Boundary

上面的代码在功能上已经完整，但在性能上还可以更专家一点。

Flutter 框架会自动为你的 RenderBox 建立 **Relayout Boundary（重布局边界）**。它的触发条件是：当父节点传给你的 `constraints` 发生变化时，如果你的 `size` 不依赖于子节点的尺寸（或者子节点尺寸不影响你向外报的尺寸），框架就可以裁剪 layout 的传播范围。

在我们的 `TagsFlow` 中，父节点给的 `maxWidth` 会直接影响所有子节点的换行位置，进而影响总高度。因此**这个 RenderBox 天然就不是 Relayout Boundary** —— 这是正确的，不需要强行修改。但你需要知道这个概念，以便在设计更复杂的嵌套布局时，有意识地通过 `SizedBox` 或 `ConstrainedBox` 给子树加边界，防止一个叶子节点的 `setState` 引发整棵树的 layout。

---

## 常见错误与边界认知

| 错误现象 | 根因 | 修正 |
|---------|------|------|
| `type 'ParentData' is not a subtype of 'TagsFlowParentData'` | 忘记重写 `setupParentData` | 在 RenderBox 中重写，给子节点挂载正确的 ParentData |
| `child.size` 读到 0 或旧值 | `child.layout()` 时传了 `parentUsesSize: false` | 父节点依赖子节点尺寸时，必须传 `true` |
| Layout Overflow 报错 | 自身 `size` 超过了 `constraints.maxWidth/Height` | 用 `constraints.constrain()` 裁剪 |
| 子节点不响应点击 | 没重写 `hitTestChildren` | 复用 `defaultHitTestChildren` 或自己遍历算偏移 |
| 旋转/缩放子节点后位置错乱 | 只在 `paint` 里做变换，没在 `performLayout` 里处理 | `paint` 的变换只影响视觉，不影响命中测试和布局 |

---

## 什么时候不该用 RenderObject？

专家的标志不是"什么武器都用"，而是"知道什么时候不用"。

| 需求 | 推荐方案 | 原因 |
|------|---------|------|
| 子元素规则排列（行列、网格） | `Column`、`Row`、`GridView` | 成熟、已优化、语义清晰 |
| 子元素需要重叠或层叠 | `Stack` + `Positioned` | 无需重复发明轮子 |
| 只是画一个特殊图形（饼图、仪表盘） | `CustomPaint` + `CustomPainter` | 只需接管绘制，无需接管布局 |
| 需要根据子节点尺寸做简单决定 | `LayoutBuilder` | 在 Widget 层解决，代码量更少 |
| 完全自定义的空间分配算法 | **RenderObject** | 这是唯一选择 |

---

## 下章预告

自定义 RenderObject 写完后，怎么知道它跑得快不快？下一章我们进入 **DevTools 性能剖析与 Timeline 解读**，学习如何从帧级别识别 Layout、Paint、Raster 的耗时瓶颈，以及 `RepaintBoundary` 和 `LayoutBuilder` 的合理使用边界。
