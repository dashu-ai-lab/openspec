# Design

## Context

动机见 [proposal.md](proposal.md#why)；权威基准依次为 [总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§5.5.2/§11/§11.3、[工作流定义服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树工作流定义服务技术方案-正式版-V1.0.md>) §1–§7（含 §2A/§2B/§2C）、[Workflow Definition API 正式版 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>) §0–§3（32 项内部操作）、[D1–D6 联合契约归档](<../archive/2026-12-28-workflow-definition-api-joint-contracts/design.md>)、[库表设计归档](<../archive/2026-12-29-dashu-workflow-definition-db/design.md>)、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)，以及 [02 数据库设计规范](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)/[04 代码组织与分层规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)/[05 统一错误码](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>)/[07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)。

迁移前基线（本变更立项时记录，仅作对照、不作事实来源，见 D2）：`dashu-workflow-definition` 当时是独立 Go module（`module dashu-ai-workflow-definition`、`go 1.24.0`），53 个 Go 文件约 8100 行、17 个测试文件；`cmd/workflow-definition/main.go` 已有 `Load` 雏形（`readConfig`／`--check-config`／`deploymentAuthorities` 工厂／TLS 1.3 双向证书／`verify-full` DSN 围栏／OTLP 校验）与 `runProcess` 组合装配；`internal/bootstrap` 提供 `HostOptions`、`Serve`、`runPublications` 租约恢复与 `healthz`／`readyz`；`internal/transport` 仅注册 11 个 W1 内部用例并提供仅三条草稿路由的 `NewDrafts`，`registeredErrors` 登记 `400001`–`503003` 共 14 个已登记六位码，层间用 `internal/domain` 的 10 个具名哨兵错误（`ErrInput`、`ErrCondition`、`ErrReplay`、`ErrAuthUnavailable` 等）而非第二套错误框架；`internal/application` 已有 `Authority`、`DraftPolicy`、`VersionAuthority`、`ValidationAuthority`、`Repository.Transact`/`Replay`/`Receipt` 等窄端口；`internal/domain` 有 `Canonical`（RFC 8785 风格数字规范化）、`GraphIssues`、`CheckRegistry`、`ManifestOrder`；`internal/infrastructure` 有版本权威、目录与调试身份、发布交接及 PostgreSQL 适配。仓内 `openapi.workflow-definition.target.v1.yaml`（33 处 `operationId`、第 1612 行 `x-workflow-first-phase-enabled: false`）与 `openapi.workflow-definition.v1.yaml`（12 处）为只读机器契约；`database/workflow_definition/schema.sql`（455 行、8 表）与 `database/workflow_component_catalog/schema.sql`（133 行、2 表）已符合唯一 `schema.sql` 口径，二者注明 `WDDB-G1/G2` 仍为 `GATE_PENDING`、候选 `component_seal_block` 默认关闭。Git 历史为「Initial import of kaiwu-workflow-definition → 工作流定义服务实现与数据库迁移目录收口 → 统一忽略隔离联调/PG 检查等临时产物」；立项时无 `docs/` 开发线台账。API §0 的 32 项均为「设计评审通过／目标联调待验收」，其中在线下架「首期不适用」，W1 公开 11 项仅三项受管适配已接线。

变更后开发线现状（2026-12-31，与 D3／D4／D14 一致，勿与上段迁移前基线混读）：模块名与 Go 导入前缀统一为 `dashu-workflow-definition`；`cmd/workflow-definition` 收敛为 `Load()`／`Validate()`／`assemble()` 单一组合根，`--check-config` 明示「静态配置校验通过；未连接权威、不代表已就绪」，`production` 装配前另由 `Validate` 强制校验权威；`internal/bootstrap.Modules` 与 `Modules.Validate()` 承接四模块窄端口装配校验；`internal/transport/contract_catalog.go` 登记 32 项逐操作目录与候选开关，候选仍默认关闭、未接线操作不注册可用路由；`docs/` 六份开发线台账与 `scripts/` 五个检查／联调入口脚本已建立，`go test ./... -count=1` 覆盖 9 个包，四级证据当前仅到 ① 模拟／开发线静态证据。[tasks.md](tasks.md) 的 9.2 因真实组件夹具缺项保持未勾选，见 [integration-report.md](<../../../dashu-workflow-definition/docs/integration-report.md>)；`GATE_PENDING` 与候选默认关闭不因本变更解除，静态／隔离证据不写成联签、真实联验或生产放行。

## Goals / Non-Goals

**Goals:** 在「方案定行为、API 分册与 OpenAPI 定线规、代码只作适配」的前提下，把 11 项 W1 实现扩为覆盖 32 项逐操作目录的可维护全宿主实现；归位组件目录、空间与定义、校验与封存、发布交接四模块及窄端口；以 6 个能力增量规格、六类冲突台账、`GATE_PENDING` 台账与四级证据分级固化开发线可复验口径，保持候选默认关闭。

**Non-Goals:** 不改正式方案、API 分册、两份 OpenAPI、约束规范、评审状态清单、`openspec/specs/` 主规格与两份 `schema.sql` 正文；本期协议暂不改、不启用企业侧能力，企业上下文类别只按显式配置封存；不注册在线下架、异步发布委托恢复、未联签目标增量或任何候选入口；不裁定 D1–D6、`WDDB-G1/G2`、A10/A11/A12、`DEF-TEST-01` 生产参数与责任域取值；不实现运行、节点调度、任务终态、对象授权表、活动发布绑定、批准决定或第二套组件 Schema；不以静态校验、隔离联调或 `openspec validate --strict` 替代联签、真实联验与生产放行。

## Decisions

### D1 单一权威：技术方案文档为准（用户裁决 2026-12-30）
总体方案 §2/§11 定职责、部署单元与两库归属，技术方案 §1–§7 定模块边界与业务不变量，API 分册 §0–§3 与两份 OpenAPI 定字段与报文正文，02/04/05/07 定硬约束；发现差异按 07 §2「先确认、不得以实现反推规范」由 [proposal.md](proposal.md) 与 D12 冲突台账承接。**取舍／备选：** 以迁移前旧实现、试点报文或本机表名反推规范，都会破坏单一状态源，故都不选。

### D2 按现行契约重建，不复用迁移前实现作事实来源
53 个 Go 文件与 `migrations/` 旧路径属 gitee `kaiwu-workflow-definition` 导入后的迁移前综合工程基线；本变更以 32 项正式操作、组件声明语法 V1、1.1 双摘要与生命周期门禁为准逐项对齐，可复用已符合契约的骨架（组合根、`registeredErrors`、窄端口、`Canonical`），但旧 DSL 结构、模块名与封存／交接口径不得作为事实来源。**取舍／备选：** 全量删除重写会丢失可复验骨架，直接把旧实现当基线又会把 W1 11 项当成 32 项，故都不选。

### D3 单一组合根、四模块归位与模块名统一
`cmd/workflow-definition` 承担 `Load()`／`Validate()`／`assemble()` 单一组合根与 `--check-config` 分面；`internal/transport` 只做契约线规与信封，`internal/application` 持用例与窄端口，`internal/domain` 持纯规则，`internal/infrastructure` 与 `internal/bootstrap` 做外部适配和宿主运行时；按调用方定义的端口把组件目录、空间与定义、校验与封存、发布交接四模块直连装配，跨宿主才用私有 HTTP／可靠消息。模块名与导入前缀统一 `dashu-workflow-definition`，同步测试断言。**取舍／备选：** 为每模块配置环回地址、独立注册或独立监听会形成第二套宿主拓扑；保留 `dashu-ai-workflow-definition` 前缀会与 12 部署单元目录长期漂移，故都不选。

### D4 32 项逐操作目录与候选默认关闭
建立 `(method, path, operationId, 设计评审, 目标联调, 候选开关)` 目录覆盖 W1 11 项与目标增量 21 项，逐项以窄端口装配点登记；`deprecateWorkflowComponentVersion` 与 `x-workflow-first-phase-enabled: false` 分支只在目录标注、默认关闭、不注册路由、不授权、不生成生产客户端；未接线或缺授权链的操作不注册可用路由并失败关闭。**取舍／备选：** 直接注册候选路由会提前冻结契约并绕过首期禁用验收；完全不建骨架又会让后续接入改路由表，故都不选。

### D5 组件声明语法 V1 与两库归属分离
目录库 `workflow_component_catalog` 持有 `(type, node_version)` 唯一不可变声明、`description` 独立列与目录修订；定义库 `workflow_definition` 持有空间与成员、唯一草稿、不可变版本、依赖清单、回执与生命周期门禁事实。`definition_version`／`node_version`／`schema_version` 与 `registry_revision` 分层解释；登记即发布、升级新增版本，历史画布按原版读；组件不归属空间、不另建发布后台。代码节点只留 `code`（Python3／JavaScript），工具节点只执行搭建时选定的固定动作；`sandbox_code`、旧 `mcp_tool` 自动转换与 1.0 图限制外推均不实现。**取舍／备选：** 把声明复制进草稿快照或让 BFF 拼装组件目录会形成第二份执行契约，故不选。

### D6 同一套只读校验与封存独立复核锁版
`ValidationResult` 与封存共用图、端口、变量、依赖、能力规则；诊断只读且不生成版本、不作封存凭据。封存以已确认修订、强 ETag、用途与独立幂等键发起，按组件版本及摘要去重批查引擎能力，独立复核后原子写版本与回执；失败 `409001` 可按需诊断同一修订，旧标签 `412001` 保留本地改动，失败不生成版本、不回退旧版、不改变草稿状态。1.1 固定规范 DSL、逐节点 `component_locks`、归因与双摘要（RFC 8785 JCS、`layout` 不计入、去重依赖最多 100 项、锁与键按字节序），1.0 保持原形不补锁不重算。**取舍／备选：** 以一次诊断结果代替封存复核、以布局或目录修订参与执行摘要，都会让同版偏离可复验口径，故都不选。

### D7 目标环境能力、资源权威与静态多库组合证据门禁
引擎按目标环境实际可调度兼容处理器契约确认能力与沙箱，资源权威确认精确版本及权限，代码节点另验双语言运行时与隔离；静态多库组合须取得知识域对原资源版本、目标环境及组合资格的证据，取证契约待联签且不新增通用知识验权路由。企业上下文类别仅按显式配置封存、缺省不启用；缺项、错序、权威未知或无法证明兼容一律 `503002/503003` 失败关闭并登记 `GATE_PENDING`。**取舍／备选：** 用目录已发布、单实例 PASS 或历史结论放行，会把授权与能力事实静态化，故不选。

### D8 统一生命周期门禁与串行边界
迁入、空间归档、工作流归档、调试受理与发布生效共用同一串行边界：先按操作与纪元持久阻断相关新建、迁入、调试及发布交接，再由权威核对事实；`OPEN` 按原意图登记，多目标按工作流 ID 升序取得全部许可，`CLOSED` 仅凭权威终态或永久拒绝证据、关闭后不得重开，两阶段各用独立稳定键，未知保留阻断并排除旧纪元提交。迁入仅个人到共享、按原 ID 更新归属并推进草稿修订，不复制草稿、不改写封存快照、不迁移资源授权。**取舍／备选：** 用一次「当前无任务」查询或跨库事务代替门禁，无法覆盖在途竞争与接管，故不选。

### D9 发布交接状态机、固定下游键与三类确认分离
`release_target_ref` 只取审批原输入读回；本域在事务内登记意图、在途与以 `operation_id` 为下游键的原意图后返回 `202`，仅表示受理。`PENDING` 查原操作、`RECONCILING` 按原键与固定材料私有查证、`REJECTED` 仅凭永久拒绝证据、`CONFIRMED` 才给 `downstream_ref` 并另查发布域生效；仅 `ABSENT` 且账本窗口完整、复验授权与批准代次后才可同键同参重交。受理／交接／生效分别确认，交接确认不等于发布生效，未知显式待核对。**取舍／备选：** 以员工提交键作下游键、以 `202` 当作发布受理或换键补发，都会造成重复消费批准，故都不选。

### D10 幂等键域、强标签与带码错误口径
`Idempotency-Key` 键域为租户、环境、稳定业务调用方（员工代办取原员工稳定主体＋代理服务稳定主体组合）与操作类型，摘要覆盖目标路径、条件及规范化请求，不含令牌与追踪头；顺序固定为「当前验权 → 原键核对 → 新写当前强 ETag」，同键同参原状态／正文／业务头、同键异参 `409002`、未知原键查证；强 ETag 绑定资源类型、对象 ID 与当前修订，草稿标签与空间标签不混用。层间 `error` 沿用仓内 10 个 `domain.Err*` 具名哨兵与 `internal/transport/registeredErrors` 的 14 个已登记六位码，异常返回必带码与可安全展示描述、同步错误满足 `floor(code/1000)==HTTP`，原因链不进响应正文；不新造 `specconst`／`errcode` 第二套框架，也不跨独立 Go module 导入其他服务的错误包。**取舍／备选：** 让传输层从错误文案猜码或为 Definition 另建错误框架，会与仓内既有分层割裂且无法稳定选码，故都不选。

### D11 两库唯一 `schema.sql` 入口、命名差异只登记
`database/workflow_definition/schema.sql` 与 `database/workflow_component_catalog/schema.sql` 为唯一仓内空库基线，只读对齐 8+2 张表；两库独立连接、角色与事务，无跨库外键／JOIN／共享写角色；候选 `component_seal_block` 默认关闭、不进入基线。02 §1 的 `<库名>.sql` 旧入口表述与 `dashu-ai-services` 迁移前拓扑路径引用，按[状态清单统一 SQL 入口四层分工](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)及 knowledge `C-04` 同类裁决登记，不改正文、不建别名、不切换仓储。**取舍／备选：** 保留双名并存会延续四层命名漂移，删除现有 `schema.sql` 改名会破坏已定案的目录布局，故都不选。

### D12 六类冲突登记

| 冲突类别 | 登记内容 | 默认阻断 |
|---|---|---|
| 归属冲突 | Definition 只管组件目录、设计态草稿／版本／回执／门禁；运行归 Engine、任务终态归任务中心、对象判权归统一权限、资源版本归资源、批准归审批域、切换归发布域；BFF 零业务表 | 依赖未接线或权威不可用返回正式依赖错误，不代判权、不发推理凭据；责任域为统一权限／资源／引擎／发布／审批，需联签与在线验权回执 |
| 方案命名与目录冲突 | 立项时 `module dashu-ai-workflow-definition` vs 目录 `dashu-workflow-definition`（现已按 D3 归位模块名与导入前缀，冲突条目留作迁移对照）；迁移前 `kaiwu-workflow-definition` 的 `migrations/` 旧路径；02 §1 与 `dashu-ai-services/...` 迁移前拓扑引用 | 只归位模块名与导入前缀，不改文档正文、不建 SQL 别名、不代台账下结论；责任域为文档维护方与规格责任人 |
| 协议冲突 | API 分册「接口级审核状态」vs 清单「接口状态唯一权威」；W1 11 项与目标增量 21 项送审状态差；`x-workflow-first-phase-enabled: false`、D1–D6 待联签；1.0 旧图与 1.1 目标线规并存 | 目标入口不宽松解码、不补造字段、不保留别名双轨，候选不注册；责任域为契约联签方，需逐项签认与目标联调 |
| 门禁冲突 | D1–D6、`WDDB-G1/G2`、A10／A11／A12 待登记、设计态在线判权／执行读权／异步发布委托恢复／迁入依赖判权、静态多库组合兼容性证据缺项、`DEF-TEST-01` 生产参数 | 全部 `GATE_PENDING`、候选默认关闭，不自行编号、不推定冻结值、不宣称已验；责任域为联合评审方，需签认与实测证据 |
| 历史证据冲突 | 归档 `workflow-definition-api` 主规格未并入 6 个增量规格；两份 `schema.sql` 评审稿表名与迁移前旧 DSL；`schema/` 与候选夹具缺项；`x-workflow-first-phase-enabled: false` 与后续下架契约并存 | 归档 delta 只作对齐依赖、编号另起；迁移前实现只作对照不作事实来源；需外部 DSN／二进制与 arm64 同条件复测精确登记为阻塞 |
| 版本状态冲突 | 技术方案「设计定稿」vs「目标 API 未联签／目标联调待验收」；W1／目标增量／首期禁用三种状态并存；定稿与启用分离、移交 ≠ 解除 ≠ 启用 | 制品统一写「目标档／内部设计基线定稿／候选默认关闭」，不把定版写成已启用或已部署；责任域为发布责任域，需冻结清单与同条件复测 |

### D13 能力归属与需求编号
6 个能力分别以 `WDCA`／`WCCD`／`WDSG`／`WDVS`／`WDPH`／`WDHA` 前缀编号，避开归档 `WDDB-G1/G2`、`D1`–`D6` 与桌面／任务中心既有编号；每个需求 2 个可判定 WHEN/THEN 场景，[tasks.md](tasks.md) 逐项回链。

| 能力增量规格 | 需求编号 | 主要代码承接 |
|---|---|---|
| [workflow-definition-contract-api](specs/workflow-definition-contract-api/spec.md) | `WDCA-01`–`08` | `internal/transport/*`、逐操作目录与候选开关、`registeredErrors`、公共头与严格解码 |
| [component-catalog-declaration](specs/component-catalog-declaration/spec.md) | `WCCD-01`–`08` | `internal/domain/{dsl,registry,basic_graph}.go`、`internal/application/registry.go`、`internal/infrastructure/registry_http.go` |
| [design-space-governance](specs/design-space-governance/spec.md) | `WDSG-01`–`07` | `internal/application/{commands,reads}.go`、`internal/infrastructure/postgres.go`、生命周期门禁与空间／成员端口 |
| [draft-validation-seal](specs/draft-validation-seal/spec.md) | `WDVS-01`–`08` | `internal/application/{validation,commands}.go`、`internal/domain/{canonical,definition}.go`、`internal/infrastructure/version_authority_http.go` |
| [publication-handoff](specs/publication-handoff/spec.md) | `WDPH-01`–`07` | `internal/application/publication.go`、`internal/infrastructure/{publication,publication_http}.go`、`internal/bootstrap/host.go` |
| [workflow-definition-host-assembly](specs/workflow-definition-host-assembly/spec.md) | `WDHA-01`–`08` | `cmd/workflow-definition/main.go`、`go.mod`、`internal/bootstrap/*`、两份 `schema.sql` 只读对齐、静态检查脚本与 `docs/` 台账 |

### D14 质量门禁、四级证据与阶段边界
04 §5 只作用于新增／修改的手写 Go 代码；`gofmt -l`、`go test ./... -count=1`、`go vet ./...`、`go test -race ./...`、`openspec validate dashu-workflow-definition-dev --strict` 为开发线门禁；证据按「模拟／真实组件集成／隔离端到端／正式验收」四级标注，开发线台账落在 `docs/evidence-baseline.md`、`docs/fixture-blockers.md`、`docs/gate-pending.md`、`docs/conflict-register.md`。**取舍／备选：** 以一次性改写历史存量凑注释比例、以本机其他 Go 版本结果冒充 `go 1.24.0` 同条件复测，均超出范围且削弱证据，故不选。

### D15 本期范围：企业上下文与网关扩展不启用（用户裁决 2026-12-30）
总体方案 V3.5 §14.3 与状态清单的企业侧能力按 `延期` 保留目标设计，本期不注册、不调用、不作为前置依赖；本期登录口径沿用统一密码登录，**协议暂不改**。Definition 侧只交付「企业上下文类别按显式配置封存、静态多库组合须知识域证据」的机制层不变量与开发线静态／隔离证据，不新增企业连接、企业登录来源或通用知识验权路由，也不因范围收敛删除既有目标设计；`GATE_PENDING` 不提级。**取舍／备选：** 把本期收敛写成协议删改，或以候选默认关闭冒充企业侧能力已注册，均不选。

## Risks / Trade-offs

- [32 项操作设计评审通过但目标联调全部待验收，W1 公开 11 项仅三项受管适配已接线] → D4 用目录状态把「建骨架／已审核／已接线／已启用」四者分离，先落 `WDCA` 目录与红线断言再铺窄端口，避免把候选写成现行。
- [迁移前综合工程 53 个 Go 文件已有组合根、`registeredErrors` 与窄端口，但只覆盖 11 项 W1 与基础图校验] → D2/D3 复用可复验骨架并逐项对齐现行契约，旧 DSL 与 `migrations/` 只登记差异；不整仓重写，也不以旧实现推断组件声明语法 V1。
- [`domain.Err*` 具名哨兵 + 传输层码表与「层间带码错误」口径看似不同] → D10 明确本仓沿用既有分层、由 `registeredErrors` 保证「错误码＋可安全展示描述」，静态断言只查裸错误跨层上抛与未登记编号，不引入第二套错误框架或跨 module 导入。
- [1.1 双摘要、组件锁、100 项依赖上限与 1.0 历史快照并存] → D6 按保存修订读取 `dsl_schema_version`，目标校验与封存重新计数、历史 1.0 不补锁不重算；读写兼容切换按 API §2B.4 先双读再收口旧写，门禁启用前禁止新旧写入口混布绕行。
- [引擎能力批查、资源权威与静态多库组合证据分属不同责任域且取证契约待联签] → D7 把「批查结果不可判定」统一收敛为 `503002/503003`，缺证项单列 `GATE_PENDING`，不以目录已发布、单实例 PASS 或历史结论放行。
- [迁入／归档与调试受理／发布生效存在双向竞争，异步委托恢复未联签] → D8/D9 以同一串行边界、固定下游键与五类交接状态分开陈述，未知保留阻断按原意图查证，不用局部成功掩盖在途事实。
- [两份 `schema.sql` 为评审稿且 `WDDB-G1/G2` 仍 `GATE_PENDING`，02 §1 与迁移前拓扑路径写法不一致] → D11 只读对齐、不新增别名、不切换仓储，按 D12 登记差异；缺 DSN／二进制的集成用例精确标注阻塞而非冒充通过。
- [目标环境缺真实组件夹具、arm64 原生同条件复测、责任域联签与生产放行] → D14 四级证据标注与 `docs/` 四本台账，静态校验与 `openspec validate --strict` 只证明材料满足工具校验，不提级、不勾选销项。

## Migration Plan

1. 静态基线：冻结 [proposal.md](proposal.md)、6 个增量规格、本设计与任务清单，运行 `openspec validate dashu-workflow-definition-dev --strict` 与现有 `go test ./... -count=1` 记录基线结果，登记 D12 六类冲突、`GATE_PENDING` 初值与 `docs/` 四本台账。
2. 组合根与分层：按 D3 归位模块名／导入前缀，收敛 `Load()`／`Validate()`／`assemble()` 与 `--check-config` 分面，复用 TLS 1.3 双向证书、`verify-full` DSN 围栏与 `deploymentAuthorities` 失败关闭，补四模块窄端口与架构红线断言；验证缺任一权威或配置时拒绝启动。
3. 契约与目录：按 `WDCA` 建立 32 项逐操作目录、候选开关、公共头与三字段信封、严格解码、幂等键域与强标签判定；补齐 `registeredErrors` 覆盖与层间裸错误静态断言，验证首期禁用入口不注册、不授权且旧旁路失效。
4. 组件声明与画布：按 `WCCD` 落地唯一声明、声明语法 V1、代码节点与固定动作工具节点、实例／资源引用／连线、目录读取与可用性分离及能力批查；每组自带表驱动用例，验证旧 `workflow-local-v1` 五类与 1.1 图边界互不污染。
5. 草稿、校验与封存：按 `WDVS` 落地版本选择优先、只读诊断、独立复核锁版、1.1 双摘要与逐节点锁、处理器／环境／资源权威确认、DEBUG 投影与受理门禁、对账治理视图隔离；用表驱动 `t.Run` 覆盖并发保存、丢回执、超限依赖与材料输入拒绝，并跑 `go test -race ./...`。
6. 空间与生命周期：按 `WDSG` 落地个人／共享空间、成员强标签、迁入、两类归档与统一生命周期门禁；验证最后管理员保护、目标空间依赖不可授权／权威不可用、在途受理与归档竞争及门禁接管。
7. 发布交接：按 `WDPH` 落地目标引用来源、固定下游键、五类交接状态、严格重交条件、发布域提交门禁与显式待核对回执；验证 `202` 不等于受理或生效、已见 ID 后 `ABSENT` 不重交、未知按原意图查证。
8. 质量与门禁移交：按 D14 跑 Go 门禁与严格校验，按 04 §3.1 **提供可重复隔离联调入口**与四级证据标注，对照 §0 目标联调状态与 [状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 只作设计侧核对；入口固定后，04 §3.1 要求的正式管理接口登记回读、前置流程真实回执与正常／无权／撤权／过期／重复／依赖失败真实边界，须待真实组件夹具与责任域联签齐备后由责任域执行，缺真实组件夹具与同条件复测精确登记为阻塞，对应 [tasks.md](tasks.md) 9.2 保持未勾选、不勾选销项。
9. 回滚与阶段边界：组合根改造以改造前提交为回滚点、模块名变更以 `cmd` 与导入前缀为回滚单元，SQL 以 `database/<库名>/schema.sql` 现状为基线不新增别名，正式文档与两份 OpenAPI 不改；最终台账仍为 `GATE_PENDING`，不注册候选入口、不并入 `openspec/specs/`、不宣称联签、真实联验或生产放行。
