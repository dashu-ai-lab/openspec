# Proposal

## Why

[总体技术方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2 把 `dashu-resource` 定为 12 个核心后端部署单元之一，[资源管理服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树资源管理服务技术方案-正式版-V1.0.md>) 与 [API V1.0 正式版（设计定稿 2026-12-28）](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树资源管理服务 API 接口详细设计-正式版-V1.0.md>)、[库表设计归档](<../archive/2026-12-29-dashu-resource-db/>) 已完成设计侧定稿；但工程侧没有 `*-dev` 全宿主开发变更（其余 8 个工程均已归档 `-dev`），现有 `dashu-resource` 只是 2026-12-31 首次入库的 4 份 openapi 机器稿、`database/{cp_catalog,cp_delivery}` 与 23 个 Go 文件的骨架，无开发线证据台账、门禁登记与四级证据分级，无法证明登记／封存／审批／受理／生效分别确认、运行目录只返回当前有权发现的有效资源，以及失败关闭与候选默认关闭。本变更把设计侧成果按其他 `-dev` 的同一口径落到工程侧。

## What Changes

- **单一组合根与同宿主模块边界**：按技术方案 §2 归位资源目录 `resource-catalog`、发布 `delivery`／`workflow-publication`、AI 评测 `evaluation` 三个业务事实域；同宿主经调用方定义的应用端口交互，不调用自身 HTTP、不访问对方仓储、不持本域事务或锁等待外部调用；控制面是纳管 MCP 唯一业务写入口，外部权威不可核验时拒绝，不返回假数据、不沿用旧许可。
- **资源生命周期与运行目录**：按 §4.1 实现登记、封存、审批、受理、生效分别确认，运行目录只返回当前有权发现的有效资源；按 §4.3A 把目录快照与实际调用分开验权；不用草稿、过期授权、审批通过或 HTTP `202` 冒充生效。
- **发布、评测与漂移处置**：按 §4.2–§4.5 实现精确计划、批准使用关联、操作回执、发布代次与目标读回，全部必需目标读回一致且重校门禁后才激活，部分成功不切指针、未知回执不换键重发；候选隔离与灰度、停用／封禁／回滚与漂移检测；评测依据真实样本产生不可变证据，不保存第二份版本、不替代审批或激活发布。
- **契约与两库口径**：以 API 主分册正式版、三份模块附件与仓内 openapi 机器稿为唯一字段与报文正文；`database/cp_catalog`、`database/cp_delivery` 按唯一 SQL 入口只读对齐，禁止跨领域 SQL、外键、共享写角色、跨领域事务或通用跨模块权限。
- **质量门禁与证据**：候选默认关闭、`GATE_PENDING` 台账、四级证据分级（模拟／真实组件集成／隔离端到端／正式验收）、六类冲突登记、静态检查与开发线台账（`docs/evidence-baseline.md`、`docs/fixture-blockers.md`、`docs/gate-pending.md`、`docs/conflict-register.md`）；静态校验、隔离联调与严格校验不作责任域联签、真实联验或生产放行证据。

## Capabilities

### New Capabilities

- `resource-contract-api`：宿主路由目录与按方法/路径分域装配、统一信封与六位错误码、可信委托与原幂等键、严格解码与载荷/分页上限、运行受众与管理目录隔离、依赖失败关闭与错误分级。
- `resource-catalog-version`：资源 ID／类型／责任人／技术引用、候选与封存版本、依赖、多负责人及审批材料、按授权过滤管理目录与运行目录、目录快照与实际调用分开验权。
- `resource-delivery-publication`：环境绑定与精确计划、批准使用关联、操作与发布代次、目标回执与生效指针、候选隔离与灰度、停用／封禁／回滚与漂移、读回一致与重校门禁后激活。
- `resource-evaluation-evidence`：数据集、策略、运行与不可变证据，依据真实样本计算结果，不替代审批或激活发布。
- `resource-runtime-admission`：运行方 `/catalog` 独立受众、技术端点与制品字节等源系统事实的只读核对、授权不可核验时拒绝、不以 Mock 或旧许可兜底。
- `resource-host-assembly`：单一组合根与配置校验、分层/窄端口/模块名、两库独立归属与唯一 SQL 入口、事务幂等与恢复裁决、候选默认关闭与门禁台账、质量门禁与四级证据分级、冲突登记与门禁移交。

### Modified Capabilities

无。[`control-panel-api-contract`](<../../specs/control-panel-api-contract/spec.md>)、[`artifact-db`](<../../specs/artifact-db/spec.md>)、[`workflow-definition-api`](<../../specs/workflow-definition-api/spec.md>) 与 [`metering-host-assembly`](<../../specs/metering-host-assembly/spec.md>) 仅作为契约与门禁对齐依赖，本变更不改其要求。

## Impact

- 代码范围：`dashu-resource`（`go.mod`／`go.sum`、组合根、`internal/{resource-catalog,workflow-publication}` 及评测/发布模块、Go 测试与静态检查脚本、`docs/` 开发线台账）；`database/{cp_catalog,cp_delivery}` 作为唯一 SQL 命名口径仅只读对齐；不改后端其他仓库，不改写 `openspec/specs/` 主规格正文。
- 契约基准：[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11/§11.1、[资源管理服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树资源管理服务技术方案-正式版-V1.0.md>) §1–§7（含 §6.1 首轮精简验收）、[资源管理 API V1.0 正式版](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树资源管理服务 API 接口详细设计-正式版-V1.0.md>) 与三份模块附件、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、[02 数据库设计规范](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)、[04 代码组织与分层规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)、[07 OpenSpec 规范驱动开发约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)。
- 沿用既有开发裁决口径：[归档 identity-dev](<../archive/2026-12-31-dashu-identity-dev/proposal.md>)、[归档 rd-dev](<../archive/2026-12-31-dashu-rd-dev/proposal.md>)、[归档 metering-dev](<../archive/2026-12-30-dashu-metering-dev/proposal.md>) 的四件套、6 个能力增量规格、六类冲突登记、「定稿与启用分离／移交 ≠ 解除 ≠ 启用」与候选默认关闭；`prompt.md` 沿用同一模板。
- 需登记而不静默改写的冲突与门禁：技术方案 §1 的「2026-12-26 资源流程精简提案（待联合评审）」与初稿直达响应头未联签前不启用；三份模块附件仍为评审稿、字段及报文唯一正文保留在对应附件；[02 §1](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) 的 `<库名>.sql` 旧入口表述与现行唯一 `database/<库名>/schema.sql` 口径；`dashu-ai-services` 迁移前拓扑的路径引用。以上按[状态清单 §统一 SQL 入口四层分工](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)及 knowledge `C-04` 同类裁决登记。缺真实组件夹具、arm64 原生同条件复测、责任域联签与生产放行一律单列为阻塞或 `GATE_PENDING`，不提级证据、不勾选销项。
