# Spec Delta

## Purpose

规定后台执行器领取任务时的身份准入、`run_key` 隔离围栏、租约与时间档、原键查证以及未知态交任务中心恢复的可观察行为，使 Worker 只执行经权威准入且仍有效的领取。

## ADDED Requirements

### Requirement: HWCA-01 后台领取准入与工作负载身份（用户裁决 2026-12-30）

Worker SHALL 仅以自身工作负载身份经私有入口领取 `BACKGROUND` 任务，并按正式链路完成领取准入后才进入执行准备；MUST NOT 以员工会话、自报工号或客户端传入身份取得领取资格，MUST NOT 经控制面客户端接口转发领取或模型流量。

#### Scenario: 有效工作负载领取
- **WHEN** 工作负载身份与短期委托均有效且领取准入回执允许本次 `BACKGROUND` 领取
- **THEN** Worker 取得带 `execution_mode: BACKGROUND` 与完整 `harness_plan` 的领取，并进入执行准备

#### Scenario: 员工会话或自报身份领取
- **WHEN** 领取请求仅凭员工会话令牌、自报工号或客户端自报租户发起
- **THEN** Worker 拒绝该领取，不产生 `run_key`、不启动沙箱、不发起模型出站

### Requirement: HWCA-02 `run_key` 四元围栏与隔离粒度

Worker SHALL 以 `run_key=(task_id,attempt_id,claim_id,epoch)` 作为统一执行围栏，为每个有效领取独占沙箱、会话、连接、工作区、凭据与 journal；`epoch` 为不超过 9007199254740991 的整数，运行期不得热加载 `effective_config_ref` 或跨围栏复用资源。

#### Scenario: 同一任务的新领取
- **WHEN** 同一 `task_id`/`attempt_id` 经权威确认产生新的 `claim_id` 或 `epoch`
- **THEN** Worker 使用全新 `run_key` 与全新资源集合，不复用上一领取的沙箱、会话、凭据或 journal

#### Scenario: 围栏不一致的回执或事件
- **WHEN** 读回凭据、事件帧或结果回执中的 `run_key` 与当前围栏任一字段不一致
- **THEN** Worker 阻断新出站并进入停止路径，不把该回执并入当前执行

### Requirement: HWCA-03 租约、续租与时间档

Worker SHALL 按 90 秒租约、每 10 秒续租、60 秒领取窗口、3 秒单次网络请求、1 秒时钟偏差预算及两端各收紧 2 秒执行；有效执行截止取任务截止、当前租约与原委托到期的最早值，续租失败 MUST NOT 推定租约延长。

#### Scenario: 续租成功且门禁有效
- **WHEN** 每 10 秒续租在收紧后的窗口内返回有效门禁更新
- **THEN** Worker 维持当前执行围栏并继续已准入的出站

#### Scenario: 续租失败或门禁更新超窗
- **WHEN** 续租失败，或 20 秒内未取得有效门禁更新
- **THEN** Worker 封闭出站、不延长租约、不新建领取，并按停止路径交任务中心恢复

### Requirement: HWCA-04 原键查证与幂等键域

写请求 SHALL 使用「租户＋环境＋可信调用者＋操作＋目标」键域内的 `Idempotency-Key`；同键同参在重新验权后按原键恢复原决定，同键异参以 `409002` 拒绝；丢回执或超时 MUST NOT 换键改报。

#### Scenario: 回执丢失后按原键查证
- **WHEN** 已发出的报告请求超时且回执未知
- **THEN** Worker 仅按原键与原操作查证，不生成新键、不改请求体、不重复提交

#### Scenario: 同键异参
- **WHEN** 同一 `Idempotency-Key` 被复用于不同参数的请求
- **THEN** 返回 `409002` 并保留原决定，不执行第二次副作用

### Requirement: HWCA-05 恢复与业务重试边界

`WAIT`/`UNKNOWN`/`SAFE` 与 `RECONCILING` SHALL 仅作为任务中心恢复判断，Worker MUST NOT 把它们当作本地运行终态或自行重试；恢复可经权威确认以同 `attempt_id` 产生新 `claim_id`/`epoch`，业务重试使用新 `attempt_id`，两者均由权威发起而非 Worker 自动重启。

#### Scenario: 任务中心判定恢复
- **WHEN** 任务中心返回恢复决策并确认可以同 `attempt_id` 产生新 `claim_id`
- **THEN** Worker 只在取得新有效领取后启动全新 `run_key`，不续跑原执行

#### Scenario: 本地结果未知
- **WHEN** 本地执行结果未知但任务中心回报 `RECONCILING`
- **THEN** Worker 不宣告成功或失败、不自动重试、不提交领域结果，保留原意图等待权威恢复决策

### Requirement: HWCA-06 权威不可用与失败关闭

Worker SHALL 在授权、任务中心或必需权威读取不可用时失败关闭并返回正式依赖错误；MUST NOT 以 Mock、静态开发凭据或空列表伪造权威事实，MUST NOT 把网络超时、未决外部副作用或未收到结果直接当作确定失败。

#### Scenario: 权威读取不可用
- **WHEN** 领取或读回所需的权威服务不可用
- **THEN** Worker 返回已登记六位依赖错误码与可安全展示的错误描述，不启动沙箱、不伪造无实例事实

#### Scenario: 超时但副作用未决
- **WHEN** 出站请求超时且外部副作用是否发生未知
- **THEN** Worker 记为 `UNKNOWN`/`OUTCOME_UNKNOWN` 并保留原意图，不以确定失败码报告、不重发新请求
