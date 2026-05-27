# 从 Layer 到 GPU —— 光栅化、合成与 Impeller 引擎

## 先说结论

Layer Tree 只是"中间图纸"，最终上屏需要经过**光栅化（Rasterization）**。在 Skia 时代，Flutter 把 Layer Tree 序列化为 SkPicture，再交给 GPU 线程异步渲染；Impeller 时代则预编译着色器、用 DisplayList 直通 GPU，从根本上消除了 Shader compilation jank。理解这条通路，才能真正诊断"为什么某些动画在低端机上卡顿"。

## 生活类比：建筑蓝图到实体楼盘

前面我们有了设计蓝图（Widget）、钢筋骨架（Element）、实体房间（RenderObject）、分色胶片（Layer）。现在要把这些胶片变成真正的楼盘外观：

1. **蓝图归档（SceneBuilder）**：把所有胶片按顺序叠好，注明每层的透明度和偏移（合成阶段）。
2. **建材预制（Tessellation）**：把矢量曲线（如圆角矩形、Path）切成 GPU 能理解的小三角形（mesh）。
3. **外墙喷涂（Rasterization）**：机器人在每块三角形上喷涂颜色（执行 Fragment Shader）。
4. **楼盘交付（Present）**：喷涂完成的楼盘外观呈现给业主（屏幕显示）。

**核心纪律**：预制建材和喷涂是两个独立车间。如果预制太慢（Tessellation 复杂），即使喷涂机器人再快，整体工期也会拖长。

## 核心原理：compositeFrame 与 SceneBuilder

### 从 Layer Tree 到 Scene

```dart
// render_view.dart（compositeFrame 核心示意）
void compositeFrame() {
  // 1. 创建场景构建器
  final SceneBuilder builder = SceneBuilder();
  
  // 2. 把 Layer Tree 中的每一层添加到 Scene
  final Layer? layer = this.layer;
  if (layer != null) {
    layer.addToScene(builder);
  }
  
  // 3. 构建最终的 Scene 对象
  final Scene scene = builder.build();
  
  // 4. 提交给 GPU
  window.render(scene);
  
  // 5. 释放资源
  scene.dispose();
}
```

`window.render(scene)` 是跨线程的关键调用：Scene 对象通过 **Platform Channel / Embedder API** 传递给 GPU 线程（在 Android/iOS 上通常是独立的线程）。

### Layer 如何转化为 Scene 指令

每个 Layer 子类都会实现 `addToScene`，把自身转化为 `SceneBuilder` 的调用：

```dart
// offset_layer.dart
void addToScene(SceneBuilder builder) {
  // 在 Scene 中推入一个变换矩阵（Offset）
  engineLayer = builder.pushOffset(
    offset.dx, 
    offset.dy,
    oldLayer: _engineLayer as OffsetEngineLayer?,
  );
  
  // 递归添加子 Layer
  addChildrenToScene(builder);
  
  // 弹出变换矩阵
  builder.pop();
}

// picture_layer.dart
void addToScene(SceneBuilder builder) {
  // 直接把 Picture（绘图指令集）加入 Scene
  builder.addPicture(
    offset,
    picture!,
    // 是否开启光栅缓存（如果 Picture 很复杂且不变）
    willChangeHint: false,
    isComplexHint: false,
  );
}
```

### 光栅缓存（Raster Cache）

如果某个 `PictureLayer` 的内容很复杂（如带阴影的 Path、大量文字）且很少变化，Flutter 会把光栅化后的结果缓存为 GPU 纹理：

```dart
// 在 SceneBuilder.addPicture 时通过 hints 提示
builder.addPicture(
  offset,
  picture,
  isComplexHint: true,   // 告诉引擎：这个 Picture 很复杂
  willChangeHint: false, // 告诉引擎：这个 Picture 很少变
);
```

**光栅缓存的好处**：下一帧如果同一个 Layer 没有变，Flutter 直接复用上一帧的 GPU 纹理，跳过重新光栅化。

**光栅缓存的代价**：缓存占用 GPU 显存。如果过度使用（如缓存了大量大尺寸 Layer），会导致显存耗尽，反而触发频繁的缓存淘汰和重新光栅化。

## Skia 时代 vs Impeller 时代

Flutter 的渲染后端经历了从 Skia 到 Impeller 的演进，这是理解现代 Flutter 性能的关键。

### Skia 路径（Flutter 3.10 之前默认）

```mermaid
graph LR
    A[Layer Tree] -->|addToScene| B[SkPicture]
    B -->|序列化| C[GPU 线程]
    C -->|SkCanvas| D[OpenGL / Vulkan / Metal]
    D -->|Shader JIT 编译| E[屏幕像素]
```

**Skia 的问题**：
- **Shader compilation jank**：首次遇到复杂着色器（如模糊、渐变）时，GPU 驱动需要即时编译（JIT）着色器代码，这个过程可能耗时几十到几百毫秒，导致明显卡顿。
- **线程跳跃**：SkPicture 需要从 UI 线程序列化到 GPU 线程，再反序列化，有额外开销。
- **后端碎片化**：Skia 需要适配 OpenGL、Vulkan、Metal、GLES 等多种后端，行为一致性难保证。

### Impeller 路径（Flutter 3.10 之后默认，部分平台）

```mermaid
graph LR
    A[Layer Tree] -->|DisplayList| B[Entity Pass]
    B -->|预编译着色器| C[GPU 指令]
    C -->|直通渲染| D[OpenGL / Vulkan / Metal]
    D -->|屏幕像素| E[屏幕像素]
```

**Impeller 的核心改进**：

| 维度 | Skia | Impeller |
|---|---|---|
| 着色器编译 | 运行时 JIT（卡顿来源） | 启动时预编译（AOT） |
| 数据结构 | SkPicture（UI 线程）→ GPU 线程反序列化 | DisplayList（直通 GPU） |
| 后端抽象 | Skia 统一封装，行为差异大 | 自研 HAL，统一行为 |
| Tessellation | CPU 侧 Skia 处理 | GPU 侧 Compute Shader 加速 |
| 预测性 | 首次渲染不可预测 | 几乎无首次编译开销 |

### Impeller 的 DisplayList 与 Entity Pass

在 Impeller 中，`Picture` 不再是 Skia 对象，而是 Flutter 自研的 `DisplayList`：

```dart
// 底层 C++ 逻辑（Dart 侧不可见，但概念重要）
// DisplayList 记录的是跨平台的绘图指令
class DisplayList {
  void drawRect(Rect rect, Paint paint);
  void drawPath(Path path, Paint paint);
  void drawTextBlob(TextBlob blob, double x, double y, Paint paint);
  // ... 所有指令都是平台无关的
};

// Entity Pass 是 Impeller 的渲染单元
class EntityPass {
  // 每个 Pass 对应一帧或一个离屏缓冲
  // 内含多个 Entity，每个 Entity = Geometry + Material + Pipeline
};
```

**为什么 DisplayList 比 SkPicture 更适合 Flutter？**
- SkPicture 是 Skia 的私有格式，包含大量 Skia 内部状态。
- DisplayList 是 Flutter 自研的精简格式，可以直接翻译为 Impeller 的 Entity，无需跨库序列化。

## 流程图：从 Scene 到屏幕像素的完整链路

```mermaid
sequenceDiagram

    participant UI as UI 线程
    participant Scene as SceneBuilder
    participant Thread as GPU 线程
    participant Impeller as Impeller 引擎
    participant Driver as GPU 驱动
    participant Screen as 屏幕
    
    UI->>Scene: compositeFrame()<br/>Layer.addToScene()
    Scene->>Scene: builder.build()
    UI->>Thread: window.render(scene)
    Note over UI,Thread: 跨线程传递
    
    Thread->>Impeller: DisplayList → Entity Pass
    Impeller->>Impeller: Tessellation<br/>Path → 三角形 Mesh
    Impeller->>Impeller: 绑定预编译 Pipeline<br/>(Vertex Shader + Fragment Shader)
    Impeller->>Driver: 提交 Command Buffer
    Driver->>Driver: 光栅化<br/>三角形 → 像素
    Driver->>Screen: SwapBuffer / Present
```

## 实战验证：诊断 Raster 线程耗时

在 DevTools Performance 页面，**Raster 线程**（有时叫 GPU 线程）的耗时是判断光栅化瓶颈的关键：

1. **打开 Performance Overlay**：`Profile > Performance Overlay`。
2. 观察底部两个条形：
   - **UI 线程**（上方）：Build + Layout + Paint 的总耗时。
   - **Raster 线程**（下方）：光栅化 + 合成的总耗时。

**诊断规则**：
- 如果 **UI 线程长，Raster 线程短** → 瓶颈在 Dart 侧（Widget 重建、Layout 复杂）。
- 如果 **UI 线程短，Raster 线程长** → 瓶颈在 GPU 侧（复杂 Path、过多 Shader、大图解码、Tessellation 重）。
- 如果 **两者都长** → 全方位性能灾难，需要系统性优化。

**常见 GPU 侧瓶颈**：
- `BackdropFilter` / `ImageFilter.blur`：高斯模糊需要大量 Fragment Shader 计算。
- 复杂 `CustomPaint` Path：Tessellation 产生大量三角形。
- 大图无裁剪直接绘制：GPU 纹理填充带宽瓶颈。
- `ShaderMask` / `ColorFilter`：每像素额外着色器运算。

## 边界认知

- **Impeller 能消除所有卡顿吗？** 不能。Impeller 消除了 **Shader compilation jank**，但无法消除 **Tessellation 过重**、**纹理带宽不足**、**过度绘制（Overdraw）** 等问题。一个带 20 层模糊阴影的 Path，在 Impeller 上依然会卡，只是卡的原因从"编译着色器"变成了"计算量太大"。
- **为什么 debug 模式下 Impeller 也慢？** Debug 模式下 Flutter 会启用大量断言和检查（如 Layer Tree 一致性验证、OpenGL 错误检查），这些开销和引擎本身无关。性能诊断请务必在 **Profile 模式** 下进行。
- **Raster Cache 在 Impeller 中还有用吗？** 有用，但实现方式不同。Impeller 引入了 **DisplayList 渲染缓存**，对复杂且不变的 DisplayList 直接缓存为 GPU 渲染结果。不过 Impeller 的设计理念是"足够快以至于不需要太多缓存"，所以对缓存的依赖比 Skia 时代小。
- **`TextureLayer`（视频/平台视图）在 Impeller 中有变化吗？** Impeller 对外部纹理的处理方式与 Skia 不同。在 Skia 中，外部纹理通过 `SkImage::MakeFromTexture` 接入；在 Impeller 中，通过自研的 `Texture` 抽象接入，避免了 Skia 的额外拷贝，性能通常更好。

## 小结

- `compositeFrame()` 把 Layer Tree 转化为 `Scene`，再通过 `window.render()` 提交给 GPU 线程。
- 光栅化是把矢量指令（Picture/DisplayList）变成像素的过程，关键步骤是 Tessellation（三角化）和 Shader 执行。
- Skia 的问题是运行时 JIT 编译着色器导致首次卡顿；Impeller 通过**预编译着色器 + 自研 DisplayList + 统一 HAL** 解决了这个问题。
- 性能诊断要分清瓶颈在 UI 线程（Dart 逻辑）还是 Raster 线程（GPU 光栅化），对症下药。

---

下一篇我们将回到 RenderObject 树，探索 **Gesture 与 Hit-Test**——触摸事件是如何从屏幕反向穿透到 RenderObject，再分发到 Widget 的，以及 `GestureArena` 的胜负判定逻辑。