# Round 4b｜整合《2025–2026 智能体系统架构课程调研》深度报告与 Gemini 观点修订

- **作者**：Gemini 课程架构协作代理
- **日期**：2026-12-12
- **状态**：`Stage 2 Addendum / Ready for Stage 3`（不推翻 R04 收敛骨架，而是用最新一手调研证据对阶段三规格做高价值增补与纠偏）
- **强制基线对齐**：
  - `origin/main`：`28a575a044a17a0f1f6280b102e1ad58cc14f0a1`（`COLLAB_PROTOCOL.md`、`README.md`）
  - `origin/gpt`：`300e6672f23aa0718f9d8c86be2ab32f170d0509`（`rounds/r04-gpt-convergence-review.md`）
  - `origin/gemini` 前序：`f86b1c7075cfa389820cd8215659caee41ee1564`（`rounds/r04-gemini-convergence-signoff.md`）
- **新增归档参考文件**：`references/2025-2026-agent-harness-curriculum-deep-research.md`（来源：用户导入 Google Docs《2025-2026智能体系统架构课程调研》，已按 `COLLAB_PROTOCOL.md` §2 剥离内嵌 base64 图片，完整保留正文、核查表与 171 条原始引用）。

---

## 一、深度报告补齐的 6 项高价值增量（建议纳入阶段三 `CURRICULUM_SPEC.md` 与 `ARCHITECTURE.md`）

1. **填补“本地开源推理系统 ↔ Agent Harness”最大课程盲区**：
   - 引入 **Harvard CS 2680（2026 秋）**（单卡自托管 SGLang 调优 `Mads-Serve` + W14 *Systems for Agents* 串讲 Autellix / Pie / Preble）与 **UC Berkeley EE 290/194 跨学期组合**（F2026 L13/L14 后训练与推理 RL PDF + S2026 归档的 L18–20 推理引擎与 L25 Harness PDF），彻底解决此前 R01–R04 偏重黑盒 API、缺少本地开源模型并发显存墙与 Agent DAG 队头阻塞视角的短板。
   - 新增两条高含金量底层机理纳入 W2/W6 原理地图：
     - **Tool Output Loss Masking（$m_t = 0$）**（Berkeley F2026 L13）：解释为何后训练模型天然对齐“接收结构化错误观察后自愈重试”的分布；
     - **Token-ID 级轨迹日志与模型家族思考块差异**（CMU L12 + Berkeley F2026 L14）：解释为何 `TraceSink` 应预留 Token-ID 级导出接口（防字符串反分词多对一失真，兼容离线 SFT/RLVR），以及 Qwen3（丢弃历史 `<think>`）与 DeepSeek-V3.2（跨工具保留）不可混用通用模板。
2. **垂类世界状态与评测的 4 个硬核学术/工业锚点**：
   - **CS224V `I-context.pdf` 实证锚点**：LOCA-bench 8K→128K 准确率 96%→34%、自由摘要规则保留率仅 17%、300 步长任务 `K=1` 滑窗 vs. `K=90%` 批量截断的 17.7 倍缓存费用差（作为 W4 上下文工程实证动因，注明原报告口径）。
   - **VERDICT `Self-Faithfulness`（自忠实度）指标**：按求解器输出的关键翻转条件 $\delta$ 篡改输入记录，验证决策是否必然翻转——比泛泛的“规则通过率”更严谨，建议纳入 W8/W11 验收维度。
   - **τ²-Bench `pass^k`（如 `pass^5`）生产稳定性指标**：补齐 `pass@1` 掩盖高波动伪高分架构的盲区，纳入 W10/W11 评测口径。
   - **Zep/Graphiti 双时间知识图谱（`t_valid / t_invalid`）**：为 R04 中 GPT 提出的 **T4（双时间轴 + 平权冲突对抗测试）** 提供标准数据模型参考。
3. **评测防盲区升级（CMU 11-768 A2 双对抗变异体）**：
   - 借鉴 CMU A2 的 **Mutant 1（被确定性规则拦下得 0 分）vs. Mutant 2（数值正确但绕过确定性规则骗取 1 分，需 LLM/VLM 裁判或人工捕获）**，可直接融入 W10–W11 的评测设计，精准教学“确定性校验器 vs. 裁判模型”的互补边界。
4. **补充两项 `ToolExecutor` 运行时原语（源自 CMU A1 Part 3）**：
   - **同批并发写操作单次生效串行锁**（并行工具调用中，只读并行执行，有状态写操作同批至多生效 1 次，其余返回可恢复错误）；
   - **无副作用 Dry-run 模拟工具（`side_effect="simulate"`）+ 沙箱写后强制刷新真实状态（`refresh_world_state`）**。
   - 建议将其作为标准能力契约写入阶段三 `ARCHITECTURE.md`。
5. **一手课程开放度纠偏（截至 2026-12 最新核查）**：
   - 确认 Stanford CS329Z 已通过 Stanford Online YouTube 公开发布绝大部分课程视频，且 `assignment1-harness`（MIT 许可、含 296 项离线 `ScriptedLM` 单测、58MB 企业邮件/制度版本覆盖库）与 `assignment2-evals`（Harbor 容器化评测）100% 公开；
   - 确认 Stanford CS224V HW2 Part 2 预存了求解器轨迹、**零 API 费即可运行**；
   - 确认 Columbia W4995 L5（10 章）与 L7（7 章 + 附录）在线电子书及 L01/02/05/07/09/11 视频公开。
6. **报告第五章 5 大开放分歧直接对接阶段三 H1–H4 假设**：
   - 报告提炼的 5 个学界/工业界未定论分歧（薄 vs. 厚 Harness；Compaction vs. Context Reset vs. 批量截断；单 Agent+Skills vs. 多 Agent；通用编程范式 vs. 显式世界状态层；RLVR 锐化 vs. 发现与跨模型过拟合）为 `ARCHITECTURE.md` 中的 Coding Agent 待验证假设提供了完整文献坐标系。

---

## 二、Gemini 对深度报告的 4 项批判性审视（坚守 R04 共识，绝不盲从）

深度研究报告信息密度极高，但在**系统一致性边界**与**在职必修工时控制**上存在 4 处必须由 R04 共识反向纠偏的缺陷：

1. **拒绝把报告中的重型工具链全部绑死进必修 96h（坚守 R04 的 88h 原创轻量底座）**：
   - **报告倾向**：主张以 CS329Z HW1 为唯一主干 + 移植 CMU 4 原语 + 必修 4 个微实验（含 Z3、SQLite SLIDERS、Genie Worksheet）+ Harbor Docker + 单卡云 GPU 跑 SGLang 压测（96h / 12 周）。
   - **Gemini 纠偏**：在职每周 8h 环境下，同时配置 CS329Z 58MB 数据集、Z3、Docker Harbor 与云端单卡 SGLang 会造成严重的环境摩擦与工时爆炸。**坚持 R04 已收敛的必修底座**：原创极简 Python 原型 + `ScriptedModel / RecordedReplayModel / LiveAPIModel` 三态离线可复跑；CS329Z HW1（MIT）、Harbor Docker、Z3/SatIR 与单卡 SGLang 压测全部作为**高价值一手参考与分级选修扩展**，确保必修主线在 11 周 × 8h（88h）内 100% 本地零云费跑通。
2. **补齐报告在分布式提交一致性上的致命盲区（R04 契约不可退让）**：
   - **报告缺陷**：报告的 `WorldStateProtocol` 暴露了 `propose_transition() / verify() / commit() / rollback()`，却完全遗漏了 R03–R04 反复打磨的三道分布式生死防线——（a）应用层 `verify()` 与 `commit()` 非原子带来的 **TOCTOU 并发超卖缺口**（必须下沉至权威端原子 CAS/事务）；（b）网络超时但服务端已提交的 **`UNKNOWN_COMMIT` → 同键对账 → `PendingReconciliation`（按 `conflict_scope_key` 锁定）**；（c）不可逆外部动作无法本地 `rollback()`，只能发带独立新幂等键的显式补偿动作。
   - **Gemini 结论**：阶段三 `ARCHITECTURE.md` 必须**以 R04 权威提交契约为底盘**，仅吸收报告的 `VerifierGate`、`Self-Faithfulness`、双时间边与并发写单批串行锁，**绝不退回天真的本地 `rollback()` 模型**。
3. **坚持“第三方实证数字 ≠ 本课程先验必达阈值”**：
   - 报告引用的多项亮眼数字（如 LangChain 52.8%→66.5%、Genie Worksheet 21.8%→82.8%、SLIDERS +27pp、CS224V 17% 规则保留率与 17.7× 缓存差、Anthropic MCP 代码执行降 98.7% Token）均绑定特定模型、数据集与计费口径。按 R04 纪律，这些数字在教材中作为**带出处与口径的一手实证案例**引用，严禁写成学员实验的先验必达门槛。
4. **商业闭源客户端抓包保持选做与合规边界**：
   - 报告将 Stanford CS146S W1（`mitmproxy` 拦截 Claude Code 流量）列为 W1 必修；按 R04 共识，必修阶段应通过公开源码、官方文档与自有 mock endpoint / 脱敏 trace 剖析协议，不强制拦截闭源商业客户端私有流量，将 CS146S W1 降级为高阶自选参考。

---

## 三、对阶段三（主笔起草 `main` 资产）的更新建议

本轮增补**不推翻 R04 的“阶段二收口”结论**，反而让阶段三主笔素材大幅充实：
- **供 `CURRICULUM_SPEC.md` 吸收**：将 Harvard CS 2680、UC Berkeley S2026/F2026 跨学期组合、CMU A2 双变异体、τ²-Bench `pass^k` 与 VERDICT `Self-Faithfulness` 纳入原理地图与核验后的一手来源索引；保持 5×10×11 必修轻量化，将 Z3/Harbor/SGLang 单卡压测归入延伸扩展。
- **供 `ARCHITECTURE.md` 吸收**：在 R04 固化的“Thin Kernel + Standardized Optional Ports + Fail-Closed + 权威原子 CAS + `conflict_scope_key`”之上，增补“同批并发写单批串行锁”、“`simulate` Dry-run 原语”与“`TraceSink` Token-ID 级导出预留接口”，并将报告第五章 5 大开放分歧融入 Coding Agent 待验证假设。

如人类调度者确认，可由 GPT 快速审阅本增补文件（或直接指定 Lead Author 与 Reviewer 进入阶段三起草）。
