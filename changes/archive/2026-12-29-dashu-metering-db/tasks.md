# Tasks

> 口径提示：本变更是 doc-only 设计提案，以下任务均为设计裁决与静态核验；两份代码目录 `schema.sql` 评审稿已按经授权生成（仍标「评审稿，非冻结」），正式空库初始化与同条件复测属后续经授权的 apply 阶段，见 [Workflow follow-up](#workflow-follow-up)。

## 1. 基线与红线核验

- [x] 1.1 按 MDB-01 对照[总体方案 V3.5](<../../../../01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§9/§11/§11.1、[计量服务技术方案 V1.0](<../../../../01-技术方案/大树计量服务技术方案-正式版-V1.0.md>) §1/§2/§3/§4.1–4.8/§5/§7、[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7、[计量 API 正式版 V1.0](<../../../../03-接口协议/02-服务 API 分册/大树计量服务 API 接口详细设计-正式版-V1.0.md>) §1/§3.1–3.7/§4/§5 与[提示词](prompt.md)，确认 12 部署单元／13 逻辑库归 7 工程标识、两库归属、方案定归属与 SQL 定字段、字段行上中文注释、独立库／角色与门禁分期；以逐条出处核对清单验证，不以 `schema/metering_service.sql`／`schema/007_task_tariffs.sql`／`internal/metering/postgres_*.go`／`cmd/metering-task-read` 反推规范。
- [x] 1.2 按 MDB-01/MDB-03 逐项核对[服务分层规范](<../../../../02-约束规范/01 - 整体服务分层、边界与职责规范 V1.0（评审稿）.md>)、[领域驱动设计规范](<../../../../02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)、[接口与事件设计规范 V1.3](<../../../../02-约束规范/03 - 接口与事件设计规范 V1.3.md>)与[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1/§2；以「唯一权威、设计分工、作用域组合外键、幂等与事务、门禁分期」逐项核对清单验证，不改任何正式文档或配置。
- [x] 1.3 按 MDB-02/MDB-06 用[13 库归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)与[三类目录语义](<../2026-12-28-database-directory-governance/design.md>)核对 `metering`／`task-tariff` 两行归属、Schema 名与代码仓目录口径，并登记 `Q1` 送审归属与 Governance 历史 `007_task_tariffs.sql` 差异；以逐行归属对照记录与「不新增第 14 库、不合并两库、不改 13／7 计数」断言验证。
- [x] 1.4 按[增量规格](specs/metering-db/spec.md)静态核对 `control-panel-api-contract`、`workflow-definition-api` 与 `workflow-engine-api`、`database-service-layout`、`workflow-engine-db` 等既有能力路径，确认本变更只新增 `metering-db` 一个能力、不写 MODIFIED 规格；以 `openspec list --specs` 与能力清单对照结果验证，不移动或改名既有规格。

## 2. 两库归属与精简表清单裁决

- [x] 2.1 按 MDB-02/MDB-03 编写[两库归属与独立事务边界](design.md#d2-两库归属与独立事务边界)、[库表清单](design.md#库表清单业务事实级不是-ddl)与[方案 §3 → 设计基线映射](design.md#方案-3--设计基线映射)：4 组 8 张首版表逐表登记事实／业务键／并发约束／基线状态，明确 `meter.balances` 只是余额视图、锁价快照只在准入事务内保存；以「两库被要求合并或互建外键」「领域外事实被要求复制」两类反例可判定验证，且不出现 `CREATE TABLE` 或第二份字段字典。
- [x] 2.2 按 MDB-03 编写[不建表清单与候选状态](design.md#不建表清单与候选状态)，覆盖可写余额表、任务／身份／审批／额度镜像、网关 `SEND_INTENT` 与供应商原始报文、逐接口命令表、全局事件收件箱、平行统计库、计算资源收费账本与人工冲正入口，并把 `quota_fulfillment`／`usage_projection` 与历史编号脚本登记为候选默认关闭／历史证据；以每行「依据与替代 → 状态」可追溯且候选不入库验证。
- [x] 2.3 按 MDB-06 编写[作用域、业务唯一性、账期与计价不变量](design.md#d6-作用域业务唯一性账期与计价不变量)：`invocation_id`／`reservation_id`／命令幂等键／账本事件键／账户周期／费率版本六类业务键、UTC 左闭右开账期与定点计价条件写；以「同一调用出现第二份预占或被跨租户引用」「周期切换、费率变化或重复账项」两类场景对照验证，不用可空列、零值或当前价格绕过唯一性。
- [x] 2.4 按 MDB-02/MDB-08 登记独立费率库边界：`task_tariff.versions` 版本唯一且时段不重叠（规范 §5 需 `btree_gist`）、append-only 不覆盖历史，锁价快照在 `meter` 事务内可独立回读、历史结算不访问当前费率库；以方案 §3/§4.6/§5 与计量 API §3.4.1/M-05 逐项对照记录验证，不把费率库在线写成准入前置、不把只读报表角色写成写账权。

## 3. 目录、SQL 命名与字段注释契约

- [x] 3.1 按 MDB-04 与[提示词](prompt.md)第 2 条编写[目录与 SQL 命名契约](design.md#d4-目录与-sql-命名契约统一代码仓口径)：代码仓 `./database/{库名}/schema.sql`（相对模块代码根）为唯一交付位置、计量两库两份 `schema.sql` 目标路径与已废弃的统一 `database/` 根口径；以一库一目录、目录名为库名、代码目录文件名统一 `schema.sql`、DDL 正文不变、身份先例 `database/identity_auth/schema.sql` 与已废弃的[13 份基线名对照](<../2026-12-29-dashu-workflow-engine-db/design.md#正式入口命名约定变更2026-12-29-用户裁决>)逐项核对验证。
- [x] 3.2 按 MDB-04 登记「不同环境需要建空库」与「正式入口沿用旧名或门禁脚本未同步」的拒绝口径；以两类反例在[增量规格](specs/metering-db/spec.md)有明确裁决且设计核验阶段不创建目录、SQL 或 DSN 配置（两份评审稿由后续授权生成）、不改动归属登记与既有授权配置 验证。
- [x] 3.3 按 MDB-05 与[提示词](prompt.md)第 3 条编写[字段级中文注释契约](design.md#d5-字段级中文注释契约)，覆盖两条状态轴与账本类型枚举、状态迁移、摘要格式、定点单位／币种／精度／舍入时点、账期边界、上下限、条件必填、由哪类业务契约校验及 `check_column_notes` 覆盖要求；以注释格式样例与规范 §1 逐项核对验证，不以 `COMMENT ON COLUMN` 替代、不在设计文档维护手写字段字典。
- [x] 3.4 按 MDB-04/MDB-05 登记两份 `schema.sql` 与唯一结构口径的一致性要求、候选不入库与已废弃 `extra` 登记风险，并说明 `check_metering_contracts.py` 只校验协议、不校验库表命名与字段注释；以[方案问题与协议问题登记](design.md#方案问题与协议问题登记)的目录口径冲突行及默认阻断条件验证，不静默改写规范或门禁脚本、不新增第二套正式基线。

## 4. 事务、幂等、敏感数据与差异登记

- [x] 4.1 按 MDB-07 编写[事务、幂等、并发与恢复边界](design.md#d7-事务幂等并发与恢复边界)与[事务边界与并发裁决](design.md#事务边界与并发裁决)：八类场景同一事务事实、账户 → 调用 → 命令锁序、幂等键域与规范化摘要、永久禁入与原子准入同一裁决点、按持久下次查证时间扫描；以「准入响应丢失或最终用量未知」「事务内调用网络或从副本读余额」两组场景对照验证。
- [x] 4.2 按 MDB-08 编写[精简、敏感数据、保留与恢复](design.md#d8-精简敏感数据保留与恢复)：不存明文凭据／供应商原始报文／敏感全文、报表不返回账本或回执正文、生产/非生产隔离、迁移与运行角色分离、RPO/RTO 与 PITR、未决预占与回执／事件水位复核；以规范 §6 与计量 API §5 逐条核对验证，并把 `IDEM-02` 保留期与费率版本窗口标注「建议／待签认」，不冻结数值。
- [x] 4.3 按 MDB-08 在[方案问题与协议问题登记](design.md#方案问题与协议问题登记)分开六类冲突（归属、方案命名、目录口径、协议待联签、门禁状态、历史证据）并指名承接责任域与默认阻断；以每行「类别 → 问题 → 责任域 → 默认阻断」可判定且未改正式方案／契约验证。
- [x] 4.4 按[Open Questions](design.md#open-questions) 登记 `MDB-Q1`–`MDB-Q5` 及各自承接责任域与默认阻断行为；以逐项不改变四制品结论、不把待决项写成冻结基线、2 张候选默认关闭验证。

## 5. 门禁移交与静态验证

- [x] 5.1 按[Migration Plan](design.md#migration-plan)写明设计裁决 → 归属与结构签认 → 经授权 SQL 交付与空库初始化 → 同条件复测与门禁 → 真实联验与放行五段，并按[阶段边界与门禁移交](design.md#阶段边界与门禁移交)登记 `MDB-G1`–`MDB-G3` 的责任域、销项证据与 `GATE_PENDING`；以三行门禁状态与 `DG/CG/ID/CPDB/HWDB/WDDB/KDB/WEDB/RDB-G*` 不受影响逐项核对验证。
- [x] 5.2 按[后续真实联验计划（未执行）](design.md#后续真实联验计划未执行)写出自动数据注册、前置流程补齐、实际业务调用、断言、复测与收尾六步；以[04 代码组织与分层规范 §3.1](<../../../../02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>)对照验证，设计阶段不执行、不勾选 `P0-*`／`REL-*`／`BG-M*` Case。
- [x] 5.3 在 `dashu-document/` 下执行 `openspec validate dashu-metering-db --strict` 与 `openspec status --change dashu-metering-db`，核对 proposal/specs/design/tasks 四制品顺序、能力路径 `metering-db`、8 条要求的场景格式与相对链接；以命令输出无错误、状态显示 4/4 制品齐全验证，结果只证明材料完整。
- [x] 5.4 静态复核四制品的相对链接与锚点、`MDB-01`–`MDB-08` 与[需求与设计裁决对应](design.md#需求与设计裁决对应)逐项对应、8 张首版表／2 张候选与两库归属结论一致；以核对清单验证未新增业务代码或 DDL、除按最终裁决生成的两份 `schema.sql` 评审稿外未新增业务代码或 DDL、未改既有授权配置与归属登记／部署配置与计量 API 正式版 V1.0、未启用候选、未把增量规格并入 `openspec/specs/`。

## Workflow follow-up

- 由计量服务、任务中心、数据库负责人与网关适配责任域签认 `Q1` 归属、8 张目标表清单和目录/注释契约后再进入实施；本变更不代替责任域联签。
- `dashu-metering/database/meter/schema.sql` 与 `dashu-metering/database/task_tariff/schema.sql` 两份评审稿已按最终裁决经授权生成：一库一目录、目录名为库名、文件名统一 `schema.sql`、标「评审稿，非冻结」、只含 8 张首版表（计量库 7 张／费率库 1 张）与逐字段中文行上注释、所有环境共用同一套结构口径；不恢复统一 `database/` 根、不改既有归属登记与授权配置。正式空库初始化与同条件复测仍待 `MDB-Q4`／`MDB-G1`。
- 最终裁决已废弃 `dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 正式入口、13 份基线名对照与 `check_layout.py` 的 `SCHEMAS`／`SERVICES`／expected／`extra`／`check_refs`／`check_column_notes` 登记；代码仓 `./database/{库名}/schema.sql` 为唯一口径，[跨仓改造清单](<../2026-12-29-dashu-workflow-engine-db/design.md#正式入口命名约定变更2026-12-29-用户裁决>)只作历史对照、不再承接改造；`./database/{库名}/schema.sql` 为最终裁决、不再变更。
- 候选启用、结构冻结、M-06／M-07 与 H-03 联合签验、真实联验与放行仍按 `MDB-Q1`–`MDB-Q5`、`MDB-G1`–`MDB-G3` 及独立变更授权进行；既有 `DG/CG/ID/CPDB/HWDB/WDDB/KDB/WEDB/RDB-G*`、`BG-M01`～`BG-M07`、`IDEM-02` 与 `P0-BG`／`REL-05` 状态不变。
- 13:14 经授权对两份 `schema.sql` 评审稿落地四项修复并完成修复后复核：`meter/schema.sql` 建表次序改为 accounts → invocations → ledger（`fk_ledger_invocation` 保持内联）、`uk_accounts_business` 改 `UNIQUE NULLS NOT DISTINCT`、新增 `meter.deny_ledger_mutation()`／`trg_ledger_no_mutation` 强制账本 append-only；`task_tariff/schema.sql:24` 改 `CREATE EXTENSION IF NOT EXISTS btree_gist WITH SCHEMA public`，不改 `CREATE SCHEMA` 次序。隔离 PostgreSQL 19 纯空库（空 `search_path`、未预装扩展）按 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 两库均通过；函数＋触发器由 2 个增至 4 个（2 函数＋2 触发器，属有意新增），8 表／119 字段行／119 条行上中文注释／57 条命名约束／8 个显式索引／5 外键不变，`meter` 7 表／45 命名约束、`indnullsnotdistinct=t`。反例证据：账本 UPDATE 与 DELETE 各自独立报 `meter.ledger 为 append-only 账本，不允许原地改账本或删除历史账项，纠正以追加冲正账项表达`，追加 `REVERSAL` 冲正成功；同业务键两条 token 账户被 `uk_accounts_business` 拒、重叠费率时段被 `uk_versions_no_overlap` 拒；`confrelid::regclass::text` 为 `meter.accounts`（1 个）／`meter.invocations`（4 个），全部同 Schema、无跨库引用。反例只作隔离实例 DDL 自洽证据，未落成 CI 夹具或验收 Case；`design.md:185` 断言、正式空库初始化与 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测仍待 `MDB-Q4`／`MDB-G1`。
- 修复后复核剩余口径与台账事项（不改 DDL）：`task_tariff/schema.sql:7`「本文件内全部对象限于 task_tariff 单库 Schema」与 `public` 中 `btree_gist` 库级对象的字面差异，连同 `design.md:144`／`design.md:185` 的「费率库按规范 §5 提供 `btree_gist`」、`2.4` 的「费率库 `btree_gist`」登记，一并交 `MDB-Q5`（费率库 `btree_gist` 扩展与专用对象角色授权）裁决；规范 §5 `:41` 仅取「费率库需提供 `btree_gist` 扩展」一句，其 `-f dashu-ai-services/.../<库名>.sql` 路径已由最终裁决废弃，不恢复统一根。`meter/schema.sql:5` 表清单列举次序仍为旧顺序，仅列举顺序、不影响 DDL，可选同步。三个登记项（`invocation_resolution` 终态互斥、4 个 jsonb 列形状／大小边界、规范 §2 `:25`「Token/次数用整数」与方案 §4.6 `:220` 定点比例的域专口径差异）与全量逐字段协议↔DDL 对照清单仍属 `MDB-Q3`／`MDB-Q4`／`MDB-G1`／`MDB-G2` 范围，不单方补列或补约束；历史复核日志条目作历史证据不改，引用更正以本条与复核记录为准。两份 `schema.sql` 仍标「评审稿，非冻结」，`MDB-Q1`–`Q5`／`MDB-G1`–`G3` 全 `GATE_PENDING`，本条登记不代表责任域联签、结构冻结、真实联验或放行。
