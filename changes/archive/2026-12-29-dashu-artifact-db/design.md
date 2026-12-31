# Design

## Context

[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2.0.1 把统一成果 `dashu-artifact` 列为 12 个核心部署单元之一，§11「数据所有权及库表设计规范（强制）」`:1650` 规定「域内独立仓储和事务；跨域经小粒度 Go interface / 服务 API，不允许共享数据库直写、跨库 JOIN、跨库外键或分布式数据库事务」，控制面 API 编排服务默认无业务数据库，审计域不复制各域完整业务日志，Git／工作流定义／知识／制品／业务系统「各自拥有的…业务结果」按权限实时查询、仅保存稳定引用／不可变版本或证据摘要；`§4`「必须小事务、固定加锁顺序，禁止持锁调用网络」「同键同参返回原回执、同键异参拒绝，提交结果未知先查证，不能换键重做」「需可靠投递时才在所有者域中把业务状态和事务发件箱同事务写入」。[成果技术方案 V1.0 正式版](<../../../dashu-document/01-技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) §2 给出成果服务独占写入「成果批次、文件内容、文件版本、关系／版本谱系、提交／查证回执、访问票据、保留和对象清理状态」及禁止职责，§3.1/§3.2 给出 `Ref={id,version_id,digest}`、`sha256:<64 位小写十六进制>`、LP(x) 原键编码、`submission_key`／`commit_key` 与 `manifest_digest`／`request_digest`／`content_digest` 的分工，§4.2 给出批次与段状态机，§4.4 给出创建批次／封存受理／最终提交的统一锁序和原子事务，§4.5 给出跨纪元接管与原键查证，§6 给出当前权限、票据、版本续改与 head 决定，§7.1 `:584` 要求独立 PostgreSQL 15+ 数据库（建议 `dashu_artifact`、Schema `artifact`）、小写 snake_case、UUID 原生主键、有界 text 外部引用、`timestamptz` 时间、`bigint` 字节／正数、明确 CHECK／NOT NULL／作用域唯一键、空项目／父版本与缺失严格区分，并给出 18 行最小表粒度／关键字段表格、ER 关系与三行「跨纪元和来源权限新增逻辑持久化契约」；`:588` 写明「正式空库入口拟为 `dashu-ai-services/database/<工程标识>/<逻辑库>/artifact.sql`…当前尚未建立该正式基线」，且「以上逻辑记录可在数据库评审时合并或分表，不预设物理表数；正式 SQL 与 API、摘要编码及权限角色须同步冻结」。§7.2 给出 `artifact_migrator`／`artifact_metadata_rw`／`artifact_content_rw`／`artifact_content_ro`／`artifact_head_rw`／`artifact_proof_ro`／`artifact_retention`／`artifact_outbox` 与对象凭据的角色分工，§7.3 给出保留、清理、备份及恢复边界与「建议验收目标 RPO≤5 分钟、RTO≤60 分钟（评审候选）」。

[成果 API 分册 V1.0 正式版](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树统一成果服务 API 接口详细设计-正式版-V1.0.md>) 只用于稳定标识、幂等键域、状态轴、head 决定与回执语义对齐：`Idempotency-Key=submission_key`／`commit_key`、原 `stop_decision_ref` 作止写幂等键、14 项正式目录、`Operation.status=ACCEPTED|VERIFYING|SUCCEEDED|FAILED|RECOVERY_REQUIRED`、段 `PENDING|INTENT|VERIFIED|UNKNOWN`、`DRAINING`／`DRAINED` 关闭事实、A0 接纳保护 `HELD`／`RELEASED` 及同键异参 `409002`；字段及报文唯一正文仍在分册。[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) `:27-28` 记「14 个操作。接纳保护和决定交换仍待联合冻结，不计入目录」与[result-api 归档](<../archive/2026-12-28-result-api/design.md#open-questions>) 的 `R1`–`R8`／`RA-G1`–`RA-G5` 状态；[归档索引](<../../../dashu-document/归档索引.md>) `:38` 的统一成果行与 `:55` 的最终裁决口径用于门禁状态核对。

[数据库设计规范 V1.1](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 规定先定归属、设计分工与逐字段中文行上注释，§3/§4 规定作用域组合外键、约束兜底、小事务与幂等，§5/§6 规定首版空库、角色分离与敏感数据；其 §1／§5 的 `dashu-ai-services` 统一根 `<库名>.sql` 表述属最终裁决前的历史口径。[13 库归属映射](<../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) 13 行／7 工程标识不含 `artifact`；[目录治理 D2](<../archive/2026-12-28-database-directory-governance/design.md#d2-评审区三分与归位规则>) 把 `artifact` 与 `scheduler`／`evaluation`／`context`／`project`／`rd` 登记为 `_review/standalone/` 六份独立候选库 `schema.sql`，`Q3` 为「6 份独立候选库长期归属与升基线条件…候选默认关闭」、`Q6` 为评审区命名消歧；[DSL `Q6`](<../archive/2026-12-28-database-service-layout/design.md#open-questions>) 另记根级本地候选长期归属。[控制面 D3 归属表](<../archive/2026-12-29-dashu-control-panel-db/design.md#d3-库归属与持久化责任映射>) `:54` 只把「企业集成／知识／研发协作／统一成果」记为「各自权威或既有配置中心／按权限实时查询，不复制外部事实」。按[计量侧最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)，`dashu-ai-services` 仓与统一 `database/` 根已不存在，`<库名>.sql` 正式入口、13 份基线名与 `check_layout.py` 登记／跨仓改造清单一并废弃；代码仓 `./database/{库名}/schema.sql` 是唯一现行口径，[任务两库样板](<../archive/2026-12-29-dashu-task/design.md#d4-目录与-sql-命名契约最终裁决口径>) 与[最新一轮网关适配两库裁决](<../archive/2026-12-29-dashu-model-gateway-adapter-db/design.md#d4-目录与-sql-命名契约及历史口径差异>) 沿用同一口径。

现状证据：至本轮前工作区无 `` 目录、无 `database/artifact/schema.sql`、无 `*-db` 形态的成果库设计裁决；方案 §2.2 工程组织树把「数据库入口见 `dashu-ai-services/database/artifact/`，不在服务仓复制 SQL」写为注释，与最终裁决直接冲突。其余模块已有 12 份以上代码仓 `database/<库名>/schema.sql` 评审稿先例（[知识 3 表](<../../../dashu-knowledge/database/knowledge/schema.sql>)、[计量 8 表](<../../../dashu-metering/database/meter/schema.sql>)、[任务 14 表](<../archive/2026-12-29-dashu-task/design.md#库表清单业务事实级不是-ddl>) 等）。动机与范围见 `proposal.md`。

## Goals / Non-Goals

**Goals:**

- 给出 `artifact` 独立库归属与「独立候选库送审口径」、4 组 17 张精简首版表及不建表／候选清单，明确不改 12 部署单元与 13 库／7 工程标识计数、不写第 14 个已登记逻辑库。
- 给出代码仓 `database/<库名>/schema.sql` 唯一交付位置、历史入口口径差异、逐字段中文注释契约与 SQL 评审稿「评审稿，非冻结」状态。
- 给出作用域、业务唯一键、状态／摘要／条件必填不变量、统一锁序与事务幂等、跨纪元恢复、精简敏感数据与角色边界。
- 登记六类冲突、`ASDB-Q1`–`ASDB-Q5`、`ASDB-G1`–`ASDB-G3` 门禁与后续可复验计划；相对链接／锚点静态核对与隔离 PostgreSQL 空库单文件自洽复核只作为材料完整性证据。

**Non-Goals:**

- 不写业务代码、迁移脚本或初始化 DDL，不创建 `go.mod`、源码、测试或其他工程骨架，不改 `openspec/config.yaml`、[归档索引](<../../../dashu-document/归档索引.md>)、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 或任何正式方案／协议；SQL 评审稿按用户「补齐」授权按 [D4](design.md#d4-目录与-sql-命名契约及历史口径差异) 单独交付，见[实施核验记录](design.md#实施核验记录2026-12-29用户补齐授权)，不冒充初始化入口。
- 不执行正式空库初始化、回填、双读、角色重授、历史迁移合并、同条件复测或三分支真实联验；不启用候选、不归档本变更、不运行 `openspec` CLI（环境不可用）。
- 不改 13 库归属登记、12 部署单元清单、控制面公开 V1.0.10、成果 API 分册字段与报文、[result-api `R1`–`R8`／`RA-G1`–`RA-G5`](<../archive/2026-12-28-result-api/design.md#open-questions>)、`Q3`／`Q6` 送审状态、`P0-BG`／`REL-05`／`IDEM-02`／`REV-03`；不代责任域裁决 `Q3`／`Q6`，不勾选验收 Case。
- 不新增能力目录之外的第 14 库、第二套正式基线、独立 Deployment 或常驻服务工程；不把候选表、逐接口命令表或历史入口写成已实现结构。

## Decisions

### D1 单一权威与设计分层：方案定归属，SQL 定字段

以总体方案 V3.5、成果技术方案 V1.0 正式版 §2/§4.4/§6/§7、数据库设计规范 V1.1、服务分层／DDD／接口与事件／OpenSpec 约束、13 库归属映射、目录治理裁决与归档索引为唯一基准；成果 API 分册只用于 `Ref`、`proof_ref`、`submission_key`／`commit_key`、批次／段／操作状态轴、`DRAINED` 关闭事实、head 决定与回执语义对齐。设计只写库归属、核心关系、业务约束、事务边界与字段注释契约；字段类型、默认值、索引、约束名和注释正文由 `dashu-artifact/database/artifact/schema.sql` 维护，评审字典从 SQL 提取。方案 §7.1「逻辑模型，非正式 DDL」与「可在数据库评审时合并或分表，不预设物理表数」是收敛授权，不是字段来源；方案 §8/§9 的 A0–A7 工作包、§7.2 角色表与「建议 RPO≤5 分钟／RTO≤60 分钟」是评审候选或角色边界，不写成冻结数值。

**取舍／备选：** 备选「按 §7.1 表格 18 行逐行照搬成 18 张物理表并加 3 张契约表」会把「不预设物理表数」的逻辑记录固化为物理表数，且未合并 `inline_payload`／`object_part_fact` 的同类段事实，故不选；备选「以 API 分册 14 项操作逐接口建命令表」违反规范 §1「先定归属，再建表」与 §11「不按表数拆微服务」，故不选。

### D2 `artifact` 独立库归属与送审状态（Q3／Q6）

按成果方案 §7.1 与总体 §11，`dashu-artifact` 是独立 PostgreSQL 15+ 库（建议 `dashu_artifact`、Schema／库名 `artifact`）的事实所有者，成果批次、内容定位与段事实、不可变版本与谱系、提交／查证回执、访问票据、容量预占、密钥包封、保留与清理状态均闭合于该单库；[控制面零业务库裁决](<../archive/2026-12-29-dashu-control-panel-db/design.md>) 不变，控制面 BFF 零下游库凭据、零成果正文转存。独立数据库、所有者、连接、最小权限运行角色与本地事务，禁止跨库外键、JOIN、共享写账号与分布式事务；域外 `task_id`／`attempt_id`／`run_id`／`claim_id`／`employee_ref`／`device_ref`／`proof_ref`／`acceptance_id`／`invocation_id`／`model_ref`／`approval_ref`／`budget_ref` 只存稳定引用，由任务中心、Identity、计量、Engine 证据端等权威 API 在线校验；身份、引擎运行、任务终态、审批、计量账本不复制镜像。

**归属状态：** 该库不在[13 库归属映射](<../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) 13 行内，按[DCG `_review/standalone/` 六份独立候选库](<../archive/2026-12-28-database-directory-governance/design.md#d2-评审区三分与归位规则>) 含 `artifact` 与 `Q3`（6 份独立候选库长期归属与升基线条件）／`Q6`（评审区命名消歧）处理，结论为「送审口径，不是责任域签认、不写成第 14 个已登记逻辑库，交 `ASDB-Q1`／`ASDB-Q2` 待决」；12 核心部署单元、13 逻辑库／7 工程标识、[控制面 D3 归属表](<../archive/2026-12-29-dashu-control-panel-db/design.md#d3-库归属与持久化责任映射>) 与控制面公开 V1.0.10 计数不变。`artifact` 不挂控制面、不并入任何既有逻辑库、不因方案 §2.1 的「独立 Go 二进制／部署单元」新增第 13 个部署单元或独立 Deployment（`dashu-artifact` 本就是 §2.0.1 的 12 单元之一）。

**取舍／备选：** 备选「把成果库追加为第 14 个已登记逻辑库并写进 `SERVICES`」会在 `Q3`／`Q6` 未签认时替责任域裁决长期归属，故不选；备选「并入任务运行库或控制面只读投影以省一个连接池」违反方案 §2 数据所有权表与总体 §11 每域独立库／控制面零业务库，故不选。

### D3 精简首版表清单：4 组 17 张表

按[方案 §7.1 → 设计基线映射](design.md#方案-7--设计基线映射) 逐行覆盖 18 行最小表粒度与三行跨纪元持久化契约，收敛为 4 组 17 张首版表（业务事实级，见[库表清单](design.md#库表清单业务事实级不是-ddl)）：

1. **围栏／容量／批次**：`execution_fence`（不含 epoch 的执行提交围栏＋原写入关闭／止写事实）、`storage_quota`（独立容量作用域原子计数）、`submission`（确切执行正式批次与原坐标）、`storage_reservation`（批次原容量占用）。
2. **清单／段／操作／校验**：`submission_item`（锁定文件 slot＋来源集合摘要）、`upload_part`（固定项第 N 段预期值与已验证段事实，合并 `inline_payload`／`object_part_fact`）、`artifact_operation`（通用原阶段命令与稳定回执）、`content_verification`（一次已受理封存校验事实）。
3. **成果／版本／证明**：`artifact`（逻辑成果与当前 head）、`artifact_version`（不可变版本与谱系）、`commitment`（原批次提交证明）、`integrity_check`（完整性查证，只追加不覆盖原证明）。
4. **head／票据／密钥／保留**：`artifact_head_decision`（一条原 head 决定及终结回执）、`access_ticket`（一次原签发的引用与绑定）、`key_envelope`（受管密钥包封记录）、`retention_hold`（经核验保留／清理限制与接纳保护）、`retention_event`（一次可核对销毁／回收事实，兼清理日志与防重墓碑）。

`execution_fence`／`integrity_check`／`source_set_digest`／`retention_hold.acceptance` 类字段为设计侧事实名，物理表名与字段由 SQL 与责任域确认，交 `ASDB-Q3`；不预设物理表数、不按方案 §7.1 ER 图逐个节点建表、不新增正式状态枚举。

**取舍／备选：** 备选「保留独立 `inline_payload.ciphertext bytea` 与 `object_part_fact` 两张字节／对象事实表」会把对象字节全文与密文正文引入数据库，违反「不存对象字节全文／成果明文正文／供应商原始报文」的精简口径，且把同类段事实拆成两次事务，故合并进 `upload_part` 的可核对摘要／对象版本列；备选「把 `audit_outbox` 纳入首版」违反方案 §7.1「无真实必要投递时不另造中心事件账本」与总体 §11「不预建控制面的全局事务事件库」，只登记为候选默认关闭。

### D4 目录与 SQL 命名契约及历史口径差异

沿用[计量侧最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)与[任务 D4 样板](<../archive/2026-12-29-dashu-task/design.md#d4-目录与-sql-命名契约最终裁决口径>)：以 `dashu-artifact/database/artifact/schema.sql`（即模块代码根 `./database/{库名}/schema.sql`）为唯一交付位置，一库一目录、目录名为 Schema 名、文件名统一 `schema.sql`、逐字段中文行上注释齐备；所有环境共用同一套结构口径，环境差异只限连接、账号、凭据与授权。`dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 正式空库入口、13 份基线名、`check_layout.py` 的 `SCHEMAS`／`SERVICES`／expected／`extra` 登记与[跨仓改造清单](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#正式入口命名约定变更2026-12-29-用户裁决>) 均已废弃，不恢复跨仓脚本、不设 `candidate/`／`_review/`／评审索引、不另写第二套基线。

方案 §7.1 `:588`「正式空库入口拟为…当前尚未建立该正式基线」、§2.2「数据库入口见 `dashu-ai-services/database/artifact/`，不在服务仓复制 SQL」、[数据库设计规范 V1.1 §1](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) 把代码目录 `schema.sql` 称为评审稿、[目录治理 `_review/standalone/artifact/schema.sql`](<../archive/2026-12-28-database-directory-governance/design.md#d2-评审区三分与归位规则>) 的独立候选库文件名，均属最终裁决前或与最终裁决冲突的历史口径：只登记差异，不静默改写正式方案／规范，交 `ASDB-Q2`。SQL 评审稿头部标「评审稿，非冻结」、依据与唯一现行口径，不冒充正式空库初始化入口、不启用候选、不改 `openspec/config.yaml`；仅创建 `dashu-artifact/database/artifact/` 两个最小目录，不建 `go.mod`、源码、测试或工程骨架。

**取舍／备选：** 备选「恢复统一根 `artifact.sql` 以兼容 `check_layout.py`」会推翻最终裁决并制造第二套入口；备选「把 `_review/standalone/artifact/schema.sql` 直接升为正式基线」等于替责任域裁决 `Q3`／`Q6`，故都只登记不执行。

### D5 字段级中文注释契约

凡 17 张首版表的每个字段 MUST 在 `database/artifact/schema.sql` 正上方紧贴一行中文 `--` 注释「含义和用途；取值：范围、单位、是否可空等」。须写出：批次 `RESERVED`／`RECEIVING`／`VERIFYING`／`COMMITTED`／`QUARANTINED`／`RECOVERY_REQUIRED` 与段 `PENDING`／`INTENT`／`VERIFIED`／`UNKNOWN`、操作 `ACCEPTED`／`VERIFYING`／`SUCCEEDED`／`FAILED`／`RECOVERY_REQUIRED`、围栏 `OPEN`／`ACCEPTED`／`CLOSED`／`RECOVERY`、head 决定 `APPLIED`／`CONFLICT`／`REJECTED`／`UNKNOWN`、保留 `ACTIVE`／`RELEASED` 与清理 `INTENDED`／`DELETED`／`UNKNOWN`／`REJECTED` 等枚举与单向迁移；`sha256:` 加 64 位小写十六进制（共 71 字符）的摘要格式；`_bytes` 字节／`_ms` 毫秒单位与正整数 epoch；UTC `timestamptz` 时点及 `expires_at > issued_at`／`deadline_at > created_at` 一类窗口；`PENDING` 时为空的密钥／nonce／算法字段、VERIFIED 时必填的密文摘要／实际长度／验证时点、父版本 Ref 三列互斥、首次期望 head 明确为空、`root_version_id` 仅 WORKFLOW/RELEASE 必填等条件必填；以及「由业务契约校验而非 DDL 限定」的部分（LP(x) 编码派生、清单按 slot 升序连续、身份与设备绑定、锁序与资格有效期、RPO／RTO、角色授权）。覆盖由 `check_column_notes` 口径逐字段校验；`COMMENT ON TABLE` 保留但不替代行上注释，不以 `COMMENT ON COLUMN` 替代，不在设计文档维护第二份手写字段字典，候选与评审稿不因签认状态豁免覆盖要求。

**取舍／备选：** 备选「等 `Q3`／`Q6` 签认后统一补注释」会让首版基线的状态、单位与摘要语义不可判定；备选「在设计里写字段字典」违反规范 §1 设计分工，故均不选。

### D6 作用域、唯一性与状态／摘要不变量

作用域由可信服务上下文 `tenant_id`／`environment_ref` 与稳定对象标识构成，不由报文自报身份；作用域组合主键／唯一键／组合外键贯穿 17 张表，域外只存稳定引用。`execution_fence` 按「租户＋环境＋task＋attempt＋source_kind＋purpose＋source_execution_id」（**不含 epoch**）唯一，保证同一执行多个纪元不得同时产生可接纳正式批次；`submission` 按含 `execution_epoch` 的原坐标与 `submission_key` 双唯一；`submission_item` 按作用域＋`submission_id`＋`slot` 与作用域 `upload_id` 唯一，`ROOT_RESULT` 每 WORKFLOW 正式批次恰一由部分唯一索引兜底；`upload_part` 按作用域＋`upload_id`＋`part_no` 唯一且与 `submission_id` 以四列组合外键绑定冻结清单项；`artifact_operation` 按作用域＋`caller_ref`＋`kind`＋`idempotency_key` 唯一；`commitment` 一批次／一操作恰一证明；`artifact_head_decision` 按作用域＋`decision_ref` 与作用域＋`caller_ref`＋`idempotency_key` 唯一，目标版本由四列组合外键限定属于同一逻辑成果；`access_ticket` 按作用域＋`employee_ref`＋`device_ref`＋`ticket_key_ref` 唯一且绑定确切版本；`retention_event.operation_key` 提供永久防重墓碑。

`head_version_id` 初始为空、仅经明确允许且条件匹配的 CAS 推进，不在最终提交事务推进 head；原坐标、冻结清单、请求摘要、已提交证明、原回执与版本事实不可改写；`sha256:` 摘要格式由 CHECK 兜底，`content_digest` 不是 JSON 规范摘要／对象 ETag／加密摘要；`_bytes` 为非负 bigint，epoch ≥1；`project_ref`／父版本三列／`expected_head_version_id`／`root_version_id`／`output_digest`／`retain_until` 等真实可空值与缺失严格区分并有互斥约束，不用空串、零值、伪造日期或未知填零代替未知事实。用 `NOT NULL`／`UNIQUE`／`CHECK` 与 `pk_/uk_/ck_/fk_` 命名约束及作用域组合外键兜底，不用可空列绕过唯一性。

**取舍／备选：** 备选「用 `jsonb` 扩展字段承载来源集合、段摘要或容量计数」会把业务唯一键与授权字段藏进 `jsonb`，违反规范 §2 `:25`；备选「用含 epoch 的唯一键单独保证跨纪元互斥」直接违反方案 §4.5.1「不能仅依赖含 epoch 的唯一键」，故均不选。

### D7 事务、幂等、锁序与并发裁决

遵循方案 §4.4 统一锁序「若涉及存储额度，先按固定作用域顺序锁配额行，再锁 `submission` 父行 → 按 ID 顺序锁所涉逻辑 `artifact` → 冻结清单项／段／操作及 hold（各按稳定主键顺序）」，小事务、固定加锁顺序、禁止持锁调用网络；提交任务先持久接纳 `COMMIT` 原操作返回 `202`，锁外验证全部 `VERIFIED` 段、顺序、完整文件 SHA-256、扫描、对象版本和可读性，一项错误不得部分提交；最终短事务锁后重查原回执、原清单、活动资格证据时间、全段版本及本地 hold，只在完整性满足时同事务追加逻辑成果／版本／文件内容定位／清单项版本关联／`commitment`／额度转占用／原操作状态；不在此事务推进 head。原子事务不拆成两个角色的数据库连接分别提交；跨角色父行锁与只准指定状态转换等列级 grant 无法约束的动作，按方案 §7.2 由窄事务函数或等价数据库约束在评审中另裁，本轮不生成函数、不授宿主所有权。

幂等键域为「租户＋环境＋稳定服务调用方＋操作种类＋原幂等键」（创建 `submission_key`、封存 `commit_key`、止写 `stop_decision_ref`、head 决定 `decision_ref`／`idempotency_key`），规范化 `request_digest` 绑定 Path、原键与规范化 Body、排除动态 token／时钟／追踪头；同键同参在重新核权后返原回执、同键异参 `409002`、提交未知按原键／原执行坐标主库查证，不换键重做、不重发事务外副作用。段未知保留 `UNKNOWN` 与 hold，取消不改写既成 `COMMITTED` 事实；跨纪元恢复只授权指定原坐标，主备切换须保证已确认提交不丢失并隔离旧主，从旧备份恢复后先封写、逐原键／原版本查证并核对撤权／删除／票据期限。RPO≤5 分钟／RTO≤60 分钟与原命令防重、票据幂等摘要「至少 7 天」均为方案 §7.3 评审候选，交 `ASDB-Q5`，不冻结数值。

**取舍／备选：** 备选「在行锁内调用任务中心资格端／Engine 证据端／对象或 KMS」违反规范 §4 与方案 §4.4 锁外核验；备选「以 `PUBLISHED` 或按时间排序挑选 head 代替治理 CAS」违反方案 §4.2／§6.3，故均不选。

### D8 精简、敏感数据与差异／门禁移交

不因 18 行逻辑记录、14 项正式目录、A0–A7 工作包或三分支专属字段扩表；后续加表按规范 §5「上线后的结构变更」另评。不存明文密钥／凭据、包封密钥字节、成果明文正文、对象密文字节正文、可访问 URL、供应商原始报文、模型／提示词／工具正文、敏感全文日志、跨域镜像或第二主数据源；业务、审计与技术日志分离。生产／非生产库、账号、凭据隔离；迁移与运行角色分离、只读角色不获写能力、列级 grant 不为锁行放宽为整表任意 UPDATE，最终 grant／函数／角色与回滚按方案 §7.2 以正式空库 SQL 和无所有权登录角色验证，本轮不重授角色。归属冲突（Q3／Q6）、方案正式版与评审稿状态、目录与历史入口口径冲突、协议待联签（`R1`–`R8`／`RA-G1`–`RA-G5`、14 项正式目录与 3 个默认关闭候选）、门禁冲突（`DG/CG/CPDB/HWDB/WDDB/KDB/RDB/TDB/MDB/MGADB-G*`、`P0-BG`／`REL-05`／`IDEM-02`／`REV-03`）与历史证据冲突分开登记，交 `ASDB-Q1`–`ASDB-Q5` 与 `ASDB-G1`–`ASDB-G3`，均 `GATE_PENDING`；增量规格不并入 `openspec/specs/`，归档 ≠ 解除 ≠ 启用。

**取舍／备选：** 备选「以严格校验通过、四制品齐全或隔离库单文件加载通过作为结构冻结」混淆材料完整性与责任域签认；备选「顺手把 W1 止写／接纳保护、私有线规与 `audit_outbox` 候选一并定版」跨责任域且超出 doc-only，故均不选。

## 库表清单（业务事实级，不是 DDL）

> 本节只登记「必须保存的事实」「业务唯一键与作用域」「并发约束与裁决」，不定义字段类型、默认值、索引名、约束实现或注释正文；事实名以 `lower_snake_case` 表达，最终以 `dashu-artifact/database/artifact/schema.sql` 及从 SQL 提取的评审字典为准（规范 §1/§2）。「基线状态」列：*首版*＝目标空库评审稿结构；*候选*＝设计登记但默认关闭。`execution_fence`／`integrity_check` 与合并字段名属设计侧事实名，物理名与字段交 `ASDB-Q3` 确认。

### A · 执行围栏、容量作用域与提交批次

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `execution_fence` | 不含 epoch 的原执行坐标、当前／原纪元、可接纳批次、止写决定／关闭引用／受理时点／排空时点、恢复决定引用、围栏状态 | 「租户＋环境＋task＋attempt＋source_kind＋purpose＋source_execution_id」唯一（不含 epoch）；`fence_id` 作用域主键 | 原批次关闭、后继提交许可与最终提交在同一成果库锁序下互斥校验；`DRAINING` 不写成 `DRAINED`；恢复决定只授权指定原坐标，旧纪元不得改写原证明 | 首版 |
| `storage_quota` | 获准容量作用域、策略引用、字节／对象数上限与预占／占用原子计数 | 作用域＋`quota_scope_ref` 唯一 | 锁行后复核非负计数与上限；额度耗尽拒绝新增，不篡改模型周期硬额度 | 首版 |
| `submission` | 确切执行正式批次与原坐标、可信提交方／员工／持有者／配置／策略引用、原 `submission_key`／`manifest_digest`／`request_digest`、批次状态、截止时点 | 作用域＋`submission_id`；原坐标（含 epoch）唯一；作用域＋`submission_key` 唯一；围栏与配额由作用域组合外键绑定 | 创建批次、冻结清单项、容量预占与命令回执同事务；唯一索引兜底并发，冲突后按原键读取新快照、不产生第二批次；原坐标／清单／摘要不可改 | 首版 |
| `storage_reservation` | 批次原容量占用、预占／转占用计数、状态、策略引用 | 作用域＋`submission_id` 唯一；配额与批次均由组合外键绑定 | 先锁配额行再锁批次父行；创建预占、提交转占用、可信物理清理后释放原子执行；未知保留预占、不重复释放 | 首版 |

### B · 冻结清单项、段事实、原操作与封存校验

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `submission_item` | 锁定文件 slot、`upload_id`、受控名称／媒体类型／角色、字节数与内容摘要、存储分支、分段长度／段数、确切父版本 Ref 三列、来源集合摘要与策略引用、最终版本引用 | 作用域＋`submission_id`＋`slot`；作用域 `upload_id` 唯一；`ROOT_RESULT` 每 WORKFLOW 正式批次恰一（部分唯一） | 完整清单与父版本冻结后不可改；父版本三列同时为空或同时非空；最终版本引用只由提交事务按锁序回填，不设循环外键 | 首版 |
| `upload_part` | 固定项第 N 段预期长度／明文摘要、存储分支、段写态、密钥／包封／nonce／算法引用、私有对象键与版本、密文摘要与实际长度、意图／验证时点、唯一写者围栏 | 作用域＋`upload_id`＋`part_no`；四列组合外键绑定「批次＋upload」的冻结清单项 | 创建时冻结全部预期值；`PENDING→INTENT→VERIFIED` 一次性迁移或 `UNKNOWN`；`INTENT`／`VERIFIED` 条件必填互斥；同段异参拒绝、nonce 不复用；合并 `inline_payload`／`object_part_fact` 的事实，不存字节正文 | 首版 |
| `artifact_operation` | 原阶段命令、稳定服务调用方／种类／原幂等键、规范化请求摘要、批次引用、状态／原 HTTP 状态、持久回执、快照版本、限期验证租约、失败码 | 作用域＋`operation_id`；「作用域＋`caller_ref`＋`kind`＋`idempotency_key`」唯一；批次组合外键绑定 | 创建与最终提交的原回执原子写入；同键同参返原回执、异参拒绝、未知按原键查证；非 owner 不读；回执不装内容／票据 URL／秘密；操作恢复不生成新业务提交 | 首版 |
| `content_verification` | 一次已受理封存的文件校验事实：验证围栏、清单／内容／段事实摘要、扫描策略／证据引用、结论、校验时点 | 作用域＋`submission_id`＋`slot`＋`operation_id`；组合外键绑定清单项与原操作 | 只追加，绑定固定段版本／顺序与认证校验结果；最终提交须引用当前验证围栏和合规结果，不混用其他文件证据；未验证不生成承诺 | 首版 |

### C · 逻辑成果、不可变版本与提交证明

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `artifact` | 逻辑成果稳定标识、归属主体／精确项目引用、当前获准 head、创建／变更时点 | 作用域＋`artifact_id` 唯一 | head 初始为空、仅经 head 决定 CAS 条件推进，不按时间排序挑选版本；元数据操作与实际读权独立 | 首版 |
| `artifact_version` | 不可变版本、所属逻辑成果、产出批次／slot、续改父版本、来源父 Ref、内容摘要／字节数／媒体类型／受控名称、内部对象定位引用 | 作用域＋`version_id`；作用域＋`artifact_id`＋`version_id`；作用域＋`submission_id`＋`slot`；组合外键绑定成果／清单项／同域父版本 | 禁止改写内容／来源／父版本；并发续改可各自形成不可变历史分支；对象定位只内部读取；不存可访问 URL | 首版 |
| `commitment` | 独立 `proof_ref`、批次／原操作引用、清单摘要、根版本／输出摘要、授权／扫描／验证围栏证据引用、提交时点 | 作用域＋`proof_ref`；作用域＋`submission_id` 与作用域＋`operation_id` 各唯一；组合外键绑定批次与操作 | 证明和版本／关联同事务；只追加，按原坐标或 `proof_ref` 主库查证；明细由被冻结关联的 Ref 重建；完整性查证不覆盖原证明 | 首版 |
| `integrity_check` | 按查证操作记录的确切 proof、版本集合摘要、保留状态修订、校验结论、证据引用、查证时点与截止 | 作用域＋`check_id`；作用域＋`proof_ref`＋`evidence_ref` 唯一；组合外键绑定原证明 | 只追加，不能覆盖原 `commitment`；使用者核对适用范围及时效；历史审计无需创建新的完整性查证 | 首版 |

### D · head 决定、票据、密钥包封与保留清理

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `artifact_head_decision` | 一条原 head 决定、调用方／幂等键／请求摘要、期望 head 版本与摘要、目标新 head 版本与摘要、已接纳任务／尝试、授权证据、终结状态／HTTP 状态／回执、记录时点 | 作用域＋`decision_ref`；作用域＋`caller_ref`＋`idempotency_key`；四列组合外键限定目标版本属于同一逻辑成果 | 任务中心独立终态接纳事务之后发出，不持治理数据库锁；锁外核验后锁内按 §4.4 顺序 CAS；首次期望 head 明确为空；同键同参且仍获查证权只返回第一次决定结果，不二次更新 head | 首版 |
| `access_ticket` | 一次原签发：主体／设备／项目引用、确切 `artifact_id`／`version_id`／`digest`、唯一动作、原签发键稳定引用、请求摘要、签发时点与绝对截止 | 作用域＋`ticket_id`；作用域＋`employee_ref`＋`device_ref`＋`ticket_key_ref`；组合外键绑定确切版本 | 原期限永不更新，不存令牌／明文 URL；同键仅当目前有权返回原受管固定 URL；过期票据仍保留防重记录，不因 TTL 删除后重签原键 | 首版 |
| `key_envelope` | 受管密钥版本、包封材料稳定引用、算法与版本、创建时点 | 作用域＋`envelope_id`；作用域 `wrapped_key_ref` 唯一 | 只使用受管包封密钥，不存明文内容密钥或包封字节；轮换保留原版本能力，新增或获准重包封不改原内容摘要 | 首版 |
| `retention_hold` | 经核验保留／清理限制、被保护对象引用、原因种类、获准决定引用、状态、接纳保护回执与截止、保留截止、记录／变更时点 | 作用域＋`hold_id`；作用域＋`subject_ref`＋`kind`＋`decision_ref` 唯一 | 合并 A0 接纳保护事实；原未知、在途、恢复占用、法规／审计要求均阻止内容销毁；持久获准决定，禁止普通运行角色自行解除；A14 原决定出证后才释放 | 首版 |
| `retention_event` | 一次可核对销毁／回收事实：精确私有对象／版本引用、决定引用、原清理命令键、状态、证据引用、记录时点 | 作用域＋`event_id`；作用域 `operation_key` 唯一（永久防重墓碑） | 只追加不可改；销毁前原许可、意图、物理结果未知按原键查证；最小化墓碑不保留正文；锁外按精确私有对象版本删除，再锁后记录可信原键回执 | 首版 |

## 方案 §7 → 设计基线映射

| 方案 §7.1 行／契约 | 设计基线 | 说明 |
|---|---|---|
| `submission`／一个确切执行正式批次 | A 组 `submission` | UK 原坐标（含 epoch）与 `submission_key`；按状态＋截止／工作队列索引 |
| `submission_item`／一个锁定文件 slot | B 组 `submission_item` | 合并「成果来源事实」为 `source_set_digest`／`source_policy_ref`，不建逐来源明细表 |
| `upload_part`／固定项第 N 段 | B 组 `upload_part` | 合并 `inline_payload`／`object_part_fact` 的可核对事实，不存密文字节正文 |
| `inline_payload`／一个小段密文 | B 组 `upload_part`（`storage_kind=INLINE`） | 只保留认证摘要／实际长度／验证时点，密文正文由受管对象／加密侧承载 |
| `object_part_fact`／已验证大段确切对象版本 | B 组 `upload_part`（`storage_kind=OBJECT`） | 保留私有 `object_key`／`object_version`／`cipher_digest`／`stored_size_bytes`，不存 URL 或凭据 |
| `artifact`／逻辑成果 | C 组 `artifact` | head 初始为空，仅 CAS 条件推进 |
| `artifact_version`／不可变版本 | C 组 `artifact_version` | UK 作用域＋submission＋slot，同域组合外键；父版本自引用外键 |
| `artifact_operation`／原阶段命令回执 | B 组 `artifact_operation` | 通用持久命令去重，覆盖创建／封存／止写等原键，不建逐接口命令表 |
| `artifact_head_decision`／原 head 决定及终结回执 | D 组 `artifact_head_decision` | scope＋decision_ref 与 scope＋caller＋key 双唯一；目标版本四列组合外键 |
| `content_verification`／一次已受理封存校验事实 | B 组 `content_verification` | 只追加，最终提交引用当前验证围栏 |
| `storage_quota`／独立存储容量作用域 | A 组 `storage_quota` | 非模型周期硬额度；按批准作用域原子计数 |
| `storage_reservation`／批次原容量占用 | A 组 `storage_reservation` | 预占→占用→释放均持配额行与批次父行 |
| `commitment`／原成果批次提交证明 | C 组 `commitment` | 一批次一证明，只追加，明细由 Ref 重建 |
| `access_ticket`／一次原签发 | D 组 `access_ticket` | 存引用与绑定，不存令牌／明文 URL，原期限永不更新 |
| `key_envelope`／被保护的内容密钥 | D 组 `key_envelope` | 只存受管密钥版本与包封材料引用，不存明文密钥或包封字节 |
| `retention_hold`／经核验保留或清理限制 | D 组 `retention_hold` | 合并 A0 接纳保护 `HELD`／`RELEASED` 事实 |
| `retention_event`／销毁／回收事实 | D 组 `retention_event` | 清理日志与永久防重墓碑合并为一张最小元数据表 |
| `audit_outbox`／本域需可靠投递的业务事件 | 候选，默认关闭 | 方案 §7.1「无真实必要投递时不另造中心事件账本」；交 `ASDB-Q3` |
| 契约「执行提交围栏」 | A 组 `execution_fence` | 不含 epoch 唯一，合并 §4.4 止写关闭与 `DRAINING`／`DRAINED` 事实 |
| 契约「成果来源事实」 | B 组 `submission_item` 来源集合摘要 | 每个冻结 slot 一组来源记录与集合摘要，最终版本引用同一集合 |
| 契约「完整性查证」 | C 组 `integrity_check` | 只追加，不覆盖原 `commitment` |
| §7.2 角色与部署密钥 | [D6](design.md#d6-作用域唯一性与状态摘要不变量)／[D7](design.md#d7-事务幂等锁序与并发裁决)／[D8](design.md#d8-精简敏感数据与差异门禁移交) | 角色分工与窄事务函数属评审门禁，不在本轮授权／建函数 |
| §7.3 保留、清理、备份及恢复 | [事务边界与并发裁决](design.md#事务边界与并发裁决)／`ASDB-Q5` | RPO／RTO 与防重保留窗口为评审候选，不冻结数值 |

## 不建表清单与候选状态

| 不建对象 | 依据与替代 | 状态 |
|---|---|---|
| 任务终态／尝试／领取、员工与组织身份镜像、设备凭据、审批决议副本、计量账本／费率／预占镜像、Engine run／epoch／检查点、工作流定义原文 | 方案 §2 数据所有权表、总体 §11「控制面行为」与规范 §1 `:9` 优先访问权威 API | 拒绝，不入库 |
| 成果明文正文、对象密文字节正文／小段 `ciphertext bytea`、可访问 URL、厂商密钥／Bearer／包封密钥字节、供应商原始请求／响应报文、模型／提示词／工具正文 | 方案 §7.1「数据字典的逻辑必填与隐私」、§8.3 日志边界与规范 §6 `:48` | 拒绝，不入库 |
| 逐接口私有操作命令表（按 14 项正式目录／A0 17 个 operationId 扩表）、全局事件收件箱 `audit_outbox`、平行统计库、只读投影表、第二主数据源 | 方案 §7.1「不预设物理表数」「无真实必要投递时不另造中心事件账本」与规范 §4 `:37` | 拒绝，不入库；通用 `artifact_operation` 承载持久命令 |
| 逐 slot 来源记录明细表、独立 `inline_payload`／`object_part_fact` 字节表、独立止写关闭表、独立接纳保护表、独立版本保护表 | 按「合并同类事实」并入 `submission_item`／`upload_part`／`execution_fence`／`retention_hold` | 合并，不另建 |
| W1 原写入关闭与接纳保护候选、私有受众／25 项权限动作登记、3 个默认关闭私有候选 | [result-api 归档 `R1`–`R8`／`RA-G1`–`RA-G5`](<../archive/2026-12-28-result-api/design.md#open-questions>)、接口评审状态清单 `:27-28`；联签前不注册监听、不启用 | 候选，默认关闭 |
| `audit_outbox` 事务发件箱、逐接口投递状态、中心事件账本 | 确需可靠投递时由所属域同事务写入；本轮无真实必要投递需求 | 候选，默认关闭 |
| `dashu-ai-services/database/<工程标识>/<逻辑库>/artifact.sql`、`<库名>.sql` 正式入口、`_review/standalone/artifact` 候选升基线、`check_layout.py` 新增登记 | [计量侧最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)、[目录治理 D2](<../archive/2026-12-28-database-directory-governance/design.md#d2-评审区三分与归位规则>) `Q3`／`Q6` | 历史证据／废弃口径，不作目标入口 |

## 事务边界与并发裁决

| 场景 | 裁决 |
|---|---|
| 创建批次 | 按原键读主库；同参且仍获权交付原回执、异参拒绝；新键只在新执行和当前准入通过时创建。插入 `submission`、冻结清单项、容量预占、创建命令回执同事务；唯一键兜底并发，冲突后按新快照读原键 |
| 分段写入 | 小段密文与段事实由 content 写角色同一连接事务提交；大对象在锁外单次条件创建并读证确切版本后提交段事实；段状态 `PENDING→INTENT→VERIFIED` 一次性推进，重放只读现有事实 |
| 封存受理与最终提交 | 先持久接纳 `COMMIT` 原操作返回 `202`；锁外验证全段、顺序、完整 SHA-256、扫描、对象版本与可读性；最终短事务按统一锁序重查原回执、原清单、资格证据时间、全段版本及 hold，同事务追加成果／版本／定位／`commitment`／额度转占用／操作状态，不推进 head |
| head 决定 CAS | 任务中心独立终态接纳事务后发出；锁外核验已接纳准确 Ref、原决定绑定、当前来源／项目权限与可读性，锁内按 §4.4 顺序与期望 head 条件原子提交 CAS 与终结回执，只追加 |
| 容量预占／转占用／释放 | 先按固定作用域顺序锁配额行，再锁批次父行；非负计数与上限锁内复核；未知保留预占，可信物理清理后才释放 |
| 保留与清理 | 短事务按统一锁序复核 hold、无在途写与已批准保留窗口；持久登记不可复用的清理意图、关闭新写入／封存／普通读／票据闸门；锁外按精确私有版本删除，再锁后记可信原键回执并释放配额 |
| 查证与恢复 | 按原 `submission_key`／`commit_key`／`operation_id`／`proof_ref` 主库只读查证；未知保留原意图与 hold，不换键重跑、不推断未写、不重发外部动作；跨纪元恢复只授权指定原坐标 |
| 跨库／跨域／角色 | 成果单库本地事务；与 Identity、任务中心、Engine、计量、对象、KMS、扫描无分布式事务，外部调用在事务外；跨角色父行锁与状态转换由窄事务函数或等价约束另评，迁移／运行／只读角色分离 |

## 字段级中文注释契约

按 [D5](design.md#d5-字段级中文注释契约)，`dashu-artifact/database/artifact/schema.sql` 中每个字段正上方紧贴一行中文 `--` 注释「含义和用途；取值：范围、单位、是否可空等」，覆盖 17 张首版表的全部字段；状态枚举与迁移、`sha256:` 摘要格式、`_bytes`／`_ms` 单位、UTC 时点、条件必填与由业务契约校验的部分一同写出。注释覆盖由 `check_column_notes` 口径逐字段核验，列入 `ASDB-G1` 销项证据；`COMMENT ON TABLE` 保留但不替代行上注释，不用 `COMMENT ON COLUMN` 替代，设计文档不维护第二份手写字段字典，评审稿与候选状态不豁免覆盖要求。SQL 头部注明「评审稿，非冻结」、依据、唯一现行口径、不冒充正式空库初始化入口、不启用候选、对象限于 `artifact` 单库。

## 方案问题与协议问题登记

| 类别 | 问题 | 承接责任域 | 默认阻断 |
|---|---|---|---|
| 归属冲突 | `artifact` 不在[13 库归属映射](<../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) 13 行内，按[DCG `_review/standalone/`](<../archive/2026-12-28-database-directory-governance/design.md#d2-评审区三分与归位规则>) 独立候选库与 `Q3`／`Q6` 处理，未签认；方案 §7.1 只给「建议 `dashu_artifact`、Schema `artifact`」 | 统一成果／运维／数据库负责人／安全 | 不改 12 部署单元与 13 库／7 工程标识计数、不写第 14 个已登记逻辑库、不改归属登记、不挂控制面、不启用候选升基线，交 `ASDB-Q1` |
| 方案正式版与评审稿状态 | 成果技术方案与 API 分册均为「正式版 V1.0」但文首明确「文档定版不等于所有线规冻结、实施准入或生产放行」；方案 §7.1 自述「逻辑模型，非正式 DDL」「当前尚未建立该正式基线」「正式 SQL 与 API、摘要编码及权限角色须同步冻结」；本轮 SQL 仍标「评审稿，非冻结」；[数据库设计规范 V1.1](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)、[领域驱动设计规范](<../../../dashu-document/02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>) 等仍为评审稿 | 统一成果／接口／数据库／安全责任域 | 不把正式版文档状态或评审稿当实施规格，不宣称结构冻结、契约冻结或开发准入，不改字段与报文，交 `ASDB-Q2` |
| 目录口径冲突 | 方案 §7.1 `:588` 与 §2.2 写 `dashu-ai-services/database/.../artifact.sql`，规范 §1／§5 写统一根 `<库名>.sql` 且称代码目录 `schema.sql` 为评审稿，[目录治理](<../archive/2026-12-28-database-directory-governance/design.md#d2-评审区三分与归位规则>) 记 `_review/standalone/artifact/schema.sql` 独立候选，最终裁决为模块代码仓 `./database/{库名}/schema.sql` | 统一成果／数据库负责人／运维 | 不改正式方案与规范、不恢复统一根或 `check_layout.py` 登记、不写第二套基线、不执行正式空库初始化，交 `ASDB-Q2` |
| 协议待联签 | [result-api 归档 `R1`–`R8`／`RA-G1`–`RA-G5`](<../archive/2026-12-28-result-api/design.md#open-questions>)、14 项正式目录、A0 机器稿 17 个 `operationId`、3 个默认关闭候选、25 项权限动作、W1 原写入关闭与 A0 接纳保护／决定交换、私有受众与错误码仍待联合冻结 | 统一成果／任务中心／Engine／Worker／LOCAL／Identity／统一权限／计量 | 候选默认关闭、不注册监听、不启用私有线规、不把送审口径写成已签认，不勾选验收 Case |
| 门禁冲突 | `DG/CG/CPDB/HWDB/WDDB/KDB/TDB/MDB/MGADB-G*`、`F01`–`F07`、`P0-BG`／`REL-05`／`IDEM-02`／`REV-03`、`RA-G1`–`RA-G5` 均保持原状态；方案 §9.1 A0–A7 分段交付与 §8.1 装配／`--check-assembly` 的门禁另立 | 验收责任域／有权发布人 | 不以静态校验、四制品齐全、隔离库自洽或归档提前销项，不勾选 Case |
| 历史证据冲突 | [13 库归属映射](<../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) 的目标目录树、[归档索引](<../../../dashu-document/归档索引.md>) 各条 `schema.sql`／`<库名>.sql` 表述、[跨仓改造清单](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#正式入口命名约定变更2026-12-29-用户裁决>)、[实现统一成果服务 A0 归档](<../archive/2026-12-28-implement-unified-artifact-service/design.md>) 的评审稿台账与本机试点证据 | 统一成果／数据库负责人／验收责任域 | 不以历史实现、试点结果或归档表述反推基线，不执行历史迁移、回填或双读，归档历史证据原状保留 |

## Risks / Trade-offs

- [`Q3`／`Q6` 未签认即把 `artifact` 升为第 14 个已登记逻辑库或物理移动候选目录] → 保持 12 部署单元与 13 库／7 工程标识计数，`ASDB-G1` 默认阻断，只登记差异。
- [方案 §7.1 的 18 行逻辑记录被误读为 18 张物理表，或 17 张首版表被误读为覆盖 W1／A0 全部候选] → 映射表与不建表清单显式标注合并与候选默认关闭，私有线规冻结前不扩表、不新增正式状态枚举。
- [把 `schema.sql` 评审稿或隔离库加载通过当作正式空库初始化入口] → 头部「评审稿，非冻结」与 `ASDB-Q2`／`ASDB-G1` 阻断；所有环境共用同一结构口径、环境差异只在连接／账号／凭据／授权。
- [为锁行方便授予整表任意 UPDATE，或在事务内调用权威 API／对象／KMS] → 方案 §7.2 窄事务函数或等价约束另评，锁外核验＋锁内短事务复核，角色分离与最小权限不变。
- [把 `sha256:` 摘要、`_bytes` 单位与条件必填写成业务约定而不写行上注释] → `check_column_notes` 逐字段覆盖与 `ASDB-G1` 销项证据拒绝，不用 `COMMENT ON COLUMN` 替代。
- [严格校验／静态链接核对／隔离库反例被当作结构冻结或放行] → `ASDB-G1`–`ASDB-G3` 全 `GATE_PENDING`，增量规格不并入 `openspec/specs/`。

## Migration Plan

1. **设计裁决（本变更，doc-only）**：完成 `artifact` 独立库归属与送审状态、4 组 17 张表与候选／不建表清单、目录与注释契约、事务锁序与角色边界、六类冲突与门禁登记；相对链接静态核对与隔离库自洽复核通过不等于签认或冻结。
2. **归属与结构签认（`ASDB-G1`）**：统一成果、运维、数据库负责人与安全复核 `Q3`／`Q6` 送审口径、目标表清单、命名口径与 `ASDB-Q1`／`ASDB-Q2`；期间不改归属登记、不启用候选、不宣称门禁已过。
3. **经授权的结构评审稿与空库初始化**：按最终裁决以 `dashu-artifact/database/artifact/schema.sql` 为唯一结构口径（本轮已按用户「补齐」授权交付评审稿，仍标非冻结）；后续由 DBA 在独立空库以 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 执行同一份结构，收回 `PUBLIC` 并按方案 §7.2 白名单显式授权最小角色；应用启动不改表结构，不执行历史迁移或回填。
4. **同条件复测与门禁**：逐字段中文注释、跨库外键 0、作用域组合键、同键异参／重放反例、段状态迁移与条件必填、head CAS 与首次期望 head 为空、容量预占／释放、保留与清理防重、角色围栏与越权反例复测；核对 `go test`／`go vet`（骨架尚未建立，属后续）。
5. **真实联验与放行（`ASDB-G2`／`ASDB-G3`）**：按方案 §9.1 A0–A7 与[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 的适用 Case 验证三分支真实写入、接纳、读回、拒绝／故障与备份恢复，再由有权发布人放行；回退优先撤回应用流量或兼容读写，不以反向脚本当数据恢复。

## 校验与工具边界

按[OpenSpec 约束 V1.0](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 本应执行 `openspec validate 2026-12-29-dashu-artifact-db --strict` 与 `openspec status --change 2026-12-29-dashu-artifact-db`；本轮环境 `openspec` CLI 不可用且用户明确不运行，故记录为**未执行**，改以脚本静态核对四制品相对链接与锚点、`ASDB-01`–`ASDB-08` 对应及增量规格未并入 `openspec/specs/`。逐字段中文行上注释按 `check_column_notes` 口径核验、覆盖 `database/artifact/schema.sql` 的 17 张首版表；统一 `database/` 根的 `SCHEMAS`／`SERVICES` expected 文件名、`check_refs`／`check_link`／`extra` 与输出计数属已废弃口径，不再作为门禁依据。隔离临时 PostgreSQL 19 纯空库单文件 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 加载与反例只校验 DDL 自洽，不校验角色授权、真实联验或生产放行；隔离库执行或归档都不关闭 `GATE_PENDING` 门禁。

## 需求与设计裁决对应

| 规格要求 | 主要设计裁决 |
|---|---|
| `ASDB-01` | [D1](design.md#d1-单一权威与设计分层方案定归属sql-定字段)、[方案问题与协议问题登记](design.md#方案问题与协议问题登记) 历史证据行 |
| `ASDB-02` | [D2](design.md#d2-artifact-独立库归属与送审状态q3q6)、[方案 §7 → 设计基线映射](design.md#方案-7--设计基线映射) |
| `ASDB-03` | [D3](design.md#d3-精简首版表清单4-组-17-张表)、[库表清单](design.md#库表清单业务事实级不是-ddl)、[不建表清单与候选状态](design.md#不建表清单与候选状态) |
| `ASDB-04` | [D4](design.md#d4-目录与-sql-命名契约及历史口径差异)、[校验与工具边界](design.md#校验与工具边界) |
| `ASDB-05` | [D5](design.md#d5-字段级中文注释契约)、[字段级中文注释契约](design.md#字段级中文注释契约) |
| `ASDB-06` | [D6](design.md#d6-作用域唯一性与状态摘要不变量) |
| `ASDB-07` | [D7](design.md#d7-事务幂等锁序与并发裁决)、[事务边界与并发裁决](design.md#事务边界与并发裁决) |
| `ASDB-08` | [D8](design.md#d8-精简敏感数据与差异门禁移交)、[Risks / Trade-offs](design.md#risks--trade-offs)、[阶段边界与门禁移交](design.md#阶段边界与门禁移交) |

## Open Questions

| 编号 | 待决项 | 承接责任域 | 默认阻断 |
|---|---|---|---|
| `ASDB-Q1` | `Q3`／`Q6` 独立候选库 `artifact` 的长期归属与升基线条件、Schema 名 `artifact`／建议库名 `dashu_artifact` 由谁签认；是否及何时登记进 13 库归属映射、`SERVICES`／`REVIEW_ZONES` 与 12 部署单元清单 | 统一成果＋运维＋数据库负责人＋安全 | 不写第 14 个已登记逻辑库、不改 13／7 与 12 计数、不物理移动目录、不改归属登记、不挂控制面、不启用候选 |
| `ASDB-Q2` | 方案 §7.1 `:588`／§2.2 的 `dashu-ai-services` 入口、[数据库设计规范 V1.1 §1／§5](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) 统一根 `<库名>.sql`、`check_layout.py` 登记与[跨仓改造清单](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#正式入口命名约定变更2026-12-29-用户裁决>) 与最终裁决 `./database/{库名}/schema.sql` 的表述同步顺序；「正式版方案／评审稿 SQL／送审归属」三者状态如何分别登记 | 统一成果＋数据库负责人＋接口责任域 | 不改正式方案／规范／`openspec/config.yaml`、不恢复统一根、不写第二套基线、不执行正式空库初始化、不宣称结构冻结或契约冻结 |
| `ASDB-Q3` | 方案 §7.1「可在数据库评审时合并或分表，不预设物理表数」的合并结果与 `execution_fence`／`integrity_check`／`source_set_digest` 等设计侧事实名确认；`audit_outbox`、逐 slot 来源明细、W1 止写／接纳保护候选的物理表名／字段与启用次序 | 统一成果＋任务中心＋Engine＋数据库负责人 | 候选默认关闭、不进基线、不执行迁移、不新增正式状态枚举、不按 14 项操作扩表 |
| `ASDB-Q4` | `R1`–`R8`／`RA-G1`–`RA-G5` 与 A0 私有受众、25 项权限动作、摘要编码／`commit_key` 派生、W1 首条链路与决定交换的联签顺序；[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) `:27-28` 状态承接 | 统一成果＋调用方责任域＋安全 | 不登记权限、不启用私有候选、不改字段与报文、不注册监听、不勾选 `P0-*`／`REL-*` Case |
| `ASDB-Q5` | 方案 §7.2 八类角色的最小授权范围、窄事务函数／等价约束与 `SECURITY DEFINER` 范围检查、生产密钥与备份证据；§7.3 原命令防重／票据摘要「至少 7 天」候选基线、RPO≤5 分钟／RTO≤60 分钟、PITR 与旧主隔离参数；`IDEM-02` 幂等键保留期 | 统一成果＋安全／运维／数据库负责人＋计量／任务中心 | 建议值标「建议／待签认」，不冻结数值、不改动既有授权配置、不重授正式角色、不以短期缓存清理未决意图、不宣称专项验收完成 |

## 阶段边界与门禁移交

| 门禁 | 内容 | 销项证据 | 状态 |
|---|---|---|---|
| `ASDB-G1` | 设计冻结、`Q3`／`Q6` 归属与 4 组 17 张表／目录注释契约签认、`ASDB-Q1`／`Q2`／`ASDB-Q3` 裁决、正式空库初始化与角色白名单授权、同条件复测 | 责任域联签、严格校验（CLI 可用后）、逐字段注释核验记录、DBA 单事务执行与角色隔离记录、隔离库约束／重放／段迁移／head CAS／容量与清理反例复测证据 | `GATE_PENDING` |
| `ASDB-G2` | 候选启用与私有线规联合签验、`R1`–`R8`／`RA-G1`–`RA-G5`、A0 `F01`–`F07` 与 W1 止写／接纳保护承接、`DG/CG/CPDB/TDB/MDB/MGADB-G*` 状态承接 | 统一成果／任务中心／Engine／Identity／计量联签、A0 故障注入与三分支竞争实测、结构变更评审记录 | `GATE_PENDING` |
| `ASDB-G3` | 真实联验与上线放行 | 有权发布人按方案 §9.1 适用 Case 与上线门禁给出，含 `P0-BG`／`REL-05`、真实对象／PG 三来源写入、接纳、读回、拒绝／故障与备份恢复证据 | `GATE_PENDING` |

## 后续真实联验计划（未执行）

按[04 代码组织与分层规范 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) 登记六步，本变更设计阶段不执行、不勾选 `P0-*`／`REL-*`／`BG-*` Case：自动数据注册（独立空库、最小角色与白名单授权、持久表与 WAL 参数）→ 前置流程补齐（可信三分支受众、锁版策略与确切入站资格、任务中心资格／接纳端与 Engine 证据端）→ 实际业务调用（创建批次、分段准入、封存受理、最终短事务提交、head CAS、票据签发、保留／清理）→ 断言（同键同参原回执且许可不重放、同键异参拒绝、跨租户拒绝、含 epoch 唯一键外的围栏互斥、取消不改写 `COMMITTED`、过期票据不复活、角色越权被拒）→ 复测（提交应答丢失、进程重启、段物理写未知、旧纪元接管、对象版本查证超时、接纳决定回执丢失、备份恢复后撤权／删除／票据期限核对）→ 收尾（清理隔离实例与证据脱敏登记，不改写正式基线或门禁状态）。

## 实施核验记录（2026-12-29，用户「补齐」授权）

用户本轮指令「补齐」与 [D4](design.md#d4-目录与-sql-命名契约及历史口径差异)／`ASDB-04` 一致，按经授权交付 **[`dashu-artifact/database/artifact/schema.sql`](<../../../dashu-artifact/database/artifact/schema.sql>)** 一份仍标「评审稿，非冻结」的结构评审稿：只创建 `dashu-artifact/` 与 `database/artifact/` 两个最小目录，不建 `go.mod`、源码、测试或其他工程骨架；头部注明依据、代码仓 `./database/{库名}/schema.sql` 唯一现行口径、不冒充正式空库初始化入口、不启用候选、对象限于 `artifact` 单库，并登记 `Q3`／`Q6` 送审口径不是第 14 个已登记逻辑库。

**静态口径：** 17 张表／242 字段／242 条逐字段中文行上注释／166 条 `pk_/uk_/ck_/fk_` 命名约束（17 主键、16 唯一、114 检查、19 作用域组合外键）／16 个显式索引（含 1 个 `ROOT_RESULT` 部分唯一索引）／17 条 `COMMENT ON TABLE`／0 条 `COMMENT ON COLUMN`／0 个 `bytea` 字段；作用域组合外键最小 3 列、无单列薄外键；全部摘要 CHECK 为 `^sha256:[0-9a-f]{64}$`，状态枚举、条件必填、单位与 UTC 时点在行上注释与约束中一致。

**隔离库自洽证据：** 在 `.tmp-artifact-pgcheck` 下以 `initdb`/`pg_ctl` 起隔离临时 PostgreSQL 19 纯空库（空 `search_path`、未预装扩展），按 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 单文件加载成功；目录核对为 17 表／242 字段／49 索引（33 个由主键／唯一约束隐式创建 + 16 个显式）／17 条表注释／0 个跨 Schema 外键，19 个外键均为 ≥3 列作用域组合键、无 `bytea` 列。5 项反例全部按契约被拒：负 `limit_bytes` 被 `ck_storage_quota_limits` 拒、跨纪元重复围栏原坐标被 `uk_execution_fence_coords` 拒、缺失容量作用域被组合外键拒、非 `sha256:` 摘要被 `ck_submission_manifest_digest` 拒、`PUBLISHED` 伪状态被 `ck_submission_state` 拒。复测后已停止临时实例，未落成 CI 夹具或验收 Case。

以上只作 DDL 自洽与材料完整性证据。`ASDB-Q1`–`ASDB-Q5` 与 `ASDB-G1`–`ASDB-G3` 全 `GATE_PENDING`／待决；DBA 正式空库初始化、§7.2 八类角色白名单授权、窄事务函数／等价约束评审、同条件复测与三分支真实联验仍待授权。本条不代表责任域联签、结构冻结、契约冻结、真实联验或生产放行；`openspec` CLI 本轮不可用且按要求未运行，严格校验记为未执行，改以静态链接／锚点脚本核对。

## OpenSpec CLI 复核补记（2026-12-29，追加证据，不改写历史行）

**本节只追加后续复核证据。** 上文 `:25`／`:222`／`:267` 的「本轮环境 `openspec` CLI 不可用且用户明确不运行，记录为未执行」属当时实施事实，作为历史证据保留不改；复核订正的只是当时「环境不可用」的判断，不回填、不改写既有计数与静态核对结论。

**实测：** `/Users/zouqifeng/.volta/bin/openspec` 为 2.4.2、可用；`openspec validate 2026-12-29-dashu-artifact-db --strict` 返回 `has issues`、退出码 1，只有 2 条 WARNING（`artifact-db/spec.md` 的 `ASDB-01`／`ASDB-03` 需求文本 >500 字符，建议移入 Scenario 或拆分），无 ERROR；`openspec status --change 2026-12-29-dashu-artifact-db` 为 4/4 制品齐全。上文 `:222` 给出的命令 ID 已是完整目录名、无需订正。**严格校验仍为未通过（exit 1），不写成「校验通过」**；2 条 WARNING 登记由 `ASDB-G1` 承接（`:251` 的 `ASDB-G1` 销项证据含「严格校验（CLI 可用后）」），不改 `GATE_PENDING` 状态、不勾验收 Case。同批 `2026-12-29-dashu-rd-db`（2 条 WARNING）与 `2026-12-29-dashu-directory-delivery-db`（1 条 WARNING）的 `validate --strict` 同为 exit 1、`status` 同为 4/4，一并统一口径；`归档索引.md` 三条活跃变更条目的「严格校验工具环境不可用已登记」同样作当时实施记录保留，另以索引补记登记。

**边界：** 本补记只订正文档证据口径，未修改 `database/artifact/schema.sql`、增量规格、任务清单、正式方案／API／规范与门禁状态；隔离库单事务加载与反例只证明 DDL 自洽，不构成同条件复测、结构冻结、契约冻结或放行。`ASDB-Q1`–`ASDB-Q5`、`ASDB-G1`–`ASDB-G3` 全 `GATE_PENDING`／待决。
