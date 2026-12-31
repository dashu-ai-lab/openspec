# Tasks

> 口径提示：本变更是 doc-only 设计提案，以下任务均为设计裁决与静态核验；设计裁决阶段不创建 `database/` 目录或 `schema.sql`、不改代码与测试夹具路径、不执行正式空库初始化。2026-12-29 用户后续指令「数据库设计需放在代码的 database 目录下」已授权按 D4 交付两份 `schema.sql` 评审稿，见[设计实施核验记录](design.md#实施核验记录2026-12-29用户裁决落地)；评审稿交付不改变 21/21 设计核验结论与门禁状态。

## 1. 基线与红线核验（只读，不改仓库文件）

- [x] 1.1 按 `MGADB-01` 对照[总体方案 V3.5](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11/§105、[模型网关技术方案（评审稿）](<../../../../dashu-document/01-技术方案/企业复用与网关扩展/大树模型网关适配服务技术方案 V1.0（评审稿）.md>) §1.1–1.3/§2/§3.2/§3.4/§3.5.2/§6.1、[数据库设计规范 V1.1](<../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7 与[网关 API 分册（评审稿）](<../../../../dashu-document/03-接口协议/02-服务 API 分册/企业复用与网关扩展/大树模型网关适配服务 API 接口详细设计 V1.0（评审稿）.md>) §4/§5，确认「是否需要数据库」结论、数据所有权、方案定归属与 SQL 定字段、字段行上中文注释、独立库／角色与门禁分期；以逐条出处核对清单验证，不以 `dispatch/*.go`、`dispatch/*_test.go` 或 `pilot/verify.py` 反推规范。
- [x] 1.2 按 `MGADB-01`／`MGADB-02` 逐项核对[服务分层规范](<../../../../dashu-document/02-约束规范/01 - 整体服务分层、边界与职责规范 V1.0（评审稿）.md>)、[领域驱动设计规范](<../../../../dashu-document/02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)、[接口与事件设计规范 V1.3](<../../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>)与[OpenSpec 约束 V1.0](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1/§2；以「唯一权威、设计分工、作用域组合外键、幂等与事务、门禁分期」逐项核对清单验证，不改任何正式文档或配置。
- [x] 1.3 按 `MGADB-02`／`MGADB-06` 用[13 库归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) `:75-76`、[控制面 D3 归属表](<../2026-12-29-dashu-control-panel-db/design.md#d3-库归属与持久化责任映射>)、[Harness Worker D3](<../2026-12-29-dashu-harness-worker-db/design.md>) 与[引擎两库清单](<../2026-12-29-dashu-workflow-engine-db/design.md>) `:218-219` 核对 `execution-bounds`／`gateway-dispatch` 两行归属、Schema 名、`Q3` 送审口径与「不计 12 部署单元」；以逐行归属对照记录与「不新增第 14 库、不合并两库、不改 13／7 计数、不挂控制面」断言验证。
- [x] 1.4 按 `MGADB-01`／`MGADB-03` 静态清点 `model-gateway-adapter/` 文件树与 `dispatch/postgres.go:32-48`、`dispatch/bounds_postgres.go:35-51`、`dispatch/bounds_read.go:48-76`、`dispatch/postgres_test.go:74`、`dispatch/capability_test.go:55-62` 的表名／函数签名／权限预检／测试夹具路径；以「无 `database/` 目录、无任何 `.sql`、4 表 6 函数硬依赖、三角色分离」对照清单验证，不新建 PostgreSQL 实例、不补迁移文件。
- [x] 1.5 按 `MGADB-08` 用 `openspec list --specs` 与能力清单确认本变更只新增 `model-gateway-adapter-db` 一个能力、不写 MODIFIED 规格，`openspec/specs/` 仍只有 `control-panel-api-contract`／`workflow-definition-api` 两项；以能力清单与[增量规格](specs/model-gateway-adapter-db/spec.md)对照结果验证，不移动或改名既有规格。

## 2. 两库归属与精简表清单裁决

- [x] 2.1 按 `MGADB-02`／`MGADB-03` 编写[两库归属与独立事务边界](design.md#d2-两库归属与独立事务边界)、[库表清单](design.md#库表清单业务事实级不是-ddl)与[方案 §2 → 设计基线映射](design.md#方案-2--设计基线映射)：2 库 4 表 6 函数逐项登记事实／业务键／并发约束／基线状态，明确能力数据与发送日志不共用连接池、外域只存稳定引用；以「两库被要求合并或互建外键」「领域外事实被要求复制」两类反例可判定验证，且不出现 `CREATE TABLE` 或第二份字段字典。
- [x] 2.2 按 `MGADB-03` 编写[不建表清单与候选状态](design.md#不建表清单与候选状态)，覆盖计量账本／费率版本、任务／身份／审批／额度镜像、供应商原始报文与厂商密钥、逐接口命令表、全局事件收件箱、平行统计库，并把 `gateway_receipt`／用量证据／开门关门集合／`NOT_SENT_FENCE` 与 `schema/001|008|009_*.sql` 登记为候选默认关闭／历史证据；以每行「依据与替代 → 状态」可追溯且候选不入库验证。
- [x] 2.3 按 `MGADB-06` 编写[作用域、唯一性、状态与期限不变量](design.md#d6-作用域唯一性状态与期限不变量)：`scopes` 授权范围、`intents` 原调用键与 `dispatch`／`owner` 双随机数、`publication_heads` 四列组合键、`attestations` 同键绑定、120 秒有效期与 `revision=0`／`blocked`／无 TTL 删除六类不变量；以「同一调用出现第二次物理发送资格或被跨租户引用」「能力已撤销或超过有效窗口」两类场景对照验证，不用可空列、零值或伪造日期绕过唯一性。
- [x] 2.4 按 `MGADB-03`／`MGADB-08` 登记方案 §6.1 第 4 步与 API §3.4 的落地边界：`send-receipt`、背景绑定投影与 `NOT_SENT_FENCE`／`FINAL_NO_CHARGE` 仍为联审候选，设计不新增正式状态枚举、不把 `GatewaySendReceipt` 状态轴写成建表清单；以方案 §2「逻辑名，物理表以现有实现迁移为准」与 §4 领域规则逐项对照记录验证。

## 3. 目录、SQL 命名与字段注释契约

- [x] 3.1 按 `MGADB-04` 与[计量 D4 最终裁决](<../2026-12-29-dashu-metering-db/design.md#d4-目录与-sql-命名契约统一代码仓口径>)、[归档索引](<../../../../dashu-document/归档索引.md>) `:55` 编写[目录与 SQL 命名契约及历史口径差异](design.md#d4-目录与-sql-命名契约及历史口径差异)：两份 `database/gateway_dispatch/schema.sql` 与 `database/execution_caps/schema.sql` 唯一交付位置、已废弃的统一 `database/` 根与 `check_layout.py` 登记；以一库一目录、目录名为 Schema 名、文件名统一 `schema.sql`、其余 7 个服务仓 12 份 `schema.sql` 先例逐项核对验证。
- [x] 3.2 按 `MGADB-04` 登记「不同环境需要建空库」与「测试夹具被当作正式入口或口径冲突未裁决」的拒绝口径，并写明 `schema/001|008|009_*.sql`、`GATEWAY_TEST_BOUNDS_SCHEMA_DIR`／`GATEWAY_TEST_POSTGRES_DSN` 与[引擎设计旧名](<../2026-12-29-dashu-workflow-engine-db/design.md>) `:218-219` 的差异交 `MGADB-Q1`；以两类反例在[增量规格](specs/model-gateway-adapter-db/spec.md)有明确裁决且设计核验阶段不创建目录、SQL 或 DSN 配置、不改代码测试路径、不改动归属登记验证。
- [x] 3.3 按 `MGADB-05` 编写[字段级中文注释契约](design.md#d5-字段级中文注释契约)，覆盖 `PREPARED`／`SEND_INTENT` 与 `ACTIVE`／`REVOKED`／`EXPIRED` 状态、`sha256:` 摘要格式、双随机数、发布世代与撤权、观察后 120 秒有效期、资源 `jsonb` 单元素／256 KiB 边界、条件必填与由业务契约校验及 `check_column_notes` 覆盖要求；以注释格式样例与规范 §1 `:14` 逐项核对验证，不以 `COMMENT ON COLUMN` 替代、不在设计文档维护手写字段字典。
- [x] 3.4 按 `MGADB-04`／`MGADB-05` 登记两份 `schema.sql` 与唯一结构口径的一致性要求、候选不入库与已废弃 `extra` 登记风险，并说明 `openapi.execution-bounds-v1-review.yaml` 与 `pilot/verify.py` 只校验协议／隔离试点、不校验库表命名与字段注释；以[方案问题与协议问题登记](design.md#方案问题与协议问题登记)的目录口径冲突行及默认阻断条件验证，不静默改写规范或门禁脚本、不新增第二套正式基线。

## 4. 事务、幂等、角色围栏与差异登记

- [x] 4.1 按 `MGADB-07` 编写[事务、幂等、持久与角色围栏](design.md#d7-事务幂等持久与角色围栏)与[事务边界与并发裁决](design.md#事务边界与并发裁决)：`prepare`／`mark` 独立显式事务与 `SET LOCAL synchronous_commit = on`、`ErrUncertain` 失败关闭、外部调用在事务外、持久表与 WAL 参数、`SECURITY DEFINER` 范围检查与三类角色围栏、未知发送保留原状态、主备切换与旧备份恢复边界；以「意图提交结果未知或进程重启」「角色越权或从备库读权威状态」两组场景对照验证。
- [x] 4.2 按 `MGADB-08` 编写[精简、敏感数据与差异／门禁移交](design.md#d8-精简敏感数据与差异门禁移交)：不存明文凭据／供应商原始报文／敏感全文、业务审计技术日志分离、生产/非生产隔离、迁移与运行角色分离、RPO/RTO 与 PITR 标「建议／待签认」；以规范 §6 与网关 API §3.4「无正文/密钥」逐条核对验证，不冻结时长或容量数值。
- [x] 4.3 按 `MGADB-08` 在[方案问题与协议问题登记](design.md#方案问题与协议问题登记)分开六类冲突（归属、方案评审稿、目录口径、协议待联签、门禁状态、历史证据）并指名承接责任域与默认阻断；以每行「类别 → 问题 → 责任域 → 默认阻断」可判定且未改正式方案／契约验证。
- [x] 4.4 按 [Open Questions](design.md#open-questions) 登记 `MGADB-Q1`–`MGADB-Q5` 及各自承接责任域与默认阻断行为；以逐项不改变四制品结论、不把待决项写成冻结基线、候选默认关闭验证。

## 5. 门禁移交与静态验证

- [x] 5.1 按[Migration Plan](design.md#migration-plan)写明设计裁决 → 归属与结构签认 → 经授权 SQL 交付与空库初始化 → 同条件复测与门禁 → 真实联验与放行五段，并按[阶段边界与门禁移交](design.md#阶段边界与门禁移交)登记 `MGADB-G1`–`MGADB-G3` 的责任域、销项证据与 `GATE_PENDING`；以三行门禁状态与 `DG/HG/CPDB/HWDB/WEDB/MDB-G*` 不受影响逐项核对验证。
- [x] 5.2 按[后续真实联验计划（未执行）](design.md#后续真实联验计划未执行)写出自动数据注册、前置流程补齐、实际业务调用、断言、复测与收尾六步；以[04 代码组织与分层规范 §3.1](<../../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)对照验证，设计阶段不执行、不勾选 `P0-*`／`REL-*`／`BG-*` Case。
- [x] 5.3 执行 `openspec validate dashu-model-gateway-adapter-db --strict` 与 `openspec status --change dashu-model-gateway-adapter-db`，核对 proposal/specs/design/tasks 四制品顺序、能力路径 `model-gateway-adapter-db`、8 条要求的场景格式与相对链接；以命令输出无错误、状态显示 4/4 制品齐全验证，结果只证明材料完整。
- [x] 5.4 静态复核四制品的相对链接与锚点、`MGADB-01`–`MGADB-08` 与[需求与设计裁决对应](design.md#需求与设计裁决对应)逐项对应、4 表／6 函数／候选清单与两库归属结论一致；以核对清单验证未新增业务代码或 DDL、未改既有授权配置与归属登记／部署配置与网关 API 分册、未启用候选、未把增量规格并入 `openspec/specs/`。

## Workflow follow-up

- 由网关适配、运维、数据库负责人与安全责任域回签 `Q3` 送审口径、4 表／6 函数清单和目录／注释契约后再进入实施；本变更不代替责任域联签。
- 两份 `database/<库名>/schema.sql` 评审稿已按用户裁决生成并通过隔离 PostgreSQL 19 纯空库单事务加载与 24 项协议／权限反例（见[实施核验记录](design.md#实施核验记录2026-12-29用户裁决落地)），仍标「评审稿，非冻结」，逐字段中文注释核验已随交付完成；DBA 正式空库初始化、三个运行角色白名单授权与 `GATEWAY_TEST_POSTGRES_DSN` 同条件复测仍待 `MGADB-Q1`／`MGADB-Q4`／`MGADB-G1`，`MGADB-Q1` 测试夹具接线未做。候选启用、结构冻结、私有线规冻结、真实联验与放行仍按独立变更授权进行。
- 既有 `DG/HG/CPDB/HWDB/WEDB/MDB-G*`、`SSE-04`、`P0-BG`／`REL-05` 与 12 部署单元状态不变；严格校验、四制品齐全或归档都不关闭 `GATE_PENDING` 门禁。
