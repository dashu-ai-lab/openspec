# Tasks

> 范围与门禁：按[提案](proposal.md)、[设计](design.md) 与 6 个能力增量规格实现 `dashu-task` 全宿主开发；每完成一组须运行该组对应 Go 测试与 `openspec validate dashu-task-dev --strict`。方案定行为、主分册与 7 份仓内机器稿＋控制面交接稿共 8 个检查坐标定线规、两库 `schema.sql` 定结构，代码只作适配；候选默认关闭、25 项权限动作不登记、11 组 `GATE_PENDING` 不提级；静态校验、隔离测试与严格校验不作责任域联签、真实联验或生产放行证据；未通过、未测试或阻塞的适用项不得勾选完成。

## 1. 静态基线、冲突台账与可复验入口

- [x] 1.1 按 [TKHA-05](specs/task-host-assembly/spec.md) 与 D11 建立六类冲突台账（归属／方案命名与目录／协议／门禁／历史证据／版本状态），逐条写登记内容、默认阻断、责任域与所需证据，并把方案 §3.1 的 `dashu-ai-services/database/.../<库名>.sql`、02 §1 的 `<库名>.sql` 与 7 份仓内机器稿＋控制面交接稿的文件名状态单列，SQL 入口按状态清单四层分工用户裁决写为已定案而非待复核；验证 `docs/conflict-register.md` 可检索到 6 类条目且 `dashu-document` 正式方案、API 主分册、02 规范与 `openspec/specs/` 主规格无静默改写 diff。
- [x] 1.2 按 [TKHA-05](specs/task-host-assembly/spec.md)／[TKHA-06](specs/task-host-assembly/spec.md) 建立 `docs/gate-pending.md`，逐组登记 11 组 `GATE_PENDING`、25 项权限动作、`A10-D/V/F`、`C02-I/T/Q`、`W1`／`W3`、`REL-05`／`BG-M04` 与候选开关清单；验证默认关闭断言测试通过、无候选路由注册、无条目被提级。
- [x] 1.3 按 [TKHA-07](specs/task-host-assembly/spec.md)／[TKHA-08](specs/task-host-assembly/spec.md) 记录开发线基线：运行 `go test ./... -count=1`、`go vet ./...`、`go test -race ./...`、`gofmt -l` 与 `openspec validate dashu-task-dev --strict`，把输出、`go 1.24.0` 冻结工具链、53 个 Go 文件／15367 行／3 个包规模、跳过用例与缺失夹具写入 `docs/evidence-baseline.md` 和 `docs/fixture-blockers.md`；验证五项结果齐全、阻塞项单列，不以 `t.Skip` 当作通过。
- [x] 1.4 按 [TKHA-08](specs/task-host-assembly/spec.md) 与 D14 把 `check_task_api.py` 的 `CONTROL`／`DOCS` 迁移前路径常量（`access/dashu-control-panel`、`dashu-ai-document/03-接口与协议`）按现行工作区布局修复，保持 `IDENTITY_INPUT_REVIEW` 契约登记值不变，并把 `execution` 根、`openspec/changes`、Identity 权威稿读取路径一并归位；复跑 `python3 check_task_api.py`、`--matrix` 与 `python3 generate_schedule_contract.py --check`，把 74/74 目录对应、0 静态差异、11 组 `GATE_PENDING`、25 项权限动作与「9 项计划候选不注册路由」写入 `docs/evidence-baseline.md`；验证输出按四级证据分级标注为目录自洽、`docs/fixture-blockers.md` 不含已消除的路径阻塞条目，且无门禁因静态通过被解除。
- [x] 1.5 按 [TKHA-04](specs/task-host-assembly/spec.md) 提供行宽 ≤120、函数 ≤80 行、简体中文有效注释 ≥30%、`gofmt`、具名常量、表驱动 `t.Run` 与禁用 `gomonkey` 的静态检查脚本；验证脚本在故意注入的反例上非零退出、在基线代码上通过，并把脚本输出记入 1.3 的证据台账。

## 2. 组合根、分层归位与测试夹具

- [x] 2.1 按 [TKHA-01](specs/task-host-assembly/spec.md) 与 D3 在 `cmd` 收敛 `Load()`／`Validate()`／`assemble()` 单一组合根，新增 `production` 模式及环境、TLS/CA 与客户端证书固定值、可信身份受众、两库 DSN 角色围栏、秘密引用与必需权威地址的启动强校验，把 `internal/task-private.NewBFF` 与 `MountWithWorker` 作为显式分面；验证缺任一配置时带已登记错误码与错误描述拒绝启动且不回落试点、内存 fixture 或静态角色。
- [x] 2.2 按 [TKHA-02](specs/task-host-assembly/spec.md) 与 D4 保持 `cmd` → `internal/task-coordinator` → `internal/task-authorization`／`internal/task-private` 单向依赖，34 个窄端口经装配注入、事务由应用用例划边界，并补架构红线测试；验证反向依赖、把 `*sql.DB` 传入纯判定规则、请求处理器直接更新账本三类反例按预期失败。
- [x] 2.3 按 [TKSD-01](specs/task-scheduler-dispatch/spec.md) 与 D2 归位三模块：计划调度经进程内受理端口调用协调模块、不访问自身 HTTP、不写任务运行库仓储、不配独立监听；验证同宿主端口与外部 API 执行同一业务验证、组内不跳过原幂等／条件写，且 `dashu-scheduler` 只作逻辑领域标识。
- [x] 2.4 按 [TKHA-02](specs/task-host-assembly/spec.md)／[TKHA-04](specs/task-host-assembly/spec.md) 把 `Fault int` 具名带码错误补齐登记码表、可安全展示描述与原因链，把散落裸 `error` 与码字面量收敛为同时带错误码与错误描述的带码错误、传输层只做取码映射；验证表驱动 `t.Run` 覆盖裸错误上抛、跨层包装沿用原码、未知编号收敛为已登记码、原因链不进响应正文，且不跨独立 Go module 导入其他服务 `specconst`。
- [x] 2.5 按 [TKHA-01](specs/task-host-assembly/spec.md)／[TKHA-02](specs/task-host-assembly/spec.md) 补齐 `cmd` 装配、缺配置拒绝、未装配操作返回已登记依赖错误、BFF／Worker 分面互斥与 `production` 装配不等于放行的单元测试；验证 `go test ./... -count=1` 与 `go test -race ./...` 覆盖并发装配路径，并把结果记入第 1 组台账。

## 3. 完整逐操作契约目录与公共线规

- [x] 3.1 按 [TKCA-01](specs/task-contract-api/spec.md) 与 D3 建立覆盖 74 项宿主操作、58 项基础档机器覆盖与 7 份仓内机器稿＋控制面交接稿 8 个静态检查坐标的 `(method, path, operationId, 契约状态, 候选开关)` 目录；验证原评审迁移、新私有候选、公开投影候选、兼容／延期评估与联合评审未冻结四类标注齐全，且 `P0_BG_TARGET_V1` 五项同路径同 `operationId` 不计作第二条注册。
- [x] 3.2 按 [TKCA-02](specs/task-contract-api/spec.md) 与 D4 统一三字段信封、真实 HTTP 状态、已登记六位码与 `floor(code/1000)==HTTP`，异常同时带码与错误描述，集中实现每入口唯一 `X-Request-ID`、`Cache-Control: no-store`、401 的 `WWW-Authenticate`、405 的 `Allow` 与 201/202 的 `Location`；验证 `http.Error`、纯文本、自行编号、只有码值无描述与把 `202` 展示为执行完成五类反例被拒。
- [x] 3.3 按 [TKCA-03](specs/task-contract-api/spec.md) 与 D5 实现可信身份链的租户／环境／主体／泳道提取、宿主受众与领域动作同时核验、`CONFIRM`／`EXECUTE` 与 `DEBUG`／`RELEASE` 分域；验证自报身份、缺 `action` 旧报文、本机领取凭据用于 Worker 主动领取与 DEBUG 受众读 RELEASE 输入四类反例被拒且不补造字段。
- [x] 3.4 按 [TKCA-04](specs/task-contract-api/spec.md) 实现 `Idempotency-Key` 键域「租户＋环境＋稳定服务调用方＋操作＋原键」与规范化摘要、先验权、同键同参原回执、同键异参 `409002`、未知按原对象或原键查证；验证提交应答丢失重启、换键重放与领取结果未知三类用例，不换键重建、不盲重放写命令。
- [x] 3.5 按 [TKCA-05](specs/task-contract-api/spec.md) 实现严格 JSON 解码、载荷／分页／枚举上限、`TaskEvent.sequence` 从 `1` 起、`after_sequence=0` 与 `snapshot_sequence=0` 合法、`409001` 从任务快照水位续读及三处运行配置按 `resource_ref.id` 判重；验证旧游标、越界序号、重复键、重复资源引用与未知字段反例均拒绝且不推进业务写入。
- [x] 3.6 按 [TKCA-06](specs/task-contract-api/spec.md)／[TKCA-07](specs/task-contract-api/spec.md) 实现依赖失败关闭与候选隔离装配点：权威不可用返回带码带描述的已登记依赖错误，A01–A14、A08-R、EVENT／`startIndexRun`、额度预检、材料来源投影、成果决定查证与研发主线私有候选不注册、不生成生产客户端；验证假空页、未知计数为零、依赖故障伪装队列确空、按报文形状切档与并挂双处理器五类反例被拒。
- [x] 3.7 为 3.1–3.6 补齐逐操作目录、信封与公共头、受众分域、幂等键域、严格解码、候选默认关闭的表驱动 `t.Run` 用例；验证 `go test ./... -count=1`、`go vet ./...` 与 `openspec validate dashu-task-dev --strict` 全部通过，并把测试文件与输出记入第 1 组证据台账。

## 4. 根任务生命周期、受理与结果核对

- [x] 4.1 按 [TKCL-01](specs/task-coordination-lifecycle/spec.md) 与 D7 实现预览只写预览事实、不建单不预占，受理重检来源／发布／材料权限／预算后以单一任务域事务保存根任务、尝试意图、操作、持久命令与审计意图；验证同预览重复建单、受理复核失败与摘要变化三类用例，且预览唯一键生效。
- [x] 4.2 按 [TKCL-02](specs/task-coordination-lifecycle/spec.md)／[TKCL-03](specs/task-coordination-lifecycle/spec.md) 实现 `task_id`／`attempt_id`／`operation_id`／`claim_id`／`run_id` 不互换、完整 `run_key` 四元组与十状态状态机；验证旧纪元迟到事件不改写终态、仅凭 `task_id` 接受旧执行者报告被拒、工作流根状态不复制节点状态、`WAITING_EXTERNAL` 与 `RECONCILING` 不混淆。
- [x] 4.3 按 [TKCL-04](specs/task-coordination-lifecycle/spec.md) 实现完整可信 `202` 直读原 `task_id`、`getTaskOperation` 独立读权、未知优先查原操作、窗口内按原键原报文查证与标准流程 `201 + Flow` 不走普通 `startTask`；验证 `202` 不写成 `SUCCEEDED`、窗口未知保持未决、流程受理不套用开放式回执。
- [x] 4.4 按 [TKCL-05](specs/task-coordination-lifecycle/spec.md)／D8 实现取消先阻止新副作用、停止确认与未决结果核对后确认取消，分开核对执行方已停止／任务取消终态／计量已结算三事实，工作流未绑定运行时按原尝试查派发事实；验证 `CANCEL_REQUESTED` 不显示已取消、未知用量不按零结算、无 Harness 领取不证明 Engine 未启动、取消后不新派发。
- [x] 4.5 按 [TKCL-06](specs/task-coordination-lifecycle/spec.md) 实现同轮唯一送审意图、当前版本材料与一次有效续办、待办按当前办理资格投影、原等待仍在只推进原 `run_id`；验证退回重提只确认一次、重复或迟到决议不生成第二次续办、撤权／超时不默认通过、原运行未知不新开运行，且 W3 活动分支消费与 W1 增量不启用。
- [x] 4.6 按 [TKCL-07](specs/task-coordination-lifecycle/spec.md) 与 D7 实现 `acceptance_id` 服务端生成及与原结果命令幂等绑定、无任务写锁时取精确版本保护回执、本库短事务核对现纪元／取消／决定状态／有效期后原子保存终态与 `ACCEPTED`，否则 `CLOSED_WITHOUT_ACCEPTANCE`；验证网关 `CLOSED` 集合、计量快照或确切 `proof_ref` 未确认／错绑不接纳成功、空集合也核对、重放不改写已完成终态、不复制账本。
- [x] 4.7 为 4.1–4.6 补齐受理事务、标识与状态机、受理／操作分离、取消三事实、一次续办、成果接纳决定的表驱动用例与并发用例；验证 `go test -race ./...` 覆盖并发受理与终态竞争，并把结果附到该组测试文件与第 1 组台账。

## 5. 领取、恢复与执行绑定

- [x] 5.1 按 [TKCR-01](specs/task-claim-recovery/spec.md)／[TKCR-02](specs/task-claim-recovery/spec.md) 实现 `one_current_task_claim` 部分唯一、租约到期不自动退役、旧 epoch 拒绝、确认领取即续租并直接上报 `STARTED`（序号 `1`）、`PROGRESS` 从 `2` 起连续接纳、实际提交用户指令须在 `READY` 且当前授权与租约通过后；验证领取不等于 `RUNNING` 起点、跳号事件与旧纪元续租／事件／结果上报均拒绝。
- [x] 5.2 按 [TKCR-03](specs/task-claim-recovery/spec.md)／[TKCR-04](specs/task-claim-recovery/spec.md) 与 D8 实现 `WAIT`／`UNKNOWN`／`SAFE` 裁决、`UNKNOWN` 进 `RECONCILING` 并保留原调用及计量事实、`SAFE` 带权威隔离与恢复证据后在同一事务退役旧领取／推进 `epoch`／创建新领取，与取消串行；验证调用方自行解除恢复限制被拒、`WAIT` 不证明失败、`UNKNOWN` 不证明未执行、新领取不复用旧委托／门禁／沙箱。
- [x] 5.3 按 [TKCR-05](specs/task-claim-recovery/spec.md) 实现原领取查证、`expires_at−90s` 保守基准与基准后 10 秒最迟续租、超上界立即封闭并按原围栏收口，以及已持久处理结果只按现时查证权与原键原报文读回、同键异参 `409002`；验证迟到续租不续活出站、不重计不补发、旧租约失效不恢复写权。
- [x] 5.4 按 [TKCR-06](specs/task-claim-recovery/spec.md) 实现执行绑定与锁定配置按独立受众读取、`CONFIRM`／`EXECUTE` 分离、锁版读回核对发布代次与现时阻断、不以最新配置或最新登记改绑在途 `run_key`；验证 `CONFIRM` 越界读 `EXECUTE` 坐标、补绑定重算 `accept_before`、按字段形状选择 `PILOT` 三类反例被拒。
- [x] 5.5 按 [TKCR-07](specs/task-claim-recovery/spec.md) 实现 `completeClaim`／`completeWorkerClaim` 只接收报告、独立接纳动作查执行终止／真实调用／计量／现纪元／确切成果版本、首次成功须非空确切 Ref 且仅 `FAILED` 传六位 `failure_code`；验证 `200 data:Task` 的 `RECONCILING` 不写成成功、失联／失租／无权不补报、员工列表接口不被用于接纳。
- [x] 5.6 为 5.1–5.5 补齐领取唯一性、纪元围栏、恢复裁决、取消与恢复争抢、保守租约、执行绑定受众、结果报告与接纳分离的表驱动及 `go test -race` 用例；验证该组断言覆盖旧纪元、重复回执、迟到回执与恢复事务串抢，输出记入第 1 组台账。

## 6. 后台公平派发、计划调度与容量

- [x] 6.1 按 [TKSD-02](specs/task-scheduler-dispatch/spec.md) 实现计划保存不建任务、发生与派发意图同事务保存并按原发生键幂等受理、停用与资格在计划库串行；验证停用先提交／资格先提交双顺序、夏令时与多副本同发生、资格已取得但受理回执丢失、旧代次不重发、已受理任务不被停用自动取消。
- [x] 6.2 按 [TKSD-03](specs/task-scheduler-dispatch/spec.md)／[TKSD-04](specs/task-scheduler-dispatch/spec.md) 与 D9 实现可领取筛选、受理时锁定档位与策略、两档保留位＋共享容量、组织 → 项目 → 用户逐层选择与分层加权虚拟运行时间、组内按就绪时间与稳定序号排序；验证不用 `updated_at`、故障恢复不混入新领取、加急洪峰下普通任务仍推进、单组织批量提交或多建项目不扩大上层份额、空闲组不累积派发机会、重启公平进度不丢失。
- [x] 6.3 按 [TKSD-05](specs/task-scheduler-dispatch/spec.md) 实现容量占用／领取记录／公平预记同一事务提交、原 `registration_ref`／`revision`／`slot_ref`／契约档原子锁定、锁外取得在线授权且提交时复核、跨实例不重复申报、旧占位仅按可信 `RELEASED` 释放；验证预检过期拒绝新领取、多 Worker 不超领、租约到期／Pod 删除受理／节点失联不提前释放执行位。
- [x] 6.4 按 [TKSD-06](specs/task-scheduler-dispatch/spec.md) 实现受理前按最坏允许路径／开放式 Harness 硬约束评估、结合实测 P50/P95/P99 定档、无法证明安全边界不派发、执行后校正只影响后续同类任务；验证历史均值短但尾部超限不进轻档、模型／工具／模板版本变化不盲用旧样本、轻档超限不静默延长或自动重跑、校正规则可审计有版本。
- [x] 6.5 按 [TKSD-07](specs/task-scheduler-dispatch/spec.md) 实现按就绪索引与稳定游标分批领取、跳过不适配 Worker 的候选、一批耗尽不宣称队列为空、超过 1,000 条候选不拒整轮、独立容量池并行且只在同一容量池协调扣位；验证授权失败或依据不可确认时关闭派发而非普通跳过，无持队列锁等待远端调用。
- [x] 6.6 按 [TKSD-08](specs/task-scheduler-dispatch/spec.md) 与 D15 把方案 §3.4 的独立调度库、计划／待办／任务来源登记表与三类来源共用受理键只登记为评审缺口，EVENT 延期候选、A08-R 未联签的跨宿主 HTTP 适配保持关闭，`generate_schedule_contract.py --check` 仅产出 9 项计划候选；验证无新表、无第 14 逻辑库、无外部事件入口挂载、A07 原键只读查证不代替 A08 受理。
- [x] 6.7 为 6.1–6.6 补齐停用竞态、分层公平、原子占位、锁档与校正、大规模候选、计划缺口登记的表驱动与并发用例，并把「单任务 P0-BG 不替代多用户压测、容量／权重／等待阈值待真实压测冻结」写入 `docs/gate-pending.md`；验证 `go test -race ./...` 覆盖并发领取与公平状态重启恢复，且无压测条目被提级。

## 7. 任务授权判定与失败关闭

- [x] 7.1 按 [TKAA-01](specs/task-authorization-admission/spec.md)／[TKAA-02](specs/task-authorization-admission/spec.md) 实现 Admission／Execution／ResultRead 三类判定、`Undetermined` 零值不误放行、五维可信作用域隔离与材料 `Ref` 三字段共同关联；验证零值决定、自报主体、跨租户／环境／泳道匹配、旧版本或错误摘要、缺字段引用五类反例被拒且不继续到发布检查或预算估算。
- [x] 7.2 按 [TKAA-03](specs/task-authorization-admission/spec.md) 与 D10 实现资格证据缺失／冲突／超时为 `UnknownEvidence` 并失败关闭、`Modes` 为 `nil` 不等于无获准模式、`KnownGroups` 为假不继续、不以静态角色／空材料／本地路径替代权威；验证上游超时不被转换为 `Blocked=true`、删去旧 `GOVERNANCE_TASK_AUTHORITY_ORIGIN` 演示模式校验后放行的尝试被拒。
- [x] 7.3 按 [TKAA-04](specs/task-authorization-admission/spec.md)／[TKAA-06](specs/task-authorization-admission/spec.md) 实现执行期持续校验当前身份、泳道、领取与纪元、续租不续签凭据、授权模块不签令牌不新增业务表、同宿主应用端口直连且跨宿主走私有 HTTP／可靠消息；验证续租顺带刷新委托、模块调用自身 HTTP、跨模块仓储访问与跳过条件写四类反例被拒。
- [x] 7.4 按 [TKAA-05](specs/task-authorization-admission/spec.md) 实现 `Reason` 只表达安全拒绝类别、`MaterialUnavailable` 不区分对象不存在／撤权／无权、判定不缓存复用、日志追踪响应不落令牌／密钥／敏感原文；验证拒绝不披露对象存在性、重新提交与成果回读重新判定、脱敏断言通过。
- [x] 7.5 为 7.1–7.4 补齐 `internal/task-authorization` 与 `authorization_adapter.go` 的三态、作用域、失败关闭、受众分域与脱敏表驱动用例；验证 `go test ./... -count=1` 三个包全部通过、`go vet ./...` 干净，并把授权边界说明补入 `docs/conflict-register.md` 归属类条目。

## 8. 集成核验与门禁移交

- [x] 8.1 按 [TKHA-04](specs/task-host-assembly/spec.md)／[TKHA-07](specs/task-host-assembly/spec.md) 与 D13 跑通 `gofmt`、静态检查脚本、`go test ./... -count=1`、`go vet ./...`、`go test -race ./...`、`openspec validate dashu-task-dev --strict` 与契约静态检查复跑（若 1.4 的入口阻塞已修复）；验证六项输出齐全、行宽／函数长度／注释比例／具名常量／表驱动断言达标，缺项或入口仍失效时精确登记阻塞与证据等级。
- [ ] 8.2 按 [TKHA-07](specs/task-host-assembly/spec.md) 与 04 §3.1 提供可重复联调入口：自动隔离环境、用正式管理接口注册并回读数据、补齐前置流程等待真实回执、覆盖正常／无权／撤权／旧纪元／重复／未知回执／依赖故障边界、复测与收尾；验证报告按「模拟／真实组件集成／隔离端到端／正式验收」四级标注，密钥明文不进入文档、代码、日志或测试报告。
- [x] 8.3 对照 11 组门禁、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 的待决契约送审签认单与 API 主分册 §4 联合验收做设计侧判据核对，输出逐项状态／差异／责任域；验证台账仍为 `GATE_PENDING`、无条目被提级或勾选，静态核对不写成联签或放行证据。
- [x] 8.4 按 [TKHA-03](specs/task-host-assembly/spec.md)／[TKHA-05](specs/task-host-assembly/spec.md)／[TKHA-06](specs/task-host-assembly/spec.md) 复核六类冲突与 11 组门禁台账、两库每库恰一份 `schema.sql` 且无别名、候选开关默认关闭、`production` 装配不等于放行、正式文档与 `openspec/specs/` 主规格无改写；验证 `openspec status --change "dashu-task-dev"` 显示全部制品完成、`openspec validate dashu-task-dev --strict` 通过，且无 `GATE_PENDING` 被解除或归档前置放行声明。

## Workflow follow-up

- 评审通过后按 `/opsx:apply dashu-task-dev` 实施；实施中范围变化先更新 OpenSpec 制品，发现设计方案不合理之处按 [prompt.md](prompt.md) 先与用户确认。
- 合并前给出变更 ID、规格链接、`openspec validate dashu-task-dev --strict` 输出与测试证据；工具不可用记阻塞，不以手工目录或口头确认替代校验。
- 完成后按 `/opsx:archive dashu-task-dev` 归档并核验归档结果；归档不解除 11 组门禁、6 个增量规格按既定口径处理，不宣称联签、真实联验、压测验收或生产放行。
