# Spec Delta

## Purpose

规定 `dashu-rd` 两个业务域逻辑库库表设计的唯一权威与归属边界：项目管理域与研发协作域各自哪些自有持久事实必须落库、由哪一库拥有，候选升格与 13 库基线的关系、业务事实级表清单与不建表清单、目录与 SQL 命名、字段级中文注释、作用域与修订／摘要不变量、事务幂等与恢复边界、冲突登记与门禁移交在冻结前可判定、可复验；不把方案 §3 的「候选实体」、评审稿 SQL、局部机器稿或历史目录写成已签认结论。

## ADDED Requirements

### Requirement: RDDB-01 唯一权威与设计分层

库表设计 MUST 以[总体方案 V3.5](<../../../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11、[研发协作服务技术方案 V1.0](<../../../../../../dashu-document/01-技术方案/大树研发协作服务技术方案-正式版-V1.0.md>) §1–§4/§6.1/§7、[数据库设计规范 V1.1](<../../../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7、各约束规范与[归档索引](<../../../../../../dashu-document/归档索引.md>)为唯一基准。[研发协作 API 主分册 V1.0](<../../../../../../dashu-document/03-接口协议/02-服务 API 分册/大树研发协作服务 API 接口详细设计-正式版-V1.0.md>)、[项目空间附件](<../../../../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/研发协作/大树项目空间模块 API 接口详细设计 V1.0（评审稿）.md>)与[研发协作域附件](<../../../../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/研发协作/大树研发协作域模块 API 接口详细设计 V1.0（评审稿）.md>)只用于稳定标识、幂等键域、状态轴、修订与回执语义对齐。设计 MUST 只写库归属、核心关系、业务约束、事务边界与注释契约；字段类型、默认值、索引、约束名与注释正文由各库 SQL 维护。

#### Scenario: 以候选 SQL 或历史目录反推库表基线
- **WHEN** `_review/standalone/project`／`rd` 的独立候选库 `schema.sql`、局部 OpenAPI 机器稿 `openapi.rd-project-handoff-v1-review.yaml` 或 `check_layout.py` 历史登记与技术方案的归属或约束不一致
- **THEN** 以技术方案与[数据库设计规范 V1.1](<../../../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)为准并登记差异，不以候选或代码现状裁定，不静默改动正式方案或契约，不执行历史迁移、回填或双读

#### Scenario: 设计文档被当作字段级基线
- **WHEN** 评审要求在设计文档给出逐字段类型、默认值、索引名或 `CREATE TABLE`
- **THEN** 指向对应逻辑库 SQL 与从 SQL 提取的评审字典；设计只保留事实名、业务键、作用域与注释契约，不维护第二份手写字段清单

### Requirement: RDDB-02 「是否需要数据库」结论与两库归属

`dashu-rd` SHALL 需要数据库且为两个独立逻辑库：项目管理域的 `project_management` 与研发协作域的 `rd_collaboration`。两域各自有自有持久事实，MUST NOT 塞进资源域／任务中心／成果域，MUST NOT 由[控制面零业务库裁决](<../../../../archive/2026-12-29-dashu-control-plane-db/design.md#d2-控制面零业务库裁决与不建表清单>)的 BFF 代管。两库为[DCG `Q3`／`Q6` 独立候选库名实不符](<../../../../archive/2026-12-28-database-directory-governance/design.md#d2-评审区三分与归位规则>)的送审口径候选升格，MUST NOT 改 13 库／7 工程标识与 12 部署单元计数、不写成第 14/15 个已登记逻辑库、不合并两库、不挂控制面。两库 MUST 各自独立数据库、所有者、连接、最小权限运行角色与本地事务，MUST NOT 出现跨库外键、JOIN、共享写账号或跨领域事务；研发单向依赖项目权威、通用平台路径不依赖两域，域外只存稳定引用并由权威 API 在线校验。

#### Scenario: 两库事实被要求并入既有权威域或控制面
- **WHEN** 有人建议把项目与需求事实并入资源域 `cp_catalog`、任务中心 `task_runtime`、成果服务，或由控制面 BFF 代管规格与追溯，或把两库合为一库并共享连接
- **THEN** 按[总体 §11](<../../../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md#数据所有权及库表设计规范强制>)「不再创建同义库表」与方案 §2「领域和仓储独立」拒绝；项目事实闭合于 `project_management`、规格与追溯闭合于 `rd_collaboration`，跨域衔接只经接口／稳定引用

#### Scenario: 送审口径被当作已签认或新增逻辑库
- **WHEN** `Q3`／`Q6` 未签认，或有人据 `_review/standalone/` 六份候选、`project`→`project_management`／`rd`→`rd_collaboration` 名实不符主张第 14/15 个已登记逻辑库、独立部署单元或改挂控制面
- **THEN** 保持 13 库／7 工程标识与 12 部署单元计数不变，只登记归属冲突并交 `RDDB-Q1`／`RDDB-Q2`，不改归属登记、不启用候选、不宣称签认

### Requirement: RDDB-03 精简表清单与不建表清单

首版基线 MUST 收敛为 2 库 10 张表：`project_management.project_binding/project_service/requirement/requirement_version/project_operation` 与 `rd_collaboration.spec_binding/trace_relation/project_code/analysis_evidence_ref/rd_operation`；每张表 MUST 登记必须保存的事实、作用域业务键、并发约束与基线状态。方案 §3 的候选实体 MUST 按「首版／候选默认关闭」逐项给裁决。库表 MUST NOT 保存集中源码/索引数据库、向量索引库、`index_run`／`index_generation` 中心表、Git ACL/MR/提交副本、CI 运行记录、项目/需求正文副本、资源域 SERVICE/CODE 权威事实、任务/身份/审批/计量/成果跨域镜像、全局事件收件箱、逐接口命令表或第二套基线；不按 12 项宿主目录与 15 项逐接口线规扩表。

#### Scenario: 候选或未冻结能力被提议纳入首版基线
- **WHEN** 集中源码索引、向量索引、`index_run`／`index_generation`、验收提交目录缺项、逐接口命令表或 3 项验收提交路径候选被提议写入统一结构基线
- **THEN** 默认关闭并登记候选／未冻结状态，按方案 §3「不是直接执行的迁移 DDL」与[RC-J01](<../../../../archive/2026-12-28-research-api/design.md#推荐决定rc-j01rc-j08-送审口径不是签认>)另评，不新增正式状态枚举、不生成第二套权威日志

#### Scenario: 领域外事实被要求复制
- **WHEN** 有人建议在两库保存 Git 原始事实与 ACL、任务与尝试状态、审批决议、计量账本、成果字节、项目/需求/规格正文或全局事件收件箱
- **THEN** 按方案 §2/§3 与总体 §11 拒绝；两库只保留自身权威事实与稳定引用，逐仓逐证据验权且由原权威 API 在线校验

### Requirement: RDDB-04 目录与 SQL 命名契约

库表 SHALL 以前几轮最终裁决的模块代码仓 `./database/{库名}/schema.sql` 为唯一交付位置，即 `dashu-rd/database/project_management/schema.sql` 与 `dashu-rd/database/rd_collaboration/schema.sql`：一库一目录、目录名为 Schema 名、文件名统一 `schema.sql`、逐字段中文注释齐备、所有环境共用同一套结构口径，环境差异只限连接、账号、凭据与授权。两份文件 MUST 在头部注明「评审稿，非冻结」、依据、`./database/{库名}/schema.sql` 唯一现行口径、不冒充正式空库入口、不启用候选，且对象限于各自单库。`dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 正式入口、13 份基线名与 `check_layout.py` 登记／跨仓改造清单 MUST NOT 被恢复或写成第二套基线。

#### Scenario: 不同环境需要建空库
- **WHEN** 在开发、测试或生产环境新建空库，或有人提议为该环境单独复制／改写一份 DDL、另设评审目录
- **THEN** 由 DBA 用 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 在目标空库按同一份 `database/<库名>/schema.sql` 口径复核，不按环境派生结构；应用启动不改表结构，不执行初始化 DDL 或回填

#### Scenario: 评审稿被当作初始化入口或口径冲突未裁决
- **WHEN** 有人沿用统一根 `<库名>.sql` 入口、`check_layout.py` 登记，或把 `_review/standalone/` 候选与两份 `schema.sql` 写成并存的两套基线
- **THEN** 判定不符合[计量侧最终裁决](<../../../../archive/2026-12-29-dashu-metering-db/prompt.md>)并按 `RDDB-Q1`／`RDDB-G1` 默认阻断；签认前不改写归属登记、不执行正式空库初始化、不以新旧名并存伪装兼容

### Requirement: RDDB-05 字段级中文注释契约

各库 SQL 的每个字段 MUST 在正上方紧贴一行中文 `--` 注释，格式为「含义和用途；取值：范围、单位、是否可空等」；状态枚举与迁移、不可变需求版本与修订序号、`sha256:` 摘要格式、UTC 时点、条件必填及由哪类业务契约校验须写出。注释覆盖 MUST 由 `check_column_notes` 口径逐字段校验并覆盖 10 张首版表，MUST NOT 以 `COMMENT ON COLUMN` 替代行上注释或在设计文档另写字段字典；`COMMENT ON TABLE` 保留但不替代行上注释。

#### Scenario: 字段缺少行上注释或与语义不符
- **WHEN** 用 `check_column_notes` 口径静态核对任一逻辑库 SQL
- **THEN** 缺注释、注释与状态／单位／可空性／摘要格式／UTC 时点不符的字段被拒绝，不把约定写成数据库约束

#### Scenario: 只为候选表或送审稿补注释
- **WHEN** 方案 §3 其余候选仍默认关闭，或两份 `schema.sql` 仍标「评审稿，非冻结」
- **THEN** 注释契约覆盖要求仍成立，但不以「先补注释再建库」制造归属结论或结构冻结，候选不进入基线

### Requirement: RDDB-06 作用域、唯一性与修订不变量

作用域 MUST 由可信服务上下文的 `tenant_id`／`environment_ref` 与稳定对象标识构成，MUST NOT 由报文自报身份。业务唯一性 MUST 用 `NOT NULL`／`UNIQUE`／`CHECK` 与 `pk_/uk_/ck_/fk_` 命名约束及作用域组合外键兜底，MUST NOT 用可空列绕过唯一性。项目／需求聚合 `positive_int` 修订与不可变 `requirement_version_id`／`version_seq` MUST 分开；完整绑定在同需求版本与主线下唯一且至多一个 `ACTIVE`；`source_event_id` 按可信源、租户、环境唯一；幂等键域为「租户＋环境＋可信主体＋操作＋原键」，同键同参重验权后恢复原回执、同键异参拒绝。`sha256:` 加 64 位小写十六进制摘要、`commit_sha` 完整对象 ID 与 UTC 时点由 `CHECK` 与业务契约共同校验，MUST NOT 以空串、零值、伪造日期或未知填零改写历史事实。

#### Scenario: 同需求版本出现第二个有效绑定或跨租户引用
- **WHEN** 并发建绑定、换版重放或跨域查询试图为同需求版本与原主线产生第二份 `ACTIVE` 绑定，或用另一租户／环境的作用域建立关系
- **THEN** 由作用域组合唯一键、部分唯一索引与组合外键拒绝；旧绑定只转 `SUPERSEDED` 作历史，不登记别名、不以可空列绕过唯一性

#### Scenario: 错版本、错绑、撤权或旧执行代次回执
- **WHEN** 研发动作使用旧需求版本、旧绑定、已 `UNBOUND` 的 CODE 引用或旧轮次／旧 `attempt` 回执
- **THEN** 按当前修订与权威证据条件写失败关闭，迟到回执只留历史、不推进当前阶段；权限不足或影响未知一律 `UNCONFIRMED`，不表示无影响

### Requirement: RDDB-07 事务、幂等、并发与恢复边界

持久命令 MUST 按租户、环境、可信主体、操作及原键去重，本域事务 MUST 原子写状态、规范化输入摘要、回执及最小审计意图；外部调用 MUST 在事务外，已知未决 MUST NOT 清除，每次重放和读取重新验权。建档与分派、归档与新受理、绑定与换版、解绑与撤权 MUST 按当前修订／状态／强 `If-Match` 条件写串行裁决；提交未知 MUST 先按原键查证、不换键重做，不自动重放或续办。事务发件箱只由确有可靠投递需求的事实所有者域同事务写入，MUST NOT 预建控制面全局事件库或跨域补偿表。

#### Scenario: 提交结果未知或宿主重启
- **WHEN** 建档／分派／绑定／追溯写入提交成功未知、宿主重启、应答丢失或外部回执未达
- **THEN** 按原键与原输入摘要查证并重新验权，不重复建档／派发／建绑定，不以超时、查无或空列表推断未执行，未知结果保留待核对状态

#### Scenario: 跨领域写入被要求放进同一事务
- **WHEN** 有人建议把项目域条件写、研发域证据引用与任务中心／审批／成果权威写入放进一个数据库事务或共享写角色
- **THEN** 按总体 §11 与方案 §2 拒绝；两库各自本地事务，跨域只以稳定操作 ID、接口／稳定引用、幂等与显式对账衔接，禁止持锁调用网络

### Requirement: RDDB-08 精简、敏感数据、差异与门禁移交

库表 MUST NOT 保存项目/需求/规格正文、源码与索引、成果字节、Git 原始事实、明文凭据与令牌、跨域终态镜像或第二主数据源；业务、审计和技术日志 MUST 分离。生产／非生产库、账号与凭据 MUST 隔离，迁移与运行角色 MUST 分离。归属冲突（DCG `Q3`／`Q6`）、方案「候选实体」状态、目录口径冲突、协议待联签（RC-J01–RC-J08、RC-G1–RC-G5、机器稿 `UNSIGNED`、15 项逐接口线规）、门禁冲突与历史证据冲突 MUST 分开登记，给出 `RDDB-Q1`–`RDDB-Q5` 与 `RDDB-G1`–`RDDB-G3`，均保持待决／`GATE_PENDING`，增量规格 MUST NOT 并入 `openspec/specs/`。

#### Scenario: 静态校验或隔离库自洽被当作冻结或放行
- **WHEN** 四制品静态核对、逐字段注释核验、相对链接可解析或隔离临时 PostgreSQL 单文件 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 加载通过
- **THEN** 只证明材料完整与 DDL 自洽；不宣称 `Q3`／`Q6` 归属签认、结构冻结、私有接口契约冻结、同条件复测、`P0-12` 真实联验或生产放行，不勾选 `P0-*`／`P1-*`／`REL-*` Case，不启用候选

#### Scenario: 口径冲突被要求就地定版
- **WHEN** 要求把 `_review/standalone/` 候选目录、评审稿报文字段、RC-J* 送审口径或 13 库归属登记就地改写成冻结基线
- **THEN** 只登记差异并交对应 `RDDB-Q*`／`RDDB-G*`；不改正式方案、API 分册／附件、机器稿 `UNSIGNED`、`openspec/config.yaml` 或[归档索引](<../../../../../../dashu-document/归档索引.md>)，不因文档标注提前销项
