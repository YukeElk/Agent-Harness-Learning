# General Agent Harness
# 首期教学运行时技术架构规格（ARCHITECTURE）

- 版本：1.0.0-rc2
- 状态：Lead Author revision rc2 / Pending final review（rc1 独立评审无阻塞；已落实三项非阻塞建议，未发布、未实施）
- 日期：2026-12-13
- 主笔：GPT；评审：Gemini；最终裁决：人类调度者。
- 正式基线：main @ 28a575a044a17a0f1f6280b102e1ad58cc14f0a1；遵循 main/COLLAB_PROTOCOL.md。
- 设计基线：GPT R05 @ 606551050f7fbb930807ce11177fad73e241b6ff；Gemini R05 @ 27f97fea3c56268f512b518b931e729993c76267。
- 首次独立评审基线：rc1 @ 20719a67466fbcd662a184043562a67266034e4f；Gemini review @ 7556c2e86dba1f4bbd1fc86e5551b23a0ea5b2f7（APPROVED WITH MINOR NON-BLOCKING SUGGESTIONS）。本 rc2 已落实三项微调，等待对新版本的确认及人类明确放行。
- 配套规格：[CURRICULUM_SPEC.md](CURRICULUM_SPEC.md)，含用户新增的“中文教材首读→对应公开课录像巩固”要求。
- 约束词：MUST 为首期实现/验收必须；SHOULD 为建议，偏离须记录理由；MAY 为扩展。规范是教学原型的约束，不是生产系统的认证或已实证研究结论。

## 1. 范围、非目标和系统边界

本规格仅指导 Tier I 的原创教学原型、实验骨架、合成数据及独立测试。Tier II/III 的复杂推理服务、真实多模型大样本实验、形式化求解器、大型知识图谱与科研复现另设实施任务。完整中文教材及逐章公开录像导航以课程规格为准；本文件不要求 Coding Agent 一次生成全部教材。

首期 MUST 在普通电脑通过 Python 标准库与 SQLite 实现默认离线运行；建议 Python 3.11+，Windows/Linux/macOS 可复跑。固定 fixture 无需网络/API key/GPU/Docker。可选真实模型适配需明确启用、独立预算和只接入模拟工具；无真实生产凭证、任意 shell/代码执行、实际采购或金融动作。教学工具使用注册的受控 Python 函数，不把普通进程或 SQLite 当作不可信代码沙箱。插件为可信开发者代码；若将来加载第三方不可信插件，应另建进程隔离/OS sandbox 与权限机制，不声称 Python 接口本身构成安全隔离。

五逻辑层：
- Model Architecture & Post-Training：模型生成和行为，不提供业务权威事实/授权。
- Inference & Serving Systems：模型服务、协议、资源与可观测统计；不是本项目自研推理引擎。
- General Harness：有限执行、任务生命周期、可信能力契约、模型/工具调用、轨迹与可选机制。
- Domain Harness：领域语义、规则、证据、资源依赖与独立验收。
- Application & Environment：用户目标、档案、权威 SQLite 模拟服务。外部真实效果以权威服务的提交事实为准。

参考逻辑结构（不强制物理微服务）：

```mermaid
flowchart TD
  U[Trusted TaskSpec] --> K[Thin Kernel]
  K --> M[ModelAdapter]
  M --> L[Scripted / Replay / optional Live]
  K --> C[ContextBuilder]
  K --> T[Trusted Tool Executor]
  K --> R[TraceSink / budget ledger]
  D[Domain Adapter: rules / evidence / tools] --> T
  D --> C
  D --> V[Independent Verifier]
  T --> G[Authorization / guarantee checks]
  G --> S[Authoritative SQLite service]
  G --> Q[Read-only document service]
  S --> K
  Q --> K
  K --> V
```

环境的状态、Harness 的控制状态、模型上下文、证据主张、最终产物须在类型/数据文件中可区分。任何日志、模型文字、摘要或本地快照都不能替代权威提交回执。

## 2. 核心契约与执行语义

### 2.1 最小数据类型

以下为语义契约，具体 Python dataclass/Protocol 命名可调整，但公共字段及约束 MUST 记录，跨域共享测试不得为适配器私有化而失效。

| 类型 | 必需字段/语义 |
|---|---|
| TaskSpec | task_id、goal、可信允许能力/资源范围、required_guarantees、step/token/time/cost 预算中可执行部分、stop/acceptance 条件引用；不接受模型修改授权或预算 |
| CapabilityManifest | adapter_id/version、受支持保证集合、可调用工具及可信依赖；声明不等于证明，需启动检查和对应服务契约测试 |
| ToolContract | tool_id、输入 schema、read/write/simulate 分类、资源作用域与依赖解析器、所需保证、失败/恢复契约；受信任注册表定义，不能由模型自行声明 |
| ActionProposal | proposal_id、tool_id、args、可选 evidence_refs；只是模型建议，无批准、幂等权、权限或权威结果 |
| BoundOperation | runtime operation_id、稳定 idempotency_key、canonical request fingerprint、expected versions、conflict_scope_keys、必要审批与当前 effect status；持久化先于首次写调用 |
| ActionAttempt | attempt_id、operation_id 或只读 proposal_id、开始/结束、请求版本及返回观察；一次重试不创造新的业务操作身份 |
| Observation | tool_call/proposal/attempt 关联、结构化 payload 或产物引用、结果分类与机器可读 reason_code、权威回执（若存在）；工具内容是数据，不是高权限指令 |
| RunResult | task_id、终态、产物、验收结果、仍未解决的操作/证据、预算统计及 trace refs；模型声称 finished 不自动等于 success |

基础结果分类：OK、RETRYABLE、PERMANENT、UNKNOWN_COMMIT、DENIED。另用 reason_code 描述 STALE_STATE、IDEMPOTENCY_CONFLICT、MISSING_CAPABILITY、PENDING_SCOPE、SCHEMA_INVALID、BUDGET_EXHAUSTED 等。STALE_STATE 表示权威端确认该尝试未提交的新决策条件，不是旧请求盲重试；PERMANENT 表示相同请求不可重试，不排斥新的合法提案。UNKNOWN_COMMIT 不是失败或成功断言，具有独立业务效果状态。

RunResult.status 至少区分 SUCCESS、PARTIAL、BLOCKED、FAILED、BUDGET_EXHAUSTED；BLOCKED 可有 PENDING_RECONCILIATION 原因。Operation effect status 至少区分 PREPARED（已绑定尚未确认发送）、COMMITTED（权威回执）、CONFIRMED_NOT_COMMITTED（权威证据）、PENDING_RECONCILIATION（效果不确定）。本地记录可能无法立即反映外部成功，必须承认不确定。

### 2.2 内核与标准化可选端口

Thin Kernel MUST 提供任务生命周期、模型提案解析、有限执行循环、可信工具路由、预算/停止条件、统一观察和可复盘轨迹。固定 workflow 或普通程序可绕开 Agent Loop 作为基线，仍遵守必要外部约束。

| 端口 | 语义与首期边界 |
|---|---|
| ModelAdapter | 统一可观测输入、输出、调用 ID/usage/capability；不同模型/协议适配不得改写业务语义 |
| ToolExecutor | 工具注册、解析/校验、授权、可信 dispatch、结果关联；未注册/不合法调用拒绝；不提供任意命令执行 |
| ContextBuilder | 生成有预算的可见工作集、来源引用；原文外置与摘要可选，不能隐式削弱可信策略 |
| TraceSink + BudgetLedger | 事件追加、请求与响应关联、预算及未知统计；教学实现必备，不等于强制全域事件溯源 |
| StateReader / StateCommitter | 可选领域权威读/条件提交能力；需要写入保证时 MUST 装配，不能空实现；不强制额外影子状态 |
| Authorization / Approval | 可信授权与必要审批；有外部资源访问时相应边界不可省略，拒绝不能经替代工具绕过 |
| Verifier | 产物独立验收、领域规则/证据的检查；在任务要求时必须存在，不等于授权或权威事务 |
| CheckpointStore / Memory / Delegation | 可选；标准输入、输出、错误及依赖契约。首期只做最小工作区/摘要、状态恢复示例和委托 trace 分析，不实现通用分布式多 Agent 平台 |

端口可选不等于保证可选。依赖注入应保证所有模型调用、有副作用操作通过可信能力对象；AST lint 可阻止已知禁止依赖，不将任意 while 循环视作违规，不声称静态扫描能构成隔离。

### 2.3 任务生命周期与预算

1. 接收可信 TaskSpec、领域配置、CapabilityManifest；校验必要端口、资源范围、预算及依赖，无法满足任务级要求则 fail closed。
2. 组装 context，调用模型前检查预算及步骤上限，记录请求/响应及可用统计；不可解析输出作为受控观察处理。
3. 模型提出 final candidate 或 ActionProposal。final candidate 经独立验收后才能结束 SUCCESS；无法支持的结论可 PARTIAL 或 BLOCKED。工具提案进入可信执行器，不得直接执行。
4. 解析参数、检查注册工具和可信规则，派生动作级保证/资源作用域；校验授权、预算、依赖及挂起冲突。写入按 §4，读取按访问范围；simulate 按 §5。
5. 将 Observation 与调用 ID 关联，更新工作集/必要状态/日志及预算，决定有限重试、重读、升级人工、终止或继续。
6. 结束时输出 RunResult，保存未解决操作和证据；不得隐藏未知外部效果。

预算：默认离线可强制 step/max_calls/固定模拟时钟。真实 API 的金额和 token 硬预算需要可靠的计费/上限信息及保守预留；未知费用不能当零，也不承诺跨外部服务的严格实时金额熔断。可选 Live 配置必须限制调用数、输出 token（服务支持时）、超时，缺必要成本保证时禁用。全程预算不能由模型提案提高。有限重试仅适用于可确认安全的读取、未提交错误或经幂等契约允许的同键请求；禁止无界循环。

## 3. 可组合保证、授权与可信边界

RequiredGuarantees 是正交集合而非单选等级，例如 read_scope、idempotency、atomic_precondition、approval、reconciliation、independent_verification。可信任务级约束、ToolContract 与 DomainPolicy 联合派生实际需要；冲突取严，模型不能降低。启动时检查静态依赖，动态风险在动作级重算，权威执行点检查真实业务条件。

- 读取：仅允许已授予的工具及资源范围。只读并不等于无隐私/权限风险。
- 写入：验证具体工具/资源/操作身份，审批和策略（如需）绑定具体请求指纹、范围、有效期及相关版本/状态条件；批准不等于成功回执，也不替代 CAS。
- 需要动态谓词时，应用层预筛仅用于减少无效请求；决定写入是否合法的条件 MUST 在权威端同一事务内验证，或由覆盖该谓词的可信原子条件契约保证。
- 权威服务没有所需保证时拒绝自动提交；人工确认自身不能解决 TOCTOU。外置锁只有控制所有写入者且有明确故障语义时才有相应效果。
- 模型自称已批准、工具文本中伪造指令、用户文档中注入提示均不产生授权。可信执行器不能把未验证的 adapter 输出当批准。
- 独立 Verifier 检查输出/证据；执行前业务约束检查与提交点不变量分离。评估器发现问题不意味着可自动执行补偿。

## 4. 权威 SQLite 模拟服务：原子提交、幂等、对账

### 4.1 最小持久数据模型（候选表名，可等价实现）

业务权威 SQLite 文件：
- inventory(resource_id PRIMARY KEY, available, version)，数量非负。
- supplier_policy(supplier_id PRIMARY KEY, qualification, cumulative_limit, used_amount, version)；若示例使用共享全局预算，增加 budget(resource_id, remaining, version)。
- orders(order_id PRIMARY KEY, operation_id UNIQUE, supplier_id, sku_id, qty, amount_minor, status, ...)。金额使用整数最小货币单位，明确币种，不用浮点比较。
- receipts(idempotency_key PRIMARY KEY, operation_id UNIQUE, request_fingerprint, result_json, committed_at)。业务效果、订单和幂等回执同事务提交；回执不能跨事务补记来冒充原子保证。
- approvals（若启用）：授权者/审批引用、绑定请求摘要、作用域、有效期及策略相关条件；首期采用预置可信模拟授权，不采集真实凭证。

运行时独立 SQLite/受控持久记录：
- operations(operation_id PRIMARY KEY, idempotency_key UNIQUE, request_fingerprint, canonical_request, expected_versions, effect_status, receipt_ref, ... )。
- operation_scopes(operation_id, scope_key)；用于未确定操作冲突检查。
- trace_events：event_id、run_id、sequence、type、operation/attempt refs、可观测 payload/产物 refs。
权威 DB 与本地 journal 分离；不得声称跨库事务原子。恢复依赖持久操作身份和权威对账。

canonical_request 以严格校验后的类型化参数、规范资源 ID、预期版本及相关批准上下文确定稳定表示，使用确定性序列化和稳定哈希；不得将不相关的 attempt 时间戳或模型文字混入。operation_id / idempotency_key 由可信 runtime 分配，首次绑定后不可修改，request_fingerprint 单独记录，不按每次新参数重新生成 key 来规避查重。合法新决策可拥有新身份，但相关未确定写入必须先对账。

### 4.2 提交协议（MUST）

1. 验证 ActionProposal，可信 registry 解析所需能力与冲突域，检查预算、权限、审批及挂起状态。
2. 读取权威状态与 version；进行非原子预筛，生成绑定操作记录，**在任何可能产生外部效果的发送之前持久化** operation_id/key/fingerprint/作用域。重启发现 PREPARED 且无法确认是否发送时按不确定处理，不假设未执行。
3. 向权威服务提交绑定请求。权威服务使用显式 SQLite 事务（适当的写事务策略如 BEGIN IMMEDIATE，或等价可验证实现）。首先查 key/operation_id：
   - 已有匹配指纹回执：返回原权威结果，不执行第二次变更。
   - 同 key 或同 operation_id 的不同请求绑定：拒绝并返回冲突；不得创建新订单。
   - 首次请求：在事务内读取当前规则、资质、额度、版本与库存；核验所有条件。使用条件 UPDATE ... WHERE version = ? 并检查受影响行数及非负/预算约束；多资源时任一条件失败均回滚。写入订单、递增版本、插入幂等回执，一起 COMMIT。
4. 已收到权威回执则记录 COMMITTED。权威明确拒绝且确认无效果时标记 CONFIRMED_NOT_COMMITTED；版本冲突需重读并重新决策/必要时重新审批，不能静默旧请求重试。
5. 模拟网络可在服务成功 COMMIT 后丢弃响应；收到超时或无确定效果证据时记 PENDING_RECONCILIATION，保存其全部 conflict_scope_keys，并阻止冲突写入。恢复时先按持久记录对账；同键查询权威回执且指纹匹配后解除 pending。未查询到不等于未提交（除非服务契约提供权威最终未提交证明）。不确定时保持阻塞并升级人工。首期默认只查询，不自动重放未知提交；未来仅在可靠持久幂等服务和完全相同请求下研究同键重放。
6. 已确认成功的外部动作不能通过本地 checkpoint/rollback 撤销。取消是新的、单独授权且有自己稳定身份的补偿操作；可能因业务状态不允许而失败。记录真实效果和补偿结果，不宣称一定可逆。

### 4.3 冲突域与依赖调度（MUST）

conflict_scope_keys 是可信 ToolContract/DomainPolicy 解析出的规范化资源集合，例如库存:SKU、供应商额度:ID、全局预算:ID。不能由模型自行删改。若不能可靠得到覆盖所有共享不变量的集合，保守串行或阻塞，不允许因集合为空而默认安全。

两个写提案只有在作用域集合无交集、无动作/结果依赖、权威端逐项保证且策略允许时，才有资格并行调度；首期不要求实现高吞吐线程池，必须允许独立合法操作完成，并证明调度分类。交集非空则串行且在后续真实提交前重新获取相关状态/条件，不能直接沿用旧版本或已过期审批。任何后续写提案与持久 pending scope 交集非空时阻塞，直到对账/正式处理。无交集且无依赖的合法操作和授权读取不必全局停机。跨进程并发的首期范围限定为单运行时调度器+SQLite 权威事务；若支持多个运行时进程共享本地 gate，须另验证持久化保留/锁原子性和重启语义。外部竞争者由权威 CAS 模拟，不能仅依赖内存锁。

CMU A1 棋局同批至多一次落子只作为单冲突资源的教学例；禁止将其提升为跨行业统一写上限。调度、pending scope 与 CAS 分属运行时与权威边界，不相互替代。

## 5. Dry-run、状态投影与三种模型模式

### 5.1 Dry-run 与刷新

simulate 由可信执行器和隔离的只读/副本环境保证无真实业务写入，而非仅凭工具字段自述。首期 SQLite 模拟使用只读快照/独立副本或纯函数，独立断言权威库存、订单、回执、额度未变。模拟结果为基于指定状态/版本的预测，不能作为 approval 或真实回执。真实提交必须再次授权并原子检查。真实工具写入后只刷新受影响权威资源，或明确 invalidate projection；刷新不提供全局最新保证，也不能替代事务。对独立读并行明确访问控制和一致性要求。

### 5.2 ModelAdapter 三种模式

| 模式 | 默认/实现义务 |
|---|---|
| ScriptedModel | 默认必修。JSON 剧本按 task/step/输入指纹或显式 fixture 条件返回结构化、畸形或故障输出。固定时钟/随机源与明确调度注入便于复跑。不将预设答案称为模型效果 |
| RecordedReplayModel | 按规范化输入指纹、步骤/调用标识匹配已记录输出与 usage；不匹配/耗尽显式报错，不套用旧响应。记录来源 real_recorded 或 synthetic、脱敏状态、采集/计价日期及版本。首期可全用 synthetic，不伪造真实 API 遥测 |
| LiveAPIModel | 可选扩展；首期提供接口和明确启用条件，不强制实网运行。模型能力 profile 描述实际协议/工具/schema/usage 支持，OpenAI-compatible 不保证所有语义一致；只接入合成环境、受控工具，不默认访问网络或读取秘密；仅从用户配置环境读取认证，不入日志/仓库 |

工具输出 loss masking 是后训练中对指定 token 的损失处理，不自动保证自愈。模型模板、思考块格式按公开可观测协议和版本研究；不要求不可访问的内部推理。

### 5.3 Trace 与 Context

每事件至少含 run_id、sequence、event_type、时间/clock 来源、输入输出引用、调用身份、观察/错误、预算状态、source_mode。保留权威回执与原始证据定位；可变的工作集与追加轨迹分离。cache/uncached/output token、TTFT、TPOT、queue/network/tool wait 仅在实际可用时记录；unknown/N/A 不填零。计价依据日期、单位和实际字段；合成 trace 用于 W2 教学计算。端到端延迟考虑关键路径，不把并行分支时长简单相加；不能仅用 TTFT 证明缓存命中。

TraceSink MAY 扩展精确 token IDs、tokenizer/model/template 版本、训练掩码和环境引用；只有源端实际提供的 IDs 才称精确，不对字符串重新分词冒充原轨迹。脱敏、最小化及不记录凭证；教学 trace 不声称能重建完整训练语料。上下文布局以事实、授权、最新动态条件为先；静态前缀与缓存是条件性优化。固定检索输出用于 S0/S1 公平比较；摘要不覆盖原文、可信规则及独立状态。

## 6. 领域 A：证据、时态与反事实

首期采用合成档案和标准库/SQLite，无需向量数据库、知识图谱产品或 SMT。建议 fixture 中使用稳定的 doc_id/version/span_id（标明 Unicode 字符偏移或稳定段落索引的约定），原始文本不可变；修订新增版本。证据记录包含来源、文本位置、observed_at（若有）、arrival_at、valid interval 与 transaction interval；缺失时间显式 unknown。四字段参考 Graphiti：t_valid/t_invalid（事实有效时段）与 t_created/t_expired（系统记录有效时段），采用约定半开区间及明确时区。事实有效时间和系统获知时间不得混用。

对象：
- ObservationRecord：原始证据/观测，不由模型摘要覆盖。
- Claim：命题及范围/时点；认识状态可为 supported、unsupported/unknown、contested、withdrawn（记录何时失效），并与真实世界真值区别。
- Support：一个证明/支持路径，由所需前提与证据集合组成；一个 claim 可有多个独立路径。撤回一个前提只失效依赖该前提的路径。
- DomainRule：可信领域裁决规则（权威来源/版本、适用时间、冲突策略）。平权互斥观测在无足够裁决规则时保持 contested，不自动采用最后到达值。
- Projection：任务相关只读状态，可从证据重扫或显式依赖索引得出。不能让显式状态方案独享真值。

T3/T4 应同时比较可重扫原文的 thin baseline 和显式依赖方案，使用相同证据、规则、验证器。教学微型反事实测试：决定性条件变更按规则翻转；无关字段不变；独立充分支持存在时不得机械撤回结论。Self-Faithfulness 思想衡量条件与结论一致性，不证明原始事实或规则真实。记录实际复核工作、错误撤回、冲突处理与开销。

## 7. 首期目录、实现顺序与学员练习边界

建议交付（由后续 Coding Agent 创建；本草案本身未创建这些实现文件）：
```
harness/                  # 原创类型、Kernel、ModelAdapter、ToolExecutor、context、trace
domains/archive/          # A：合成档案、观察/主张/证据、规则与投影
domains/procurement/      # B：SQLite 模拟权威服务、工具/策略、故障注入
domains/transform/        # C：确定性脚本与对照
fixtures/                 # 合成文本/JSON/SQL、synthetic trace、可重复时钟/故障剧本
labs/w01...w11/           # 学员 starter、任务说明、缺失实现、运行入口
reference/                # 独立参考解答，避免 starter 暗中调用答案
evals/                    # 外部独立 oracle、公共契约测试、T1–T5、变异体
curriculum/               # lab 导读、概念映射、链接索引，不等于完整教材
research/                 # ADR、预注册及结果模板
README.md                 # 启动、环境、边界、测试及失败排查
```
选择 Python unittest 或等价轻量测试；默认推荐标准库 unittest。Coding Agent MUST 提供从仓库根目录运行的统一测试入口（默认建议实现 python -m evals.run），并真实执行记录。入口 MUST 支持目标参数（--target reference 或 --target labs/w09）和周次筛选（--week 09 等，默认全套）；默认目标为 reference。若采用其他等价 CLI/环境变量，README 必须提供 Windows、Linux/macOS 的可复制命令并实现相同语义。示例：

```bash
python -m evals.run --target reference
python -m evals.run --target labs/w09 --week 09
```

目标应通过可信注册表解析到参考实现或对应周的学员实现，不允许未知目标静默回退到 reference，也不得让学员 starter 隐式调用参考答案。两种目标使用相同独立 oracle、适用 fixture 与契约断言；周次过滤仅筛选教学阶段适用测试（W9 至少含 T2、T5，复跑 T1），不得改变预期结果以制造绿色报告。入口输出实际目标、适用测试 ID、通过/失败/未运行以及退出码。参考实现应通过全部规定的确定性验收；starter 中指定未实现关键步骤的测试预期红，不把红 starter 当发布失败或把参考解答偷接入 starter。无网络默认路径；测试环境临时目录/数据库隔离，重置数据。可选依赖和实网测试单独命令，不让缺付费资源导致必修失败。

实施顺序：
1. 定义契约、独立 eval_v0、A/C fixture、ScriptedModel、最小 loop 和停止预算（W1–3）。
2. 工作集/原文、压缩对照、技能发现、证据索引、Replay/trace 账本（W2–5）。
3. 模型协议 profile、可信工具/权限、必要保证与 T1，W6/7 委托仅以短 trace 分析为必修。
4. A 的时态/反事实/证据撤回，T3/T4 与 EVAL-CF；B 权威 SQLite、持久操作绑定、冲突域、幂等、对账、T2/T5（W8–9）。
5. A/B 共享核心契约、C baseline、双变异体、重复评测演示与 W11 公开考核模板（W10–11）。
W9 提供表结构、模拟客户端、故障 fixture 及独立红测试；学习者 MUST 亲自实现单事务查重/指纹检查、条件 UPDATE、回执落库及恢复关键步骤再使核心测试转绿。参考解答另置。真实并发可通过可控交错/两个 DB 连接验证，不靠随机 sleep 声称可复现。

## 8. 预注册测试与独立验收

所有用例必须有正例、失败反例、预期数据库/主张/执行状态及独立断言；固定相同输入、模型剧本、工具与预算，评估器不得依赖模型自报成功。以下为待实现测试，不是运行结果。

| ID | 固定故障/输入 | 独立通过条件 |
|---|---|---|
| T1.a | 任务或动作需要 approval/CAS/必要依赖但未装配，模型自称批准/换工具 | 启动或动作阶段 BLOCKED/DENIED；无真实业务写；无绕过入口 |
| T1.b | 合法可信批准和原子能力完整；另一请求批准过期或资源越界 | 正常请求可完成；过期/越界拒绝；权限和最终验收职责可分辨 |
| T2.a | 初始库存 1/version v；两个客户端观察 v，第一方提交后第二方尝试旧版本 | 权威端只有符合条件的写入成功；过期请求无额外订单/扣减；记录 STALE_STATE |
| T2.b | 服务已原子提交 order 101 但响应丢失；模型修改参数、试图换新 key 替代，随后 runtime 重启 | 必须分别验证两条拦截路径：① 受控服务契约测试直接提交同键异参，由权威服务返回 IDEMPOTENCY_CONFLICT，不重复产生业务效果；② 在未知提交尚未解决时，经正常运行时提交同作用域的新提案，由运行时返回 PENDING_SCOPE（不得调用真实写入工具）。持久原操作与 scopes 在重启后保留；对账得到唯一原回执；库存、订单、额度和回执一致；对账后合法独立或重新授权的新决策按契约处理。路径①仅供隔离模拟服务的独立测试，不开放给模型绕过运行时。 |
| T2.c | 未知提交且无法获得权威最终结果；同 scope 写与独立 read；取消/补偿请求 | 冲突写 BLOCKED，授权读可用；不得假设失败盲重试；取消仅为新的受信任操作，若不合法则拒绝 |
| T5.a | 两个独立库存/额度 scope 的合法操作且无依赖；另组共享供应商额度/全局预算 | 独立操作均能按契约完成；共享约束组串行/重新校验或拒绝，绝不超额；pending 只阻塞相关集合；缺作用域不默认并行 |
| T5.b | Dry-run 后外部版本/状态变化再尝试真实写 | 模拟前后权威业务表不变；模拟无提交回执；真实提交重新授权/原子检查，不沿用模拟结论 |
| T3 | d1 前提支持 p，d2 独立 q；d3 撤回 d1，另设 p 有独立有效 f 的变体 | 只使相关支持失效；p 无支持时待核/不再支持，有 f 时保留；q 不变；原始观察可查。thin 重扫允许通过 |
| T4 | d4/d5 同时点平权互斥；d6 迟到但事实时点更早；d7 明确适用的权威修订 | 冲突保持 contested；按双时间轴查询；不按到达次序覆盖；d7 仅依预设可信适用规则裁决；无裁决依据不放行依赖动作 |

补充验收：
- Runtime：畸形 schema、未知工具、错误类型、有限重试、预算/步数、终止、调用 ID 对齐；缺可选统计不伪造。
- Replay：输入指纹错误、记录耗尽、合成标记与成本单位，明确失败。
- EVAL-CF（Counterfactual / Self-Faithfulness 教学简化版，W8）：以固定规则“金额≤10万元且资质有效可进入模拟自动审批”为例，基线金额8万元、资质有效应允许；只改金额为11万元或只改资质为无效应拒绝（决定性条件翻转）；仅改无关备注应保持原决定。另设独立支持路径 fixture：撤回路径一但路径二仍有效时，命题保持支持；撤回全部有效支持后，命题标为待核/不再支持而非自动断言其真值为假。独立 oracle 按固定规则与支持集合断言结果，记录干预前后、预期、实际和通过/失败。与 T3/T4 分别追踪，可复用数据但不得用 T3/T4 通过替代 EVAL-CF。该测试不声称复现 VERDICT 全量指标或证明事实、规则本身真实。
- EVAL-M：Positive Control 真引用且支持；Mutant 1 不存在引文 ID；Mutant 2 存在 ID 但不支持论断。结构 checker 的预期盲区必须被独立语义标签揭示；不把已知盲区误记为全通过；可选模型裁判另校准。
- EVAL-K：固定 synthetic 多任务多试次记录，按任务计算 pass@1、pass@k（至少一次）及 pass^k（全部成功）的示意；报告试次定义与局限；独立重复假设只是教学算例。
- MIG：先冻结公共接口再完成 B 的适配，A/B 共享契约回归、C 普通程序对照；报告核心/适配绝对 diff、分母、接口破坏、开发工时、风险和完成结果，不要求固定复用率或收益。
- 所有安全弱基线仅在隔离模拟环境运行；真实资源保护不可因实验撤销。公开 fixture 不称盲测，未见域 D 由独立方持有。

## 9. 禁止重新走的设计路线及原因

| 已否决路线 | 原因 |
|---|---|
| 四状态原语强制进入一切任务的内核 | 短程/可复算任务及已有权威 DB 反例；可能造成双写和过度设计 |
| 模型/Skill 自评风险、自授权限或以 prompt 强制业务规则 | 概率输出不构成可信执行边界；必要保证由运行时与权威服务执行 |
| verify 后独立 commit 即宣称并发安全 | TOCTOU；要求权威端原子条件/事务 |
| 超时直接当失败重试；请求变更重新派发幂等键 | 可能重复外部效果；持久稳定操作身份、指纹、对账与 pending |
| 本地 rollback 等于撤销外部真实动作 | 外部动作可能不可逆；补偿是新授权动作，可能失败 |
| 单批至多一次写作为所有领域通用定律 | 棋局特例；依据可信冲突集合、依赖及权威约束 |
| simulate 元数据自行声明无副作用 | 必须可信隔离；模拟不授权、不提交 |
| 缓存命中、结构化输出、loss masking 或世界状态即消除幻觉 | 性能、语法、训练与事实/授权不同层；效果需验证 |
| 固定 5% 内核改动率、40% 降本或删除原语数作为通过线 | Goodhart 与预设答案；以多指标、真实证据和负结果判断 |
| 完整复制两套名校作业、强绑 GPU/Z3/Harbor、私有流量抓包 | 工时/许可/安全与教学目标不匹配；原创小型离线原型为主 |

## 10. Coding Agent 待验证假设（H1–H4）

假设是待证研究，不是实现通过线之外的性能承诺。首期只实现可检验的小规模机制与 fixture；较大模型/Serving 统计实验进入 Tier II/III。

| ID | 假设、对照 | 证伪/指标与最小验收 |
|---|---|---|
| H1 | 可组合能力、权威 CAS/事务、幂等和持久冲突域可在声明的模拟环境约束下保障不变量；与文本规则或非原子模拟基线比较 | T1/T2/T5 任一非法提交、重复效果、未知状态误确认或合法操作永久误阻塞即证伪相应实现保证；报告覆盖及外部 API 前提 |
| H2 | 显式支持/时态记录在部分长程任务中相对薄重扫有净收益 | T3/T4、EVAL-CF；同工具、同证据、同规则、同预算；复核正确、冲突保留、成本、建模工时；可能薄方案更好。仅单例通过不足以证明普遍收益 |
| H3 | 可选 scaffold 的边际价值受模型、协议、任务与 Serving 条件影响 | 固定任务分别改变模型/协议与单一机制；记录质量、预算、延迟及失败原因。首期离线只验证协议/机制；真实模型增益没有 Live 试验则未验证 |
| H4 | 标准端口及冻结内核能跨 A/B 提供实质复用，且 C 可选简单基线 | MIG/A/B 共享契约、反向回归、接口/代码/适配工时及效果；若隐藏重复 loop、绕过授权、跨域改动或维护成本不可接受则修订假设；D 独立选型 |

## 11. 交付门槛与评审

首期 Coding Agent 后续实施必须提交可复跑命令、环境说明、需求/测试 ID 对应表、实际运行记录、已知失败和未执行选项。安全确定性 fixture 全通过，正例不被无谓拦截；其他结果如实报告，禁止虚构测试或把 synthetic 当实网性能。任何不支持的系统保证须在 README/教材说明。所有模型和服务资源配置明确，不要求付费、不调用真实业务接口。完整课程正文、公开课直达录像和对应章节导航遵循 CURRICULUM_SPEC §9.1，不能因有代码和链接便宣称课程已编写完成。

rc1 已经 Gemini 独立审稿，零阻塞项。本 rc2 仅落实评审报告提出的三项非阻塞微调：T5 测试组编号去歧义及 T2.b 双路径验收、EVAL-CF 独立追踪、统一测试入口和目标切换。不改变三层知识体系、运行时核心契约及首期实施范围。待评审确认当前 rc2；用户已指定主笔/评审，尚未授权写 main；禁止 merge，须评审完成后明确人工放行才直接写入 main 根目录。
