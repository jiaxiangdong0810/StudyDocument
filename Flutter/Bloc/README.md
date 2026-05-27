# Flutter Bloc 状态管理 — 从入门到精通

本系列文档的目标是帮助你系统掌握 Bloc 状态管理模式，达到 Flutter 资深专家级别的理解深度。内容覆盖从基础概念到事件驱动架构的完整链路，兼顾工业级实战规范与底层设计思想。

---

## 学习路线

| 篇目 | 文档 | 主题 | 学习目标 | 状态 |
|------|------|------|----------|------|
| 第一篇 | `1-Bloc基础认知篇.md` | Bloc 核心概念与设计哲学 | 理解 Bloc 与 Cubit 的区别、状态不可变原则、分层架构（Presentation / Business Logic / Data），建立正确的心智模型 | ⏳ 待开始 |
| 第二篇 | `2-Cubit快速上手篇.md` | Cubit 实战与基础用法 | 掌握 Cubit 的创建、状态发射、BlocProvider / BlocBuilder / BlocListener 的使用，能够完成常见页面状态管理 | ⏳ 待开始 |
| 第三篇 | `3-Bloc事件驱动深度篇.md` | Bloc 事件转换与高级模式 | 深入 Event / State 流转机制、掌握 BlocObserver 调试、中间件（Transformer）、错误处理与复杂业务场景拆解 | ⏳ 待开始 |

---

## 前置要求

- 已掌握 Flutter 基础：Widget、StatelessWidget、StatefulWidget 的生命周期与重建机制
- 了解 Dart 异步基础：Future、Stream 的核心概念（监听、广播、取消）

---

## 阅读建议

1. 按顺序阅读三篇文档，第一篇建立认知框架后再进入实战代码
2. 正文大量使用生活类比（餐厅、快递、厨房等场景）辅助理解复杂概念，降低阅读门槛
3. 每篇文档末尾附有「最佳实践 checklist」，用于自测是否达到该阶段掌握标准
3. 第二篇和第三篇的代码示例建议配合实际项目或新建 Flutter 工程动手验证
