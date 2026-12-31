# Design

## Context

动机见 [proposal.md](proposal.md#why)；权威基准依次为 [总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11/§11.1、[资源管理服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树资源管理服务技术方案-正式版-V1.0.md>) §1–§7（含 §6.1 首轮精简验收）、[资源管理 API 主分册 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树资源管理服务 API 接口详细设计-正式版-V1.0.md>) §1–§7 与逐接口定义索引、[资源目录](<../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/资源管理/大树资源目录模块 API 接口详细设计 V1.0（评审稿）.md>)／[发布](<../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/资源管理/大树发布模块 API 接口详细设计 V1.0（评审稿）.md>)／[AI 评测](<../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/资源管理/大树AI 评测模块 API 接口详细设计 V1.0（评审稿）.md>)三份附件、[领域服务 API 公共约定](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树领域服务 API 公共约定-正式版-V1.0.md>)、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、[02](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)／[03](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>)／[04](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)／[05](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>)／[06](<../../../dashu-document/02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)／[07](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) 约束，以及[归档 `resource-manager-api` 设计](<../archive/2026-12-28-resource-manager-api/design.md>)、[归档 `dashu-resource-db` 设计](<../archive/2026-12-29-dashu-resource-db/design.md>)与[归档 `identity-dev`](<../archive/2026-12-31-dashu-identity-dev/design.md>)／[归档 `rd-dev`](<../archive/2026-12-31-dashu-rd-dev/design.md>)／[归档 `metering-dev`](<../archive/2026-12-30-dashu-metering-dev/design.md>) 的开发线先例。

关键现状：`dashu-resource` 是 2026-12-31 首次入库的骨架，`go.mod` 为 `module dashu-resource` + `go 1.24.0`（`pgx/v5`），23 个 Go 文件约 6218 行仅分布在 `internal/resource-catalog`（18 个文件，含 `Handler()` 的 9 条路由、15 个已登记六位码的 `Code`／`errorText`、`/catalog` 独立受众常量）与 `internal/workflow-publication`（5 个文件，含 `SubmissionKey`／`SubmissionPhase` 裸 `error`），无 `cmd/` 组合根、`internal/platform/specconst`、评测／发布域模块、静态检查脚本与 `docs/` 台账；4 份 `openapi.*.yaml` 为 3 份评审稿加 1 份工作流发布权威查证机器稿，覆盖 29 项可核操作；`database/cp_catalog/schema.sql`（225 行／4 表）与 `database/cp_delivery/schema.sql`（321 行／5 表）均标「评审稿，非冻结」，另 7 张候选表默认关闭。主分册 §2 列 40 项宿主操作（目录 14／发布 18／评测 8）、§4 列 26 项公开映射、§6 列三项增量提案；`RS1`–`RS8` 为送审口径，`RM-G1`–`RM-G5`、`RDB-G1`–`RDB-G3`、`R-S1`–`R-S3` 与 11 项候选全为 `GATE_PENDING`／默认关闭。技术方案 §5 的「发布库空库门禁（待实现）」、§6 的逐类五列验收记账与 §6.1 首轮精简验收均只有设计走查、无实测证据。上述 `module dashu-resource` 为入场时的历史现状；按 2026-12-31 用户裁决，模块名统一为 `github.com/dashu-ai-lab/dashu-resource`、本地代码包 import 一律使用完整路径，差异登记见开发线冲突台账。

## Goals / Non-Goals

**Goals:** 在「方案定行为、分册与附件定线规、SQL 定字段、代码只作适配」的前提下，把骨架收敛为覆盖 40 项宿主目录与 6 个能力增量规格（47 个需求／94 个可判定场景）的可维护实现；使单一组合根、同宿主窄端口、两库独立归属与登记／封存／审批／受理／生效分别确认在代码结构上成立；以可复验任务、六类冲突台账、候选默认关闭与四级证据分级固化开发线口径。

**Non-Goals:** 不改正式技术方案、API 主分册与三份模块附件、4 份 openapi 机器稿、02–07 约束、评审状态清单、控制面公开 V1.0.10 与 `openspec/specs/` 主规格正文；不改写两份 `schema.sql` 评审稿、不执行正式空库初始化／角色重授／回填；不裁定 `RS1`–`RS8`、`RM-G1`–`RM-G5`、`RDB-G1`–`RDB-G3` 与 §6 交付用例的责任域取值；不注册 11 项候选、§6 三项增量、9 项待补机器稿或初稿直达响应头；不启用「2026-12-26 资源流程精简提案」、不建设第二套版本／审批／权限权威或技术后端代理、不新增公开路由；不以静态校验、隔离测试或 `openspec validate --strict` 替代联签、真实联验与生产放行。

## Decisions

### D1 单一权威：原则上以技术方案文档为准（用户裁决 2026-12-30）
总体方案 §2/§11 定宿主与数据所有权，技术方案 §1–§7 定职责、生命周期与恢复，API 主分册 §1–§7 与三份附件／机器稿定字段级线规，02–07 规范定硬约束；发现差异按 [07 §2](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)「先确认、不得以实现反推规范」由 [proposal.md](proposal.md) 与 D11 台账承接，[提示词](prompt.md) 亦要求「发现设计方案不合理需和我确认」。**取舍／备选：** 以骨架路由、`Code` 字面量或机器稿候选字段反推规范，会把「评审稿／送审口径」伪装成已冻结契约；静默改写文档正文会破坏单一状态源，故都不选。

### D2 单一组合根、同宿主窄端口与分层
`cmd/resource-api` 作为唯一组合根分面 `Load()`／`Validate()`／`assemble()`，注入资源目录、发布／`workflow-publication`、AI 评测的应用端口、各自独立数据库连接与最小角色、认证适配及一个私有业务监听；`internal/resource-catalog` 保持 HTTP／领域契约与 `Code` 线规，发布与评测各自按 transport／application／domain／infrastructure 分层，调用方定义端口、构造注入，`internal/platform/specconst` 只作公共带码错误设施。同宿主经应用端口交接，组内调用与对外 API 执行同一业务验证，不调用自身 HTTP、不配环回地址或独立 Nacos 注册，也不持本域事务或锁等待外部调用。**取舍／备选：** 三模块各建进程／服务身份会改掉技术方案 §2 与 §5 的同宿主边界；共享 `internal/` 仓储会形成跨域写权威，故都不选。

### D3 40 项宿主目录、公共线规与候选隔离
按 `(method, path, 归属模块, 契约状态, 候选开关)` 建立目录，覆盖三字段 `code/message/data` 信封、已登记六位码＋可安全展示描述、`floor(code/1000)==HTTP`、`Idempotency-Key` 16–128 ASCII 送审值域（评测附件 1–128 差异单列）、强 `If-Match`／`If-Governance-Revision`／`If-None-Match` 不互换、严格解码与载荷／分页分档、`405` 无正文＋`Allow`、`401` 带 `WWW-Authenticate`、`304` 无正文、未知路径 `404001`；公开 V1.0.10 只作只读投影核验。11 项候选、§6 三项增量、9 项待补机器稿与 `UNSIGNED` 机器稿缺口只在目录／台账登记，默认关闭、不注册、不生成生产客户端。**取舍／备选：** 直接注册候选能补齐目录但违反清单「候选不挂载、不注册」；完全不建骨架会让后续接入改路由表，故都不选。

### D4 两库独立归属与 `schema.sql` 唯一入口
按 [RDB D2/D4](<../archive/2026-12-29-dashu-resource-db/design.md>)，`cp_catalog` 归资源目录、`cp_delivery` 归发布域，各自独立库／连接／最小权限角色／本地事务，无跨库外键、JOIN、共享写角色或跨领域事务；`database/<库名>/schema.sql` 是唯一现行口径，两份评审稿只读对齐、不建 `<库名>.sql` 别名或第二套基线，7 张候选表不进基线。技术方案 §5 的「发布库空库门禁（待实现）」只在实现侧补条件写与竞态回归，不改评审稿正文、不执行空库初始化。**取舍／备选：** 合库省一个连接池但违反方案 §2／规范 §1；由审批权威或 Definition 代管两域事实会形成第二权威，故都不选。

### D5 登记、封存、审批、受理、生效分别确认
登记原子创建资源／初稿／回执且 `201` 到此结束；初稿按确切版本直读或缺可信 ID 时由用户选定，不从列表顺序、`active_version_id` 或 `X-Initial-Version-ID` 候选头猜版本；封存用确切版本强 `If-Match` 锁定摘要与依赖；预览只读、送审校验预览摘要与代次并封存适用绑定草稿；审批权威按当前关系与权限裁决且批准绑定唯一原操作；授权发布人触发后 `AUTHORIZING → QUEUED` 才回 `202`；实际生效只由指针与必需入口确认结果证明。**取舍／备选：** 把草稿、过期授权、审批通过或 `202` 写成生效，或用同页办理合并命令，都会抹掉分别确认点，故都不选。

### D6 批准消费、原操作恢复与执行代次
发布操作表作为持久工作清单，扫描 `AUTHORIZING`／`QUEUED` 与超租约未决操作；领取时条件写租约与递增执行代次，续约、回执与激活均检查该代次；逐目标副作用意图在调用前持久写入，稳定目标键由原操作、目标与动作确定。审批消费未知留 `AUTHORIZING` 且 `504001` 禁止下发；目标已写但回执未落库按原目标键读回，一致则补记、明确未应用且仍获准才补发、不明则 `RECONCILING`。**取舍／备选：** 给未决命令加 TTL 自动清理会把提交未知推断为未执行；换键重发或旧执行者补记成功会覆盖现网，故都不选。

### D7 目标读回、候选隔离与一次条件提交
分目标保存期望摘要与实际读回，仅写入型目标存写回执；只读引用按 §6.1 R-S3 零写入但必须有实际读回，错版／未知／超时均阻止激活且不改记为「不涉及」。写入型目标先隔离候选、不得覆盖运行端点；待验证期间普通流量只走仍获准旧绑定，探测匹配且最新授权、审批、代次及阻断复核通过后才一次条件提交生效指针。物理目标写权按实际隔离边界生成目标键，未确认不转让写权。**取舍／备选：** 部分成功即切指针、以目录指针弥补后端不可隔离、或凭迟到回执放量，都会把候选事实写成现网事实，故都不选。

### D8 停用、封禁、撤权、回滚与漂移的串行裁决
阻断登记与激活／恢复在本库对同一绑定按同一门禁记录串行裁决，停用独立登记并原子推进代次与阻断修订；`200` 只证明权威已登记，逐入口实际拒绝另取证。恢复先持久安装并确认所有相关普通入口的独立恢复门禁，再由原权威解除；企业封禁／员工撤权不由发布域代办。回滚用新的精确计划和操作，漂移隔离受影响入口并告警，不改治理摘要迎合现场，首期不自动物理删除历史版本。**取舍／备选：** 把回滚做成重放停用或顺带解封、把恢复探测超时按迟到回执放量，都违反 §4.5 的裁决边界，故都不选。

### D9 目录快照与实际调用分开验权
`GET /catalog` 使用独立运行受众，`HARNESS`／`WORKFLOW` 为目标引擎、`DIFY` 只保留旧兼容范围且不与 `WORKFLOW` 共享 ETag；条件读先重验身份、授权、依赖、绑定及阻断再比同一范围强 ETag，撤项返回完整新快照而非 `304`，权威不可用失败关闭。目录项只携带确切绑定引用与锁定依赖，快照和 ETag 不授予执行权限；MCP `tool_keys` 只作锁定范围，实际调用按当前主体、对象、作用域、绑定和阻断逐次判权，源系统事实只读核对、目录不代理包字节。**取舍／备选：** 用目录过滤、提示词、共享 App Key 或管理 API 读回替代入口门禁，无法证明直连源端能拦截撤权后的新调用，故都不选。

### D10 评测依据真实样本且不替代审批或激活
评测域以确切版本登记数据集与策略，运行锁定候选、依赖、数据集及策略版本，隔离 Job 独立身份提交真实样本与回执，计算结果为与原运行对应的不可变证据；发布域经端口核对候选／依赖一致、证据有效及当前权限，错版本、不完整、过期或 `UNKNOWN` 不放行，即使 `PASS` 仍须满足审批、下游读回与激活门禁。策略未要求的计划不因评测候选关闭而阻塞，评测不保存第二份版本、不改写生效指针。**取舍／备选：** 把 `PASS` 当批准或把构造样本／夹具结果当真实证据，会与 §4.3 及 §7 验收口径冲突，故都不选。

### D11 六类冲突登记与具体裁决优先
建立归属／方案命名与目录／协议／门禁／历史证据／版本状态六类台账，逐条写登记内容、默认阻断、责任域与所需证据；技术方案 §1 的「2026-12-26 资源流程精简提案」与初稿直达响应头未联签前不启用，三份模块附件仍为评审稿且字段正文归附件，02 §1 的 `<库名>.sql`、方案 §5 的 `resource-catalog/cp_catalog.sql` 与 `dashu-ai-services` 迁移前拓扑路径引用按[状态清单 §统一 SQL 入口四层分工](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)及 knowledge `C-04` 同类裁决只登记不改写。已裁决的「SQL 文件统一命名 `schema.sql`」优先于 D1 的一般口径。**取舍／备选：** 为消除差异而建别名、改文档正文或提前启用精简提案，都会破坏单一状态源与定稿／启用分离，故都不选。

### D12 幂等键域、带码错误与追踪脱敏
`Idempotency-Key` 键域为「租户＋环境＋可信调用方＋操作＋规范化参数摘要」，重复先验权、同键异参 `409002`、结果未知按原键查证；键长不等于保留窗口，窗口未知或已届满只作只读查证不换键重发。把 `internal/resource-catalog/catalog.go` 的 `Code`／`errorText` 与 `internal/workflow-publication` 的裸 `error` 收敛为仓内单一 `internal/platform/specconst` 带码错误设施（登记码表、可安全展示描述、`Unwrap()` 原因链），传输层只取码映射；各仓库是独立 Go module，不跨 module 导入其他服务的 `specconst`、不新造第二套错误框架。`X-Request-ID` 每入口新建、W3C `traceparent` 仅作诊断，令牌、密钥引用、探测凭证与敏感原文不进日志、追踪属性或响应。**取舍／备选：** 让传输层从文案猜码、或用随机 hex 幂等键，无法跨层恢复与选码评审，故都不选。

### D13 能力归属与需求编号
6 个能力分别以 `RCA`／`RCV`／`RDP`／`REE`／`RRA`／`RHA` 前缀编号，避开归档 `RM-01`–`RM-08`、`RS1`–`RS8`、`RDB-Q*`／`G*` 与桌面／Identity／RD 既有编号；每个需求一个行为、2 个可判定 WHEN/THEN 场景，[tasks.md](tasks.md) 逐项回链。**取舍／备选：** 沿用归档编号会与「送审口径／未并入主规格」状态冲突，把多个行为塞进一个需求会使场景不可判定，故都不选。

### D14 质量门禁、证据分级与验收顺序
04 §5 只作用于新增／修改的手写 Go 代码；`go test ./... -count=1`／`go vet ./...`／`go test -race ./...`／`openspec validate dashu-resource-dev --strict` 为开发线门禁；`docs/evidence-baseline.md`、`docs/fixture-blockers.md`、`docs/gate-pending.md`、`docs/conflict-register.md` 承载台账。证据按「模拟／真实组件集成／隔离端到端／正式验收」四级标注；技术方案 §6 逐类五列（登记、确切版本读回、发布生效、真实消费、撤权拒绝）、§6.1 的 R-S1–R-S3 与 `RM-G5` 实测为验收线，两线不互相替代。**取舍／备选：** 以目录单测、管理配置读回或模拟回执冒充真实入口证据，或以本机其他 Go 版本结果冒充 `go1.24.0` 同条件复测，均超出范围且削弱证据，故都不选。

## 6 个能力与需求归属

| 能力增量规格 | 需求编号 | 主要代码承接 |
|---|---|---|
| [resource-contract-api](specs/resource-contract-api/spec.md) | `RCA-01`–`08` | `cmd/resource-api` 路由目录、`internal/platform/specconst`、公共头／严格解码／受众与委托判权 |
| [resource-catalog-version](specs/resource-catalog-version/spec.md) | `RCV-01`–`08` | `internal/resource-catalog/{catalog,http,panel*,workflow_version_postgres}.go`、`cp_catalog` 仓储 |
| [resource-delivery-publication](specs/resource-delivery-publication/spec.md) | `RDP-01`–`10` | 发布域预告／送审／受理／恢复／读回／激活模块、`cp_delivery` 仓储、`internal/workflow-publication/*` |
| [resource-evaluation-evidence](specs/resource-evaluation-evidence/spec.md) | `REE-01`–`06` | AI 评测域数据集／策略／运行／证据模块与发布域证据端口 |
| [resource-runtime-admission](specs/resource-runtime-admission/spec.md) | `RRA-01`–`07` | `GET /catalog` 运行受众适配、快照与入口逐次验权、源系统只读核对端口 |
| [resource-host-assembly](specs/resource-host-assembly/spec.md) | `RHA-01`–`08` | `cmd/resource-api/{main,config,wiring}.go`、`go.mod`、两份 `schema.sql` 只读对齐、静态检查脚本与 `docs/` 台账 |

## Risks / Trade-offs

- [40 项宿主目录与 4 份机器稿只覆盖 29 项可核操作，8 项评测与发布交接增量仍待补机器稿] → 以 D3 的契约状态目录把「建骨架」「已审核」「已启用」三者分离，先落 [RCA-01](specs/resource-contract-api/spec.md) 与 [RCA-08](specs/resource-contract-api/spec.md) 的目录与红线断言，缺项标「待定」不作冻结基线。
- [仓内无 `cmd/` 组合根与 `internal/platform/specconst`，`Code`／`errorText` 与 `workflow-publication` 裸 `error` 并存，且各仓库是独立 Go module] → D2/D12 补齐本仓同名同职责带码错误设施并只作架构断言与表驱动用例，不跨 module 导入、不另造框架。
- [两份 `schema.sql` 为「评审稿，非冻结」，技术方案 §5 的发布库空库门禁与最小写权限／竞态回归待实现，7 张候选表不进基线] → D4 只读对齐两份 SQL，把门禁落在实现侧条件写与用例，不改写评审稿、不建别名、不执行空库初始化。
- [登记／封存／审批／受理／生效分别确认，任何一步结果未知都可能出现换键重做或 `202` 冒充生效] → D5/D6 以原操作、原键、执行代次和 `AUTHORIZING`／`QUEUED`／`RECONCILING` 分离状态，未知只查证不补造成功。
- [候选隔离、目标读回、指针提交与普通入口确认四类证据容易被互相替代，尤其只读目标与迟到回执] → D7 以 §6.1 R-S3 与 [RDP-07](specs/resource-delivery-publication/spec.md) 的门槛固定证据分组，`activation_evidence` 只作 §6 私有候选、不新增公开状态枚举。
- [目录快照、ETag 与 `tool_keys` 都不是执行许可，直连 MCP 的停用／封禁／撤权需源端实证] → D9 把快照验权与实际调用逐次验权分开，源端不能强制时改受管入口、仍无法证明则不开放并登记阻塞。
- [技术方案 §1 精简提案、三份附件评审稿、02 §1 与迁移前拓扑路径口径与现行基线不一致] → D11 六类冲突台账与已裁决的 `schema.sql` 唯一入口，不改正文、不提前启用候选头。
- [`RS1`–`RS8`／`RM-G1`–`RM-G5`／`RDB-G1`–`RDB-G3`／`R-S1`–`R-S3` 全为待签，缺真实组件夹具与 arm64 原生同条件复测] → D14 四级证据分级与 [RHA-08](specs/resource-host-assembly/spec.md) 门禁移交，缺项精确登记阻塞、静态校验不提级。

## Migration Plan

1. 静态基线：冻结 [proposal.md](proposal.md)、6 个增量规格、本设计与任务清单，运行 `openspec validate dashu-resource-dev --strict` 与现有 `go test ./... -count=1`，把输出、本机 Go 版本、跳过用例与缺失夹具写入 `docs/evidence-baseline.md`；登记 D11 六类冲突、`GATE_PENDING` 初值与候选开关清单。
2. 组合根与分层：按 D2 新增 `cmd/resource-api` 的 `Load()`／`Validate()`／`assemble()` 与 `--check-config` 装配分面，注入三域窄端口、两库独立连接／最小角色和统一私有监听；验证缺配置拒绝启动且无环回 HTTP、无共享仓储、无持事务外部调用。
3. 契约与公共线规：按 [RCA](specs/resource-contract-api/spec.md) 建立 40 项目录、公共头／信封／错误码／严格解码／受众与委托判权，先补 `internal/platform/specconst` 再让各层 `error` 带码（[RHA-07](specs/resource-host-assembly/spec.md)）；补静态检查与表驱动反例，验证候选无路由注册。
4. 资源目录与运行准入：按 [RCV](specs/resource-catalog-version/spec.md)／[RRA](specs/resource-runtime-admission/spec.md) 依次落地登记、初稿定位、封存与摘要依赖、九类技术引用、按授权过滤与转交、未改不写，以及 `/catalog` 独立受众、条件读重验、快照不授权与逐次验权；每组自带测试与文档。
5. 发布、评测与恢复：按 [RDP](specs/resource-delivery-publication/spec.md)／[REE](specs/resource-evaluation-evidence/spec.md) 落地绑定与预览、送审与批准消费、原操作恢复与执行代次、目标读回与条件提交、入口确认与阻断／恢复／回滚／漂移，以及评测数据集／策略／运行／证据端口；用表驱动用例覆盖部分成功、迟到回执、错泳道、证据失效与旧凭据直达，并跑 `go test -race ./...`。
6. 质量与联调：按 D14 跑 Go 门禁与严格校验，按 04 §3.1 提供可重复联调入口与四级证据标注，对照技术方案 §6 逐类五列、§6.1 R-S1–R-S3 与 `RM-G5` 判据只作设计侧核对不提级；缺外部夹具与同条件复测精确登记为阻塞。
7. 回滚与门禁移交：组合根改造以 D2 前提交为回滚点，带码错误收敛以 `cmd` 与 `internal/` 导入单元为回滚粒度，两份 `schema.sql` 以现状为基线不新增别名，4 份机器稿与正式文档不改；最终台账仍为 `GATE_PENDING`，不注册候选入口、不并入 `openspec/specs/`、不宣称联签或放行。

## 阶段边界与门禁移交

本变更只交付开发线实现口径与可复验证据；`RS1`–`RS8` 送审口径、`RM-G1`–`RM-G5`、`RDB-G1`–`RDB-G3`、`R-S1`–`R-S3`、§6 交付用例与 `P0-*`／`P1-*`／`REL-*`、11 项候选与 9 项待补机器稿、初稿直达响应头、「2026-12-26 资源流程精简提案」、权限动作登记单、契约冻结与真实联验全部保持 `GATE_PENDING` 或待签，责任域取值由签认方给出首份交付物，不代签、不提级、不启用。静态校验、隔离测试与 `openspec validate --strict` 只证明材料满足工具校验；归档不解除门禁，6 个增量规格不并入 `openspec/specs/`，不宣称真实联验或生产放行。
