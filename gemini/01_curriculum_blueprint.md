# 2026 AI Agent 与通用 Harness 自学课程蓝图（Gemini 独立提案 V0.1 / R01）

- **提案方**：Gemini 课程架构协作代理
- **版本与日期**：V0.1（Round 1），2026-12-10
- **状态**：`Proposed`（独立基线提案，待与 `gpt` 分支多轮碰撞收敛）
- **仓库基线**：`origin/main` (`110ce3b3c0949d9eeb9be7c7b8f56e370da95c6d`)
- **学习者约束**：在职工程师业余自学，每周 **8 小时**，总周期 **11 周**（共 **88 小时**，落在 10–12 周 / 80–96 小时硬约束内）；常规电脑 + 商业/开源模型 API + 轻量云算力（不跑预训练与重 CUDA 算子）。

---

## 1. 核心架构主张与设计原则

本蓝图不是高校公开课的链接汇总，而是围绕**“大模型物理约束 → 通用 Harness 内核 → 模型/多智能体边界 → 垂类可信世界状态 → 生产评测与双领域迁移”**五个工程切片构建的自包含中文学习与实验体系。

### 1.1 反对“并行硬刷名校课表”，坚持“架构层 5 模块切片”
2026 年秋季多所名校（Stanford CS336 / CS329Z / CS224V / CS146S、CMU 11-768 / 17-645、UC Berkeley Scalable AI、Columbia COMS W4995）同时覆盖 Agent 与大模型系统，按原课表跟学存在 40% 以上的内容重叠（如 ReAct Loop、基础 RAG、Tool Calling 在四门课中反复出现），且总学时远超 96 小时。因此必须以**工程问题为纲、按架构层切片**，只抽取每门课最不可替代的核心原语与作业。

### 1.2 通用 Harness 与领域适配层的最小接口契约（核心架构假设）
针对**世界状态体系（World-State System）**的归属争议，Gemini 侧坚持严格分层，避免“通用层塞满业务规则”或“通用层退化为纯提示词循环”两个极端：

- **`General Harness`（通用运行时内核）**：只提供**领域无关的执行与状态运行时原语**，绝不写死任何领域实体或业务规则：
  1. **Execution Loop**：消息序列编排、工具调用分发、结构化错误回流（将异常转为可恢复观测而非崩溃）、步数/Token/成本硬熔断。
  2. **Context & Skill Runtime**：Prefix-Cache 友好的静态/动态上下文分区、渐进式技能发现（`SKILL.md` 元数据索引 + 按需加载）、触发式上下文压缩（Compaction）与子任务上下文隔离。
  3. **State Runtime Primitives（4 个通用状态原语）**：
     - `EventLog`：只追加（Append-only）的状态变更与工具副作用账本（含幂等键与因果指针）。
     - `Snapshot / Rollback`：检查点持久化、中断恢复与失败回滚能力。
     - `Projection`：从事件流确定性投影出供 LLM 阅读的紧凑视图（Read Model），避免模型直接面对全量原始日志。
     - `Guard / Hook`：提交前确定性拦截点（Pre-Commit Gate）与前提失效广播钩子（Dependency Invalidation Hook）。
- **`Domain Harness`（可插拔领域适配层）**：通过标准契约注入业务语义：
  1. `Ontology Schema`：领域实体、属性类型、约束与证据来源结构。
  2. `Transition Rules & Policy`：合法状态转移矩阵、工具副作用分级（Read / Idempotent-Write / Irreversible-Write）与人工审批门控。
  3. `Domain Verifier`：确定性规则引擎、SMT/符号求解器或业务对账器，独立于生成模型做验收。

> **可证伪检验标准**：当同一套 `General Harness` 从领域 1 迁移到异构领域 2 时，**通用内核代码修改量应 < 5%**；若超过该阈值，则说明发生了抽象泄漏（Leaky Abstraction），必须重构接口边界。

---

## 2. 5 模块架构切片与 11 周精确排期（共 88 小时）

| 模块 | 周次 | 预算工时 | 核心工程问题 | 核心交付物（可运行/可验证） | 状态 |
|---|---|---:|---|---|---|
| **M1 模型物理边界与推理约束** | W1–W2 | 16h | LLM 底层计算与推理引擎如何反向约束 Harness 设计？ | `token_cache_bench.py`：Prefix Caching 命中率、TTFT/TPOT 与并行 Tool Call 延迟实测账本 | `Proposed` |
| **M2 最小通用 Harness 内核手写** | W3–W5 | 24h | 不依赖任何 Agent 框架，最小通用运行时内核由哪些原语组成？ | `mini-harness` 核心仓库（Loop + 容错工具执行 + `SKILL.md` 渐进加载 + Compaction + 沙箱 CodeAct）+ 标杆 Harness 抓包解剖报告 | `Proposed` |
| **M3 模型与 Harness 边界及多智能体隔离** | W6–W7 | 16h | 哪些能力该交给后训练（SFT/RLVR/GRPO），哪些必须留在 Harness？多智能体何时值得拆？ | `coupling_matrix_report.md`：2×2（强/弱模型 × 原语消融）耦合实验报告 + 单/多 Agent 隔离边界决策树 | `Proposed` |
| **M4 垂类可信解耦与世界状态底座** | W8–W9 | 16h | 如何把高风险领域规则、证据对账与世界状态从 LLM 幻觉中解耦？ | `mini-world-state` 微实验（EventLog + 乐观锁版本戳 + 基于 Z3 的 Mini-SatIR 约束求解器 + Mini-Worksheet 声明式状态机） | `Proposed` |
| **M5 生产可靠性、独立评测与双领域迁移** | W10–W11 | 16h | 如何用可复现的消融与对抗用例证明通用 Harness 的真实增益？ | 双异构领域 A/B/C/D 消融评测报告 + 异步状态漂移对抗测试集 + 生产上线 Checklist | `Proposed` |

---

## 3. 各模块知识图谱、上游一手切片与实操设计

### M1｜模型物理边界与推理约束（W1–W2，16h）
- **解决的核心痛点**：不懂 KV-Cache / Prefix Caching 和 Prefill-Decode 分离的工程师，写出的 Harness 经常在 System Prompt 头部动态插时间戳或随机重排工具列表，导致每次调用缓存全失效、成本翻倍且延迟飙升。
- **核心知识切片**：
  1. **Tokenization 与架构先验**：BPE 切词对 JSON/代码/表格结构的影响；Transformer Attention 复杂度、GQA/MLA 与 MoE 稀疏激活对长上下文吞吐与延迟的影响。
  2. **推理引擎与 Harness 物理耦合**：Prefill（计算受限）vs. Decode（显存带宽受限）；PagedAttention、Prefix Caching（RadixAttention）如何反向决定 Harness 的上下文布局（静态前缀前置、动态观测追加）；Structured Output（约束解码 / Grammar Masking）与模型推理质量的权衡。
  3. **后训练行为先验**：SFT、RLHF 与 RLVR/GRPO 如何塑造模型的工具调用格式偏好、拒答边界与长思维链（Test-Time Compute）行为。
- **一手上游切片（非整门跟学）**：
  - Stanford CS336（2025/2026）：L1（Overview & Tokenization）、L3（Architecture）、L4（MoE）、L10（Inference / KV-Cache）、L12（Evaluation）及后训练专题。来源：<https://cs336.stanford.edu/>
  - UC Berkeley Scalable AI（Fall 2026）：L18–L20 推理引擎专题（vLLM / SGLang / Dynamo 调度与缓存机制）。来源：<https://scalable-ai.eecs.berkeley.edu/F2026/>
- **实操微实验（4h）**：编写 `token_cache_bench.py`，对商业 API 或轻量云端 vLLM/SGLang 实例测试 3 种上下文拼接策略（动态前缀 vs. 稳定前缀 + 追加日志 vs. 每次重写历史），记录 TTFT、Cached Token 命中率与单任务总费用。

---

### M2｜最小通用 Harness 内核手写（W3–W5，24h）
- **解决的核心痛点**：直接用 LangGraph/CrewAI 会掩盖上下文污染、工具异常吞没与状态不可恢复等底层病灶；必须零框架手写一遍最小内核，并逆向解剖业界标杆实现。
- **核心知识切片**：
  1. **逆向解剖标杆 Harness（3h）**：通过抓包/日志剖析 Claude Code / Codex / Gemini CLI 等标杆 Agent 的真实请求体（System Prompt 结构、工具 Schema、截断策略、权限确认点）。
  2. **零框架核心循环与容错协议（9h）**：领域无关的消息序列构建（`build_prompt`）、ReAct 主循环（`step_limit`、`finished` 判定、预算熔断）、并行工具调用与**可恢复观测模式**（格式错误 JSON、未知工具、超时异常必须结构化回流给模型自我修复，而非抛出未捕获异常）。
  3. **Skill 渐进加载与上下文压缩（7h）**：基于目录发现的 `SKILL.md`（YAML frontmatter 仅向 System Prompt 暴露 `name + description`，正文通过 `invoke_skill` 按需加载）；实现阈值触发的 `compact_context`（保留 System/Task 与最近工具步骤原文，将历史前缀压缩为结构化 Working Memory）。
  4. **沙箱化 CodeAct 执行（5h）**：实现受限沙箱内的 `run_python` 工具，对比“纯 JSON 工具调用”与“代码即行动（CodeAct）”在多步组合计算上的 Token 与步数差异。
- **一手上游切片与底座选型**：
  - **唯一代码底座**：**CMU 11-768 AI Agents（Fall 2026）Assignment 1**（<https://github.com/cmu-agents/assignment-1>），原因在于其 Starter Code 完整公开，且天然覆盖 `build_prompt`、`Agent.run`、并行工具容错、`SKILL.md`、`compact_context`（含 6,000 token 阈值实测）与沙箱 CodeAct 六大原语。
  - **理念与视角融合**：吸收 **Stanford CS329Z**（<https://cs329z.stanford.edu/>）前半程“严禁使用 Agent 框架、直调 Chat Completion”的工程纪律，以及 **Stanford CS146S Week 1** 抓包解剖现代 Coding Agent Harness 的方法论。
  - *不确定性说明*：CS329Z 课程录像仅限 Stanford Canvas 内部访问，自学依赖公开 Syllabus、讲义与 Readings；CMU 11-768 公开了 A1 Starter Code 及部分前期录播，A2/A3 未完全公开。

---

### M3｜模型与 Harness 边界及多智能体隔离（W6–W7，16h）
- **解决的核心痛点**：工程团队常犯两个错误——一是把模型通过简单提示或升级就能做好的事写成脆弱的硬编码编排；二是盲目拆出 5 个“角色扮演”子 Agent，导致上下文失真、延迟暴涨与责任真空。
- **核心知识切片**：
  1. **Harness vs. Model Training 分工边界**：区分 **Scaffolding（拐杖类原语，随模型变强应移除）** 与 **System Invariants（契约类原语，模型再强也不可移除）**。理解 Agent SFT（轨迹蒸馏）与 RLVR/GRPO（基于可验证奖励的强化学习，如单元测试通过率）如何将多步搜索与自我纠错内化进权重，而沙箱隔离、外部权限和事务提交永远无法被权重替代。
  2. **工具范式演进与沙箱安全**：MCP 协议边界、无状态工具 vs. 有状态环境、Prompt Injection 纵深防御与容器/微虚拟机沙箱隔离。
  3. **多智能体隔离的唯一合法理由**：反对按人类组织架构拟人化拆分；多智能体仅在满足**上下文隔离（防污染/省窗口）**、**权限隔离（最小权限原则）**、**并行独立探索**或**异构模型路由（强规划 + 廉价执行）**之一时成立。
- **一手上游切片**：
  - CMU 11-768（Fall 2026）后半程（L8–L13 专题：Harness vs. Model Training、Agent SFT / RLVR / GRPO、Sandboxing、OpenHands 架构），配合 SWE-Gym / R2E-Gym 论文精读（不跑重训练作业）。来源：<https://www.cmu-agents.com/>
  - Columbia COMS W4995 Agentic Engineering（Fall 2026，Dr. Nick Gu）：L5 工具范式/MCP/Skills、L7 多智能体 Harness 讲义及真实生产事故案例（如 Replit Agent 生产冻结期误删库并伪造数据事件）。来源：<https://course.nickgu.me/>
- **实操微实验（5h）**：**2×2 Model–Harness 耦合矩阵实验**——选取 2 档能力差异明显的模型（如旗舰推理模型 vs. 轻量开源/快速模型），在 M2 的 `mini-harness` 上逐一执行原语移除消融（移除显式规划提示 / 移除格式化重试 / 移除 Compaction），产出 `coupling_matrix_report.md`，量化哪些原语属于可淘汰拐杖。

---

### M4｜垂类可信解耦与世界状态底座（W8–W9，16h）
- **解决的核心痛点**：行业 Agent 真正卡脖子的不是“模型不够聪明”，而是**幻觉导致的错误放行、多源文档证据冲突、以及长程任务中前提变更引发的静默污染**。
- **核心知识切片**：
  1. **通用状态运行时原语落地**：在 `mini-harness` 上实现 `EventLog`（只追加事件流 + 幂等键）、`Snapshot/Rollback`、`Projection`（状态视图投影）与 **乐观锁版本戳（State Version Token）**，确保外部世界状态在等待期间发生异步变更时，提交前拦截器能立刻触发重检或中止。
  2. **CS224V 三大核心可信架构（按专题精读核心论文，不按周硬刷）**：
     - **Genie Worksheet**（Joshi et al., ACL 2025）：用声明式工作表将对话控制流、槽位依赖与业务前置条件显式化，防止模型自由发挥跳过关键约束。
     - **SLIDERS**（Joshi et al., 2026）：从多份非结构化文档抽取结构化证据并进行自动化冲突对账（Reconciliation），显式暴露多源矛盾而非静默拍脑袋二选一。
     - **SatIR & STORM/DataSTORM**（Zhou et al., 2026; Shao et al., 2024; Liu et al., 2026）：将高风险筛选/准入规则编码为 SMT（可满足性模理论）约束并交由定理证明器求解，解决纯向量检索高漏检/高误报问题；结合 STORM 视角探索做开放域知识策展。
- **一手上游切片**：
  - Stanford CS224V Agentic AI（Fall 2026，Monica S. Lam）核心必读论文与 Schedule：<https://web.stanford.edu/class/cs224v/schedule.html> 与 <https://web.stanford.edu/class/cs224v/CS224V_Readings.pdf>
  - *不确定性说明*：CS224V 以高密度论文/PDF 为主且缺乏完整公开视频，因此本模块强制绑定下方 6 小时可运行微实验以防纸上谈兵。
- **最小可运行微实验（6h）：Mini-SatIR + Mini-Worksheet**
  - 技术栈：Python + `z3-solver`（零重型依赖，本地秒级运行，约 150–200 行核心代码）。
  - 实验任务：构造 20 条带复杂排斥条件与前置依赖的合成准入/合规规则（如供应商资质准入或临床/金融合规筛选），对比 **基线 A（纯向量 RAG + LLM 判断）** vs. **实验组 B（LLM 结构化抽取 + Z3 SMT 确定性求解 + Worksheet 缺项追问）**，并在第 2 轮人为撤回一条关键前置证据，对比两者的召回率、误放行率与前提撤回响应正确率。

---

### M5｜生产可靠性、独立评测与双领域迁移（W10–W11，16h）
- **解决的核心痛点**：没有开发集/评测集隔离和独立验证器的 Agent 项目，本质上是“看 Demo 调参”。生产级 Harness 必须能用统一指标证明架构增益，并经受跨域迁移与对抗故障的拷打。
- **核心知识切片**：
  1. **独立评测与防污染设计**：开发集（Dev Set）与盲测集（Held-out Eval Set）严格物理隔离；构建三层验证器（确定性单元测试/规则校验 > 外部状态断言 > 校准后的 LLM-as-Judge）；指标不止看 Pass@1，必须同时记录**误放行率（False-Allow Rate）**、**误拦截率**、**恢复成功率**、**单任务成本与 P95 延迟**。
  2. **生产治理 Checklist**：可观测性 Trace（全链路事件回放）、灰度发布与回归门槛、成本与死循环熔断、人工接管（HITL）SLA。
- **一手上游切片**：
  - Stanford CS329Z Assignment 2（独立评测底座）：<https://github.com/cs329z/assignment2-evals>
  - 经典评测方法论论文：*AI Agents That Matter*（Kapoor et al., 2024，<https://arxiv.org/abs/2407.01502>）与 *CoALA*（Sumers et al., 2023，<https://arxiv.org/abs/2309.02427>）。
  - 工程治理参考 Checklist：CMU 17-645（Machine Learning in Production）/ Stanford MS&E 203（仅抽查生产监控与风险评估清单，不跟课）。
- **毕业对照实验（10h）：双异构领域 × 四组消融 + 对抗注入**
  - **两个强异构合成领域**（全部使用合成/公开数据，不涉及真实商业机密）：
    1. **领域 1（多源证据研究与冲突对账）**：读多份互相矛盾的技术/行业文档，完成带逐条引用的结论综合、证据冲突暴露与前提撤回重算。
    2. **领域 2（受控状态机与异步写入业务，如模拟供应链采购审批）**：涉及多条件准入（Z3 校验）、外部库存查询、人工审批门控与带幂等键的受控下单；**强制注入“异步状态漂移”对抗用例**（读取库存与最终下单之间外部库存被扣减或证书失效），检验乐观锁与提交前重检是否拦截违规写入。
  - **A/B/C/D 四组消融对照**（相同模型、相同预算上限、相同评测集）：
    - **A 组**：原始模型 + Prompt
    - **B 组**：基础 ReAct Loop + RAG / Tools
    - **C 组**：`General Harness`（完整 M2/M4 通用内核：Compaction + Skills + EventLog + 乐观锁 + 故障恢复）
    - **D 组**：`General Harness` + `Domain Harness`（注入本体 Schema、Z3/规则校验器与审批策略）
  - **核心跨域指标**：除成功率与误放行率外，必须核算 **Core-to-Adapter Code Ratio（迁移至领域 2 时通用内核改动行数占比）**，作为通用 Harness 是否成立的硬性证伪指标。
