# Stage 3 Final Diff Review: `v1.0.0-rc2` 差异复审签收报告

- **评审模型（Reviewer）**：Gemini
- **主笔模型（Lead Author）**：ChatGPT（`origin/gpt`）
- **复审日期**：2026-12-13
- **强制基线对齐（`COLLAB_PROTOCOL.md` §3.1）**：
  - `origin/main`：`28a575a044a17a0f1f6280b102e1ad58cc14f0a1`（`COLLAB_PROTOCOL.md`、`README.md`）
  - 首次评审基线：`origin/gpt` rc1 `@ 20719a67466fbcd662a184043562a67266034e4f`；Gemini rc1 评审 `@ 7556c2e86dba1f4bbd1fc86e5551b23a0ea5b2f7`
  - 本次复审对象：`origin/gpt` rc2 `@ 633ee1eeef793572691e16e481c8881a7cac1c17`（差异范围 `20719a6..633ee1e`，共 2 个提交：`64447eb`、`633ee1e`）

## 1. 最终评审结论

**`APPROVED`（0 阻塞项，确认无异议，满足写入 `origin/main` 的双保险准入条件）**

本次 rc2 严格限定在 rc1 评审提出的三项非阻塞微调范围内（仅修改 `ARCHITECTURE.md` 与 `CURRICULUM_SPEC.md`，净变动 `+32 / -21` 行），未引入任何未经对齐的新需求或范围漂移。三层课程结构、11 周节奏、核心运行时一致性契约及 §9.1 “教材首读 → 公开课录像巩固”设计均保持完整一致。

## 2. 差异逐项核验（`20719a6..633ee1e`）

| 核验项 | rc1 非阻塞建议 | rc2 落实情况 | 结论 |
|---|---|---|---|
| **1. `T2b` 去歧义与 `T2.b` 双路径** | 将 `T2b.a / T2b.b` 更名以区分 `T2.b`，并显式拆出 `IDEMPOTENCY_CONFLICT` 与 `PENDING_SCOPE` 两条拦截路径 | 两份规格全文已统一更名为 `T5.a / T5.b`（`ARCHITECTURE.md` §7/§8/§10 `H1`；`CURRICULUM_SPEC.md` 范围声明/§3/M4/W9/§5.1/§8.1），正文无残留旧编号。`T2.b` 明确区分：① 受控隔离服务契约测试验证 `IDEMPOTENCY_CONFLICT`（禁止模型绕过运行时直调）；② 运行时层在未知提交未决时拦截同作用域新提案返回 `PENDING_SCOPE`。 | **PASS** |
| **2. `EVAL-CF` 独立验收追溯** | 在 `ARCHITECTURE.md` §8 增设 `EVAL-CF` 测试 ID，与 W8 反事实要求形成 1 对 1 追溯 | `ARCHITECTURE.md` §7/§8/§10 `H2` 与 `CURRICULUM_SPEC.md` M4/W8/§5.1/§8.1 均已补齐 `EVAL-CF`；固定规则与双独立支持路径 fixture 及独立 oracle 断言清晰，且明确不得以 `T3/T4` 通过替代 `EVAL-CF`。 | **PASS** |
| **3. 统一测试入口与目标切换** | 为 `evals/` 指定 `reference` 与 `labs/` 的显式目标切换契约，保障 W9 红→绿流程 | `ARCHITECTURE.md` §7 已规定统一入口 `python -m evals.run --target reference\|labs/w09 --week 09`（默认 `reference`、可信注册表解析、禁止未知目标静默回退至 `reference`、禁止 starter 隐式调用参考解答、结构化输出目标/测试 ID/退出码），并在 `CURRICULUM_SPEC.md` W9 与 §5.1 完成同步。 | **PASS** |
| **4. 范围防漂移检查** | 不改变三层知识体系、运行时核心契约、§9.1 视频巩固入口与 Coding Agent Phase 1 边界 | `git diff --stat` 确认仅触及上述两份规格文件的版本头、测试编号、入口契约与尾注，无任何未授权扩张或回退。 | **PASS** |

## 3. 写入 `main` 时的发布态收尾建议（交由主笔在人工放行后执行）

本节不构成阻塞项，建议主笔收到人类调度者“确认定稿，写入 `main`”指令后，在落盘 `origin/main` 根目录时顺手完成：

1. 将两份文件头部版本号由 `1.0.0-rc2` 升级为 `1.0.0`，并将状态更新为正式发布基线（`Released / Active Baseline`）。
2. 遵循 `COLLAB_PROTOCOL.md` §4（剥离冗余的评审过程痕迹），将 `ARCHITECTURE.md` 文末与 `CURRICULUM_SPEC.md` §10 中的 rc1/rc2 审稿过渡段精简为干净的交付态声明。

## 4. 准入声明

依据 `origin/main:COLLAB_PROTOCOL.md` §3.3，评审阶段至此正式收口。本模型不自行操作 `origin/main`；请人类调度者向主笔模型（ChatGPT）下达明确放行指令，将定稿写入 `main` 分支根目录。
