# Spec Delta

## Purpose

规定桌面 PKCE 登录事务、平台会话签发与轮换、原生退出受管判定以及企业 Web 浏览器会话候选隔离的可判定行为，使一次性码、刷新族与绝对截止在并发、超时和恢复场景下保持权威一致。

## ADDED Requirements

### Requirement: IDPS-01 桌面 PKCE 登录事务与回环约束

`createLoginTransaction` SHALL 以 S256 `code_challenge`、事务绑定的上游 state/nonce 与设备公钥指纹创建事务，只接受 `http://127.0.0.1:{1024–65535}/identity/callback` 形式的 `redirect_uri`；读取授权入口只发 `302` 跳转且不消费事务，桌面 PKCE 与上游适配器 PKCE 分属两个协议跳点。

#### Scenario: 非法回环地址
- **WHEN** 请求携带域名、通配路径、片段、既有查询或端口不在 1024–65535 的 `redirect_uri`
- **THEN** 返回 `400/400003` 且不创建事务，不把 `device_key_thumbprint` 当作设备入管状态

#### Scenario: 重复读取授权入口
- **WHEN** 同一事务的 `redirectToProvider` 被重复调用
- **THEN** 仍只发跳转、不消费事务、不换码，且带 `Referrer-Policy: no-referrer`

### Requirement: IDPS-02 登录事务状态机与回调原子占有

登录事务 SHALL 按 `CREATED → CALLBACK_PROCESSING → READY → EXCHANGED` 流转，失败转 `FAILED`、超时转 `EXPIRED`；上游回调先校验事务绑定、时效与配置作用域并原子占有处理权，重复回调不得二次换码或签发，回环只传短期一次性兑换码、事务标识及本地关联值且结束即关监听。

#### Scenario: 回调重放
- **WHEN** 同一 `connection_id` 的上游回调被重复投递
- **THEN** 仅第一次占有处理权，后续不二次换码、不签发第二份会话，返回安全结果与请求号

#### Scenario: 换码结果未知
- **WHEN** 上游换码结果未知或事务已 `EXPIRED`／`FAILED`
- **THEN** 不发回环兑换码、不复用上游授权码，事务按终态处理且终态不恢复

### Requirement: IDPS-03 七字段平台会话兑换

`exchangePlatformSession` SHALL 在一次性兑换码消费与会话写入的同一事务内校验 `login_transaction_id`、`exchange_code` 与 43–128 位 RFC 7636 `code_verifier`，`200 data` 精确返回 `session_id`、`access_token`、`refresh_token`、`token_type:Bearer`、`access_expires_at`、`refresh_expires_at`、`session_expires_at` 七字段。

#### Scenario: 兑换码复用
- **WHEN** 同一 `exchange_code` 被第二次提交
- **THEN** 返回 `401001`／`409001` 的对应正式错误，不返回七字段、不新增会话

#### Scenario: 密码登录共用响应
- **WHEN** `passwordLogin` 成功
- **THEN** 返回与 `session-exchanges` 相同的七字段结构，不附加员工目录、密码状态或权限字段

### Requirement: IDPS-04 会话状态与只读查询

`getPlatformSession` SHALL 只返回 `session_id`、`status:active`、`session_expires_at` 且不返回凭证；会话按 `ACTIVE → REVOKED/EXPIRED` 流转且终态不恢复，刷新凭证仅存受管钥匙串、访问令牌尽量仅驻内存，普通设备 ID 不得作为持有证明。

#### Scenario: 已撤销会话读状态
- **WHEN** 用旧访问令牌查询已 `REVOKED` 或已 `EXPIRED` 的会话
- **THEN** 返回 `401001`／`401002`／`403001` 的对应正式错误，不回显凭证或允许状态复活

#### Scenario: 设备 ID 充当证明
- **WHEN** 请求以普通设备号替代原生密钥指纹或 DPoP 证明
- **THEN** 拒绝并失败关闭，不以设备 ID 取得续期或兑换资格

### Requirement: IDPS-05 刷新单次轮换与短窗恢复

`renewPlatformSession` SHALL 校验绑定路径会话与原生公钥的 `refresh_token`，按会话串行单次轮换、保持绝对截止不变、不要求有效访问令牌；服务端同设备、同旧令牌、同键、同请求且当前代仍有效时可在恢复窗返回原结果，已确认异常复用 MUST 撤销整个凭证族。

#### Scenario: 并发续期
- **WHEN** 同一会话并发提交两次续期
- **THEN** 条件写只允许一次轮换，另一请求返回原结果或正式状态冲突，不延长绝对截止

#### Scenario: 已确认失管
- **WHEN** 受管设备权威返回已确认失管，或状态过期且必要依赖不可用
- **THEN** 返回 `403001` 或 `503002` 且不签发凭证，不新增客户端自报设备状态字段

### Requirement: IDPS-06 原生退出与受管判定

`revokePlatformSession` SHALL 以原操作持久撤销回执确认成功，只影响该会话及其绑定委托而不撤销独立有效的工作负载授权；断链或 `503` 保留原键短窗核对，`DPoP` 不能证明设备入管，受管状态由企业设备管理或等价权威提供，状态超期或依赖不可用时 MUST NOT 放行。

#### Scenario: 本机断开
- **WHEN** 桌面本地清除钥匙串与本机状态但服务端退出未确认
- **THEN** 展示「本机已退出，服务端退出未确认」并按原键查证，不宣称平台会话已撤销

#### Scenario: 退出重放
- **WHEN** 同一会话的退出操作在短窗内被重放且原令牌真实、未超原截止
- **THEN** 仅返回原撤销时间，不恢复任何权限、不延长撤销回执有效期

### Requirement: IDPS-07 企业 Web 会话候选隔离

企业 Web §1A 候选 SHALL 保持默认关闭、不注册路由、不生成生产客户端；其设计边界为同一员工两种接入会话、Web 只接已验收企业 SSO，不复用桌面回环/设备证明/原生兑换，浏览器写操作精确校验 `Origin` 与会话绑定 CSRF，`X-Web-Context` 匹配失败对应 `409003`，`409003` 登记不等于启用。

#### Scenario: 候选路由注册尝试
- **WHEN** 装配试图注册 `GET /api/v1/identity/web/session` 或 `POST /internal/v1/identity/web/admin-delegations`
- **THEN** 路由保持未注册、候选开关默认关闭，并登记为 `GATE_PENDING`，不签发 Web 会话

#### Scenario: 上下文不匹配
- **WHEN** Web 候选分支的 `X-Web-Context` 与当前已验会话族不匹配或已失效
- **THEN** 该候选契约定义的 `409/409003` 生效且不返回新上下文或 CSRF；生产路由上根本不进入该分支
