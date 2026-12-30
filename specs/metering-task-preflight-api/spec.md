# metering-task-preflight-api Specification

## Purpose

规定任务预算只读预检与当前费率读取的边界，使任务中心在首次准入前获得可判定的覆盖与价格事实，而不产生预占、发送资格或历史结算所需的当前价格依赖。

## Requirements

### Requirement: MP-01 两项预检操作与统一响应形态

宿主 SHALL 以 `POST /internal/v1/task-budget-checks` 与 `GET /internal/v1/task-tariffs/current` 提供 `checkTaskBudget`、`getCurrentTaskTariff`，仅由固定任务宿主叶证书的 `taskPeer` mutualTLS 访问。成功 MUST 返回三字段信封 `code:0`、`message:"success"`、`data`，失败返回六位已登记错误码、`data:null`；每次响应带 `X-Request-ID` 与 `Cache-Control: no-store`，路径匹配但方法不支持时 `405` 无正文且带 `Allow`、上述两响应头。裸 JSON 与 `http.Error` 纯文本错误 MUST NOT 再出现。

#### Scenario: 当前费率读取成功
- **WHEN** 持有正确叶证书的调用方以 `GET /internal/v1/task-tariffs/current?tenant_id=...&environment_ref=...` 请求
- **THEN** 返回 HTTP 200 与三字段信封，`data` 为含 `scope`、`unit`、`price_version`、`effective_at`、`ends_at`、`resources` 的 `Tariff`，响应带 `X-Request-ID`、`Cache-Control: no-store`，不返回裸 `TariffVersion`

#### Scenario: 方法不匹配或错误形态
- **WHEN** 对 `/task-budget-checks` 用 `GET`，或预检因参数非法被拒绝
- **THEN** 前者 `405` 无正文并带 `Allow: POST` 与两响应头；后者返回 `400003` 且 `data:null`，不以纯文本 `http.Error` 代替错误码

### Requirement: MP-02 预算预检三态与只读边界

`checkTaskBudget` SHALL 在只读事务中按「覆盖、一致性、可用」三段判定 `AVAILABLE`/`INSUFFICIENT`/`UNKNOWN`；只查看当前账户与账本快照，MUST NOT 分配预算、产生账本记录、预占额度或授予模型发送资格。`UNKNOWN` 表示权威确认覆盖不足或数据不一致，不等价于数据库故障；缺少必要权威事实 MUST NOT 返回 `AVAILABLE`，且响应不返回个人／项目余额或内部账户 ID。

#### Scenario: 缺员工或必需项目账户
- **WHEN** 估算所需资源在获权范围内没有对应的 `PRINCIPAL` 账户，或有项目却缺 `PROJECT` 账户
- **THEN** 返回 `data.status=UNKNOWN`，不把缺失当无限额、不返回 `AVAILABLE`、不做无意义重试

#### Scenario: 账本汇总不一致
- **WHEN** 只读投影检测到账本非负性或账户一致性被破坏
- **THEN** 返回 `UNKNOWN` 并保留诊断引用，不修复账本、不将其归类为 `503001` 数据库不可用

### Requirement: MP-03 预检输入校验与信任边界

请求 SHALL 接受 `tenant_id`、`environment_ref`、`employee_id`、`unit`、`groups`、`estimates` 与可选 `project_id`，并拒绝未知字段、拼接 JSON、超 64 KiB 正文；`unit` ≤32、`groups` ≤100 且不重复、`estimates` 按 `resource` 唯一且数量在契约上限内、单位估计值为非零定点字符串。租户／环境 MUST 与部署绑定和可信上下文比对，不接受代理转发身份头替代实际握手证书。

#### Scenario: 估算重复资源与超长正文
- **WHEN** `estimates` 含两个相同 `resource`、超出数量上限，或正文超过 64 KiB、含拼接 JSON
- **THEN** 返回 `400003`/`400001`，不执行只读投影、不静默合并重复估算

#### Scenario: 租户环境与绑定不符
- **WHEN** 请求 `tenant_id`/`environment_ref` 与部署绑定不一致，或改用 HTTP 头自称任务宿主
- **THEN** 返回 `403001`，不以 `set_config` 或代理头绕过 mTLS 叶证书绑定

### Requirement: MP-04 当前费率生效窗口与围栏唯一性

`getCurrentTaskTariff` SHALL 只接受 `tenant_id`、`environment_ref` 各恰一次且无其他查询参数、无请求体，按 `effective_at ≤ 权威读取时点 < ends_at` 选取唯一有效费率版本；`Tariff` 的资源围栏完整且去重（价格不同也算冲突），禁止缓存与回退，响应体不超契约上限。当前费率只用于预览，MUST NOT 为历史结算替换锁定价格。

#### Scenario: 时段重叠或围栏重复
- **WHEN** 同一 `resource_scope` 存在时段重叠的费率版本，或同一 `Tariff` 中围栏去重后仍有重复项
- **THEN** 判为数据冲突并返回 `503003`/`500001`，不选最新、不挑最便宜、不返回部分围栏

#### Scenario: 历史结算请求当前费率
- **WHEN** 计量对账主体试图以 `getCurrentTaskTariff` 的结果为已准入调用重新计价
- **THEN** 由结算链路拒绝并沿用原调用的不可变锁价快照，不访问费率库当前版本、不改写历史账项

### Requirement: MP-05 最小角色、追踪与故障关闭

预检与费率读取 SHALL 使用各自独立的最小权限读取角色：预算角色满足 `current_user=session_user`、非超级／建角色、`meter` schema 仅 USAGE 无 CREATE、账本与账户 RLS+FORCE RLS 且只读、无 SECDEF 可执行权；费率角色满足 `task_tariff` 仅 USAGE、`versions` 仅 SELECT、禁 UPDATE/DELETE 触发器存在。缺证书、缺配置、角色越权或依赖不可用 MUST 失败关闭，并分别映射 `401001`/`403001`/`500002`/`503001`/`503002`/`503003`。

#### Scenario: 以所有者角色启动费率读取
- **WHEN** 启动时连接的角色是 `task_tariff.versions` 的所有者或具写权限
- **THEN** 启动校验拒绝并报 `ErrUnavailable` 对应的失败关闭错误，不降级为只读缓存、不继续挂载路由

#### Scenario: 追踪上下文缺失
- **WHEN** 请求未带 `traceparent` 或带不可信上游追踪上下文
- **THEN** 入口按 W3C Trace Context 建立新追踪并回传 `X-Request-ID`，丢弃不可信 `tracestate`，不把追踪头用于身份、授权、额度或幂等判定

### Requirement: MP-06 预检不作为准入前置条件

同步 P0-BG 正常流 MUST NOT 串行调用 `checkTaskBudget`、`getCurrentTaskTariff` 或兼容分步写入口；费率库在线状态 MUST NOT 写成合并准入的前置条件，预检结果与只读快照 MUST NOT 代替准入事务内的全账户重验与锁价快照。

#### Scenario: 费率库暂时不可用时合并准入
- **WHEN** 费率库不可用但 `meter` 库与原调用锁价快照可读，受管网关提交合并准入
- **THEN** 准入按 `meter` 本地事务正常裁决，不以费率库在线为前置、不跨库写事务、不因预检服务不可用回退到分步兼容路径
