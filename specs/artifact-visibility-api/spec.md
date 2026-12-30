# artifact-visibility-api Specification

## Purpose

规定成果元数据、逻辑 head 决定与访问票据的当前权限判定和来源限制，使员工读链只依据任务中心已接纳的确切版本与在线可见性，不把提交成功、当前 head 或旧票据当作授权事实。

## Requirements

### Requirement: AVI-01 08–12 操作与读取必要条件

宿主 SHALL 提供 `listTaskArtifactVersions`、`getArtifactVersion`、`getArtifact`、`acceptArtifactHeadDecision`、`issueArtifactAccessTicket`；正式读取须同时满足确切版本具完整可信提交证明、内容可读且未销毁且归属一致、任务中心独立可见性只读端确认该尝试已接纳同一原证明和确切 Ref 且当前允许披露。

#### Scenario: 已接纳成果的普通读取
- **WHEN** 控制面 BFF 以已接纳的确切 Ref 请求成果列表或元数据
- **THEN** 在线核验当前主体、对象与来源权限后返回已授权元数据，零次调用 Engine

#### Scenario: Engine 证据端不可用
- **WHEN** 普通成果读取发生时 Engine 证据端不可用
- **THEN** 已接纳且当前允许的读取仍按任务中心可见性事实进行，不因该依赖故障伪装空列表或降级为演示数据

### Requirement: AVI-02 列表游标与隐藏边界

`listTaskArtifactVersions` SHALL 使用稳定 `cursor` 与 `limit` 默认 50、上限 100，只返回任务真实接纳的原版本及 `{id,version_id,digest,name,media_type,size_bytes}`，不返回隐藏总数、被隐藏名称、正文或底层对象定位。

#### Scenario: 权限来源故障
- **WHEN** 任务或来源权限权威不可用、返回未确证或部分结果
- **THEN** 按责任域返回 `503002`／`503003` 失败关闭，不返回合法空集 `[]` 伪装完整列表

#### Scenario: 游标越权探测
- **WHEN** 游标来自另一主体、项目或权限修订，或 `limit` 超过 100
- **THEN** 拒绝该次分页，不通过空洞推测被隐藏对象

### Requirement: AVI-03 确切版本与当前授权 head

`getArtifactVersion` SHALL 只返回指定不可变版本元数据，`getArtifact` 只返回当前明确获准 head 的元数据；不得用 head 冒充历史版本、按时间挑选版本，或在 head 失效时降级到其他对象；`DEBUG`、取消、过期未接纳、未知及隔离调试批次不作为正式成功成果可见。

#### Scenario: 尚无获准 head 的逻辑成果
- **WHEN** 逻辑成果已提交版本但首个 head 决定未完成
- **THEN** `getArtifact` 不返回按时间排序挑选的版本，也不虚构 head 状态

#### Scenario: 指定历史版本
- **WHEN** 请求指定 `version_id` 且当前权限允许
- **THEN** 返回该确切版本元数据，不以当前 head、旧票据或普通运行详情替代

### Requirement: AVI-04 head 决定 CAS 与原回执

`acceptArtifactHeadDecision` SHALL 由任务中心在独立终态接纳事务之后发出，按 `decision_ref`、原 `Idempotency-Key`、`expected_head_ref`（首次明确为 null）、`new_head_ref`、`accepted_task_id`、`accepted_attempt_id` 锁外核验已接纳准确 Ref、原决定绑定、当前来源／项目权限与可读性，锁内按统一锁序 CAS 并同事务原子提交终结回执。

#### Scenario: CAS 冲突或同键异参
- **WHEN** 期望 head 与当前不符，或同一原决定键携带不同参数
- **THEN** 分别持久 `409001` 冲突回执或返回 `409002`，不二次推进 head、不改写第一次决定回执

#### Scenario: 普通续改调用方补造决定
- **WHEN** 非任务中心决定身份或普通续改请求试图推进 head
- **THEN** 返回 `403001`，不按提交时间自动推进、不提升普通读取权限

### Requirement: AVI-05 访问票据绑定与绝对截止

`issueArtifactAccessTicket` SHALL 以原 `Idempotency-Key` 绑定确切 `version_id`、`digest`、唯一 `READ|DOWNLOAD` 动作、当前主体、设备与项目范围，返回 `200 {url,expires_at,artifact}`；URL 由已批准固定 HTTPS 浏览入口构建，不是可单独转让的 bearer 秘密或对象存储直链，原绝对截止永不续长。

#### Scenario: 同键重放
- **WHEN** 同参以原票据签发键重放，或原确定过期且仍获权查证
- **THEN** 每次都重新在线验权后返回原回执，或 `409001` 且无旧 URL，不自动换键、不追认另一动作

#### Scenario: 私有动作证据缺失
- **WHEN** A4 私有回执不能证明同一原动作、URL、原绝对截止与确切 Ref，或动作与票据错绑
- **THEN** 不向控制面转交 URL，公开 `Ticket` 仍保持原三字段且不增加字段

### Requirement: AVI-06 来源记录与撤权传播

成果服务 SHALL 在封存时按文件 slot 锁定真实来源清单与摘要并纳入 `manifest_digest`／`request_digest`，默认 `FOLLOW_SOURCE`；混合来源逐项在线确认，任一来源撤权即阻断对应整份成果的列表、详情、票据、HEAD、Range、下载与续改，已发票据不豁免；`INDEPENDENT` 不得由成果服务、任务所有者或执行端自行指定。

#### Scenario: 仅撤权一项来源
- **WHEN** 任务权限不变但 `FOLLOW_SOURCE` 的某一适用来源被撤权
- **THEN** 立即阻断相应成果的全部读侧入口，不删除原提交证明、不把任务成功改为失败

#### Scenario: 来源归因不可确定
- **WHEN** 无法确定细粒度归因、来源证据不可用或要求以空来源冒充无外部数据
- **THEN** 按全部实际来源并集保守约束或失败关闭；空外部来源只由任务中心窄执行事实端出可信证明

### Requirement: AVI-07 续改与不可变历史分支

续改 SHALL 经既有 `previewTask`／`continueTask` 绑定父任务、原成果确切 `id/version_id/digest` 与已确认预览摘要，逐次核验原版本当前读取和 `continue` 资格；新尝试创建自己的新提交键，新版本带确切 `parent_version_id`，原版本、权限、旧 token 与计量账本不复制。

#### Scenario: 并发同父续改
- **WHEN** 同一父版本产生多个获准的新尝试版本
- **THEN** 各自形成不可变历史分支，仅治理显式接纳且满足 head 比较条件才推进 head，不静默 last-writer-wins 覆盖

#### Scenario: 以旧尝试原键直接写新成果
- **WHEN** 调用方复用原 `submission_key`、旧 token 或旧尝试试图获得新成果写许可
- **THEN** 拒绝并只按新尝试与新的原键域受理，不因续改静默扩大模型、工具或读取权限

### Requirement: AVI-08 控制面消费归属

控制面 19–21 的 `listTaskArtifacts`／`getArtifact`／`issueArtifactTicket` SHALL 只转换已授权元数据及票据，不传文件正文、不新增路由、不改公开 Schema 的 121 项基线；成果服务不因控制面演示示例、目标契约或当前 head 放宽自身读权判定。

#### Scenario: BFF 请求代理成果正文
- **WHEN** 控制面或客户端要求 BFF 代理、长期缓存或转存成果正文
- **THEN** 拒绝该路径，正文只经受管内容入口按票据逐次核权读取

#### Scenario: 以运行详情代替确切版本
- **WHEN** 调用方以普通运行详情、旧票据或当前 head 代替已接纳的确切 Ref
- **THEN** 拒绝读取，不回查 Engine 当前可用性替代已持久接纳事实
