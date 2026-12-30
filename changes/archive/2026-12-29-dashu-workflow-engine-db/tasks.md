# Tasks

> 口径提示：以下 `[x]` 条目为 2026-12-29 apply 阶段的历史核验记录，其中 `schema.sql` 正式入口表述属当时的约定；本轮用户已裁决正式入口改为 `<库名>.sql`（Schema 名形态，含跨仓脚本与基线），后续又裁决各模块代码仓库 SQL 文件名统一为 `schema.sql`，见[正式入口命名约定变更](design.md#正式入口命名约定变更2026-12-29-用户裁决)与下方 Workflow follow-up。历史核验结论不因约定变更追溯改写，新增改造按 follow-up 非跟踪条目登记，不重开 `all_done` 状态。

## 1. 基线与红线核验

- [x] 1.1 按 WEDB-01 对照[总体方案 V3.5](<../../../../01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11/§11.1、[工作流引擎技术方案 V1.0](<../../../../01-技术方案/大树工作流引擎技术方案-正式版-V1.0.md>) §5.2/§5.4/§5.6.2/§7.2/§7.3/§7.4、[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7、[Engine API 正式版 V1.0](<../../../../03-接口协议/02-服务 API 分册/大树 Workflow Engine API 接口详细设计-正式版-V1.0.md>) §1/§1.1/§2.1–2.9 与[提示词](prompt.md)，确认 12 部署单元／13 逻辑库归 7 工程标识、两库归属、方案定归属与 SQL 定字段、字段行上中文注释、独立库／角色与门禁分期；以逐条出处核对清单验证，不以 `migrations/001`–`006`、`persistent.go`／`persistent_progress.go` 或本机试点反推规范。
- [x] 1.2 按 WEDB-01/WEDB-03 逐项核对[服务分层规范](<../../../../02-约束规范/01 - 整体服务分层、边界与职责规范 V1.0（评审稿）.md>)、[领域驱动设计规范](<../../../../02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)、[接口与事件设计规范 V1.3](<../../../../02-约束规范/03 - 接口与事件设计规范 V1.3.md>)与[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1/§2；以「唯一权威、设计分工、作用域组合外键、幂等与事务、门禁分期」逐项核对清单验证，不改任何正式文档或配置。
- [x] 1.3 按 WEDB-02/WEDB-06 用[13 库归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)与[三类目录语义](<../2026-12-28-database-directory-governance/design.md>)核对 `workflow-execution`／`workflow-checkpoints` 两行归属、Schema 名与正式入口，并登记方案 §7.4 的 `dashu_workflow_execution` 命名差异；以逐行归属对照记录与「不新增第 14 库、不合并两库、不改 13／7 计数」断言验证。
- [x] 1.4 按[增量规格](specs/workflow-engine-db/spec.md)静态核对 `workflow-engine-api`、`workflow-definition-api`、`control-panel-api-contract` 与 `database-service-layout` 等既有能力路径，确认本变更只新增 `workflow-engine-db` 一个能力、不写 MODIFIED 规格；以 `openspec list --specs` 与能力清单对照结果验证，不移动或改名既有规格。

## 2. 两库归属与精简表清单裁决

- [x] 2.1 按 WEDB-02/WEDB-03 编写[两库归属与独立事务边界](design.md#d2-两库归属与独立事务边界)、[库表清单](design.md#库表清单业务事实级不是-ddl)与[方案 §7.4 → 设计基线映射](design.md#方案-74--设计基线映射)：4 组 7 张首版表逐表登记事实／业务键／并发约束／基线状态；以「两库被要求合并或互建外键」「领域外事实被要求复制」两类反例可判定验证，且不出现 `CREATE TABLE` 或第二份字段字典。
- [x] 2.2 按 WEDB-03 编写[不建表清单与候选状态](design.md#不建表清单与候选状态)，覆盖定义／DSL／能力目录表、根任务／审批／额度镜像、计量账本、变量池／就绪队列／边状态权威、每节点完整检查点、逐接口命令表、全局事件收件箱与只读投影，并把 `run_dispatch_fence`／`run_command_intent` 与迁移 006 增量列登记为候选默认关闭／历史证据；以每行「依据与替代 → 状态」可追溯且候选不入库验证。
- [x] 2.3 按 WEDB-06 编写[作用域、业务唯一性与纪元／序号不变量](design.md#d6-作用域业务唯一性与纪元序号不变量)：派发唯一、节点尝试、物理调用、`(run_id, sequence)`、检查点序号、`operation_id` 六类业务键与执行纪元条件写；以「同一尝试出现第二个运行」「事件序号回退或旧纪元迟到提交」两类场景对照验证，不用可空列或零值绕过唯一性。
- [x] 2.4 按 WEDB-02/WEDB-08 登记受保护检查点对象仓边界：`checkpoint_object` 只存认证密文、`nonce`、`key_ref` 与坐标，专用对象角色只读追加、运行元数据角色不可读对象表，对象先写元数据后提交；以方案 §7.4 与规范 §6 逐项对照记录验证，不把对象仓写成对外成果仓、不把密钥写进数据库或日志。

## 3. 目录、SQL 命名与字段注释契约

- [x] 3.1 按 WEDB-04 与[提示词](prompt.md)第 2 条编写[目录与 SQL 命名契约](design.md#d4-目录与-sql-命名契约两类路径的分工)：正式入口 `database/dashu-workflow-engine/<逻辑库>/schema.sql`、代码目录评审稿 `<模块>/database/<库名>/<库名>.sql`、三类目录语义与 `extra` 门禁；以一库一目录、文件名与库名一致、身份先例 `identity_auth.sql` 路径逐项核对验证。
- [x] 3.2 按 WEDB-04 登记「不同环境需要建空库」与「评审稿冒充初始化入口／门禁脚本名形态不一致」的拒绝口径；以两类反例在[增量规格](specs/workflow-engine-db/spec.md)有明确裁决且本轮不创建目录、SQL 或 DSN 配置、不改 `SERVICES`／`check_layout.py`／`grants/` 验证。
- [x] 3.3 按 WEDB-05 与[提示词](prompt.md)第 3 条编写[字段级中文注释契约](design.md#d5-字段级中文注释契约)，覆盖枚举、状态迁移、摘要格式、单位、上下限、条件必填、由哪类业务契约校验及 `check_column_notes` 覆盖要求；以注释格式样例与规范 §1 逐项核对验证，不以 `COMMENT ON COLUMN` 替代、不在设计文档维护手写字段字典。
- [x] 3.4 按 WEDB-04/WEDB-05 登记评审稿与统一入口的结构一致性要求、候选不入库与 `extra` 未登记 SQL 风险；以[方案问题与协议问题登记](design.md#方案问题与协议问题登记)的目录口径冲突行及默认阻断条件验证，不静默改写规范或门禁脚本、不新增第二套正式基线。

## 4. 事务、幂等、敏感数据与差异登记

- [x] 4.1 按 WEDB-07 编写[事务、幂等、并发与恢复边界](design.md#d7-事务幂等并发与恢复边界)与[事务边界与并发裁决](design.md#事务边界与并发裁决)：八类场景同一事务事实、尝试 → 决定 → 运行锁序、幂等键域与规范化摘要、对象先写元数据后提交、外部调用在事务外；以「派发响应丢失或外部调用结果未知」「事务内调用网络或从副本领取运行」两组场景对照验证。
- [x] 4.2 按 WEDB-08 编写[精简、敏感数据、保留与恢复](design.md#d8-精简敏感数据保留与恢复)：1 MiB 上限与 AES-256-GCM 认证域、生产/非生产隔离、迁移与运行角色分离、RPO/RTO 与 PITR、撤权与幂等水位复核；以协议 §1「建议至少 7 天」与派发唯一约束保留期的「建议／待签认」标注逐条核对验证，不冻结数值。
- [x] 4.3 按 WEDB-08 在[方案问题与协议问题登记](design.md#方案问题与协议问题登记)分开五类冲突（方案命名、目录口径、协议待联签、门禁状态、历史证据）并指名承接责任域与默认阻断；以每行「类别 → 问题 → 责任域 → 默认阻断」可判定且未改正式方案／契约验证。
- [x] 4.4 按[Open Questions](design.md#open-questions) 登记 `WEDB-Q1`–`WEDB-Q4` 及各自承接责任域与默认阻断行为；以逐项不改变四制品结论、不把待决项写成冻结基线、候选默认关闭验证。

## 5. 门禁移交与静态验证

- [x] 5.1 按[Migration Plan](design.md#migration-plan)写明设计裁决 → 归属与结构签认 → 经授权 SQL 交付与空库初始化 → 同条件复测与门禁 → 真实联验与放行五段，并按[阶段边界与门禁移交](design.md#阶段边界与门禁移交)登记 `WEDB-G1`–`WEDB-G3` 的责任域、销项证据与 `GATE_PENDING`；以三行门禁状态与 `DG/CG/ID/CPDB/HWDB/WDDB/KDB-G*` 不受影响逐项核对验证。
- [x] 5.2 按[后续真实联验计划（未执行）](design.md#后续真实联验计划未执行)写出自动数据注册、前置流程补齐、实际业务调用、断言、复测与收尾六步；以[04 代码组织与分层规范 §3.1](<../../../../02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>)对照验证，设计阶段不执行、不勾选 `P0-*`／`REL-*` Case。
- [x] 5.3 在 `dashu-document/` 下执行 `openspec validate dashu-workflow-engine-db --strict` 与 `openspec status --change dashu-workflow-engine-db`，核对 proposal/specs/design/tasks 四制品顺序、能力路径 `workflow-engine-db`、8 条要求的场景格式与相对链接；以命令输出无错误、状态显示 4/4 制品齐全验证，结果只证明材料完整。
- [x] 5.4 静态复核四制品的相对链接与锚点、`WEDB-01`–`WEDB-08` 与[需求与设计裁决对应](design.md#需求与设计裁决对应)逐项对应、7 张首版表／2 张候选与两库归属结论一致；以核对清单验证未新增业务代码或 DDL、未改既有 `schema.sql`／`grants/`／`check_layout.py`／`SERVICES`／部署配置与 Engine API 正式版 V1.0、未启用候选、未把增量规格并入 `openspec/specs/`。

## 6. 代码目录同名 SQL 评审稿（经后续授权，评审稿非冻结）

- [x] 6.1 在 `WEDB-Q1` 裁决名形态并经用户授权后，按[提示词](prompt.md)第 2 条与 WEDB-04 在引擎服务代码目录生成 `dashu-workflow-engine/database/workflow_execution/workflow_execution.sql` 与 `dashu-workflow-engine/database/workflow_checkpoint_objects/workflow_checkpoint_objects.sql`：一库一目录、文件名与库名一致、标「评审稿，非冻结」、不按环境复制 DDL、不设 `candidate/`／`_review/`／评审索引、不另写第二套正式基线；以目录与文件清单、逐项路径核对验证，不冒充初始化入口、不改 `check_layout.py`／`SERVICES`。
- [x] 6.2 按 WEDB-03/WEDB-05/WEDB-06 在两份评审稿中只落地 7 张首版目标表、逐字段中文行上注释、命名约束、作用域组合外键、业务唯一键、条件 CHECK 与引用侧索引，候选不入库、迁移 006 增量列不入库；以逐字段注释无缺漏、表清单与设计逐表一致、全部引用限于各自单库 Schema 验证，不写跨库外键或 JOIN。
- [x] 6.3 用隔离临时 PostgreSQL 空库对两份评审稿分别执行 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f <同名 SQL>`，记录表数／字段数／约束数／注释覆盖并清理临时实例；以单文件执行无语法或依赖错误验证 DDL 自洽，明确该执行不是 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、不构成 `WEDB-G1` 销项、建库、授权或结构冻结。

## Workflow follow-up

- 由引擎服务、数据库负责人与任务中心／身份／成果等责任域签认两库归属、7 张目标表清单和目录/注释契约后再进入实施；本变更不代替责任域联签。
- 正式空库入口按本轮用户裁决统一为 `database/<工程标识>/<逻辑库>/<库名>.sql`（库名取 Schema 名）；代码目录评审稿统一为 `<库名>/schema.sql`，与正式入口 `<库名>.sql` 在名形态、位置、职责与门禁登记上分离，候选启用、结构冻结仍按 `WEDB-Q1`–`WEDB-Q4`、`WEDB-G1`–`WEDB-G3` 及独立变更授权进行。
- `WEDB-Q1` 对接口径由本轮用户裁决「改约定、含跨仓脚本与基线」覆盖此前「不对接、仅评审」：正式入口也用 `<库名>.sql`，`check_layout.py` 的 `SCHEMAS`／`SERVICES`／expected／`extra`／`check_refs`／`check_column_notes` 与 13 份基线文件名纳入[跨仓改造清单](design.md#正式入口命名约定变更2026-12-29-用户裁决)；评审稿仍在统一 `database/` 根之外、不登记进 `extra`、不冒充初始化入口，6 份代码目录 SQL 已按后续裁决改名为 `schema.sql` 并同步头部注释，DDL 正文未改。
- 跨仓落地待办（非跟踪条目，需先取得 `dashu-ai-services` 仓库路径／访问）：按 13 库对照表原地改名 13 份基线并同步首行库名注释；改 `check_layout.py` 登记表与 expected／`extra`／`check_refs`／`check_link`／`check_column_notes` 口径，保持 13／20／4／11 与 811／512 计数；复核 20 份 `grants/` 与 31 份链接候选相对链接；同步规范 §5、部署脚本、`TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 与 `service_test.go` 的 `testDatabaseSQL` 固定 `-f` 路径；运行 `python3 dashu-ai-services/database/check_layout.py` 并留同条件复测证据。本工作区无该仓、无统一 `database/` 根与正式基线；用户此前提供的 `src/` 路径经复核只含模块代码目录 SQL（现已统一为 `schema.sql`）与历史编号脚本，不含 `check_layout.py`／13 份基线，仍需有效的 `dashu-ai-services` 路径，以上均未执行，由拥有该仓的责任域承接，跨仓合并请求按 OpenSpec 约束 §2 列出本变更 ID。
- 本仓文档同步待办：规范 §1／§5、引擎 §7.4 与 §5.6.2、任务中心／资源管理／统一成果／身份认证方案、全产品验收清单 §684、归档索引与接口评审状态清单的入口表述与口径说明，以及三部分现行 `prompt.md` 第 2 条（代码目录统一为 `schema.sql`）；归档 `archive/` 材料与历史核验记录保留 `schema.sql` 作为历史证据，不改验收结论或 Case 状态。`WEDB-Q2`–`WEDB-Q4`、`WEDB-G1`–`WEDB-G3` 与 `DG/CG/ID/CPDB/HWDB/WDDB/KDB-G*` 状态不因本轮命名裁决改变。
- 代码目录改名已落地（非跟踪条目）：6 份 `<模块>/database/<库名>/<库名>.sql` 改为 `<模块>/database/<库名>/schema.sql`，一库一目录与 DDL 正文、逐字段中文注释不变，头部注释同步文件名与正式入口表述；三部分现行 `prompt.md` 第 2 条同步为「各库的 SQL 文件名统一为schema.sql」。并行活动变更 `dashu-resource-db`／`dashu-metering-db` 制品中「代码目录 `<模块>/database/<库名>/<库名>.sql`」表述由各自责任会话同步，本轮不代改以免覆盖并发写入；改名不构成 `extra` 门禁通过、结构冻结或放行。
- 归档在评审与验收证据齐备后按[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 进行；归档不关闭任何 `GATE_PENDING` 门禁。
