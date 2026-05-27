# setState 全链路 —— 从用户点击到 GPU 刷新

## 先说结论

`setState` 不是魔法，它只是一张**"开工通知单"**。从用户点击到屏幕刷新，Flutter 会经历"标记脏节点 → 批量重建 Widget → diff 复用 Element → 重新布局 → 重新绘制 → 生成 Layer → GPU 光栅化"六个阶段。理解这条流水线，你就能解释 90% 的 Flutter 性能问题。

## 生活类比：装修公司的调度流程

想象你家要局部翻新：

1. 你打电话说"厨房墙漆换个颜色"（`setState`）
2. 项目经理记下来，但没立刻派人（`markNeedsBuild`，加入 dirty 列表）
3. 第二天早上统一派单（`BuildOwner` / `drawFrame` 帧信号到来）
4. 设计师根据新要求画新蓝图（`build` 新 Widget）
5. 项目经理对比新旧蓝图，发现只有厨房变了（`updateChild` + `canUpdate`）
6. 瓦工重新量厨房尺寸（`performLayout`）
7. 油漆工重新刷漆（`paint`）
8. 监理拍照确认，发给业主（Layer Tree 提交给 GPU）

## 核心原理：全链路拆解

### 阶段一：触发（setState → markNeedsBuild）

```dart
// framework.dart（精简）
void setState(VoidCallback fn) {
  final Object? result = fn() as dynamic;
  // 标记当前 Element 为脏，等待下一帧重建
  _element!.markNeedsBuild();
}
```

关键点：`setState` 本身不刷新屏幕。它只是告诉 Flutter"我这棵子树可能变了"，然后立刻返回。

### 阶段二：收集（BuildOwner）

Element 被标记后，不会立即重建，而是注册到 `BuildOwner` 的 `dirtyElements` 列表。这是**批量优化**的核心——如果你在一帧内调用了 10 次 `setState`，不会触发 10 次重建，只会被收集一次。

### 阶段三：帧信号（drawFrame）

屏幕刷新信号（vsync）到来，`WidgetsBinding.handleDrawFrame()` 被调用：

```dart
void drawFrame() {
  buildOwner!.buildScope(renderViewElement!); // 阶段四：重建 Widget
  pipelineOwner.flushLayout();               // 阶段五：布局
  pipelineOwner.flushCompositingBits();      // 更新重绘边界标记
  pipelineOwner.flushPaint();                // 阶段六：绘制
  renderView.compositeFrame();               // 阶段六：提交 GPU
}
```

这段代码是 Flutter 渲染的**总控制台**，六个阶段的后四个都在这里面。

### 阶段四：重建与 Diff（buildScope → updateChild）

`buildScope` 遍历所有 dirty Element，调用 `performRebuild()`：

- `ComponentElement`（Stateless/Stateful）会执行 `build()` 生成新 Widget。
- 然后调用 `updateChild(oldChild, newWidget)`：
  - `canUpdate` == true → `child.update(newWidget)` → **复用 Element**，仅替换 widget 引用。
  - `canUpdate` == false → `deactivateChild` → **销毁旧树**，按新 Widget 创建全新 Element 和 RenderObject。

```mermaid

graph TD
    A[setState] -->|markNeedsBuild| B[BuildOwner dirtyElements]
    B -->|vsync| C[drawFrame]
    C -->|buildScope| D[performRebuild]
    D -->|build| E[新 Widget]
    E -->|updateChild| F{canUpdate?}
    F -->|Yes| G[复用 Element
更新 widget 引用]
    F -->|No| H[销毁旧 Element
创建新 Element]
    H -->|mount| I[新 RenderObject]
    G -->|markNeedsLayout| J[PipelineOwner]
    I -->|markNeedsLayout| J

   
```

### 阶段五：布局（flushLayout）

如果新 Widget 导致尺寸需求变化，Element 会调用 `RenderObject.markNeedsLayout()`。

`PipelineOwner.flushLayout()` 时：

- 按树深度排序（子节点先，父节点后）。
- 执行 `performLayout()`。
- 严格遵循 **Constraints down, Sizes up, Parent sets position**。

```mermaid
graph LR
    A[父 RenderObject] -->|1. constraints| B[子 RenderObject]
    B -->|2. size| A
    A -->|3. offset| B
```

### 阶段六：绘制与提交（flushPaint → compositeFrame）

`flushPaint()` 执行所有 dirty RenderObject 的 `paint()` 方法，生成绘制指令（DisplayList / SkPicture）。

`renderView.compositeFrame()` 把 Layer Tree 提交给 GPU 进行光栅化（Rasterization），最终变成屏幕上的像素。

## 全链路时序图

```mermaid
sequenceDiagram
    participant U as 用户
    participant S as State
    participant E as Element
    participant BO as BuildOwner
    participant W as Widget
    participant RO as RenderObject
    participant PO as PipelineOwner
    participant GPU as GPU

    U->>S: 点击按钮
    S->>S: 执行 setState(fn)
    S->>E: markNeedsBuild()
    E->>BO: 加入 dirtyElements 队列

    Note over BO: 等待 vsync 帧信号

    BO->>E: buildScope(): performRebuild()
    E->>W: build() 生成新 Widget
    E->>E: updateChild(old, new)

    alt canUpdate == true
        E->>E: 复用 Element，更新 widget 引用
    else canUpdate == false
        E->>E: 销毁旧 Element / RenderObject
        E->>E: inflateWidget() 创建新 Element
        E->>RO: 挂载新 RenderObject
    end

    E->>RO: 若结构变化，markNeedsLayout()
    RO->>PO: 加入 _nodesNeedingLayout

    PO->>RO: flushLayout(): performLayout()
    Note right of RO: Constraints down
    Note right of RO: Sizes up

    RO->>PO: markNeedsPaint()
    PO->>RO: flushPaint(): paint()

    PO->>GPU: compositeFrame()<br/>Layer Tree → GPU 光栅化
```

## 实战验证：DevTools Timeline 对应

打开 DevTools 的 **Performance** 页，你会看到这几个彩色条块，它们正好对应上面的阶段：

| Timeline 条块 | 对应阶段 | 含义 |
|--------------|---------|------|
| **Build** | 阶段四 | `buildScope()` 执行，Widget 重建与 Element diff |
| **Layout** | 阶段五 | `flushLayout()`，计算 RenderObject 尺寸与位置 |
| **Paint** | 阶段六前半 | `flushPaint()`，生成绘制指令 |
| **Raster** | 阶段六后半 | GPU 光栅化（通常在独立线程执行） |

**排查性能问题的思路：**

- 如果 **Build** 很长 → 检查是否建了太多 Widget，或 `build` 里做了耗时计算。
- 如果 **Layout** 很长 → 检查是否触发了深层嵌套布局，或 Relayout Boundary 失效。
- 如果 **Raster** 很长 → 通常与 GPU 复杂度有关（阴影、ShaderMask、大量图元），考虑使用 `RepaintBoundary`。

## 常见误区

**误区 1：在 `setState` 后立即读取新布局**

```dart
// ❌ 错误：读取的是旧值
setState(() { _expanded = true; });
print(_key.currentContext!.size); // 还没布局完！
```

正确做法：

```dart
setState(() { _expanded = true; });
// 在帧结束后的回调里读取
WidgetsBinding.instance.addPostFrameCallback((_) {
  print(_key.currentContext!.size); // 这是准确的
});
```

**误区 2：在 `build` 里做耗时操作**

`build` 方法在每一帧都可能执行。如果在里面做网络请求、文件 IO 或复杂计算，会直接阻塞 UI 线程，导致掉帧。

```dart
// ❌ 错误：阻塞 UI 线程
@override
Widget build(BuildContext context) {
  final data = http.get(...); // 同步网络请求！
  return Text(data);
}
```

正确做法：把数据获取放到 `initState`、FutureBuilder 或状态管理层。

**误区 3：以为 `setState` 会重建整个应用**

`setState` 只标记**当前 Element 的子树**为脏。Flutter 会尽量局部重建。但如果父节点重建，子节点默认也会走 `build`（除非子节点是 `const` 或用了 `RepaintBoundary` 等优化手段）。

## 小结

- `setState` 只是触发器，真正的刷新是**帧调度驱动**的。
- 全链路六个阶段：**标记 → 收集 → 重建/Diff → 布局 → 绘制 → GPU**。
- `BuildOwner` 管 Widget/Element 的重建，`PipelineOwner` 管 RenderObject 的布局与绘制，两者在 `drawFrame` 中先后执行。
- 性能优化的核心原则：**减少 dirty 范围、减少 Layout 范围、减少 Paint 范围**。

走到这里，你已经完整理解了三棵树的协作机制。接下来，我们将进入专家级的深度内容——**自定义 RenderObject**，亲手写一个从布局到绘制完全自己掌控的组件。
