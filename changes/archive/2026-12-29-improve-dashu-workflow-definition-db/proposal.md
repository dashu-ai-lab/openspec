# Proposal

## Why

[评审结论](prompt.md)对 `dashu-workflow-definition/database/` 下两份 `schema.sql` 做了隔离空库实跑、catalog 精确比对与协议边界反例：10 表／149 字段／149 注释／104 命名约束／10 显式索引／10 组合外键计数与[归档设计](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#统一一套-sql-的生成与复核本轮用户授权>)一致，DDL 结构层无 P0；但本轮新发现 `idx_component_definition_by_type` 与主键重复的 P1 冗余索引，且上一轮 P0 口径同步建议（两份 `schema.sql:2`、`:5` 与[归档索引](<../../../归档索引.md>) `:52` 仍是 `<库名>.sql` 正式基线旧口径）到 14:30 仍未落地，与[最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)及磁盘 `schema.sql` 文件名冲突。按[数据库设计规范 V1.1](<../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1/§3/§4/§5 与[OpenSpec 约束 V1.0](<../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2，这些差距要在动 DDL 或台账前先有唯一变更 ID、可判定场景与门禁顺序；`WDDB-G1`／`WDDB-G2` 仍 `GATE_PENDING`，故本变更先给出整改提案与口径，不抢在签认前把评审稿写成冻结基线。

## What Changes

- **IWDB-01 P0 口径同步（只改活动文件表述）**：把两份 `schema.sql:2` 及 `workflow_definition/schema.sql:5` 的头部旧口径同步为[最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)的 `./database/{库名}/schema.sql` 唯一现行口径（`<库名>.sql` 正式入口、13 份基线名与 `check_layout.py`／跨仓改造清单一并废弃），DDL 正文与逐字段中文注释不变；同步[归档索引](<../../../归档索引.md>) `:52` 的两条旧路径与「不另写第二套 `schema.sql` 基线」表述，补后续裁决说明，登记与规范 §1 `:11`／§5 `:41`、[归档设计 D4](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#d4-所有环境统一一套-sql>) 的旧入口表述差异，不改归档四件套正文。
- **IWDB-02 P1 冗余索引只登记裁决**：`workflow_component_catalog/schema.sql:89` 的 `idx_component_definition_by_type (environment_ref, type, node_version)` 与 `pk_component_definition`（`:69`）列序完全相同（catalog `indkey::text` 均为 `1 2 3`、同为 btree），违反规范 §4 `:35`「主键、唯一约束已有索引，不重复创建」，属写放大／维护成本而非数据正确性缺陷。删除会使显式索引计数 10→9、与[归档设计](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#统一一套-sql-的生成与复核本轮用户授权>) `:129` 和[归档索引](<../../../归档索引.md>) `:52` 的「10 个索引」不符，故登记为 `WDDB-Q2`／`WDDB-G1` 待决并注明计数影响，本变更不删索引、不改门禁状态；定义库 7 个索引经同法检查无重复。
- **IWDB-03 P2 不可变强制力度登记**：实测 `UPDATE workflow_versions SET definition_digest` 成功、不可变封存版本与已发布组件声明无触发器强制，而[归档设计 D5](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#d5-字段级中文注释契约>) `:37` 明确「不把约定写成数据库约束」、[D6](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#d6-作用域业务唯一性与不可变版本>)把不可变性列为业务约束。登记为 `WDDB-Q2`／`WDDB-G1` 裁决项（含是否补触发器、许可角色与写放大评估），裁决前不擅自改 DDL。
- **IWDB-04 正向维度与协议承载保持**：沿用 9 个外键被引用侧全部命中父表主键/唯一索引、listing 索引以 `(created_at|updated_at DESC, id DESC)` 收尾、`ck_component_definition_description` 精确落地方案 §3 的 `description` 边界、`ck_workflow_versions_1_1_locks` 拒 1.0 携带 `component_locks` 等结论；[Definition API 正式版 V1.0](<../../../03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>) §1.1 的 `Receipt`／`Version`／`Draft` 字段（`caller_ref`、`downstream_ref`、`version_id`、`origin_employee_ref`、`audit_intent_ref`、`trace_ref`）已有承载位或可由同库推导，`engine_compatibility` 只验 `jsonb_typeof` 形状符合 D5，不逐字段补列、不把 `Ref` 编码契约写成冻结缺陷。
- **IWDB-05 差异登记与门禁顺序**：顺序为「口径同步 → P1/P2 裁决登记 → `WDDB-Q1`／`WDDB-Q2` 归属与契约签认 → `WDDB-G1` 同条件复测」；未签认不执行正式空库初始化、不并入统一入口、不改 `SERVICES`／`check_layout.py`／`grants/`／部署配置，不把组件目录库写成第 14 个已登记逻辑库。规范 §1／§5 与归档 D4 的旧入口表述只登记为「待责任域同步」，不静默改写正式规范。
- **IWDB-06 交付边界与证据性质**：提案阶段只交付提案、增量规格、设计与任务（doc-only）；后续按授权仅在两份 `schema.sql` 头部与[归档索引](<../../../归档索引.md>) `:52` 落地 `IWDB-01` 表述订正，`IWDB-02`／`IWDB-03` 只登记。严格校验、4/4 制品、8/8 任务、107 条链接与隔离空库执行只证明材料完整，不是 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测，不代表责任域联签、结构冻结、契约冻结、真实联验或放行。
- **IWDB-07 既有状态不动**：不改归档四件套正文、`WDDB-Q1` 送审归属、13 库／7 工程标识与 12 部署单元计数、候选 `component_seal_block` 默认关闭状态、Definition API 正式版 V1.0 与控制面公开 V1.0.10，不改 `WDDB-G1`／`WDDB-G2` 两行 `GATE_PENDING`；增量规格不并入 `openspec/specs/`。

## Capabilities

### New Capabilities

- `workflow-definition-db-conformance`：定义服务两库代码目录 SQL 评审稿与最终裁决、技术方案、API 契约及数据库设计规范的一致性口径，覆盖命名口径同步、冗余索引与不可变强制力度的登记裁决、协议字段承载与门禁顺序，使「哪些差距要补、哪些只登记、谁先签认」可判定、可复验。

### Modified Capabilities

无。[`workflow-definition-api`](<../../specs/workflow-definition-api/spec.md>)、[`control-panel-api-contract`](<../../specs/control-panel-api-contract/spec.md>)、已归档的 [`workflow-definition-db`](<../archive/2026-12-29-dashu-workflow-definition-db/specs/workflow-definition-db/spec.md>) 与 [`database-baseline-conformance`](<../archive/2026-12-29-improve-dashu-knowledge-db/specs/database-baseline-conformance/spec.md>) 只作为权威契约、状态与「送审口径不是签认」的对齐依赖，正式要求不变；本变更的增量规格不合并进 `openspec/specs/`。

## Impact

- 评审稿：[目录库 SQL](<../../../../dashu-workflow-definition/database/workflow_component_catalog/schema.sql>) 与[定义库 SQL](<../../../../dashu-workflow-definition/database/workflow_definition/schema.sql>) 的头部口径注释（`:2`、`:5`），DDL 正文、表/字段/约束/索引/注释计数不变；`idx_component_definition_by_type` 与不可变强制力度只作裁决登记。
- 文档与台账：[归档索引](<../../../归档索引.md>) `:52`、[归档设计](<../archive/2026-12-29-dashu-workflow-definition-db/design.md>) D4／D5／D6／`:129`／[Open Questions](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#open-questions>)／[阶段边界与门禁移交](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#阶段边界与门禁移交>)、[最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)、[数据库设计规范 V1.1](<../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 `:11`／§3 `:29-31`／§4 `:34-35`／§5 `:41`、[工作流定义服务技术方案 V1.0](<../../../01-技术方案/大树工作流定义服务技术方案-正式版-V1.0.md>) §3／§5、[Definition API 正式版 V1.0](<../../../03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>) §1.1／§2B 与[OpenSpec 约束 V1.0](<../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2。
- 门禁与归属：`WDDB-Q1`／`WDDB-Q2`、`WDDB-G1`–`WDDB-G2`，`grants/`、角色隔离证据、`TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、13 库／7 工程标识与 12 部署单元、`P0-BG`／`REL-05` 状态不因本提案改变；口径订正不构成结构冻结或放行。
