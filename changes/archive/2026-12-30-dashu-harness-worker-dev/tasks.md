# Tasks

> 范围与门禁：按[提案](proposal.md)、[设计](design.md) 与 6 个能力增量规格实现 `dashu-harness-worker` 全宿主开发；每完成一组须运行该组对应 Go/Node 测试与 `openspec validate dashu-harness-worker-dev --strict`；候选默认关闭、`GATE_PENDING` 台账不因代码交付提级，静态校验、隔离测试与严格校验不作联签、真实联验或生产放行证据；未通过、未测试或阻塞的适用项不得勾选完成。

## 1. 静态基线、冲突台账与可复验入口

- [x] 1.1 按 [HWHA-06](specs/harness-worker-host-assembly/spec.md) 与 D11 建立六类冲突台账（归属／命名目录／协议／门禁／历史证据／版本状态），逐条写登记内容、默认阻断、责任域与所需证据；验证在仓内可检索到 6 类条目且无正文被静默改写的正式文档 diff。
- [x] 1.2 按 [HWHA-07](specs/harness-worker-host-assembly/spec.md) 建立 `GATE_PENDING` 台账与候选开关清单（P1-MCP、20s 出口保护、40s 停止交付、`REL-05`、`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05`、`BG-S*`、双后端待核项），验证默认关闭断言测试通过且无候选路由注册。
- [x] 1.3 记录开发线基线：运行 `GOTOOLCHAIN=local go test ./... -count=1`、`go vet ./...`、`node --test bridge.test.mjs sdk-probe.test.mjs` 与 `openspec validate dashu-harness-worker-dev --strict`，把输出与本机 go1.27.5/node v25.9.0 口径写入证据文件；验证四项命令结果齐全且阻塞项单列。
- [x] 1.4 按 [HWHA-04](specs/harness-worker-host-assembly/spec.md) 提供行宽 ≤120、函数 ≤80 行、简体中文有效注释 ≥30%、`gofmt` 与禁用 `gomonkey` 的静态检查脚本；验证脚本在故意注入的反例上非零退出、在基线代码上通过。

## 2. 组合根、分层归位与零业务库 journal

- [x] 2.1 按 [HWHA-03](specs/harness-worker-host-assembly/spec.md) 把 `go.mod` 模块名改为 `dashu-harness-worker` 并同步全部 Go 导入前缀与测试硬编码断言；验证 `GOTOOLCHAIN=local go test ./... -count=1` 通过且仓内不再出现旧模块前缀。
- [x] 2.2 按 [HWHA-01](specs/harness-worker-host-assembly/spec.md) 在 `cmd/harness-worker` 收敛 `Load()`／`Validate()`／`assemble()` 单一组合根、注入 `PlanMaterializer` 与独立读凭据来源的窄端口实现，并把 `--check-config`／装配校验做成可分面命令；验证缺 CA／证书／私钥／令牌／journal 任一配置时拒绝启动且带错误码与描述，正常配置下装配通过。
- [x] 2.3 按 [HWHA-01](specs/harness-worker-host-assembly/spec.md) 与 04 §2 把 `internal/worker` 按入口/可取消运行循环/接口适配/证据与回执分组，补架构红线测试断言「无反向依赖、无 DB 驱动、无演示适配器进生产装配」；验证 `go test ./...` 的反例用例使断言按预期失败。
- [x] 2.4 按 [HWHA-02](specs/harness-worker-host-assembly/spec.md) 与 D6 收窄 journal 持久化范围，把 `State.Job *Pull` 中的指令全文与材料改为内存传递，保留 flock + `fsync` + rename 原子写；验证崩溃恢复测试不重复启动运行时，且 `state.json` 中不含令牌、提示词、原始响应或可执行代码。
- [x] 2.5 按 [HWHA-02](specs/harness-worker-host-assembly/spec.md) 补「journal 不得写任务终态／账本／成果内容」的架构断言与重放测试；验证 `go test -race ./...` 覆盖并发写与目录 sync 路径且无数据竞争。

## 3. 一次性执行描述与单向事件/结果契约

- [x] 3.1 按 [HWEC-01](specs/harness-worker-execution-contract/spec.md) 与 D3 实现宿主发送前、入口接收后两次输入 Schema 校验（13 必填字段、5 个 `$defs`、`additionalProperties: false`、256 KiB、`epoch` 上界、句柄正则）；验证用 [13 个夹具](<../../../dashu-document/03-接口协议/02-服务 API 分册/harness-worker-input-v1.fixtures.json>) 的表驱动 `t.Run`／`node:test` 通过 3 个正例并拒绝 10 个反例。
- [x] 3.2 按 [HWEC-02](specs/harness-worker-execution-contract/spec.md) 与 D2 移除 `adapter/hello`／`run/start`／`run/cancel`、启动关联 ID 与本地 RPC 状态机，改为启动即取一次性描述；验证 `bridge.test.mjs` 与 `bridgeruntime_test.go` 不再出现 JSON-RPC 方法，且发送握手请求的新反例被拒绝。
- [x] 3.3 按 [HWEC-03](specs/harness-worker-execution-contract/spec.md)／[HWEC-04](specs/harness-worker-execution-contract/spec.md) 实现单向 NDJSON EVENT/RESULT 帧编码与解码，按输出 Schema 的 `oneOf` 校验 `READY` 首帧唯一、`sequence` 从 1 连续、结果末帧唯一及 4 条 `if/then`；验证 `node --test bridge.test.mjs sdk-probe.test.mjs` 覆盖正常序列与状态—原因不匹配反例。
- [x] 3.4 按 [HWEC-05](specs/harness-worker-execution-contract/spec.md) 实现序号跳变/回退、围栏不一致、单帧 >256 KiB、`summary` >512 字符、重复最终结果与异常版本的阻断新出站与统一停止；验证表驱动 `t.Run` 断言拒绝后的状态与副作用，且无截断降级帧。
- [x] 3.5 按 [HWEC-06](specs/harness-worker-execution-contract/spec.md) 统一事件脱敏摘要（消除 `runner.go` 与 `bridgeruntime.go` 双份维护）并补结构化日志断言；验证完整提示词、工具原文、内部推理、秘密、`traceparent` 参与判定等反例在输出与日志中均不可见。
- [x] 3.6 按 [HWEC-07](specs/harness-worker-execution-contract/spec.md) 固定 `P0_BG_TARGET_V1`、`schema_version=1`、`version_id=v2`、SDK/Runtime `0.3.0-rc.4` 与具名常量，收敛 `sdk-driver.mjs` 的输出形状并禁止 `latest`/浮动标签；验证版本漂移反例被拒绝且无旧兼容形状回落。

## 4. 领取围栏、租约、恢复与原键幂等

- [x] 4.1 按 [HWCA-01](specs/harness-worker-claim-admission/spec.md) 实现仅工作负载身份的后台领取准入与领取响应严格三字段解码；验证员工会话、自报工号、客户端自报租户及经控制面客户端接口转发的反例均不产生 `run_key`、沙箱或模型出站。
- [x] 4.2 按 [HWCA-02](specs/harness-worker-claim-admission/spec.md) 实现 `run_key=(task_id,attempt_id,claim_id,epoch)` 围栏与每有效领取独占资源集合，禁热加载 `effective_config_ref`；验证新领取使用全新围栏/会话/凭据/journal，且回执或事件围栏不一致时阻断出站。
- [x] 4.3 按 [HWCA-03](specs/harness-worker-claim-admission/spec.md) 实现 90s 租约、10s 续租、60s 窗口、3s 单次请求、1s 偏差与两端 2s 收紧，并把有效执行截止取三者最早值；验证续租失败、门禁更新超窗与截止收紧的表驱动用例均封闭出站且不延长租约。
- [x] 4.4 按 [HWCA-04](specs/harness-worker-claim-admission/spec.md) 与 D7 把 `key()` 改为「租户＋环境＋可信调用者＋操作＋目标」键域、规范化摘要与 `409002` 同键异参语义；验证同键同参恢复原决定、同键异参拒绝、丢回执不换键改报三类用例，并断言拒绝后的状态与副作用。
- [x] 4.5 按 [HWCA-05](specs/harness-worker-claim-admission/spec.md)／[HWCA-06](specs/harness-worker-claim-admission/spec.md) 实现 `WAIT`／`UNKNOWN`／`SAFE`／`RECONCILING` 交任务中心恢复、禁自动重启与 Job 重试、权威不可用失败关闭；验证超时未决不报确定失败、依赖不可用返回正式依赖错误、无 Mock 伪造空列表或成功。

## 5. 短期委托、双受众读回与模型凭据代理

- [x] 5.1 按 [HWCD-01](specs/harness-worker-credential-delegation/spec.md) 实现 ISSUE／OPEN／EXCHANGE 链路与受众、有效期、围栏逐请求校验；验证委托过期、受众不匹配、无委托直接出站、历史回执越权四类反例被拒绝且不回落静态开发 token。
- [x] 5.2 按 [HWCD-02](specs/harness-worker-credential-delegation/spec.md) 保持 `taskRecovery`／`runtimeRead` 双受众独立读回与 `RawSubjectPublicKeyInfo` 独立证书比对，接上 `readCurrentTaskExecutionBinding`／`readEffectiveRuntimeConfig`；验证证书共用或作用域串用装配失败、`v2` 摘要校验通过才进入执行。
- [x] 5.3 按 [HWCD-03](specs/harness-worker-credential-delegation/spec.md) 与 D5 为每个 `run_key` 建独立监听与 32 字节本机访问密钥，仅启动子进程时注入 `DEEPSEEK_BASE_URL`／`DEEPSEEK_API_KEY` 及 `expandTemplates: true`；验证两个 `run_key` 密钥不可互用、沙箱内无回环转接/sidecar/额外代理进程。
- [x] 5.4 按 [HWCD-04](specs/harness-worker-credential-delegation/spec.md) 收紧子进程白名单环境、私钥 0600 校验与凭据脱敏字符串化；验证日志/恢复记录不含令牌、原始响应、可执行代码与渲染后指令，且结构化日志仍带 `request_id`／`trace_id`／`invocation_id` 诊断字段。
- [x] 5.5 按 [HWCD-05](specs/harness-worker-credential-delegation/spec.md) 把 `invocation_id` 限定为可信网关响应头 `X-Dashu-Invocation-ID`，分离资源统计与计量；验证缺响应头不构造 `invocation_id`、不发送 `gateway_receipt_ref`、CPU/内存/执行位不产生计量或额度扣减。
- [x] 5.6 按 [HWCD-06](specs/harness-worker-credential-delegation/spec.md) 校验三个 SDK manifest 的 name/version、私有空 runtimeDir 与受管 patch，并登记 `SSE-04` 与非流式网关适配器的 `GATE_PENDING`；验证版本漂移拒绝启动且非流式适配器不被写成 `P0-BG` 放行组件。

## 6. 执行控制、部署证据、沙箱与可信停止

- [x] 6.1 按 [HWRC-01](specs/harness-worker-runtime-control/spec.md) 实现 `PREPARE`／`EXECUTE`／`CLOSE` 决定、原 `run_key` + 连续 `revision` 投递与 `CLOSE` 永久优先、`EXECUTE` 先到仅 `PENDING`；验证缺序、乱序、重复与已关闭后只投 `CLOSE` 的表驱动用例，并断言撤权立即封闭不等轮询。
- [x] 6.2 按 [HWRC-02](specs/harness-worker-runtime-control/spec.md) 接入 [部署证据评审稿](<../../../dashu-document/03-接口协议/02-服务 API 分册/openapi.worker-deployment-evidence-v1-review.yaml>) 的 `state`／`capacity_state` 组合与 13 必填控制字段校验；验证 `STOPPED`+`UNKNOWN`、503、超时、证据不匹配均不授执行许可且不伪造无实例事实。
- [x] 6.3 按 [HWRC-03](specs/harness-worker-runtime-control/spec.md) 实现 `Ensure / Inspect(Ready) / Attach / Stop / Reclaim` 五语义与独立门禁条件；验证仅 `EXECUTE + APPLIED` 且围栏/版本/期限一致才允许首次业务出站，`READY` 单独存在或 `Inspect=UNKNOWN`/`PENDING` 时阻断出站。
- [x] 6.4 按 [HWRC-04](specs/harness-worker-runtime-control/spec.md) 落地六类沙箱边界、默认拒绝进出站、首期串行执行位、创建响应未知按原对象核验与禁自动重启/Job 重试；验证非目标网络出站被阻断、创建超时不重建第二个实例、journal 不跨围栏共享。
- [x] 6.5 按 [HWRC-05](specs/harness-worker-runtime-control/spec.md) 实现唯一结束路径四步与进程树/网络隔离/回收事实的独立核验，收敛 unix 进程组清理与 `_other.go` 不宣称后代已停；验证无法独立证明时记 `UNKNOWN` 且阻断重启，`go test -race ./...` 覆盖并发停止路径。
- [x] 6.6 按 [HWRC-06](specs/harness-worker-runtime-control/spec.md)／[HWRC-07](specs/harness-worker-runtime-control/spec.md) 把 20s 出口保护、40s 停止交付、`expires_at − 90s` 基准、双后端可行性与 Kata/Firecracker 备选登记为 `GATE_PENDING` 且默认关闭，收敛 `/readyz` 为非业务健康探测并登记冲突；验证候选启用配置被忽略且无业务监听路由/候选后端证据生成。

## 7. 成果绑定、结果语义与异常返回

- [x] 7.1 按 [HWRR-01](specs/harness-worker-result-reporting/spec.md) 与 [后台成果评审稿](<../../../dashu-document/03-接口协议/02-服务 API 分册/openapi.worker-background-artifact-v1-review.yaml>) 实现 `RESERVE/UPLOAD/COMMIT/FINALIZE` 阶段资格、14 必填绑定字段与「先查 `FACT` 再以 `proof_ref` 查 `ACCEPTANCE`」；验证 404、超时、证据不匹配、未决与缺发送事实均不进入 `COMMIT`、不生成确切版本 Ref、不发送 `gateway_receipt_ref`。
- [x] 7.2 按 [HWRR-02](specs/harness-worker-result-reporting/spec.md) 实现 `FAILED` 条件必填六位 `failure_code`、`artifact_refs` ≤100、`STOPPED` 不映射取消、`UNKNOWN`／`OUTCOME_UNKNOWN` 不提交领域结果；验证超时未决不被写成确定失败、`RECONCILING` 不被当作终态。
- [x] 7.3 按 [HWRR-03](specs/harness-worker-result-reporting/spec.md) 与 D8 统一 `code`/`message`/`data` 三字段信封、层间「错误码 + 可安全展示描述 + 原因链」错误类型与 `500001`／`503002`／`403001` 选码，移除桥接失败固定映射与纯文本 `http.Error`；验证 `floor(code/1000)==HTTP`、授权依赖不可用返回 `503002` 而非 `403001`、无自行编号或 Workflow Engine 专属码。
- [x] 7.4 按 [HWRR-04](specs/harness-worker-result-reporting/spec.md) 实现 `Idempotency-Key`（16–128 字符）、`X-Request-ID`、`Cache-Control: no-store`、`event.summary` 1–4096 字符与 `finishReport` 仅在权威终态回执后复位；验证丢回执按原键原操作查证、同键异参 `409002`、复位后不重复投递。
- [x] 7.5 按 [HWRR-05](specs/harness-worker-result-reporting/spec.md)／[HWRR-06](specs/harness-worker-result-reporting/spec.md) 实现下游未接线返回正式依赖错误、`202` 受理不展示成功、`AUD-05`／`ERR-01`／`IDEM-02` 仅登记待签；验证无 Mock 伪造回执、无代判权/重算费用/写审计，且证据等级标注不提级 `GATE_PENDING`。

## 8. 质量门禁、隔离联调与门禁移交

- [x] 8.1 按 [HWHA-04](specs/harness-worker-host-assembly/spec.md) 与 D13 跑通 `gofmt`、`GOTOOLCHAIN=local go test ./... -count=1`、`go vet ./...`、`go test -race ./... -count=1`、`node --test bridge.test.mjs sdk-probe.test.mjs`、`openspec validate dashu-harness-worker-dev --strict`；验证六项输出齐全、行宽/函数长度/注释比例/具名常量/表驱动断言达标，并把 `GOTOOLCHAIN=go1.24.0` 同条件复测缺失精确登记为阻塞。
- [ ] 8.2 按 [HWHA-05](specs/harness-worker-host-assembly/spec.md) 与 04 §3.1 提供可重复联调入口：自动隔离环境、用正式管理接口注册并回读数据、补齐前置流程等待真实回执、覆盖正常/无权/撤权/过期/重复/失败边界；验证报告按「模拟／真实组件集成／隔离端到端／正式验收」四级标注且密钥明文不进入文档、代码、日志或测试报告。
- [x] 8.3 对照 `BG-S01`–`BG-S31`（含 `BG-S27`–`S31`）与 [接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) §20–§21 做设计侧判据核对，输出逐项状态/差异/责任域；验证台账仍为 `GATE_PENDING`、无条目被提级或勾选，静态核对不写成联签或放行证据。
- [x] 8.4 按 [HWHA-06](specs/harness-worker-host-assembly/spec.md)／[HWHA-07](specs/harness-worker-host-assembly/spec.md) 复核六类冲突与 `GATE_PENDING` 台账、候选开关默认关闭、正式文档与 `openspec/specs/` 主规格无改写；验证 `openspec status --change "dashu-harness-worker-dev"` 显示全部制品完成、`openspec validate dashu-harness-worker-dev --strict` 通过，且无 `GATE_PENDING` 被解除或归档前置放行声明。

## Workflow follow-up

- 评审通过后按 `/opsx:apply dashu-harness-worker-dev` 实施；实施中范围变化先更新 OpenSpec 制品。
- 合并前给出变更 ID、规格链接、`openspec validate dashu-harness-worker-dev --strict` 输出与测试证据；工具不可用记阻塞，不手工替代。
- 完成后按 `/opsx:archive dashu-harness-worker-dev` 归档并核验归档结果；归档不解除门禁，6 个增量规格不并入 `openspec/specs/`，不宣称联签、真实联验或生产放行。
