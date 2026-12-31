# Spec Delta

## Purpose

规定 `dashu-control-panel` 公开 `/api/v2` 目标契约的正式目录、线规与候选隔离，使 103 条路径／121 个操作的报文、错误和路由行为可由目标 OpenAPI 与同源生成协议复验，且历史草案、评审稿增量与未冻结候选不被当作现行开发或放行基线。

## ADDED Requirements

### Requirement: CPC-01 正式目录与目标契约一致性

宿主 SHALL 以[控制面 API 协议 V1.0.10](<../../../../../dashu-document/03-接口协议/01-平台权威契约/大树控制面 API 协议-正式版-V1.0.10.md>) 与[目标 OpenAPI](<../../../../../dashu-control-panel/openapi.control-v2-target.yaml>) 为唯一目录基准，注册 103 条路径／121 个操作、9 个分组，其中 115 项单一领域入口、5 项多域归属与 1 项仅历史兼容的废弃操作不装配目标下游；字段级 Schema 以目标 OpenAPI 与[同源生成协议](<../../../../../dashu-control-panel/control-plane-api-protocol.md>) 为准，接口编号 MUST NOT 决定线规。

#### Scenario: 正式目录静态核对
- **WHEN** 以 `generate_control_protocol.py --check --check-published --check-handoff` 与运行时目录元数据核对注册项
- **THEN** 按 `operationId`＋方法＋路径得到 103 条路径／121 个操作／9 个分组，`x-implementation-status` 为 97 项 `TARGET_DOWNSTREAM_GAP` 与 24 项 `TARGET_ADAPTER_VERIFICATION`，且正式版与生成协议的编号差异不产生第二份目录

#### Scenario: 历史草案被当作正式输入
- **WHEN** 外部输入引用 `GET /api/v2/workspace-links`、`startIndexRun`、`GET /delivery-bindings/{binding_id}/pipeline-candidates` 或创作台 W3 候选路径
- **THEN** 不注册为正式操作、不生成目标 SDK 输入，废弃兼容项按 `404001` 或历史兼容登记处理，正式目录仍为 103/121

### Requirement: CPC-02 三字段信封与已登记错误码

业务响应顶层 SHALL 严格为 `code`、`message`、`data` 三个必填字段且无额外字段；成功为 `code:0`、`message:"success"` 与 `data`，失败为已登记六位数字错误码与 `data:null`，同步错误满足 `floor(码/1000) == 实际 HTTP 状态码`。HTTP 失败 MUST NOT 以 200 包装，异步查询的业务失败码放在 `data` 中；未登记编号不得自行占用，已登记编号不得改义。

#### Scenario: 成功与失败响应
- **WHEN** 获权请求分别成功或触发请求结构不合法与必需依赖不可用
- **THEN** 分别返回 `200`＋`{code:0,message:"success",data:...}`、`400/400001` 与 `503/503003` 且失败 `data:null`，无第四字段、无英文错误标识或旧五位号段

#### Scenario: 试图新增编号或为编号改状态
- **WHEN** 实现为页面上下文不匹配自行编造编号、为匹配编号改写 HTTP 状态，或使用未获准的 `409003`
- **THEN** 该响应被拒绝并登记为 `500001`／`500002` 类内部配置错误，不新增正式码、不改 23 个登记码的 HTTP 映射，Web 候选分支保持禁用

### Requirement: CPC-03 公共头、追踪与 405 路由层例外

所有业务响应 SHALL 带 `X-Request-ID` 与 `Cache-Control: no-store`；Bearer 认证的 401 必带 `WWW-Authenticate`（无凭据用 `Bearer`，无效／过期可用 `Bearer error="invalid_token"`）；HTTP 405 为路由层协议例外，无正文且必带 `Allow`、`X-Request-ID` 与 `Cache-Control: no-store`，MUST NOT 自行登记 405 或 428 数字业务码。追踪按 W3C `traceparent` 传播。

#### Scenario: 401 与 405 的协议层行为
- **WHEN** 无凭据请求受保护接口，或对已注册路径使用不支持的方法
- **THEN** 分别返回带 `WWW-Authenticate` 与三字段信封的 `401/401001`，以及无正文、`Allow` 精确列出允许方法的 405；两者都带 `X-Request-ID` 与 `Cache-Control: no-store`

#### Scenario: 未知路径与非规范路径
- **WHEN** 请求未知路径，或请求含尾斜杠、大小写差异、重复编码等非规范路径
- **THEN** 分别返回 `404/404001` 与 `400/400003`，不重定向、不补尾斜杠、不改大小写、不重复解码，也不把未知路径当 405

### Requirement: CPC-04 传输、请求头与正文边界

接口 SHALL 使用 HTTPS/JSON、`snake_case` 字段、UTC RFC3339 时间、不透明字符串 ID、JS 安全整数与额度十进制定点字符串；有 Body 的请求必带 `Content-Type: application/json`，写命令必带 `Idempotency-Key`（16–128 位 ASCII），`traceparent` 可选，`HEAD`／`204`／`304` 无正文；请求正文上限按目标契约的建议基线 64 KiB 校验，MUST NOT 用自定义 `X-Trace-ID` 代替标准传播。

#### Scenario: 合法请求与追踪接续
- **WHEN** 获权调用方以规范路径、合法 Body、`Idempotency-Key` 与 `traceparent` 提交写命令
- **THEN** 请求被正常受理，`X-Request-ID` 由可信入口分配并回传，追踪上下文接续到下游适配器，结构化日志关联 `request_id`／`trace_id`／`span_id`

#### Scenario: 非法传输或诊断头
- **WHEN** 请求携带自定义 `X-Trace-ID` 代替 `traceparent`、非 JSON 正文、超过 64 KiB 或缺少 `Content-Type`
- **THEN** 按 `400001`／`400003`／`400002` 拒绝，不进入用例编排、不把诊断头用于授权或身份传播

### Requirement: CPC-05 版本口径与候选隔离

宿主 SHALL 区分[正式版 V1.0.10](<../../../../../dashu-document/03-接口协议/01-平台权威契约/大树控制面 API 协议-正式版-V1.0.10.md>)（现行开发与验收基准）、目标 OpenAPI `1.0.10-review`、[交接契约联合评审稿](<../../../../../dashu-document/03-接口协议/01-平台权威契约/大树控制面 API 交接契约修订（联合评审稿）.md>)（待联合评审、未冻结）、Web 目标与 W3 候选；状态字段以 `x-implementation-status` 为准。评审稿的新增证据字段、确认头、D1–D5 联签项与申请及办理精简候选 MUST NOT 进入现行必填字段、状态枚举或生产 SDK。

#### Scenario: 请求未冻结候选字段
- **WHEN** 请求使用 `X-Delegation-Expired-At`／`X-Ticket-Expired-At`、`entry_confirmation`／`recovery_confirmation` 或 `requestAccess` 确认头
- **THEN** 按 `400003` 或未知路径 `404001` 拒绝，不启用候选分支、不把候选当已完成能力，J1–J4 仍为待签

#### Scenario: 用编号或措辞推定契约状态
- **WHEN** 调用方以正式版编号 `77A`／`98A`、生成协议重编号，或文档措辞 `x-contract-status` 主张某操作已冻结
- **THEN** 统一按 `operationId`＋方法＋路径解析目标 OpenAPI 的 `x-implementation-status`，不因编号或措辞差异放行候选或改写正式目录

### Requirement: CPC-06 路径命名与 v1 过渡收敛

公开路由 SHALL 使用 `/api/v{major}`、名词资源加 HTTP 方法表达操作、静态段小写英文短横线、路径与查询参数 `snake_case`、集合复数、嵌套默认不超两级且无尾斜杠；内部路由另用 `/internal/v{major}` 且必须鉴权。发布前草案 `/api/v1` 仅为本机联调过渡，MUST NOT 保留别名、双轨映射或据其生成兼容基线；网关与控制面按同一规范路径判定。

#### Scenario: 旧 v1 过渡路径被请求
- **WHEN** 本机联调消费方请求任一 `/api/v1/...` 路径或依赖 `add()` 的 v1→v2 自动映射
- **THEN** 按 `404/404001` 拒绝且不重定向到 `/api/v2`，不新增 v1 功能，正式目录只含 `/api/v2`

#### Scenario: 非规范路径判定
- **WHEN** 同一请求经网关与控制面分别判定，路径含尾斜杠、大小写差异或额外静态段
- **THEN** 两处一致返回 `400/400003`，不出现网关放行而 BFF 拒绝或相反的分歧

### Requirement: CPC-07 按状态定义的契约与可复验门禁

目标 OpenAPI SHALL 按 HTTP 状态定义响应并要求三字段信封，以 `x-method-not-allowed` 与 `x-path-policy` 登记路由层例外；契约测试示例只用于静态核对，不代表现有 Mock 或真实领域已实现。运行时目录、生成端口与示例 MUST 由 `generate_control_protocol.py`／`generate_target_runtime.py --check` 的同源模型复验，手写路由表不得与生成目录漂移。

#### Scenario: 生成产物一致性复核
- **WHEN** 执行 `generate_control_protocol.py --check --check-published` 与 `generate_target_runtime.py --check` 后核对 `contract_gen.json`／`ports_gen.go`
- **THEN** 121 项操作、路径、operationId、分组与错误集合一致且 0 次契约文件改写，漂移被精确登记为阻塞

#### Scenario: 405 带正文或示例冒充实现
- **WHEN** 契约测试发现 405 返回正文与数字业务码，或把 `1.0.10-review` 示例当作已发布服务的验收证据
- **THEN** 判为协议层约束违反并拒绝合入，示例只登记为契约测试输入，不宣称下游实现完备或生产放行
