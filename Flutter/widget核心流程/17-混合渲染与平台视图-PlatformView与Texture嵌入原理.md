# 混合渲染与平台视图 —— PlatformView 与 Texture 嵌入原理

## 先下结论

Flutter 的渲染管道是自闭环的：Widget → Element → RenderObject → Layer → GPU。但工业级应用不可能避开原生世界（地图、摄像头、WebView、广告 SDK）。**PlatformView 不是"在 Flutter 里放原生控件"这么简单，它是在 Flutter 的渲染管道上打了一个洞，让原生渲染结果以纹理（Texture）或图层合成的形式混进 Layer Tree**。理解这个"洞"是怎么打的、数据怎么流、层级怎么排，是专家级架构设计的分水岭。

---

## 原理：两种混入模式的本质差异

Flutter 目前提供两种 PlatformView 模式，它们在底层使用了完全不同的混入策略：

| 模式 | Android | iOS | 原理 | 适用场景 |
|------|---------|-----|------|----------|
| **Texture Layer / Virtual Display** | `PlatformViewLink` + `AndroidImageReader` | `UIKitView` (旧版) | 把原生 View 绘制成 Bitmap/Texture，交给 Flutter GPU 线程当作一张普通图片贴上去 | 静态内容、轻交互 |
| **Hybrid Composition** | `PlatformViewLink` (API 19+) | `PlatformView` (默认) | 把原生 View 放在单独的 Surface/Overlay 上，由平台合成器（SurfaceFlinger/CoreAnimation）与 Flutter 的 Surface 做最终混合 | 复杂交互、键盘输入、WebView |

### 生活类比

把 Flutter 的屏幕想象成一块多层玻璃：

- **Texture 模式**：原生视图在后台画好一幅画，拍成照片（Texture），然后 Flutter 把这照片打印在某一层玻璃上。照片是死的，你在照片上点按，Flutter 需要把坐标回传给后台，让后台判断你点了什么。
- **Hybrid Composition**：原生视图有自己的一块独立玻璃，平台窗口管理器（如 Android 的 SurfaceFlinger）负责把 Flutter 的玻璃和原生的玻璃按 Z 轴顺序叠在一起。原生视图是活的，它自己的手势、键盘、焦点管理都完全独立。

```mermaid
graph TB
    subgraph Texture模式数据流
        A[原生View绘制] -->|CPU/GPU| B[Bitmap/Texture]
        B --> C[Flutter Layer Tree]
        C --> D[GPU 合成一帧]
    end

    subgraph HybridComposition数据流
        E[Flutter Surface] -->|SurfaceFlinger| G[屏幕]
        F[原生View Surface] -->|SurfaceFlinger| G
    end
```

---

## Texture 的渲染通路：从摄像头到屏幕

Texture 机制不仅用于 PlatformView，更是视频播放、相机预览、OpenGL 游戏画面的标准接入方式。

### 数据流：生产者与消费者模型

```mermaid
sequenceDiagram
    participant P as 外部生产者<br/>Camera/Video/OpenGL
    participant R as Flutter TextureRegistry
    participant G as Flutter GPU线程<br/>Rasterizer
    participant S as 屏幕

    P->>R: registerTexture() 获取 ID
    P->>P: 持续向 Surface/纹理写入新帧
    P->>R: markTextureAvailable(id)
    R->>G: 通知有新帧
    G->>G: 在 Layer Tree 中绘制 TextureLayer
    G->>S: GPU 合成并显示
```

### Android 侧的源码级链路

在 Android 端，`TextureRegistry` 的默认实现是 `FlutterRenderer`：

1. 外部插件（如 `camera` 插件）调用 `registrar.textures().createSurfaceTexture()`。
2. 框架创建一个 `SurfaceTexture`，并分配一个 OpenGL 纹理 ID。
3. 这个 `SurfaceTexture` 被包装成 `Surface`，交给 `MediaCodec` 或 `Camera2 API` 作为输出目标。
4. 每当新帧就绪，`SurfaceTexture.OnFrameAvailableListener` 回调触发，插件调用 `textureEntry.markTextureAvailable()`。
5. Flutter UI 线程收到消息后，在下一帧的 `paint` 阶段生成一个 `TextureLayer`，纹理 ID 就是上面分配的 ID。
6. GPU 线程把这个纹理贴到目标矩形上。

### Dart 侧的使用

```dart
// 视频播放器插件通常返回一个 textureId
final int textureId = await _controller.initialize();

return Texture(textureId: textureId);
```

`Texture` Widget 本身非常简单，它在 Render 树中生成一个 `RenderTextureBox`，这个 RenderObject 的 `paint` 方法只干一件事：向 Layer Tree 插入一个 `TextureLayer`。

**边界认知**：
- Texture 的内存占用 = 视频的宽高 × 4（RGBA）。一个 1920×1080 的视频帧约占用 8MB GPU 内存。如果不及时释放（如页面退出时忘记 dispose 控制器），会导致内存泄漏甚至 OOM。
- Texture 的更新是"生产者驱动"的。如果视频是 30fps，而 Flutter 是 60fps，那么有一半的 Flutter 帧会重复贴同一帧 Texture，这是正常且必要的。

---

## Hybrid Composition：Android 的层级战争

Android 的 Hybrid Composition 从 API 19（Android 4.4）开始支持，它的核心是利用 `android.media.ImageReader` 和 `Surface` 机制，把原生 View 的绘制结果导向一个独立的 `Surface`，然后由 `PlatformViewsController` 把这个 Surface 与 Flutter 的 Surface 做合成。

### 为什么 Z 轴层级是个老大难问题？

在 Texture 模式下，原生视图只是一张图片，它天然位于 Flutter 的某个 Layer 上，Z 轴顺序由 Layer Tree 决定。但在 Hybrid Composition 模式下，原生视图有自己的 Surface，它与 Flutter 的 Surface 是"平级"的，最终由 `SurfaceFlinger` 合成。

这就产生了一个经典 Bug：

> 你在 PlatformView 上方放了一个 Flutter `Dialog` 或 `DropdownButton`，但下拉菜单显示在 PlatformView **下方**。

**根因**：Hybrid Composition 的原生 Surface 默认被 `SurfaceFlinger` 放在 Flutter Surface 的上方（因为原生 View 通常被认为需要接收复杂输入）。Flutter 的 Dialog 虽然在自己的 Layer Tree 里 Z 轴很高，但 Layer Tree 只是 Flutter 自己的玻璃，而原生 Surface 是另一块玻璃，两块玻璃的叠加顺序由平台合成器决定。

**解决方案**：

```dart
// Android 侧：通过 PlatformViewLink 的 overlay 机制解决
PlatformViewLink(
  viewType: 'native-view',
  surfaceFactory: (context, controller) {
    return AndroidViewSurface(
      controller: controller as AndroidViewController,
      gestureRecognizers: const <Factory<OneSequenceGestureRecognizer>>{},
      hitTestBehavior: PlatformViewHitTestBehavior.opaque,
    );
  },
  onCreatePlatformView: (params) {
    return PlatformViewsService.initSurfaceAndroidView(
      id: params.id,
      viewType: params.viewType,
      layoutDirection: TextDirection.ltr,
    )
      ..addOnPlatformViewCreatedListener(params.onPlatformViewCreated)
      ..create();
  },
)
```

Flutter 3.0 之后，Android 的 Hybrid Composition 通过 `ImageReader` 和 `SurfaceControl`（API 29+）实现了更精细的层级控制，允许原生 Surface 以单个"图层"的形式插入 Flutter 的 Layer Tree 中，从而解决 Z 轴问题。但低版本 Android 仍可能遇到层级错乱。

---

## iOS 的 PlatformView：CoreAnimation 的恩赐

iOS 的 PlatformView 实现比 Android 优雅得多，这得益于 iOS 的 `CoreAnimation` 架构：

1. Flutter 在 iOS 上渲染到一块 `CALayer`（具体是 `FlutterOverlayLayer` 或 `FlutterPlatformViewLayer`）。
2. `PlatformView` 直接把自己的 `UIView` 添加到 Flutter 的 `FlutterViewController.view` 的层级中。
3. `CoreAnimation` 会自动处理所有子 `CALayer` 的合成，包括 Flutter 的 Skia/Impeller 输出层和原生 `UIView` 的 `CALayer`。

因此，iOS 上的 PlatformView **天然没有 Z 轴层级问题**。Flutter Widget 和 PlatformView 都在同一个 `UIView` 层级中，Z 轴由 `CALayer.zPosition` 和添加顺序决定。

**但 iOS 的代价是滚动性能**：当 PlatformView 出现在 `ListView` 或 `PageView` 中时，每一次滚动都会触发 PlatformView 的 `UIView` 帧位置更新。这个更新走的是 `CoreAnimation` 的主线程事务，如果 PlatformView 很复杂（如 WebView），滚动时会出现明显的"粘滞感"。

**优化方案**：在滚动过程中，用 `Placeholder` 或 `Texture` 替代 PlatformView，滚动停止后再切回真正的 PlatformView。

---

## 实战：评估一个 PlatformView 方案的决策树

当你面对"需要在 Flutter 里嵌入原生地图/WebView"的需求时，按这个顺序决策：

```mermaid

graph TD
    A[需要嵌入原生View?] -->|是| B{内容是否高频变化?}
    B -->|是, 如视频/相机| C[使用 Texture 机制]
    B -->|否, 如静态广告/地图| D{是否需要复杂手势/键盘?}
    D -->|是| E[使用 Hybrid Composition]
    D -->|否| F[使用 Virtual Display / Texture]
    E --> G{Android 版本?}
    G -->|API 29+| H[SurfaceControl 层级可控]
    G -->|API 19-28| I[注意Z轴层级Bug]
```

### 检查清单

- [ ] 目标平台的最低 API / iOS 版本是否支持选定的模式？
- [ ] 原生视图的内容更新频率如何？高频选 Texture，低频选 Hybrid。
- [ ] 是否需要接收原生视图的手势（如地图缩放、WebView 滚动）？需要则选 Hybrid。
- [ ] 内存预算是否充足？每个 PlatformView 都会增加一块 Surface 的内存开销。
- [ ] 替代成本：有没有纯 Dart 的第三方库可以替代？（如 `flutter_map` 替代原生地图，`flutter_inappwebview` 的 Dart 端实现）

---

## 下章预告

从 Skia 到 Impeller，Flutter 的底层图形引擎正在经历一场静默的革命。下一章我们聚焦 **Impeller 引擎时代的新变化**，理解为什么 Flutter 团队要抛弃经过十年验证的 Skia，自研一套新的渲染后端，以及这对你的现有代码和性能优化策略意味着什么。
