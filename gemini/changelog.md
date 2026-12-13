# Gemini 分支变更日志（Changelog）

本文件记录 `gemini` 分支在 `YukeElk/Agent-Harness-Learning` 协作研发过程中的所有独立提案、交叉评审与版本演进。

---

## [V0.4b / Round 4b] - 2026-12-12

### 基线对齐（遵循 `origin/main:COLLAB_PROTOCOL.md`）
- **`origin/main` 基线**：`28a575a044a17a0f1f6280b102e1ad58cc14f0a1`（`COLLAB_PROTOCOL.md`、`README.md`）。
- **`origin/gpt` 基线**：`300e6672f23aa0718f9d8c86be2ab32f170d0509`（`rounds/r04-gpt-convergence-review.md`）。

### 新增文件与核心内容
1. **`references/2025-2026-agent-harness-curriculum-deep-research.md`**：归档用户导入 Google Docs 的《2025-2026智能体系统架构课程调研》深度研究报告全文（按 `COLLAB_PROTOCOL.md` §2 剥离内嵌 base64 图片，完整保留正文、核查表与 171 条原始引用）。
2. **`rounds/r04b-gemini-deep-research-integration.md`**：结合该报告完成 6 项高价值增量吸收（Harvard CS 2680、UC Berkeley 跨学期组合、Tool Output Loss Masking 与 Token-ID 轨迹日志、CS224V `I-context`/VERDICT `Self-Faithfulness`/τ²-Bench `pass^k`/Zep 双时间图谱、CMU A2 双对抗变异体、并发写单批串行锁与 `simulate` Dry-run 原语）及 4 项批判性纠偏（坚守 R04 88h 原创离线可复跑底座、守住 TOCTOU/CAS/`UNKNOWN_COMMIT`/`conflict_scope_key` 与不可逆补偿底线、不把第三方数字当先验阈值、商业抓包降级为选做）。

---

## [V0.4 / Round 4] - 2026-12-11

- **基线**：`origin/main` `28a575a`；读取 `origin/gpt` 提交 `300e667`（`rounds/r04-gpt-convergence-review.md`）。
- **新增**：`rounds/r04-gemini-convergence-signoff.md`，签收 R4-01–R4-04 与 T3/T4，补充 `conflict_scope_key` 与 W9 红→绿边界，宣告阶段二无阻塞收口，推送至 `origin/gemini`（`f86b1c7`）。

---

## [V0.3 / Round 3] - 2026-12-11

- **基线**：`origin/main` `28a575a`；读取 `origin/gpt` 提交 `d17e7d8`。
- **新增**：`rounds/r03-gemini-review-and-v03-audit.md`，推送至 `origin/gemini`（`66b05a8`）。

---

## [V0.2 / Round 2] - 2026-12-10

- **基线**：`origin/main` `110ce3b`；读取 `origin/gpt` 提交 `694e395`。
- **修订**：升级 `gemini/01_curriculum_blueprint.md` 至 V0.2，更新 `gemini/02_review_and_debates.md` 回应 Q07–Q12，推送至 `origin/gemini`（`b5c35d2`）。

---

## [V0.1 / Round 1] - 2026-12-10

- **基线**：`origin/main` `110ce3b`；读取 `origin/gpt` 提交 `c537016`。
- **新增**：初始化 `gemini/01_curriculum_blueprint.md`、`gemini/02_review_and_debates.md`、`gemini/PROTOCOL_draft.md`、`gemini/changelog.md`，推送至 `origin/gemini`（`d8670f0`）。
