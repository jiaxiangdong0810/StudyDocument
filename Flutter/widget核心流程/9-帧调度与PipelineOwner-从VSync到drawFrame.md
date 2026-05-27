# 帧调度与 PipelineOwner —— 从 VSync 到 drawFrame

## 先说结论

Flutter 的渲染不是"说改就改"的即时反应，而是由屏幕的垂直同步信号（VSync）驱动的**批量流水线作业**。`PipelineOwner` 是这条流水线的"车间主任"，负责在每一帧的极短时间内（16.67ms@60Hz），按严格顺序调度 **Layout → Paint → Composite** 三大工序。任何 setState、动画、手势带来的视觉变化，最终都要排队等待 VSync 信号才能进入这条流水线。

## 生活类比：汽车装配流水线与节拍器

想象一个高度自动化的汽车工厂：

1. **节拍器（VSync）**：每 16.67 毫秒（60Hz）响一次铃。铃响一次，流水线才允许往前推进一步。不允许提前，也不能滞后太多。
2. **零件清单部（BuildOwner）**：根据新的订单（`setState`）更新零件清单（重建 Widget Tree → Element Tree）。它只出图纸，不动真格。
3. **车间主任（PipelineOwner）**：铃响后，指挥三大车间按**严格顺序**作业，绝不能乱序。
   - **布局车间**（`flushLayout`）：确定每个零件的体积和在车身中的相对位置。
   - **绘制车间**（`flushPaint`）：把每个零件的外观拍照成图层（Layer）。
   - **合成车间**（`compositeFrame`）：把所有图层交给喷涂机器人（GPU）生成最终像素。
4. **喷涂机器人（GPU / Rasterizer）**：拿到图层后，把图像真正喷到屏幕上。

**核心纪律**：必须先知道零件装在哪（Layout），才能拍照（Paint）；必须先拍完照，才能合成交给机器人（Composite）。顺序颠倒，整车报废。

## 核心原理：一帧的诞生

### VSync 与 SchedulerBinding

屏幕以固定频率刷新（60Hz / 90Hz / 120Hz）。每次刷新前，系统发出 VSync 信号。Flutter 通过 `SchedulerBinding` 注册回调，在信号到来时触发 `drawFrame()`：

```dart
// scheduler_binding.dart（核心逻辑示意）
void handleBeginFrame(Duration rawTimeStamp) {
  // 1. 执行动画回调（Ticker）
  for (final ticker in _animationCallbacks) {
    ticker(elapsed);
  }
  
  // 2. 执行 transient frame callbacks（如 Scroll 的惯性滚动）
  
  // 3. 调用 handleDrawFrame
  handleDrawFrame();
}

void handleDrawFrame() {
  // 4. 真正的渲染流水线入口
  renderer.drawFrame(); // 即 WidgetsBinding.drawFrame()
}
```

### drawFrame 的完整调用链

```dart
// widgets_binding.dart / renderer_binding.dart（精简核心链路）
void drawFrame() {
  // 1. 零件清单更新：重建脏 Element（BuildOwner）
  buildOwner.buildScope(renderViewElement!);
  
  // 2. 布局：按深度排序，批量执行 performLayout（PipelineOwner）
  pipelineOwner.flushLayout();
  
  // 3. 更新合成边界标记（处理 isRepaintBoundary 变化）
  pipelineOwner.flushCompositingBits();
  
  // 4. 绘制：按深度排序，批量执行 paint（PipelineOwner）
  pipelineOwner.flushPaint();
  
  // 5. 合成：把 Layer Tree 提交给 GPU
  renderView.compositeFrame();
  
  // 6. 语义化更新（辅助功能）
  pipelineOwner.flushSemantics();
}
```

**关键认知**：这个顺序是**硬编码的物理规律**。必须先布局再绘制，因为绘制依赖最终的尺寸和位置；必须先绘制再合成，因为合成依赖图层树。

### PipelineOwner 是谁？

`PipelineOwner` 不直接操作 RenderObject，它更像一个**调度中心**，只维护几个"脏列表"：

- `_nodesNeedingLayout`：排队等待重新布局的 RenderObject
- `_nodesNeedingPaint`：排队等待重新绘制的 RenderObject  
- `_nodesNeedingCompositingBitsUpdate`：合成属性发生变化的节点

它的 `flushXxx()` 方法负责遍历脏列表，按树深度顺序批量处理：

```dart
// pipeline_owner.dart（核心逻辑示意）
void flushLayout() {
  // 按 depth 从小到大排序：父节点必须排在子节点前面
  _nodesNeedingLayout.sort((a, b) => a.depth - b.depth);
  
  // 遍历并执行布局
  while (_nodesNeedingLayout.isNotEmpty) {
    final RenderObject node = _nodesNeedingLayout.removeAt(0);
    if (node._needsLayout && node.owner == this) {
      node._layoutWithoutResize();
    }
  }
}
```

### 为什么是批量处理，而不是即时更新？

假设你在一个按钮点击里连续调用了 10 次 `setState()`。如果每次立即触发 GPU 提交，就会和屏幕刷新不同步，产生画面撕裂和性能灾难。

Flutter 的策略是：**先记小本本（脏列表），等下一帧 VSync 铃响时统一处理**。这样 10 次状态变更只会在下一帧产生一次 GPU 提交。

## 流程图：一帧的完整生命周期

```mermaid

sequenceDiagram
    participant Screen as 屏幕 (VSync)
    participant Scheduler as SchedulerBinding
    participant Build as BuildOwner
    participant Pipe as PipelineOwner
    participant GPU as GPU/Rasterizer
    
    Screen->>Scheduler: VSync 信号 (16.67ms)
    activate Scheduler
    Scheduler->>Scheduler: 执行动画/滚动回调
    Scheduler->>Build: drawFrame()
    activate Build
    Build->>Build: buildScope()<br/>重建脏 Element
    Build->>Pipe: flushLayout()
    deactivate Build
    activate Pipe
    Pipe->>Pipe: 按 depth 排序<br/>执行 performLayout()
    Pipe->>Pipe: flushCompositingBits()
    Pipe->>Pipe: flushPaint()
    Pipe->>Pipe: 按 depth 排序<br/>执行 paint()
    Pipe->>GPU: compositeFrame()<br/>提交 Layer Tree
    deactivate Pipe
    activate GPU
    GPU->>GPU: 光栅化 Layer Tree
    GPU->>Screen: 显示到屏幕
    deactivate GPU
    deactivate Scheduler
```

## 实战验证：在 DevTools 中看帧调度

打开 **Flutter DevTools > Performance**，选中一帧，你会看到 Timeline 事件精确对应上述流程：

| Timeline 事件 | 对应源码阶段 | 含义 |
|---|---|---|
| `VsyncProcessCallback` | VSync 入口 | 屏幕刷新信号到来 |
| `Animate` | `handleBeginFrame` | 执行 Ticker/动画回调 |
| `Build` | `buildScope()` | Widget Tree 重建 |
| `Layout` | `flushLayout()` | RenderObject 布局计算 |
| `Compositing bits` | `flushCompositingBits()` | 更新重绘边界标记 |
| `Paint` | `flushPaint()` | 生成 PictureLayer |
| `Raster` | GPU 工作 | 光栅化并上屏 |

**性能诊断技巧**：
- 如果 `Build` 条占了一帧的大部分时间 → Widget 重建过频或过重，考虑用 `const`、RepaintBoundary 或 `ListView.builder` 优化。
- 如果 `Layout` 条很长 → 布局计算复杂，检查是否有深层嵌套的 `Row/Column` 交叉、或自定义 `performLayout` 效率低。
- 如果在 `Build` 和 `Layout` 之间反复横跳 → 可能存在布局回调触发了 Widget 重建的循环（虽然 Flutter 会断言阻止，但开发模式可能仅报错不崩溃）。

## 边界认知

- **PipelineOwner 和 BuildOwner 能合二为一吗？** 不能。BuildOwner 管理的是**声明层**（Widget/Element）的重建，PipelineOwner 管理的是**渲染层**（RenderObject）的布局与绘制。两者通过 `RendererBinding` 和 `WidgetsBinding` 协作，但职责边界清晰。这种分层是 Flutter 声明式 UI 架构的核心。
- **`flushLayout()` 一帧里会执行多次吗？** 正常情况下只执行一次。但如果某个 layout 回调里违规触发了新的 `markNeedsLayout`（开发模式会断言报错），PipelineOwner 的 while 循环机制会尝试多轮处理直到脏列表清空。生产环境这种递归布局会导致帧率暴跌。
- **为什么高刷屏（120Hz/144Hz）上 Flutter 更流畅也更"费电"？** `SchedulerBinding` 会自动适配屏幕刷新率，VSync 间隔缩短到 8.33ms 甚至 6.94ms。每帧可用时间减半，对代码效率要求更高；同时 CPU/GPU 唤醒更频繁，功耗上升。Flutter 的流水线机制本身不变，只是节拍器变快了。

## 小结

- 渲染是 **VSync 驱动的批量流水线**，不是即时响应。setState 只是"记小本本"，真正执行要等下一帧。
- `drawFrame()` = `Build` + `Layout` + `CompositingBits` + `Paint` + `Composite`。
- `PipelineOwner` 是车间主任，维护脏列表，按**树深度排序**后批量调度。
- 三大阶段的顺序是物理规律：**没算好尺寸就没法画，没画完就没法合成**。

---

下一篇我们将深入 **Layout 阶段的源码级逻辑**，看 `markNeedsLayout` 如何向上冒泡、向下裁剪，`flushLayout` 如何按深度调度，以及 Relayout Boundary 在源码中是如何被建立和利用的。