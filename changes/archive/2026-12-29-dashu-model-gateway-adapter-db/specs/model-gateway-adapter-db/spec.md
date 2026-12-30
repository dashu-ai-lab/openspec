# Spec Delta

## Purpose

规定模型网关适配服务两个扩展逻辑库的库表设计唯一权威与归属边界：运行能力确认与发布世代、派遣意图与首次物理发送权分别由哪一库拥有，事实名、作用域业务键、状态与有效期、受限函数与角色围栏、事务幂等与恢复边界、目录与 SQL 命名、字段级中文注释及门禁移交在冻结前可判定、可复验，且不把评审稿、历史迁移线索或本机试点写成已签认结论。

## ADDED Requirements

### Requirement: MGADB-01 唯一权威与设计分层

库表设计 MUST 以[总体方案 V3.5](<../../../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §11、[模型网关技术方案（评审稿）](<../../../../../../dashu-document/01-技术方案/企业复用与网关扩展/大树模型网关适配服务技术方案 V1.0（评审稿）.md>) §1.1–1.3/§2/§3.2/§3.4/§3.5.2/§6.1、各约束规范与[归档索引](<../../../../../../dashu-document/归档索引.md>)为唯一基准。[网关 API 分册（评审稿）](<../../../../../../dashu-document/03-接口协议/02-服务 API 分册/企业复用与网关扩展/大树模型网关适配服务 API 接口详细设计 V1.0（评审稿）.md>)只用于状态轴、键域、有效期与回执语义对齐。设计 MUST 只写库归属、核心关系、业务约束、事务边界与注释契约；字段类型、默认值、索引、约束名与注释正文由各库 SQL 维护。

#### Scenario: 以现有代码或历史迁移反推库表基线
- **WHEN** `dispatch/postgres.go`、`dispatch/bounds_postgres.go`、`dispatch/*_test.go` 引用的 `schema/001|008|009_*.sql` 线索或 `pilot/verify.py` 本机试点与技术方案的归属或约束不一致
- **THEN** 以技术方案与[数据库设计规范 V1.1](<../../../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)为准并登记差异，不以代码现状裁定，不静默改动正式方案或契约，不执行历史迁移、回填或双读

#### Scenario: 设计文档被当作字段级基线
- **WHEN** 评审要求在设计文档给出逐字段类型、默认值、索引名或 `CREATE TABLE`
- **THEN** 指向对应逻辑库 SQL 与从 SQL 提取的评审字典；设计只保留事实名、业务键、作用域与注释契约，不维护第二份手写字段清单

### Requirement: MGADB-02 两库归属与独立事务边界

`model-gateway-adapter` SHALL 是 `execution-bounds`（Schema `execution_caps`）与 `gateway-dispatch`（Schema `gateway_dispatch`）两库的事实所有者，两者均为[13 库归属映射](<../../../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)已登记逻辑库，`Q3` 送审归属仍待责任域签认、不计 12 部署单元。两库 MUST 各自独立数据库、所有者、连接、最小权限运行角色与本地事务，MUST NOT 出现跨库外键、JOIN、共享写账号或分布式事务；发送日志写入、能力发布与能力只读三类角色 MUST 分离，域外只存稳定引用并由权威 API 校验。

#### Scenario: 两库被要求合并或互建外键
- **WHEN** 为能力世代核对或发送门禁建议在两库之间建外键、跨库 JOIN、共享连接池或统一事务
- **THEN** 按总体 §11 与方案 §1.3 拒绝；派遣意图闭合于 `gateway_dispatch`，能力确认闭合于 `execution_caps`，跨域衔接只经受信应用编排与稳定引用

#### Scenario: 送审归属被当作已签认或新增逻辑库
- **WHEN** `Q3` 归属未签认，或有人据 Higress 伴随容器、`cmd/execution-bounds-read` 主张第 14 个逻辑库、独立部署单元或把两库挂到控制面
- **THEN** 保持 13 库／7 工程标识与 12 部署单元计数不变，只登记归属冲突并交 `MGADB-Q2`，不改归属登记、不改控制面零业务库、不启用物理移动

### Requirement: MGADB-03 精简表清单与受限函数清单

首版基线 MUST 收敛为 2 库 4 张表与 6 个受限函数：`gateway_dispatch.scopes/intents` 及 `prepare_intent`、`mark_send_intent`、`intent_state`；`execution_caps.publication_heads/attestations` 及 `publication_state`、`publish_bounds`、`revoke_bounds`。每张表 MUST 登记必须保存的事实、作用域业务键、并发约束与基线状态；函数 MUST 以 `SECURITY DEFINER` 收窄状态迁移，运行角色 MUST NOT 直接改写底层表。方案 §2 的 `gateway_receipt`、§3.2 开门／关门集合与未发送围栏证据、§6.1 第 4 步证据回读缺口 MUST 只记候选并默认关闭。

#### Scenario: 候选或未冻结能力被提议纳入首版基线
- **WHEN** 可信上游回执、用量证据、门禁登记、关闭集合或 `NOT_SENT_FENCE` 持久围栏被提议写入统一结构基线
- **THEN** 默认关闭并登记候选／未冻结状态，按方案 §6.1 第 4 步与私有接口线规冻结后另评；不生成第二套权威日志、不新增正式状态枚举

#### Scenario: 领域外事实被要求复制
- **WHEN** 有人建议在网关两库保存计量账户与账本、费率版本、任务／身份／审批／额度镜像、供应商原始报文、模型与提示词正文或全局事件收件箱
- **THEN** 按方案 §1.3 与总体 §11 拒绝；网关只保留自身发送意图、能力确认与稳定引用，外域事实由权威 API 在线校验

### Requirement: MGADB-04 目录与 SQL 命名契约

库表 SHALL 以前几轮最终裁决的模块代码仓 `./database/{库名}/schema.sql` 为唯一交付位置，即 `model-gateway-adapter/database/gateway_dispatch/schema.sql` 与 `.../database/execution_caps/schema.sql`：一库一目录、目录名为 Schema 名、文件名统一 `schema.sql`、逐字段中文注释齐备、所有环境共用同一套结构口径。`schema/001|008|009_*.sql` 与 `GATEWAY_TEST_BOUNDS_SCHEMA_DIR`／`GATEWAY_TEST_POSTGRES_DSN` MUST NOT 被写成初始化入口；统一 `database/` 根与 `check_layout.py` 登记已废弃，MUST NOT 恢复或另写第二套基线。

#### Scenario: 不同环境需要建空库
- **WHEN** 在开发、测试或生产环境新建空库，或有人提议为该环境单独复制／改写一份 DDL、另设评审目录
- **THEN** 由 DBA 用 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 在目标空库执行同一份 `database/<库名>/schema.sql`；环境差异只限连接、账号、凭据与授权，应用启动不改表结构

#### Scenario: 测试夹具被当作正式入口或口径冲突未裁决
- **WHEN** 有人沿用统一根 `<库名>.sql` 入口、`check_layout.py` 登记，或把测试读取的 `schema/001|008|009_*.sql` 与 `database/<库名>/schema.sql` 写成并存的两套基线
- **THEN** 判定不符合现行代码仓口径并按 `MGADB-Q1`／`MGADB-G1` 默认阻断；签认前不改写代码测试路径、不执行正式空库初始化、不以旧名文件并存伪装兼容

### Requirement: MGADB-05 字段级中文注释契约

各库 SQL 的每个字段 MUST 在正上方紧贴一行中文 `--` 注释，格式为「含义和用途；取值：范围、单位、是否可空等」；状态与状态迁移、`sha256:` 摘要格式、`dispatch`／`owner` 随机数、发布 `revision`／`blocked`、观察后 120 秒有效期、撤销时点、资源 `jsonb` 边界及由哪类业务契约校验须写出。注释覆盖 MUST 由 `check_column_notes` 口径逐字段校验并覆盖 4 张首版表，MUST NOT 以 `COMMENT ON COLUMN` 替代行上注释或在设计文档另写字段字典。

#### Scenario: 字段缺少行上注释或与语义不符
- **WHEN** 用 `check_column_notes` 口径静态核对任一逻辑库 SQL
- **THEN** 缺注释、注释与状态／单位／可空性／摘要格式／有效期不符的字段被拒绝，不把约定写成数据库约束

#### Scenario: 只为候选表或送审稿补注释
- **WHEN** 回执／围栏候选仍默认关闭，或两份 `schema.sql` 仍标「评审稿，非冻结」
- **THEN** 注释契约覆盖要求仍成立，但不以「先补注释再建库」制造归属结论或结构冻结，候选不进入基线

### Requirement: MGADB-06 作用域、唯一性与状态／期限不变量

作用域 MUST 由可信服务上下文的 `tenant_id`／`environment_ref` 与稳定对象标识构成，MUST NOT 由报文自报身份。`scopes` 授权范围、`intents` 原调用键与 `dispatch`／`owner` 双随机数、`publication_heads` 的 `(tenant_id, environment_ref, lane_key, profile_digest)` MUST 各有稳定业务唯一键；`expires_at` MUST 大于观察时点且相差不超过 120 秒，`revision=0` MUST NOT 作为能力世代，`blocked` 撤权 MUST NOT 被续期覆盖，`IntentState` MUST NOT 有自动 TTL 删除。同键同参重验权后恢复原回执、同键异参拒绝，MUST NOT 以空串、零值、伪造日期或未知填零改写历史事实。

#### Scenario: 同一调用出现第二次物理发送资格或被跨租户引用
- **WHEN** 并发准入、重放或跨域查询试图为同一 `invocation_id` 产生第二份 `PREPARED`／`SEND_INTENT`，或用另一租户／环境的授权范围建立关系
- **THEN** 由作用域组合唯一键、组合外键与一次性状态迁移拒绝；重放只按原键查证且不返回原进程随机数，不登记别名、不以可空列绕过唯一性

#### Scenario: 能力已撤销或超过有效窗口
- **WHEN** 同代能力已被 `blocked` 撤权、`attestations` 已过 `expires_at`、发布头 `revision=0`，或观察时间取自进程本机时钟
- **THEN** 只读快照与出站门禁统一失败关闭；撤销不得被续期清除，有效期从权威主库观察时点计算，不读副本或旧快照

### Requirement: MGADB-07 事务、幂等、持久与恢复边界

`prepare` 与 `mark` MUST 各自独立显式事务、`Read Committed` 与 `SET LOCAL synchronous_commit = on`；提交不可靠 MUST 按 `ErrUncertain` 失败关闭。外部验权／准入／供应端调用 MUST 在事务外，持久表、WAL／`fsync`／`full_page_writes`、非备库、函数范围检查与「运行角色不持表级权限、不是对象所有者、无角色成员」共同构成运行时围栏。未知发送 MUST 保持原状态供恢复，MUST NOT 重发、换键或以超时／查无推断未发送；主备切换须保证已确认意图不丢失并隔离旧主。

#### Scenario: 意图提交结果未知或进程重启
- **WHEN** `mark_send_intent` 提交成功未知、进程重启、供应端断流或结算回执丢失
- **THEN** 按原 `invocation_id` 与原摘要查证，不重发、不补领许可、不写零用量；无可信终局时保留原状态与占额，按 `NOT_SENT_FENCE`／`FINAL_NO_CHARGE` 契约申请释放

#### Scenario: 角色越权或从备库读权威状态
- **WHEN** 运行角色持有底层表写权限、具备角色成员或对象所有权，或能力快照、发送状态从备库／滞后副本读取
- **THEN** 构造函数预检与只读入口失败关闭；只有具备限定函数 `EXECUTE`、无表级权限且主库可用的身份可推进状态，不以 `SET ROLE` 或共享账号绕过

### Requirement: MGADB-08 精简、敏感数据、差异与门禁移交

库表 MUST NOT 保存厂商密钥／Bearer、原始请求与供应商正文、敏感全文日志、模型／工具正文、跨域镜像或第二主数据源；业务、审计和技术日志 MUST 分离。生产／非生产库、账号与凭据 MUST 隔离，迁移与运行角色 MUST 分离，只读角色 MUST NOT 获写能力。归属、方案评审稿、目录与历史迁移、协议待联签、门禁状态与历史证据冲突 MUST 分开登记，给出 `MGADB-Q1`–`MGADB-Q5` 与 `MGADB-G1`–`MGADB-G3`，均保持 `GATE_PENDING`，增量规格 MUST NOT 并入 `openspec/specs/`。

#### Scenario: 严格校验被当作冻结或放行
- **WHEN** `openspec validate dashu-model-gateway-adapter-db --strict`、`openspec status --change dashu-model-gateway-adapter-db` 与四制品静态核对通过
- **THEN** 只证明材料完整；不宣称 `Q3` 归属签认、结构冻结、私有接口契约冻结、空库同条件复测、真实联验或生产放行，不勾选 `P0-*`／`REL-*`／`BG-*` Case，不启用候选

#### Scenario: 恢复演练或口径冲突被要求就地定版
- **WHEN** 责任域演练备份、PITR、双实例崩溃恢复，或要求把测试夹具路径、评审稿协议、Sidecar 送审口径就地写成冻结基线
- **THEN** 由各权威库责任域给出 RPO/RTO 与证据，冲突只登记并交对应 `MGADB-Q*`／`MGADB-G*`；不改写已提交终态、不复活旧发送权、不重复执行事务外副作用、不因文档标注提前销项
