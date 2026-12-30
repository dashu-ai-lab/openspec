# metering-host-assembly Specification

## Purpose

规定 `dashu-metering` 单一宿主的装配、逐动作授权、公共 HTTP 语义、候选开关与 Go 质量边界，使 18 项私有操作按正式契约可达，且不把候选能力或静态校验冒充为已启用、已放行的事实。

## Requirements

### Requirement: MHA-01 单一组合根与 18 项目录

宿主 SHALL 以一个组合根和单一 `/internal/v1` 监听装配 18 项 `(method, path)` 私有目录，按 `cmd → application → domain → infrastructure/transport` 分层注入应用端口、两库连接与适配器；每项 `operationId` 唯一且与 6 份评审 OpenAPI 一致。MUST NOT 为模块配置环回地址、独立注册或另开监听，也不新增公开 `/api/v2` 路由；`GET /internal/v1/usage/invocations/{invocation_id}` 的用量与恢复同 URI 语义由受众与动作分流，不相互覆盖注册。

#### Scenario: 默认启动的路由清点
- **WHEN** 组合根以默认配置启动并清点已注册路由
- **THEN** 18 项基线私有操作均唯一注册且可达，无 `governance-metering` 旧路径、无公开 `/api/v2` 路由、无重复 `(method, path)`，候选路径未注册

#### Scenario: 同 URI 两种受众
- **WHEN** 报表读取主体与恢复读取主体分别请求 `GET /internal/v1/usage/invocations/{invocation_id}`
- **THEN** 分发到各自处理器且响应 Schema 不混用，恢复主体由 `/reservation` 子资源读回权威状态，0 次跨处理器 HTTP 回环

### Requirement: MHA-02 逐动作受众、三步授权与矩阵边界

每次请求含重放 SHALL 先认服务（mTLS 工作负载、宿主受众、短期 Bearer 与服务身份）、再认动作（独立动作标签）、最后认对象（可信租户／环境与原对象）；`meteringRuntime`、`meteringRead`、`meteringBearer`、`quotaBff`、`serviceBearer`、`taskPeer` 按操作分流，`X-Task-Delegation` 条件必填、调额写操作必填 `X-Governance-Delegation`。16 项授权矩阵以 `default: DENY` 与 `LIVE_TASK`/`CURRENT_FACT`/`HISTORICAL` 模式实现，静态标签 MUST NOT 当作已签发权限。

#### Scenario: 凭据有效但动作不匹配
- **WHEN** 具名恢复读取主体以有效服务凭据请求结算动作，或员工令牌请求新准入
- **THEN** 返回 `403001`，不因租户相同、旧委托有效或已读回执而继承写账／准入权限；凭据无效另按 `401001`/`401002`

#### Scenario: 授权矩阵未会签值被自报
- **WHEN** 调用方以自报 `allowed_callers`、`audience_host` 或追踪头主张 11 项交接动作的权限
- **THEN** 以服务端配置的 `default: DENY` 拒绝，不注册路由、不签发凭据、不把追踪或关联元数据用于授权判定

### Requirement: MHA-03 公共 HTTP 语义与错误码

所有响应 SHALL 遵守三字段信封、六位十进制错误码且 `floor(code/1000)` 等于实际 HTTP 状态；`X-Request-ID` 由可信入口分配并回传，`Cache-Control: no-store`、W3C `traceparent`／`tracestate` 接续或重建、401 带 `WWW-Authenticate`、429/503 可附 `Retry-After`、405 无正文带 `Allow`；`201` 带 `Location` 指向新资源，`202` 只表示持久受理且 `data` 必含 `operation_id` 与 `status`。请求体上限、总截止时间与 `HEAD`/`204`/`304` 无正文按契约执行。

#### Scenario: 追踪上下文缺失或不可信
- **WHEN** 请求缺少 `traceparent`，或上游追踪上下文无效、与身份声明冲突
- **THEN** 入口重建追踪并回传 `X-Request-ID`、丢弃不可信 `tracestate`，结构化日志含 `request_id`/`trace_id`/`span_id` 且不含密钥与敏感正文

#### Scenario: 同步错误码与状态不一致
- **WHEN** 某失败响应使用未登记编号、`code` 为字符串，或 HTTP 状态与错误码前三位不等
- **THEN** 由统一映射拒绝该响应形态并返回已登记六位码与匹配状态，不新编编号、不为匹配编号改写 HTTP 状态

### Requirement: MHA-04 启动配置、凭据与超时边界

组合根 SHALL 在启动时校验受众与逐操作动作白名单、两库 DSN 与最小角色、固定叶证书／CA、外部基址、超时与候选开关；缺项即拒绝启动且无演示凭据、默认隔离环境或 Mock 回退。出站 SHALL 使用专用 HTTPS 客户端（TLS 1.3、固定 CA／客户端证书、握手与响应头超时、禁止重定向）且凭据不入仓、不入日志；生产装配 MUST NOT 包含 `MemoryStore`、示例数据或固定凭据。

#### Scenario: 缺受众或候选开关显式开启
- **WHEN** 启动配置缺少 `meteringRuntime` 受众或必需 DSN，或候选开关在配置中缺省
- **THEN** 前者拒绝启动且不回退默认凭据；后者按 `false` 生效，不因环境变量缺失意外注册候选路由

#### Scenario: 出站重定向或超时
- **WHEN** 授权／身份／网关证据适配器收到 3xx、握手超时或响应头超时
- **THEN** 按 `502001`/`503003`/`504001` 失败关闭并返回 `data:null`，不自动跟随重定向、不透传上游错误原文、不缓存为永久结论

### Requirement: MHA-05 分层依赖与直接适配器

`domain` MUST NOT 导入 `transport`／`infrastructure`，`transport` MUST NOT 直接更新账本或传数据库连接进领域，事务边界由应用用例划定；外部依赖经构造函数、接口或函数参数注入，Identity 验真、在线授权、网关证据读取与两库仓储均为直接 HTTP／SQL 适配器，注释说明事务与失败语义，禁用 `gomonkey` 及同类运行时打桩。

#### Scenario: 分层越界静态断言
- **WHEN** 静态检查发现 `domain` 引用 `net/http` 或 Postgres 驱动、`transport` 直接写 `ledger`，或测试使用运行时打桩库
- **THEN** 构建门禁拒绝合并，改为注入窄端口、Fake／Stub 或事务仓储实现，不通过压行或删除注释规避

#### Scenario: 适配器不可用时的应用用例
- **WHEN** 注入的身份适配器返回不可用，应用用例正在合并准入事务前验权
- **THEN** 返回 `503002` 且不启动事务、不写 `HOLD`、不授许可，测试以表驱动 `t.Run` 覆盖该失败与拒绝后状态

### Requirement: MHA-06 候选开关、冲突登记与门禁状态

`M-06` 调额恢复与自动办理、`M-07` 增强报表 `PARTIAL` 与独立诊断、`H-03` `admission-finalizations`、11 项 P0-BG 交接及 16 项授权矩阵 MUST 在代码层由显式开关控制注册且默认 `false`；`MDB-Q1`–`MDB-Q5`、`MDB-G1`–`MDB-G3`、`ERR-01`/`IDEM-02`/`REV-03`/`SSE-04`/`AUD-05`、`H-01`–`H-04`、`BG-M01`–`BG-M07` 与 `REL-05` 状态 MUST 逐项登记并保持 `GATE_PENDING`／待验收。6 份评审 OpenAPI 与 `check_metering_contracts.py` 仅作只读静态基准。

#### Scenario: 候选开关在隔离环境显式开启
- **WHEN** 隔离环境显式开启 `EnableHandoffCandidates` 后请求 11 项交接候选路径
- **THEN** 仅返回本域可证事实或显式依赖错误 `503003`，不聚合其他来源、不伪造成功；未开启环境该路径不注册

#### Scenario: 静态校验被当作放行证明
- **WHEN** `check_metering_contracts.py`、`openspec validate --strict` 与隔离测试全部通过，有人据此宣称契约冻结或真实联验完成
- **THEN** 只登记为离线／工具／隔离证据，不改 `REL-05` 阻塞状态、不勾选 `BG-*`/`P0-*` Case、不解除任何 `GATE_PENDING` 门禁

### Requirement: MHA-07 Go 质量门禁与可重复联调入口

全部手写 Go SHALL 满足 `gofmt`、单行 ≤120 列、单函数 ≤80 物理行（含注释与空行）、有效中文注释 ≥30%、业务常值具名化、表驱动 `t.Run` 覆盖主路径／失败／边界／权限／幂等／并发／撤权；`go test ./... -count=1`、`go vet ./...`、`go test -race ./... -count=1` 通过。跨服务链路 SHALL 随代码提供可重复执行的隔离联调入口，自动注册数据、补齐前置流程、执行业务调用、断言、复测与收尾，并标明模拟／真实组件／隔离端到端／正式环境的证据等级。

#### Scenario: 质量统计与测试执行
- **WHEN** 对全部手写 Go 运行格式、行宽、函数长度、注释比例与静态断言脚本，并执行三组 Go 检查
- **THEN** 输出可复验统计且三组检查全通过，`domain`/`transport` 依赖方向、无 `gomonkey`、生产装配无 Mock 的断言同时成立

#### Scenario: 联调条件不具备
- **WHEN** 隔离环境缺少获准测试额度、真实网关证据、DeepSeek 密钥配置或权威环境
- **THEN** 精确登记已完成步骤、阻塞条件与所需授权，继续推进不受阻塞的其他工作，不以固定成功响应、跨域直写业务表或 Mock 结果冒充验收通过
