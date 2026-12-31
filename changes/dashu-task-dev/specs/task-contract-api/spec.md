# Spec Delta

## Purpose

规定任务中心单一私有 HTTP 宿主的逐操作目录、信封与错误语义、可信身份与受众、幂等键、严格解码、依赖失败关闭和候选默认关闭边界，使 74 项宿主目录的设计定稿不被写成路由已挂载或协议已冻结。

## ADDED Requirements

### Requirement: TKCA-01 单一私有监听与逐操作目录

任务中心 SHALL 只暴露一个私有业务 HTTP 监听，并以 `(method, path, operationId, 契约状态, 候选开关)` 目录覆盖主分册 §2 的 74 项宿主操作、58 项基础档机器覆盖与仓内 7 份 openapi 机器稿及控制面交接稿共 8 个静态检查坐标；目录登记、静态一致性、实际装配与协议冻结 MUST 分层标注，不为模块配置独立地址。

#### Scenario: 目录通过被当作已启用
- **WHEN** `check_task_api.py` 给出 74/74 目录对应或 58/58 机器覆盖的静态一致性结论
- **THEN** 只标注目录与投影通过，不注册候选路由、不宣称私有协议冻结、路由接线或现场验收通过

#### Scenario: 为模块新增独立监听
- **WHEN** 计划调度、Worker 领取或调试输入被要求各自配置环回地址、独立注册或生成第二套连接地址
- **THEN** 按主分册 §1 拒绝并统一到同宿主监听，计划调度经进程内受理端口调用协调模块，不访问自身 HTTP

### Requirement: TKCA-02 三字段信封、六位错误码与公共头

宿主成功与异常 SHALL 使用平台 `code`/`message`/`data` 三字段信封、真实 HTTP 状态与已登记六位错误码，同步错误满足 `floor(code/1000)==HTTP`；每入口唯一 `X-Request-ID`、`Cache-Control: no-store`、401 的 `WWW-Authenticate`、405 的 `Allow` 与 201/202 的 `Location` MUST 按公共约定返回，异常 MUST 同时带错误码与可安全展示的错误描述，202 MUST NOT 表示执行成功或审批通过。

#### Scenario: 异常被降级为裸状态或明文
- **WHEN** 领域返回错误而传输层试图用 `http.Error`、纯文本、自行编号的码值或只有码值没有描述的正文应答
- **THEN** 按已登记六位码与可安全展示描述映射为三字段信封，原因链不进响应正文，不得从文案猜码

#### Scenario: 202 受理回执被当作执行完成
- **WHEN** `startTask` 返回 `202 TaskAccepted` 且 `Location` 指向 `operation_id`
- **THEN** 只表示持久受理，返回权威查询入口，不写成 `SUCCEEDED`、不把 `operation_id` 当 `task_id`

### Requirement: TKCA-03 可信身份、宿主受众与动作分域

租户、环境、主体与泳道 SHALL 取自已验真的可信身份；宿主受众与领域动作 MUST 同时核验，BFF 代员工、运行方凭窄工作负载受众，本机与 Worker 领取互不共用；`CONFIRM` 与 `EXECUTE`、`DEBUG` 与 `RELEASE` 按各自受众分域，客户端请求头或报文自报的身份字段 MUST NOT 成为授权事实。

#### Scenario: 请求自报身份或受众
- **WHEN** 请求携带自报的租户、员工、设备、泳道、受众或 `action` 旧报文而缺少可信身份链
- **THEN** 拒绝并返回已登记依赖错误，不按请求形状放宽判权、不把单字段来源回执当作权威事实

#### Scenario: 不同分支共用凭据
- **WHEN** 本机领取凭据被用于 Worker 主动领取，或 DEBUG 受众被用于 RELEASE 输入读取
- **THEN** 按受众与动作边界拒绝，不因路径相同而跨档回落或补造字段

### Requirement: TKCA-04 幂等键域与原键查证

写命令 SHALL 按「租户＋环境＋稳定服务调用方＋操作＋原键」形成幂等键域并绑定规范化请求摘要；同键同参 MUST 返回原回执，同键异参返回 `409002`，提交、准备、启动、续办或领取结果未知 MUST 沿原对象或原键查证，窗口未知或届满保持未决，不换键重建。

#### Scenario: 提交回执丢失后重启
- **WHEN** `startTask` 应答超时或受理关系未确认
- **THEN** 先查原 `operation_id`，无可查证对象时仅在可信窗口内按原键与原报文查证，不新建第二个根任务

#### Scenario: 原键被换用
- **WHEN** 领取、取消或续办调用以新幂等键重放同一业务意图，或同键改用不同规范化参数
- **THEN** 前者不重复占位或派发，后者返回 `409002` 并保留原回执，不盲重放写命令

### Requirement: TKCA-05 严格解码、载荷与序号边界

宿主 SHALL 严格解码并按附件字段、源字段、枚举、条件头与载荷/分页上限校验；`TaskEvent.sequence` 从 `1` 起、`after_sequence=0` 与空快照 `snapshot_sequence=0` 合法，`409001` MUST 从任务快照水位续读；运行配置三处资源选集按 `resource_ref.id` 判重，不依赖通用 JSON Schema 执行扩展约束。

#### Scenario: 序号或游标不可续读
- **WHEN** 事件查询给出旧游标、越界 `after_sequence` 或返回 `409001`
- **THEN** 按权威快照水位有界续读或明确拒绝，不伪造空事件页、不重复推进任务快照

#### Scenario: 共享资源重复引用
- **WHEN** 运行配置资源选集出现同一 `resource_ref.id` 的重复条目或未知字段、重复键
- **THEN** 按业务语义去重约束或严格解码拒绝，不把 `x-unique-resource-id` 当作已由 Schema 校验通过

### Requirement: TKCA-06 依赖失败关闭与错误分级

任何外部权威未确认、超时、撤权或不可核验时 SHALL 返回带已登记错误码与错误描述的依赖错误；MUST NOT 兜底假数据、返回假空页、把依赖故障伪装成队列确空、把未知计数返回为零或据此推进终态、释放执行位与结算计量。

#### Scenario: 存储或授权依赖故障
- **WHEN** 后台派发时授权或存储依赖不可用
- **THEN** 关闭派发并返回依赖错误，不当普通跳过、不伪装成无候选或无可用容量

#### Scenario: 待办计数权威不可读
- **WHEN** `getTodoCount` 的办理资格或待办权威不可核验
- **THEN** 返回依赖异常，不与列表同源地把未知显示为零，不生成第二份审批决定

### Requirement: TKCA-07 候选默认关闭与门禁不登记

25 项权限动作、A01–A14 联合评审入口、A08-R 跨宿主 HTTP 适配、`P0_BG_TARGET_V1` 五项、`recordScheduleEvent`／`startIndexRun` 延期项、`checkTaskQuota`／`listTaskSourceMaterials`／`getArtifactAcceptanceDecision` 未冻结项 SHALL 保持未登记、不挂载、不注册、默认关闭；11 组门禁保持 `GATE_PENDING`，移交不等于解除或启用。

#### Scenario: 候选被要求挂载
- **WHEN** 配置或代码试图注册 `scheduled-task-acceptances` 的跨宿主适配、EVENT 候选或额度预检路由
- **THEN** 装配忽略该候选、不生成生产客户端，台账不提级且断言测试通过

#### Scenario: 权限动作登记单缺失
- **WHEN** A10 八阶段或计划 8 项请求正向证据或派发，但动作仍为 `JOINT_REGISTRATION_REQUIRED`
- **THEN** 默认阻断并拒绝，不授正向证据、不返回部分输入、不以受众或 Schema 校验代替动作已登记
