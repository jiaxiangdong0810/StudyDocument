# Impeller 引擎时代的新变化 —— 从 Skia 到 GPU-First

## 先下结论

Flutter 从 Skia 迁移到 Impeller，不是"换了个更快的渲染库"，而是一次**架构范式的转移**：从 "CPU 主导、GPU 辅助" 转向 "GPU-First"。对开发者而言，最直观的收益是 **Shader Compilation Jank（着色器编译卡顿）基本消失**；对专家而言，你需要理解的是 Impeller 的 **预编译着色器、DisplayList、Entity Pass** 三重机制，以及它们如何改变了你过去熟悉的性能调优策略。

---

## 原理：Skia 的时代局限性

### 生活类比

Skia 像一位经验丰富的油画师：他画技精湛，但每次遇到一种没见过的颜料（Shader），他都要先花几分钟调配试色（运行时编译 Shader），然后再正式作画。如果画展要求每 16ms 换一幅画，那"调配试色"的几分钟就会让观众看到空白画框（掉帧）。

Impeller 像一位现代印刷厂：它在开馆前就把所有可能用到的油墨配方（Shader）预先调制好并制成模板（预编译），画展期间只负责套印和裁切，永远不会有"临场调色"的停顿。

### Skia 的核心瓶颈

Skia 是 Google 开发的 2D 图形库，被 Chrome、Android、Flutter 广泛使用。它的渲染管线大致如下：

```mermaid
graph LR
    A[DisplayList/SkPicture] --> B[Skia CPU Backend]
    B --> C[生成GPU指令<br/>Vulkan/Metal/OpenGL]
    C --> D[Shader运行时编译]
    D --> E[GPU执行]
```

问题出在 **D 阶段**：

1. **运行时 Shader 编译**：Skia 使用 SkSL（Skia Shading Language）描述着色器逻辑。当画面首次出现圆角矩形、模糊、渐变、路径裁剪等效果时，Skia 需要把 SkSL 编译成对应平台的 GPU 着色器代码（GLSL/MSL/SPIR-V）。这个过程发生在 GPU 驱动层，耗时 50ms~200ms 不等，且完全阻塞 Raster 线程。
2. **CPU 端的光栅化回退**：在某些复杂路径或旧设备上，Skia 会选择在 CPU 上生成位图，再上传到 GPU。这个"CPU fallback"不仅慢，还消耗大量内存带宽。
3. **状态机冗余**：Skia 的 API 设计围绕着 Canvas 的状态机（save/restore、matrix、clip），这些状态需要在 CPU 和 GPU 之间频繁同步，增加了指令开销。

### 为什么 Skia 的 Shader warm-up 治标不治本？

在 Impeller 之前，社区流行的缓解方案是 **Shader warm-up**：在应用启动时，偷偷画一个包含所有常用图元的不可见画面，强迫 Skia 把可能用到的 Shader 都编译一遍，缓存起来。

这个方案的问题：
- **不可预测**：你永远不知道用户会触发哪种组合（如圆角 + 模糊 + 渐变），漏掉一种就掉一帧。
- **启动耗时**：Warm-up 过程本身就会拖慢启动时间，且在不同设备上表现差异巨大。
- **缓存失效**：GPU 驱动更新、内存紧张时，驱动可能清掉 Shader Cache，warm-up 白费。

---

## Impeller 的三重革命

Impeller 从设计之初就瞄准了 Skia 的三个痛点，并给出了结构性解法。

### 革命一：预编译着色器（Precompiled Shaders）

Impeller 不提供运行时 Shader 编译。它把所有可能用到的渲染效果（如纯色填充、线性渐变、径向渐变、图片采样、路径模板）都预先用 **ImpellerC 编译器** 离线编译成中间格式（对于 Metal 是 `.metallib`，对于 Vulkan 是 SPIR-V，对于 OpenGLES 是 GLSL 二进制缓存）。

```mermaid
graph LR
    A[ImpellerC 编译器] -->|编译期| B[Metal Shader Library]
    A -->|编译期| C[Vulkan SPIR-V]
    A -->|编译期| D[OpenGLES Shader Binary]
    B --> E[App Bundle]
    C --> E
    D --> E
    E -->|运行时直接加载| F[GPU Driver]
```

**对开发者的影响**：
- 你**不再需要**写 `Shader warm-up` 代码。
- 首屏和转场动画的掉帧率大幅下降，尤其是新安装应用后的前几次启动。
- App 包体积略有增加（多了预编译的 Shader 库），但通常在几百 KB 级别，完全可接受。

### 革命二：DisplayList → Entity Pass 的中间层

Flutter 引擎在 Widget 层和 GPU 之间增加了一个中间表示层：**DisplayList**（以前叫 SkPicture，在 Skia 时代是 Skia 专属的数据结构）。

Impeller 不再把 DisplayList 丢给 Skia 去解析，而是自己实现了一套 **Entity Pass** 系统：

```mermaid
graph LR
    A[Widget Build] --> B[RenderObject Paint]
    B --> C[DisplayList<br/>平台无关的绘制指令集]
    C --> D[Impeller Dispatcher]
    D --> E[Entity Pass<br/>高层渲染实体]
    E --> F[Geometry + Material + Pipeline]
    F --> G[CommandBuffer]
    G --> H[Metal/Vulkan/GLES]
```

- **Entity**：代表一个可渲染的"物体"，包含几何数据（Geometry，如矩形、路径、文字轮廓）、材质（Material，如颜色、渐变、图片纹理）和渲染管线状态（Pipeline）。
- **Pass**：一组 Entity 的集合，对应一次渲染目标（Render Target）的绘制。例如，一个带模糊背景的弹窗可能包含两个 Pass：一个 Pass 绘制模糊背景（离屏），另一个 Pass 把模糊结果和前景内容一起绘制到屏幕。

**为什么这层抽象很重要？**

它让 Impeller 可以完全掌控 GPU 指令的生成过程。Skia 把 "画什么" 和 "怎么画" 混在一起，而 Impeller 把它们解耦：DisplayList 只关心"画什么"（业务层），Entity Pass 决定"怎么画最高效"（引擎层）。

### 革命三：Tessellation 与 Modern GPU API

Skia 处理复杂矢量路径（如 SVG、不规则裁剪）时，如果在 GPU 上无法直接渲染，会回退到 CPU 光栅化成位图。Impeller 则强制使用 **GPU Tessellation（曲面细分）**：

1. 把贝塞尔曲线和复杂路径分解成三角形网格（Triangle Mesh）。
2. 直接在 GPU 的顶点着色器（Vertex Shader）阶段处理几何变形。
3. 片段着色器（Fragment Shader）只负责像素级别的颜色填充。

这意味着：
- **路径动画更流畅**：放大、旋转、变形一个复杂 SVG 时，GPU 直接对三角形网格做变换，不需要每帧重新 CPU 光栅化。
- **内存更省**：不需要为路径分配大的 CPU 位图缓存。

---

## 实战：迁移与适配

### 如何确认你的 App 跑在 Impeller 上？

```dart
import 'dart:io';

void checkImpeller() {
  if (Platform.isIOS || Platform.isAndroid) {
    // 查看日志：启动时会有 "Using the Impeller rendering backend" 字样
    // 或者在 DevTools 的 Timeline 里看，Raster 阶段的事件名从 "Skia" 变成了 "Impeller"
  }
}
```

在 `flutter run` 时也可以强制开关：

```bash
# Android 强制启用 Impeller
flutter run --enable-impeller

# iOS 默认已启用，如需禁用
flutter run --no-enable-impeller
```

### 已知行为差异与注意事项

虽然 Flutter 团队承诺 Impeller 是"透明迁移"，但专家需要知道以下边界：

| 场景 | Skia 行为 | Impeller 行为 | 影响 |
|------|-----------|---------------|------|
| `BackdropFilter` 模糊半径 | 支持任意大半径 | 过大的半径可能被裁剪或性能下降 | 避免使用超大模糊 |
| `ShaderMask` 自定义 Shader | 支持 SkSL 运行时字符串 | 不支持运行时 SkSL，仅限框架内置效果 | 自定义 Shader 需改用 `FragmentProgram` + 预编译 |
| 路径反锯齿（AntiAlias） | CPU 端高质量 AA | GPU 端 MSAA 或子像素渲染，边缘可能略有差异 | UI 验收时注意字体和细线 |
| 图片格式 | 支持所有 Skia 编解码器 | 依赖平台 ImageDecoder，WebP/HEIF 需确认平台支持 | 测试低端机的图片解码能力 |

### 性能调优策略的变化

| 旧策略（Skia 时代） | 新策略（Impeller 时代） |
|---------------------|------------------------|
| 启动时做 Shader warm-up | **完全废除**，不再必要 |
| 避免首屏使用圆角/模糊/渐变 | **无需刻意避免**，这些不再触发 Shader 编译 |
| 用 `RepaintBoundary` 缓存复杂路径 | 路径本身已 GPU 化，缓存意义下降，但仍可缓存整个子树 |
| 担心 `saveLayer` 的离屏开销 | Impeller 的 Pass 系统对离屏渲染优化更好，但仍需避免嵌套 `saveLayer` |

---

## 下章预告

走到这里，你已经具备了从 Widget 层到 GPU 层的全景认知。最后一章，我们提供一份 **源码阅读路线图**，按由浅入深的顺序标注 Flutter Framework 和 Engine 中最值得精读的文件与函数，帮你把"知道原理"转化为"能在源码里指出来"。
