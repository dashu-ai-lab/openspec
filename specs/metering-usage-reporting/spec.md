# metering-usage-reporting Specification

## Purpose

规定用量汇总、列表、详情与员工聚合只读投影的授权与统计口径，使历史归因、唯一调用去重、未知与确认事实分开呈现，且权限或数据源不可用时不被伪装成零用量。

## Requirements

### Requirement: MU-01 四项用量操作与信封边界

宿主 SHALL 提供 `getUsageSummary`、`listUsage`、`getUsage`、`listEmployeeUsage` 四项私有读取；`getUsageSummary`/`getUsage` 不分页且 MUST NOT 接受 `limit`/`cursor`，`listUsage`/`listEmployeeUsage` 必带 `limit` + `cursor` 语义。成功为 `code:0`、`message:"success"`、`data`，列表用 `data.items` 空数组 `[]`、无下一页时 `data.next_cursor:null`；`invocation_id` 为 1–128 字符 `^[A-Za-z0-9_.:-]+$` 的不透明标识，不限定 UUID，并拒绝 `.`/`..` 完整路径段。

#### Scenario: 用量详情与恢复读取同 URI 分语义
- **WHEN** 同一 `GET /internal/v1/usage/invocations/{invocation_id}` 分别由获权报表读取主体和恢复读取主体请求
- **THEN** 按受众与动作路由到不同处理器，前者返回 `UsageDetail` 用量投影，后者只由 `/reservation` 子资源读取权威预占状态，两者不共用 Schema、不相互覆盖注册

#### Scenario: 非法标识与非分页接口带分页参数
- **WHEN** `invocation_id` 为 `.`、`..`、`bad/id` 或超 128 字符，或对 `getUsage` 传入 `limit`/`cursor`
- **THEN** 返回 `400003` 或 `400001`，不查询数据库、不归一化后另指对象

### Requirement: MU-02 UTC 账期、筛选与游标上限

用量查询 SHALL 以 UTC 左闭右开区间、`from`/`to` 必填且最长 31 天；`listEmployeeUsage` 的 `limit` 为 1–100（默认 50）、`cursor` 1–2048、`employee_query` 1–256 字符且不得截断或按样本差值处理，`channel` 取 `HARNESS/DIFY/WORKER/GATEWAY/WORKFLOW`。游标 MUST 绑定查询身份、权限修订、完整查询条件与首读水位，验签前不解析载荷。

#### Scenario: 员工查询长度边界
- **WHEN** `employee_query` 分别为 128、129、256、257 个多字节字符，或区间跨 32 天
- **THEN** 前三者按长度与字符规则正常校验并进入授权，257 字符与超长区间分别按 `400003` 拒绝，不静默截断查询文本或压缩时间窗

#### Scenario: 游标被跨身份复用
- **WHEN** 员工 A 的签名游标由员工 B 或不同权限修订、不同筛选条件的请求携带
- **THEN** 拒绝该游标并返回 `400003`/`403001`，不按载荷中的偏移返回他人范围的数据

### Requirement: MU-03 查询级与逐对象授权交集

查询 MUST 在访问数据库前核验受众、独立动作、可信租户／环境与查询级授权修订，逐对象再按当前可见性过滤后才聚合；返回数据前复核授权修订，变更期间 MUST NOT 返回部分数据。对象不可见与不存在统一 `404001`，授权权威不可用 `503002`，计量源不可用 `503003`；员工撤权或授权降级 MUST NOT 由历史回执或旧委托恢复可见性。

#### Scenario: 对象验权失败不读取分项
- **WHEN** 某 `invocation_id` 的对象级决策为不可见，或权限修订在读取期间变化
- **THEN** 前者不反序列化 Token／成本分项且返回 `404001`；后者整次拒绝并要求重查，不返回已读到的部分对象

#### Scenario: 授权服务不可用
- **WHEN** 在线权限权威超时或返回不确定结论
- **THEN** 返回 `503002`，不降级为仅凭租户／员工放行、不返回成功空列表或全零指标

### Requirement: MU-04 唯一调用聚合与状态映射

统计 SHALL 按 `invocation_id` 去重；多账户预占／结算 MUST NOT 增加 `invocation_count` 或供应商费用推断；`invocation_count` 含未出站预占，`physical_call_count` 只凭可信终态出站证据，`unknown_count`、`token_unknown_count`、`cost_unknown_count` 分别按唯一调用各计一次。`RECONCILING` 仅在用量投影映射为 `UNKNOWN` 并保留原占额；`RESERVED/UNKNOWN` 的 `settled` 必须为 `null`，`occurred_at` 不为空。

#### Scenario: 同调用命中多个硬账户
- **WHEN** 一次物理调用有个人与项目两个账户的 `HOLD` 与结算分录
- **THEN** 该调用只计一次 `invocation_count`，费用不从多账户扣减推算，明细的 `reserved`/`settled` 各账户一致后才确认额度

#### Scenario: 状态与必填字段矛盾
- **WHEN** 列表项声明 `RESERVED` 却带非空 `settled`，或 `RESERVED` 的 `occurred_at` 为 `null`
- **THEN** 静态与运行时校验均拒绝该报文，不按零值补齐、不改判为 `SETTLED`

### Requirement: MU-05 确认、估算与未知分离

Token 数、调用次数、金额与不同币种 MUST 作为独立单位；`NOT_APPLICABLE` 不得携带 Token 分项，`CONFIRMED` 当且仅当总量已确证，分项非负且零使用证据下所有分项为零。确认与估算金额按币种分列，`cost_state=UNKNOWN` 且 `costs:[]` MUST NOT 表示零成本；缓存／推理分项仅按供应商明确计费含义使用、不重复并入总量；`Measurement` 缺失表示证据缺失而非零值。

#### Scenario: 无货币证据的汇总
- **WHEN** 隔离数据尚无独立货币费率或对账证据
- **THEN** `costs` 保持 `[]`、`cost_state` 为 `UNKNOWN`、`cost_unknown_count` 按唯一调用计一次，不把预算单位推断为币种或填零

#### Scenario: 分项与总量冲突
- **WHEN** 已验真回执的 `token_state` 为 `CONFIRMED` 但总量缺失，或 `NOT_APPLICABLE` 带非零 Token 分项
- **THEN** 拒绝该测量事实且不进入统计，不重复计入总量、不以推算值补齐

### Requirement: MU-06 员工聚合、目录数据源与 M-07 边界

`listEmployeeUsage` SHALL 按 `employee_id` 唯一升序分组并显示已授权目录给出的 `display_name`；缺员工 ID MUST NOT 构造虚假分组。对无可信数据源的合法筛选（`model_ref`、`org_ref`、`channel`、`employee_query`）MUST 显式失败关闭，不能忽略后扩大范围，也不能用计量库可读的逻辑模型替代实际模型。`PARTIAL`/`ESTIMATED` 增强费用状态与独立诊断属 M-07 未冻结增量，默认关闭、不向旧客户端输出新枚举。

#### Scenario: 合法筛选没有可信数据源
- **WHEN** 请求带 `model_ref` 或 `employee_query`，而实际模型／员工目录数据源未获授权接入
- **THEN** 返回 `503003` 且不执行更宽范围的聚合，不把筛选当空条件、不返回显示名为空的虚构员工行

#### Scenario: 增强费用状态未启用
- **WHEN** M-07 开关为 `false` 且同一调用出现已确认、估算与未知分项
- **THEN** 基础投影只按现行枚举与字段返回，不输出 `cost_state=PARTIAL`、不启用独立诊断下钻，门禁仍为 `GATE_PENDING`

### Requirement: MU-07 诊断独立授权与不泄露账务正文

诊断入口 MUST 独立授权且不计入 18 项业务操作；报表与诊断 MUST NOT 返回账本正文、供应商原始报文、明文凭据、模型／工具正文或敏感全文日志，只披露获准的本域关联引用。诊断与增强报表 MUST NOT 替代 P0-BG 对原 `invocation_id` 的权威查证，也不改变 `REL-05` 财务证据门禁。

#### Scenario: 请求报表附带账本正文
- **WHEN** 调用方以报表或诊断接口请求返回 `ledger_refs` 对应的账项正文或供应商回执原文
- **THEN** 返回 `400003`/`403001` 且响应不含正文，不因结构性日志或追踪头放宽披露范围

#### Scenario: 以诊断结果充当放行证据
- **WHEN** 有人用诊断链接或增强报表结果主张原调用已通过 `REL-05` 财务证据门禁
- **THEN** 只登记为展示性事实，不改写原调用终态、不勾选 `BG-*`/`REL-*` Case、不解除 `GATE_PENDING`
