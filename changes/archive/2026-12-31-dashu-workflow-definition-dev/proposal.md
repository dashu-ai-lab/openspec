# Proposal

## Why

[总体技术方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2 把 `dashu-workflow-definition` 定为 12 个核心后端部署单元之一，[工作流定义服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树工作流定义服务技术方案-正式版-V1.0.md>)、[API V1.0 正式版（32 项）](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>)、[联合契约归档](<../archive/2026-12-28-workflow-definition-api-joint-contracts/>) 与[库表设计归档](<../archive/2026-12-29-dashu-workflow-definition-db/>) 已完成设计侧定稿；但工程侧没有 `*-dev` 全宿主开发变更（其余 8 个工程均已归档 `-dev`），立项时 `dashu-workflow-definition` 是 2026-12-22 从 gitee `kaiwu-workflow-definition` 导入的**迁移前综合工程旧实现**（53 个 Go 文件，仅作迁移前基线计数，见 [design.md](design.md) D2），模块边界、DSL 校验与封存／交接口径均未与现行正式版契约对齐，且当时无开发线证据台账、门禁登记与四级证据分级。本变更按同一 `-dev` 口径以现行契约为准重建全宿主实现，不复用迁移前实现作为事实来源。

## What Changes

- **单一组合根与分层装配**：按技术方案 §1/§2 归位组件目录、空间与定义、校验与封存、发布交接四个模块；同宿主经调用方定义的应用端口直连、领域与仓储独立，跨宿主使用私有 HTTP/可靠消息；不承担运行、节点调度、任务终态、对象授权表、活动发布绑定或批准决定；外部权威未确认时明确错误，不兜底假数据。
- **组件定义库与声明语法**：按 §2A、§2B 实现类型／版本／配置／行为／表单的唯一声明、代码节点与固定动作工具节点、画布实例与资源引用及连线、组件声明语法 V1；组件定义是类型，画布节点是一次配置，执行器负责运行；通用工具节点选择获批的 MCP 版本与动作。
- **草稿、校验与封存**：按 §2C、§4.1 实现设计态空间、成员、归属、唯一草稿、封存版本、操作回执及生命周期门禁；同一套图／端口／变量／依赖／能力规则只读校验，封存独立复核并锁版，封存不改变草稿状态、不覆盖历史；引擎确认处理器与环境、资源权威确认版本及权限，企业上下文类别仅按显式配置封存，无法证明静态多库组合兼容时不放行。
- **发布交接与共管**：按 §4.2、§4.3、§4.4 实现发布意图、下游键及操作回执，受理／交接／生效分别确认，交接确认不等于发布生效；团队共管的个人空间、共享空间、应用迁入与空间权限不复制草稿；设计态无需 task/attempt。
- **契约与两库口径**：以 API 主分册正式版（32 项）及 `openapi.workflow-definition*.yaml` 为唯一字段与报文正文；`database/{workflow_definition,workflow_component_catalog}` 按唯一 SQL 入口只读对齐，禁止跨领域 SQL、外键、共享写角色、跨领域事务或通用跨模块权限。
- **质量门禁与证据**：候选默认关闭、`GATE_PENDING` 台账、四级证据分级（模拟／真实组件集成／隔离端到端／正式验收）、六类冲突登记、静态检查与开发线台账（`docs/evidence-baseline.md`、`docs/fixture-blockers.md`、`docs/gate-pending.md`、`docs/conflict-register.md`）；静态校验、隔离联调与严格校验不作责任域联签、真实联验或生产放行证据。

## Capabilities

### New Capabilities

- `workflow-definition-contract-api`：宿主路由目录与 32 项契约分域装配、统一信封与六位错误码、可信身份与公共头、幂等键与强 `If-Match`／`ETag`、严格解码与载荷/分页上限、依赖失败关闭与错误分级。
- `component-catalog-declaration`：组件类型／版本／配置／行为／表单唯一声明、组件声明语法 V1、代码节点与固定动作工具节点、画布实例与资源引用/连线、历史兼容与配置实例。
- `design-space-governance`：设计态空间、成员与归属、唯一草稿、个人/共享空间、应用迁入与空间权限、封存不覆盖历史、设计态无 task/attempt。
- `draft-validation-seal`：同一套图/端口/变量/依赖/能力规则的只读校验、封存独立复核与锁版、引擎处理器与环境确认、资源版本与权限确认、企业上下文显式配置与静态多库组合兼容性门禁。
- `publication-handoff`：发布意图、下游键与操作回执、受理/交接/生效分别确认、交接确认不等于发布生效、未知回执显式待核对。
- `workflow-definition-host-assembly`：单一组合根与配置校验、分层/窄端口/模块名、两库独立归属与唯一 SQL 入口、事务幂等与恢复裁决、候选默认关闭与门禁台账、质量门禁与四级证据分级、冲突登记与门禁移交。

### Modified Capabilities

无。[`workflow-definition-api`](<../../specs/workflow-definition-api/spec.md>)、[`control-panel-api-contract`](<../../specs/control-panel-api-contract/spec.md>) 与 [`artifact-db`](<../../specs/artifact-db/spec.md>) 仅作为契约与门禁对齐依赖，本变更不改其要求；该主规格 `## Purpose` 占位符属既有主规格 WARNING，另案处理。

## Impact

- 代码范围：`dashu-workflow-definition`（`go.mod`／`go.sum`、组合根、`cmd/workflow-definition*`、`internal/{transport,application,domain,infrastructure,bootstrap}`、Go 测试与静态检查脚本、`docs/` 开发线台账）；`database/{workflow_definition,workflow_component_catalog}` 作为唯一 SQL 命名口径仅只读对齐；不改后端其他仓库，不改写 `openspec/specs/` 主规格正文。
- 契约基准：[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§5.5.2/§11/§11.3、[工作流定义服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树工作流定义服务技术方案-正式版-V1.0.md>) §1–§6（含 §2A/§2B/§2C）、[Workflow Definition API V1.0 正式版](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>)、[联合契约归档](<../archive/2026-12-28-workflow-definition-api-joint-contracts/>)、[库表设计归档](<../archive/2026-12-29-dashu-workflow-definition-db/>)、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、[02 数据库设计规范](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)、[04 代码组织与分层规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)、[07 OpenSpec 规范驱动开发约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)。
- 沿用既有开发裁决口径：[归档 identity-dev](<../archive/2026-12-31-dashu-identity-dev/proposal.md>)、[归档 rd-dev](<../archive/2026-12-31-dashu-rd-dev/proposal.md>)、[归档 metering-dev](<../archive/2026-12-30-dashu-metering-dev/proposal.md>) 的四件套、6 个能力增量规格、六类冲突登记、「定稿与启用分离／移交 ≠ 解除 ≠ 启用」与候选默认关闭；`prompt.md` 沿用同一模板。
- 需登记而不静默改写的冲突与门禁：迁移前综合工程 `kaiwu-workflow-definition` 的模块名／`migrations/` 旧路径／旧 DSL 结构与现行正式版的差异逐项登记，不以改写方案正文消除；[02 §1](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) 的 `<库名>.sql` 旧入口表述与现行唯一 `database/<库名>/schema.sql` 口径、`dashu-ai-services` 迁移前拓扑路径引用，按[状态清单 §统一 SQL 入口四层分工](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)及 knowledge `C-04` 同类裁决登记；W1 11 项与目标增量 2 项的送审状态差、静态多库组合兼容性证据缺项单列为阻塞。缺真实组件夹具、arm64 原生同条件复测、责任域联签与生产放行一律单列为阻塞或 `GATE_PENDING`，不提级证据、不勾选销项。
