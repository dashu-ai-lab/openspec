# Design

## Context

动机见 [proposal.md](proposal.md#why)。权威基准依次为[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11/§11.1、[任务中心服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树任务中心服务技术方案-正式版-V1.0.md>) §1–§7、[任务中心 API 正式版 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树任务中心 API 接口详细设计-正式版-V1.0.md>) §1–§6 及逐接口定义索引、两份模块附件、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、[02 数据库设计规范](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)/[03 接口与事件设计规范](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>)/[04 代码组织与分层规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)/[05 平台统一错误码规范](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>)/[06 领域驱动设计规范](<../../../dashu-document/02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)/[07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)，以及[归档 `task-center-api` 设计](<../archive/2026-12-27-task-center-api/design.md#阶段边界与门禁移交>)与[归档 `dashu-task` 库表设计](<../archive/2026-12-29-dashu-task/design.md>)。

关键现状（2026-12-31 盘点）：`dashu-task` 的 `go.mod` 已为 `module dashu-task` + `go 1.24.0`（`pgx/v5 v5.8.0`），有 53 个 Go 文件／15367 行、34 个窄端口接口，仅 `internal/task-coordinator`（主体）、`internal/task-authorization`（`admission.go` 224 行的三态判定）、`internal/task-private`（`bff.go` 边界装配）三个包，**无 `cmd/` 组合根、无 `docs/` 开发线台账**；路由由 `internal/task-coordinator/http.go` 的 `mountTaskRoutes`／`MountWithWorker` 手工注册并经 `endpoint(a, taskBFFAudience, ...)` 分域，候选分支靠条件装配；层间错误为 `internal/task-coordinator/model.go` 的 `Fault int` 具名带码错误（`malformed=400001`、`missing=400002`），没有 `internal/platform/specconst` 包。仓内有 **7 份** `openapi.*.yaml` 机器稿（`task-coordination`、`runtime-config`、`schedule`、`domain-projection`、`task-metering-handoff`、`worker-task-background-target`、`workflow-debug-target`），另有 `check_task_api.py` 引用的控制面交接稿 1 份位于 `dashu-control-panel/`，合计 8 个静态检查坐标、`check_task_api.py`（约 101 KB 静态契约检查）与 `generate_schedule_contract.py`，以及 `database/task_runtime/schema.sql`、`database/task_material/schema.sql` 两库基线。`go test ./... -count=1`（3 包通过）、`go vet ./...`、`gofmt -l` 目前干净。

契约与门禁现状：主分册 §2 有 74 项宿主目录、`check_task_api.py` 74/74 目录对应与 58/58 基础档机器覆盖，仅为静态一致性结论；25 项权限动作仍不登记，11 组门禁均为 `GATE_PENDING` 且已[整体移交](<../archive/2026-12-27-task-center-api/design.md#阶段边界与门禁移交>)，`TC-01`–`TC-07` 增量规格未并入 `openspec/specs/`；`C01`–`C03`、`A08-R`、`A10` 八阶段、`C02-I/T/Q`、`W1`／`W3`、`P0_BG_TARGET_V1` 待联签，`REL-05`／`BG-M04` 与后台多用户压测未验。方案 §3.1 仍写 `dashu-ai-services/database/<工程>/<逻辑库>/<库名>.sql` 的迁移前拓扑，[归档 `dashu-task` 设计 D4](<../archive/2026-12-29-dashu-task/design.md>) 已裁决现行唯一口径为代码仓 `database/<库名>/schema.sql`。`check_task_api.py` 的 `CONTROL`/`DOCS` 曾指向迁移前拓扑 `access/dashu-control-panel` 与 `dashu-ai-document/03-接口与协议`；本轮按[状态清单四层分工用户裁决](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)与现行工作区布局修复路径常量并复跑，静态契约入口已恢复可用（74/74 目录对应、0 静态差异、11 组 `GATE_PENDING` 独立打印），静态结论不提级为联签或放行。

## Goals / Non-Goals

**Goals:** 在「方案定行为、主分册与机器稿定线规、SQL 定结构、代码只作适配」前提下，把 53 个 Go 文件的骨架收敛为可维护的全宿主实现；补齐单一组合根、`production` 装配、逐操作目录与候选隔离装配点；以 6 个能力增量规格与可复验执行计划固化生命周期、领取恢复、后台公平派发、授权判定和宿主装配行为；建立四件套开发线台账与四级证据分级，保持候选默认关闭与 `GATE_PENDING` 不提级。

**Non-Goals:** 不改正式方案、API 主分册、两份模块附件、7 份仓内机器稿与控制面交接稿的报文正文、约束规范、评审状态清单与 `openspec/specs/` 主规格正文；不登记 25 项权限动作、不裁决 `A01`–`A14`／`C01`–`C03`／`A08-R`／`A10`／`W1`／`W3` 的责任域取值；不挂载 `P0_BG_TARGET_V1` 五项、EVENT、`startIndexRun`、额度预检、材料来源投影与研发主线私有候选；不建独立调度库或第 14 逻辑库、不实现工作流节点调度／Harness 推理／对象授权登记／审批决议／费率账本／成果字节；不以静态校验、隔离测试或 `openspec validate --strict` 替代联签、真实联验、压测验收与生产放行；不因本变更解除 11 组门禁。

## Decisions

### D1 单一权威：方案定行为，分册与机器稿定线规

总体方案与[任务中心主方案](<../../../dashu-document/01-技术方案/大树任务中心服务技术方案-正式版-V1.0.md>) 定职责、信任根与状态机；[API 正式版 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树任务中心 API 接口详细设计-正式版-V1.0.md>) 与两份模块附件定字段级线规；7 份仓内机器稿与控制面交接稿共 8 个静态检查坐标定可机检目录；两库 `schema.sql` 定结构；02–07 规范定硬约束。发现差异按 07 §2「先确认、不得以实现反推规范」由 D11 台账承接，代码不择一而行、不静默改写正文。**取舍／备选：** 以 `mountTaskRoutes` 现状、试点报文或历史 SQL 路径反推规范，或改文档消除差异，都会破坏单一状态源，故都不选。

### D2 三模块归位与 `scheduler` 只是逻辑标识

按主方案 §2 归位 `task-coordinator`（根任务、操作、尝试、领取、工作流协调／待办）、`task-authorization`（只读 Admission／Execution／ResultRead）、`scheduler`（计划修订、触发发生、派发意图及回执）；同宿主经调用方定义的应用端口直连，组内端口与外部 API 执行同一业务验证，`scheduler` 经进程内受理端口调用协调模块、不访问自身 HTTP、不写其他领域仓储、不配独立监听。**取舍／备选：** 把 `dashu-scheduler` 拆成独立进程或独立库会新增第 14 逻辑库与额外监听，违反 §2／§3.4 与 13 库归属映射；让三模块共用仓储与写角色则违反领域独立不变量，故都不选。

### D3 完整逐操作目录与 `production` 组合根

建立 `(method, path, operationId, 契约状态, 候选开关)` 目录覆盖 74 项宿主操作；在 `cmd` 收敛 `Load()`／`Validate()`／`assemble()` 单一组合根，`Validate()` 强制校验环境、TLS/CA 与客户端证书固定值、可信身份受众、两库 DSN 与最小角色围栏、秘密引用与必需权威地址，`assemble()` 仅注入真实适配器；现有 `internal/task-private.NewBFF` 作为 BFF 分面、`MountWithWorker` 作为 Worker 分面被组合根显式选择，互不隐式降级。**取舍／备选：** 继续把 `NewBFF` 当全局入口会让候选分支与生产装配共用条件式隐式开关；把 `production` 做成试点 flag 组合会形成降级路径，故都不选。

### D4 分层、带码错误沿用与架构红线

`cmd` 只做装配启动；`internal/task-coordinator` 承载 HTTP／领域契约与窄端口；`internal/task-authorization` 保持纯三态判定（`Undetermined` 零值不误放行）；`internal/task-private` 作边界适配与 mTLS 证书校验；仓储与防腐层单向依赖、事务由应用用例划边界。层间错误沿用仓内既有 `Fault int` 具名带码错误类型并补齐登记码表／可安全展示描述／原因链，传输层只做取码映射。**取舍／备选：** 新增 `internal/platform/specconst` 或第二套 `errcode` 框架会与现有 34 个端口及 `Fault` 语义割裂；跨独立 Go module 导入 identity／knowledge 的 `specconst` 不可行，故都不选。

### D5 候选隔离装配点、默认关闭

目录与骨架覆盖候选路径，但 A01–A14、A08-R、`P0_BG_TARGET_V1` 五项、EVENT／`startIndexRun` 延期项、`checkTaskQuota`／`listTaskSourceMaterials`／`getArtifactAcceptanceDecision` 与研发主线私有候选只在独立装配点登记，缺省不注册路由、不生成生产客户端；`P0_BG_TARGET_V1` 只由可信首次登记或原持久绑定决定，不按报文形状、缺头或验权失败回退基础档，也不与基础档并挂。**取舍／备选：** 直接注册候选路由违反「候选不挂载、不注册」并提前冻结契约；完全不建骨架又会让后续接线改路由表，故都不选。

### D6 两库唯一 SQL 入口，命名偏差只登记

`database/task_runtime/schema.sql` 与 `database/task_material/schema.sql` 是唯一仓内基线，一库一目录、目录名取 Schema 名、文件名统一 `schema.sql`；两库独立连接、所有者、迁移身份与最小角色，运行／迁移／授权发布角色分离，任务侧读角色与材料来源写角色分开，`task_material.access_facts` 不含任务 ID。方案 §3.1、02 §1 与归档设计中的 `<库名>.sql`／`check_layout.py`／`dashu-ai-services` 口径按 2026-12-28／12-29 用户裁决的「名形态／位置／职责／登记」四层分工登记为历史拓扑差异：代码仓唯一入口为 `database/<库名>/schema.sql`，统一根 `<库名>.sql` 是另一层的正式入口，两者不互斥；不另建别名、不改正文。**取舍／备选：** 恢复统一根或把两份 `schema.sql` 改名会破坏已裁决布局并需责任域签认；按环境复制基线造成结构漂移，故都不选。

### D7 事务边界、标识与 `run_key`

受理在单一任务域事务保存根任务、尝试、操作、持久命令与审计意图，预览只写预览事实且不预占额度；领取／恢复在同一事务退役旧领取、推进 `epoch`、写新领取并原子锁定原 `registration_ref`／`revision`／`slot_ref`／契约档、容量占位与公平预记；事件与终态以当前尝试、领取、纪元、持有者和租约条件写入并原子推进快照与 `event_seq`；成果接纳在原围栏内原子保存 `acceptance_id`、闭合引用、计量快照摘要与终态。`task_id`／`attempt_id`／`operation_id`／`claim_id`／`run_id` 不互换，`run_key` 四元组独立，固定加锁顺序为任务 → 尝试 → 领取 → 命令／执行位，禁持锁调用网络。**取舍／备选：** 全局事件账本被总体 §11 排除；按 `updated_at` 排队、仅凭 `task_id` 接受旧执行者报告或按最新登记改绑在途 `run_key`，分别违反 §3.3／§3.5.3，故都不选。

### D8 领取恢复、取消与结果核对分离

按 §4.2 保持 `WAIT`／`UNKNOWN`／`SAFE` 严格行为，`UNKNOWN` 进 `RECONCILING`、`SAFE` 须权威隔离与恢复证据并在同一事务与取消串行；按 §4.3 把执行方已停止、任务取消终态、计量已结算作为三个事实分别判定，未知按原标识查证、不换键补发、不清空 journal、不按零用量释放预算；结果上报只是报告，接纳须独立查执行终止、真实调用、计量、现纪元及确切成果版本。**取舍／备选：** 允许调用方自行把 `RECONCILING` 改为可执行，或复用要求已有接纳记录的员工读路径，都会伪造权威事实，故不选。

### D9 后台调度直接交付目标档，不做过渡版

按 §3.5 一次交付两档保留位＋共享容量、组织 → 项目 → 用户分层公平、分层加权虚拟运行时间、受理时锁档与执行后校正、原子占位与可信释放；公平状态持久化且重启不清零，执行位只在安全结束、可靠退出或已确认旧执行隔离后释放，租约到期／Pod 删除受理／节点失联不提前释放；领取按就绪索引与稳定游标分批，>1,000 条候选不拒整轮，锁外取得在线授权、提交时复核。**取舍／备选：** 先上全局 FIFO 或只有轻重队列的过渡版被 §3.5 明确排除；以 `background_worker_capacity` 观测记录替代事务占位与公平状态也不满足 §3.1，故都不选。

### D10 授权判定窄端口与失败关闭

`task-authorization` 只输出当次判定，内部 `ALLOW`／`DENY`／`UNDETERMINED` 区分且零值 `Undetermined`，`Reason` 不披露对象存在性；资格证据缺失／冲突／超时一律 `UnknownEvidence` 并失败关闭，`KnownGroups` 为假不得继续到发布检查或预算估算；主体范围来自可信调用上下文的五维隔离，材料 `Ref` 三字段共同作为回执关联键；授权模块不签令牌、不新增业务表、不缓存正向许可，执行期另由 Identity 受限委托持续校验当前身份、泳道、领取与纪元。**取舍／备选：** 删去旧 `GOVERNANCE_TASK_AUTHORITY_ORIGIN` 演示模式校验后放行，或让授权模块代判模型调用与预算，违反 §5 与 §2，故不选。

### D11 六类冲突登记

本轮按「能否选出唯一正确方案」把冲突分为两类：**已裁决**（方案命名与目录中的 SQL 入口四层分工、可复验入口路径）与**仍需联签／证据**（归属、协议、门禁、版本状态，以及历史证据中归档 delta 的处置）。已裁决项按事实修复并复跑，不再列为待复核；未裁决项维持默认阻断，不因静态校验通过而改写。

| 冲突类别 | 登记内容 | 默认阻断 |
|---|---|---|
| 归属冲突 | 任务中心只持根任务／操作／尝试／领取／待办／公平；工作流节点归 Engine、推理归 Harness、对象授权归统一权限、审批决议归审批域、费率账本归计量、成果字节与证明归成果服务；`scheduler` 不写其他领域仓储 | 依赖未接线或权威不可用返回已登记依赖错误，不代判权、不复制账本或引擎运行状态、不新增第 14 库；责任域为任务中心／Engine／Definition／成果／计量／审批，需联签与在线验权回执 |
| 方案命名与目录冲突（SQL 入口已裁决） | 主方案 §3.1 `dashu-ai-services/database/<工程>/<逻辑库>/<库名>.sql` 与 02 §1 `<库名>.sql`／`check_layout.py` vs 现行 `dashu-task/database/<库名>/schema.sql`；7 份仓内机器稿＋控制面交接稿 8 个坐标中 `review`／`target` 文件名是稳定坐标而非契约状态；`dashu-scheduler` 逻辑标识 vs 独立进程 | 按[状态清单 :45 用户裁决](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)四层分工定案：代码仓 `database/<库名>/schema.sql` 为唯一仓内基线入口，统一根 `<库名>.sql` 属正式入口另一层，方案历史正文保留不改、不建别名、不因文件名把评审稿写成冻结；`dashu-scheduler` 按 D2 定为同宿主逻辑标识；无需再复核，责任域仅保留目录与文档口径的登记 |
| 协议冲突 | 主分册「接口级审核状态」vs 评审状态清单「唯一状态源」；`JOINT_REVIEW_REQUIRED` 三项、`x-permission-action-status: JOINT_REGISTRATION_REQUIRED`、A08-R `NOT_MOUNTABLE`、`P0_BG_TARGET_V1` 与基础档同路径同 `operationId`；`action`／`origin_ref` 目标线规 vs 旧报文 | 候选不挂载、不并挂、不切档、不宽松解码、不补造字段、不保留别名双轨；责任域为契约联签方，需 `A01`–`A14`／`C01`–`C03`／`BG-J01`–`BG-J05` 签认 |
| 门禁冲突 | 11 组 `GATE_PENDING`、25 项权限动作、`A10-D/V/F`、`C02-I/T/Q`、`W1`／`W3` 待联签、`REL-05`／`BG-M04` 未验 | 全部默认关闭／`GATE_PENDING`，不自行编号、不推定冻结值、不宣称已验；责任域为联合评审与验收方，需逐组回签与真实联验证据 |
| 历史证据冲突 | 归档 `TC-01`–`TC-07` 未并入主规格；归档 `task-db` 的 14 张首版表／6 张候选 vs 方案 §3.1 的 26 张历史业务表；`background_task_queue` 与 `background_worker_capacity` 只是存量记录；`check_task_api.py` 迁移前路径常量已按 D14 修复并复跑（历史口径只作追溯） | 归档 delta 只作对齐依赖、编号另起 `TK*`；不改设计正文、不以存量结构当新表模板、不把静态目录通过写成接线；责任域为规格与数据责任人 |
| 版本状态冲突 | 技术方案「2026-12-26 定版」与 API「2026-12-28 设计定稿」vs「私有接口未冻结／P0-BG 未通过上线验收」；`1.0.0-review`／`target`／`JOINT_REVIEW_REQUIRED` 并存；`go 1.24.0` 冻结基线 vs 本机其他工具链；定稿 ≠ 启用 | 制品统一写「目标档／设计基线定稿／候选默认关闭」，不把定版写成已启用或已部署；责任域为发布责任域，需冻结清单与同条件复测 |

### D12 能力归属与需求编号

6 个能力分别以 `TKCA`／`TKCL`／`TKCR`／`TKSD`／`TKAA`／`TKHA` 前缀编号，避开归档 `TDB-*`／`TC-01`–`TC-07`、桌面 `DD*` 与身份 `ID*`；每个需求 2 个可判定 WHEN/THEN 场景，[tasks.md](tasks.md) 逐项回链。**取舍／备选：** 沿用归档编号会与「未并入主规格」状态冲突，把多个行为塞进一个需求会使场景不可判定，故都不选。

| 能力增量规格 | 需求编号 | 主要代码承接 |
|---|---|---|
| [task-contract-api](specs/task-contract-api/spec.md) | `TKCA-01`–`07` | `internal/task-coordinator/http.go`、信封与公共头、逐操作目录与候选开关、`Fault` 码表 |
| [task-coordination-lifecycle](specs/task-coordination-lifecycle/spec.md) | `TKCL-01`–`07` | `service.go`／`list.go`／`events.go`／`results.go`／`policy.go`、`internal/task-private/bff.go` |
| [task-claim-recovery](specs/task-claim-recovery/spec.md) | `TKCR-01`–`07` | `claims.go`／`claims_http.go`／`resolver.go`／`worker.go`／`worker_results.go`／`execution_bounds_*` |
| [task-scheduler-dispatch](specs/task-scheduler-dispatch/spec.md) | `TKSD-01`–`08` | `background_dispatch.go`／`background_model_authorization.go`／`workflow_dispatch_record.go`、计划调度领域端口 |
| [task-authorization-admission](specs/task-authorization-admission/spec.md) | `TKAA-01`–`06` | `internal/task-authorization/admission.go`、`internal/task-coordinator/authorization_adapter.go`、`identity_bff.go` |
| [task-host-assembly](specs/task-host-assembly/spec.md) | `TKHA-01`–`08` | `cmd/` 组合根、`go.mod`、两库 `schema.sql`、静态检查脚本、`docs/` 四件套 |

### D13 质量门禁、证据分级与验收顺序

04 §5 只作用于新增／修改的手写 Go 代码；`go test ./... -count=1`／`go vet ./...`／`go test -race ./...`／`gofmt -l`／`openspec validate dashu-task-dev --strict` 为开发线门禁；证据按「模拟／真实组件集成／隔离端到端／正式验收」四级标注，验收顺序 `P0-BG → P0-LOCAL → 正式工作流 → 计划触发`，两线不互相替代。**取舍／备选：** 以一次性改写历史存量凑注释比例、以本机其他 Go 版本结果冒充 `go1.24.0` 同条件复测，均超范围且削弱证据，故不选。

### D14 可复验入口按现行布局修复并复跑

`check_task_api.py` 的 `CONTROL`／`DOCS` 曾指向迁移前拓扑（`access/dashu-control-panel`、`dashu-ai-document/03-接口与协议/03-任务治理与执行`），实测因缺 `openapi.control-v2-target.yaml` 抛 `FileNotFoundError`。本轮按 07 §2「工具不可用时记录阻塞并修复环境，不以手工目录或口头确认代替校验」修复工具环境而非契约：`WORKSPACE = ROOT.parent`（现行工作区根）、`CONTROL = WORKSPACE/'dashu-control-panel'`、`DOCS = WORKSPACE/'dashu-document'/'03-接口协议'/'02-服务 API 分册'`，并把 `execution` 根、`openspec/changes`、Identity 权威稿读取路径一并改指现行工程；`IDENTITY_INPUT_REVIEW` 作为 `authoritative-review-contract` 契约登记值保持不变，只把实际读取改走 `IDENTITY_PEER_FILE`。**取舍／备选：** 一并改契约登记值会牵动 8 个坐标的机器稿正文、属静默改写契约，故不选；按迁移前拓扑新建别名目录会把历史布局写成现行，故不选。

复跑输出：`python3 check_task_api.py` 与 `--matrix` 均为 `目录/OpenAPI：基础档 58/58、Worker 目标档 5/5、计量交接 11/11，合计 74/74 项`、`任务中心静态差异（0 项）`、`对端静态差异（0 项）`、`门禁待办 GATE_PENDING（11 组）`，权限动作待联合登记恰为 8＋1＋11＋5＝25 项；`python3 generate_schedule_contract.py --check` 为「计划调度候选：9 项（含协调交接），不注册路由」。以上仅为目录自洽与候选隔离的静态结论，按 D13 标注为最低证据等级，不解除 11 组门禁、不登记权限动作、不宣称联签或放行；`docs/fixture-blockers.md` 只保留真实缺夹具与工具链阻塞。

### D15 本期范围调整：联签、压测与计划触发不在开发线收证

`W1` 终态治理、`W3` 活动运行消费、`A10` 八阶段、`C02` 原窗口、`A14` 契约冻结、后台多用户压测与 `REL-05`／`BG-M04` 保持待联签或 `GATE_PENDING`；方案 §3.4 的计划触发缺口、独立调度库与 EVENT 候选保持登记，不建表、不开放外部事件入口。本变更只交付机制层不变量、开发线静态／隔离证据与台账，不宣告启用或放行。**取舍／备选：** 以试点 flag 默认关闭冒充候选已注册，或跳过机制层不变量导致后续恢复启用时缺少可复验口径，均不选。

## Risks / Trade-offs

- [8 份机器稿与 74 项宿主目录已静态对应，但 25 项权限动作未登记、11 组门禁 `GATE_PENDING`] → [Mitigation] 以 D3/D5 把「建骨架／已审核／已启用」三者分离，先落 `TKCA-01`／`TKCA-07` 的目录与红线断言再铺接口，避免把设计定稿写成现行接线。
- [静态契约入口已修复，但 74/74 与 0 静态差异只证明目录自洽，25 项权限动作与 11 组门禁仍挂起] → [Mitigation] D14 只改工具环境路径、不改契约字段与正式文档，以脚本真实输出登记证据等级；`TKHA-08` 场景与 `TKCA-01` 反例断言静态结论不提级。
- [无 `cmd/` 组合根，`NewBFF` 与 `MountWithWorker` 分别承担分面装配，收敛时易牵动 34 个窄端口与证书固定值互斥校验] → [Mitigation] D3 以 `Load/Validate/assemble` 分面并保留现有 BFF／Worker 为显式装配点，逐组跑 3 个包的 Go 测试与架构红线测试。
- [`Fault int` 具名带码错误只覆盖 `task-coordinator`，其他服务用 `internal/platform/specconst`] → [Mitigation] D4 按仓内既有惯例补齐码表与描述映射、不新造框架，以 `TKHA-04` 静态断言覆盖裸错误上抛与未知编号收敛。
- [两库 `schema.sql` 与方案 §3.1 的 26 张历史业务表、`<库名>.sql` 命名系统性不同，且 `background_task_queue`／`background_worker_capacity` 只是存量记录] → [Mitigation] D6/D9 按已裁决 `schema.sql` 与 14 张首版事实实现，命名与结构偏差按 D11 登记，不以存量表当目标模板、不建第二套基线。
- [候选与基础档同路径同 `operationId`（`P0_BG_TARGET_V1` 五项、A08-R 等），易被按请求形状切档或并挂] → [Mitigation] D5 以可信首次登记／原持久绑定决定档位，表驱动用例覆盖缺头、错档、撤权与验权失败反例，不允许回落基础档。
- [后台公平派发要求「正式交付必备」而压测环境、`REL-05` 与 `BG-M04` 均缺] → [Mitigation] D9/D15 交付机制层不变量与目标档实现，压测验收、容量／权重／等待阈值冻结单列为 `GATE_PENDING`，不以单任务 P0-BG 通过代替多用户压测。
- [`production` 装配通过不等于放行，静态校验与隔离测试不等于真实联验] → [Mitigation] D13 四级证据标注与 `TKHA-07` 门禁移交，11 组门禁首份交付物由责任域签认方给出，归档不解除门禁。

## Migration Plan

1. 先建 `cmd` 组合根与 `Load/Validate/assemble` 分面，把 `NewBFF`／`MountWithWorker` 收敛为显式装配点，补齐逐操作目录与候选隔离断言，保持现有 3 包测试通过。
2. 归位三模块与窄端口依赖方向，接通同宿主应用端口直连与计划调度进程内受理端口，落 `TKCA`／`TKAA` 的契约与安全边界测试。
3. 按 `TKCL`／`TKCR` 实现受理事务、标识与 `run_key`、状态机、领取恢复、取消与结果核对、一次续办与成果接纳决定，每组自带表驱动用例与 `go test -race` 覆盖。
4. 按 `TKSD` 实现两档容量、分层公平、原子占位、锁档与执行后校正、可扩展领取，补齐并发与重启恢复用例；候选与计划触发缺口保持登记。
5. 按 `TKHA` 落两库唯一 SQL 入口、带码错误与质量静态检查、`docs/` 四件套、六类冲突与 11 组 `GATE_PENDING` 台账；`check_task_api.py`／`generate_schedule_contract.py --check` 已按 D14 现行路径复跑（74/74、0 静态差异、9 项计划候选不注册路由），把输出按四级证据分级登记，剩余待联签项单列为阻塞或 `GATE_PENDING`。
6. 合并前执行 `openspec validate dashu-task-dev --strict` 与开发线门禁，给出变更 ID、规格链接、校验输出与测试证据台账；未通过、未测试或阻塞的适用项不勾选。
7. 回滚策略：改动限于 `dashu-task` 仓库，按分组提交可逐组 revert；`production` 配置校验失败即拒绝启动而非降级放行；不触发两库结构迁移、不改写 `openspec/specs/` 主规格或正式方案正文。
