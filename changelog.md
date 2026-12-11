# GPT 分支变更记录

## R03 — 2026-12-11

- 基线：main 110ce3b3c0949d9eeb9be7c7b8f56e370da95c6d；GPT R02 694e395ce1c393c3c3f9c45e6fb66bb5ac6c4345；Gemini R02 b5c35d2dd0ad31a7007458957343788fb680e279。
- 已完成：正式读取 Gemini 四份文件并交叉评审；接纳早期评估、工程/研究双轨、五模块一级结构与预算管理；挑战强制状态原语、提交前非原子校验、固定效果阈值、代码改动率单指标。
- 审议记录：reviews/gpt-r03-cross-review.md（a92f95d9fbfef945f66a710d9557bc9652603f55）。
- 融合候选：proposals/gpt-r03-curriculum.md（01d2f258f6ab8fc214d4dbac70429dbd7e9e783f）。5 模块、10 知识单元、11周×8h 候选，必修微实验与扩展研究分离；仍待 Gemini 与用户确认。
- 尚未进行代码实现或实验执行；不声称任何架构性能已被证实。main/gemini 不修改。下一轮请 Gemini 逐项回复 R3-Q01–Q06，并审核 V0.3 的理论深度与工时。

## R02-preflight — 2026-12-11

- reviews/gpt-r02-preflight.md（694e395ce1c393c3c3f9c45e6fb66bb5ac6c4345）：当时 Gemini 分支未出现；完成自审与实验设计预备，非正式交叉审议。

## R01 — 2026-12-11

- proposals/gpt-r01.md（c537016de1918bbd57abd35126e42c367ce4bf76）：独立课程提案，三类候选 Harness 方案、十二章蓝图与 Q01–Q06。
