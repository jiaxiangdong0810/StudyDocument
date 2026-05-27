# 性能剖析与工具链 —— DevTools 与 Timeline 实战

## 先下结论

Flutter 的性能优化不是玄学，**瓶颈永远只出现在三个地方：Build（构造）、Layout（布局）、Paint（绘制）、Raster（光栅化）**。DevTools 的 Performance 页面已经把每一帧在这四个阶段的耗时画成了时间线，专家级的调优能力，本质上就是**看得懂这张时间线，并知道哪根柱子变高时该用什么药方**。

记住一个数字：**16ms**。60 FPS 意味着每帧必须在 16.67 毫秒内完成从 VSync 到屏幕刷新的全链路。如果 UI 线程的 Build+Layout+Paint 就占了 15ms，那 Raster 线程稍有波动就会掉帧。

---

## 原理：一帧的生命周期与双线程模型

### 生活类比

把 Flutter 渲染一帧想象成餐厅出餐：

- **UI 线程（主线程）**：后厨。厨师（Build）、配菜员（Layout）、摆盘师（Paint）都在这条流水线上工作。他们决定"菜长什么样"。
- **Raster 线程（GPU 线程）**：传菜电梯。把摆好的盘（Layer Tree）拍成照片（光栅化），送到顾客的屏幕（显示器）上。
- **VSync**：电梯铃。每 16ms 响一次，告诉后厨"该出下一盘菜了"。如果后厨没赶上这趟电梯，只能等下一趟（掉帧）。

### 一帧的完整流水线

```mermaid
sequenceDiagram
    participant V as VSync
    participant U as UI Thread
    participant R as Raster Thread
    participant S as Screen

    V->>U: vsync 信号
    U->>U: WidgetsBinding.handleBeginFrame()
    U->>U: Build（Element.rebuild）
    U->>U: PipelineOwner.flushLayout()
    U->>U: PipelineOwner.flushPaint()
    U->>U: 生成 Layer Tree
    U->>R: 提交 Layer Tree
    Note over R: 异步进行
    R->>R: Skia/Impeller 光栅化
    R->>S: 显示到屏幕
```

### Timeline 上的四根柱子

打开 DevTools → Performance，你会看到类似这样的泳道：

```
Frame: 16ms ├─────────────────────────────┤
Build       ██
Layout        ████
Paint              ██
Raster                  ████████
```

- **Build（蓝色）**：Widget 重建。`setState` → `build()` 的执行时间。注意：这**不包括** RenderObject 的 layout 和 paint。
- **Layout（黄色）**：`performLayout()` 的递归执行。柱子越高，说明某棵子树的尺寸计算越复杂。
- **Paint（绿色）**：`paint()` 的递归执行。柱子越高，说明绘制指令越复杂（如路径、裁剪、Shader）。
- **Raster（红色/橙色）**：GPU 线程的光栅化耗时。如果 UI 线程只花了 8ms，但 Raster 花了 20ms，说明瓶颈在 GPU（通常是过度绘制、大图、复杂 Shader）。

---

## 实战：四种典型卡顿与诊断

### 场景一：Build 柱子过高 —— "重建得太频繁或太沉重"

**症状**：蓝色柱子很高，且出现在滚动过程中。

**根因**：`ListView` 的每个子项都是复杂 Widget，每次滚动都触发大量重建。

**药方**：

```dart
// 错误：所有子项都依赖同一个高频变化的 State
ListView.builder(
  itemBuilder: (context, index) {
    return HeavyCard(data: globalData); // 每次 globalData 变，全部重建
  },
)

// 正确：只让需要变化的部分重建
ListView.builder(
  itemBuilder: (context, index) {
    return ValueListenableBuilder<String>(
      valueListenable: itemNotifiers[index], // 每个 item 独立监听
      builder: (context, value, child) {
        return HeavyCard(data: value);
      },
    );
  },
)
```

**边界认知**：Flutter 的 Widget 重建本身很快（只是创建轻量配置对象），但如果 `build()` 里做了**同步计算**（如 JSON 解析、图片解码、复杂数学运算），蓝色柱子就会暴涨。

### 场景二：Layout 柱子过高 —— "约束传得太深或互相依赖"

**症状**：黄色柱子很高，通常出现在页面初始化或窗口尺寸变化时。

**根因**：嵌套的 `Column` / `Row` / `ListView` 形成了"无边界约束向下传递"的深渊。例如：

```dart
// 危险代码：Column 里套 ListView，且 ListView 没有固定高度
Column(
  children: [
    Expanded(child: ListView(...)), // 这个没问题，Expanded 给了约束
    ListView(...),                 // 这个要炸！Column 给的是无限高约束
  ],
)
```

当 `ListView` 收到无限高度约束（`BoxConstraints(maxHeight: double.infinity)`）时，它会尝试把所有子项都 layout 出来，而不是按需懒加载。

**药方**：

```dart
Column(
  children: [
    // 方案 A：给固定高度
    SizedBox(height: 200, child: ListView(...)),
    // 方案 B：用 Expanded 分剩余空间
    Expanded(child: ListView(...)),
    // 方案 C：如果逻辑上不需要滚动，改用 Column + SingleChildScrollView
  ],
)
```

### 场景三：Paint 柱子过高 —— "绘制指令太重"

**症状**：绿色柱子高，通常伴随滑动时的粘滞感。

**根因**：
- 大面积使用 `BackdropFilter`（高斯模糊）
- 复杂的路径裁剪（`ClipPath` 逐像素计算）
- 在 `CustomPainter` 里每帧都重新计算贝塞尔曲线

**药方**：

```dart
// 错误：整个页面背景模糊
BackdropFilter(
  filter: ImageFilter.blur(sigmaX: 10, sigmaY: 10),
  child: Scaffold(...), // 模糊整个屏幕！
)

// 正确：只模糊局部区域，并加 RepaintBoundary
RepaintBoundary(
  child: BackdropFilter(
    filter: ImageFilter.blur(sigmaX: 10, sigmaY: 10),
    child: Container(width: 300, height: 200), // 限定区域
  ),
)
```

**为什么 `RepaintBoundary` 有效？** 因为它为子树创建了一个独立的 `PictureLayer`。当父节点重绘时，如果子树的偏移和内容都没变，框架会直接复用这个 Layer 的 GPU 纹理，不再重新执行子树的绘制指令。

### 场景四：Raster 柱子过高 —— "GPU 忙不过来"

**症状**：UI 线程的 Build+Layout+Paint 很快（加起来不到 8ms），但 Raster 耗时超过 16ms，导致帧率掉到了 30 甚至更低。

**根因**：
- **过度绘制（Overdraw）**：同一像素被绘制多次。Android 有调试开关"Show GPU Overdraw"可以可视化。
- **大图解码**：上传一张 4000x3000 的图片到 GPU，即使显示区域只有 200x150。
- **Shader 编译（仅限 Skia）**：首次使用某个 Shader 时，Skia 需要实时编译，导致一到两帧的卡顿。

**药方**：
- 图片使用 `cacheWidth` / `cacheHeight` 限制解码尺寸：
  ```dart
  Image.network(url, cacheWidth: 200, cacheHeight: 150)
  ```
- 减少半透明重叠。如果底层是不可见的，用 `Color.opaque` 替代 `Color.withOpacity(0.0)`。
- 升级到使用 Impeller 的 Flutter 版本（Shader 预编译，消除 Shader compilation jank）。

---

## RepaintBoundary：利器，但别滥用

### 它做了什么？

`RepaintBoundary` 是一个 Widget，它在 Render 树中插入了一个 **重绘边界**。原理可以用一句话概括：

> 它把内部子树的绘制结果缓存为一张独立的 GPU 位图（Texture），外部重绘时直接"贴图"。

```mermaid
graph TB
    subgraph 无 RepaintBoundary
        A[父节点 paint] --> B[子节点A paint]
        A --> C[子节点B paint]
        D[父节点 setState] --> E[触发整棵树 paint]
    end

    subgraph 有 RepaintBoundary
        F[父节点 paint] --> G[RepaintBoundary Layer<br/>直接复用缓存]
        H[子树内部 setState] --> I[只重绘子树内部]
    end
```

### 什么时候加？

- 列表中**不常变化**的复杂卡片（如用户信息头图）。
- 包含**昂贵绘制**的局部（如 `BackdropFilter`、`ShaderMask`、`ColorFilter`）。
- 动画元素与其静态背景的隔离：把静态背景包进 `RepaintBoundary`，动画元素在其上层变化时，背景不需要重绘。

### 什么时候不加？

- 频繁变化的子树（如每帧更新的进度条）。缓存位图的意义是"避免重绘"，如果内容本身每帧都变，缓存不仅没用，还增加了**内存开销**（每个 RepaintBoundary 多一张位图）。
- 非常简单的子树（如一个纯色 `Container`）。绘制它只需要一两个 GPU 指令，比创建 Layer 还快。

---

## LayoutBuilder 的隐形陷阱

很多开发者用 `LayoutBuilder` 做响应式布局，但忽略了一个事实：

> `LayoutBuilder` 的 `builder` 是在 **Layout 阶段** 调用的，而不是 Build 阶段。

这意味着如果你在 `LayoutBuilder` 的 `builder` 里创建新的 Widget，这些 Widget 会立即进入 Build 流程，而此时的 Build Owner 可能处于 layout 的半途中。Flutter 框架通过 `BuildOwner.buildScope` 处理了这种嵌套，但它在 Timeline 上的表现是：**Build 柱子和 Layout 柱子会纠缠在一起**，导致分析困难。

**更隐蔽的问题**：如果你在 `LayoutBuilder` 里 `setState`，会立即触发当前帧的一个子 Build 周期，容易形成"Layout 触发 Build，Build 又改变 constraints"的循环。

**专家建议**：把 `LayoutBuilder` 的结果缓存到局部变量，避免在 `builder` 里做复杂计算或状态变更。

---

## 性能剖析检查清单

遇到卡顿问题时，按这个顺序排查：

- [ ] **是否只在 Debug 模式卡？** Debug 模式下没有 AOT 编译，性能只有 Release 的 1/10。先打 Release 包确认问题存在。
- [ ] **Build 柱子高？** 检查是否有不必要的 `setState`、是否在 `build()` 里做重计算、是否缺少 `const` 构造。
- [ ] **Layout 柱子高？** 检查是否有无约束的 `ListView` / `GridView`、是否有深层嵌套的弹性布局、是否缺少 `RelayoutBoundary`。
- [ ] **Paint 柱子高？** 检查是否有大面积 `BackdropFilter`、复杂 `ClipPath`、每帧重绘的 `CustomPainter`。
- [ ] **Raster 柱子高？** 检查是否有大图未限制尺寸、是否过度绘制、是否在 Skia 下存在 Shader compilation jank。
- [ ] **是否在低性能设备上才出现？** 高端机掩盖了问题，用中端机（如骁龙 7 系）测试。

---

## 下章预告

搞懂了单帧的性能指标后，下一步是面对**复杂场景**：长列表、动画、页面转场。下一章我们深入 **复杂场景下的渲染架构**，探讨 `ListView.builder` 的懒加载与元素复用、`Hero` 动画的 Layer 劫持原理，以及动画驱动 `markNeedsPaint` 的精确链路。
