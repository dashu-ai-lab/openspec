# Spec Delta

## Purpose

规定 `dashu-identity` 第二逻辑库 `employee_org_sync`（13 库映射历史名 `directory-delivery`）库表设计的唯一权威与送审归属边界：员工组织关系同步检查点／发布世代、员工与组织绑定同步事实、稳定命令去重与回执、撤权传播水位与来源引用时点分别由哪些最小事实承载，事实名、作用域业务键、状态与期限、事务幂等与传播水位、目录与 SQL 命名、字段级中文注释及门禁移交在冻结前可判定、可复验，且不把送审归属、历史夹具、协议评审稿或候选表写成已签认结论。

## ADDED Requirements

### Requirement: DDDB-01 唯一权威与设计分层

库表设计 MUST 以[总体方案 V3.5](<../../../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11、[身份认证服务技术方案 V1.0](<../../../../../../dashu-document/06-补充资料/01-专项与评审/身份认证服务技术方案-正式版-V1.0.md>) §1/§6/§6.1/§6.1.1、[数据库设计规范 V1.1](<../../../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7、各约束规范、[归档索引](<../../../../../../dashu-document/归档索引.md>)与[接口评审状态清单](<../../../../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)为唯一基准。[身份认证服务 API 协议 V1](<../../../../../../dashu-document/03-接口协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>)只用于稳定标识、幂等键域、撤权目标与事件信封语义对齐。设计 MUST 只写库归属、核心关系、业务约束、事务边界与注释契约；字段类型、默认值、索引、约束名与注释正文由各库 SQL 维护。

#### Scenario: 以历史夹具或实现代码反推库表基线
- **WHEN** `internal/directorycheckpoint/001_checkpoint.sql` 的 4 列 `binding_checkpoint`、`runner.go`／`source.go` 的比较并推进、`internal/pgstore/binding_sync.go`／`binding_management.go` 的 `identity_auth` 写路径或同域测试与技术方案的归属／约束不一致
- **THEN** 以技术方案与[数据库设计规范 V1.1](<../../../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)为准并登记差异，不以代码现状裁定，不照抄历史结构当目标基线，不静默改动正式方案或契约，不执行历史迁移、回填或双读

#### Scenario: 设计文档被当作字段级基线
- **WHEN** 评审要求在设计文档给出逐字段类型、默认值、索引名或 `CREATE TABLE`
- **THEN** 指向 `database/employee_org_sync/schema.sql` 与从 SQL 提取的评审字典；设计只保留事实名、业务键、作用域与注释契约，不维护第二份手写字段清单

### Requirement: DDDB-02 归属裁决与两库隔离

`directory-delivery`（历史名，现行库名 `employee_org_sync`）归 `dashu-identity` SHALL 保持[13 库归属映射](<../../../../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) `:65` 的**「送审口径，Q3 复核」**，不是责任域签认。`identity_auth` 与 `employee_org_sync` 两库 MUST 分别持有独立 `schema.sql`、独立数据库、所有者、连接、最小权限运行角色与本地事务，MUST NOT 出现跨库外键、JOIN、共享写账号或分布式事务，MUST NOT 引用 `identity_auth` 任何表；本变更只补第二库，MUST NOT 改 `identity_auth` 既有基线、改 13 库／7 工程标识计数或新增第 14 库。

#### Scenario: 送审归属被当作已签认或两库被要求合并
- **WHEN** `Q3` 归属未签认，或有人建议把 `employee_org_sync` 并入 `identity_auth`、共用连接与写账号、跨库 JOIN 核对绑定事实，或据本变更主张第 14 个逻辑库
- **THEN** 保持 13 库／7 工程标识与 12 部署单元计数不变，只登记归属冲突并交 `DDDB-Q1`，不移动目录、不改归属登记、不启用跨库引用或共享角色

#### Scenario: 依赖既有 `identity-db` 门禁结论
- **WHEN** 有人引用 `ID-G1`–`ID-G5`、Q1–Q9 或 `identity_auth/schema.sql` 的既有裁决作为第二库已签认／已冻结的证据
- **THEN** 明确[identity-db 设计](<../../../../archive/2026-12-28-identity-db/design.md>)只覆盖 `identity_auth` 的 18 张目标表，本变更不代签、不销项、不改其门禁状态，也不以第二库评审稿回填第一库基线

### Requirement: DDDB-03 精简首版表清单与不建表清单

首版基线 MUST 收敛为 4 组 8 张表：检查点与发布世代（`delivery_checkpoints`、`delivery_generations`）、员工与组织绑定同步事实（`employee_binding_anchors`、`employee_binding_facts`、`organization_relation_facts`）、稳定命令去重与回执（`delivery_command_receipts`）、撤权／传播水位与来源引用时点（`revocation_propagation`、`delivery_source_refs`）。每项 MUST 登记必须保存的事实、作用域业务键、并发约束与「首版／候选默认关闭」状态；目录别名映射、漏送补偿队列与域内事务发件箱 MUST 只记候选并默认关闭。

#### Scenario: 严格不建对象被提议入库
- **WHEN** 有人建议保存身份凭据／令牌／一次性码、会话与委托、`identity_auth` 18 张表镜像、审批／权限／任务／计量／成果跨域镜像、企业目录完整副本与员工敏感全文、厂商原始报文、全局事件收件箱或逐接口命令表
- **THEN** 按总体 §11、身份方案 §1/§6 与[数据库设计规范 V1.1](<../../../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1/§6 拒绝；员工组织关系同步侧只留自身检查点、世代、最小投影、回执与传播水位，外域事实由权威 API 在线校验

#### Scenario: 候选或未冻结能力被提议纳入首版
- **WHEN** 目录别名／多目录自动归并、漏送／跳号补偿队列、域内事务发件箱或逐连接事件收件箱被提议写入统一结构基线
- **THEN** 默认关闭并登记候选状态，按目录权威证据与私有线规冻结后另评；不新增正式状态枚举、不扩表、不建第二套权威日志

### Requirement: DDDB-04 目录与 SQL 命名契约

库表 SHALL 以前几轮最终裁决的模块代码仓 `./database/{库名}/schema.sql` 为唯一交付位置，即 `dashu-identity/database/employee_org_sync/schema.sql`：一库一目录、目录名为库名（Schema 名）、文件名统一 `schema.sql`、逐字段中文注释齐备、所有环境共用同一套结构口径，环境差异只限连接、账号、凭据与授权。SQL 头部 MUST 标明「评审稿，非冻结」、依据、唯一现行口径、单库 Schema 对象范围、不冒充正式空库入口、不启用候选；统一 `database/` 根 `<库名>.sql` 入口、13 份基线名与 `check_layout.py` 登记已废弃，MUST NOT 恢复或另写第二套基线。

#### Scenario: 不同环境需要建空库
- **WHEN** 在开发、测试或生产环境新建空库，或有人提议为该环境单独复制／改写一份 DDL、另设 `candidate/`／`_review/` 评审目录
- **THEN** 由 DBA 在目标独立空库以 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 执行同一份 `database/employee_org_sync/schema.sql`；应用启动不改表结构，不执行历史迁移或回填

#### Scenario: 评审稿被当作正式入口或归属未签认即做跨仓改造
- **WHEN** 有人沿用统一根 `<库名>.sql` 入口、`check_layout.py` 登记，或把评审稿当作正式空库初始化入口并同步修改测试夹具路径
- **THEN** 判定不符合现行代码仓口径并按 `DDDB-Q1`／`DDDB-G1` 默认阻断；签认前不改 `internal/*`、既有授权配置或夹具路径，不以新旧名并存伪装兼容

### Requirement: DDDB-05 字段级中文注释契约

`schema.sql` 的每个字段 MUST 在正上方紧贴一行中文 `--` 注释，格式为「含义和用途；取值：范围、单位、是否可空等」；状态枚举与一次性迁移、发布代次／序号、`sha256:` 加 64 位小写十六进制的摘要格式、UTC 时点与有效期、条件必填以及由哪类业务契约校验 MUST 写出。覆盖 MUST 由 `check_column_notes` 口径逐字段校验并覆盖 8 张首版表；`COMMENT ON TABLE` 保留但 MUST NOT 替代行上注释，设计文档 MUST NOT 另写字段字典。

#### Scenario: 字段缺少行上注释或与语义不符
- **WHEN** 用 `check_column_notes` 口径静态核对 `database/employee_org_sync/schema.sql`
- **THEN** 缺注释、注释与状态／单位／可空性／摘要格式／有效期不符的字段被拒绝；由业务契约校验的部分不写成数据库约束，条件必填与 `NOT NULL`／`CHECK` 口径一致

### Requirement: DDDB-06 作用域、唯一性与状态／期限不变量

作用域 MUST 由可信服务上下文的 `tenant_id`／`environment_ref` 与稳定对象标识构成，MUST NOT 由报文自报身份。一来源键一员工锚点、一成员键一主体、`delivery_generations` 的「作用域＋发布代次＋序号」、`delivery_command_receipts` 的「租户＋环境＋操作＋操作 ID」 MUST 各有稳定业务唯一键；`ACTIVE`／`BLOCKED`、`OPEN`／`CONFIRMED`／`ABANDONED`、`FRESH`／`STALE`／`UNKNOWN` 等状态 MUST 由 `CHECK` 兜底并只按当前状态条件写一次性迁移；`sha256:` 摘要格式、发布代次与序号正整数、UTC 时点有效期与条件必填 MUST 由 `NOT NULL`／`UNIQUE`／`CHECK`／`fk_` 作用域组合外键兜底，MUST NOT 以空串、零值、可空列或伪造日期绕过唯一性或代替未知事实。

#### Scenario: 同一来源键被要求换绑或跨作用域引用
- **WHEN** 并发快照、重放或跨域查询试图把同一 `provider_subject_id` 指向第二个 `employee_id`、把同一成员键指向第二个主体，或用另一租户／环境的检查点建立组合外键关系
- **THEN** 由 `employee_binding_anchors` 唯一键与作用域组合外键拒绝；目录同步不得自动换绑，冲突只进入核对与人工核验，不覆盖历史绑定

#### Scenario: 世代缺口、核验到期或提交结果未知
- **WHEN** 权威日志出现漏送／跳号、来源新鲜度超期、`source_revision` 旧版本或同版本异参、确认回执丢失
- **THEN** 检查点按 `ACTIVE`→`BLOCKED` 阻断并由新源读取权威头，受影响敏感操作失败关闭；同键同参返原回执、同键异参拒绝、未知按原键查证，不延长 `verified_until`／`expires_at`，不以到达时间或伪造日期替代权威时点

### Requirement: DDDB-07 事务、幂等与恢复边界

员工组织关系同步事实 MUST 闭合于 `employee_org_sync` 本地小事务：检查点用比较并推进（compare-and-advance）条件写，固定加锁顺序、不持锁调用网络；外部 Identity／目录权威／厂商调用 MUST 在事务外；发布代次／序号与 `source_revision` MUST 由权威源单调推进，漏送／跳号或来源切换先核对权威快照。幂等 MUST 按稳定操作 ID＋请求摘要＋持久回执，同键同参返原回执、同键异参拒绝、提交结果未知按原键查证；撤权传播水位 MUST 与权威不可用的失败关闭分开记录，`UNKNOWN` MUST NOT 被写成已确认撤权。

#### Scenario: 检查点确认结果未知或进程重启
- **WHEN** `ConfirmBindingReplay` 提交结果未知、进程重启、权威日志缺口或回执匹配失败
- **THEN** 从新源读取权威检查点与当前世代，不重发旧确认、不换键补发、不虚构停用／活跃快照；`UNKNOWN` 保留待核对与告警，恢复后按原坐标查证再推进水位

#### Scenario: 撤权传播与在线验权被混为一谈
- **WHEN** 有人以异步通知送达、传播水位推进或候选仓储回执作为全部在线验权点已消费权威拒绝事实的证明
- **THEN** 明确权威撤权事实属 `identity_auth`、在线生效不由第二库证明；异步传播只用于在途取消、对账和审计，依赖不可用时失败关闭且不伪装成已撤销

### Requirement: DDDB-08 精简、敏感数据、差异与门禁移交

库表 MUST NOT 保存明文凭据、原始令牌、厂商原始报文、员工敏感全文或跨域镜像；业务、审计与技术日志 MUST 分离，生产／非生产库、账号与凭据 MUST 隔离，迁移与运行角色 MUST 分离。归属冲突（Q3）、方案与评审稿状态、目录与历史夹具口径冲突、协议待联签、门禁冲突（`ID-G1`–`ID-G5`、Q1–Q9 与既有 `DG/CG/CPDB/...-G*`）与历史证据冲突 MUST 分开登记，给出 `DDDB-Q1`–`DDDB-Q5` 与 `DDDB-G1`–`DDDB-G3`，均保持待决／`GATE_PENDING`；增量规格 MUST NOT 并入 `openspec/specs/`。

#### Scenario: 静态核验或隔离库执行被当作冻结或放行
- **WHEN** 四制品相对链接、逐字段注释、命名约束与隔离临时 PostgreSQL 空库的 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 单文件执行均通过
- **THEN** 只证明材料完整与 DDL 自洽；不宣称 `Q3` 归属签认、结构冻结、契约冻结、真实联验或生产放行，不勾选 `P0-*`／`REL-*`／`BG-*` Case，不启用候选

#### Scenario: 口径冲突被要求就地定版
- **WHEN** 有人要求把送审归属、评审稿协议、历史夹具路径、目录新鲜度／保留窗口或 RPO／RTO 就地写成冻结基线
- **THEN** 冲突只登记并交对应 `DDDB-Q*`／`DDDB-G*`，由各权威库责任域给出证据；不改写已提交终态、不复活旧检查点、不重复执行事务外副作用、不因文档标注提前销项
