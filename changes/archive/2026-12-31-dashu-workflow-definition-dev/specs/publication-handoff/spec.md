# Spec Delta

## Purpose

规定发布意图、目标引用来源、固定下游键、操作回执与后台交接状态机的行为，使受理、交接与生效三类确认彼此分离，且丢回执、部分同步或权威未知时可沿原键与原材料查证而不重复消费批准。

## ADDED Requirements

### Requirement: WDPH-01 准备、送审与目标引用来源

选定 `RELEASE_CANDIDATE` 后 SHALL 按权限读取一次确切版本详情供预览、登记与送审共用；新提交只取控制面 §77A 审批原输入读回的 `release_target_ref`，批准绑定确切版本和计划不能移用，草稿编辑不改变待审版本。

#### Scenario: 无有效引用
- **WHEN** 审批原输入读回未披露有效的 `release_target_ref`
- **THEN** 不发起发布、不拼装引用、不走通用写入口，也不重新取引用充当新提交

#### Scenario: 计划或权限变化
- **WHEN** 材料、目标、代次或权限发生变化而原计划已有有效申请
- **THEN** 重新核对并按策略办理审批，不沿用旧批准绑定

### Requirement: WDPH-02 本域提交、在途登记与固定下游键

`submitWorkflowPublication` SHALL 由有权发布员提交并与迁入及归档门禁串行检查，在同一事务登记发布意图、在途与原意图后才返回 `202`；下游键 MUST 为本域 `operation_id` 而非员工提交键，凭发布宿主专用受众、mTLS 与原员工委托解析引用、核对双摘要并固化原材料。

#### Scenario: 返回 202 被当作已受理
- **WHEN** 创作台收到本域 `202` 与本域操作 ID
- **THEN** 只显示「意图受理」，不宣称发布域已受理、不显示生效，交接状态另查原操作

#### Scenario: 生命周期在途竞争
- **WHEN** 迁入或归档门禁已持久阻断相关新准入时提交发布
- **THEN** 提交被排斥且不登记在途意图，旧写入口不得绕过同一串行边界

### Requirement: WDPH-03 交接状态机与分别确认

本域交接 SHALL 以 `PENDING`、`RECONCILING`、`REJECTED`、`CONFIRMED` 描述状态；仅 `CONFIRMED` 提供可公开读取的 `downstream_ref`，且只有确切版本已切换、必需入口确认新代次后才显示生效，交接确认 MUST NOT 等于发布生效。

#### Scenario: RECONCILING 查证
- **WHEN** 交接结果未知或接管查证，下游返回 `UNKNOWN`、查证失败、ID 不符或下游 `PENDING`
- **THEN** 按原键和固定材料私有查证、只记原 ID，不重复提交或重交，保留本地在途

#### Scenario: CONFIRMED 查生效
- **WHEN** 本域已 `CONFIRMED` 但发布域仅有持久受理、尚无首次生效 `OPEN`
- **THEN** 不显示生效、不以旧档回执或汇总值提前结算，按可公开读取的权威操作继续核对

### Requirement: WDPH-04 严格重交条件与接管查证

只有下游 `ABSENT` 且从未取得下游 ID、原键有效、权威账本窗口完整并证实无受理及无批准消费或在途消费，复验当前写入授权、原批准与绑定代次后 SHALL 才允许同键同参重交；已尝试或无法证明未尝试时接管 MUST 先查证，不得改投或换键。

#### Scenario: 已见 ID 后 ABSENT
- **WHEN** 已取得下游 ID 后查证返回 `ABSENT`
- **THEN** 不重交、保留在途并按原意图继续核对，不重新解析引用或直接投递

#### Scenario: 委托失效或续取失败
- **WHEN** 已尝试交接后原员工委托失效或异步委托续取失败
- **THEN** 不构成永久拒绝，不以失效委托写入，异步发布委托恢复未联签的分支不启用

### Requirement: WDPH-05 发布域提交门禁

`updateWorkflowPublicationAdmission` SHALL 让发布域在新建、恢复或更换生效绑定前独立办理 `OPEN`／`CLOSED`（含异步提交、重试、接管与回滚），纯停用除外；多目标按工作流 ID 升序取得全部许可，未获齐或结果未知不得部分提交，只有权威终态或永久拒绝证据可关闭且关闭后不得重开。

#### Scenario: 迟到 OPEN 与先到 CLOSED
- **WHEN** 同一意图的 `CLOSED` 已凭永久拒绝证据先到达，随后迟到的 `OPEN` 请求提交
- **THEN** 迟到的 `OPEN` 被阻止且不得重开原门禁，两阶段各用独立稳定键

#### Scenario: 未知或坐标不符
- **WHEN** 关闭请求的准入坐标、证据与权威终态不吻合或结果未知
- **THEN** 保留原门禁并继续核对，不凭超时或查无记录释放

### Requirement: WDPH-06 操作回执、原键恢复与显式待核对

`getWorkflowDefinitionOperation` SHALL 返回本域 `Receipt`（`kind=CREATE/SAVE/SEAL/PUBLISH/ARCHIVE`，`state=PENDING/CONFIRMED/REJECTED/RECONCILING`）及交接状态；丢回执且无 ID 时只有原键有效且仍有权才按原键原参重放，已知 ID 只查原操作，未知回执 MUST 显式标为待核对而不推断生效。

#### Scenario: 已知操作 ID
- **WHEN** 客户端已知本域 `operation_id` 后因超时重试提交
- **THEN** 只查原操作，不换键重做、不再次取引用、不重新送审或重复消费批准

#### Scenario: 未知回执
- **WHEN** 下游回执未知、在途或证据不足
- **THEN** 保留本地在途并给出待核对结论，不回放他人回执、不按新键域补写

### Requirement: WDPH-07 职责边界、脱敏与失败关闭

Definition SHALL 只提交发布意图并返回权威引用，由审批域管理批准消费、发布域执行切换；外部调用 MUST 在事务外进行，不保存员工令牌，可披露的阻塞类别不得透出无权任务、人员或资源标识，权威未确认时 MUST 明确错误、不兜底假数据。

#### Scenario: 部分同步
- **WHEN** 发布域仅完成部分入口代次确认或持久受理与生效之间存在窗口
- **THEN** 不显示生效，Definition 沿原意图继续核对在途事实

#### Scenario: 权威不可用
- **WHEN** 目标解析、批准核验或交接查证权威不可用
- **THEN** 返回 `503002/503003` 并失败关闭，不投递、不消费批准、不以旧回执推断成功
