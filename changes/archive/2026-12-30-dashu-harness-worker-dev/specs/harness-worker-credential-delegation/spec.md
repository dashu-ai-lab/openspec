# Spec Delta

## Purpose

规定工作负载短期委托、双受众独立读回、每 `run_key` 宿主模型凭据代理以及凭据与调用关联的隔离边界，保证厂商密钥与员工令牌不进入沙箱、桌面或日志。

## ADDED Requirements

### Requirement: HWCD-01 工作负载短期委托与令牌交换

Worker SHALL 按 `issueRuntimeDelegation`(ISSUE) → `initializeAttemptInvocationGate`(OPEN) → `exchangeWorkloadGatewayToken`(EXCHANGE) 取得绑定原工作负载及实际领取的短期委托，受众、有效期与围栏逐请求校验；MUST NOT 保存员工令牌、复用历史回执取得新动作权限，或以端口、源 IP、Bearer 单独作为身份。

#### Scenario: 委托过期后继续请求
- **WHEN** 短期委托已过期或受众与 `MODEL_GATEWAY`／`MCP_GATEWAY` 不匹配
- **THEN** Worker 拒绝该请求并封闭出站，不以缓存凭据续发

#### Scenario: 无委托直接出站
- **WHEN** 尚未完成 ISSUE/OPEN/EXCHANGE 即出现业务出站请求
- **THEN** Worker 阻断该出站，不回落到静态开发 token 或员工会话

### Requirement: HWCD-02 双受众独立读回

Worker SHALL 以两份独立读回凭据 `taskRecovery` 与 `runtimeRead` 分别读取 `readCurrentTaskExecutionBinding` 与 `readEffectiveRuntimeConfig`，并用独立证书与主体公钥比对确认二者不与协调证书共用；任一读回失败或越过受众隔离 MUST 停止准备。

#### Scenario: 双受众读回成功
- **WHEN** 两份凭据各自在有效期内且证书主体互不重合
- **THEN** Worker 取得任务执行绑定与 `v2` 有效运行配置并校验摘要后才进入执行

#### Scenario: 凭据或证书共用
- **WHEN** 检测到 `taskRecovery` 与 `runtimeRead` 复用同一证书或读回作用域相互串用
- **THEN** Worker 拒绝该装配并失败关闭，不以单份凭据代读两类权威事实

### Requirement: HWCD-03 每 `run_key` 宿主模型凭据代理

每个有效 `run_key` SHALL 建立独立监听与 32 字节本机访问密钥，仅在启动 Harness 子进程时设置 `DEEPSEEK_BASE_URL`／`DEEPSEEK_API_KEY` 与 `expandTemplates: true` 的 `${credential:…}` 装配；Harness 经 `POST /v1/messages`（SSE）私网 HTTPS 直连宿主代理，沙箱内 MUST NOT 要求回环转接 HTTP Server、sidecar 或额外 Model Proxy 进程。

#### Scenario: 同一宿主两个有效领取
- **WHEN** 两个 `run_key` 各自启动 Harness 子进程
- **THEN** 各自使用独立监听器与独立访问密钥，任一密钥不可用于另一 `run_key` 的代理

#### Scenario: 子进程环境注入
- **WHEN** 宿主拉起一次性入口进程
- **THEN** 仅在本次启动注入受管模型基址与凭据引用，不把厂商 API Key 发给桌面、员工或写入工作区文件

### Requirement: HWCD-04 凭据不落盘、不进日志与白名单环境

Worker SHALL 以白名单全量替换子进程环境，恢复记录与结构化日志 MUST NOT 含令牌、供应方原始响应、可执行代码、完整提示词或渲染后指令；私钥须为 0600 普通文件，凭据对象字符串化时脱敏。

#### Scenario: 崩溃恢复读取 journal
- **WHEN** Worker 从独占 journal 恢复 `EXECUTION_UNCERTAIN` 状态
- **THEN** 只读到原领取、实例、外部意图/调用关联与待核对引用，读不到令牌、提示词或原始响应

#### Scenario: 日志输出含凭据对象
- **WHEN** 结构化日志需要记录委托或网关凭据
- **THEN** 输出脱敏形式而非明文，且不改变 `request_id`/`trace_id`/`invocation_id` 诊断字段职责

### Requirement: HWCD-05 调用关联与计量边界

`invocation_id` SHALL 仅取可信 Higress 目标后台成功模型 HTTPS 响应头 `X-Dashu-Invocation-ID`；Worker MUST NOT 直写计量、伪造真实发送回执或把沙箱执行位/CPU/内存限额折算 Token、扣减模型额度或重复计费。

#### Scenario: 缺少网关调用关联
- **WHEN** 模型响应不含可信 `X-Dashu-Invocation-ID` 或网关事实未确认
- **THEN** Worker 不构造 `invocation_id`、不发送 `gateway_receipt_ref`、不宣称成果具备发送事实

#### Scenario: 沙箱资源统计
- **WHEN** 运行时给出 CPU、内存或执行位消耗
- **THEN** Worker 只用于隔离与容量证据，不生成计量上报或额度扣减

### Requirement: HWCD-06 冻结版本与受管装配可追溯

Worker SHALL 校验 `@deepseek-ai/dsh-sdk-client`／`@deepseek-ai/dsh`／`@deepseek-ai/dsh-sdk-minimal` manifest 的 name 与 `0.3.0-rc.4` 版本、私有空 runtimeDir 与受管 patch（禁用默认模型/认证/工具/重试插件）；`SSE-04` 六项协议覆盖与非流式 `model-gateway-adapter` 试点在冻结前 MUST NOT 进入 `P0-BG` 放行口径。

#### Scenario: SDK 版本漂移
- **WHEN** 任一 SDK manifest 版本不等于冻结版本或 runtimeDir 非空
- **THEN** 入口拒绝启动并返回已登记错误码与可安全展示描述，不自动生成替代配置

#### Scenario: 非流式适配器放行请求
- **WHEN** 配置试图把非流式网关适配器作为 `P0-BG` 已放行组件
- **THEN** Worker 保持其隔离试点定位并登记 `GATE_PENDING`，不写入放行证据
