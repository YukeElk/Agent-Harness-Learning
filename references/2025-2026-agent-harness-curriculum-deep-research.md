<!--
来源：用户导入 Google Docs《2025-2026智能体系统架构课程调研》（Gemini Deep Research 报告）
归档分支：gemini（按 COLLAB_PROTOCOL.md §2 已剥离内嵌 base64 图片，保留完整正文、表格与 171 条原始引用）
归档日期：2026-12-12
状态：外部参考调研基准（不自动替代 main 规格；详见 rounds/r04b-gemini-deep-research-integration.md 的批判性吸收与修订）
-->

# **2025–2026 前沿 AI 系统工程与 Agent Harness 架构自学指南与课程调研基准**

围绕“通用 Agent Harness 底座（目标 A）+ 非编程垂类世界状态体系（目标 B）+ 大模型底层机理与推理引擎耦合（目标 C）”三大诉求，结合在职 10–12 周（每周 8 小时、总计 80–96 小时）且以普通开发机与 API 为主的硬件约束，本基准文档对 2025–2026 年 9 门候选名校课程及全网盲区新课完成了资源开放度核查、重叠项去重、底层映射提炼与五模块切片重组。核心决策明确：**以 Stanford CS329Z（2026 秋）Assignment 1 作为手写通用 Harness 的代码主线**1，**从 CMU 11-768（2026 秋）Assignment 1 定向移植 4 项运行时原语**3，**以 Stanford CS224V（2026 秋）的 4 套开源/顶会级系统（Genie Worksheet、SLIDERS、SatIR/VERDICT）为非编程垂类世界状态体系的学术支柱**5，并**引入本次盲区扫描的核心增量——Harvard CS 2680（2026 秋）**，与 Stanford CS336（2026 春）、UC Berkeley EE 290/194（2026 春/秋跨学期组合）共同打通“推理系统与后训练 ↔ Harness 架构约束”的底层闭环9。  
截至 2026 年 12 月的一手官网、YouTube 与 GitHub 核查纠正了社区流传的多项开放度误区，直接决定了本方案的自学形态：第一，**Stanford CS329Z** 虽在开课初期注明录像存于 Canvas，但自 2026 年 11 月起已通过 Stanford Online YouTube 频道公开发布绝大部分课程视频，且 HW1/HW2 开源仓库完全开放13；第二，**CMU 11-768** 全部三份作业仓库均已公开，但公开视频目前仅确认更至第 1–14 讲，第 15–23 讲录像尚未确认公开17；第三，**UC Berkeley EE 290/194** 的 2026 秋官网无公开录像，且后半学期的推理引擎与 Harness 讲义 PDF 尚未公开链接，但**其 2026 春归档站点完整公开了 vLLM/SGLang/Dynamo 与 Harness Engineering 课件 PDF**，与 2026 秋最新公开的 L13/L14 后训练与推理 RL 讲义形成跨学期互补9；第四，**Stanford CS224V** 与 **CS146S** 均为无官方公开课堂录像课程，必须通过“精读一手 PDF/论文 \+ 本地最小微实验/逆向抓包”绕开视频依赖22。

## **一、候选名校课程真实开放度核查与核心资产审计**

### **1.1 候选课程真实开放度与目标适配度总览表**

下表基于 2026 年 12 月前的一手官网、YouTube 频道与 GitHub 组织核查编制，严格区分“公开视频”“仅限校内录像”“仅公开 PDF/电子书”与“公开 GitHub 仓库”，并标注硬件门槛与取舍策略。

| 课程与学期 | 主讲与验证官网 | 视频开放状态 | 讲义 / 电子书状态 | GitHub 作业仓库状态 | 硬件与费用门槛 | 目标适配与选课策略 |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **Stanford CS329Z** Engineering AI Agents （2026 秋） | Diyi Yang, Michael Ryan, John Yang [cs329z.stanford.edu](https://cs329z.stanford.edu/)2 | **公开视频（绝大部分已开放）** Stanford Online [官方播放列表](https://www.youtube.com/playlist?list=PLoROMvodv4rN447WKQ5oz_YdYbS74M5IA)（含 18 个视频条目，覆盖 L1–L16 及嘉宾课；部分时段曾有条目临时隐藏，官网课表逐讲挂链）2 | **公开 PDF** 官网挂出 L1–L16 常规课及 Terminal-Bench 嘉宾课 PDF 课件2 | **100% 公开（MIT）** [github.com/cs329z](https://github.com/cs329z)：assignment1-harness、assignment2-evals、lecture5-frameworks14 | **普通开发机 \+ 低成本 API** 本地 OS 沙箱零云费；课程社交推广称 HW1 约 5 美元以内 API 费可跑通；HW2 需本地 Docker1 | **核心必选（目标 A 代码主线 \+ 评测）** HW1 作为手写通用 Harness 主干，HW2 切入 Harbor 评测任务构建1 |
| **Stanford CS224V** Agentic AI （2026 秋） | Monica Lam, Cyrus Zhou [cs224v.stanford.edu](https://cs224v.stanford.edu/) [schedule.html](https://web.stanford.edu/class/cs224v/schedule.html)22 | **仅限校内录像** 仅在 Stanford Canvas / SCPD 提供，无官方公开录像22 | **公开 PDF（有删节提示）** 2026 讲义公开于 lectures\_2026/，另附[官方书单 PDF](https://web.stanford.edu/class/cs224v/CS224V_Readings.pdf)；课程提示公开课件略去部分课堂细节22 | **无统一作业仓库，核心研究系统开源** HW2 为 [PDF](https://web.stanford.edu/class/cs224v/cs224v_2026_hw2.pdf) \+ Colab；关联开源：[genie-worksheets](https://github.com/stanford-oval/genie-worksheets)、[sliders](https://github.com/stanford-oval/sliders)35 | **普通开发机 \+ 轻量 API** HW2 Part 2 预存求解器输出，零 API 费；自建微实验仅需 SQLite / Z337 | **核心必选（目标 B 世界状态主支柱）** 专攻 Genie Worksheet、SLIDERS、SatIR/VERDICT、DeepResearch 与 Context Management5 |
| **CMU 11-768** AI Agents （2026 秋） | Graham Neubig, Daniel Fried [cmu-agents.com](https://www.cmu-agents.com/)40 | **公开视频（L1–L14 已传，L15+ 未确认公开）** Neubig 频道[播放列表](https://www.youtube.com/playlist?list=PLSN0qpDfUvTM)已更至 L14；CMU CS Learn [播放列表](https://www.youtube.com/playlist?list=PLf0BEPn2BGr0)正按周补传18 | **大部分公开 PDF \+ 源码级书单** L1–L15、L17–L18 讲义公开（含 [L12 RL Systems PDF](https://www.cmu-agents.com/slides/lecture-12-rl-systems.pdf)）；L16 及 L19–L23 未确认公开19 | **100% 公开三份作业仓库** [github.com/cmu-agents](https://github.com/cmu-agents)：assignment-1、assignment-2、assignment-3（不含教师私有测试用例与参考补丁）4 | **需计费云沙箱/算力** A1 依赖 Modal 沙箱 \+ API；A3 需 Modal 部署 SkyRL/vLLM（但含离线 Mock 单测）4 | **核心必选（目标 A/C 深度补充）** 精看 L2–L5、L12、L14；从 A1 移植 4 项原语，借鉴 A2 变异测试与 A3 离线代码3 |
| **Columbia COMS W4995-009** Agentic Engineering （2026 秋） | Dr. Nick Gu（Sponsor: Eugene Wu） [course.nickgu.me](https://course.nickgu.me/) [syllabus-revised.pdf](https://course.nickgu.me/syllabus-revised.pdf)46 | **公开视频（多讲已开放）** Nick Gu 个人 YouTube 已公开 [L01](https://www.youtube.com/watch?v=2dCVBbCODzo)、[L02](https://m.youtube.com/watch?v=RyltY_478Rw)、[L05](https://www.youtube.com/watch?v=D89YbeIY5kQ)、[L07](https://www.youtube.com/watch?v=HuQ0_GMpepY)、[L09](https://www.youtube.com/watch?v=3LKbByAYyFk)、[L11](https://www.youtube.com/watch?v=e7ZXGOH83C8) 等48 | **公开课件 \+ 公开在线电子书** [materials 页](https://course.nickgu.me/materials) 开放 Lecture 5（10 章）与 Lecture 7（7 章 \+ 附录）在线书54 | **Studio 仓库未确认公开** 大纲提及校内 Course GitHub，未查到公开链接；13 周 Studio 题目完整载于大纲 PDF47 | **普通开发机 \+ API** 纯架构设计与脚本级实验，无 GPU 需求47 | **高价值切片选修（目标 A 工程判断与生产）** 必读 L5/L7 在线书、L11 生产可观测性及 2025–2026 对立文献清单47 |
| **Stanford CS336** Language Modeling from Scratch （2026 春） | Percy Liang, Tatsunori Hashimoto [cs336.stanford.edu](https://cs336.stanford.edu/)10 | **100% 公开视频** Stanford Online [完整 18 讲播放列表](https://www.youtube.com/playlist?list=PLoROMvodv4rMqXOcazWaTUHhq-yembLCV)55 | **100% 公开可执行 .py 讲义 \+ PDF** [github.com/stanford-cs336](https://github.com/stanford-cs336) 公开全部讲义脚本与 PDF10 | **100% 公开（A1–A5）** 覆盖从零实现 Transformer、Triton FA2、Scaling、Common Crawl 与 RLVR10 | **高算力门槛（A2/A4/A5 需 H100/B200）** 官网列 2026 年 3 月单卡 B200 云价约 4.99–7.49 美元/小时；社区有[CPU 配套笔记单测](https://github.com/az9713/cs336-language-modeling-notes)10 | **外科手术切片（目标 C 底层原理）** 跳过全部重算力作业，仅精看 **L1、L2、L4、L10、L16** 共 5 讲（可选补看 L3/L15）10 |
| **UC Berkeley EE 290/194** Scalable AI （2026 秋 & 2026 春） | Anant Sahai, Jiantao Jiao（NVIDIA 支持） [2026 秋](https://scalable-ai.eecs.berkeley.edu/) / [2026 春](https://scalable-ai.eecs.berkeley.edu/S2026/)9 | **仅限校内录像 / 未公开** 2026 春 YouTube 明确限制仅 Berkeley 邮箱访问；2026 秋官网无公开视频链接9 | **跨学期互补公开 PDF** 2026 秋已公开 L1–L11 及 [L13](https://scalable-ai.eecs.berkeley.edu/F2026/assets/lecture_slides/lecture13.pdf)/[L14](https://scalable-ai.eecs.berkeley.edu/F2026/assets/lecture_slides/lecture14.pdf)（**秋课 L18–L20 推理引擎与 L23 Harness 未确认公开 PDF**）；2026 春已公开 L18–L20 推理引擎与 L25 Harness 课件9 | **作业依赖校内 Gradescope 与集群** 无独立开源作业库，代码绑定 NeMo AutoModel/RL 生态9 | **极高算力门槛** 每组配发 1 台 8×H100 GCP 节点9 | **核心 PDF 切片（目标 C 黄金资料）** 必精读 2026 秋 L13/L14 \+ 2026 春 L18–L20/L25；彻底跳过集群作业9 |
| **Stanford CS146S** The Modern Software Developer （2026 秋） | Mihail Eric [themodernsoftware.dev](https://themodernsoftware.dev/)59 | **官方无公开录像** 从未公开发布课堂录播；仅零星嘉宾直播公开（如 [Lee Robinson 常驻 Agent](https://www.youtube.com/live/L1OBRtfPS34)）23 | **公开 Google Slides \+ 阅读清单** 2026 秋已围绕 MCP、Skills、Hooks、Spec 驱动与软件工厂全面重构23 | **公开（W1–W6 已更至 2026 秋）** [mihail911/modern-software-dev-assignments](https://github.com/mihail911/modern-software-dev-assignments)（含 [W1 抓包](https://github.com/mihail911/modern-software-dev-assignments/blob/master/week1/assignment.md)、[W3 Skill](https://github.com/mihail911/modern-software-dev-assignments/blob/master/week3/assignment.md)、W5 Readiness）24 | **普通开发机 \+ Coding Agent 订阅/API** 需安装 mitmproxy 与 Claude Code / Droid 等 CLI24 | **实操反向工程切片（目标 A 商业级解剖）** 必做 W1 抓包解剖与 W3 SKILL.md；可选 W5 Readiness；跳过基础 Vibe Coding23 |
| **CMU 17-645** Machine Learning in Production （2026 秋） | Christian Kästner [mlip-cmu.github.io/f2026](https://mlip-cmu.github.io/f2026/)65 | **公开视频（周更中）** CMU CS Learn [YouTube 播放列表](https://www.youtube.com/playlist?list=PLDOc_XHH9ABE)自 2026 年 11 月起按周释出66 | **100% 公开教材 \+ 课件** MIT Press 教材[开源全文](https://mlip-cmu.github.io/book/) \+ 全部课件链接65 | **100% 公开（CC 协议）** [github.com/mlip-cmu](https://github.com/mlip-cmu) 公开所有 Lab 与作业（含 2026 新增 Agent/MCP 实验）65 | **普通开发机 \+ Docker** 标准软件工程本地环境即可运行65 | **定向防雷切片（目标 A 生产治理）** 跳过传统 Kafka/Docker/CI；仅取行为测试、MCP 安全（I4）、血缘追踪与 Agent 调试65 |
| **Stanford MS\&E 203** Building and Evaluating AI Products and Agents （2026 秋） | Madeleine Udell, Darius Emrani, Pasha Nahass [msande203.com](https://www.msande203.com/) / [syllabus](https://web.stanford.edu/class/msande203/syllabus/)70 | **未确认公开 / 仅校内** 仅 Onboarding 实操录屏供校内学生使用，主课录像未确认公开71 | **大纲、书单与 Evals 练习页公开** 主课 PPT 未确认全面公开，但 [Week 3 Evals 案例页](https://www.msande203.com/evals/)开放课件与卡片71 | **未确认公开** 定位偏产品与跨学科（含 MBA），入门模块为 Git/Vercel/Vibecoding70 | **极低（浏览器 \+ API）** 无底层开发门槛73 | **仅提取书单（评测防坑清单）** 跳过整门课程，仅定向精读 W3/W5/W7/W8 评测与失败归因论文（如 *Lost in Simulation* 2026）71 |

### **1.2 关键课程专项深度核查笔记**

**1\. Stanford CS224V（2026 秋）：非编程高风险垂类的抗幻觉与形式化系统底座**  
尽管缺少公开视频，CS224V 2026 秋季版在本次调研的所有名校课中对高风险非编程场景（医疗、法律、金融、科研）的准确率与可问责性（Accountability）挖掘最为深入，其核心立意并非优化提示词，而是构建名为 **Stanford A-OS（Agentic Operating System）** 的外围系统工程以承接大模型的不确定性32。在长程研究专题上，9/28 讲次（[I-DeepResearch.pdf](https://web.stanford.edu/class/cs224v/lectures_2026/I-DeepResearch.pdf)）通过 STORM / Co-STORM 展示“先多视角预研究、后分节引用写作”的工作流，并直接引入 Databricks（2026 年 6 月）关于 Agent Harness 的分层定义，10/28 与 11/2 讲次则以 DataSTORM 与 SUQL 分别打通面向大表的探索式数据分析和结构化/非结构化混合查询31。  
在支撑目标 B 的核心形式化系统上，CS224V 沉淀出三组最具工程落地价值的前沿方案。首先是 **SatIR 与 VERDICT**（10/5 [l-SMT-match.pdf](https://web.stanford.edu/class/cs224v/lectures_2026/l-SMT-match.pdf)、10/12–14 [l-SATIR.pdf](https://web.stanford.edu/class/cs224v/lectures_2026/l-SATIR.pdf)），分别中选 **COLM 2026** 与 **EMNLP 2026 Main Oral（获 Outstanding Paper Award）**5；其核心原则为“Let AI Read, Let Logic Decide”——LLM 仅负责语义解析与自然语言阐述，核心决策交由 SMT/MaxSMT 定理证明器产出结论 d、证明轨迹 γ、缺失事实假设账本 ρ 与关键翻转条件 δ，并提出自动评估指标 **Self-Faithfulness（自忠实度）**，即按 δ 修改输入记录是否必然翻转最终结论6。为避免在 50 万份临床试验上直接调用 SMT 产生 O(mn) 算力瓶颈，SatIR 将 SMT 约束投影到关系代数数据库实现高召回可扩展检索，同时处理变量规范化（Canonicalization）与基于显著性（Salience）的数据插补5。其次是 **Genie Worksheet**（11/4，ACL 2025 论文 \+ 开源库 [stanford-oval/genie-worksheets](https://github.com/stanford-oval/genie-worksheets)），利用类电子表格的声明式字段、谓词、动作与策略，将任务型 Agent 解耦为语义解析器（Genie Parser）与确定性状态运行时（Genie Runtime）；在 62 名真实用户参与的 3 项业务任务（餐厅预订、嵌套工单提交、四表关联选课）评测中，GPT-4 Turbo 配合 Genie Worksheet 将目标完成率从原生 Function Calling 的 **21.8% 提升至 82.8%**35。第三是 **SLIDERS**（11/11 [I-sliders.pdf](https://web.stanford.edu/class/cs224v/lectures_2026/I-sliders.pdf)，NeurIPS 2026 论文 [arXiv:2604.22294](https://arxiv.org/abs/2604.22294) \+ 开源库 [stanford-oval/sliders](https://github.com/stanford-oval/sliders)），以“自动 Schema 归纳（预判后续追问以摊薄阅读成本）→ 语义分块与轻量门控抽取（保留原文 Span、出处与理由）→ **自主 SQL 对账编码 Agent**（循环分析、主键分组规范化、多数投票去重、校验与回滚）→ SQL 聚合回答”克服百万 Token 长上下文退化8。依据 NeurIPS 2026 一手论文，SLIDERS 在 BrowseComp+ 上达到 **90%** 准确率，在 390 万 Token 的 WikiCeleb100 与 3,600 万 Token 的 FinQ100 上分别达到 **78.9%** 与 **55.2%**，分别领先最强基线 **19 个百分点**与 **27 个百分点**（注：第三方论文摘要站曾将 FinQ100 某弱基线 5% 误作最强基线差值，以一手论文 \+27 个百分点口径为准）81。  
在上下文与 Harness 专项上，11/16 讲次（[I-context.pdf](https://web.stanford.edu/class/cs224v/lectures_2026/I-context.pdf)）提供了极具冲击力的实证基线：LOCA-bench 窗口从 8K 扩至 128K 时准确率由 **96% 跌至 34%**，常规文本摘要平均仅保留 **17%** 的系统/用户规则，而在 Prefix Caching 计费下，300 步长任务采用每步删 1 步（K=1）对比批量删 90%（K=90%）的费用相差 **159 美元 vs. 9 美元**（约 17.7 倍）33。11/18 讲次 *Behavior of LLM-based Harnesses* 则直击三项前沿议题——通用编程 Agent 能否胜任非编程任务、Meta-Optimization 能否改进手工定制 Agent、以及面对 RL 奖励黑客（Reward Hacking）时输出是否仍可信（大纲议题已确认，对应 PDF 链接需从官网课表 11/18 入口直接获取）31。此外，[Homework 2 PDF](https://web.stanford.edu/class/cs224v/cs224v_2026_hw2.pdf) 的 Part 1 借助 Colab 演示了 AOS 语义文件系统（Semantic File System）与 AOS SLIDERS，而 Part 2 预存了求解器轨迹、无需任何 API 费用，专门训练学习者界定“固定策略 vs. 模型自主判断”与“协调器 vs. 监管器”的边界37。  
**2\. CMU 11-768（2026 秋）：打通 Harness、对抗评测与 RL 训练的源码级课程**  
Neubig（OpenHands 创始人）与 Fried 的课程在视频之外隐藏着一座源码宝库：例如 L2 仅单讲就链接了 26 篇一手工程参考（含 MCP 2026-07-28 规范、Qwen/DeepSeek 工具模板与 OpenHands ToolDefinition 源码），L3 更附带 44 篇参考（并排对比 DeepSeek、Kimi、OpenAI、Anthropic 的 KV-Cache 定价与 Codex、OpenHands、Hermes Agent 的上下文源码）4。三份开源作业构成完整的 Build-Evaluate-Train 闭环：**Assignment 1**（[cmu-agents/assignment-1](https://github.com/cmu-agents/assignment-1)）用共享 Agent.run() 循环贯穿代码修复、SWE-bench（django\_\_django-15368，6,000 Token 阈值）压缩分析与跨领域 ChessAgent3；**Assignment 2**（[cmu-agents/assignment-2](https://github.com/cmu-agents/assignment-2)）要求实现单运行隔离的 Data-Vis VLM 验证器（按 execution\_failure、wrong\_data、wrong\_chart、hard\_to\_read 四类计 **macro-MCC**），并在 **Harbor** 环境中编写 5 个跨类别新任务，为每个任务手工构造 **2 个对抗变异体（Mutants）**——Mutant 1 被确定性检查拦下（得 0 分），Mutant 2 数值正确却故意在视觉上不可读从而绕过确定性检查（骗取 1 分），清晰暴露“确定性规则校验 vs. VLM/LLM 裁判”的互补盲区45；**Assignment 3**（[cmu-agents/assignment-3](https://github.com/cmu-agents/assignment-3)，ScottyRL）提供 6 个待补全核心文件，支持零算力离线 MockPolicy 单测，真实训练则需在 Modal 部署 SkyRL 服务端并用 vLLM 评估导出模型，覆盖同步 REINFORCE/GRPO、异步带/不带重要性采样的 GRPO 与 TextCraft 多轮环境44。  
**3\. Columbia COMS W4995-009（2026 秋）：分布式系统视角下的工程判断力**  
须注意区分同校面向零基础的 COMS 4995-15（Shreya Havaldar 主讲 *Designing LLM Agents*）84，Nick Gu 主讲的 W4995-009 明确将 Agentic 系统定性为“把微服务换成智能体的分布式系统”，直接复用四十年分布式系统与数据库工程积淀46。其 [materials 页](https://course.nickgu.me/materials)公开了两本极高信息密度的在线电子书：**Lecture 5 在线书**（序言 \+ 10 章，系统拆解工具契约、幂等性、凭证归属、少而强的工具设计、CLI+Skill 与 MCP 选型边界及用确定性代码而非提示词防删库）48与 **Lecture 7 在线书**（序言 \+ 第 1–7 章 \+ 附录 A/E，拆解多智能体计数方法、传递产物链接而非全文、Git Worktree 文件隔离以及 TradingAgents 仅输出建议书而非直接下单的权限隔离原则）49。其工程文献清单尤为克制且充满思辨张力，将 Garry Tan（*Thin Harness, Fat Skills* / *Own Your Intelligence*）与 Yan Wang（*Result Certainty*）的针锋相对观点配对阅读，并纳入 Anthropic *Building Effective Agents*（2025）、Boris Cherny *Building Claude Code*（2026）、Cognition *Multi-Agents: What's Actually Working*（2026）、MemoryArena（2026）、OWASP Agentic Top 10 以及 METR 两份泼冷水实证（2025 年“开发者自以为变快实则变慢”与 2026 年 3 月“约半数通过 SWE-bench 的 PR 不会被维护者合并、基准分虚高约 24 个百分点”）46。  
**4\. UC Berkeley EE 290/194 与 Stanford CS146S（2026 秋）专项核查**  
针对 UC Berkeley EE 290/194 的重点核查结果明确：**2026 秋官网**（[scalable-ai.eecs.berkeley.edu](https://scalable-ai.eecs.berkeley.edu/)）公开了 L1–L11 及两份极其硬核的后训练/推理 RL 讲义 PDF（[lecture13.pdf](https://scalable-ai.eecs.berkeley.edu/F2026/assets/lecture_slides/lecture13.pdf) 与 [lecture14.pdf](https://scalable-ai.eecs.berkeley.edu/F2026/assets/lecture_slides/lecture14.pdf)），但其 L18–L20（Dynamo、TRT-LLM、vLLM、SGLang）与 L23（Harness Design）截至核查时未在秋课页面挂出公开 PDF 链接；**破解路径是跨学期回溯其 2026 春归档站点**（[scalable-ai.eecs.berkeley.edu/S2026/](https://scalable-ai.eecs.berkeley.edu/S2026/)），该站已完整开放 L18 推理框架总览、L19 Dynamo/TRT-LLM（A/B 两册）、L20 vLLM/SGLang（A/B 两册）及 L25 *Harness Engineering* 的公开课件 PDF9。  
针对 Stanford CS146S（2026 秋）的核查证实，其开源作业仓库（[mihail911/modern-software-dev-assignments](https://github.com/mihail911/modern-software-dev-assignments)）已围绕 AI 原生工程全面翻新并更新至第 6 周，三项模块对系统架构师最具穿透力：**Week 1 抓包分析**（[week1/assignment.md](https://github.com/mihail911/modern-software-dev-assignments/blob/master/week1/assignment.md)）指导使用 mitmweb \--mode reverse:https\://api.anthropic.com \-w session.flows 拦截真实 Claude Code 多文件、带故意报错恢复的会话，逐段逆向注释系统提示结构、计划状态载体与上下文增长24；**Week 3–4 Skills 与 Hooks**（[week3/assignment.md](https://github.com/mihail911/modern-software-dev-assignments/blob/master/week3/assignment.md)）遵循 agentskills.io 开放标准编写编码“决策判断”而非死步骤的 SKILL.md 并执行 3 正 1 负（near-miss）触发测试，第 4 周延伸至 AGENTS.md、确定性 Hooks 与子智能体操控23；**Week 5 Agent Readiness** 要求对 3 个语言、体量与年代各异的开源仓库运行 Factory /readiness-report（覆盖 8 大支柱 60+ 项指标），归纳高杠杆改造点并反思框架盲区64。

### **1.3 核心代码主线对决：Stanford CS329Z HW1 vs. CMU 11-768 A1 深度对比**

两门课的 Assignment 1 均严格禁止套壳第三方 Agent 框架，要求纯手写 Agent Harness，但在领域背景、接口契约、协议层深度与成本门槛上形成了高度互补的格局1。

| 对比维度 | Stanford CS329Z Assignment 1 (cs329z/assignment1-harness) | CMU 11-768 Assignment 1 (cmu-agents/assignment-1) | 重叠度评估 |
| :---- | :---- | :---- | :---- |
| **业务场景与域特征** | 虚构能源企业内部助手（58 MB 邮件归档 \+ 制度文档，存在“新备忘录覆盖旧阈值”的时间演进）1 | Part 1/2 为软件工程（修复 chess-app 与 SWE-bench django\_\_django-15368）；Part 3 为国际象棋对弈（ChessAgent）3 | **极低（高度互补）**：前者天然贴合目标 B 非编程规则域，后者验证跨领域循环复用 |
| **代码架构与接口契约** | cs329z\_hw1/adapters.py 定义 17 个固定函数入口 \+ types.py 强类型数据契约；先写 5 个固定流水线（分类/摘要/BM25/多跳问答/文档索引），再演进为完整 AgentSession1 | 面向对象继承结构：base.py 封装领域无关 Agent.run() ReAct 主循环，CodeAgent 与 ChessAgent 继承复用同一循环3 | **中等**：主循环骨架重叠，抽象范式各具参考价值 |
| **模型接口与工具协议** | **严禁原生 Function Calling API**，统一走纯文本 LM(messages) → str，手写 tool\_registry、tool\_protocol（Schema 渲染、解析、校验、观察格式化）1 | 使用 OpenAI 兼容原生 tool\_calls，重点处理单回合多并发调用、tool\_call\_id 精确绑定、畸形 JSON 转可恢复观察3 | **低**：CS329Z 补全底层文本协议解析，CMU 补全原生并发工具调用 |
| **技能（Skills）加载机制** | 无渐进式 Skill 目录协议92 | **原生实现渐进披露（Progressive Disclosure）**：扫描 SKILL.md YAML 元数据仅注入名称与描述，经 invoke\_skill 按需返回正文3 | **零重叠（CMU 独有）** |
| **上下文管理与压缩** | 区分“工作集（Working Set）”与“只追加审计日志（Append-only Transcript）”，有界观察、stdout 原样落盘防行号偏移、辅助模型摘要、每 4 字符计 1 Token 确定性计数89 | compact\_context 压缩旧前缀但原样保留 System/Task 与最新一轮完整 Action \+ Observation；在 SWE-bench 以 6,000 Token 阈值对照基线并产出 token-usage-analysis.md3 | **高（核心思想重叠）**，CMU 的多口径 Token 账单量化更细 |
| **状态、记忆与模拟推演** | **跨会话持久化记忆**：目录级 JSON 事实库、原子写入、词法召回、最新覆盖旧事实与临时偏好过期策略89 | 无跨会话记忆，但 Part 3 独创**无副作用状态推演（simulate\_move）**、**并发写操作单次生效锁**与沙箱代码组合工具（run\_python 后强制刷新真实状态）3 | **极低（高度互补）** |
| **安全护栏与沙箱成本** | 多层防御（Schema 校验 \+ Deny 规则 \+ Confirm/Auto 人机审批与中途 Steering \+ 提示注入边界 \+ **本地 OS 级沙箱 sandbox-exec/bwrap**）；**零云端沙箱费**1 | 命令与模型代码运行于 **Modal 云端容器沙箱**，区分运行器异常与模型代码业务错误；需自付云沙箱与 API 费用3 | **低**：CS329Z 治理层极完整且本地免费 |
| **测试体系与成本控制** | 离线确定性单测（ScriptedLM，社区参考实现验证共 296 项）+ 实网阈值测试 \+ .lm\_cache 缓存 \+ ledger.jsonl 账本 \+ CS329Z\_BUDGET\_USD 硬熔断 \+ 20 角色模拟用户评测1 | 公开本地单测 \+ 2×2 观察空间（纯棋盘 vs. 棋盘+合法走法）跨模型消融；**教师私有评分测试与参考补丁未公开**3 | **低**：CS329Z 的离线测试契约更适合外部自学闭环 |

**客观架构决策：以 Stanford CS329Z HW1 为通用 Harness 代码主线，从 CMU 11-768 A1 外科手术式提取 4 项补充机制。** 决策依据有三：首先，CS329Z HW1 在零云端沙箱费的前提下覆盖了最完整的企业级运行时治理链条（协议解耦、记忆覆盖策略、人机确认与中途纠偏、多层防注入护栏、本地 OS 沙箱及预算熔断），且其完备的离线 ScriptedLM 单测套件令自学者无需依赖高校私有评分机即可验证每一层控制流契约1；其次，其 58 MB 企业邮件与制度文档归档（涵盖检索与全量精确计数分工、新备忘录覆盖旧阈值等现象）天然契合目标 B 的非编程垂类实验需求1；再次，从头重写两遍 ReAct 循环属于低回报重复劳动，因此在跑通 CS329Z HW1 后，直接向同一代码库移植 CMU 11-768 A1 的 4 项独有原语即可获得双重红利——即 SKILL.md 渐进披露加载器、同批并行写操作的“单次生效 \+ 其余返回可恢复错误”串行锁、无副作用状态推演（Dry-run）与沙箱代码执行后的真实状态强制刷新、以及区分总 API 输入/缓存命中/活跃上下文三口径的压缩成本分析脚本3。

#### **全课源重叠项去重决策表**

为确保 80–96 小时预算全部花在不可替代的硬核增量上，下表确立全套课程的严格去重规则：

| 高频重叠主题 | 出现课程 | 唯一保留主源（Primary Source） | 补充切片（仅取差异点） | 明确砍掉的重复内容 |
| :---- | :---- | :---- | :---- | :---- |
| **Agent 基础导论与 ReAct 循环** | CS329Z L1/L6, CMU L1, W4995 L1/L3, CS146S W1–2, CS2680 W2–3 | **CS329Z L6**（模式与 Scaffold）+ **CS329Z HW1 代码实战**1 | CS146S W1 mitmproxy 商业级抓包24 | 跳过所有课程的 L1 概念导论、基础 Prompting 及 W4995 Studio 1/3 迷你循环 |
| **工具协议、MCP 与 Skills** | CS329Z L4, CMU L2/L4, W4995 L5, CS146S W3–4, Berkeley L13 | **W4995 L5 在线电子书**（工程判断）+ **Berkeley F2026 L13**（序列化与解析底层）21 | CMU L2 源码书单 \+ CS146S W3 SKILL.md 实战4 | 跳过 CS329Z L4 基础函数调用、跳过简单 MCP API 套壳教程 |
| **上下文工程与压缩** | CS224V 11/16, CMU L3, W4995 L2, CS146S W3, CS2680 W3/W6 | **CS224V I-context.pdf**（压缩策略/规则保留率/缓存成本）33 | CMU L3 44 篇源码清单 \+ Manus/Anthropic 博文 \+ CS2680 8\_agent\_design\_5.pdf4 | 跳过 W4995 L2 重复基础与 CS146S W3 泛泛提示词技巧 |
| **多智能体协同与隔离** | CS329Z L8, CMU L5/L18, W4995 L6/L7, CS2680 W4 | **W4995 L7 在线电子书**（架构/Worktree/产物链接）49 | CMU L14 OpenHands 单体反思 \+ MAST 失败分类论文97 | 跳过 CS329Z L5/L8 常规框架对比与 AutoGen/CrewAI 演示 |
| **Agent 评测与基准设计** | CS329Z L12/L13/HW2, CMU A2, W4995 L9, MS\&E 203 W3/W5, CMU 17-645 | **CS329Z L12/L13 \+ HW2（Harbor 任务）**16 | CMU A2 双变异体设计 \+ MS\&E 203 模拟用户局限论文 \+ Anthropic *Demystifying Evals*45 | 跳过 MS\&E 203 全课、跳过传统 ML 离线分类指标基础课 |
| **推理引擎与 KV-Cache 数学** | CS336 L10, Berkeley S2026 L18–20, Harvard CS2680 Part II, MIT 6.5940 | **Harvard CS 2680 Part II（L11 \+ W14 Agent 推理系统）**12 | CS336 L10（底层推导）+ Berkeley S2026 L20（vLLM/SGLang/Dynamo）+ MIT L5–6 量化10 | 跳过所有 CUDA/Triton 算子手写、跳过 CS336 A1–A4 与 Berkeley 8×H100 作业 |
| **后训练、RLVR 与 GRPO** | CS336 L15/L16, Berkeley F2026 L13/L14, CMU L8/L9/L11/L12, CS329A | **Berkeley F2026 L14**（GRPO 修正/推理瓶颈/锐化 vs 发现）+ **CMU L12**（RL 系统前缀树与 MoE 路由）20 | CS336 L16 \+ CS329A Part 2/3（Test-Time Compute & Verifiers）+ CMU A3 代码通读10 | 跳过 DPO/PPO 历史数学推导与任何真实多卡 RL 训练作业 |

## **二、全网盲区扫描：2025–2026 被遗漏的高价值一手课程与前沿专题**

在既有候选清单之外，针对 MIT、Harvard、Princeton、Stanford、UC Berkeley、ETH Zurich、Cornell 及 2025–2026 顶会（NeurIPS、ICML、ACL、SOSP、MLSys、NSDI）的盲区扫描严格排除了面向零基础的科普课、套壳框架教程与商业培训班。**高含金量增量集中在 Harvard、Princeton、MIT 与 Stanford 的前沿课程以及 2025–2026 系统/AI 顶会一线文献**。需要客观说明两处检索边界：在 **ETH Zurich** 仅查实一门 2026 秋偏基础的 D-MTEC 公开录像课（363-1209-00L，[video.ethz.ch](https://video.ethz.ch/lectures/d-mtec/2026/autumn/363-1209-00L)，涵盖 RAG 与 MCP 基础）103 及其标志性安全评测基准 **AgentDojo**71；在 **Cornell** 未查实面向公众开放的 2025–2026 独立 Agent Harness 或 LLM Serving 研究生公开课（Cornell Tech 教授 Sasha Rush 以客座讲师形式参与 CMU 11-768）4。

| 细分方向 | 盲区高价值源（课程 / 教程 / 论文） | 机构 / 会议与年份 | 验证链接与真实开放状态 | 填补的核心盲区价值 |
| :---- | :---- | :---- | :---- | :---- |
| **1\. Harness / Context / Runtime** | **Harvard CS 2680** Modern AI Systems: Agents and System Optimizations | Harvard SEAS （2026 秋，Juncheng Yang） | [官网](https://cs2680.seas.harvard.edu/) / [作业说明](https://cs2680.seas.harvard.edu/assignments/) **18 份公开 PDF 课件 \+ 参考讲义**；官方视频未确认公开；作业代码私有但赛题 PPT 公开12 | **本次最大盲区发现**：罕见地在同一门课内贯通黑盒 Harness 优化（Mads-Opt）与单卡自托管 SGLang 引擎调优（Mads-Serve）105 |
| **1\. Harness / Context / Runtime** | **Princeton COS 597C** AI Agents | Princeton （2026 秋，Karthik Narasimhan） | [官网](https://princeton-nlp.github.io/ai-agents/) **完整 12 周顶刊阅读清单公开**；视频、课件与代码均未确认公开108 | 极高信号文献地图：专设 **Week 6 可执行世界模型**、**Week 8 Model \+ Harness** 与 **Week 10 持续演进 Harness** 专题108 |
| **1\. Harness / Context / Runtime** | **MIT EECS: Agency with AI** | MIT EECS （2026，Shen Shen） | [官网](https://agencyai.mit.edu/w1/) 公开 4 大模块课纲结构；视频、课件与 GitHub 未确认公开109 | Module 2（Spec vs Vibe、抽象阶梯、Harness、多智能体）与 Module 3（实验设计式评测）提供清晰的工程反思框架109 |
| **1\. Harness / Context / Runtime** | **OpenHands Software Agent SDK** \+ **Anthropic/Manus 工程文献** | MLSys 2026 / 一线工程团队 （2025.07–2026.06） | [OpenHands 论文](https://arxiv.org/abs/2511.03690) / [GitHub](https://github.com/OpenHands/software-agent-sdk)；[Anthropic 长程 Harness](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) / [MCP 代码执行](https://www.anthropic.com/engineering/code-execution-with-mcp)；[Manus 上下文工程](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)95 | 生产级运行时标杆：事件溯源单一状态源、Initializer+Worker 跨窗重启、KV-Cache 稳定前缀铁律、MCP 代码执行大幅削减工具 Token95 |
| **2\. 形式化状态 / 世界模型 / 垂类可信** | **NeurIPS 2026 Tutorials（5 场精选）** \+ **ACL 2026 垂类 Agent 教程** | NeurIPS 2026（12 月） ACL 2026（7 月） | [NeurIPS 2026 教程公告](https://blog.neurips.cc/2026/09/29/neurips-2026-tutorial-announcement/)（议程摘要公开，录播未确认公开）；[ACL 2026 教程主页](https://xuanwang91.github.io/2026-07-02-acl26-tutorial)（**课件公开**）116 | 覆盖神经符号学习、前沿 AI 形式化保证、**UQ 不确定性作为 Agent 行动控制信号**、多智能体状态扰动通信及医疗/工业/科研垂类116 |
| **2\. 形式化状态 / 世界模型 / 垂类可信** | **τ²/τ³-Bench** \+ **Zep/Graphiti** \+ **Stanford CS329T** \+ **ACE** | Sierra (2025–2026) / Stanford | [τ²-Bench 论文](https://arxiv.org/abs/2506.07982) / [GitHub](https://github.com/sierra-research/tau2-bench)；[Zep/Graphiti](https://arxiv.org/abs/2501.13956) / [GitHub](https://github.com/getzep/graphiti)；[CS329T](https://web.stanford.edu/class/cs329t/)（官网归档至 2024 秋、社区索引称 2025 秋新增 Agent GPA/GEPA，课件/作业公开、无录像）；[ACE](https://arxiv.org/pdf/2510.04618)120 | **目标 B 核心工具箱**：Dec-POMDP 双控共享数据库世界状态、pass^k 稳定性评估、双时间知识图谱（事实生效/失效时间戳）与增量上下文演化121 |
| **3\. 推理系统与 Agent 协同优化** | **MIT 6.5940** TinyML & Efficient AI Computing \+ **Autellix / Pie / XGrammar** | MIT (2026 秋) / SOSP '25 / MLSys '25 / NSDI | [MIT 官网](https://hanlab.mit.edu/course) / [直播与视频](https://live.efficientml.ai/)（**100% 公开**）；[Autellix](https://arxiv.org/abs/2502.13965)；[Pie](https://www.yecl.org/publications/gim2025sosp.pdf)（[GitHub](https://github.com/pie-project/pie)）；[XGrammar](https://arxiv.org/pdf/2411.15100)129 | **填补本地开源模型部署与引擎协同盲区**：AWQ/FP8 量化、面向 Agent 动态 DAG 的进程级调度（Autellix 吞吐升 4–15×）、可编程引擎（Pie）、\<40 µs 受限解码（XGrammar）130 |
| **4\. 后训练与 Harness 边界** | **Stanford CS329A** \+ **UC Berkeley CS294-196 MOOC** \+ **Meta-Harness** | Stanford (2025 秋, 2026.08 公开) / Berkeley RDI (2025 秋) / ICML 2026 | [CS329A 官网](https://cs329a.stanford.edu/)（[9 讲核心视频公开](https://www.youtube.com/watch?v=6YnLB0XbTnI)，嘉宾课、课件与代码未确认公开）；[Berkeley MOOC](https://rdi.berkeley.edu/agentic-ai/f25)（[公开视频](https://www.youtube.com/@BerkeleyRDI/streams) \+ 课件，未见 2026 更新）；[Meta-Harness](https://arxiv.org/abs/2603.28052)；[Harness 与后训练交互论文](https://arxiv.org/html/2606.25447v1)102 | 厘清测试时计算（Test-Time Compute）、过程验证器（Verifiers）、LMCache 记忆融合、以及自动搜索 Harness 代码（Meta-Harness）相对模型微调的能力边界138 |

盲区扫描揭示了两项直接改写自学路线的结构性发现。其一，**Harvard CS 2680（2026 秋）精准弥合了目标 A 与目标 C 之间的空白**：绝大多数 Agent 课将 LLM 当作无状态黑盒 API，而传统系统课则止步于单请求吞吐，唯独 CS 2680 通过五阶段实验（观察 → 手写循环 → 黑盒 Token 经济学 → 在单张 32 GB RTX PRO 4500 上自建 SGLang 引擎调优 → 全栈联合优化）及 12 月 2 日压轴课 *Systems for Agents*（串讲 Preble、Parrot、Agentix/Autellix 与沙箱调度），直观呈现了本地开源模型并发瓶颈如何反向制约 Harness 设计12。其二，**非编程垂类的形式化世界状态底座已初步收敛为三大互补范式**：面向多步规则审批与事务流的声明式状态机与双控 DB 校验（Genie Worksheet、τ²-bench）35，面向跨文档海量取证与防遗漏的自动 Schema 与自主 SQL 对账库（SLIDERS）39，以及面向动态事实演化与高合规审计的双时间知识图谱与 SMT/MaxSMT 求解器（Zep/Graphiti、SatIR/VERDICT）5。

## **三、核心知识映射：大模型底层约束与“通用/领域”分层架构**

### **3.1 大模型底层机制 → Harness 工程约束映射表**

理解大模型架构、推理引擎与后训练机理的根本目的，并非从零手写算子或预训练模型，而是精准识别**哪些 Harness 设计决策会触发底层算力、显存或概率分布的“悬崖效应”**。2026 年的两组一手测量数据尤为发人深省：在典型的 100 万 Token 上下文编码 Agent 中，系统提示与工具 Schema 的静态固定开销本身即达约 57K Token（其中仅系统工具与 MCP 工具定义就占 38.2K，占比约 67%）33；而在后训练侧，DAPO 对基础 GRPO 的逐项消融显示，AIME 2024 准确率从 30% 跃升至 50% 的主要增益并非来自复杂新算法，而是来自解决过长截断惩罚、探索熵坍缩、长度偏差与零优势组浪费等推理采样动力学问题20。  
*[原报告附图已按 COLLAB_PROTOCOL.md §2 纯文本规范省略]*  
基于上述底层机理，下表建立 **9 类核心大模型/推理机制 → Harness 工程规范** 的结构化映射，作为日常架构评审与自托管部署的检查基准：

| 底层模型 / 推理机制 | 量化机理与失效模式（课程与一线实证） | 对 Harness 架构的硬性工程约束 | 必学精准切片 |
| :---- | :---- | :---- | :---- |
| **1\. 因果注意力与 Prefix Caching（前缀缓存）** | 因果掩码决定前 k 个 Token 的 KV 仅依赖前缀本身；命中缓存可降本 50–90%（10–20× 价差），但前缀中任何单字节变动都会令下游全部块哈希失效33。CS224V 测算显示，300 步任务采用 K=1 逐轮滑窗删旧步相比 K=90% 批量截断，费用高出 17.7 倍（159 美元 vs. 9 美元）33。 | **稳定前缀铁律**：(1) 严禁在 System Prompt 头部放置动态时间戳或可变计数；(2) 工具列表排序必须确定性固定（OpenAI 披露 Codex 早期曾因 MCP 工具乱序导致缓存命中率归零）；(3) 历史上下文采用**只追加（Append-only）**，淘汰/压缩必须大块低频触发；(4) 工具权限切换采用**状态掩码（Mask）而非中途增删定义**95。 | CS224V I-context.pdf33；W4995 L0253；Manus 博文95；Harvard CS2680 W1412 |
| **2\. 长上下文退化（Context Rot / Lost in the Middle）** | 注意力在超长窗口内呈非均匀衰减：LOCA-bench 从 8K 扩至 128K 时准确率由 **96% 跌至 34%**33；单份 10-Q 财报约 300K Token，1M 窗口仅容约 3 份，且 T 轮重读呈 O(T²) 费用膨胀33。 | **上下文即稀缺工作集**：(1) 严格区分工作集与只追加审计日志，大体积工具输出默认落盘文件系统（仅返回句柄与精简摘要）；(2) 普通自由文本摘要平均丢弃 **83%** 的系统/用户规则（保留率仅 17%），关键业务硬约束必须外置为结构化持久状态或置顶重申；(3) 跨文档海量综合必须走“分块抽取 → 外部 DB 对账”（SLIDERS 范式）33。 | CS224V I-context.pdf & I-sliders.pdf33；Anthropic 上下文博文146 |
| **3\. Tokenizer、Chat Template 与工具序列化耦合** | 同一 JSON Schema 仅因多加空格，Token 数即从 37 升至 51 且几乎改写全部 Token ID21；5 个 MCP 服务（58 工具）未对话即占约 55K Token；JSON 内嵌代码需大量转义 \\n/\\"，单处漏转即解析失败；vLLM/SGLang 解析器与特殊标签（如 \<tool\_call\>、\<think\>）强耦合21。 | **序列化协议与渐进披露**：(1) 训练、评估与线上严格锁定唯一 Schema 键序与空白格式；(2) 工具数超过约 20 个时停用全量注入，改用 **Tool Search**（Anthropic 内部测试报告降 85% 工具 Token 并提升选择准确率）、**SKILL.md 渐进披露**或**代码执行式 MCP**（Anthropic 博文示例报告降 98.7% Token，社区复现约降 95%）；(3) 长文本/代码参数优先采用无需 JSON 转义的 XML 标签或文件 Patch3。 | Berkeley F2026 lecture13.pdf21；CS336 L1148；CMU 11-768 L24 |
| **4\. 受限解码（Constrained Decoding）的语法/语义断层** | XGrammar（\<40 µs/token）与 llguidance（约 50 µs/token）通过下推自动机掩码保证 100% 语法合规，但**无法保证值语义正确**（如为过敏填出哮喘的合法 ICD-10 码），且强行掩码高概率 Token 会扭曲推理分布、压低复杂推理准确率21。 | **“先自由思考、后受限输出”与语义校验分离**：(1) 禁止对含复杂规划/推理的步骤直接套严苛 JSON 语法锁，应将思考过程与结构化载荷分阶段解耦；(2) 含嵌套/递归 Schema 必须选用 CFG/PDA 引擎（XGrammar/llguidance），避开 FSM 扁平化限制；(3) 语法合规仅是入口门，业务值正确性交由后端校验器或形式化求解器兜底21。 | Berkeley F2026 lecture13.pdf21；XGrammar 论文132 |
| **5\. Prefill vs. Decode 硬件瓶颈与 KV-Cache 显存墙** | Prefill 为算力受限（GEMM，决定 TTFT）；Decode 为显存带宽受限（GEMV，决定 TPOT）100。以 Llama-3.1-70B（GQA, FP16）为例，单 Token KV 占 320 KB（2 × 80 层 × 8 KV 头 × 128 维 × 2 字节），65,536 上下文单并发即占 **20 GB 显存**；Decode 延迟下界受 *[原报告附图已按 COLLAB_PROTOCOL.md §2 纯文本规范省略]* 约束（70B BF16 在 H200 4.8 TB/s 带宽下约 29 ms/token）100。 | **面向本地开源模型的并发预算设计**：(1) 长上下文并发的真正瓶颈是 KV-Cache 显存而非模型权重，自托管 Harness 必须设**单会话活跃上下文硬上限**与**子智能体隔离**（将主 Agent 200K–300K 压缩为子 Agent 约 80K）；(2) 合并可并行的只读工具调用以摊薄 Prefill 次数；(3) 优先选用 GQA/MLA 架构与 FP8/AWQ 量化释放 KV 池96。 | Harvard CS2680 11\_llm\_serving\_basics\_3.pdf100；CS336 L2/L1010；MIT 6.5940 L5–6134 |
| **6\. Continuous Batching、Chunked Prefill 与程序级队头阻塞** | vLLM/SGLang 默认按单请求 FCFS 调度，忽略 Agent 是跨多轮 LLM 调用 \+ 外部工具中断的动态 DAG：单个长输出或长上下文请求会阻塞后方短调用，且多副本轮询会使二轮请求缓存命中率跌至 1/N100。 | **会话亲和路由与引擎协同**：(1) 多实例自托管时，Harness 层必须透传稳定 session\_id / 前缀哈希以启用 **KV-Cache 感知路由**（生产集群可恢复 \>85% 命中率）；(2) 在推理网关借鉴程序级调度（如 Autellix 按程序累计运行时间优先调度短程序，论文评测吞吐升 4–15×），并利用工具等待空窗期做 KV 分层卸载（HiCache / LMCache）133。 | Harvard CS2680 W14 & 11\_llm\_serving\_basics\_3.pdf12；Autellix133；Pie130 |
| **7\. 工具输出 Loss Masking 与错误自愈分布对齐** | 后训练损失函数 *[原报告附图已按 COLLAB_PROTOCOL.md §2 纯文本规范省略]* 对系统提示、工具定义与**工具返回值强制置 m\_t \= 0**（防止模型学会凭空伪造工具输出）；模型是在“接收错误观察后重试”的轨迹分布上训练出来的21。 | **可恢复观察与失败记录保留**：(1) 工具参数畸形、未知工具或权限拒绝不得直接崩溃循环，必须包装为携带 tool\_call\_id 且指明修复依据与规范位置的结构化观察喂回模型；(2) 历史中保留近期失败尝试及报错信息，避免后续回合盲目复现死胡同，同时配备死循环熔断（Stop-Loss）3。 | Berkeley F2026 lecture13.pdf21；CMU 11-768 A13 |
| **8\. RLVR / GRPO 信用分配、训练-推理不匹配与 MoE 路由漂移** | 长程多步轨迹仅靠终局 0/1 奖励面临高方差信用分配；推理引擎（vLLM/SGLang FP8）与训练引擎（Megatron/FSDP BF16）的算子及 MoE 路由微小差异会引发策略崩塌，需 R3 路由重放或 GSPO 序列级裁剪；Kimi K3 披露 Agent RL 沙箱高达 98% 的生命周期空等推理20。 | **为未来后训练预留数据接口并警惕模板漂移**：(1) Harness 审计日志应保留**精确 Token ID 级轨迹与工具环境快照**（规避字符串反分词多对一失真），兼容未来离线 SFT/RLVR；(2) 切换开源推理模型时须核对专属思考块策略（如 Qwen3 丢弃历史 \<think\> 而 DeepSeek-V3.2 跨工具调用保留），切忌混用通用模板破坏后训练分布20。 | CMU 11-768 lecture-12-rl-systems.pdf43；Berkeley F2026 lecture14.pdf20；CS336 L1610 |
| **9\. 测试时计算（Test-Time Compute）与模型分级路由** | 在具备廉价确定性验证器时，重复采样 \+ 验证筛选（Best-of-N / 树搜索）往往比盲目升级基座参数更具性价比；单个长任务内各步骤难度极不均衡96。 | **分层模型路由与动态推理预算**：在 Harness 层抽象 RouterLLM（参照 OpenHands SDK），将相关性门控、格式化与简单检索路由至轻量模型，复杂规划与对账升级至前沿推理模型，并按步骤动态配置 reasoning\_effort 与预算上限96。 | CS329A Part 2–3102；Harvard CS2680 8\_agent\_design\_5.pdf96；OpenHands SDK114 |

### **3.2 General Harness 运行时原语 vs. Domain Harness 领域适配层边界表**

在企业级垂类落地中，最常见的架构陷阱是将“行业业务逻辑、实体状态本体、合规硬规则”硬编码进 Agent 主循环或堆砌在上千行 Prompt 中。2025–2026 年的跨学科实证共同指向一个清晰判断：**在不更换基座模型权重的前提下，优化外围 Harness 控制面并引入显式外部结构化世界状态层，往往能释放两位数百分点的任务成功率增益**（例如 LangChain 工程报告称仅重构 Harness 即令 GPT-5.2-Codex 在 Terminal-Bench 2.0 从 52.8% 升至 66.5%，而 Stanford OVAL 实验室在非编程业务中凭借 Genie Worksheet 与 SLIDERS 取得了更大幅度的跨越；需特别提醒，下图中 FinQ100 基线取自第三方摘要所引的 5% 弱基线，而 NeurIPS 2026 一手论文中 SLIDERS 相对最强基线的净增幅为 \+27 个百分点，两项口径均证实了结构化对账库的显著优势）33。  
*[原报告附图已按 COLLAB_PROTOCOL.md §2 纯文本规范省略]*  
要让 **General Harness（跨行业通用运行时内核）** 在切换垂类行业时做到“零侵入主循环”，同时让 **Domain Harness（垂类适配层）** 彻底接管实体状态转移、跨文档对账与硬业务约束，关键在于**将“世界状态管理”沿协议边界劈成两半——通用内核掌管事件溯源、事务管道与校验拦截机制，领域适配层掌管实体本体、状态规约与形式化校验器**。以下三层架构示意图界定了通用内核、领域世界状态层与底层推理服务之间的控制流与数据契约：  
*[原报告附图已按 COLLAB_PROTOCOL.md §2 纯文本规范省略]*  
围绕上述分层蓝图，下表逐一明确 **8 大运行时能力域**在 General Harness 与 Domain Harness 之间的职责切分与显式接口契约：

| 架构能力域 | General Harness（跨行业通用运行时内核） | Domain Harness（垂类行业适配层） | 显式接口契约（核心解耦边界） | 课程与一线系统佐证 |
| :---- | :---- | :---- | :---- | :---- |
| **1\. 执行循环与控制流** | 领域无关的 AgentSession / Agent.run() 步进循环、步数与预算熔断、Checkpoint 断点恢复、Stop Hook 中止拦截1 | 领域阶段编排（如先调研再写作、先抽取再对账）及领域完结判定条件38 | TerminationPolicy.can\_finish(state, trace) \-\> (bool, reason)；内核只管循环驱动，何时“算业务完成”由领域契约判定 | CMU 11-768 A1 base.py 复用83；CS329Z AgentSession155；Anthropic Ralph Loop154 |
| **2\. 世界状态存储与事件溯源（核心切口）** | Append-Only Event Log（不可变事件日志）与单一会话容器（ConversationState），负责持久化、确定性回放、快照与跨步审计89 | **结构化世界状态库（World State Store）**：定义垂类实体、属性、双时间有效区间（t\_valid, t\_invalid）、证据出处（Provenance）及关系表/图谱35 | StateReducer.apply(world\_state, action\_proposal, tool\_result) \-\> (new\_state, state\_diff)；内核将事件日志投影给领域 Reducer，仅向模型注入精简的 state\_view 而非全量原始日志 | OpenHands SDK Event & ConversationState156；Zep/Graphiti125；τ²-bench 共享 DB121 |
| **3\. 状态转移与并发副作用控制** | 通用管线将“提案解析 → 校验 → 授权 → 执行”四阶段解耦；支持并发调用 ID 绑定及**有状态写操作的单批串行锁**（每批至多生效 1 次真实变更）3 | 领域动作库声明每个动作的读写属性（Read-only / Mutating / Dry-run Sim）、前置谓词与幂等键3 | ToolSpec(side\_effect="read"\|"write"\|"simulate", precondition\_fn)；内核依据元数据自动并行只读调用、串行保护写操作，并在沙箱写后强制触发 refresh\_world\_state() | CS329Z 四阶段分离89；CMU 11-768 play\_move 与 simulate\_move3；W4995 L5 书48 |
| **4\. 业务规则硬约束与形式化校验** | 通用校验闸门（Verification Gate）中间件：在每次状态提交或最终回复前拦截，将违规明细包装为可恢复观察反馈重试，超限触发人工升级3 | **领域硬规则引擎 / 形式化求解器**：声明式工作表策略（Genie Worksheet）、SMT/MaxSMT 定理证明器（VERDICT）、关系代数约束检索（SatIR）或 SQL 对账断言（SLIDERS）5 | VerifierGate.validate(world\_state, proposed\_transition) \-\> Verdict(pass, violations\[\], missing\_assumptions\[\], pivotal\_conditions\[\])；校验失败阻断提交并回传确定性反例 | CS224V **Genie Worksheet**35、**SatIR/VERDICT**5、**SLIDERS**39 |
| **5\. 上下文工程、压缩与缓存治理** | 稳定前缀构造器、KV-Cache 友好的大块截断/Compaction 调度器、大观察值落盘句柄化、渐进式 SKILL.md 加载器3 | 领域工作记忆模板（规定压缩时必须保留的核心实体表与约束）、领域专属 SKILL.md 与自动 Schema 归纳器3 | ContextProjector.render\_working\_set(world\_state, recent\_events, token\_budget) \-\> Messages；通用层定预算与缓存块，领域层决定世界状态如何序列化入窗 | CS224V I-context.pdf33；CMU 11-768 A1 Part 1/23；OpenHands Condenser（实证降本最高 2× 无损）114 |
| **6\. 跨会话记忆与证据演化** | 原子化持久化存储原语、统一检索/重排接口、时间衰减与淘汰调度框架89 | 领域事实冲突消解策略（如“新制度备忘录覆盖旧阈值”）、实体主键规范化（Canonicalization）与跨文档证据对账逻辑5 | MemoryConflictPolicy.reconcile(old\_facts, new\_evidence) \-\> DeltaOps；防止过时事实污染新决策，同时完整保留审计溯源链 | CS329Z HW1 Memory Policy89；SLIDERS SQL 对账39；Graphiti 双时间边125 |
| **7\. 安全沙箱、权限与治理** | 底层 OS 隔离（sandbox-exec / bwrap / Firecracker / Docker）、凭据代理（Secret Registry）、提示注入信任边界、确认/自动审批状态机与单次美元预算熔断1 | 领域高危操作清单（Deny Rules，如禁止直接下单仅允许出建议书）、合规分级审批阈值与敏感数据脱敏规则48 | PolicyEngine.authorize(action, actor\_role, risk\_tier) \-\> Allow \| Deny \| RequireHumanApproval；硬边界用代码执行，绝不依赖自然语言提示劝阻 | W4995 L5/L7（TradingAgents、防删库）48；CS329Z Guardrails89；CMU 17-645 I465 |
| **8\. 评测、回放与可观测性** | 确定性 ScriptedLM 单元测试框架、OpenTelemetry 轨迹追踪、容器化 Harbor 任务调度器、多次试跑统计（pass@1 与 pass^k）与失败分类器（MAST）1 | 领域目标世界状态指纹比对器（如最终 DB 状态哈希）、自忠实度（Self-Faithfulness）反事实测试集、领域 VLM/LLM 评分 Rubric 及对抗变异体（Mutants）45 | DomainGrader.score(initial\_state, final\_state, trace) \-\> EvalReport(outcome\_ok, rule\_violations, faithfulness)；内核管隔离试跑与聚合，领域层定终局正确性 | CS329Z HW1/HW21；CMU 11-768 A245；τ²-bench142；VERDICT76 |

在“世界状态管理”的接口切分上，有一项面向非编程垂类的决定性架构推论：**切忌把行业世界状态简化为塞进向量数据库的“对话记忆”**。向量相似度检索在多约束合取与全局聚合任务中召回不足，且无法处理数值比较与规则覆盖5。最优边界是让 General Harness 仅持有强类型的 WorldStateProtocol 抽象（暴露 snapshot()、propose\_transition()、verify()、commit()、rollback()、project\_to\_context() 六个原语），而各行业仅通过插件注入专属的 Domain Harness——例如医疗合规插件注入 **SatIR/VERDICT（关系代数 \+ SMT）**，财报与制度审计插件注入 **SLIDERS（动态 SQLite \+ SQL 对账 Agent）**，工单与交易受理插件注入 **Genie Worksheet（声明式字段 \+ 确定性策略表）**5。此举既锁住了通用内核跨行业复用的纯度，又根治了非编程长程任务中的幻觉漂移。

## **四、去重切片化融合课纲与 10–12 周实操执行路线**

### **4.1 五大核心能力模块切片课纲（去重重组版）**

以下将筛选出的最优一手源打散重组为 5 个能力模块，标准版总计 **96 小时（12 周 × 8 小时）**；若压缩至 **10 周 80 小时**，按 4.2 节末尾说明裁剪指定可选实验即可精确对齐。

#### **模块 M1：通用 Agent Harness 内核与运行时契约（22 小时 · 目标 A 核心）**

| 一手源与精确路径（课程 / 讲次 / PDF / GitHub） | 必看 / 必做核心理由 | 明确跳过的部分 | 动手代码与微实验产出 | 预估工时 |
| :---- | :---- | :---- | :---- | :---- |
| **Stanford CS146S** (2026 秋) [week1/assignment.md](https://github.com/mihail911/modern-software-dev-assignments/blob/master/week1/assignment.md) | 手写循环前，先用 mitmproxy 反向抓包解剖商业级标杆（Claude Code）的真实系统提示、工具 Schema、任务计划载荷与错误自愈轨迹24 | 跳过 CS146S W2 基础构建及 W8–W10 泛讲 | **产出 1.1**：完整抓包流量脱敏解剖报告（claude\_code\_anatomy.md），标出前缀结构与状态载体 | 3h |
| **Stanford CS329Z** (2026 秋) L6（Design Patterns & Scaffolds）、L7（Memory）、L15（Coding Agents）视频 \+ PDF；**HW1 仓库** [cs329z/assignment1-harness](https://github.com/cs329z/assignment1-harness)1 | 手写通用 Harness 代码主线：脱离原生 Function Calling，独立实现协议解析、4 阶段校验、记忆覆盖/过期策略、多层护栏与本地 OS 沙箱，吃透离线 ScriptedLM 单测套件1 | 跳过 L1/L3/L5 基础概念与 LangGraph 演示；HW1 固定流水线（P1–P4）快速过关，重心放在 Part 2 运行时 | **产出 1.2**：跑通 CS329Z HW1 全部离线确定性单测 \+ 精选实网切片（预算硬上限设为 5 美元） | 11h |
| **Columbia COMS W4995** (2026 秋) L5 [在线电子书](https://course.nickgu.me/materials) \+ [视频](https://www.youtube.com/watch?v=D89YbeIY5kQ)；**Stanford CS146S** [week3/assignment.md](https://github.com/mihail911/modern-software-dev-assignments/blob/master/week3/assignment.md)48 | 补全生产级工具契约判断力（幂等、鉴权、少而强工具、CLI+Skill vs MCP、代码防误删）与开放标准 SKILL.md 正负触发设计48 | 跳过 W4995 L1/L3/L4 重复导论 | **产出 1.3**：为垂类场景编写 1 份含决策分支的 SKILL.md 及 3 正 1 负触发测试集 | 3h |
| **CMU 11-768** (2026 秋) L2（Tool Use）、L4（Skills & Memory）、L14（OpenHands）视频 \+ 源码书单；**A1 仓库** [cmu-agents/assignment-1](https://github.com/cmu-agents/assignment-1) 源码精读 \+ **OpenHands SDK 论文** [arXiv:2511.03690](https://arxiv.org/abs/2511.03690)4 | 吸收事件溯源 ConversationState 单一状态源架构，并向 CS329Z 主线移植 4 项硬核原语（渐进 Skill、并发行锁、Dry-run 模拟、沙箱后刷新状态）3 | **跳过重跑 CMU A1 全套 Modal 计费流水线**，仅精读 base.py/Part 3 源码并做机制移植 | **产出 1.4（核心底座 v1）**：升级版 general-harness 仓库（CS329Z 内核 \+ CMU 4 项移植原语 \+ 事件溯源日志） | 5h |

#### **模块 M2：上下文工程、长程压缩与多智能体隔离（16 小时 · 目标 A 进阶）**

| 一手源与精确路径（课程 / 讲次 / PDF / GitHub） | 必看 / 必做核心理由 | 明确跳过的部分 | 动手代码与微实验产出 | 预估工时 |
| :---- | :---- | :---- | :---- | :---- |
| **Stanford CS224V** (2026 秋) 11/16 [Agent Context Management PDF](https://web.stanford.edu/class/cs224v/lectures_2026/I-context.pdf)33 | 全网最系统的上下文工程量化剖析：LOCA-bench 退化曲线、4 种压缩机制对比、17% 规则保留率陷阱、Prefix Cache 截断步长成本及 4 种外部存储范式33 | 跳过该课 11/9 历史手稿 VLM 转录 | **产出 2.1**：基于 CS329Z 邮件库运行“微实验 D”（对比滑窗 K=1、批量截断、摘要与文件卸载的规则保留率与缓存账单） | 4h |
| **CMU 11-768** (2026 秋) L3（Long Context，[视频](https://www.youtube.com/watch?v=AiwCCvFW1uE) \+ 44 篇源码书单）、L5（Planning & Multi-Agent）；**Harvard CS 2680** [8\_agent\_design\_5.pdf](https://cs2680.seas.harvard.edu/slides/8_agent_design_5.pdf)4 | 横向对比主流开源/商业 Agent（Codex、OpenHands、Hermes）上下文源码与 KV 计费模型，掌握 Token 经济学的三层漏斗（降轮次、降步数、降单步 Token）4 | 跳过 L7 GUI/Computer Use 视觉点击细节 | **产出 2.2**：在 general-harness 中实现符合 CMU A1 Part 2 三口径的 token-usage-analysis.md 自动审计器 | 4h |
| **Columbia COMS W4995** (2026 秋) L2 [视频](https://m.youtube.com/watch?v=RyltY_478Rw)、L7 [多智能体在线书](https://course.nickgu.me/materials) \+ [视频](https://www.youtube.com/watch?v=HuQ0_GMpepY)；**MAST 论文** [arXiv:2503.13657](https://arxiv.org/abs/2503.13657)49 | 吃透多智能体失效三大根因（v2 统计：规范缺陷 41.8%、协调错位 36.9%、校验缺失 21.3%）、Git Worktree 与产物句柄传递隔离法，避免盲目“人格裂变式”多 Agent49 | 跳过 W4995 Studio 6 宽泛爬虫实验 | **产出 2.3**：在底座中增加轻量 SubAgentExecutor（独立短上下文 \+ 强 Schema 返回 \+ 产物落盘路径传递） | 4h |
| **一线工业文献精读（2025–2026）** Anthropic [上下文工程](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) & [长程 Harness](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) & [MCP 代码执行](https://www.anthropic.com/engineering/code-execution-with-mcp)；[Manus 博文](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)95 | 补全跨窗口重启工程（Initializer \+ JSON feature\_list.json \+ 进度日志）与长程防漂移实践112 | 跳过所有二次解读自媒体文章 | **产出 2.4**：编写可跨进程断点续跑的 CheckpointHandoff 协议（JSON 特性清单 \+ 失败路径禁止清单） | 4h |

#### **模块 M3：垂类“世界状态体系”与形式化/可验证决策（20 小时 · 目标 B 核心）**

| 一手源与精确路径（课程 / 讲次 / PDF / GitHub） | 必看 / 必做核心理由 | 明确跳过的部分 | 动手代码与微实验产出 | 预估工时 |
| :---- | :---- | :---- | :---- | :---- |
| **Stanford CS224V** (2026 秋) 10/5 [VERDICT PDF](https://web.stanford.edu/class/cs224v/lectures_2026/l-SMT-match.pdf) \+ [EMNLP 2026 论文](https://aclanthology.org/2026.emnlp-main.2598.pdf)；10/12–14 [SatIR PDF](https://web.stanford.edu/class/cs224v/lectures_2026/l-SATIR.pdf)；[HW2 PDF](https://web.stanford.edu/class/cs224v/cs224v_2026_hw2.pdf) Part 25 | 掌握高风险业务“AI 读、逻辑判”核心范式：SMT 证明轨迹、MaxSMT 显式假设账本、关键翻转条件 δ 及 Self-Faithfulness 自忠实度自动评估；将 SMT 投影为 SQL 实现大规模高召回检索5 | 跳过临床医学专用术语背诵；跳过 HW2 Part 1 的 LangChain 胶水封装 | **产出 3.1（微实验 A）**：Python \+ z3-solver 迷你 VERDICT 业务审批裁判（输出决策、假设账本、翻转条件及反事实自忠实度得分） | 6h |
| **Stanford CS224V** (2026 秋) 9/28 [DeepResearch PDF](https://web.stanford.edu/class/cs224v/lectures_2026/I-DeepResearch.pdf)；11/11 [SLIDERS PDF](https://web.stanford.edu/class/cs224v/lectures_2026/I-sliders.pdf) \+ [NeurIPS 2026 论文](https://arxiv.org/abs/2604.22294) \+ [开源库](https://github.com/stanford-oval/sliders)8 | 彻底攻克非编程场景“跨多份长文档证据遗漏、口径冲突、记录重复”难题，吸收自动 Schema 归纳 \+ 相关性门控 \+ 自主 SQL 对账 Agent 闭环39 | 跳过 FinQ100 全量 3,600 万 Token 跑分复现（省 API 费） | **产出 3.2（微实验 B）**：在本地 SQLite 实现迷你 SLIDERS 对账插件，挂载至 general-harness 处理 CS329Z 跨邮件与多版本制度冲突 | 6h |
| **Stanford CS224V** (2026 秋) 11/4 Genie Worksheet（[ACL 2025 论文](https://aclanthology.org/2025.acl-long.1323/)、[项目页](https://ws.genie.stanford.edu/)、[开源库](https://github.com/stanford-oval/genie-worksheets)）+ 11/18 Harness Behavior 议题7 | 学习如何用声明式工作表将隐式多轮状态显性化，把业务流程规则与 LLM 语义理解彻底分离（真实任务完成率由 21.8% 跃升至 82.8%）35 | 跳过 10/19 WikiChat 维基百科问答与 10/26 SPINACH 维基数据查询 | **产出 3.3（微实验 C）**：用 Pydantic \+ 确定性状态转移表实现轻量化“声明式世界状态适配器”，并与裸 Function Calling 做越权率对照 | 4h |
| **跨源世界状态工具箱（2025–2026）** [τ²-Bench 论文](https://arxiv.org/abs/2506.07982) & [仓库](https://github.com/sierra-research/tau2-bench)；[Zep/Graphiti](https://arxiv.org/abs/2501.13956) & [仓库](https://github.com/getzep/graphiti)；[ACE 论文](https://arxiv.org/pdf/2510.04618)；[NeurIPS 2026 UQ/神经符号教程大纲](https://blog.neurips.cc/2026/09/29/neurips-2026-tutorial-announcement/)116 | 将 Dec-POMDP 终局 DB 指纹评测、双时间知识图谱（处理规则 T1 生效、T2 失效）及结构化增量上下文融入自己的世界状态协议125 | 跳过 τ³-Voice 全双工语音与物理仿真世界模型 | **产出 3.4**：沉淀 WorldStateProtocol 通用接口契约文档与 Python ABC 抽象基类（支撑终期双领域消融实验） | 4h |

#### **模块 M4：大模型底层机理、推理引擎与后训练耦合（18 小时 · 目标 C 核心）**

| 一手源与精确路径（课程 / 讲次 / PDF / GitHub） | 必看 / 必做核心理由 | 明确跳过的部分 | 动手代码与微实验产出 | 预估工时 |
| :---- | :---- | :---- | :---- | :---- |
| **Stanford CS336** (2026 春) [YouTube 播放列表](https://www.youtube.com/playlist?list=PLoROMvodv4rMqXOcazWaTUHhq-yembLCV) 精选 5 讲：**L1**（Tokenization）、**L2**（资源核算）、**L4**（注意力变体与 MoE）、**L10**（Inference）、**L16**（RLVR）；可选补看 L3/L1510 | 建立从字节 BPE、FLOPs/显存算术强度到 KV-Cache 与 RLVR 的第一性原理直觉，彻底读懂推理账单与上下文代价10 | **彻底跳过 CS336 A1–A5 全部编程与多卡作业**，跳过 L5–L8 GPU/Triton/并行训练与 L13–L14 预训练数据清洗 | **产出 4.1**：编写约 100 行 Python kv\_budget\_calculator.py（给定开源模型架构、量化位宽、并发数与单会话长度，精确测算显存墙与 TPOT 下界） | 5h |
| **UC Berkeley EE 290/194** (2026 跨学期组合) 2026 秋 [L13 Post-Training PDF](https://scalable-ai.eecs.berkeley.edu/F2026/assets/lecture_slides/lecture13.pdf) & [L14 Reasoning RL PDF](https://scalable-ai.eecs.berkeley.edu/F2026/assets/lecture_slides/lecture14.pdf)；2026 春 [S2026 官网](https://scalable-ai.eecs.berkeley.edu/S2026/) L18–L20（vLLM/SGLang/Dynamo）与 L25（Harness Engineering）9 | **目标 C 信息密度核心**：吃透 Chat Template 耦合、Tool Loss Masking、受限解码语义陷阱、GRPO 修正、训练-推理不匹配（MoE 路由）及锐化 vs. 发现争论20 | **跳过所有 8×H100 团队作业**与 L1–L12 预训练/优化器章节 | **产出 4.2**：受限解码（strict schema）vs. 先自由思考后受限抽取的对照脚本，量化复杂业务值准确率差异 | 4h |
| **Harvard CS 2680** (2026 秋) [L11 Serving Basics PDF](https://cs2680.seas.harvard.edu/slides/11_llm_serving_basics_3.pdf)、W14（12/2 *Systems for Agents* 课件）、[A4 赛题 PPT](https://cs2680.seas.harvard.edu/slides/assignment4.pdf)；**Autellix** [arXiv:2502.13965](https://arxiv.org/abs/2502.13965) & **Pie** [SOSP '25](https://www.yecl.org/publications/gim2025sosp.pdf) & **XGrammar** [MLSys '25](https://arxiv.org/pdf/2411.15100)12 | 理解 Continuous Batching、Chunked Prefill、FCFS 队头阻塞及 Agent DAG 进程级调度（Autellix）如何决定本地开源模型并发上限与会话亲和路由100 | 跳过 CUDA 编程导论（W8）与投机采样数学证明细节（L12 仅取核心权衡） | **产出 4.3（10 周版可选）**：短租 1–2 小时单卡云 GPU（约 5 美元内）实测 vLLM/SGLang 开启/关闭 Prefix Caching 与不同并发下的 TTFT/TPOT 曲线 | 5h |
| **CMU 11-768** L12 [RL Systems PDF](https://www.cmu-agents.com/slides/lecture-12-rl-systems.pdf) & [A3 仓库](https://github.com/cmu-agents/assignment-3)（离线通读）；**MIT 6.5940** [L5–6 量化](https://live.efficientml.ai/)；**Stanford CS329A** [Part 2–3](https://www.youtube.com/watch?v=6YnLB0XbTnI) & **Meta-Harness** [arXiv:2603.28052](https://arxiv.org/abs/2603.28052)43 | 跑通 ScottyRL 离线 Mock 单测以理解轨迹 Token 序列化与异步重要性采样；理解 AWQ/FP8 量化与自动 Harness 搜索的边界44 | **跳过真实部署 SkyRL GPU 训练集群**；跳过 MIT 6.5940 剪枝/NAS/微控制器章节 | **产出 4.4**：在 general-harness 审计日志中补齐“Token-ID 对齐轨迹导出器”（防反分词失真，兼容未来离线 SFT/RLVR 管线） | 4h |

#### **模块 M5：评测工程、安全护栏、生产治理与双领域消融闭环（20 小时 · 综合落地）**

| 一手源与精确路径（课程 / 讲次 / PDF / GitHub） | 必看 / 必做核心理由 | 明确跳过的部分 | 动手代码与微实验产出 | 预估工时 |
| :---- | :---- | :---- | :---- | :---- |
| **Stanford CS329Z** (2026 秋) L12（Benchmark Design）、L13（LLM-as-Judge）、L14（Safety & Guardrails）[视频](https://www.youtube.com/playlist?list=PLoROMvodv4rN447WKQ5oz_YdYbS74M5IA) \+ **HW2 仓库** [cs329z/assignment2-evals](https://github.com/cs329z/assignment2-evals)16 | 亲手用 **Harbor** 框架按“环境/目标/终止条件/评分规则”四元组编写独立容器化评测任务，掌握防数据污染与反奖励黑客基准设计28 | 跳过 HW2 校内同伴互评流程 | **产出 5.1**：基于 Harbor 封装 4 个非编程垂类评测任务（2 项政策审计 \+ 2 项规则合规） | 5h |
| **CMU 11-768** A2 [仓库](https://github.com/cmu-agents/assignment-2)（双变异体设计）+ L13 Safety；**MS\&E 203** [Week 3 Evals 练习](https://www.msande203.com/evals/) & 书单（*Lost in Simulation* 2026、Anthropic [Demystifying Evals](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)）17 | 掌握“确定性校验器 \+ LLM/VLM 裁判”边界测试法（双 Mutant 对抗），警惕模拟用户与真实人类分布鸿沟，坚持人工通读 Transcript45 | 跳过 MS\&E 203 其余 8 周产品课与 CMU A2 图表视觉专用调参 | **产出 5.2**：为每项垂类评测任务构造 2 个对抗变异体（Mutant 1 验证规则拦截，Mutant 2 暴露纯规则盲区）并校准 Judge | 3h |
| **Columbia W4995** L9 [视频](https://www.youtube.com/watch?v=3LKbByAYyFk) & L11 生产运维 [视频](https://www.youtube.com/watch?v=e7ZXGOH83C8)；**CMU 17-645** [官网](https://mlip-cmu.github.io/f2026/)（9/10 行为测试、10/22 MCP 安全与 I4、11/5 血缘追踪）；（可选）**CS146S** W5 Agent Readiness50 | 接轨企业级生产：OpenTelemetry 全链路追踪、SLI/SLO、熔断降级、pass^5 稳定性度量及 MCP 数据库泄露级攻击防御47 | 跳过 CMU 17-645 Kafka、Docker、Git、推荐系统模型及基础公平性章节 | **产出 5.3**：为 general-harness 接入结构化 Trace 观测、超时/重试熔断器及 MCP 最小权限网关 | 4h |
| **终极综合实战（见 4.4 节）** 双领域 2×4 消融对照实验 | 用硬指标而非主观体感验证“通用 Harness \+ 领域世界状态层”的真实收益与代码复用率 | 无 | **产出 5.4（Capstone）**：公开 Git 基准仓库 \+ 完整双领域消融评测报告（含 pass^5、硬约束违约率、缓存命中成本与代码复用比） | 8h |

### **4.2 在职 12 周（96 小时）执行排期表**

按每周 8 小时（建议拆分为 **工作日 2 个晚上 × 1.5 小时听课/精读 \+ 周末 1 个整块 5 小时写代码/跑实验**）编排，设立 5 个硬性验收闸门（Gate），使每周产出直接沉淀为 Git 仓库版本资产：

| 周次 | 所属模块 | 工作日理论切片（3h/周） | 周末硬核实操（5h/周） | 本周硬性验收闸门（Git 产物） |
| :---- | :---- | :---- | :---- | :---- |
| **W1** | M1（8h） | CS329Z L6/L7；CS146S W1 指南 | 用 mitmproxy 抓包剖析真实 Claude Code 会话；克隆并跑通 CS329Z HW1 环境与 Part 1 基础流水线1 | docs/claude\_code\_anatomy.md \+ HW1 Part 1 离线单测全绿 |
| **W2** | M1（8h） | W4995 L5 在线书（10 章）+ 视频；CS329Z L15 | 完成 CS329Z HW1 Part 2（工具协议、主循环、记忆、护栏、OS 沙箱），全通离线确定性单测 \+ 小切片实网测试1 | 全部离线单测通过 \+ 实网账本费控在 5 美元内 |
| **W3** | M1→M2（8h） | CMU L2/L4/L14 视频；OpenHands SDK 论文 | 移植 CMU A1 四项原语（SKILL.md、并发写行锁、Dry-run、沙箱后刷新）+ CS146S W3 正负触发测试3 | **Gate 1**：general-harness v1 Tag 发布 |
| **W4** | M2（8h） | CS224V I-context.pdf；CMU L3 视频与源码清单；CS2680 8\_agent\_design\_5.pdf | 运行**微实验 D**（4 种上下文压缩与前缀缓存策略对照）+ 输出 token-usage-analysis.md 审计脚本3 | 前缀缓存命中率与规则保留率实测对比表入库 |
| **W5** | M2→M3（8h） | W4995 L7 在线书；MAST 论文；Anthropic 长程 Harness & Manus 博文 | 实现 SubAgentExecutor 产物句柄隔离 \+ CheckpointHandoff 跨进程断点续跑49 | **Gate 2**：长程任务中断后可零丢步恢复 |
| **W6** | M3（8h） | CS224V l-SMT-match.pdf、l-SATIR.pdf、VERDICT 论文 & HW2 Part 2 | 完成**微实验 A**（Python \+ z3-solver 迷你 VERDICT 业务审批裁判 \+ Self-Faithfulness 自动测试）5 | Z3 求解器输出决策/假设/翻转条件，自忠实度达 100% |
| **W7** | M3（8h） | CS224V I-DeepResearch.pdf、I-sliders.pdf；Genie Worksheet；τ²-bench & Graphiti | 完成**微实验 B**（SQLite 迷你 SLIDERS 对账插件）+ **微实验 C**（声明式工作表状态机）+ 抽象 WorldStateProtocol35 | **Gate 3**：两类垂类状态插件零侵入挂载至底座 |
| **W8** | M4（8h） | CS336 L1/L2/L4/L10/L16 精选 5 讲 | 编写 kv\_budget\_calculator.py 并发显存/带宽核算器；阅读 CS336 推理讲义脚本10 | 输出 7B/32B/70B 开源模型本地并发边界测算表 |
| **W9** | M4（8h） | Berkeley F2026 L13/L14 \+ S2026 L18–20/L25；MIT 6.5940 L5–6 量化 | 实测受限解码与“先思考后受限”的业务值准确率差异；单卡短租跑 vLLM/SGLang 缓存压测11 | 单卡 SGLang Prefix Caching 延迟与吞吐实测图 |
| **W10** | M4→M5（8h） | Harvard CS2680 L11 & W14；CMU L12 RL Systems；CS329A Part 2–3；Autellix/Pie | 跑通 CMU A3 ScottyRL 离线 Mock 单测；为底座补齐 Token-ID 轨迹导出器43 | **Gate 4**：底层约束核查清单全部代码化落地 |
| **W11** | M5（8h） | CS329Z L12–14；W4995 L9/L11；CMU 17-645 MCP 安全与血缘；MS\&E 203 评测书单 | 用 CS329Z HW2 **Harbor** 封装 4 个垂类容器评测任务 \+ 构造双对抗 Mutant \+ 接入 OpenTelemetry 与熔断器28 | Harbor 评测集 oracle=1 / nop=0 全数通过 |
| **W12** | Capstone（8h） | 复盘 5 大开放架构分歧点，核验实验置信区间（Error Bars） | 执行 **4.4 节双领域 2×4 消融对照实验**（A0–A3 × 2 垂类 × 5 次试跑测 pass^5），撰写最终架构基准报告 | **Gate 5**：完整代码库 \+ 可复现消融报告正式归档 |

若执行 **10 周 80 小时紧缩版**，可将 W8–W10 合并裁剪 8 小时（跳过产出 4.3 的单卡云 GPU 实测与 ScottyRL 离线单测），并将 W11–W12 的 Harbor 容器任务从 4 个精简至 2 个（再省 8 小时），总工时精确控制在 80 小时且完整保留所有核心架构代码。

### **4.3 纯 PDF 类课程（以 CS224V 为核心）的可运行最小微实验设计**

针对 Stanford CS224V 无公开视频、且原生论文实验规模偏大的制约22，以下设计 4 组仅需普通开发机与轻量 API（单次实验费用控制在 1 美元左右）即可在单周末独立跑通的最小可运行微实验（Minimum Viable Micro-Experiments），将纯 PDF 理论直接转化为可验证代码资产。

#### **微实验 A：基于 z3-solver 的迷你 SatIR/VERDICT 规则裁判与自忠实度验证**

本实验旨在验证“LLM 仅做语义槽位抽取，SMT/MaxSMT 承担硬约束合取推理与缺失假设显性化”相比端到端 LLM 裁决的可靠性跃升6。在约 180 行 Python 代码中，构造 15 条企业报销或信贷准入多条件复合政策（含数值区间、互斥排除项与缺失字段默认策略 Π）以及 20 份刻意缺失信息且存在歧义的申请文本。流水线首先调用轻量 LLM 将文本抽取为三态断言（True / False / Unknown \+ 原文 Span），随后用 z3.Optimize()（MaxSMT）对确定断言施加硬约束、对 Unknown 按显著性策略施加软约束，自动产出审批决策 d、最小支撑/违约集（证明轨迹 γ）、被软约束填补的显式假设账本 ρ 以及关键翻转条件 δ；最后由自动化脚本按 δ 篡改输入记录并重跑对比，计算 VERDICT 流水线与纯 LLM 裁判的 **Self-Faithfulness（自忠实度）** 得分差异6。

#### **微实验 B：基于 SQLite 的迷你 SLIDERS 跨文档证据对账 Agent**

本实验直击非编程场景中分散在几十份文档里的事实冲突、量纲不统一及“新备忘录覆盖旧阈值”顽疾39。从 CS329Z HW1 的企业邮件与制度文档中抽取 40 份关联文档（总计约 60K–100K Token，混入版本更新、币种/单位混写与重复转发），用约 220 行 Python 实现四步管道：第一步输入核心业务问题与 3 份样本诱导 SQLite 建表 Schema（强制包含 entity、effective\_date、source\_doc\_id、raw\_span 与 rationale 字段）；第二步按语义分块调用廉价模型做相关性门控（无关返回 null 防幻觉）并写入 raw\_evidence 表；第三步挂载 SQL 工具驱动编码 Agent 迭代执行 GROUP BY 查重、按 effective\_date 消解新旧覆盖冲突、统一量纲并校验回滚，生成 reconciled\_evidence 干净表；第四步针对 5 个原问题与 5 个未预见的追问直接执行 SQL 求解，与直接长上下文 RAG 对比精确召回率与跨文档遗漏率39。

#### **微实验 C：轻量级声明式 Genie Worksheet 状态机适配器**

本实验复现 Genie Worksheet“声明式状态表 \+ 确定性策略运行时”的核心解耦思路35。用约 160 行 Python 借助 Pydantic 定义包含 6 个强类型业务字段、2 个跨字段前置谓词（例如“跨境转账超过 10,000 美元必须先完成合规双签且不得跳过二次确认”）及 1 个终局提交动作的声明式工作表；由纯确定性 Python Runtime 状态跟踪器计算每轮缺失必填项与合法动作集合，LLM 仅充当语义解析器（自然语言 → 字段补丁）与回复生成层。设计 10 条包含“中途改口、跳步催促提交、诱导违规豁免”的对抗多轮对话，横向统计该适配器与原生 Function Calling 基线在目标完成率与越权提交率上的悬殊差距35。

#### **微实验 D：Prefix-Cache 友好型上下文压缩经济学对照**

本实验用于在可控代码里复现 CS224V I-context.pdf 揭示的两条反直觉规律——常规摘要会丢弃绝大多数硬规则，且高频小步滑窗会彻底击穿前缀缓存33。构造一个 40 步长程多跳邮件调查任务，在系统提示中埋入 10 条硬性输出与合规细则，用约 150 行 Python 分别运行 4 种上下文管理策略：(a) 每步滑动删最旧 1 步（K=1）；(b) 满阈值一次性批量截断前 50% 旧步；(c) 辅助模型自由文本摘要 Compaction；(d) 大观察值落盘文件系统 \+ 10 条硬细则外置世界状态区 \+ 大块低频截断。逐组统计 API 返回的 cached\_tokens、uncached\_prompt\_tokens、总费用及终局 10 条硬细则的实际保留率33。

### **4.4 终极验证：双领域消融对照实验框架**

为客观检验目标 A 与目标 B 的结合是否真正产出“高可靠、可审计且跨行业低摩擦迁移”的工程红利，而非过度设计，在 W12 执行标准化的 **2 垂类 × 4 消融臂（2×4 Factorial）对照实验**。实验严格固定底层模型（建议选取 1 个商用中档推理 API 与 1 个开源权重模型对照），全部任务通过 Harbor 容器隔离执行，且每个用例连续试跑 5 次以测算生产级稳定性28。  
双非编程垂类测试集共用同一套 General Harness Kernel 代码，仅通过配置切换 Domain 插件：垂类 1（跨文档取证与政策审计域，20 个任务）依托 CS329Z 能源企业邮件归档并人工注入跨文档版本覆盖、单位混用与隐藏例外条款，重点拷问跨文档证据遗漏、时间先后覆盖与全局精确统计1；垂类 2（有状态合规审批与双控业务流域，20 个任务）参照 τ²-bench 共享数据库世界状态与 VERDICT 复合资格规则，引入模拟用户主动修改外部状态、缺失关键事实与诱导违规操作，重点拷问硬业务规则零违约、状态一致性与多轮稳定性76。

| 实验臂编号 | 架构配置说明 | 剥离验证的核心假设 |
| :---- | :---- | :---- |
| **A0（裸基线）** | 朴素 ReAct 循环 \+ 原生 Function Calling \+ 无管理滚动上下文 \+ 纯 Prompt 写业务规则 | 确立无 Harness 工程、无显式世界状态时的原生能力下界 |
| **A1（+通用 Harness 内核）** | 启用 General Harness 全部通用原语（稳定前缀缓存、渐进 SKILL.md、观察落盘与批量压缩、4 阶段错误自愈、并发写串行锁、OS 沙箱与预算熔断）；但领域状态仍留在对话上下文中 | **剥离纯通用底座贡献**：量化仅靠通用运行时能提升多少准确率并压低多少 Token 成本 |
| **A2（+领域世界状态层 · 软挂载）** | 在 A1 基础上通过 WorldStateProtocol 挂载领域结构化状态库（实体表/双时间有效区间/SLIDERS 证据对账表），将精简 state\_view 注入上下文，但最终决策与提交仍由 LLM 自主裁决 | **剥离“显式外部状态存储”贡献**：验证结构化状态视图能否显著消除长程遗忘与跨文档遗漏 |
| **A3（+领域确定性校验闸门 · 完整版）** | 在 A2 基础上开启确定性 VerifierGate（垂类 1 为 SQL 对账一致性断言；垂类 2 为 Genie 声明式谓词 \+ Z3 SMT/MaxSMT 裁判与假设账本），阻断一切不满足硬约束的状态提交并回传反例 | **验证完整分层架构收益**：量化形式化/确定性闸门对硬规则零违规、pass^5 一致性与自忠实度的决定性提升 |

每组消融臂统一记录以下 7 项硬核评测指标，用于沉淀最终的架构决策报告：

> 1. **任务准确率（pass@1）与生产一致性（pass^5）**：重点观察 pass@1 到 pass^5 的衰减剪刀差，识别看似能跑通却在重复执行中频繁失稳的伪高分架构47。  
> 2. **硬业务规则违约率（Hard-Constraint Violation Rate）**：统计最终数据库状态或输出违反强制政策、发生越权写入的比例，作为高风险业务的首要红线指标。  
> 3. **跨文档证据遗漏与新旧覆盖召回率**：针对垂类 1 检验多源聚合完整性以及最新生效政策是否正确覆盖旧阈值39。  
> 4. **反事实自忠实度（Self-Faithfulness）**：针对垂类 2 检验按系统报告的关键条件 δ 翻转输入记录后，决策翻转率是否趋近 100%6。  
> 5. **前缀缓存命中率与单成功任务全成本（Cost & Latency per Solved Task）**：核算 A1–A3 引入额外对账与校验开销后，是否因减少死循环返工及抬高缓存命中率反而实现单成功任务净降本33。  
> 6. **架构解耦复用比（General LOC / Total LOC 与跨领域迁移工时）**：量化从垂类 1 切换至垂类 2 时，通用内核代码的零改动率与新增垂类插件的代码行数和开发工时，直接检验分层边界纯度。  
> 7. **开源小模型补偿效应（可选进阶）**：对比“开源小模型 \+ A3 完整架构”与“前沿大模型 \+ A0 裸基线”的得分与延迟，验证外部世界状态底座能否为低成本或本地私有化部署打开实用空间107。

## **五、当前学界与工业界尚未定论的 5 个核心架构分歧点**

截至 2026 年底，Agent 系统工程刚从经验技巧演进为独立工程学科，以下 5 个核心分歧在 Stanford、CMU、UC Berkeley、Columbia 与一线实验室之间仍存在尖锐争鸣，值得你在 12 周学习与双领域消融实验中持续采集一手实证。

### **分歧 1：“薄 Harness 顺应模型吸收” vs. “厚 Harness 与形式化确定性护城河”**

Anthropic 在工程指南中明确主张“每个 Harness 组件都在编码对模型局限的临时假设，模型变强时必须果断删减 Harness”154，Garry Tan 亦倡导 *Thin Harness, Fat Skills*47，CMU 11-768 课堂同样反复追问外围修复究竟有多少会被下一代后训练直接吸收4。与之针锋相对，LangChain 的工程实证显示，仅重塑 Harness 就令同一模型在 Terminal-Bench 2.0 上从 52.8% 跃升至 66.5%153；OpenAI 工程团队虽宣称凭借强机械化约束 Harness 让数名工程师在 5 个月内以零手写代码产出百万行级产品（第三方评审提醒该数据属厂商自述而非独立审计）167，但同样凸显了外围环境工程的决定性杠杆；Stanford Monica Lam（CS224V）与 Yan Wang（*Result Certainty*）则更进一步指出，在医疗、金融、法律等高风险域，即使模型准确率达到 90% 仍意味着 10% 的不可接受误判，确定性逻辑求解器与外部状态机绝非概率模型能够吞并6。在你的 A1 vs. A3 消融中，将中等模型替换为最新强推理模型，观察 A3 确定性闸门的边际收益是迅速衰减还是在高复杂度多约束场景下持续坚挺，即可获得贴近自身业务的一手答案。

### **分歧 2：长程上下文治理的终极最优解——自动 Compaction、结构化 Context Reset，还是“观察掩码 \+ 大块截断”？**

关于如何跨越长程任务的上下文墙，工业界与学界数据出现了明显分叉。Anthropic 曾在 Opus 4.5 时代强调必须清空窗口并交接结构化文件的 **Context Reset** 以消除“上下文焦虑”，但随着 Opus 4.6 长上下文稳定性提升又转向了自动 **Compaction**154；反观 Stanford CS224V（2026 年 11 月 I-context.pdf）给出的系统评测却显示，在 BrowseComp 上粗暴**丢弃旧步骤（67.6%）击败了标准摘要压缩（60.2%）**，且自由文本摘要平均丢弃 83% 的系统/用户规则33；Harvard CS 2680 援引 TRACE（2026）亦警示摘要失真会诱发大量返工96。叠加 Prefix Caching 计费后，细粒度编辑历史甚至可能触发高达十余倍的缓存失效罚金33。借助微实验 D，你可以实测“摘要信息损耗 \+ 缓存失效代价”与“大块低频截断 \+ 外置世界状态区”在自己垂类任务上的真实盈亏平衡点。

### **分歧 3：单智能体（动态 Skills \+ MCP）vs. 多智能体协同编排的真实边界**

Anthropic 深度研究系统与 OpenAI 内部代码工厂展示了多子智能体并行探索与独立审查的显著威力168；然而 OpenHands 创始人 Graham Neubig 在 CMU 11-768 L14 中基于一线产品经验直言，**配备按需 Skills 与 MCP 工具的灵活单智能体在许多场景下胜过僵化的多智能体流水线**97。UC Berkeley 的 MAST 实证分析（arXiv:2503.13657v2）进一步揭露，多智能体系统高达 36.9% 的失败源于智能体间的协调错位与信息隐瞒，另有 41.8% 源自规范与状态设计缺陷，说明盲目拆分角色往往只是掩盖状态管理薄弱的昂贵遮羞布151。在实验中遵循“仅当存在独立权限边界、独立评估职能或上下文隔离刚需时才引入子智能体”的原则151，对比“单 Agent \+ 动态 Skill 切换”与“执行/对账/审查三 Agent”在同一测试集上的 pass^5 与总成本，将帮助你划清真实的拆分红线。

### **分歧 4：通用编程 Agent 范式（文件系统 \+ Bash \+ CodeAct）能否统摄非编程垂类，还是必须建设显式垂类世界状态层？**

Anthropic 将 Claude Code SDK 更名为 Claude Agent SDK，核心判断是“为任何垂类 Agent 配备文件系统、grep/tail 与脚本执行即可统一解决深度研究、邮件办公等非编程任务”171；而 Stanford CS224V 2026 年 11 月 18 日专讲则正面拷问通用编程 Agent 在非编程高风险域的适用边界，指出缺乏显式领域本体（Ontology）、双时间事实版本控制与形式化校验器的自由脚本探索，面对跨文档矛盾、缺失数据插补与合规审计时极其脆弱31。在双领域消融中，把“通用文件 \+ 沙箱自由 Python 脚本探索”与“强绑定 Schema 契约 \+ Z3/SQL 事务状态机（A3）”放在异常边界与合规审计用例下正面交锋，是验证你研究方向（目标 B）最直接的试金石。

### **分歧 5：后训练（RLVR/GRPO）是“分布锐化”还是“能力发现”，以及跨模型通用 Harness 的过拟合冲突**

UC Berkeley EE 290/194（2026 秋 L14）系统梳理了这一前沿争论：在中小参数模型（≤8B）与常规数学基准的短程 RL 中，RLVR 主要表现为**分布锐化（Sharpening）**——提升 pass@1 但未超越基座模型大 k 采样的 pass@k，甚至伴随输出多样性收缩；而在超长步数、形式化证明与复杂多步工具沙箱中，RL 已显露出超越基座边界的技能组合与能力发现（Discovery）迹象20。更现实的工程矛盾在于，当各家模型针对自身 Chat Template、工具解析器乃至自家 Harness 做深度联合后训练后21，不同模型家族的隐式分布预期已产生明显分化（例如 Qwen3 丢弃历史 \<think\> 块而 DeepSeek-V3.2 跨工具调用保留21，且 ICML 2026 论文 *Meta-Harness* 表明面向特定模型与任务自动搜索出的 Harness 代码可大幅胜过手工通用版本138）。在终期消融中锁定 A3 Harness 代码不变、横向切换 2–3 家不同模型家族（如商用前沿模型与开源推理权重），实测同一套通用内核跨模型迁移时的性能方差与协议适配摩擦，将直接决定你未来架构中“模型无关抽象层”的厚度上限。

#### **引用的著作**

> 1. GitHub \- cs329z/assignment1-harness: CS 329Z Assignment 1, [https\://github.com/cs329z/assignment1-harness](https://github.com/cs329z/assignment1-harness)  
> 2. [https\://cs329z.stanford.edu/](https://cs329z.stanford.edu/)  
> 3. CMU 11-768：Assignment 1：搭建智能体Harness \- 端小强的博客, [https\://strongduanmu.com/wiki/cmu\_11\_768/assignment\_1\_harness.html](https://strongduanmu.com/wiki/cmu_11_768/assignment_1_harness.html)  
> 4. CMU 11-768 AI Agents Fall 2026: Full Syllabus Breakdown, [https\://www\.heyuan110.com/posts/ai/2026-09-08-cmu-11-768-ai-agents-course/](https://www.heyuan110.com/posts/ai/2026-09-08-cmu-11-768-ai-agents-course/)  
> 5. Lecture 4 Constraint-Satisfaction Based Retrieval Case study, [https\://web.stanford.edu/class/cs224v/lectures\_2026/l-SATIR.pdf](https://web.stanford.edu/class/cs224v/lectures_2026/l-SATIR.pdf)  
> 6. CS224V Lecture 4: Accountable AI with SMT, [https\://web.stanford.edu/class/cs224v/lectures\_2026/l-SMT-match.pdf](https://web.stanford.edu/class/cs224v/lectures_2026/l-SMT-match.pdf)  
> 7. Controllable and Reliable Knowledge-Intensive Task-Oriented, [https\://aclanthology.org/2025.acl-long.1323/](https://aclanthology.org/2025.acl-long.1323/)  
> 8. SLIDERS: Evidence Synthesis with Autonomous Database ... \- arXiv, [https\://arxiv.org/abs/2604.22294](https://arxiv.org/abs/2604.22294)  
> 9. Scalable AI \| Fall 2026 \| UC Berkeley, [https\://scalable-ai.eecs.berkeley.edu/](https://scalable-ai.eecs.berkeley.edu/)  
> 10. Stanford CS336 \| Language Modeling from Scratch, [https\://cs336.stanford.edu/](https://cs336.stanford.edu/)  
> 11. Scalable AI — Spring 2026 \| UC Berkeley, [https\://scalable-ai.eecs.berkeley.edu/S2026/](https://scalable-ai.eecs.berkeley.edu/S2026/)  
> 12. [https\://cs2680.seas.harvard.edu/](https://cs2680.seas.harvard.edu/)  
> 13. What Are AI Agents? Agentic Systems Explained \| Stanford CS329Z, [https\://www\.youtube.com/watch?v=DGI4vucR71w](https://www.youtube.com/watch?v=DGI4vucR71w)  
> 14. cs329z \- GitHub, [https\://github.com/cs329z](https://github.com/cs329z)  
> 15. 斯坦福CS329Z 课程资料公开- 网闻录, [https\://abxcyz.com/en/articles/3786](https://abxcyz.com/en/articles/3786)  
> 16. Uploads from Stanford Online \- YouTube, [https\://www\.youtube.com/playlist?list=UUBa5G\_ESCn8Yd4vw5U-gIcg](https://www.youtube.com/playlist?list=UUBa5G_ESCn8Yd4vw5U-gIcg)  
> 17. cmu-agents \- GitHub, [https\://github.com/cmu-agents](https://github.com/cmu-agents)  
> 18. CMU AI Agents 2026: 14\. Lessons from Building OpenHands, [https\://www\.youtube.com/watch?v=VAzZkT68h2Q](https://www.youtube.com/watch?v=VAzZkT68h2Q)  
> 19. [https\://strongduanmu.com/wiki/cmu\_11\_768/](https://strongduanmu.com/wiki/cmu_11_768/)  
> 20. Lecture 14\. Reasoning Models \- Scalable AI, [https\://scalable-ai.eecs.berkeley.edu/F2026/assets/lecture\_slides/lecture14.pdf](https://scalable-ai.eecs.berkeley.edu/F2026/assets/lecture_slides/lecture14.pdf)  
> 21. Structured data, chat templates, tool use, preference tuning, RL with, [https\://scalable-ai.eecs.berkeley.edu/F2026/assets/lecture\_slides/lecture13.pdf](https://scalable-ai.eecs.berkeley.edu/F2026/assets/lecture_slides/lecture13.pdf)  
> 22. Stanford CS224V, [https\://cs224v.stanford.edu/](https://cs224v.stanford.edu/)  
> 23. Stanford CS146S Fall 2026: Schedule, Videos, Follow Along, [https\://www\.heyuan110.com/posts/ai/2026-09-11-cs146s-fall-2026-follow-along/](https://www.heyuan110.com/posts/ai/2026-09-11-cs146s-fall-2026-follow-along/)  
> 24. modern-software-dev-assignments/week1/assignment.md at master, [https\://github.com/mihail911/modern-software-dev-assignments/blob/master/week1/assignment.md](https://github.com/mihail911/modern-software-dev-assignments/blob/master/week1/assignment.md)  
> 25. AI Agent Safety: Prompt Injection & Guardrails \| Stanford ... \- YouTube, [https\://www\.youtube.com/watch?v=svGRZtwuUs4](https://www.youtube.com/watch?v=svGRZtwuUs4)  
> 26. Stanford CS153 Frontier Systems \- Podwise AI, [https\://podwise.ai/episodes/8439556](https://podwise.ai/episodes/8439556)  
> 27. license \- cs329z/assignment2-evals \- GitHub, [https\://github.com/cs329z/assignment2-evals/blob/main/LICENSE](https://github.com/cs329z/assignment2-evals/blob/main/LICENSE)  
> 28. GitHub \- cs329z/assignment2-evals: CS 329Z Assignment 2, [https\://github.com/cs329z/assignment2-evals](https://github.com/cs329z/assignment2-evals)  
> 29. cs329z/assignment2-evals — GitHub trending stats & insights, [https\://trendshift.io/repositories/348995](https://trendshift.io/repositories/348995)  
> 30. SWE-bench author on evaluation: What is most underrated about a, [https\://wink.run/pings/content/241123](https://wink.run/pings/content/241123)  
> 31. Course Schedule \- CS 224V, [https\://web.stanford.edu/class/cs224v/schedule.html](https://web.stanford.edu/class/cs224v/schedule.html)  
> 32. If You Let the LLM Think of Everything, It Will Lie: Stanford's Guide to, [https\://note.com/panda\_lab/n/n81a393d021f7?hl=en](https://note.com/panda_lab/n/n81a393d021f7?hl=en)  
> 33. Agent Context Management \- Stanford University, [https\://web.stanford.edu/class/cs224v/lectures\_2026/I-context.pdf](https://web.stanford.edu/class/cs224v/lectures_2026/I-context.pdf)  
> 34. [https\://web.stanford.edu/class/cs224v/CS224V\_Readings.pdf](https://web.stanford.edu/class/cs224v/CS224V_Readings.pdf)  
> 35. Controllable and Reliable Knowledge-Intensive Task-Oriented, [https\://arxiv.org/html/2407.05674v3](https://arxiv.org/html/2407.05674v3)  
> 36. stanford-oval/sliders: Repository for paper: Contexts are Never Long, [https\://github.com/stanford-oval/sliders](https://github.com/stanford-oval/sliders)  
> 37. [https\://web.stanford.edu/class/cs224v/cs224v\_2026\_hw2.pdf](https://web.stanford.edu/class/cs224v/cs224v_2026_hw2.pdf)  
> 38. Knowledge Curation (Deep Research Agents) — CS224V Fall 2026, [https\://web.stanford.edu/class/cs224v/lectures\_2026/I-DeepResearch.pdf](https://web.stanford.edu/class/cs224v/lectures_2026/I-DeepResearch.pdf)  
> 39. [https\://web.stanford.edu/class/cs224v/lectures\_2026/I-sliders.pdf](https://web.stanford.edu/class/cs224v/lectures_2026/I-sliders.pdf)  
> 40. 11-768 · AI Agents, [https\://www\.cmu-agents.com/](https://www.cmu-agents.com/)  
> 41. CMU's AI Agents course (11-768, Fall 2026\) lectures, free ... \- Reddit, [https\://www\.reddit.com/r/aiagents/comments/1y0jlb7/cmus\_ai\_agents\_course\_11768\_fall\_2026\_lectures/](https://www.reddit.com/r/aiagents/comments/1y0jlb7/cmus_ai_agents_course_11768_fall_2026_lectures/)  
> 42. \[CMU Fall 2026\] AI Agents, [https\://letter-night.tistory.com/1483](https://letter-night.tistory.com/1483)  
> 43. Reinforcement Learning Systems \- 11-768 · AI Agents, [https\://www\.cmu-agents.com/slides/lecture-12-rl-systems.pdf](https://www.cmu-agents.com/slides/lecture-12-rl-systems.pdf)  
> 44. assignment-3 \- cmu-agents \- GitHub, [https\://github.com/cmu-agents/assignment-3](https://github.com/cmu-agents/assignment-3)  
> 45. [https\://strongduanmu.com/wiki/cmu\_11\_768/assignment\_2\_eval.html](https://strongduanmu.com/wiki/cmu_11_768/assignment_2_eval.html)  
> 46. Agentic Engineering — Columbia University, [https\://course.nickgu.me/](https://course.nickgu.me/)  
> 47. COMS W4995: Agentic Engineering — Syllabus, [https\://course.nickgu.me/syllabus-revised.pdf](https://course.nickgu.me/syllabus-revised.pdf)  
> 48. Agentic Engineering Lecture 05 COMS 4995 Columbia University, [https\://www\.youtube.com/watch?v=D89YbeIY5kQ](https://www.youtube.com/watch?v=D89YbeIY5kQ)  
> 49. Agentic Engineering Lecture 07 COMS 4995 Columbia University, [https\://www\.youtube.com/watch?v=HuQ0\_GMpepY](https://www.youtube.com/watch?v=HuQ0_GMpepY)  
> 50. Agentic Engineering Lecture 09 COMS 4995 Columbia University, [https\://www\.youtube.com/watch?v=3LKbByAYyFk](https://www.youtube.com/watch?v=3LKbByAYyFk)  
> 51. Agentic Engineering Lecture 01 COMS 4995 Columbia University, [https\://www\.youtube.com/watch?v=2dCVBbCODzo](https://www.youtube.com/watch?v=2dCVBbCODzo)  
> 52. Agentic Engineering Lecture 11 COMS 4995 Columbia University, [https\://www\.youtube.com/watch?v=e7ZXGOH83C8](https://www.youtube.com/watch?v=e7ZXGOH83C8)  
> 53. Agentic Engineering Lecture 02 COMS 4995 Columbia University, [https\://m.youtube.com/watch?v=RyltY\_478Rw](https://m.youtube.com/watch?v=RyltY_478Rw)  
> 54. Materials \- Agentic Engineering, [https\://course.nickgu.me/materials](https://course.nickgu.me/materials)  
> 55. GitHub \- az9713/cs336-language-modeling-notes: Independent, [https\://github.com/az9713/cs336-language-modeling-notes](https://github.com/az9713/cs336-language-modeling-notes)  
> 56. Stanford CS336（2026）课程介绍原创 \- CSDN博客, [https\://blog.csdn.net/Allenlzcoder/article/details/161087182](https://blog.csdn.net/Allenlzcoder/article/details/161087182)  
> 57. Stanford CS336: Language Modeling from Scratch \| HackWay, [https\://hackway.org/en/docs/AI/graduate/llm/cs336/](https://hackway.org/en/docs/AI/graduate/llm/cs336/)  
> 58. Bridging Theory, Understanding, and Practice \- Scalable AI, [https\://scalable-ai.eecs.berkeley.edu/F2026/assets/syllabus-f2026.pdf](https://scalable-ai.eecs.berkeley.edu/F2026/assets/syllabus-f2026.pdf)  
> 59. CS146S: The Modern Software Developer \- Stanford University, [https\://themodernsoftware.dev/](https://themodernsoftware.dev/)  
> 60. Stanford CS146S: How always-on agents work \- YouTube, [https\://www\.youtube.com/live/L1OBRtfPS34?pp=ugUHEgVlbi1VU9IHCQn5CXX-syszgw%3D%3D](https://www.youtube.com/live/L1OBRtfPS34?pp=ugUHEgVlbi1VU9IHCQn5CXX-syszgw%3D%3D)  
> 61. Stanford CS146S: The Modern Software Developer Syllabus, [https\://www\.heyuan110.com/posts/ai/2026-02-24-stanford-cs146s-overview/](https://www.heyuan110.com/posts/ai/2026-02-24-stanford-cs146s-overview/)  
> 62. mihail911/modern-software-dev-assignments \- GitHub, [https\://github.com/mihail911/modern-software-dev-assignments/blob/master/week3/assignment.md](https://github.com/mihail911/modern-software-dev-assignments/blob/master/week3/assignment.md)  
> 63. Assignments for CS146S: The Modern Software Dev ... \- GitHub, [https\://github.com/mihail911/modern-software-dev-assignments](https://github.com/mihail911/modern-software-dev-assignments)  
> 64. CS146S-learning/CS146s课程作业/week5/assignment.md at main, [https\://github.com/starsstreaming/CS146S-learning/blob/main/CS146s%E8%AF%BE%E7%A8%8B%E4%BD%9C%E4%B8%9A/week5/assignment.md](https://github.com/starsstreaming/CS146S-learning/blob/main/CS146s%E8%AF%BE%E7%A8%8B%E4%BD%9C%E4%B8%9A/week5/assignment.md)  
> 65. MLiP / AI Engineering, [https\://mlip-cmu.github.io/f2026/](https://mlip-cmu.github.io/f2026/)  
> 66. CMU Machine Learning in Production (Fall 2026\) with ... \- YouTube, [https\://m.youtube.com/watch?v=OrSy4f2iHR8](https://m.youtube.com/watch?v=OrSy4f2iHR8)  
> 67. CMU Put Lectures on YouTube. Free Was Never the Gap, [https\://thearthiaicollective.com/blog/cmu-lectures-on-youtube-free-was-never-the-gap](https://thearthiaicollective.com/blog/cmu-lectures-on-youtube-free-was-never-the-gap)  
> 68. CMU's Machine Learning in Production (17-445) lectures are going, [https\://www\.reddit.com/r/mlops/comments/1y0jlhw/cmus\_machine\_learning\_in\_production\_17445/](https://www.reddit.com/r/mlops/comments/1y0jlhw/cmus_machine_learning_in_production_17445/)  
> 69. Kästner Publishes Groundbreaking Book on Machine Learning in, [https\://s3d.cmu.edu/news/2025/0415-kastnerbookpublished.html](https://s3d.cmu.edu/news/2025/0415-kastnerbookpublished.html)  
> 70. MS\&E 203: Building and Evaluating AI Products and Agents, [https\://www\.msande203.com/](https://www.msande203.com/)  
> 71. [https\://web.stanford.edu/class/msande203/syllabus/](https://web.stanford.edu/class/msande203/syllabus/)  
> 72. Evals Fundamentals: In-Class Exercises \- MS\&E 203, [https\://www\.msande203.com/evals/](https://www.msande203.com/evals/)  
> 73. Start here · MS\&E 203 onboarding, [https\://web.stanford.edu/class/msande203/onboarding/](https://web.stanford.edu/class/msande203/onboarding/)  
> 74. CS 224V: Agentic AI (Stanford, Fall 2026\) \- Rajesh Beri, [https\://www\.beri.net/learning/stanford-cs224v-agentic-ai-fall-2026](https://www.beri.net/learning/stanford-cs224v-agentic-ai-fall-2026)  
> 75. CS224v Agentic AI Lecture 1: Introduction \- Stanford University, [https\://web.stanford.edu/class/cs224v/lectures\_2026/l-introduction.pdf](https://web.stanford.edu/class/cs224v/lectures_2026/l-introduction.pdf)  
> 76. A Case Study in Clinical Trial Matching with VERDICT, [https\://aclanthology.org/2026.emnlp-main.2598.pdf](https://aclanthology.org/2026.emnlp-main.2598.pdf)  
> 77. ‪Cyrus (Zikai) Zhou‬ \- ‪Google Scholar‬, [https\://scholar.google.com/citations?user=\_RaUs5QAAAAJ\&hl=en](https://scholar.google.com/citations?user=_RaUs5QAAAAJ&hl=en)  
> 78. Stanford OVAL — Home, [https\://oval.cs.stanford.edu/](https://oval.cs.stanford.edu/)  
> 79. \[2407.05674\] Controllable and Reliable Knowledge-Intensive Task, [https\://arxiv.org/abs/2407.05674](https://arxiv.org/abs/2407.05674)  
> 80. Genie Worksheets, [https\://ws.genie.stanford.edu/](https://ws.genie.stanford.edu/)  
> 81. SLIDERS: Evidence Synthesis with Autonomous Database, [https\://www\.scholar-inbox.com/paper/Joshi2026NeurIPS\_SLIDERS\_Evidence\_Synthesis\_with](https://www.scholar-inbox.com/paper/Joshi2026NeurIPS_SLIDERS_Evidence_Synthesis_with)  
> 82. Evidence Synthesis with Autonomous Database Reconciliation for, [https\://openreview.net/pdf/2ef7b0c57afa81875e9363df179bdbdeaf335bfb.pdf](https://openreview.net/pdf/2ef7b0c57afa81875e9363df179bdbdeaf335bfb.pdf)  
> 83. CMU 11-768 Assignment 1 源码笔记：Agent Harness 的ReAct Loop, [https\://blog.csdn.net/weixin\_42589700/article/details/169344426](https://blog.csdn.net/weixin_42589700/article/details/169344426)  
> 84. Courses \| Department of Computer Science, Columbia University, [https\://www\.cs.columbia.edu/education/courses/](https://www.cs.columbia.edu/education/courses/)  
> 85. Shreya Havaldar \| alphaXiv, [https\://www\.alphaxiv.org/@shreya-havaldar](https://www.alphaxiv.org/@shreya-havaldar)  
> 86. Skills, Hooks, Rules, Subagents, and More —— 操控Claude Code, [https\://www\.learncs.site/docs/curriculum-resource/cs146s/week4/steering-claude-code](https://www.learncs.site/docs/curriculum-resource/cs146s/week4/steering-claude-code)  
> 87. 第五周作业：Agent 就绪度报告 \- CS自学社区, [https\://www\.learncs.site/docs/curriculum-resource/cs146s/homework/week5/assignment](https://www.learncs.site/docs/curriculum-resource/cs146s/homework/week5/assignment)  
> 88. Stanford CS329Z Engineering AI Agents: Syllabus \+ Self-Study, [https\://www\.heyuan110.com/posts/ai/2026-09-04-stanford-cs329z-engineering-ai-agents/](https://www.heyuan110.com/posts/ai/2026-09-04-stanford-cs329z-engineering-ai-agents/)  
> 89. HungHsunHan/cs329z-assignment1-agentic-harness-reference, [https\://github.com/HungHsunHan/cs329z-assignment1-agentic-harness-reference](https://github.com/HungHsunHan/cs329z-assignment1-agentic-harness-reference)  
> 90. HW1-从零搭建Agent-Harness.md \- cs329z-chinese \- GitHub, [https\://github.com/wanghao-SunSky/cs329z-chinese/blob/main/exercises/HW1-%E4%BB%8E%E9%9B%B6%E6%90%AD%E5%BB%BAAgent-Harness.md](https://github.com/wanghao-SunSky/cs329z-chinese/blob/main/exercises/HW1-%E4%BB%8E%E9%9B%B6%E6%90%AD%E5%BB%BAAgent-Harness.md)  
> 91. code-guide.md \- wanghao-SunSky/cs329z-chinese · GitHub, [https\://github.com/wanghao-SunSky/cs329z-chinese/blob/main/code-guide.md](https://github.com/wanghao-SunSky/cs329z-chinese/blob/main/code-guide.md)  
> 92. [https\://blog.csdn.net/m0\_37634594/article/details/171663473](https://blog.csdn.net/m0_37634594/article/details/171663473)  
> 93. cs329z-chinese/course-guide.md at main \- wanghao-SunSky \- GitHub, [https\://github.com/wanghao-SunSky/cs329z-chinese/blob/main/course-guide.md](https://github.com/wanghao-SunSky/cs329z-chinese/blob/main/course-guide.md)  
> 94. 作业解读一：从零实现一个ReAct 式Agent Harness · SecondHome, [https\://databean.com.cn/home/garden/writing/2026-10-11-a1/](https://databean.com.cn/home/garden/writing/2026-10-11-a1/)  
> 95. Context Engineering for AI Agents: Lessons from Building Manus, [https\://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)  
> 96. agents and system optimizations, [https\://cs2680.seas.harvard.edu/slides/8\_agent\_design\_5.pdf](https://cs2680.seas.harvard.edu/slides/8_agent_design_5.pdf)  
> 97. CMU AI Agents 2026: 14\. Lessons from Building OpenHands, [https\://youtubecollector.com/v/cmu-ai-agents-2026-14-lessons-from-building-openhands-VAzZkT68h2Q](https://youtubecollector.com/v/cmu-ai-agents-2026-14-lessons-from-building-openhands-VAzZkT68h2Q)  
> 98. Why Do Multi-Agent LLM Systems Fail? \- arXiv, [https\://arxiv.org/pdf/2503.13657](https://arxiv.org/pdf/2503.13657)  
> 99. TL;DR: Demystifying Evals for AI Agents (Anthropic, Jan 2026\) · GitHub, [https\://gist.github.com/pebeto/76c1e61120cb27445d53a00459db5fc8](https://gist.github.com/pebeto/76c1e61120cb27445d53a00459db5fc8)  
> 100. [https\://cs2680.seas.harvard.edu/slides/11\_llm\_serving\_basics\_3.pdf](https://cs2680.seas.harvard.edu/slides/11_llm_serving_basics_3.pdf)  
> 101. EfficientML.ai Lecture 5 \- Quantization (Part I) (MIT 6.5940 Fall 2026), [https\://www\.youtube.com/watch?v=Qg\_3N8pdK9s](https://www.youtube.com/watch?v=Qg_3N8pdK9s)  
> 102. Stanford CS329A Self-Improving AI Agents \| Part 1 \| Course Overview, [https\://www\.youtube.com/watch?v=6YnLB0XbTnI](https://www.youtube.com/watch?v=6YnLB0XbTnI)  
> 103. Building Agentic AI Systems for Industry Transformation • Video portal, [https\://video.ethz.ch/lectures/d-mtec/2026/autumn/363-1209-00L](https://video.ethz.ch/lectures/d-mtec/2026/autumn/363-1209-00L)  
> 104. CMU 11-768 AI Agents：OpenHands 作者亲授，从零搭Harness, [https\://blog.mushroom.cv/blog/cmu-11-768-ai-agents-fall-2026-neubig-openhands-harness-rl-course/](https://blog.mushroom.cv/blog/cmu-11-768-ai-agents-fall-2026-neubig-openhands-harness-rl-course/)  
> 105. [https\://cs2680.seas.harvard.edu/assignments/](https://cs2680.seas.harvard.edu/assignments/)  
> 106. Assignment 3: MadsOpt: Harness Competition, [https\://cs2680.seas.harvard.edu/slides/8\_assignment3.pdf](https://cs2680.seas.harvard.edu/slides/8_assignment3.pdf)  
> 107. Assignment 4: MadsServe: Own the Serving Engine, [https\://cs2680.seas.harvard.edu/slides/assignment4.pdf](https://cs2680.seas.harvard.edu/slides/assignment4.pdf)  
> 108. [https\://princeton-nlp.github.io/ai-agents/](https://princeton-nlp.github.io/ai-agents/)  
> 109. Lec 1: what this course is \| 6.S950 Agency with AI \- MIT, [https\://agencyai.mit.edu/w1/](https://agencyai.mit.edu/w1/)  
> 110. GitHub \- OpenHands/software-agent-sdk: A clean, modular SDK for, [https\://github.com/OpenHands/software-agent-sdk](https://github.com/OpenHands/software-agent-sdk)  
> 111. \[2511.03690\] The OpenHands Software Agent SDK: A Composable, [https\://arxiv.org/abs/2511.03690](https://arxiv.org/abs/2511.03690)  
> 112. Effective harnesses for long-running agents \- Anthropic, [https\://www\.anthropic.com/research/effective-harnesses-for-long-running-agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)  
> 113. Code Execution With MCP. Is Panacea for the Context Rot and A, [https\://medium.com/@bardmygenai/code-execution-with-mcp-b0950a209b5a](https://medium.com/@bardmygenai/code-execution-with-mcp-b0950a209b5a)  
> 114. The OpenHands Software Agent SDK: A Composable and ... \- arXiv, [https\://arxiv.org/html/2511.03690v1](https://arxiv.org/html/2511.03690v1)  
> 115. Code Execution with MCP: Agents That Write Code to Call Tools, [https\://www\.youtube.com/watch?v=bQrOqIkgHGw](https://www.youtube.com/watch?v=bQrOqIkgHGw)  
> 116. NeurIPS 2026 Tutorial Announcement, [https\://blog.neurips.cc/2026/09/29/neurips-2026-tutorial-announcement/](https://blog.neurips.cc/2026/09/29/neurips-2026-tutorial-announcement/)  
> 117. ACL 2026 Tutorial \- Xuan Wang, [https\://xuanwang91.github.io/2026-07-02-acl26-tutorial](https://xuanwang91.github.io/2026-07-02-acl26-tutorial)  
> 118. Tutorials \- NeurIPS 2026, [https\://neurips.cc/virtual/2026/loc/atlanta/events/tutorial](https://neurips.cc/virtual/2026/loc/atlanta/events/tutorial)  
> 119. Tutorials \- NeurIPS 2026, [https\://neurips.cc/virtual/2026/loc/sydney/events/tutorial](https://neurips.cc/virtual/2026/loc/sydney/events/tutorial)  
> 120. Agentic Context Engineering: Evolving Contexts for Self-Improving, [https\://arxiv.org/pdf/2510.04618](https://arxiv.org/pdf/2510.04618)  
> 121. τ2-Bench: Evaluating Conversational Agents in a Dual-Control, [https\://arxiv.org/pdf/2506.07982](https://arxiv.org/pdf/2506.07982)  
> 122. 𝜏^2-Bench: Evaluating Conversational Agents in a Dual-Control, [https\://arxiv.org/html/2506.07982v1](https://arxiv.org/html/2506.07982v1)  
> 123. CS 329T: Building and Evaluating Agentic AI Applications (Stanford, [https\://www\.beri.net/learning/stanford-cs329t-building-evaluating-agentic-ai-fall-2025](https://www.beri.net/learning/stanford-cs329t-building-evaluating-agentic-ai-fall-2025)  
> 124. [https\://web.stanford.edu/class/cs329t/](https://web.stanford.edu/class/cs329t/)  
> 125. Zep: A Temporal Knowledge Graph Architecture for Agent Memory, [https\://arxiv.org/html/2501.13956v1](https://arxiv.org/html/2501.13956v1)  
> 126. 09-zep-graphiti.html \- yeLccccc/agent-memory-refs \- GitHub, [https\://github.com/yeLccccc/agent-memory-refs/blob/main/09-zep-graphiti.html](https://github.com/yeLccccc/agent-memory-refs/blob/main/09-zep-graphiti.html)  
> 127. Curated prompts, frameworks and papers for LLMs and agents, with, [https\://github.com/ai-boost/awesome-prompts/](https://github.com/ai-boost/awesome-prompts/)  
> 128. Tau-bench explained: tau2, tau3 and pass^k scoring \- HoneyHive AI, [https\://www\.honeyhive.ai/learn/tau-bench](https://www.honeyhive.ai/learn/tau-bench)  
> 129. \[2502.13965\] Autellix: An Efficient Serving Engine for LLM Agents as, [https\://arxiv.org/abs/2502.13965](https://arxiv.org/abs/2502.13965)  
> 130. Pie: A Programmable Serving System for Emerging LLM Applications, [https\://www\.yecl.org/publications/gim2025sosp.pdf](https://www.yecl.org/publications/gim2025sosp.pdf)  
> 131. MIT 6.5940 Fall 2026 TinyML and Efficient AI Computing, [https\://hanlab.mit.edu/course](https://hanlab.mit.edu/course)  
> 132. XGrammar: Flexible and Efficient Structured Generation Engine For, [https\://arxiv.org/pdf/2411.15100](https://arxiv.org/pdf/2411.15100)  
> 133. An Efficient Serving Engine for LLM Agents as General Programs, [https\://arxiv.org/html/2502.13965v1](https://arxiv.org/html/2502.13965v1)  
> 134. Efficient ML \#7, LLM Deployment: From Quantization to Serving, [https\://blog.caveduck.io/posts/llm-deployment/](https://blog.caveduck.io/posts/llm-deployment/)  
> 135. Structured Output and Constrained Decoding for Production AI, [https\://zylos.ai/research/2026-04-11-structured-output-constrained-decoding-production-agents-2026/](https://zylos.ai/research/2026-04-11-structured-output-constrained-decoding-production-agents-2026/)  
> 136. Free AI Agent Courses Fall 2026: Stanford, CMU, MIT Compared, [https\://www\.heyuan110.com/posts/ai/2026-09-09-free-ai-agent-courses-fall-2026/](https://www.heyuan110.com/posts/ai/2026-09-09-free-ai-agent-courses-fall-2026/)  
> 137. Berkeley RDI \- YouTube, [https\://www\.youtube.com/@BerkeleyRDI/streams](https://www.youtube.com/@BerkeleyRDI/streams)  
> 138. Meta-Harness: End-to-End Optimization of Model Harnesses \- arXiv, [https\://arxiv.org/abs/2603.28052](https://arxiv.org/abs/2603.28052)  
> 139. [https\://rdi.berkeley.edu/agentic-ai/f25](https://rdi.berkeley.edu/agentic-ai/f25)  
> 140. The Interplay of Harness Design and Post-Training in LLM Agents, [https\://arxiv.org/html/2606.25447v1](https://arxiv.org/html/2606.25447v1)  
> 141. Stanford CS329A \| Self-Improving AI Agents, [https\://cs329a.stanford.edu/](https://cs329a.stanford.edu/)  
> 142. When the Agent Can't Reach the Phone: Inside τ²-Bench \| by Deeptij, [https\://medium.com/@deeptij2007/when-the-agent-cant-reach-the-phone-inside-%CF%84%C2%B2-bench-42120c7f8ce4](https://medium.com/@deeptij2007/when-the-agent-cant-reach-the-phone-inside-%CF%84%C2%B2-bench-42120c7f8ce4)  
> 143. Prefix Caching & RadixAttention: Prompt Cache Math \| MLQ.ai, [https\://mlq.ai/academy/llm-inference-and-serving-systems/prefix-caching-and-prompt-cache-economics/](https://mlq.ai/academy/llm-inference-and-serving-systems/prefix-caching-and-prompt-cache-economics/)  
> 144. Context Engineering for AI Agents and Where Memory Lives, [https\://aerospike.com/blog/context-engineering-ai-agents/](https://aerospike.com/blog/context-engineering-ai-agents/)  
> 145. Harness Engineering \| AI Engg \- AIEngg.dev, [https\://aiengg.dev/blog/harness-engineering](https://aiengg.dev/blog/harness-engineering)  
> 146. Effective Context Engineering for AI Agents \- DEV Community, [https\://dev.to/techstuff/effective-context-engineering-for-ai-agents-4n6b](https://dev.to/techstuff/effective-context-engineering-for-ai-agents-4n6b)  
> 147. An experiment to test the benefits of 'Code Execution with MCP, [https\://www\.reddit.com/r/ClaudeCode/comments/1qmv7ww/an\_experiment\_to\_test\_the\_benefits\_of\_code/](https://www.reddit.com/r/ClaudeCode/comments/1qmv7ww/an_experiment_to_test_the_benefits_of_code/)  
> 148. Why Stanford's CS336 Lecture 1 on Tokenization Still Matters in 2026, [https\://medium.com/@fahey\_james/building-language-models-from-scratch-why-stanfords-cs336-lecture-1-on-tokenization-still-matters-63b0a79fbc58](https://medium.com/@fahey_james/building-language-models-from-scratch-why-stanfords-cs336-lecture-1-on-tokenization-still-matters-63b0a79fbc58)  
> 149. How Structured Outputs and Constrained Decoding Work \| LDS, [https\://letsdatascience.com/blog/structured-outputs-making-llms-return-reliable-json](https://letsdatascience.com/blog/structured-outputs-making-llms-return-reliable-json)  
> 150. Harness Engineering: From AGENTS.md to Production \- Heym, [https\://heym.run/blog/harness-engineering](https://heym.run/blog/harness-engineering)  
> 151. Agent Engineering in 2026: The Harness Is the Product, [https\://markdown.engineering/blog/2026-04-12-agent-engineering-2026](https://markdown.engineering/blog/2026-04-12-agent-engineering-2026)  
> 152. Harness Engineering: What OpenAI and Anthropic Changed, [https\://www\.aibuilderclub.com/blog/harness-engineering-agent-production-guide](https://www.aibuilderclub.com/blog/harness-engineering-agent-production-guide)  
> 153. The Agent Engineering Trilogy — Curriculum, [https\://harnesscourse.com/](https://harnesscourse.com/)  
> 154. Agent Harness Design Patterns: The Infrastructure Layer ... \- Zylos, [https\://zylos.ai/research/2026-03-31-agent-harness-design-patterns/](https://zylos.ai/research/2026-03-31-agent-harness-design-patterns/)  
> 155. 【CS329Z Assignment 1】从零构建LLM Agent Harness（学习笔记, [https\://blog.csdn.net/m0\_37634594/article/details/171845381](https://blog.csdn.net/m0_37634594/article/details/171845381)  
> 156. The OpenHands Software Agent SDK: A Composable and ... \- arXiv, [https\://arxiv.org/pdf/2511.03690](https://arxiv.org/pdf/2511.03690)  
> 157. cmu-agents/assignment-1 \- GitHub, [https\://github.com/cmu-agents/assignment-1](https://github.com/cmu-agents/assignment-1)  
> 158. CMU AI Agents 2026: 3\. Long Context Modeling for Agents \- YouTube, [https\://www\.youtube.com/watch?v=AiwCCvFW1uE](https://www.youtube.com/watch?v=AiwCCvFW1uE)  
> 159. \[2503.13657\] Why Do Multi-Agent LLM Systems Fail? \- arXiv, [https\://arxiv.org/abs/2503.13657](https://arxiv.org/abs/2503.13657)  
> 160. Why Do Multi-Agent LLM Systems Fail? \- arXiv, [https\://arxiv.org/pdf/2503.13657v2?utm\_campaign=ai-tinkerers\_\_paperclub\_\_join-our-paper-club-with-uc-berkeley-on-why-do-multi-agent-llm-systems-fail\&utm\_content=link2\&utm\_medium=ai-tinkerers\&utm\_source=paperclub](https://arxiv.org/pdf/2503.13657v2?utm_campaign=ai-tinkerers__paperclub__join-our-paper-club-with-uc-berkeley-on-why-do-multi-agent-llm-systems-fail&utm_content=link2&utm_medium=ai-tinkerers&utm_source=paperclub)  
> 161. Effective context engineering for AI agents, Anthropic, 2025.09 \#3102, [https\://github.com/AkihikoWatanabe/paper\_notes/issues/3102](https://github.com/AkihikoWatanabe/paper_notes/issues/3102)  
> 162. 斯坦福Agent工程课开源：教你从零搭Agent \- 腾讯新闻, [https\://news.qq.com/rain/a/20261119A09OGE00](https://news.qq.com/rain/a/20261119A09OGE00)  
> 163. How to Evaluate AI Agents: Benchmark Design \| Stanford… · DS TV, [https\://www\.dutchstartup.ai/en/tv/how-to-evaluate-ai-agents-benchmark-design-stanford-cs329z-lecture-12-with-john](https://www.dutchstartup.ai/en/tv/how-to-evaluate-ai-agents-benchmark-design-stanford-cs329z-lecture-12-with-john)  
> 164. Anthropic published complete guide to agent evaluation : r/Verdent, [https\://www\.reddit.com/r/Verdent/comments/1qf37en/anthropic\_published\_complete\_guide\_to\_agent/](https://www.reddit.com/r/Verdent/comments/1qf37en/anthropic_published_complete_guide_to_agent/)  
> 165. Tau-Bench Explained: Tau2, Tau3, and Pass^k (2026) \| Cekura, [https\://www\.cekura.ai/blogs/tau-bench](https://www.cekura.ai/blogs/tau-bench)  
> 166. CMU AI Agents 2026: 1\. What are Agents and How Do They Work?, [https\://www\.youtube.com/watch?v=UwfjzyLnvMg](https://www.youtube.com/watch?v=UwfjzyLnvMg)  
> 167. Harness Engineering: A New Engineering Paradigm for the AI Agent, [https\://halo.xin/en/posts/general/harness-engineering/](https://halo.xin/en/posts/general/harness-engineering/)  
> 168. Harness Engineering: How Claude Code and Codex Became Long, [https\://daviddaniel.tech/research/papers/harness-engineering/](https://daviddaniel.tech/research/papers/harness-engineering/)  
> 169. Effective Context Engineering for AI Agents \- Fork My Brain, [https\://notes.nicolevanderhoeven.com/readwise/Articles/Effective+Context+Engineering+for+AI+Agents](https://notes.nicolevanderhoeven.com/readwise/Articles/Effective+Context+Engineering+for+AI+Agents)  
> 170. How we built our multi-agent research system \- Anthropic, [https\://www\.anthropic.com/research/multi-agent-research-system](https://www.anthropic.com/research/multi-agent-research-system)  
> 171. Building agents with the Claude Agent SDK, [https\://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk)
