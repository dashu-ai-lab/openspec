# metering-quota-api Specification

## Purpose

规定额度账户读取与调额申请、办理、回执的契约与权威边界，使绝对限额、配置修订、审批消费和计量应用状态可被分别查证，而不把审批结果误写为账务事实。

## Requirements

### Requirement: MQ-01 额度与调额操作目录

宿主 SHALL 提供 `listQuotaAccounts`、`getQuotaBalance`、`requestQuotaChange`、`fulfillQuotaChange`、`readQuotaChangeReceipt` 五项私有操作，采用 `quotaBff`／`meteringRead` 等独立受众；两个写操作必填 `Idempotency-Key`（16–128 位 `[A-Za-z0-9_-]`）与 `X-Governance-Delegation`。字段、状态码与响应头以正式 API 分册及 `openapi.quota-management-v1-review.yaml`／`openapi.metering-recovery-v1-review.yaml` 为准，旧稿 `POST /internal/v1/quota-changes` MUST NOT 保留。

#### Scenario: 调额申请获受理
- **WHEN** 具名员工委托经控制面代理提交合法的 `requestQuotaChange`
- **THEN** 返回 `201`、`Location` 指向新申请、三字段信封中 `data` 为含 `id`、`object_id`、`object_version`、`input_digest`、`action`、`status`、`expires_at`、`allowed_actions` 的 `Approval`，不写任何账户、账本或预占

#### Scenario: 旧稿写入口或必需头缺失
- **WHEN** 调用方请求 `POST /internal/v1/quota-changes`，或写操作缺少 `Idempotency-Key`／`X-Governance-Delegation`
- **THEN** 分别返回 `404001` 或 `400002`，`data:null`，不产生办理标识、不改绝对限额

### Requirement: MQ-02 余额投影与账户配置修订

`getQuotaBalance` SHALL 返回 `account_id`、`unit`、`limit`、`settled`、`reserved`、`remaining`、`as_of`、`config_revision`，其中 `remaining = max(0, limit - settled - reserved)`；`config_revision` 是账户配置修订而非 HTTP ETag，`as_of` 只说明本次读取水位。金额／Token／次数／币种为独立单位，定点十进制定点值，`100` 与 `100.00` 等价；读取 MUST 按获权主体与作用域，不返回内部账户 ID 或跨域镜像。

#### Scenario: 已超额账户读取余额
- **WHEN** 账户可信终态使 `settled + reserved` 大于 `limit`
- **THEN** 如实返回负值差额对应的 `settled`/`reserved`、`remaining:0`、`as_of` 与当前 `config_revision`，不截断为 `limit`、不伪造 `as_of`

#### Scenario: 企图用 ETag 代替配置修订
- **WHEN** 办理请求以 `If-Match` 或 HTTP ETag 值充当 `baseline_config_revision`
- **THEN** 返回 `400003` 或 `409001`，不推进配置修订、不创建新账户

### Requirement: MQ-03 绝对限额、周期与申请输入摘要

调额申请 SHALL 按审批锁定的绝对限额、适用范围、主体、单位与 UTC 左闭右开周期登记；`scope`、`subject_ref`、`unit`、`period_start`、`period_end`、`absolute_limit`、`reason`（1–4096）必填，`period_start < period_end`，`account_id` 与 `baseline_config_revision` 按既有／新建账户条件恰居其一，并生成稳定的 `input_digest`。已有账户基线使用账户配置修订，新建账户使用确定业务唯一键。

#### Scenario: 周期或条件字段非法
- **WHEN** `period_start >= period_end`，或 `account_id` 与 `baseline_config_revision` 同时出现／同时缺失
- **THEN** 返回 `400003` 或 `400002`，不创建申请、不生成 `input_digest`

#### Scenario: 重叠周期无同时约束策略
- **WHEN** 同范围、主体、单位的新账户周期与既有周期重叠且无明确同时约束策略
- **THEN** 拒绝该配置并保留原账户唯一键，不静默合并、不选最宽松账户

### Requirement: MQ-04 审批消费与办理幂等边界

`fulfillQuotaChange` SHALL 只接受 `input_digest`，并把审批消费标识、办理标识与稳定绑定、原配置基线或新建唯一键、当前已结算与持有额在计量自身事务内重验；降低后的绝对限额 MUST NOT 低于已结算加持有额。确认消费后仅按原办理标识查证，消费未知只查原消费、不重复消费；HTTP `Idempotency-Key` 仅重放该 HTTP 命令，不决定业务办理身份。

#### Scenario: 消费确认后提交丢失
- **WHEN** 审批已有效消费但计量提交应答丢失，随后以相同原办理标识重试
- **THEN** 只按原办理标识查证并恢复原回执，不重复消费审批、不重复推进配置修订，读不到权威结果返回 `503003`／`504001` 而非「未办理」

#### Scenario: 降额与持有额竞争
- **WHEN** 新绝对限额小于当前 `settled + reserved`，或配置修订已变化、新建唯一键冲突
- **THEN** 持久记录未应用原因并拒绝办理，不改写账户、不清除未决占额、不绕过审批手工改余额

### Requirement: MQ-05 两轴回执的允许组合与 M-06 边界

`readQuotaChangeReceipt` SHALL 返回 `approval_id`、`fulfillment_id`、`consumption_state`、`application_state`、`reason_code`、`balance`，且只允许 `NOT_CONSUMED+NOT_STARTED`、`UNKNOWN+UNKNOWN`、`CONSUMED+UNKNOWN`、`CONSUMED+NOT_APPLIED`、`CONSUMED+APPLIED` 五种组合；`NOT_APPLIED` 仅用于已确认消费且计量已持久裁决不能应用，`reason_code` 只按配置基线变化、新建唯一键冲突、降额低于已结算加持有额三类登记。M-06 恢复授权、原因码枚举与公开错误映射未冻结，对应分支 MUST 默认关闭。

#### Scenario: 五种组合外的回执
- **WHEN** 持久事实呈现 `UNKNOWN+NOT_APPLIED` 或 `NOT_CONSUMED+APPLIED`
- **THEN** 判为内部约束违反并返回 `500001`，不猜测业务状态、不把 `UNKNOWN` 显示为未办理或已应用

#### Scenario: 自动办理候选被请求
- **WHEN** M-06 自动办理开关为 `false` 且调用方请求自动办理或独立审批材料候选路径
- **THEN** 路由未注册并按 `404001` 拒绝，人工办理与现有回执路径不受影响，门禁仍为 `GATE_PENDING`

### Requirement: MQ-06 列表分页与逐页验权

`listQuotaAccounts` SHALL 使用 `limit` + `cursor` 游标分页、稳定排序，游标绑定查询身份、过滤条件、权限修订与首读水位；`getQuotaBalance` 不分页且不含 `limit`/`cursor`。查询前后均须核验当前授权修订，任一可见汇总变化 MUST 要求从第一页重查，不以滞后副本或缓存快照代替当前权限。

#### Scenario: 分页期间权限降级
- **WHEN** 第一页返回后员工组织或项目可见范围缩小，随后携带原游标请求第二页
- **THEN** 拒绝该游标并要求从第一页重查，不返回权限降级前的账户项、不部分成功

#### Scenario: 授权权威不可用
- **WHEN** 在线判权依赖不可用或返回不确定结论
- **THEN** 返回 `503002`，不按业务拒绝 `403001`、不返回成功空列表

### Requirement: MQ-07 额度耗尽与写重放错误语义

额度不足 SHALL 按适用主体返回 `429003`（项目周期额度）或 `429004`（其他额度主体），且前三位与 HTTP 状态一致；同键异参 `409002`、业务状态不允许 `409001`、`400001`/`400002`/`400003` 用于格式／缺参／非法值，凭据失效 `401001`/`401002` 并带 `WWW-Authenticate`。错误只做语义映射，MUST NOT 自行新增六位编号或为匹配编号改写 HTTP 状态。

#### Scenario: 个人与项目额度同时不足
- **WHEN** 同一调用命中的个人与项目硬账户均不足
- **THEN** 按实际耗尽主体返回已登记额度错误码，不自动换账户、不做无意义重试、不写部分 `HOLD`

#### Scenario: 同键异参申请调额
- **WHEN** 同一 `Idempotency-Key` 用于不同 `absolute_limit` 或 `input_digest`
- **THEN** 返回 `409002`，不据此推断前次申请未执行、不创建第二份 `Approval`
