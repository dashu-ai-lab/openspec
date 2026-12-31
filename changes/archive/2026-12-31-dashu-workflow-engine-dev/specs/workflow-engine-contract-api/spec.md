# Spec Delta

## Purpose

规定工作流引擎宿主九项正式契约的路由目录、统一信封、可信身份、幂等与强校验、读侧语义及依赖失败关闭口径，使逐操作行为可机器校验且可复验，同时不让静态校验或代码交付提级任何责任域门禁。

## ADDED Requirements

### Requirement: WECA-01 九项正式契约目录与候选隔离

宿主 SHALL 仅注册 API 正式版 §2.1–§2.9 的九项操作（`startWorkflowRun`／`getWorkflowRun`／`listWorkflowRunEvents`／`listWorkflowNodeExecutions`／`cancelWorkflowRun`／`resumeWorkflowRun`／`getWorkflowRunOperation`／`listWorkflowNodeCapabilities`／`verifyWorkflowNodeProof`）；§2.10–§2.12、`§2A`、W2/W3 与 `W1-J01` 等候选 MUST 默认关闭且不新增现行 Engine 路由，未知路由返回 `404001`；`/healthz`／`/readyz` 为宿主级只读探针，位于 `/internal/v1` 契约目录之外、不带 `operationId`、不计入九项目录且不作为依赖就绪或放行证明。

#### Scenario: 正式目录静态核对
- **WHEN** 对宿主路由目录与 `openapi.workflow-engine.target.v1.yaml` 做静态核对
- **THEN** 恰好九项 `(method, path, operationId)` 与正式版一致，且不含派发回执查证、能力批查、DEBUG `scope` 或内部对账写入口

#### Scenario: 候选注册尝试
- **WHEN** 装配试图注册 §2.10 原事实查证或 W3 活动运行消费等待决定入口
- **THEN** 默认关闭断言失败并拒绝注册，不生成生产客户端、不扩大 §2.6 WAITING 专用契约

### Requirement: WECA-02 统一信封与六位错误码

所有普通响应 SHALL 使用 `code:int`／`message:string`／`data:object|null` 三字段，成功 `code:0` 且 `message` 为 `success`；HTTP 错误 MUST 同时带已登记六位整数错误码与错误描述、`data:null`，并满足 `floor(code/1000)==实际 HTTP 状态`。已受理运行的异步失败 MUST 仍可由 `200` 查到，经 `failure_code` 与安全描述登记，不改写查询 HTTP 状态；`405` 方法不匹配为唯一例外，无正文并带 `Allow` 与公共头，不套三字段信封。

#### Scenario: 带码错误响应
- **WHEN** 请求缺少必填的 `Idempotency-Key`
- **THEN** 返回 `400001` 及对应错误描述、`data:null`，不返回裸 JSON、纯文本或缺少 `message` 的报文

#### Scenario: 异步失败仍可查询
- **WHEN** 运行因已确认的安全分类失败而写入 `RUN_STATE` 终态事件
- **THEN** `getWorkflowRun` 以 `200` 返回该状态与 `failure_code`，不使用 `408002/408003` 作为同步 HTTP 错误码

### Requirement: WECA-03 可信身份与公共头

宿主 SHALL 以 `workloadBearer` 校验工作负载、受众与动作，不信任未验证身份头；所有响应 MUST 带 `X-Request-ID` 与 `Cache-Control: no-store`，`401` 带 `WWW-Authenticate`，`405` 无正文并带 `Allow`，有 Body 的 POST 要求 `Content-Type: application/json`；`traceparent`／`tracestate` 不合法时按规范重建，不进入幂等摘要。

#### Scenario: 无效追踪上下文
- **WHEN** 请求携带不合法 `traceparent` 且省略 `X-Request-ID`
- **THEN** 重建追踪上下文、生成 `X-Request-ID` 并同名回传，身份仍按 `Authorization` 在线验证

#### Scenario: 未验证身份头
- **WHEN** 调用方仅携带自报的租户或工作负载引用头而无有效 `Bearer` 凭据
- **THEN** 返回 `401001/401002` 与 `WWW-Authenticate`，不据该头建立作用域或执行读权

### Requirement: WECA-04 幂等键与规范化请求摘要

Start／Cancel／Resume MUST 要求非空 `Idempotency-Key`；键域 SHALL 为租户＋环境＋稳定服务调用方＋操作类型＋原键，规范化摘要绑定路径、目标、输入、版本与纪元条件且不含可刷新的认证头、追踪头或服务器派生的 `run_id`；稳定服务调用方 MUST 取在线身份权威返回的已验证工作负载标识，租户／环境由组合根配置注入，取消与恢复从已保存运行事实重建同一键域。同键同参返回原回执、同键异参返回 `409002`；Start 另按 `(tenant, environment, task_id, attempt_id)` 唯一，同尝试换键返回 `409001` 且不登记别名。

#### Scenario: 同键异参
- **WHEN** 同一 `Idempotency-Key` 重放 `startWorkflowRun` 但 `version_id` 不同
- **THEN** 返回 `409002` 并记录原键冲突，不新建运行、不覆盖原回执

#### Scenario: 同尝试换键
- **WHEN** 相同 `task_id`／`attempt_id` 用另一 `Idempotency-Key` 再次派发
- **THEN** 返回 `409001`，不登记键别名、不返回原回执、不发起第二次受理

### Requirement: WECA-05 严格解码与载荷／分页上限

宿主 SHALL 严格解码并校验 UUID、`sha256:`＋64 位小写十六进制摘要、UTC RFC 3339 时间、十进制字符串 `execution_epoch`／`event_seq`、`Ref` 与命令键 1–128 字符 `[A-Za-z0-9_.:-]`；`workflow_id`／`version_id`／`run_id`／`operation_id` 的 `uuid` 形态 MUST 接线到 `ValidateUUID`；有 Body 命令上限 32 KiB、分页默认 50／最大 100、游标不超过 384 字符。省略可选引用与显式空值 MUST 区分，后者拒绝；`UNAVAILABLE` 只允许作为 `events_cursor` 占位，不得作为分页令牌。

#### Scenario: 超长报文
- **WHEN** POST 正文超过 32 KiB 或 `limit` 超过 100
- **THEN** 返回 `400001/400002` 与错误描述，不截断解析、不宽松解码、不回落默认值

#### Scenario: 占位符误用为游标
- **WHEN** 事件列表请求以 `UNAVAILABLE` 作为 `cursor` 传输
- **THEN** 以已登记请求错误拒绝，不签发可用游标、不返回假空页

### Requirement: WECA-06 运行与事件读侧契约

`getWorkflowRun` SHALL 在同一一致性视图给出状态与 `events_cursor`，无查看资格的结果或检查点引用返回 `null` 而不隐藏状态；`listWorkflowRunEvents` MUST 按 `event_seq` 升序、`cursor` 为排他起点，返回 `next_cursor` 与始终可用的 `resume_cursor`，游标绑定运行／读取身份／可见范围；`listWorkflowNodeExecutions` 按不可变 `(created_at, node_execution_id)` 稳定分页。越过事件保留边界返回 `409001` 并回读 §2.2 恢复；确空事件页 MUST 正常返回 `resume_cursor`，不得把空页或未知合成为边界冲突。

#### Scenario: 事件游标越过保留边界
- **WHEN** 事件读取使用的游标已越过保留边界
- **THEN** 返回 `409001`，由 §2.2 的 `events_cursor` 重建基线，不保证补回旧事件、不把未知当确空

#### Scenario: 运行中状态更新
- **WHEN** 分页读取节点执行期间某节点状态由 `RUNNING` 变为 `SUCCEEDED`
- **THEN** 后续页排序不重新洗牌、不重复或跳过条目，且无节点读权时整条隐藏

### Requirement: WECA-07 依赖失败关闭与错误分级

任何身份、授权、存储或其他必要权威未确认、超时或不可核验时，宿主 SHALL 返回 `503001/503002/503003/503004` 中对应已登记依赖错误并同时给出错误描述；MUST NOT 兜底假数据、返回假空页、把依赖故障伪装成 `403001` 拒绝、沿用旧正向缓存出许可、把未知副作用合成 `FAILED`／`CANCELLED` 或据此推进终态与结算。

#### Scenario: 身份权威不可用
- **WHEN** `verifyWorkflowNodeProof` 期间身份与授权权威超时
- **THEN** 返回 `503002` 及错误描述，不返回正向证明、不从历史缓存签发证明

#### Scenario: 能力目录权威未知
- **WHEN** 节点能力注册表无法读取权威事实但存在旧正向缓存
- **THEN** 返回依赖错误而非 `AVAILABLE` 假空目录，不承诺资源调用资格

### Requirement: WECA-08 命令回执与原操作查证

Start／Cancel／Resume 成功 MUST 返回 `202 data=CommandReceipt` 并以 `Location` 指向 `getWorkflowRunOperation`，`202` 仅表示命令已持久受理、不代表运行终态；取消在纪元匹配且已 `CANCELLING/CANCELLED` 时返回 `200 NOOP` 并记录回执；`resumeWorkflowRun` 仅限安全 `WAITING`；网关 `504001` 或响应丢失不构成未执行证明，须按原键或已有 `Location` 查证。

#### Scenario: 受理响应丢失
- **WHEN** `startWorkflowRun` 的 `202` 应答在传输中丢失
- **THEN** 调用方以原键重放取回同一 `operation_id` 与 `run_id`，不产生第二个运行、不重复派发节点

#### Scenario: 恢复扩大契约
- **WHEN** 对 `RECOVERY_REQUIRED` 的运行调用 `resumeWorkflowRun`
- **THEN** 返回 `409001`，不新分配执行纪元、不补写运行事实、不以单节点强制重跑代替查证
