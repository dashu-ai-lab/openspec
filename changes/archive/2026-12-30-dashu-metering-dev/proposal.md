# Proposal

## Why

[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§11、[计量服务技术方案 V1.0 正式版](<../../../dashu-document/01-技术方案/大树计量服务技术方案-正式版-V1.0.md>) §1–§7 与[计量 API 正式版 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树计量服务 API 接口详细设计-正式版-V1.0.md>) §3/§5/§6 已把 `dashu-metering` 定为受管调用硬额度、原子预占、首次发送许可、锁价账本、结算与用量查询的唯一权威，定稿 18 项私有操作、8 项公开映射、11 项 P0-BG 交接与 16 项授权矩阵。但 `dashu-metering` 现有 Go 代码仍是旧 Governance 形态：`governance-metering`／`governance-metering-report` 受众、`POST /internal/v1/quota-changes`、6 字段 `Reservation`、15 个旧 `Fault`、裸 JSON 与 `http.Error` 响应，18 项 `operationId` 中仅 8 项有路径级对应，`X-Send-Grant`／`X-Governance-Delegation`／追踪头零实现；运行时 SQL 与 `database/meter/schema.sql`、`database/task_tariff/schema.sql` 的表列结构互不一致；唯一组合根 `cmd/metering-task-read` 只挂 2 个 mTLS 只读路由。需按正式方案完成全宿主开发、收敛旧契约并保持精简分层。

## What Changes

- **BREAKING 替换旧 Governance 契约**：删除 `governance-metering`／`governance-metering-report` 受众、`POST /internal/v1/quota-changes`、`Reserve`/`Settlement`/`QuotaChange`/`LimitReceipt` 等旧字段与 6 字段 `Reservation`，按 [计量 API 正式版 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树计量服务 API 接口详细设计-正式版-V1.0.md>) §3.1–3.12/§6 与 6 份评审 OpenAPI（`openapi.metering-recovery-v1-review.yaml`、`openapi.quota-management-v1-review.yaml`、`openapi.background-invocation-admission-target.yaml`、`openapi.domain-projection-review.yaml`、`openapi.task-budget-v1-review.yaml`、`openapi.task-tariff-v1-review.yaml`）实现 18 项私有操作与统一三字段信封；采用 `meteringRuntime`／`meteringRead`／`meteringBearer`／`quotaBff`／`serviceBearer`／`taskPeer` 分流、六位已登记错误码、`Idempotency-Key`／`X-Task-Delegation`／`X-Governance-Delegation`／`X-Send-Grant`／`X-Request-ID`／`Cache-Control: no-store`／`traceparent` 与 405 无正文 + `Allow`，不留旧字段别名与旧路径回退。
- **P0-BG 合并准入与账务闭环**：实现 `reserveAndAdmitBackgroundInvocation`、`readReservation`、`admitInvocation`、`reconcileInvocation`、`settleInvocation`、`releaseInvocation` 与兼容 `reserveInvocation`；全命中账户的 `HOLD`、不可变锁价快照、唯一首次发送权与派发绑定在 `meter` 本地事务原子提交，首次 `200` 才带 `X-Send-Grant: granted`、同键同参重放为 `not-granted`；两条状态轴（`RESERVED/RECONCILING/SETTLED/RELEASED` 与 `NOT_ADMITTED/ADMITTED/FENCED`）、`FENCED` 只随 `RELEASED`、证据未决保持全额占额、可信超上界实耗如实入账、相反证据隔离升级与 append-only 冲正按方案 §4.3–4.6 落实。
- **额度、调额与用量投影**：实现 `listQuotaAccounts`／`getQuotaBalance`、调额申请／办理／回执四操作与 `getUsageSummary`／`listUsage`／`getUsage`／`listEmployeeUsage`；`config_revision` 为账户配置修订而非 HTTP ETag、`remaining = max(0, limit - settled - reserved)`、UTC 左闭右开且最长 31 天、游标绑定查询身份与权限修订、逐对象与查询级独立验权、未知不填零、多账户扣减不重复计调用、无目录数据源的合法筛选显式失败关闭。
- **任务预检与费率读取**：把 `checkTaskBudget`／`getCurrentTaskTariff` 收敛为 `{code:0,message:"success",data}` 三字段与六位错误码，保留固定叶证书 mTLS、只读不预占不授许可、`AVAILABLE/INSUFFICIENT/UNKNOWN` 三态与 `effective_at ≤ 权威读取时点 < ends_at` 费率窗口；历史结算不访问当前费率。
- **两库持久层对齐评审稿基线**：按用户裁决以 `database/meter/schema.sql`（7 表）与 `database/task_tariff/schema.sql`（`versions` 16 字段）为唯一目标结构改写运行时持久层、角色门禁与测试夹具，废弃旧列口径（`meter.balances` 可写表、`scope_kind`/`hard_limit`、7 列 `versions`）；不修改两份 DDL 正文、不执行正式空库初始化／回填／重授角色，两库独立连接与本地事务、无跨库 JOIN／外键／共享写账号，定点计价、作用域组合键、命令去重与稳定回执由目标结构兜底。
- **单一宿主装配与直接适配器**：建立 `cmd → application → domain → infrastructure/transport` 精简分层与单一组合根，注入 18 项 `(method, path)` 路由、Identity／授权／网关证据的直接 HTTP 适配器与两库窄端口；`M-06` 调额恢复、`M-07` 增强报表 `PARTIAL`、`H-03` `admission-finalizations`、11 项 P0-BG 交接与 16 项授权矩阵在代码层实现但由显式配置开关控制注册、默认 `false`，不新增公开 `/api/v2` 路由、不宣称责任域会签或真实联验。
- **代码精简与 Go 规范**：依赖注入、窄端口、无跨层直调，满足单行 ≤120 列、函数 ≤80 行、中文有效注释 ≥30%、具名常量、表驱动 `t.Run` 测试、禁用 `gomonkey`；`go test ./...`、`go vet ./...`、`go test -race ./...` 与 `openspec validate --strict` 通过。

## Capabilities

### New Capabilities

- `metering-admission-api`：合并准入、首次发送许可、恢复读取、对账、结算与释放七项私有操作的字段／报文／错误、两条状态轴、幂等与锁价快照、可信证据与终态竞争边界。
- `metering-quota-api`：额度账户与余额读取、调额申请／办理／回执的绝对限额、配置修订、审批消费与两轴回执状态、M-06 未冻结边界。
- `metering-usage-reporting`：用量汇总／列表／详情／员工聚合的授权交集、UTC 账期与游标、唯一调用聚合、未知与零值区分、逐对象验权与 M-07 未冻结边界。
- `metering-task-preflight-api`：任务预算只读预检与当前费率读取的三态判定、mTLS 受众、生效窗口、只读不预占与不用于历史结算的边界。
- `metering-persistence-alignment`：两库评审稿目标结构的独立事务边界、账户／账本／调用／准入／结果核对／命令／费率版本不变量、锁价快照与定点计价、最小角色与恢复门禁状态。
- `metering-host-assembly`：单一宿主监听与 18 项目录、逐动作受众与授权矩阵、统一信封／错误码／追踪／405、分层依赖、候选配置开关与 Go 质量门禁。

### Modified Capabilities

无。[`control-panel-api-contract`](<../../specs/control-panel-api-contract/spec.md>)、[`artifact-db`](<../../specs/artifact-db/spec.md>) 与 [`workflow-definition-api`](<../../specs/workflow-definition-api/spec.md>) 仅作公开投影、门禁与设计分层的对齐依赖，本变更不改其要求；8 项公开映射仍由 `dashu-control-plane/openapi.control-v2-target.yaml` 承载，不改控制面公开 `/api/v2` 的方法、路径、`operationId` 与状态语义。

## Impact

- 代码范围：`dashu-metering`（`cmd`、`internal/metering`、`internal/task-tariff`、`internal/usage-access`、`database/meter/schema.sql` 与 `database/task_tariff/schema.sql` 只读对齐、6 份评审 OpenAPI 只读基准、Go 测试与静态检查脚本）；不改 `dashu-document` 正式方案、计量 API 分册、控制面目标契约与其他服务仓库。
- 契约基准：[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>)、[计量服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树计量服务技术方案-正式版-V1.0.md>) §1–§7、[计量 API 正式版 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树计量服务 API 接口详细设计-正式版-V1.0.md>) §3/§5/§6（字段及报文唯一正文；本服务无模块附件）、[04 代码组织与分层规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) §2/§3.1/§5、[03 接口与事件设计规范 V1.3](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>) §2.1/§2.2、[05 平台统一错误码规范 V1.2](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>)、[07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、[归档索引](<../../../dashu-document/归档索引.md>) 与[计量库表归档设计](<../archive/2026-12-29-dashu-metering-db/design.md>)。
- 已确认的用户裁决（2026-12-29）：①持久层以评审稿 `schema.sql` 为唯一目标结构改写运行时 SQL，但不改 DDL 正文、不执行正式空库初始化与回填；②破坏性替换旧 Governance 契约，不留旧受众／路径／字段别名；③未冻结与待会签能力在代码层实现为显式开关控制、默认关闭的候选，逐项登记冲突与门禁。
- 需登记而不静默改写的冲突与门禁：`M-06` 调额恢复／`M-07` 增强报表与诊断、`H-03` `admission-finalizations`、11 项 P0-BG 交接的私有报文与 16 项授权矩阵仍为待会签／待实施验收（`H-01`–`H-04`）；`MDB-Q1`–`MDB-Q5`、`MDB-G1`–`MDB-G3`、`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05` 与 `IDEM-02` 幂等键保留期均 `GATE_PENDING`；`BG-M01`–`BG-M07` 未测试、`REL-05` 仍阻塞；两份 `schema.sql` 仍标「评审稿，非冻结」，`task-tariff` 的 `Q1` 送审归属未签认；`GET /internal/v1/usage/employees` 为待冻结候选（128/129/256/257 字符实测与目录数据源未具备）；`check_metering_contracts.py` 的外部路径按旧 monorepo 布局硬编码、在当前工作区不解析，只作离线静态基准；`postgres_integration_test.go` 引用的 `../../schema/metering_service.sql` 已不存在。以上不因代码交付提级，不把静态校验、隔离测试或 OpenSpec 严格校验当作联签、真实联验或生产放行。
