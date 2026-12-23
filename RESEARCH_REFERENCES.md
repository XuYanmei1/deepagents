# AdaptiveHarness 相关工作、参考论文与开源项目

> 核查日期：2026-12-23。本文依据公开网页、官方文档、仓库 README / 部分源码和论文摘要整理，并未完整复现论文或运行上游测试。后续应在源码版本锁定后检查具体实现，下载相关论文通读方法与实验部分。研究贡献和工程成果必须以真实实验为准。

## 1. 参考关系总览

AdaptiveHarness 不是直接复制某个项目或论文，而是将已有的 Agent 上下文管理思想转化为 Deep Agents 的可插拔、面向证据型长程任务的工程策略。以下是此前讨论中涉及的研究，以及本次重新核查后补充的资料。

| 拟自研机制 | 直接参考 | 本项目计划做什么 | 不应宣称的内容 |
|---|---|---|---|
| 任务感知自适应压缩 | Deep Agents 默认压缩/主动 compact；ACON；The Complexity Trap；ACM | 根据公开任务状态、相关性、冗余和预算，选择去重、遮蔽、提取、卸载或摘要 | 首次提出动态压缩、首次实现 LLM 摘要 |
| 结构化证据保护 | Anthropic structured note-taking；MemGPT；MemTrace | 当前约束与外部事实分层、来源指针、版本冲突、压缩前后完整性检查 | 首次提出分层记忆或可溯源记忆 |
| 主动上下文恢复 | Deep Agents 历史归档；ACM；PaMER；MemTrace | 以已知任务状态和缺失字段触发有限恢复，优先规则与检索，不训练模型 | 首次提出历史召回或证据恢复 |
| 可复现评估 | Deep Agents Evals；The Complexity Trap；Beyond Token Savings；压缩综述 | 自动评分、简单强基线、全调用成本、消融和适用场景分析 | 论文中的收益就是自己的收益 |

## 2. 工程基座与官方技术资料（U 系列）

### U1 — LangChain Deep Agents

- 仓库：https://github.com/langchain-ai/deepagents
- Python 概览：https://docs.langchain.com/oss/python/deepagents/overview
- 架构：https://github.com/langchain-ai/deepagents/blob/main/libs/ARCHITECTURE.md
- Release：https://github.com/langchain-ai/deepagents/releases

**用途：** 本项目唯一主要 Harness 基座。优先阅读 SDK 创建入口、默认 middleware 装配、后端、子 Agent 和模型调用链。Deep Agents 提供工具循环之外的上下文管理与执行能力，底层复用 LangChain 和 LangGraph。

### U2 — Deep Agents Context Engineering / Customization

- https://docs.langchain.com/oss/python/deepagents/context-engineering
- https://docs.langchain.com/oss/python/deepagents/customization
- https://docs.langchain.com/oss/python/deepagents/profiles
- https://docs.langchain.com/oss/python/langchain/middleware/overview

**用途：** 确认已有能力、覆盖默认中间件、状态范围、不同子 Agent 的继承方式、模型 profile 与缓存。当前文档已描述默认中间件实例替换，因此优先扩展而非大改底层。

### U3 — Context Management for Deep Agents（LangChain 技术文章）

https://www.langchain.com/blog/context-management-for-deepagents

**用途：** 理解现有大工具结果卸载、旧工具参数卸载与摘要的分层机制，以及为什么要做专门的上下文管理评估。本文中的历史默认值不直接等同于当前锁定版本默认值。

### U4 — Autonomous Context Compression（LangChain 技术文章）

https://www.langchain.com/blog/autonomous-context-compression

**用途：** 原项目已经允许 Agent 在合适时机主动压缩，不可将“添加自动/主动压缩”描述为创新。自研重点是可测量的任务感知决策、证据保护与策略选择，而非添加一个 compact tool。

### U5 — SummarizationMiddleware 源码

https://github.com/langchain-ai/deepagents/blob/main/libs/deepagents/deepagents/middleware/summarization.py

**用途：** 阅读当前摘要触发、保留逻辑、历史归档和工具触发压缩的关系。实际开发用固定 commit 下的文件和测试，不能只参考 main 的变化中代码。

### U6 — Deep Agents 官方评估资料

- 源码：https://github.com/langchain-ai/deepagents/tree/main/libs/evals
- README：https://github.com/langchain-ai/deepagents/blob/main/libs/evals/README.md
- How We Build Evals：https://www.langchain.com/blog/how-we-build-evals-for-deep-agents
- How We Benchmark Deep Agents：https://www.langchain.com/blog/how-we-benchmark-deep-agents
- Context Retrieval Evals：https://github.com/langchain-ai/deepagents/tree/main/libs/evals/datasets/context-retrieval-evals

**用途：** 优先复用上游专项测试与公开任务；学习如何用行为轨迹与可验证指标定位问题。Context Retrieval Evals 的 README 描述了 30 个多文件检索任务和上游 LLM Judge；它适合测试检索推理，不保证足够多的压缩事件。正式实验仍需自建专项集。

### U7 — Effective Context Engineering for AI Agents（Anthropic，2025）

https://www.anthropic.com/research/effective-context-engineering-for-ai-agents

**主要思想：** 为长程 Agent 管理高价值上下文，通过压缩、外部结构化笔记与子 Agent 隔离维持工作连续性。

**对应本项目：** 分层保护目标、约束、证据和工作信息；压缩只是一环，保留与恢复同样重要。本文是工程技术文章，不是学术论文。

### U8 — 官方 UI 与前端文档

- 旧 Web UI：https://github.com/langchain-ai/deep-agents-ui （仓库显示 2026-06-28 归档）
- 当前前端文档源：https://github.com/langchain-ai/docs/blob/main/src/oss/deepagents/frontend/overview.mdx
- Agent Chat UI 参考：https://github.com/langchain-ai/agent-chat-ui

**用途：** 借鉴真实事件、文件与任务流式呈现。归档项目不保证适配当前 SDK；不作为硬依赖。优先测试官方当前文档推荐方案；失败则用 React + FastAPI/SSE 实现小型工作台。这个修订不改变项目核心技术和前后端交付目标。

## 3. 核心论文（P 系列）

### P1 — ACON: Optimizing Context Compression for Long-horizon LLM Agents

- Kang 等，arXiv 2025-10，ICML 2026（PMLR 306）
- 论文：https://arxiv.org/abs/2510.00615
- 正式会议页面：https://proceedings.mlr.press/v306/kang26b.html
- 阅读优先级：最高（自适应压缩）

**方法：** 同时关注环境观察与历史消息的压缩；通过全上下文成功而压缩版本失败的配对轨迹，分析信息丢失原因并更新压缩指导；研究小模型压缩器的蒸馏。

**本项目借鉴：** 从基线失败案例反推哪些信息不能删，针对不同信息类型选择策略，用对照实验调试规则。

**差异：** 我们暂不做压缩指导的完整自动优化、蒸馏或训练；重点是 Deep Agents middleware 中的轻量运行时策略和可追溯证据。论文报告的收益不作为本项目目标实测值。

### P2 — The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management

- Lindenbauer 等，arXiv 2025-08；NeurIPS 2025 DL4Code workshop 相关工作
- 论文：https://arxiv.org/abs/2508.21433
- JetBrains Research 开源代码：https://github.com/JetBrains-Research/the-complexity-trap
- 公开轨迹：https://huggingface.co/datasets/JetBrains-Research/the-complexity-trap
- 阅读优先级：最高（低成本基线与策略选择）

**方法：** 在软件工程 Agent 中比较保留原始历史、遮蔽旧工具观察、模型摘要等策略，检验更复杂的压缩是否真的带来更好的质量和成本权衡。

**本项目借鉴：** 将简单 Observation Masking 作为对照组；低价值工具结果优先用廉价规则处理，避免每次都额外调用摘要模型。公开轨迹可用于分析典型信息膨胀现象（先核实许可）。

**差异：** 原研究的软件工程实验不能直接外推到本项目文档研究任务。我们需要在相同 Deep Agents 基座和固定语料中重新比较，不能把原论文结果写成自己实验成绩。

### P3 — MemGPT: Towards LLMs as Operating Systems

- Packer 等，arXiv 2023-10
- 论文：https://arxiv.org/abs/2310.08560
- 项目研究站点：https://research.memgpt.ai/
- 阅读优先级：高（分层上下文/外部记忆思想）

**方法：** 借鉴操作系统的内存分层，让模型有限窗口与外部存储交互，以处理超过单次上下文容量的数据。

**本项目借鉴：** Protected / Working / Archive 分层的思想来源之一。信息是否重要与是否必须永久放入 prompt 是不同问题。

**差异：** 本项目只针对单个长程任务中的上下文生命周期和证据索引，不复现完整的通用长期记忆操作系统，也不声称三层命名是全新理论。

### P4 — ACM: Agentic Context Management for Long Horizon Tasks

- Li 等，arXiv 2026-07（预印本）
- 论文：https://arxiv.org/abs/2607.23809
- 代码：https://github.com/lixiaochuan2020/agentic-context-management
- 阅读优先级：高（主动控制与归档恢复）

**方法：** 为 Agent 提供上下文编辑工具，使其自主决定压缩时机，将被移出的内容保存在外部记忆中并按需查询；还研究通过后训练改善相关行为。

**本项目借鉴：** 压缩策略与恢复策略联动，归档后保留可访问性，允许 Agent 根据任务状态恢复信息。

**差异：** 使用公开运行时状态、规则与检索机制，不采用论文的完整后训练流程；在 Deep Agents 默认主动 compact 已存在的情况下，须验证具体额外策略的收益。外部存档不等于任何模型都能无损理解恢复后的内容。

### P5 — Memory Control Signals Emerge Before Action in Long Horizon Agents（PaMER）

- Wang 等，arXiv 2026-09（预印本）
- 论文：https://arxiv.org/abs/2609.27286
- 阅读优先级：高（恢复时机）

**方法：** 研究 Agent 动作之前的模型内部表示中是否存在压缩和召回需求信号；提出结合状态引导的压缩与外部证据检索的方法，及更细粒度证据选择。

**本项目借鉴：** 在下一步动作或生成报告之前识别缺失字段，而不只是等到超过 Token 阈值再处理；恢复尽量限制在当前任务需要的证据。

**差异：** 本项目采用云端 API，通常无法访问模型 hidden states，不会复现内部表示探测。只使用外部可观察的目标、待办、工具状态和检索需求做近似决策，不称作复现 PaMER。

### P6 — MemTrace: State-Consistent Memory for Long-Horizon Coding Agents

- Xu 等，arXiv 2026-10（预印本）
- 论文：https://arxiv.org/abs/2610.04838
- 阅读优先级：高（证据来源、状态一致性）

**方法：** 针对 Coding Agent 的历史证据可能因代码仓库变化而失效的问题，维护带来源与依赖的执行历史，在恢复前检查证据与当前状态的一致性。

**本项目借鉴：** Evidence 的来源指针、hash、版本、状态及失效检查。不能只因为某条信息历史上存在就当作当前事实使用。

**差异：** 本项目第一版以固定文档与结构化数据为主，仅实现轻量证据索引与版本管理；不构建完整 Memory Trace Graph，也不把编码基准上的结果迁移为自身结论。

### P7 — Beyond Token Savings: A Systematic Study of Context Compression in LLM Agents

- Satish 等，arXiv 2026-09（预印本）
- 论文：https://arxiv.org/abs/2609.32961
- 阅读优先级：高（实验指标设计）

**方法：** 系统比较不同压缩对象、时机与强度的执行结果，说明输入 Token 减少可能伴随延迟增加；任务、模型和策略之间存在交互。

**本项目借鉴：** 不能只看峰值窗口或输入 Token，要计入全部辅助调用、回读、重试、缓存、端到端延迟和实际费用。简单方法和动态方法都需实测。

### P8 — Context Compression for LLM Agents: A Survey of Methods, Failure Modes, and Evaluation

- Wang 等，EMNLP 2026
- 论文页面：https://aclanthology.org/2026.emnlp-main.2396/
- 阅读优先级：最高（全局研究框架，本次补充）

**主要思想：** 将 Agent 压缩按对象、机制、控制策略分类，并区分决策前错误、压缩中的信息损失、压缩后访问失败等问题。

**本项目借鉴：** 三个核心贡献恰好覆盖“如何做决策、如何保护信息、如何恢复信息”三个阶段。这是组织问题和实验的有用框架，也进一步说明相关问题已有人研究，不能声称首创。

## 4. 数据集与开源评估资源（D 系列）

| 编号 | 数据来源 | 用途 | 取舍 |
|---|---|---|---|
| D1 | [Deep Agents Context Retrieval Evals](https://github.com/langchain-ai/deepagents/tree/main/libs/evals/datasets/context-retrieval-evals) | 30 个跨文件信息检索任务，官方 Harbor 适配与 LLM Judge | 首选公开集；Mac 先跑一条；不要当成专门压缩基准 |
| D2 | [LongMemEval](https://github.com/xiaowu0162/longmemeval) / [HF](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned) | 500 个长期记忆问题；信息提取、多会话理解与更新 | 公开备选；固定子集、适配数据格式并注明非全量成绩 |
| D3 | [BrowseComp-Plus](https://github.com/texttron/BrowseComp-Plus) | 固定约十万文档的深度研究检索评估 | 进阶；语料与索引资源、judge 成本先测，不做硬依赖 |
| D4 | [The Complexity Trap 轨迹](https://huggingface.co/datasets/JetBrains-Research/the-complexity-trap) | 研究压缩、遮蔽的真实历史轨迹 | 参考及可选离线回放，不直接等价于本项目端到端成绩 |
| D5 | [LongMemEval-V2](https://github.com/xiaowu0162/LongMemEval-V2) | 长 Agent 历史轨迹记忆检索 | 后续备选；其原始实验模型和环境可能超出 Mac 目标，勿强制复现 |
| D6 | AdaptiveContextBench（拟自建） | 压缩前后证据、约束、恢复与冗余专项 | 30–60 个独立案例为目标；生成器、split、答案和评分脚本可复现 |

D6 尚不存在，本项目需要自己生成。其他数据下载前检查许可、版本与本地兼容性。若只运行公开集的固定子集，必须给出实际案例 ID、样本数和适配方式；不要声称完成全量官方 Benchmark 或排行榜成绩。

## 5. 推荐阅读顺序（不必等读完所有论文再开发）

| 时间 | 阅读资料 | 需要产出什么 |
|---|---|---|
| 环境与源码阶段 | U1、U2、U3、U5 | 明白 Deep Agents 已有哪些机制；画出 model request / middleware / state 调用链 |
| 基线阶段 | U6、P2、P7、P8 | 设计 5–10 个测试、简单强基线与全成本指标 |
| 自适应压缩阶段 | P1、P2、U4 | 压缩策略选择、触发条件和低成本对照 |
| 证据保护阶段 | U7、P3、P6 | 分层数据模型、证据来源与版本一致性 |
| 主动恢复阶段 | P4、P5、P6 | 恢复时机、信息需求、检索预算与失败回退 |
| 正式评估 | D1、D2、P7、P8 | 公开验证、专项消融、限制说明 |

论文阅读建议：先摘要与引言定位问题，再方法部分找输入/输出/决策变量，最后看实验的 baseline、数据、成本口径和失败案例。每篇记下“已有方法 / 可借鉴内容 / 与本项目的具体区别 / 可验证的假设”四项；不要照抄论文的数值作为目标结果。

## 6. 如何表述真正的创新点

目前准确表述：**借鉴已有长程 Agent 上下文压缩、分层记忆与证据召回研究，针对 Deep Agents 的实际执行链设计并评估一种任务感知、来源可追溯、可插拔的上下文管理策略。** 该策略能否比原有策略更优，以及是否有足够差异化，需要锁定源码、核对相关工作并通过真实基线和对照实验确认。

如果想进一步提高研究深度，优先回答一个具体问题：在固定输入预算下，结构化证据保护和缺失触发恢复是否能在不明显增加额外模型调用的情况下，改善长程研究任务的精确事实正确率？然后用真实任务、简单基线和消融实验验证。不要以新增模块数量、论文数量或虚构性能作为项目亮点。
