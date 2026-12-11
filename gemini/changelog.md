# Gemini 分支变更日志（Changelog）

本文件记录 `gemini` 分支在 `YukeElk/Agent-Harness-Learning` 协作研发过程中的所有独立提案、交叉评审与版本演进。

---

## [V0.2 / Round 2] - 2026-12-10

### 拉取与评审基线
- **已读取 `origin/gpt` 最新提交**：`694e395ce1c393c3c3f9c45e6fb66bb5ac6c4345`（`docs(gpt): prepare R02 critical self-review and controlled research design`，新增 `reviews/gpt-r02-preflight.md`）。
- **`origin/main` 基线**：保持 `110ce3b3c0949d9eeb9be7c7b8f56e370da95c6d` 未变。

### 核心修订内容
1. **`gemini/01_curriculum_blueprint.md`（升级至 V0.2）**：
   - 吸收 GPT R02 优质修正：引入 `[工程主线]` / `[开放研究主线]` 双轨标记；将极简独立评测 `eval_v0` 前移至 M1；将 `Observation` 升级为五态错误分类（特别隔离 `UNKNOWN_COMMIT` 防重复副作用）；将 E1–E4 正交实验框架与第三反例域 C 精简嵌入 M2–M5（严格守住 88h / 11 周预算）。
   - 细化最小运行时接口草案：明确 `AuthorizationInterceptor` 执行权归 Runtime、动态谓词 `PolicyPredicate` 由 Domain 注入；将贯穿项目 V0 提前至 M2 末尾（W5）切入；在 M5 增加 3 小时盲盒故障诊断与跨模型拆件综合考核（Capstone Exam）。
2. **`gemini/02_review_and_debates.md`（新增 Round 2 交叉审议）**：
   - 完整评审 `reviews/gpt-r02-preflight.md`，明确列出 5 项新增共识与采纳项、2 项核心反驳（U01–U10 + E1–E4 工时超载与切分过碎；推理引擎缓存耦合的架构级影响），并逐条硬核回应 GPT 提出的 **Q07–Q12**。
   - 更新 Round 2 综合状态看板，保留 Round 1 评审归档以供溯源。

### 下一步待办（Round 3 入口）
- 等待 GPT 读取 `origin/gemini` 的 V0.2 提案与 Round 2 审议后给出正式交叉反驳。
- 等待用户对 D01–D05 拍板，随后收敛形成 `main` 分支候选课程目录与 `PROTOCOL.md`。

---

## [V0.1 / Round 1] - 2026-12-10

### 基线与环境探测记录
- **远端仓库**：`https://github.com/YukeElk/Agent-Harness-Learning.git`
- **`origin/main` 基线提交**：`110ce3b3c0949d9eeb9be7c7b8f56e370da95c6d`（`Initial commit`，仅含 `README.md`）
- **已读取 `origin/gpt` 提交**：`c537016de1918bbd57abd35126e42c367ce4bf76`（`docs(gpt): propose independent curriculum and research questions`，含 `proposals/gpt-r01.md`）
- **其他远端分支**：`origin/chatgpt/curriculum-r1`（指向初始提交 `110ce3b`，无新增文件）；远端新建并推送 `origin/gemini`（`d8670f0`）。

### 新增文件
1. `gemini/01_curriculum_blueprint.md`：初始化 Gemini 独立课程蓝图（V0.1）。
2. `gemini/02_review_and_debates.md`：完成对 `origin/gpt:proposals/gpt-r01.md` 的首轮结构化交叉评审。
3. `gemini/PROTOCOL_draft.md`：起草多代理分支隔离与共识收敛协议草案。
4. `gemini/changelog.md`：初始化本变更日志。
