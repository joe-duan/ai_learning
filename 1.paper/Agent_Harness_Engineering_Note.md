# Agent Harness Engineering: A Survey — 综述笔记

> TMLR投稿，64页，匿名作者
> 阅读日期：2026-05-28


## 一、核心思想

**一句话概括：** Agent 在实际生产中的可靠性，瓶颈不在底层模型，在引擎（Harness）层。

### 三个支撑证据

| 证据 | 发现 |
|------|------|
| 1. Bölük 2026a | 只改工具调用格式（不改模型），编程 benchmark 提升 10% |
| 2. Trivedy 2026 | 只改 prompt + 中间件（不改模型），Terminal-Bench 提升 13.7% |
| 3. Meta-Harness | 全自动优化 Harness（不调权重），Terminal-Bench 76.4% 超人工方案 |

**结论：模型是必要条件，Harness 是充分条件。**

### 为什么叫 Harness（马具）

```
模型（DeepSeek）             ← 大脑，负责思考
     │
  ───┴───
  Harness（框架层）          ← 神经和肌肉，负责执行
  ───┬───
     │
 工具（terminal/浏览器）      ← 手脚，负责干活
```

- 没有 Harness：模型只能回答文字，不能动手干活
- 有 Harness：模型可以调用工具、读写文件、执行代码
- Hermes Agent 本身就是一个 Agent Harness 的实例


## 二、Agent 工程的三个演化阶段

| 阶段 | 重点 | 当前状态 |
|------|------|---------|
| Phase 1: Prompt Engineering | 用更好的 prompt 让模型表现更好 | 已成熟 |
| Phase 2: Context Engineering | 管理上下文窗口、记忆、RAG | 快速发展中 |
| Phase 3: Harness Engineering | 把七层作为一个系统工程来设计 | **当前阶段** |

当前整个行业处于 Phase 2 → Phase 3 的过渡期。


## 三、ETCLOVG 七层分类法（论文核心贡献）

| 层级 | 功能 | Hermes Agent 对应 |
|------|------|------------------|
| **E** - Execution Environment | 执行环境（沙箱/容器/隔离） | terminal 工具，macOS/Linux |
| **T** - Tool Interface | 工具接口（API注册/调用/发现） | toolset / registry |
| **C** - Context Management | 上下文管理（短期/长期/记忆） | memory + context compression |
| **L** - Lifecycle/Orchestration | 生命周期编排（循环/分层/多Agent） | agent循环 + delegate_task |
| **O** - Observability | 可观测性（追踪/监控/成本） | TUI状态栏 + tiktoken/gptcache |
| **V** - Verification/Evaluation | 验证评估（基准/测试/回归） | 复盘系统 + 持仓看板 |
| **G** - Governance | 治理（安全/权限/审计） | yolo模式 + 命令审批 |

> 论文特别强调 **O（可观测性）**和 **G（治理）**应作为独立层级，而非 Lifecycle 的附属功能。


## 四、完整行文框架（论文结构）

### §1 引言（3页）
- 1.1 核心论点：Harness > Model
- 1.2 研究与实践的差距
- 1.3 三个主要贡献（概念 + 分类 + 实证）

### §2 方法论与分类体系（5页）
- 2.1 Agent 系统的演化史
- 2.2 三个工程阶段（Prompt → Context → Harness）
- 2.3 **ETCLOVG 七层分类法 ← 全文核心**
- 2.4 - 2.8 论文范围 / 项目筛选 / 编码方法 / 局限性
- 2.9 170+ 项目的汇总分析

### §3 Execution Environment 执行环境（~6页）
- 3.1 范围与概念
- 3.2 沙箱类别（容器 / VM / 浏览器 / 远程 / 无服务器等）
- 3.3 威胁模型与沙箱逃逸
- 3.4 部署模式
- 3.5 总结

### §4 Tool Interface 工具接口（~5页）
- 4.1 协议与接口标准
- 4.2 工具描述 / 发现 / 选择
- 4.3 工具增强训练与集成
- 4.4 可扩展性与会话管理

### §5 Context Management 上下文管理（~8页，最长章节）
- 5.1 为什么上下文需要工程化
- 5.2 从 Prompt 工程到 Context 工程
- 5.3 短期：活动窗口管理
- 5.4 中期：会话状态与跨运行持久化
- 5.5 长期：持久化记忆系统
- 5.6 长程技术：100+ 轮对话保持一致性
- 5.7 上下文漂移与当前方法的局限

### §6 Lifecycle / Orchestration 生命周期编排（~7页）
- 6.1 循环状态管理
- 6.2 单循环架构
- 6.3 分层编排（Hierarchical）
- 6.4 团队编排（多 Agent 协作）

### §7 Observability 可观测性（~4页）
- 7.1 追踪与监控平台（Langfuse / OpenTelemetry 等）
- 7.2 Agent 专用运维平台
- 7.3 成本追踪与优化（GPTCache / TensorZero 等）
- 7.4 可靠性工程

### §8 Verification / Evaluation 验证评估（~4页）
- 8.1 任务与基准测试（SWE-bench / Terminal-Bench 等）
- 8.2 执行前验证
- 8.3 受控执行与追踪捕获
- 8.4 多层次判断与失败归因
- 8.5 持续回归与部署反馈

### §9 Governance 治理（~3页）
- 9.1 权限引擎
- 9.2 网关与审计
- 9.3 安全策略

### §10-11 跨层综合分析（~8页）

三个关键权衡：

| 权衡 | 说明 |
|------|------|
| **Cost-Quality-Speed Trilemma** | 成本 / 质量 / 速度，三者无法同时最优 |
| **Capability-Control Tradeoff** | Agent 能力越强，越难安全控制 |
| **Harness Coupling** | Harness 和模型耦合越紧，升级越困难 |

### §12 开放问题与未来方向（~3页）

1. **标准化接口** — 缺少统一的 Harness API 标准
2. **评估体系** — 当前基准测试覆盖面有限
3. **安全对齐** — Harness 层的安全问题尚未系统研究
4. **自适应 Harness** — 根据任务自动选择最优 Harness 配置
5. **跨模型可移植** — Harness 应在不同模型间可移植

### 参考文献（~8页）
引用 170+ 开源项目和论文


## 五、对你（供应链 + AI Coding）的启示

你正在搭的供应链 AI 项目，本质上就是在做一个 Agent Harness。

论文框架可以直接用来指导你的项目设计：

| 层级 | 你的供应链 AI 项目对应 |
|------|----------------------|
| E - 环境 | py311 + akshare + 你的数据文件 |
| T - 工具 | 封装供应链函数（拉数据 / 算预测 / 出报告） |
| C - 上下文 | 持仓记忆 + 复盘 CSV + 学习计划文档 |
| L - 编排 | 先查数据 → 分析 → 输出结论的工作流 |
| O - 观测 | token 消耗监控（已装 tiktoken） |
| V - 验证 | 你的复盘系统 + 持仓看板校验 |
| G - 治理 | 数据访问权限、命令审批 |

> 论文建议优先关注 **O** 和 **V** 层（可观测性和验证），这两层在当前生态中最薄弱，但恰好你已经在做（复盘 + token 监控），这是你的优势。
