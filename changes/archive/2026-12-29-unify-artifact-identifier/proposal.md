## Why

[总体方案 V3.5](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11.1 的 12 个核心部署单元中，只有统一成果的工程标识写 `dashu-artifact-service`；其余 11 个均为 `dashu-<领域>`，复用扩展 `dashu-authz`／`dashu-approval`／[`dashu-audit`](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>)／`dashu-context`／`dashu-scheduler` 也无 `-service` 后缀。该差异不是笔误：[成果技术方案 §2.1](<../../../../dashu-document/01-技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) 原写「本机分组目录，不改变既有模块标识」，历史链条为[归档变更 `implement-unified-artifact-service`](<../2026-12-28-implement-unified-artifact-service/design.md>)、能力 `unified-artifact-service`、机器稿 `artifact-service.openapi.draft.yaml`、Go module `dashu-ai/artifact-service` 与进程 `artifact-service`。2026-12-29 用户裁决「统一为 `dashu-artifact`」，选择在服务工程尚未落地（成果仓只有 `database/artifact/schema.sql` 评审稿）时收敛工程标识，避免后续实施再改名。按 [OpenSpec 约束 V1.0](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1，工程标识属正式部署口径，需独立变更登记差异，不得静默全局替换。

## What Changes

- **AID-01 唯一权威与设计分层**：以总体方案 V3.5 §2/§2.0.1/§11.1、成果技术方案 §2.1/§2.2、[归档索引](<../../../../dashu-document/归档索引.md>)与 OpenSpec 约束 §1 为唯一基准；本变更只裁决工程标识形态与同步边界，不改任何业务行为、数据模型或接口语义。
- **AID-02 工程标识唯一形态**：统一成果部署单元工程标识为 `dashu-artifact`，与其余 11 个 `dashu-<领域>` 一致；原 `dashu-artifact-service` 只在归档四件套与历史复测记录中作历史证据保留。
- **AID-03 现行材料同步清单**：同步总体方案 3 处、成果方案 2 处、成果 API 分册 1 处、领域 API 公共约定 2 处、归档索引现行行 2 处、[控制面目标机器稿](<../../../dashu-control-plane/openapi.control-v2-target.yaml>) 8 处、[交接机器稿](<../../../dashu-control-plane/openapi.control-v2-handoff-review.yaml>) 6 处、[生成脚本](<../../../dashu-control-plane/generate_control_protocol.py>) 6 处与成果库 SQL 头部 1 处；`x-target-domain-service`／`x-target-deployment-unit`／`x-target-domain-owners`／`x-target-deployment-units` 的值随工程标识同步，不改方法、路径、字段、Schema、错误码或操作计数。
- **AID-04 目录、变更与能力名**：`dashu-artifact-service/` 改名为 `dashu-artifact/`；活跃变更 `2026-12-29-dashu-artifact-service-db` 改为 `2026-12-29-dashu-artifact-db`，能力目录 `artifact-service-db/` 改为 `artifact-db/`，四制品内的路径、变更 ID、能力名与相对链接同步；SQL DDL 正文、17 张表、242 字段与 242 条逐字段中文行上注释不变。
- **AID-05 历史证据边界**：归档 `openspec/changes/archive/` 全部四件套、[归档索引 :63](<../../../../dashu-document/归档索引.md>) 的 CLI 复核补记、[directory-delivery-db 实测行](<../2026-12-29-dashu-directory-delivery-db/design.md>)、[接口评审状态清单](<../../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 的历史复测记录与 `.workbuddy/memory/` 不改；工程内部 Go module `dashu-ai/artifact-service`、进程 `artifact-service`、`cmd/artifact-service/` 与能力名 `unified-artifact-service` 保留。
- **AID-06 不改动项与门禁**：不改 12 个核心部署单元、13 逻辑库／7 工程标识计数、控制面公开 V1.0.10、成果 API 分册字段与报文、[result-api `R1`–`R8`／`RA-G1`–`RA-G5`](<../2026-12-28-result-api/design.md#open-questions>)、`Q3`／`Q6` 送审状态、`P0-BG`／`REL-05` 与既有 `ASDB-*`、`RDDB-*`、`DDDB-*` 门禁；只交付提案、设计、增量规格、静态核验口径、任务清单与差异登记，不编写业务代码、不执行迁移／回填／角色重授／正式空库初始化，不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行，增量规格不并入 `openspec/specs/`。

## Capabilities

### New Capabilities

- `artifact-identifier-unification`：统一成果部署单元工程标识的唯一形态、现行材料同步清单、目录／变更／能力名改法、历史证据与工程内部命名边界、校验口径与阶段门禁，覆盖「工程标识叫什么、哪些引用必须同步、哪些历史证据不动」的可判定口径。

### Modified Capabilities

无。既有 `control-panel-api-contract`、`workflow-definition-api` 与已归档的 `unified-artifact-service`、`result-api`、`artifact-service-db` 能力仅作为命名来源与口径依赖，其正式要求不变；本变更不合并进 `openspec/specs/`。

## Impact

涉及总体方案 V3.5 §2/§2.0.1/§11.1、成果技术方案 §2.1/§2.2、成果 API 分册文首、领域 API 公共约定 §目录表、归档索引现行行、控制面两份目标／交接机器稿与生成脚本、目录 `dashu-artifact/`、活跃变更 `2026-12-29-dashu-artifact-db` 四制品及 `dashu-artifact/database/artifact/schema.sql` 头部。历史归档四件套、历史复测记录、验收结论与 Case 状态不改；`openspec validate` 的既有 WARNING 与退出码状态由本变更如实登记，不借改名销项。
