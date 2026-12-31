# Proposal

## Why

[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§11、[控制面专项设计 V1.3](<../../../dashu-document/01-技术方案/大树控制面专项设计-正式版-V1.3.md>) §1/§5/§9 与[控制面 API 协议 V1.0.10](<../../../dashu-document/03-接口协议/01-平台权威契约/大树控制面 API 协议-正式版-V1.0.10.md>) 已把 `dashu-control-panel` 定为桌面与 Web 共用的统一 BFF：零业务库、只作协议映射与用例编排，公开 `/api/v2` 103 条路径／121 个操作（115 项标注单一领域入口）、9 个分组，按[目标 OpenAPI](<../../../dashu-control-panel/openapi.control-v2-target.yaml>) 与[同源生成协议](<../../../dashu-control-panel/control-plane-api-protocol.md>) 定义字段级线规。但现有 Go 代码仍只是本机试点骨架：`CONTROL_MODE` 仅四种本地/试点模式并显式禁用 `production`，`local-demo` 只挂 33 条本机 Mock 路径、装配由内存 fixture 注入，97 项 `TARGET_DOWNSTREAM_GAP` 与 24 项 `TARGET_ADAPTER_VERIFICATION` 尚无逐操作目录与窄端口装配；`/api/v1` 到 `/api/v2` 仍自动双轨映射，配置装配在 `internal/bootstrap`，模块名 `control-plane-api` 与目录名不一致且 53 个 Go 文件硬编码该前缀，存量代码存在 04 §5 的行宽／函数长度／中文注释偏差。需按[提示词](prompt.md)完成全宿主开发，收敛为精简、层次清晰、不耦合、可维护的实现，同时守住零业务库与候选门禁红线。

## What Changes

- **目标契约全量骨架（用户裁决 2026-12-30）**：按 V1.0.10 的 103 路径／121 操作与 9 个分组建立逐操作 `(method, path, operationId)` 目录、`x-permission-action`／`x-authority`／`x-implementation-status` 元数据映射与窄端口装配；实现三字段 `code/message/data` 信封、23 个已登记六位错误码与同步状态等式、`X-Request-ID`／`Cache-Control: no-store`／`WWW-Authenticate`／W3C `traceparent`、写必填 `Idempotency-Key`、强 ETag 条件写、`limit`／`cursor` 分页与 405 无正文 + `Allow` 的路由层例外；不改正式 `/api/v2` 的方法、路径、`operationId` 与状态语义。
- **双分支可信上下文与逐动作授权**：桌面 Bearer（登录前 `/environment` 例外）与 Web Cookie 分支严格分离，公有受众、服务身份受众与对象/动作/项目/数据范围都由权威裁决；`default: DENY`，权限依赖不可用返回 `503/503002` 而非 `403` 或成功空列表，不信任客户端自报的员工／租户／角色，历史回执不授予新动作权限。
- **写命令受理与原键恢复**：`Idempotency-Key` 键域为租户＋环境＋可信调用者＋操作＋目标；同键同参重新验权后返回原回执、同键异参 `409002`；`201`／`202` 的 `Location` 与 `operation_id`/`status` 按正式协议分开，未知提交只按原键／原操作查证，超时、刷新、断链、换环境 MUST NOT 触发新提交或把 `202` 展示为成功。
- **读侧聚合与领域归属边界**：115 项 `x-target-private-operation`／`x-target-domain-service` 与 5 项 `x-target-domain-owners` 只作目标归属登记，经隔离的 HTTP 适配器超时、错误转换与受众隔离；控制面不持有 DB pool／SQL 驱动／Repository／下游凭据，不持久化领域事实、不代领域判权、不重算费用、不写审计、不缓存权威余额；下游未接线或必需依赖不可用时返回正式依赖错误，不以 Mock 伪造成功。
- **新增 `production` 装配模式（用户裁决 2026-12-30）**：在四种试点模式之外引入 `production`，启动强制校验真实 Identity 与领域依赖基址、受众、TLS/CA/客户端证书、环境与秘密引用，缺项拒绝启动且不回落演示模式；生产装配 MUST NOT 注入内存 fixture、静态开发 token 或 pilot 适配器；模式可用不等于放行，真实链路验收与上线门禁仍待责任域签认。
- **候选只登记门禁（用户裁决 2026-12-30）**：24 项交接评审、`D1`–`D5` 联签项、申请及办理精简候选与 `requestAccess` 确认头、Web `/api/v2/admin/access` 与 `409003`、W3/W2 候选、`77A` 等未冻结入口全部默认关闭并登记状态／差异／责任域为 `GATE_PENDING`，不注册候选路由、不进正式 103/121 目录、不生成目标 SDK 输入。
- **顺带整改存量（用户裁决 2026-12-30）**：把 `config.go`／`wiring.go`／架构红线测试从 `internal/bootstrap` 归入 `cmd/control-plane-api`（单一组合根并分离 `Load()`／`Validate()`／`assemble()`），统一 `go.mod` 模块名与目录名为 `dashu-control-panel` 并同步 53 个 Go 文件的导入前缀与 `architecture_test.go` 硬编码断言；清理 `/api/v1` 过渡双轨（发布前草案路由，不作已发布兼容基线），为新增／修改的手写 Go 代码落实 04 §5（≤120 列、函数 ≤80 行、简体中文有效注释 ≥30%、具名常量、表驱动 `t.Run`、禁用 `gomonkey`），补 `--check-config`／`--check-assembly` 校验分面与静态检查脚本。
- **质量门禁与证据**：`go test ./... -count=1`／`go vet ./...`／`go test -race ./... -count=1`、契约生成脚本 `--check`／`--check-published`／`--check-handoff`、`openspec validate dashu-control-panel-dev --strict` 与架构红线测试通过；静态校验、隔离测试与严格校验不作联签、真实联验或生产放行证据。

## Capabilities

### New Capabilities

- `control-plane-contract-api`：公开 103 路径／121 操作的正式目录与候选隔离、三字段信封、六位错误码与同步等式、公共头与 405／路径策略、协议版本与目标契约一致性校验。
- `control-plane-auth-context`：桌面 Bearer 与 Web Cookie 分支分离、可信用户／租户／环境／设备上下文、逐动作与对象／项目／数据范围验权、`default: DENY` 与授权依赖不可用的正式错误语义。
- `control-plane-command-orchestration`：写命令幂等键域与规范化摘要、条件写与受理回执、`operation_id`／`Location`、原键查证与重启恢复、未知事实不当成功。
- `control-plane-read-projection`：读侧游标分页与稳定排序、逐页验权、事件 `after_sequence` 续读、聚合投影不代替权威、依赖不可用不伪造空列表。
- `control-plane-downstream-adapters`：115 项单一领域入口与 5 项多域归属映射、隔离 HTTP 适配器与受众/证书/超时/错误转换、零业务库与零下游 DB 凭据红线、目标缺口状态不提级。
- `control-plane-host-assembly`：单一组合根与 `cmd` 装配、`production` 真实依赖校验、试点与候选开关默认关闭、模块名与目录归位、v1 双轨收敛、分层依赖与 Go 质量门禁、六类冲突与门禁移交。

### Modified Capabilities

无。[`control-panel-api-contract`](<../../specs/control-panel-api-contract/spec.md>)、[`workflow-definition-api`](<../../specs/workflow-definition-api/spec.md>)、[`metering-admission-api`](<../../specs/metering-admission-api/spec.md>) 与[控制面零业务库归档设计](<../archive/2026-12-29-dashu-control-panel-db/design.md>) 仅作公开投影、领域归属与设计分层的对齐依赖，本变更不改其要求；不改控制面公开 `/api/v2` 的方法、路径、`operationId` 与状态语义，也不改目标 OpenAPI 与同源生成协议的正文。

## Impact

- 代码范围：`dashu-control-panel`（`cmd/control-plane-api`、`internal/{domain,application,transport,infrastructure}`、`go.mod`/`go.sum`、目标运行时生成产物、Go 测试与静态检查脚本）；`openapi.*.yaml`、`control-plane-api-protocol.md`、`generate_*.py`、`dashu-document` 正式方案与 API 分册、其他服务仓库均只读对齐，不改写。
- 契约基准：[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§11/§14.12、[控制面专项设计 V1.3](<../../../dashu-document/01-技术方案/大树控制面专项设计-正式版-V1.3.md>) §5/§8/§9、[控制面 API 协议 V1.0.10](<../../../dashu-document/03-接口协议/01-平台权威契约/大树控制面 API 协议-正式版-V1.0.10.md>) §1–§6、[交接契约联合评审稿](<../../../dashu-document/03-接口协议/01-平台权威契约/大树控制面 API 交接契约修订（联合评审稿）.md>)、[目标 OpenAPI](<../../../dashu-control-panel/openapi.control-v2-target.yaml>) 与[同源生成协议](<../../../dashu-control-panel/control-plane-api-protocol.md>)（字段级线规）、[03 接口与事件设计规范 V1.3](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>) §2.1/§2.2/§5、[04 代码组织与分层规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) §2/§3.1/§5、[05 平台统一错误码规范 V1.2](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>)、[06 领域驱动设计规范](<../../../dashu-document/02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>) §4、[07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)、[控制面零业务库归档设计](<../archive/2026-12-29-dashu-control-panel-db/design.md>)。
- 沿用既有开发裁决口径：[knowledge-dev](<../archive/2026-12-29-dashu-knowledge-dev/proposal.md>)、[artifact-dev](<../archive/2026-12-30-dashu-artifact-dev/proposal.md>) 与 [metering-dev](<../archive/2026-12-30-dashu-metering-dev/proposal.md>) 的四件套、5–6 个能力增量规格、六类冲突登记与「定稿与启用分离／归档 ≠ 解除 ≠ 启用」。
- 已确认的用户裁决（2026-12-30）：①按目标契约 103/121 落地全量骨架，真实下游权威保持目标标注缺口、依赖不可用返回正式依赖错误；②新增 `production` 模式并强制真实依赖校验与 Mock 隔离，但放行仍待验收门禁；③未冻结候选仅登记门禁、默认关闭不注册路由；④顺带整改存量（装配移入 `cmd/`、统一模块名、清理 v1 双轨与新增／修改代码的 04 §5 偏差），并同步架构红线断言。
- 需登记而不静默改写的冲突与门禁：零业务库裁决 vs 提示词「各模块库表置于代码 `database` 目录」、13 库／7 工程标识与 `task-tariff`／`directory-delivery`／网关扩展 4 库送审归属、Web 会话与 CSRF 状态归属（Q2）、`x-contract-status` 措辞与 `x-implementation-status` 实字段、正式版编号与生成协议重编号、`409003` 是否登记、幂等保留 ≥7 天与预览/游标/预算均为 `proposed`、Web `x-web-route-registry` 18 行 vs `paths` 仅 1 条、`M0`–`M3` 与 `P0-BG`／`P0-LOCAL`／`P1-MCP` 放行顺序、115 项私有入口「未冻结未接线」、J1–J4／D1–D5 全部待签、`CPDB-G1`–`G5` 与 Q1–Q6 全 `GATE_PENDING`、工具链 `go1.24.0` 同条件复测未取得；上述不因代码交付提级，不以静态校验、隔离测试或 OpenSpec 严格校验替代联签、真实联验与生产放行。
