# Design

## Context

动机见 [proposal.md](proposal.md#why)；权威基准依次为 [总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§4.1–§4.3/§5.7/§11.1/§14.3、[身份认证服务技术方案 V1.0](<../../../dashu-document/06-补充资料/01-专项与评审/身份认证服务技术方案-正式版-V1.0.md>) §1–§9、[身份认证服务 API 协议 V1](<../../../dashu-document/03-接口协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>) §0–§5 及逐接口定义索引、[10 个 OpenAPI 评审稿](<../../../dashu-identity/>)、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、[02](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)/[03](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>)/[04](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)/[05](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>)/[06](<../../../dashu-document/02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)/[07](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) 约束与 [归档 `identity-db` 设计](<../archive/2026-12-28-identity-db/design.md>)。

关键现状：`dashu-identity` 有 131 个 Go 文件／约 2.8 万行、56 个测试文件，`go.mod` 为 `module identity-api` + `go 1.24.0`（73 个文件用该导入前缀）；`cmd/identity-api/main.go`（847 行）用 15 个默认 `false` 的试点 flag、三种独占模式与字面 loopback 校验装配，`internal/identity/http.go` 有 37 条静态 `routes` 与 `Options.Operations`／`Options.Internal` 运行时判权，缺省即 `503002`，`NewHandler` 自实现 `match()`、`X-Request-ID`、`Cache-Control: no-store` 与三字段信封；10 个 `openapi.*.yaml` 合计 34 条路径／37 个 operationId，其中 `web-admin-target` 9 条与 `worker-background-target-v1-review` 4 条未注册；`configureAuthPolicy`／`configureNativeGatewayExchange` 有实现与测试却不进组合根；`database/identity_auth/schema.sql`（16 表）与 `database/employee_org_sync/schema.sql`（8 表）为「评审稿，非冻结」设计基线，与 Go 仓储引用的 `identity_auth.identity_platform_session` 等历史试点表名系统性不同；`schema/` 已删除但测试仍有 10 处 `../../schema/...`、约 30 处 `candidate/*.sql` 与不存在的 `./internal/task-coordinator`，集成测试依赖外部 DSN/二进制而默认 `t.Skip`；`internal/directorycheckpoint` 已具备 journal 检查点与 compare-and-advance 重放。

## Goals / Non-Goals

**Goals:** 在「方案定行为、分册与评审稿定线规、代码只作适配」的前提下，把试点骨架收敛为覆盖全部逐接口定义的可维护实现；新增 `production` 装配并使三类租户、绑定/入驻、登录事务与会话族、委托与网关凭据、撤权与事件成为互不耦合的窄端口能力；以 6 个能力增量规格与可复验任务固化行为，保持候选默认关闭与 `GATE_PENDING` 台账证据分级。

**Non-Goals:** 不改正式方案、API 分册、OpenAPI 评审稿、约束规范、评审状态清单与 `openspec/specs/` 主规格正文；不裁定 `ID-G1`–`ID-G5`／`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05`／`Q1`–`Q8` 的责任域取值；不注册 Web §1A、`tenant_kind`、`P0_BG_TARGET_V1`、目录 11 项与 W1 受众迁移等候选入口；不实现 Dify 专属身份桥、不建设第二套员工/权限目录、不代控制面签令牌、不直写计量或任务状态；不以静态校验、隔离测试或 `openspec validate --strict` 替代联签、真实联验与生产放行。

## Decisions

### D1 单一权威：技术方案文档为准（用户裁决 2026-12-30）
总体方案 §2/§4 定职责与信任根，技术方案 §1–§9 定行为与数值边界，API 分册 §0–§5 与 OpenAPI 评审稿定字段级线规，02–07 规范定硬约束；发现差异按 07 §2「先确认、不得以实现反推规范」由 [proposal.md](proposal.md) 与 D11 冲突台账承接，代码不择一而行、不静默改写正文。**取舍／备选：** 以试点报文或历史表名反推规范、以本地目录改写冒充台账结论，都会破坏单一状态源，故都不选。

### D2 完整逐操作目录与 `production` 装配（用户裁决 2026-12-30）
建立 `(method, path, operationId, 审核状态, 候选开关)` 目录与逐操作窄端口装配点，覆盖 24 个逐接口定义、Web/目录/Worker/工作流分支；在 pilot 开关之外新增 `production`，`Load()` 读可信配置、`Validate()` 强制校验环境、唯一默认个人租户、策略、权威目录与连接、TLS/CA/pin、秘密引用与最小权限角色围栏、`assemble()` 仅注入真实适配器。**取舍／备选：** 只收敛试点差异可少改代码，但无法消除三种独占模式分叉与「无正式装配」缺口；把 `production` 做成 pilot flag 组合会形成隐式降级，故都不选。

### D3 全部接口建骨架、候选开关隔离（用户裁决 2026-12-30）
目录与窄端口覆盖候选路径，但候选分支只在独立装配点登记、默认关闭、不注册路由、不生成生产客户端、不生成目标 SDK 输入；`Options.Operations` 缺省仍 `503002`，浏览器路由缺省裸 `503`，启动期固定证书 pin 判权器复用 `PinnedServicePeer` 语义，各服务证书固定值互不重合。**取舍／备选：** 直接注册候选路由会违反清单「候选不挂载、不注册」并提前冻结契约；完全不建骨架又会让后续接入改路由表，故都不选。

### D4 分层、模块名归位与夹具可复验（用户裁决 2026-12-30）
`cmd/identity-api` 承担组合根；`internal/identity` 保持 HTTP/领域契约、错误信封与窄端口，不导入 `internal/pgstore`；`internal/pgstore`／`internal/provider/*` 单向作仓储与防腐层；`internal/directorycheckpoint` 保持目录侧独立检查点。模块名统一 `dashu-identity` 并同步导入前缀与架构断言，删除的 `schema/` 夹具替换为仓内可复验夹具或精确登记阻塞。**取舍／备选：** 一次性把 Go 仓储切到 16+8 表基线会超出裁决范围并需责任域签认；保留旧模块名则与目录/12 部署单元口径长期漂移，故都不选。

### D5 租户、绑定与入驻的权威事务边界
按技术方案 §2/§2.3 把策略修订、权威目录成员键与四元组绑定作为写时一致性与并发串行坐标；首次入驻在服务端事务内复用或原子建档 `employee_id`，禁止按姓名/邮箱/手机号匹配与多目录自动归并；`connection_id` 只作路由配置引用，客户端自报租户/策略/上游地址一律不作为事实。**取舍／备选：** 用「未映射即拒绝」的试点基线冒充正式入驻策略、或放宽绑定校验实现自动入驻，都会与 §2.3 L59 直接冲突，故不选。

### D6 登录事务、会话族与密码/Web 两类会话隔离
桌面事务 `CREATED → CALLBACK_PROCESSING → READY → EXCHANGED` 与七字段 `PlatformSession` 由一次性码消费＋会话写入同事务保证；刷新族单次轮换、短窗恢复与绝对截止由条件写和凭证族状态保证；密码凭据用 Argon2id 固定成本参数与统一失败语义，Web Cookie 会话族独立持久化且仅作候选登记，桌面 10 分钟/8 小时/24 小时与 Web 30 分钟/8 小时不混用常量。**取舍／备选：** 把 Web 会话复用桌面会话表或把 `DPoP` 当作受管证明，会破坏 §3.1 与 §3 的隔离边界，故不选。

### D7 委托上界、双次核验与工作负载分受众
委托签发绑定精确授权与 `policy_revision`，兑换按委托/会话或租约/任务截止/配置上限取最早值；`verifyGatewayToken` 按 `admission`／`pre_upstream` 对同一 `invocation_id` 作时点判定且不缓存正向许可；TaskBFF 目标签发/验真与 `origin_ref` 来源登记采用独立专用 mTLS 授权，WORKER/TASK、WORKFLOW/TASK、INPUT_READ、DEBUG/RELEASE 与目录/成果受众互不共用。**取舍／备选：** 以 `delegation_ref` 或签名 TTL 代替在线判定、以旧单字段回执入队，都会伪造权威事实，故不选。

### D8 撤权原子提交与 `REV-03` 边界分开
撤权以权威拒绝事实或单调修订、审计索引与发件箱同事务提交，四个在线验权点在 `t0` 之后的新准入立即拒绝；跨域 `t0→t2` 只承诺边界可证明与逐次独立在线验权，按 `REV-03` 登记 `GATE_PENDING`，不宣称跨域原子顺序或零竞态；权威不可用一律 `503002` 失败关闭。**取舍／备选：** 用 `REV-03` 未签认放宽 Identity 侧门禁，或用「撤权后立即拒绝」覆盖成果 `DRAINED` 窗口，都会越界，故不选。

### D9 幂等键域、错误码+描述与追踪脱敏
`Idempotency-Key` 键域为「租户＋环境＋可信调用方＋操作＋规范化参数摘要」，重复先验权、同键异参 `409002`、结果未知按原键查证。层间 `error` 一律使用项目既有 `internal/platform/specconst` 包的带码错误类型：仓内 `dashu-artifact`／`dashu-knowledge`／`dashu-control-plane`／`dashu-metering` 均已有该包，分别以 `Fault`（`New`／`Wrap`／`Code`／`Status`，`knowledge` 更直接让 `Fault int` 实现 `error`）或 `CodedError`（`Fail`／`Wrap`／`CodeOf`／`Status`＋`statusOf` 登记码表）承载「已登记六位码 + 可安全展示描述 + `Unwrap()` 原因链」；`dashu-identity` 目前没有该包，只有 `internal/identity/http.go` 的 `envelope` 与 `writeJSON(status, code, message, data)` 加散落的 15 个码字面量，故按同名同职责惯例补齐本仓库 `internal/platform/specconst`，把裸 `error` 收敛为带码错误，传输层只做取码与映射、不猜码。各仓库是独立 Go module，`internal` 包不可跨 module import，因此不引入其他服务的 `specconst`，也不新造第二套错误框架。异常返回统一 `code`/`message`/`data` 与已登记六位码、可安全展示描述，同步错误满足 `floor(code/1000)==HTTP`；`X-Request-ID` 每入口新建、W3C `traceparent` 仅作诊断，令牌/验证码/证明原文/回跳查询串与原因链原文不进日志或响应正文。**取舍／备选：** 随机 hex 幂等键、纯文本错误或让传输层从文案猜码便于实现但无法跨层恢复与选码评审；为 identity 另建 `errcode`／`apierror` 包会与四个既有仓库的惯例割裂，故都不选。

### D10 SQL 入口统一 `schema.sql`、表名偏差只登记（用户裁决 2026-12-30）
仓内唯一库基线 SQL 命名为 `database/<库名>/schema.sql`（现有 `database/identity_auth/schema.sql` 与 `database/employee_org_sync/schema.sql` 已符合），`internal/directorycheckpoint/001_checkpoint.sql` 是迁移检查点、不属空库基线入口，不参与本次统一；两份 SQL 与 10 个 OpenAPI 评审稿只读对齐，修好测试夹具引用使 `go test ./... -count=1` 可判定。02 §1「`<库名>.sql` 为统一入口、旧名 `schema.sql` 不再作为统一根入口」、[归档 `identity-db` 设计](<../archive/2026-12-28-identity-db/design.md>) L173 的 `identity_auth.sql` 以及 Go 仓储历史试点表名，均按 D11 逐条登记为文档口径差异，不改正文、不另建 `<库名>.sql` 别名、不切换 Go 仓储。该具体裁决优先于 D1「原则上以技术方案文档为准」的一般口径，不改变其余决策仍以文档为权威。**取舍／备选：** 保留 `<库名>.sql`／`identity_auth.sql` 双名并存会延续四层命名漂移，删除现有 `schema.sql` 改名会破坏代码目录评审稿布局并需责任域签认，保持夹具断裂又会丧失可复验证据，故都不选。

### D11 六类冲突登记

| 冲突类别 | 登记内容 | 默认阻断 |
|---|---|---|
| 归属冲突 | Identity 只管平台身份/会话/委托/撤权；对象授权归统一权限、任务状态归任务中心、组织事实归企业身份源、额度归计量、控制面不读身份库 | 依赖未接线或权威不可用返回正式依赖错误，不代判权、不发推理网关凭据；责任域为 Identity/权限/任务中心/计量/网关，需联签与在线验权回执 |
| 方案命名与目录冲突 | `module identity-api` vs 目录 `dashu-identity`；文档 `01-现行技术方案`／`02-约束与规范`／`03-接口与协议` vs 实际目录；清单「悬空链接 0」口径 | 只归位模块名，不改文档正文、不代台账下结论；责任域为文档维护方，需台账静态校验与评审结论 |
| 协议冲突 | API 分册「接口级审核状态」vs 清单「接口状态唯一权威」；目标 `action`／`origin_ref`／`412001` vs 试点旧报文/单字段回执/`409001`；`x-contract-status: JOINT_REVIEW_REQUIRED` | 目标入口不宽松解码、不补造字段、不保留别名双轨，候选不注册；责任域为契约联签方，需 `BG-J01`–`J05` 与 `D1`–`D18` 签认 |
| 门禁冲突 | `ID-G1`–`ID-G5`、`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05`、`Q1`–`Q8`、Web §1A 与 `409003`、`P0_BG_TARGET_V1`、正式撤权生产授权器与来源登记证书 | 全部 `GATE_PENDING`、候选默认关闭，不自行编号、不推定冻结值、不宣称已验；责任域为联合评审方，需签认与实测证据 |
| 历史证据冲突 | 归档 `ID-01`–`ID-10` 未并入主规格；`identity_auth` 16 表／`employee_org_sync` 8 表评审稿与 Go 历史表名；SQL 命名已裁决统一 `schema.sql` 但 02 §1／归档 L173 仍写 `<库名>.sql`／`identity_auth.sql`；网关令牌 2/5 分钟与 30 秒/5 分钟分档 | 归档 delta 只作对齐依赖、编号另起，按 [IDHA-08](specs/identity-host-assembly/spec.md) 断言唯一命名且不建别名，文档差异登记不改写，分档常量按凭据类别具名不合并；责任域为规格与数据责任人 |
| 版本状态冲突 | 技术方案「设计评审通过」vs「API 契约未冻结／P0-BG 未通过上线验收」；`1.0.0-pilot`／`1.0.0-review`／`1.0.0-review.1` 并存；Go `1.24.0` 冻结基线 vs 本机其他版本；定稿与启用分离 | 制品统一写「目标档/内部设计基线定稿/候选默认关闭」，不把定版写成已启用或已部署；责任域为发布责任域，需冻结清单与同条件复测 |

### D12 能力归属与需求编号
6 个能力分别以 `IDCA`／`IDTA`／`IDPS`／`IDCD`／`IDRE`／`IDHA` 前缀编号，避开归档 `ID-01`–`ID-10` 与桌面 `DDID-*`；每个需求 2 个可判定 WHEN/THEN 场景，[tasks.md](tasks.md) 逐项回链。**取舍／备选：** 沿用归档编号会与「未并入主规格」状态冲突，把多个行为塞进一个需求会使场景不可判定，故都不选。

### D13 质量门禁、证据分级与验收顺序
04 §5 只作用于新增/修改的手写 Go 代码；`go test ./... -count=1`／`go vet ./...`／`go test -race ./...`／`openspec validate dashu-identity-dev --strict` 为开发线门禁；证据按「模拟／真实组件集成／隔离端到端／正式验收」四级标注，`P0-BG / REL-05 → P0-LOCAL` 与 `BG-S*` 为验收线，两线不互相替代。**取舍／备选：** 以一次性改写历史存量凑注释比例、以本机其他 Go 版本结果冒充 `go1.24.0` 同条件复测，均超出范围且削弱证据，故不选。

### D14 本期范围调整：企业侧能力 `延期`（用户裁决 2026-12-30）
总体方案 V3.5 §2.3／§4.3／§14.3 明确本期暂不开发企业侧能力：独立企业租户、企业微信／钉钉／飞书等企业连接与企业登录来源、企业组织目录与成员核验、企业协作与群协同按[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 的 `延期` 保留目标设计，不注册、不调用、不作为本期前置依赖；本期登录统一采用平台内部账号密码 `localaccount` 与默认个人租户，**协议暂时不改**，正式文档与 `openspec/specs/` 主规格不改写。由此 4.6 只交付 `syncEmployeeBinding` 的**机制层不变量**（目录同步专用 mTLS 判权、`source_revision` 单调与去重、`active` 当前连接语义、目录新鲜度失败关闭、compare-and-advance 重放）及其开发线静态/隔离证据；不新增企业连接入口、不注册企业侧路由或调用、不宣告启用或放行，也不因范围收敛删除既有目标设计。企业侧能力恢复启用须按 §14 门禁、责任域签认、真实联验与清单「变更顺序（固化）」另行评审；`GATE_PENDING` 状态不提级。**取舍／备选：** 把本期收敛写成协议删改、以试点 flag 默认关闭冒充企业侧能力已注册，或跳过机制层不变量导致企业侧恢复时缺少可复验口径，均不选。

## 6 个能力与需求归属

| 能力增量规格 | 需求编号 | 主要代码承接 |
|---|---|---|
| [identity-contract-api](specs/identity-contract-api/spec.md) | `IDCA-01`–`08` | `internal/identity/http.go`、错误信封与公共头、逐操作目录与候选开关、`internal/platform/specconst` 带码错误包 |
| [identity-tenant-admission](specs/identity-tenant-admission/spec.md) | `IDTA-01`–`07` | `internal/identity/{auth_policy,account_management,binding_sync,password_credential}.go`、`internal/pgstore/*`、`internal/provider/*` |
| [identity-platform-session](specs/identity-platform-session/spec.md) | `IDPS-01`–`07` | `internal/identity/{login,session,session_exchange,session_renewal,dpop,password_login}.go`、`internal/pgstore/password_session_*` |
| [identity-credential-delegation](specs/identity-credential-delegation/spec.md) | `IDCD-01`–`07` | `internal/identity/{task_bff,worker_runtime,workflow_delegation*,workflow_input_identity,native_gateway}.go`、`internal/pgstore/worker_*` |
| [identity-revocation-events](specs/identity-revocation-events/spec.md) | `IDRE-01`–`06` | `internal/identity/revocation.go`、`internal/pgstore/revocation.go`、`internal/directorycheckpoint/*`、`identity_outbox` 适配 |
| [identity-host-assembly](specs/identity-host-assembly/spec.md) | `IDHA-01`–`08` | `cmd/identity-api/{main,auth_policy_wiring,native_gateway_wiring,workflow_input,local_*}.go`、`go.mod`、测试夹具与静态检查脚本 |

## Risks / Trade-offs

- [全量骨架覆盖 24 个逐接口定义与 10 个 OpenAPI 评审稿，但 6 个分支通过设计审核、约 46 行仍为试点/待审] → 以目录状态标注与候选开关把「建骨架」「已审核」「已启用」三者分离，先落 IDCA 的目录与红线断言再铺接口，避免把候选写成现行。
- [identity 缺 `internal/platform/specconst`，内部返回裸 `error` + 数字码参数，且各仓库是独立 Go module 不能跨 module 复用包] → 按四个既有仓库同名同职责惯例补齐本仓库带码错误类型与登记码表，以 [IDCA-08](specs/identity-contract-api/spec.md) 的静态断言与表驱动用例覆盖裸错误上抛、跨层包装与响应映射，不另造框架。
- [15 个 pilot flag 与三种独占模式、`Options.Operations` 隐式装配共存，收敛时易牵动启动测试与证书 pin 互斥校验] → 以 D2 的 `Load/Validate/assemble` 单一组合根分面并保留试点为隔离分面，逐组跑 `cmd/identity-api` 的 6 个测试文件，保留 `PinnedServicePeer` 与角色围栏断言。
- [SQL 命名裁决覆盖 02 §1 与归档设计的 `<库名>.sql`／`identity_auth.sql` 口径，且两份评审稿（16+8 表）与 Go 仓储历史试点表名系统性不同、`schema/` 已删除] → D4/D10 按 `schema.sql` 唯一命名并只修夹具引用与静态断言、登记偏差，不切换仓储、不改设计稿正文、不建兼容别名；缺 DSN/二进制的集成测试精确登记阻塞而非冒充通过。
- [目标线规与试点线规同路径并存（`action`、`origin_ref`、`412001`）] → D3/D7 以目标分支为唯一装配依据且不宽松解码，旧报文反例进入表驱动用例；不以兼容解码换取联调通过。
- [撤权跨域封闭生效边界 `REV-03` 未签认，而 Identity 侧新准入必须立即拒绝] → D8 按 `t0` 与 `t0→t2` 分开陈述，不互相覆盖，四时点证据由责任域给出。
- [幂等保留期 `IDEM-02`、错误码 `ERR-01`、网关协议 `SSE-04` 与审计承载 `AUD-05` 未冻结] → D9/D11 一律具名常量按凭据类别分档、`GATE_PENDING` 台账不提级，不自行编号或推定冻结值。
- [`production` 模式装配通过不等于放行，静态校验也不等于真实联验] → D13 四级证据标注与 IDHA-07 门禁移交，首份交付物由责任域签认方给出。

## Migration Plan

1. 静态基线：冻结 [proposal.md](proposal.md)、6 个增量规格、本设计与任务清单，运行 `openspec validate dashu-identity-dev --strict` 与现有 `go test ./... -count=1` 记录基线结果，登记 D11 六类冲突与 `GATE_PENDING` 初值。
2. 组合根与分层：按 D2/D4 归位模块名/导入前缀，拆 `Load()`／`Validate()`／`assemble()`，新增 `production` 配置校验与 `--check-config`／装配校验分面，复用启动期证书 pin 与最小权限角色围栏；验证缺配置拒绝启动且试点模式不改变默认关闭行为。
3. 契约与目录：按 IDCA 建立逐操作目录、状态标注、T/J/B/K/P/M 头、三字段信封与 `405`/路径策略、载荷与预算上限、幂等键域与原键查证；先补齐 `internal/platform/specconst` 带码错误包与登记码表，再让各层 `error` 统一带码（`IDCA-08`）；补静态检查与 `t.Run` 反例，验证目标分支拒绝旧报文且无裸错误跨层上抛。
4. 租户、会话与凭据：按 IDTA/IDPS/IDCD 依次落地策略与绑定、登录事务与七字段会话、刷新轮换与退出、委托与网关兑换/核验、TaskBFF 与 `origin_ref`；每组自带测试与文档，保持 Web 与工作负载候选开关默认关闭。
5. 撤权与事件：按 IDRE 落地授权证据、原子权威拒绝事实、四个在线验权点、发件箱与厂商事件收件箱、目录对账与失败关闭；用表驱动用例覆盖迟到事件、权威不可用与最终准入竞争，并跑 `go test -race ./...`。
6. 质量与联调：按 D13 跑 Go 门禁与严格校验，按 04 §3.1 提供可重复联调入口与四级证据标注，对照 `BG-S*`／`P0-BG` 判据只作设计侧核对不提级；缺外部夹具与 `go1.24.0` 同条件复测精确登记为阻塞。
7. 回滚与门禁移交：组合根改造以 D2 前提交为回滚点、模块名变更以 `cmd` 与导入前缀为回滚单元，SQL 命名以 `database/<库名>/schema.sql` 现状为基线不新增别名，协议目标线规不改正式文档与评审稿；最终台账仍为 `GATE_PENDING`，不注册候选入口、不并入 `openspec/specs/`、不宣称联签或放行。

## 阶段边界与门禁移交

本变更只交付开发线实现口径与可复验证据；`ID-G1`–`ID-G5`、`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05`、`Q1`–`Q8`、Web §1A 与 `409003`、`tenant_kind`、目录 4+4+3 项、`P0_BG_TARGET_V1`、W1 受众迁移、正式撤权生产授权器与任务来源登记证书、`P0-BG / REL-05`／`P0-LOCAL`、`BG-J01`–`BG-J05`／`D1`–`D18`／`BG-S*` 全部保持 `GATE_PENDING` 或待签，责任域取值由签认方给出首份交付物，不代签、不提级、不启用。静态校验、隔离测试与 `openspec validate --strict` 只证明材料满足工具校验；归档不解除门禁，6 个增量规格不并入 `openspec/specs/`，不宣称真实联验或生产放行。
