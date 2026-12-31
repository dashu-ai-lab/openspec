# Tasks

> 范围与门禁：按[提案](proposal.md)、[设计](design.md) 与 6 个能力增量规格完成 `dashu-workflow-engine` 全宿主开发；每完成一组须运行该组对应 Go 测试与 `openspec validate dashu-workflow-engine-dev --strict`；候选默认关闭、`GATE_PENDING` 台账不因代码交付提级，静态校验、隔离测试与严格校验不作责任域联签、契约冻结、真实联验或生产放行证据；未通过、未测试或阻塞的适用项不得勾选完成。

## 1. 静态基线、冲突台账与可复验入口

- [x] 1.1 按 [WEHA-07](specs/workflow-engine-host-assembly/spec.md) 与 D10 建立六类冲突台账（归属／方案候选状态／目录口径／协议待联签／门禁／历史证据），逐条写登记内容、默认阻断、责任域与所需证据，单列 `<库名>.sql` 与 `database/<库名>/schema.sql` 四层分工、`dashu-ai/workflow-engine` 旧模块名（早期任务条目亦作 `dashu-ai-workflow-engine`）、`migrations/` 旧路径与 Dify/Graphon 差异；验证仓内可检索到 6 类条目且正式方案、API 分册／附件、机器稿、约束规范与 `openspec/specs/` 主规格无静默改写 diff。
- [x] 1.2 按 [WEHA-05](specs/workflow-engine-host-assembly/spec.md) 与 D3/D13 建立 `GATE_PENDING` 与候选开关清单（§2.10–2.12、§2A、`W1-J01`、§4.8／4.9A–4.9C、Graphon、`408002/408003`、两张候选围栏表、W3 三项与 26 条未测试 Case）；验证表驱动 `t.Run` 默认关闭断言通过且无候选路由注册、无条目被提级。
- [x] 1.3 记录开发线基线：运行 `openspec validate dashu-workflow-engine-dev --strict`、`go test ./... -count=1`、`go vet ./...`、`go test -race ./...`，把输出、本机 Go 版本、跳过用例与缺失夹具写入 `docs/evidence-baseline.md`；验证四项结果齐全、阻塞项单列且不以 `t.Skip` 当作通过。
- [x] 1.4 按 [WEHA-06](specs/workflow-engine-host-assembly/spec.md) 与 D12 提供行宽 ≤120、函数 ≤80 行、简体中文有效注释 ≥30%、`gofmt`、具名常量、表驱动 `t.Run`、禁用 `gomonkey` 的静态检查脚本；验证脚本在故意注入的反例上非零退出、在基线代码上通过。
- [x] 1.5 建立 `docs/fixture-blockers.md` 与 `docs/gate-pending.md`，登记真实组件夹具、arm64 原生同条件复测、责任域联签、生产放行及 `P1-10-18` 双实例用例为阻塞／`GATE_PENDING`；验证每条含责任域与所需证据且无「已通过／已启用」表述。
- [x] 1.6 建立九项契约目录核对与 `openapi.workflow-engine.target.v1.yaml` 字段比对入口；验证恰好 9 个 `(method, path, operationId)` 与正式版一致，且基础 10 项／目标 11 项机器稿不被当发布清单。

## 2. 组合根、分层归位与两库口径

- [x] 2.1 按 [WEHA-01](specs/workflow-engine-host-assembly/spec.md) 与 D2 建立 `cmd/workflow-engine` 的 `Load()`／`Validate()`／`assemble()` 单一组合根及 `DASHU_WORKFLOW_` 配置校验（监听、TLS、`RUNTIME_DSN`／`CHECKPOINT_DSN` 独立账号、租户／环境／工作作用域、游标与检查点密钥）；验证缺配置时带错误码与错误描述拒绝启动且不打开连接池或监听。
- [x] 2.2 按 [WEHA-02](specs/workflow-engine-host-assembly/spec.md) 与 D1 统一模块名为 `dashu-workflow-engine`、收敛仓根桥接文件，建立 transport → application → domain ← infrastructure 单向依赖与调用方定义的窄端口；验证分层断言在反向依赖、环回 HTTP 与旧模块名引用上失败。
- [x] 2.3 按 [WEHA-01](specs/workflow-engine-host-assembly/spec.md) 与 D13 实现 `--check-config`／`--check-assembly` 与 `/healthz`／`/readyz` 的只读预检；验证无权威工厂时拒绝启动，且静态检查／探针不被当作依赖就绪或放行证明。
- [x] 2.4 按 [WEHA-03](specs/workflow-engine-host-assembly/spec.md) 与 D14 把 `workflow_execution`／`workflow_checkpoint_objects` 接线分离为独立连接、最小权限角色与本地事务，只读对齐 `database/{workflow_execution,workflow_checkpoint_objects}/schema.sql`；验证跨库外键／JOIN、共享写账号与运行身份 DDL 均被静态断言拒绝。
- [x] 2.5 按 [WEHA-04](specs/workflow-engine-host-assembly/spec.md) 与 D5 建立小事务固定加锁顺序（尝试 → 决定 → 运行）、条件写围栏与写后主库确认；验证持锁调用网络、加锁顺序倒置与滞后副本读取在静态／单测断言中失败。
- [x] 2.6 补齐 `go.mod`、`.gitignore` 与仓根入口说明；验证 `go build ./...` 通过且迁移前 `dashu-ai/workflow-engine` 引用数为零、无遗留 `migrations/` 编号脚本被装配。现行模块仅依赖 Golang 标准库，不生成、也不伪造 `go.sum` 依赖锁文件。

## 3. 九项契约目录与公共线规

- [x] 3.1 按 [WECA-01](specs/workflow-engine-contract-api/spec.md) 与 D3 注册 §2.1–§2.9 九项路由并隔离候选；验证未知路由返回 `404001`，且 §2.10 查证、§2.11 批查、§2.12 `scope` 与内部对账入口无注册。
- [x] 3.2 按 [WECA-02](specs/workflow-engine-contract-api/spec.md) 与 D4 实现三字段信封、六位已登记错误码与错误描述、`floor(code/1000)==HTTP` 及异步 `failure_code` 登记；验证表驱动 `t.Run` 覆盖缺 `Idempotency-Key` 的 `400001`、不带描述的响应与 `200` 查询已失败运行。
- [x] 3.3 按 [WECA-03](specs/workflow-engine-contract-api/spec.md) 实现 `workloadBearer` 受众／动作校验、`X-Request-ID`、`Cache-Control: no-store`、`WWW-Authenticate`、`405 Allow` 与 `traceparent`／`tracestate` 重建；验证自报身份头与不合法追踪上下文的用例分别按已登记错误拒绝且不进入幂等摘要。
- [x] 3.4 按 [WECA-04](specs/workflow-engine-contract-api/spec.md) 与 D5 实现幂等键域、规范化摘要、Start 尝试唯一围栏与 `run_operation` 回执一次消费；验证同键同参返原回执、同键异参 `409002`、同尝试换键 `409001` 且不登记别名。
- [x] 3.5 按 [WECA-05](specs/workflow-engine-contract-api/spec.md) 实现 UUID／`sha256:` 摘要／RFC 3339／十进制纪元、`Ref` 1–128 字符、32 KiB 正文、分页默认 50／最大 100、游标 ≤384 与 `UNAVAILABLE` 占位边界；验证超长报文、显式空值与占位符误用均被拒绝且无宽松解码。
- [x] 3.6 按 [WECA-06](specs/workflow-engine-contract-api/spec.md) 实现运行详情一致性视图、事件 `event_seq` 升序与 `next_cursor`／`resume_cursor`、节点执行稳定分页及引用按读权裁剪；验证越过保留边界返回 `409001`、运行中状态更新不重新排页、无节点权整条隐藏。
- [x] 3.7 按 [WECA-07](specs/workflow-engine-contract-api/spec.md)、[WECA-08](specs/workflow-engine-contract-api/spec.md) 与 D4 实现依赖失败关闭、错误分级、`202`＋`Location`、取消 `200 NOOP` 与仅安全 `WAITING` 恢复；验证身份权威超时返回 `503002`、能力目录权威未知不返假空页、受理响应丢失按原键重放取回同一 `operation_id`。

## 4. 执行图、类型化节点与调度

- [x] 4.1 按 [WEGS-01](specs/execution-graph-scheduling/spec.md) 与 D6 实现确切封存版本／用途／双摘要核对与内部编译计划派生；验证摘要不符、以最新版补缺与草稿直接执行被拒，计划可从原封存内容重建且不对外发布。
- [x] 4.2 按 [WEGS-02](specs/execution-graph-scheduling/spec.md) 实现唯一执行模型的受理／编译、初始化／调度、解析／执行、提交／恢复四步；验证单节点 DEBUG 仍走完整封存校验、串行只是并发上限为 1 且未激活路径不产出伪空值。
- [x] 4.3 按 [WEGS-03](specs/execution-graph-scheduling/spec.md) 实现按 `(type, node_version, contract_digest)` 装配的能力目录与 `registry_revision`；验证首期仅 `start`／`end`／`assign`／`if_else` 为 `AVAILABLE`、`mcp_tool` 为 `DISABLED`、修订不一致返回 `409001`，且不注册独立 `join` 处理器。
- [x] 4.4 按 [WEGS-04](specs/execution-graph-scheduling/spec.md) 实现 `literal`／`var`／`object` 解析、子图与迭代作用域及并行分支输出隔离；验证缺失／`null`／空数组不隐式转换、兄弟分支越界读取被拒、大文本以受保护引用承载且不进事件日志。
- [x] 4.5 按 [WEGS-05](specs/execution-graph-scheduling/spec.md) 与 D6 实现按运行／节点／作用域／尝试的独立提交与就绪集推导，省掉队列权威、变量池权威与逐边状态镜像；验证派生索引丢失后可重建、旧纪元迟到提交被围栏拒绝且不重复解锁汇合。
- [x] 4.6 按 [WEGS-06](specs/execution-graph-scheduling/spec.md) 实现四类事件与关键状态同事务提交、事件序号单调及子流程已发布版本边界；验证 `RESULT_AVAILABLE` 仅在成果引用与授权俱备时产生、无授权整条隐藏、递归环被拒且不设 `subworkflow` 节点。
- [x] 4.7 按 [WEGS-08](specs/execution-graph-scheduling/spec.md) 实现运行状态机与失败生命周期；验证取消受理只禁止新派发、在途结果未知保持 `RECOVERY_REQUIRED`、接纳前同步拒绝不写假终态且 `408002/408003` 不作同步 HTTP 错误码。

## 5. 状态、检查点与副作用围栏

- [x] 5.1 按 [WERS-01](specs/runtime-state-checkpoint/spec.md) 实现 `Start`／`Inspect`／`Cancel`／`ReadEvents`／`Resume` 内部能力与运行请求最小字段；验证目录核对不把它们导出为新增 HTTP 路由、`dispatch_grant_ref` 不兑换网关凭据。
- [x] 5.2 按 [WERS-02](specs/runtime-state-checkpoint/spec.md) 与 D8 实现检查点身份、格式版本／序号／纪元、独立对象仓 1 MiB 上限与「对象先写、元数据后提交」；验证孤立对象不具恢复资格、旧格式或摘要不符拒绝恢复、不以较早快照回滚已确认事实。
- [x] 5.3 按 [WERS-03](specs/runtime-state-checkpoint/spec.md) 实现调用意图与唯一发送围栏的事务内登记、事务外发送及原调用键查证；验证模型请求超时不重发、旧实例新发送资格被拒、取消／撤权／接管串行裁决。
- [x] 5.4 按 [WERS-04](specs/runtime-state-checkpoint/spec.md) 实现租约／纪元隔离与崩溃重建；验证重启后跳过已提交成功节点、不重发根任务、旧纪元迟到提交不改变状态与事件。
- [x] 5.5 按 [WERS-05](specs/runtime-state-checkpoint/spec.md) 实现安全 `WAITING` 暂停与受控恢复、治理决定一次消费与新纪元分配；验证重复 `decision_ref` 返回 `409001`、`RECOVERY_REQUIRED` 不接受 Resume、暂停期间撤权后拒绝恢复。
- [x] 5.6 按 [WERS-06](specs/runtime-state-checkpoint/spec.md) 实现受理／调度／恢复／跨域等待四类确认与 `EXECUTION_READ`／`INPUT_READ` 分离；验证未绑定不读封存内容、版本读不传 `X-Workflow-Dispatch-Grant`、跨域子任务按原键等待并在同一 `run_id` 恢复。
- [x] 5.7 按 [WERS-07](specs/runtime-state-checkpoint/spec.md) 与 D8 实现五档权威事实登记与坐标锁定；验证传输超时记 `UNKNOWN`、原调用事实缺任一坐标不得收口为 `COMMITTED`、空结果与权威不可用不产生肯定结论。

## 6. 节点适配、资源边界与集群接管

- [x] 6.1 按 [WENB-01](specs/node-adapter-binding/spec.md) 与 D7 实现处理器精确绑定、处理器自声明支持摘要与兼容实现同语义验收；验证摘要不符拒绝调度、处理器越权推进后继触发架构断言失败、运行中不切换语义。
- [x] 6.2 按 [WENB-02](specs/node-adapter-binding/spec.md) 实现 Definition 同版契约与一致性测试向量、当前执行读权经 `getWorkflowVersion` 复核；验证 DEBUG 与 RELEASE 同语义、不读定义库、§2.11 批查候选不被当正式依赖。
- [x] 6.3 按 [WENB-03](specs/node-adapter-binding/spec.md)、[WENB-05](specs/node-adapter-binding/spec.md) 实现逐次在线验权、`verifyWorkflowNodeProof` 三阶段与 `ISSUE/EXCHANGE/VERIFY` 前置；验证调用前撤权拒绝发出、结果坐标冲突不补提交、BFF 调用不回显 `execution_subject_ref`、已确认结果的 `VERIFY` 返回 `403001`。
- [x] 6.4 按 [WENB-04](specs/node-adapter-binding/spec.md) 实现统一资源适配器边界；验证第二权威库接线与 DSL 携带凭据被拒、外部动作不绕过适配器、凭据不进入变量池或事件。
- [x] 6.5 按 [WENB-06](specs/node-adapter-binding/spec.md) 实现 Sandbox Runtime 的 Ensure／Inspect-Ready／Attach／Stop／Reclaim 端口与具名输出校验；验证隔离能力未验收不退回宿主进程、双语言任一失败即 `FAIL`、输出缺项不解锁后继、不伪造 Harness claim／纪元。
- [x] 6.6 按 [WENB-07](specs/node-adapter-binding/spec.md) 实现处理器／能力缺口门禁；验证接管实例缺兼容处理器时暂停报缺口、已知旧能力缺失在派发准入阻断、缺权威工厂时不注入内存 fixture 或静态开发身份。
- [x] 6.7 按 [WECF-01](specs/cluster-failover/spec.md)、[WECF-02](specs/cluster-failover/spec.md) 与 D9 实现数据库时间租约、短事务领取、事务外运行节点、一次事务提交结果＋推进依据＋事件及按原关联回传；验证两实例同时领取只有一个持租推进者、持锁等待外部调用被拒、运行库不可用不发新调用。
- [x] 6.8 按 [WECF-03](specs/cluster-failover/spec.md)、[WECF-04](specs/cluster-failover/spec.md) 实现交接决策表与发送围栏；验证已提交节点不重跑、「仅无回执」不重领重发、取消与接管并发串行裁决、旧实例迟到结果只作查证证据。
- [x] 6.9 按 [WECF-05](specs/cluster-failover/spec.md) 实现引擎终态与根任务终态分离及回传重送；验证回传应答丢失按原关联重送、不新建替代后段流程、引擎不直接裁决根任务或审批权威事实。

## 7. W3 目标路径与门禁隔离

- [x] 7.1 按 [WEGS-07](specs/execution-graph-scheduling/spec.md) 与 D13 实现多入边依赖集合与汇合只入队一次、并行迭代数组输入／并发上限／失败策略与索引隔离，全部置于 W3 门禁之后；验证阻塞一路时其余两路先完成、失败或待核对不生成完整报告、汇总只执行一次。
- [x] 7.2 按 [WEGS-07](specs/execution-graph-scheduling/spec.md) 编写拒绝「串行冒充并行」与「强加 `join` 节点」的反例；验证未通过 W3 验收的多入边图被明确拒绝并登记门禁冲突。
- [x] 7.3 按 [WECF-06](specs/cluster-failover/spec.md) 实现人工节点等待指令、检查点／待投递意图先持久化、补参与审批各自权威、同一等待单一有效出口与串行竞态裁决，置于 W3 门禁之后；验证并行等待期间其他分支照常执行、重复或同键异义回传不第二次提交出口。
- [x] 7.4 按 [WECF-07](specs/cluster-failover/spec.md) 与 D13 实现活动运行按原等待键同纪元消费、停驻才走安全 `WAITING` 恢复，并登记独立联签门禁；验证未联签时门禁断言失败、不新增 Engine 路径、不扩大 §2.6 契约。
- [x] 7.5 编写 W3 与双实例验收顺序用例骨架（接管 → 并行断点 → 不能乱跑）并保持 `t.Skip` 显式登记；验证 `docs/fixture-blockers.md` 记录 `P1-10-18`／`P1-10-19`／`P1-10-20` 未测试且不把隔离 PostgreSQL 双进程暂停恢复提级为接管验收。

## 8. 质量门禁、隔离联调与门禁移交

- [x] 8.1 按 [WEHA-06](specs/workflow-engine-host-assembly/spec.md) 与 D12 汇总六项门禁输出（`openspec validate --strict`、`go test ./... -count=1`、`go vet ./...`、`go test -race ./...`、静态质量脚本、契约目录核对）；验证结果齐全、失败与跳过项单列、证据按模拟／真实组件集成／隔离端到端／正式验收四级标注且无误标。
- [x] 8.2 按 [WEHA-08](specs/workflow-engine-host-assembly/spec.md) 与 D15 提供可重复联调入口（自动注册数据、回读标识、补齐前置、执行复测、可重入与数据隔离、授权与外部依赖）；验证 04 §3.1 六步可复跑，且不以跨域直写业务表代替被测流程。
- [x] 8.3 按 [WEHA-07](specs/workflow-engine-host-assembly/spec.md) 与 D10 复核设计侧判据与变更顺序（契约改动 → 状态清单 → API 分册／附件 → 技术方案 → 时序图 → 验收清单 → 代码）；验证六类冲突条目可检索、无静默改写、全部待签项保持默认阻断。
- [x] 8.4 按 [WEHA-08](specs/workflow-engine-host-assembly/spec.md) 复核 `docs/evidence-baseline.md`／`fixture-blockers.md`／`gate-pending.md`／`conflict-register.md` 四件套与静态检查脚本；验证缺真实组件夹具、arm64 原生同条件复测、责任域联签与生产放行均单列为阻塞或 `GATE_PENDING`。
- [x] 8.5 复核 `openspec status --change dashu-workflow-engine-dev` 与 `openspec validate dashu-workflow-engine-dev --strict`；验证四制品齐全、45 条需求各有 2 个 WHEN/THEN 场景、无新增主规格 diff。
- [x] 8.6 按 [WEHA-07](specs/workflow-engine-host-assembly/spec.md) 完成门禁移交记录；验证明确「移交 ≠ 解除 ≠ 启用」、静态校验／隔离联调／严格校验不作责任域联签、真实联验或生产放行证据，且 `GATE_PENDING` 与未测试 Case 无一项被勾选销项。

## Workflow follow-up

- 本变更制品齐备后由用户显式发起 `/opsx:apply` 才开始实现，实施期间逐组运行对应 Go 测试与 `openspec validate dashu-workflow-engine-dev --strict`。
- 合并前登记唯一变更 ID、6 个能力增量规格链接、校验输出、测试证据与四级证据等级；未通过、未测试或阻塞的适用项保持未勾选。
- 满足项目评审要求后由用户显式发起 `/opsx:archive`；归档不解除门禁，6 个增量规格不并入 `openspec/specs/`，不宣称契约冻结、责任域联签、真实联验或生产放行。
