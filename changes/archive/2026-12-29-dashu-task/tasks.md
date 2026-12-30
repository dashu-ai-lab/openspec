# Tasks

> 口径提示：第 1–5 组为 doc-only 设计裁决与静态核验；第 6 组为用户授权后的代码目录 SQL 评审稿交付（评审稿非冻结，不是初始化入口、业务代码或迁移）。正式空库初始化与 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测仍属后续经授权阶段，见 [Workflow follow-up](#workflow-follow-up)。

## 1. 基线与红线核验

- [x] 1.1 按 TDB-01 对照[总体方案 V3.5](<../../../../01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§9/§11/§11.1、[任务中心服务技术方案 V1.0](<../../../../01-技术方案/大树任务中心服务技术方案-正式版-V1.0.md>) §1–§7、[计划调度模块方案 V1.0](<../../../../01-技术方案/模块附件/任务中心/大树计划调度模块技术方案 V1.0（评审稿）.md>) §2/§3、[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7、[任务中心 API 正式版 V1.0](<../../../../03-接口协议/02-服务 API 分册/大树任务中心 API 接口详细设计-正式版-V1.0.md>)与[提示词](prompt.md)，确认 12 部署单元／13 逻辑库归 7 工程标识、两库归属、方案定归属与 SQL 定字段、字段行上中文注释、独立库／角色与门禁分期；以逐条出处核对清单验证，不以 `dashu-task/internal/*`、多份 `openapi.*-review.yaml`、`check_task_api.py`、`generate_schedule_contract.py` 或历史 `task_runtime.sql`／`task_material.sql` 反推规范。
- [x] 1.2 按 TDB-01/TDB-03 逐项核对[服务分层规范](<../../../../02-约束规范/01 - 整体服务分层、边界与职责规范 V1.0（评审稿）.md>)、[领域驱动设计规范](<../../../../02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)、[接口与事件设计规范 V1.3](<../../../../02-约束规范/03 - 接口与事件设计规范 V1.3.md>)与[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1/§2；以「唯一权威、设计分工、作用域组合外键与 RLS、幂等与事务、门禁分期」逐项核对清单验证，不改任何正式文档或配置。
- [x] 1.3 按 TDB-02/TDB-06 用[13 库归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)与[三类目录语义](<../2026-12-28-database-directory-governance/design.md>)核对 `task-runtime`／`material-authority` 两行归属、Schema 名与代码仓目录口径，并登记 `dashu-scheduler` 逻辑标识、独立调度库、`task_material.access_facts` 不含任务 ID 的术语差异；以逐行归属对照记录与「不新增第 14 库、不合并两库、不改 13／7 计数」断言验证。
- [x] 1.4 按[增量规格](specs/task-db/spec.md)静态核对 `control-panel-api-contract`、`workflow-definition-api` 与已归档的 `task-center-api`、`database-service-layout`、`identity-db`、`workflow-engine-db`、`harness-worker-db`、`control-plane-db` 及当时并行、现已归档的 `metering-db`／`resource-db` 等既有能力路径，确认本变更只新增 `task-db` 一个能力、不写 MODIFIED 规格；以 `openspec list --specs` 与能力清单对照结果验证，不移动或改名既有规格。

## 2. 两库归属与精简表清单裁决

- [x] 2.1 按 TDB-02/TDB-03 编写[两库归属与独立事务边界](design.md#d2-两库归属与独立事务边界)、[库表清单](design.md#库表清单业务事实级不是-ddl)与[方案 §3 → 设计基线映射](design.md#方案-3--设计基线映射)：5 组 14 张首版表逐表登记事实／业务键／并发约束／基线状态，明确 `task_material.access_facts` 不是任务材料关联表、闭合证据复用 `attempts` 尝试恢复事实、执行后校正样本并入执行位同一行；以「两库被要求合并或互建外键」「领域外事实被要求复制」两类反例可判定验证，且不出现 `CREATE TABLE` 或第二份字段字典。
- [x] 2.2 按 TDB-03 编写[不建表清单与候选状态](design.md#不建表清单与候选状态)，覆盖 `background_task_queue`／`background_worker_capacity`、读授权与游标可重建表、计量／引擎／成果／审批／身份／网关镜像、逐接口命令表与预分区，并把调度 3 张、C02 轮询决定、W1 止写／对账决定共 6 张登记为候选默认关闭；以每行「依据与替代 → 状态」可追溯且候选不入库验证。
- [x] 2.3 按 TDB-06 编写[作用域、业务唯一性与纪元／序号不变量](design.md#d6-作用域业务唯一性与纪元序号不变量)：`task_id`／`attempt_id`／`operation_id`／`claim_id`、`run_key` 四元组与 `epoch`、`one_current_task_claim` 部分唯一、`event_seq` 单调、预览唯一键、幂等键域与规范化摘要逐项写清；以「旧纪元或跨租户引用被写入」「标识互换或重复受理」两类场景对照验证，不用可空列、零值、`updated_at` 排队或软删除重用绕过唯一性。
- [x] 2.4 按 TDB-02/TDB-08 登记独立调度库与材料授权库边界：方案 §3.4 六项评审缺口冻结前不建独立调度库基线、不并入任务运行库、不新增第 14 库；材料侧读角色与来源写角色分开、查询仍判有效期与撤权水位；以方案 §2/§3.1/§3.4 与[计划调度模块方案 §2](<../../../../01-技术方案/模块附件/任务中心/大树计划调度模块技术方案 V1.0（评审稿）.md>)逐项对照记录验证，不把逻辑领域标识写成独立部署单元、不把撤权投影当实时验权权威。

## 3. 目录、SQL 命名与字段注释契约

- [x] 3.1 按 TDB-04 与[提示词](prompt.md)第 2 条编写[目录与 SQL 命名契约](design.md#d4-目录与-sql-命名契约最终裁决口径)：代码仓 `./database/{库名}/schema.sql`（相对模块代码根）为唯一交付位置、任务两库两份 `schema.sql` 目标路径与已废弃的统一 `database/` 根口径；以一库一目录、目录名为库名（Schema 名）、代码目录文件名统一 `schema.sql`、DDL 正文不变、身份先例 `database/identity_auth/schema.sql` 与已废弃的[跨仓改造清单](<../2026-12-29-dashu-workflow-engine-db/design.md#正式入口命名约定变更2026-12-29-用户裁决>)逐项核对验证。
- [x] 3.2 按 TDB-04 登记「不同环境需要建空库」与「正式入口沿用旧名或门禁脚本未同步」的拒绝口径，并把[规范 §1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)与[资源两库两类路径分工](<../2026-12-29-dashu-resource-db/design.md#d4-目录与-sql-命名契约两类路径的分工>)列为最终裁决前的历史口径；以两类反例在[增量规格](specs/task-db/spec.md)有明确裁决且设计阶段不创建目录、SQL 或 DSN 配置、不改动归属登记与既有授权配置验证（经用户授权的评审稿交付见第 6 组）。
- [x] 3.3 按 TDB-05 与[提示词](prompt.md)第 3 条编写[字段级中文注释契约](design.md#d5-字段级中文注释契约)，覆盖 `Task.status` 目标枚举与状态迁移、`WAIT`／`UNKNOWN`／`SAFE`、`ACCEPTED`／`CLOSED_WITHOUT_ACCEPTANCE`、契约档与轻重档、`epoch`／`event_seq`、`run_key`、摘要格式、单位、UTC 租约与 `accept_before` 边界、条件必填、由哪类业务契约校验及 `check_column_notes` 覆盖要求；以注释格式样例与规范 §1 逐项核对验证，不以 `COMMENT ON COLUMN` 替代、不在设计文档维护手写字段字典。
- [x] 3.4 按 TDB-04/TDB-05 登记两份 `schema.sql` 与唯一结构口径的一致性要求、候选不入库与已废弃 `extra` 登记风险，并说明 `check_task_api.py` 的 74/74 与 58/58 只校验协议目录与机器契约对应、不校验库表命名与字段注释；以[方案问题与协议问题登记](design.md#方案问题与协议问题登记)的目录口径冲突行及默认阻断条件验证，不静默改写规范或门禁脚本、不新增第二套正式基线。

## 4. 事务、幂等、敏感数据与差异登记

- [x] 4.1 按 TDB-07 编写[事务、幂等、并发与恢复边界](design.md#d7-事务幂等并发与恢复边界)与[事务边界与并发裁决](design.md#事务边界与并发裁决)：七类场景同一事务事实、任务 → 尝试 → 领取 → 命令／执行位锁序、幂等键域与规范化摘要、锁外在线授权与提交复核、成果接纳与原围栏、执行位可信释放；以「领取回执丢失或恢复证据未决」「事务内调用网络或从副本读即时权限」两组场景对照验证。
- [x] 4.2 按 TDB-08 编写[精简、敏感数据、保留与恢复](design.md#d8-精简敏感数据保留与恢复)：不存明文凭据／供应商原始报文／敏感全文、技术 Trace 与业务审计分离、生产／非生产隔离、迁移与运行角色分离、RPO/RTO 与 PITR、事件水位与未决命令／未投递意图／闭合证据复核；以规范 §6 与方案 §3.3 逐条核对验证，并把 `IDEM-02` 类保留期、C02 三类截止与校正样本留存标注「建议／待签认」，不冻结数值。
- [x] 4.3 按 TDB-08 在[方案问题与协议问题登记](design.md#方案问题与协议问题登记)分开六类冲突（归属、方案命名、目录口径、协议待联签、门禁状态、历史证据）并指名承接责任域与默认阻断；以每行「类别 → 问题 → 责任域 → 默认阻断」可判定且未改正式方案／契约验证。
- [x] 4.4 按[Open Questions](design.md#open-questions) 登记 `TDB-Q1`–`TDB-Q5` 及各自承接责任域与默认阻断行为；以逐项不改变四制品结论、不把待决项写成冻结基线、6 张候选默认关闭验证。

## 5. 门禁移交与静态验证

- [x] 5.1 按[Migration Plan](design.md#migration-plan)写明设计裁决 → 归属与结构签认 → 经授权 SQL 交付与空库初始化 → 同条件复测与门禁 → 真实联验与放行五段，并按[阶段边界与门禁移交](design.md#阶段边界与门禁移交)登记 `TDB-G1`–`TDB-G3` 的责任域、销项证据与 `GATE_PENDING`；以三行门禁状态与 `DG/CG/ID/CPDB/HWDB/WDDB/KDB/WEDB/RDB-G*`／`MDB-G*`、11 组门禁不受影响逐项核对验证。
- [x] 5.2 按[后续真实联验计划（未执行）](design.md#后续真实联验计划未执行)写出自动数据注册、前置流程补齐、实际业务调用、断言、复测与收尾六步；以[04 代码组织与分层规范 §3.1](<../../../../02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>)对照验证，设计阶段不执行、不勾选 `P0-*`／`REL-*`／`BG-*`／`TC-*` Case。
- [x] 5.3 在 `dashu-document/` 下执行 `openspec validate dashu-task --strict` 与 `openspec status --change dashu-task`，核对 proposal/specs/design/tasks 四制品顺序、能力路径 `task-db`、8 条要求的场景格式与相对链接；以命令输出无错误、状态显示 4/4 制品齐全验证，结果只证明材料完整。
- [x] 5.4 静态复核四制品的相对链接与锚点、`TDB-01`–`TDB-08` 与[需求与设计裁决对应](design.md#需求与设计裁决对应)逐项对应、14 张首版表／6 张候选与两库归属结论一致；以核对清单验证第 1–5 组未新增业务代码、未改既有授权配置与归属登记／部署配置与任务中心 API 正式版 V1.0、未启用候选、未把增量规格并入 `openspec/specs/`（第 6 组评审稿交付另计）。

## 6. 代码目录 SQL 评审稿交付（经用户授权，评审稿非冻结）

- [x] 6.1 按[提示词](prompt.md)第 2 条与[目录与 SQL 命名契约](design.md#d4-目录与-sql-命名契约最终裁决口径)在严格路径 `dashu-task/database/task_runtime/schema.sql` 与 `dashu-task/database/task_material/schema.sql` 生成两份评审稿：一库一目录、目录名为库名（Schema 名）、文件名统一 `schema.sql`、标「评审稿，非冻结」、只含 14 张首版表（运行库 13／材料库 1）与逐字段中文行上注释、所有环境共用同一套结构口径；以路径与文件清单、逐字段注释无缺漏、表清单与设计逐表一致验证，不冒充初始化入口、不恢复统一 `database/` 根、不改 `check_layout.py`／`SERVICES`／`grants/`。
- [x] 6.2 按 TDB-05/TDB-06/TDB-07 在两份评审稿中落地命名约束、作用域组合外键、RLS 事务作用域、业务唯一键、纪元／序号与部分唯一领取索引、条件 CHECK 和引用侧索引，6 张候选不入库、`task_material.access_facts` 不含任务 ID；以静态核对（表／字段／逐字段注释／命名约束／索引计数、全部 `REFERENCES` 限于各自单库 Schema、跨库外键为 0、无 `COMMENT ON COLUMN` 替代行上注释、不以 `jsonb` 藏业务唯一键或凭据）验证。
- [x] 6.3 用隔离临时 PostgreSQL 19 空库分别执行 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f <schema.sql>`，记录表数／字段数／约束数／索引数并停止实例；以单文件执行无语法或依赖错误验证 DDL 自洽，明确该执行不是 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、不构成 `TDB-G1` 销项、正式建库、授权或结构冻结。

## Workflow follow-up

- 由任务中心、数据库负责人与 Worker／部署、Identity／权限、成果、计量责任域签认两库归属、14 张目标表清单、设计侧事实名和目录/注释契约后再进入实施；本变更不代替责任域联签。
- 两份 `schema.sql` 评审稿已按用户授权在第 6 组交付，路径与口径见[代码目录 SQL 评审稿交付](design.md#代码目录-sql-评审稿交付2026-12-29本轮用户授权)；后续正式空库初始化由 DBA 在独立空库以单事务执行同一份文件，不按环境复制或改写 DDL、不恢复统一 `database/` 根、不改既有归属登记与授权配置。
- 最终裁决已废弃 `dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 正式入口、13 份基线名对照与 `check_layout.py` 的 `SCHEMAS`／`SERVICES`／expected／`extra`／`check_refs`／`check_column_notes` 登记；代码仓 `./database/{库名}/schema.sql` 为唯一口径，[跨仓改造清单](<../2026-12-29-dashu-workflow-engine-db/design.md#正式入口命名约定变更2026-12-29-用户裁决>)与[资源两库两类路径分工](<../2026-12-29-dashu-resource-db/design.md#d4-目录与-sql-命名契约两类路径的分工>)只作历史对照、不再承接改造；`./database/{库名}/schema.sql` 为最终裁决、不再变更。
- 候选启用、结构冻结、调度评审缺口冻结、C02／W1／W3／A10／B2 联合签验、25 项权限动作与 11 组门禁回签、真实联验与放行仍按 `TDB-Q1`–`TDB-Q5`、`TDB-G1`–`TDB-G3` 及独立变更授权进行；既有 `DG/CG/ID/CPDB/HWDB/WDDB/KDB/WEDB/RDB-G*`、`BG-M*`／`BG-M04`、`IDEM-02` 与 `P0-BG`／`REL-05`／TC-01–TC-07 状态不变。
