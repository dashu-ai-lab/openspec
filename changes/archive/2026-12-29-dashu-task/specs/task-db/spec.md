# Spec Delta

## Purpose

规定任务中心库表设计的唯一权威与两库归属边界：锁定配置、预览、根任务、尝试、受理操作、领取、事件、结果、工作流派发绑定、成果接纳、后台执行位与分层公平、材料授权事实分别由哪一库拥有，事实名、业务唯一键、作用域与纪元／序号、事务边界、目录与 SQL 命名、字段级中文注释及门禁移交在冻结前可判定、可复验，且不把历史迁移、待联签协议或候选表写成已签认结论。

## ADDED Requirements

### Requirement: TDB-01 唯一权威与设计分层

库表设计 MUST 以[总体方案 V3.5](<../../../../../../01-技术方案/大树总体技术方案-正式版-V3.5.md>) §11、[任务中心服务技术方案 V1.0](<../../../../../../01-技术方案/大树任务中心服务技术方案-正式版-V1.0.md>) §1/§2/§3/§4/§7、[计划调度模块方案 V1.0](<../../../../../../01-技术方案/模块附件/任务中心/大树计划调度模块技术方案 V1.0（评审稿）.md>) §2、各约束规范与[归档索引](<../../../../../../归档索引.md>)为唯一基准。[任务中心 API 正式版 V1.0](<../../../../../../03-接口协议/02-服务 API 分册/大树任务中心 API 接口详细设计-正式版-V1.0.md>)及两份模块附件只用于稳定标识、幂等键域、纪元／`run_key`、状态轴、接纳决定、契约档与回执／错误语义对齐。设计 MUST 只写库归属、核心关系、业务约束、事务边界与字段注释契约；字段类型、默认值、索引、约束名和注释正文由各库 SQL 维护。

#### Scenario: 以现有实现或历史迁移反推库表基线
- **WHEN** `dashu-task/internal/*`、`openapi.*-review.yaml`、`check_task_api.py`、`generate_schedule_contract.py`、历史 `task_runtime.sql`／`task_material.sql`、`TASK_TEST_DATABASE_DIR` 隔离试点或 26 张历史业务表与技术方案的归属或约束不一致
- **THEN** 以技术方案与[数据库设计规范 V1.1](<../../../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)为准并登记差异，不以代码现状裁定，不静默改动正式方案或契约，不执行历史迁移、回填或双读

#### Scenario: 设计文档被当作字段级基线
- **WHEN** 评审要求在设计文档给出逐字段类型、默认值、索引名或 `CREATE TABLE`
- **THEN** 指向对应逻辑库 SQL 与从 SQL 提取的评审字典；设计只保留事实名、业务键、作用域与注释契约，不维护第二份手写字段清单

### Requirement: TDB-02 两库归属与独立事务边界

`dashu-task` SHALL 是 `task-runtime`（Schema `task_runtime`）与 `material-authority`（Schema `task_material`）两库的事实所有者，两者均为[13 库归属映射](<../../../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)登记为「现行归属明确」的已登记逻辑库。两库 MUST 各自独立数据库、所有者、连接、最小权限运行角色与本地事务，MUST NOT 出现跨库外键、JOIN、共享写账号或分布式事务；任务侧读角色与材料来源写角色 MUST 分开，`task_material.access_facts` MUST NOT 含任务 ID 或充当任务材料关联表。域外只存稳定引用并由权威 API 校验；`dashu-scheduler` 只是逻辑领域标识，独立调度库另立且不并入任务运行库。

#### Scenario: 两库被要求合并或互建外键
- **WHEN** 为材料撤权、成果接纳或计划受理建议在两库之间建外键、跨库 JOIN、共享连接身份或统一事务
- **THEN** 按总体 §11 与方案 §2／§3.1 拒绝；任务运行事实闭合于 `task_runtime`，材料事实闭合于 `task_material`，跨域只经稳定引用与在线验权衔接，任务授权模块不新增业务表

#### Scenario: 调度缺口被当作第 14 个逻辑库或并入运行库
- **WHEN** 方案 §3.4 的调度评审缺口、计划／待办／任务来源登记表或外部事件触发被提议并入 `task_runtime` 或立刻新建独立调度库基线
- **THEN** 保持 13 库／7 工程标识与 12 部署单元计数不变，只登记缺口交 `TDB-Q2`；契约冻结前不建表、不新增逻辑库、不移动目录、不开放外部事件入口

### Requirement: TDB-03 精简表清单与不建表／候选清单

库表设计 MUST 以方案 §3.1–3.5／§4.1–4.5 的必须保存事实收敛为 5 组 14 张首版目标表：任务运行库 `configs`、`previews`、`tasks`、`attempts`、`operations`、`claims`、`events`、`results`、`workflow_version_dispatches`、`workflow_run_bindings`、`acceptance_decisions`、`background_execution_slots`、`background_fairness_usage`，材料授权库 `task_material.access_facts`。每张表 MUST 登记必须保存的事实、业务唯一键与作用域、并发约束与基线状态；执行后校正样本 MUST 并入执行位占位→释放同一行，送审／续办意图 MUST 由通用持久命令承载，闭合证据 MUST 复用尝试恢复事实。独立调度库 3 张、C02 轮询决定 1 张与 W1 决定 2 张只记 6 张候选并默认关闭。

#### Scenario: 候选或未冻结能力被提议纳入首版基线
- **WHEN** `schedule_plan`／`schedule_occurrence`／`schedule_dispatch`、`claim_poll_decisions`、W1 止写／对账决定、DEBUG 受理或研发主线私有候选被提议写入任务运行库基线
- **THEN** 默认关闭并登记候选／未冻结状态，按方案 §3.4「冻结前须明确来源到根任务的幂等映射、计划当前修订标记、状态枚举、保留周期、预计增长量及权限矩阵」与上线后结构变更流程另评，不生成第二套权威事实

#### Scenario: 领域外事实被要求复制
- **WHEN** 有人建议在任务库保存计量账本与费率、工作流节点／引擎运行状态、成果字节与证明全文、审批决议副本、身份凭据、网关 `SEND_INTENT` 与供应商原始报文、全局事件收件箱或按状态镜像的任务表
- **THEN** 按方案 §1/§2 与总体 §11 拒绝；任务中心只保留稳定引用、闭合证据、计量快照摘要与脱敏审计意图，由计量、引擎、成果、审批、Identity 与网关适配权威 API 在线校验

### Requirement: TDB-04 目录与 SQL 命名契约

库表 SHALL 按[提示词](<../../prompt.md>)第 2 条与[计量侧最终裁决](<../../../2026-12-29-dashu-metering-db/prompt.md>)，以模块代码仓 `./database/{库名}/schema.sql`（相对模块代码根）为唯一交付位置：一库一目录、目录名为库名（取 Schema 名）、文件名统一 `schema.sql`、DDL 正文不变，任务两库为 `dashu-task/database/task_runtime/schema.sql` 与 `dashu-task/database/task_material/schema.sql`，逐字段中文注释齐备。`dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 入口、13 份基线名与 `check_layout.py` 登记均已废弃；MUST NOT 恢复统一根、按环境复制或改写 DDL 或另设第二套基线。

#### Scenario: 不同环境需要建空库
- **WHEN** 在开发、测试或生产环境新建空库，或有人提议为该环境单独复制／改写一份 DDL、另设评审目录或第二份基线
- **THEN** 由 DBA 用 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 在目标空库执行同一份 `database/<库名>/schema.sql`（任务两库分别为 `database/task_runtime/schema.sql` 与 `database/task_material/schema.sql`），逐字段中文注释齐备，收回 `PUBLIC` 默认权限并按最小角色显式授权；环境差异只限连接、账号、凭据与授权

#### Scenario: 正式入口沿用旧名或门禁脚本未同步
- **WHEN** 有人沿用已废弃的统一 `database/` 根 `schema.sql`／`<库名>.sql` 入口、`check_layout.py` 的 `SCHEMAS`／`SERVICES`／expected／`extra` 登记、13 份基线登记或跨仓改造清单，另设评审目录／索引，或把代码目录 `schema.sql` 改名、搬进统一根
- **THEN** 判定不符合现行代码仓口径，按 `TDB-Q4` 与 `TDB-G1` 门禁默认阻断；以两份 `database/<库名>/schema.sql` 为唯一交付位置，不恢复跨仓脚本与 13 份基线、不以旧名文件并存伪装兼容，并登记[数据库设计规范 V1.1 §1](<../../../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)与[资源两库两类路径分工](<../../../2026-12-29-dashu-resource-db/design.md>)的口径差异

### Requirement: TDB-05 字段级中文注释契约

各库 SQL 的每个字段 MUST 在正上方紧贴一行中文 `--` 注释，格式为「含义和用途；取值：范围、单位、是否可空等」；有 `Task.status` 目标枚举与状态迁移、`WAIT`／`UNKNOWN`／`SAFE`、`ACCEPTED`／`CLOSED_WITHOUT_ACCEPTANCE`、契约档 `PILOT`／`P0_BG_TARGET_V1`、轻重档、`epoch`／`event_seq` 递增、`run_key` 四元组、摘要格式（`sha256:` 加 64 位小写十六进制）、`_ms`／`_bytes` 单位、UTC 租约与 `accept_before` 边界、默认值或条件必填时写出影响使用的规则，未由 DDL 限定的值说明由哪类业务契约校验。注释覆盖 MUST 由 `check_column_notes` 逐字段校验并覆盖 14 张首版表，MUST NOT 以 `COMMENT ON COLUMN` 替代行上注释。

#### Scenario: 字段缺少行上注释或与语义不符
- **WHEN** 用 `check_column_notes` 或静态核对检查任一逻辑库 SQL
- **THEN** 缺注释、注释与枚举／单位／可空性／摘要格式／纪元序号不符的字段被拒绝，不把约定写成数据库约束，不在设计文档另写字段字典

#### Scenario: 只为候选表或评审稿补注释
- **WHEN** 6 张候选仍默认关闭或代码目录 `schema.sql` 仍标「评审稿，非冻结」
- **THEN** 注释契约覆盖要求仍成立，但不以「先补注释再建库」制造归属结论或结构冻结，候选不进入基线、不执行正式空库初始化

### Requirement: TDB-06 作用域、标识、纪元与序号不变量

作用域 MUST 由受信服务上下文的 `tenant_id`／`environment_ref` 与稳定对象标识构成，MUST NOT 由客户端参数自报；任务表 MUST 启用并强制 RLS，以事务作用域 `control_plane.tenant_id` 限定租户，且连接池切换租户不残留上下文。`tasks.id`／`attempts.id`／`operations.id`／`claims.id` MUST 分别对应 `task_id`／`attempt_id`／`operation_id`／`claim_id` 且不得互换，`run_id` 不是任务 ID；`epoch` MUST 在同一根任务内区分领取代次，`run_key=(task_id,attempt_id,claim_id,epoch)` 决定独立运行实例；`one_current_task_claim` MUST 对 `retired_at IS NULL` 的同一根任务部分唯一且租约到期不移除该行，`event_seq` MUST 单调递增并与任务快照原子提交，预览唯一键 MUST 防同一预览重复建单。

#### Scenario: 旧纪元或跨租户引用被写入
- **WHEN** 旧领取的续租、执行事件、结果上报或跨域查询试图用另一租户／环境的身份、配置、材料或成果引用建立关系，或仅凭 `task_id` 接受旧执行者报告
- **THEN** 由作用域组合唯一键、组合外键与当前纪元／持有者／租约条件写拒绝；`retired_at` 不自动置位、不登记别名，不以可空列、零值或软删除重用绕过唯一性

#### Scenario: 标识互换或重复受理
- **WHEN** 有人用 `run_id` 代替 `task_id`、用 `operation_id` 代替 `attempt_id`、以同一预览重复建单，或重试时新建第二个根任务
- **THEN** 按方案 §3.2.2「标识不能互换」与预览唯一键拒绝；重试仍属原根任务并新增 `attempt_id`，一次领取到期不等于一次新尝试，事件序号按任务／尝试条件推进

### Requirement: TDB-07 事务、幂等、并发与恢复边界

受理 MUST 在单一任务域事务保存根任务、尝试、操作、命令与审计意图，预览只写预览事实不预占额度；领取／恢复 MUST 在同一事务退役旧领取、推进 `epoch`、写新领取并原子锁定原登记修订、`slot_ref`、契约档、执行位占用与公平预记，锁外取得在线授权结果、提交时复核；事件与终态 MUST 以当前尝试／领取／纪元／持有者／租约条件写入并原子推进任务快照与事件序号；成果接纳 MUST 原子保存 `acceptance_id`、原绑定／闭合引用、计量快照摘要与终态，不复制账本。执行位 MUST 只在可信停止／回收证据下释放，租约到期不证明旧执行已停止；幂等 SHALL 按 TDB-06 键域唯一，同键同参返原回执、同键异参 `409002`、未知按原键查证。

#### Scenario: 领取回执丢失或恢复证据未决
- **WHEN** 领取提交／回包丢失、Worker 失租、停止或外部调用结果未知，或有人要求按超时换键重领、清空 journal、按零用量释放预算
- **THEN** 按原领取键、原 `run_key` 与原报文查证并保持 `WAIT`／`UNKNOWN`／`RECONCILING`；`WAIT` 不证明失败、`UNKNOWN` 不证明未执行、`SAFE` 须带权威隔离与恢复证据，不重复占位、不预记第二份公平用量、不改写已提交终态

#### Scenario: 事务内调用网络或从副本读即时权限
- **WHEN** 提交持锁调用网关／引擎／审批／成果权威，或从可能滞后的只读副本判断即时权限、写后确认与容量
- **THEN** 按[数据库设计规范 V1.1](<../../../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §4 拒绝；采用小事务与任务 → 尝试 → 领取 → 命令／执行位固定加锁顺序，外部调用在事务外，事务发件箱只由确有可靠投递需求的事实所有者域同事务写入

### Requirement: TDB-08 精简、敏感数据、恢复与差异／门禁移交

库表 MUST NOT 保存明文 token／凭据、模型与工具正文、成果字节与证明全文、供应商原始报文、审批决议副本、引擎日志、计量账本与跨域镜像、第二主数据源或统计写表；技术 Trace 与业务审计分离，诊断独立授权且只披露获准的本域关联引用。保留窗口与建议值 MUST 标「建议／待签认」；生产／非生产库、账号、凭据隔离，运行角色最小权限且迁移与运行角色分离，禁止给普通写入角色发布正向授权的权限。方案命名、归属、目录口径、协议、门禁与历史证据冲突 MUST 分开登记，给出 `TDB-Q1`–`TDB-Q5` 与 `TDB-G1`–`TDB-G3`，均保持 `GATE_PENDING`，且增量规格 MUST NOT 并入 `openspec/specs/`。

#### Scenario: 严格校验被当作冻结或放行
- **WHEN** `openspec validate dashu-task --strict`、`openspec status --change dashu-task` 与四制品静态核对通过
- **THEN** 只证明材料完整；不宣称归属签认、结构冻结、私有接口契约冻结、空库同条件复测、后台多用户压测、真实联验或生产放行，不勾选 `P0-*`／`REL-*`／`BG-*`／`TC-*` Case，不启用 6 张候选与 25 项权限动作

#### Scenario: 恢复演练或保留期限定版
- **WHEN** 责任域演练备份、PITR 或复核幂等水位、未决命令、未投递意图、闭合证据、原配置与撤权记录
- **THEN** 由各权威库责任域给出 RPO/RTO 与证据；不改写已提交终态、不复活旧领取、不把局部证据或孤立对象当恢复依据，未确认副作用或在途任务不得按短期缓存清理
