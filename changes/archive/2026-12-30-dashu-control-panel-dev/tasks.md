# Tasks

> 范围与门禁：按[提案](proposal.md)与[设计](design.md)实现 103 路径／121 操作的目标契约全量骨架、双分支授权、写命令编排、读侧投影、115 项下游归属映射、新增 `production` 装配与存量整改；候选只登记门禁、默认关闭。每完成一组须运行该组对应测试与 `openspec validate dashu-control-panel-dev --strict`；J1–J4／D1–D5、`CPDB-G1`–`G5`、Q1–Q6、97 项 `TARGET_DOWNSTREAM_GAP`／24 项 `TARGET_ADAPTER_VERIFICATION` 不因代码交付提级，静态校验、隔离测试与严格校验不作联签、真实联验或生产放行证据。

## 1. 静态基线、分层骨架与组合根

- [x] 1.1 以[控制面 API 协议 V1.0.10](<../../../dashu-document/03-接口协议/01-平台权威契约/大树控制面 API 协议-正式版-V1.0.10.md>)、[目标 OpenAPI](<../../../dashu-control-panel/openapi.control-v2-target.yaml>) 与[同源生成协议](<../../../dashu-control-panel/control-plane-api-protocol.md>) 只读清点 103 路径／121 操作／9 分组、115 项私有入口、5 项多域归属、23 个登记错误码与 97/24 项状态标注，登记设计 D11 六类冲突，验证 `generate_control_protocol.py --check --check-published --check-handoff` 输出可复验清单且 0 次契约文件改写。
- [x] 1.2 按 [CPC-01](specs/control-plane-contract-api/spec.md) 与 [CPH-01](specs/control-plane-host-assembly/spec.md) 把 `config.go`／`wiring.go`／架构红线测试从 `internal/bootstrap` 归入 `cmd/control-plane-api`，拆分 `Load()`／`Validate()`／`assemble(cfg)` 并保留单一组合根与单一监听，验证 `go build ./...` 通过且静态断言 `domain` 不导入 `transport`／`infrastructure`、无第二组合根或监听。
- [x] 1.3 按 [CPH-05](specs/control-plane-host-assembly/spec.md) 实现静态检查脚本（行宽 ≤120 列、函数 ≤80 行、简体中文有效注释 ≥30%、具名常量、无 `gomonkey`、分层断言）并输出可复验统计，验证本组新增／修改代码 0 违规且 `go test ./... -count=1`、`go vet ./...` 通过。
- [x] 1.4 按 [CPD-02](specs/control-plane-downstream-adapters/spec.md) 与 [CPH-01](specs/control-plane-host-assembly/spec.md) 复核 `go.mod` 零外部依赖与架构红线（`go list -deps` 无 `database/sql`、非标准库、`/persistence/`、`/migrations`），验证 `CONTROL_DATABASE_URL` 启动被拒且空的 `persistence/postgres`／`cmd/control-migrate`／`cmd/control-worker` 不新增文件或适配器。

## 2. 公共 HTTP 底座、双分支授权与启动配置

- [x] 2.1 按 [CPC-02](specs/control-plane-contract-api/spec.md)/[CPH-05](specs/control-plane-host-assembly/spec.md) 在 `internal/platform/specconst` 集中三字段信封、23 个登记六位码、同步状态等式与命名常量，实现统一异常映射，验证表驱动 `t.Run` 覆盖成功／失败信封、无额外字段、旧五位号段与为编号改 HTTP 状态反例。
- [x] 2.2 按 [CPC-03](specs/control-plane-contract-api/spec.md)/[CPC-04](specs/control-plane-contract-api/spec.md) 实现 `X-Request-ID`、`Cache-Control: no-store`、`WWW-Authenticate`、W3C `traceparent`、405 无正文 + `Allow`、非规范路径 `400003`／未知路径 `404001` 与 64 KiB 正文边界，验证表驱动覆盖缺失／重复／非法请求号、自定义 `X-Trace-ID`、401/405/未知路径与重定向禁止。
- [x] 2.3 按 [CPA-01](specs/control-plane-auth-context/spec.md)/[CPA-02](specs/control-plane-auth-context/spec.md) 实现桌面 Bearer（`/environment` 例外）与 Web Cookie 分支分离、可信租户／员工／环境／设备上下文，验证覆盖过期凭据的 `401002`＋`WWW-Authenticate`、Web 携 Bearer／缺 `X-Web-Context`、自报 `user_id`／角色／追踪头与跨环境复用凭据反例，且不启用 `409003`。
- [x] 2.4 按 [CPA-03](specs/control-plane-auth-context/spec.md)/[CPA-04](specs/control-plane-auth-context/spec.md)/[CPA-05](specs/control-plane-auth-context/spec.md) 实现 `default: DENY` 逐动作／逐对象验权、独立受众短期服务身份委托、私有接口单独鉴权与当前授权／历史回执分离，验证有效凭据错动作 `403001`、权限权威不可用 `503002`、公开 `202` 状态不传入私有接口、撤权后旧票据不授予新许可与跨域排障逐页验权。
- [x] 2.5 按 [CPA-06](specs/control-plane-auth-context/spec.md)/[CPH-02](specs/control-plane-host-assembly/spec.md) 实现结构化日志关联 `request_id`／`trace_id`／`span_id` 与 `--check-config`／`--check-assembly` 不监听只校验分面，验证日志不含令牌／密钥／提示词正文，且缺受众／证书／依赖基址／逐动作白名单的配置被拒绝启动、不回落 demo。
- [x] 2.6 按 [CPH-05](specs/control-plane-host-assembly/spec.md) 对本组新增／修改代码执行 `gofmt`、静态检查脚本、`go test ./... -count=1`、`go vet ./...` 与 `go test -race ./... -count=1`，验证表驱动 `t.Run` 覆盖主路径、失败、边界、权限与并发且四项检查全通过。

## 3. 逐操作装配、存量整改与 v1 收敛

- [x] 3.1 按 [CPH-04](specs/control-plane-host-assembly/spec.md)/[CPC-07](specs/control-plane-contract-api/spec.md) 由同源模型生成 `contract_gen.json`／`ports_gen.go`／`examples_gen.json`，按 121 项 `(method, path, operationId)` 与 `x-permission-action`／`x-authority`／`x-implementation-status` 装配路由，验证 `generate_target_runtime.py --check` 与契约测试目录／示例／错误集合一致、0 次契约文件改写且重复注册被拒。
- [x] 3.2 按 [CPH-06](specs/control-plane-host-assembly/spec.md) 把 `go.mod` 模块名改为 `dashu-control-panel` 并同步 53 个 Go 文件导入前缀与 `architecture_test.go` 硬编码断言，验证静态检索旧 `control-plane-api/` 前缀命中 0 次且架构红线测试、`go build ./...` 与 `go list -deps` 仍通过。
- [x] 3.3 按 [CPC-06](specs/control-plane-contract-api/spec.md)/[CPH-06](specs/control-plane-host-assembly/spec.md) 删除 `server.go` `add()` 的 `/api/v1` 自动映射与相关测试断言，验证 `GET/POST /api/v1/...` 一律 `404001` 不重定向、`/api/v1` 命中 0 次、正式目录仍为 103 路径／121 操作。
- [x] 3.4 按 [CPC-05](specs/control-plane-contract-api/spec.md)/[CPC-01](specs/control-plane-contract-api/spec.md) 实现版本口径与候选隔离守卫（`x-implementation-status` 为准、按 operationId＋方法＋路径解析），验证 `workspace-links`／`startIndexRun`／`pipeline-candidates`／W3 候选与正式版编号差异都不生成第二份目录，历史草案按 `404001` 处理。
- [x] 3.5 按 [CPH-05](specs/control-plane-host-assembly/spec.md)/[CPH-06](specs/control-plane-host-assembly/spec.md) 把 `wiring.go` 原 119 行 `API(c)` 拆为 ≤80 行的小函数并整改本组修改文件的行宽／中文注释偏差，验证静态检查脚本 0 违规且未修改无关存量文件。

## 4. 写命令幂等、受理与原键恢复

- [x] 4.1 按 [CPO-01](specs/control-plane-command-orchestration/spec.md)/[CPO-02](specs/control-plane-command-orchestration/spec.md) 实现 50 项写操作的 `Idempotency-Key` 必填、键域与规范化摘要下传（含原始 `If-Match`／`If-Governance-Revision`、排除追踪头／令牌／键），验证缺键 `400002`／非法键 `400003`／同键异参 `409002`、应答丢失后原键重试返回原回执且失败响应 `data` 不含 ID。
- [x] 4.2 按 [CPO-03](specs/control-plane-command-orchestration/spec.md) 实现强 ETag 条件写、治理修订与预览摘要绑定，验证缺 `If-Match` `400002`、不匹配 `412001`、ETag 冒充 `baseline_config_revision` 与 `input_digest` 不一致被拒，且不推进版本或消费审批。
- [x] 4.3 按 [CPO-04](specs/control-plane-command-orchestration/spec.md)/[CPO-06](specs/control-plane-command-orchestration/spec.md) 实现 `201`／`202` 的 `Location`、`operation_id`／`status` 与 `task_id` 分离、审批消费／发布受理／紧急阻断与恢复分离的编排，验证任务受理 `202` 不被展示为成功、审批通过但未消费不自动发布、阻断与恢复合批 `409001` 且 `blocked=true` 锁已登记。
- [x] 4.4 按 [CPO-05](specs/control-plane-command-orchestration/spec.md) 实现未知结果只按原键／原 `operation_id` 查证与重启后原代次核对，验证刷新／断链／换环境／自动换键 0 次新提交、临时 `502001`／`503001`–`503004`／`504001` 不缓存为永久结果，且窗口未知保留待核对状态。
- [x] 4.5 按 [CPO-07](specs/control-plane-command-orchestration/spec.md)/[CPC-02](specs/control-plane-contract-api/spec.md) 实现写命令统一异常映射，验证超时 `504001`／坏响应 `502001`／托管配置 `500002`、个人与项目额度同时耗尽 `429003`／`429004` 与并发 `429001` 返回正确且无部分副作用，同步错误均满足状态等式。

## 5. 读侧游标、逐页验权与聚合边界

- [x] 5.1 按 [CPR-01](specs/control-plane-read-projection/spec.md) 实现 30 项列表接口的 `limit` 默认 50／1–100、`cursor` ≤2048、`data.items`／`next_cursor` 与稳定 ID 升序，验证正常翻页、末页 `next_cursor:null`、`limit` 0/101 与超长游标 `400003`。
- [x] 5.2 按 [CPR-02](specs/control-plane-read-projection/spec.md) 实现事件 `sequence` 升序、排他 `after_sequence` 与 `snapshot_sequence` 续读，验证 `next_cursor`／`after_sequence` 同传 `400003`、游标失效或序号缺口重读获权快照、异步业务失败码留在 `data` 且 HTTP 仍 200、无 SSE 路由。
- [x] 5.3 按 [CPR-03](specs/control-plane-read-projection/spec.md)/[CPA-03](specs/control-plane-auth-context/spec.md) 实现游标绑定租户／员工／环境／筛选／排序键与查询前后授权修订复核，验证权限降级要求从首页重查、跨身份游标 `403001`、授权权威不可用 `503002` 而不返回 `200` 加空 `items`。
- [x] 5.4 按 [CPR-04](specs/control-plane-read-projection/spec.md)/[CPR-05](specs/control-plane-read-projection/spec.md) 实现聚合投影边界与当前事实／历史回执分离，验证 `GET /api/v2/usage/employees` 由计量权威按可信 `employee_id` 聚合、无 BFF 重算费用／分页后聚合／跨币种相加、无可信目录数据源 `503003`、审批历史不标注当前绑定已生效。
- [x] 5.5 按 [CPR-06](specs/control-plane-read-projection/spec.md) 实现 UTC 左闭右开 ≤31 天窗口、≤100 引用列表、≤4096 正文指令与仅无副作用读的有界重试，验证超窗口 `400003`、写命令套用重试被拒、预览／游标／预算 `proposed` 值不写成冻结 SLA。

## 6. 下游适配器、零业务库与依赖故障语义

- [x] 6.1 按 [CPD-01](specs/control-plane-downstream-adapters/spec.md)/[CPH-04](specs/control-plane-host-assembly/spec.md) 生成 115 项单一领域入口、5 项多域归属与 12 部署单元的目标归属端口表，验证废弃 `pipeline-candidates` 无适配器端口、`enterprise:*` 不解析为真实地址、私有接口未冻结不注册为现行线规且不新增第 122 项公开操作。
- [x] 6.2 按 [CPD-03](specs/control-plane-downstream-adapters/spec.md) 实现按域隔离的 HTTPS 客户端（TLS 1.3、专用 CA／客户端证书、握手与响应头超时、禁止重定向、不记录凭据），验证 3xx 映射 `502001`、握手／响应头超时 `504001`、跨域证书复用被启动校验拒绝。
- [x] 6.3 按 [CPD-04](specs/control-plane-downstream-adapters/spec.md)/[CPC-02](specs/control-plane-contract-api/spec.md) 实现依赖故障统一映射，验证权限权威不可用 `503002`、其他必需依赖 `503003`、容量 `503004`、坏响应 `502001`、托管配置 `500002`，且不伪造 `403001`、成功空列表或 `0` 用量、不把超时解释为上游未执行。
- [x] 6.4 按 [CPD-05](specs/control-plane-downstream-adapters/spec.md)/[CPD-02](specs/control-plane-downstream-adapters/spec.md) 实现权威边界与审计／计量不越权守卫，验证 BFF 不写审计意图、不保存价格／流水／统计／余额镜像、不把技术 Trace 当业务 `trace_id`、排障经逐域 `diagnostic-links` 验权，且提出 BFF 建全局幂等表／只读投影被静态断言拒绝。
- [x] 6.5 按 [CPD-06](specs/control-plane-downstream-adapters/spec.md)/[CPD-07](specs/control-plane-downstream-adapters/spec.md) 实现目标缺口状态登记与稳定键／可信上下文原样下传，验证 97/24 项标注不被提级、缺证据的生产放行被阻止并精确登记阻塞、同键重放原键与条件头一致、适配器改写键或换环境重发被拒为 `500002`。

## 7. production 装配、候选门禁与冲突台账

- [x] 7.1 按 [CPH-02](specs/control-plane-host-assembly/spec.md)/[CPH-03](specs/control-plane-host-assembly/spec.md)/[CPD-03](specs/control-plane-downstream-adapters/spec.md) 在四种试点模式之外启用 `production` 并强制真实 Identity／领域依赖基址、独立受众、TLS/CA/证书、环境与秘密引用、逐动作白名单校验，验证完整配置 `--check-config`／`--check-assembly` 通过、缺项拒绝启动、`production` 装配静态检索 `demo.NewPanel`／`targetdemo.New`／静态 token／pilot 适配器命中 0 次且未知模式不回落 demo。
- [x] 7.2 按 [CPH-03](specs/control-plane-host-assembly/spec.md)/[CPC-05](specs/control-plane-contract-api/spec.md) 落实四个 pilot 开关与候选开关默认 `false`，验证默认启动仅正式目录与所选试点装配可达、24 项交接／D1–D5 确认头与证据字段／Web `/api/v2/admin/access`／`409003`／W3/W2／申请办理精简候选路径按 `404001` 或 `400003` 拒绝，程序化构造 `Config` 绕过开关被装配层二次校验拒绝。
- [x] 7.3 按 [CPH-07](specs/control-plane-host-assembly/spec.md)/[CPD-06](specs/control-plane-downstream-adapters/spec.md) 汇总 D11 六类冲突与 J1–J4／D1–D5、`CPDB-G1`–`G5`、Q1–Q6、`M0`–`M3` 与 `P0-BG`／`P0-LOCAL`／`P1-MCP` 的 `GATE_PENDING` 台账，验证每条含承接位置、默认阻断行为、责任域与所需证据类型，且无条目被提级或勾选。
- [x] 7.4 按 [CPH-08](specs/control-plane-host-assembly/spec.md) 准备可重复执行的隔离联调入口（自动准备环境、正式接口注册数据、补齐前置流程、同一真实对象调用与撤权复测、可重入与数据隔离、收尾、证据分级），验证静态门禁禁止跨域直写业务表与 `database/sql`、失败仍尝试清理并精确登记阻塞、报告不含凭据或敏感正文；本步只形成 A 级证据。

## 8. 集成核验、联调与交付证据

- [x] 8.1 在 `dashu-control-panel` 运行 `go test ./... -count=1`、`go vet ./...`、`go test -race ./... -count=1`、静态检查脚本与架构红线测试，验证表驱动 `t.Run` 覆盖主路径、失败、边界、权限、幂等、并发、撤权与拒绝后副作用，且 121 项路由清点、错误码状态等式与分层断言 0 违规。
- [x] 8.2 执行 `generate_control_protocol.py --check --check-published --check-handoff`、`generate_target_runtime.py --check` 与契约测试，验证 103 路径／121 操作／9 分组、115 项私有入口、生成端口与示例一致且 0 次契约文件改写，正式目录未被本变更修改。
- [x] 8.3（第 1 步：隔离联调）在隔离环境重复执行可重入联调入口，覆盖读侧分页／事件续读、写命令受理与原键恢复、候选路径 `404001`、权限权威不可用 `503002`、依赖不可用 `503003`、Web/Bearer 分支错配与 v1 路径 `404001`，验证请求号／调用号／断言／撤权复测／收尾记录完整，B 级合成数据只登记为隔离证据、不冒充 C 级放行。
- [x] 8.4 执行 `openspec validate dashu-control-panel-dev --strict` 与 `openspec status --change dashu-control-panel-dev`，核对 4 类制品与 6 个能力增量规格、121 项目录、D11 冲突登记表及门禁移交状态完整，形成合并请求所需变更 ID、规格链接、校验输出与测试证据台账；未完成或受阻的适用 Case 保持未勾选。
- [ ] 8.5（第 2 步：权威环境真实联调，条件登记）在具备外部授权、真实 Identity 与领域依赖、获批测试额度、`go1.24.0` 同条件工具链与权威环境后，按[04 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>) 以同一真实对象执行注册→前置流程→受理→读回→原键恢复→撤权→复测→收尾并留存 C 级证据；条件未具备时精确登记阻塞而不伪造成功，不以跨域直写业务表准备数据，不提级 J1–J4／D1–D5／`GATE_PENDING` 台账，也不宣称生产放行。

## Workflow follow-up

- 评审通过后按 `/opsx:apply` 实施；提交前按[07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) 执行严格校验与原条件复测。
- 完成且证据满足门禁后使用 `/opsx:archive dashu-control-panel-dev` 归档；增量规格是否并入 `openspec/specs/` 按归档时确认执行，归档不解除 `CPDB-G1`–`G5`、Q1–Q6、J1–J4／D1–D5 或 97/24 项目标缺口状态。
