# Spec Delta

## Purpose

规定任务授权模块的 Admission、Execution、ResultRead 判定与内部三态区分、可信事实读取边界、失败关闭与脱敏口径，使授权结论不被当作可复用凭证，也不替代对象权限、预算或执行委托。

## ADDED Requirements

### Requirement: TKAA-01 三类判定与内部三态

`task-authorization` SHALL 输出 Admission／Execution／ResultRead 判定并在内部区分 `ALLOW`／`DENY`／`UNDETERMINED`；零值必须为 `Undetermined`，`Allow` 只表示继续当前阶段，不代表模型调用、预算或执行委托已获准，`Deny` 只由完整事实支持且可提示用户修正输入。

#### Scenario: 零值或缺失决定被使用
- **WHEN** 判定链路未初始化、超时或返回 `Undetermined` 而调用方试图继续到发布检查或预算估算
- **THEN** 按未确定阻断，不因零值意外放行、不以一次阶段判定替代后续阶段核验

#### Scenario: Admission 被当作执行许可
- **WHEN** 提交准入 `Allow` 后直接请求领取、执行或成果读回
- **THEN** 各阶段重新请求当前事实并按各自判定处理，不缓存正向许可、不复用先前结论

### Requirement: TKAA-02 可信作用域与事实读取边界

主体范围 SHALL 由边界适配器从可信调用上下文转换为租户、环境、员工、设备与泳道五个独立隔离维度；材料绑定 MUST 用 `ID`／`Version`／`Digest` 三字段共同作为回执关联键；授权模块 MUST NOT 签令牌、不新增业务表、不接收会话或令牌，只读取可信身份、材料、发布、执行及成果事实。

#### Scenario: 自报主体或跨维度匹配
- **WHEN** 请求从材料所属账号推导主体，或因员工 ID 相同而跨租户、环境或泳道匹配资格
- **THEN** 拒绝并按作用域独立隔离，设备只保留认证上下文，不代表其拥有对应资源

#### Scenario: 材料引用缺版本或摘要
- **WHEN** 材料事实只给对象 ID，或旧版本、相同版本错误摘要被当作有效证据
- **THEN** 不进入发布检查与预算估算，按 `UNKNOWN` 证据处理并要求确切 `Ref` 三字段

### Requirement: TKAA-03 权威不可用失败关闭

资格证据缺失、互相冲突、上游超时或不可核验时 SHALL 返回 `UnknownEvidence` 并失败关闭；`UnknownEvidence` MUST NOT 等价于没有权限、`EligibilityEvidence.Modes` 为 `nil` 不得当作「无获准模式」，`KnownGroups` 为假不得继续，授权结论 MUST NOT 沿用旧许可或回落演示模式。

#### Scenario: 上游超时被转换为阻断或不阻断
- **WHEN** 资格所有者超时、目录新鲜度不可核验或事实互相冲突
- **THEN** 保持 `Undetermined`／`UnknownEvidence`，不把 `Blocked` 置真、不以静态角色、空材料或本地路径替代权威

#### Scenario: 演示模式被放行
- **WHEN** 有人试图删去旧 `GOVERNANCE_TASK_AUTHORITY_ORIGIN` 演示模式的校验后直接启用
- **THEN** 拒绝并保留真实事实端口装配，演示适配器不进生产装配、不生成正向授权证据

### Requirement: TKAA-04 执行期持续校验与凭据边界

Harness 两条路径 SHALL 在持久领取后由 Identity 签发受限执行委托，并持续校验当前身份、泳道、领取及纪元；续租 MUST NOT 续签凭据，任务中心只做 Admission／Execution／ResultRead 判定，不签令牌、不代控制面或网关判定动作。

#### Scenario: 续租顺带刷新委托
- **WHEN** `renewClaim`／`renewWorkerClaim` 被调用且要求刷新执行凭据或扩大受众
- **THEN** 只按 `CONTINUE`／`CANCEL` 处理租约，凭据与受众不续签、不扩大，撤权后新准入立即拒绝

#### Scenario: 授权模块被要求签令牌
- **WHEN** 调用方要求授权模块直接签发平台会话、工作负载委托或模型网关凭据
- **THEN** 拒绝并只返回当次判定，判定不携带被拒绝材料 ID、原文、凭据或上游错误详情

### Requirement: TKAA-05 结果读取与脱敏拒绝类别

`Reason` SHALL 只表达 `Eligible`／`Ineligible`／`MaterialUnavailable`／`UnknownEvidence` 等安全拒绝类别，`MaterialUnavailable` MUST NOT 区分对象不存在、撤权与当前主体未获权限；重新提交、领取与成果回读均须重新请求当前事实，日志、追踪与响应不落令牌、密钥或敏感原文。

#### Scenario: 拒绝泄露对象存在性
- **WHEN** 材料不可读、被撤权或当前主体无权而返回判定
- **THEN** 统一按 `MaterialUnavailable` 或已登记拒绝类别表达，不披露对象存在性、不返回上游错误详情

#### Scenario: 判定被缓存复用
- **WHEN** 重新提交或成果回读复用上次 `Decision`
- **THEN** 拒绝并按当次事实重新判定，`Decision` 只对该次事实读取有效，不作为可复用授权凭证

### Requirement: TKAA-06 同宿主直连与跨宿主边界

同宿主模块 SHALL 经调用方定义的应用端口直连且组内应用端口与外部 API 执行同一业务验证，MUST NOT 调用自己的 HTTP 或跨模块访问仓储；跨宿主 MUST 使用私有 HTTP／可靠消息，且不得跳过原幂等或条件写，技术 Trace 与业务审计分离。

#### Scenario: 计划调度访问自身 HTTP
- **WHEN** `scheduler` 被要求调用本宿主 `/internal/v1` 完成受理
- **THEN** 改用进程内受理端口且不调用自己的 HTTP，仍执行同一业务验证与幂等键域

#### Scenario: 端口调用跳过条件写
- **WHEN** 同宿主直连被要求省略原键、条件写或撤销时的即时权限复核
- **THEN** 拒绝并保留原幂等／条件写，跨模块仓储访问与共享写权限均不允许
