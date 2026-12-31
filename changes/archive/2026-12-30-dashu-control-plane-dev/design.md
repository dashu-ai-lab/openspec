# Design

## Context

动机见 [proposal.md](proposal.md#why)。权威基准依次为[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§11、[控制面专项设计 V1.3](<../../../dashu-document/01-技术方案/大树控制面专项设计-正式版-V1.3.md>) §5/§8/§9、[控制面 API 协议 V1.0.10](<../../../dashu-document/03-接口协议/01-平台权威契约/大树控制面 API 协议-正式版-V1.0.10.md>) §1–§6（评审通过、现行开发与验收基准）、[目标 OpenAPI](<../../../dashu-control-plane/openapi.control-v2-target.yaml>) 与[同源生成协议](<../../../dashu-control-plane/control-plane-api-protocol.md>)（字段级线规唯一正文）、[交接契约联合评审稿](<../../../dashu-document/03-接口协议/01-平台权威契约/大树控制面 API 交接契约修订（联合评审稿）.md>)（待联合评审，未冻结）、[控制面零业务库归档设计](<../archive/2026-12-29-dashu-control-plane-db/design.md>) 与[07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)；[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 与[归档索引](<../../../dashu-document/归档索引.md>) 用于门禁状态口径，「定稿与启用分离」「归档 ≠ 解除 ≠ 启用」贯穿全文。

关键现状：`cmd/control-plane-api/main.go` 是唯一入口但只监听 `127.0.0.1` 并打 `LOCAL ONLY`；`internal/bootstrap/config.go` 仅允许四种本地／试点模式且 `production startup is disabled`，禁止 `CONTROL_DATABASE_URL`；`wiring.go:190` 的 `API(c)` 为 119 行，装配以 `Mount*` 叠加窄端口、按 pilot 隔离证书。`go.mod` 为 `control-plane-api`／`go 1.24.0`／零外部依赖，53 个 Go 文件硬编码该前缀且 `architecture_test.go` 把前缀写进断言；`internal/transport/httpapi/server.go` 的 `add()` 把多数 `/api/v1/...` 自动映射到 `/api/v2/...`，`openapi.control-v2-local-demo.yaml` 只覆盖 33 条 Mock 路径；`cmd/control-migrate`、`cmd/control-worker`、`internal/infrastructure/persistence/postgres` 是历史空壳。目标契约已有 103 路径／121 操作、9 个分组、115 项单一领域入口、5 项多域归属、97 项 `TARGET_DOWNSTREAM_GAP` 与 24 项 `TARGET_ADAPTER_VERIFICATION`，`generate_control_protocol.py`／`generate_target_runtime.py` 已能从单一模型复验目录与生成端口，但运行时仍无逐操作装配、无 `--check-config`／`--check-assembly` 分面、无 `internal/platform/specconst` 常量包与静态检查脚本。J1–J4、D1–D5、`CPDB-G1`–`G5` 与 Q1–Q6 仍为待签／`GATE_PENDING`；`go1.24.0` 同条件复测未取得。

## Goals / Non-Goals

**Goals:** 交付 121 项公开操作的单一宿主骨架与统一 HTTP 语义；建立双分支可信上下文与逐动作验权、写命令幂等／受理／原键恢复、读侧游标与逐页验权；以隔离 HTTP 适配器落实 115 项领域归属映射并守住零业务库红线；新增 `production` 真实依赖装配并让试点、Mock 与候选严格隔离；按用户裁决顺带整改存量装配位置、模块名、v1 双轨与新增／修改代码的 04 §5 偏差；形成可复验的静态门禁、契约一致性与联调入口。

**Non-Goals:** 不改 `dashu-document` 正式方案、控制面 API 分册、目标 OpenAPI 与同源生成协议正文，不改正式 `/api/v2` 的方法／路径／`operationId`／状态语义；不实现或启用 24 项交接评审、D1–D5 联签项、Web `/api/v2/admin/access` 与 `409003`、W3/W2 候选、申请及办理精简候选；不完成 12 个部署单元的真实接线、真实企业身份／服务身份、生产放行或领域私有接口冻结；不为 BFF 建库、建表、全局幂等表、只读投影或跨服务事务；不代责任域签认、不宣称真实联验或上线放行；增量规格不并入 `openspec/specs/`。

## Decisions

### D1 单一权威与设计分层：方案定行为、目标 OpenAPI 定字段、代码只作适配

按[提示词](prompt.md)与[07 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2，目标行为只由正式方案／API 协议／目标 OpenAPI 决定；现有 Go 包、本机 Mock、试点装配与历史空壳只作实现证据。发现冲突时登记差异交门禁，不用实现反推规范、不在设计文档写第二份字段字典。**取舍／备选：** 从 `openapi.control-v2-local-demo.yaml` 的 33 条路径反推目标目录，或解析正式版分册的编号标题生成 SDK，分别违反正式版 §4「原始分册不作代码生成输入」与 `--check-published` 按 operationId 比对的口径，故都不选。

### D2 目标契约全量骨架与同源生成元数据（用户裁决 2026-12-30）

以 `generate_control_protocol.py` 的单一模型与 `generate_target_runtime.py` 生成 `contract_gen.json`／`ports_gen.go`／`examples_gen.json`，按 121 项 `(method, path, operationId)` 装配路由与 `x-permission-action`／`x-authority`／`x-implementation-status` 元数据；生成期 `--check`／`--check-published`／`--check-handoff` 只比对不写文件。领域归属纯登记，97 项缺口不伪造下游成功。**取舍／备选：** 手写 121 项路由表会在契约修订后持续漂移；按 9 个分组各建一个 handler 大包会形成耦合与超长函数，故都不选，采用窄端口＋`Mount*` 叠加。

### D3 单一组合根、cmd 装配归位与模块名统一（用户裁决 2026-12-30）

把 `config.go`／`wiring.go`／架构红线测试从 `internal/bootstrap` 归入 `cmd/control-plane-api`，拆为 `Load()` 读独立前缀环境变量、`Validate()` 静态校验与 `assemble(cfg)` 唯一组合根（不监听、不调用工具，供 `--check-assembly` 复用）；`main.go` 只保留单一监听与优雅停机。依赖方向为 `transport → application → domain`，`infrastructure` 实现应用窄端口并在启动注入；`go.mod` 模块名改为 `dashu-control-plane`，同步 53 个 Go 文件导入前缀与 `architecture_test.go:30`／`TestLayerDependencies` 的硬编码断言，保持零外部依赖。**取舍／备选：** 保留 `internal/bootstrap` 可少改文件但与其它服务的 `cmd` 惯例分裂；保留旧模块名则目录与运行单元标识继续不一致，故都不选；改名是机械替换，不改包语义与正式接口行为。

### D4 双分支认证与逐动作授权

桌面全局 `bearerAuth`（`/environment` 例外）与 Web Cookie 分支严格分离；运行时按 `default: DENY` 先认服务／受众、再认 `x-permission-action` 动作、最后认对象／项目／数据范围，可信租户／环境／员工只从已核验凭据与身份权威取得。权限依赖不可用返回 `503002`，不伪造 `403001` 或空列表；服务身份用独立受众短期委托，公开通过状态不传入私有接口。**取舍／备选：** 用一次入口鉴权覆盖全部操作会绕过逐动作矩阵；把客户端声明的角色或 `traceparent` 当上下文会扩权，均违反 V1.3 §1.1/§6.1，故都不选。

### D5 统一 HTTP 底座、追踪与路由层例外

集中实现三字段 `code/message/data` 信封、23 个登记六位码与同步等式 `floor(码/1000) == HTTP`、`X-Request-ID` 由可信入口分配且只在响应头、`Cache-Control: no-store`、401 的 `WWW-Authenticate`、W3C `traceparent` 接续、405 无正文 + `Allow` 与 `x-path-policy` 的非规范路径 `400003`／未知路径 `404001`；常量集中在 `internal/platform/specconst`，禁止自定义 `X-Trace-ID` 或为 405 登记数字业务码。**取舍／备选：** 按 9 个分组各写一套错误映射会继续漂移；保留旧英文标识／五位号段违反[05 错误码规范](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>) §5，故都不选。

### D6 写命令编排：BFF 只传键，权威域持久事实

`Idempotency-Key` 键域与规范化摘要（`If-Match`／`If-Governance-Revision` 入摘要，追踪头／令牌／键本身不入）、条件写 `400002`／`412001`、`201`／`202` 的 `Location` 与 `operation_id`／`status`、`task_id` 与操作 ID 分离、未知提交只按原键查证都由适配器原样下传；审批消费、发布受理、紧急阻断与恢复按各自权威事实编排，控制面不持久摘要、回执、镜像或编排状态。**取舍／备选：** 为「重启恢复」在 BFF 建全局幂等表，或在超时后自动换键重发，分别违反零业务库裁决与 V1.3 §1.1，故都不选。

### D7 读侧投影：权威分页、逐页验权与不代领域裁决

`limit` 默认 50／1–100、`cursor` ≤2048、`data.items`／`next_cursor`、稳定 ID 升序、事件 `sequence` 升序与排他 `after_sequence`、游标失效后按 `snapshot_sequence` 重读，全部由权威域裁决；查询前后复核授权修订，权限变化即从首页重查。用量、余额、统计、审计链不由 BFF 聚合、重算、缓存或全量扫描，无可信数据源的合法筛选显式 `503003`。**取舍／备选：** 在 BFF 做分页后聚合或显示名目录拼接会扩大可见范围并伪装授权事实，不选。

### D8 下游适配器、零业务库与依赖故障语义

115 项 `x-target-private-operation`、5 项 `x-target-domain-owners` 与 12 部署单元只作目标归属登记；每项依赖经独立窄端口与 HTTPS 客户端适配器访问，按域隔离 CA／客户端证书、TLS 1.3、握手与响应头超时、禁止重定向，负责鉴权、超时、错误转换与可信上下文传播。故障统一映射 `502001`／`503001`–`503004`／`504001`／`500002`；架构红线测试继续禁止 `database/sql`、非标准库依赖、`/persistence/` 与 `/migrations`，空的 persistence 历史空壳不复活。**取舍／备选：** 共享一个下游 HTTP 客户端或按域复用证书会破坏受众隔离；用 Mock 空响应补齐缺口会伪造成功，均不选。

### D9 新增 production 模式与试点/Mock 隔离（用户裁决 2026-12-30）

在四种试点模式之外允许 `production`，`Validate()` 强制校验真实 Identity 与领域依赖基址、独立受众、TLS/CA/客户端证书、环境隔离与秘密引用、逐动作白名单；`assemble()` 在 `production` 分支 MUST NOT 注入 `demo.NewPanel`／`targetdemo.New`／静态 token／pilot 适配器，缺项拒绝启动且不回落 demo。`--check-config`／`--check-assembly` 不监听只校验；`TestInvalidModeDoesNotFallBackToDemo` 改为断言「未知模式不回落、production 需完整隔离配置」。**取舍／备选：** 继续硬编码禁用 production 无法完成提示词的全宿主开发；直接开放放行则越过 V1.3 §8 上线门槛，故都不选——模式可用与放行分离。

### D10 候选只登记门禁（用户裁决 2026-12-30）

24 项交接评审、J1–J4／D1–D5、`X-Delegation-Expired-At`／`X-Ticket-Expired-At`／`entry_confirmation`、申请及办理精简候选与 `requestAccess` 确认头、Web 管理准入与 `409003`、W3/W2 候选只在台账登记状态、差异与责任域，不注册路由、不进 103/121 目录、不生成目标 SDK 输入；候选路径按 `404001` 拒绝，门禁保持 `GATE_PENDING`。**取舍／备选：** 在代码层实现默认关闭候选分支仍会把未冻结字段误当现行线规，且正式版 §3.6 明确「不追加操作、状态或候选字段」，故不选。

### D11 六类冲突登记

按[控制面零业务库归档设计](<../archive/2026-12-29-dashu-control-plane-db/design.md#方案问题与协议问题登记>) 的六类口径登记：

| 冲突类别 | 登记内容 | 默认阻断 |
|---|---|---|
| 归属冲突 | 13 库／7 工程标识；`task-tariff`、`directory-delivery`、网关扩展 4 库送审；`enterprise:*` 非部署地址；12 部署单元口径 | 不改库归属计数、不物理移动目录、不把目标私有入口注册为已部署 |
| 方案命名与目录冲突 | 提示词「各模块库表置于代码 `database` 目录」、代码目录 `<库名>.sql` 评审稿 vs 统一 `schema.sql`、`access/dashu-control-plane` 迁移前工程基线 | 拒绝为 BFF 生成 SQL；以工作区 `dashu-control-plane/` 为代码口径，不改正式文档 |
| 协议冲突 | `x-contract-status` 措辞 vs `x-implementation-status` 实字段；正式版编号 `77A`／`98A` vs 生成协议重编号；评审稿确认头／证据字段未并入正式版；`409003` 未获准 | 按 `operationId`＋方法＋路径解析目标 OpenAPI，不新增编号／状态枚举／候选头，不启用 `409003` |
| 门禁冲突 | J1–J4、D1–D5、`CPDB-G1`–`G5`、Q1–Q6、`M0`–`M3` 与 `P0-BG`／`P0-LOCAL`／`P1-MCP` 放行顺序、真实链路验收矩阵 | 保持 `GATE_PENDING`／待签，不勾选验收 Case，不把严格校验当放行 |
| 历史证据冲突 | 空 `cmd/control-migrate`／`cmd/control-worker`／`persistence/postgres`、`/api/v1` 过渡双轨、旧模块名前缀、`openapi.panel-local-demo.yaml` 与 33 条 Mock 路径 | 只登记与只读对齐，不复活历史空壳、不以旧前缀／旧草案反推正式基线 |
| 版本状态冲突 | 目标 OpenAPI `1.0.10-review`、生成协议「目标契约（评审稿）」、交接评审 `1.0.10-handoff-review`、Web 目标 `review-not-deployment-config`、幂等 ≥7 天与预览／游标／预算 `proposed`、`go1.24.0` 未同条件复测 | 不冻结结构、不宣称已发布兼容基线或已取得工具链复测证据 |

### D12 v1 双轨清理与 04 §5 存量偏差边界（用户裁决 2026-12-30）

删除 `server.go` 的 `/api/v1` 自动映射与相关测试断言，正式目录只留 `/api/v2`；发布前草案路由不保留别名或双轨（[03 规范](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>) §5）。`wiring.go:190` 的 119 行 `API(c)` 拆为按职责的小函数，`config.go`／`wiring.go`／`architecture_test.go` 的行宽、英文注释与中文注释比例偏差按[04 §5](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) 只对本变更新增／修改的手写 Go 代码整改，不借本变更一次性改写无关存量文件；03/04/06 允许「或等价结构」，D3 的目录归位是用户裁决而非规范强制。**取舍／备选：** 全仓批量 gofmt／注释改写会扩大评审面且与 04 §5「不因本节一次性改写历史存量」冲突，不选。

### D13 精简代码、静态门禁与可重复联调入口

落地 `gofmt`、≤120 列、函数 ≤80 行、中文有效注释 ≥30%、具名常量、表驱动 `t.Run`、禁用 `gomonkey`，提供静态检查脚本与 `go test ./... -count=1`／`go vet ./...`／`go test -race ./... -count=1`；按[04 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>) 给出可重复联调入口（自动准备隔离环境、正式接口注册数据、补齐前置流程、同一对象的调用与撤权复测、收尾、证据分级），缺权威条件时精确登记阻塞。**取舍／备选：** 用 Mock 结果或固定成功响应补齐联调缺口违反 §3.1 与 07 §3 放行边界，不选。

## 121 项操作与能力归属

| 能力 | 操作（省略 `/api/v2` 前缀与 `operationId` 映射） |
|---|---|
| `control-plane-contract-api` | 9 个分组全部 103 路径／121 操作的目录注册、三字段信封、错误码、公共头、405／路径策略与 `--check-published` 一致性 |
| `control-plane-auth-context` | 身份与环境 4 项（`/environment`、`/me`、`/admin/overview`、`/runtime-delegations`）及全部 121 项的逐动作／对象验权与可信上下文传播 |
| `control-plane-command-orchestration` | 50 项写操作（POST/PATCH/PUT），含任务与成果 17、工作流与待办 23、资源与集成 18、绑定与发布 15、审批与授权 17 各组中的命令分支 |
| `control-plane-read-projection` | 65 项 GET 中的列表／事件／聚合读取（30 项 `limit`／`cursor`、1 项 `after_sequence`）与额度用量与审计 10 项、协作与知识 9 项 |
| `control-plane-downstream-adapters` | 115 项 `x-target-private-operation` 与 5 项 `x-target-domain-owners` 的目标归属登记及适配器端口；无独立公开路由 |
| `control-plane-host-assembly` | 121 项路由装配、生成元数据核对、`production`／试点／候选开关、模块名与 v1 收敛、分层与质量门禁 |

各组参考路径：工作流与待办 23 项（`/workflow-templates`、`/todos/count`）、资源与集成 18 项（`/resources`、`/connections/{connection_id}/checks`）、审批与授权 17 项（`/roles`、`/approvals/{approval_id}/inputs`）、任务与成果 17 项（`/tasks`、`/artifacts/{artifact_id}/access-tickets`）、绑定与发布 15 项（`/delivery-bindings`、`/operations/{operation_id}/reconciliations`）、额度用量与审计 10 项（`/quota-accounts/{account_id}/balance`、`/audit-traces/{trace_id}`）、协作与知识 9 项（`/knowledge/retrievals`）、项目与研发 8 项（`/projects`、`/dev-tasks`）、身份与环境 4 项。正式目录与操作清单由目标 OpenAPI 承载，本变更不新增第 122 项操作；`control-panel-api-contract` 的 CP-01～CP-04 只作对齐依赖。

## Risks / Trade-offs

- [目标 OpenAPI 为 `1.0.10-review`、97 项下游缺口未补，代码骨架容易被误读为已接线] → 运行时元数据保留 `x-implementation-status`，未接线依赖返回 `503003`／`503002`；D11 协议与门禁冲突逐项登记，不以静态目录核对宣称真实联验。
- [用户裁决新增 `production` 模式，但真实 Identity、服务身份与领域私有接口均未冻结] → 只在装配层允许模式并强制缺项失败关闭，生产放行仍由 V1.3 §8 门槛与验收矩阵决定；`TestInvalidModeDoesNotFallBackToDemo` 改为覆盖新口径。
- [模块名与 53 个文件导入前缀、架构测试硬编码断言联动，机械替换可能遗漏] → 用静态检索前缀命中 0 与 `go build ./...`／`go list -deps` 双重断言，改名不引入新的外部依赖。
- [删除 v1 双轨会让既有本机联调消费方即刻失效] → 按整体迁移一次切换，旧路径不保留别名；按[03 §5](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>) 发布前不为草案保留双轨，静态核对消费者迁移。
- [121 项操作叠加窄端口若装配失序，会出现重复路由或后注册覆盖先注册] → 由同源生成元数据驱动装配并做唯一性校验，`generate_target_runtime.py --check` 与契约测试复验目录、示例与错误集合。
- [04 §5 存量偏差与 D3/D12 整改范围相邻，易扩大成全仓重写] → 静态检查脚本对新增／修改代码强制 0 违规，无关存量只登记差异不改正文。
- [双分支鉴权与按域隔离的证书／受众配置复杂，握手层失误会放大为全宿主不可用] → `--check-config`／`--check-assembly` 不监听只校验，缺项拒绝启动；表驱动 `t.Run` 覆盖错证书、错受众、缺委托、缺页面上下文。
- [未具备权威环境、真实领域依赖、获批测试额度与 `go1.24.0` 同条件复测] → 精确记录阻塞条件与已完成步骤，A／B 级证据分级标注，不以 Mock 或跨域直写业务数据勾完验收 Case。

## Migration Plan

1. **静态基线核对（无写操作）**：以目标 OpenAPI、同源生成协议与正式版核对 103 路径／121 操作、9 分组、115 项私有入口与 23 个错误码；登记 D11 六类冲突与门禁台账；`generate_control_protocol.py --check --check-published --check-handoff`、`generate_target_runtime.py --check` 与 `openspec validate dashu-control-plane-dev --strict` 只产离线证据。
2. **骨架与公共底座**：按 D3 把配置／装配／架构测试归入 `cmd/control-plane-api`，统一模块名并同步 53 个文件前缀；建立 `internal/platform/specconst` 常量包、`Load()`／`Validate()`／`assemble()` 与 `--check-config`／`--check-assembly`；按 D5 落地信封、错误码、追踪、405 与路径策略。
3. **逐操作装配与双分支授权**：按 D2/D4 装配 121 项目录与 `x-permission-action` 元数据，实现桌面 Bearer／Web Cookie 分离、`default: DENY` 与逐动作／逐对象验权；每组自带表驱动单测与静态分层断言。
4. **按能力组落地**：写命令幂等／条件写／受理／原键恢复 → 读侧游标与逐页验权 → 115 项下游适配器与故障映射；每组同步更新生成元数据一致性测试，不改目标契约正文。
5. **存量收敛与候选门禁**：按 D12 清理 `/api/v1` 双轨与新增／修改代码偏差；按 D9 启用 `production` 装配校验；按 D10 把候选只登记为默认关闭的门禁台账，验证默认启动路由清点、候选 `404001` 与 `GATE_PENDING` 不变。
6. **联调与证据**：按 D13 与[04 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>) 运行可重复联调入口并标证据等级；执行 `go test ./... -count=1`／`go vet ./...`／`go test -race ./... -count=1`、静态检查脚本、`openspec validate dashu-control-plane-dev --strict` 与 `openspec status --change dashu-control-plane-dev`；未具备权威条件时保留阻塞登记。
7. **回滚**：本变更只改 `dashu-control-plane` 代码、装配与测试，不涉及生产 DDL、数据回填或目标契约正文；回滚即恢复上一候选版本并撤销 `production` 装配与路由注册，试点／候选开关与门禁状态随版本回退，不改写权威域已受理事实、不复活 v1 别名或历史空壳，不因回滚解除 `GATE_PENDING`。

## 阶段边界与门禁移交

`CPDB-G1`–`G5` 与 Q1–Q6（含 Web 会话与 CSRF 状态归属 Q2、13 库／7 工程标识送审归属、幂等保留期与预览／游标／预算 `proposed` 值）、J1–J4 与 D1–D5 联签项、`M0`–`M3` 与 `P0-BG`／`P0-LOCAL`／`P1-MCP` 放行顺序、115 项私有入口冻结、强制真实链路验收矩阵与 `go1.24.0` 同条件复测均保持 `GATE_PENDING`；`production` 模式可用不等于生产放行。本设计交付提案、增量规格、任务清单与静态核验口径，不编写业务代码（属后续 apply 阶段）、不代责任域签认、不宣称真实联验或上线放行；归档不解除门禁。

## 门禁台账（CPH-07，逐条 GATE_PENDING）

下表按 D11 六类冲突与 J1–J4／D1–D5／`CPDB-G1`–`G5`／Q1–Q6／`M0`–`M3`／`P0-BG`／`P0-LOCAL`／`P1-MCP` 逐条登记承接位置、默认阻断行为、责任域与所需证据类型。只登记状态与证据口径，不以代码现状裁定正式文档差异；严格校验、静态检查或隔离测试结果均不替代联签、真实联验与上线门禁证据。

| 条目 | 承接位置 | 默认阻断行为 | 责任域 | 所需证据类型 | 状态 |
|---|---|---|---|---|---|
| C-归属 | D11 归属冲突；`target/ownership.go` | 不改库归属计数、不把 `enterprise:*` 解析为地址 | 总体方案 + 数据库负责人 | 归属签认与目录计数复验 | `GATE_PENDING` |
| C-方案命名与目录 | D11 方案命名与目录冲突 | 拒绝为 BFF 生成 SQL、不改正式文档 | 控制面 + 数据库负责人 | 统一 `schema.sql` 命名裁决与目录评审签认 | `GATE_PENDING` |
| C-协议 | D11 协议冲突；`target/isolation.go` | 按操作号＋方法＋路径解析，不启用 `409003` | 控制面协议 + 各权威域 | 正式版状态字段与编号核对签认 | `GATE_PENDING` |
| C-门禁 | D11 门禁冲突；本台账 | 保持待签、不勾选验收 Case | 各责任域 + 发布人 | 联签、真实链路验收矩阵与上线门禁证据 | `GATE_PENDING` |
| C-历史证据 | D11 历史证据冲突 | 不复活历史空壳、不以旧前缀反推基线 | 控制面 + 各领域责任人 | 只读对齐记录与历史归档核对 | `GATE_PENDING` |
| C-版本状态 | D11 版本状态冲突 | 不冻结结构、不宣称兼容基线或工具链复测 | 协议 + 运维与工具链责任人 | `go1.24.0` 同条件复测与冻结版本签认 | `GATE_PENDING` |
| J1 | 交接联合评审稿 §6；接口评审状态清单 | 不以回环隔离试点结论裁定正式联签 | 控制面协议 + 任务中心 | 责任域联签与受管试点反例证据 | `GATE_PENDING` |
| J2 | 交接联合评审稿 §6；接口评审状态清单 | 部分覆盖不得提级为联签结论 | 控制面协议 + 任务中心 | 责任域联签与四组反例复验记录 | `GATE_PENDING` |
| J3 | 交接联合评审稿 §6；接口评审状态清单 | 受管试点接线未取得不启用 | 控制面协议 + 任务中心 | 受管试点接线与真实会话证据 | `GATE_PENDING` |
| J4 | 交接联合评审稿 §6；接口评审状态清单 | 受管试点接线未取得不启用 | 控制面协议 + 任务中心 | 受管试点接线与成果权限证据 | `GATE_PENDING` |
| D1 | 交接联合评审稿 §6.2 联签设计 | 推荐口径未签认前不改变正式目录与线规 | 控制面协议 + 各权威域 | 责任域联签与受理状态核对 | `GATE_PENDING` |
| D2 | 交接联合评审稿 §6.2 联签设计 | 自动查证不得首写、候选不激活 | 任务中心 + 控制面协议 | 责任域联签与反例复验记录 | `GATE_PENDING` |
| D3 | 交接联合评审稿 §6.2／§6.3 五条签认项 | 不启用自动查证、既有读路径独立验权 | 任务中心 + 权限与成果责任域 | 五条签认项逐项联签与证据留痕 | `GATE_PENDING` |
| D4 | 交接联合评审稿 §6.2 联签设计 | 原回执保护口径未签认前不启用 | 控制面协议 + 各权威域 | 责任域联签与原回执反例复验 | `GATE_PENDING` |
| D5 | 交接联合评审稿 §6.2 联签设计 | 关旧证据口径未签认前不启用 | 控制面协议 + 审批域 | 责任域联签与证据关旧记录 | `GATE_PENDING` |
| CPDB-G1 | 归档 `dashu-control-plane-db` 设计 D1／迁移计划 1 | 未签认前不冻结零业务库结论与归属映射 | 控制面 + 数据库负责人 + 各领域责任人 | 责任域联签、四制品严格校验、布局与注释覆盖 | `GATE_PENDING` |
| CPDB-G2 | 归档 `dashu-control-plane-db` 迁移计划 2 | 空库未初始化前不回填、不重授角色 | DBA + 各领域责任人 | DBA 执行记录、授权白名单、CI 空库与角色隔离验证 | `GATE_PENDING` |
| CPDB-G3 | 归档 `dashu-control-plane-db` 迁移计划 3 | 权威域未公布值前不冻结适配器与事件信封 | 各权威域 + 控制面协议 | 权威域公布值与控制面协议核对结果 | `GATE_PENDING` |
| CPDB-G4 | 归档 `dashu-control-plane-db` 迁移计划 4 | 未同条件复测不用 Mock 或组件测试替代验收 | 测试与运维 + 各责任域 | 复测日志、`P0-BG`／`P0-LOCAL` 独立证据 | `GATE_PENDING` |
| CPDB-G5 | 归档 `dashu-control-plane-db` 迁移计划 5 | 未取得放行证据不放行、不以反向脚本当数据恢复 | 发布人 + 运维 | 《大树全产品测试验收清单》适用 Case 与上线门禁 | `GATE_PENDING` |
| Q1 | 归档 `dashu-control-plane-db` Open Questions | 评审稿不并入统一入口、不执行门禁豁免 | 数据库负责人 | 目录口径裁决签认与布局检查记录 | `GATE_PENDING` |
| Q2 | 归档 `dashu-control-plane-db` Open Questions | 不新增控制面会话库或自签身份 | Identity + 控制面 | Web 会话与 CSRF 归属联签及安全评审 | `GATE_PENDING` |
| Q3 | 归档 `dashu-control-plane-db` Open Questions | 不改 13 库计数与 12 部署单元 | 各服务责任人 | 送审归属签认顺序与目录计数复验 | `GATE_PENDING` |
| Q4 | 归档 `dashu-control-plane-db` Open Questions | 建议值不写成冻结基线 | 权威域 + 控制面协议 | 幂等保留期、预览有效期与 SLA 实测签认值 | `GATE_PENDING` |
| Q5 | 归档 `dashu-control-plane-db` Open Questions | 未评审前不建表、不把编排状态放 BFF | 控制面 + 任务中心 | 最小编排状态域评审与归属裁决 | `GATE_PENDING` |
| Q6 | 归档 `dashu-control-plane-db` Open Questions | 不启用、不回填、不改候选状态 | 企业集成 + 数据库负责人 | 延期库与候选补评审记录 | `GATE_PENDING` |
| M0 | 总体 V3.5 §2.5／§14.2；Web 管理台详细设计 §6 | 不开放候选管理准入与自签会话 | Web 管理端 + Identity + 控制面协议 | 联合签审、准入与空壳负向验收证据 | `GATE_PENDING` |
| M1 | 总体 V3.5 §14.2；Web 管理台详细设计 §6 | 首批范围不等于接口签审或上线放行 | Web 管理端 + 审批与发布域 | 首批闭环验收与对象授权反例证据 | `GATE_PENDING` |
| M2 | 总体 V3.5 §14.2；Web 管理台详细设计 §6 | 未就绪模块保持关闭、不挤占桌面或后台验收 | Web 管理端 + 各权威域 | 分批门禁验收与受权只读观测证据 | `GATE_PENDING` |
| M3 | 总体 V3.5 §14.2 放行顺序（口径待冻结） | 后续扩展阶段未冻结前不注册候选能力 | Web 管理端 + 各责任域 | 放行顺序确认与扩展范围签认 | `GATE_PENDING` |
| P0-BG | 总体 V3.5 §14.2；控制面专项 V1.3 §1 | 先验项未通过不以其他结论代替 | 任务中心 + Harness Worker | 后台执行真实链路验收矩阵与撤权复测 | `GATE_PENDING` |
| P0-LOCAL | 总体 V3.5 §14.2；控制面专项 V1.3 §1 | 后验项独立验、不以离线推断后台接管 | 任务中心 + 桌面客户端 | 本机执行独立验收与租约断线证据 | `GATE_PENDING` |
| P1-MCP | 总体 V3.5 §14.2 放行顺序 | 顺序未到不启用 MCP 扩展链路 | 模型网关 + 各责任域 | 放行顺序证据与网关扩展验收记录 | `GATE_PENDING` |

## 交付证据台账（8.4）

- 变更 ID：`dashu-control-plane-dev`；制品 4/4（`proposal.md`、`design.md`、`tasks.md` 与 6 个能力增量规格）。
- 规格链接：[CPA](specs/control-plane-auth-context/spec.md)、[CPC](specs/control-plane-contract-api/spec.md)、[CPO](specs/control-plane-command-orchestration/spec.md)、[CPR](specs/control-plane-read-projection/spec.md)、[CPD](specs/control-plane-downstream-adapters/spec.md)、[CPH](specs/control-plane-host-assembly/spec.md)。
- 目录口径：103 路径／121 操作／9 分组、115 项私有入口／5 项多域归属／12 核心部署单元、97 项 `TARGET_DOWNSTREAM_GAP` 与 24 项 `TARGET_ADAPTER_VERIFICATION`；D11 六类冲突登记表与 33 条 `GATE_PENDING` 门禁台账见上文。
- A 级静态证据：`openspec validate dashu-control-plane-dev --strict`、`openspec status --change dashu-control-plane-dev`（4/4 制品）、`generate_control_protocol.py --check --check-published --check-handoff`（发布协议清单一致、交接覆盖 24 项）、`generate_target_runtime.py --check`（121 操作与 115/5 归属表）、`scripts/check_go_quality.py`（0 违规）、`gofmt`、`go build ./...`、`go test ./... -count=1`、`go vet ./...`、`go test -race ./... -count=1`、121 项路由清点、错误码状态等式与分层断言均通过；正式契约文件 0 改写。
- B 级隔离证据：可重入隔离联调入口连续两次执行行为链，覆盖读侧分页、事件续读、写命令受理与原键恢复、候选路径 `404001`、权限权威 `503002`、依赖 `503003`、Web／Bearer 分支错配、v1 路径 `404001`、请求号与公共头、撤权复测及收尾；合成数据只登记为隔离证据。
- C 级证据未取得；不勾选受阻的适用 Case，不以静态校验、隔离测试或严格校验替代责任域联签、真实链路验收矩阵与上线门禁证据。
- 8.5 精确阻塞登记：缺外部授权签认引用、真实 Identity 与领域依赖基址、获批测试额度引用、`go1.24.0` 同条件工具链复测与权威环境准入；本轮 `go version` 为 `go1.27.5`，6 项 `CONTROL_*` 条件引用均未设置，且未执行权威环境真实联调。条件具备前不执行跨域直写业务表准备数据、不提级 J1–J4／D1–D5／`GATE_PENDING` 台账、不宣称生产放行；C 级证据阻塞由 `TestAuthoritativeConditionsBlockCEvidence` 逐项复验。
