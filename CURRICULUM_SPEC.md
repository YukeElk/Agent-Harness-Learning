# AI Agent Systems Engineering & General Harness Research
# 课程规格（CURRICULUM_SPEC）

- 规格版本：1.0.0-rc2
- 状态：Lead Author revision rc2 / Pending final review（rc1 独立评审无阻塞；已落实三项非阻塞建议，未发布）
- 日期：2026-12-13
- 主笔：GPT；评审：Gemini；最终裁决：人类调度者
- 当前正式基线：main @ 28a575a044a17a0f1f6280b102e1ad58cc14f0a1；遵循 main/COLLAB_PROTOCOL.md。
- 设计共识基线：GPT R05 @ 606551050f7fbb930807ce11177fad73e241b6ff；Gemini R05 签收 @ 27f97fea3c56268f512b518b931e729993c76267。
- 首次独立评审基线：rc1 @ 20719a67466fbcd662a184043562a67266034e4f；Gemini review @ 7556c2e86dba1f4bbd1fc86e5551b23a0ea5b2f7（APPROVED WITH MINOR NON-BLOCKING SUGGESTIONS）。本 rc2 已落实三项微调，等待对新版本的确认及人类明确放行。
- 配套技术规格：[ARCHITECTURE.md](ARCHITECTURE.md)（同版本）；本文件定义学习目标、知识边界和教学验收，技术实现以配套规格为准。

> **范围声明：本规格定义完整的三层课程体系，而不是已编写完成的教材。Coding Agent 首期实施仅限 Tier I 所需的教学运行时、模拟服务、离线 fixture、实验骨架、独立验收及 T1–T5。Tier II/III 的教材、真实 GPU 集群实验和原创研究不属于首期自动实施范围。88 小时只是 Tier I 的建议学习预算，不是完整课程知识体系的容量上限。**
>
> 设计共识不等于实证结论；课程必须允许实验否定提出者的架构假设。草案需 Gemini 独立审稿、主笔修订及人类明确放行，才成为 main 的正式规格。

---

## 1. 学习者、目标及知识边界

### 1.1 学习者画像与先修

面向已经具有软件开发、接口调用、系统工程或行业应用经验，希望从 AI 应用工程进一步走向 Agent 系统架构及通用 Harness 研究的学习者。假设具备 Python 基本读写能力（有其他语言背景亦可快速迁移）、Git、API、基础数据库概念。数学只要求能读懂简单概率、数量级、比例和矩阵的形状含义。无需深度学习训练经验。

课程采用独立中文教材；专业术语首次出现附英文及清晰定义；课程原始材料优先使用高校官方讲义、论文、作者仓库和一线系统文档。不得要求读者必须先通读全部英文公开课才能理解教材。若缺少数据库事务或 Python 基础，提供独立预备材料，不将其混入主课的 Agent 概念。

### 1.2 总体能力目标（Learning Outcomes）

| ID | 结课能力 | 独立可观察证据 |
|---|---|---|
| LO1 | 解释大模型如何从输入产生输出，以及模型机制如何限制或启发 Harness 设计 | 对一个多轮工具调用 trace 解释 token、embedding、attention、自回归、模板、推理及后训练行为；估算缓存与容量，区分实测与估算 |
| LO2 | 从零构建并理解最小 Agent 运行时，而非套用框架 API | 自己补齐主循环、工具协议、停止/预算、错误观测、上下文及日志；对未知工具、畸形参数、预算耗尽进行独立验证 |
| LO3 | 构建可信垂类行业 Agent | 能将领域数据、证据、状态、规则、授权和验收分离；实现档案 A 的证据撤回与采购 B 的模拟受控提交 |
| LO4 | 根据任务和模型条件选择系统机制 | 能比较普通程序、固定工作流、薄 Harness、增强状态与委托；用成本、正确性、恢复与风险证据论证取舍，不预设复杂方案更优 |
| LO5 | 理解 Model–Harness–Serving 的耦合 | 区分模型能力、协议适配与推理资源；解释前缀缓存、批处理、排队、KV 容量、长程任务关键路径及后训练与工具反馈的关系 |
| LO6 | 科学地验证通用性和可靠性 | 独立评估器、反事实、变异体、重复运行、迁移及反例；能报告失败、负结果和证据局限 |

Tier I 使学习者具备上述六项能力的系统级基础，并以可运行的最小实验验收。Tier II 强化专门领域的理论、工程与实验能力；Tier III 以开放研究报告验收，不要求证明某一架构必胜。

### 1.3 非目标与教学约束

- 不以训练基座模型、推导完整反向传播/RL 优化算法、手写 CUDA/Triton、调优 GPU kernel 为必修；不回避对机制、训练目标和资源公式的概念解释。
- 不以掌握某个 Agent 框架、MCP 客户端、特定模型厂商 API 或完成全部名校作业为目标。
- 不做真实高风险业务写入、不抓取凭证、不要求截获商业闭源客户端私有网络流量。模拟业务环境用于比较不同保证。
- 不将文件系统、向量数据库、知识图谱、状态机、Z3、多 Agent 或 RLVR 预设为所有任务的标准组件。
- 不要求购买 GPU、配置重型集群或付费 API 才能完成 Tier I。真实模型表现、真实缓存命中及线上统计收益只有实际测量才能作结论。
- 不把系统工程保证当作事实绝对真实：规则、数据、证据抽取、执行环境本身可能有误，必须声明保证的条件。

---

## 2. 统一概念模型与原理地图

### 2.1 五个逻辑层次

| 层次（由底向上） | 主要对象 | 必须理解的跨层关系 |
|---|---|---|
| L1 Model Architecture & Post-Training | Tokenizer、embedding、Transformer、Attention、位置、自回归、GQA/MoE、预训练、后训练、采样 | 输出是条件概率生成；协议与行为受到模型版本、训练数据、训练目标和解码影响 |
| L2 Inference & Serving Systems | 推理 API、Prefill/Decode、KV Cache、批处理、调度、量化、硬件及可观测统计 | 服务决定时延、吞吐、上下文容量与代价；模型请求性能不等于整个 Agent 任务性能 |
| L3 General Harness | 任务生命周期、Agent Loop、上下文组装、工具、技能、持久化、恢复、能力匹配、评估入口 | 承担有限预算执行、可信工具边界和可观测过程；可选机制需标准接口，必要保证不能跳过 |
| L4 Domain Harness | 本体、证据、领域规则、事实时间、业务状态、工具契约、验收 | 领域语义决定什么是事实、正确结果、合法操作及不可接受风险；外部权威系统决定真实提交 |
| L5 Application & Environment | 用户目标、档案、业务数据库、工具服务、动态事件与最终产物 | 任务目标、观察和真实环境变化经由可信接口联系各层；系统不能以模型叙述替代现实状态 |

这是一张知识地图，不是五个必须部署的服务。尤其 L2 不由首期 Harness 自行实现，L4 也不要求全部领域采用同一种状态数据结构。

### 2.2 六项原理地图（全课程贯穿，不能被框架教程替代）

| ID | 原理体系 | 必修概念与问题 | 对应周次/深化 |
|---|---|---|---|
| P1 | Model Computation | Token 与 token ID、embedding、Transformer block、自注意力、因果掩码、位置、自回归、采样；Prefill/Decode、KV 与 prefix cache；为何上下文长不等于有效利用 | W1–2、W4；Tier II-A |
| P2 | Model Behavior | 预训练、SFT、偏好优化、RL/RLVR/GRPO 的目的与边界；Chat Template、工具反馈、受限解码语法/语义、GQA/MoE 的资源差异；为何不能由一次行为推断训练配方 | W2、W6；Tier II-B |
| P3 | Runtime | Task/Proposal/Action/Observation/Result、workflow vs agent、预算、工具注册、状态与上下文、工作集与持久日志、Skills、协调与终止 | W1、W3–7；Tier II-B |
| P4 | Domain Reasoning | 原始记录→观察→主张/证据→推断→业务决策；领域本体、规则、缺失/冲突、支持链、时态与反事实；模型不等于权威事实源 | W5、W8–9；Tier II-C |
| P5 | Reliability | 最小权限、失败关闭、授权与验收的区别、幂等、原子提交、TOCTOU、未知提交、补偿、恢复与资源冲突域 | W3、W7–9；Tier II-C |
| P6 | Generalization & Evaluation | 合理基线、可替换接口、消融、反例、成本质量权衡、独立评价、重复运行稳定性与可证伪研究 | W1、W4、W6、W10–11；Tier II-D/III |

### 2.3 核心术语口径

- Model：给定输入产生概率性输出的模型；模型推断与事实证据、业务授权不同。
- Harness：围绕模型完成任务的运行时及支持机制；本课程探索最小公共执行契约与可选能力，并不把一切外围系统强制纳入同一内核。
- Agent：在目标约束下，依据观察选择下一步行动并影响任务进程的系统。固定规则程序或 workflow 可以没有模型自主行动。
- Context：一次模型调用可见的输入工作集；Memory：跨调用/会话可取回的信息；Trace：记录观察、提案、执行及结果的审计材料；三者不等于权威世界状态。
- World State：对环境实体、关系与状态的表示；区分权威数据、原始观察、推断主张与行动许可。状态表示可选，业务必须满足的保证不可选。
- Domain Adapter：领域语义与能力的实现/配置，不能绕过可信模型/工具接口。
- Verifier：检查产物、主张或约束的独立评价组件；不等于执行授权，运行中的预提交检查也不能替代权威原子提交。
- Serving：模型推理服务层；关注请求与资源调度以及端到端任务性能。术语在首次使用时解释，不将其与 Agent Runtime 混称。

---

## 3. 三层完整课程设计

| Tier | 课程定位 | 必须掌握与验收 | 建议节奏 |
|---|---|---|---|
| I. Agent Systems Engineering | 核心基础；共同的系统心智模型与最小可测实现 | 5 模块、10 知识单元、11 周；六项原理地图、A/B/C 任务、T1–T5、ADR、未见域 D 考核 | 11×8h=88h 建议；先试做校准 |
| II. Advanced Agent & Model Systems | 四专题专业深化；按需独立结业 | 推理服务、模型与 Harness 协同、垂类世界状态、评测科学；每专题都有完整原理、案例、独立成果 | 不计入 88h；按专题规划，见 §6 |
| III. General Harness Research | 五个开放问题的研究体系 | 至少选一问题，完成可证伪假设、反例、基线、预注册、复现记录和研究报告 | 不设统一硬时限；按研究产物收敛 |

Tier I 是后续研究的入门门槛，并非全部理论知识的终点。Tier II 不必四科全部完成才能开始 Tier III；具体研究题需要对应专题能力。三层正文应形成可阅读的教材，而非只提供书单或作业指针。

---

## 4. Tier I：5 模块 × 10 知识单元 × 11 周

### 4.1 模块与知识结构

| 模块 | 知识单元 | 周次 | 建议工时 | 可验收的里程碑 |
|---|---|---|---:|---|
| M1 智能体与模型底座 | U01 计算与系统边界；U02 模型生成、推理与后训练基础 | W1–2 | 16h | G1：对领域 A 微型任务建立基线、独立评估、解释模型/Serving/运行时 |
| M2 最小可测运行时 | U03 执行语义与模型协议；U04 Tools、Context、Memory、Skills | W3–5 | 24h | G2：领域 A 只读 V0，原文可追溯、可停止、可评估 |
| M3 耦合、执行与协调 | U05 Model–Harness 耦合；U06 行动、隔离、授权、恢复与委托 | W6–7 | 16h | G3：可解释协议差异与可信边界，T1 的关键用例通过 |
| M4 垂类与状态可靠性 | U07 领域本体、证据及规则；U08 状态、时间、权威提交与验证 | W8–9 | 16h | G4：T3/T4、EVAL-CF 与模拟事务 T2/T5 通过；解释保证适用条件 |
| M5 通用化与独立评价 | U09 迁移与生产评价；U10 研究方法与架构裁决 | W10–11 | 16h | G5：A/B 迁移、C 对照、双变异体、D 综合考核及研究报告 |
| 合计 | 10 个知识单元 | 11 周 | 88h | 形成一个可复现教学项目与学习记录 |

以 3h 原理/精选阅读 + 3h 实验 + 1h 独立验收/ADR + 1h 缓冲为常态；W11 调整为 3h 考核、3h 复盘/理论、1h 结果记录、1h 缓冲。W1 即切入领域 A，后续所有机制尽可能用同一数据和原型解释。每周的阅读预算用于精选切片而非观看所列全部视频。工时是学员建议值，不含教材编写和 fixture 制作；未试做前不能承诺恰好 88h。

### 4.2 逐周教学与验收

每周由教师/教材提供问题、原理讲解、可运行 starter、独立测试及解释题。下表的来源编号在 §9 展开。标为延伸的工作不计入必修预算。

| 周次 | 必修原理与关键问题 | 3h 级最小实践与交付物 | 独立验收/ADR | 主要来源；延伸 |
|---|---|---|---|---|
| W1 · U01 | Task、Model、Harness、Environment；从 token 到输出/工具提案/观察的完整闭环；直接调用、workflow、agent 的区别；训练与推理；评估独立性 | 3–5 份合成档案，同一问题的直接回答与确定性检索流程；建立 eval_v0 和原始证据索引 | 正常答案、缺证拒答、终止；说明何时普通程序足够 | S01/S02/S05/S06；CoALA 扩展 |
| W2 · U02 | BPE/token ID、embedding、Transformer block、self-attention、位置、因果生成与采样；Chat Template、语法/语义；Prefill/Decode、KV/Prefix Cache、批处理与调度直觉；端到端时延 | 单一离线 trace 账本：对比稳定/变动前缀，分解 cache/uncached/output tokens、TTFT/TPOT、排队/工具等待及费用；给出 KV 容量估算 | 正确计算已知用量，未知值不填零；区分模型权重、KV、其他开销；语法正确而事实错误的反例 | S05/S07/S08；真实引擎和详细数学归 Tier II |
| W3 · U03 | TaskSpec、ActionProposal、工具 Schema/协议、Observation、RunResult；主循环、生命周期、步数/预算、错误语义、日志 | 在 starter 中补齐最小 Agent Loop；ScriptedModel + search/read 接入 A；有限重试与停止 | 畸形调用、未知工具、超预算及无进展终止；模型只提案 | S01/S02/S03；原版 CMU A1、CS329Z A1 选做 |
| W4 · U04 | 工作集与 append-only trace、检索与证据选择、上下文压缩/重置/外置、信息损失、Skills 渐进加载、缓存取舍 | 固定相同检索输出，S0 原文/文件工作区与 S1 压缩对照；显式保留规则和来源，技能索引触发小例 | 约束丢失、引用可回查、相同任务预算与真实/合成 token 口径；不强制压缩更好 | S02/S04/S11/S12；检索重排、完整压缩矩阵归深化 |
| W5 · U04/U07 入门 | 工具契约、少而强工具、领域字段、结构化输出、证据定位与蕴含、技能不等于授权；公开 Harness 设计 | A V0：retrieve→extract→cite→verify；仅比较两份精简公开或脱敏 trace（≤45min），不用商业私有抓包 | 引文 ID/位置有效、缺证不编造；标注语义检查边界；G2 | S03/S04/S11；开源源码深读与复杂 RAG 选做 |
| W6 · U05 | GQA/MoE、预训练/SFT/偏好优化/RLVR/GRPO 的目的；工具输出 loss masking 的条件性；模型模板、特殊 token、协议与解析器；scaffold vs invariant | 两档模型×一个可选原语的最小比较方案；默认用 Scripted/Replay 分析协议排障，实际两端点可选；一项生成/格式修复对照 | 说明差异来自何种可区分假设；若仅回放，标明未验证真实模型效果；不预设删件降本 | S02/S05/S07/S08/S09；真实跨模型因子实验归 II-B |
| W7 · U06 | 副作用分级、最小权限、可信 ToolContract、RequiredGuarantees 集合、能力匹配、Fail-Closed、委托/隔离；Dry-run 与真实提交；只读/写并行边界 | 模拟敏感工具的权限门控与能力缺失；单 Agent vs 委托的同案例 trace 分析；不另建多 Agent 框架 | T1：缺能力拒跑、伪造授权拒绝、合法控制样例通过；委托结果契约与审计；G3 | S03/S01/S02；真实多 Agent 与沙箱扩展 |
| W8 · U07/U08 | 本体、观察/主张/证据链、冲突/缺失、规则与推断；valid/transaction 双时间轴；Self-Faithfulness 思想与反事实 | A 增量 d1–d7，比较薄方案重读与显式依赖/证据记录；Python/SQLite 规则过滤和反事实 | T3：只撤回失效支持；T4：冲突不按到达顺序自动覆盖；EVAL-CF：决定性条件翻转、无关变量不变、独立支持保留 | S04/S13/S14；Z3、SLIDERS、Genie、完整时态库归 II-C |
| W9 · U08 | 权威状态、TOCTOU、事务/CAS、稳定操作身份、幂等回执、未知提交与对账、补偿、作用域集合与并行；模拟不等于回执 | 在预置 SQLite 表、客户端及故障 fixture 上补齐原子事务、指纹、条件 UPDATE、回执与冲突域调度，通过统一测试入口选择 labs/w09，使核心 T2/T5 由红转绿；复跑 T1 | 无重复/非法提交；T2.b 分别验收 IDEMPOTENCY_CONFLICT 与 PENDING_SCOPE；T5 验收合法独立写及 Dry-run；缺保证停机；本地 rollback 不冒充撤销 | S03/S02/S04；分布式事务、Saga、真实集群选做 |
| W10 · U09 | 公共契约冻结、适配/复用、评估器盲区、迁移工时、回归、生产可观测性及成本-质量-风险 | 复用 A 的内核接入 B；C 使用普通脚本对照；Positive Control + Mutant 1 + Mutant 2；统计核心/适配 diff | A/B 共享契约及回归；C 有理由选择简单方案；发现只检查 ID 的评估器盲区；不要求固定代码率/收益 | S01/S02/S03/S10/S15；Harbor、规模化迁移选做 |
| W11 · U10 | 研究假设、独立基线、反例、重复运行与 pass@1/pass@k/pass^k、模型裁判及统计局限 | 标注 synthetic 的多试次记录计算指标；3h 独立考核：事故诊断、机制取舍、未见域 D 架构裁决 | H1–H4 的可证伪论证；安全关键测试合格；允许负结果、未知项及不做真实 API；G5 | S09/S10/S15；多次真实模型统计与研究报告归 II-D/III |

### 4.3 W2/W6 模型原理最低深度（防止变成 API 教程）

W2 正文必须从一个小例子说明文字怎样映射成 token 序列与 embedding，Transformer 如何通过 self-attention 和后续层形成上下文相关表征，因果约束如何支持逐 token 自回归，采样怎样引入不确定性。用图解释 Q/K/V 与注意力直觉，不要求推导矩阵。区分输入格式、模型生成、结构化解析及真实工具执行，解释为何合法 JSON 不保证事实正确。

W2 的服务章节采用简单 KV 容量模型（适用标准 attention/GQA 的近似；层数 L、KV heads h、head dim d、元素字节 b、活跃 token 数 n）：KV bytes ≈ 2×L×h×d×b×n；多个活跃序列按实际长度与共享情况估算。单独计算权重、运行时缓存、临时缓冲等；说明 MLA、量化、分页、前缀共享会改变估算。用记录的输入/缓存/输出统计和计价单位计算费用，不以 TTFT 单独断言缓存命中。

W6 正文应解释预训练和后训练的不同监督信号与目标、SFT 如何改变行为、RLVR 与可验证奖励、工具输出掩码为什么只涉及损失计算而不保证自愈、模型协议及模板为何可能不同；用 GQA/MoE 的直觉说明计算/资源差异。对不同模型的实际表现只以观测及控制变量为依据，不以课程示例推断未公开训练配方。

### 4.4 四域贯穿项目

| ID | 场景与初始数据 | 预期成果与边界 |
|---|---|---|
| A 合成档案研究 | 3–5 份初始合成文档，扩展至 d1–d7；稳定 ID/版本/文本位置、时间和来源，含实体同一性推测、独立支持与互斥观察 | 可引用答案、主张与证据、明确 unknown/contested；前提撤回不删除原始记录，保留独立支持。W1→W5→W8→W10 |
| B 模拟采购 | SQLite 权威服务：供应商、库存、额度、授权、订单与幂等回执；可注入并发变化与响应丢失 | 受控写入与审计；正常采购、越权拒绝、CAS 冲突、同键异参、未知提交/对账及补偿；全部为模拟。W7→W9→W10 |
| C 反例域 | 纯 CSV 规范化或确定性转换，有独立真值、短程且无外部副作用 | 普通程序、薄 Harness 与增强机制对比；允许不用 Agent。W10 |
| D 未见域 | 由评审或人类在考核前保留具体题目与样例，不在公开教学 fixture 中泄露 | 依据真实任务约束完成架构选择、必要能力与可证伪评价方案。W11；不是 B 的重复练习 |

A 的薄基线允许访问同一证据并重扫原文，不能专门禁止正确复算；B 的安全弱基线仅在模拟服务的隔离测试运行，绝不用于真实资源。C 的“简单方案更好”不是预设答案。D 是未见领域架构题而非真实生产部署。

---

## 5. Tier I 考核、教材与进度控制

### 5.1 验收要求与评估方法

- 所有必修实验应有固定的输入、已知预期、独立判分与可复跑命令。T1–T5、EVAL-CF 的精确定义和数据契约见 ARCHITECTURE.md。安全不变量的测试属于硬门槛；性能增益、模型效果和通用性不能规定必须提升。
- 统一测试入口须支持参考实现与学员练习的显式切换，并复用相同独立 oracle 和适用 fixture。默认参考目标应全绿；指定周次的 starter 关键步骤初始预期红，学习者补齐后转绿。不得让 starter 隐式调用参考解答、静默回退参考实现或变更预期结果。具体命令和目标解析契约见 ARCHITECTURE.md §7。
- 每周一份不超过一页的 ADR：问题、可选方案、选择依据、失败/反例、实测或待证、成本与残余风险。记录实际学习时间，用于校准而不是限制理论内容。
- W10 采用正例及双变异体测试评估器：Mutant 1 伪造不存在的引文；Mutant 2 引文真实但不支持主张。确定性检查应检出前者；对后者通过独立人工/可选模型语义评估揭示盲区；误拒与漏检同时记录。
- W11 使用标记 synthetic 的记录演示 pass^k：同一任务的多次独立或相关试次，报告全部成功与至少一次成功的不同定义。不得将异质任务平均成功率直接取 k 次方。真实模型指标须报告样本数、版本、环境重置、预算及不确定性。
- 统一观察指标：任务完成、证据定位/支持、规则违规、合法任务误拒、未确定状态、恢复、预算、时延、实际或估算费用、迁移变化。缺失的统计标 unknown/N/A，不写 0。单例确定性验证仅能证明已声明 fixture 中的行为。

### 5.2 W11 综合考核（3h）

| 部分 | 时长 | 考核内容 | 评分建议 |
|---|---:|---|---|
| A 事故诊断 | 60min | 三份独立或组合 trace：缓存/消息布局、未知提交/重复操作、压缩遗漏约束；定位根因，提交最小修复与回归证据 | 35 分：原因准确、修复合适、验证有效 |
| B 机制取舍 | 90min | 比较两个已有配置或回放结果，选择一项可删/应保留的 scaffold，解释模型、协议与环境条件；证明至少一个必要外部保证不能由模型自行替代 | 35 分：控制变量、证据、代价与局限；允许实测不宜删 |
| C 未见域 D | 30min | 一页架构裁决：普通程序/workflow/agent、可信边界、所需端口、可能失败、验收和反例 | 30 分：任务理解、边界、可证伪性 |

建议总评 ≥75/100 并通过所有规定的确定性安全关键测试；评分阈值为课程设计建议，不是研究收益阈值。若未通过安全关键项，先修复并重测；不能靠其他得分抵消非法提交。未见域题目由独立方保存，公开仓库只能放题型、评分 rubric 与示例，不把公开题称为真正盲测。默认无需实时 API 或 GPU 完成考核。真实模型研究若未做，在结业记录中明确未验证。

### 5.3 统一章节写作规范（适用三层）

每章均可独立阅读，结构如下：
1. 真实问题或失败案例：输入、环境、过程和结果，不以术语列表开始。
2. 原理：定义对象、因果机制与适用前提；解释为什么，而非只教怎么调参数。
3. 可观察系统机制：消息、状态、数据、日志、协议、接口示意。
4. 候选设计：至少比较一个简单基线与增强机制，说明职责与不变量。
5. 实验：可运行输入、过程、预期测试及独立判分；预期与实际结果明确区分。
6. 反例与边界：说明何时无需机制、何时无法提供保证、潜在副作用。
7. 自测：解释题、预测题、排障/设计题；课程核心不是照抄代码。
8. 一手来源：精确节/页/版本或 commit、公开状态和许可；扩展阅读与必修切片分开。
9. 公开课视频巩固（用户要求）：本章完整中文正文之后提供核验过的对应课程录像与观看重点、自测问题；无确认录像则标明并附讲义/论文。细则及入口见 §9.1。

必要概念图采用纯文本/Mermaid 或后续批准的 HTML 原型，不提交二进制媒体。模型原理要求图解与概念性算例；代码练习不得取代正文。课程不需要提供未经许可的他校课件副本。实现说明要明确哪些代码由 starter 提供、哪些必须由学习者补齐、哪些是参考解答，禁止把所有答案写进 starter 后仅让学员运行。

---

## 6. Tier II：四个专业深化专题

每个专题为独立课程单元，有完整正文和独立结业能力。建议的入门学习时间是**暂定规划区间**，不是用户已确认预算或实测工时；真实硬件实验与大样本研究另计。所有真实模型、集群和复杂工具链均按可用资源选择。

### II-A Inference Systems：推理服务与 Agent 系统联合优化

- 先修：Tier I P1/P2/P5，W2/W6；主要来源 S05/S07/S08。
- 目标：能够为自托管模型设计可解释的容量和并发方案，分析多轮 Agent 的任务时延关键路径，而不是仅比较单请求 tokens/s。
- 知识单元：
  - A1 权重、KV、激活及运行时开销；精度/权重与 KV 量化区别；GQA/MLA/MoE 对内存和计算的影响；单卡、并行及跨卡通信概念。
  - A2 推理过程：prefill/decode、TTFT、TPOT、吞吐、continuous batching、chunked prefill、prefix cache、分页、路由与资源竞争。
  - A3 Agent 任务图：模型调用、工具等待、并发分支、会话亲和、程序级调度；端到端 SLO 与单请求性能区别。Harvard Mads-Serve/Stack、Autellix/Pie 作为研究案例，不将论文倍率外推。
  - A4 性能实验：构建固定工作负载和资源账本，控制上下文、模型/量化、并发、缓存、引擎版本；比较成本、完成率、延迟分位与资源占用。
- 必修成果：单/多卡容量规划表（含公式适用条件、不确定性）、带关键路径的多轮 trace 分析、一个可复现的离线调度比较或实验设计。可使用合成 trace，须标记。
- 独立考核：根据给定模型与服务配置，解释瓶颈、提出配置与验证方案，正确区分理论容量与实测并发。若未实际部署，不声称获得真实吞吐。
- 可选：vLLM/SGLang 单卡部署与压测、真实多卡容量验证、Autellix/Pie/Preble 文献复现。任何购买/云资源另行授权。
- 建议入门规划：16–24h，真实 GPU 实验另估。

### II-B Model–Harness Co-design：模型协议、行为与后训练协同

- 先修：Tier I P1/P2/P3，W3/W6；主要来源 S02/S05/S07/S09/S16。
- 目标：能够解释模型行为与外部执行协议的耦合，并为不同模型家族设计可验证的适配 Profile。
- 知识单元：
  - B1 Token 序列、Chat Template、工具角色/调用标识、特殊 token、结构化/受限解码，语法合规不等于语义正确。
  - B2 预训练与后训练（SFT、偏好优化、RLVR/GRPO）、训练环境/奖励、工具输出 loss masking、信用分配和训推差异的概念；区分分布锐化与能力发现的待验证主张。
  - B3 适配与轨迹：模型能力描述、消息转换、解析和 schema；可选精确 Token-ID 导出及环境/版本/掩码；黑盒 API 缺失字段标 unknown。合规记录可公开观测内容，不要求不可访问的内部推理。
  - B4 Model×Harness 实验：同任务同工具、可比预算，对比格式修复、记忆/规划模板、上下文策略；分辨协议错配、模型行为、推理服务影响；评估何时删件与何时保留外部保证。
- 必修成果：至少两类模型协议的 capability profile 与适配设计、可重放轨迹导出契约、受控实验方案及小型离线/回放证据。
- 独立考核：定位给定失败 trace 的可区分原因并设计最小反证；没有真实模型测试时必须标明模型行为未验证。不能声称通过日志重建未公开的完整训练数据。
- 可选：实际两个以上端点、CMU A3/ScottyRL、Meta-Harness 文献/原型、少量可复现后训练实验；不强制 GPU 训练。
- 建议入门规划：16–24h，真实模型训练/大样本另计。

### II-C Domain World State：领域事实、时态、规则与可信状态演化

- 先修：Tier I P4/P5，完成 A/B、T3/T4/T2；主要来源 S04/S13/S14/S15。
- 目标：掌握领域状态建模与可追溯验证，能够区分现实、认识、证据和行动许可，比较结构化状态与薄运行时。
- 知识单元：
  - C1 领域本体：实体/关系/属性/状态、稳定标识、权威来源、观察与主张、有效/撤回/冲突/未知；原始证据不可被摘要替代。
  - C2 双时间事实库：valid time 与 transaction time（t_valid/t_invalid/t_created/t_expired），观察/记录/接收时间的区别；迟到、重复、撤回、多源冲突。Graphiti 是参考模型，裁决规则按领域定义而非默认最新优先。
  - C3 可信推理：Genie Worksheet 的声明式业务状态、SLIDERS 的结构化抽取与对账、SatIR/VERDICT 的约束/假设/反事实方法。用 Python/SQL 先区分数据抽取误差与规则判断误差，再按需用 SMT/Z3。
  - C4 真实行动边界：状态读投影、权威提交、动态前置条件、并发、幂等、未知提交、补偿与审计；不把本地回滚当外部撤销。
  - C5 对照实验：同证据与工具下比较重扫/自然语言工作区/显式依赖、同规则下反事实稳定性；衡量净收益与建模/维护成本。
- 必修成果：本地四字段时态事实库、证据依赖与独立支持案例、规则/反事实验收、状态与权限的清晰接口；采用合成数据且可复现。
- 独立考核：构造平权冲突、迟到观察、独立支持、规则缺失与外部提交反例；解释结论失效与真值变化的区别；报告何时无法保证正确性。
- 可选：Z3/SMT、真实 SLIDERS/Genie Worksheet 复现、知识图谱/复杂本体、更多异质领域、完整世界状态理论研究；不要求某个 DB/图谱产品。
- 建议入门规划：24–32h，规模化研究另计。

### II-D Evaluation Science：独立评价、反事实、重复实验与生产可靠性

- 先修：Tier I P6、W10/W11；主要来源 S01/S02/S09/S10/S13/S15。
- 目标：能够评价 Agent、评价评估器、设计公平的重复实验与可复现结果，识别指标被优化或奖励黑客利用的风险。
- 知识单元：
  - D1 任务与环境契约、独立真值/裁判、oracle/负例、结果/过程评价、开发集与保留评估集。
  - D2 确定性验证与语义裁判：变异体、反事实、自忠实度、校准、误拒漏检、人工复核、裁判模型的局限。
  - D3 随机性与统计：pass@1、pass@k、pass^k，任务级重复、环境重置、相关性、样本量、置信区间和负结果。以小数据理解估计口径；不从单次成功推断生产稳定性。
  - D4 系统指标：准确率、违规、成本/延迟、恢复、证据覆盖、迁移工时与 Pareto 权衡；线上监测、版本漂移与回归。
  - D5 实验设计：控制变量、独立消融与交互效应；预注册，防数据泄露、模型/评估器偏差与过度优化单指标。
- 必修成果：独立 evaluator、正常样例+两个对抗变异体、可重复任务集设计、结果报告含失败 trace 与不确定性；可先用合成/回放完成。
- 独立考核：解释一份高分但有缺陷的评测结果，修正评价协议并给出复跑证据；不以固定提升百分比作为通过条件。
- 可选：Harbor 容器评测、真实模型大样本重复、LLM/VLM judge 校准、生产遥测。对线上统计效果须真实执行后报告。
- 建议入门规划：16–24h，规模化评测另计。

---

## 7. Tier III：通用 Harness 开放研究问题地图

学习者按研究题选择 Tier II 先修。要求问题有明确边界、至少一个可推翻自身方案的反例，并避免将候选架构当作预设答案。H1–H4 见 ARCHITECTURE.md §10，作为首期 Coding Agent 可验证的机制假设，不等于五个问题已解决。

| ID | 开放问题与竞争解释 | 最小研究设计 | 反例/失败判据 | 来源 |
|---|---|---|---|---|
| R1 薄 vs 厚 Harness | 模型能力补偿可随模型增强缩减；事务/授权等外部保证仍由可信系统提供 | 固定任务/模型/预算，比较 thin baseline、独立增强机制、动态装配；分开报告系统不变量与效果 | 增强仅增加成本、强模型也需特定 scaffold、薄方案已满足全部约束；不能因模型更强取消必要授权 | S02/S03/S04/S11/S16 |
| R2 长程上下文治理 | Compaction、Context Reset、批量截断、外置工作区与结构化状态有不同代价 | 同数据/工具的成对实验，比较压缩损失、前缀命中、原文可回查、任务结果；纳入任务长度与规则复杂度 | 摘要丢关键规则、重读成本大、结构化维护负收益；不存在无条件最优策略 | S02/S04/S08/S11/S12 |
| R3 单 Agent vs 多 Agent | 多 Agent 可隔离上下文、权限或并行探索，也可能引入沟通/协调和错误传播 | 单 Agent + Skills 与具明确委托/独立验收的多 Agent 在相同预算、权限及工具下比较 | 分支互相依赖导致重复工作，委托摘要失真，成本/时延无净收益；单体已经足够 | S01/S03/S09/S11/S16 |
| R4 编程范式 vs 显式领域世界状态 | 文件+代码可灵活覆盖任务；显式事实/证据/时态/规则可能降低静默漂移 | A 的 T3/T4 与 B 的动态权威状态，薄方案允许重扫原文；控制数据、规则、验证器；记录建模成本 | 简单任务无收益、双写导致状态漂移、证据撤回不正确、规则本身错误；显式状态不能根治幻觉 | S04/S13/S14/S15 |
| R5 后训练、模型适配与通用性 | RL/训练环境可改变模型策略；专用 Harness 可能过拟合某模型/任务 | Model×协议×可选机制的可控交叉；区分真实模型行为、Serving 资源与安全保证；留出模型/领域 | 特定模板有效而换模型失效、优化只提高已知基准、无法证实训练配方归因 | S02/S05/S07/S09/S16 |

### 7.1 研究结业要求

至少一项完整研究：明确研究问题与任务集合、定义对照基线、写明可证伪假设和反例、预注册指标和预算、冻结代码/数据/模型或说明变化、保留原始运行日志、如实报告失败及不确定性。可以得到负结果。研究报告必须区分事实观察、解释、假设和适用范围；不能以多模型达成意见一致代替证据。

大规模重复实验不是首期必修：例如 2 领域×20 任务×4 架构臂×5 试次=800 单模型运行（两个模型则 1,600），还需标注、环境、调试与成本。完整累加臂不是完整因子设计，不能直接识别各机制独立因果贡献。扩展研究应按假设挑选最小独立对照，再决定规模和统计方法。

---

## 8. 实施交付、版本与课程质量控制

### 8.1 首期 Coding Agent 实施范围（MUST）

配套 ARCHITECTURE.md 为首期技术规范，实施以原创轻量 Python 原型、本地标准库优先、SQLite 权威模拟、Scripted/Replay 默认可离线运行为目标。交付建议：
- curriculum/：本规格映射、11 周 Lab 导读、术语与学习目标；**完整三层教材写作需另设作者任务，不由本次原型开发自动视为完成**。
- labs/：可运行 starter、按周补齐的关键机制、独立参考实现或参考解答；清晰说明练习边界。
- evals/：独立 fixture/断言与评分说明，含 T1–T5、EVAL-CF、正例、变异体、A/B 共享契约和 C 基线；D 的隐藏内容不入公开仓库。
- references/：逐章来源、核对时间、原始链接/版本、使用范围与许可，区分已核验和待核验。
- research/：ADR 模板、实验记录模板、H1–H4 预注册与失败报告；不是虚构实验结果。

各目录是未来 Coding Agent 工作区的建议结构，并非本规格提交时已经存在或已实现的文件。首期不安装大型模型训练环境、不强制 Docker/Harbor/Z3/真实 GPU，不接入真实生产数据与写接口。若真实模型实验需要额外费用，须有资源/预算控制并由学习者选择。

### 8.2 教学质量门槛

- 对每个知识单元明确 LO/P 对应、原理正文最低覆盖、案例、实验、评估和原始来源。
- 完成一周试学后记录耗时与障碍，允许裁剪重复阅读、框架深读和高级实验；不删除核心模型直觉或必要可靠性原理。未通过验证的收益数字不得成为教材定论。
- 教材、starter、参考实现、评分数据分离；运行参考答案不等于完成学习。公开测试用于自学，独立考核另由评审保存。
- 实施报告按需求/测试 ID 追踪，通过、失败、未运行、可选分别标记。先完成离线机制验收，再决定真实服务扩展；禁止以合成数据结果冒充真实模型能力。
- 课程更新以明确版本管理；模型协议、推理引擎和上游课程版本变化须复核相关章节，不需要随版本更换通用概念体系。

---

## 9. 一手资料索引及核验纪律

本索引来自双方 R01–R05 的资料核查与用户导入深度报告；已核对的是所列课程入口/相应公开资源或重点原始论据的存在与用途，不表示已逐页阅读全文、已下载所有附件、已跑通作业或完成全部 171 条引文审核。公开性会变化，正式教材发布前按版本/讲次复查。主笔优先使用下列一手入口，不把社区转述当原始实证。

| ID | 一手入口 | 对应知识/选学范围 | 可用性与待核查项 |
|---|---|---|---|
| S01 | Stanford CS329Z Engineering AI Agents — https://cs329z.stanford.edu/ ; A1 https://github.com/cs329z/assignment1-harness ; A2 https://github.com/cs329z/assignment2-evals | W1–5、W10–11；LLMs for Builders、RAG、scaffold/memory、eval、guardrails；手写协议、评估作业 | 官网有公开讲义和多节视频；A1 MIT 许可曾核对；具体视频、A2 许可/版本及测试数据另核。原版作业选做 |
| S02 | CMU 11-768 AI Agents — https://www.cmu-agents.com/ ; A1 https://github.com/cmu-agents/assignment-1/blob/main/ASSIGNMENT.md ; A2 https://github.com/cmu-agents/assignment-2 ; A3 https://github.com/cmu-agents/assignment-3 ; RL Systems https://www.cmu-agents.com/slides/lecture-12-rl-systems.pdf | W3–7、W10–11，II-B/D；Agent Loop、工具、Skills、压缩、模型/训练、变异体 | 官方作业说明和多节讲义/视频可读；不承诺完整后期录像、原版云费用或再分发许可。A2 变异体为任务集共两个，教材采用简化领域案例 |
| S03 | Columbia COMS W4995 Agentic Engineering — https://course.nickgu.me/ ; materials https://course.nickgu.me/materials | W3–7/W9–10；L5 工具、L6 Harness components、L7 多 Agent、L9–11 评测/运维 | 官方目录、L5/L7 在线材料及部分录像；不假设校内 studio 仓库可得 |
| S04 | Stanford CS224V Agentic AI — https://web.stanford.edu/class/cs224v/schedule.html ; 讲义 https://web.stanford.edu/class/cs224v/lectures_2026/I-context.pdf ; https://web.stanford.edu/class/cs224v/lectures_2026/I-sliders.pdf ; https://web.stanford.edu/class/cs224v/lectures_2026/l-SMT-match.pdf ; https://web.stanford.edu/class/cs224v/lectures_2026/l-SATIR.pdf ; HW2 https://web.stanford.edu/class/cs224v/cs224v_2026_hw2.pdf | W4–5/W8–9；约束检索、证据、长程研究、Genie、SLIDERS、上下文、Harness 行为 | 官方课程表及公开 PDF；无完整公开视频作为必修前提；逐章核对数字及 HW2 依赖，未实跑 |
| S05 | Stanford CS336 Language Modeling from Scratch — https://cs336.stanford.edu/ | W1–2/W6，II-A/B；Tokenizer、架构、Attention/MoE、推理、后训练 | 2026 春公开课程及视频/代码入口；按主题选学，不做重训练作业 |
| S06 | CoALA — https://arxiv.org/abs/2309.02427 | W1、R1/R3；认知架构、记忆、决策与行动 | 原论文；作为候选理论视角而非定义唯一标准 |
| S07 | Berkeley Scalable AI — https://scalable-ai.eecs.berkeley.edu/S2026/ ; https://scalable-ai.eecs.berkeley.edu/F2026/ ; 秋 L13 https://scalable-ai.eecs.berkeley.edu/F2026/assets/lecture_slides/lecture13.pdf ; L14 https://scalable-ai.eecs.berkeley.edu/F2026/assets/lecture_slides/lecture14.pdf | W2/W6、II-A/B；春 L18–20/L25，秋 L13–14 | 春秋课表及重点讲义入口核对；选读 PDF，不依赖未确认公开录像或集群作业 |
| S08 | Harvard CS2680 Modern AI Systems — https://cs2680.seas.harvard.edu/ ; https://cs2680.seas.harvard.edu/assignments/ ; serving https://cs2680.seas.harvard.edu/slides/11_llm_serving_basics_3.pdf | W2/W6、II-A；观察/循环/优化/自托管/全栈路径、Agent Serving | 官网及公开课件/作业说明；不假设作业代码与全部录播公开，GPU 实验可选 |
| S09 | Princeton COS 597C AI Agents — https://princeton-nlp.github.io/ai-agents/ | W6/W11、II-D、Tier III；scoring、重复运行、对抗、可执行世界模型、Model+Harness、Context | 官网专题及阅读清单；讲次/论文版本复核，无视频/代码依赖 |
| S10 | AI Agents That Matter — https://arxiv.org/abs/2407.01502 ; CMU 17-645 https://mlip-cmu.github.io/f2026/ ; Stanford MS&E203 https://web.stanford.edu/class/msande203/syllabus/ | W10–11/II-D；成本、严谨评估、生产监控、用户/业务目标 | 官方论文/课程入口；选读，具体资源及许可在章节审计时核查 |
| S11 | OpenHands SDK — https://arxiv.org/abs/2511.03690 ; https://github.com/OpenHands/software-agent-sdk ; Anthropic https://www.anthropic.com/research/effective-harnesses-for-long-running-agents ; https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents | W4/W5、II-B、R1–R3；事件/上下文/长程交接 | 公开原论文、源码、工程文章；工程经验不作普遍定理；版本/许可核查 |
| S12 | Manus Context Engineering — https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus | W4、R2；上下文设计与缓存 | 原作者工程文章；具体收益限定场景 |
| S13 | VERDICT — https://aclanthology.org/2026.emnlp-main.2598.pdf ; Genie Worksheet https://aclanthology.org/2025.acl-long.1323/ ; SLIDERS https://arxiv.org/abs/2604.22294 ; https://github.com/stanford-oval/sliders | W8/II-C/D；约束、假设、反事实、结构化对账 | 原论文/仓库入口；指标定义、数据集及实验数字须逐页核对；教学简化例不冒称复现 |
| S14 | Zep/Graphiti — https://arxiv.org/html/2501.13956v1 ; https://github.com/getzep/graphiti | W8/II-C；双时间事实、记忆与冲突 | 原论文四字段时态模型；领域裁决规则独立，不默认新信息覆盖 |
| S15 | τ²-Bench — https://arxiv.org/html/2506.07982v1 ; https://github.com/sierra-research/tau2-bench | W9–11/II-C/D；共享环境、重复评测、pass^k | 原论文/仓库；真实模型试次与合成演示分开 |
| S16 | Meta-Harness https://arxiv.org/abs/2603.28052 ; Harness/Post-Training https://arxiv.org/html/2606.25447v1 ; Multi-Agent failures https://arxiv.org/abs/2503.13657 ; Autellix https://arxiv.org/abs/2502.13965 ; Pie https://www.yecl.org/publications/gim2025sosp.pdf | II-A/B、Tier III；自动 Harness、模型协同、多 Agent 失败、程序级调度 | 原始研究入口；版本、发表状态、实验设置和结论边界在研究阅读时核查 |

深度报告归档（研究阶段的材料，不复制到定稿主干）：https://github.com/YukeElk/Agent-Harness-Learning/blob/63de0edd811d8b99b3dfd90d4bc762ca56ec3079/references/2025-2026-agent-harness-curriculum-deep-research.md 。每章补齐精确页码、讲义/代码版本与数据来源，尤其 CS224V 上下文退化、规则保留及缓存费用等量化案例；本规格不复述未逐项验证的倍率、测试项数量或费用承诺。

## 9.1 教材首读 → 公开课录像巩固（用户明确要求，适用 Tier I–III）

**学习顺序：先读本课程自主编写的完整中文正文，再观看与本章内容对应的名校公开课录像进行巩固，最后完成实验和自测。** 录像是知识巩固和原始授课视角的补充，不代替教材正文，不要求先看完上游课程才理解本课。研究型章节可先读完中文原理讲解，再看相应研讨课录像（若确有公开版本）并精读原论文。

每章必须附“公开课视频巩固”小节：学校、课程代码、学期、准确讲次/日期、主题、直达录像 URL、官方课程页、与本章对应的概念、建议关注的段落和观看后自测问题；优先作者或学校官方发布。只有核对了章节时间轴才给具体时间戳，不编造时长或时间码。若确无对应公开录像，或当前不能确认公开性，明确标注“未确认公开录像”，改附直接相关的讲义/论文；不以泛 AI 科普或不相关视频冒充原课。不同课程的补充录像必须明确标为跨课参考。视频若下架或访问受限，保留官方页面与同主题原始资料作为退路，不承诺永久可播放。课程发布前再次核对直达链接、学期、标题、公开访问状态与实际对应内容。

### Tier I 录像导航基线（2026-12-13 核对；正式章稿逐一补齐）

以下是与周次对应的首选巩固入口，不是要求一周看完多个完整讲次。CS329Z 官方课表的 Video 链接已核对；部分 YouTube 页面在本次工具访问时未能读取，不宣称已实际完整播放。CS336 官网提供官方春季 2026 播放列表，具体讲次按课表选择。Columbia 个别录像来自前序研究记录，本次未能重新打开，标记待复核。所有引用只提供链接及学习指引，不镜像未授权录像。

| 周次 | 优先巩固视频 / 原始入口 | 观看重点及边界 |
|---|---|---|
| W1 | Stanford CS329Z Fall 2026 L1 [Foundations & Landscape](https://www.youtube.com/watch?v=DGI4vucR71w) | 复习模型、工具、环境、workflow 与 agent 的区别 |
| W2 | Stanford CS329Z 9/28 [LLMs for Builders（官方课表直链，本次播放未确认）](https://www.youtube.com/watch?v=Vr1NzH8bT44)；Stanford CS336 Spring 2026 [官方录像列表](https://www.youtube.com/playlist?list=PLoROMvodv4rMqXOcazWaTUHhq-yembLCV) L1、L3、L10 | 先模型原理，再推理与缓存；可分次观看。Harvard CS2680 serving 主题暂以官方讲义巩固 |
| W3 | Stanford CS329Z L4 [Tool Use & Function Calling](https://www.youtube.com/watch?v=s0S38lz6O7M)、L6 [Agent Design Patterns & Scaffolds](https://www.youtube.com/watch?v=JC_pLC5EX_w)；CMU 11-768 L2 [Tool Use](https://www.youtube.com/watch?v=jXChFB4JSyw) | 主循环、提案、观察与工具协议；同主题只选一讲重点看，另作补充 |
| W4 | CMU 11-768 L3 [Long Context Modeling for Agents](https://www.youtube.com/watch?v=AiwCCvFW1uE)；Stanford CS329Z L7 [Agent Memory Architectures](https://www.youtube.com/watch?v=qh5tP6PBZ6U) | 工作集、压缩、记忆与技能；CS224V 11/16 讲义作为原始证据补充 |
| W5 | Stanford CS329Z L4 [Tool Use](https://www.youtube.com/watch?v=s0S38lz6O7M)（若 W3 已看，仅回看相关主题）；Columbia W4995 L5 [Tool design（待复核播放）](https://www.youtube.com/watch?v=D89YbeIY5kQ) | 工具契约和渐进式加载。可信检索、证据定位另读 CS224V 10/19、11/11 讲义 |
| W6 | Stanford CS336 [官方录像列表](https://www.youtube.com/playlist?list=PLoROMvodv4rMqXOcazWaTUHhq-yembLCV) L4、L15、L16；Stanford CS329Z L9 [Optimizing AI Agents](https://www.youtube.com/watch?v=e_m99aR7_3Q) | Attention/MoE、SFT/RLHF/RLVR 与 prompt/harness/权重优化边界；Berkeley L13/L14 用 PDF |
| W7 | Stanford CS329Z 11/18 [Agent Safety & Guardrails（官方课表直链，本次播放未确认）](https://www.youtube.com/watch?v=svGRZtwuUs4)；Columbia W4995 L7 [Multi-Agent Harness（待复核播放）](https://www.youtube.com/watch?v=HuQ0_GMpepY) | 权限、沙箱、委托；不能用通用安全讲座替代本课程可信执行契约 |
| W8 | 未确认 CS224V 对应公开录像；[官方课表与讲义](https://web.stanford.edu/class/cs224v/schedule.html)：10/5、10/12、11/4、11/11 | 直接阅读 SatIR/VERDICT、Genie Worksheet、SLIDERS 与本章反事实/双时间内容对应的原始材料 |
| W9 | Columbia W4995 L5 [工具契约（待复核播放）](https://www.youtube.com/watch?v=D89YbeIY5kQ) 作为相关巩固；[CS224V 11/4 原始讲义入口](https://web.stanford.edu/class/cs224v/schedule.html) | 幂等与规则分离；本章 SQLite/CAS、对账、冲突域属于原创综合教学，尚未确认完全对应的原课录像 |
| W10 | Stanford CS329Z L12 [Evaluation Fundamentals & Benchmark Design](https://www.youtube.com/watch?v=_iVIugwpiUI) | 独立评价、任务契约、基准设计与复用；CMU A2 用原作业说明 |
| W11 | Stanford CS329Z L13 [LLM-as-Judge & Evaluation Infrastructure](https://www.youtube.com/watch?v=J61-q-mk9y0)；Princeton COS597C W3–W5 [官方阅读清单](https://princeton-nlp.github.io/ai-agents/)（未确认录像） | 裁判偏差、重复运行、对抗与研究设计；不在考核中要求记忆授课细节 |

### Tier II / III 录像导航原则

II-A 优先 CS336 L2/L4/L10 的官方录像，配 Harvard CS2680 和 Berkeley 春季 serving 讲义；II-B 优先 CS336 L4/L15/L16、CS329Z L9、CMU 官方相应录播（按课表核对）。II-C 优先 CS224V 对应公开讲义和原论文，若存在完全对应的公开讲座再添加；II-D 优先 CS329Z L12/L13、CMU 与 Columbia 的相关公开录像（逐节复核），Princeton 用阅读清单与论文。Tier III 每个研究专题提供直接对应的高校研讨课/作者公开报告（存在且核验时），不存在则明确无对应公开录像，不凑数量。

**学习时间口径修订**：88h 是 Tier I 原理正文、精选阅读、必修实验、评估与缓冲的建议预算。可在原有 3h 理论时间内选择相关录像片段；用户希望在正文之后再完整观看的额外录像，另列“巩固观看时间”，不把完整公开课观看强行塞入 88h，也不隐藏其额外工时。课程后续应给出经核对的每章录像时长或建议片段时长，并分别汇总核心学习与巩固观看时间；目前未逐个核查播放时长，不提供虚假的精确总计。


## 10. 评审与发布门槛

rc1 已经 Gemini 独立审稿，零阻塞项。本 rc2 同步落实评审报告的三项非阻塞微调：T2b 组更名 T5（与 T2.b 区分）、W8 增设 EVAL-CF 独立验收追踪、W9 使用统一入口切换被测目标。三层课程、六项原理、11 周安排与公开录像巩固要求均保持不变。最终复审应核对本次修订与 ARCHITECTURE.md 的 T/EVAL/H ID、测试入口及学员练习一致性。学习工时和 Tier II 时间区间、考核评分阈值是主笔提出的可调整方案；人类未确认为硬约束。若评审发现阻塞项，主笔在 gpt 修订并再审；仅在人类明确放行之后直接写入 main，不合并分支。
