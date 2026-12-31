# Spec Delta

## Purpose

规定执行控制决定、部署证据、沙箱五语义与六类边界、独立执行门禁以及可信停止与回收的可观察行为，使后台执行始终可独立核验且默认失败关闭。

## ADDED Requirements

### Requirement: HWRC-01 执行控制决定与 `revision` 投递

Worker SHALL 按 `PREPARE`／`EXECUTE`／`CLOSE` 三态消费执行控制，投递标识为原 `run_key` 加递增 `revision`，许可首版为 1 且后续连续；`CLOSE` 永久优先并立即封闭出站，控制受理不等于生效；`EXECUTE` 先到且原 UID 未绑定时仅为 `PENDING`。

#### Scenario: 决定连续到达
- **WHEN** `PREPARE` 与 `EXECUTE` 按连续 `revision` 到达且原实例已绑定
- **THEN** Worker 仅在门禁条件齐备后允许执行，并按最新有效版本与期限核验

#### Scenario: CLOSE 优先与缺序
- **WHEN** 已决定关闭，或投递 `revision` 缺序、乱序或重复
- **THEN** 只投递 `CLOSE`／拒绝缺序许可，立即封闭出站且不再恢复原执行许可

### Requirement: HWRC-02 部署证据与未知不授许可

Worker SHALL 以 [部署证据评审稿](<../../../../../dashu-document/03-接口协议/02-服务 API 分册/openapi.worker-deployment-evidence-v1-review.yaml>) 的 `state`（`RUNNING`／`STOPPED`／`NEVER_CREATED`／`UNKNOWN`）与 `capacity_state`（`PENDING`／`RELEASED`／`UNKNOWN`）组合核验；任何停止或未创建证明 MUST NOT 替代独立容量证明，权威读取不可用返回 503 且不伪造无实例事实，未知不授执行许可。

#### Scenario: 证据冲突
- **WHEN** 实例状态为 `STOPPED` 但容量状态为 `UNKNOWN`
- **THEN** Worker 判定门禁不满足，不开放出站、不推定容量已释放

#### Scenario: 证据读取不可用
- **WHEN** 部署证据读取返回 503、超时或证据不匹配
- **THEN** Worker 返回正式依赖错误并保持关闭，不推为未写、已完成或已创建

### Requirement: HWRC-03 沙箱五语义与独立门禁条件

Worker SHALL 实现 `Ensure / Inspect(Ready) / Attach / Stop / Reclaim`，`Inspect` 状态取 `APPLIED`／`PENDING`／`CLOSED`／`UNKNOWN`；仅 `EXECUTE + APPLIED` 且原实例、围栏、最新有效版本与期限全部核验通过才满足独立门禁条件，READY 事件或本地状态不足以满足。

#### Scenario: 独立门禁通过
- **WHEN** 控制决定为 `EXECUTE`、`Inspect` 为 `APPLIED` 且围栏、版本、期限一致
- **THEN** Worker 附着该实例并允许首次业务出站

#### Scenario: 可信核验缺失
- **WHEN** 仅有入口 `READY` 事件而 `Inspect` 为 `UNKNOWN` 或 `PENDING`
- **THEN** Worker 阻断首次出站并按关闭路径处理，不以本地推测替代可信核验

### Requirement: HWRC-04 六类沙箱边界与默认拒绝

沙箱 SHALL 落实实例／权限／文件／容量／网络／工具六类边界：默认拒绝入站和出站、非 root、只读根、禁特权与提权、禁 host PID/IPC/network、禁 hostPath 与管理 socket、关闭 ServiceAccount token 自动挂载；首期串行执行位，不共享 journal，创建响应未知按原对象核验而不重建。

#### Scenario: 需要外部网络出站
- **WHEN** 本次运行需访问模型代理或业务 MCP 之外的目标
- **THEN** 沙箱按默认拒绝策略阻断该出站，不因 SDK 请求自动放通

#### Scenario: 创建响应未知
- **WHEN** 沙箱创建请求超时而结果未知
- **THEN** Worker 按原 `run_key` 与原对象查证，不重建第二个实例、不启用自动重启或 Job 重试

### Requirement: HWRC-05 可信停止、回收与容量证明

唯一结束路径 SHALL 为「关闭新准入并中止在途 → 验证进程树/网络隔离/回收事实 → 有条件报告 → 恢复」；`CANCEL` 或明确撤权立即封闭不等下次轮询；停止与回收 MUST 由可信运行时确认，进程组清理的尽力而为结果不得宣称 SDK 后代已全部结束。

#### Scenario: 撤权即封闭
- **WHEN** 执行中收到明确撤权或 `CANCEL` 决定
- **THEN** Worker 立即封闭出站并进入停止与证据验证，不等待下一轮轮询或续租

#### Scenario: 后代进程未证实结束
- **WHEN** 进程组已发出停止信号但无法独立验证进程树与网络隔离
- **THEN** Worker 记为 `UNKNOWN` 并阻断重启，不以本地信号成功宣称回收完成

### Requirement: HWRC-06 出口保护与停止交付候选隔离（用户裁决 2026-12-30）

20 秒内未完成有效门禁更新则封闭出站、优雅停止最多 10 秒后强制停止及证据确认 10 秒、成果与结果提交 20 秒，以及 `expires_at − 90 秒` 保守基准与「实际有效截止减 40 秒」保护上界 SHALL 作为待实测候选仅登记 `GATE_PENDING`、默认关闭；实现口径 MUST NOT 宣称这些时间档已联签或已放行。

#### Scenario: 候选时间档未冻结
- **WHEN** 部署配置试图启用 20 秒出口保护或 40 秒停止交付预算
- **THEN** Worker 保持默认关闭、登记状态与差异，不以代码内既有 10 秒停止窗口提级为契约口径

#### Scenario: 门禁更新失效
- **WHEN** 门禁更新长时间未到达且未启用候选时间档
- **THEN** Worker 按失败关闭封闭出站并交任务中心恢复，不自造候选状态语义

### Requirement: HWRC-07 后端与监听边界

Worker SHALL 只按已核验的 `DOCKER_GVISOR`／`KUBERNETES_GVISOR` 后端申请实例且不为监控新增业务入站或公开路由；双后端可行性、Kata/Firecracker 备选与「停止后 SDK/业务连接完整关闭」在技术方案 §4 待核项未签认前 MUST NOT 宣称已验证或已部署。

#### Scenario: 后端未核验
- **WHEN** 运行配置的 `backend` 与已核验后端或部署证据不一致
- **THEN** Worker 拒绝 `Ensure`，不回落本机开发档、不注册任何业务监听路由

#### Scenario: 候选后端启用请求
- **WHEN** 请求试图把 Kata/Firecracker 或双后端复验结论写成已支持
- **THEN** Worker 只登记待核状态，不生成部署证据或放行声明
