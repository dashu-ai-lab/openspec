# Design

## Context

动机见 [proposal.md](proposal.md#why)。本设计记录现状、约束与技术裁决，不重复规格条款。

- 权威基准：[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§8/§11/§11.1、[企业知识服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树企业知识服务技术方案-正式版-V1.0.md>) §1–§7、[企业上下文技术附件](<../../../dashu-document/01-技术方案/模块附件/企业知识/大树企业上下文模块技术方案 V1.0（评审稿）.md>) §1–§5、[API 主分册 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树企业知识服务 API 接口详细设计-正式版-V1.0.md>) §1–§5、[知识访问附件 §6](<../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/企业知识/大树知识访问模块 API 接口详细设计 V1.0（评审稿）.md>)、[企业上下文附件 §1–§5](<../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/企业知识/大树企业上下文模块 API 接口详细设计 V1.0（评审稿）.md>)、[公共约定](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树领域服务 API 公共约定-正式版-V1.0.md>)、[接口与事件设计规范 V1.3](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>)、[平台统一错误码规范 V1.2](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>)、[代码组织与分层规范 §5](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#5-go-代码与单元测试约束>)、[OpenSpec 约束 V1.0](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)。
- 现状：`dashu-knowledge/go.mod` 仅声明 `module dashu-knowledge`、`go 1.24.0`，无第三方依赖；`internal/knowledge-access` 有 3 个文件（约 550 行 Go + 213 行测试），实现旧 Governance 两项操作（`knowledge_base_refs`/`top_k`/`language`/`filter`、`citation_ref`/`document_ref`/`document_version`/`snippet`、`score`/`policy_revision`/`query_id`、受众 `governance-knowledge-access`、强制 `X-Task-Delegation` 头）；`openapi.knowledge-v1-review.yaml`（1093 行，2 路径/2 `operationId`）已是新正式字段；`database/knowledge/schema.sql`（236 行，3 表/56 字段/28 约束/14 索引，标「评审稿，非冻结」）已存在；无 `cmd`、无 `context` 代码、无 Identity/RAGFlow/PostgreSQL 适配器。
- 门禁状态：[归档 knowledge-api](<../archive/2026-12-28-knowledge-api/design.md#关键反例与实施门禁kn-g1g5>) 的 `KN-G1`–`KN-G5` 与[归档 improve-dashu-knowledge-db](<../archive/2026-12-29-improve-dashu-knowledge-db/design.md#差异登记与门禁移交>) 的 `KDB-Q1/Q2/Q4/Q7`、`KDB-G1`–`G5` 均待决／`GATE_PENDING`；13 项宿主目录中 2 项迁移操作为设计基线，10 项上下文候选与 1 项 `task-materials` 交接候选默认禁用；`P0-14-*`/`P1-14-*`/`REL-11/12` 未测或阻塞。
- 用户裁决（2026-12-29）：全量实现 13 项宿主操作与 3 张上下文表；破坏性替换旧契约、不留兼容别名；直接编写 Identity/RAGFlow HTTP 适配器。

## Goals / Non-Goals

**Goals:**

- 以单一宿主、清晰分层、窄端口与依赖注入实现 13 项宿主操作与 3 张最小持久化表，代码精简可维护。
- 两项知识访问迁移操作严格对齐 `openapi.knowledge-v1-review.yaml` 与知识访问附件 §6，失败关闭、不伪造片段/摘要/引用。
- 直接对接 Identity 与 RAGFlow HTTP 适配器，上游故障按责任映射为已登记六位错误码；候选路由由显式配置默认关闭。
- 全部手写 Go 代码满足 04 §5 行列/注释/常量/测试约束，`go test ./...`、`go vet ./...`、`go test -race ./...` 通过。

**Non-Goals:**

- 不修改正式技术方案、API 主分册、两份模块附件、`openapi.knowledge-v1-review.yaml` 与 `database/knowledge/schema.sql` 的权威裁决；不新增公开 `/api/v2` 路由或控制面能力。
- 不执行生产空库初始化、回填、角色重授或 `check_layout.py` 门禁豁免；评审稿 SQL 不作为生产基线。
- 不代责任域签认 `KN-G1`–`KN-G5`、`KDB-Q1/Q2/Q4/Q7`、`KDB-G1`–`G5`；不启用未验收收费检索模型、不勾选 `P0-14-*`/`P1-14-*`/`REL-11/12`、不宣称真实联验或生产放行。

## Decisions

### D1 单一权威与破坏性契约替换

以正式技术方案与 API 附件为唯一契约，删除 `internal/knowledge-access` 的旧 Governance 字段与 `governance-knowledge-access` 受众，按 `Citation`/`CitationList` 重写领域模型与全部单测；不改 `openapi.knowledge-v1-review.yaml` 来迁就旧实现。新契约 `resource_ids`（1–16 唯一）、`query`（1–2000）、`project_ref?`、`limit`（1–50，默认 10）、`next_cursor:null`、`updated_at` UTC RFC 3339、`document.digest` 为 `sha256:` 加 64 位小写十六进制。失败体固定三字段信封、`data:null`，错误码取 05 规范并满足 `floor(code/1000) == HTTP 状态`。**取舍／备选：** 保留旧字段双轨兼容会与知识访问附件 §6「不留旧草案别名」冲突并制造两套审计口径，故按用户裁决不选。

### D2 分层结构与依赖注入

目录按 `cmd/knowledge`（配置校验、装配与 HTTP 监听）→ `internal/application`（用例、端口与事务边界）→ `internal/domain`（纯校验、版本状态、摘要与规范化规则）→ `internal/infrastructure`（Identity/RAGFlow HTTP 适配、PostgreSQL 仓储、请求号/追踪）→ `internal/transport`（HTTP 路由、信封、错误与响应头）组织；两个业务模块 `knowledge-access` 与 `context` 在同一组合根装配，各自领域与仓储独立，共享 `platform` 基础适配。应用层定义窄端口：`Authenticator`、`ResourceAuthority`、`RetrievalIndex`、`CitationProjection`、`BindingAuthority`、`GlossaryStore`、`MemoryStore`、`OperationStore`、`ApprovalAuthority`、`SourceEventAuthority`。基础设施实现端口并由 `cmd` 注入；`domain` 不导入 `transport`/`infrastructure`，`transport` 不直接操作数据库，模块间只经应用端口调用、无 HTTP 回环。**取舍／备选：** 沿用现有单包 `knowledgeaccess` 直接堆入 13 项操作会形成超长文件与跨层直调，违反 04 §1/§5，故不选。

### D3 13 项目录全实现与候选配置开关

按主分册 §2 注册 13 项 `(method, path)`：2 项知识访问迁移操作常开；`POST /internal/v1/contexts/resolve`、9 项词库/记忆维护与 `GET /internal/v1/task-materials` 在代码层完整实现，由 `Config.EnableContextCandidates` 与 `Config.EnableTaskMaterialsHandoff` 显式控制挂载，二者默认 `false`。`task-materials` 交接分支只返回本域明确可证的材料事实或 `503003`，不聚合其他来源、不替代 BFF。启动配置校验受众、动作、外部基址、超时与数据库 DSN，缺失即拒绝启动（不回退演示凭据）。**取舍／备选：** 无条件注册候选会在 `KN-G1`–`KN-G5` 未销项时把未冻结接口暴露为生产能力；只实现 2 项又与用户全量裁决冲突，故采用「代码完整实现 + 默认关闭」双轨隔离。

### D4 Identity 直接 HTTP 适配器与信任边界

`IdentityClient` 以 HTTPS 调用 Identity 验真端口，核验短期 Bearer 的宿主受众、服务身份、环境、租户、主体与精确动作；`X-Task-Delegation` 按 OpenAPI 为条件必填：代员工/任务时须验真签名委托，存在等效可信身份绑定时可省略该头，BFF 不转发桌面令牌。受众值与逐操作动作枚举由配置注入并在启动时校验非空，未登记受众或动作一律拒绝（`401001`/`403001`）；Identity 不可达映射 `503002`，令牌确证过期 `401002`，401 带 `WWW-Authenticate: Bearer`。租户、环境、主体只取认证结果，请求体与自报头不得扩权；上游错误原文与凭据不写入日志。**取舍／备选：** 继续硬编码 `governance-knowledge-access` 并强制委托头既违背旧受众待联签口径，也与新 OpenAPI「等效绑定可省」冲突，故不选。

### D5 RAGFlow 直接 HTTP 适配器与检索链路

`RAGFlowClient` 调用锁定版本的 `/api/v1/retrieval`：按可信资源版本解析 dataset/document 范围，`question` 映射查询文本，使用服务端锁定检索方式、候选窗口、阈值与混合权重，不接收客户端厂商配置。检索用例顺序执行：① 认证与动作核验；② `BindingAuthority` 取可信锁版绑定并核对请求资源版本，缺绑定/错版阻断；③ `ResourceAuthority.PermitSearch` 核验资源发现/使用权限与源 ACL，授权文档集合为空则零召回返回 `[]`；④ 组合资格预检，确证不兼容 `400003`、能力不可核 `503003`；⑤ 每个可共同检索组仅调用一次 RAGFlow，保留原生排序，仅跨兼容组统一排序；⑥ 返回前逐条按当前主体、精确版本与摘要复核，片段失效在原窗口内按序补位并应用最终 `limit`；⑦ 任一必需依赖失败整次 `503002`/`503003`/`504001` 或 `502001`，绝不降级空数组。收费 Embedding/Rerank/生成路线维持关闭，出站结果未知只按原调用标识查证。

### D6 只读上下文解析与同进程端口复用

`contexts/resolve` 用例校验 `context_kind`/`context_ref` 与可信委托绑定、`kinds` 1–3 项唯一、`resource_refs` 与 `KNOWLEDGE` 一致性、`limit` 每类上限；仅按可信声明且获准的类别读对应存储，未启用类别 `403001`。含 `KNOWLEDGE` 且无该批已有节点结果时，同进程调用 `knowledge-access` 检索应用端口并附 `citation_id`，不启 HTTP 回环。`ContextItem.ref.digest` 为权威版本摘要、`content_digest` 为展示 `content` 的 UTF-8 字节 SHA-256，严格分离；响应只带 `policy_revision` 与 `expires_at`，不返回 `Location`/`manifest_id`/游标，不创建清单表。**取舍／备选：** 让 `context` 复制 RAGFlow 调用会形成第二套限权与重排逻辑，故不选。

### D7 维护用例、原键幂等与条件写

词库与记忆维护统一经 `OperationStore` 同事务保存状态、规范化 `request_digest`、稳定 `receipt`、最小 `audit_intent` 与可选原外部调用坐标。写顺序固定为「当前权限 → 原键与原摘要查证 → 首次写比较强 `If-Match` → 批准绑定核对 → 原子条件写并切换唯一当前版本」，批准消费未知只按原坐标查证；`Idempotency-Key` 域为租户＋环境＋可信调用方＋操作＋原键，`X-Request-ID` 不作幂等凭证。强 `If-Match` 仅接受单个带双引号标签，缺头 `400002`、弱标签/通配符/列表 `400003`、失配 `412001`；同键异参 `409002`。可信源事件仅对记忆失效开放，须核验实际源权威与可证修订，独立部分唯一索引去重，不替代在线验权与批准。失效与新版本事务内清除旧当前标记，普通读与失效回执不返回历史正文。

### D8 三表 PostgreSQL 持久化与事务边界

以 `database/knowledge/schema.sql`（评审稿，非冻结）为结构输入，使用 `database/sql` + `pgx/v5/stdlib`（锁定版本写入 `go.mod`/`go.sum`）实现仓储；`context` 使用独立数据库、所有者与最小运行角色，`knowledge-access` 不持有数据库连接。事务由应用用例划边界，仓储仅提供事务能力，不把 `sql.Tx` 或 `*sql.DB` 传入 `domain`；外部 Identity/RAGFlow/审批调用一律在事务外。作用域组合主键 `(environment_ref, tenant_id, ...)`、唯一当前版本部分唯一索引、同范围同语言有效词项部分唯一索引、`CONFIRMED` 回执 CHECK、摘要格式 CHECK、数组形状 CHECK 与 `source_event_id` 部分唯一索引均在 SQL 兜底；保留 `fk_count=0` 与清理前导索引。启动不执行 DDL、不回填；正式建库与角色分离待 `KDB-Q1/Q2/Q7`、`KDB-G2` 裁决后由 DBA 执行。

### D9 请求号、追踪、错误与限额

`transport` 中间件统一分配/校验 `X-Request-ID`（1–128，`^[A-Za-z0-9_.:-]+$`）、回传 `Cache-Control: no-store` 与 `Content-Type`；按 W3C 信任策略提取 `traceparent`/`tracestate`，无效则重建，追踪只作诊断。三字段信封成功 `code:0`/`message:"success"`、失败六位码 + 安全文案 + `data:null`；405 无正文带 `Allow`；401 带 `WWW-Authenticate: Bearer`；429/503 可带 `Retry-After`。请求体 64 KiB 上限、10 秒总截止、类内/跨类条数与响应字节分别量测，不静默截断必需材料，冲突顺序登记待 `KN-G5`。结构化日志仅含 `request_id`、`trace_id`、步骤与脱敏关联标识，不记录查询原文、摘录、令牌或密钥。

### D10 Go 规范落地与测试分层

全量手写 Go 先 `gofmt`，再以静态检查脚本核验每行 ≤120 列（Tab 按 8 列）、每函数 ≤80 物理行、有效中文注释 ≥30%、业务常值具名常量；错误码、边界值、超时、载荷上限、HTTP 状态等集中声明于 `internal/platform/specconst`。测试采用表驱动 `t.Run`，通过构造函数注入 Fake/Stub 替代 Identity、RAGFlow、审批与数据库，禁用 `gomonkey`；覆盖主路径、失败、权限、幂等、并发与撤权。每组任务自带对应测试与检查，不堆积到最后；`go test ./...`、`go vet ./...`、`go test -race ./...` 全通过。

### D11 设计冲突登记与默认阻断（需责任域确认，不静默改写）

| 编号 | 冲突或不合理点 | 本实现处理 | 责任域与默认阻断 |
|---|---|---|---|
| C1 | `KN-G1` 未登记实际受众与动作；现有代码硬编码 `governance-knowledge-access` 且强制 `X-Task-Delegation`，与 OpenAPI `required:false`（等效绑定可省）矛盾 | 受众/动作配置化并启动强校验；委托按条件必填验真；未登记值拒绝，Identity 故障 `503002` | Knowledge/Identity/BFF 联签；未销项不宣称迁移或旧受众兼容生效 |
| C2 | `KN-G2` 锁版绑定权威、兼容组合取证与缺绑定错误口径未定 | `BindingAuthority` 端口取可信上下文，缺绑定/错版阻断不切当前版；确证不兼容 `400003`、能力不可核 `503003` | Engine/Harness/Definition/资源管理/Knowledge；不新增版本查询或通用验权 |
| C3 | `KN-G3` `Citation.excerpt` 与候选 `content` 逐字节复现规则未联签；`document.digest` 不是片段正文摘要 | 分离 `ref.digest` 与 `content_digest`，缺证不复用受限内容，不机械合并摘要 | Knowledge/源/运行端固定正反向量；版本相同不推断正文相同 |
| C4 | `KN-G4`/`K6` 成果逐 slot 来源与 `task-materials` 归属/分片水位未定 | 交接候选代码完整实现但默认关闭，不替代 BFF 聚合 | Harness/Engine/成果/控制面/任务中心；不发布知识来源机器契约 |
| C5 | `KN-G5` 收费检索模型未验收；64 KiB/10 秒与多项上限冲突顺序待定 | 收费路线关闭；各上限分开量测，显式错误不静默裁剪 | Knowledge/Identity/Higress/计量/公共契约；候选不写成冻结阈值 |
| C6 | `KDB-Q1/Q2/Q7` `knowledge` 库名与 13 库归属映射、DCG `Q3` 承接未签认；SQL 标「评审稿、非冻结」 | 按现有 `schema.sql` 实现仓储，不执行 DDL/迁移、不并入统一入口、不新增第 14 库结论 | 知识服务＋数据库负责人；未签认不生产建库 |
| C7 | `KDB-Q4`/`IDB-Q1` `context_operation` 为设计侧推断表名、`fk_count=0`、`Ref` 三字段压单列无编码契约 | 保持 3 表与 `fk_count=0`，引用完整性由条件写与权威 API 校验 | 知识服务＋数据库负责人；不冻结物理命名或补 FK |
| C8 | 知识访问附件 §6.1 错误表 `400003` 条件栏未列「确证不兼容组合」（设计复审已记观察项） | 按行为段返回 `400003`，登记待 `KN-G2` 同步文案，不改正式附件 | 知识访问契约责任方；不改字段或线规 |
| C9 | 主分册 §3 指向 `../../../dashu-ai-services/knowledge/dashu-knowledge/openapi.knowledge-v1-review.yaml` 的链接已失效 | 对齐工作区实际 `dashu-knowledge/openapi.knowledge-v1-review.yaml`，不静默改写正式分册 | API 主分册维护方；登记链接待修 |

### D12 待定项的定版口径（用户确认采用默认方案）

**2026-12-29 用户裁决「Open Questions 按默认方案处理」：以下为送审口径，不是责任域签认。** 原 `KN-Q1`–`KN-Q4`、`KDB-Q8` 不再悬置，收敛为可执行设计结论：能由本变更决定的一律固定为失败关闭/默认阻断实现；只能由责任域提供的实际受众值、绑定事实、配置值、证明与签认材料明确列为门禁首份交付物。定版不改变规格行为、所选方案与任务分组，不填责任域结论、不新增或勾选任务、不产生部署/身份/验收证据；候选默认关闭，静态核验不提级验收 Case。

| 编号 | 本轮采用的默认方案结论 | 落地载体 | 责任域须提交的首份材料 | 启用状态与对应门禁 |
|---|---|---|---|---|
| `KN-Q1` | 宿主受众与逐操作动作由配置注入并启动强校验，未登记值拒绝；委托按条件必填验真、等效可信绑定可省；不宣称旧受众兼容或迁移生效 | [D4](#d4-identity-直接-http-适配器与信任边界)、KNH-01/KNH-02、任务 1.4/2.2 | Knowledge/Identity/BFF 逐操作受众值、动作枚举、委托签发验真、错误投影与旧调用清单 | `KN-G1` `GATE_PENDING`；缺登记或验真不可用时 `401001`/`403001`/`503002`，不回退硬编码受众或桌面令牌 |
| `KN-Q2` | 锁版证据只取可信执行上下文并在实际解析检索路径核实，不接受请求自报；缺绑定/错版阻断不切当前版；确证不兼容 `400003`、能力不可核 `503003`；不新增版本查询或通用验权入口 | [D5](#d5-ragflow-直接-http-适配器与检索链路)、KNA-03、任务 2.4 | Engine/Harness/Definition/资源管理/Knowledge 的绑定权威、资源修订、组合资格证据与缺绑定精确错误口径 | `KN-G2` `GATE_PENDING`；缺证一律阻断，不读当前版顶替 |
| `KN-Q3` | `ref.digest` 与 `content_digest` 双轨分离，`document.digest` 不作片段正文摘要；版本相同不推断正文相同，缺可验证对端不复用受限内容 | [D1](#d1-单一权威与破坏性契约替换)/[D6](#d6-只读上下文解析与同进程端口复用)、KNA-04/KNC-03、任务 2.5/5.3 | Knowledge/源/运行端的对端复现规则、固定正反向量、摘要覆盖范围与 `excerpt`/`content` 字节等同规则 | `KN-G3` `GATE_PENDING`；缺证只剔除可独立分离可选项，必需项阻断 |
| `KN-Q4` | 批准消费未知只按原键查证、不重复消费；假源事件不绕开条件写与在线验权；各候选上限分开量测、不静默截断必需材料；未验收收费检索路线关闭 | [D7](#d7-维护用例原键幂等与条件写)/[D9](#d9-请求号追踪错误与限额)、KNM-04/KNH-05、任务 4.4/4.5/6.3 | 审批权威/源/Identity 的批准绑定与消费未知线规、源事件承载与乱序重放、上限冲突顺序，以及 Higress/计量的受管路由、计价上界与归因证据 | `KN-G2`/`KN-G5` `GATE_PENDING`；未知不标成功、候选上限不写成冻结阈值 |
| `KDB-Q8` | 保持 3 表、`fk_count=0`、`schema.sql` 评审稿非冻结；启动不执行 DDL/迁移/回填，隔离空库仅作设计侧自洽证据；正式建库、角色隔离与同条件复测另案 | [D3](#d3-13-项目录全实现与候选配置开关)/[D8](#d8-三表-postgresql-持久化与事务边界)、KNP-01/KNP-04、任务 3.1–3.3 | 知识服务/数据库负责人的库名与 13 库归属签认、物理命名与 `Ref` 编码契约、保留窗口与清理阈值，以及 `grants/`、`TASK_TEST_DATABASE_DIR`/`TASK_TEST_POSTGRES_DSN` 复测证据 | `KDB-Q1/Q2/Q4/Q7`、`KDB-G1`–`G5` 全 `GATE_PENDING`；未签认不并入统一入口、不宣称结构冻结 |

**定版 ≠ 解除 ≠ 启用。** [D11](#d11-设计冲突登记与默认阻断需责任域确认不静默改写) 的 C1–C9 只作为责任域承接的冲突登记保留；用户本地审核、责任域签认与真实联验分别记录、互不替代。全部门禁维持 `GATE_PENDING`，`P0-14-*`/`P1-14-*`/`REL-11/12` 状态不变。

## Risks / Trade-offs

- [Risk] 用户裁决为全量 13 项与直接 HTTP 适配器，但 `KN-G1`–`KN-G5` 未销项 → [Mitigation] 候选代码完整实现而注册默认关闭，受众/动作/外部基址全部配置化且启动强校验；静态通过与组件测试不提级任何门禁或验收 Case。
- [Risk] RAGFlow 锁定版本的阈值、混合权重、重排与候选窗口须按实际验证 → [Mitigation] 检索配置由服务端权威注入，不在请求体透传厂商字段；上游响应不符契约映射 `502001`，收费模型保持关闭。
- [Risk] 直接 Identity 适配器若受众/动作登记滞后导致全量请求拒绝 → [Mitigation] 严格配置校验与明确 `401001`/`403001`/`503002` 分类，不回退硬编码旧受众或接受桌面令牌。
- [Risk] 原键幂等与强 `If-Match` 在并发下破坏唯一当前版本 → [Mitigation] 数据库部分唯一索引与 `CONFIRMED` 回执 CHECK 兜底，事务内切换当前标记，外部调用在事务外，未知按原键查证。
- [Risk] 评审稿三表未签认即被误作生产基线 → [Mitigation] SQL 保持「评审稿、非冻结」标注，启动不执行 DDL，不写迁移/回填，正式建库与角色隔离归 `KDB-G2`。
- [Risk] 旧契约字段被消费者继续使用 → [Mitigation] 按用户裁决 BREAKING 替换并无别名，影响清单与 `400001` 拒绝行为写入提案与规格。

## Migration Plan

1. **骨架与公共底座**：建立 `go.mod` 依赖与 `cmd`/`application`/`domain`/`infrastructure`/`transport` 分层、配置与常量、请求号/追踪/信封/错误映射；保留并迁移现有单测主题到新契约。
2. **知识访问迁移操作**：实现 `Citation`/`CitationList` 契约、Identity 与 RAGFlow 直接适配器、锁版绑定与源 ACL 用例、精确引用复核，补齐表驱动反例与竞态测试。
3. **上下文持久化与维护**：按 `database/knowledge/schema.sql` 适配三张表，实现词库/记忆九项维护、原键幂等、强条件写、批准与源事件分支；以隔离 PostgreSQL 空库复核约束、幂等与清理路径（不作为生产同条件复测）。
4. **只读解析与交接候选**：实现 `contexts/resolve` 与应用端口复用、`task-materials` 候选分支；接入显式配置开关并验证默认关闭/显式开启两态。
5. **质量门禁与严格校验**：执行格式、行宽/函数长度/中文注释比例/具名常量静态检查，`go test ./...`、`go vet ./...`、`go test -race ./...`，`openspec validate dashu-knowledge-dev --strict`，核对 13 项目录与 OpenAPI 一致性。
6. **回退与放行边界**：全部改动限于 `dashu-knowledge` 仓，按任务组小步提交可逐组 revert；候选开关默认关闭即安全回退，不触发数据库迁移或生产变更。真实联验与放行按[04 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>)、[知识访问附件验收](<../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/企业知识/大树知识访问模块 API 接口详细设计 V1.0（评审稿）.md#模块验收与待决事项>)与 `KN-G1`–`KN-G5`／`KDB-G1`–`G5` 门禁逐组收证后另行执行。

> **无未决项**：原 Open Questions 已按用户裁决在 [D12](#d12-待定项的定版口径用户确认采用默认方案) 收敛为默认方案定版口径；门禁状态与责任域首份材料按该节，不改变规格、方案与任务分解。
