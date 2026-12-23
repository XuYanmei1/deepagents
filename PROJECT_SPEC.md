# AdaptiveHarness 项目需求与技术设计说明书

> 版本：v1.0（目标版 / 开发前设计）  
> 制定日期：2026-12-23  
> 目标用户：项目开发者、Codex、代码审查者、求职面试官  
> 状态：方案已确定，尚未执行本地基线实验；算法参数、源码扩展点与优化效果均待验证。

## 0. 如何使用这份文档

本文件是项目的需求与设计基准，配套阅读 [RESEARCH_REFERENCES.md](RESEARCH_REFERENCES.md) 和 [adaptive_harness/AGENTS.md](adaptive_harness/AGENTS.md)。后者是 Codex 的开发行为规范。先完成阶段 0、1，再进行核心功能修改；不要将所有规划功能一次性交给 Codex 实现。任何与锁定版本不一致的接口，以实际源码和测试为准，记录差异再修改方案。

本文中“已有”表示公开资料描述的上游能力，尚需在锁定提交确认；“拟实现”表示本项目设计；“验收目标”不是实验结论。所有示例数据均为虚构测试样本，不代表真实项目数据或实测结果。

## 1. 项目基本信息

| 项目 | 内容 |
|---|---|
| 英文名 | AdaptiveHarness |
| 中文名 | 基于 Deep Agents 的长程智能体自适应上下文管理与执行优化系统 |
| 项目形式 | 基于 LangChain Deep Agents 的源码学习、可插拔扩展与必要的最小源码改造 |
| 主要方向 | Harness Engineering / Context Engineering |
| 应用场景 | 长程研究、固定文档语料检索、结构化报告生成 |
| 核心产物 | Adaptive Context Engine + Adaptive Context Benchmark + 本地可视化工作台 |
| 开发环境 | macOS，Apple M3 Pro，18 GB 统一内存；全程本机开发与评估 |
| 模型 | 云端支持工具调用的 LLM API；不要求 CUDA、独立 GPU、本地模型训练 |
| 开发方式 | 开发者与 Codex 协作；开发者掌握设计、代码、测试和实验结果 |
| 项目基座 | https://github.com/langchain-ai/deepagents |
| 时间目标 | 2027-01-31 核心引擎，02-14 功能冻结，02-21 完整交付，02-28 最晚进入面试阶段 |

### 1.1 一句话定位

研究如何让长程 Agent 在有限上下文预算内，尽量保留任务所需的关键信息，并通过按需恢复降低无效模型输入和重复工具操作；将策略实现为 Deep Agents 中间件，并以可复现的实验验证质量、成本与效率之间的权衡。

### 1.2 主要研究问题

在相同模型、任务、工具、运行预算和 Deep Agents 基座下，任务感知的上下文压缩与证据恢复策略，是否能相比原始策略降低整体执行成本，同时维持任务成功率与关键事实的正确性？在哪些场景有效，在哪些场景失效？

### 1.3 成果边界

这是个人工程优化项目，不是训练新的基础模型，不以学术首创为要求，不宣称全网没有人解决这些问题。求职成果应体现本人实际完成的决策策略、代码和实验。若优化未达预期，仍如实交付失败分析，不得宣传未经证明的性能优势。

## 2. 背景与问题定义

Agent 在反复调用工具、读取文件、委派子任务时，输入给模型的消息、工具结果、系统指令和工具定义会不断占据上下文。更长窗口不能自动保证更好的信息利用效率。上下文工程关注模型在每次调用时看到什么、以何种结构看到，以及如何从外部存储按需恢复信息。

### 2.1 待验证的痛点

| 编号 | 问题假设 | 可观察现象 | 可能后果 |
|---|---|---|---|
| H1 | 历史工具结果包含大量冗余，固定容量触发可能不够及时 | 重复内容、长输出、多轮输入增长 | 累计输入 Token 和费用增加 |
| H2 | 摘要不能稳定保留后续需要的精确事实与约束 | 压缩前后版本号、数值、来源、限制条件缺失或变化 | 答案错误、遗漏用户约束 |
| H3 | 已归档信息不会总在正确时机被模型主动读取 | 后续步骤缺少证据，重复读取/检索，或猜测答案 | 额外调用、失败或无根据结论 |
| H4 | 节省输入 Token 并不一定降低端到端成本 | 额外摘要、检索、回读和重试 | 延迟、总成本不降反升 |

上述是有研究依据的候选问题，不是对当前 Deep Agents 的已证实缺陷。阶段 1 必须记录真实运行轨迹，确认至少一个值得优化的场景，并形成问题复现报告。若找不到可重复的失败或低效现象，缩小/调整假设，不能为了预设创新点故意削弱原始版本。

### 2.2 上游已有能力与我们的区别

依据官方架构、上下文文档及公开源码（参考资料 U1–U6），Deep Agents 在 LangChain Agent Loop 和 LangGraph Runtime 上装配了默认 Harness 能力；它不是另造一套图运行时。

| 上游已具备的能力 | 本项目不重复发明 | 拟优化的具体决策 |
|---|---|---|
| 自动摘要、主动 compact 工具、可配置阈值 | 不把“支持上下文压缩”当创新 | 何时压缩、哪些片段、如何根据任务和成本选择处理方式 |
| 大型工具结果/历史内容卸载、后端文件系统 | 不重写所有文件工具 | 在归档中维护来源可追溯的证据索引，按信息需求选取片段 |
| 子 Agent 的独立上下文 | 不开发新的多 Agent 调度系统 | 统计调用树用量；必要时传递经过授权的证据引用 |
| Skills、Memory、提示缓存 | 复用上游 | 保持兼容，测量缓存对成本比较的影响 |
| 中间件与扩展接口 | 不另建 Agent Loop | 可配置、可关闭的策略组件及完整决策日志 |

## 3. 技术贡献（拟实现）

项目仅围绕一条技术主线：**任务感知且证据保真的上下文管理**。

1. 自适应压缩策略：将容量、信息相关性、冗余、任务阶段和预算联合纳入选择；同一预算下优先采用低开销操作，必要时再摘要。
2. 结构化证据保护：在消息之外维护任务约束、精确事实、来源指针和状态，检查压缩前后的有效信息覆盖；关键事实保留原文指针，避免只剩摘要。
3. 主动上下文恢复：依据当前任务与已知信息需求查找缺失证据，在后续模型调用前有限度地恢复正确版本，控制重复恢复和成本。

四个工程模块（Profiler、Compression、Evidence、Recovery）支持上述三个贡献；评估与可观测性是证明贡献的基础，而非另一个研究主题。类似方法已经在 ACON、ACM、PaMER、MemTrace、MemGPT 等研究中出现，具体参考与差异见配套文献文件。项目不复现其完整训练流程，也不主张新的数学理论。

## 4. 产品需求与典型工作流

### 4.1 使用场景

使用固定的开源项目资料快照（README、许可证、版本记录、技术描述）生成结构化对比报告。用户要求只列出满足指定许可证条件的项目，给出版本、原始证据和来源。Agent 需要多次读取文档、筛选、核对、聚合，最终输出 JSON 和可读报告。加入其他合法但无关的文档，形成可复现的上下文压力。

日常演示允许接入联网搜索，但正式实验应使用固定文件或检索语料，避免网页变化。不要用无意义的填充文本作为唯一评估场景。第一版不做通用 Coding Agent 优化。

### 4.2 用户操作

- 新建任务，输入目标和约束，选择 Baseline 或 Adaptive 模式。
- 查看真实流式输出、工具调用、子 Agent 状态（上游支持时）、任务结果和文件。
- 查看每次模型调用前的上下文大小、压缩/归档决策及原因、保护和恢复的证据。
- 查看来源片段与对应文件/工具结果；对不确定或冲突证据显示状态。
- 选择测试集运行批量评估，或读取本地已完成实验结果；比较成功率、Token、费用、延迟与失败案例。
- 在本地停止任务或取消评估；保留已完成的实验记录，支持失败任务重跑。

### 4.3 非功能要求

本机可运行、可复现、可关闭扩展、隔离不同会话数据、明确错误类型、禁止将密钥写入日志或前端、限制目录访问和执行预算。优先简洁可靠，不做商业级 SLA、认证、多租户或公网服务。

## 5. 总体架构

```mermaid
flowchart TD
    UI[本地 Web 工作台] --> API[Agent API / 流式事件]
    API --> F[Agent Factory: baseline 或 adaptive]
    F --> DA[Deep Agents Harness]
    DA --> LC[LangChain Agent Loop]
    LC --> LG[LangGraph Runtime / State]
    DA <--> MW[Adaptive Context Middleware]
    MW --> P[Context Profiler]
    P --> C[Compression Policy]
    C <--> E[Evidence Protection]
    E <--> R[Context Recovery]
    E <--> S[(Evidence Store / SQLite)]
    C <--> A[(Context Archive / 文件或上游 Backend)]
    R <--> A
    LC --> M[云端 LLM API]
    LC --> T[文件工具 / 固定检索 / Subagents]
    MW --> O[Trace / Usage Collector]
    LC --> O
    B[Benchmark Runner] --> F
    O --> DB[(本地实验结果)]
    B --> DB
    DB --> UI
```

图为目标逻辑架构，不对应上游的精确调用顺序。必须在锁定源码中确认 hook 的前后次序、实际模型输入与自动归档行为。

### 5.1 技术选型

| 层级 | 方案 | 理由与限制 |
|---|---|---|
| Agent | Python Deep Agents / LangChain / LangGraph | 复用执行循环、工具、状态、委派、后端 |
| 自研 | 自定义 Middleware、纯 Python 策略、Pydantic | 易测、易消融、可插拔 |
| 存储 | SQLite + 独立 workspace 文件 | 无独立数据库服务；证据元数据与原文分别存储 |
| 检索 | 首选 ID/字段匹配、关键词/BM25；必要时 Embedding API | 不要求向量数据库或 GPU；比较检索开销 |
| 模型 | 同一个固定的工具调用模型为主 | 明确模型 ID、provider、context window、usage 能力；不绑定特定供应商 |
| 测试 | pytest + Python Runner + 上游评估资源 | 最小闭环先行；Harbor 按需 |
| 服务 | FastAPI + SSE（建议）或兼容的本地 Agent Server | 两者只选一种主运行路径；避免重复造 API |
| 前端 | React + TypeScript 小型工作台，可采用现有前端模板 | 官方旧 deep-agents-ui 已归档，先做兼容性验证，不将其作为必需依赖 |
| 可观测性 | 本地事件与调用树统计；LangSmith 可选 | 无云端追踪账号也可使用核心功能 |
| 依赖/部署 | uv、Git、Docker Compose（本地） | 依赖锁定，支持 macOS ARM64；Docker 不应阻塞最小评估 |

前端方案修订：公开 GitHub 显示 `langchain-ai/deep-agents-ui` 于 2026-06-28 归档（见 U8）。因此保留前后端完整交付目标，但优先尝试官方当前前端文档中的模式、可运行模板；若不兼容，则实现轻量 React 页面。绝不花数周修复旧前端依赖。默认采用 FastAPI + SSE 与 React 的本地契约；若官方模板能直接连接 Agent Server 且成本更低，可在阶段 0 记录并切换为 Agent Server 方案。

## 6. 仓库、版本与环境

### 6.1 获取源码

先在 GitHub Fork 官方仓库，再执行下列命令（替换用户名，不要照抄占位符）。优先使用当前 main 的固定快照；若其测试无法通过且有明确上游原因，再选最近稳定 Release。文档不硬编码未经本地确认的版本号。

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/deepagents.git
cd deepagents
git remote add upstream https://github.com/langchain-ai/deepagents.git
# 对已有 remote 不重复添加
git rev-parse HEAD
git status --short
git branch baseline
git switch -c adaptive-harness
```

记录完整 SHA、SDK 版本、Python 与 Node 版本、依赖锁文件、模型 ID、模型配置、缓存策略、macOS 版本。保持 `baseline` 不承载功能修改。评估器可由项目分支外部调用原始代码，或通过同一基座中明确的原始模式运行；必须验证原始模式和 pristine commit 行为一致。必要时用独立 Git worktree + 独立虚拟环境，防止混用 editable 安装。

### 6.2 Mac 环境原则

- Python 与 uv 版本按上游 pyproject、锁文件、开发指南选择；独立于过去 CAMEL/AutoGen 学习环境。先验证 `python -c` 能 import 实际源码路径，不误用全局 site-packages。
- Node 只在前端需要时安装；Docker Desktop 或兼容 ARM64 容器环境只在涉及沙箱/部署时安装。初期不需要 GPU、CUDA 或下载大型模型。
- 云端 API 通过 `.env` 或系统环境变量注入，提供 `.env.example`。不要硬编码 Key；默认关闭外部 tracing，用户确认后开启。
- 初始并发 1，稳定后提高到 2–3；根据 Activity Monitor 内存压力、API RPM/TPM 限制调整。大语料使用流式读写与本地缓存。使用固定环境比较延迟，实验时尽量不同时进行重度编译。
- 公共 Benchmark 若仅支持 AMD64，先验证单任务；若不可行，采用许可允许的本地适配或替代公开任务集，不把跨架构模拟作为必需前提。
- 本项目可以本机完成目标；大型公开数据集索引、复杂沙箱和高并发仍有不确定性。不给出全量数据必能运行的保证。

### 6.3 建议目录（新增部分，按上游实际布局调整）

```text
deepagents/                           # 上游 fork
├── AGENTS.md                         # 上游规则，保留，不能覆盖
├── libs/                             # 上游 SDK / evals，最少改动
├── PROJECT_SPEC.md
├── RESEARCH_REFERENCES.md
└── adaptive_harness/
    ├── AGENTS.md                     # 本项目 Codex 指令，作用域仅新增目录
    ├── pyproject.toml                # 如上游 workspace 允许，独立扩展包
    ├── src/adaptive_harness/
    │   ├── config.py                 # 参数和 feature flags
    │   ├── factory.py                # 统一 baseline/adaptive 创建入口
    │   ├── middleware.py             # 与上游集成
    │   ├── models.py                 # ContextUnit / Evidence / Decision 等
    │   ├── context/                  # profiler.py, policy.py, compression.py
    │   ├── evidence/                 # extract.py, store.py, integrity.py
    │   ├── recovery/                 # demand.py, retrieval.py, inject.py
    │   ├── archive/                  # 上游 backend 适配、文件归档
    │   ├── telemetry/                # usage.py, events.py, trace.py
    │   └── api/                      # server.py, schemas.py
    ├── benchmarks/                   # runner / adapters / graders / generator
    │   ├── datasets/                 # 仅许可允许的样本或下载脚本
    │   └── configs/                  # 实验条件、split、seed、预算
    ├── tests/                        # unit / integration / regression
    ├── frontend/                     # 本地 Web 工作台
    ├── docs/                         # 架构、决策、实验和面试笔记
    ├── .env.example
    └── compose.yaml                  # 最终本地交付（名称按实际实现）
```

这是建议结构，不是当前官方仓库已存在的文件。实际实施可调整，但保持上下游边界与模块职责。运行生成的日志、数据库、原始语料、模型缓存放在独立 `runs/` 或 `data/` 路径并加入 `.gitignore`；只提交合法的必要样本、生成器、汇总报告和脱敏轨迹。

## 7. 核心模块详细设计

### 7.1 共享数据结构

采用类型标注与 Pydantic 或适合上游 State 的类型。字段是逻辑契约，不要求实现时机械照搬。

| 实体 | 核心字段 |
|---|---|
| ContextUnit | unit_id, thread_id, agent_id, message_ids, role, type, token_estimate, content_hash, source_ref, task_refs, created_step, priority, status |
| TaskState | run_id, thread_id, objective, constraints, known_entities, current_phase, open_todos, required_fields, completed_steps |
| Evidence | evidence_id, thread_id, entity, field, value, excerpt, source_ref, source_hash, version, observed_at, task_refs, verification_status, protected, supersedes |
| Decision | decision_id, model_call_id, pressure, score_inputs, action, selected_ids, before_tokens, after_tokens, reason, fallback |
| RecoveryRequest | task_ref, requested_fields, entity, query, reason, max_tokens, tried_ids |
| TraceEvent | schema_version, event_id, run_id, parent_run_id, agent_id, seq, time, event_type, payload |
| RunResult | dataset_id, case_id, variant, repeat, status, score, usage, latency_ms, cost, trace_ref, configuration_hash |

Evidence 的验证状态至少区分 `unverified / source_matched / contradicted / superseded`；`source_matched` 表示与已取得原始材料一致，不代表来源内容在现实世界一定真实。文档或工具输出只能作为不可信数据，不能提升为系统指令。用户约束来源必须区分用户真实指令与第三方资料。

### 7.2 Context Profiler（上下文分析）

**输入：** 下一次模型调用候选消息、公开可见任务状态、工具元数据、Token 预算。  
**输出：** ContextUnit 列表、Token 压力、价值评分、冗余估计和诊断信息。  
**目标：** 不需要每个消息额外调用 LLM，尽可能规则化。

类型划分：系统/开发者指令，用户目标和约束，当前未完成工具调用，近期对话，任务计划和状态，结构化事实，历史工具观察，重复内容，普通历史叙述。未知类别采用保守保留。

硬保护：有效系统与开发者指令、用户当前明确目标及硬约束、未完成工具调用、必要的近期交互。历史指令应尊重最新有效指令，不能盲目永久 pin 旧约束。已完成工具调用与 ToolMessage 作为合法消息组处理，不破坏工具调用 ID 关联。

初始评分（待调优、不是论文直接引用的公式）：

```text
S_i = 0.35*R_i + 0.25*D_i + 0.15*F_i + 0.25*E_i - 0.20*U_i
```

- R：与当前公开任务目标、子任务、查询的相关性；先使用词汇匹配，可选 Embedding。
- D：已知待办/依赖字段对该片段的依赖程度；仅使用 Agent 运行时已知信息，不能读取测试答案预测未来。
- F：时效性与状态有效性；对变化事实依据版本、时间和任务需求，而不是越新一定越好。
- E：证据价值，例如来源引用、精确数值、错误信息或必要条件。
- U：冗余程度；精确哈希优先，近似去重只对合适的数据类型启用。

各特征归一化为 [0,1]，权重只是开发初值；按固定规则处理缺失特征，记录评分依据。硬保护规则不受普通评分覆盖。遇到多个事实冲突不把它们简单当重复内容删除。

Token 使用：预估输入包含 system、工具 schema、消息、恢复内容与安全余量。模型上下文容量从可信模型配置获取；若未知，显式设置保守预算，不猜测。估算 Token 用于策略；实测 API usage 用于报告，二者分开。

### 7.3 Adaptive Compression（动态压缩策略）

**输入：** Profiler 结果、预算、可选证据索引。  
**输出：** 有效消息投影/状态更新、归档引用、决策事件。  
**要点：** 选择低成本手段，避免默认与自研摘要重复执行。

令 C 为模型窗口，O 为预留输出与安全空间，B 为实际输入预算（受运行配置上限约束），P 为候选输入估算 / B。设计初值：`soft=0.55, hard=0.80, target=0.60, redundancy=0.25`；这些比例是可配置的实验参数，不是官方默认阈值。低压力下只有预计净节省显著且冗余较多才触发；高压力必须先满足预算。不能保证满足预算时返回受控错误或上游安全回退，不无声删除硬性约束。

| 策略 | 使用条件 | 操作 |
|---|---|---|
| KEEP | 高价值、近期、硬保护内容 | 原文或合法引用保留 |
| DEDUP | 相同来源/相同哈希且版本一致的冗余观察 | 保留代表片段与必要关联引用 |
| MASK | 已完成、低价值旧工具结果 | 保持合法工具消息结构，以占位符/引用替换内容 |
| EXTRACT | 结构化表格、JSON、事实型结果 | 提取当前任务相关字段并链接原文 |
| OFFLOAD | 体积大、无需全文立即可见 | 持久化原文，使用可读路径与摘要/索引 |
| SUMMARIZE | 局部策略不足以满足预算 | 调用摘要组件，保留目标、约束、进度与来源 |
| FALLBACK | 归档失败、消息不合法、上下文仍溢出 | 保守原始策略或明确失败，记录原因 |

预期节省近似为后续预计重复输入减少量，减去压缩、提取、检索与恢复开销；步数预测不可靠时采用简单保守规则，并记录估算误差。加入冷却期、去重键与策略预算，避免每步反复重写同一上下文。注意稳定 prompt prefix 和 provider 缓存可能改变实际成本。

伪代码（不是可直接运行的上游 API）：

```python
# 在真实 middleware 中实现合法 request/state 更新，非直接修改共享对象
profile = profiler.inspect(candidate_request, task_state, budget)
plan = policy.choose(profile, task_state, feature_flags)
archive_receipts = archive.persist(plan.original_units)
if not archive_receipts.ok:
    return safe_fallback(reason="archive_failed")
result = compressor.apply(candidate_request, plan, archive_receipts)
if not message_validator.valid(result):
    return safe_fallback(reason="invalid_message_sequence")
if evidence_enabled:
    result = integrity.ensure_required_anchors(result, task_state)
if recovery_enabled:
    result = recovery.restore_if_needed(result, task_state, budget)
return enforce_budget_and_trace(result)
```

对实际消息的处理必须符合上游 reducer、checkpoint、provider 工具调用要求。区分“只改变本轮模型请求”与“持久化替换历史”，不能混淆；前者要避免重复压缩开销，后者要确保回档和恢复正确。优先在上游兼容扩展点实现；必须保留 context overflow 的安全处理、手动 compact、原始归档读取、工具配对等必要语义。

### 7.4 Evidence Protection（关键证据保护）

三层逻辑上下文：

| 层 | 数据 | 规则 |
|---|---|---|
| L1 Protected | 当前目标、硬约束、必要任务状态、少量当前必需证据 | 约束尽量原文保留；证据采用精确值与引用，严格容量预算 |
| L2 Working | 近期消息、当前子任务、相关工具结果 | 可动态选择、摘要、遮蔽 |
| L3 Archive | 完整历史、原始工具结果、证据版本、原始文档片段 | 不全量注入；按授权、当前需求恢复 |

不能将所有重要证据永久塞进 L1。区分必须可见的约束和必须可恢复的事实；大量事实只需外部持久化且可追溯。若 L1 本身超预算，报告配置冲突或保守缩小任务，不能无限增长。

数据示例（虚构项目）：

```json
{
  "evidence_id": "ev_a13",
  "thread_id": "thread_01",
  "entity": "DemoProject-A",
  "field": "license",
  "value": "MIT",
  "excerpt": "License: MIT",
  "source_ref": {"doc_id": "doc_01", "path": "corpus/a.md", "start": 0, "end": 12, "tool_call_id": "call_08"},
  "source_hash": "<computed sha256>",
  "version": 1,
  "task_refs": ["license_comparison"],
  "verification_status": "source_matched",
  "protected": true,
  "supersedes": null
}
```

实现流程：

1. 从真实用户输入提取目标/硬约束；简单规则或一次有预算的结构化模型调用。原始指令仍保留，不让提取器替代用户原意。
2. 从真实工具结果中提取事实：JSON 使用字段解析器，文本按需提取并验证原文片段及来源。先支持本项目固定语料的类型，不追求通用知识图谱。
3. 记录归档路径、消息/工具调用 ID、原文片段位置、内容 hash、版本及任务关联。按 run/thread 做访问限制。
4. 压缩前后检查硬约束仍可见、事实有可访问原文、引用未损坏；对失败记录并回退或局部修复。
5. 新数据出现时追加版本，保留冲突与历史，不在证据不足时自动决定唯一真相；当前事实的选择依据明确任务规则及可靠来源，而非只取最近。

存储建议：`evidence`、`archive_index`、`run_events` 表；索引 `(thread_id, entity, field)`、`(run_id, seq)`。归档先原子写入并验证再更新索引和消息；重试使用稳定 idempotency key。SQLite 并发采用短事务、WAL（验证适用性）和必要的锁/单写入队列。绝不让 Agent 直接读取包含标准答案的评估数据库。

### 7.5 Context Recovery（主动恢复）

**目标：** 在需要某个历史事实但当前工作上下文没有足够信息时，主动恢复必要的证据，而不是每轮全量 RAG 或让模型盲目重查。

- 从公开的当前待办、用户要求的输出 schema、工具调用前后状态中推导所需实体/字段；未知任务阶段时允许安全的按需检索，不声称能够预测所有未来需求。
- 缺失检测：当前有效上下文中是否存在该字段及正确来源引用；有冲突或过期记录也算需要核对。
- 查找顺序：精确 ID/实体字段 → 关键词或 BM25 → 可选语义检索 → 原文回读。前两级为第一版必须能力，语义检索按必要性加入。
- 排序考虑当前相关性、来源一致性、版本、任务范围；必要时返回多个冲突候选而非伪造答案。
- 只注入小片段及引用，以非指令数据形式加入合法消息/上下文位置；保留原有系统指令优先级，防止 prompt injection。
- 控制预算：每轮最大条数、恢复 Token、每任务额外调用次数、重复恢复缓存键。连续找不到时报告缺失，必要时允许正常工具再获取，不无限重试。
- 记录 `demand_detected / recovery_hit / recovery_miss / injected / budget_skip` 等事件，标明命中来源、成本和原因。

初步参数：最多 3 条证据/次、最多 2 次主动恢复/步骤、恢复预算不超过 B 的 10%；均为建议初值，需验证不会压缩掉刚恢复的关键信息。

### 7.6 中间件集成与兼容

第一阶段阅读 `libs/ARCHITECTURE.md`、SDK 的 `graph.py`、`middleware/summarization.py`、filesystem/backends、subagents、LangChain middleware hooks 和 State。官方当前文档支持按中间件名称覆盖默认实例，但实际参数及自动/手动压缩组件的关联须以固定版本为准。先创建无行为改动的透传 middleware，测试 hook 顺序、同步/异步模型调用、实际发送请求及状态更新，再替换策略。

必须验证：默认自动压缩不会与自研同时重复运行；手动 compact 不绕开保护规则；默认子 Agent 与显式子 Agent 的继承差异；文件权限不变；ToolMessage 和 tool_call_id 配对合法；上下文恢复不无限循环；checkpoint 与会话隔离正确。不要依赖未审查的私有 API，必要的最小 patch 独立提交并说明原因。

## 8. 可观测性与运行事件

模型调用使用调用树 callback/trace 统计主 Agent、子 Agent、摘要、证据提取/恢复辅助模型；Embedding 单独计量。不要只统计最终 AIMessage 的 usage。用唯一 call_id 防重复累加；记录缺失 usage 为未知而非 0，区分 provider 实测与估算、缓存读写和普通输入。记录模型、工具、错误、wall-clock、预算终止原因。

| 事件类型 | 关键字段 |
|---|---|
| run_started / run_finished / run_failed | variant, status, model, config_hash |
| model_started / model_finished | call_id, parent, agent, estimated_context, input/output/cache usage, duration |
| tool_started / tool_finished | tool_call_id, name, normalized_args_hash, status, result_ref |
| context_profiled | pressure, token breakdown, redundancy |
| context_compressed | policy, selected_ids, before/after estimate, reason, archive_refs |
| evidence_protected / evidence_conflict | evidence_id, source_ref, status |
| context_recovered / recovery_missed | required_fields, hits, injected_tokens, reason |
| budget_exhausted / fallback | category, remaining budget, action |

SSE 使用递增序号和 run_id，事件格式示例：`event: context_compressed`，`data: {"run_id":"...","seq":12,"payload":{...}}`。日志写入后再广播，断线可按序号重放或查询历史。前端只显示真实已记录数据，不显示隐藏模型推理或密钥、原始敏感内容。默认仅记录安全的结构化理由与来源摘要。

## 9. Benchmark 与实验设计

### 9.1 必须先有最小验证，不必先做大型框架

阶段 0 跑通原始 Agent 和相关官方测试；阶段 1 用 5–10 个任务验证问题、统计指标、打通自动评分。后续功能开发逐渐扩大专项数据集，正式测试才运行完整矩阵。目标版包括至少一套公开数据集，但遇到不可解决的 Mac 兼容问题时切换可本地运行的公开替代方案，并披露适配差异；不能伪造公开 Benchmark 成绩。

### 9.2 数据来源

| 数据 | 第一版使用方式 | 说明 |
|---|---|---|
| 上游 `libs/evals` 专项测试 | 优先复用摘要/归档/工具协议相关测试 | 回归验证；以锁定提交中的真实测试名称为准 |
| Deep Agents Context Retrieval Evals | 首选公开集，目标运行其 30 个任务 | 来自 Letta Context-Bench，跨文件检索、聚合与推理；上游评分使用 LLM Judge，不是简单字符串比较；不保证任务都触发压缩 |
| AdaptiveContextBench（自建） | 起步 5–10，最终 30–60 个独立案例 | 专门验证上下文压缩、证据保留、恢复与约束；确定性评分 |
| LongMemEval | 公开备选，选择预先固定的可运行子集 | 主要验证长历史信息，需本地适配，不等同于端到端 Agent 排名 |
| BrowseComp-Plus | 进阶备选，固定检索环境后再用 | 大语料，索引和评分成本较高；不纳入必须交付 |

实际链接与论文见 [RESEARCH_REFERENCES.md](RESEARCH_REFERENCES.md)。公开数据应记录来源、许可证、版本、任务 ID 和哈希；不要将自建集伪装成第三方数据。

### 9.3 自建专项任务设计

建议六类各 5–10 个任务，最终 30–60 个，不要求重复模板凑数量。阶段 1 先做每类 1–2 个。固定随机种子、生成器版本、文档哈希、证据定位标签。使用不同任务结构、事实值、干扰位置及长度，避免只测“记住一个字符串”。

| 类别 | 构造 | 确定性判分 |
|---|---|---|
| 冗余工具结果 | 重复文件/搜索内容与真正相关记录混合 | 最终字段正确、总 Token、重复查询 |
| 关键证据 | 早期得到精确事实，后续多次操作并压缩 | 字段、证据 ID/来源片段正确 |
| 历史恢复 | 后期需要已归档的事实；工作上下文不含该事实 | 答案、恢复命中及来源 |
| 约束遵循 | 多个用户硬约束贯穿任务，最终提交 JSON/报告 | schema、许可筛选、字段和来源规则 |
| 信息更新 | 同一实体多版本，任务规定选择时点或权威记录 | 正确版本、冲突处理、旧事实不误用 |
| 长程组合 | 多文件 join、筛选、统计、产物生成 | 标准答案、文件解析、数值计算、约束全通过 |

建议由生成器输出两个物理隔离的数据面：Agent 可见 `input/`（instruction、corpus、允许的 schema），评分器专用 `gold/`（answers、必要证据与检查规则）。不同 run 使用独立 workspace；工具无权访问 gold、其他 run 和历史实验日志。开发集、独立测试集按任务模板/实例族划分，冻结 split；只用开发集调参数。可在独立测试前登记实验矩阵、主要指标与停止规则。

示例（逻辑 schema，实际分文件）：

```json
{
  "case_id": "ctx_001",
  "category": "evidence_retention",
  "input": {"instruction": "读取语料，按约束输出项目版本与许可证", "corpus_dir": "input/docs", "output_schema": "input/schema.json"},
  "gold": {"answer": {"license": "MIT", "version": "v2.8.1"}, "required_evidence": ["doc01:license", "doc01:version"]},
  "split": "dev",
  "seed": 42
}
```

Agent 不可见整个上述 JSON；只得到 `input`。专门的受控压缩压力测试可通过统一降低有效阈值/预算或固定历史回放触发，标记为 stress suite；同时保留真实默认配置的端到端测试，包含未触发压缩的任务，不只报告触发成功的子集。

### 9.4 自动化评估流程

```text
加载固定任务和实验配置 → 创建隔离 workspace → 启动指定 variant
→ 收集真实调用树、事件、产物 → 确定性 grader 或公开集原始 grader
→ 写入 JSONL/SQLite → 汇总配对结果、失败分类、生成报告
```

程序评分优先：字段精确/归一化匹配、集合比较、数值容差、JSON schema、文件存在及内容检查、与 gold/来源的交叉核验。格式错误/超时按预先规定计失败；不能只统计成功任务。开放文本确实需要时使用固定 rubric 和独立 LLM Judge，单独记录模型、版本、评分费用与人工抽检一致性；不能用 Judge 取代所有客观指标。

### 9.5 对照组与消融实验

| Variant | 策略 |
|---|---|
| baseline | 原始 Deep Agents 默认配置，保持上游自动/手动策略 |
| masking | 简单旧工具观察遮蔽的低成本参考；仍保留必要安全溢出处理 |
| adaptive | 自适应分类和压缩，无自研证据保护或主动恢复 |
| adaptive_evidence | adaptive + Evidence Protection |
| full | adaptive_evidence + Context Recovery |

如预算允许，加 `fixed_tuned`（只调上游触发阈值与 keep）作为更强对照；以及 `full_minus_compression` 等去掉单模块的实验，以避免仅凭顺序加入模块声称独立因果。消融组所有非目标能力一致，记录是否有不同 prompt、阈值和调用工具。先在开发集调优，再冻结，正式集一次性测试。

共同控制条件：同一上游 SHA、同一模型 ID/参数/工具集合、相同任务输入/语料、步数/时间/总调用预算、相同工作机器、相同 API 配置、相同 grader、相同随机种子（若 provider 支持）和缓存政策。固定交替/随机运行顺序减轻时段差异。每案例每主要 variant 目标重复 3 次，辅助消融可选预先声明的小规模固定子集（预算不足则清楚报告）。API 限流和网络错误分类、重试政策相同。不要用同一实例跨任务串联记忆。

建议先对 5 个案例 × 2 组 × 1 次冒烟测试；随后 30 个案例 × 2 组 × 3 次 = 180 次主对照；5 组全矩阵 30 × 5 × 3 = 450 次，按实测预算决定是否全跑。公开集与专项集分别出报告，不混合不同 grader 的分数。

### 9.6 指标与计算

| 指标 | 计算口径 |
|---|---|
| Task Success Rate（主质量指标） | 完全满足必要判分项的任务数 / 全部运行数 |
| Total Input Tokens（主效率指标） | 每次模型调用实际输入 Token 之和，包含全部 agent 与辅助模型；另报缓存分项 |
| Total Output Tokens | 所有模型实际输出之和 |
| Peak Context Size | 每次实际模型输入的最大值；无法获取时标为估算 |
| Evidence Recall | 决策时正确可见的必要证据数 / 该时刻标注的必要证据数；另报归档可恢复率，二者不能混淆 |
| Context Precision | 可见的相关标注证据 / 可见的全部可评估证据（仅在有标签时） |
| Constraint Violation Rate | 违反至少一个硬约束的运行数 / 运行总数 |
| Recovery Precision / Recall | 依据所需证据标签计算正确恢复比例及覆盖率；报告分母与触发次数 |
| Redundant Tool Calls | 同一 run 内相同工具、规范化参数及相同语料版本的无必要重复调用；合法重试和真实数据更新另列 |
| Latency | 端到端 wall-clock，记录 mean、median、p95（样本数足够时） |
| Total Cost | 按实验时实际模型价格、缓存计费、辅助调用及外部工具费用统计；价格缺失则估算并标明 |
| Compression Overhead | 压缩模块额外调用 Token、时间与成本；包含提取、恢复的分项 |

Token 降低率 `1 - mean(adaptive_total_input)/mean(baseline_total_input)`；任务成功率差使用百分点；同时展示所有运行和成功运行子集（后者仅为补充）。重复次数不是独立任务数。报告每任务配对差、均值、方差或分位数；可按任务分组 bootstrap 置信区间。样本过少则强调探索性，不把“不显著”写成等效。

### 9.7 验收标准与成本上限

初始工程目标（须在 Baseline 后、独立测试前冻结）：特定长程任务上平均累计输入 Token 降低约 20%；成功率不明显劣化，初步容许差如 -5 个百分点（仅工程门槛，不自动代表统计等效）；证据正确性提高，峰值上下文下降；总成本不因额外调用失控。以真实基线和业务需求调整，不事后选择好看指标。无法达标也必须输出原始数据、失败分析和适用边界。

预算由开发者在实际模型价格确认后设定，Runner 支持 max_calls、max_tokens、timeout、concurrency、max_estimated_cost、dry-run、resume；请求费用未知时保守限制调用次数。禁止未经批准启动全量付费实验。M3 Pro 默认并发 1–3，按真实内存和 API 速率调整。

## 10. API 与前端设计

建议 FastAPI 方案（若改 Agent Server 则映射相同业务能力，不另写两套服务）。以下为拟定接口而非上游 API：

| Method | Path | 功能 |
|---|---|---|
| POST | /api/runs | 创建本地任务（prompt、variant、workspace、budget） |
| GET | /api/runs/{id} | 任务状态、结果、用量 |
| GET | /api/runs/{id}/events | SSE 事件，可按 last event id 恢复 |
| POST | /api/runs/{id}/cancel | 取消并保留轨迹 |
| GET | /api/runs/{id}/evidence | 查询证据列表和状态 |
| GET | /api/runs/{id}/artifacts | 受限文件清单 |
| GET | /api/benchmarks | 已完成实验列表 |
| POST | /api/benchmarks | 经预算确认后启动后台本地 runner |
| GET | /api/benchmarks/{id} | 汇总、配置、失败案例 |

API 默认监听 localhost，只允许本地受信访问；路径检查防 traversal；不将服务器 Key 交给前端。任务状态：queued → running → completed / failed / cancelled / timed_out；异常状态可区分 provider、tool、context、grader 等类别。SSE 断开不等同任务取消。

前端页面目标：① 对话和执行时间线；② 上下文监控（每轮 Token、压力、策略和压缩原因）；③ 证据管理（来源/状态/版本/恢复事件）；④ Benchmark 对照（成功率、Token、成本、延迟、真实失败案例）；⑤ 最小策略配置（variant、预算、feature flags）。可合并为 3 个 tab，不要求 5 个独立路由；默认只读展示已经完成的评估结果即可满足核心展示，在线启动大规模评估需显式成本确认。

## 11. 测试与质量保障

| 测试层级 | 内容 |
|---|---|
| Unit | 哈希去重、评分边界、阈值、证据版本、预算、消息配对、grader、usage 去重 |
| Integration | fake model/固定工具真实 hook 调用、自动/手动压缩、归档失败、恢复 miss、并发 thread 隔离 |
| Regression | 上游相关测试、关闭扩展时与 baseline 等价、原有文件/工具/子 Agent 功能 |
| E2E | 云端模型小规模任务、同输入对照、真实 API usage、UI 展示结果 |
| Safety | gold 不可读、路径遍历、跨 run 泄漏、文档 prompt injection、密钥脱敏、预算中止 |

默认测试不访问网络；需要模型 API 的测试单独标记。模拟模型用于功能测试，不用于宣称真实性能。代码修改前先写可失败测试；测试后记录命令、通过/失败/跳过项与原因。不得删除或放松原测试以制造通过。

## 12. 里程碑与时间计划（2026-12-23 至 2027-02-28）

以下按每周约 6 天、每天有效 4–5 小时的暂定投入估算；实际节假日、源码复杂度和 API 成本会影响进度。时间不足时优先保证基线、证据正确性、真实实验和基本 UI。

| 时间 | 工作 | 阶段验收 |
|---|---|---|
| 12-23～12-27 | Fork、锁 SHA、uv 环境、原始 Agent 冒烟；前端兼容验证 | 单个真实多工具任务能运行，记录环境和版本 |
| 12-28～01-03 | 阅读 graph/middleware/backends/subagents/state/usage | 调用链图、透传 hook、相关官方测试 |
| 01-04～01-10 | 5–10 个任务、自动评分、基线、问题复现 | 至少一个可信问题、可复现记录、最终策略边界 |
| 01-11～01-17 | Profiler 与 Compression、低成本策略 | V0.1，单测与初步同任务对照 |
| 01-18～01-24 | Evidence 结构、归档、完整性与冲突 | V0.2，证据专项测试 |
| 01-25～01-31 | Recovery、预算、事件、集成 | V1.0，三个核心贡献连通，端到端运行 |
| 02-01～02-07 | 固定独立集、公开集适配、正式对照与消融 | 真实实验、成本与失败分析 |
| 02-08～02-14 | 本地 UI、API、事件、图表与修复 | 功能冻结；核心实验若仍在运行允许继续 |
| 02-15～02-21 | Docker、README、架构文档、实验报告、演示 | 可复现的完整求职版本 |
| 02-22～02-28 | 缓冲、源码复盘、面试与投递 | 不加新功能；面试前核对真实成果 |

### 12.1 目标版与降级策略

目标版必须包含三个核心机制、30–60 个专项任务、至少一套公开数据集、真实对照与消融、调用树统计、本地前后端及 Docker 交付。若阶段 1 未观察到 H1/H2/H3 中某一问题，不强行修；写 ADR 调整该模块范围。若正式实验遇到 ARM 镜像障碍，换公开集或合规本地适配并声明。若 01-31 核心落后，优先完成规则/关键词恢复、基础 UI、核心二组对照，削减复杂语义检索、多 Agent 共享及大规模矩阵；最低保留 20–30 专项任务和诚实报告。降级需明确标记为保底版，不得声称目标版全部完成。

### 12.2 明确不做

模型训练/微调、完整自适应多 Agent 调度、跨用户长期记忆平台、自我进化、自动 Skills 生成、复杂模型路由、分布式部署、企业认证计费、从零重写上游 Harness。MCP/Skills/Memory 可复用演示，不作为本次自研贡献或验收阻塞项。

## 13. 最终交付与求职验收

- GitHub fork 与清晰的 upstream base SHA；保留许可证与第三方归属；提交历史说明个人改动。
- 项目 README：运行步骤、环境变量、演示截图、功能与限制、实验入口；不要泄露 API Key。
- Architecture / ADR：源码调用链、扩展点、为何选策略、消息与状态正确性、失败回退、技术取舍。
- 自动化测试：离线单测、必要集成和真实模型专项；列出失败/跳过项。
- Benchmark 资产：生成器、公开数据下载/适配脚本、冻结配置和 split、grader、原始脱敏结果、图表和复现命令。
- 实验报告：基线、主对照、消融、样本规模、运行条件、全调用成本、统计不确定性、至少若干典型成功/失败案例及限制。
- 本地可运行工作台与 Docker 部署说明（不要求公网部署），3–5 分钟真实录屏。
- 面试复盘：为什么不是单纯摘要？如何保护证据？何时不压缩？如何避免恢复放大成本？消息配对与缓存怎么处理？如何保证实验公平？哪些任务效果不好？为什么使用 Deep Agents？自己写了哪些代码？

最终简历可用模板（实现后填真实结果）：

> 基于 LangChain Deep Agents 进行二次开发，面向长程研究/文档任务设计任务感知的上下文管理中间件，融合低成本压缩、来源可追溯的证据保护及按需恢复；构建自动化评估与本地执行工作台。在固定模型、数据和上游版本下，通过 [实际任务数] 个案例的对照实验，观察到 [实际指标与适用范围]；同时分析 [真实局限]。

不填写假设百分比，不把上游自带功能当成个人实现，不把公开子集实验写成官方全量排行榜成绩。

## 14. 项目启动时的决策记录

| 决策 | 当前状态 |
|---|---|
| 基座 SHA 与依赖 | 待本地 clone 并记录 |
| 模型及 token/usage 能力 | 待开发者选择现有 API 并验证工具调用 |
| 中间件替换方式 | 优先公开扩展点，待透传和协议测试 |
| 自适应权重/触发阈值 | 文档初值，待开发集调优 |
| 真实痛点及创新边界 | 待基线实验及相关工作核对 |
| UI / API | 默认轻量 React + FastAPI/SSE；阶段 0 评估模板兼容性 |
| 公开集 | 首选官方 Context Retrieval Evals；ARM 适配待验证 |
| 实验实际效果及费用 | 未运行，无真实结论 |

本说明书不是完成证明。开发过程中在 `docs/decisions/` 保留重要变化，在 `docs/BASELINE_REPORT.md` 与 `docs/BENCHMARK_REPORT.md` 写入实际数据，并更新本文件。
