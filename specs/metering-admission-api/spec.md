# metering-admission-api Specification

## Purpose

规定 `dashu-metering` 合并准入、恢复读取、对账、结算与释放等私有操作的可观察契约，使额度预占、首次发送许可、锁价账本与最终用量沿同一物理调用闭合，且未知事实不被当作零用量或放行证据。

## Requirements

### Requirement: MA-01 目标操作目录与三字段信封

宿主 SHALL 以 `reserveAndAdmitBackgroundInvocation`、`reserveInvocation`、`readReservation`、`admitInvocation`、`reconcileInvocation`、`settleInvocation`、`releaseInvocation` 七项 `operationId` 提供调用生命周期接口，字段、状态、头部与错误以[计量 API 正式版 V1.0](<../../../../../dashu-document/03-接口协议/02-服务 API 分册/大树计量服务 API 接口详细设计-正式版-V1.0.md>) §3.2–3.7/§3.4.1 及 6 份评审 OpenAPI 为准。成功响应为 `code:0`、`message:"success"`、`data`；失败为已登记六位数字错误码且 `data:null`。旧受众、`POST /internal/v1/quota-changes`、6 字段 `Reservation` 与旧字段别名 MUST NOT 出现。

#### Scenario: 按正式契约读取预占权威状态
- **WHEN** 获权调用方以 `GET /internal/v1/usage/invocations/{invocation_id}/reservation` 读取已受理调用
- **THEN** 返回 HTTP 200、三字段信封与完整 `Reservation`（含 `state`、`dispatch_state`、`account_refs`、`unit`、`price_version`、`bound_units`、`held_units`、`expires_at`），响应带 `X-Request-ID` 与 `Cache-Control: no-store`，不返回旧 `spent`/`period_start` 字段

#### Scenario: 旧 Governance 报文被提交
- **WHEN** 请求使用 `governance-metering` 受众、`POST /internal/v1/quota-changes` 或旧 `Reserve`/`Settlement` 字段
- **THEN** 按 `401001`/`403001`/`404001`/`400001` 拒绝，不兼容映射到目标操作、不创建预占或账项

### Requirement: MA-02 合并准入的原子事务与唯一首次发送权

`reserveAndAdmitBackgroundInvocation` SHALL 在 `meter` 本地事务内原子提交全命中账户条件扣减、每账户一笔 `HOLD`、适用范围、不可变锁价快照、唯一首次发送权与原派发绑定、原回执及最小审计意图；任一账户不足整笔不预占且不授许可。仅首次确认提交返回 `200` 且 `X-Send-Grant: granted`，授权同参重放返回原业务回执且 `X-Send-Grant: not-granted`，失败或读回不带该头。

#### Scenario: 并发同调用竞争首次许可
- **WHEN** 同一 `invocation_id` 与同一原键的多个并发合并准入请求同时到达，且账户额度只够一次
- **THEN** 只有一个事务提交 `RESERVED + ADMITTED` 并返回 `granted`，其余返回原业务回执且 `not-granted`，无第二份 `HOLD`、无第二发送权、无部分账户扣减

#### Scenario: 换派发或摘要不一致
- **WHEN** 同 `invocation_id` 换 `Idempotency-Key`、换 `dispatch_id`、`request_digest` 与原绑定不符，或请求体与摘要不符
- **THEN** 返回 `409001`，不新增预占、不动账、不产生许可；同键异参另按 `409002` 处理

### Requirement: MA-03 两条状态轴与机器回执约束

额度轴 `RESERVED/RECONCILING/SETTLED/RELEASED` 与发送轴 `NOT_ADMITTED/ADMITTED/FENCED` SHALL 独立表达；`RESERVED/RECONCILING` 时 `held_units` 与 `bound_units` 按同单位十进制定点值相等且不携带最终实耗，`SETTLED` 须已准入、持有额归零、`receipt_ref` 非空且 `ledger_refs` 非空去重，`RELEASED` 须为 `FENCED` 且持有额与实际用量均为零。`FENCED` MUST NOT 与 `RESERVED/RECONCILING` 同时返回。

#### Scenario: 定点值等价与不等价
- **WHEN** 回执的上界与原占额分别为 `"100"` 与 `"100.00"`，或为 `"100"` 与 `"99.99"`
- **THEN** 前者按定点值相等被接受，后者被拒绝并登记未决占额不一致，不以浮点或字符串比较裁决

#### Scenario: 超时或进程退出后的读回
- **WHEN** 已准入调用许可过期、进程重启或供应商查无记录，随后读取原调用
- **THEN** 仍返回原额度轴状态与全额 `held_units`，不推断零实耗、不释放、不返回 `RECONCILING + FENCED` 中间态

### Requirement: MA-04 幂等键域、请求摘要与稳定回执

写操作 MUST 按租户、环境、稳定调用方身份、操作与原 `Idempotency-Key` 去重，并绑定规范化 `request_digest`（`sha256:` 加 64 位小写十六进制）。同键同参返回原持久回执但不重放发送许可，同键异参 `409002`，提交结果未知只按原键／原调用查证，临时 `503001`/`503002`/`503003`/`504001`/`502001` MUST NOT 缓存为永久结果。重放与读取均须重新验权。

#### Scenario: 提交应答丢失后原键重试
- **WHEN** 合并准入已提交但响应丢失，调用方以同一原键与同一摘要重试
- **THEN** 先重新验权再按原键查回原 `reservation_id` 与原回执，返回 `X-Send-Grant: not-granted`，不补发许可、不重放事务外副作用

#### Scenario: 同键异参与临时错误
- **WHEN** 同一原键提交不同输入摘要，或此前一次请求因授权依赖不可用返回 `503002`
- **THEN** 前者 `409002` 且不据此断定先前请求未执行；后者不被记为永久回执，恢复后按原键查证

### Requirement: MA-05 结算按原锁价与可信最终证据

`settleInvocation` SHALL 按原调用的不可变锁价快照计价并把分项、原账户、账本结算与原占额冲减、终态、回执及证据验真闭合于同一本地事务；只按原费率结算一次，重复同一有效证据不新增分录，可信超上界实耗如实入账并阻断受影响新准入。必要分项不完整、最终性未证实或锁价快照不可读时保留全额占额；网络与上游调用 MUST 在事务外。

#### Scenario: 最终回执分项完整且费率已换代
- **WHEN** 已准入调用取得可信最终用量回执，而 `task_tariff.versions` 已发布新费率版本
- **THEN** 按原锁价版本与舍入规则结算一次并返回 `SETTLED + ADMITTED`，不读取当前费率、不跨库 JOIN、不改写锁价快照

#### Scenario: 部分分项或迟到矛盾证据
- **WHEN** 结算请求只有部分分项，或已结算后收到相反证据、迟到可信非零回执
- **THEN** 前者返回 `409001` 且保留占额；后者持久登记冲突证据、隔离并升级、冻结受影响账户／路由的新准入，不执行第二次普通结算、不覆写终态与账本

### Requirement: MA-06 释放与永久围栏

`releaseInvocation` SHALL 仅在与准入互斥的永久围栏、真实证据引用、释放账项、`RELEASED + FENCED` 终态与回执同一事务成立后返回；未准入且当前有占额可省略 `evidence_ref` 并由计量本域原子建立围栏，已准入则 MUST 有网关权威持久未发围栏或可信供应商最终不计费证据。许可过期、第二次验权失败、查无供应商记录或本地超时 MUST NOT 充当未发证据。

#### Scenario: 未准入调用的本域围栏释放
- **WHEN** 获权主体对有占额且 `NOT_ADMITTED` 的原调用提交空请求体释放
- **THEN** 在同一事务内与准入互斥建立永久围栏、追加释放账项并返回 `RELEASED + FENCED`，此后迟到准入、重放与换键均不得再获得发送权

#### Scenario: 已进入可能发包阶段
- **WHEN** 调用已有 `SEND_INTENT` 或无法排除已发送，仅凭许可过期或进程退出请求释放
- **THEN** 返回 `409001` 保留全额占额并进入对账，不生成释放终态、不改余额

### Requirement: MA-07 对账、依赖故障与统一异常映射

`reconcileInvocation` SHALL 按原调用与持久下次查证时间查证，成功仅允许 `RECONCILING/SETTLED/RELEASED`；未知保留全额占额，依赖故障退避，证据冲突隔离升级，不以超时或查无视作零实耗。结算／释放／对账 MUST 共用统一异常映射：证据未完备 `409001`（对账 `200 RECONCILING`）、数据库 `503001`、授权 `503002`、其他必需依赖 `503003`、池／队列耗尽 `503004`、上游超时 `504001`、坏响应 `502001`、对象不可见 `404001`。

#### Scenario: 权威证据不足但依赖可用
- **WHEN** 对账已到查证时点，网关证据入口可用但无法给出可信最终用量
- **THEN** 返回 `200` 且 `state=RECONCILING`，保留全额 `held_units` 与持久下次查证时间，不释放、不补发供应商请求

#### Scenario: 上游超时或坏响应
- **WHEN** 等待上游证据响应超时、响应违反契约，或授权权威不可用
- **THEN** 分别返回 `504001`、`502001`、`503002`，不把超时解释为上游未执行、不改写账务状态、不登记永久结论

### Requirement: MA-08 逐动作授权、交接候选与门禁状态

每次含重放的请求 SHALL 先认服务、再认动作、最后认对象：核验当前 mTLS 工作负载、宿主受众、独立动作、可信租户／环境及原对象；历史回执与旧员工委托 MUST NOT 授予新准入权，读取权限不继承写账权。`H-03` `admission-finalizations`、11 项 P0-BG 交接与 16 项授权矩阵作为显式开关控制、默认关闭的候选登记，`REL-05`、`BG-M01`–`BG-M07`、`H-01`–`H-04` 与 `IDEM-02` 状态 MUST NOT 因代码交付提级。

#### Scenario: 候选未开启时请求交接路径
- **WHEN** `EnableHandoffCandidates` 为 `false` 而调用方请求 `admission-finalizations` 或 11 项交接候选路径
- **THEN** 路由未注册并按未知路径 `404001` 拒绝，不签发权限、不产生预占或账项，门禁仍为 `GATE_PENDING`

#### Scenario: 撤权后的历史结算
- **WHEN** 员工已撤权，但获权回执适配器以专用服务身份、历史动作提交可信最终用量
- **THEN** 按 `HISTORICAL` 模式结算原调用且不授新调用权限；反之以员工令牌请求新准入返回 `403001` 或 `401001`
