# Design

## Context

动机见 [proposal.md](proposal.md#why)。权威基准依次为[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§11、[计量服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树计量服务技术方案-正式版-V1.0.md>) §1–§7、[计量 API 正式版 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树计量服务 API 接口详细设计-正式版-V1.0.md>) §3/§5/§6（字段与报文唯一正文，本服务无模块附件）、6 份评审 OpenAPI（均为 `FORMAL_DESIGN_BASELINE`／`x-baseline-date: 2026-12-26`）与[计量库表归档设计](<../archive/2026-12-29-dashu-metering-db/design.md>)；[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 与[归档索引](<../../../dashu-document/归档索引.md>) 用于门禁状态口径，「定稿与启用分离」「移交 ≠ 解除 ≠ 启用」贯穿全文。

关键现状：18 项私有操作中只有 8 项有路径级 Go 对应；`internal/metering/http.go` 的 6 个恢复／写入 handler、`employee_usage_http.go`／`usage_detail_http.go` 的 2 个报表 handler、`usage-access/usage_authority.go` 的判权 handler 都只是可装配的 handler，唯一组合根 `cmd/metering-task-read` 只挂 `GET /internal/v1/task-tariffs/current` 与 `POST /internal/v1/task-budget-checks` 两项 mTLS 只读路由。`X-Send-Grant`、`X-Governance-Delegation`、`Retry-After`、`traceparent` 在 Go 中零实现，两项预检返回裸 JSON 与 `http.Error` 纯文本错误；旧 `Fault` 只有 15 个码，缺 `404002`／`412001`／`429001`／`429002`／`500002`／`502001`／`503004`／`504001`。运行时 SQL 使用旧列口径（`meter.balances`、`accounts.scope_kind/hard_limit`、`invocations.status`、`ledger.delta_reserved`、7 列 `task_tariff.versions`），与两份「评审稿，非冻结」`schema.sql` 的 8 张表／119 字段不一致；`postgres_integration_test.go` 引用的 `../../schema/metering_service.sql` 在工作区不存在；`check_metering_contracts.py` 的仓外路径按旧 monorepo 布局硬编码，当前工作区不解析，只能作离线静态基准。M-01～M-05 已定稿可作开发基线，M-06／M-07、H-03 `admission-finalizations`、11 项 P0-BG 交接的私有线规与 16 项授权矩阵仍待会签，`BG-M01`–`BG-M07` 未测试、`REL-05` 阻塞。

## Goals / Non-Goals

**Goals:** 交付 18 项私有操作的单一宿主实现与统一 HTTP 语义；把运行时持久层、角色门禁与测试夹具对齐两份评审稿 `schema.sql`；落实合并准入事务、两条状态轴、锁价快照、append-only 账本、幂等与稳定回执、用量授权交集；把未冻结能力做成默认关闭的候选并逐项登记冲突与门禁；满足 Go 精简分层与可复验的静态／测试门禁。

**Non-Goals:** 不改 `dashu-document` 正式方案、计量 API 分册、控制面目标契约或其他服务仓库；不改两份 `schema.sql` 的 DDL 正文与逐字段中文注释、不执行正式空库初始化／回填／角色重授／同条件复测结论；不实现或启用流式、多模型回退、计算资源收费、人工冲正入口与自动调额办理的冻结结论；不签发 16 项授权矩阵的正式受众／动作值、不注册 11 项交接为现行私有线规、不新增公开 `/api/v2` 路由；不宣称 `MDB-Q1`–`Q5`／`MDB-G1`–`G3`、`H-01`–`H-04`、`BG-M01`–`BG-M07` 或 `REL-05` 通过，不以严格校验、隔离测试或归档解除门禁；增量规格不并入 `openspec/specs/`。

## Decisions

### D1 单一权威与设计分层：方案定行为、SQL 定字段、代码只作适配

按[提示词](prompt.md)与[07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2，目标行为只由正式方案／API 分册／评审 OpenAPI 决定，字段类型、约束名与注释正文由两份 `schema.sql` 维护；现有 Go 包、旧迁移结构、本机隔离库与 `testdata/legacy_task_meter_role.sql` 只作历史实现证据。发现冲突时登记差异并交门禁，不用实现反推规范、不在设计文档写第二份字段字典。**取舍／备选：** 按旧 `internal/metering/postgres_*.go` 列名反推库表或按 18 项操作逐接口扩表，分别违反方案 §3「不以现有迁移结构反推目标行为」与[数据库设计规范 V1.1](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1，故都不选。

### D2 破坏性替换旧 Governance 契约与统一信封（用户裁决 2026-12-29）

删除 `governance-metering`／`governance-metering-report` 受众、`POST /internal/v1/quota-changes`、`Reserve`/`Settlement`/`QuotaChange`/`LimitReceipt`、6 字段 `Reservation` 与 15 码旧 `Fault`，按[03 接口与事件设计规范 V1.3](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>) §2.1／§2.2 与[05 错误码规范 V1.2](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>) 重建三字段信封、六位码与同步等式、追踪与 405 语义；`checkTaskBudget`／`getCurrentTaskTariff` 的裸 JSON 与纯文本错误一并收敛。**取舍／备选：** 保留旧路径别名或双信封兼容，会让旧受众绕过逐动作授权、又与正式分册 §3.12「旧稿不作为目标入口」冲突；按操作逐个打补丁则错误码与追踪口径继续漂移，故都不选。

### D3 单一组合根、单一监听与精简分层

建立 `cmd/metering`（组合根）→ `internal/application`（应用用例与事务边界）→ `internal/domain`（账务不变量）→ `internal/infrastructure`（两库仓储／适配器）＋ `internal/transport`（HTTP 与受众分发）；现有 `internal/metering`、`internal/task-tariff`、`internal/usage-access` 的能力按域归位，删除 `cmd/metering-task-read` 独立进程与复用旧 mux 的装配方式。所有 18 项路由挂在同一 HTTPS 监听，`taskPeer` 等固定叶证书通过按路由配置的客户端证书校验与 `VerifiedChains` 固定实现，不为模块开环回地址、独立注册或第二监听；`GET /usage/invocations/{invocation_id}` 的报表／恢复同 URI 由受众与动作在 transport 分发，不共用 Schema。外部依赖经构造函数注入窄端口，**取舍／备选：** 保留独立只读进程可少改装配代码，但违反方案 §5「HTTP 统一监听、按目标动作和对象权限分发」且使 16 项动作矩阵分散在多个组合根；用 HTTP 回环复用报表能力会造成同进程自调用与权限重复判定，故都不选。

### D4 逐动作授权与矩阵的静态落地，不作签发

按 `default: DENY` 在操作表登记 `(operationId, audience_host, allowed_callers, mode, object_scope)`，运行时按「认服务／认动作／认对象」三步核验 mTLS 工作负载、宿主受众、短期 Bearer、独立动作、可信租户／环境与对象；`LIVE_TASK` 只用于新准入，`CURRENT_FACT` 用于当前事实，`HISTORICAL` 用于迟到回执／对账／结算／释放。配置缺受众或动作白名单即拒绝启动；`X-Task-Delegation` 条件用、调额写操作必填 `X-Governance-Delegation`，追踪头绝不参与授权。**取舍／备选：** 把 16 项矩阵的 `allowed_callers` 写成已签发凭据或把 `meteringRuntime` 单一受众同时授予恢复／结算／释放，分别越过「实际接线与授权待验证」状态与 M-04 §4.8 的独立动作要求，故都不选。

### D5 合并准入事务、首次发送权与锁序

按 `reserveAndAdmitBackgroundInvocation` 目标热路径，在 `meter` 本地事务内以账户 → 调用 → 命令固定次序原子提交全命中账户条件扣减、每账户一笔 `HOLD`、`invocation_scope`、不可变锁价快照、唯一首次发送权与派发绑定、原回执与最小审计意图；外部验真在事务外、事务内二次查状态。首次确认提交才带 `X-Send-Grant: granted`，同键同参重放 `not-granted`，失败与读回不带该头。兼容 `reserveInvocation`＋`admitInvocation` 只保留既有分步语义，**MUST NOT** 作为首期回退路径。幂等键域为「租户＋环境＋稳定调用方＋操作＋原键」，规范化摘要绑定 Path、调用 ID 与全部规范化 Body 并排除凭据／诊断头。**取舍／备选：** 先准入后异步补账、把网关证据 HTTP 调用放进事务、或用超时当回滚依据，分别破坏 §4.3 原子性与 §4.1「提交未知只读回」，故都不选。

### D6 两条状态轴、证据流与统一异常映射

`RESERVED/RECONCILING/SETTLED/RELEASED` 与 `NOT_ADMITTED/ADMITTED/FENCED` 独立演化，`FENCED` 只随 `RELEASED`；`held_units == bound_units` 用定点十进制比较。结算／释放／对账共用 `x-evidence-flow`：证据未完备 `409001`（对账 `200 RECONCILING`）、`503001` DB、`503002` 授权、`503003` 其他必需依赖、`503004` 池／队列、`504001` 上游超时、`502001` 坏响应、`404001` 对象不可见；必要证据不全保留全额占额，冲突证据持久隔离升级并冻结受影响账户／路由，不覆写终态与账本。到点按持久 `next_check_at` 扫描未决调用。**取舍／备选：** 用超时或供应商查无记录判零实耗、或用人工改余额解除冻结，违反 §4.4/§4.5，不选。

### D7 持久层对齐评审稿：旧列到目标表的逐组归位（用户裁决 2026-12-29）

按裁决把运行时 SQL、启动角色校验与测试夹具改写为 `database/meter/schema.sql`、`database/task_tariff/schema.sql` 的目标结构；DDL 正文不动，门禁保持 `GATE_PENDING`。归位对照：

| 现有实现证据 | 目标基线 | 裁决 |
|---|---|---|
| `meter.accounts(id,scope_kind,scope_ref,hard_limit,enabled,period_start,period_end,unit)`、`meter.balances` | `accounts`（`account_id`、作用域、`subject_kind`、`absolute_limit`、`period_starts_at/ends_at`、`currency_code`、`config_revision`、`numeric(38,12)`）＋由账本汇总的余额视图 | 删除第二张可写账表与旧列名，周期／修订／定点口径由目标列与命名约束兜底 |
| `meter.invocations(id,status,usage,evidence_ref,external_call_id,reservation_expires_at)` | `invocations`（`invocation_id`、`reservation_state`、`admission_state`、`request_digest`、`locked_tariff_version`、`price_snapshot`、`grant_expires_at`、`next_check_at`、`receipt_ref`） | 两条状态轴与锁价快照独立列化，不以单 `status` 推断发送事实 |
| `meter.ledger(id,kind,event_key,delta_reserved,delta_settled,reason)` | `ledger`（组合外键、`entry_kind`、`event_key`、定点占额／实耗／释放／冲正差额、`uk_ledger_terminal_per_invocation`、`deny_ledger_mutation()`） | append-only 与同调用每账户一笔 HOLD／一次结算或释放由目标约束兜底 |
| `meter.invocation_scope(task_id,attempt_id,claim_id,...,context_kind)` | `invocation_scope`（`identity_ref`、`execution_binding_ref`、`root_task_ref`、`budget_basis_ref`、`applicable_policy_ref`、`account_hits`、`scope_digest`、`scope_snapshot`） | 适用范围快照不可变，准入时重新计算账户集合 |
| `AdmitTask`／`PgAdmission.First`／`Resolve`／`ReconcileTaskPage` 的 `IN` 查询 | `invocation_admissions`、`invocation_resolution`、`reservation_commands` 的目标唯一键与证据／消费列 | 领域能力保留并改为目标列名；`First` 只表示本事务提交派发声明，不是出站许可 |
| `task_tariff.versions` 7 列（`tenant_id,environment_ref,price_version,unit,effective_at,ends_at,resources`）与 7 列插入夹具 | 16 字段 `versions`（`version_id`、`resource_scope`、`rate_items`、`minimum_billable_unit`、`precision_scale`、`rounding_mode`、`rounding_at`、`btree_gist` 排除约束、`deny_version_mutation()`） | 当前费率预览与历史锁版分离，改写 `TARIFF_TEST_OWNER_DSN`／`TARIFF_TEST_READER_DSN` 夹具 |
| `postgres_integration_test.go` 的 `../../schema/metering_service.sql`、`testdata/legacy_task_meter_role.sql` | 隔离环境加载同一份 `database/meter/schema.sql` 并登记最小角色 | 历史编号脚本与旧授权样例不改名、不迁移、不作为目标基线 |

`CheckBudgetReadRole`、`NewPostgresTariffs` 的权限布尔校验改为目标 schema 的表／函数／RLS 口径；`METERING_TEST_POSTGRES_DSN` 隔离测试与逐字段中文注释核验（`MDB-Q4`）只产出自洽证据。**取舍／备选：** 双结构兼容或保留旧列适配层会形成两套账务口径；按「评审稿非冻结」等待签认后再动代码则无法完成本次开发裁决，故都不选。

### D8 两库独立连接、锁价与预检非前置

`meter` 与 `task_tariff` 各自连接、最小角色、本地事务；准入在 `meter` 事务内保存可独立回读的不可变锁价快照，历史结算不访问当前费率也不依赖费率库在线。`getCurrentTaskTariff` 只用于预览，`checkTaskBudget` 只读不预占不授许可，同步 P0-BG 正常流不串行调用两者或兼容分步路径；费率窗口以权威读取时点判定、围栏去重、禁缓存与回退。**取舍／备选：** 把费率版本并进计量库省一库、或结算时跨库 JOIN 取当前价，分别违反方案 §3/§5 与 `MDB-02`，不选。

### D9 用量投影：授权交集、唯一调用与未知不填零

查询级与逐对象授权分开、权限修订前后各验一次；按 `invocation_id` 去重、多账户扣减不算多次调用、`physical_call_count` 只凭可信终态出站证据；`RECONCILING` 仅在投影映射 `UNKNOWN`，确认／估算／未知金额按币种分列，缺证据的 `Measurement` 保持 `nil` 不填零。游标签名域按端点隔离、绑定查询身份／权限修订／完整筛选／首读水位；`model_ref`/`org_ref`/`channel`/`employee_query` 无可信数据源时显式 `503003`，不忽略筛选扩大范围。**取舍／备选：** 用计量库可读逻辑模型顶替实际模型或按目录缓存返回显示名，都会扩大可见范围或伪装授权事实，不选。

### D10 调额：审批消费与计量应用两轴分离

`requestQuotaChange` 只登记审批输入摘要与 `Approval`，`fulfillQuotaChange` 在确认消费后于计量自身事务重验 `baseline_config_revision`／新建唯一键与已结算＋持有额，`readQuotaChangeReceipt` 只允许五种状态组合；`NOT_APPLIED` 仅用于已确认消费且计量已持久裁决不能应用，原因按三类登记。自动办理、独立审批材料与增强错误映射属 M-06 未冻结增量，**取舍／备选：** 跨域共享事务、BFF 代写额度或「消费未知就重新消费」分别违反 §4.7 与 §3.12.1，不选。

### D11 候选开关与六类冲突登记

`EnableQuotaRecovery`／`EnableEnhancedReporting`／`EnableAdmissionFinalization`／`EnableHandoffCandidates` 默认 `false`；候选分支在代码层实现但仅在隔离显式开启时注册，且仍需逐动作验权。按[计量库表归档设计](<../archive/2026-12-29-dashu-metering-db/design.md#方案问题与协议问题登记>) 的六类口径登记：

| 冲突类别 | 登记内容 | 默认阻断 |
|---|---|---|
| 归属冲突 | `task-tariff`→`task_tariff` 为 `Q1` 送审口径；`MDB-Q1` | 不改 13 库／7 工程标识、12 部署单元计数，不物理移动目录 |
| 方案命名与目录冲突 | 旧 `schema/metering_service.sql`、`007_task_tariffs.sql`、统一 `database/` 根已废弃 | 不恢复旧名、不新建 `candidate/`／`_review/`／第二套基线 |
| 协议冲突 | M-06 审批消费差异／恢复授权／公开错误映射、M-07 `PARTIAL` 与诊断、H-03 `admission-finalizations`、11 项交接私有线规、16 项授权矩阵未会签 | 未联签不启用对应分支、不新增正式状态枚举或公开路由 |
| 门禁冲突 | `MDB-Q1`–`Q5`／`MDB-G1`–`G3`、`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05`、`H-01`–`H-04`、`BG-M01`–`BG-M07`、`P0-BG`／`REL-05` | 保持 `GATE_PENDING`／待决，不勾选验收 Case，不把严格校验当放行 |
| 历史证据冲突 | 旧列 SQL、`legacy_task_meter_role.sql`、`check_metering_contracts.py` 旧 monorepo 路径、不存在的 `../../schema/metering_service.sql` | 只登记与只读静态对齐，不改名归档材料、不伪造联验结论 |
| 版本状态冲突 | 两份 `schema.sql` 仍标「评审稿，非冻结」；`GET /usage/employees` 待冻结（128/129/256/257 实测与目录数据源未具备） | 不冻结结构、不提前启用候选、不宣称正式空库初始化 |

### D12 精简代码、静态门禁与可重复联调入口

按[04 规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) §3.1/§5 落地 `gofmt`、≤120 列、函数 ≤80 行、中文有效注释 ≥30%、具名常量、表驱动 `t.Run`、禁用 `gomonkey`、`go test ./... -count=1`／`go vet ./...`／`go test -race ./... -count=1`；联调入口自动注册隔离租户／员工／测试额度、补齐授权与前置流程、执行同一真实对象的准入→读回→结算／释放→撤权复测→收尾，并标明模拟／真实组件／隔离端到端／正式验收的证据等级。**取舍／备选：** 用 Mock 结果或固定成功响应补齐联调缺口，违反 §3.1 与[07 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §3 放行边界，不选。

## 18 项操作与能力归属

| 能力 | 操作（省略 `/internal/v1` 前缀与 `operationId` 映射） |
|---|---|
| `metering-admission-api` | `POST .../reservation-admissions`、`POST .../reservations`、`GET .../reservation`、`POST .../admissions`、`POST .../reconciliations`、`POST .../settlements`、`POST .../releases` |
| `metering-quota-api` | `GET /quota-accounts`、`GET /quota-accounts/{account_id}/balance`、`POST /quota-change-requests`、`POST /quota-change-requests/{approval_id}/fulfillments`、`GET /quota-change-requests/{approval_id}` |
| `metering-usage-reporting` | `GET /usage/summary`、`GET /usage/invocations`、`GET /usage/invocations/{invocation_id}`、`GET /usage/employees` |
| `metering-task-preflight-api` | `POST /task-budget-checks`、`GET /task-tariffs/current` |
| `metering-persistence-alignment` | 无独立路由；为前四组提供两库事务、锁价、账本与回执不变量 |
| `metering-host-assembly` | 18 项路由注册、受众／动作分发、公共 HTTP 语义、候选开关与质量门禁 |

8 项公开映射保留在 `dashu-control-panel/openapi.control-v2-target.yaml` 并由 `check_metering_contracts.py` 的 `signature()` 与 6 个共享 Schema 逐字对照；本变更不改控制面代码。

## Risks / Trade-offs

- [评审稿 `schema.sql` 仍非冻结、`Q1` 归属未签认，按裁决改写运行时 SQL 后可能需随签认再调整] → 只登记差异交 `MDB-Q1`／`MDB-Q4`／`MDB-G1`，不改 DDL 正文，代码与目标列的映射集中在仓储层并附静态断言，避免扩散到领域层。
- [破坏性替换旧契约后 `cmd/metering-task-read` 与旧调用方即刻失效] → 迁移按 D2/D3 整体切换，旧路径不保留别名；用 18 项路由与错误码静态核对、隔离联调覆盖原对象，不宣称向后兼容。
- [单一监听承载固定叶证书 mTLS 与其他受众，握手层配置失误会放大为全宿主不可用] → 按路由配置客户端证书校验与 `VerifiedChains` 固定，启动校验缺证书／受众即拒绝，测试覆盖错证书、缺委托与错受众。
- [16 项授权矩阵与 11 项交接未经交接确认，代码层存在候选分支可能被误认为已启用] → `default: DENY` + 显式开关默认 `false`，逐项登记门禁；隔离环境只验证本域可证事实或显式 `503003`。
- [Go 运行时 SQL 与隔离测试夹具规模较大，改写后事务与并发反例可能不足] → 每组任务自带表驱动 `t.Run` 与独立 PostgreSQL 空库正／反例，`go vet`／`go test -race` 与静态分层断言同时通过；测试隔离自洽不作放行证据。
- [`check_metering_contracts.py` 仓外路径在当前工作区不解析] → 只把 6 份 OpenAPI 与本地静态检查作为只读基准，登记历史路径冲突，不改脚本中的旧 monorepo 常量、不伪造其通过输出。
- [未具备获准测试额度、网关证据、DeepSeek 密钥或权威环境] → 精确记录阻塞条件与已完成步骤，继续推进不受阻塞工作；不以跨域直写业务表、夹具或 Mock 结果勾完验收 Case。

## Migration Plan

1. **静态基线核对（无写操作）**：核对 6 份评审 OpenAPI 的 18 项 `operationId`、字段、共享 Schema、两份 `schema.sql` 的 8 表／119 字段与中文注释覆盖，登记 D11 六类冲突；`check_metering_contracts.py` 与 `openspec validate --strict` 只产离线证据。
2. **骨架与公共底座**：建立 D3 分层与组合根、三字段信封／错误码／追踪／405、启动配置校验与受众动作白名单；旧契约相关测试主题迁移到目标契约。
3. **持久层对齐**：按 D7 逐组改写运行时 SQL、角色门禁与隔离测试夹具，加载同一份评审稿 `schema.sql` 做正／反例；不改 DDL、不执行正式空库初始化／回填／重授角色。
4. **按能力组落地**：合并准入与账务闭环 → 额度与调额 → 用量投影 → 任务预检与费率；每组自带单测、集成反例与契约静态核对，按 D12 门禁执行。
5. **候选与门禁**：候选分支由配置开关控制，仅在隔离环境显式开启验证本域事实或显式依赖错误；完成 18 项路由清点、冲突与门禁台账、`openspec validate dashu-metering-dev --strict` 与状态复核。
6. **联调与证据**：按[04 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>) 运行可重复联调入口并标证据等级；未具备权威条件时保留阻塞登记，不勾选 `BG-M01`–`BG-M07`／`REL-05` 适用 Case。
7. **回滚**：本变更只改 `dashu-metering` 代码与测试，不涉及生产 DDL 与数据回填；回滚即恢复上一候选版本并撤销该监听的路由注册，不改写已提交账务终态、不复活旧发送权、不清理未确认副作用或在途调用；候选开关与门禁状态随版本回退，不因回滚解除 `GATE_PENDING`。

## 阶段边界与门禁移交

`MDB-G1`（结构冻结／`Q1` 归属／8 张目标表与注释契约签认／`MDB-Q4` 同条件复测）、`MDB-G2`（M-06／M-07、H-03 与 16 项授权矩阵联合签验、P0-BG 11 项交接与证据读取入口、候选启用评审）、`MDB-G3`（真实联验与上线放行，含 `BG-M01`–`BG-M07`、`P0-BG`／`REL-05`、真实 DeepSeek 请求与预占／结算回执证据）仍为 `GATE_PENDING`；`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05` 五行送审单、`H-01`–`H-04`、`MDB-Q1`–`MDB-Q5`、`IDEM-02` 幂等键保留期与 `task-tariff` 的 `Q1` 归属同样不改状态。本设计交付提案、增量规格、任务清单与静态核验口径，不编写业务代码（属后续 apply 阶段）、不代责任域签认、不宣称真实联验或生产放行。
