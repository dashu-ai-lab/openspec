# Spec Delta

## Purpose

规定资源管理服务单一私有宿主的逐操作目录、公共报文与身份线规、原幂等键与条件写、严格解码和失败关闭分级，使对外契约可逐项核对且候选与正式基线互不混淆。

## ADDED Requirements

### Requirement: RCA-01 单一私有监听与 40 项宿主目录

资源服务 SHALL 只暴露一个私有业务 HTTP 监听，按 `(method, path, 归属模块, 契约状态, 候选开关)` 装配主分册 §2 的 40 项宿主操作（资源目录 14／发布 18／评测 8）及单一 `GET /internal/v1/diagnostic-links?domain=...` 诊断入口；§4 的 26 项公开映射只作只读投影核验，不得另增公开路由、旧 `/bindings` 别名或旧 Governance 三项 Dify 操作。

#### Scenario: 同宿主不拆地址
- **WHEN** 装配结果为目录、发布、评测三个逻辑模块分别配置环回 HTTP 地址、独立 Nacos 注册或独立监听
- **THEN** 装配校验失败并拒绝启动，三者只在统一宿主按方法与路径分域注册

#### Scenario: 目录覆盖核对
- **WHEN** 对宿主路由目录与 API 主分册 §2／§4 逐项核对
- **THEN** 40 项宿主操作与 26 项公开映射状态可逐项检出，且不存在从公开 `operation_id` 推导出的额外私有入口

### Requirement: RCA-02 三字段信封、六位错误码与公共头

宿主 SHALL 统一 `code`/`message`/`data` 信封、真实 HTTP 状态与每入口唯一 `X-Request-ID`，异常返回 MUST 同时带已登记六位错误码与可安全展示描述，同步错误满足 `floor(code/1000)==HTTP`；`401` 带 `WWW-Authenticate`、`405` 无正文带 `Allow`、`304` 无正文，全部响应带 `Cache-Control: no-store`。

#### Scenario: 依赖不可用
- **WHEN** 授权权威、数据库或必要外部依赖不可用
- **THEN** 返回已登记的 `503001`–`503004`／`504001` 中与故障类别相符的码与描述，`data:null`，不返回纯文本 `http.Error` 或自造编号

#### Scenario: 状态与错误码不一致
- **WHEN** 陈旧修订、审批消费未知或同键异参分别触发拒绝
- **THEN** 分别按 `412001`、`504001`、`409002` 及对应 HTTP 状态返回，且原因链原文与令牌、密钥、探测凭证不进入响应或日志

### Requirement: RCA-03 宿主受众、领域动作与可信委托分域

宿主 SHALL 由可信上下文取得租户、环境、主体，并同时核验宿主受众与领域动作；`X-Governance-Delegation` 只用于治理与发布域私有写，`X-Task-Delegation` 属运行／任务委托，工作流 `PUBLISH` 另需专用服务身份与 mTLS 且不接受委托头替代。受众值、动作枚举与叶证书绑定 MUST NOT 由 OpenAPI 安全方案名、附件抬头或请求头自报值推定。

#### Scenario: 委托头互用
- **WHEN** 工作流 `PUBLISH` 请求只带 `X-Task-Delegation` 或由客户端自报 `audience`／`tenant_id`
- **THEN** 请求在业务处理前被拒绝，不登记权限、不进入发布受理

#### Scenario: 逐操作判权
- **WHEN** 同一私有路径由不同模块动作或不同受众访问
- **THEN** 按目录登记的受众与动作分别判权，任一不通过即拒绝且不复用先前的正向许可

### Requirement: RCA-04 原幂等键、条件头与原键查证

写命令 SHALL 使用 `Idempotency-Key`（送审值域 16–128 ASCII，评测附件 1–128 差异单列），重复先验权、同键同参返回原回执、同键异参 `409002`、提交结果未知只按原键与原参查证；强 `If-Match`、`If-Governance-Revision`、`If-None-Match` MUST NOT 互换，键长不等于保留窗口。

#### Scenario: 提交结果未知
- **WHEN** 写命令响应丢失且幂等保留窗口未公布或已届满
- **THEN** 只按原键作只读查证并进入待核对，不换键重发、不以失败响应推断未写入、不把 `409002` 当作原请求未执行

#### Scenario: 条件头混用
- **WHEN** 封存、负责人集合治理或运行目录条件读分别收到错误类别的条件头
- **THEN** 各命令按自身线规拒绝，陈旧修订 `412001`，且不以预览摘要或 `expected_generation` 替代强 ETag

### Requirement: RCA-05 严格解码、载荷与分页上限

宿主 SHALL 严格解码 JSON（未知字段、重复键、非规范标识、可选字段 `null` 按附件线规），限制载荷与分页分档，按目标路径大小写、尾斜杠与 `EscapedPath` 判定，未知路径返回 `404001`；任一解析失败 MUST NOT 触发业务写入。

#### Scenario: 超长或重复编码报文
- **WHEN** 请求超出载荷上限、含重复键或尾斜杠／大小写／重复编码变体
- **THEN** 统一按已登记结构错误码拒绝，且不产生版本、绑定、审批或发布操作

#### Scenario: 诊断入口越界
- **WHEN** `GET /internal/v1/diagnostic-links?domain=...` 请求跨逻辑模块或试图聚合扫库
- **THEN** 按逻辑模块精确验权并拒绝越界范围，不返回其他模块的诊断数据

### Requirement: RCA-06 运行受众与管理目录隔离

`GET /catalog` SHALL 使用独立运行受众、不加 `/internal/v1` 前缀、不经公开控制面，也不与管理员目录或执行许可互为别名；`GET /internal/v1/active-bindings` 只作特定调用方按资源与环境的交接候选，不替代目录快照。

#### Scenario: 管理受众读运行目录
- **WHEN** 管理目录受众或公开控制面凭据访问 `GET /catalog`
- **THEN** 拒绝并返回正式依赖／授权错误，不降级为管理员列表或公开投影

#### Scenario: 快照与交接混淆
- **WHEN** 调用方以 `active-bindings` 三字段投影代替 `GET /catalog` 运行快照
- **THEN** 宿主不把该投影当作目录快照或执行许可，且投影不携带 `block_id`、`enforcement_status` 或阻断修订

### Requirement: RCA-07 依赖失败关闭与错误分级

宿主 SHALL 把身份、权限权威、审批权威、技术后端与目标读回分别作为外部依赖；权威不可核验或依赖不可用时 MUST 失败关闭并区分 `503001`–`503004`／`504001` 类别，不得返回假数据、空列表、缓存正向许可或沿用旧许可。

#### Scenario: 权威不可用
- **WHEN** 运行目录条件读或发布触发时权限权威不可核验
- **THEN** 返回已登记依赖错误并拒绝新准入，不以 `304`、旧快照或 Mock 回执兜底

#### Scenario: 结果分级误用
- **WHEN** 目标读回超时、审批消费未知或部分入口确认未返回
- **THEN** 分别登记为未知／待核对，不写成成功、不切生效指针、不把 `202` 当作执行成功

### Requirement: RCA-08 契约状态目录与候选默认关闭

宿主 SHALL 以 `(契约状态, 候选开关)` 标注 29 项可核操作、11 项候选及 §6 三项增量提案；`RS1`–`RS8` 送审口径、`RM-G1`–`RM-G5` 与 9 项待补机器稿只作台账登记，候选不挂载、不注册、不生成生产客户端，状态清单为单一状态源。

#### Scenario: 候选注册尝试
- **WHEN** 配置试图启用 `PATCH /owners`、`activation_evidence`、`restorations` 或 8 项评测私有候选
- **THEN** 开关被忽略、断言测试通过，无候选路由注册且 `GATE_PENDING` 台账不提级

#### Scenario: 定稿与启用分离
- **WHEN** 正式主分册定稿的 40 项目录被要求视为契约已冻结或路由已注册
- **THEN** 台账按清单状态与逐接口审核状态并列登记，只承认设计基线，不写成已启用、已联签或已放行
