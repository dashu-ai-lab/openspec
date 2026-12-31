# Spec Delta

## Purpose

规定工作流定义服务宿主内部 HTTP v1 的 32 项逐操作契约目录、统一信封与公共线规，使方法、路径、操作标识、幂等键域、强标签与候选开关可被机器校验，且不把设计定稿或目标 OpenAPI 误当作已接线、已联调或已放行。

## ADDED Requirements

### Requirement: WDCA-01 32 项逐操作目录与状态标注

宿主 SHALL 按 API 主分册 §0 与 `openapi.workflow-definition.target.v1.yaml` 为 32 项内部操作建立 `(method, path, operationId, 设计评审, 目标联调, 候选开关)` 目录，区分 W1 基线 11 项与定版增量 21 项；目标联调状态 MUST 保持「待验收」或「首期不适用」，不得由 OpenAPI 生成成功、静态校验或既有草稿适配推定通过。

#### Scenario: 目标增量未被装配
- **WHEN** 装配检查读取目录并发现 21 项目标增量中的操作缺少完整窄端口、授权链或联调证据
- **THEN** 该操作标注「待验收、未接线」，不注册为可用生产路由，也不生成目标客户端

#### Scenario: 公开目录推导内部状态
- **WHEN** 控制面 §42A 的 11 项 W1 公开操作与现有三项受管适配被用来推断内部 32 项状态
- **THEN** 内部状态仍以主分册 §0 为准，不因公开目录或适配配置改为「通过」

### Requirement: WDCA-02 首期禁用入口不注册、不授权

`deprecateWorkflowComponentVersion` SHALL 仅作为后续目标契约保留，`x-workflow-first-phase-enabled: false` 的候选开关默认关闭；首期 MUST NOT 注册路由、授予专用维护身份调用权或留下旧路径、脚本、直写旁路，且不影响目录读取、新版本登记、正常封存与历史精确读取。

#### Scenario: 在线下架请求
- **WHEN** 以专用维护身份调用 `POST /internal/v1/workflow-components/{type}/versions/{node_version}/deprecations`
- **THEN** 入口不注册、不授权、返回未注册路径错误，目录修订与既有版本状态均不变

#### Scenario: 旧写入口旁路尝试
- **WHEN** 通过旧脚本、历史路径或直接写目录库试图标记 `DEPRECATED`
- **THEN** 被角色围栏与静态断言拒绝并登记为冲突，不产生目录变更或当前指针清除

### Requirement: WDCA-03 三字段信封与带码错误

宿主 SHALL 返回顶层恰为 `code`（整数，成功 `0`）／`message`（字符串，成功 `success`）／`data`（对象或 `null`）的 JSON 信封；异常返回 MUST 同时带已登记六位数字错误码与可安全展示的错误描述，同步错误满足 `floor(code/1000)==实际 HTTP 状态码`，层间 `error` 不得为不带码的裸错误并由传输层猜码。

#### Scenario: 授权权威不可用
- **WHEN** 设计态在线判权权威不可用而非身份有效但动作无权
- **THEN** 返回 `503/503002` 与错误描述并失败关闭，不返回 `403001`，不返回成功空列表或旧回执

#### Scenario: 条件头缺项与格式非法
- **WHEN** 写操作缺少 `Idempotency-Key`／`If-Match`，或携带弱标签、通配符、标签列表
- **THEN** 分别返回 `400/400002` 与 `400/400003` 并带错误描述，不进入业务写入

### Requirement: WDCA-04 公共头、可信身份与追踪诊断

宿主 SHALL 按 §1 处理 `Authorization`、`X-Request-ID`、`traceparent`／`tracestate`、`Content-Type`、`Idempotency-Key`（1–256 字符）与 `If-Match`（双引号强标签 3–160 字符）；`401` 必带 `WWW-Authenticate`，所有读写默认 `Cache-Control: no-store`，`tenant_id`、`environment_ref` 由受信上下文决定，MUST NOT 采信请求体身份字段或代理转来的裸身份头。

#### Scenario: 自报身份与伪造请求号
- **WHEN** 请求体携带 `tenant_id` 或携带 `X-Request-ID: untrusted`、无效 `traceparent`
- **THEN** 使用服务端已验证作用域，按规范新建或重建请求号与追踪上下文，不据此扩大授权范围

#### Scenario: Bearer 挑战
- **WHEN** 内部接口因凭据缺失或无效返回 `401/401001`／`401002`
- **THEN** 必带 `WWW-Authenticate`，缺凭据用 `Bearer`、确认无效或过期可用 `Bearer error="invalid_token"`

### Requirement: WDCA-05 幂等键域、原键查证与标签顺序

写操作 SHALL 按租户、环境、稳定业务调用方（员工代办取原员工稳定主体与代理服务稳定主体组合）和操作类型分域，并以规范化请求摘要覆盖目标路径、条件与正文；顺序 MUST 为先当前验权、再原键核对、最后判断新写入的当前强 ETag，同键同参返回原状态、正文及业务响应头，同键异参返回 `409/409002`。

#### Scenario: 不同员工同键
- **WHEN** 不同员工在同一租户、环境、代理服务下用同一键与同一参数提交写操作
- **THEN** 两者键域隔离并各自在线判权，不共享回执或异参冲突记录

#### Scenario: 提交结果未知
- **WHEN** 封存或发布提交超时、返回 `503` 或无响应
- **THEN** 按原键原参查证并返回原回执或正式依赖错误，不换键重做、不重复推进修订、不伪造成功

### Requirement: WDCA-06 强标签绑定与严格解码

宿主 SHALL 拒绝未知字段、重复键、非规范 UUID、显式 `null` 的写入字段、未列出的查询参数与弱标签；强 ETag MUST 绑定服务端确定的资源类型、对象 ID 和当前修订，保存／封存／迁入／工作流归档用草稿标签，空间与成员变更用空间标签，不跨类型或对象 ID 复用，格式正确但不匹配才返回 `412/412001`。

#### Scenario: 标签跨对象复用
- **WHEN** 用某工作流的草稿强标签提交另一工作流的封存，或用空间标签提交成员变更以外的草稿写入
- **THEN** 返回 `412/412001` 并保留本地改动，不静默覆盖新修订

#### Scenario: 旧键授权重放
- **WHEN** 原键重放时当前标签已被他人推进
- **THEN** 先验权再返回原回执，不因标签推进改写为 `412001`，也不回放他人回执

### Requirement: WDCA-07 分档上限、游标与结果未知

宿主 SHALL 按 `DEF-TEST-01` 建议档（10,000 ms 总截止、65,536 字节 JSON 载荷、600 秒游标、7 天幂等保留）提供可复验的边界校验，且以更小专用上限优先；`limit` 默认 50、上限 100，`cursor` 不透明并绑定筛选、排序、授权范围及目录／成员修订，MUST NOT 截断草稿、返回截断清单或以未知结果写成功。

#### Scenario: 载荷临界值
- **WHEN** 保存草稿正文分别为 65,536 与 65,537 字节
- **THEN** 前者按契约受理或给出业务结论、后者以 `400/400003` 拒绝，非法 JSON 用 `400001`，不截断或压缩降级

#### Scenario: 游标失配与目录漂移
- **WHEN** 游标过期、被篡改、跨主体使用或组件目录／空间修订发生漂移
- **THEN** 返回 `400/400003` 并要求从第一页重读，依赖未知不返回空页，末页 `next_cursor:null`

### Requirement: WDCA-08 目标线规与 W1 兼容分离

宿主 SHALL 以 API 主分册正式版为唯一字段与报文正文基准；新增操作默认只接受 BFF 原员工委托，目录登记只接受专用平台维护身份，Engine 精确读组件只接受用途受限凭据，调试投影只接受任务中心专用身份，且公开 W1 `/api/v2` 与既有三项受管适配保持不变。

#### Scenario: 受众混用
- **WHEN** 普通 BFF 凭据调用目录登记，或 Engine 凭据请求目录枚举与员工可用性
- **THEN** 返回 `403/403001` 或 `404/404001`，不按凭据自报扩展动作范围

#### Scenario: 历史回执替目标入口
- **WHEN** 旧 W3 两字段回执或历史 `workflow-node-capabilities` 响应被提交给目标增量入口
- **THEN** 拒绝并保留旧契约仅作迁移对照，不原地改形、不补造字段、不合成成功状态
