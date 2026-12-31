# Spec Delta

## Purpose

规定研发协作域对确切需求版本的规格绑定与获准仓库范围的权威行为，使绑定摘要、换版失效、精确读取与逐仓验权可被判定，且研发域只保存稳定引用、不复制项目事实或代写任务与批准。

## ADDED Requirements

### Requirement: RDSB-01 创建绑定时的当前权威核验

研发域 SHALL 在创建规格绑定前核验当前需求版本与项目修订、原研发主线及项目资源关系，并以可信来源回读每个 `Ref`；锁定字段包含 `requirement_version_id`、`requirement_revision`、`task_id`、`spec/design/tasks`、`evidence`、`primary_service_ref`、`repository_id`、`baseline_commit`、非空 `paths` 与 `review_scope_ref`。

#### Scenario: 旧版本或错主线
- **WHEN** 提交绑定所引用的需求版本、聚合修订或主任务与当前项目权威不一致
- **THEN** 拒绝创建且不留部分事实，不按最新时间或规格名称推断当前对象

#### Scenario: Ref 不可读回
- **WHEN** `spec`／`design`／`tasks` 或证据 `Ref` 无法由成果权威按权限读回，或 `repository_id` 与已登记 CODE 映射不符
- **THEN** 返回对应依赖错误并失败关闭，不以摘要、自报字段或缓存命中代替在线读回

### Requirement: RDSB-02 完整绑定摘要与唯一有效绑定

研发域 SHALL 由服务端计算规范化字段、路径排序去重及 `Ref` 的 `binding_digest`；相同完整绑定在同一需求版本与原主线下唯一且至多一个 `ACTIVE` 绑定，禁止按规格名称、最新时间或单独 `spec` Ref 猜测。

#### Scenario: 同摘要重复提交
- **WHEN** 同一需求版本与原主线以完整相同的字段再次提交创建
- **THEN** 返回原 `binding_id`／`binding_digest` 的原回执，不新增 `ACTIVE` 绑定

#### Scenario: 第二个有效绑定
- **WHEN** 同一需求版本与原主线在已有一个 `ACTIVE` 绑定时提交不同摘要的绑定
- **THEN** 按版本与主线唯一有效约束拒绝或按换版流程处理，不并行存在两个 `ACTIVE` 绑定

### Requirement: RDSB-03 换版与范围变更使旧绑定失效

研发域 SHALL 在换版、基准 Commit、路径范围或规格实质变更时建立新绑定，并使旧绑定在同一事务条件写转为 `SUPERSEDED` 仅作历史；`SUPERSEDED` MUST NOT 恢复为 `ACTIVE`，旧批准与旧绑定不得用于当前受理、批准或写仓。

#### Scenario: 基准提交变更
- **WHEN** 同一需求版本下 `baseline_commit` 或 `paths` 变化后重新提交绑定
- **THEN** 生成新 `binding_digest` 与新绑定，旧绑定转 `SUPERSEDED`，审批与派发只可用新 `binding_id`

#### Scenario: 旧绑定放行尝试
- **WHEN** 任务中心或审批权威以 `SUPERSEDED` 绑定 ID 与摘要发起当前轮次受理
- **THEN** 当前项目事实复核后拒绝，不覆盖旧批准、不按历史读取结果放行

### Requirement: RDSB-04 精确读取与重新验权

研发域 SHALL 按 `requirement_id` 与 `binding_id` 精确返回完整绑定，每次读取重新验权；不存在或不可见返回 `404001`，旧记录仅在获准历史读取下可见且依据当前动作判断不可放行。

#### Scenario: 猜测式定位
- **WHEN** 调用方仅给出 `spec` Ref、规格名称或「最新」语义请求当前绑定
- **THEN** 拒绝猜测并返回结构或状态错误，不返回任何绑定正文

#### Scenario: 历史绑定读取
- **WHEN** 获准审计方按确切 `binding_id` 读取 `SUPERSEDED` 绑定
- **THEN** 返回历史绑定并重新验权，同时标注其不可用于当前动作，不泄露无权字段

### Requirement: RDSB-05 创建不批准、不派发、不签凭据

研发域 SHALL 让绑定创建只登记规格与范围事实，不批准、不启动执行、不写任务或审批状态、不签发执行凭据；任务中心与审批权威 MUST 使用不可变 `binding_id`／`binding_digest` 与当前项目事实进行审批和派发。

#### Scenario: 绑定创建成功
- **WHEN** `POST /internal/v1/requirements/{requirement_id}/spec-bindings` 返回 `201`
- **THEN** 只产生绑定行与本域命令回执，任务中心任务数、轮次、批准数与执行凭据均不变

#### Scenario: 越权派发
- **WHEN** 调用方仅凭新绑定摘要请求直接派发或送审
- **THEN** 研发域不提供该动作，派发与批准仍由各自权威按当前项目事实独立核验

### Requirement: RDSB-06 获准 CODE 范围引用与逐仓验权

研发域 SHALL 让 `project_code` 只保存项目域权威关系的稳定引用、`code_resource_id`、允许范围与关系修订，逐仓逐证据验权；解绑、撤权或关系修订变化后旧引用不得沿用，引用 MUST NOT 授予源 ACL、不把 Git 路径过滤当安全边界、不以缓存命中代替权限。

#### Scenario: 解绑后旧引用
- **WHEN** 项目解绑或 `relation_revision` 变化后，执行侧仍以旧 `relation_ref` 与 `allowed_paths` 主张获准仓库
- **THEN** 回读当前项目关系验权后拒绝并暂停在途受控动作，即使个人仍有 Git 权限也不沿用旧项目委托

#### Scenario: 引用态被当作权威
- **WHEN** 写入方试图用研发域 `project_code` 行改写项目与 CODE 的权威关系或建立跨库外键
- **THEN** 拒绝该跨域直写，权威关系仍归项目管理域与资源域，本域只保留引用态与历史
