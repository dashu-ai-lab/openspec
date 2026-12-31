# Tasks

> 范围与门禁：按[提案](proposal.md)、[设计](design.md) 与 6 个能力增量规格实现 `dashu-resource` 全宿主开发；每完成一组须运行该组对应 Go 测试与 `openspec validate dashu-resource-dev --strict`；候选默认关闭、`GATE_PENDING` 台账不因代码交付提级，静态校验、隔离测试与严格校验不作联签、真实联验或生产放行证据；未通过、未测试或阻塞的适用项不得勾选完成。

## 1. 静态基线、冲突台账与可复验入口

- [x] 1.1 按 [RHA-06](specs/resource-host-assembly/spec.md) 与 D11 建立 `docs/conflict-register.md` 六类冲突台账（归属／方案命名与目录／协议／门禁／历史证据／版本状态），逐条写登记内容、默认阻断、责任域与所需证据，并单列 `schema.sql` 唯一命名、`02 §1`／方案 §5／`dashu-ai-services` 迁移前拓扑口径、精简提案与三份附件评审稿状态；验证仓内可检索到 6 类条目，且 `dashu-document` 正式方案、API 分册、02–07 规范与 `openspec/specs/` 主规格无静默改写 diff。
- [x] 1.2 按 [RHA-05](specs/resource-host-assembly/spec.md) 建立 `docs/gate-pending.md` 候选开关与门禁清单（11 项候选、§6 三项增量、9 项待补机器稿、`RS1`–`RS8`、`RM-G1`–`RM-G5`、`RDB-G1`–`RDB-G3`、`R-S1`–`R-S3`、初稿直达响应头）；验证默认关闭断言测试通过、无候选路由注册且无条目被提级或勾选。
- [x] 1.3 按 D14 与 [RHA-08](specs/resource-host-assembly/spec.md) 运行 `go test ./... -count=1`、`go vet ./...` 与 `openspec validate dashu-resource-dev --strict`，把命令输出、本机 Go 版本、跳过用例及缺失夹具写入 `docs/evidence-baseline.md` 与 `docs/fixture-blockers.md`；验证三项命令结果齐全、阻塞项单列，不以 `t.Skip` 当作通过、不按 `go1.24.0` 以外工具链结果冒充同条件复测。
- [x] 1.4 按 [RHA-07](specs/resource-host-assembly/spec.md) 提供 `gofmt`、行宽 ≤120、函数 ≤80 行、简体中文有效注释 ≥30%、具名常量、表驱动 `t.Run` 与禁用 `gomonkey` 的静态检查脚本；验证脚本在故意注入的反例上非零退出、在基线代码上通过。
- [x] 1.5 按 [RHA-03](specs/resource-host-assembly/spec.md) 盘点 `dashu-resource/database/`、4 份 `openapi.*.yaml` 与 `go.mod` 基线并登记只读对齐口径；验证每库恰一份 `schema.sql`、无 `<库名>.sql` 别名或第二套基线，4 份机器稿与两份 SQL 无改写，`go 1.24.0` 保持不变；模块名按用户裁决统一为 `github.com/dashu-ai-lab/dashu-resource`，本地包 import 使用完整路径。

## 2. 单一组合根、分层与两库归属

- [x] 2.1 按 [RHA-01](specs/resource-host-assembly/spec.md) 与 D2 新增 `cmd/resource-api` 单一组合根，分离 `Load()`／`Validate()`／`assemble()` 与 `--check-config` 装配分面；验证缺受众与动作登记、mTLS 证书、秘密引用、权威目录或 DSN 角色围栏任一配置时带已登记错误码与描述拒绝启动，且不回落内存 fixture 或演示适配器。
- [x] 2.2 按 [RHA-02](specs/resource-host-assembly/spec.md) 与 04 §2 让资源目录、发布／`workflow-publication`、AI 评测经调用方定义的窄端口注入、单向依赖；验证反向依赖、共享仓储／写角色、自身 HTTP 环回调用与持本域事务等待外部调用四类反例使架构红线断言失败。
- [x] 2.3 按 [RHA-01](specs/resource-host-assembly/spec.md)／[RCA-01](specs/resource-contract-api/spec.md) 装配统一私有业务监听与三域按方法／路径分域注册；验证不存在每模块独立地址、独立 Nacos 注册或第二监听，且装配通过不生成候选路由、不登记权限动作或放行证据。
- [x] 2.4 按 [RHA-03](specs/resource-host-assembly/spec.md) 与 D4 用两库独立连接／最小权限角色只读对齐 `cp_catalog` 4 表与 `cp_delivery` 5 表；验证跨库外键／JOIN／共享写账号／跨域事务反例被角色围栏与断言拒绝，7 张候选表不进基线、两份评审稿正文不改。
- [x] 2.5 按 [RHA-04](specs/resource-host-assembly/spec.md) 与 D12 建立持久命令去重、本域事务原子写状态／输入摘要／回执／最小审计意图与外部副作用在事务外的用例边界；验证同键同参读原回执、同键异参 `409002`、提交未知按原键查证不换键重做，且已知未决不被清除。
- [x] 2.6 按 [RHA-04](specs/resource-host-assembly/spec.md) 补重启扫描、租约与递增执行代次、旧执行者迟交回执的表驱动 `t.Run` 与 `go test -race ./...`；验证重启后仍是同一原操作、旧代次回执只作取证、不补记成功或干预后继操作。

## 3. 契约目录、公共线规与带码错误

- [x] 3.1 按 [RCA-01](specs/resource-contract-api/spec.md)／[RCA-08](specs/resource-contract-api/spec.md) 建立覆盖 40 项宿主操作（目录 14／发布 18／评测 8）与单一诊断入口的 `(method, path, 归属模块, 契约状态, 候选开关)` 目录；验证 26 项公开映射只作只读投影、29 项可核操作与 11 项候选标注齐全，且无旧 `/bindings` 别名或 Governance 三项 Dify 操作迁入。
- [x] 3.2 按 [RCA-02](specs/resource-contract-api/spec.md) 与 D12 统一 `code`/`message`/`data` 信封、每入口唯一 `X-Request-ID`、`Cache-Control: no-store`、`floor(code/1000)==HTTP` 与 401/405/304 例外；验证 `405` 无正文带 `Allow`、`304` 无正文、`data:null` 失败响应，且无纯文本 `http.Error` 或自造六位编号。
- [x] 3.3 按 [RHA-07](specs/resource-host-assembly/spec.md)／[RCA-02](specs/resource-contract-api/spec.md) 补 `internal/platform/specconst` 带码错误设施，收敛 `catalog.go` 的 `Code`／`errorText` 与 `internal/workflow-publication` 裸 `error`，传输层只做取码映射；验证表驱动用例覆盖裸错误上抛、跨层包装沿用原码、未登记编号收敛为已登记码、原因链不进响应正文，且无跨 module 导入其他服务 `specconst`、无第二套错误框架。
- [x] 3.4 按 [RCA-03](specs/resource-contract-api/spec.md) 实现宿主受众＋领域动作联合核验、可信身份上下文与委托头分流；验证客户端自报 `audience`／`tenant_id`、以 `X-Task-Delegation` 办工作流 `PUBLISH`、以 `X-Governance-Delegation` 办运行调用三类反例被拒，且不缓存正向许可、不以 OpenAPI 安全方案名推定受众。
- [x] 3.5 按 [RCA-04](specs/resource-contract-api/spec.md) 实现 `Idempotency-Key` 值域与规范化摘要、强 `If-Match`／`If-Governance-Revision`／`If-None-Match` 不互换、重复先验权与原键查证；验证同键同参原回执、同键异参 `409002`、陈旧修订 `412001`、窗口未知或已届满只作只读查证，不换键重发、不从失败响应推断未写入。
- [x] 3.6 按 [RCA-05](specs/resource-contract-api/spec.md) 实现严格 JSON 解码、载荷／分页分档、路径大小写／尾斜杠／`EscapedPath` 判定与未知路径 `404001`；验证重复键、超长报文、尾斜杠、重复编码与大小写变体四类反例拒绝且不产生版本、绑定、审批或发布操作。
- [x] 3.7 按 [RCA-06](specs/resource-contract-api/spec.md)／[RCA-07](specs/resource-contract-api/spec.md) 实现运行受众与管理目录隔离、诊断入口精确验权、依赖失败关闭与 `503001`–`503004`／`504001` 错误分级；验证权威不可用拒绝新准入、不以 `304`／空列表／Mock 回执兜底、不以 `active-bindings` 投影替代目录快照，且令牌／密钥引用／探测凭证不进日志或追踪属性。

## 4. 资源目录、版本与负责人边界

- [x] 4.1 按 [RCV-01](specs/resource-catalog-version/spec.md)／[RCV-02](specs/resource-catalog-version/spec.md) 实现登记原子创建资源／初稿／回执、`201` 的 `Location` 与续办初稿定位；验证仅登记不再读取或创建版本、不同键撞同一资源拒绝、同键重放原回执，且不以列表顺序、唯一可见项、`active_version_id` 或候选头猜版本。
- [x] 4.2 按 [RCV-03](specs/resource-catalog-version/spec.md) 实现封存强 `If-Match`、版本不可变、内容摘要与依赖精确锁定及适用登记审批引用；验证并发编辑／封存竞争下陈旧修订 `412001`、已封存不重封、封存结果未知先查原命令，且适用登记审批待定不进入预览或送审。
- [x] 4.3 按 [RCV-04](specs/resource-catalog-version/spec.md) 为九类资源实现核准技术引用、不可变包／提交／定义版本与摘要及适用宿主范围；验证 `latest`／可变标签、`WORKER` 登记、密钥原文或制品复制入库被拒，任务提交新 Commit 不重新发布 `CODE`、不改生效指针、不改源仓库。
- [x] 4.4 按 [RCV-05](specs/resource-catalog-version/spec.md) 与 §6 候选口径实现单值 `owner_ref` 兼容、集合视图自己的强 `If-Match`、治理修订与增删修订留痕；验证候选入口默认不注册、陈旧修订 `412001`、空集合或移除单值负责人无有效替代者被拒、异常缺位停止新审批，且集合关系不授予使用／审批／发布权限。
- [x] 4.5 按 [RCV-06](specs/resource-catalog-version/spec.md) 实现按授权、租户、环境与阻断过滤的管理目录与 `transfers` 转交；验证错租户／错环境／已撤权读取被拒且不泄露对象、回执与 `Location`，转交与集合变更分别验权留痕、互不代签。
- [x] 4.6 按 [RCV-07](specs/resource-catalog-version/spec.md) 实现关系与封存依赖按确切版本读回、不读草稿、不拼接新旧投影；验证依赖版本／摘要不符或跨读发现代次／门禁修订变化时重新读取，无法取得一致视图失败关闭。
- [x] 4.7 按 [RCV-08](specs/resource-catalog-version/spec.md) 与 §6.1 R-S1 实现未改不写、只改一侧只写该侧与只处理变更项；验证未改直接退出、未改普通保存、改后恢复原值再普通保存三种操作零编辑写请求，另改动一侧作对照时只向该侧写一次，且基线不明先查证、不以版本相同判定无需发布。
- [x] 4.8 按 [RCV-02](specs/resource-catalog-version/spec.md)／[RCA-08](specs/resource-contract-api/spec.md) 把 `X-Initial-Version-ID`、`PATCH /owners` 与资源相关送审项登记为候选隔离装配点；验证候选注册尝试被忽略、无头走 49→51／有头直读 51 的常量与断言互不串用，且台账不写成已联签。

## 5. 运行目录、快照验权与实际调用准入

- [x] 5.1 按 [RRA-01](specs/resource-runtime-admission/spec.md) 实现 `/catalog` 独立运行受众与 `HARNESS`／`WORKFLOW` 目标引擎、`DIFY` 旧兼容范围隔离；验证管理／任务委托受众被拒、引擎不互为别名、不共享 ETag、错泳道不回退默认目标。
- [x] 5.2 按 [RRA-02](specs/resource-runtime-admission/spec.md) 实现条件读先重验身份、授权、依赖、绑定及阻断再比同一范围强 ETag；验证撤项返回 `200` 完整新快照而非 `304`、目录权限撤回拒绝、权威不可用返回已登记依赖错误，且客户端必须替换旧快照。
- [x] 5.3 按 [RRA-03](specs/resource-runtime-admission/spec.md) 实现目录项确切绑定引用与锁定消费依赖集合、发布权威同一选路快照标识；验证代次／门禁修订变化跨读时重读同一权威视图，无法取得一致视图失败关闭，`resource.reference` 不替代环境内当前消费资格。
- [x] 5.4 按 [RRA-04](specs/resource-runtime-admission/spec.md) 实现 `tool_keys` 锁定范围与实际调用逐次验权（版本、原始工具名、Schema、参数映射唯一解析、主体/对象/作用域/绑定/阻断）；验证未授权工具、对象越界、参数不唯一、目录过滤或共享 App Key 绕过均在业务处理前被拒，且不缓存正向许可。
- [x] 5.5 按 [RRA-05](specs/resource-runtime-admission/spec.md) 实现技术端点、制品字节、流程定义与源对象事实的只读核对及直连门禁；验证宿主不代理包字节／模型推理／知识访问，源端只认员工身份时改受管入口，仍无法证明则不开放并登记阻塞。
- [x] 5.6 按 [RRA-06](specs/resource-runtime-admission/spec.md) 实现停用／封禁／撤权优先与逐次核权；验证阻断后旧目录、旧解析结果、旧凭据与重试／恢复均被拒，不静默切至新版本或别的泳道，旧锁定任务仅在旧版本仍获准、依赖可用且入口可解析该代次时继续。
- [x] 5.7 按 [RRA-07](specs/resource-runtime-admission/spec.md) 与 D14 补授权不可核验失败关闭、四级证据标注与脱敏日志断言，并登记旧凭据直达的 §6 用例为验收线阻塞；验证报告不以管理 API 读回、候选探测或模拟回执冒充入口实证，且技术 Trace 与业务审计分开、认证凭据与敏感原文不进日志或追踪属性。

## 6. 发布受理、目标读回与生效门禁

- [x] 6.1 按 [RDP-01](specs/resource-delivery-publication/spec.md)／[RDP-02](specs/resource-delivery-publication/spec.md) 实现绑定／不可变绑定版本、只读预览、首次送审校验预览摘要与代次并封存适用绑定草稿；验证三类标识（资源版本／绑定版本／发布代次）不混用、预览零副作用、预览过期重算并确认、批准绑定唯一原操作，且同键重放先查原结果、不另建绑定封存命令。
- [x] 6.2 按 [RDP-03](specs/resource-delivery-publication/spec.md) 实现 77／77A 授权读回、批准消费绑定与 `AUTHORIZING → QUEUED` 持久受理；验证消费未知 `504 / 504001` 不下发、重启后仍是同一原操作、批准失效或计划实质变化重新核验并重新送审，且 `202` 的 `Location` 只指权威操作查询。
- [x] 6.3 按 [RDP-04](specs/resource-delivery-publication/spec.md) 实现后台扫描、租约与递增执行代次、逐目标意图持久化与稳定目标键、原键恢复；验证批准后与目标写入后但本地回执前两类崩溃注入下不重复消费／下发，明确未应用且仍获准才补发，目标无按键去重或条件写能力时保持人工对账。
- [x] 6.4 按 [RDP-05](specs/resource-delivery-publication/spec.md) 与 §6.1 R-S3 实现分目标期望摘要／实际读回、仅写入型目标存写回执、只读目标零写入；验证读回一致、错版、结果未知三种分支中仅一致可推进，且以目标侧调用轨迹证明无创建副本／配置写入／写回执，不以缺少写回执替代实际读回。
- [x] 6.5 按 [RDP-06](specs/resource-delivery-publication/spec.md) 实现候选隔离准备、隔离探测身份、灰度限定作用域与一次条件提交生效指针；验证候选写入后默认流量仍走旧生效绑定、错泳道拒绝、探测回执到达前停用或推进代次使迟到回执不切指针，且物理目标写权未经查证不转让。
- [x] 6.6 按 [RDP-07](specs/resource-delivery-publication/spec.md) 实现候选／指针／普通入口三类证据分组、必需入口覆盖规则与 `SUCCEEDED` 门槛；验证部分确认、超时、成功裁决前新增阻断均保持 `RECONCILING` 或拒绝，指针回执不冒充入口回执，`activation_evidence` 只作候选分组、不新增正式公开状态枚举。
- [x] 6.7 按 [RDP-10](specs/resource-delivery-publication/spec.md) 实现工作流 `PUBLISH` 交接、`checkWorkflowPublicationAuthority` 的 `LIFECYCLE`／`ADMISSION_OUTCOME` 权威读回与准入 `OPEN`／`CLOSED`；验证交接未知按原下游键查证不增路由、严格 `ABSENT` 才同键同参重交，多目标任一未许可不部分生效，本域 `202` 不写成发布域受理。
- [x] 6.8 按 [RDP-04](specs/resource-delivery-publication/spec.md)／[RDP-07](specs/resource-delivery-publication/spec.md) 补多目标故障、停用竞态、迟到回执、后继操作接管与自动查证预算耗尽的用例并跑 `go test -race ./...`；验证旧操作不补记成功、不切指针、不清理后继目标，未排除的副作用保持 `RECONCILING`，预算耗尽告警转人工且不新建操作。

## 7. AI 评测、阻断恢复与漂移处置

- [x] 7.1 按 [REE-01](specs/resource-evaluation-evidence/spec.md)／[REE-02](specs/resource-evaluation-evidence/spec.md) 实现数据集／策略确切版本（`Location` 必含 `version_id`）、运行锁定候选／依赖／数据集／策略版本与隔离 Job 独立身份；验证缺 `version_id` 或指向 `latest` 被拒、锁定条件不匹配不复用其他运行结果、样本回执缺原 run／attempt 绑定不计入计算。
- [x] 7.2 按 [REE-03](specs/resource-evaluation-evidence/spec.md)／[REE-04](specs/resource-evaluation-evidence/spec.md) 实现真实样本计算、不可变证据与发布域证据端口核对；验证样本不完整／错版／过期／`UNKNOWN` 不放行，重复同参报送不新增第二份证据或版本，`PASS` 但审批／读回／入口确认不全时不激活不写 `SUCCEEDED`。
- [x] 7.3 按 [REE-05](specs/resource-evaluation-evidence/spec.md)／[REE-06](specs/resource-evaluation-evidence/spec.md) 把 8 项评测私有候选、9 项待补机器稿、评测附件 1–128 幂等键差异登记为候选默认关闭或台账差异；验证策略未要求的计划不因评测候选关闭而阻塞、评测不改写资源版本／绑定版本／生效指针，且候选注册尝试被忽略、证据等级误标被判不符。
- [x] 7.4 按 [RDP-08](specs/resource-delivery-publication/spec.md) 实现阻断独立登记、原子推进发布代次与阻断修订、激活／恢复串行裁决与逐入口实际拒绝回执；验证先激活后阻断与先阻断后激活两类竞态、每项阻断独立记录、封禁／员工撤权只能由原权威解除，且 `200` 登记不写成所有入口已拒绝。
- [x] 7.5 按 [RDP-09](specs/resource-delivery-publication/spec.md) 与 §6 候选口径实现恢复门禁先安装确认再解除、获准受控探测、回滚新计划新操作与技术漂移隔离；验证门禁重启丢失／超时／新封禁／迟到回执时普通流量继续拒绝，回滚不顺带解封或复用失效批准，漂移不改治理摘要、首期不自动物理删除。
- [x] 7.6 按 [RDP-09](specs/resource-delivery-publication/spec.md)／[RRA-06](specs/resource-runtime-admission/spec.md) 补 §4.5 图与 §7 验收判据的设计侧用例（解除最后一条阻断、直连旧凭据、灰度漂移回滚、旧代次拒绝）；验证每项用例在台账标注状态／差异／责任域与证据等级，静态核对不写成联签、真实联验或放行证据。
- [x] 7.7 按 [RCV-08](specs/resource-catalog-version/spec.md) 与 §6.1 R-S2 实现「封存未知不进入预览」的同页办理边界；验证封存应答未知或资源域已封存但客户端未收妥时 69／70／发布触发均为零，按原命令查证且确证同一版本已封存、目标与证据齐备、当前有权后才可继续 69，69 成功也不自动送审。

## 8. 质量门禁、隔离联调与门禁移交

- [x] 8.1 按 [RHA-07](specs/resource-host-assembly/spec.md) 与 D14 跑通 `gofmt`、静态检查脚本、`go test ./... -count=1`、`go vet ./...`、`go test -race ./...`、`openspec validate dashu-resource-dev --strict`；验证六项输出齐全、行宽／函数长度／注释比例／具名常量／表驱动断言达标，并把缺失外部夹具与 arm64 原生同条件复测精确登记为阻塞。
- [x] 8.2 按 [RHA-08](specs/resource-host-assembly/spec.md) 与 04 §3.1 提供可重复联调入口：自动隔离环境、用正式管理接口注册并回读数据、补齐前置流程等待真实回执、覆盖正常／无权／撤权／过期／重复／失败边界、复测与收尾；验证报告按「模拟／真实组件集成／隔离端到端／正式验收」四级标注且密钥明文不进入文档、代码、日志或测试报告。
- [x] 8.3 对照 `RS1`–`RS8`、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 的待决送审单与技术方案 §6 逐类五列／§6.1 R-S1–R-S3 做设计侧判据核对，输出逐项状态／差异／责任域；验证台账仍为 `GATE_PENDING`、无条目被提级或勾选，静态核对不写成联签或放行证据。
- [x] 8.4 按 [RHA-05](specs/resource-host-assembly/spec.md)／[RHA-06](specs/resource-host-assembly/spec.md)／[RHA-08](specs/resource-host-assembly/spec.md) 复核六类冲突与 `GATE_PENDING` 台账、`schema.sql` 命名裁决与带码错误裁决落实、候选开关默认关闭、装配通过不等于放行、正式文档与 `openspec/specs/` 主规格无改写；验证 `openspec status --change "dashu-resource-dev"` 显示全部制品完成、`openspec validate dashu-resource-dev --strict` 通过，且无 `GATE_PENDING` 被解除或归档前置放行声明。

## Workflow follow-up

- 评审通过后按 `/opsx:apply dashu-resource-dev` 实施；实施中范围变化先更新 OpenSpec 制品。
- 合并前给出变更 ID、规格链接、`openspec validate dashu-resource-dev --strict` 输出与测试证据；工具不可用记阻塞，不手工替代。
- 完成后按 `/opsx:archive dashu-resource-dev` 归档并核验归档结果；归档不解除门禁，6 个增量规格不并入 `openspec/specs/`，不宣称联签、真实联验或生产放行。
