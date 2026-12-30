# knowledge-access-api Specification

## Purpose

规定 `dashu-knowledge` 两项知识访问迁移操作的请求/响应契约、授权与版本复核、依赖失败语义，确保受限知识只按当前权威事实披露。

## Requirements

### Requirement: KNA-01 两项迁移操作契约与三字段信封

宿主 SHALL 仅以 `POST /internal/v1/knowledge/retrievals` 与 `GET /internal/v1/knowledge/citations/{citation_id}` 提供知识访问，请求接受 `resource_ids`（1–16 唯一）、`query`（1–2000）、`project_ref?`、`limit?`（1–50，默认 10），成功返回 `code:0`、`message:"success"`、`data` 中的 `Citation` 或 `CitationList`（`items` 0–50、`next_cursor:null`）；`Citation` 必含 `id`、`document{id,version_id,digest}`、`title`、`excerpt`、`source_ref`、`fragment_ref`、`position`、`updated_at`（UTC RFC 3339）。旧 Governance 字段与别名 MUST NOT 出现。

#### Scenario: 按正式契约检索获准内容
- **WHEN** 受托调用方提交 `{"resource_ids":["kb-01"],"query":"整理部署手册"}` 且资源与文档获准
- **THEN** 返回 HTTP 200、三字段信封、`items` 中每项包含完整 `Citation`、`next_cursor` 为 `null`，响应带 `X-Request-ID` 与 `Cache-Control: no-store`，不返回 `score`、`policy_revision` 或 `query_id`

#### Scenario: 旧字段与越界输入被拒绝
- **WHEN** 请求含 `knowledge_base_refs`、`top_k`、`filter` 或 `17` 个重复资源 ID、`limit=51`、`query` 超 2000 字符
- **THEN** 分别返回 `400001`（未知字段/结构错误）或 `400003`（值越界/重复），`data` 为 `null`，不调用索引，不静默裁剪参数

### Requirement: KNA-02 先限权后召回与失败关闭

检索 MUST 先核验宿主受众、动作与适用委托，再确认资源发现/使用权限、源 ACL 与授权文档集合；仅所有必要检查成功后才执行一次原生召回并在返回前逐条复核权限、精确版本与摘要。资源不可见整次 `404001`，源 ACL 或授权依赖不可用 `503002`，其他必要依赖不可用 `503003`，超时 `504001`，确证不兼容组合 `400003`；任何依赖故障 MUST NOT 降级为空数组、索引结果或旧缓存。

#### Scenario: 授权文档集合为空
- **WHEN** 资源可见且授权文档集合经权威确认为空
- **THEN** 返回 HTTP 200、`items:[]`、`next_cursor:null`，RAGFlow 召回次数为 0

#### Scenario: 源 ACL 不可用
- **WHEN** 资源权限与源 ACL 权威返回不可用
- **THEN** 整次返回 `503002`、`data:null`，不发起召回，不以空列表或索引候选掩盖依赖故障

#### Scenario: 片段返回前失效
- **WHEN** 同组召回候选中个别片段在返回前复核时失效
- **THEN** 在原候选窗口内按序补位并应用最终 `limit`，不额外发起召回，不返回失效片段

### Requirement: KNA-03 锁版绑定与组合资格

对锁版执行，检索端口 SHALL 从可信执行上下文取得每个资源的预期版本并在实际解析检索路径核实，不以请求中的 `resource_ids` 或 `resource_refs` 自报作为版本凭证，也不以调用前单独版本查询代替；静态组合在配置/封存预检，动态组合在召回前核验，确证不兼容 `400003`、能力不可核 `503003`、错版或不可见 `404001`。缺可信绑定 MUST 阻断，不切当前生效版本。

#### Scenario: 请求自报资源 ID 企图替代锁版绑定
- **WHEN** 锁版任务在可信执行上下文中无绑定或绑定版本与资源当前版本不一致
- **THEN** 检索被阻断并返回 `404001` 或 `503003`，不以当前版本顶替，不发起 RAGFlow 调用

#### Scenario: 动态多库组合确证不兼容
- **WHEN** 请求包含确证不可共同检索或不可共同排序的跨组资源
- **THEN** 召回前整次返回 `400003`，不拆成部分成功，不比较异构原始分值

### Requirement: KNA-04 精确引用复核与撤权阻断

`GET /internal/v1/knowledge/citations/{citation_id}` MUST 每次按引用 ID 解析锁定文档版本、摘要与来源，并重新核验资源使用权限、当前文档 ACL 与原精确版本；不可见、精确版本失效或无法证明原内容时返回 `404001`，权限或必需依赖不可用返回 `503002`/`503003`，不返回旧摘录、不以当前版本替换、不重新召回。

#### Scenario: 检索后撤权再打开引用
- **WHEN** 检索成功后员工对来源撤权，随后以原 `citation_id` 请求读取
- **THEN** 返回 `404001`、`data:null`，不返回旧标题或旧摘录，不透露隐藏对象存在性

#### Scenario: 参数与凭据边界
- **WHEN** `citation_id` 非法、缺有效 Bearer、凭据确证过期或缺少适用委托
- **THEN** 分别返回 `400003`、`401001`、`401002`、`403001`；401 响应带 `WWW-Authenticate: Bearer`

### Requirement: KNA-05 收费检索出站关闭与诊断边界

检索接口 MUST NOT 接收厂商密钥或费用预算字段；未通过受管网关、Identity 短期凭据、计量准入与归因验收的收费 Embedding/Rerank/生成模型出站保持关闭。出站意图已登记且结果未知时只按原调用标识与输入摘要查证，不换键重发、不重跑已提交节点。结构化日志与诊断 SHALL 仅记录允许的非敏感关联标识，不记录查询原文、摘录、令牌或凭据。

#### Scenario: 请求携带厂商密钥或预算字段
- **WHEN** 检索请求体包含厂商密钥、模型配置或预算字段
- **THEN** 返回 `400001`，不触发任何出站调用，不记录请求正文

#### Scenario: 技术 Trace 未采样仍可排障
- **WHEN** 上游 `traceparent` 缺失或无效且未采样
- **THEN** 入口重建追踪上下文并回传 `X-Request-ID`，可按请求号定位调用方、可信主体、授权判定与文档版本，日志不含敏感正文
