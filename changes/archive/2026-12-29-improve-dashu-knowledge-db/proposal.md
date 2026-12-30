# Proposal

## Why

[评审结论](prompt.md)对 `dashu-knowledge/database/knowledge/schema.sql` 的隔离空库实跑与 15 组反例表明：3 表／55 字段／55 条行上中文注释／24 命名约束／9 索引与[归档设计](<../2026-12-29-dashu-knowledge-db/design.md#sql-基线评审稿生成本轮用户授权非冻结>)一致，设计合理、DDL 层无 P0；但 `memory_version` 缺 API 附件 §5:174 必填的权威版本 `digest`，另有若干 P2 兜底、清理索引与文件名/措辞漂移，且 `KDB-Q1/Q2/Q7` 归属签认、`KDB-G1`–`G5` 全为 `GATE_PENDING`。按[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1/§3/§4/§6 与[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2，这些差距要在动 DDL 前先有唯一变更 ID、可判定场景与门禁顺序，故本变更先给出整改提案与实施口径，不抢在签认前把评审稿写成冻结基线。

## What Changes

- **IDB-01 P1 权威版本摘要缺口**：为 `memory_version` 补必填 `digest varchar(71)` 与 `^sha256:[0-9a-f]{64}$` 格式 CHECK，并为 `content_digest` 补独立格式 CHECK（`content_ref` 分支不再可写 `GARBAGE-NOT-A-DIGEST`）；保持 `content`／`content_ref` 恰选其一与 `ck_glossary_version_digest` 不变，使[企业上下文模块 API 附件](<../../../../03-接口协议/02-服务 API 分册/模块附件/企业知识/大树企业上下文模块 API 接口详细设计 V1.0（评审稿）.md>) §4「比较原 `version_id` 和权威摘要」有持久依据。
- **IDB-02 P2 条件与类型兜底**：补 `synonyms` 的 `jsonb_typeof = 'array'` 校验、`CONFIRMED → receipt IS NOT NULL` 状态兜底与 `source_event_id` 部分唯一索引；同键异参 `409002` 仍由应用层按 `request_digest` 判定，不把幂等回执差异写成数据库约束，也不改变 `uk_context_operation_idempotency` 键域。
- **IDB-03 同域多态引用裁决**：`entry_id`／`version_id` 无 FK（`fk_count=0`，可引用 `ghost-entry/ghost-version`），与[归档设计](<../2026-12-29-dashu-knowledge-db/design.md#sql-基线评审稿生成本轮用户授权非冻结>)「因候选目标可选不建跨表外键」及规范 §3 `:30` 默认组合外键存在口径偏差；本变更只登记偏差并交 `KDB-Q4` 裁决「按 `kind` 分两对可空组合外键」，裁决前不擅自加 FK，仍保持零跨库外键。
- **IDB-04 失效/保留清理路径**：为 `invalidated_at` 与到期/创建时点补与清理条件同序的前导索引并复核代表性执行计划；不新建方案 §4.3 明确排除的专用失效队列表或反向清单索引，不重复创建主键/唯一约束已有索引（规范 §4 `:35`）。
- **IDB-05 命名与文档口径同步**：按[最终裁决](<../2026-12-29-dashu-metering-db/prompt.md>)保留代码目录 `database/knowledge/schema.sql` 的唯一现行口径，同步[归档索引](<../../../../归档索引.md>) `:53` 与活动设计/任务侧的文件名表述；[归档设计](<../2026-12-29-dashu-knowledge-db/design.md#d6-字段级中文注释契约>) D6「同范围同语言有效词项由业务契约校验而不写成数据库约定」与 DDL `:84-86` 部分唯一索引冲突，按规范 §3 `:29`「必须用 UNIQUE 兜底」判定 DDL 侧更合理，登记为待同步措辞，不删除索引、不改归档四件套历史证据；`Ref={id,version_id,digest}` 压成单列 varchar 且无编码契约属 D3 已登记、`KDB-Q4` 待签认的建模口径，不判为冻结缺陷。
- **IDB-06 门禁顺序与阶段边界**：顺序为 `KDB-Q1/Q2/Q7` 归属签认 → 同步文档与补 `grants/`／角色隔离证据 → 按 `KDB-G4` 同条件复测；未签认不并入统一入口、不执行空库初始化、不改 `SERVICES`／`REVIEW_ZONES`／`check_layout.py`、不把 `knowledge` 写成第 14 个已登记逻辑库。隔离临时 PostgreSQL 单文件自洽、`openspec validate improve-database --strict` 与 4/4 制品只证明材料完整，不构成 `KDB-G1` 销项、结构冻结或放行；增量规格不并入 `openspec/specs/`。
- **IDB-07 交付边界**：提案阶段只交付提案、增量规格、设计与任务（doc-only）；后续按本轮用户授权仅限在 `schema.sql` 评审稿内做 P1/P2 整改并同步[归档索引](<../../../../归档索引.md>) `:53`，见[实施核验记录](design.md#实施核验记录2026-12-29本轮用户授权整改评审稿非冻结)。不改归档设计/规格/任务、部署配置与台账结论，不编写业务代码或历史迁移；`KDB-G1`–`G5`、`KN-G1`–`G5` 与既有门禁状态原样保留。

## Capabilities

### New Capabilities

- `database-baseline-conformance`：代码目录 SQL 评审稿与技术方案、API 契约及数据库设计规范的一致性口径，覆盖权威摘要与正文摘要分工、条件/类型/状态兜底、同域引用裁决、失效与保留清理路径、命名与文档同步以及门禁顺序，使「哪些差距要补、哪些只登记、谁先签认」可判定、可复验。

### Modified Capabilities

无。[`control-panel-api-contract`](<../../../specs/control-panel-api-contract/spec.md>)、[`workflow-definition-api`](<../../../specs/workflow-definition-api/spec.md>)与已归档的 [`knowledge-db`](<../2026-12-29-dashu-knowledge-db/specs/knowledge-db/spec.md>) 只作为权威契约、状态与「送审口径不是签认」的对齐依赖，正式要求不变；本变更的增量规格不合并进 `openspec/specs/`。

## Impact

- 评审稿：[SQL 基线](<../../../../../dashu-knowledge/database/knowledge/schema.sql>)（`glossary_version`／`memory_version`／`context_operation`），字段、CHECK、部分唯一索引与执行计划口径；候选与不建表清单条目仍不进基线。
- 文档：[归档索引](<../../../../归档索引.md>) `:53`、[归档设计](<../2026-12-29-dashu-knowledge-db/design.md>) `:60/:137/:241` 文件名与 D6 措辞的登记项、[企业上下文模块 API 附件](<../../../../03-接口协议/02-服务 API 分册/模块附件/企业知识/大树企业上下文模块 API 接口详细设计 V1.0（评审稿）.md>) §1 `:11`／§4 `:176`／§5 `:174`、[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1/§3/§4/§6 与[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2。
- 门禁与归属：`KDB-Q1`／`Q2`／`Q4`／`Q7`、`KDB-G1`–`G5`，`grants/`、角色隔离证据、`TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、13 库／7 工程标识与 12 部署单元、`KN-G1`–`G5` 及 `P0-14-*`／`P1-14-*`／`REL-11/12` 状态不因本提案改变。
