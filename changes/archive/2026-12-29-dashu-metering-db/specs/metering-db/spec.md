# Spec Delta

## Purpose

规定计量服务库表设计的唯一权威与两库归属边界：硬额度账户、原子预占、不可变锁价快照、首次发送权、账本与结算、命令去重与稳定回执、费率版本分别由哪一库拥有，事实名、业务唯一键、账期与定点计价、事务边界、目录与 SQL 命名、字段级中文注释及门禁移交在冻结前可判定、可复验，且不把历史迁移、待会签协议或候选投影写成已签认结论。

## ADDED Requirements

### Requirement: MDB-01 唯一权威与设计分层

库表设计 MUST 以[总体方案 V3.5](<../../../../../../01-技术方案/大树总体技术方案-正式版-V3.5.md>) §11、[计量服务技术方案 V1.0](<../../../../../../01-技术方案/大树计量服务技术方案-正式版-V1.0.md>) §2/§3/§4.3–4.8、各约束规范与[归档索引](<../../../../../../归档索引.md>)为唯一基准。[计量 API 正式版 V1.0](<../../../../../../03-接口协议/02-服务 API 分册/大树计量服务 API 接口详细设计-正式版-V1.0.md>)只用于稳定标识、幂等键域、状态轴、锁价与定点计价、账期、回执与错误语义对齐。设计 MUST 只写库归属、核心关系、业务约束、事务边界与字段注释契约；字段类型、默认值、索引、约束名和注释正文由各库 SQL 维护。

#### Scenario: 以现有实现或历史迁移反推库表基线
- **WHEN** `dashu-metering/schema/metering_service.sql`、`schema/007_task_tariffs.sql`、`internal/metering/postgres_*.go`、`internal/task-tariff/postgres.go`、`cmd/metering-task-read`、`testdata/legacy_task_meter_role.sql` 或 `check_metering_contracts.py` 与技术方案的归属或约束不一致
- **THEN** 以技术方案与[数据库设计规范 V1.1](<../../../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)为准并登记差异，不以代码现状裁定，不静默改动正式方案或契约，不执行历史迁移、回填或双读

#### Scenario: 设计文档被当作字段级基线
- **WHEN** 评审要求在设计文档给出逐字段类型、默认值、索引名或 `CREATE TABLE`
- **THEN** 指向对应逻辑库 SQL 与从 SQL 提取的评审字典；设计只保留事实名、业务键、作用域与注释契约，不维护第二份手写字段清单

### Requirement: MDB-02 两库归属与独立事务边界

`dashu-metering` SHALL 是 `metering`（Schema `meter`）与 `task-tariff`（Schema `task_tariff`）两库的事实所有者，两者均为[13 库归属映射](<../../../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)已登记逻辑库，其中 `task-tariff` 的 `Q1` 送审归属仍待责任域签认。两库 MUST 各自独立数据库、所有者、连接、最小权限运行角色与本地事务，MUST NOT 出现跨库外键、JOIN、共享写账号或分布式事务；准入 MUST 只在 `meter` 本域事务保存不可变锁价快照，历史结算 MUST NOT 访问当前费率库或以其在线状态为前置条件；域外只存稳定引用，由权威 API 校验。

#### Scenario: 两库被要求合并或互建外键
- **WHEN** 为锁价读回、历史结算或费率版本校验建议在两库之间建外键、跨库 JOIN、共享连接身份或统一事务
- **THEN** 按总体 §11 与方案 §3 工程门禁拒绝；账户／预占／账本／结算／回执闭合于 `meter`，费率版本闭合于 `task_tariff`，跨域只经稳定版本引用与准入时不可变锁价快照衔接

#### Scenario: 送审归属被当作已签认或新增逻辑库
- **WHEN** `task-tariff` 的 `Q1` 归属未签认，或有人据 Governance 历史 `007_task_tariffs.sql`、方案「计量库／费率库」称谓主张第 14 个逻辑库或物理移动目录
- **THEN** 保持 13 库／7 工程标识与 12 部署单元计数不变，只登记归属冲突并交 `MDB-Q1`，不改动归属登记、不合并两库、不启用改名

### Requirement: MDB-03 精简表清单与不建表清单

库表设计 MUST 以方案 §3 的「逻辑实体／迁移对象」与必须保存事实收敛为 4 组 8 张首版目标表：计量库 `accounts`、`ledger`、`invocations`、`invocation_scope`、`invocation_admissions`、`invocation_resolution`、`reservation_commands`，费率库 `task_tariff.versions`；`meter.balances` MUST 只是由账本汇总的余额视图，不是第二张可写账表。M-06 调额办理意图／审批消费与 M-07 增强报表只读投影只记 2 张候选并默认关闭。每张表 MUST 登记必须保存的事实、业务唯一键与作用域、并发约束与基线状态；MUST NOT 按 18 项私有操作、8 项公开映射或历史迁移 007 扩表，MUST NOT 用 `jsonb` 藏业务唯一键、授权字段或凭据。

#### Scenario: 候选或未冻结能力被提议纳入首版基线
- **WHEN** M-06 自动办理、人工冲正入口、M-07 `PARTIAL` 增强投影、计算资源收费账本或 `meter.balances` 可写余额表被提议写入统一 SQL 基线
- **THEN** 默认关闭并登记候选／未冻结状态，按「冲正入口和审批细节另行冻结」「增强报表单独启用」与上线后结构变更流程另评；估算、确认与未知分列，不生成第二套权威账本

#### Scenario: 领域外事实被要求复制
- **WHEN** 有人建议在计量库保存任务状态／身份／审批／额度镜像、网关 `SEND_INTENT` 与物理发送事实、供应商原始报文、模型／工具正文、全局事件收件箱或平行统计库
- **THEN** 按方案 §1/§2 与总体 §11 拒绝；计量只保留可信归因稳定引用、不可变锁价快照与证据摘要，由任务中心、Identity、权限／审批、网关适配与统一成果权威 API 在线校验

### Requirement: MDB-04 目录与 SQL 命名契约

库表 SHALL 按[提示词](<../../prompt.md>)第 2 条与用户最终裁决，以模块代码仓 `./database/{库名}/schema.sql`（相对模块代码根）为唯一交付位置：一库一目录、目录名为库名、文件名统一 `schema.sql`、DDL 正文不变，计量两库为 `dashu-metering/database/meter/schema.sql` 与 `dashu-metering/database/task_tariff/schema.sql`，逐字段中文注释齐备。`dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 入口、13 份基线名与 `check_layout.py` 登记均已废弃；MUST NOT 恢复统一根、按环境复制或改写 DDL 或另设第二套基线。该口径为最终裁决、不再变更；所有环境共用同一套结构口径，环境差异只限连接、账号、凭据与授权。

#### Scenario: 不同环境需要建空库
- **WHEN** 在开发、测试或生产环境新建空库，或有人提议为该环境单独复制／改写一份 DDL、另设评审目录或第二份基线
- **THEN** 由 DBA 用 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 在目标空库执行同一份 `database/<库名>/schema.sql`（计量两库分别为 `database/meter/schema.sql` 与 `database/task_tariff/schema.sql`），逐字段中文注释齐备，费率库按规范 §5 提供 `btree_gist` 扩展；不新增第二套 SQL、不按环境复制或改写 DDL、不恢复统一 `database/` 根 `<库名>.sql` 旧口径；环境差异只限连接、账号、凭据与授权

#### Scenario: 正式入口沿用旧名或门禁脚本未同步
- **WHEN** 有人沿用已废弃的统一 `database/` 根 `schema.sql`／`<库名>.sql` 入口、`check_layout.py` 的 `SCHEMAS`／`SERVICES`／expected／`extra`／`check_refs`／`check_column_notes`、13 份基线登记或跨仓改造清单，另设评审目录／索引，或把代码目录 `schema.sql` 改名为 `<库名>.sql`、搬进统一根
- **THEN** 判定不符合现行代码仓口径，按 `MDB-Q4` 与 `MDB-G1` 门禁默认阻断；以 `dashu-metering/database/{meter,task_tariff}/schema.sql` 为唯一交付位置，不恢复跨仓脚本与 13 份基线、不把 `schema/metering_service.sql`／`schema/007_task_tariffs.sql` 写成已登记基线、不宣称已过已废弃的 `extra` 门禁，不以旧名文件并存伪装兼容

### Requirement: MDB-05 字段级中文注释契约

各库 SQL 的每个字段 MUST 在正上方紧贴一行中文 `--` 注释，格式为「含义和用途；取值：范围、单位、是否可空等」；有两条状态轴与账本类型等枚举、状态迁移、摘要格式（`sha256:` 加 64 位小写十六进制）、定点单位／币种／精度／舍入时点、账期边界、上下限、默认值或条件必填时写出影响使用的规则，未由 DDL 限定的值说明由哪类业务契约校验。注释覆盖 MUST 由 `check_column_notes` 逐字段校验并覆盖 8 张首版表，新增字段或语义变更 MUST 同步注释，MUST NOT 以 `COMMENT ON COLUMN` 替代行上注释。

#### Scenario: 字段缺少行上注释或与语义不符
- **WHEN** 用 `check_column_notes` 或静态核对检查任一逻辑库 SQL
- **THEN** 缺注释、注释与枚举／单位／币种／可空性／摘要格式／账期不符的字段被拒绝，不把约定写成数据库约束，不在设计文档另写字段字典

#### Scenario: 只为候选表或评审稿补注释
- **WHEN** M-06／M-07 候选仍默认关闭或代码目录 `schema.sql` 仍标「评审稿，非冻结」
- **THEN** 注释契约覆盖要求仍成立，但不以「先补注释再建库」制造归属结论或结构冻结，候选不进入基线、不执行正式空库初始化

### Requirement: MDB-06 作用域、唯一性、账期与计价不变量

作用域 MUST 由受信服务上下文的 `tenant_id`／`env_ref` 与稳定对象标识构成，MUST NOT 由客户端参数自报。`invocation_id` 在租户／环境内 MUST 唯一且一次物理调用只对应一笔预占、一次准入与一套账本事实，同调用换 `dispatch_id`／错派发／摘要冲突以 `409001` 拒绝；`reservation_id` MUST 为该调用唯一权威预占；命令去重 MUST 按「租户＋环境＋稳定网关服务身份＋操作＋原键」唯一且规范化摘要绑定 Path、调用 ID 与全部规范化 Body；`ledger` 与 `accounts` MUST 各有稳定业务键，`task_tariff.versions` 版本 MUST 唯一且时段不重叠。账期 MUST 为 UTC 左闭右开，跨期结算／释放／迟到回执／冲正回原账户与原费率；定点金额 MUST 绑定币种与锁定费率、单位不可换算或跨币种求和，MUST NOT 以空串、零值、伪造日期、未知填零或当前价格改写历史事实。

#### Scenario: 同一调用出现第二份预占或被跨租户引用
- **WHEN** 并发准入、重放或跨域查询试图为同一 `invocation_id` 产生第二份 HOLD，或用另一租户／环境的账户、审批、派发、证据引用建立关系
- **THEN** 由作用域组合唯一键与组合外键拒绝；重放只返回原 `reservation_id` 与原回执且不授第二次发送权，不登记别名，不以可空列或零值绕过唯一性

#### Scenario: 周期切换、费率变化或重复账项
- **WHEN** 日切／月切后新调用与迟到回执并发，或有人用新费率重算历史结算、为同调用同账户追加第二笔 HOLD／结算／释放
- **THEN** 新准入归新周期、原调用仍归原账户与原锁价快照；账本 append-only 不覆写历史、纠正追加冲正，重复证据不双计；单位不明、币种缺失或重叠周期无同时约束策略时拒绝准入，不以缺失当无限额

### Requirement: MDB-07 事务、幂等、并发与恢复边界

合并准入 MUST 在 `meter` 本地事务内原子提交全命中账户的条件扣减、每账户 HOLD、不可变锁价快照、派发绑定、唯一首次发送权、原回执与最小审计意图，任一账户不足则整笔不预占、不授许可；结算、释放／围栏、命令受理与查证 MUST 分别闭合于本域事务，永久禁入与原子准入共享同一持久裁决点。幂等 SHALL 按 MDB-06 键域唯一，同键同参返回原回执但不重放发送许可、同键异参 `409002`、提交未知先按原键／原调用查证；外部调用 MUST 在事务外，余额与即时权限及写后确认 MUST NOT 从滞后副本读。到点扫描 MUST 按持久下次查证时间恢复 `RESERVED`／`RECONCILING` 且未知保留全额占额，MUST NOT 以超时、查无或依赖故障当作可释放证据。

#### Scenario: 准入响应丢失或最终用量未知
- **WHEN** 合并准入提交／回包丢失、网关退出且未发送任何对账通知、供应商用量证据缺失或结算请求回包丢失
- **THEN** 按原 `invocation_id`、原键、原 `request_digest` 与持久下次查证时间查证，不换键重发、不补发供应商请求、不写零结算；保留全额 HOLD 与原派发，证据冲突持久隔离并升级，不把 `RECONCILING` 当作零用量

#### Scenario: 事务内调用网络或从副本读余额
- **WHEN** 提交持锁调用网关／供应商／审批权威，或从可能滞后的只读副本判断余额、即时权限与写后确认
- **THEN** 按[数据库设计规范 V1.1](<../../../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §4 拒绝；采用小事务、账户 → 调用 → 命令的固定加锁顺序与域内条件写，多个硬账户全成全败，事务发件箱只由确有可靠投递需求的事实所有者域同事务写入

### Requirement: MDB-08 精简、敏感数据、恢复与差异／门禁移交

库表 MUST NOT 保存明文 token／凭据、供应商原始报文、敏感全文日志、模型／工具正文、跨域镜像或第二主数据源；报表 MUST NOT 返回账本或供应商回执正文，诊断独立授权且只披露获准的本域关联引用。保留窗口与建议值 MUST 标「建议／待签认」；方案命名、归属、目录口径、协议、门禁与历史证据冲突 MUST 分开登记，给出 `MDB-Q1`–`MDB-Q5` 与 `MDB-G1`–`MDB-G3`，均保持 `GATE_PENDING`，且增量规格 MUST NOT 并入 `openspec/specs/`。

#### Scenario: 严格校验被当作冻结或放行
- **WHEN** `openspec validate dashu-metering-db --strict`、`openspec status --change dashu-metering-db` 与四制品静态核对通过
- **THEN** 只证明材料完整；不宣称 `Q1` 归属签认、结构冻结、私有接口契约冻结、空库同条件复测、真实联验或生产放行，不勾选 `P0-*`／`REL-*`／`BG-M*` Case，不启用 M-06／M-07 候选

#### Scenario: 恢复演练或保留期限定版
- **WHEN** 责任域演练备份、PITR 或复核幂等水位、未决预占、原费率与锁价快照、回执、事件水位与撤权记录
- **THEN** 由各权威库责任域给出 RPO/RTO 与证据；不改写已提交终态、不复活旧发送权、不把局部证据或孤立对象当恢复依据，恢复后不重复执行事务外副作用，未确认副作用或在途调用不得按短期缓存清理
