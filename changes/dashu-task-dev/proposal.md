# Proposal

## Why

[总体技术方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2 把 `dashu-task` 列为 12 个核心后端部署单元之一，[任务中心服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树任务中心服务技术方案-正式版-V1.0.md>) 与 [任务中心 API V1.0 正式版](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树任务中心 API 接口详细设计-正式版-V1.0.md>)、[库表与门禁归档](<../archive/2026-12-29-dashu-task/>) 已完成设计定稿，其余 8 个工程的 `*-dev` 也已归档；但工程侧缺少同口径的全宿主开发变更。2026-12-31 盘点显示 `dashu-task` 只有 53 个 Go 文件／15367 行／3 个包、34 个窄端口、7 份仓内 openapi 机器稿、`database/{task_runtime,task_material}/schema.sql` 与静态检查脚本的骨架，没有 `cmd/` 组合根、`docs/` 开发线台账、候选隔离装配点与四级证据分级，不能证明按现行契约装配、失败关闭与候选默认关闭。本变更把设计侧成果落到工程侧。

## What Changes

- **单一组合根与分层装配**：按主方案 §2 归位 `task-coordinator`（根任务、操作、尝试、领取、工作流协调／待办）、`task-authorization`（可信身份／权限、材料、发布、执行及成果事实）、`scheduler`（计划修订、触发发生、派发意图及回执）；同宿主经调用方定义的应用端口直连、领域与仓储独立，跨宿主走私有 HTTP／可靠消息；权威不可用一律失败关闭，不兜底假数据、不回退 Mock。
- **根任务与领取恢复链**：按 §3.2、§4.1–§4.4 实现十状态状态机、同根任务当前领取唯一与旧 epoch 失效、Harness 执行故障与安全恢复、取消／停止确认与结果核对、当前版本审批与一次续办；受理、交接、生效分别确认。
- **计划调度与后台派发**：按 §3.4、§3.5、§4.5 实现计划保存不建任务、发生与受理键稳定、禁用不自动取消已受理任务、两档保留位＋共享容量与组织→项目→用户分层公平、执行位释放与校正；`scheduler` 不写其他领域仓储。
- **任务授权判定**：`task-authorization` 输出 Admission／Execution／ResultRead 判定，内部区分 `ALLOW`／`DENY`／`UNDETERMINED`，只读取可信身份与事实，不签令牌、不新增业务表；授权不可核验时拒绝，不沿用旧许可。
- **契约与两库口径**：以 API 主分册正式版及 7 份仓内 openapi 机器稿为唯一字段与报文正文（控制面交接稿只读对齐，共 8 个静态检查坐标）；两库按 `database/<库名>/schema.sql` 唯一 SQL 入口只读对齐，禁跨领域 SQL、外键、共享写角色与跨领域事务。
- **质量门禁与证据**：候选默认关闭、11 组 `GATE_PENDING` 台账、四级证据分级（模拟／真实组件集成／隔离端到端／正式验收）、六类冲突登记与 `docs/` 四件套开发线台账；静态校验、隔离联调与严格校验不作责任域联签、真实联验或生产放行证据。

## Capabilities

### New Capabilities

- `task-contract-api`：单一私有监听与逐操作目录、统一信封与六位错误码、可信身份与公共头、幂等键与强校验、严格解码与载荷／分页上限、依赖失败关闭与错误分级。
- `task-coordination-lifecycle`：根任务、操作受理、尝试与工作流协调待办的状态机，领取唯一性与 epoch 失效，受理／交接／生效分别确认，取消与停止确认、一次续办、成果接纳决定。
- `task-claim-recovery`：Harness 执行故障与安全恢复、结果核对与迟到回执、快照与恢复裁决、执行绑定与锁定配置、未知状态显式待核对。
- `task-scheduler-dispatch`：计划修订与触发发生、派发意图与回执、后台分层公平派发、原子占位与执行位释放、轻重档评估、计划缺口与候选库边界。
- `task-authorization-admission`：Admission／Execution／ResultRead 判定口径与内部三态、可信身份与材料／发布／执行／成果事实读取、失败关闭、不签令牌与脱敏拒绝类别。
- `task-host-assembly`：单一组合根与配置强校验、分层／窄端口／模块名、两库独立归属与唯一 SQL 入口、事务幂等与恢复裁决、候选默认关闭与门禁台账、四级证据分级与冲突登记。

### Modified Capabilities

无。[`control-panel-api-contract`](<../../specs/control-panel-api-contract/spec.md>)、[`workflow-definition-api`](<../../specs/workflow-definition-api/spec.md>) 与 [`desktop-task-orchestration`](<../../specs/desktop-task-orchestration/spec.md>) 仅作契约与门禁对齐依赖，本变更不改其要求。

## Impact

- 代码范围：`dashu-task`（`go.mod`／`go.sum`、组合根、`cmd/`、`internal/{task-private,task-coordinator,task-authorization}`、Go 测试与静态检查脚本、`docs/` 四件套）；`database/{task_runtime,task_material}` 作为唯一 SQL 命名口径仅只读对齐；不改后端其他仓库，不改写 `openspec/specs/` 主规格正文。
- 契约基准：[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2／§2.0.1／§11／§11.1、[任务中心服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树任务中心服务技术方案-正式版-V1.0.md>) §1–§7、[任务中心 API V1.0 正式版](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树任务中心 API 接口详细设计-正式版-V1.0.md>)、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、[02 数据库设计规范](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)、[04 代码组织与分层规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)、[07 OpenSpec 规范驱动开发约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)。
- 沿用既有开发裁决口径：[归档 identity-dev](<../archive/2026-12-31-dashu-identity-dev/proposal.md>)、[归档 rd-dev](<../archive/2026-12-31-dashu-rd-dev/proposal.md>)、[归档 metering-dev](<../archive/2026-12-30-dashu-metering-dev/proposal.md>) 的四件套、6 个能力增量规格、六类冲突登记、「定稿与启用分离／移交 ≠ 解除 ≠ 启用」与候选默认关闭；`prompt.md` 沿用同一模板。
- 需登记而不静默改写的冲突与门禁：方案 §3.1 的 `dashu-ai-services/database/.../<库名>.sql` 属迁移前拓扑的历史位置口径，与现行唯一 `database/<库名>/schema.sql` 按[状态清单四层分工用户裁决](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)（名形态／位置／职责／登记）已定案，只登记不改写；`check_task_api.py` 的迁移前路径常量已按现行工作区布局修复并复跑（74/74、0 静态差异），属工具环境修复而非契约改写；7 份仓内机器稿与 API 主分册正式版的字段／路径差异逐项登记，不以改写方案正文消除；缺真实组件夹具、arm64 原生同条件复测、责任域联签与生产放行一律单列为阻塞或 `GATE_PENDING`，不提级证据、不勾选销项。
