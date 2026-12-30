# Tasks

> 范围与门禁：按[提案](proposal.md)与[设计](design.md)实现 18 项私有操作、单一宿主装配与两库评审稿基线对齐；破坏性替换旧 Governance 契约，候选分支默认关闭。每完成一组须运行该组对应测试与 `openspec validate dashu-metering-dev --strict`；`MDB-Q1`–`Q5`／`MDB-G1`–`G3`、`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05`、`H-01`–`H-04`、`BG-M01`–`BG-M07` 与 `REL-05` 不因代码交付提级，静态校验与隔离测试不作放行证据。

## 1. 静态基线、分层骨架与组合根

- [x] 1.1 以 6 份评审 OpenAPI、[计量 API 正式版 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树计量服务 API 接口详细设计-正式版-V1.0.md>) 与 `check_metering_contracts.py` 只读口径清点 18 项 `operationId`／路径／字段、共享 Schema 与 8 项公开映射，登记设计 D11 六类冲突，验证输出可复验清单且 0 次契约文件改写，仓外旧路径不解析的阻塞被精确登记。
- [x] 1.2 建立 `cmd/metering`、`internal/application`、`internal/domain`、`internal/infrastructure`、`internal/transport` 分层与单一组合根，按 D3 把 `internal/metering`、`internal/task-tariff`、`internal/usage-access` 能力归位并删除 `cmd/metering-task-read` 独立进程，验证 `go build ./...` 通过且 `domain` 不导入 `transport`/`infrastructure`、`transport` 不直操作数据库。
- [x] 1.3 锁定 `go.mod`/`go.sum` 依赖并清理 `MemoryStore`、旧受众、旧 `Fault`、旧字段别名与 `POST /internal/v1/quota-changes` 的生产装配，验证生产装配／编译范围静态检索 `governance-metering`/`quota-changes`/旧 6 字段命中为 0（`.legacy` 归档历史证据、旧契约拒绝守卫与 `4.1` 反例断言除外），`go vet ./...` 通过。
- [x] 1.4 实现 D12 的静态检查脚本（行宽 ≤120 列、函数 ≤80 行、中文有效注释 ≥30%、具名常量、无 `gomonkey`、分层断言）并输出可复验统计，验证脚本对本组新增代码 0 违规，且 `go test ./... -count=1` 通过。

## 2. 公共 HTTP 底座、授权与启动配置

- [x] 2.1 按 [MHA-03](specs/metering-host-assembly/spec.md) 实现三字段信封、六位错误码与同步等式、统一异常映射（含 `404002`/`412001`/`429001`/`429002`/`500002`/`502001`/`503004`/`504001`）、`X-Request-ID`/`Cache-Control: no-store`/`WWW-Authenticate`/`Retry-After`/W3C `traceparent` 与 405 无正文 + `Allow`，验证表驱动 `t.Run` 覆盖缺失/重复/非法请求号、追踪重建、401/405/429/503 与状态等式。
- [x] 2.2 按 [MHA-02](specs/metering-host-assembly/spec.md) 实现逐操作 `(operationId, audience_host, allowed_callers, mode, object_scope)` 配置表、`default: DENY` 与「认服务／认动作／认对象」三步验权，验证覆盖有效凭据错动作、员工令牌请求新准入、历史动作不授新权限、自报 `allowed_callers` 与追踪头不参与授权。
- [x] 2.3 按 [MHA-04](specs/metering-host-assembly/spec.md) 实现启动配置校验（受众与逐动作白名单、两库 DSN、固定叶证书／CA、外部基址、超时、候选开关默认 `false`）与按路由的 mTLS 叶证书固定，缺项即拒绝启动且无演示凭据回退，验证 `cmd/metering/config_test.go` 覆盖缺受众／空动作／非法 DSN／错证书／缺委托。
- [x] 2.4 实现专用 HTTPS 出站客户端（TLS 1.3、固定 CA 与客户端证书、握手／响应头超时、禁止重定向）与结构化诊断日志，验证 `httptest` 覆盖 3xx、握手超时、响应头超时、坏响应映射 `502001`/`504001` 与日志不含凭据或敏感正文。

## 3. 两库持久层对齐评审稿基线

- [x] 3.1 静态核对 `database/meter/schema.sql`（7 表）、`database/task_tariff/schema.sql`（16 字段 `versions`）仍标「评审稿，非冻结」且 8 表／119 字段／119 条行上中文注释／57 命名约束／8 显式索引／5 外键／4 函数触发器覆盖不变，验证逐字段注释 0 缺漏且 0 次 DDL 正文改写。
- [x] 3.2 按 D7 把 `internal/infrastructure` 的账户／账本／调用／适用范围／准入／结果核对／持久命令 SQL 改写为目标列名与作用域组合键，删除 `meter.balances` 可写表、`scope_kind`/`hard_limit`/`delta_reserved` 等旧列口径，验证静态检索旧列命中为 0、隔离 PostgreSQL 空库正／反例覆盖双 HOLD、重复事件键、append-only 触发器、定点值与跨租户拒绝。
- [x] 3.3 按 [MPA-05](specs/metering-persistence-alignment/spec.md) 改写 `task_tariff.versions` 读取与 `TARIFF_TEST_OWNER_DSN`/`TARIFF_TEST_READER_DSN` 夹具，落实 `btree_gist` 时段不重叠、围栏去重、禁改触发器与 16 字段映射，验证当前／历史／缺版本／错环境、时段重叠反例与 owner UPDATE `P0001`（评审稿 DDL 默认 SQLSTATE，按实测口径登记差异）、reader TRUNCATE `42501` 断言。
- [x] 3.4 重写 `CheckBudgetReadRole`、`NewPostgresTariffs` 的最小角色布尔校验、两库独立连接／本地事务门禁与隔离测试入口（加载同一份 `schema.sql`），验证跨库外键/JOIN/共享写账号静态断言为 0、角色越权启动被拒、不执行正式空库初始化／回填／重授角色。

## 4. 合并准入、两条状态轴与账务闭环

- [x] 4.1 按 [MA-01](specs/metering-admission-api/spec.md) 实现 7 项调用生命周期路由与请求/响应契约（`AdmissionRequest` 10 字段、15 字段 `Reservation`、`8192` 字节上限、`Idempotency-Key`/`X-Task-Delegation`/`X-Send-Grant`），验证逐字段/逐状态/错误码与 6 份 OpenAPI 静态一致，旧 Governance 报文被 `401001`/`403001`/`404001`/`400001` 拒绝。
- [x] 4.2 按 D5 与 [MA-02](specs/metering-admission-api/spec.md) 实现 `meter` 本地事务的全账户条件扣减、每账户 `HOLD`、适用范围、不可变锁价快照、唯一首次发送权与原派发绑定，验证并发同键只一次 `granted`、额度不足无部分预占、换 `dispatch_id`/摘要冲突 `409001`、持锁期间 0 次网络调用。
- [x] 4.3 按 [MA-03](specs/metering-admission-api/spec.md)/[MA-04](specs/metering-admission-api/spec.md) 实现两条状态轴、定点 `held_units == bound_units`、`FENCED` 只随 `RELEASED`、幂等键域与规范化 `request_digest`、稳定回执与提交未知查证，验证同键同参 `not-granted`、同键异参 `409002`、临时错误不缓存为永久结果与响应丢失后原键恢复。
- [x] 4.4 按 [MA-05](specs/metering-admission-api/spec.md)/[MA-06](specs/metering-admission-api/spec.md) 实现结算、释放与永久围栏：原锁价计价、分项与原占额冲减同事务、可信超上界实耗如实入账、未准入可省略 `evidence_ref` 的本域围栏、已准入须与发送意图互斥的未发围栏，验证重复证据不双计、费率换代不重算、冲突证据隔离升级、许可过期不释放。
- [x] 4.5 按 [MA-07](specs/metering-admission-api/spec.md)/[MPA-06](specs/metering-persistence-alignment/spec.md) 实现对账与恢复扫描、持久 `next_check_at`、统一异常映射与未知保留全额占额，验证证据未完备 `200 RECONCILING`、对账 `409001`/`503003`/`504001`/`502001` 分流、重启后按原键／原账户／原锁价继续查证且 0 次自动重派。

## 5. 额度读取、调额申请与两轴回执

- [x] 5.1 按 [MQ-01](specs/metering-quota-api/spec.md)/[MQ-02](specs/metering-quota-api/spec.md) 实现 5 项额度路由、`quotaBff`/`meteringRead` 受众分流、必填 `Idempotency-Key`/`X-Governance-Delegation` 与 `Balance` 八字段，验证 `201`+`Location`、`remaining = max(0, limit - settled - reserved)`、超额如实保留、ETag 冒充 `baseline_config_revision` 被拒。
- [x] 5.2 按 [MQ-03](specs/metering-quota-api/spec.md) 实现调额申请绝对限额、UTC 左闭右开周期、`account_id` 与 `baseline_config_revision` 条件恰一、`input_digest` 与 `Approval` 回执，验证 `period_start >= period_end`、条件字段同现／同缺、重叠周期无同时约束策略与 `reason` 超限反例，且申请 0 次账户／账本写入。
- [x] 5.3 按 D10 与 [MQ-04](specs/metering-quota-api/spec.md)/[MQ-05](specs/metering-quota-api/spec.md) 实现审批消费确认后的本地事务重验、稳定办理／消费标识、五种两轴回执组合与三类 `NOT_APPLIED` 原因，验证消费未知只查原消费、提交丢失原标识恢复、降额低于已结算加持有额被拒、`UNKNOWN+NOT_APPLIED` 映射 `500001`。
- [x] 5.4 按 [MQ-06](specs/metering-quota-api/spec.md)/[MQ-07](specs/metering-quota-api/spec.md) 实现列表游标、前后验权修订、额度耗尽 `429003`/`429004` 与写重放错误语义，验证分页期间权限降级要求从首页重查、授权依赖不可用 `503002`、个人与项目同时不足不自动换账户、同键异参 `409002`。

## 6. 用量汇总、列表、详情与员工聚合

- [x] 6.1 按 [MU-01](specs/metering-usage-reporting/spec.md)/[MU-02](specs/metering-usage-reporting/spec.md) 实现 4 项用量读取、不分页／分页边界、`invocation_id` 不透明标识、UTC 左闭右开最长 31 天、`limit` 1–100、`cursor` 1–2048 与 `employee_query` 1–256 字符，验证 128/129/256/257 字符与多字节输入、`.`/`..`/`bad/id` 反例、跨身份游标复用被拒。
- [x] 6.2 按 [MU-03](specs/metering-usage-reporting/spec.md)/[MU-04](specs/metering-usage-reporting/spec.md) 实现查询级与逐对象授权交集、权限修订前后复核、唯一 `invocation_id` 聚合与状态映射，验证对象验权失败不反序列化分项、修订变化整次拒绝、多账户不重复计调用、`RECONCILING→UNKNOWN` 且 `settled:null`、授权不可用 `503002` 不返回空列表。
- [x] 6.3 按 [MU-05](specs/metering-usage-reporting/spec.md) 实现已验真测量分项、Token／成本状态、按币种分列与十进制任意精度累加，验证 `CONFIRMED ⇔ Total`、`NOT_APPLICABLE` 无 Token、零使用证据分项全 0、无货币证据 `costs:[]` 与 `cost_unknown_count` 计一次、分项与总量冲突被拒。
- [x] 6.4 按 [MU-06](specs/metering-usage-reporting/spec.md)/[MU-07](specs/metering-usage-reporting/spec.md) 实现员工聚合、游标签名域、显示名目录接入边界与独立诊断授权，验证 `employee_id` 升序且无 ID 不分组、无可信目录数据源的合法筛选 `503003` 不扩大范围、报表与诊断不返回账本／供应商正文、增强费用状态未启用时不输出 `PARTIAL`。

## 7. 任务预算预检与当前费率读取

- [x] 7.1 按 [MP-01](specs/metering-task-preflight-api/spec.md)/[MP-02](specs/metering-task-preflight-api/spec.md) 把 `checkTaskBudget`／`getCurrentTaskTariff` 收敛为三字段信封、六位码、`taskPeer` 固定叶证书与 405 无正文 + `Allow`，验证 `AVAILABLE`/`INSUFFICIENT`/`UNKNOWN` 三态、只读不预占不授许可、不返回个人账户 ID、裸 JSON 与 `http.Error` 命中为 0。
- [x] 7.2 按 [MP-03](specs/metering-task-preflight-api/spec.md) 实现输入校验与租户／环境绑定，验证未知字段、拼接 JSON、超 64 KiB、重复 `groups`/`resource`、非零定点字符串与错绑定分别被 `400003`/`400001`/`403001` 拒绝，且 0 次代理身份头信任。
- [x] 7.3 按 [MP-04](specs/metering-task-preflight-api/spec.md)/[MP-06](specs/metering-task-preflight-api/spec.md) 实现费率生效窗口、围栏唯一性、禁止缓存回退与「预检不作为准入前置条件」，验证 `effective_at ≤ 权威读取时点 < ends_at`、时段重叠/围栏重复反例、当前费率不用于历史结算、费率库不可用时合并准入仍能按 `meter` 事务裁决。

## 8. 候选开关、门禁登记与集成核验

- [x] 8.1 按 [MHA-06](specs/metering-host-assembly/spec.md) 实现 `EnableQuotaRecovery`／`EnableEnhancedReporting`／`EnableAdmissionFinalization`／`EnableHandoffCandidates` 默认 `false` 与候选分支（M-06／M-07／H-03／11 项交接／16 项矩阵），验证默认启动仅 18 项基线路由可达、候选路径 `404001`、显式开启隔离环境只返回本域可证事实或 `503003`，不新增公开 `/api/v2` 路由。
- [x] 8.2 汇总 D11 六类冲突与 `MDB-Q1`–`Q5`／`MDB-G1`–`G3`、`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05`、`H-01`–`H-04`、`BG-M01`–`BG-M07`／`REL-05` 的 `GATE_PENDING` 台账，验证每条均含承接位置、默认阻断行为、责任域与所需证据类型，且无条目被提级或勾选。
- [x] 8.3（第 1 步：开发与单元测试）按[04 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>) 准备可重复执行的隔离联调入口：`internal/integration` 的 `runner.go`／`entry.go`、`entry_integration_test.go` 与 `scripts/run_isolated_integration.sh`，定义 `RegistryPort`／`FlowPort`／`CandidatePort`、固定链路 `register→preconditions→admit→read→settle→release→revoke→retest→candidates→cleanup`、四级证据等级、候选开关默认关闭、报告只记来源名称不记密钥，缺外部授权／真实网关证据／权威环境时精确登记阻塞且不伪造成功，静态门禁禁止 `database/sql` 与跨域直写业务表；验证 `go test -v ./internal/integration -count=1` 9 个顶层／15 个子用例全通过且 0 `SKIP`，覆盖依赖与端口缺口、同一对象链路、失败仍尝试清理、断言不符不判成功，且 `go build`／`go vet`／`go test`／`go test -race` 与静态脚本 0 违规。本步只形成 A 级证据，不替代 `8.6`／`8.7`，不提级 `GATE_PENDING`。
- [x] 8.4 在 `dashu-metering` 运行 `go test ./... -count=1`、`go vet ./...`、`go test -race ./... -count=1` 与静态检查脚本，验证表驱动 `t.Run` 覆盖主路径、失败、边界、权限、幂等、并发、撤权且四项检查全通过，输出可复验统计与证据等级标注。
- [x] 8.5 执行 `openspec validate dashu-metering-dev --strict` 与 `openspec status --change dashu-metering-dev`，核对 4 类制品与 6 个能力增量规格、18 项目录与 6 份 OpenAPI、D11 冲突登记表及门禁移交状态完整，形成合并请求所需变更 ID、规格链接、校验输出与测试证据台账；未完成或受阻的适用 Case 保持未勾选。
- [x] 8.6（第 2 步：隔离环境 B 级复验）在隔离 PostgreSQL 三 DSN 与组件级端口注入条件下重复执行 `./scripts/run_isolated_integration.sh`，验证候选路由仅在显式开启时执行、请求号／调用号／断言与固定链路、撤权复测及收尾记录完整，失败时精确阻塞且不伪造成功；验证 B 级合成数据只登记为隔离证据，不冒充 C 级放行、不提级 `GATE_PENDING`、不以跨域直写业务表准备数据。
- [ ] 8.7（第 3 步：权威环境 C 级真实联调）按[04 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>) 在具备外部授权／真实网关证据／权威环境／获批测试额度与 `RegistryPort`／`FlowPort`／`CandidatePort` 后，自动注册隔离租户／两员工／可见范围不同的资料、角色、项目、授权与获批测试额度，自动补齐前置流程，沿用同一真实对象执行准入→读回→结算／释放→撤权→复测→收尾并记录请求号、调用号与断言；验证候选路由仅在显式开启时执行，条件未具备时精确登记阻塞而不伪造成功，不以跨域直写业务表准备数据；留存 C 级证据后方可勾选，且不得提级 `BG-*`/`REL-05`/`GATE_PENDING` 台账。

## Workflow follow-up

- 评审通过后按 `/opsx:apply` 实施；提交前按[07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) 执行严格校验与原条件复测。
- 完成且证据满足门禁后使用 `/opsx:archive dashu-metering-dev` 归档；增量规格是否并入 `openspec/specs/` 按归档时确认执行，归档不解除 `MDB-G1`–`MDB-G3`、`H-01`–`H-04`、`BG-M01`–`BG-M07` 或 `REL-05`。
