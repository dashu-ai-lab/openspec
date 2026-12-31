# Proposal

## Why

[总体技术方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2 把 `dashu-workflow-engine` 定为 12 个核心后端部署单元之一，[工作流引擎技术方案 V1.0（正式定版 2026-12-26）](<../../../dashu-document/01-技术方案/大树工作流引擎技术方案-正式版-V1.0.md>)、[API 正式版（九项）](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树 Workflow Engine API 接口详细设计-正式版-V1.0.md>)、[库表设计归档](<../archive/2026-12-29-dashu-workflow-engine-db/>) 已完成设计侧定稿；但工程侧没有 `*-dev` 全宿主开发变更（其余 8 个工程均已归档 `-dev`），现有 `dashu-workflow-engine` 是 2026-12-22 从 gitee `kaiwu-workflow-engine` 导入的**迁移前综合工程旧实现**（104 个 Go 文件），独立部署边界、节点调度、检查点与跨实例恢复均未与现行正式版对齐，且无开发线证据台账、门禁登记与四级证据分级。方案正文明确「不代表 API 接口冻结、Graphon 候选内核获准替换、端到端验收通过或生产放行」。本变更按同一 `-dev` 口径以现行契约为准重建全宿主实现，不复用迁移前实现作为事实来源，也不宣称候选内核启用。

## What Changes

- **单一组合根与独立部署边界**：按技术方案 §3.1–§3.3 实现引擎独立部署与工程组织，经调用方定义的应用端口直连；与 Workflow Definition 按同版契约绑定执行器、按授权读取确切封存版及清单，目标环境能力与状态回流校验；不复制完整 Dify SaaS 平台，不另建审批引擎、任务协调中心或第二套企业资源权威库，不重做模型网关或知识检索内核。
- **执行图与节点调度**：按 §4.5、§5.1、§5.4 实现封存工作流驱动引擎、类型化节点、变量池、节点运行时适配、执行事件与子流程，内部执行契约与状态、核心执行调度流程；按 §5.5 处理并行分支、直接汇合与并行迭代（W3 对齐）。
- **崩溃恢复与副作用**：按 §5.3 实现检查点、崩溃恢复与副作用控制，受理、调度、恢复与跨域等待分别确认；未知回执显式待核对，不以猜测补齐运行事实。
- **集群执行与人工介入**：按 §5.6、§5.7 实现集群执行全链路的共享运行状态、节点交接与故障接管，以及人工介入从端到执行、等待、办理与同次恢复（W3 目标，须独立联签，现行 W1 协议不变）。
- **契约与两库口径**：以 API 正式版（九项）及 `openapi.workflow-engine.target.v1.yaml` 为唯一字段与报文正文；`database/{workflow_execution,workflow_checkpoint_objects}` 按唯一 SQL 入口只读对齐，禁止跨领域 SQL、外键、共享写角色、跨领域事务或通用跨模块权限。
- **质量门禁与证据**：候选默认关闭、`GATE_PENDING` 台账、四级证据分级（模拟／真实组件集成／隔离端到端／正式验收）、六类冲突登记、静态检查与开发线台账（`docs/evidence-baseline.md`、`docs/fixture-blockers.md`、`docs/gate-pending.md`、`docs/conflict-register.md`）；静态校验、隔离联调与严格校验不作责任域联签、真实联验或生产放行证据。

## Capabilities

### New Capabilities

- `workflow-engine-contract-api`：宿主路由目录与九项契约分域装配、统一信封与六位错误码、可信身份与公共头、幂等键与强校验、严格解码与载荷/分页上限、依赖失败关闭与错误分级。
- `execution-graph-scheduling`：封存工作流驱动引擎、图式工作流与类型化节点、变量池、执行事件与子流程、核心执行调度流程、并行分支/直接汇合/并行迭代。
- `runtime-state-checkpoint`：内部执行契约与状态、检查点与副作用、崩溃恢复、暂停与恢复、受理/调度/恢复/跨域等待分别确认、未知回执待核对。
- `node-adapter-binding`：节点运行时适配与处理器绑定、Definition 同版契约与目标环境能力确认、受管资源逐次授权与调用结果归因、统一资源访问边界。
- `cluster-failover`：集群执行全链路的共享运行状态、节点交接与故障接管、人工介入等待/办理/同次恢复、W3 活动运行消费等待决定的独立联签门禁。
- `workflow-engine-host-assembly`：单一组合根与配置校验、分层/窄端口/模块名、两库独立归属与唯一 SQL 入口、事务幂等与恢复裁决、候选默认关闭与门禁台账、质量门禁与四级证据分级、冲突登记与门禁移交。

### Modified Capabilities

无。[`workflow-definition-api`](<../../specs/workflow-definition-api/spec.md>)、[`control-panel-api-contract`](<../../specs/control-panel-api-contract/spec.md>) 与 [`metering-task-preflight-api`](<../../specs/metering-task-preflight-api/spec.md>) 仅作为契约与门禁对齐依赖，本变更不改其要求。

## Impact

- 代码范围：`dashu-workflow-engine`（`go.mod`、组合根 `cmd/workflow-engine`、仓根桥接文件的删除登记、`internal/{adapter,application,domain,infrastructure}`、Go 测试与静态检查脚本、`docs/` 开发线台账；现行模块仅依赖 Golang 标准库，不生成 `go.sum`）；`database/{workflow_execution,workflow_checkpoint_objects}` 作为唯一 SQL 命名口径仅只读对齐；不改后端其他仓库，不改写 `openspec/specs/` 主规格正文。
- 契约基准：[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §1.1/§2/§2.0.1/§5.5.2/§11.3/§14.10、[工作流引擎技术方案 V1.0](<../../../dashu-document/01-技术方案/大树工作流引擎技术方案-正式版-V1.0.md>) §1–§5（重点 §4.5、§5.3、§5.4、§5.6、§5.7）、[Workflow Engine API 正式版（九项）](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树 Workflow Engine API 接口详细设计-正式版-V1.0.md>)、[库表设计归档](<../archive/2026-12-29-dashu-workflow-engine-db/>) 与 [improve 归档](<../archive/2026-12-29-improve-dashu-workflow-engine-db/>)、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、[02 数据库设计规范](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)、[04 代码组织与分层规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)、[07 OpenSpec 规范驱动开发约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)。
- 沿用既有开发裁决口径：[归档 identity-dev](<../archive/2026-12-31-dashu-identity-dev/proposal.md>)、[归档 rd-dev](<../archive/2026-12-31-dashu-rd-dev/proposal.md>)、[归档 metering-dev](<../archive/2026-12-30-dashu-metering-dev/proposal.md>) 的四件套、6 个能力增量规格、六类冲突登记、「定稿与启用分离／移交 ≠ 解除 ≠ 启用」与候选默认关闭；`prompt.md` 沿用同一模板。
- 需登记而不静默改写的冲突与门禁：技术方案 §2.1 的 Dify 1.21.0 冻结源码仅为历史源码调研记录、不构成复用计划，Graphon 候选内核作为独立项目单独验证且未在总体方案 §14 获准替换；迁移前综合工程 `kaiwu-workflow-engine` 的模块名／`migrations/` 旧路径／旧执行结构与现行正式版差异逐项登记；[02 §1](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) 的 `<库名>.sql` 旧入口表述与现行唯一 `database/<库名>/schema.sql` 口径、`dashu-ai-services` 迁移前拓扑路径引用，按[状态清单 §统一 SQL 入口四层分工](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)及 knowledge `C-04` 同类裁决登记。并行调度、跨实例故障接管、人工介入与 W3 活动运行消费等待决定须独立联签；缺真实组件夹具、arm64 原生同条件复测、责任域联签与生产放行一律单列为阻塞或 `GATE_PENDING`，不提级证据、不勾选销项。
