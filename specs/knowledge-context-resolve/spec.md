# knowledge-context-resolve Specification

## Purpose

规定 `context` 模块只读候选解析的类别启用、可信绑定、按类限权与同进程知识端口复用，保证运行端只取得获准候选且不持久化清单。

## Requirements

### Requirement: KNC-01 只读解析契约与类别启用

`POST /internal/v1/contexts/resolve` SHALL 为只读命令，接受 `context_kind`（`TASK`/`INTERACTIVE`）、`context_ref`、`project_ref?`、`kinds`（1–3 项唯一，取值 `GLOSSARY`/`MEMORY`/`KNOWLEDGE`）、`resource_refs`（含 `KNOWLEDGE` 时 1–16 项 `Ref`，否则 `[]`）、`query`（1–2000）、`limit?`（1–50，默认 10），返回 `ContextCandidates{context_ref,items,policy_revision,expires_at}`；不发送 `Idempotency-Key` 或 `If-Match`，不返回 `Location`、`manifest_id`、游标或清单读回。未启用类别 MUST 返回 `403001`，未声明任何类别的运行端不调用本接口。

#### Scenario: 仅词库且合法空命中
- **WHEN** 可信任务启用 `GLOSSARY`，请求 `kinds:["GLOSSARY"]`、`resource_refs:[]` 且词库权威正常但无命中
- **THEN** 返回 HTTP 200、`items:[]`、`policy_revision` 与 `expires_at`，记忆与 RAGFlow 调用次数均为 0，不写业务记录

#### Scenario: 非法类别或引用形状
- **WHEN** `kinds` 为空、重复、仅选词库却提供知识 `Ref`，或缺 `resource_refs`
- **THEN** 分别返回 `400003` 或 `400002`，`data:null`，不召回未选类别

### Requirement: KNC-02 可信绑定与逐类限权

解析 MUST 核验实际主体、任务/尝试或个人会话、项目范围与当前授权，不接受正文或自报头扩权；`context_ref` 仅用于匹配可信委托所指对象。含 `KNOWLEDGE` 时按锁版执行绑定核验资源精确版本与组合资格，任一资源不可见/错版/缺绑定整次 `404001` 或 `503003`，确证不兼容 `400003`，授权或检索依赖不可用 `503002`/`503003`；MUST NOT 返回部分成功或把依赖故障当合法空。

#### Scenario: 混合类别中知识资源错版
- **WHEN** 请求含 `GLOSSARY` 与 `KNOWLEDGE`，其中一个知识 `Ref` 与可信锁版绑定不符
- **THEN** 整次返回 `404001`，不返回词库候选，不切当前版本顶替

#### Scenario: 请求未启用类别
- **WHEN** 请求 `kinds:["MEMORY"]` 但可信任务仅声明启用 `GLOSSARY`
- **THEN** 返回 `403001`，不访问记忆存储或依赖

### Requirement: KNC-03 同进程知识端口复用与候选边界

仅当请求且获准 `KNOWLEDGE` 且无该批已有节点结果时，解析 SHALL 通过同进程应用端口复用 `knowledge-access` 检索规则，不发起 HTTP 回环，不复制检索或重排服务。返回 `ContextItem{ref,kind,content,content_digest,citation_id?,priority}`，`KNOWLEDGE` 项必含 `citation_id`；`ref.digest` 为权威版本摘要，`content_digest` 只覆盖展示 `content` 的 UTF-8 字节，二者不可互代。服务不计算完整模型输入 Token、不保存上下文清单。

#### Scenario: 混合候选复用检索端口
- **WHEN** 可信任务启用并获准 `GLOSSARY` 与 `KNOWLEDGE` 且存在获准知识资源
- **THEN** 知识候选经同进程应用端口取得并带 `citation_id`，本域 HTTP 回环调用为 0，不生成清单文件

#### Scenario: 摘要覆盖不同内容
- **WHEN** 条目 `ref.digest` 与展示 `content` 的 `content_digest` 不一致或缺失任一摘要
- **THEN** 该候选不进入复用证据链，必需项阻断，不以版本相同推断正文相同

### Requirement: KNC-04 有效期与复用验权

`policy_revision` 与 `expires_at` SHALL 反映本次权威策略修订与不晚于最早授权/来源期限的时效，不授予后续读取许可。打开、注入、换接收人或恢复属于新的使用，MUST 沿原引用或条目详情在线复核当前权限、精确版本与相应摘要；仅可剔除能独立分离且确认为无权/失效的可选内容，必需证据阻断，权限依赖不可用显式失败。

#### Scenario: 候选过期后再次注入
- **WHEN** `expires_at` 已过或来源撤权，运行端试图把先前候选再次注入模型输入
- **THEN** 沿原 `citation_id` 或条目详情在线复核后阻断必需内容，不把旧 `policy_revision` 当授权凭证
