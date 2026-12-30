# artifact-db Specification

## Purpose

规定统一成果服务 `artifact` 独立库库表设计的唯一权威与归属边界：成果批次、不可变版本、提交证明、head 决定、票据、容量与保留事实由哪一库拥有，事实名、作用域业务键、状态与摘要不变量、事务锁序与幂等、目录与 SQL 命名、字段级中文注释及门禁移交在冻结前可判定、可复验，且不把方案「建议库名」、归档独立候选库、正式版文档状态或隔离库自洽复核写成已签认结论。

## Requirements

### Requirement: ASDB-01 唯一权威与设计分层

库表设计 MUST 以[总体方案 V3.5](<../../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11、[成果技术方案 V1.0 正式版](<../../../../../dashu-document/01-技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) §2/§4.4/§6/§7、[数据库设计规范 V1.1](<../../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7、各约束规范与[归档索引](<../../../../../dashu-document/归档索引.md>) 为唯一基准。[成果 API 分册 V1.0 正式版](<../../../../../dashu-document/03-接口协议/02-服务 API 分册/大树统一成果服务 API 接口详细设计-正式版-V1.0.md>) 只用于稳定标识、幂等键域、状态轴、head 决定与回执语义对齐，字段及报文唯一正文仍在分册。设计 MUST 只写库归属、核心关系、业务约束、事务边界与字段注释契约；字段类型、默认值、索引、约束名与注释正文由 `database/artifact/schema.sql` 维护，评审字典从 SQL 提取。

#### Scenario: 以历史入口或候选文件名反推基线
- **WHEN** 方案 §7.1 `:588` 的「正式空库入口拟为…当前尚未建立该正式基线」、§2.2 的「数据库入口见 `dashu-ai-services/database/artifact/`」或[目录治理 `_review/standalone/` 六份独立候选库](<../../../archive/2026-12-28-database-directory-governance/design.md#d2-评审区三分与归位规则>) 的 `artifact/schema.sql` 与现行代码仓口径不一致
- **THEN** 以[计量侧最终裁决](<../../../archive/2026-12-29-dashu-metering-db/prompt.md>) 与技术方案的归属／不变量为准并登记差异，不以旧入口、候选文件名或文档「建议」措辞裁定结构，不静默改写正式方案、规范或契约

#### Scenario: 设计文档被当作字段级基线
- **WHEN** 评审要求在设计文档给出逐字段类型、默认值、索引名、`CREATE TABLE` 或第二份字段字典
- **THEN** 指向 `database/artifact/schema.sql` 与从 SQL 提取的评审字典；设计只保留事实名、业务键、作用域与注释契约，不维护手写字段清单

### Requirement: ASDB-02 独立库归属与送审状态

`dashu-artifact` SHALL 是 `artifact` 库（独立 PostgreSQL 15+、建议库名 `dashu_artifact`、Schema `artifact`）的事实所有者，控制面零业务库；该库 MUST 有独立数据库、所有者、连接、最小权限运行角色与本地事务，MUST NOT 出现跨库外键、JOIN、共享写账号或分布式事务，域外只存稳定引用并由权威 API 在线校验。库归属按[DCG `_review/standalone/` 独立候选库](<../../../archive/2026-12-28-database-directory-governance/design.md#d2-评审区三分与归位规则>) 与 `Q3`／`Q6` 处理为「送审口径，不是责任域签认、不写成第 14 个已登记逻辑库」；12 核心部署单元与[13 库／7 工程标识归属表](<../../../archive/2026-12-29-dashu-control-plane-db/design.md#d3-库归属与持久化责任映射>) 计数 MUST NOT 改变。

#### Scenario: 送审候选被写成第 14 个已登记逻辑库
- **WHEN** `Q3`／`Q6` 归属未签认，或有人据方案 §7.1 建议库名、§2.2 历史入口主张把 `artifact` 追加进 `SERVICES` 13 行、改挂控制面或新增独立部署单元
- **THEN** 保持 12 部署单元、13 逻辑库／7 工程标识与控制面零业务库不变，只登记归属冲突并交 `ASDB-Q1`，不改归属登记、不物理移动目录、不启用候选

#### Scenario: 跨域数据库直连被提议
- **WHEN** 为当前写资格、终态接纳、身份、设备、计量或 Engine 证据建议在成果库建跨库外键／JOIN、共享连接池、统一事务或外域事实镜像
- **THEN** 按总体 §11 与方案 §2 拒绝；成果事实闭合于 `artifact` 单库，跨域衔接只经稳定引用与权威 API 在线核验，外部调用不在数据库事务内

### Requirement: ASDB-03 精简首版表清单与不建表清单

首版基线 MUST 收敛为 4 组 17 张表：围栏／容量／批次组（`execution_fence`／`storage_quota`／`submission`／`storage_reservation`）、清单／段／操作／校验组（`submission_item`／`upload_part`／`artifact_operation`／`content_verification`）、成果／版本／证明组（`artifact`／`artifact_version`／`commitment`／`integrity_check`）、head／票据／密钥／保留组（`artifact_head_decision`／`access_ticket`／`key_envelope`／`retention_hold`／`retention_event`）。方案 §7.1 的 18 行最小表粒度与三行跨纪元持久化契约 MUST 逐行覆盖并允许合并同类事实；逐接口命令表、对象字节全文／密文正文、成果明文正文、供应商原始报文、跨域镜像、`audit_outbox` 全局事件收件箱、第二套基线 MUST NOT 建表，`audit_outbox` 与逐 slot 来源明细只记候选并默认关闭。

#### Scenario: 未冻结候选或无依据的事实被提议纳入首版
- **WHEN** 方案 §7.1 `audit_outbox`「无真实必要投递时不另造中心事件账本」、方案 §8/§9 的 A0–A7 逐工作包、API 分册的 14 项操作或 W1／BACKGROUND／LOCAL 分支专属字段被提议逐项扩表
- **THEN** 默认关闭并登记候选／未冻结状态，按方案 §7.1「以上逻辑记录可在数据库评审时合并或分表，不预设物理表数」收敛；不生成第二套权威日志、不新增正式状态枚举

#### Scenario: 领域外事实被要求复制
- **WHEN** 有人建议在成果库保存任务终态／领租金钥、员工组织身份镜像、审批决议副本、计量账本／费率版本、Engine 运行日志／检查点、工作流定义原文或全局事件账本
- **THEN** 按方案 §2 数据所有权表与总体 §11 拒绝；成果库只保留自身批次、内容定位与证明／保留事实及稳定引用，外域事实由权威 API 在线校验

### Requirement: ASDB-04 目录与 SQL 命名契约

库表 SHALL 以前几轮最终裁决的模块代码仓 `./database/{库名}/schema.sql` 为唯一交付位置，即 `dashu-artifact/database/artifact/schema.sql`：一库一目录、目录名为 Schema 名、文件名统一 `schema.sql`、逐字段中文行上注释齐备、所有环境共用同一套结构口径，环境差异只限连接、账号、凭据与授权。`dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 正式空库入口、13 份基线名、`check_layout.py` 登记与跨仓改造清单均已废弃，MUST NOT 恢复；评审稿 MUST 标「评审稿，非冻结」，MUST NOT 冒充正式空库初始化入口、不启用候选、不设 `candidate/`／`_review/`／评审索引或第二份基线。

#### Scenario: 不同环境需要建空库
- **WHEN** 在开发、测试或生产环境新建空库，或有人提议为该环境复制／改写一份 DDL、另设评审目录
- **THEN** 由 DBA 用 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 在目标空库执行同一份 `database/artifact/schema.sql`，收回 `PUBLIC` 并按白名单显式授权最小角色；应用启动不改表结构

#### Scenario: 历史统一根或测试夹具被当作正式入口
- **WHEN** 有人沿用[数据库设计规范 V1.1 §1 的 `dashu-ai-services` 统一根口径](<../../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)、方案 §2.2 工程组织注释，或把 `database/artifact/schema.sql` 与任何 `<库名>.sql` 写成并存的两套基线
- **THEN** 判定不符合现行代码仓口径并按 `ASDB-Q2`／`ASDB-G1` 默认阻断；签认前不改规范或方案、不执行正式空库初始化、不以旧名文件并存伪装兼容

### Requirement: ASDB-05 字段级中文注释契约

`database/artifact/schema.sql` 的每个字段 MUST 在正上方紧贴一行中文 `--` 注释，格式为「含义和用途；取值：范围、单位、是否可空等」；状态枚举与迁移（`RESERVED`／`RECEIVING`／`VERIFYING`／`COMMITTED`／`QUARANTINED`／`RECOVERY_REQUIRED`、`PENDING`／`INTENT`／`VERIFIED`／`UNKNOWN`、`ACCEPTED`／`VERIFYING`／`SUCCEEDED`／`FAILED`／`RECOVERY_REQUIRED` 等）、`sha256:` 加 64 位小写十六进制摘要格式、`_bytes`／`_ms` 单位、UTC 时点、条件必填与由哪类业务契约校验 MUST 写出。注释覆盖 MUST 由 `check_column_notes` 口径逐字段校验并覆盖 17 张首版表；`COMMENT ON TABLE` 保留，MUST NOT 以 `COMMENT ON COLUMN` 替代行上注释或在设计文档另写字段字典。

#### Scenario: 字段缺少行上注释或与语义不符
- **WHEN** 用 `check_column_notes` 口径静态核对 `database/artifact/schema.sql`
- **THEN** 缺注释、注释与状态／单位／可空性／摘要格式／有效期／条件必填不符的字段被拒绝，不把业务约定误写成数据库约束

#### Scenario: 只为候选或送审稿补注释
- **WHEN** 独立候选库仍默认关闭，`database/artifact/schema.sql` 仍标「评审稿，非冻结」
- **THEN** 注释契约覆盖要求仍成立，但不以「先补注释再建库」制造归属结论、结构冻结或正式空库初始化；候选不进入基线

### Requirement: ASDB-06 作用域、唯一性与状态／摘要不变量

作用域 MUST 由可信服务上下文的 `tenant_id`／`environment_ref` 与稳定对象标识构成，MUST NOT 由报文自报身份。执行围栏 MUST 按不含 `execution_epoch` 的原坐标唯一；批次、清单项、固定段、原阶段操作、head 决定、票据、提交证明、完整性查证与保留／清理事实 MUST 各有稳定业务唯一键。用 `NOT NULL`／`UNIQUE`／`CHECK` 与 `pk_/uk_/ck_/fk_` 命名约束及作用域组合外键兜底，MUST NOT 用可空列绕过唯一性；条件可空字段（如 `project_ref`、父版本 Ref、`expected_head_version_id`）MUST 有互斥约束且不以空串、零值或伪造日期代替未知。`head_version_id` 仅经明确允许且条件匹配的 CAS 推进，首次期望 head 明确为空；原坐标／清单／请求摘要／已提交证明／原回执／版本事实 MUST NOT 改写，摘要统一为 `sha256:` 加 64 位小写十六进制。

#### Scenario: 同一执行跨纪元争抢可接纳正式批次
- **WHEN** 旧纪元未安全关闭、恢复决定未授权指定原坐标，或并发准入试图用含 `epoch` 的唯一键为同一执行产生第二份可接纳正式批次
- **THEN** 由不含 epoch 的围栏作用域组合唯一键、批次组合外键与围栏状态互斥校验拒绝；不换键重跑、不按时间排序 last-writer-wins 覆盖、不改写原证明中的 epoch

#### Scenario: 跨租户／跨批次误关联或未知事实被填零
- **WHEN** 段事实、目标 head 版本、票据或校验证据试图引用另一租户／环境／逻辑成果的对象，或用空串、零值、伪造日期填写未决写入结果
- **THEN** 由作用域组合外键、唯一约束与条件必填 `CHECK` 拒绝；`UNKNOWN` 与明确未提交分开，不以查无、超时或对象列表缺项推断未写

### Requirement: ASDB-07 事务、幂等、锁序与恢复边界

MUST 遵循方案 §4.4 的统一锁序（配额行 → 批次父行 → 逻辑成果按 ID 顺序 → 冻结清单项／段／操作及 hold 按稳定主键顺序）、小事务、固定加锁顺序、禁止持锁调用网络；外部 Identity／任务中心／Engine 证据端／对象存储／KMS／扫描调用 MUST 在事务外，即时权限与写后确认 MUST NOT 从滞后副本读。幂等 MUST 按稳定操作 ID＋请求摘要＋持久回执：同键同参返原回执、同键异参拒绝（`409002`）、提交未知按原键／原执行坐标主库查证，MUST NOT 换键重建、重发外部副作用或改写已提交终态；head CAS 与终结回执同事务原子提交且只追加。未知段保留 `UNKNOWN` 与 hold，取消不改写既成 `COMMITTED` 事实；恢复后须逐原键／原版本核对命令、证明、对象引用、扫描／状态与撤权／删除／票据期限，RPO／RTO 与保留窗口只作「建议／待签认」。

#### Scenario: 封存受理或提交应答丢失后重启
- **WHEN** `COMMIT` 原操作 `202` 应答丢失、段物理写应答不明、进程重启、对象版本查证超时或接纳决定回执丢失
- **THEN** 按原 `submission_key`／`commit_key`／`operation_id`／`proof_ref` 只读查证，不新建批次、不换段键、不重发模型／MCP／工具动作；无可信终局时保留原意图、占额与 hold 待权威对账

#### Scenario: 角色越权、锁内网络调用或跨域两阶段事务
- **WHEN** 运行角色持有对象所有权／DDL／整表任意 UPDATE，或在行锁内调用权威 API，或建议成果库与任务中心／计量库做两阶段提交
- **THEN** 按方案 §7.2「原子事务不拆成两个角色的数据库连接分别提交」与总体 §11 拒绝；跨角色父行锁与只准指定状态转换由窄事务函数或等价数据库约束在评审中另裁，锁外核验后锁内短事务复核

### Requirement: ASDB-08 精简、敏感数据、差异与门禁移交

库表 MUST NOT 保存明文密钥／凭据、包封密钥字节、成果明文正文、对象密文字节正文、供应商原始报文、跨域镜像或全文日志；业务、审计和技术日志 MUST 分离。生产／非生产库、账号与凭据 MUST 隔离，迁移与运行角色 MUST 分离，只读角色 MUST NOT 获写能力。归属冲突、方案正式版与评审稿状态、目录口径冲突、协议待联签（[result-api 归档 `R1`–`R8`／`RA-G1`–`RA-G5`](<../../../archive/2026-12-28-result-api/design.md#open-questions>)）、门禁冲突与历史证据冲突 MUST 分开登记，给出 `ASDB-Q1`–`ASDB-Q5` 与 `ASDB-G1`–`ASDB-G3`，均保持 `GATE_PENDING`／待决；增量规格 MUST NOT 并入 `openspec/specs/`。

#### Scenario: 静态核验或隔离库自洽被当作冻结或放行
- **WHEN** 相对链接／锚点静态核验、逐字段中文注释计数、隔离临时 PostgreSQL 空库单文件加载与反例拒绝均通过
- **THEN** 只证明材料完整与 DDL 自洽；不宣称 `Q3`／`Q6` 归属签认、结构冻结、私有协议契约冻结、正式空库初始化、同条件复测、真实联验或生产放行，不勾选 `P0-*`／`REL-*`／`BG-*` Case，不启用候选

#### Scenario: 恢复演练或口径冲突被要求就地定版
- **WHEN** 责任域演练备份／PITR／双实例崩溃恢复，或要求把方案 §7.1 历史入口、正式版文档状态、评审稿或 `R1`–`R8` 送审口径就地写成冻结基线
- **THEN** 由各权威域给出 RPO／RTO 与证据，冲突只登记并交对应 `ASDB-Q*`／`ASDB-G*`；不改写已提交终态、不复活旧写权或旧票据、不重复执行事务外副作用、不因文档标注提前销项
