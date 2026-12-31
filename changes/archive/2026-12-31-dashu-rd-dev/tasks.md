# Tasks

> 范围与门禁：按[提案](proposal.md)、[设计](design.md) 与 6 个能力增量规格完成 `dashu-rd` 全宿主开发；每完成一组须运行该组对应 Go 测试与 `openspec validate dashu-rd-dev --strict`；候选默认关闭、`GATE_PENDING` 台账不因代码交付提级，静态校验、隔离测试与严格校验不作责任域联签、契约冻结、真实联验或生产放行证据；未通过、未测试或阻塞的适用项不得勾选完成。

## 1. 静态基线、冲突台账与可复验入口

- [x] 1.1 按 [RDHA-09](specs/rd-host-assembly/spec.md) 与 D10 建立六类冲突台账（归属／方案候选状态／目录口径／协议待联签／门禁／历史证据），逐条写登记内容、默认阻断、责任域与所需证据，单列 `schema.sql` 唯一入口与 02 §1 旧口径差异；验证仓内可检索到 6 类条目且正式方案、API 分册／附件、机器稿、约束规范与 `openspec/specs/` 主规格无静默改写 diff。
- [x] 1.2 按 [RDHA-07](specs/rd-host-assembly/spec.md) 建立 `GATE_PENDING` 与候选开关清单（3 项验收提交目录缺项、15 项逐接口线规、2 项跨域交接标识映射、机器稿 `UNSIGNED`／10 条 `x-review-gaps`、`startIndexRun` 兼容记录、群聊/企业集成/外源项目与 29 入口、`RC-G1`–`G5`、`RDDB-Q1`–`Q5`／`G1`–`G3`、`P0-12`／`P1-12`／`REL-*`）；验证默认关闭断言通过且无候选路由注册、无条目被提级。
- [x] 1.3 记录开发线基线：运行 `openspec validate dashu-rd-dev --strict`、`go test ./... -count=1`、`go vet ./...`，把输出、本机 Go 版本、仓内仅 2 份 SQL 且无 Go 代码的现状、跳过用例与缺失夹具写入证据文件；验证三项结果齐全、阻塞项单列，不以 `t.Skip` 当作通过。
- [x] 1.4 按 [RDHA-08](specs/rd-host-assembly/spec.md) 提供行宽 ≤120、函数 ≤80 行、简体中文有效注释 ≥30%、`gofmt`、具名常量、表驱动 `t.Run`、禁用 `gomonkey` 与裸错误上抛的静态检查脚本；验证脚本在故意注入的反例上非零退出、在基线代码上通过。

## 2. 组合根、分层归位与两库角色

- [x] 2.1 按 [RDHA-01](specs/rd-host-assembly/spec.md)／[RDHA-02](specs/rd-host-assembly/spec.md) 与 D2 建立 `go.mod`（`dashu-rd`）、`cmd/rd-api` 的 `Load()`／`Validate()`／`assemble()` 单一组合根、统一私有 HTTP 监听与 transport/application/domain/infrastructure 单向端口；验证缺环境、两库 DSN 角色围栏、TLS/CA、受众或秘密引用时带已登记错误码与描述拒绝启动，且不回落内存 fixture 或静态开发身份。
- [x] 2.2 按 [RDHA-02](specs/rd-host-assembly/spec.md) 补架构红线测试：项目域导入研发域仓储、研发域传输层调用自身 HTTP、DB 驱动进领域、为模块配置环回地址或独立 Nacos 注册、演示适配器进生产装配五类反例使断言按预期失败；验证组内应用端口交接执行同等验权、幂等与条件写。
- [x] 2.3 按 [RDHA-04](specs/rd-host-assembly/spec.md)／D4 接通 `project_management` 与 `rd_collaboration` 两库独立连接、最小权限角色围栏与本地事务，并把 `database/<库名>/schema.sql` 作为唯一只读夹具；验证无跨库外键、JOIN、共享写账号或跨领域事务，无 `<库名>.sql` 别名、`candidate/*.sql` 或第二套基线，两份评审稿无改写。
- [x] 2.4 按 [RDHA-06](specs/rd-host-assembly/spec.md)／D9 补齐 `internal/platform/specconst`（登记码表、可安全展示描述、`CodeOf`／`StatusOf`／`Wrap`／`Fail` 等价能力、`Unwrap()` 原因链），把各层裸 `error` 与散落码字面量收敛为带码错误；验证表驱动 `t.Run` 覆盖跨层包装沿用原码、未知编号收敛为已登记码、原因链不进响应正文，且无跨 module 导入其他服务 `specconst`、无第二套错误框架。
- [x] 2.5 按 [RDHA-03](specs/rd-host-assembly/spec.md) 实现两域独立启用、鉴权与就绪判定；验证研发启用以项目启用为前置、研发停用不返回伪空追溯、项目域停用则研发不得新受理或派发，且宿主故障不传播到普通办公、工作流与获准成果访问链路。

## 3. 宿主契约目录与公共线规

- [x] 3.1 按 [RDCA-01](specs/rd-contract-api/spec.md) 与 D3 建立 12 项 `(method, path, 归属域, 契约状态, 候选开关)` 目录（项目空间 8 项、研发协作域 4 项）；验证同方法路径唯一绑定业务域、候选与 3 项目录缺项只登记不注册，且不新增公开路由或正式操作。
- [x] 3.2 按 [RDCA-02](specs/rd-contract-api/spec.md)／[RDHA-06](specs/rd-host-assembly/spec.md) 统一 `code`/`message`/`data` 信封、异常「已登记六位码＋可安全展示描述」与 `floor(code/1000)==HTTP`；验证 `503002` 不写成 `403001`、405 无正文且带 `Allow`／`X-Request-ID`／`Cache-Control: no-store`，无自行编号或纯文本 `http.Error`。
- [x] 3.3 按 [RDCA-03](specs/rd-contract-api/spec.md) 实现 mTLS 服务身份与宿主/领域动作短期受众、`X-Request-ID` 与 `Cache-Control: no-store`、W3C `traceparent`／`tracestate` 重建与 Bearer 401 的 `WWW-Authenticate`；验证自报 `tenant_id`／`environment_ref`、伪造请求号与其他服务受众四类反例被拒，追踪元数据不参与授权或幂等判定。
- [x] 3.4 按 [RDCA-04](specs/rd-contract-api/spec.md) 实现 `Idempotency-Key` 1–128 ASCII 键域、规范化摘要、重复先验权、同键同参原回执、同键异参 `409002`、单个强 `If-Match`／`ETag` 与 `412001`、原键查证；验证提交结果未知不换键重做、不伪造成功，且表驱动用例断言拒绝后的状态与副作用。
- [x] 3.5 按 [RDCA-05](specs/rd-contract-api/spec.md) 实现严格 JSON 解码（未知字段、重复键、非规范 `id`／`digest`／`positive_int`、可空字段误传）、64 KiB／`short`／`text`／`limit` 1–100 分档、绑定主体与范围的稳定游标逐页验权、路径大小写/尾斜杠/`EscapedPath` 判定与未知路径 `404001`；验证四类路径变体与超长报文反例均拒绝且不触发业务写入。
- [x] 3.6 按 [RDCA-06](specs/rd-contract-api/spec.md) 实现公开 V1.0.10 固定 Schema 只读投影；验证私有扩展查询字段不进入公开入口、无法安全完整投影时返回已有状态冲突或依赖错误、不制造 `Ref` 或空证据，且公开方法、路径、字段与操作标识无改写。
- [x] 3.7 按 [RDCA-07](specs/rd-contract-api/spec.md) 实现「未启用／已启用但依赖不可用／明确拒绝／授权后真实空结果」四分与已登记码分级；验证依赖不可用返回对应 `503`／`504` 失败关闭、不回落旧授权或空列表，真实空结果仍返回成功空 `items` 与 `next_cursor:null`。

## 4. 项目域权威与协作机制

- [x] 4.1 按 [RDPS-01](specs/rd-project-space/spec.md) 实现建档同事务写入项目聚合、唯一 `OWNER`、修订与 `ACTIVE`，`201` 的 `Location` 与 `project_id, revision, my_role`；验证项目名不作幂等键、无任务/送审/派发副作用、丢响应按原键恢复同一 `project_id`。
- [x] 4.2 按 [RDPS-02](specs/rd-project-space/spec.md) 实现 `OWNER`／`ADMIN`／`MEMBER` 名册、原子移交、逐项回执、移除与失效接管；验证 `ADMIN` 提权、直接移除或降级唯一 `OWNER`、跨租户员工与移除后重放四类反例，且待办转待分派、在途委托在下一受控操作前暂停。
- [x] 4.3 按 [RDPS-03](specs/rd-project-space/spec.md) 实现 SERVICE/CODE 关系创建、条件 PATCH/DELETE、主责唯一与解绑；验证第二个 `PRIMARY` 返回 `409001`、旧标签 `412001`、仅改关系不删资源或历史、回读重新验权且关系不授予源 ACL 或环境权限。
- [x] 4.4 按 [RDPS-04](specs/rd-project-space/spec.md) 实现需求建档、首版不可变版本与验收标准摘要、`201` 四字段与强 `ETag`；验证请求不接收负责人、不返回 `task_id`、缺主责服务仍可建普通需求但不发起研发分析，且只引用本项目获准资源。
- [x] 4.5 按 [RDPS-05](specs/rd-project-space/spec.md) 与附件 §3.8.1 实现首次分派三字段、UUID v4 `assignment_id`、强 `If-Match`、独立幂等键与原回执查证；验证双人并发抢派只一次成功、同键异参 `409002`、旧标签 `412001`、丢响应按 `assignment_id` 查证再读详情，且窗口未知标「待核对」不自动重放。
- [x] 4.6 按 [RDPS-06](specs/rd-project-space/spec.md) 与 [RDHA-05](specs/rd-host-assembly/spec.md) 实现归档/恢复/新受理以同一项目修订串行裁决、持久归档意图先拦新受理并查证在途意图；验证并发只有一项成功、归档后新写入被拒、恢复不重启旧任务，且 `go test -race ./...` 覆盖并发裁决。
- [x] 4.7 按 [RDPS-07](specs/rd-project-space/spec.md) 实现详情、搜索、列表摘要、计数、通知、导出与模型上下文的逐项过滤；验证外部评审人越界读取被 `404001`／`403001` 拒绝、不可安全分割时整段拒绝、未知权限失败关闭，且不泄露无权项数量、摘要或异常原因。

## 5. 需求业务阶段与验收闭环

- [x] 5.1 按 [RDRL-01](specs/rd-requirement-lifecycle/spec.md) 实现七态业务阶段条件写与业务/执行状态分离；验证任务成功但人工未验收不关闭、负责人失效转 `UNASSIGNED` 且暂停旧委托、流程结束或远端分支确认不自动推进阶段。
- [x] 5.2 按 [RDRL-02](specs/rd-requirement-lifecycle/spec.md) 实现换版生成新 `requirement_version_id`／`version_seq`、旧批准失效与旧版本/轮次/代次迟到回执只留历史；验证历史版本不可覆盖、主任务 ID 不变、换版后旧回执不推进当前阶段。
- [x] 5.3 按 [RDRL-03](specs/rd-requirement-lifecycle/spec.md) 实现暂停/取消/重开/新受理的持久意图与修订门禁；验证外部结果未知显示「待核对」并冻结受影响动作、通知迟到不恢复旧请求、重开重新确认负责人与批准且不复活已终态任务。
- [x] 5.4 按 [RDRL-04](specs/rd-requirement-lifecycle/spec.md) 与附件 §3.9 实现验收提交（仅 `submission_id`／`reason`、独立幂等键、强 `If-Match`）、当前证据归集、审批受理引用与 `getAcceptanceInputs` 不可变输入；验证受理不等于通过、`504001` 按原 ID 查证不换键重提、普通需求不调用研发域或要求 Git 证据、且无本地审批权威。
- [x] 5.5 按 [RDRL-05](specs/rd-requirement-lifecycle/spec.md) 实现具名决定与当前版本/标准摘要/轮次/候选证据匹配的关闭条件及退回；验证执行者不得代签、证据失效回 `IN_PROGRESS`、实质变更回 `READY` 重审、仅暂时读不到权威保持「待核对」并禁止关闭。
- [x] 5.6 按 [RDRL-06](specs/rd-requirement-lifecycle/spec.md) 实现办公流程与研发门禁分流、责任评审范围与批准只解阻；验证普通需求运行工作流不查询研发规格或追溯、缺主责服务/仓库/基准不得发起研发、`SEQ-11` 入口未联签时不借 06/07/26/29 代办且批准不自动派发。
- [x] 5.7 按 [RDRL-07](specs/rd-requirement-lifecycle/spec.md) 实现固定主任务与多轮交付引用；验证同轮重试按原操作与同一远端 ref 对账不换分支、新轮次显式确认且不逃避旧未决推送、旧证据只读追溯，且本域不保存 `delivery_relation` 或执行状态。

## 6. 研发域规格绑定与获准范围

- [x] 6.1 按 [RDSB-01](specs/rd-spec-binding/spec.md) 实现创建绑定前的当前需求版本／项目修订／原主线／资源关系核验与每个 `Ref` 在线读回；验证旧版本或错主线、Ref 不可读回、`repository_id` 与 CODE 登记映射不符四类反例，且不按最新时间或规格名称推断当前对象。
- [x] 6.2 按 [RDSB-02](specs/rd-spec-binding/spec.md) 实现规范化字段、路径排序去重与 `Ref` 的 `binding_digest`、同需求版本与原主线唯一且至多一个 `ACTIVE`；验证同摘要重复提交返回原 `binding_id`、第二个不同摘要绑定被拒或按换版处理，且 `go test -race ./...` 覆盖并发创建。
- [x] 6.3 按 [RDSB-03](specs/rd-spec-binding/spec.md)／[RDHA-05](specs/rd-host-assembly/spec.md) 实现换版、基准、路径或规格变更的新绑定与旧绑定同事务转 `SUPERSEDED`；验证旧绑定不恢复、旧批准与旧绑定不能用于当前受理/批准/写仓，且并发换版只有与当前修订一致者提交。
- [x] 6.4 按 [RDSB-04](specs/rd-spec-binding/spec.md) 实现按 `requirement_id`＋`binding_id` 精确读取与每次重新验权；验证猜测式定位被拒、不存在或不可见 `404001`、获准历史读取标注不可放行，且不泄露无权字段。
- [x] 6.5 按 [RDSB-05](specs/rd-spec-binding/spec.md) 落实创建不批准、不派发、不写任务/审批状态、不签执行凭据；验证 `201` 后任务数、轮次、批准数与凭据均不变，且研发域不提供派发或送审动作。
- [x] 6.6 按 [RDSB-06](specs/rd-spec-binding/spec.md) 实现 `project_code` 引用态、允许范围与关系修订的逐仓逐证据验权；验证解绑或修订变化后旧 `relation_ref` 被拒并暂停在途动作、即使个人仍有 Git 权限也不沿用旧委托，且拒绝跨域直写或跨库外键。

## 7. 研发域追溯、完备性与按需理解

- [x] 7.1 按 [RDTR-01](specs/rd-traceability/spec.md) 实现获准权威服务按事件类型登记追溯与 `source_event_id` 去重；验证同源同内容返回原关系、同源异参 `409002`、未知写按原请求重放，且不写任务/审批状态、不新增交付事实副本。
- [x] 7.2 按 [RDTR-02](specs/rd-traceability/spec.md) 实现八类关系、证据类条件必填 `evidence_ref`、交付类 `delivery_round`、执行类 `attempt_id` 与 `occurred_at` 不参与排序裁决；验证缺证/缺轮次被 `400002`／`400003` 拒绝、历史迟到事件只入历史不覆盖新事实。
- [x] 7.3 按 [RDTR-03](specs/rd-traceability/spec.md) 实现交付 Commit/检查引用按仓库、确切 ref 与完整对象 ID 核对；验证分支名替代被拒、检查未知展示缺项、不读独立 CI、不凭摘要或 HTTP 受理认定检查通过。
- [x] 7.4 按 [RDTR-04](specs/rd-traceability/spec.md) 实现 `getTraceability` 当前对象判定、显式历史验权与证据坐标附挂；验证歧义 `409001`、不按最新时间挑对象、无权证据无法安全分割时整段拒绝，且不泄露无权项数量或摘要。
- [x] 7.5 按 [RDTR-05](specs/rd-traceability/spec.md) 实现 `NOT_READY`／`INCOMPLETE`／`COMPLETE` 与 `missing_kinds`；验证权威不可用返回对应 `503` 不伪造缺项或 `COMPLETE`、缺项已确认不自动重跑或写仓，且 `COMPLETE` 不写成审批通过或验收关闭。
- [x] 7.6 按 [RDTR-06](specs/rd-traceability/spec.md) 实现公开固定 Schema 投影与 `PR`→`REVIEW`／`CHECK` 测试类→`TEST` 映射；验证非测试类检查不冒充 `TEST`、任务与审批关系只投影 ID 列表、公开数组各至多 100 且超限不宣称全集或用于验收放行。
- [x] 7.7 按 [RDTR-07](specs/rd-traceability/spec.md)／D7 实现 `analysis_evidence_ref` 的必要引用登记与 `MODIFY`／`REGRESSION`／`UNCONFIRMED` 分类；验证权限不足/解析失败/影响未知标 `UNCONFIRMED` 并绑定确切 `commit/path/profile`，且无集中源码/索引数据库、向量索引库、`index_run`／`index_generation` 中心表、`startIndexRun` 协调或独立 CI 运行记录。

## 8. 质量门禁、隔离联调与门禁移交

- [x] 8.1 按 [RDHA-08](specs/rd-host-assembly/spec.md) 与 D12 跑通 `gofmt`、静态检查脚本、`go test ./... -count=1`、`go vet ./...`、`go test -race ./...`、`openspec validate dashu-rd-dev --strict`；验证六项输出齐全、行宽/函数长度/注释比例/具名常量/表驱动断言达标，并把两库正式角色、真实环境夹具与同条件复测精确登记为阻塞。
- [x] 8.2 按 [RDHA-08](specs/rd-host-assembly/spec.md) 与 [04 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) 提供可重复联调入口：自动隔离环境、用正式管理接口注册并回读数据、补齐前置流程等待真实回执、覆盖正常/无权/撤权/过期/重复/失败边界、复测与收尾；验证报告按「模拟／真实组件集成／隔离端到端／正式验收」四级标注，且密钥明文与敏感正文不进入文档、代码、日志或测试报告。
- [x] 8.3 对照 `P0-12`、[全产品验收清单 §12.1](<../../../dashu-document/06-补充资料/01-专项与评审/大树全产品测试验收清单 V1.0.md>)、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 的待决契约送审签认单与[主分册 §4](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树研发协作服务 API 接口详细设计-正式版-V1.0.md>) 做设计侧判据核对，输出逐项状态/差异/责任域；验证台账仍为 `GATE_PENDING`、无条目被提级或勾选，静态核对不写成联签或放行证据。
- [x] 8.4 按 [RDHA-05](specs/rd-host-assembly/spec.md)／[RDHA-07](specs/rd-host-assembly/spec.md)／[RDHA-09](specs/rd-host-assembly/spec.md) 复核六类冲突与 `GATE_PENDING` 台账、两库独立归属与 `schema.sql` 唯一命名、内部 `error` 带码裁决、候选默认关闭、正式文档与 `openspec/specs/` 主规格无改写；验证 `openspec status --change "dashu-rd-dev"` 显示全部制品完成、`openspec validate dashu-rd-dev --strict` 通过，且无 `GATE_PENDING` 被解除或归档前置放行声明。

## Workflow follow-up

- 评审通过后按 `/opsx:apply dashu-rd-dev` 实施；实施中范围变化先更新 OpenSpec 制品。
- 合并前给出变更 ID、规格链接、`openspec validate dashu-rd-dev --strict` 输出与测试证据；工具不可用记阻塞，不手工替代。
- 完成后按 `/opsx:archive dashu-rd-dev` 归档并核验归档结果；归档不解除门禁，6 个增量规格不并入 `openspec/specs/`，不宣称联签、真实联验或生产放行。
