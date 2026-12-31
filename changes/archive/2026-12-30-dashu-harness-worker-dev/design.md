# Design

## Context

动机见 [proposal.md](proposal.md#why)；权威基准依次为 [总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§5.2.1/§5.7/§11.3/§14.2、[Harness Worker 技术方案 V1.0](<../../../dashu-document/01-技术方案/Harness Worker 技术方案-正式版-V1.0.md>) §1–§5、[Worker API 分册 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>) §1–§5、[输入/输出 Schema 与 13 个夹具](<../../../dashu-document/03-接口协议/02-服务 API 分册/>)、[部署证据](<../../../dashu-document/03-接口协议/02-服务 API 分册/openapi.worker-deployment-evidence-v1-review.yaml>) 与 [后台成果](<../../../dashu-document/03-接口协议/02-服务 API 分册/openapi.worker-background-artifact-v1-review.yaml>) 评审稿、[03](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>)/[04](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)/[05](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>)/[07](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) 约束、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 及 [Worker 零业务库归档设计](<../archive/2026-12-29-dashu-harness-worker-db/design.md>)。

关键现状：`dashu-harness-worker` 有 27 个文件、`go.mod` 为 `module harness-worker` + `go 1.24.0` 且零第三方依赖；`cmd/harness-worker/main.go` 的 `deploymentRuntime` 默认 nil，`assembly.go` 的 `assembleGovernedRuntime` 因 `PlanMaterializer`／`ExecutionReadCredentialSource` 无实现而必然失败，默认二进制打印 `run disabled`；`internal/worker` 已有严格 JSON 解码（`client.go` 的重复键/深度 24/精确标签）、TLS1.3 mTLS、双受众读回、flock + `fsync` + rename 的 journal、7 相状态机与 8 个 Go 测试文件；`bridge.mjs`／`bridgeruntime.go` 为 stdin/stdout NDJSON + JSON-RPC 2.0（`adapter/hello`、`run/start`、`run/cancel`）、256 KiB 单帧、unix 进程组 `SIGKILL` 回收、`sdk-runtime.mjs` 锁定 `0.3.0-rc.4` 并以 `managed.patch.yml` 装配；`main.go` 另有 `/readyz` 状态码监听。集成测试默认 skip，依赖 `HARNESS_PROBE_SDK_ROOT`／`HARNESS_PROBE_NODE` 等外部夹具环境变量，无 CI 配置。

## Goals / Non-Goals

**Goals:** 在零业务库、无业务入站路由、不持任务权威状态的前提下，把试点骨架收敛为方案 §3.1「一次描述输入 + 单向事件/结果 + 可信运行时停止」的可维护实现；把领取围栏、执行控制/证据、短期委托、成果/结果报告与宿主装配分成互不耦合的窄端口与实现，补齐仓内组合根与配置校验；以 6 个能力增量规格与可复验任务固化行为，保持 `GATE_PENDING` 台账与证据分级。

**Non-Goals:** 不改正式方案、API 分册、Schema、fixtures、OpenAPI 评审稿、约束规范与 `openspec/specs/` 主规格正文；不裁定 `ERR-01` 新 504 段编号、`IDEM-02` 保留期、`REV-03` 撤权边界、`SSE-04` 六项协议与 `AUD-05` 审计承载等责任域取值；不注册 P1-MCP／材料工具选集、不启用 20 秒出口保护与 40 秒停止交付候选、不宣称双后端复验或停止后 SDK/业务连接完整关闭已验证；不新增消息队列、Agent 服务、调度器、业务数据表或自研双向 RPC；不以静态校验、隔离测试、OpenSpec 严格校验替代联签、真实联验与生产放行。

## Decisions

### D1 单一权威与设计分层：方案定行为、分册与 Schema 定线规、代码只作适配
总体图 2B 与技术方案 §1–§3 定职责边界，API 分册 §1–§5 与输入/输出 Schema 定字段级线规，代码仅实现适配；发现差异按总体 §核心时序图基准「先定位差异、评审确认、统一更新后恢复开发」，由 [proposal.md](proposal.md) 的冲突台账承接，不在实现中择一而行。**取舍／备选：** 以代码现状或归档 `HW-*`／`HWDB-*` 反推规范、或以本地目录改写冒充台账结论，都会破坏单一状态源，故都不选。

### D2 一次性执行描述替换双向 JSON-RPC（用户裁决 2026-12-30，BREAKING）
`bridge.mjs` 与 `bridgeruntime.go` 收敛为「启动即取得符合输入 Schema 的单次描述、仅向外写 EVENT/RESULT 帧」；舍弃 `adapter/hello`、`run/start`、`run/cancel`、启动关联 ID 与本地 RPC 状态机，停止由宿主可信运行时的 `Stop`／`Reclaim` 完成。Node 侧 `sdk-driver.mjs`／`sdk-runtime.mjs` 保留受管 SDK 装配与 `promptToCompletion` 主链路，但输出改为固定脱敏摘要与状态—原因组合。**取舍／备选：** 保留 RPC 并只补装配可少改代码，但与方案 §3.1 明确取消项正面冲突且使停止不可独立核验；把差异全部推给门禁又会让实现长期偏离目标档，故都不选。

### D3 契约校验前置、双向独立
宿主发送前与入口接收后各校验一次 13 必填字段、`$defs`、`additionalProperties: false`、256 KiB、`epoch` 安全整数与非法句柄；输出侧按 `oneOf` 两分支校验 `sequence` 连续、`run_key` 一致、`READY` 首帧唯一、结果末帧唯一与 4 条 `if/then`。**取舍／备选：** 只在宿主校验会信任沙箱边界内的入口，只在入口校验会让宿主消费未过滤帧；截断超限帧当作有效帧属降级兼容，故都不选。

### D4 领取围栏与执行控制分离
`HWCA` 管 `run_key`、租约、原键查证与恢复边界；`HWRC` 管 `PREPARE/EXECUTE/CLOSE`、`revision` 投递、部署证据与沙箱五语义；二者以 `run_key` 关联而不共享状态对象。`CLOSE` 永久优先、撤权立即封闭，仅 `EXECUTE + APPLIED` 且围栏/版本/期限一致才允许首次业务出站。**取舍／备选：** 用 `READY` 或本地进程存在性替代可信 `Inspect`、用停止证明替代独立容量证明，均会伪造权威事实，故不选。

### D5 双受众凭据与每 `run_key` 模型代理
沿用 `identity.go`／`execution.go` 的受众校验与 `RawSubjectPublicKeyInfo` 独立比对，把 `taskRecovery`／`runtimeRead` 保持为两份独立读回；按总体 §5.2.1 为每个有效 `run_key` 建独立监听与 32 字节本机访问密钥，仅启动子进程时注入 `DEEPSEEK_BASE_URL`／`DEEPSEEK_API_KEY` 与 `expandTemplates: true`。`invocation_id` 只取可信网关响应头。**取舍／备选：** 宿主全局共享代理或沙箱内回环转接/sidecar 会扩大凭据作用域、违反 §5.2.1 与 §9.1，故不选。

### D6 独占 journal 只作恢复记录
保留 flock + `state.json` 原子写与 `EXECUTION_UNCERTAIN` 前置写盘，但把持久化范围收窄为原领取、实例、外部意图/调用关联与待核对引用；`State.Job *Pull` 中的指令全文、材料与渲染后提示词改为仅在内存传递并写入架构红线断言。**取舍／备选：** 为「重启后能继续渲染」而持久化指令全文违反归档 D8，另建业务表则违反零业务库，故都不选。

### D7 幂等键域与报告原键查证
把 `key()` 的随机 hex 改为「租户＋环境＋可信调用者＋操作＋目标」规范化键域，POST 强制 `Idempotency-Key`、清空 `GetBody` 防传输层重放；`finishReport` 仅在权威终态回执核对后复位，同键异参 `409002`，丢回执按原键原操作查证。**取舍／备选：** 随机键便于实现但无法跨进程原键恢复；把 4xx 一律终止循环会丢 `409002` 语义，故都不选。

### D8 异常返回必须同时带错误码、错误描述与原因链
统一 05 §1–§5 与 03 §2.1 的 `code`/`message`/`data` 信封，内部错误类型携带已登记六位码、可安全展示描述与原因链，`failure_code` 按 `500001`／`503002`／`403001` 实际原因选取；同步错误满足 `floor(code/1000)==HTTP`；桥接失败不再固定映射 `500001` 而按原因链选码，禁裸错误上抛与纯文本 `http.Error`。**取舍／备选：** 只用文本错误或自行编号会破坏 05 §6 评审；把超时未决一律标 `500001` 会把未知当确定失败，故都不选。

### D9 组合根、分层与模块名归位
`cmd/harness-worker` 承担 `Load()`／`Validate()`／`assemble()` 与窄端口注入，`internal/worker` 按入口/运行循环/接口适配/证据与回执分组；模块名统一为 `dashu-harness-worker` 并同步导入前缀与 `architecture` 断言；生产装配缺配置拒绝启动且不回落演示模式，`/readyz` 只作非业务健康探测并登记为冲突项待责任域确认。**取舍／备选：** 在 `internal/worker` 内做全局装配或保留 `run disabled` 默认路径会形成隐式降级、割裂组合根，故不选。

### D10 候选默认关闭、门禁与证据分级（用户裁决 2026-12-30）
P1 工具/材料、20 秒出口保护与 40 秒停止交付、`REL-05`、5 项 `GATE_PENDING`、`BG-S27`–`S31` 与双后端待核项一律只登记状态/差异/责任域；04 §3.1 联调入口按「模拟／真实组件集成／隔离端到端／正式验收」四级标注证据，缺条件精确记录阻塞；`GOTOOLCHAIN=go1.24.0` 同条件复测与关键夹具环境变量缺失登记为阻塞而非失败假设。**取舍／备选：** 以代码内 10 秒停止窗口或隔离测试提级契约口径、以 Mock 端到端声称验收通过，均属「以实现反推规范」，故不选。

### D11 六类冲突登记

| 冲突类别 | 登记内容 | 默认阻断 |
|---|---|---|
| 归属冲突 | `invocation_id` 仅取网关响应头、成果接纳由统一成果服务、恢复决策由任务中心、额度与结算由计量；Worker 不代判权、不重算费用、不写审计 | 依赖未接线或权威不可用时返回正式依赖错误，不伪造成功；责任域为 Identity/Higress/统一成果/任务中心/计量，需签认与真实联验回执 |
| 方案命名与目录冲突 | `module harness-worker` vs 目录 `dashu-harness-worker`；文档链接 `03-接口与协议`／`01-现行技术方案`／`05-部署与使用手册` vs 实际目录；清单「悬空链接 0」口径 | 代码内只归位模块名，不改文档正文、不代台账下结论；责任域为文档维护方，需台账静态校验与评审结论 |
| 协议冲突 | 方案 §3.1 取消双向 RPC vs 现有 NDJSON+JSON-RPC；`READY` 与可信 `Inspect`；`P0_BG_TARGET_V1` 唯一目标档 vs 旧兼容形状；`x-review-status: JOINT_REVIEW_REQUIRED` | 已按用户裁决收敛为一次性协议，但不注册候选入口、不回落旧形状；责任域为契约联签方，需 `BG-J01`–`J05` 与 `D1`–`D18` 签认 |
| 门禁冲突 | 20 秒出口保护／40 秒停止交付与代码 10 秒窗口；`ERR-01` 需新 504 段编号；`IDEM-02` 保留期、`REV-03` 撤权边界、`SSE-04` 六项协议、`AUD-05` 承载；技术方案 §4 两项待核与 §5 五项验收 | 全部 `GATE_PENDING` 且候选默认关闭，不自行编号、不推定取值、不宣称已验；责任域为联合评审方，需联签与实测证据 |
| 历史证据冲突 | 归档 `HW-01`–`HW-06`／`HWDB-01`–`HWDB-08` 未并入主规格；`BG-S*` 设计侧判据与静态校验结论；`/readyz`、随机 hex 幂等键、journal 持久化指令全文 | 归档 delta 只作对齐依赖、编号另起，静态校验不提级为验收；责任域为规格维护方与测试责任域，需正式验收等级证据 |
| 版本状态冲突 | 技术方案「唯一正式依据」与清单「不宣告现行／已启用」；`0.3.0-rc.4`、Go `1.24.0`、Node `24.22.3` 冻结基线 vs 本机 go1.27.5/node v25.9.0；部署手册 §4A「尚未完成装配」；定稿与启用分离 | 不把技术方案定版写成已启用/已部署，不据本机工具链提级；责任域为发布责任域，需冻结清单与同条件复测证据 |

### D12 能力归属与需求编号
6 个能力分别以 `HWCA`／`HWEC`／`HWRC`／`HWCD`／`HWRR`／`HWHA` 前缀编号，避开归档 `HW-`／`HWDB-`；每个需求 2 个可判定 WHEN/THEN 场景，[tasks.md](tasks.md) 逐项回链。**取舍／备选：** 沿用归档编号会导致与主规格未并入状态冲突，把多个行为塞进一个需求会使场景不可判定，故都不选。

### D13 质量门禁与验收顺序
`gofmt`、≤120 列、函数 ≤80 行、简体中文有效注释 ≥30%、具名常量、表驱动 `t.Run`、禁用 `gomonkey` 只作用于新增/修改的手写 Go 代码；`GOTOOLCHAIN=local go test ./... -count=1`／`go vet ./...`／`go test -race ./...`／`node --test bridge.test.mjs sdk-probe.test.mjs`／`openspec validate dashu-harness-worker-dev --strict` 为开发线门禁；`P0-BG → P0-LOCAL → P1-MCP` 与 `BG-S*` 为验收线，两线不互相替代。**取舍／备选：** 一次性改写历史存量以补齐注释比例、以本机其他 Go 版本结果冒充 `go1.24.0` 同条件复测，均超出本变更范围且削弱证据，故不选。

## 6 个能力与需求归属

| 能力增量规格 | 需求编号 | 主要代码承接 |
|---|---|---|
| [harness-worker-claim-admission](specs/harness-worker-claim-admission/spec.md) | `HWCA-01`–`06` | `model.go`、`client.go`、`runner.go`、`journal.go` |
| [harness-worker-execution-contract](specs/harness-worker-execution-contract/spec.md) | `HWEC-01`–`07` | `bridge.mjs`、`bridgeruntime.go`、`sdk-driver.mjs` |
| [harness-worker-runtime-control](specs/harness-worker-runtime-control/spec.md) | `HWRC-01`–`07` | `bridgeruntime_unix.go`／`_other.go`、`execution.go`、控制与证据适配 |
| [harness-worker-credential-delegation](specs/harness-worker-credential-delegation/spec.md) | `HWCD-01`–`06` | `identity.go`、`execution.go`、`assembly.go`、`sdk-runtime.mjs` |
| [harness-worker-result-reporting](specs/harness-worker-result-reporting/spec.md) | `HWRR-01`–`06` | `client.go`、`runner.go`、`journal.go` |
| [harness-worker-host-assembly](specs/harness-worker-host-assembly/spec.md) | `HWHA-01`–`07` | `cmd/harness-worker/{main.go,assembly.go}`、`go.mod`、测试与联调入口 |

## Risks / Trade-offs

- [BREAKING 桥接改造会牵动 3 个 Node 测试与 8 个 Go 测试文件，且 `TestMain` 把测试二进制自身复用为桥接 fixture] → 先按 `HWEC` 建立输入/输出 Schema 与夹具的表驱动断言，再替换握手路径，逐组落地各自测试，避免把测试集中到末组造成级联返工。
- [取消 `run/cancel` 后停止完全依赖宿主运行时，进程组清理为尽力而为，无法单独证明 SDK 后代已结束] → 以 `HWRC-05` 的可信 `Stop`／`Reclaim` 与独立容量证明为准，未知态记 `UNKNOWN` 并阻断重启；技术方案 §4 待核项保持登记，不宣称已验证。
- [`PlanMaterializer`／`ExecutionReadCredentialSource` 无仓内实现，默认二进制不可用] → D9 在组合根注入窄端口并补配置校验与仓内实现，缺配置显式拒绝启动；生产不注入内存 fixture。
- [P0 领取模型允许 ≤100 材料/工具，而桥接侧强制空集，形成授权即 `ErrInvalid`] → 候选默认关闭并登记 `GATE_PENDING`，输入 Schema 的 `$defs/p0` 约束作为唯一线规，避免两条口径漂移。
- [幂等键域、journal 范围与 `/readyz` 属跨责任域冲突] → D11 六类登记表默认阻断并交责任域签认，不以代码现状反推规范。
- [关键集成测试依赖外部夹具与环境变量，`GOTOOLCHAIN=go1.24.0` 同条件复测未取得] → 按 `HWHA-04`／`HWHA-05` 精确登记阻塞与证据等级，不以本机 go1.27.5/node v25.9.0 结果替代。
- [正式方案、分册与清单的状态表述存在「定版 ≠ 启用」的措辞差] → 制品统一写「目标档/内部设计基线定稿/候选默认关闭」，台账以清单单一状态源为准。

## Migration Plan

1. 静态基线：冻结 [proposal.md](proposal.md)、6 个增量规格、本设计与任务清单，运行 `openspec validate dashu-harness-worker-dev --strict` 与现有 `GOTOOLCHAIN=local go test ./... -count=1` 记录基线结果，登记 D11 六类冲突与 `GATE_PENDING` 初值。
2. 组合根与分层：按 D9 归位模块名/导入前缀，拆分 `Load()`／`Validate()`／`assemble()`，注入窄端口并补生产配置校验，补齐仓内 `PlanMaterializer` 与读凭据来源；验证启动/`--check-config` 分面与架构红线测试。
3. 协议收敛：按 D2/D3 把 `bridge.mjs`／`bridgeruntime.go` 改为一次性描述 + 单向 EVENT/RESULT，移除 RPC 握手与取消 RPC，接上 13 夹具正例/反例与输出 Schema 断言；同步 `sdk-driver.mjs` 与 Node 测试，逐文件保持 04 §5。
4. 领取、委托与控制：按 D4/D5/D7 落地围栏、双受众、独立代理、键域与 `revision` 投递，补 `Ensure/Inspect/Attach/Stop/Reclaim` 与部署证据组合校验；用表驱动 `t.Run` 覆盖撤权、缺序、过期、重复与失败边界。
5. 报告与错误语义：按 D8 统一错误码+描述+原因链、`code`/`message`/`data` 信封与 `failure_code` 选码，收敛成果绑定、原键查证与 `UNKNOWN` 不提交领域结果；验证 `go test -race ./...`。
6. 质量与联调：按 D13 跑 Go/Node 门禁与 `openspec validate --strict`，按 `HWHA-05` 提供可重复联调入口与四级证据标注，缺条件精确登记阻塞；对照 `BG-S*` 判据只作设计侧核对不提级。
7. 回滚与门禁移交：协议改造以 D2 前的提交为回滚点（不改正式文档与 Schema），模块名/装配变更以 `cmd` 单一组合根为回滚单元；最终台账仍为 `GATE_PENDING`，不注册候选入口、不并入 `openspec/specs/`、不宣称联签或放行。

## 阶段边界与门禁移交

本变更只交付开发线实现口径与可复验证据；`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05`、`REL-05`、`P1-MCP`、20 秒出口保护与 40 秒停止交付、双后端可行性、停止后 SDK/业务连接完整关闭、`BG-J01`–`BG-J05`／`D1`–`D18`／`BG-S01`–`BG-S31`、`P0-BG`／`P0-LOCAL`／`P1-MCP` 放行顺序与部署手册 §4A「尚未完成装配」全部保持 `GATE_PENDING` 或待签，责任域取值由签认方给出首份交付物，不代签、不提级、不启用。静态校验、隔离测试与 `openspec validate --strict` 只证明材料满足工具校验；归档不解除门禁，增量规格不并入 `openspec/specs/`，不宣称真实联验或生产放行。
