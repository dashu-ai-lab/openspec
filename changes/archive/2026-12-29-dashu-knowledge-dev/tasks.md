# Tasks

> 范围与门禁：按[提案](proposal.md)与[设计](design.md)实现全部 13 项宿主操作、3 张上下文表与直接 Identity/RAGFlow HTTP 适配器；破坏性替换旧 Governance 契约，候选注册默认关闭。每完成一组须运行该组对应测试与 `openspec validate dashu-knowledge-dev --strict`；`KN-G1`–`KN-G5`、`KDB-Q1/Q2/Q4/Q7`、`KDB-G1`–`G5` 与 `P0-14-*`/`P1-14-*`/`REL-11/12` 不因代码交付提级。

## 1. 组合根、分层骨架与公共底座

- [x] 1.1 建立 `cmd/knowledge`、`internal/application`、`internal/domain`、`internal/infrastructure`、`internal/transport` 与 `internal/platform` 目录，锁定 `go.mod`/`go.sum` 依赖（`pgx/v5/stdlib` 等），验证 `go build ./...` 通过且 `domain` 不导入 `transport`/`infrastructure`。
- [x] 1.2 在 `internal/platform/specconst` 集中声明六位错误码、HTTP 状态、边界值、超时、64 KiB 请求与 10 秒截止等待名常量，按 `KN-H03` 实现 `X-Request-ID` 校验/生成、`Cache-Control: no-store`、W3C `traceparent`/`tracestate` 接续与重建、无正文 `405`+`Allow`、401 `WWW-Authenticate` 及 `429/503` `Retry-After`；验证 `internal/platform/transport_test.go` 表驱动测试覆盖缺失/重复/非法请求号、405、追踪重建与错误码状态等式。
- [x] 1.3 实现统一三字段信封（`code:0`/`message:"success"`/`data` 与失败 `data:null`、安全文案）及错误映射，删除旧 Governance 模型与 `governance-knowledge-access` 受众；迁移现有 `http_test.go` 的授权、版本、失败关闭与参数校验主题到新契约，验证 `go test ./internal/platform/... ./internal/knowledge-access/...` 通过且无旧字段命中。
- [x] 1.4 实现启动配置校验（宿主受众与逐操作动作白名单、外部基址、超时、数据库 DSN、候选开关默认 `false`），缺项即拒绝启动且无演示凭据回退；验证 `cmd/knowledge/config_test.go` 覆盖缺受众/空动作/缺省开关与非法 DSN 场景。

## 2. 知识访问迁移操作与 Identity/RAGFlow 适配器

- [x] 2.1 在 `internal/domain/knowledge` 定义 `Citation`/`DocumentVersion`/`CitationList` 与请求边界校验（`resource_ids` 1–16 唯一、`query` 1–2000、`project_ref?`、`limit` 1–50 默认 10、`next_cursor:null`、UTC RFC 3339、`sha256:` 摘要、未知字段拒绝），验证表驱动测试覆盖合法空、17 个重复 ID、`limit=51`、超长查询、旧字段与非 UTC 时间。
- [x] 2.2 实现 `IdentityClient` 直接 HTTP 适配器，校验宿主受众、服务身份、环境、租户、主体与精确动作，按条件必填验真 `X-Task-Delegation`（等效可信绑定可省），映射 `401001`/`401002`/`403001`/`503002`/`502001`/`504001` 且不转发桌面令牌；验证 `httptest` 表驱动测试覆盖缺委托、错受众、过期、上游不可用与错误原文不外传。
- [x] 2.3 实现 `RAGFlowClient` 直接 HTTP 适配器，按可信资源版本映射 dataset/document、`question` 与服务端锁定检索配置，按兼容组各调用一次并校验响应结构；验证 `httptest` 测试覆盖同组一次召回、异构组合不比较分值、坏响应映射 `502001` 与超时 `504001`。
- [x] 2.4 实现检索用例与 `BindingAuthority`/`ResourceAuthority`/`CitationProjection` 端口：先认证与锁版绑定核验，再源 ACL 与授权文档集合确证（空集合零召回），召回前组合资格预检，返回前逐条复核权限/精确版本/摘要并在原窗口补位；验证 `internal/application/knowledge/retrieval_test.go` 覆盖自报资源 ID 阻断、错版 `404001`、不兼容 `400003`、能力不可核 `503003`、源 ACL 故障 `503002` 与片段补位。
- [x] 2.5 实现 `GET /internal/v1/knowledge/citations/{citation_id}` 精确引用复核用例，每次在线核验资源权限、当前文档 ACL 与原精确版本，撤权/失效 `404001`、依赖故障 `503002`/`503003`，不返回旧摘录或替换当前版；验证 `internal/application/knowledge/citation_test.go` 覆盖撤权、错版、权威不可用与不泄露隐藏对象。
- [x] 2.6 以 `openapi.knowledge-v1-review.yaml` 为只读基准做静态字段/状态/错误码核对，验证两项路径、请求/响应字段、13 类错误码与公开投影一致且无旧 Governance 别名。

## 3. 上下文持久化与三表仓储

- [x] 3.1 核对 `dashu-knowledge/database/knowledge/schema.sql` 仍为「评审稿、非冻结」且含 3 表/56 字段/56 条中文注释/28 约束/14 索引/0 FK，不修改 DDL 正文、不执行生产 DDL 或回填；验证静态计数与行上注释逐字段 0 缺漏。
- [x] 3.2 以 `database/sql` + `pgx/v5/stdlib` 实现 `glossary_version`、`memory_version`、`context_operation` 仓储与事务能力，作用域组合主键、唯一当前版本、部分唯一索引、摘要格式、`CONFIRMED` 回执与 `source_event_id` 去重由 SQL 兜底；验证隔离 PostgreSQL 空库正反例覆盖双当前版本、双 ACTIVE 词项、非法摘要、CONFIRMED 无回执、重复事件与同键异参。
- [x] 3.3 实现清理前导索引对应查询与代表性 `EXPLAIN` 核对（`invalidated_at`/`expires_at`/`created_at`），不建专用失效队列或反向清单索引，不将结果宣称生产同条件复测；验证索引命中与 0 新增表。
- [x] 3.4 实现 `knowledge-access` 零业务库约束静态检查，确认无 `database/sql`/`pgx` 导入、无 DSN 或凭据进入知识访问包；验证 `go vet ./...` 与静态断言通过。

## 4. 词库与记忆维护九项

- [x] 4.1 在 `internal/domain/context` 定义 `Ref={id,version_id,digest}`、`GlossaryEntry`、`MemoryEntry`、`Page<T>` 与 `scope_kind` 枚举、强 `If-Match`（单带双引号标签）、`Idempotency-Key`、批准与可信源事件规则；验证表驱动测试覆盖弱标签/通配符/列表、缺头、互斥内容与 `null` 拒绝。
- [x] 4.2 实现词库 `GET`/`POST /glossary-entries`、`GET`/`PATCH /glossary-entries/{entry_id}` 用例：同范围同语言规范化词项唯一、创建 `201`+`Location`+强 `ETag`、内容修改与单独失效互斥、版本同事务切换、失效回执不含 `definition`/`synonyms`；验证 `internal/application/context/glossary_test.go` 覆盖重复词项、混改 `400003`、条件失配 `412001` 与失效正文隔离。
- [x] 4.3 实现记忆 `POST`/`GET /memory-entries`、`GET /memory-entries/{entry_id}`、`/corrections`、`/invalidations` 用例：`content_ref` 与 `content` 恰一、`confidence` 0..1 十进制字符串、`expires_at` UTC RFC 3339、可信员工确认短文本可省 `source_ref` 并同事务生成来源 Ref、纠正沿用范围/期限/置信度；验证 `internal/application/context/memory_test.go` 覆盖互斥、无证外部引用、纠正与失效不返正文。
- [x] 4.4 实现 `OperationStore` 原键幂等与批准消费核对：先权限再原键与原摘要查证，同键同参恢复原回执、异参 `409002`、提交未知只按原键查证；共享范围核验 `approval_ref` 绑定与消费未知，不重复消费；验证表驱动测试覆盖回执丢失恢复、异参、批准未决与撤权后重放不返旧正文。
- [x] 4.5 实现记忆可信源失效独立分支：仅源权威与可证源修订可触发，自报 `source_event_id`、错修订与乱序重放不绕开条件写与在线验权；验证反例测试与 `uk_memory_version_source_event` 去重断言。

## 5. 只读上下文解析与同进程端口复用

- [x] 5.1 实现 `POST /internal/v1/contexts/resolve` 用例：校验 `context_kind`/`context_ref` 与可信委托绑定、`kinds` 1–3 项唯一、`resource_refs` 与 `KNOWLEDGE` 一致性、`limit` 每类上限、类别启用与项目匹配；验证 `internal/application/context/resolve_test.go` 覆盖非法类别 `400003`、未启用 `403001`、缺 `resource_refs` `400002` 与合法空 `items:[]`。
- [x] 5.2 实现按启用类别解析与依赖隔离：未选类别不读其存储或依赖，仅词库不访问记忆与 RAGFlow；混合类别中知识错版/不可见整次 `404001`、组合不兼容 `400003`、依赖故障 `503002`/`503003`，不部分成功；验证调用计数断言与 0 业务写入。
- [x] 5.3 实现 `KNOWLEDGE` 经同进程应用端口复用检索并返回带 `citation_id` 的 `ContextItem`，分离 `ref.digest` 与 `content_digest`，响应仅含 `context_ref`/`items`/`policy_revision`/`expires_at`，无 `Location`/`manifest_id`/游标；验证 HTTP 回环计数为 0、摘要互换被拒与复用缺证阻断。

## 6. 交接候选、13 项目录与配置开关

- [x] 6.1 实现 `GET /internal/v1/task-materials` 交接候选分支：只提供本域可证材料事实或显式依赖错误，不聚合其他来源、不替代 BFF 公开聚合、不发布知识来源机器契约；验证隔离环境显式开启时返回事实或 `503003`，未开启时不注册。
- [x] 6.2 在 `cmd/knowledge` 装配单一 `/internal/v1` 监听与 13 项 `(method, path)` 路由，两项迁移操作常开，10 项上下文候选与交接候选受 `EnableContextCandidates`/`EnableTaskMaterialsHandoff` 控制且默认 `false`；验证默认启动仅两项可达、开启后 13 项无重复、无公开 `/api/v2` 路由与模块独立监听。
- [x] 6.3 实现 64 KiB 请求体与 10 秒总截止，分别量测类内/跨类条数与响应字节，多上限同时命中显式报错不静默截断必需材料；验证超限与组合命中反例测试。

## 7. 代码规范、质量门禁与静态核验

- [x] 7.1 对全部手写 Go 执行 `gofmt` 与静态检查脚本，验证每行 ≤120 列、单函数 ≤80 物理行、有效中文注释 ≥30%、业务常值具名化且无散落魔幻数字，输出可复验统计。
- [x] 7.2 验证分层依赖与生产装配静态断言：`domain` 不导入 `transport`/`infrastructure`、`transport` 不直接操作数据库、无 `gomonkey` 依赖、生产入口无 Mock/示例数据/固定凭据，所有外部依赖经构造函数注入。
- [x] 7.3 在 `dashu-knowledge` 运行 `go test ./... -count=1`、`go vet ./...` 与 `go test -race ./... -count=1` 全部通过，验证表驱动 `t.Run` 覆盖主路径、失败、边界、权限、幂等、并发与撤权。

## 8. 集成核验与证据记账

- [x] 8.1 按[04 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>)准备可重复执行的隔离联调入口：自动注册隔离租户/两员工/可见范围不同的资料、角色、项目、授权与测试额度，自动补齐前置流程，沿用同一真实业务对象执行检索→引用读回→解析→维护→撤权→复测→收尾并记录请求号、操作号与断言；候选路由仅在配置显式开启的隔离环境执行，未具备外部授权/收费模型/权威环境时精确登记阻塞，不伪造成功。
- [x] 8.2 执行 `openspec validate dashu-knowledge-dev --strict` 与 `openspec status --change dashu-knowledge-dev`，核对 4 类制品与 5 个能力增量规格、13 项目录与 OpenAPI/附件字段逐项一致、D11 冲突登记表与 D12 默认方案定版口径及门禁移交状态完整，形成合并请求所需变更 ID、规格链接、校验输出与测试证据台账；未完成或受阻的适用 Case 保持未勾选。

## Workflow follow-up

- 评审通过后按 `/opsx:apply` 实施；提交前按[07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)执行严格校验与原条件复测。
- 完成且证据满足门禁后使用 `/opsx:archive dashu-knowledge-dev` 归档；增量规格是否并入 `openspec/specs/` 按归档时确认执行，不因归档解除 `KN-G1`–`KN-G5`、`KDB-Q1/Q2/Q4/Q7` 与 `KDB-G1`–`G5`。
