# Spec Delta

## Purpose

规定根任务、受理操作、尝试、任务事件与工作流协调待办的生命周期契约，覆盖标识不互换、十状态状态机、受理与操作分离、取消与结果核对、一次续办与成果接纳决定，使终态只由权威证据推进。

## ADDED Requirements

### Requirement: TKCL-01 预览无副作用与受理单一事务

预览 SHALL 只写预览事实、不创建正式任务且不预占额度；受理 MUST 重新检查来源、发布、材料权限与预算，并以单一任务域事务保存根任务、尝试意图、受理操作、持久命令和审计意图；预览唯一键 MUST 阻止同一预览重复建单。

#### Scenario: 同预览重复提交
- **WHEN** 同一预览唯一键再次触发 `startTask`，或受理时材料版本、执行模式与已预览摘要不一致
- **THEN** 不创建第二个根任务、不预占额度，要求重新预览或返回原受理回执

#### Scenario: 受理复核失败
- **WHEN** 受理时来源登记、发布代次或根预算条件未获权威确认
- **THEN** 事务不落根任务与尝试，返回已登记依赖错误，不以内存 fixture 或静态角色补齐事实

### Requirement: TKCL-02 标识不互换与完整运行坐标

`tasks.id`／`attempts.id`／`operations.id`／`claims.id` SHALL 分别是 `task_id`／`attempt_id`／`operation_id`／`claim_id`，`run_id` 是工作流引擎运行标识；`epoch` 在同一根任务内区分领取代次，后台沙箱、会话、连接与工作区 MUST 按完整 `run_key=(task_id,attempt_id,claim_id,epoch)` 独立，即使 attempt 不变新领取也须新建运行实例。

#### Scenario: 标识被混用
- **WHEN** 上报或读回请求把 `operation_id` 当 `task_id`、把 `run_id` 当任务 ID，或仅凭 `task_id` 接受旧执行者报告
- **THEN** 按当前尝试、领取、纪元与持有者条件拒绝，不改任务快照、不推进事件序号

#### Scenario: 领取代次变化
- **WHEN** 同一根任务在同一尝试下形成新领取而 `epoch` 已推进
- **THEN** 新 `run_key` 独立，旧纪元的续租、事件和结果上报全部拒绝，已持久提交的回执仅可按原键查证

### Requirement: TKCL-03 任务状态机与终态不改写

任务状态 SHALL 采用 `QUEUED`／`RUNNING`／`WAITING_APPROVAL`／`WAITING_EXTERNAL`／`RECOVERING`／`CANCEL_REQUESTED`／`RECONCILING`／`SUCCEEDED`／`FAILED`／`CANCELLED` 目标枚举；`WAITING_EXTERNAL` 是明确业务等待，执行事实不确定 MUST 进入 `RECONCILING`，终态 MUST NOT 因迟到事件或重复请求改变。

#### Scenario: 迟到事件命中终态
- **WHEN** 已 `SUCCEEDED`／`FAILED`／`CANCELLED` 的任务收到旧纪元事件或重复完成上报
- **THEN** 状态与事件序号不变，仅返回原受理或处理事实，不把旧尝试直接复位

#### Scenario: 工作流根状态误用节点状态
- **WHEN** 引擎有可推进或在途分支，或某节点等待审批、补参
- **THEN** 根任务按 §4.1 映射保持 `RUNNING` 或仅在安全停驻且有可办理权威审批时为 `WAITING_APPROVAL`，不复制节点状态、不把部分批准当作整图恢复

### Requirement: TKCL-04 受理回执与操作查询分离

完整可信 `202 TaskAccepted` SHALL 可直接用 `task_id` 读原任务，不先轮询 `operation_id`；`getTaskOperation` 用于查询受理结果，与实际执行结果分离；未知 MUST 优先查询获权的原操作，无可用原操作时仅在可信窗口内按原键和原报文查证，窗口未知或届满保持未决。

#### Scenario: 可信完整 202
- **WHEN** 宿主返回含 `task_id`、`operation_id` 与 `Location` 的完整 `202`
- **THEN** 直接以原 `task_id` 读取任务详情与进度，不把 `202` 展示为执行完成

#### Scenario: 标准流程走普通提交
- **WHEN** `startFlow` 按原 `201 + Flow` 契约创建实例并调用本地协调受理
- **THEN** 不调用普通 `startTask` HTTP、不套用开放式任务回执，仍分别核验绑定与丢回执恢复

### Requirement: TKCL-05 取消、停止确认与结果核对

取消请求 SHALL 先阻止新的业务副作用，经停止确认及未决结果核对后才确认取消；执行方已停止、任务取消终态与计量已结算 MUST 作为三个独立事实分别判定，取消受理不等于停止或计量结清，未知用量不得按零结算。

#### Scenario: 取消受理后仍运行
- **WHEN** 任务处于 `CANCEL_REQUESTED` 或停止回执丢失
- **THEN** 保持取消请求中，按原标识查证停止与副作用，不展示已取消、不把额度显示为零、不新派发

#### Scenario: 工作流取消未绑定运行
- **WHEN** 工作流原运行未绑定而派发在途，或治理拒绝、结果未知
- **THEN** 先禁止新派发与执行授权并保留取消通道，按原尝试查派发事实，不关闭整次尝试、不以无 Harness 领取记录证明未启动

### Requirement: TKCL-06 当前版本审批与一次续办

续办意图 SHALL 绑定原任务、当前业务阶段与确切获准版本；送审占用同轮唯一意图，待办按当前办理资格投影，重复或迟到决议、旧决议、超时、撤权及取消 MUST NOT 生成第二次续办或默认通过；原运行未知只按原键查证，不新开运行。

#### Scenario: 退回重提
- **WHEN** 退回后以新材料版本重提
- **THEN** 一次重提即显式确认完整新版、先关闭旧待办并由审批权威确认旧审批不可决策，结果未知不开放新待办

#### Scenario: 重复续办决定
- **WHEN** 同一续办意图收到重复或迟到审批决定，或原运行仍在等待
- **THEN** 只核验各事实权威并给出一次有效决定，原等待仍在时只推进原 `run_id`，不另建图外阶段审批、不扩大 W1 接口范围

### Requirement: TKCL-07 成果接纳决定与闭合证据

任务中心 SHALL 持久登记服务端生成的 `acceptance_id` 并与原结果命令幂等绑定，在无任务写锁时取得成果域精确版本保护回执，再于本库短事务核对现纪元、取消、决定状态、有效期及证据绑定，原子保存终态与 `ACCEPTED`；不能接纳则按权威事实关闭为 `CLOSED_WITHOUT_ACCEPTANCE`，未知保留待核对，不复制计量账本。

#### Scenario: 上报成功但证据不全
- **WHEN** 执行方报告成功而网关 `CLOSED` 集合、计量快照或确切成果 `proof_ref` 未确认或错绑
- **THEN** 不接纳成功终态、不开放该尝试的成功成果，空集合也须核对，不以报告或员工读权代替证据

#### Scenario: 重放与接纳提交冲突
- **WHEN** 原命令重放时证据已过期，或接纳提交前本域已获知更新冲突
- **THEN** 不改写已完成终态、不重复关门、不自动撤销成果票据；关旧决定与写成功互斥，后续读取仍逐次验权
