# Spec Delta

## Purpose

规定成果提交绑定、结果状态与失败原因、六位错误码与错误描述、报告幂等以及未知态不提交领域结果的行为，使 Worker 的报告不能取代统一成果服务与任务中心的权威。

## ADDED Requirements

### Requirement: HWRR-01 成果提交绑定与阶段资格

Worker SHALL 按 [后台成果评审稿](<../../../../../dashu-document/03-接口协议/02-服务 API 分册/openapi.worker-background-artifact-v1-review.yaml>) 的 `RESERVE`／`UPLOAD`／`COMMIT`／`FINALIZE` 阶段提交成果，绑定 14 必填字段中的 `source_kind: BACKGROUND`、`purpose: RELEASE`、`invocation_id`、`model_ref` 与 `gateway_fact.state: CONFIRMED`；成功 MUST 先由统一成果服务按原调用、阶段资格和权威发送事实校验并持久化，再附非空确切版本 Ref，Worker MUST NOT 申请完整性证据或接纳保护、不发送 `gateway_receipt_ref`。

#### Scenario: 先查事实再查接纳
- **WHEN** 需要确认某成果是否已被接纳
- **THEN** Worker 先以 `FACT` 查证，再以 `proof_ref` 查 `ACCEPTANCE`，404、超时、证据不匹配或未决均不推为未写或已完成

#### Scenario: 缺少发送事实
- **WHEN** 网关发送事实未确认或 `invocation_id` 缺失
- **THEN** Worker 不进入 `COMMIT`，不构造确切版本 Ref、不把本地产物当作已接纳成果

### Requirement: HWRR-02 结果状态与失败原因分离

`FAILED` 时 `failure_code` SHALL 为条件必填六位平台码，`artifact_refs` 最多 100 项；`STOPPED` MUST NOT 自动映射取消，`UNKNOWN`／`OUTCOME_UNKNOWN` 不提交领域结果并保留原意图交任务中心恢复，结果是本地运行结果而 `RECONCILING` 不是终态。

#### Scenario: 明确失败
- **WHEN** 本地执行确定失败且原因可归因
- **THEN** 报告带条件必填的六位 `failure_code` 与可安全展示描述，不把超时或未决副作用写成确定失败

#### Scenario: 结果未知
- **WHEN** 可信停止或回收证据无法确认外部副作用
- **THEN** 报告 `UNKNOWN`／`OUTCOME_UNKNOWN`、不提交领域结果，等待任务中心恢复决策

### Requirement: HWRR-03 异常返回必须同时带错误码与错误描述

所有异常返回 SHALL 使用顶层 `code`／`message`／`data` 三字段信封，`code` 为 05 §1–§5 已登记的六位数字错误码且同步错误 `floor(code/1000)` 等于实际 HTTP 状态、`message` 为可安全展示的错误描述、`data` 失败为 `null`；层间错误 MUST 同时携带「已登记错误码 + 可安全展示描述 + 原因链」，MUST NOT 裸错误上抛、纯文本 `http.Error`、自行编号或借用 Workflow Engine 专属码。

#### Scenario: 授权依赖确认不可用
- **WHEN** 已确认必需授权服务不可用
- **THEN** 返回 `503002` 与可安全展示描述及原因链，不返回 `403001`、不以 200 包装错误

#### Scenario: 明确内部异常
- **WHEN** 宿主发生明确内部异常或桥接失败
- **THEN** 按实际原因选 `500001` 并给出描述与原因链，不扩写 `504001` 语义、不占用未登记编号

### Requirement: HWRR-04 报告幂等与原键恢复

报告 SHALL 使用 `Idempotency-Key`（16–128 字符）与 `X-Request-ID`、`Cache-Control: no-store`；`event.summary` 在 1–4096 字符范围内，丢回执不换键改报，同键同参重新验权后返回原回执、同键异参 `409002`，`finishReport` 仅在权威终态回执核对后复位。

#### Scenario: 报告回执丢失
- **WHEN** 报告请求已发出而回执超时
- **THEN** Worker 按原键与原操作查证并保持 `RESULT_PENDING`，不改名、不改请求体、不清空待报告状态

#### Scenario: 权威终态回执到达
- **WHEN** 任务中心返回与 `run_key` 一致的权威终态回执
- **THEN** Worker 复位报告状态并释放本轮围栏，不重复投递相同报告

### Requirement: HWRR-05 不伪造发送事实与不代权威判权

Worker MUST NOT 直写领域库、代领域判权、重算费用、写审计、缓存权威余额或把 `202` 受理展示为成功；未接线或必需依赖不可用时 SHALL 返回正式依赖错误，不以 Mock 伪造成功、不以空列表代替权威事实。

#### Scenario: 下游未接线
- **WHEN** 成果或报告所需下游尚未接线
- **THEN** 返回正式依赖错误并保留原意图，不注册候选路由、不生成伪造回执

#### Scenario: 受理回执展示
- **WHEN** 成果提交返回 `202` 而接纳决定未出
- **THEN** Worker 记为受理中并继续查证，不展示成功、不生成已接纳版本 Ref

### Requirement: HWRR-06 审计意图与门禁登记

源事务审计意图、原键去重与故障恢复 SHALL 在报告中可追溯；`AUD-05` 审计意图承载、`ERR-01` 消费未知选码与 `IDEM-02` 幂等键保留期在联签前 MUST 仅登记为 `GATE_PENDING`，不代责任域签认、不把设计侧验收判据写成正式验收或放行证据。

#### Scenario: 门禁未签认
- **WHEN** 报告需要引用 `AUD-05`／`ERR-01`／`IDEM-02` 的裁定结论
- **THEN** Worker 只登记待签状态与差异，不自行选新 504 段编号或推定键保留期

#### Scenario: 设计侧验收判据
- **WHEN** 静态校验或隔离测试覆盖了 `BG-S*` 判据
- **THEN** 证据单独标明等级且不改 `GATE_PENDING`，不宣称联签、真实联验或生产放行
