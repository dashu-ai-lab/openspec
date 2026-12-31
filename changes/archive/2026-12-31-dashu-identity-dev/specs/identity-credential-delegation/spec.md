# Spec Delta

## Purpose

规定运行委托、网关短期令牌、TaskBFF 后台交办凭据与工作负载分受众的签发、兑换、核验边界，保证授权范围与有效期由权威在线裁决且凭据不进入桌面、日志或提示词。

## ADDED Requirements

### Requirement: IDCD-01 运行委托精确授权

`issueRuntimeDelegation` SHALL 以 mTLS 服务身份与 `Idempotency-Key` 受理，绑定 `execution_subject`、任务上下文、目标、`authorization_ref`、`runtime_config_ref` 与 `resource_version_ref`，响应给出 `delegation_ref`、服务端解析的 `audience`、模型恰一确切版本或 MCP 空数组、`policy_revision` 与 `expires_at`；MUST NOT 接受自报 `employee_id`、`audience` 或扩大版本范围。

#### Scenario: 自报员工或受众
- **WHEN** 委托签发请求携带客户端自报 `employee_id`／`audience` 或要求多个模型版本
- **THEN** 拒绝并返回 `400001`／`403001` 的对应正式错误，不签发委托

#### Scenario: 过期委托重放
- **WHEN** 同键重放已确知过期且调用方仍有权
- **THEN** 返回 `409/409001`，不延长原截止、不恢复终态委托

### Requirement: IDCD-02 网关凭证兑换与最早值上界

网关令牌兑换与续签 SHALL 在线核对原委托绑定及当前权限，凭证上界取委托、当前会话或租约、任务截止与配置上限的最早值；`audience` 请求字段只作一致性校验，正式网关令牌 MUST 具备发送方约束（原生 DPoP RFC 9449 或可信工作负载 mTLS 证书绑定），续签只替换凭证而不重放结果未知的模型请求。

#### Scenario: 上界取最早值
- **WHEN** 委托、领取租约、任务截止与配置上限的到期时间互不相同
- **THEN** 签发的 `expires_at` 取四者最早值且不晚于领取窗口，不以签名或 TTL 代替在线判定

#### Scenario: 降级纯 Bearer
- **WHEN** 兑换请求试图以自报设备号或无证书绑定的普通 Bearer 取得工作负载令牌
- **THEN** 拒绝兑换并返回 `403001`，不接受降级、不把 `delegation_ref` 当作授权凭据

### Requirement: IDCD-03 网关令牌时点核验

`verifyGatewayToken` SHALL 以实际网关 mTLS 证书决定 audience，按 `admission`／`pre_upstream` 两阶段对同一物理 `invocation_id` 作只读时点判定，返回 `delegation_ref`、`tenant_id`、`employee_id`（键必须有，仅获准无人归因应用可空）、`policy_revision` 及任务/项目引用；MUST NOT 缓存正向许可、写计量或两次消费原始证明。

#### Scenario: 两次核验
- **WHEN** 同一物理调用按既定报文提交 `admission` 与 `pre_upstream` 两次核验
- **THEN** 两次均以 `valid_until=checked_at` 作时点判定并关联同一 `invocation_id`，不产生额度预占或首次发送许可

#### Scenario: 正向许可缓存
- **WHEN** 依赖不可用或撤权已提交后有人试图复用先前核验成功结论
- **THEN** 返回正式依赖错误或 `403001`，不缓存、不授予可再用的准入票据

### Requirement: IDCD-04 TaskBFF 目标签发与只读验真

`issueTaskBFFCredentials` SHALL 以严格 ≤8192 字节的四字段请求（`access_token`、`audience=taskBff`、`action=BACKGROUND_TASK_SUBMIT`）签发绑定原原生会话代次、用户、租户、环境、控制面身份与动作的 `service_token`／`delegation`，期限不超过 30 秒及原凭据截止的较早者；`verifyTaskBFFCredentials` 只读验真 MUST 带 `action`、不消费凭据、不写业务状态、无幂等键、不判断任务受理资格。

#### Scenario: 只读证书尝试签发
- **WHEN** TaskBFF 只读验真证书被用于签发 BFF 凭据、登记任务来源或兑换网关令牌
- **THEN** 返回 `403001` 并失败关闭，验真成功不被当成写已接通的证明

#### Scenario: 核验失败
- **WHEN** 目标验真请求缺少 `action` 或凭据无效、过期、受众不符
- **THEN** 返回 `400002`／`401001`／`403001` 的对应正式错误，不映射成任务不存在、不回落旧会话缓存

### Requirement: IDCD-05 任务来源登记与不可变 origin_ref

`recordTaskLoginOrigin` SHALL 以 Task Authority 独立专用授权 mTLS 证书受理严格 ≤8192 字节请求，按租户、环境及稳定 `task_id` 固定提交时的认证来源，成功返回必有 `task_id` 与非空不可变 `origin_ref`；缺字段、超时、未知、失败或回执不匹配 MUST NOT 入队，`LOCAL` 不走该登记。

#### Scenario: 单字段旧回执
- **WHEN** 新 `BACKGROUND` 交办只收到 `data:{task_id}` 或 `origin_ref` 与登记事实不匹配
- **THEN** 任务中心不得受理或入队，服务返回 `400001`／`409001` 的对应正式错误

#### Scenario: 来源停用
- **WHEN** 任务来源对应的登录来源被停用或策略切换时存在未归类且仍有效的员工委托
- **THEN** 对应任务不可再签发委托并写入委托级撤权事实，策略切换被拒绝

### Requirement: IDCD-06 工作流与 Worker 工作负载分受众

身份服务 SHALL 按 `contract_profile` 与登记受众把 WORKER/TASK、WORKFLOW/TASK、INPUT_READ、DEBUG/RELEASE、目录与成果等工作负载凭据分为互不共用的受众与动作；候选 `worker.execution-read.issue`／`worker.claim-admission.issue` 与 `P0_BG_TARGET_V1` 分支、`governance:INPUT_READ → dashu-task:INPUT_READ` 迁移 MUST 默认关闭、不注册、不跨档回落。

#### Scenario: 跨受众凭据互用
- **WHEN** 用 `taskRecovery` 受众凭据读取 `runtimeRead` 事实，或以 DEBUG 档凭据请求 RELEASE 档受众
- **THEN** 拒绝并返回 `403001`，不回退旧受众、不作跨档兼容解码

#### Scenario: 目标评审档上架
- **WHEN** 配置试图在未联签时启用 `worker-claim-admissions` 或 INPUT_READ 候选受众
- **THEN** 保持 `JOINT_REVIEW_REQUIRED`／`GATE_PENDING` 状态，不注册路由、不签发只读凭据

### Requirement: IDCD-07 凭据隔离与脱敏

身份服务 SHALL 只把网关令牌、服务令牌、兑换码与证明用于可信执行边界，MUST NOT 交给 React、提示词、流程变量、普通日志或审计全文；结构化诊断日志仅以 `request_id`、`trace_id/span_id`、`login_transaction_id`、`session_id`、`delegation_ref`、`attempt_id`、`revocation_id` 关联，密钥与秘密引用由服务端管理且密钥轮换须经可验证重新绑定。

#### Scenario: 日志输出凭据对象
- **WHEN** 结构化日志需要记录委托、令牌或证明对象
- **THEN** 输出脱敏形式而非明文，且不改变诊断字段的职责划分

#### Scenario: 厂商密钥入站
- **WHEN** 客户端尝试提交应用密钥、上游地址或已解码令牌原文作为请求参数
- **THEN** 拒绝且不记录原文，适配器只提供经过验证的外部身份事实，不开业务权限、不发平台令牌
