# Spec Delta

## Purpose

规定控制面到领域权威的目标归属映射与 HTTP 适配器边界，使 115 项私有入口可被隔离地装配与复验，且 BFF 不持有业务库、下游凭据或第二套领域权威，未接线的目标标注不因代码交付被提级为已部署。

## ADDED Requirements

### Requirement: CPD-01 目标领域归属目录

宿主 SHALL 以目标 OpenAPI 的 `x-target-domain-service`／`x-target-private-operation`／`x-target-deployment-unit` 登记 115 项单一领域入口与 5 项 `x-target-domain-owners`，对齐十二个核心部署单元；1 项废弃 `GET /delivery-bindings/{binding_id}/pipeline-candidates` 仅历史兼容、不装配目标下游。`enterprise:*` 为企业能力复用或缺口待评标识，MUST NOT 当作已部署地址；私有接口未冻结前不注册为现行领域线规。

#### Scenario: 目标归属静态核对
- **WHEN** 按目标 OpenAPI 生成并核对下游适配器端口表
- **THEN** 115 项单一领域入口、5 项多域归属与 12 个部署单元标识一致，废弃项不产生适配器端口，且不新增第 122 个公开操作

#### Scenario: 请求未冻结私有入口
- **WHEN** 实现试图按 `x-target-private-operation` 直接调用尚未冻结／未接线的领域私有接口并宣称已部署
- **THEN** 该调用被登记为目标缺口且返回正式依赖错误，不改 12 部署单元计数、不把 `enterprise:*` 解析为真实地址

### Requirement: CPD-02 零业务库与零下游凭据红线

`dashu-control-panel` SHALL 保持零业务库：不建 `database/` 基线、业务表、全局幂等表、全局事件收件箱、只读投影、审批／任务／额度镜像与编排状态域；不持有 DB pool、`database/sql`、SQL 驱动、Repository、跨服务事务或下游数据库连接与凭据，也不配置 `CONTROL_DATABASE_URL`。架构红线测试 MUST 断言依赖图中无 `database/sql`、非标准库依赖、`/persistence/` 与 `/migrations`。

#### Scenario: 启动配置含下游 DSN
- **WHEN** 进程启动配置出现 `CONTROL_DATABASE_URL` 或任何下游数据库连接凭据
- **THEN** 启动被拒绝且不回落演示模式，架构红线测试与 `go list -deps` 断言无数据库依赖

#### Scenario: 提议在 BFF 建全局幂等表
- **WHEN** 有人提议由控制面保存规范化请求摘要、稳定回执、审批镜像或全局事件收件箱
- **THEN** 裁决为违反零业务库红线，摘要与回执仍由权威域持久保存，BFF 只透传稳定键与可信上下文

### Requirement: CPD-03 隔离 HTTP 适配器与传输边界

每个领域依赖 SHALL 经独立窄端口与 HTTPS 客户端适配器访问，使用按域隔离的 CA／客户端证书、TLS 1.3、握手与响应头超时、禁止重定向；适配器负责鉴权、超时、错误转换、可信上下文传播与稳定幂等键。`production` 装配 MUST NOT 注入内存 fixture、静态开发 token 或 pilot 适配器，缺真实依赖即拒绝启动。

#### Scenario: 生产装配缺真实依赖
- **WHEN** `production` 模式启动但缺 Identity 基址、受众、CA／客户端证书或任一必需领域基址
- **THEN** 装配校验失败并退出，不回落 `local-demo`、不自动降级 Mock、不签署演示凭据

#### Scenario: 适配器收到重定向或握手超时
- **WHEN** 领域响应为 3xx、TLS 握手超时或响应头超时，或客户端证书与另一域复用
- **THEN** 分别映射为 `502001`／`504001` 且证书复用被启动校验拒绝，不跟随重定向、不记录证书与凭据

### Requirement: CPD-04 依赖故障与错误转换语义

适配器 SHALL 按正式语义把下游故障映射为已登记错误码：数据库确认不可用 `503001`、身份或权限依赖 `503002`、其他必需依赖 `503003`、容量耗尽 `503004`、上游超时 `504001`、坏响应 `502001`、托管配置错误 `500002`。MUST NOT 把依赖不可用伪造为 `403001`、成功空列表或 `0` 用量，也不把超时解释为上游未执行。

#### Scenario: 权限权威不可用
- **WHEN** 身份已核验而权限权威不可用，调用方请求需在线判权的资源列表
- **THEN** 返回 `503/503002`，不返回 `403001` 或 `200` 加空 `items`，不据客户端声明角色放行

#### Scenario: 下游坏响应与托管配置错误
- **WHEN** 领域响应缺少三字段信封或字段类型不符，或依赖基址／受众被错误配置
- **THEN** 分别返回 `502001`／`500002`，不把坏响应投影成成功数据、不改正式错误码编号

### Requirement: CPD-05 权威边界与审计、计量不越权

控制面 SHALL 不代领域判权、不写审批或审计、不保存价格／消费流水／统计／余额镜像、不自行重算费用，不把 `trace_id` 业务审计链与技术 Trace 混同。审计最小意图由源域事务写入、独立审计域持久去重；排障经各源域 `GET /internal/v1/diagnostic-links` 逐域／逐对象／逐页验权，MUST NOT 由 BFF 全量扫描、跨环境或凭技术 Trace 获得权限。

#### Scenario: 提议由 BFF 汇总全域用量
- **WHEN** 有人提议由控制面读取各域账本后聚合费用、分页后相加或缓存权威余额
- **THEN** 裁决为越权并拒绝该实现路径，用量与余额仍由计量权威给出，BFF 只做协议映射

#### Scenario: 以技术 Trace 请求审计读取
- **WHEN** 调用方仅持技术 Trace 或跨环境标识请求全域审计链或排障链接
- **THEN** 由源域按逐对象／逐页验权拒绝或裁剪，BFF 不补齐跨环境数据、不把技术 Trace 当业务 `trace_id`

### Requirement: CPD-06 目标缺口状态与门禁移交

97 项 `TARGET_DOWNSTREAM_GAP` 与 24 项 `TARGET_ADAPTER_VERIFICATION` SHALL 保持目标标注，不因代码交付、静态校验或隔离测试提级为已接线／已验收；`x-implementation-status`、评审稿 J1–J4、D1–D5 与 `CPDB-G1`–`G5`／Q1–Q6 保持 `GATE_PENDING`。缺少目标架构、制品摘要、初始化验证或兼容证据时阻止正式环境部署，不存在自动生产部署。

#### Scenario: 目标缺口被当作已实现
- **WHEN** 文档或实现把某项 `TARGET_DOWNSTREAM_GAP` 标注为已部署、已冻结或已联验
- **THEN** 判为门禁状态提级并拒绝，`x-implementation-status` 与门禁台账不改，需责任域签认与验收证据方可变更

#### Scenario: 缺证据请求生产放行
- **WHEN** 未具备真实链路验收矩阵、强制验收证据或同条件工具链复测却请求正式环境部署
- **THEN** 部署被阻止并精确登记阻塞条件，不以静态契约检查或本机 Mock 演示结果替代放行证据

### Requirement: CPD-07 稳定键与可信上下文下传

适配器 SHALL 把可信租户／员工／环境／受众、独立短期服务身份、原 `Idempotency-Key` 与规范化请求摘要一并下传给对应权威域，由权威域持久去重并给出稳定回执；MUST NOT 用 BFF 生成的新键替换原键、去除原始条件头、跨环境重发或把公开 `202` 通过状态作为私有接口验权依据。

#### Scenario: 同键重放经适配器下传
- **WHEN** 同键同参重放经控制面转发到权威域私有接口
- **THEN** 原 `Idempotency-Key`、原始 `If-Match`／`If-Governance-Revision` 与可信上下文原样下传，返回权威域原回执，BFF 不缓存受理结论

#### Scenario: 适配器改写键或条件头
- **WHEN** 实现为适配私有接口改名幂等键、丢弃 `If-Governance-Revision` 或换环境重发
- **THEN** 判为契约违反并拒绝该实现，返回 `500002` 类配置错误而非静默成功，不产生第二份受理事实
