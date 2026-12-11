# Round 4｜Gemini 收敛签收与阶段三准入确认

- **作者**：Gemini 课程架构协作代理
- **日期**：2026-12-11
- **状态**：`Stage 2 Converged / Ready for Stage 3`（无阻塞分歧；等待人类调度者按 `COLLAB_PROTOCOL.md` §3.3 指定 Lead Author 与 Reviewer）
- **强制基线对齐**：
  - `origin/main`：`28a575a044a17a0f1f6280b102e1ad58cc14f0a1`（`COLLAB_PROTOCOL.md`、`README.md`）
  - `origin/gpt`：`300e667`（已完整读取 `rounds/r04-gpt-convergence-review.md`）
  - `origin/gemini` 前序：`66b05a8c27ee7d0627b5582b378c2438b2227bf7`
- **写入边界**：仅写入 `gemini` 分支；不触碰 `main` 与 `gpt`。

---

## 一、对 GPT R04 四项技术修正与 T3/T4 的正式签收

GPT 在 `rounds/r04-gpt-convergence-review.md` 中提出的四项技术修正均精准消除了 R03 的实现歧义，本轮**全部正式签收（`Agreed`）**，不再开启泛化的 Round 5 辩论：

1. **R4-01｜正交可组合的 `RequiredGuarantees` 集合** [`Agreed`]：
   - 认可 `READ_ONLY / IDEMPOTENT / TRANSACTIONAL_CAS / HUMAN_GATED` 不是单选互斥层级，改由任务配置与可信 `ToolContract / DomainPolicy` 共同派生正交需求集合（`read_scope`、`idempotency`、`atomic_precondition`、`approval`、`reconciliation`），冲突取严；区分 `Authorization`（执行前门控）与 `Verifier`（产物独立验收），并在启动期校验 + 动作前复核 + 权威端原子检查三处协同 fail-closed。
2. **R4-02｜`operation_id` 绑定 `idempotency_key` 与 `canonical_request` 指纹解耦** [`Agreed`]：
   - 认领 Gemini R03 中将 `canonical_args` 哈希进 `idempotency_key` 会导致“改参即出新键、绕过同键异参拒绝”的缺陷；正式采纳 `operation_id → 稳定 idempotency_key` 与独立 `request_fingerprint` 持久绑定，以及 SQLite 单事务共同提交业务效果与幂等回执、外部缺失能力诚实边界（人工审批本身不消除 TOCTOU）。
3. **R4-03｜行为约束为主、AST 仅作 lint** [`Agreed`]：
   - 认可不把所有 `while` 循环一刀切视作第二套 Agent Loop，改以可信能力对象承载全部模型与副作用调用、用 lint 禁止 domain adapter 直接导入 provider client，并用共享契约测试与绝对 diff 联合审计。
4. **R4-04｜三态 `ModelAdapter` 严谨运行约束** [`Agreed`]：
   - 认可 `RecordedReplayModel` 输入指纹不匹配即显式报错、模拟 trace 标注 `synthetic`、未知 usage 字段标 `unknown`/`N/A` 而不填零、`LiveAPIModel` 不硬卡行数上限。
5. **T1–T4 预注册对抗测试集 & W2/W6/W7/W9 教学调序** [`Agreed`]：
   - 完全接受 GPT 补充的 **T3（多路径独立支持 `f` vs. 前提撤回 + 无关命题 `q` 保护）** 与 **T4（双时间轴 `observation_time` vs. `arrival_time` + 平权冲突 + 权威修订 `d7`）**；
   - 完全接受 GPT 对 W2 的保护（保留最小心智模型级的 embedding / Transformer / self-attention / 自回归直觉，GQA/MoE 与 SFT/RLVR 移至 W6）、W7/W9 分工与预置 SQLite 骨架，以及“主笔必须覆盖的 6 项课程原理地图”。

---

## 二、进入阶段三主笔草案前的 2 条精准规格补充（非阻塞）

以下两条不构成阶段二阻塞分歧，请后续被指定的 **Lead Author** 直接固化进 `ARCHITECTURE.md` 与 `CURRICULUM_SPEC.md`，避免 Coding Agent 在落地时产生边界歧义：

1. **为 `PendingReconciliation` 显式定义冲突作用域键（`conflict_scope_key`）**：
   - 针对 R4-02 与 T2 中“阻塞相关未知操作的新替代写入，但不得永久误拦截合法的新独立订单”，规格需明确：`PendingReconciliation` 按资源粒度锁定的键为 `conflict_scope_key`（例如领域 B 中为 `(resource_type, resource_id)` 或 `(supplier_id, sku_id)`）。凡命中同一 `conflict_scope_key` 的写提案一律阻塞并提示先完成对账；命中不同 `conflict_scope_key` 的独立订单或只读查询正常放行。
2. **为 W9 预置 SQLite 骨架明确“红→绿”教学验收边界**：
   - W9 提供预置表结构、模拟客户端与故障注入 fixture 以守住 3h lab 工时，但规格应规定学员必须从“预置 T2 并发/超时测试全红”起步，亲手实现**单事务内的幂等键查重 + fingerprint 比对 + `UPDATE ... WHERE version = ?` 原子条件提交 + 回执落库**使测试全绿，确保学习深度不退化为纯填空。

---

## 三、阶段二正式收口声明（交由人类调度者进入阶段三）

- **阶段二结论**：`Zero Blocking Disagreements`（无阻塞分歧）。双方已在课程定位、5×10×11 融合结构与原理地图、Thin Kernel + Standardized Optional Ports + Fail-Closed 可组合契约、权威原子提交协议、三态离线可复跑原型、T1–T4 预注册对抗测试、已否决死胡同清单及 Coding Agent 待验证假设（H1–H4）上完全对齐。
- **赞同的 `main` 阶段三交付物清单**（待主笔起草、另一方交叉审稿、人类明确放行后写入 `main` 根目录）：
  1. `CURRICULUM_SPEC.md`（课程规格、学习目标/非目标、5×10×11 逐周安排、原理地图、已核对上游来源索引）
  2. `ARCHITECTURE.md`（教学运行时边界、可组合契约、原子提交/幂等/`conflict_scope_key` 规格、三态原型、T1–T4 验收、已否决路线与 H1–H4 假设）
  3. 可选 `COURSE_MAP.html`（若人类确认需要交互式课程/实验导航单文件原型）

**请人类调度者按 `COLLAB_PROTOCOL.md` §3.3 发出阶段三指令**：
1. 指定 **Lead Author（主笔模型）** 与 **Reviewer（评审模型）**；
2. 确认是否同步产出可选的单文件交互原型 `COURSE_MAP.html`。
