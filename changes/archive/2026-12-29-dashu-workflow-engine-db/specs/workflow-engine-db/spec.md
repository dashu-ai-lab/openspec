# Spec Delta

## Purpose

规定工作流引擎库表设计的唯一权威与两库归属边界：运行状态、节点、调用、事件、检查点及命令回执分别由哪一库拥有，事实名、业务唯一键、纪元与序号、事务边界、目录与 SQL 命名、字段级中文注释及门禁移交在冻结前可判定、可复验，且不把历史迁移、候选围栏或待联签协议写成已签认结论。

## ADDED Requirements

### Requirement: WEDB-01 唯一权威与设计分层

库表设计 MUST 以[总体方案 V3.5](<../../../../../../01-技术方案/大树总体技术方案-正式版-V3.5.md>) §11、[工作流引擎技术方案 V1.0](<../../../../../../01-技术方案/大树工作流引擎技术方案-正式版-V1.0.md>) §7.2/§7.4、各约束规范与[归档索引](<../../../../../../归档索引.md>)为唯一基准。[Engine API 正式版 V1.0](<../../../../../../03-接口协议/02-服务 API 分册/大树 Workflow Engine API 接口详细设计-正式版-V1.0.md>)只用于稳定标识、幂等键域、纪元／事件序号、回执与错误语义对齐。设计 MUST 只写库归属、核心关系、业务约束、事务边界与字段注释契约；字段类型、默认值、索引、约束名和注释正文由各库 SQL 维护。

#### Scenario: 以现有实现或历史迁移反推库表基线
- **WHEN** `execution/dashu-workflow-engine/migrations/001_workflow_execution.sql`–`006`、`internal/application/persistent.go`、`persistent_progress.go`、历史 Go 持久仓或本机隔离库试点与技术方案的归属或约束不一致
- **THEN** 以技术方案与[数据库设计规范 V1.1](<../../../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)为准并登记差异，不以代码现状裁定，不静默改动正式方案或契约，不执行历史迁移、回填或双读

#### Scenario: 设计文档被当作字段级基线
- **WHEN** 评审要求在设计文档给出逐字段类型、默认值、索引名或 `CREATE TABLE`
- **THEN** 指向对应逻辑库 SQL 与从 SQL 提取的评审字典；设计只保留事实名、业务键、作用域与注释契约，不维护第二份手写字段清单

### Requirement: WEDB-02 两库归属与独立事务边界

`dashu-workflow-engine` SHALL 是 `workflow-execution`（Schema `workflow_execution`）与 `workflow-checkpoints`（Schema `workflow_checkpoint_objects`）两库的事实所有者，两者均为[13 库归属映射](<../../../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)已登记逻辑库。两库 MUST 各自独立数据库、所有者、连接、最小权限运行角色与本地事务，MUST NOT 出现跨库外键、JOIN、共享写账号或分布式事务；域外只存稳定引用，由权威 API 校验。

#### Scenario: 两库被要求合并或互建外键
- **WHEN** 为检查点读回或运行恢复建议在两库之间建外键、跨库 JOIN、共享连接身份或统一事务
- **THEN** 按总体 §11 工程门禁拒绝；运行元数据闭合于 `workflow_execution`，受保护状态正文闭合于 `workflow_checkpoint_objects`，跨域只经稳定 `checkpoint_id` 与权威读权衔接

#### Scenario: 名形态差异被当作新增逻辑库
- **WHEN** 方案 §7.4 的「运行数据库拟名 `dashu_workflow_execution`」与两个已登记逻辑库名／Schema 名不一致，或有人据此主张第 14 个逻辑库
- **THEN** 保持 13 库／7 工程标识与 12 部署单元计数不变，只登记命名冲突并交 `WEDB-Q1`，不改 `SERVICES`／`check_layout.py`、不合并两库

### Requirement: WEDB-03 精简表清单与不建表清单

库表设计 MUST 以方案 §7.2/§7.4 的「必须保存的事实」收敛为 4 组 7 张首版目标表：`workflow_run`、`node_execution`、`node_invocation`、`run_event`、`run_checkpoint`、`run_operation`、`checkpoint_object`；`W1-J01` 尝试级父围栏与决定级待裁决意图只记 2 张候选表并默认关闭。每张表 MUST 登记必须保存的事实、业务唯一键与作用域、并发约束与基线状态；MUST NOT 按接口数、节点数或历史迁移扩表，MUST NOT 用 `jsonb` 藏业务唯一键、授权字段或凭据。

#### Scenario: 候选实现细节被提议纳入首版基线
- **WHEN** `W1-J01` 持久围栏、迁移 006 的 `result_write_digest`／`RECONCILE_RESULT`、派生索引权威或按接口拆分的命令表被提议写入统一 SQL 基线
- **THEN** 默认关闭并登记候选／历史证据状态，按方案 §7.4「实施评审候选，非 DDL」与上线后结构变更流程另评；派生索引丢失时由已提交事实重建，不生成第二套权威

#### Scenario: 领域外事实被要求复制
- **WHEN** 有人建议在运行库保存根任务／审批／额度镜像、计量账本、定义 DSL、节点能力目录、组件 Schema、全局事件收件箱或只读投影
- **THEN** 按方案 §7.3 与总体 §11 拒绝；引擎只保留稳定引用、不可变版本绑定与证据摘要，由任务中心、审批、计量、定义与成果权威 API 在线校验

### Requirement: WEDB-04 目录与 SQL 命名契约

正式空库入口 SHALL 按本轮用户裁决统一为 `database/<工程标识>/<逻辑库>/<库名>.sql`，`<库名>` 取该逻辑库的 Schema 名（[13 库归属映射](<../../../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) Schema 列保持现值）；[数据库设计规范 V1.1](<../../../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 与方案 §7.4 原定的 `schema.sql` 入口名由本裁决覆盖，MUST NOT 保留旧名文件形成第二套入口。按[提示词](<../../prompt.md>)生成的代码目录评审稿 MUST 一库一目录、按库名目录隔离、文件名统一为 `schema.sql`，并标「评审稿，非冻结」。评审稿 MUST NOT 冒充初始化入口、参与通配执行、按环境复制或改写 DDL、另设评审索引或第二套正式基线；环境差异只限连接、账号、凭据与 `grants/`。

#### Scenario: 不同环境需要建空库
- **WHEN** 在开发、测试或生产环境新建空库，或有人提议为该环境单独复制／改写一份 DDL、另设评审目录或第二份基线
- **THEN** 由 DBA 用 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 在目标空库执行同一份正式 `<库名>.sql`（引擎两库为 `workflow_execution.sql`／`workflow_checkpoint_objects.sql`），逐字段中文注释齐备；不新增第二套 SQL、不沿用 `schema.sql` 旧名；13 份正式基线名、`check_layout.py` 的 `SCHEMAS`／`SERVICES`／expected／`extra` 登记与固定 `-f` 路径按[同步清单](<../../design.md#正式入口命名约定变更2026-12-29-用户裁决>)保持一致，`grants/` 白名单不变

#### Scenario: 正式入口沿用旧名或门禁脚本未同步
- **WHEN** 统一 `database/` 根内仍存在 `schema.sql` 入口，或 `check_layout.py` 的 `SCHEMAS`／`SERVICES`／expected／`extra`／`check_refs`／`check_column_notes` 与 13 份 `<库名>.sql` 基线不同步，或代码目录评审稿未统一为 `schema.sql`
- **THEN** 判定命名约定未落地，按 `WEDB-Q1` [同步清单](<../../design.md#正式入口命名约定变更2026-12-29-用户裁决>)与 `WEDB-G1` 门禁默认阻断；由责任域同步规范／方案、脚本登记、13 份基线名与固定 `-f` 路径，代码目录文件名统一为 `schema.sql`，不把评审稿写成已登记基线、不宣称已过 `extra` 门禁，不以旧名文件并存伪装兼容

### Requirement: WEDB-05 字段级中文注释契约

各库 SQL 的每个字段 MUST 在正上方紧贴一行中文 `--` 注释，格式为「含义和用途；取值：范围、单位、是否可空等」；有枚举、格式、上下限、摘要格式、单位、默认值或条件必填时写出影响使用的规则，未由 DDL 限定的值说明由哪类业务契约校验。注释覆盖 MUST 由 `check_column_notes` 逐字段校验，新增字段或语义变更 MUST 同步注释，MUST NOT 以 `COMMENT ON COLUMN` 替代行上注释。

#### Scenario: 字段缺少行上注释或与语义不符
- **WHEN** 用 `check_column_notes` 或静态核对检查任一逻辑库 SQL
- **THEN** 缺注释、注释与枚举／单位／可空性／摘要格式不符的字段被拒绝，不把约定写成数据库约束，不在设计文档另写字段字典

#### Scenario: 只为候选表或评审稿补注释
- **WHEN** `W1-J01` 围栏仍为候选或同名 SQL 仍标「评审稿，非冻结」
- **THEN** 注释契约覆盖要求仍成立，但不以「先补注释再建库」制造归属结论或结构冻结，候选不进入基线、不执行正式空库初始化

### Requirement: WEDB-06 作用域、唯一性与纪元／序号不变量

作用域 MUST 由受信服务上下文的 `tenant_id`／`env_ref` 与稳定对象标识构成，MUST NOT 由客户端参数自报。派发 MUST 按 `(tenant, environment, task_id, attempt_id)` 唯一且同尝试换键以 `409001` 拒绝；节点执行、调用、事件、检查点、命令回执各自 MUST 有稳定业务键与单调序号；`execution_epoch` 严格递增不回退，旧纪元 MUST NOT 写入或推进。同域同库父子关系用作用域组合外键，引用侧索引按查询与删除验证补足。

#### Scenario: 同一尝试出现第二个运行或被跨租户引用
- **WHEN** 并发派发、重启重放或跨域查询试图产生第二个运行，或用另一租户／环境的 `task_ref`、`run_id`、`node_execution_id` 建立关系
- **THEN** 由作用域组合唯一键与组合外键拒绝；派发重放只返回原 `run_id` 与原回执，不登记别名，不以空串、零值或伪造日期代替未知，不以可空列绕过唯一性

#### Scenario: 事件序号回退或旧纪元迟到提交
- **WHEN** 多副本调度、接管或迟到写入试图复用 `event_seq`、回退 `execution_epoch` 或以旧纪元提交节点结果
- **THEN** 按运行内单调序号与纪元条件写拒绝；只认可提交后的权威记录，从已提交事实重建就绪集，不重跑成功节点、不重复解锁汇合

### Requirement: WEDB-07 事务、幂等、并发与恢复边界

运行受理与派发绑定、节点尝试提交与调用意图、事件序号、检查点身份、命令回执 MUST 分别闭合于 `workflow_execution` 本地事务；检查点对象 MUST 先写、元数据后提交，孤立对象不具备恢复资格。幂等 SHALL 按「租户＋环境＋稳定服务调用方＋操作类型＋原键」唯一，规范化请求摘要与稳定回执同事务写入，同键同参返回原回执、异参 `409002`、提交未知先按原键查证。外部调用 MUST 在事务外，即时权限与写后确认 MUST NOT 从滞后副本读。

#### Scenario: 派发响应丢失或外部调用结果未知
- **WHEN** 启动受理响应丢失、A10 核验未回或外部调用已发送但回执不可确认
- **THEN** 按原键、原调用 ID、原请求摘要和原纪元查证，不换键重发、不盲目重试；保留待核对状态、原预算与在途占位，未知结果不得标为取消成功或普通失败

#### Scenario: 事务内调用网络或从副本领取运行
- **WHEN** 提交持锁调用网关／资源适配器／任务中心，或从可能滞后的只读副本领取运行、判断即时权限与写后确认
- **THEN** 按[数据库设计规范 V1.1](<../../../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §4 拒绝；采用小事务、按尝试 → 决定 → 运行的固定加锁顺序与域内条件写，发件箱只由确有可靠投递需求的事实所有者域同事务写入

### Requirement: WEDB-08 精简、敏感数据、恢复与差异／门禁移交

库表 MUST NOT 保存根任务／审批／额度镜像、模型／工具正文、敏感全文日志、明文 token／凭据、上游原始报文或第二主数据源；检查点状态正文上限 1 MiB、以 AES-256-GCM 认证密文与随机 `nonce` 只入对象库，密钥由受控配置注入，`key_ref` 仅为密钥版本引用。保留窗口与建议值 MUST 标「建议／待签认」；方案、协议、目录、门禁与历史证据冲突 MUST 分开登记，`WEDB-G1`–`WEDB-G3` 保持 `GATE_PENDING`。

#### Scenario: 严格校验被当作冻结或放行
- **WHEN** `openspec validate dashu-workflow-engine-db --strict`、`openspec status --change dashu-workflow-engine-db` 与四制品静态核对通过
- **THEN** 只证明材料完整；不宣称责任域联签、结构冻结、契约冻结、空库同条件复测、双实例真实联验或生产放行，不勾选 `P0-*`／`REL-*` Case，增量规格不并入 `openspec/specs/`

#### Scenario: 恢复演练或保留期限定版
- **WHEN** 责任域演练备份、PITR 或复核幂等水位、在途调用、事件水位、撤权与检查点纪元
- **THEN** 由各权威库责任域给出 RPO/RTO 与证据；不改写已提交终态、不复活旧纪元写入或孤立检查点，无法证明撤权事实未丢失时阻断新写并对账，恢复后不重复执行外部副作用
