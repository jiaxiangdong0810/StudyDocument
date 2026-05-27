# Flutter Bloc 前三篇学习文档 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 完成 Flutter Bloc 学习大纲前三篇 Markdown 文档（基础认知篇、Cubit 快速上手篇、Bloc 事件驱动深度篇），以大白话+生活类比+伪代码+Mermaid 流程图的形式呈现。

**架构:** 三篇独立 Markdown 文档，按知识递进排列。第一篇建立认知，第二篇动手实践 Cubit，第三篇深入 Bloc 事件驱动核心。每篇遵循统一的文档结构：学习目标 → 核心概念（大白话+类比）→ 工作原理（Mermaid 流程图）→ 核心代码实战（伪代码）→ 常见错误与边界认知 → 最佳实践 checklist。

**技术栈:** Markdown, Mermaid 图表, Dart 伪代码

---

## 文件结构

| 文件 | 职责 |
|------|------|
| `Flutter/Bloc/1-Bloc基础认知篇.md` | 第一篇：状态管理必要性、Bloc 设计哲学、家族图谱、主流方案对比 |
| `Flutter/Bloc/2-Cubit快速上手篇.md` | 第二篇：Cubit API、Widget 接入、状态类设计、登录页实战 |
| `Flutter/Bloc/3-Bloc事件驱动深度篇.md` | 第三篇：Event 设计、EventHandler、Transition、复杂表单实战 |
| `Flutter/Bloc/README.md` | 系列导航，列出三篇文档索引与学习路线建议 |

---

### Task 1: 创建 Flutter/Bloc 目录与 README 导航

**Files:**
- Create: `Flutter/Bloc/README.md`

- [ ] **Step 1: 创建目录并编写 README**

```bash
mkdir -p Flutter/Bloc
```

内容：
```markdown
# Flutter Bloc 状态管理 — 从入门到精通

> 目标：达到 Flutter 资深专家级别的 Bloc 掌握深度。

## 学习路线

| 篇目 | 主题 | 目标 |
|------|------|------|
| 第一篇 | Bloc 基础认知篇 | 理解为什么需要 Bloc，以及它在 Flutter 架构中的位置 |
| 第二篇 | Cubit 快速上手篇 | 掌握 Cubit 的核心 API，能完成基础状态管理 |
| 第三篇 | Bloc 事件驱动深度篇 | 掌握 Bloc 完整范式，理解 Event 与 State 的映射关系 |

## 前置要求

- 已掌握 Flutter 基础（Widget、StatelessWidget、StatefulWidget）
- 了解 Dart 异步（Future、Stream 基础概念）

## 阅读建议

按顺序阅读。每篇最后的「最佳实践 checklist」用于自测是否掌握。
```

- [ ] **Step 2: Commit**

```bash
git add Flutter/Bloc/README.md
git commit -m "feat(bloc): 创建 Bloc 学习系列目录与导航 README"
```

---

### Task 2: 第一篇 — Bloc 基础认知篇

**Files:**
- Create: `Flutter/Bloc/1-Bloc基础认知篇.md`

- [ ] **Step 1: 编写完整文档**

文档结构要求：
1. `# 第一篇：Bloc 基础认知篇` 标题
2. `## 学习目标` — 列出 3-4 个可衡量的目标
3. `## 为什么需要状态管理` — 用生活类比（如「厨房传菜口」）解释 setState 的局限，包含：
   - 嵌套灾难（代码缩进问题）
   - 状态提升的边界（什么时候该提、什么时候不该提）
   - 业务逻辑与 UI 解耦的诉求
4. `## Bloc 的设计哲学` — 用「餐厅点餐流程」类比解释：
   - 响应式编程：菜单变化 → 顾客自动看到
   - 事件驱动：顾客下单（Event）→ 后厨做菜（Bloc）→ 上菜（State）
   - 单向数据流：画箭头图（顾客 → 下单 → 后厨 → 菜品 → 顾客）
5. `## Bloc 家族图谱` — 表格对比 `Bloc` vs `Cubit`，列出：
   - 是否有 Event
   - 学习曲线
   - 适用场景
   - 代码量
   简述 `flutter_bloc` 生态（`hydrated_bloc`、`replay_bloc`）一句话用途
6. `## 与主流方案对比` — 表格对比 Bloc / Provider / Riverpod / Redux / MobX，维度：
   - 学习曲线
   - 样板代码量
   - 是否支持时间旅行调试
   - 社区活跃度
   - 推荐场景
   附「选型决策树」文字版（Mermaid flowchart）
7. `## 常见错误与边界认知` — 列出 3-4 个初学者误区
8. `## 最佳实践 checklist` — 可勾选的列表

**约束：**
- 所有类比必须是中国日常生活场景（餐厅、快递、厨房等）
- 禁止出现未定义的类名或函数名
- Mermaid 图表至少 2 个
- 总字数控制在 3000-5000 字

- [ ] **Step 2: Commit**

```bash
git add Flutter/Bloc/1-Bloc基础认知篇.md
git commit -m "feat(bloc): 第一篇 Bloc 基础认知篇"
```

---

### Task 3: 第二篇 — Cubit 快速上手篇

**Files:**
- Create: `Flutter/Bloc/2-Cubit快速上手篇.md`

- [ ] **Step 1: 编写完整文档**

文档结构要求：
1. `# 第二篇：Cubit 快速上手篇` 标题
2. `## 学习目标`
3. `## Cubit 最小可用示例` — 从零写一个 `CounterCubit`：
   - 完整 Dart 伪代码（类定义、构造函数、方法、调用示例）
   - 解释 `emit()` 的本质：「喊一嗓子通知所有人」
   - 状态不可变：用「快递单号一旦打印不能涂改」类比，展示 `copyWith` 模式
4. `## 在 Widget 树中接入 Cubit` — 解释：
   - `BlocProvider`：「在 Widget 树上挂一个篮子，子孙都能拿到」
   - `BlocBuilder` / `BlocListener` / `BlocConsumer` 的分工对比表
   - `context.read<T>()`（拿一次） vs `context.watch<T>()`（持续监听） vs `context.select<T>()`（只听一部分）— 用「订报纸」类比
5. `## 状态类的设计模式` — 三种写法对比：
   - 普通类 + 手写 `copyWith` + `==` / `hashCode`
   - 引入 `equatable`（为什么需要？用「判断两杯水是否一样」类比）
   - 引入 `freezed`（什么时候值得引入？）
   - 空状态设计：`Initial / Loading / Success / Failure` — 用「快递物流状态」类比
6. `## 核心代码实战：用户登录页` — 完整伪代码：
   - `LoginState`（字段：email, password, isLoading, error, isSuccess）
   - `LoginCubit`（方法：emailChanged, passwordChanged, submit）
   - `LoginPage`（BlocProvider + BlocConsumer + 表单 UI）
   - 注释解释「为什么这样写」
7. `## 工作原理（Mermaid 流程图）` — 展示：
   - 用户输入 → Cubit.emit → Stream → BlocBuilder → UI 重建
8. `## 常见错误与边界认知`
9. `## 最佳实践 checklist`

**约束：**
- 伪代码必须自洽：用到的类必须给出定义
- `copyWith` 必须写完整实现
- 每段代码配「为什么」注释
- 总字数控制在 4000-6000 字

- [ ] **Step 2: Commit**

```bash
git add Flutter/Bloc/2-Cubit快速上手篇.md
git commit -m "feat(bloc): 第二篇 Cubit 快速上手篇"
```

---

### Task 4: 第三篇 — Bloc 事件驱动深度篇

**Files:**
- Create: `Flutter/Bloc/3-Bloc事件驱动深度篇.md`

- [ ] **Step 1: 编写完整文档**

文档结构要求：
1. `# 第三篇：Bloc 事件驱动深度篇` 标题
2. `## 学习目标`
3. `## Event 的设计艺术` — 解释：
   - 语义化命名：`CounterIncrementPressed` vs `increment` — 用「餐厅点餐时说『我要一份红烧肉』而不是『来个肉』」类比
   - 空事件 vs 带参数事件
   - Event 的不可变性：为什么 Event 也要 `Equatable`？
4. `## 从 mapEventToState 到 on<Event> 的演进` — 解释：
   - 旧版 API 的 Stream 扁平化写法（`mapEventToState` yield）
   - 新版 `EventHandler` 的优势（类型安全、并发控制）
   - `emit` 在事件处理器中的边界（什么情况下会报错？）
5. `## Transition 与 Change` — 解释：
   - `Transition` 的数据结构：画一个 JSON/对象结构图
   - `onTransition` vs `onChange`：前者知道「为什么变」（Event），后者只知道「变了」
   - `BlocObserver` 实战代码：全局打印日志、埋点上报
6. `## 核心代码实战：复杂表单（带校验与分步提交）` — 完整伪代码：
   - `FormEvent` 抽象类 + `FormFieldChanged` / `FormSubmitted` / `FormValidated`
   - `FormState`（多字段 + 校验错误 Map + 当前步骤 + 总步骤）
   - `FormBloc`（`on<FormFieldChanged>` 做校验，`on<FormSubmitted>` 做提交，支持分步 Wizard）
   - `WizardFormPage`（Stepper + BlocBuilder 根据 `currentStep` 渲染不同页面）
   - 注释解释「为什么」
7. `## 工作原理（Mermaid 流程图）` — 展示：
   - Event 投递 → 事件队列 → EventHandler → emit → Transition → State 更新 → BlocBuilder 重建
   - 与 Cubit 的流程对比图（Cubit 少了 Event 层）
8. `## 常见错误与边界认知`
9. `## 最佳实践 checklist`

**约束：**
- 必须对比旧版 `mapEventToState`（yield）和新版 `on<Event>`（emit）
- `BlocObserver` 必须给出可运行的伪代码
- 表单实战必须展示字段级校验和跨字段校验
- 总字数控制在 5000-7000 字

- [ ] **Step 2: Commit**

```bash
git add Flutter/Bloc/3-Bloc事件驱动深度篇.md
git commit -m "feat(bloc): 第三篇 Bloc 事件驱动深度篇"
```

---

### Task 5: 验证三篇文档完整性

**Files:**
- Read: `Flutter/Bloc/README.md`
- Read: `Flutter/Bloc/1-Bloc基础认知篇.md`
- Read: `Flutter/Bloc/2-Cubit快速上手篇.md`
- Read: `Flutter/Bloc/3-Bloc事件驱动深度篇.md`

- [ ] **Step 1: 结构校验**

逐项检查每篇文档是否包含：
- [ ] 标题格式正确（`# 第X篇：XXX`）
- [ ] 「学习目标」章节存在
- [ ] 「核心概念」章节存在且包含生活类比
- [ ] 「工作原理」章节存在且包含 Mermaid 流程图
- [ ] 「核心代码实战」章节存在且代码自洽（无未定义类/函数）
- [ ] 「常见错误与边界认知」章节存在
- [ ] 「最佳实践 checklist」章节存在

- [ ] **Step 2: 交叉引用校验**

检查三篇之间的引用是否一致：
- [ ] README 中的篇目标题与实际文件名一致
- [ ] 第二篇提到第一篇概念时，描述不矛盾
- [ ] 第三篇提到第二篇 Cubit 时，描述不矛盾

- [ ] **Step 3: 质量自检**

根据 CLAUDE.md 写作规范检查：
- [ ] 大白话 + 生活类比，无术语堆砌
- [ ] 代码自洽，无未定义符号
- [ ] 注释讲「为什么」而非「是什么」
- [ ] Mermaid 图表抓主干，不过度细节
- [ ] 源码/伪代码每块不超过 40 行（长代码分块展示）
- [ ] 无过时 API（如未使用旧版 Bloc API 作为推荐写法）

---

## Spec Coverage 自查

| 大纲要求 | 对应任务 | 状态 |
|---------|---------|------|
| 第一篇：基础认知（为什么需要、设计哲学、家族图谱、方案对比） | Task 2 | ✅ 已覆盖 |
| 第二篇：Cubit 上手（最小示例、Widget 接入、状态类设计、登录实战） | Task 3 | ✅ 已覆盖 |
| 第三篇：Bloc 事件驱动（Event 设计、新旧 API 演进、Transition、表单实战） | Task 4 | ✅ 已覆盖 |
| 统一文档结构（学习目标/核心概念/工作原理/实战/错误/checklist） | All | ✅ 已约束 |
| 大白话+生活类比 | All | ✅ 已约束 |
| Mermaid 流程图 | Task 2,3,4 | ✅ 已约束 |
| 伪代码自洽 | Task 3,4 | ✅ 已约束 |
| README 导航 | Task 1 | ✅ 已覆盖 |

## Placeholder 扫描

- [x] 无 "TBD" / "TODO" / "implement later"
- [x] 无 "Add appropriate error handling" 等模糊描述
- [x] 无 "Similar to Task N" 引用
- [x] 所有步骤包含具体内容和命令

## Type/命名一致性检查

- [x] `CounterCubit` / `LoginCubit` / `FormBloc` 命名一致
- [x] `BlocProvider` / `BlocBuilder` / `BlocListener` / `BlocConsumer` 拼写一致
- [x] `emit` / `on<Event>` / `Equatable` 拼写一致
- [x] `Transition` / `Change` / `BlocObserver` 拼写一致

---

**Plan complete and saved to `docs/superpowers/plans/2025-05-27-flutter-bloc-doc-top3.md`.**

**Two execution options:**

**1. Subagent-Driven (recommended)** — I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** — Execute tasks in this session using executing-plans, batch execution with checkpoints

Which approach do you prefer?
