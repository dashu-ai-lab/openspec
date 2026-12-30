# Spec Delta

## Purpose

规定定义服务两库代码目录 SQL 评审稿与最终裁决、技术方案、API 契约及数据库设计规范的一致性口径：命名口径同步、冗余索引与不可变强制力度的登记裁决、协议字段承载与门禁顺序在归属签认前后均可判定、可复验，且不把评审稿写成已冻结基线。

## ADDED Requirements

### Requirement: IWDB-01 唯一现行命名口径与活动文件同步

两份 `schema.sql` 头部 MUST 与[最终裁决](<../../../archive/2026-12-29-dashu-metering-db/prompt.md>)的 `./database/{库名}/schema.sql` 唯一现行口径一致：`<库名>.sql` 正式入口、13 份基线名与 `check_layout.py`／跨仓改造清单已废弃。[归档索引](<../../../../../归档索引.md>) `:52` 的旧路径与「不另写第二套 `schema.sql` 基线」表述 MUST 同步并补后续裁决说明。DDL 正文、逐字段中文注释与归档四件套正文 MUST NOT 因口径同步改写。

#### Scenario: 头部旧口径被读成第二套正式基线
- **WHEN** 核对两份 `schema.sql:2` 与 `workflow_definition/schema.sql:5` 仍称正式空库基线为 `database/<工程标识>/<逻辑库>/<库名>.sql`，而磁盘文件名与最终裁决均为 `schema.sql`
- **THEN** 判定为活动文件表述未同步，仅订正头部注释与[归档索引](<../../../../../归档索引.md>) `:52`，DDL 正文 SHA/计数不变，不新增或复制第二套 SQL，不改归档四件套

#### Scenario: 用改写归档或改 DDL 的方式同步口径
- **WHEN** 提议改写[归档设计 D4](<../../../archive/2026-12-29-dashu-workflow-definition-db/design.md#d4-所有环境统一一套-sql>)、归档规格/任务，或把 SQL 文件改名回 `<库名>.sql` 以「对齐旧口径」
- **THEN** 按归档历史证据不改与最终裁决拒绝，只登记与规范 §1 `:11`／§5 `:41` 的差异并指名承接责任域，磁盘一库一目录形态不变

### Requirement: IWDB-02 冗余索引只登记裁决不改结构

`idx_component_definition_by_type` 与 `pk_component_definition` 列序完全重复（catalog `indkey::text` 均为 `1 2 3`、同为 btree），MUST 按[数据库设计规范 V1.1](<../../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §4 `:35` 登记为 P1 冗余索引并交 `WDDB-Q2`／`WDDB-G1` 裁决；裁决前 MUST NOT 删除、改名或改写计数口径，显式索引计数 10→9 的影响 MUST 与[归档设计](<../../../archive/2026-12-29-dashu-workflow-definition-db/design.md#统一一套-sql-的生成与复核本轮用户授权>) `:129` 的「10 个索引」一并登记。

#### Scenario: catalog 精确比对发现重复索引
- **WHEN** 以 `indkey::text` 与索引方法比对目录库索引，发现用 `indkey`／`indclass` 直接比较曾被漏报的重复列序
- **THEN** 记录重复对象名、主键列序与同为 btree 的证据，判为写放大／维护成本而非数据正确性缺陷，并复核定义库 7 个索引 0 组重复

#### Scenario: 要求立即删索引并改计数
- **WHEN** 依据规范 §4 `:35` 要求在本变更删除 `idx_component_definition_by_type` 或把归档设计与归档索引的计数改为 9
- **THEN** 保持磁盘 10 个显式索引与既有计数证据不变，只把删除备选、计数影响与写放大评估登记为待决，不解除 `WDDB-G1`／`WDDB-G2`

### Requirement: IWDB-03 不可变强制力度只登记裁决

不可变封存版本与已发布组件声明无数据库触发器强制（实测 `UPDATE workflow_versions SET definition_digest` 成功），与[归档设计 D5](<../../../archive/2026-12-29-dashu-workflow-definition-db/design.md#d5-字段级中文注释契约>) `:37`「不把约定写成数据库约束」和 [D6](<../../../archive/2026-12-29-dashu-workflow-definition-db/design.md#d6-作用域业务唯一性与不可变版本>) 的业务约束定位一致；强制力度 MUST 登记为 P2 裁决项，裁决前 MUST NOT 擅自补触发器或改写版本表。

#### Scenario: 封存版本被原地更新
- **WHEN** 在隔离空库对封存版本执行 `UPDATE ... SET definition_digest` 且成功
- **THEN** 明确这是业务约定与数据库约束的力度差，登记原语句、结果与承接责任域，不改 DDL、不改归档设计 D5／D6 的结论

#### Scenario: 要求立即补触发器强制不可变
- **WHEN** 提议为 `workflow_versions`／`component_definition` 增加禁止更新或删除的触发器
- **THEN** 交 `WDDB-Q2`／`WDDB-G1` 裁决写放大、迁移/运行角色与恢复例外后再另立变更，本变更只登记偏差，不把约定写成数据库约束

### Requirement: IWDB-04 正向维度、计数基线与协议承载保持

[评审结论](<../../prompt.md>)的计数与正反例结论 MUST 作为基线保持：10 表／149 字段／149 注释／104 命名约束／10 显式索引／10 条 `COMMENT ON TABLE`／10 组合外键、跨库外键 0、无含可空键列的 `UNIQUE`；9 个外键被引用侧命中父表主键/唯一索引、listing 索引以 `(created_at|updated_at DESC, id DESC)` 收尾、`ck_component_definition_description` 与 `ck_workflow_versions_1_1_locks` 反例、`uk_component_registry_current`／`uk_workflow_spaces_personal_active`／`uk_workflow_versions_no` 反例 MUST 仍按预期成立。

#### Scenario: 方案与协议边界反例复核
- **WHEN** 复核方案 §3 `description` 去首尾空白后 1–500 字符、D6「1.0 不补锁」以及三个唯一键和稳定排序游标的反例
- **THEN** 全空白 `description`、1.0 携带 `component_locks` 与重复业务键被拒，游标覆盖完整排序键，引用侧索引父侧命中，计数与归档基线一致，不新增索引或约束

#### Scenario: 按 API 数据结构逐字段补列
- **WHEN** 以[Definition API 正式版 V1.0](<../../../../../03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>) §1.1 的 `Receipt`／`Version`／`Draft` 为由要求为 `downstream_ref`、`audit_intent_ref`、`trace_ref` 等逐一补列，或把 `engine_compatibility` 内容写成 CHECK
- **THEN** 说明 `caller_ref` 注释口径、`downstream_ref`（operations 与 handoffs）／`version_id`／`origin_employee_ref` 等承载位与同库推导，`engine_compatibility` 只验 `jsonb_typeof` 形状符合 D5，不补列、不判为冻结缺陷

### Requirement: IWDB-05 差异登记与门禁顺序

与[数据库设计规范 V1.1](<../../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 `:11`／§5 `:41`、归档 D4 的旧入口表述差异 MUST 登记为「待责任域同步」而非静默改写正式规范。顺序 MUST 为「口径同步 → P1/P2 裁决登记 → `WDDB-Q1`／`WDDB-Q2` 签认 → `WDDB-G1` 同条件复测」；未签认前 MUST NOT 执行正式空库初始化、并入统一入口、改 `SERVICES`／`check_layout.py`／`grants/` 或把组件目录库写成第 14 个已登记逻辑库。

#### Scenario: 旧入口表述被静默改写
- **WHEN** 提议按最终裁决直接改写规范 §1／§5 的 `<库名>.sql` 入口与 `-f dashu-ai-services/...` 路径，或要求 `WDDB-Q2` 跳过门禁脚本对接
- **THEN** 只登记差异、承接责任域与默认阻断，正式规范文本与 `check_layout.py` 登记原样保留，不宣称已过 `extra` 门禁

#### Scenario: 归属未签认即要求初始化
- **WHEN** 在 `WDDB-Q1`／`WDDB-Q2` 未裁决时要求把评审稿并入统一入口、配 `grants/` 并执行首版空库初始化
- **THEN** 保持 13 库／7 工程标识与 12 部署单元计数、送审口径与候选默认关闭状态，登记默认阻断与承接责任域，不勾选任何验收 Case

### Requirement: IWDB-06 交付边界与证据性质

本变更 MUST 先交付提案、增量规格、设计与任务（doc-only）；后续按授权 MUST 仅在两份 `schema.sql` 头部与[归档索引](<../../../../../归档索引.md>) `:52` 落地 `IWDB-01` 表述订正。MUST NOT 编写业务代码、历史迁移或回填，MUST NOT 改写[Definition API 正式版 V1.0](<../../../../../03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>)、部署配置与台账结论。

#### Scenario: 提案阶段被要求直接改 DDL
- **WHEN** 以[评审结论](<../../prompt.md>)的 P1/P2 结论要求在 `propose` 阶段立即删除冗余索引、补触发器或修改两份 SQL 正文
- **THEN** 只给出可复验的任务与实施口径，DDL 与台账改动留待后续阶段按 `IWDB-05` 顺序进行，四制品与严格校验只作材料完整性证据

#### Scenario: 严格校验或隔离空库被当作放行
- **WHEN** `openspec validate improve-dashu-workflow-definition-db --strict`、4/4 制品、8/8 任务、107 条链接与隔离临时空库单文件执行通过
- **THEN** 只证明材料完整与 DDL 自洽，不宣称 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、责任域联签、结构冻结、契约冻结、真实联验或生产放行

### Requirement: IWDB-07 既有门禁、归属与台账状态不动

[归档设计](<../../../archive/2026-12-29-dashu-workflow-definition-db/design.md#阶段边界与门禁移交>)的 `WDDB-G1`／`WDDB-G2` 两行 `GATE_PENDING`、`WDDB-Q1` 送审归属、13 库／7 工程标识、12 部署单元、候选默认关闭与 `P0-BG`／`REL-05` 状态 MUST 原样保留；归档四件套正文与[归档索引](<../../../../../归档索引.md>) 其它历史条目的旧表述 MUST NOT 被本变更改写，增量规格 MUST NOT 并入 `openspec/specs/`。

#### Scenario: 口径订正被误读为签认或冻结
- **WHEN** 头部注释与 `:52` 表述订正完成，并据此主张组件目录库已登记、结构已冻结或门禁已销项
- **THEN** 明确订正只影响活动文件表述，`WDDB-Q1`／`WDDB-Q2` 与两行 `GATE_PENDING` 不变，不把送审口径写成已签认结论

#### Scenario: 归档或合并增量规格
- **WHEN** 归档本变更或被要求把 `workflow-definition-db-conformance` 合并进 `openspec/specs/`
- **THEN** 按 `--skip-specs` 的既有 doc-only 口径保留增量规格不合并，`openspec/specs/` 仍只有 `control-panel-api-contract` 与 `workflow-definition-api`；归档不关闭任何 `GATE_PENDING` 门禁
