# Spec Delta

## Purpose

规定身份认证服务对桌面、内部服务、浏览器与厂商回调的完整逐操作契约目录及公共线规，使方法、路径、操作标识、头、信封与错误码可被机器校验，且目标契约与试点线规不互相污染。

## ADDED Requirements

### Requirement: IDCA-01 逐操作契约目录与状态标注

身份服务 SHALL 为 API 协议 V1 逐接口定义索引与 10 个 OpenAPI 评审稿覆盖的每个 `(method, path, operationId)` 建立目录，并按方法、路径和契约分支标注「P0-BG 已通过设计审核」「仅试点基线」「待独立审核」「候选默认关闭」；未通过设计审核或候选分支 MUST NOT 注册为生产路由。

#### Scenario: 同路径不同分支
- **WHEN** `/internal/v1/identity/gateway-token-exchanges` 收到 WORKER/TASK 兑换请求与 WORKFLOW 分支请求
- **THEN** 仅 WORKER/TASK 分支按已通过线规受理，WORKFLOW 分支保持候选默认关闭，不共享审核结论

#### Scenario: 候选路径上架
- **WHEN** 装配配置试图注册 `/api/v1/identity/web/*` 或 `/internal/v1/identity/worker-claim-admissions`
- **THEN** 目录标注其为候选默认关闭、不注册路由、不生成生产客户端，并登记状态与责任域

### Requirement: IDCA-02 三字段信封与六位错误码

除协议例外外，身份服务 SHALL 返回顶层恰为 `code`（整数，成功 `0`）／`message`（字符串，成功 `success`）／`data`（对象或 `null`）的 JSON 信封；异常返回 MUST 同时带已登记六位数字错误码与可安全展示的错误描述，且同步错误满足 `floor(code/1000)==实际 HTTP 状态码`。

#### Scenario: 授权依赖不可用
- **WHEN** 敏感操作的身份或授权权威不可用而非身份有效但权限不足
- **THEN** 返回 `503/503002` 与错误描述并失败关闭，不返回 `403001`、不返回成功空列表

#### Scenario: 405 协议层例外
- **WHEN** 请求命中已登记路径但方法未声明
- **THEN** 返回无正文 `405` 且带 `Allow`、`X-Request-ID`、`Cache-Control: no-store`，不套三字段信封、不新增错误码

### Requirement: IDCA-03 公共头、追踪与诊断字段

身份服务 SHALL 按 §0 的 T/J/B/K/P/M 代号处理 `traceparent`／`tracestate`、`Content-Type`、`Authorization`、`Idempotency-Key`、`DPoP` 与 mTLS 服务身份；每次入口请求分配唯一 `X-Request-ID` 并统一返回 `Cache-Control: no-store`，追踪元数据 MUST NOT 用于身份、授权、额度或幂等判定。

#### Scenario: 不可信追踪头与请求号
- **WHEN** 入站携带伪造 `X-Request-ID: untrusted` 与不可信 `traceparent`
- **THEN** 服务新建请求号并回传，重建或忽略不可信追踪上下文，且不按其授权

#### Scenario: Bearer 401 挑战
- **WHEN** 对外 Bearer 接口因凭据缺失或无效返回 `401`
- **THEN** 必带 `WWW-Authenticate`，凭据缺失为 `Bearer`、确认无效或过期为 `Bearer error="invalid_token"`

### Requirement: IDCA-04 严格解码、路径策略与载荷上限

身份服务 SHALL 拒绝对路径大小写不符、尾斜杠、`EscapedPath` 与 `Path` 不一致、未知请求字段、重复键、非规范 `id` 与含 `null` 的可选字段；按类别执行 64 KiB JSON、8192 字节 TaskBFF／来源登记、4 KiB INPUT_READ 与公开 10 秒／内部 3 秒／网关审核 300 ms 的预算上限。

#### Scenario: 路径重写尝试
- **WHEN** 请求以尾斜杠、大小写变体或重复编码试图命中另一资源
- **THEN** 返回 `404/404001` 而非重写、重定向或二次解码，且不触发业务写入

#### Scenario: 超长报文
- **WHEN** `issueTaskBFFCredentials` 请求超过 8192 字节或 INPUT_READ 核验请求超过 4 KiB
- **THEN** 拒绝并返回 `400/400001` 与错误描述，不截断降级、不记录秘密原文

### Requirement: IDCA-05 幂等键域与原键查证

适用写操作 SHALL 强制 `[A-Za-z0-9_-]{16,128}` 的 `Idempotency-Key`，其作用域绑定租户、环境、可信调用方、操作与规范化业务参数摘要；重复先验权，同键同参返回原回执、同键异参返回 `409002`，写结果未知 MUST 按原键原操作查证而不换键重做。

#### Scenario: 同键异参
- **WHEN** 同一租户、环境、调用方与操作下用同一幂等键提交不同请求摘要
- **THEN** 返回 `409/409002`，不执行第二笔，也不说明首笔是否生效

#### Scenario: 提交结果未知
- **WHEN** 撤权或委托写入超时、`503` 或无响应
- **THEN** 服务保留原键短窗查证并返回原回执或正式依赖错误，不换键重做、不伪造成功

### Requirement: IDCA-06 目标与试点线规不兼容降级

身份服务 SHALL 以正式 API 分册的目标线规为唯一装配依据，挂载目标操作时 MUST NOT 接受缺少 `action` 的旧报文、单字段 `data:{task_id}` 来源回执或以 `409001` 代替 `412001` 的版本前置条件判定；不宽松解码、不补造字段、不为旧草案保留别名或双轨。

#### Scenario: 旧报文打目标入口
- **WHEN** `verifyTaskBFFCredentials` 目标分支收到不含 `action=BACKGROUND_TASK_SUBMIT` 的试点报文
- **THEN** 拒绝并返回 `400/400002` 与错误描述，不回落旧适配器、不伪造身份投影

#### Scenario: 版本前置条件不匹配
- **WHEN** `putAuthPolicy` 或 `updateInternalAccount` 的 `expected_revision` 与当前强版本不一致
- **THEN** 返回 `412/412001`，不写成 `409001` 的业务状态冲突，也不静默覆盖新版本

### Requirement: IDCA-07 服务身份、受众与证明分离

身份服务 SHALL 以 TLS 1.3 mTLS 证书固定值映射登记服务及授权范围，证书身份不得由反代普通 Header 自报；`DPoP` 只证明请求持有绑定密钥，不能证明设备已入管，`delegation_ref` 只是定位引用而非授权凭据，受众由服务端按已登记边界解析。

#### Scenario: 普通 Header 自报服务身份
- **WHEN** 内部核验请求携带 `X-Service-Identity` 但无通过验证的 TLS 客户端证书链
- **THEN** 返回 `403/403001` 或 `503/503002`，不据 Header 授予该服务的写/登记动作

#### Scenario: 受众自报
- **WHEN** 兑换请求携带的 `audience` 与原委托实际受众或服务端登记受众不一致
- **THEN** 拒绝兑换并返回 `403/403001`，不以客户端断言扩大受众或目标范围

### Requirement: IDCA-08 层间 error 必带已登记错误码

各层（`cmd`、`internal/identity`、`internal/pgstore`、`internal/provider`）返回 `error` 时 SHALL 使用既有 `internal/platform/specconst` 包的带码错误类型，携带已登记六位码、可安全展示描述与 `Unwrap()` 原因链；MUST NOT 返回裸 `errors.New`／`fmt.Errorf` 后由传输层猜码，也不得自造新错误框架或未登记编号。

#### Scenario: 裸错误跨层上抛
- **WHEN** 仓储、适配器或应用用例返回不带已登记码的裸 `error` 给上层
- **THEN** 静态检查与架构断言失败，且传输层不得从文案猜测错误码或改写为成功空回执

#### Scenario: 上游原因需要收敛
- **WHEN** 跨层包装上游错误或遇到未登记编号
- **THEN** 用该包的 `Wrap`／`Fail` 等价能力沿用已有码与描述、保留原因链，未知编号收敛为已登记码（如 `500002`），不自行占用编号

#### Scenario: 带码错误映射为响应
- **WHEN** 传输层收到带码错误需生成异常返回
- **THEN** 用 `CodeOf`／`Status` 等价能力取码、描述与同步状态，信封同时带错误码与错误描述，原因链只用于诊断不出现在响应正文
