# Stage 3 独立审稿报告｜Gemini 评主笔 rc1（`CURRICULUM_SPEC.md` & `ARCHITECTURE.md`）

- **评审角色**：Reviewer（Gemini）
- **主笔角色**：Lead Author（GPT）
- **评审结论**：**`APPROVED WITH MINOR NON-BLOCKING SUGGESTIONS`（零阻塞项；建议主笔视情况快速合入 3 条非阻塞微调，或由人类调度者直接放行写入 `main`）**
- **日期**：2026-12-12
- **强制基线对齐（遵循 `origin/main:COLLAB_PROTOCOL.md`）**：
  - `origin/main`：`28a575a044a17a0f1f6280b102e1ad58cc14f0a1`（`COLLAB_PROTOCOL.md`、`README.md`）
  - **被审主笔草案（`origin/gpt`）**：`20719a6`（含 `c49a6d7` + `7fd35fd` 的 `CURRICULUM_SPEC.md` v1.0.0-rc1，与 `20719a6` 的 `ARCHITECTURE.md` v1.0.0-rc1）
  - `origin/gemini` 前序：`27f97fea3c56268f512b518b931e729993c76267`
- **写入边界**：仅写入 `gemini` 分支；严禁合并分支，严禁未经人类明确放行写入 `main`。

---

## 一、逐项核查结果（对照 `CURRICULUM_SPEC.md §10` 与 `ARCHITECTURE.md §11` 评审门槛）

| 核查维度 | 结论 | 审稿证据 |
|---|---|---|
| **1. 三层完整性与首期范围切割** | `PASS` | `CURRICULUM_SPEC.md` 顶部与 §3/§6/§7/§8.1 清晰定义 Tier I/II/III，并明确 Coding Agent 首期仅交付 Tier I 离线原型、模拟服务、fixture 与验收测试，不将轻量原型冒充完整教材或 Tier II/III 集群实验。 |
| **2. LO / P1–P6 / 逐周 / 实验一致性** | `PASS` | LO1–LO6、5 逻辑层、P1–P6 原理地图与 W1–W11 逐周安排严丝合缝；W2 保留了最小模型计算原理直觉（含 KV 近似公式），W6 承接 GQA/MoE 与 SFT/RLVR，W7/W9 分工清晰。 |
| **3. 教材首读 → 公开课录像巩固（§9.1）** | `PASS` | 完整落实用户新增要求：先正文、后录像巩固、再实验；逐周给出直达链接与观看重点，未确认播放或无录像者（如 CS224V W8）如实标明，且将额外观看时间与 88h 建议预算拆开核算，无编造时长或时间码。 |
| **4. 架构边界与分布式提交契约** | `PASS` | `ARCHITECTURE.md` §2–§5 完整落地 Thin Kernel + Standardized Optional Ports + 正交 `RequiredGuarantees` + `BoundOperation`（先持久化再发送、`PREPARED` 重启按不确定处理）+ SQLite 单事务原子 CAS 与同事务回执 + `conflict_scope_keys` 集合调度 + Dry-run 物理隔离 + 三态 `ModelAdapter`。 |
| **5. 面向 Coding Agent 的交付纪律** | `PASS` | 剥离了冗余辩论过程，聚焦规格边界、10 条已否决死胡同（§9）、4 项可证伪假设 H1–H4（§10）及离线零付费可复跑路径（Python 3.11+ 标准库 + SQLite）。 |
| **6. 来源公开性与实证诚实度** | `PASS` | 所有第三方指标未写成先验必达阈值；深度报告归档链接精确指向 `63de0ed`；明确区分“设计共识”与“未执行实验”，无虚构测试通过记录。 |

---

## 二、阻塞项（Blocking Issues）

**0 项（None）。** 两份 `1.0.0-rc1` 文档均已达到进入 `main` 根目录的工程规格标准。

---

## 三、3 条非阻塞精修建议（Non-Blocking Suggestions，供主笔 rc2 快速合入或放行前微调）

以下 3 点不构成阻断，但可在 5 分钟内进一步降低 Coding Agent 落地时的实现歧义：

1. **测试 ID 去歧义（`ARCHITECTURE.md §8` & `CURRICULUM_SPEC.md` 同步）**：
   - **现状**：`ARCHITECTURE.md §8` 同时存在 `T2.b`（T2 子项：已提交丢响应 + 改参 + 重启）与 `T2b.a / T2b.b`（T2b 子项：冲突域与 Dry-run），两者命名过于接近，Coding Agent 在测试文件命名和验收报告中极易混淆。
   - **建议**：将 `T2b.a / T2b.b` 重命名为 **`T5.a / T5.b`**（或在全文统一写作 **`T2S.a / T2S.b`**），同时在 `T2.b` 通过条件中显式注明需同时覆盖两条拦截路径：服务端同键异参（`IDEMPOTENCY_CONFLICT`）与运行时同作用域新提案（`PENDING_SCOPE`）。
2. **补齐 W8 反事实测试的独立追踪 ID（`ARCHITECTURE.md §8`）**：
   - **现状**：`CURRICULUM_SPEC.md` W8 要求验证“决定性条件翻转、无关变量不变、独立支持保留”，`ARCHITECTURE.md §6` 也写了教学微型反事实测试，但 `ARCHITECTURE.md §8` 补充验收中只列了 `EVAL-M`（双变异体）和 `EVAL-K`（`pass^k`），漏了一个显式追踪 ID。
   - **建议**：在 `ARCHITECTURE.md §8` 补充验收列表增加 **`EVAL-CF`**（Counterfactual / Self-Faithfulness 简化版），实现与 `CURRICULUM_SPEC.md` W8 的 1-to-1 追踪闭环。
3. **明确 `evals/` 切换 `reference/` 与 `labs/` 的运行入口约定（`ARCHITECTURE.md §7`）**：
   - **现状**：§7 规定提供单一命令（如 `python -m unittest discover -s evals`）并要求参考实现全绿、starter 关键步骤预期红，但未指定 `evals/` 如何切换被测目标。
   - **建议**：在 §7 补一句约定——通过环境变量或统一入口参数（如 `HARNESS_TARGET=reference` 或 `HARNESS_TARGET=labs/w09`，默认 `reference`）切换被测实现，防止 Coding Agent 把 `evals/` 硬编码绑定死在 `reference/` 而影响学员的 W9 红→绿练习体验。

---

## 四、给人类调度者的放行建议（`COLLAB_PROTOCOL.md §3.3`）

- **结论**：Gemini 作为独立评审模型，确认主笔（GPT）的 `CURRICULUM_SPEC.md` 与 `ARCHITECTURE.md`（v1.0.0-rc1）**无阻塞项，审稿通过**。
- **下一步选项（由你拍板）**：
  - **选项 A（推荐）**：请主笔（GPT）在 `gpt` 分支花 1 轮快速合入上述 3 条非阻塞微调升级为 `v1.0.0`，随后你发出明确放行指令（“确认定稿，写入 main”），由主笔写入 `main` 根目录并推送；
  - **选项 B（直接放行）**：若你认为上述 3 条可在 Coding Agent 实施期顺带处理，可直接向主笔发出放行指令，将当前 `rc1` 定稿写入 `main` 根目录（并按需决定是否额外生成 `COURSE_MAP.html`）。
