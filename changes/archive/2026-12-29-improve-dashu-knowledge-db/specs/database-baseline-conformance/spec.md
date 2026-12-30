# Spec Delta

## Purpose

规定代码目录 SQL 评审稿与技术方案、API 契约及数据库设计规范的一致性口径：权威摘要与正文摘要分工、约束兜底、同域引用裁决、失效与保留清理路径、文档命名同步及门禁顺序在归属签认前后均可判定、可复验，且不把评审稿写成已冻结基线。

## ADDED Requirements

### Requirement: IDB-01 权威版本摘要与正文摘要分工

`memory_version` MUST 与 `glossary_version` 一样持久化权威版本摘要 `digest`，取值 `sha256:` 加 64 位小写十六进制、必填，且 MUST NOT 与覆盖展示 UTF-8 字节的 `content_digest` 互代。`content_digest` 无论 `content` 是否为空 MUST 符合同一格式；`content` 与 `content_ref` 恰选其一及 `content` 非空时必填正文摘要的规则 MUST 保持。

#### Scenario: content_ref 分支返回精确版本与摘要
- **WHEN** 按[企业上下文模块 API 附件](<../../../../../../03-接口协议/02-服务 API 分册/模块附件/企业知识/大树企业上下文模块 API 接口详细设计 V1.0（评审稿）.md>) §4 沿原引用复核 `MEMORY` 条目的权限、精确版本及摘要
- **THEN** 该版本行有可返回的权威版本摘要，与 `version_id` 一并用于比较，`ref.digest` 不被 `content_digest` 或 `ETag` 替代，无法证明时按 §4 不复用

#### Scenario: 非法摘要或不完整版本行被拒绝
- **WHEN** 写入缺 `digest` 的记忆版本、`digest` 非 `sha256:` 加 64 位小写十六进制，或在 `content_ref` 分支把 `content_digest` 写成 `GARBAGE-NOT-A-DIGEST`
- **THEN** 由 `NOT NULL`、格式 CHECK 与独立摘要 CHECK 拒绝入库，不因 `content IS NULL` 使整条 CHECK 为真而放行

### Requirement: IDB-02 条件、类型与状态兜底

词库同义词 `synonyms` MUST 为 jsonb 数组或 NULL，不得存对象等非数组结构。持久命令 `CONFIRMED` 状态 MUST 有可重放稳定回执；同一可信源失效事件标识 `source_event_id` MUST NOT 在本域产生两行持久记录。幂等键域与同键异参 `409002` 的应用层判定口径 MUST 不变。

#### Scenario: 结构或状态不符的写入被数据库兜底
- **WHEN** 以 `{"not":"an array"}` 写入 `synonyms`、以 `CONFIRMED` 且 `receipt IS NULL` 写入持久命令，或重复提交同一 `source_event_id`
- **THEN** 分别由 `jsonb_typeof` 校验、状态条件兜底与部分唯一索引拒绝，不依赖应用先查再插

#### Scenario: 幂等重放仍按原键与原输入摘要查证
- **WHEN** 同一 `(environment_ref, tenant_id, actor_ref, kind, idempotency_key)` 重放同参或异参请求
- **THEN** `uk_context_operation_idempotency` 拒绝第二行，应用层按 `request_digest` 恢复原 200/201 回执或返回 `409002`，提交未知先按原键查证、不换键重做，每次重放重新验权

### Requirement: IDB-03 同域多态引用只登记裁决、不擅自加外键

`context_operation` 对两张版本表的 `entry_id`／`version_id` 成对稳定引用 MUST 保持单库内引用、零跨库外键；「候选目标可选不建跨表外键」与[数据库设计规范 V1.1](<../../../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §3 `:30` 的口径差 MUST 登记并由 `KDB-Q4` 裁决，裁决前 MUST NOT 改写 `fk_count=0` 的基线状态。

#### Scenario: 幽灵引用暴露已登记偏差
- **WHEN** 检查可引用 `ghost-entry`／`ghost-version` 的持久命令行，或要求立刻补两对可空组合外键
- **THEN** 只登记偏差与「按 `kind` 判定目标表」的备选、指名承接责任域，未经 `KDB-Q4` 裁决不补 FK、不建跨库引用、不宣称结构冻结

#### Scenario: 裁决后实施受作用域约束
- **WHEN** `KDB-Q4` 裁决采用按 `kind` 区分的两对可空作用域组合外键
- **THEN** 外键限于 `knowledge` 单库、含租户与环境作用域、空引用语义明确，跨租户误关联被拒，且不改变候选默认关闭与 13／7 归属计数

### Requirement: IDB-04 失效与保留清理路径可复核

失效、到期与创建时点的清理条件 MUST 有同序索引路径，且 MUST 提供代表性数据与参数下的执行计划核对；主键、唯一约束已有索引 MUST NOT 重复创建，方案 §4.3 明确排除的专用失效队列表与反向清单索引 MUST NOT 因清理效率新建。恢复对账仍从独立权威追到当前水位。

#### Scenario: 清理查询不再全表或全索引扫描
- **WHEN** 按 `invalidated_at`、到期时点或创建时点复核失效/保留清理与恢复对账的执行计划
- **THEN** 计划显示命中与清理条件同序的索引、扫描行数可核对，不出现因过期列仅在组合索引第 6/3 列而必须全索引扫描的路径

#### Scenario: 以扩表换清理效率被拒绝
- **WHEN** 为加速撤权清理提议新建上下文侧专用失效队列、反向清单索引或重复索引
- **THEN** 按方案 §4.3 与规范 §4 `:35` 拒绝，只在既有 3 张表内调整索引并记录写放大与维护成本

### Requirement: IDB-05 命名与文档口径同步不改写历史证据

代码目录评审稿 MUST 保持[最终裁决](<../../../2026-12-29-dashu-metering-db/prompt.md>)的 `./database/{库名}/schema.sql` 唯一现行口径；[归档索引](<../../../../../../归档索引.md>)及活动材料中的旧文件名表述 MUST 在归属签认后同步，归档四件套 MUST 作为历史证据保留不改。D6 措辞与部分唯一索引的冲突 MUST 登记为「同步措辞而非删索引」。

#### Scenario: 文件名漂移被当作结构缺陷
- **WHEN** 核对[归档设计](<../../../2026-12-29-dashu-knowledge-db/design.md#sql-基线评审稿生成本轮用户授权非冻结>)与归档索引仍写 `knowledge.sql`、磁盘实为 `schema.sql`
- **THEN** 判定为文档未同步、SQL 侧合规，同步索引与活动材料表述，不改归档四件套、不回退文件名、不解除门禁

#### Scenario: 按 D6 措辞删掉 UNIQUE 兜底
- **WHEN** 以 D6「由业务契约校验而不写成数据库约定」为由删除 `uk_glossary_version_active_term` 或改为应用先查再插
- **THEN** 按规范 §3 `:29` 拒绝并保留部分唯一索引，把差异登记为设计措辞待同步项，不以文档措辞裁定 DDL

### Requirement: IDB-06 门禁顺序与阶段边界

整改 MUST 按「`KDB-Q1`／`Q2`／`Q7` 归属签认 → 文档与 `grants/`／角色隔离证据 → `KDB-G4` 同条件复测」顺序推进；未签认前 MUST NOT 并入统一入口、执行空库初始化、改 `SERVICES`／`REVIEW_ZONES`／`check_layout.py` 或把 `knowledge` 写成第 14 个已登记逻辑库。`KDB-G1`–`G5` MUST 保持 `GATE_PENDING` 直到各责任域给出销项证据。

#### Scenario: 隔离空库自洽被当作放行
- **WHEN** `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 在隔离临时空库成功、反例通过且 `openspec validate improve-database --strict` 与 4/4 制品通过
- **THEN** 只证明 DDL 自洽与材料完整，不宣称 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、责任域联签、结构冻结、契约冻结、真实联验或生产放行，增量规格不并入 `openspec/specs/`

#### Scenario: 归属未签认即要求初始化
- **WHEN** 在 `KDB-Q1`／`Q2`／`Q7` 未裁决时要求把评审稿并入统一入口、配 `grants/` 并执行首版空库初始化
- **THEN** 保持 13 库／7 工程标识与 12 部署单元计数、候选默认关闭及 `CREATE SCHEMA` 无 AUTHORIZATION 的现状态，登记默认阻断与承接责任域，不勾选任何验收 Case

### Requirement: IDB-07 整改交付边界

本变更 MUST 先交付提案、增量规格、设计与任务；SQL 与既有文档的具体修改 MUST 在任务与门禁顺序下实施，MUST NOT 编写业务代码、历史迁移或回填，MUST NOT 改写[企业知识服务 API 正式版 V1.0](<../../../../../../03-接口协议/02-服务 API 分册/大树企业知识服务 API 接口详细设计-正式版-V1.0.md>)、部署配置与台账状态。

#### Scenario: 提案阶段被要求直接改 DDL
- **WHEN** 以[评审结论](<../../prompt.md>)的 P1/P2 结论要求在 `propose` 阶段立即修改 `schema.sql` 或归档材料
- **THEN** 只给出可复验的任务与实施口径，SQL 修改留待后续阶段按 `IDB-06` 顺序进行，四制品与严格校验只作材料完整性证据

#### Scenario: 口径冲突被静默改写成权威结论
- **WHEN** `Ref` 三字段压成单列 varchar、`context_operation` 设计侧推断表名或 `knowledge` 送审命名被表述为已签认契约
- **THEN** 按已登记的 D3／`KDB-Q4`／`KDB-Q7` 保留待决状态并分开登记差异，不以评审稿反推正式方案与协议
