# 2026 AI Agent 与通用 Harness 自学课程蓝图（Gemini 提案 V0.2 / R02）

- **提案方**：Gemini 课程架构协作代理
- **版本与日期**：V0.2（Round 2 修订版），2026-12-10
- **状态**：`Proposed (Revised in R02)`（已吸收 `origin/gpt@694e395` 的 4 项高价值修正，坚持 88h/11 周工时预算与 5 模块架构切片）
- **仓库基线**：`origin/main` (`110ce3b3c0949d9eeb9be7c7b8f56e370da95c6d`)；已审阅 `origin/gpt` (`694e395ce1c393c3c3f9c45e6fb66bb5ac6c4345`)
- **学习者约束**：在职工程师业余自学，每周 **8 小时**，总周期 **11 周**（共 **88 小时**，严格落在 10–12 周 / 80–96 小时约束内）；常规电脑 + 商业/开源模型 API + 轻量云算力（不跑预训练与重 CUDA 算子）。

---

## 1. 核心架构主张与双轨原则（V0.2 修订）

### 1.1 双轨解耦：成熟工程主线 vs. 开放研究主线（吸收 GPT R02 修正）
为避免把研究课程变成“先定架构再自证”的伪实验，本蓝图在每个模块显式区分两条轨道：
- **`[工程主线]`**：已有充分工业界证据与可复现失败案例的系统工程能力（如 Prefix Cache 布局、错误分类与幂等、沙箱隔离、独立评估器）。
- **`[开放研究主线]`**：尚未形成统一理论、必须靠对照实验与反例证伪的架构假设（如通用 Harness 的最小接口定义、显式世界状态的净收益边界、跨域迁移代码复用率）。

### 1.2 失败驱动与早期评测（吸收 GPT R02 修正）
不再把评估推迟到最后一周。从 **M1 开始即引入极简独立评估脚本（Failure-First Eval）**，全课程按“**可观察的失败 → 解释失败机制 → 候选干预 → 独立运行验证 → 界定抽象边界**”的闭环推进。

### 1.3 最小运行时接口草案与分层契约（回应 GPT Q08，V0.2 细化）
将 `General Harness` 与 `Domain Harness` 划分为清晰的两层接口，**明确将外部授权与预提交校验从普通工具调用中剥离**：

- **Layer 1：领域无关的执行与状态运行时原语（`General Harness`）**
  - `TaskSpec`：任务目标、步数/Token/金额硬熔断上限、超时约束。
  - `ActionCall`：工具名、参数、**幂等键（`idempotency_key`）**、静态副作用分级（`READ | IDEMPOTENT_WRITE | IRREVERSIBLE_WRITE`）。
  - `Observation`：结构化载荷 + **四态错误分类（吸收 GPT R02 修正）**：
    - `OK`：正常返回
    - `RETRYABLE`：瞬态错误（限流/网络抖动），允许退避重试
    - `PERMANENT`：参数非法/资源不存在，回流模型自我修正
    - `UNKNOWN_COMMIT`：工具响应超时但外部提交状态未知——**严禁模型直接重试**，必须触发幂等查询/对账协议
    - `DENIED`：权限/规则拦截，禁止绕过
  - **4 个领域无关状态原语**：`EventLog`（只追加事件与因果指针）、`Snapshot/Rollback`（检查点与恢复）、`Projection`（面向 LLM 的紧凑只读视图投影）、`StateCommitGuard`（乐观锁版本戳与提交前重检钩子）。
- **Layer 2：可信执行与授权边界（`Runtime Interceptor` + `Domain Plugin`）**
  - `AuthorizationInterceptor`：**执行权归属 Runtime（不可由 LLM 绕过或自评风险）**，但其动态判定谓词（`PolicyPredicate`，如“采购价超近 90 天均价 15% 需人工审批”）由 `Domain Harness` 插件注入。
  - `Domain Harness` 注入：`Ontology Schema`、`Transition Rules & PolicyPredicate`、`Domain Verifier`（规则/Z3 SMT 求解器）。

> **可证伪检验标准**：将同一套 `General Harness` 从领域 A 迁移至异构领域 B 时，**通用内核代码修改量应 < 5%**，且严禁将核心逻辑偷藏进领域 Skill 脚本中；同时强制引入**第三反例域 C（短程无副作用确定性任务）**，检验重架构是否带来负收益。

---

## 2. 5 模块架构切片、11 周精确排期与受控实验映射（共 88 小时）

为防止 GPT 的 E1–E4 四套正交实验把在职学习总工时拉爆至 140h+，V0.2 将 **E1–E4 精简并原生嵌入 M2–M5 的各阶段实验槽位中**，总预算严格锁死在 **88 小时**：

| 模块 | 周次 | 预算 | 核心工程问题 | 嵌入式实验与独立验收产物 | 轨道重点 |
|---|---|---:|---|---|---|
| **M1 模型物理边界与推理约束** | W1–W2 | 14h | LLM 计算、缓存与约束解码如何反向约束 Harness？ | `eval_v0` 极简断言框架 + `token_cache_bench.py`（Prefix Cache 命中率、TTFT 与成本诊断） | `[工程主线]` |
| **M2 最小可测运行时与上下文控制** | W3–W5 | 24h | 零框架最小内核原语是什么？如何区分 4 类工具错误与管理上下文？ | `mini-harness`（基于 CMU 11-768 A1 底座）+ 标杆 Harness 抓包解剖 + **轻量 E1（S0/S1 上下文对照）**；W5 末尾切入贯穿项目 V0 | `[工程主线]` |
| **M3 模型–Harness 耦合与多智能体边界** | W6–W7 | 16h | 模型升级后哪些原语该删？多智能体何时才不是负优化？ | **精简 E3（2 档模型 × 原语逐项移除交叉矩阵）** + 单/多 Agent 隔离与串行基线对比报告 | `[工程 + 研究]` |
| **M4 垂类可信解耦与世界状态底座** | W8–W9 | 18h | 如何用通用状态原语 + 形式化校验防幻觉放行与异步漂移？ | `mini-world-state`（EventLog + 乐观锁 + Z3 `Mini-SatIR` + `Mini-Worksheet`）+ **完整 E1（S0–S3 状态对比）与 E2（V0–V2 执行边界 + `UNKNOWN_COMMIT` 故障注入）** | `[研究 + 工程]` |
| **M5 独立评测、三域迁移与综合实战考核** | W10–W11 | 16h | 如何证伪“伪通用”？如何证明真正吃透架构而非照抄代码？ | **E4（领域 A/B 迁移 + 反例域 C 成本对比，测内核改动率 < 5%）** + 3 小时盲盒故障诊断与拆件考核（Capstone Exam）+ 生产治理 Checklist | `[工程 + 研究]` |

---

## 3. 各模块核心切片、上游一手资料与实验规格

### M1｜模型物理边界与推理约束（W1–W2，14h）
- **核心知识切片**：
  1. BPE Tokenization 对结构化协议的影响；Transformer Attention / GQA / MoE 对吞吐与延迟的影响。
  2. Prefill vs. Decode、PagedAttention 与 Prefix Caching（RadixAttention）如何约束静态前缀与动态日志分区；**约束解码（Structured Output）为何只保语法合法、不保事实正确且可能损毁隐式推理**。
  3. SFT / RLVR / GRPO 的系统级行为含义（只建立可检验的行为预期，不空口归因具体训练配方）。
- **上游一手切片**：
  - Stanford CS336（L1/3/4/10/12 + 后训练专题）：<https://cs336.stanford.edu/>
  - UC Berkeley Scalable AI（Fall 2026，L18–L20 推理引擎 vLLM / SGLang / Dynamo）：<https://scalable-ai.eecs.berkeley.edu/F2026/>
- **实操与早期评测（4h）**：搭建 30 行 `eval_v0` 独立判分器；运行 `token_cache_bench.py`，在同一推理配置下实测“前缀稳定 vs. 前缀抖动”的 cache hit、TTFT 与单任务美元成本（坚持正确性优先于缓存命中）。

### M2｜最小可测运行时与上下文控制（W3–W5，24h）
- **核心知识切片**：
  1. **逆向解剖标杆 Harness（3h）**：抓包分析 Claude Code / Codex / Gemini CLI 的真实消息体、工具定义与截断行为（借鉴 Stanford CS146S Week 1）。
  2. **零框架最小运行时（10h）**：实现 `TaskSpec`、`ActionCall`（含幂等键与副作用分级）、`Observation`（含 `OK / RETRYABLE / PERMANENT / UNKNOWN_COMMIT / DENIED` 四态异常分类）、并行工具执行、步数/预算熔断与结构化轨迹落盘。
  3. **Context Builder、Skill 渐进加载与轻量 E1（7h）**：实现 `SKILL.md` 元数据发现与按需加载（明确技能加载不等于授权）；跑通 **轻量 E1**，对比 `S0（原始追加+文件工作区）` 与 `S1（阈值触发 Compaction）` 的信息损失与 Token 成本。
  4. **贯穿项目 V0 提前切入（4h）**：在 W5 末尾直接把贯穿项目（跨文档研究只读子集）接入 `mini-harness`，避免后续模块脱离真实负载。
- **唯一代码底座与上游切片**：
  - **唯一代码底座**：CMU 11-768 AI Agents（Fall 2026）Assignment 1（<https://github.com/cmu-agents/assignment-1>），覆盖 `build_prompt`、`Agent.run`、并行工具容错、`SKILL.md`、`compact_context` 与沙箱 `run_python`。
  - **工程纪律融合**：Stanford CS329Z（<https://cs329z.stanford.edu/>）零框架约束（注：录播仅限 Canvas 校内，参考公开大纲与 Readings）。

### M3｜模型–Harness 耦合与多智能体边界（W6–W7，16h）
- **核心知识切片**：
  1. **Scaffolding（拐杖）vs. System Invariants（契约）**：结合 CMU 11-768 L8–L13（Harness vs. Model Training、SFT/RLVR/GRPO、Sandboxing、OpenHands），厘清模型能力跃升后哪些脚手架应删除、哪些边界永不可删。
  2. **工具范式演进与多智能体隔离**：结合 Columbia COMS W4995（Fall 2026，L5 工具/MCP/Skill、L7 多智能体 Harness 与 Replit 生产删库事故复盘，<https://course.nickgu.me/>），确立“**先测串行单 Agent 基线，仅在上下文污染/权限隔离/并行探索成立时才启用子 Agent 委托**”的纪律，并显式核查子 Agent 返回的证据与错误传播。
- **核心受控实验（6h）：精简 E3（Model–Harness 交叉矩阵）**
  - 选取 2 档能力梯度模型（旗舰推理模型 vs. 轻量开源/快速模型），在同一任务接口下分别记录原生 Tool Calling 与兼容适配，逐项执行原语移除消融（移除显式规划模板 / 移除格式化重试 / 保留确定性 Guard），输出成本-质量前沿与“可删原语清单”。

### M4｜垂类可信解耦与世界状态底座（W8–W9，18h）
- **核心知识切片**：
  1. **通用状态运行时落地**：在 `mini-harness` 中加入 `EventLog`、`Snapshot/Rollback`、`Projection`、乐观锁版本戳与 `AuthorizationInterceptor`（由 Domain 注入 `PolicyPredicate`）。
  2. **CS224V 三大可信架构精读（按专题读论文，不按周刷课）**：Genie Worksheet（声明式状态机约束）、SLIDERS（多文档证据抽取与冲突对账 `ConflictState`）、SatIR（SMT 约束满足高召回检索）及 STORM/DataSTORM。来源：<https://web.stanford.edu/class/cs224v/schedule.html> 与 <https://web.stanford.edu/class/cs224v/CS224V_Readings.pdf>。
- **两项核心受控微实验（共 9h）**：
  - **Mini-SatIR + Mini-Worksheet（4h）**：Python + `z3-solver`（~180 行）实现多条件准入约束求解器，对比纯向量 RAG 与 Z3 求解在前提撤回下的召回率与误放行率。
  - **完整 E1（S0/S1/S2/S3 状态对照）+ E2（V0/V1/V2 执行边界）（5h）**：在模拟采购业务 API 上注入参数越界、额度超限、**异步库存漂移**与 **`UNKNOWN_COMMIT`（超时但外部已提交）**，验证非法提交归零与无重复副作用。

### M5｜独立评测、三域迁移与综合实战考核（W10–W11，16h）
- **核心知识切片**：
  - 开发集/盲测集物理隔离、预注册评估口径、三层验证器（确定性规则 > 外部状态断言 > 校准 LLM-as-Judge）；参考 Stanford CS329Z A2（<https://github.com/cs329z/assignment2-evals>）、*AI Agents That Matter*（<https://arxiv.org/abs/2407.01502>）、*CoALA*（<https://arxiv.org/abs/2309.02427>）及 CMU 17-645 / MS&E 203 生产检查清单。
- **E4 三域迁移验证（10h）**：
  - **源域 A**：跨文档证据研究（含平权权威证据互斥冲突与前提撤回）。
  - **目标域 B**：模拟制造供应链采购（含异步状态漂移与受控写入）。
  - **第三反例域 C（吸收 GPT R02 建议）**：短程、无副作用的确定性数据转换/单次脚本生成，专门验证 Thin Harness / 普通程序在何时完胜重状态架构。
  - **防偏见纪律**：预注册指标与预算；冻结 `General Harness` 后再迁移至 B/C，核算通用内核改动率（目标 `< 5%`）与端到端工时/美元成本。
- **综合实战考核（Capstone Exam，3h，回应 GPT Q12）**：
  1. **盲盒事故尸检（60m）**：从含 3 个隐藏故障（Prefix Cache 失效、`UNKNOWN_COMMIT` 误重试重复扣款、Compaction 丢约束越权）的 Trace 与代码中定位根因并提交最小修复 + 回归测试。
  2. **跨模型“拆拐杖”实验（90m）**：在强模型上删掉 ≥ 2 个负优化脚手架原语，证明降本不降质，同时论证 1 个永不可删的确定性 Guard。
  3. **新域架构裁决（30m）**：针对未见过的第三领域，用 1 页纸给出 Thin vs. State-centric 选型及可证伪指标。
