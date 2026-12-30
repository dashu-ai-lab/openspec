# Proposal

## Why

[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§11 与[企业知识服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树企业知识服务技术方案-正式版-V1.0.md>) 已将 `dashu-knowledge` 定为知识访问与企业上下文的统一宿主。[API 主分册 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树企业知识服务 API 接口详细设计-正式版-V1.0.md>) §2 定稿 13 项宿主目录、两份模块附件定稿逐字段报文，但 `dashu-knowledge` 现有 Go 代码仍是旧 Governance 两项操作（`knowledge_base_refs`/`top_k`/`filter`、硬编码 `governance-knowledge-access`），上下文 10 项候选、3 张版本/命令表与 Identity/RAGFlow 适配器均未落地。需按正式方案完成全宿主开发并保持精简分层。

## What Changes

- **BREAKING 替换旧知识访问契约**：删除 `knowledge_base_refs`、`top_k`、`language`、`filter`、`Hit`、`score`、`policy_revision`、`query_id`、`citation_ref`/`document_ref`/`document_version`/`snippet` 与 `governance-knowledge-access`，按 [知识访问附件 §6](<../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/企业知识/大树知识访问模块 API 接口详细设计 V1.0（评审稿）.md>) 与 `openapi.knowledge-v1-review.yaml` 实现 `POST /internal/v1/knowledge/retrievals`、`GET /internal/v1/knowledge/citations/{citation_id}`：输入 `resource_ids`/`query`/`project_ref?`/`limit`，输出 `Citation`/`CitationList` 与 `next_cursor:null`、UTC RFC 3339 时间、六位数字错误码；先限权后召回、返回前复核权限/精确版本/摘要、锁版绑定不信任自报、源 ACL 不可用 503002 不降级为空。
- **企业上下文只读解析**：实现 `POST /internal/v1/contexts/resolve`，按可信声明且获准的 `GLOSSARY`/`MEMORY`/`KNOWLEDGE` 类别解析，`KNOWLEDGE` 经同进程应用端口复用检索，不产生 HTTP 回环、不写清单、不持久化完整输入。
- **企业上下文维护 9 项**：实现词库列表/创建/详情/条件修改与记忆创建/列表/详情/纠正/失效，落实原 `Idempotency-Key`（同键同参恢复回执、异参 `409002`）、强 `If-Match`/`ETag`（缺头 `400002`、弱标签/通配符 `400003`、失配 `412001`）、批准绑定核对、可信源事件独立分支与失效不返正文。
- **上下文最小持久化**：按 `dashu-knowledge/database/knowledge/schema.sql`（评审稿，非冻结）落地 `glossary_version`、`memory_version`、`context_operation` 三张表，作用域组合主键、唯一当前版本、部分唯一与清理索引；知识访问零业务库，禁止跨库 SQL/外键/共享写角色。
- **单一宿主装配与直接外部适配器**：单一 `/internal/v1` 监听注入应用端口，直接实现 Identity Bearer/委托验真与 RAGFlow `/api/v1/retrieval` HTTP 适配器；13 项目录中 10 项上下文候选与 `task-materials` 交接候选在代码层完整实现，默认由显式配置开关控制注册（未联签环境不开放），不新增公开 `/api/v2` 路由。
- **代码精简与 Go 规范**：按 `cmd → application → domain → infrastructure/transport` 分层，依赖注入、窄端口、无跨层直调；满足单行 ≤120 列、函数 ≤80 行、中文有效注释 ≥30%、具名常量、表驱动 `t.Run` 测试、禁用 `gomonkey`，`go test`/`go vet`/`go test -race` 全通过。

## Capabilities

### New Capabilities

- `knowledge-access-api`：两项知识访问迁移操作的字段/报文/错误、先限权后召回、精确版本与源 ACL 复核、锁版绑定与收费模型关闭边界。
- `knowledge-context-resolve`：只读上下文候选解析的类别启用、资源引用与版本校验、同进程知识端口复用、策略修订与有效期。
- `knowledge-context-maintenance`：词库与记忆九项维护的原键幂等、强条件写、批准与可信源事件、版本切换与失效不返正文。
- `knowledge-context-persistence`：三张上下文表的归属、作用域与唯一当前版本、事务边界、清理索引、敏感数据与恢复门禁。
- `knowledge-host-assembly`：单一宿主监听、13 项目录与候选配置开关、Identity/RAGFlow 直接 HTTP 适配器、公共请求号/追踪/错误头与 Go 质量门禁。

### Modified Capabilities

无。[`control-panel-api-contract`](<../../specs/control-panel-api-contract/spec.md>)、[`workflow-definition-api`](<../../specs/workflow-definition-api/spec.md>) 与 [`artifact-db`](<../../specs/artifact-db/spec.md>) 仅作公开投影与门禁对齐依赖，本变更不改其要求。

## Impact

- 代码范围：`dashu-knowledge`（`cmd`、`internal/knowledge-access`、`internal/context`、`internal/platform`、`database/knowledge/schema.sql`、`openapi.knowledge-v1-review.yaml` 只读对齐、Go 测试与静态检查脚本）；不改 `dashu-document` 正式方案、API 主分册与两份模块附件。
- 契约基准：[企业知识服务 API 主分册 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树企业知识服务 API 接口详细设计-正式版-V1.0.md>) §1–§5、[知识访问附件](<../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/企业知识/大树知识访问模块 API 接口详细设计 V1.0（评审稿）.md>) §6、[企业上下文附件](<../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/企业知识/大树企业上下文模块 API 接口详细设计 V1.0（评审稿）.md>) §1–§5、[上下文技术附件](<../../../dashu-document/01-技术方案/模块附件/企业知识/大树企业上下文模块技术方案 V1.0（评审稿）.md>)、[代码组织与分层规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) §5、[接口与事件设计规范 V1.3](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>)、[平台统一错误码规范 V1.2](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>)、[OpenSpec 约束 V1.0](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)。
- 已确认的用户裁决（2026-12-29）：实现全部 13 项宿主操作与三张上下文表；破坏性替换旧 Governance 契约、不留旧字段别名；直接编写 Identity/RAGFlow HTTP 适配器而非仅定义失败关闭端口；Open Questions 按默认方案定版（见 [设计 D12](design.md#d12-待定项的定版口径用户确认采用默认方案)：失败关闭/默认阻断固定为实现口径，责任域实际受众、绑定事实、配置值、证明与签认列为门禁首份交付物，不代签）。
- 需登记而不静默改写的冲突与门禁：`KN-G1`–`KN-G5`（受众/动作/委托、运行绑定与维护线规、精确正文复现、成果交接、候选启用与收费模型）与 `KDB-Q1/Q2/Q7`、`KDB-G1`–`G5` 仍为待决／`GATE_PENDING`，`P0-14-*`/`P1-14-*`/`REL-11/12` 不因代码交付提级；知识访问附件 §6.1 `400003` 条件栏缺「确证不兼容组合」（按行为段实现并登记待 KN-G2 同步）；主分册 §3 的旧 `dashu-ai-services/...` OpenAPI 链接已失效，实际文件为 `dashu-knowledge/openapi.knowledge-v1-review.yaml`；`context_operation` 为设计侧推断表名且 `fk_count=0`（交 `KDB-Q4`）；`database/knowledge/schema.sql` 仍是「评审稿、非冻结」，不作为生产空库初始化入口。
