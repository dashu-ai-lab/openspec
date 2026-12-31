# Design

## Context

动机见 [proposal.md](proposal.md#why)。本设计只记录形成方案所需的现状与约束。

- [总体方案 V3.5](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2 表第 11 行把 `dashu-rd` 登记为「项目管理／研发协作外围宿主（候选工程名）」，两域独立接口和启用门禁、共用一个部署单元；§2.0.1 给出技术主分册与 API 主分册，§105 明确「同部署不合并权威」，§11「数据所有权及库表设计规范（强制）」 `:1652` 要求「如果已有服务能够满足…不再创建同义库表」，`:1666` 规定域内独立仓储和事务、禁止跨库 JOIN／外键／共享写账号／分布式数据库事务，§11.1 `:1688` 给 `rd.prod.ai.example.com` 但不作为通用链路就绪前置。12 个核心部署单元、13 个逻辑库归 7 个工程标识、控制面零业务库均不因本设计改变。
- [研发协作服务技术方案 V1.0](<../../../../dashu-document/01-技术方案/大树研发协作服务技术方案-正式版-V1.0.md>) §1 `:9` 取消服务端集中代码索引、代码检索与解析留在隔离工作区；§2 `:11-13` 明确项目管理域与研发协作域各自权威与不变量、研发单向依赖项目权威、通用平台路径不依赖两域、不承担 Git 源码权威／任务或审批终态／资源版本及成果字节；§3 `:27-37` 只给「逻辑实体/迁移对象（候选）」并注明「不是直接执行的迁移 DDL」，同时要求「持久命令按租户、环境、可信主体、操作及原键去重；本域事务原子写状态、输入摘要、回执及最小审计意图。外部调用在事务外进行，已知未决不得清除；每次重放和读取重新验权」；§4/§4.1/§4.2 给核心链路、工作区按需代码理解、远程交办与恢复；§5 `:174` 规定「正式空库按独立逻辑库及最小授权建设，字段字典回归 SQL」；§7 `:310-314` 的 `P0-12` 真实验收与「没有实际环境、数据库角色和调用方证据，不宣称完成生产能力」仍待承接。
- [研发协作 API 主分册 V1.0](<../../../../dashu-document/03-接口协议/02-服务 API 分册/大树研发协作服务 API 接口详细设计-正式版-V1.0.md>) §2/§2.1/§2.2 是 12 项宿主路由装配目录，§3 明确字段及报文唯一正文归三份模块附件，§4 给四组联签责任范围、目录缺项与 15 项逐接口线规送审清单；[项目空间附件](<../../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/研发协作/大树项目空间模块 API 接口详细设计 V1.0（评审稿）.md>) §1/§3.8.1/§3.9 给 `Idempotency-Key` 1–128 ASCII、强 `If-Match`/`ETag`、`positive_int` 修订、不可变 `requirement_version_id`、建档与分派独立幂等键及验收提交候选；[研发协作域附件](<../../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/研发协作/大树研发协作域模块 API 接口详细设计 V1.0（评审稿）.md>) §1–§3 给 `Ref{id,version_id,digest}`、`binding_digest`、`source_event_id` 去重、证据类条件必填、`delivery_round`／`attempt_id`、状态与 `completeness` 语义。三者只用于稳定标识、幂等键域、状态轴、修订与回执语义对齐，不反推字段字典。
- [数据库设计规范 V1.1](<../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 `:12` 设计分工与逐字段中文行上注释、§2 命名与主键／时间／状态、§3 作用域组合外键与约束兜底、§4 幂等／小事务／事务发件箱、§5 空库初始化与角色分离、§6 敏感数据、§7 上线检查清单；[接口与事件设计规范 V1.3](<../../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>)、[服务分层规范 §3](<../../../../dashu-document/02-约束规范/01 - 整体服务分层、边界与职责规范 V1.0（评审稿）.md>)、[领域驱动设计规范 §5](<../../../../dashu-document/02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)、[OpenSpec 约束 V1.0](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1/§2 给边界与流程口径。
- [目录治理设计](<../../archive/2026-12-28-database-directory-governance/design.md#d2-评审区三分与归位规则>) `:41` 把 `_review/standalone/` 登记为 `artifact`、`scheduler`、`evaluation`、`context`、`project`、`rd` 六份独立候选库 `schema.sql`，`Q6` 签认前禁止默认安装；`:9`／`:146` 指出 `project`→`project_management`、`rd`→`rd_collaboration` 名实不符由 `Q3` 承接。[13 库归属映射](<../../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)是「送审口径不是签认」且不含这两库；[控制面 D3 归属表](<../../archive/2026-12-29-dashu-control-panel-db/design.md#d3-库归属与持久化责任映射>)把「研发协作」归「各自权威或既有配置中心」，控制面不代管；[计量侧最终裁决](<../../archive/2026-12-29-dashu-metering-db/prompt.md>)废弃 `dashu-ai-services` 仓与统一 `database/` 根，把 `./database/{库名}/schema.sql` 定为唯一现行口径。
- [research-api 设计](<../../archive/2026-12-28-research-api/design.md#推荐决定rc-j01rc-j08-送审口径不是签认>)给 RC-J01–RC-J08 送审口径、[RC-G1–RC-G5 门禁移交](<../../archive/2026-12-28-research-api/design.md#阶段边界与门禁移交>)、12 项宿主目录、15 项逐接口线规送审清单、机器稿 `UNSIGNED` 与 8 块 10 条 `x-review-gaps`；[归档索引](<../../../../dashu-document/归档索引.md>) `:37` 与[接口评审状态清单](<../../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) `:23-26` 把研发协作 API 记为「设计定稿（仅设计基线）」，候选不挂载、不注册，`P0-12` 真实联验未解除。
- 现状证据：`` 在本轮前不存在 `dashu-rd` 工程目录、无 `database/` 与任何 `.sql`；`dashu-rd` 仍是 §2 的候选工程名，方案 §5 `:175` 明确「未建独立工程」。无「是否需要数据库」结论、无 OpenSpec `*-db` 设计裁决、无代码仓 `database/<库名>/schema.sql`。前几轮[计量](<../../archive/2026-12-29-dashu-metering-db/design.md>)、[任务](<../../archive/2026-12-29-dashu-task/design.md>)、[资源](<../../archive/2026-12-29-dashu-resource-db/design.md>)、[模型网关适配](<../../archive/2026-12-29-dashu-model-gateway-adapter-db/design.md>)已按同一「方案定归属、SQL 定字段、代码仓唯一入口、doc-only 门禁移交」口径给出先例。

## Goals / Non-Goals

**Goals:**

- 给出「是否需要数据库」的可判定结论、两库归属与独立事务边界，明确两域各自自有持久事实、不能塞进资源／任务／成果域或由控制面代管，并把两库登记为送审口径候选升格、不改 13 库／7 工程标识与 12 部署单元计数。
- 按「一个不变量／一个生命周期一张表」把方案 §3 候选实体收敛为 2 库 10 张首版表的业务事实级清单，给出方案 §3 → 设计基线映射、不建表清单与候选状态、事务边界与并发裁决。
- 落实唯一现行目录与 SQL 命名契约、字段级中文注释契约、作用域／修订／摘要不变量、幂等与恢复边界、精简敏感数据口径。
- 分开登记六类冲突，给出 `RDDB-Q1`–`RDDB-Q5`、`RDDB-G1`–`RDDB-G3` 与后续可复验计划；静态核验与隔离临时空库自洽只作材料完整性与 DDL 自洽证据。

**Non-Goals:**

- 不写业务代码、`go.mod`、源码或测试，不写迁移脚本或初始化 DDL，不执行回填／角色重授／正式空库初始化；两份 `schema.sql` 只是按用户「补齐」授权单独交付的「评审稿，非冻结」，不冒充初始化入口。
- 不改 13 库归属登记、12 部署单元清单、控制面公开 V1.0.10、研发协作 API 主分册／三份附件、局部机器稿、`openspec/config.yaml`、[归档索引](<../../../../dashu-document/归档索引.md>)或[接口评审状态清单](<../../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)；不启用 `_review/standalone/` 候选、不登记权限动作或注册路由。
- 不在本文维护逐字段类型、默认值、索引名、约束名或第二份字段字典；不把方案 §3 的「候选、不是直接执行的迁移 DDL」改写成冻结结构。
- 不代责任域裁决 `Q3`／`Q6`、RC-G1–RC-G5 或 `P0-12`，不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行；增量规格不并入 `openspec/specs/`，不归档本变更。

## Decisions

### D1 单一权威与设计分层：方案定归属，SQL 定字段

以总体方案 V3.5、研发协作服务技术方案 V1.0、数据库设计规范 V1.1、服务分层／领域驱动／OpenSpec 约束、13 库归属映射、目录治理设计与归档索引为唯一基准；三份接口文档只用于稳定标识（`project_id`／`requirement_id`／`requirement_version_id`／`binding_id`／`source_event_id`／`Ref{id,version_id,digest}`）、幂等键域、状态轴、修订与回执语义对齐。本文只写库归属、核心关系、业务约束、事务边界与注释契约，不出现 `CREATE TABLE`、字段类型或默认参数；评审字典从 SQL 提取。**取舍／备选：** 备选「按 `_review/standalone/project`／`rd` 候选 SQL、局部机器稿或 `check_layout.py` 历史登记反推库表清单」违反提示词「不以代码为基准」与规范 §1 设计分工，且会把候选伪装成已登记基线，故不选；备选「在设计里写字段字典」与 SQL 双重维护，故不选（同[控制面 D1](<../../archive/2026-12-29-dashu-control-panel-db/design.md#d1-单一权威与设计分层方案定归属sql-定字段>)、[计量 D1](<../../archive/2026-12-29-dashu-metering-db/design.md>)）。

### D2 「是否需要数据库」可判定结论与两库归属

**结论：需要数据库，且为两个独立逻辑库。** 逐项判定：① 项目管理域按方案 §2/§3 唯一写入大树原生项目、项目与 `SERVICE`／`CODE` 关系、需求及不可变需求版本、业务阶段、分派、归档与通用具名决议，这些是「大树原生事实唯一写入」且无外域可替代的持久事实；② 研发协作域按方案 §2/§3 唯一持有研发规格锁版（确切需求版本与关系修订、Spec/Design/Tasks 与证据 `Ref`）、影响证据与交付追溯引用，并须按 `source_event_id` 去重、按完整绑定摘要唯一、按当前项目事实条件写，同样无外域可替代；③ 按[总体 §11](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md#数据所有权及库表设计规范强制>) `:1652`「如果已有服务能够满足…不再创建同义库表」逐项排除：资源域只登记 `SERVICE`/`CODE` 资源事实、任务中心只持任务与尝试状态、审批权威只持批准／验收决定、成果服务只持成果字节与版本，均不能替两域保存项目关系、需求版本、规格绑定与追溯关系；控制面 [D2 零业务库](<../../archive/2026-12-29-dashu-control-panel-db/design.md#d2-控制面零业务库裁决与不建表清单>)排除 BFF 代管；④ 方案 §2 `:25`「领域和仓储独立」、§5 `:174`「正式空库按独立逻辑库及最小授权建设」与总体 §11 `:1666` 要求每域独立库／访问身份，故不是一库两 Schema、也不是合并到 13 库之一。

归属：`project_management`（原候选目录 `project`，目标 Schema 名）归项目管理域，`rd_collaboration`（原候选目录 `rd`）归研发协作域，同属 `dashu-rd` 一个部署单元，不新增独立进程、域名或服务身份。两库是[目录治理 `Q3`／`Q6`](<../../archive/2026-12-28-database-directory-governance/design.md#open-questions>)独立候选库名实不符的**送审口径候选升格**：仍是设计侧送审材料，不改 13 库／7 工程标识与 12 部署单元计数，不写成第 14/15 个已登记逻辑库，不改 `SERVICES`／`REVIEW_ZONES`／`check_layout.py` 登记（该脚本口径已整体废弃），不挂控制面。两库各自独立数据库、所有者、连接、最小权限运行角色与本地事务，禁止跨库外键、JOIN、共享写角色与跨领域事务；研发协作单向依赖项目权威，通用平台路径不依赖两域，同宿主经应用端口交接，域外只存稳定引用由权威 API 在线校验。**取舍／备选：** 备选「两域合库以省一个连接池」违反 §2 `:25` 与规范 §1 `:10`；备选「把项目／需求塞资源域、规格塞任务中心、追溯塞成果域」违反总体 §11 权威表与 §2 不变量；备选「控制面代管两域持久事实」违反零业务库与 §2「BFF 仅做协议转换与按动作接线，零业务表」，故均不选。

### D3 精简表清单：2 库 10 张首版表

按「一个不变量／一个生命周期一张表」收敛（业务事实级，不是 DDL）：项目管理域 5 张 —— `project_binding`（原生项目、唯一 OWNER、聚合修订与 `ACTIVE`／`ARCHIVED`）、`project_service`（项目与 SERVICE 关系、`PRIMARY`／`DEPENDENCY`、关系修订与解绑）、`requirement`（需求聚合、当前修订与版本引用、业务阶段、负责人）、`requirement_version`（不可变需求版本、递增 `version_seq`、验收标准摘要与版本摘要）、`project_operation`（公共持久命令、原键、规范化输入摘要、稳定回执、最小审计意图）；研发协作域 5 张 —— `spec_binding`（确切需求版本与关系修订、Spec/Design/Tasks 与影响证据 `Ref`、主责服务、获准仓库、基准 `commit`、`paths`、评审范围与绑定摘要）、`trace_relation`（`source_event_id` 去重、精确绑定／轮次／代次、关系种类与 `Ref`、证据类条件必填）、`project_code`（获准 CODE 关系引用、允许范围与关系修订，**非项目域权威关系**）、`analysis_evidence_ref`（`task/attempt` 或桌面轮次、确切 `commit/path/profile`、成果 `Ref`、影响分类与摘要）、`rd_operation`（本域公共持久命令与回执）。两张 `*_operation` 是依据方案 §3 `:37` 推导的公共持久事实，不是逐接口命令表，权威文档未点名该表名，物理表名与字段由 `RDDB-Q3` 承接确认；`project_code` 在研发协作库内只登记稳定关系引用与允许范围，项目域 `project_binding`／`project_service` 仍是项目与 SERVICE 关系的唯一写入，跨库不建外键。详见[库表清单](<#库表清单业务事实级不是-ddl>)。**取舍／备选：** 备选「按方案 §3 五行候选实体各扩成多张表，或按 12 项宿主目录／15 项逐接口线规逐接口建命令表」违反规范 §1「表数不是架构目标」与方案 §3 精简口径；备选「把证据引用并入 `trace_relation` 一张宽表」会混淆源事件去重与工作区证据两类不变量，故不选。

### D4 目录与 SQL 命名契约及历史口径差异

沿用[计量侧最终裁决](<../../archive/2026-12-29-dashu-metering-db/prompt.md>)与[模型网关适配 D4](<../../archive/2026-12-29-dashu-model-gateway-adapter-db/design.md#d4-目录与-sql-命名契约及历史口径差异>)：`dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 正式入口、13 份基线名、`check_layout.py` 的 `SCHEMAS`／`SERVICES`／expected／`extra` 登记与跨仓改造清单均已废弃。唯一现行口径为模块代码仓 `./database/{库名}/schema.sql`（相对模块代码根），即 `dashu-rd/database/project_management/schema.sql` 与 `dashu-rd/database/rd_collaboration/schema.sql`：一库一目录、目录名为 Schema 名、文件名统一 `schema.sql`、所有环境共用同一套结构口径，环境差异只限连接、账号、凭据与授权。`_review/standalone/project`／`rd` 仍属 `LOCAL_CANDIDATES` 本地候选、默认关闭，本轮按用户「补齐」授权另交付两份仍标「评审稿，非冻结」的代码仓 SQL，不启用候选、不参与通配执行、不冒充初始化入口、不设 `candidate/`／`_review/`／评审索引或第二套基线；[数据库设计规范 V1.1 §1](<../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 `:11`／§5 `:41` 的旧入口表述只作历史口径对照、由 `RDDB-Q1` 承接同步，不静默改写正式规范。**取舍／备选：** 备选「恢复统一根以兼容 `check_layout.py`」推翻最终裁决并制造第二套入口；备选「把候选目录 SQL 直接复制为代码仓基线」会在 `Q3`／`Q6` 未签认前替责任域升格候选，故均不选。

### D5 字段级中文注释契约

按规范 §1 `:14`，凡首版 10 张表的每个字段 MUST 在各库 SQL 正上方紧贴一行中文 `--` 注释（含义和用途；取值：范围、单位、是否可空等）。状态枚举与迁移（`ACTIVE`／`ARCHIVED`、`UNASSIGNED`／`READY`／`IN_PROGRESS`／`AWAITING_ACCEPTANCE`／`PAUSED`／`CANCELLED`／`CLOSED`、`ACTIVE`／`SUPERSEDED`、`ACTIVE`／`UNBOUND`、`PENDING`／`CONFIRMED`／`REJECTED`／`RECONCILING`、`MODIFY`／`REGRESSION`／`UNCONFIRMED`）、不可变需求版本与 `positive_int` 修订／`version_seq`、`sha256:` 加 64 位小写十六进制摘要、`commit_sha`／`baseline_commit` 的 40/64 位完整对象 ID、UTC `timestamptz` 时点、条件必填（`UNASSIGNED` 无负责人、证据类须 `evidence_ref`、交付类须 `delivery_round`、后台 `task_id`／`attempt_id` 或桌面轮次恰选其一、`CONFIRMED` 须有回执）及「由业务契约校验而不写成数据库约束」的部分（强 `If-Match`／`ETag`、状态迁移、源权限与逐仓验权、`jsonb` 元素格式）一并写出。覆盖由 `check_column_notes` 口径逐字段校验，不以 `COMMENT ON COLUMN` 替代、`COMMENT ON TABLE` 保留但不替代行上注释，不在设计文档维护第二份手写字段字典，不因送审或候选状态豁免覆盖。**取舍／备选：** 备选「等候选表冻结后统一补注释」会让首版状态、修订与摘要语义不可判定；备选「在设计里写字段字典」违反规范 §1 设计分工，故均不选。

### D6 作用域、唯一性与修订／摘要不变量

作用域由可信服务上下文的 `tenant_id`／`environment_ref` 与稳定对象标识构成，不接受报文自报身份。`project_binding`／`requirement`／`requirement_version`／`project_service` 以作用域组合键与组合外键兜底；`spec_binding` 按「租户＋环境＋需求＋版本＋原主线＋完整绑定摘要」唯一且至多一个 `ACTIVE`；`trace_relation` 与 `analysis_evidence_ref` 按可信源 `source_event_id` 去重；两张 `*_operation` 按「租户＋环境＋可信主体＋操作＋原幂等键」唯一。用 `NOT NULL`／`UNIQUE`／`CHECK` 与 `pk_/uk_/ck_/fk_` 命名约束及作用域组合外键兜底，引用侧索引按查询与删除验证，不用可空列绕过唯一性。项目／需求聚合 `positive_int` 修订与不可变 `requirement_version_id`／`version_seq` 分开；`revision` 由条件写与强 `If-Match` 串行裁决，同键同参重验权后恢复原回执、同键异参拒绝，不以空串、零值、伪造日期或未知填零改写历史。`sha256:` 摘要与 `commit_sha` 格式由 `CHECK` 兜底，Git 权威回读与源 ACL 由业务契约校验，不以正则代替权限复核。**取舍／备选：** 备选「用 `jsonb` 藏业务唯一键、授权字段或凭据」违反规范 §2 `:25`；备选「给未决命令加 TTL 自动清理」会让提交未知被推断为未执行，故均不选。

### D7 事务、幂等、并发与恢复边界

遵循方案 §3 `:37` 与规范 §4：持久命令按租户、环境、可信主体、操作及原键去重，本域事务原子写状态、规范化输入摘要、回执及最小审计意图；外部调用（资源中心、Identity、任务中心、审批、Git、成果、审计）在事务外，已知未决不得清除，每次重放和读取重新验权。同域小事务、固定加锁顺序、禁止持锁调用网络，即时权限与写后确认不从滞后副本读；事务发件箱只在确有可靠投递需求时由事实所有者域与业务状态同事务写入，不预建控制面全局事件库或跨域补偿表。并发裁决：建档与分派不打包事务、分别用独立幂等键与当前修订；归档与新受理以同一项目修订串行裁决；绑定与换版按当前版本／修订使旧绑定转 `SUPERSEDED` 只留历史；解绑与撤权按关系修订条件写、保留历史引用且回读验权；旧版本、旧轮次、旧执行代次回执只留历史、不推进当前阶段；提交未知按原键与原输入摘要查证、不换键重做、不自动重放或续办。RPO/RTO、PITR、幂等保留窗口（候选至少 7 天）标「建议／待签认」，不冻结数值。**取舍／备选：** 备选「把项目域条件写、研发域证据引用与任务中心／审批／成果写入放进同一事务」违反总体 §11 与方案 §2「禁止跨领域事务」；备选「以超时或查无当作未执行/已清理」与 §4.2 对账口径冲突，故均不选。

### D8 精简、敏感数据、差异与门禁移交

不存项目/需求正文、规格／方案／实施计划正文、源码与索引、成果字节与证明全文、Git 原始事实与 ACL、明文凭据与令牌、跨域终态镜像或第二主数据源；`jsonb` 只装边界清晰的 `paths`／`allowed_paths`／`path_scope`／证据 `Ref` 数组与稳定回执，不藏业务唯一键、授权字段或凭据。业务、审计和技术日志分离，技术 Trace 不参与审计生成；生产／非生产库、账号、网络授权及凭据隔离，运行角色最小权限且迁移与运行角色分离。六类冲突（归属冲突、方案候选状态、目录口径冲突、协议待联签、门禁冲突、历史证据冲突）分开登记，交 `RDDB-Q1`–`RDDB-Q5` 与 `RDDB-G1`–`RDDB-G3`，均 `GATE_PENDING`／待决；增量规格不并入 `openspec/specs/`，归档 ≠ 解除 ≠ 启用。**取舍／备选：** 备选「以严格校验通过、四制品齐全或隔离库自洽作为结构冻结」混淆材料完整性与责任域签认；备选「顺手把 RC-J* 送审口径与目录缺项定版」跨责任域且超出 doc-only，故均不选。

## 库表清单（业务事实级，不是 DDL）

> 本节只登记「必须保存的事实」「业务唯一键与作用域」「并发约束与裁决」「基线状态」，不定义字段类型、默认值、索引名或约束实现；事实名以 `lower_snake_case` 表达。两库均为送审口径候选升格的设计侧表清单，非冻结 DDL；`project_operation`／`rd_operation` 为设计侧依方案 §3 `:37` 推导的公共持久事实名，由 `RDDB-Q3` 承接确认。

### A · 项目管理域（`project_management`）

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `project_binding` | 可信租户／环境、原生 `project_id`、团队引用、唯一 OWNER、聚合修订、`ACTIVE`／`ARCHIVED` 与创建／更新 UTC 时点 | `(environment_ref, tenant_id, project_id)` 唯一；作用域由受信上下文给出 | 名册、关系、移交与归档按当前修订条件写；归档须先拦新受理并查证未决意图，恢复不重启旧任务；不存项目正文 | 首版表 |
| `project_service` | 项目与已登记 SERVICE 关系 `binding_id`、`service_ref`、`PRIMARY`／`DEPENDENCY`、关系修订、`ACTIVE`／`UNBOUND` | `(environment_ref, tenant_id, project_id, binding_id)` 唯一；同项目同 `service_ref` 唯一；作用域组合外键绑定 `project_binding` | 每项目至多一个有效 `PRIMARY`；主责冲突拒绝、不隐式替换；解绑只改关系状态，关系不传递 CODE 权限 | 首版表 |
| `requirement` | 需求 `requirement_id`、聚合 `positive_int` 修订、当前不可变版本引用、业务阶段七态、负责人引用 | `(environment_ref, tenant_id, project_id, requirement_id)` 唯一；组合外键绑定 `project_binding` | 建档不派发、分派按强 `If-Match` 与独立幂等键；关闭只按当前版本与权威验收决定；`UNASSIGNED` 不得有负责人；迟到回执只留历史 | 首版表 |
| `requirement_version` | 不可变 `requirement_version_id`、同需求内 `version_seq`、验收标准摘要与版本摘要、封存 UTC 时点 | 作用域＋需求＋版本标识唯一，作用域＋需求＋序号唯一；组合外键绑定 `requirement` | 换版生成新行、旧版本只读保留；实质变更失效旧批准；不可覆盖、不设 `updated_at` | 首版表 |
| `project_operation` | 持久命令 `operation_id`／类别／状态、关联稳定引用、可信主体、原幂等键、规范化请求摘要、可重放回执、脱敏审计意图、技术追踪引用 | 「租户＋环境＋可信主体＋操作＋原键」唯一；`operation_id` 唯一 | 先验权再按原键与原摘要查证；同键同参返原回执、异参拒绝、提交未知查证不换键；状态／摘要／回执／审计意图同事务，外部调用在事务外 | 首版表（设计侧推导） |

### B · 研发协作域（`rd_collaboration`）

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `spec_binding` | 确切需求版本与关系修订、原主线 `task_id`、Spec/Design/Tasks 与影响证据 `Ref`、主责服务、获准仓库、确切 `baseline_commit`、`paths`、评审范围、`binding_digest`、`ACTIVE`／`SUPERSEDED` | 作用域＋需求＋`binding_id` 唯一；同需求版本与原主线＋完整绑定摘要唯一；至多一个 `ACTIVE` | 换版、基准、范围或规格变更建立新绑定并使旧绑定转 `SUPERSEDED`；创建不批准、不启动执行；不复制项目/需求正文 | 首版表 |
| `trace_relation` | `source_event_id`、精确版本／绑定／主线、交付轮次、执行尝试、关系种类与 `Ref`、证据 `Ref`、规范化关系摘要、发生／登记 UTC 时点 | 作用域＋`source_event_id` 唯一；作用域组合外键绑定 `spec_binding` | 同源同内容返原关系、异内容拒绝；证据类须可读不可变 `Ref`；历史迟到事件只入历史、不推进当前阶段；不写任务／审批状态 | 首版表 |
| `project_code` | 项目与已登记 CODE 的**关系引用**（`relation_ref`）、`code_resource_id`、允许范围、关系修订、摘要、`ACTIVE`／`UNBOUND` | `(environment_ref, tenant_id, project_id, code_resource_id)` 唯一；只存稳定引用，不建跨库外键 | 解绑或修订变化后旧引用不得沿用；逐仓逐证据验权、不授予源 ACL、不缓存命中代替权限；权威关系仍归项目管理域与资源域 | 首版表（引用态，非权威） |
| `analysis_evidence_ref` | 源事件坐标与证据 `evidence_id`、`task/attempt` 或桌面轮次、仓库与确切 `commit_sha`、`path_scope`、`profile_ref`、工作树快照引用、成果 `Ref`、`MODIFY`／`REGRESSION`／`UNCONFIRMED`、摘要与 UTC 时点 | 作用域＋`evidence_id` 唯一、作用域＋`source_event_id` 唯一；组合外键绑定 `spec_binding` | 后台 `task_id`／`attempt_id` 与桌面轮次至少一组；权限不足／解析失败／影响未知一律 `UNCONFIRMED`；不建集中索引或 CI 运行记录 | 首版表 |
| `rd_operation` | 本域持久命令、类别／状态、关联需求稳定引用、可信服务主体、原幂等键、规范化摘要、稳定回执、脱敏审计意图与技术追踪引用 | 「租户＋环境＋可信主体＋操作＋原键」唯一；`operation_id` 唯一 | 同键同参返原回执、异参拒绝、提交未知查证；源事件去重仍以 `trace_relation.source_event_id` 为准；不按宿主目录或线规扩表 | 首版表（设计侧推导） |

### 方案 §3 → 设计基线映射

| 方案 §3 逻辑实体／迁移对象 | 设计基线 | 裁决 |
|---|---|---|
| 项目管理：`project_binding`／`project_service`／`requirement`／`requirement_version`（候选） | A 组 4 张 | **首版**：大树原生项目、项目资源关系、需求与不可变需求版本各自一个不变量一表；不依赖研发关系，原生事实唯一写入，不改成冻结 DDL |
| 研发协作：`spec_binding`／`trace_relation`（候选） | B 组 2 张 | **首版**：锁定确切需求版本与关系修订、Spec/Design/Tasks 与证据 `Ref`；不复制项目/需求正文和源终态，按 `source_event_id` 去重 |
| `project_code`（候选） | B 组 `project_code`（引用态） | **首版（引用态）**：只存 `project_id`／`code_resource_id`／允许范围／关系修订的稳定引用，与资源域 SERVICE/CODE 权威事实独立、不授予源 ACL；项目域权威关系仍由 A 组与资源域持有，不建跨库外键。权威关系表本身为**候选默认关闭**，交 `RDDB-Q3` |
| 代码分析证据引用 | B 组 `analysis_evidence_ref` | **首版**：只保存必要引用（轮次、确切 commit/path/profile、成果 `Ref`、影响分类与摘要）；不建 `index_run`／`index_generation` 中心库、不保存源码索引、不读独立 CI |
| Git 原生事实 | 无表 | **候选默认关闭（且不进基线）**：Git 持有源码、ACL、MR、提交、评审与检查状态，资源管理登记 `CODE`、项目管理维护一个项目关联多个 `CODE`；关联不授予源码权限，大树不对接 CI |
| §3 `:37` 公共持久命令与去重 | A 组 `project_operation`、B 组 `rd_operation` | **首版（设计侧推导）**：承载状态、输入摘要、回执与最小审计意图；不建全局事件收件箱或逐接口命令表 |
| §3 `:31-35` 其余未点名候选（成员名册、分派回执、决议、验收提交、项目动态/讨论/工作流、外源项目绑定） | 无表 | **候选默认关闭**：按 RC-J01／RC-G3 与项目空间附件 §3.7–§3.9 联签后另评，不按 12 项宿主目录扩表 |

## 不建表清单与候选状态

| 不建对象 | 依据与替代 | 状态 |
|---|---|---|
| 集中源码/索引数据库、向量索引库、`index_run`／`index_generation` 中心表、工作区临时索引快照表 | 方案 §1 `:9`／§3 `:34`／§4.1 `:74`、总体 §13.3；代码理解在桌面/Harness Worker 隔离工作区按需执行 | 拒绝，不入库 |
| Git ACL／MR／提交／评审／检查副本、CI 运行记录、Git 对象缓存中心表 | 方案 §3 `:35`／§4.2/§4.3；Git 是源码与远端分支权威，缓存只在直拉测量证明瓶颈后评审 | 拒绝，不入库 |
| 项目/需求正文副本、规格／方案／实施计划正文、成果字节与证明全文 | 方案 §2 `:22`／§3 `:32`、总体 §11 `:1664`；只存稳定引用、不可变版本与证据摘要，由权威 API 按权限实时读取 | 拒绝，不入库 |
| 资源域 SERVICE/CODE 权威事实、资源登记正文与源 ACL | 方案 §2 `:21`／§3 `:33`；`project_service`／`project_code` 只维护项目关系与稳定引用，不传递源权限 | 拒绝，不入库 |
| 任务／尝试／领取状态、身份与员工名册、审批决议、计量账本与额度、成果版本跨域镜像 | 方案 §2 `:13`／§6.1、总体 §11 `:1654-1663`；各权威经 API 在线校验，本域只存稳定引用及最小审计意图 | 拒绝，不入库 |
| 全局事件收件箱／发件箱、跨域补偿表、按接口或按路由的命令表、第二套基线 | 总体 §11 `:1666`、规范 §4 `:37`；事务发件箱只在确有可靠投递需求时由所有者域同事务写入，两张 `*_operation` 是公共持久事实不是逐接口命令表 | 拒绝，不入库 |
| 项目成员名册／分派回执／具名决议／验收提交／项目动态／讨论／工作流／用量账本 | 方案 §6.1 `:296` P1 协作扩展、附件 §3.7–§3.9；RC-J01／RC-G3 联签后另评 | 候选，默认关闭 |
| 项目域权威 project↔CODE 关系表、外源项目系统与群聊/企业集成镜像 | 方案 §5 `:174`、§6.1 `:207` 与附件 §3.9；未来接入不双写、企业集成延期 | 候选，默认关闭 |
| 独立调度库、控制面 BFF 业务表、只读投影／统计写表／预分区 | [控制面 D2](<../../archive/2026-12-29-dashu-control-panel-db/design.md#d2-控制面零业务库裁决与不建表清单>)、规范 §4；零业务库与领域隔离红线 | 拒绝，不入库 |
| `_review/standalone/project`／`rd` 六份独立候选库 `schema.sql`、`SERVICES`／`REVIEW_ZONES` 升基线登记 | [目录治理 Q3／Q6](<../../archive/2026-12-28-database-directory-governance/design.md#open-questions>)；候选默认关闭、不进入 13 库基线 | 送审口径，候选默认关闭 |
| 统一 `database/` 根 `<库名>.sql` 入口、13 份基线名、`check_layout.py` 登记与跨仓改造清单 | [计量侧最终裁决](<../../archive/2026-12-29-dashu-metering-db/prompt.md>)；只作历史对照 | 已废弃，不恢复 |

## 事务边界与并发裁决

| 场景 | 必须同一本地事务成立的事实 | 并发与失败裁决 |
|---|---|---|
| 项目建档与关系维护 | 项目聚合、唯一 OWNER、修订、命令状态／摘要／回执／审计意图 | 先按可信上下文验权再核原键；建档与分派不打包事务；同项目同 SERVICE 唯一、主责唯一，冲突拒绝不隐式替换 |
| 需求建档、首次分派与换版 | 需求聚合修订、当前版本引用、负责人、不可变版本行、命令回执 | 强 `If-Match` 绑定当前修订；并发分派只一次成功；换版生成新 `version_seq`、旧版本只读，旧批准失效；同键异参拒绝 |
| 归档与新受理／恢复 | 项目 `ACTIVE`／`ARCHIVED`、修订、归档命令与未决意图查证 | 以同一项目修订串行裁决；未决受理按原键确认后条件提交，归档后不新提交或派发，恢复不自动重启旧任务 |
| 规格绑定创建与换版 | 绑定行、完整摘要、状态、命令回执与审计意图 | 项目权威与 Ref 在事务外在线读回；同需求版本＋原主线至多一个 `ACTIVE`；旧绑定同事务转 `SUPERSEDED`，创建不批准不派发 |
| 追溯关系与证据引用登记 | 关系／证据行、源事件去重、规范化摘要、命令回执 | 同源同内容返原关系、异内容拒绝；验证源对象、绑定、轮次与代次；迟到事件只入历史；`UNCONFIRMED` 不表示无影响 |
| 解绑、撤权与在途动作 | 关系 `ACTIVE`／`UNBOUND`、修订、历史引用保留 | 解绑阻止新任务选用并暂停在途受控动作；个人撤权与资源停用按权威作用域阻断；保留历史引用、回读验权，外部结果未知按原键查证 |
| 幂等重放与未知结果 | 原键、规范化输入摘要、持久回执、命令状态与保留窗口 | 先鉴权、再核原键同参、最后判当前条件写；同键同参恢复原状态码／正文／`Location`／`ETag`，异参 `409002`，提交未知先查证；临时错误不缓存为永久结果 |
| 跨库／跨域与外部调用 | 各库各自本地事务；外部副作用在事务外 | 研发与项目域只经应用端口／稳定引用，任务中心及写入执行方在各受控边界重验当前项目事实；禁止持锁调用网络、跨领域 SQL 与共享写角色 |
| 备份恢复与撤权对账 | 本域权威状态、修订、未决命令、事件去重水位一致 | 从各权威库证据对账至当前水位；恢复后复核当前权限及绑定，不自动重放或续办；RPO/RTO、PITR 与保留窗口标「建议／待签认」 |

## 字段级中文注释契约

两份 `schema.sql` 共 10 张表、130 个字段，每个字段正上方均有一行中文 `--` 注释（130/130，静态核对 0 缺漏）；10 条 `COMMENT ON TABLE` 补充表用途、不替代行上注释，不出现 `COMMENT ON COLUMN`。注释覆盖：`ACTIVE`／`ARCHIVED`、`UNASSIGNED`…`CLOSED`、`ACTIVE`／`SUPERSEDED`、`ACTIVE`／`UNBOUND`、`PENDING`／`CONFIRMED`／`REJECTED`／`RECONCILING`、`MODIFY`／`REGRESSION`／`UNCONFIRMED`、`PRIMARY`／`DEPENDENCY` 与关系种类八态；`sha256:` 加 64 位小写十六进制（71 字符）与 40/64 位完整对象 ID；`positive_int` 修订／`version_seq` 与不可变版本；`timestamptz` 统一 UTC 与 `occurred_at`／`recorded_at` 区分；条件必填与由业务契约校验的部分（强 `If-Match`／`ETag`、状态迁移、源权限、`jsonb` 元素格式、保留窗口）。作用域列均标注「由受信服务上下文给出，不接受请求体自报身份」；`jsonb` 列均标注「不藏业务唯一键、授权字段或凭据」。覆盖要求按 `check_column_notes` 口径核验并列入 `RDDB-G1` 销项证据，设计文档不另写字段字典。

## 方案问题与协议问题登记

| 类别 | 问题 | 承接责任域 | 默认阻断 |
|---|---|---|---|
| 归属冲突 | [DCG Q3／Q6](<../../archive/2026-12-28-database-directory-governance/design.md#open-questions>) 的 `project`→`project_management`、`rd`→`rd_collaboration` 名实不符与六份独立候选库长期归属未签认；[13 库归属映射](<../../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)不含两库 | 项目管理／研发协作／数据库负责人 | 不物理移动候选目录、不改 13 库／7 工程标识与 12 部署单元计数、不写成第 14/15 个已登记逻辑库、不挂控制面，交 `RDDB-Q1`／`RDDB-Q2` |
| 方案「候选实体」状态 | 方案 §3 `:27-37` 明列「逻辑实体/迁移对象（候选）」且「不是直接执行的迁移 DDL」；§5 `:175` 记 `dashu-rd` 为候选工程名、未建独立工程；`project_code` 权威关系归属与研发协作引用态需区分 | 研发协作／项目管理／架构责任人 | 不把候选写成冻结 DDL、不启用候选、不改方案正文；权威关系表与外源项目接入候选默认关闭，交 `RDDB-Q3` |
| 目录口径冲突 | [数据库设计规范 V1.1 §1/§5](<../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)、`check_layout.py` 历史登记与归档设计仍保留统一根 `<库名>.sql`／13 份基线名表述，而唯一现行口径为代码仓 `./database/{库名}/schema.sql` | 数据库负责人／规范责任人 | 不恢复统一根、不写第二套基线、不静默改写正式规范，交 `RDDB-Q1` |
| 协议待联签 | RC-J01–RC-J08 送审口径、RC-G1–RC-G5、机器稿 `UNSIGNED`、8 块 10 条 `x-review-gaps`、主分册 §4 的 15 项逐接口线规送审清单、3 项验收提交目录缺项与 2 项跨域交接标识映射均未联签 | 项目管理／研发协作／控制面／任务中心／审批／接口规范 | 候选默认关闭、不注册路由、不生成生产客户端、不新增公开操作或正式状态枚举、不宣称契约冻结，交 `RDDB-Q4` |
| 门禁冲突 | `DG/CG/ID/CPDB/HWDB/WDDB/KDB/WEDB/RDB/TDB/MDB/MGADB-G*`、`P0-BG`／`REL-05`／`P0-12` 与联合复审 3a–3g 原状态不变 | 各门禁承接责任域／有权发布人 | 不以静态校验、四制品齐全或隔离库自洽提前销项，不勾选验收 Case，交 `RDDB-G1`–`RDDB-G3` |
| 历史证据冲突 | `_review/standalone/` 六份候选、`SERVICES`／`REVIEW_ZONES` 登记表、跨仓改造清单、旧 `<库名>.sql` 基线名与局部机器稿可能被当作 DDL 来源 | 数据库负责人／研发协作责任人 | 不以历史实现或评审稿反推基线、不执行历史迁移／回填／双读、不启用通配执行，交 `RDDB-Q5` |

## Risks / Trade-offs

- [`Q3`／`Q6` 未签认即把两库写成第 14/15 个已登记逻辑库] → 显式标「送审口径候选升格」，13 库／7 工程标识与 12 部署单元计数不变，`RDDB-G1` 默认阻断，只登记差异。
- [同宿主被误读为可共享连接、跨库外键或跨领域事务] → D2／D7 与两份 SQL 头部、字段注释三重限定；`project_code` 只存关系引用，不建跨库外键。
- [方案 §3 候选实体被误读为已冻结 DDL，或 `project_code` 引用态被当作项目域权威关系] → 映射表与不建表清单逐项标「首版／候选默认关闭／引用态非权威」，`RDDB-Q3` 承接确认。
- [代码仓评审稿与废弃统一根口径并存产生双份 DDL] → D4 明确唯一现行口径，评审稿仍标非冻结、不冒充初始化入口，冲突交 `RDDB-Q1`。
- [为逐接口线规或工作区证据扩表，重建集中索引/CI 运行记录] → D3／D8 与 `RDDB-03` 明确拒绝；`analysis_evidence_ref` 只保存必要引用。
- [严格校验、逐字段注释或隔离库自洽被当作结构冻结或放行] → `RDDB-G1`–`RDDB-G3` 全 `GATE_PENDING`，归档不关门禁，增量规格不并入 `openspec/specs/`。

## Migration Plan

1. **设计裁决（本变更，doc-only）**：完成「是否需要数据库」结论、两库归属、10 张首版表与不建表清单、目录与注释契约、事务与角色边界、六类冲突与门禁登记；静态核对与隔离库自洽不等于签认或冻结。
2. **SQL 评审稿单独交付（本轮用户「补齐」授权）**：按 [D4](<#d4-目录与-sql-命名契约及历史口径差异>) 产出两份仍标「评审稿，非冻结」的 `database/{库名}/schema.sql`，只建最小目录、不建 `go.mod`／源码／测试，不启用候选，见[实施核验记录](<#实施核验记录2026-12-29用户补齐授权落地>)。
3. **归属与结构签认（`RDDB-G1`）**：项目管理、研发协作、控制面、任务中心、审批、数据库负责人与安全复核 `Q3`／`Q6` 送审口径、10 表清单、命名口径与 `RDDB-Q1`–`RDDB-Q3`；期间不改归属登记、不宣称门禁已过。
4. **经授权的正式空库初始化与同条件复测**：由 DBA 在两个独立空库以 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 按同一结构口径加载、收回 `PUBLIC` 并按白名单显式授权两个最小权限运行角色；应用启动不改表结构，不执行历史迁移或回填；复核作用域组合键、状态／摘要 CHECK、源事件去重、跨库外键 0 与角色隔离。
5. **协议联签、真实联验与放行（`RDDB-G2`／`RDDB-G3`）**：按 RC-G1–RC-G5 补齐逐接口线规与权限动作，按方案 §7、`P0-12` 与联合复审用例验证项目归属、确切规格/评审、获批工作区绑定、按需检出错误提交拒绝、撤权与回收、原键恢复，再由有权发布人放行；回退优先撤回应用流量或兼容读写，不以反向脚本当数据恢复。

## 校验与工具边界

按[OpenSpec 约束 V1.0 §2](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)应执行 `openspec validate dashu-rd-db --strict` 与 `openspec status --change dashu-rd-db`，但本环境 `openspec` CLI 不可用（历史轮次记录 Node 动态库缺失），按用户指令不运行 CLI、记录为未执行；相对链接、锚点、`RDDB-01`–`RDDB-08` 对应靠静态复核。逐字段中文行上注释按 `check_column_notes` 口径核验并覆盖两份 `database/{库名}/schema.sql` 的 10 张首版表；统一 `database/` 根的 `SCHEMAS`／`SERVICES` expected 文件名、`check_refs`／`check_link`／`extra` 与输出计数属已废弃口径，不再作为门禁依据。隔离临时 PostgreSQL 19 纯空库以 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 单文件加载只证明 DDL 自洽，不构成 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、正式空库初始化或门禁销项。

## 需求与设计裁决对应

| 规格要求 | 主要设计裁决 |
|---|---|
| `RDDB-01` | [D1](<#d1-单一权威与设计分层方案定归属sql-定字段>)、[方案问题与协议问题登记](<#方案问题与协议问题登记>)历史证据行 |
| `RDDB-02` | [D2](<#d2-是否需要数据库可判定结论与两库归属>)、[库表清单](<#库表清单业务事实级不是-ddl>) |
| `RDDB-03` | [D3](<#d3-精简表清单2-库-10-张首版表>)、[方案 §3 → 设计基线映射](<#方案-3--设计基线映射>)、[不建表清单与候选状态](<#不建表清单与候选状态>) |
| `RDDB-04` | [D4](<#d4-目录与-sql-命名契约及历史口径差异>)、[实施核验记录](<#实施核验记录2026-12-29用户补齐授权落地>) |
| `RDDB-05` | [D5](<#d5-字段级中文注释契约>)、[字段级中文注释契约](<#字段级中文注释契约>)、[校验与工具边界](<#校验与工具边界>) |
| `RDDB-06` | [D6](<#d6-作用域唯一性与修订摘要不变量>)、[库表清单](<#库表清单业务事实级不是-ddl>) |
| `RDDB-07` | [D7](<#d7-事务幂等并发与恢复边界>)、[事务边界与并发裁决](<#事务边界与并发裁决>) |
| `RDDB-08` | [D8](<#d8-精简敏感数据差异与门禁移交>)、[方案问题与协议问题登记](<#方案问题与协议问题登记>)、[Risks / Trade-offs](<#risks--trade-offs>)、[阶段边界与门禁移交](<#阶段边界与门禁移交>) |

## Open Questions

| 编号 | 待决项 | 承接责任域 | 默认阻断 |
|---|---|---|---|
| `RDDB-Q1` | [规范 V1.1 §1/§5](<../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) 与归档设计旧入口表述、废弃统一根／`check_layout.py` 登记与两份 `./database/{库名}/schema.sql` 评审稿的口径同步方式；DBA 正式空库初始化与两角色白名单授权证据形式 | 数据库负责人／规范责任人／运维 | 不恢复统一根、不改正式规范、不写第二套基线、不执行正式空库初始化或角色重授 |
| `RDDB-Q2` | [DCG Q3／Q6](<../../archive/2026-12-28-database-directory-governance/design.md#open-questions>) 独立候选库长期归属与 `project`→`project_management`／`rd`→`rd_collaboration` 名实不符由谁签认；两库「送审口径候选升格」与 13 库／7 工程标识、12 部署单元的承接登记 | 项目管理／研发协作／控制面／数据库负责人 | 不物理移动候选目录、不改 13 库／7 工程标识与 12 部署单元、不写成第 14/15 个已登记逻辑库、不挂控制面 |
| `RDDB-Q3` | 方案 §3 候选实体逐项升格次序：`project_code` 项目域权威关系表、项目成员名册／分派回执／具名决议／验收提交、P1 协作扩展、外源项目系统接入的物理表名／字段与启用条件；`project_operation`／`rd_operation` 设计侧推导表名确认 | 研发协作／项目管理／数据库负责人 | 候选默认关闭、不进基线、不改本轮 10 表结构、不执行迁移、不新增正式状态枚举 |
| `RDDB-Q4` | RC-J01–RC-J08 送审回签、RC-G1–RC-G5 门禁、机器稿 `UNSIGNED`、8 块 10 条 `x-review-gaps`、15 项逐接口线规送审清单、3 项验收提交目录缺项与 2 项跨域交接标识映射的冻结次序；绑定摘要规范化字节规则与 `acceptance_owner_ref` 类型 | 研发协作／项目空间／控制面／任务中心／审批／Git 与成果权威 | 候选默认关闭、不注册路由、不生成生产客户端、不改公开 V1.0.10、不宣称契约冻结 |
| `RDDB-Q5` | 两库最小权限运行角色与只读角色范围、`PUBLIC` 回收与 `grants/` 式白名单证据、生产／非生产凭据隔离、幂等保留窗口（建议至少 7 天）／RPO／RTO／PITR 与备份恢复证据；历史 `_review/standalone/` 候选与 `SERVICES` 登记作何归档 | 研发协作／运维／安全／数据库负责人 | 不改动既有授权配置、不重授正式角色、不冻结时长或容量数值、不宣称空库同条件复测或专项验收完成 |

## 阶段边界与门禁移交

| 门禁 | 内容 | 销项证据 | 状态 |
|---|---|---|---|
| `RDDB-G1` | 设计冻结、`Q3`／`Q6` 送审归属与 10 表／目录注释契约签认、`RDDB-Q1`–`RDDB-Q3` 裁决、两份 `schema.sql` 交付与正式空库初始化、同条件复测 | 责任域联签、严格校验与逐字段注释核验记录、DBA 单事务执行与两角色隔离记录、隔离库约束／重放／去重／跨租户反例与代表性执行计划 | `GATE_PENDING` |
| `RDDB-G2` | 候选与私有线规联合签验、RC-G1–RC-G5 承接、`P0-12` 前置就绪、权限动作与受众值登记、结构变更评审 | 项目管理／研发协作／控制面／任务中心／审批／Git 成果权威联签，逐接口线规与双向契约测试、真实装配证据 | `GATE_PENDING` |
| `RDDB-G3` | 真实联验与上线放行 | 有权发布人按方案 §7、`P0-12`／`P1-12` 与联合复审用例、上线门禁给出，含项目归属、确切规格/评审、获批工作区绑定与撤权回收证据 | `GATE_PENDING` |

**移交 ≠ 解除 ≠ 启用。** 本变更不关闭 `DG/CG/ID/CPDB/HWDB/WDDB/KDB/WEDB/RDB/TDB/MDB/MGADB-G*`、RC-G1–RC-G5 或 `P0-BG`／`REL-05`；候选默认关闭，增量规格不并入 `openspec/specs/`，归档不关门禁。

## 后续真实联验计划（未执行）

按[04 代码组织与分层规范 §3.1](<../../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)登记六步，本变更设计阶段不执行、不勾选 `P0-*`／`P1-*`／`REL-*` Case：自动数据注册（两库独立空库、两个最小权限运行角色与白名单授权、作用域键与跨库外键 0 预检）→ 前置流程补齐（可信项目／需求／资源关系、成员与分派、不可变版本、规格绑定、责任评审、获准仓库与基准）→ 实际业务调用（建档／分派、只读分析与方案、送审、开发准入、追溯读回与提交验收）→ 断言（同键同参原回执、同键异参 `409002`、跨租户拒绝、主责唯一、每需求版本主线一个 `ACTIVE` 绑定、同源事件去重、证据类条件必填、`UNCONFIRMED` 不表示无影响）→ 复测（撤权、成员失效、错版/错绑、缺证、丢响应、推送结果未知、旧轮次迟到回执与恢复后未决命令查证）→ 收尾（清理隔离实例与证据脱敏登记，不改写正式基线或门禁状态）。

## 实施核验记录（2026-12-29，用户「补齐」授权落地）

用户指令「补齐」与 [D4](<#d4-目录与-sql-命名契约及历史口径差异>)／`RDDB-04` 一致，按经授权交付两份仍标「评审稿，非冻结」的结构基线：[项目管理库](<../../../../dashu-rd/database/project_management/schema.sql>) `database/project_management/schema.sql`（5 张表）、[研发协作库](<../../../../dashu-rd/database/rd_collaboration/schema.sql>) `database/rd_collaboration/schema.sql`（5 张表）。一库一目录、目录名为 Schema 名、文件名统一 `schema.sql`，只建最小目录，不建 `go.mod`、源码或测试；不恢复统一 `database/` 根、不设候选或第二套基线、不启用 `_review/standalone/` 候选。

**静态口径：** 合计 10 表／130 字段／130 条逐字段中文行上注释（0 缺漏）／81 条 `pk_`／`uk_`／`fk_`／`ck_` 命名约束（pk 10／uk 6／fk 5／ck 60）／16 个显式索引（2 个 `CREATE UNIQUE INDEX` 部分唯一索引＋14 个 `CREATE INDEX`）／10 条 `COMMENT ON TABLE`／0 条 `COMMENT ON COLUMN`；项目管理库 5 表／53 字段／53 注释／36 约束（pk 5／uk 3／fk 3／ck 25）／7 索引／3 组合外键，研发协作库 5 表／77 字段／77 注释／45 约束（pk 5／uk 3／fk 2／ck 35）／9 索引／2 组合外键。全部 `REFERENCES` 限于各自单库 Schema，静态与系统目录实测跨库外键均为 0；两库 Schema 分别为 `project_management` 与 `rd_collaboration`，无跨库 JOIN、共享写账号或分布式事务，`jsonb` 只装路径数组／证据 `Ref` 数组／稳定回执。

**隔离临时空库复核：** PostgreSQL 19 两个独立纯空库（空 `search_path`、未预装扩展）分别以 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 单文件加载成功，退出码 0；系统目录实测 5 表／53 字段／36 命名约束／7 显式索引与 5 表／77 字段／45 命名约束／9 显式索引，跨库外键 0。6 组反例符合契约：跨租户组合外键被 `fk_project_service_project` 拒、非法摘要被 `ck_requirement_version_criteria_digest` 拒、同需求版本主线第二个 `ACTIVE` 绑定被 `uk_spec_binding_one_active` 拒、证据类缺 `evidence_ref` 被 `ck_trace_relation_evidence` 拒、无后台 `task/attempt` 且无桌面轮次被 `ck_analysis_evidence_ref_run` 拒、同键异参被 `uk_rd_operation_idempotency` 拒；跨库对象不存在的报错反向印证两库隔离。临时实例已以 `pg_ctl stop -m fast` 停止；临时数据目录 `.tmp-rd-pgcheck` 的删除受 safe-delete 守卫 `--file parameter is required` 阻挡，未绕过删除守卫，残留临时目录待环境守卫允许后清理。

**阶段边界：** 该执行只作设计侧 DDL 自洽证据，未落成 CI 夹具或验收 Case，不构成正式空库初始化、角色授权、代表性执行计划、`TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测或 `RDDB-G1` 销项；`openspec` CLI 按用户指令未运行（环境不可用），相对链接与锚点、`RDDB-01`–`RDDB-08` 对应只做静态复核。`RDDB-Q1`–`RDDB-Q5` 与 `RDDB-G1`–`RDDB-G3` 全 `GATE_PENDING`／待决。未改[归档索引](<../../../../dashu-document/归档索引.md>)、[接口评审状态清单](<../../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、`openspec/config.yaml` 与任何正式方案/协议；不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行。

## OpenSpec CLI 复核补记（2026-12-29，追加证据，不改写历史行）

**本节只追加后续复核证据。** 上文 `:167`「按用户指令不运行 CLI、记录为未执行」与实施核验记录「`openspec` CLI 按用户指令未运行」属当时实施事实，作为历史证据保留不改；复核订正的只是当时「环境不可用」的判断与命令 ID，不回填、不改写既有计数与静态核对结论。

**实测：** `/Users/zouqifeng/.volta/bin/openspec` 为 2.4.2、可用；`openspec validate 2026-12-29-dashu-rd-db --strict` 返回 `has issues`、退出码 1，只有 2 条 WARNING（`rd-db/spec.md` 的 `RDDB-01`／`RDDB-02` 需求文本 >500 字符，建议移入 Scenario 或拆分），无 ERROR；`openspec status --change 2026-12-29-dashu-rd-db` 为 4/4 制品齐全。上文 `:167` 的 `dashu-rd-db` 不是有效 change ID，正确 ID 为完整目录名 `2026-12-29-dashu-rd-db`（`validate` 与 `status --change` 均用此 ID）。**严格校验仍为未通过（exit 1），不写成「校验通过」**；2 条 WARNING 登记由 `RDDB-G1` 承接（`RDDB-G1` 销项证据含「严格校验与逐字段注释核验记录」），不改 `GATE_PENDING` 状态、不勾验收 Case。同批 `2026-12-29-dashu-artifact-service-db`（2 条 WARNING）与 `2026-12-29-dashu-directory-delivery-db`（1 条 WARNING）的 `validate --strict` 同为 exit 1、`status` 同为 4/4，一并统一口径；`归档索引.md` 三条活跃变更条目的「严格校验工具环境不可用已登记」同样作当时实施记录保留，另以索引补记登记。

**表述力度差登记（交 `RDDB-Q3`，不改 DDL）：** 上文 D5（`:53`）写「后台 `task_id`／`attempt_id` 或桌面轮次恰选其一」，而 `dashu-rd/database/rd_collaboration/schema.sql:228` 的 `ck_analysis_evidence_ref_run` 只兜底「桌面轮次单独一组，或 `task_id`／`attempt_id` 成对」，实测三组共存可落库；库表清单（`:88`）与字段注释（`:200`）均为「至少一组」。属设计内部表述与 DDL 力度差、不是 DDL 缺陷；裁决前不改 `ck_analysis_evidence_ref_run`、不改 D5 裁决正文、不新增状态枚举，由 `RDDB-Q3` 明确「至少一组」或「互斥」后再决定是否补 CHECK。**复核口径（2026-12-29，用户「按你的建议处理」，不代责任域裁决）：** 库表清单（`:88`）、字段注释（`:200`）与 `ck_analysis_evidence_ref_run` 三处均为「至少一组」，仅 D5 一处写「恰选其一」，故复核建议把 D5 表述统一为「至少一组（且 `task_id`／`attempt_id` 成对）」、不改 CHECK；该建议与「互斥」备选一并交 `RDDB-Q3` 裁决，裁决前仍不改 D5 正文、不补 CHECK、不新增状态枚举。

**治理残留登记（P2-3，不改本变更四制品）：** 工作区由 `kaiwu-*`／`src/` 改为顶层 `dashu-*` 后遗留 3 个空壳 change（`2026-12-29-kaiwu-rd-db`／`2026-12-29-kaiwu-artifact-service-db`／`2026-12-29-kaiwu-directory-delivery-db`，各仅 1 个 0 字节 `tasks.md`，`validate --strict` 报 ERROR「No deltas found」、`status` 1/4 制品缺失）；全工作区已无 `kaiwu-*` change 引用，确认为改名迁移残留并已清理。清理时 `rm` shim 报 `--file parameter is required`、未绕过删除守卫，随后复核 3 个目录已不存在且 `openspec validate 2026-12-29-kaiwu-rd-db --strict` 报 `Unknown item`；补 `.openspec.yaml` 的 `skip_specs: true` 只能消掉该 ERROR、消不掉制品缺失，不作替代。该项属 OpenSpec 目录治理，不改本变更四制品与门禁状态。

**唯一键设计选择补登记（交 `RDDB-Q3`，不改 DDL）：** 评审实证的「历史不复用」语义此前只记在评审结论与 `.workbuddy/memory/2026-12-29.md`、未落到本变更活动文件，现补登记：`dashu-rd/database/project_management/schema.sql:86` 的 `uk_project_service_business UNIQUE (environment_ref, tenant_id, project_id, service_ref)` 不含 `state`，实测解绑（`UNBOUND`）后同项目同 `service_ref` 换新 `binding_id` 重绑被拒；`dashu-rd/database/rd_collaboration/schema.sql:71` 的 `uk_spec_binding_business UNIQUE (environment_ref, tenant_id, requirement_id, requirement_version_id, task_id, binding_digest)` 含 `binding_digest`，实测同键同摘要换 `binding_id` 被拒。两者与库表清单 `:76`／`:85` 的业务唯一键口径一致，属「关系／绑定一经解绑或失效，其业务键永久唯一、不复用」的设计选择，不是 DDL 缺陷。复核建议保持该永久唯一语义、不改两条唯一约束；若业务要求解绑后可重绑，须由 `RDDB-Q3` 裁决（可能改为含 `state` 的部分唯一索引或调整 `binding_digest` 口径），并重新走结构评审与隔离 PG 正反例复测，本轮不动 DDL。

**边界：** 本补记只订正文档证据口径，未修改两份 `schema.sql`、增量规格、任务清单、正式方案／API／规范与门禁状态；隔离库单事务加载与反例只证明 DDL 自洽，不构成 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、结构冻结、契约冻结或放行。`RDDB-Q1`–`RDDB-Q5`、`RDDB-G1`–`RDDB-G3` 全为待决／`GATE_PENDING`。

## 归档记录（2026-12-29）

按 OpenSpec 约束 V1.0 §2 以 `openspec archive 2026-12-29-dashu-rd-db --skip-specs -y` 归档为同名 doc-only 变更；归档输出 `Task status: ✓ Complete`、`Skipping spec updates (--skip-specs flag provided)`，另有非阻断提示（`proposal.md` 的 Why 超过 1000 字符）。归档前 `openspec status --change` 为 4/4 制品齐全、`openspec list --json` 为 20/20 任务完成、`openspec validate 2026-12-29-dashu-rd-db --strict` 为 `has issues`／退出码 1（2 条 WARNING：`rd-db/spec.md` 的 `RDDB-01`／`RDDB-02` 需求文本 >500 字符，0 ERROR）；按本变更与同批既定 doc-only 口径不拆分规格需求文本、不并入主规格，2 条 WARNING 由 `RDDB-G1` 承接。`openspec/specs/` 仍只有 `control-panel-api-contract` 与 `workflow-definition-api`，增量规格未合并。

**归档层级迁移：** 归档目录加深一级，四制品 154 条相对链接／54 个锚点中 130 条含路径链接的 `../` 前缀各加一级（`design.md` 46／`proposal.md` 48／`specs/rd-db/spec.md` 14／`tasks.md` 22），24 条纯锚点链接不变；迁移后按文件存在性复核 130/130 可解析、0 失效。`归档索引.md` 的活跃变更条目与复核补记中涉及本 change 的路径同步改指归档目录，结论、计数、承接登记与门禁状态不变。

**阶段边界：** 归档不关闭 `RDDB-Q1`–`RDDB-Q5`、`RDDB-G1`–`RDDB-G3` 与既有 `DG/CG/ID/CPDB/HWDB/WDDB/KDB/WEDB/RDB/TDB/MDB/MGADB-G*`、RC-G1–RC-G5、`P0-BG`／`REL-05`／`P0-12`／`P1-12`；候选默认关闭、增量规格不并入 `openspec/specs/`，归档 ≠ 解除 ≠ 启用。两份 `schema.sql` 仍为「评审稿，非冻结」，严格校验、四制品齐全、隔离库单事务加载与反例只作材料完整性与 DDL 自洽证据，不代表责任域联签、结构冻结、契约冻结、`TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、真实联验或生产放行。
