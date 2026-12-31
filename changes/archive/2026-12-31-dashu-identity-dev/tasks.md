# Tasks

> 范围与门禁：按[提案](proposal.md)、[设计](design.md) 与 6 个能力增量规格实现 `dashu-identity` 全宿主开发；每完成一组须运行该组对应 Go 测试与 `openspec validate dashu-identity-dev --strict`；候选默认关闭、`GATE_PENDING` 台账不因代码交付提级，静态校验、隔离测试与严格校验不作联签、真实联验或生产放行证据；未通过、未测试或阻塞的适用项不得勾选完成。

## 1. 静态基线、冲突台账与可复验入口

- [x] 1.1 按 [IDHA-06](specs/identity-host-assembly/spec.md) 与 D11 建立六类冲突台账（归属／命名目录／协议／门禁／历史证据／版本状态），逐条写登记内容、默认阻断、责任域与所需证据，并把 SQL 命名裁决单列（统一 `schema.sql`，02 §1 的 `<库名>.sql` 与归档 `identity_auth.sql` 仅登记差异）；验证仓内可检索到 6 类条目且 `dashu-document` 正式方案、API 分册、02 规范与 `openspec/specs/` 主规格无静默改写 diff。
- [x] 1.2 按 [IDHA-05](specs/identity-host-assembly/spec.md) 建立 `GATE_PENDING` 与候选开关清单（Web §1A 十项、`tenant_kind`、多目录归并/别名映射、`P0_BG_TARGET_V1`、W1 受众迁移、目录 4+4+3 项、`409003`、`ID-G1`–`ID-G5`、`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05`、`Q1`–`Q8`、`P0-BG / REL-05`／`P0-LOCAL`）；验证默认关闭断言测试通过且无候选路由注册、无条目被提级。
- [x] 1.3 记录开发线基线：运行 `go test ./... -count=1`、`go vet ./...` 与 `openspec validate dashu-identity-dev --strict`，把输出与本机 Go 版本、跳过用例及缺失夹具写入证据文件；验证三项命令结果齐全、阻塞项单列，不以 `t.Skip` 当作通过。
- [x] 1.4 按 [IDHA-04](specs/identity-host-assembly/spec.md) 提供行宽 ≤120、函数 ≤80 行、简体中文有效注释 ≥30%、`gofmt`、具名常量、表驱动 `t.Run` 与禁用 `gomonkey` 的静态检查脚本；验证脚本在故意注入的反例上非零退出、在基线代码上通过。

## 2. 组合根、分层归位与测试夹具

- [x] 2.1 按 [IDHA-03](specs/identity-host-assembly/spec.md) 把 `go.mod` 模块名改为 `dashu-identity` 并同步全部 Go 导入前缀与测试硬编码断言；验证 `go test ./... -count=1` 通过且仓内不再出现 `identity-api/internal/...` 前缀。
- [x] 2.2 按 [IDHA-01](specs/identity-host-assembly/spec.md) 与 D2 在 `cmd/identity-api` 收敛 `Load()`／`Validate()`／`assemble()` 单一组合根，新增 `production` 模式与必需配置校验，并把 `--check-config`／装配校验做成可分面命令；验证缺 CA／证书 pin／秘密引用／权威目录／DSN 角色围栏任一配置时带已登记错误码与描述拒绝启动，且不回落试点或内存 fixture。
- [x] 2.3 按 [IDHA-02](specs/identity-host-assembly/spec.md) 与 04 §2 保持 `internal/identity` → `internal/pgstore`／`internal/provider/*` 单向依赖，接通 `configureAuthPolicy` 与 `configureNativeGatewayExchange` 的窄端口装配并补架构红线测试；验证反向依赖、DB 驱动进领域、演示适配器进生产装配三类反例使断言按预期失败。
- [x] 2.4 按 [IDHA-03](specs/identity-host-assembly/spec.md)／[IDHA-08](specs/identity-host-assembly/spec.md) 与 D10 把已删除 `schema/` 的 10 处 `../../schema/...`、约 30 处 `candidate/*.sql` 与不存在的 `./internal/task-coordinator` 依赖替换为仓内可复验夹具或精确登记阻塞；验证无夹具测试可编译运行、需外部 DSN/二进制的用例精确标注条件与证据等级，`database/<库名>/` 每库恰一份 `schema.sql` 且无 `identity_auth.sql`／`<库名>.sql` 别名，两份 SQL 与 10 个 `openapi.*.yaml` 无改写，02 §1 与归档设计正文不改。
- [x] 2.5 按 [IDHA-02](specs/identity-host-assembly/spec.md) 补「`Options.Operations` 未装配即 `503002`、浏览器路由裸 `503`、证书固定值互不重合」的默认关闭测试；验证 15 个试点 flag 缺省全 `false`、三种独占模式仍互不共用监听，且 `go test -race ./...` 覆盖并发装配路径。

## 3. 完整逐操作契约目录与公共线规

- [x] 3.1 按 [IDCA-01](specs/identity-contract-api/spec.md) 与 D3 建立覆盖 24 个逐接口定义与 10 个 OpenAPI 评审稿的 `(method, path, operationId, 审核状态, 候选开关)` 目录；验证 6 项 P0-BG 分支、仅试点基线、待独立审核与候选默认关闭四类标注齐全，且同路径 WORKER/WORKFLOW 分支不共享审核结论。
- [x] 3.2 按 [IDCA-02](specs/identity-contract-api/spec.md) 与 D9 统一 `code`/`message`/`data` 信封、异常「已登记六位码 + 可安全展示描述 + 原因链」与 `floor(code/1000)==HTTP`；验证 `503002` 不写成 `403001`、405 无正文且带 `Allow`／`X-Request-ID`／`Cache-Control: no-store`，无自行编号或纯文本 `http.Error`。
- [x] 3.3 按 [IDCA-03](specs/identity-contract-api/spec.md) 实现 T/J/B/K/P/M 头、每入口唯一 `X-Request-ID`、W3C `traceparent`/`tracestate` 重建与 Bearer 401 的 `WWW-Authenticate` 两分支；验证伪造 `X-Request-ID: untrusted`／`X-Service-Identity` 与不可信追踪头不被采信，追踪元数据不参与授权或幂等判定。
- [x] 3.4 按 [IDCA-04](specs/identity-contract-api/spec.md) 实现严格 JSON 解码（未知字段、重复键、非规范 `id`、可选字段 `null`）、64 KiB／8192 字节／4 KiB 分档与 10 秒／3 秒／300 ms 预算、路径大小写/尾斜杠/`EscapedPath` 判定与未知路径 404；验证尾斜杠、重复编码、超长报文与大小写变体四类反例均拒绝且不触发业务写入。
- [x] 3.5 按 [IDCA-05](specs/identity-contract-api/spec.md) 实现 `Idempotency-Key` `[A-Za-z0-9_-]{16,128}` 键域与规范化摘要、重复先验权、同键同参原回执、同键异参 `409002` 与原键查证；验证提交结果未知不换键重做、不伪造成功，且表驱动 `t.Run` 断言拒绝后的状态与副作用。
- [x] 3.6 按 [IDCA-06](specs/identity-contract-api/spec.md)／[IDCA-07](specs/identity-contract-api/spec.md) 落地目标/试点线规分离与 mTLS 服务身份、受众、`DPoP` 证明三者职责分离；验证缺 `action` 旧报文、单字段来源回执、`409001` 代 `412001`、受众自报与降级纯 Bearer 五类反例被拒绝，且不回落旧适配器或补造字段。
- [x] 3.7 按 [IDCA-08](specs/identity-contract-api/spec.md) 与 D9 补齐 `internal/platform/specconst` 带码错误包（登记码表、可安全展示描述、`StatusOf`／`Wrap`／`Fail`／`CodeOf` 等价能力与 `Unwrap()` 原因链），把 `cmd`／`internal/identity`／`internal/pgstore`／`internal/provider` 的裸 `error` 与散落码字面量收敛为带码错误，传输层只做取码映射；验证表驱动 `t.Run` 覆盖裸错误上抛、跨层包装沿用原码、未知编号收敛为已登记码、原因链不进响应正文，且静态断言对 `errors.New`／`fmt.Errorf` 裸上抛与未登记编号非零退出，无跨 module 导入其他服务 `specconst`、无第二套错误框架。

## 4. 租户策略、绑定入驻与密码认证

本期范围调整（D14，用户裁决 2026-12-30）：企业侧能力按 `延期` 保留目标设计，本期不注册、不调用、不作为前置依赖；本期登录统一采用 `localaccount` 与默认个人租户，协议暂不改。4.6 只交付机制层不变量与开发线静态/隔离证据，不新增企业连接入口，也不改变 `GATE_PENDING` 状态。

- [x] 4.1 按 [IDTA-01](specs/identity-tenant-admission/spec.md)／[IDTA-07](specs/identity-tenant-admission/spec.md) 实现三类租户、每环境唯一启用默认个人租户与六层隔离；验证第二个个人租户、企业租户无已核验连接、跨环境连接与跨租户策略读取四类反例被拒，且 `tenant_hint` 只作筛选、`connection_id` 只作路由引用。
- [x] 4.2 按 [IDTA-02](specs/identity-tenant-admission/spec.md) 实现 `getAuthPolicy`／`putAuthPolicy` 的策略修订、目录来源与入驻模式枚举及 `expected_revision`／`412001`；验证企业租户启用 `localaccount`／`wechat` 返回 `409001`、版本不匹配返回 `412001`、策略变更使在途登录事务失效且不改员工绑定。
- [x] 4.3 按 [IDTA-03](specs/identity-tenant-admission/spec.md) 实现四元组外部绑定、权威目录成员键复用与并发首次入驻原子建档；验证并发首次登录只产生一个内部主体、目录不可核验/成员停用/身份冲突/提交未知均不发兑换码，且首期不开放多目录自动归并。
- [x] 4.4 按 [IDTA-04](specs/identity-tenant-admission/spec.md) 实现 `passwordLogin` 的租户前置核验、Argon2id 固定成本材料、账号/租户/设备/来源限流与失败锁定；验证账号不存在、密码错误、账号停用、租户未启用该入口四类统一失败语义，且密码不进日志、追踪属性或下游转发，响应仅七字段。
- [x] 4.5 按 [IDTA-05](specs/identity-tenant-admission/spec.md) 实现账号创建/改名/重置/解锁/停用原语与 `revision`／`generation` 分离及账号来源撤权；验证密码重置后旧会话与旧密码不可恢复、解锁不复活已禁用账号、账号停用不扩大为员工全局停用。
- [x] 4.6 按 [IDTA-06](specs/identity-tenant-admission/spec.md) 与 `internal/directorycheckpoint` 实现 `syncEmployeeBinding` 的专用 mTLS、`source_revision` 单调与 `active` 语义、目录新鲜度失败关闭及 compare-and-advance 重放；验证旧版本 `409001`、同版本异参 `409002`、迟到事件不回退终态、单连接解绑不撤销其他有效连接，且 `go test -race ./...` 覆盖并发重放。

## 5. 登录事务、会话族与原生退出

本期范围调整（D14）：企业登录来源按 `延期` 保留目标设计，本期登录统一采用 `localaccount` 与默认个人租户，协议暂不改。5.1 只交付登录事务机制层不变量与开发线静态/隔离证据，不启用企业登录来源、不新增或删除协议操作。

- [x] 5.1 按 [IDPS-01](specs/identity-platform-session/spec.md)／[IDPS-02](specs/identity-platform-session/spec.md) 实现桌面 PKCE 事务、`http://127.0.0.1:{1024–65535}/identity/callback` 与 `CREATED → CALLBACK_PROCESSING → READY → EXCHANGED` 状态机、回调原子占有与回环短码；验证非法回环地址、重复读取授权入口、回调重放与换码结果未知四类用例，且回环页面不加载外部资源、结束即关监听。
- [x] 5.2 按 [IDPS-03](specs/identity-platform-session/spec.md) 实现一次性兑换码消费与会话写入同事务、`code_verifier` 校验与七字段 `PlatformSession`；验证兑换码复用不新增会话、密码登录共用同构响应且无员工目录或权限字段。
- [x] 5.3 按 [IDPS-04](specs/identity-platform-session/spec.md) 实现 `ACTIVE → REVOKED/EXPIRED` 终态与只读会话查询不返回凭证；验证旧令牌读已撤销会话被拒、普通设备 ID 不能替代原生证明，且刷新凭证不进入普通日志或响应诊断字段。
- [x] 5.4 按 [IDPS-05](specs/identity-platform-session/spec.md) 实现刷新单次轮换、绝对截止不变、短窗恢复与凭证族异常复用撤销；验证并发续期只轮换一次、已确认失管 `403001`、状态过期且依赖不可用 `503002`，且条件写与 `go test -race ./...` 覆盖刷新竞态。
- [x] 5.5 按 [IDPS-06](specs/identity-platform-session/spec.md) 实现原操作持久撤销回执、短窗重放核对与「本机已退出，服务端退出未确认」语义；验证本机断开不宣称服务端已撤销、退出重放只返回原 `revoked_at`、独立有效的工作负载授权不受影响。
- [x] 5.6 按 [IDPS-07](specs/identity-platform-session/spec.md) 与 [IDCA-01](specs/identity-contract-api/spec.md) 把 Web §1A 十项与 `X-Web-Context`／`409003` 登记为候选隔离装配点，保留 `Origin`/CSRF 与两会话族设计边界但不注册路由；验证候选注册尝试被忽略、桌面 10 分钟/8 小时/24 小时与 Web 30 分钟/8 小时具名常量不混用，且 `409003` 登记不写成启用。

## 6. 运行委托、网关凭据与后台来源

- [x] 6.1 按 [IDCD-01](specs/identity-credential-delegation/spec.md) 实现委托签发的精确授权、`policy_revision`、模型恰一确切版本与幂等重放；验证自报 `employee_id`／`audience`、扩大版本范围与确知过期委托重放四类反例被拒。
- [x] 6.2 按 [IDCD-02](specs/identity-credential-delegation/spec.md) 实现兑换/续签在线核对与「委托、会话或租约、任务截止、配置上限」最早值上界、发送方约束；验证上界取最早值、降级纯 Bearer、受众自报与续签不重放结果未知模型请求四类用例，且各凭据类别上界用具名常量分档不合并。
- [x] 6.3 按 [IDCD-03](specs/identity-credential-delegation/spec.md) 实现 `admission`／`pre_upstream` 双次时点核验、同一 `invocation_id` 关联与不缓存正向许可；验证两次核验不产生额度预占或首次发送许可、权威不可用或撤权后复用先前结论被拒。
- [x] 6.4 按 [IDCD-04](specs/identity-credential-delegation/spec.md) 落地 6 项 P0-BG 分支中的 TaskBFF 目标签发（≤8192 字节四字段、30 秒及原凭据截止较早者）与目标只读验真（必带 `action`、无幂等键、不消费凭据）；验证只读证书不能签发/登记/兑换、缺 `action` 旧报文 `400002`、核验失败不映射成任务不存在。
- [x] 6.5 按 [IDCD-05](specs/identity-credential-delegation/spec.md) 实现 `recordTaskLoginOrigin` 的专用授权证书、≤8192 字节严格报文与 `data:{task_id,origin_ref}` 目标回执、来源停用标记与委托级撤权；验证单字段旧回执、缺字段/超时/未知/回执不匹配均不入队，`LOCAL` 不走登记、只读验真成功不证明写已接通。
- [x] 6.6 按 [IDCD-06](specs/identity-credential-delegation/spec.md)／[IDCD-07](specs/identity-credential-delegation/spec.md) 实现 WORKER/WORKFLOW/INPUT_READ/DEBUG/RELEASE 分受众动作与凭据脱敏、密钥引用不入日志；验证跨受众互用与跨档回落被拒、`P0_BG_TARGET_V1` 与 W1 受众迁移未联签时不注册，且日志/追踪属性无令牌、验证码、证明原文或回跳查询串。

## 7. 撤权、发件箱与目录对账

- [x] 7.1 按 [IDRE-01](specs/identity-revocation-events/spec.md)／[IDRE-02](specs/identity-revocation-events/spec.md) 实现四类 `target_kind`／五类 `reason` 授权证据、原子权威拒绝事实与审计/发件箱同事务、回执幂等；验证证据不匹配 `400003`／`403001`、并发同键只落一条事实与一条发件箱、同键异参 `409002`、结果未知 `503002`，且候选仓储写入不证明正式入口已接线。
- [x] 7.2 按 [IDRE-03](specs/identity-revocation-events/spec.md) 把四个在线验权点接入撤权事实消费，并把 `REV-03` 的 `t0`／`t0→t2` 边界分开登记；验证撤权提交后新准入被 `403001` 拒绝、跨域窗口竞争只尝试取消且记录边界证据，不宣称原子封闭或零竞态。
- [x] 7.3 按 [IDRE-04](specs/identity-revocation-events/spec.md) 实现 `identity.revocation-committed.v1` 信封、发件箱至少一次投递与消费方 `source + event_id` 去重；验证重复投递不重复撤销/审计、未采样仍可按 `X-Request-ID` 定位权威结论，且事件不替代新调用在线验权、不含秘密。
- [x] 7.4 按 [IDRE-05](specs/identity-revocation-events/spec.md) 与 `internal/directorycheckpoint` 实现厂商事件先验证来源与连接归属、持久接收后确认、收件箱去重、权威版本防乱序、水位与补偿队列；验证验签或持久化失败按厂商重试契约返回失败、目录漏送/迟到后受影响新敏感调用拒绝、目录不可核验不推定为正常。
- [x] 7.5 按 [IDRE-06](specs/identity-revocation-events/spec.md) 分离已确认撤权与权威不可用、登记两个独立时延指标并补脱敏日志断言；验证权威不可用返回 `503002` 失败关闭、旧凭据/通知延迟/权威不可用/最终准入竞争四类注入用例的状态与副作用，且 `go test -race ./...` 覆盖撤权竞争。

## 8. 质量门禁、隔离联调与门禁移交

- [x] 8.1 按 [IDHA-04](specs/identity-host-assembly/spec.md) 与 D13 跑通 `gofmt`、静态检查脚本、`go test ./... -count=1`、`go vet ./...`、`go test -race ./...`、`openspec validate dashu-identity-dev --strict`；验证六项输出齐全、行宽/函数长度/注释比例/具名常量/表驱动断言达标，并把 `go1.24.0` 同条件复测与缺失外部夹具精确登记为阻塞。
- [x] 8.2 按 [IDHA-07](specs/identity-host-assembly/spec.md) 与 04 §3.1 提供可重复联调入口：自动隔离环境、用正式管理接口注册并回读数据、补齐前置流程等待真实回执、覆盖正常/无权/撤权/过期/重复/失败边界、复测与收尾；验证报告按「模拟／真实组件集成／隔离端到端／正式验收」四级标注且密钥明文不进入文档、代码、日志或测试报告。
- [x] 8.3 对照 `BG-S*`、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 的待决契约送审签认单与 [身份认证服务 API 协议 V1](<../../../dashu-document/03-接口协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>) §5.1 五步顺序做设计侧判据核对，输出逐项状态/差异/责任域；验证台账仍为 `GATE_PENDING`、无条目被提级或勾选，静态核对不写成联签或放行证据。
- [x] 8.4 按 [IDHA-05](specs/identity-host-assembly/spec.md)／[IDHA-06](specs/identity-host-assembly/spec.md)／[IDHA-08](specs/identity-host-assembly/spec.md) 复核六类冲突与 `GATE_PENDING` 台账、SQL 命名裁决与内部 `error` 带码裁决落实、候选开关默认关闭、`production` 装配不等于放行、正式文档与 `openspec/specs/` 主规格无改写；验证 `openspec status --change "dashu-identity-dev"` 显示全部制品完成、`openspec validate dashu-identity-dev --strict` 通过，且无 `GATE_PENDING` 被解除或归档前置放行声明。

## Workflow follow-up

- 评审通过后按 `/opsx:apply dashu-identity-dev` 实施；实施中范围变化先更新 OpenSpec 制品。
- 合并前给出变更 ID、规格链接、`openspec validate dashu-identity-dev --strict` 输出与测试证据；工具不可用记阻塞，不手工替代。
- 完成后按 `/opsx:archive dashu-identity-dev` 归档并核验归档结果；归档不解除门禁，6 个增量规格不并入 `openspec/specs/`，不宣称联签、真实联验或生产放行。
