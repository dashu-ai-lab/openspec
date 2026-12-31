# Spec Delta

## Purpose

规定研发协作服务统一私有 HTTP 宿主的逐操作路由目录与公共线规，使 12 项宿主目录、三字段信封、六位错误码、可信身份、幂等与条件写、公开投影边界及依赖失败语义均可被机器与契约测试判定，且候选与正式目录互不污染。

## ADDED Requirements

### Requirement: RDCA-01 宿主逐操作目录与分域装配

宿主 SHALL 按[主分册 §2/§2.1/§2.2](<../../../../../dashu-document/03-接口协议/02-服务 API 分册/大树研发协作服务 API 接口详细设计-正式版-V1.0.md>) 建立 12 项 `(method, path, 归属域, 契约状态)` 目录，按方法与路径绑定唯一业务域（项目空间 8 项、研发协作域 4 项），不靠 URL 前缀或宿主身份推断领域权限；候选与目录缺项 MUST NOT 注册为实际路由。

#### Scenario: 同宿主分域路由
- **WHEN** 请求分别命中 `GET /internal/v1/projects` 与 `GET /internal/v1/requirements/{requirement_id}/traceability`
- **THEN** 前者由项目管理域装配、后者由研发协作域装配，且研发域动作先校验当前项目授权与确切需求版本

#### Scenario: 目录缺项与候选注册
- **WHEN** 装配试图注册 `submitRequirementAcceptance` 等 3 项验收提交目录缺项，或 `startIndexRun` 旧索引候选
- **THEN** 目录登记为「私有候选／目录缺项待联签」并保持默认关闭，不注册路由、不生成生产客户端

### Requirement: RDCA-02 三字段信封与六位错误码

除 405 等协议层例外外，宿主 SHALL 返回恰为 `code`（整数，成功 `0`）／`message`（字符串，成功 `success`）／`data`（对象或 `null`）的信封；异常返回 MUST 同时带已登记六位数字错误码与可安全展示的错误描述，且同步错误满足 `floor(code/1000)==实际 HTTP 状态码`。

#### Scenario: 授权依赖不可用
- **WHEN** 动作所需的身份、权限、项目或研发权威不可用，而非主体有效但明确无权
- **THEN** 返回 `503/503002` 与错误描述并失败关闭，不返回 `403001`、不返回成功空列表或零值

#### Scenario: 405 协议层例外
- **WHEN** 请求命中已登记路径但方法未声明
- **THEN** 返回无正文 `405` 且带 `Allow`、`X-Request-ID`、`Cache-Control: no-store`，不套三字段信封、不自造错误码

### Requirement: RDCA-03 可信身份、受众与公共头

宿主 SHALL 以 HTTPS/mTLS 服务身份与面向本宿主及准确领域动作的短期 `Authorization: Bearer` 验权，租户与环境取可信认证上下文；`X-Request-ID` 每入口生成或可信同步传递并回传，`Cache-Control: no-store` 统一返回，`traceparent`／`tracestate` 仅作诊断且 MUST NOT 参与身份、授权或幂等判定。

#### Scenario: 自报作用域与伪造追踪头
- **WHEN** 请求体或自定义头自报 `tenant_id`／`environment_ref`，并携带伪造 `X-Request-ID: untrusted` 与不可信 `traceparent`
- **THEN** 作用域只取可信认证上下文、请求号由宿主新建并回传，追踪上下文重建或忽略且不影响验权

#### Scenario: 受众不匹配
- **WHEN** 调用方以其他服务的受众或员工委托直接调用研发协作域私有动作
- **THEN** 宿主受众与领域动作同时核验并拒绝，不因同宿主部署而放行、不复用其他服务受众

### Requirement: RDCA-04 幂等键域、条件写与原键查证

适用写操作 SHALL 强制 1–128 ASCII 的 `Idempotency-Key`，键域为「租户＋环境＋可信调用方＋操作＋原键＋规范化参数摘要」；条件修改必带单个强 `If-Match`，重复先验当前权限，同键同参恢复原状态码／正文／`Location`／`ETag`，同键异参返回 `409002`，修订失配返回 `412001`。

#### Scenario: 分派同键异参
- **WHEN** 首次分派以同一 `Idempotency-Key` 改派其他成员或替换原 `If-Match`
- **THEN** 返回 `409/409002` 且原分派不变，不自动换键、不覆盖新负责人

#### Scenario: 提交结果未知
- **WHEN** 建档或分派响应丢失、或依赖返回 `504001`／`503003` 而未确认写入结果
- **THEN** 按原键、原 `assignment_id` 与原输入摘要查证，不换键重做、不另建需求、不伪造成功

### Requirement: RDCA-05 严格解码、路径策略与载荷上限

宿主 SHALL 拒绝未知字段、重复键、非规范 `id`／`digest`／`positive_int`、可空字段误传及路径大小写、尾斜杠、重复编码变体；按[项目空间附件 §1](<../../../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/研发协作/大树项目空间模块 API 接口详细设计 V1.0（评审稿）.md>) 执行 64 KiB JSON、`id` 1–128 ASCII、`short` 1–256、`text` 1–4096、UTC RFC3339 时点、`sha256:`＋64 位小写十六进制摘要、`limit` 默认 50／1–100 与稳定游标逐页验权。

#### Scenario: 尾斜杠与重复编码
- **WHEN** 请求以尾斜杠、大小写变体或重复编码试图命中另一资源
- **THEN** 返回 `404/404001` 而非重写、重定向或二次解码，且不触发业务写入

#### Scenario: 超长与越界参数
- **WHEN** JSON 请求超过 64 KiB、`limit` 超过 100，或摘要不满足 71 字符 `sha256:` 格式
- **THEN** 按 `400001`／`400003` 与错误描述拒绝，不截断降级、不返回未授权总数

### Requirement: RDCA-06 公开 V1.0.10 只读投影边界

宿主 SHALL 只按控制面公开 V1.0.10 的固定 Schema 投影 `listProjects`／`getProject`／`listProjectServices`／`getTraceability`／`recordDecision`／`getDecision`；私有扩展查询字段与返回项只属 `/internal/v1` 候选，MUST NOT 新增公开方法、路径、操作标识或字段。

#### Scenario: 私有扩展影响公开投影
- **WHEN** 在公开 `getTraceability` 请求中夹带 `requirement_version_id`／`delivery_round`／`binding_id` 私有查询参数
- **THEN** 忽略或拒绝该私有候选输入，公开响应仍按固定五字段投影，不新增候选分页

#### Scenario: 无法安全完整投影
- **WHEN** 无规格、内容不可安全分割或必要权威未知，公开投影无法按固定 Schema 表达
- **THEN** 返回已有状态冲突或对应依赖错误，不制造 `Ref`、不拼凑空证据、不宣称 `COMPLETE`

### Requirement: RDCA-07 依赖失败关闭与错误分级

宿主 SHALL 区分「外围子系统未启用」「已启用但依赖不可用」「明确拒绝」「授权后的真实空结果」，并按[附件 §1](<../../../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/研发协作/大树项目空间模块 API 接口详细设计 V1.0（评审稿）.md>) 使用 `400001`／`400002`／`400003`、`401001`／`401002`、`403001`、`404001`、`409001`／`409002`、`412001`、`429001`／`429002`、`500001`、`503001`–`503004`、`504001` 已登记码。

#### Scenario: 停用与故障
- **WHEN** 项目管理域未启用，或其身份／权限／资源权威返回不可用
- **THEN** 返回区分未启用与依赖不可用的正式依赖错误并失败关闭，不回落旧授权、缓存许可、空列表或假数据

#### Scenario: 真实空结果
- **WHEN** 当前主体已获授权且权威可用，但项目下确实没有可见需求
- **THEN** 返回成功空 `items` 与 `next_cursor:null`，不把该成功空结果与失败关闭混用、不泄露无权项数量
