# Workflow Engine API 字段核验表（apply 1.1、1.2）

**结论：九项设计保留，W1 交接尚不能冻结。** 以总体与专项确定流程、权威和调用方向，以 Engine 分册 §2.0–2.9、§4.1–4.2 确定正式线规。§2.10 和 §4.5–4.10 是联签输入；即便机器稿已有字段，也不视为已授权、已冻结或已接通。本表是核验记录，不是接口定义或生产配置。

## 依据与读表规则

- **G** [总体技术方案 V3.5](<../../../../01-现行技术方案/大树总体技术方案-正式版-V3.5.md>) 图 2B、§5.3、§5.5.2、§14.10；**S** [引擎专项 V1.0](<../../../../01-现行技术方案/大树工作流引擎技术方案-正式版-V1.0.md>) §3.3、§4.5、§5.1–5.7、§6.4–6.5、§7.1、§7.5、§9.2；**C** [控制面专项 V1.3](<../../../../01-现行技术方案/大树控制面专项设计-正式版-V1.3.md>) SEQ-02、07、10。**T** [任务中心专项](<../../../../01-现行技术方案/大树任务中心服务技术方案-正式版-V1.0.md>) WORKFLOW 终态治理图；**F** [成果专项](<../../../../01-现行技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) §3.2、§4.3–4.5.1、§5.2。
- **E** [Engine API](<../../../../03-接口与协议/02-服务 API 分册/大树 Workflow Engine API 接口详细设计-正式版-V1.0.md>)；**D** [Definition API](<../../../../03-接口与协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>)；**A** [任务协调 API](<../../../../03-接口与协议/02-服务 API 分册/模块附件/任务中心/大树任务协调模块 API 接口详细设计 V1.0（评审稿）.md>) §5.0.1、§5.0.3、§5.0.3.1、A14；**I** [Identity API](<../../../../03-接口与协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>) §3.4.2、§3.4.2a；**R** [发布模块 API](<../../../../03-接口与协议/02-服务 API 分册/模块附件/资源管理/大树发布模块 API 接口详细设计 V1.0（评审稿）.md>) J03；**O** [成果 API](<../../../../03-接口与协议/02-服务 API 分册/大树统一成果服务 API 接口详细设计-正式版-V1.0.md>) WORKFLOW 写入与接纳、原写入关闭、A0 第二阶段联签稿。
- **N** [接口与事件设计规范 V1.3](<../../../../02-约束与规范/03 - 接口与事件设计规范 V1.3.md>) §1.1、§2.1–2.2、§3.1、§4–5；**X** [错误码规范 V1.2](<../../../../02-约束与规范/05 - 平台统一错误码规范 V1.2.md>) §2–3、§5–6。机器稿仅用于对照：**B** [基础](../../../../../dashu-ai-services/execution/dashu-workflow-engine/openapi.workflow-engine.v1.yaml)、**Z** [目标](../../../../../dashu-ai-services/execution/dashu-workflow-engine/openapi.workflow-engine.target.v1.yaml)、**AT** [任务工作流](../../../../../dashu-ai-services/task/dashu-task/openapi.workflow-debug-target.v1.yaml)、**AC** [任务协调](../../../../../dashu-ai-services/task/dashu-task/openapi.task-coordination-v1-review.yaml)、**DB/DZ** [定义基础](../../../../../dashu-ai-services/execution/dashu-workflow-definition/openapi.workflow-definition.v1.yaml) / [定义目标](../../../../../dashu-ai-services/execution/dashu-workflow-definition/openapi.workflow-definition.target.v1.yaml)、**IT** [输入验真](../../../../../dashu-ai-services/access/dashu-identity/openapi.workflow-input-identity-target.yaml)。不以代码或部署反推设计。
- 操作号 `1…10` 对应 E §2.1…2.10。表内按同一语义、来源及约束合并；未说明时字段**必有、非 null、无默认**；`?` 可省略，出现不得为 null；`~` 必有可空；`禁` 必须省略。空数组、空字符串及空值不等价。`U` 为 UUID 字符串；`R` 为不透明 Ref（`[A-Za-z0-9_.:-]` 1–128 字符）；`D` 为 `sha256:` 加 64 位小写十六进制；`T` 为 UTC RFC 3339，截止与证据按微秒无损比较；`E` 为正 int64 十进制字符串，无前导零、至多 19 位且另验上界。任务/尝试是业务 R，不强制 UUID，跨域长度及字符集仍须确认。对端无定型处明确标待签，不套用 Engine 的 R。
- 方向标记为**来源 → 消费者**；同一组合在后表按名称复用，字段保持原类型和分支约束。请求严格拒绝未知、重复、错误类型及不允许的 null；普通响应可忽略新增可选字段，严格证据对象不允许扩展。路径以 `/internal/v1` 为前缀，下表用相对路径定位；所有 Path 参数必填，静态段小写短横线，Path/Query/Body 名为 snake_case，Header 按线规原拼写。`task_id` 根任务、`attempt_id` 任务尝试、`run_id` 引擎运行、`operation_id` 命令、`node_execution_id` 节点执行、`invocation_id` 原调用不可互代。可信租户、环境、主体、受众取认证上下文，不新增自报字段。

## 1. 方案 → 操作 → 机器稿 → 时序 → 样本

B/Z 的 `paths` 按下列方法和路径定位，`operationId` 均与 E 一致；响应类型指 `data`，请求未列位置即无该位置。除 8、9 外均由任务中心相应专用身份调用 Engine；9 也是任务中心调用，但仅为 Identity 节点委托判定服务。图栏同时列职责条款，未画出的步骤不视为已验证。样本栏取 E §2.0、§2.10 前历史记录及各节「调用示例」，P 号为 E §4.6 的待验向量，非本次执行结果。历史脚本 `openspec/changes/implement-workflow-engine/check_workflow_api.py` 在当前工作区未找到，不能据历史 9/9 宣称复验。

| E / 操作 | 方法、路径 | B / Z 请求 → 成功响应 | 方案与图、调用方及门禁 | 历史样本 / 待验 |
|---|---|---|---|---|
| 1 `startWorkflowRun` | POST `/workflow-runs` | Start → 202 StartAcceptedReceipt，两档均有 | G 图2B、§5.3；S §4.5、§5.6.1、§6.4；C SEQ-02/10。任务中心派发，先锁定尝试与输入，当前 DISPATCH 通过、运行/初始事件/命令原子提交才受理，未绑定不得调度 | DEBUG、202、额外字段拒绝；P01–03 |
| 2 `getWorkflowRun` | GET `/workflow-runs/{run_id}` | Path → 200 Run，两档均有 | S §4.5、§5.6.1、§6.4；C SEQ-02/07；T 终态图。运行查询身份核对原绑定及状态；普通详情不授接纳，绑定前特殊投影另签 | 失败码、结果、游标、诊断；P02、P06–07 |
| 3 `listWorkflowRunEvents` | GET `/workflow-runs/{run_id}/events` | Path+Query → 200 EventPage，两档均有 | S §4.5、§5.2；A §5.0.1。事件消费身份按顺序元数据、节点、成果各自权限增量读，按运行和序号去重，不新增回调 | 事件页、失败码、游标边界；P07、P10 |
| 4 `listWorkflowNodeExecutions` | GET `/workflow-runs/{run_id}/node-executions` | Path+Query → 200 NodePage，两档均有 | S §4.5、§5.2、§7.1.1。任务中心按轨迹读权查询，每次迭代/尝试独立，控制面只取过滤投影 | 节点 ID 往返、筛选、分页、失败码；P07 |
| 5 `cancelWorkflowRun` | POST `/workflow-runs/{run_id}/cancellations` | Path+Cancel → 202 CancelAcceptedReceipt 或 200 CancelNoopReceipt，两档均有 | S §5.2–5.3、§7.1；C SEQ-07；T 终态图。权威取消决定先行，阻断新派发；在途未知不落取消终态 | 请求、202、NOOP；P05 |
| 6 `resumeWorkflowRun` | POST `/workflow-runs/{run_id}/resumptions` | Path+Resume → 202 ResumeAcceptedReceipt，两档均有 | S §5.3、§5.6.3；C SEQ-02。任务中心在安全 WAITING 持原决定续行；S §5.7、G §5.5.2 人工/子任务续办仅目标，不扩大 W1 | 请求、202、拒绝恢复 NOOP；P05 |
| 7 `getWorkflowRunOperation` | GET `/workflow-run-operations/{operation_id}` | Path → 200 ReceiptEnvelope，两档均有 | S §7.1、§5.7（目标续办例）；C SEQ-02/07。任务中心按已知引擎命令 ID 和当前对象读权查原回执，不能取内部对账回执 | 原回执、种类/状态组合；P05、P10 |
| 8 `listWorkflowNodeCapabilities` | GET `/workflow-node-capabilities` | Query → 200 CapabilityPage，两档均有 | S §6.4、§7.1.1。Definition 或控制面 BFF 只读身份，按环境和授权投影能力；图中公开入口为 W3 候选 | 目录页、非空修订、游标边界；P08 |
| 9 `verifyWorkflowNodeProof` | POST `/workflow-node-proof-verifications` | ProofRequest → 200 Proof，两档均有 | G §5.3、S §6.5、I §3.4.2、A §5.0.3。Identity → 任务中心 → Engine，仅受管节点证明；普通 MCP 不走此链 | ISSUE、证明、额外字段拒绝；P09 |
| 10 `getWorkflowRunDispatchReceipt`（待签） | GET `/workflow-run-dispatch-receipts` | Query → 200 DispatchFact 或 CommandFact，两档均有 | G §5.3、S §4.5、§5.6.1、§7.5；C SEQ-02/10。任务中心查证专用身份；派发和命令同一路由，不能替代 7 | 两模式、原绑定、跨字段反例；P01–02、P05、P10 |

**计数与隔离。** E §2.0 仅 9 项，历史 9/9、冻结 0/9；B=9+10，Z=B+E §2.11 的 `POST /workflow-node-capability-checks`（`checkWorkflowNodeCapabilities`，仅 Definition 专用身份）。历史 10/10、11/11 不覆盖后续修订。Z §2.12 `scope` 是 `Start/OriginalBinding/Run` 的目标 DEBUG 字段，不是第十二项。§4.5.3.1 独立监听、不在两档业务清单；证据视图复用原 GET，A10 为对端阶段。目标批查只读无幂等键/Path/Query，`components[]` 1–100 项按 `type,node_version` 唯一、含 `contract_digest:D`，同版本多摘要拒绝 `400003`；`engine_revision,items[]` 按原键与顺序完整回显，`handler,environment` 为 PASS/FAIL，`sandbox` 仅确认无需时可 NOT_APPLICABLE。事实未知整批失败，不代替 8。

## 2. 共同 Header、信封和错误

E §1、§3、§4.1–4.2，B/Z `security`、`components.parameters/headers/responses`、`Success/Problem`；N §2.1–2.2、§3.1。W1 交接沿用通用请求号、追踪与响应信封，专用身份/例外在相应行标明。

| 方向、适用 | 字段与类型 | 来源 → 消费及处置 |
|---|---|---|
| 请求 1–10 | `Authorization` Bearer | 已认证工作负载 → 接收服务验主体、受众、动作及对象，逐次重验；B/Z `workloadBearer` 是认证方案非受众。10 另需 `workloadMTLS`，不是可选替代；其他 W1 专用身份按联签表另验。禁止转发上游令牌或自报身份 |
| 请求 1–10 | `X-Request-ID?` 字符串 | 可信入口 → 同一同步链路；缺失/非法重建，重试、轮询新号；只排查不去重 |
| 请求 1–10 | `traceparent?`、`tracestate?` W3C | 可信上游 → 各服务独立 Span；非法/缺失重建，后者只随有效前者传播，异步关联业务 ID，不传外部敏感上下文 |
| 请求 1、5、6、9 | `Content-Type: application/json` | 调用方 → 接收服务严格解码；GET 无正文，9 为只读验证，不带命令键 |
| 请求 1、5、6 | `Idempotency-Key` R | 任务中心原动作 → Engine 按租户、环境、稳定调用方、操作类型、路径和完整业务摘要防重。重放先现时验权，同键同参返原状态/回执/Location，异参 `409002`；认证及追踪可刷新，原 grant 引用不可替换。1 同尝试换键 `409001`，不登记别名；5、6 不得复用已消费决定 |
| 响应 1–10 | `X-Request-ID` 非空字符串、`Cache-Control: no-store` | 接收服务 → 调用方核对链路并禁止缓存；含错误及入口 405。`traceparent?`、`X-Content-Type-Options?: nosniff` 为机器稿可选头，不能要求回显原 Span |
| 响应有正文 | `Content-Type: application/json` | 接收服务 → 调用方，按 OpenAPI 媒体类型解码；`405` 无正文，另必回 `Allow` 实际方法列表，不作为业务错误 |
| 响应 1、5、6 的 202 及 5 的 200 NOOP | `Location` 路径字符串 | Engine → 任务中心，必须指向 `/internal/v1/workflow-run-operations/{operation_id}` 且末段与本次原回执 U 一致；仅匹配机器稿路径正则不足，不接受其他服务地址 |
| 响应 401 | `WWW-Authenticate` | 接收服务 → 调用方；缺凭据只回 `Bearer`，确认无效/过期可附 `error="invalid_token"`，不得返回旧凭据 |
| 响应 Body | `code` 整数、`message` 字符串、`data` 对象或 null | 业务权威 → 调用方；成功固定 `0,success,对象`，错误为登记非零码、安全说明、`data:null`。请求号不重复放 Body，不凭 message 判定，不把异步失败变成查询 HTTP 失败 |

**适用错误及调用方动作。** 逐操作取 B/Z `responses` 的显式状态与 E §4.2、§4.7；`default` 不扩张错误语义。1–10 都有 400（`400001` 格式/重复/类型、`400002` 缺必填、`400003` 值或组合，先修请求）、401（`401001` 无效/缺失、`401002` 确认过期，刷新身份不换键）、403（`403001` 确定拒绝，停止）、500（`500001` 内部不变量，按请求号排查）、503（`503001` 存储、`503002` 身份/策略、`503003` 其他依赖、`503004` 系统容量，失败关闭，写入未知先查证）。除 8 外均显式列 404 `404001`（不存在或不可披露，非负证）。1、5、6 的 409 含 `409001` 状态/绑定冲突、`409002` 同键异参；3、4、8 仅 `409001` 重建读基线；10 仅 `409001` 可披露原坐标冲突；2、7、9 未列普通 409。网关 `504001` 只表示等待超时，不证明未提交。`404002` 不用于九项普通同步路由；待签对账快照例外见 J05。请求大小、同步超时、退避、证据与数据保留均待 J06，不以本地切片或历史例值替代。

## 3. 正式九项字段

### 3.1 请求坐标、派发与命令（E §2.1–2.8、§4.1；B/Z `RunID/Start/Cancel/Resume`）

| 操作 / 位置 | 字段与类型 | 权威 → 消费、约束与处置 |
|---|---|---|
| 2–6 Path | `run_id` U | Engine 原受理回执 → 任务中心 → Engine；按原租户环境和对象核验，不从调用方任务号推导 |
| 7 Path | `operation_id` U | Engine 原命令回执 → 任务中心 → Engine；读命令和所属运行双重权限，缺 ID 不改用任务中心受理号 |
| 1 Body | `task_id,attempt_id` R | 任务中心根任务、原尝试 → Engine；二者连同租户环境唯一防重，未受理前无 `run_id` |
| 1 Body | `workflow_id,version_id` U | Definition 封存、发布权威或 DEBUG 快照 → 任务中心 → Engine；确切对象与版本，不选最新或草稿 |
| 1 Body | `definition_digest,manifest_digest` D | Definition 原定义、原依赖清单 → Engine；独立复算并与原绑定比较，不混成果清单 |
| 1 Body | `input_snapshot_ref` R | 任务中心锁定快照 → Engine；只传引用，绑定后独立读回，禁止内联输入或材料凭据 |
| 1 Body | `deadline_at` T | 任务中心原业务截止 → Engine；按 UTC 微秒准确比较，不延长，不替代授权到期或 HTTP 超时 |
| 1 Body | `purpose` DEBUG/RELEASE、`release_ref?` R | 任务中心用途与发布权威 → Engine；RELEASE 必有获准激活版本引用，DEBUG 必须为调试版且禁传 `release_ref`；正式禁 `scope` |
| 1 Body | `dispatch_grant_ref` R | 任务中心原派发授权 → Engine 线上 DISPATCH；仅首受理及历史核对，不作 Bearer、节点委托或重载读权 |
| 1 Body | `budget_ref?` R | 任务中心批准预算 → Engine；受预算约束时必有，省略不等于免预算，显式 null 拒绝 |
| 5、6 Body | `expected_execution_epoch` E | Engine 当前纪元 → 任务中心原决定 → Engine；新键按原围栏比较，错纪元 `409001`，已提交同键重放不重比当前纪元 |
| 5 Body | `cancel_decision_ref` R | 任务中心原取消决定 → Engine；同纪元 CANCELLING/CANCELLED 新合法决定持久记录 200 NOOP，其他可取消状态 202；SUCCEEDED/FAILED 冲突。RECOVERY_REQUIRED 只记意图，状态不变回执待签 |
| 6 Body | `decision_ref` R、`checkpoint_id` U | 任务中心恢复决定、Engine 最后检查点 → Engine；核对原版本/输入/纪元、有效期、未撤权及无取消。安全 WAITING 原子消费并升纪元，旧检查点、未知副作用或终态 `409001`；不开放 RECOVERY_REQUIRED 重跑 |

**共用命令响应**（1、5、6、7，E §1.1、§4.1；`ReceiptEnvelope` 及各专用响应）：`data.operation_id,run_id` 均 U，由 Engine 持久事务产生，任务中心核对原目标与查询路径；`data.kind` 为 START/CANCEL/RESUME，`data.status` 为 ACCEPTED/NOOP。1、6 仅各自种类的 ACCEPTED，5 仅 CANCEL，7 只能回已持久原组合，NOOP 只属于 CANCEL。保留回显用于查证原命令，错目标、种类或状态不得落账。202 不等于执行成功、恢复完成或停止排空；7 过期/不可见 `404001` 不能证明从未提交。

### 3.2 普通运行、事件、节点和目录（E §1.1–1.2、§2.2–2.4、§2.8、§4.1、§4.9A–C；B/Z `Run/EventPage/Event/NodePage/Node/CapabilityPage/Capability`）

| 操作 / 位置 | 字段与类型 | 权威 → 消费、约束与处置 |
|---|---|---|
| 2 响应 `data` | `run_id` U、`task_id,attempt_id` R、`workflow_id,version_id` U、`definition_digest,manifest_digest` D、`purpose`、`deadline_at` T | Engine 原运行 → 任务中心比对原派发与版本；保留绑定回显，不从请求补写，不暴露 grant、原输入、预算、发布引用或 DSL |
| 2 响应 `data` | `state`、`execution_epoch` E、`created_at,updated_at` T | Engine 同一运行快照 → 任务中心；运行枚举 QUEUED/RUNNING/WAITING/CANCELLING/CANCELLED/SUCCEEDED/FAILED/RECOVERY_REQUIRED。纪元只增不退，更新时间不是围栏；根状态独立裁决 |
| 2 响应 `data` | `result_ref~` R、`checkpoint_id~` U | Engine 已提交原成果/检查点 → 任务中心逐项判权；仅 SUCCEEDED 且有可见成果回确切版本，检查点仅证明历史，明确不可见为 null，授权未知失败关闭 |
| 2 响应 `data` | `events_cursor` 可用游标或 `UNAVAILABLE` | Engine 同快照尾水位 → 事件消费方；独立事件视图，明确无权才用占位，不可翻页；获权重读，不携带隐藏位置 |
| 2 响应 `data` | `diagnostics?` 数组 ≤20；`diagnostics[].stage`、`node_id~`、`path` 字符串 ≤512 | Engine 安全诊断 → 获权查询者，限 FAILED。COMPILE/EXECUTION 从原定义 JSON 根，INPUT_VALIDATION 从 `input_values` 根，RFC 6901。仅全局且根可见可用空指针且节点 null；动态/受限段截断，无安全定位过滤。机器稿已有，E §4.9A/B 候选，不加生产必填，不传原值 |
| 3、4、8 Query | `limit?` 整数 1–100，省略机器稿 50；`cursor?` 非空字符串 ≤384 | 调用方 → Engine；首读省略游标，绑定身份、作用域、权限修订、目标、筛选和水位/修订，禁止 `UNAVAILABLE`。失效或视图变更 `409001`，重新授权建基线，不用作权限证明 |
| 4 Query，4 响应 `data.items[]`，2 诊断 | `node_id` 非空字符串；筛选可省略，节点项必有，诊断可空 | Definition 封存 Node.id → Engine/任务中心；按 Unicode 原序列精确匹配，Query UTF-8 百分号编码一次。非 R、不截断、不折叠、不规范化，不以路径拼接替代 |
| 8 Query | `type?` R | Definition/BFF 选择组件类型 → Engine；省略查获权全目录，绑定游标；不得拿目录可见性代替实际授权 |
| 3、4、8 响应 `data` | `items` 数组、`next_cursor~` 可用游标 | Engine → 原查询者；空页可有下一页，`null` 才是本轮结束，不返回隐藏计数；4、8 变更后从首屏重读 |
| 3 响应 `data` | `resume_cursor` 可用游标 | Engine → 任务中心；本轮扫完后轮询，隐藏事件推进扫描水位，历史过期从 2 新基线续读，不保证补齐旧事件 |
| 3 响应 `data.items[]` | `event_seq,execution_epoch` E、`occurred_at` T、`kind` | Engine 持久事件 → 任务中心按 `(run_id,event_seq)` 升序幂等消费，序号缺口不等于丢失；只对有顺序元数据权限者开放。纪元是事件发生时事实，不是现时许可 |
| 3 响应 `data.items[]` | `node_execution_id~` U、`state~`、`failure_code~` 整数、`evidence_ref~` R | Engine 原事件 → 任务中心；按下表逐类校验。无权节点整条及所属事件隐藏；结果事件无当前成果权整条隐藏，不降级为空引用通知 |
| 4 响应 `data.items[]` | `node_execution_id` U、`attempt` 正整数、`iteration_path` 字符串数组、`updated_at` T | Engine 节点持久事实 → 任务中心；区分节点尝试与根 `attempt_id`，按不可变 `(created_at,node_execution_id)` 分页，排序字段 `created_at` 不增写到节点项，不按更新时间翻页 |
| 4 响应 `data.items[]` | `state`、`result_ref~` R | Engine → 任务中心；节点枚举 PENDING/RUNNING/WAITING/SKIPPED/SUCCEEDED/FAILED/CANCELLED/RECOVERY_REQUIRED。仅 SUCCEEDED 且同事务绑定确切不可变成果并获权时非空，纯值、内部输出、根成果、回执不替代 |
| 2、4 响应及 3 状态事件 | `failure_code~` 整数 | Engine 同事务确认失败 → 任务中心；仅 FAILED 非空且与对应事件同码，未知副作用不填确定码。节点按 `NodeFailureCode`，运行按 `RunFailureCode`，禁止客户端码及节点运行超时码 |
| 8 响应 `data` | `registry_revision` 非空字符串 | Engine 按真实处理器、编译兼容、环境、授权生成一致视图 → Definition/BFF；游标绑定修订，变更 `409001`，不得使用旧正向缓存 |
| 8 响应 `data.items[]` | `type,node_version` 字符串、`config_schema` JSON Schema 对象 | Definition 确切组件声明 → Engine 基础投影 → Definition/BFF；按 `(type,node_version)` 全序，不以 type 单独排序。保留 `config_schema`，方言与版本绑定待签，不能另造 Schema |
| 8 响应 `data.items[]` | `input_ports,output_ports,supported_resource_kinds` 字符串数组、`availability` AVAILABLE/DISABLED | 组件声明与 Engine 准入事实 → Definition/BFF；仅可发现的禁用项返回 DISABLED，未知为依赖失败；不携带代码、凭据、市场资源或执行许可 |

| 3 `kind` | `node_execution_id` | `state` / `failure_code` | `evidence_ref` |
|---|---|---|---|
| RUN_STATE | null | 运行枚举，FAILED 同运行码 | null |
| NODE_STATE | U | 节点枚举，FAILED 同节点码 | null |
| CHECKPOINT | U 或 null | 均 null | 检查点证据引用按权限裁剪，可为 null |
| RESULT_AVAILABLE | null 为根，U 为节点 | 均 null | 必为同事务原成果确切版本，非空、当前可读 |

`NodeFailureCode` 为 400001–003、403001、404002、409001、429001–004、500001–002、502001、503001–004；运行另有 408001（首纪元排队未执行截止）。408002（安全 WAITING 业务截止）和 408003（RUNNING 已停且无未决的业务截止）仅待签；408004 仅根任务候选，不入 Engine。E §3、§4.8、X §2。B/Z `Run.result_ref`、`Event.evidence_ref` 部分分支只约束非空字符串，未完整表达 R；目录 `type` 字符串比筛选 R 宽。保持现行线规，先核对实际标识范围；收紧 Schema 或扩宽输入需双端兼容验证，不静默截断。

### 3.3 节点证明（9，E §2.9、§4.1，B/Z `ProofFields/ProofRequest/Proof`）

请求 Body 与 200 `data` 同名全量回显。任务中心从受信 Identity 的原委托核验请求取坐标，Engine 按持久意图、实际持租者与当前状态核准后返回；任务中心逐项比对，不把回显当作签发或发送权。

| 请求及响应字段 | 类型 / 来源与用途 |
|---|---|
| `phase` | ISSUE/EXCHANGE 仅 INTENT；VERIFY 仅 DISPATCHED 且未确认。任务中心受信阶段 → Engine 对照原意图；不由客户端自报 |
| `authorization_ref` | R，Engine 持久意图的受众限定引用，不等于启动 grant；任务中心核对原授权，不向普通读取返回 |
| `task_id,attempt_id`、`run_id,node_execution_id,version_id`、`execution_epoch` | R、U、E；原任务绑定、节点执行、封存版本与当前纪元 → Engine 校验，不可跨运行或跨纪元复用 |
| `invocation_id,resource_version_ref,action` | R，原调用、确切资源版本与动作 → Engine 逐值核对；不同物理调用不能用节点 ID 替代 |
| `tool_ref?` | R，工具调用必有，受管 MCP 必须与 Engine 原意图精确匹配并回显。非工具无此字段；不由请求自报类型决定 |
| 仅响应 `execution_subject_ref,checked_at` | R、T，Engine 实际持有工作负载与在线核验时刻 → 任务中心/Identity 比对持有者、租约及有效窗；已撤权、过期或旧纪元 `403001`，不返回正向证据 |

## 4. W1 双端交接核验（全部待联签）

以下各行只登记候选、缺口及处置；不得把待签字段写进生产请求或普通响应。服务间均须按用途独立核验实际 mTLS、受众、动作与对象；通用头见 §2，除明确列出外无 Path/Query/幂等键，GET 不带 Body。专用证据过期、请求或回显不一致均拒收，不回退到普通读、旧授权或缓存。授予者只为其权威事实出证，调用方仍核对自身原记录。

### J01 原事实、绑定与命令围栏（E §2.10、§4.5.1、§4.7、§4.9A–C；A §5.0.1、A10）

| 位置 / 分支 | 字段与类型 | 权威 → 消费及判定 |
|---|---|---|
| 10 Query 两模式 | `task_id,attempt_id` R | 任务中心原尝试 → Engine；不发原键、grant、租户、环境或 Body，独立事实读权，日志过滤完整查询串 |
| 10 Query 命令模式 | `run_id` U、`command_kind` CANCEL/RESUME、`decision_ref` R | 任务中心持久原决定 → Engine；三项全有或全无，缺项/混用 `400003`，全无只查 Start；取消引用映射 5 的 `cancel_decision_ref`，不改原名 |
| 10 响应 `data` 两模式 | 全部 Query 坐标、`checked_at` T、`status` | Engine 主库一致读 → 任务中心；逐项回显，包括 UNKNOWN/墓碑，禁止以当前状态推断原命令。跨界 `404001`、同尝试可披露冲突 `409001`、内部矛盾 `500001`、依赖故障 503，不返回假 UNKNOWN |
| 10 响应派发 | `receipt~`、`binding~` | ACCEPTED 必为原 START/ACCEPTED 回执和完整 `OriginalBinding`：§3.1 的 Start 全部业务字段除 `task_id,attempt_id`，保持 `budget_ref?`、条件 `release_ref`，目标 DEBUG 加原 `scope`。UNKNOWN、NOT_ACCEPTED、ACCEPTED_EVIDENCE_EXPIRED 二者均 null；墓碑只证明历史受理，不重建原绑定 |
| 10 响应命令 | `receipt~`、`expected_execution_epoch~` E | RECORDED 必有原回执与原决定期望纪元；`query.run_id=data.run_id=receipt.run_id`、`command_kind=receipt.kind`，NOOP 仅 CANCEL。UNKNOWN、NOT_RECORDED、RECORDED_EVIDENCE_EXPIRED 二者均 null；不凭墓碑推定消费或新发 |
| 10 响应两模式，另签持久档 | `write_sealed_at?` T 或 `write_scope_empty?` 固定 true | Engine 持久封闭和全部裁决才回时间，满足 `write_closed_at <= write_sealed_at <= checked_at`；仅从未登记、历史完整、A10 永久封闭且无已签发时可用空范围。二者互斥，决定级不替代尝试级 |
| 10 响应派发 UNKNOWN，另签持久档 | `start_drained_at?` T | Engine 原截止已到、从未受理、Start 均裁决且所有副本封闸才出证，`deadline_at <= start_drained_at <= checked_at`；与上两项互斥。只供任务中心预核对并决定能否进入 DRAINING，不是终局负证 |
| 2 绑定前投影 | 原 `Run` 必填字段；`result_ref,checkpoint_id` 固定 null，`events_cursor=UNAVAILABLE`，禁 `diagnostics` | 即使已有 202 也先核 10 ACCEPTED 完整原绑定，再用专用身份按原 `run_id` 读 2；Engine 从原 Start 反查尝试并核 A10，任务中心比对后原子绑定，异值待核对。只取必要元数据，未绑定禁正文和调度，不新增投影参数 |

**双端约束。** B/Z `OriginalFactQuery/DispatchFact/CommandFact`、`x-review-fact-consistency` 仅表达部分形状，跨字段相等、时间先后、原绑定存在性及两档负证须由发送和接收方分别核验。严格时限档须证明所有副本不可逆提交严格早于授权到期及适用截止；持久档须另签先登记、原范围封闭、互斥裁决及迟到请求隔离。两档的 NOT_ACCEPTED 都须原截止已到、历史完整、从未受理且无迟到提交，持久档再核尝试封闭证据。NOT_RECORDED 必须原决定永久停止签发、排空并证明从未提交；严格档还须越过该决定全部签发上界，持久档核对应封闭证据。缺证保持 UNKNOWN，不能等待固定时长推定。未绑定取消先记原取消意图，保留事实读权；ACCEPTED 仅补历史绑定再按原运行取消，NOT_ACCEPTED 才按未启动收口，其余待核对。未签不能用 10 或重放写命令替代只读查证。

**A10 共用字段**（`POST /workflow-runtime-authorizations`，`authorizeWorkflowRuntime`，AT `WorkflowRuntimeAuthorization/Evidence`；A §5.0.3）。`phase` 必填、分支互斥；除节点阶段外，成功 200 `data` 精确回显请求并增加 `policy_revision` R、`checked_at,expires_at` T。任务中心在线判定 → 专用调用方；`checked_at < expires_at`，受各用途最早权威时限约束。治理读不继承原执行租约或业务截止；执行读受原截止。只读不带幂等键，禁止转发上游 Bearer、持写锁联网或递归授权。

| A10 阶段 / 调用方 | 请求 Body | 正向增量与处置 |
|---|---|---|
| DISPATCH / Engine | `phase` + §3.1 Start 全部业务字段，未受理无 `run_id` | `contract_profile` BASELINE/TARGET 由任务中心锁定，原绑定平铺，回显原截止及授权有效期；禁止请求选档或按 `scope` 猜档。仅首受理 |
| DISPATCH_FACT_READ / Engine | `phase,task_id,attempt_id,reader_subject_ref`（R 为已验真的任务中心查证者）；命令模式另含 10 的三项完整坐标 | `contract_profile,binding` 为原持久档和完整 Start 绑定；按实际读者和原对象分别验尝试/决定读权。仅有尝试权限不能查命令。A §5.0.3 第二阶段表只列派发，命令组按 E §4.9C 及 AT `DispatchFactAuthorizationRequest/Result` 补充核对，不降级 |
| COMMAND_DECISION_VERIFY / Engine | `phase,kind` CANCEL/RESUME、`decision_ref,command_key,command_subject_ref` R、`task_id,attempt_id` R、`run_id` U、`expected_execution_epoch` E；`checkpoint_id` U 仅 RESUME 必有 | AT `CommandDecisionFields/Evidence`；原命令键、稳定发起者、决定、检查点和纪元来自任务中心持久事实及验真上下文。新命令核验，取消不受原业务截止限制，恢复另受检查点及期限限制。仅当前许可，消费由 Engine 原子登记 |

`DISPATCH_FACT_READ` 另可成对回显 `write_closed_at?,write_expires_upper_at?` T（任务中心永久停签时刻和原范围已签上界，可在未来；无签发取封闭时刻），及 `writes_drained_at?,reconciliation_closed_at?` T（仅尝试对账确认关闭后，满足 `writes_drained_at <= reconciliation_closed_at <= checked_at`）。各对全有或全无，前者不替代后者。OPEN 先登记签发期限，DRAINING 禁新签发并证明排空，重查全部原事实后 CLOSED；未决、证据不足、人工结案或普通 TTL 到期均不清理，普通回执与查证副本分开保留。提交选型及实际证明尚缺，不能据机器稿注释启用。

**档位处理。** B 禁 `scope`；Z 仅 DEBUG 的 Start 可在无歧义整图时省略，NODE 必传。`scope.kind` GRAPH 时 `trigger_node_id?` 为原非空节点 ID，NODE 时 `node_path` 为 1–9 个非空原 ID，互斥。Z 的原绑定及运行回显对 DEBUG 必有实际持久范围，整图也须 GRAPH；RELEASE 两档均禁。旧无范围记录不补写、不跨档推断。目标字段不是正式九项的必填扩展。

### J02 绑定后独立读回（S §4.5、§5.6.1；E §4.1、§4.5.1、§4.9A；D §2.9、§2B.5；A §5.0.1、§5.0.3.1；I §3.4.2a）

| 位置 / 方向 | 字段与类型 | 权威 → 消费及处置 |
|---|---|---|
| Engine → Definition `GET /workflow-definitions/{workflow_id}/versions/{version_id}` | Path `workflow_id,version_id` U；Header `X-Workflow-Task-ID,X-Workflow-Attempt-ID` R、`X-Workflow-Run-ID` U、`X-Workflow-Execution-Epoch` E | 原绑定及当前纪元四头齐备，恢复用新纪元；禁 `X-Workflow-Dispatch-Grant` 与视图头。旧 `VERSION_READ` 仅隔离迁移，失败不回退，不取最新版本 |
| Definition → A10 `EXECUTION_READ` | `phase,read_kind=VERSION,task_id,attempt_id,run_id,execution_epoch,workflow_id,version_id,engine_subject_ref` R（取已验真 Engine 主体） | AT `VersionExecutionReadRequest/Result`；成功另有 `contract_profile,binding`，逐项核对已绑定、当前资格、原双摘要及期限。与 INPUT、治理资格互不替代 |
| Definition → Engine 200 `EngineVersionEnvelope.data` | `workflow_id,version_id` U、`version_no,source_revision` E、`purpose` DEBUG/RELEASE_CANDIDATE、`definition_digest,manifest_digest` D、`created_at` T | Definition 原封存 → Engine 验原版本、修订、用途、双摘要。DEBUG 对应 DEBUG；运行 RELEASE 须核 RELEASE_CANDIDATE 及原获准激活的发布绑定，不能按同名 `purpose` 直接判等或把候选当发布。不返回 `layout`，禁止以 BFF 设计视图或 DEBUG 旧投影补齐 |
| 同上 | `dsl` 对象、`dependency_manifest` 数组、`engine_compatibility.{dsl_schema_version,node_registry_revision,engine_contract_major}` 字符串 | DB/DZ `Version`，以 D 封存 DSL 及确切依赖为权威；Engine 复算双摘要，核编译和处理器兼容，禁止混用 1.0/1.1。1.0 依赖项 `resource_id,version,action` 字符串及 `interface_digest?,artifact_digest?` D；1.1 用 R、必有 `kind` RESOURCE/TOOL_ACTION，后者必有 action，前者禁传 |
| DZ 1.1 条件字段 | `component_locks[].{node_path,type,node_version,contract_digest}`、`node_dependency_keys[].{node_path,dependency_keys}` | 路径 1–9 个原 ID，类型/版本字符串、摘要 D；每个节点一一对应锁及依赖键数组，含空依赖。键项 `kind,resource_id,version,action?` 沿用上述 1.1 依赖判型。按封存版本核归属，1.0 禁传，不将目标字段回灌基础 |
| Engine → 任务中心 A13 `POST /workflow-release-inputs/read` | Body `phase=INPUT_READ,task_id,attempt_id,input_snapshot_ref` R（引用项）、`run_id,workflow_id,version_id` U、`execution_epoch` E | AT `ReleaseInputRequest`；独立正式输入身份、当前绑定及策略核验，不传员工委托、原 grant 或节点令牌。只读无幂等键，失败无部分正文 |
| A13 → Engine 200 | 完整回显；`purpose=RELEASE,definition_digest,manifest_digest` D（摘要项）、`input_values` JSON 对象、`material_refs` 固定 `[]` | AT `ReleaseInputResult`；任务中心原快照 → Engine 逐值比对，按 Schema 纯值保真，禁 `scope`。未准入材料前拒绝带材料受理，历史非空快照 `409001`；数值编码、受众和实际接线待签 |
| A12 `POST /workflow-debug-inputs/read` | 同 A13 请求坐标；响应回显、原双摘要、`contract_profile,input_values`，目标 DEBUG 必有原 `scope` | AT `DebugInputSnapshot` 仅纯值 DEBUG；不与 A13 互用，不用无运行/纪元的旧报文，不加 RELEASE 的材料字段 |
| 任务中心 → Identity `POST /identity/workflow-input-verifications` | 仅 mTLS 核验客户端及通用追踪头，无其他认证头；Body `input_bearer` 32 字节无填充 base64url（43 字符）、`certificate_thumbprint` 实际 Engine 叶证书 SHA-256 小写十六进制（64 字符） | IT `InputIdentityPeerRequest`；按真实 TLS 对端区分 A12/A13，禁自报 audience、员工和幂等键；凭据不进日志。非法 `400001`，错绑/过期/撤权 `403001`，权威不可用 `503002` |
| Identity → 任务中心 200 | `tenant_id,environment_ref,engine_ref,audience` R、`certificate_thumbprint` 原值、`expires_at` T | IT `InputIdentityPeer200`；六项逐值核准，证书/凭据双期限，不返秘密或执行权。I §3.4.2a 受众矩阵只供联调，版本读取使用另行认证，不走输入验真端口 |

版本与输入都核准后才可按原版本编译、校验输入并复核状态、取消、期限、纪元。任一拒绝、超时、未知或摘要不符均不调度。A13 的 `material_refs` 固定空数组与历史材料引用形状分开，不静默丢弃非空值。

### J03 普通 MCP 与受管委托（S §6.5；E §1A、§4.5.2、§4.7；R J03；I §3.4.2；A §5.0.3）

**普通 MCP：** 不增通用路由、平台令牌或默认网关。发布权威为确切 `resource_version_ref,action,profile_revision` 登记 `key_binding`（键位置与范围）、`request_digest_rule`（规范字节和向量）、`lookup_binding`（受信目标、协议、参数、只读或另授权封闭）、`receipt_mapping`（状态、回执、输出、错误映射）、`retention_policy_ref`（覆盖未决期）、`fact_read_permission_ref`（Engine 与任务中心独立许可）。实际 Header、路径、参数载体、错误和期限须由首个资源动作提供；R 仅有测试夹具，不能推定任何通用 MCP 字段。

| 规范化坐标 / 事实 | 来源 → 消费及处置 |
|---|---|
| `run_id,node_execution_id` U、`execution_epoch` E、`invocation_id,resource_version_ref,action,call_key,profile_revision` 原标识、`request_digest` D | Engine 原意图与发布锁定配置 → 实际权威查证 → Engine/任务中心。九项逐值比对，服务不直接回显时须有可验证一一映射；JSON-RPC ID 不代替原业务键，不用当前纪元替换原纪元 |
| `checked_at` T、`state`、`receipt_ref~` 原权威引用 | 实际资源权威 → 两端；COMMITTED 必有原回执及 `output_ref,output_digest` D（摘要项），REJECTED 必有原回执与登记 `failure_class`，NOT_EXECUTED 必有原永久封闭证明且迟到请求不能执行。PENDING/UNKNOWN 允许引用 null，无可推进输出；无可验权威结果不得制造成功响应 |

事实读与结果内容权限独立。超时、空返回、错坐标或撤权不等于未执行；保留 RECOVERY_REQUIRED，不换键重发。真实版本、动作、查证合同、错误映射、保留值及 E §4.5.2 八类故障验收均缺。

**受管委托：** 仅资源明确要求时走 Identity 三阶段，`execution_subject=WORKFLOW`；`binding` 为 9 的任务、尝试、运行、节点、纪元、版本、调用七项，`target` 为 `kind=MCP,resource_version_ref,action,tool_ref`，不收自报租户、环境、员工、受众或任意地址。签发/兑换按原键防重，不续期；验证只读。实际持有者以受信 mTLS、专用凭据及在线证明为准。

| I §3.4.2 路径（POST） | 请求 Body（公共 binding/target 见上） | 成功投影及消费 |
|---|---|---|
| `/identity/runtime-delegations` | Engine `execution_subject,binding,target,authorization_ref` | Identity → Engine：`delegation_ref,execution_subject,binding,target,audience,expires_at,policy_revision`；无令牌，先核 ISSUE |
| `/identity/gateway-token-exchanges` | 同一持有者 `execution_subject,binding,target,delegation_ref,mode=EXCHANGE` | Identity → Engine：`credential_id,access_token,token_type,audience,expires_at,binding,target`；短期凭据只供指定入口，不入日志，旧纪元/撤权拒绝 |
| `/identity/gateway-token-verifications` | 网关 `execution_subject,binding,target,credential_id,holder_proof_ref`；Header `Authorization` 为待验短期 Bearer | Identity → 网关：实际员工归因、`authorization_ref,policy_revision,checked_at,binding,target`；实时 VERIFY，不缓存发送许可 |
| Identity → A10 `ISSUE/EXCHANGE/VERIFY` | §3.3 的 9 请求字段；后两阶段另加 `delegation_ref`，VERIFY 再加 `credential_id` | AT `WorkflowRuntimeEvidence` 回显阶段和节点坐标、资源/动作、工具及 `employee_id,environment_ref,execution_subject_ref,policy_revision,checked_at`。原 `authorization_ref` 从持久委托/凭据取得，任务中心另查 9，不向 Engine 转发上游凭据 |

A10 节点阶段并非 §4 的新增通用证据分支：AT 不回显 `authorization_ref,delegation_ref,credential_id` 或 `expires_at`，不能按全量回显解码；受众由可信绑定核对。AT 的 `action` 为 1–256 字符，9 的 `action` 为 R；对接仅可用无损满足双方约束的原值，超出范围须另评审，禁止截断。MCP `tool_ref` 的必填性依原意图，不能仅靠可选 Schema。原绑定未落账 `409001` 仅可原坐标有限重查，不能放行。

### J04 成果原意图、写入和止写（F §3.2、§4.3–4.5.1；E §4.5.3.1、§4.5.3.3–4；A §5.0.3；O A0 WORKFLOW/RELEASE）

**四阶段双证据。** 成果服务在 CREATE、UPLOAD_PART、COMMIT_ACCEPT、COMMIT_FINAL 各自锁外核验，锁后按本域时钟、原回显、有效窗及围栏复查，两份证据不可替用。E §4.5.3.1 独立只读监听 `POST /workflow-result-intents/verify`（`verifyWorkflowResultIntent`），仅成果专用身份、严格 JSON ≤16 KiB；A10 `ARTIFACT_WRITE_VERIFY` 另验任务中心资格。请求均无幂等键；Engine 200 回显全字段及 `checked_at,expires_at` T，A10 另有 `policy_revision`。租约/截止/撤权、证据缺失或冲突停止，已在途仅查原事实。

| 两端 Body 字段 | 权威 → 消费及分支 |
|---|---|
| Engine `phase`；A10 `phase=ARTIFACT_WRITE_VERIFY,write_phase` | 成果服务实际阶段 → 两端逐阶段验真，`write_phase` 与 Engine `phase` 一致；不得跨段或跨请求复用 |
| `task_id,attempt_id,lease_owner_ref,input_snapshot_ref` R、`run_id,workflow_id,workflow_version_id` U、`execution_epoch` E、`purpose` | 原绑定、实际持有者与纪元 → Engine 原意图及任务中心现时资格；`workflow_version_id` 映射 Start `version_id`，不是成果版本。Engine 允许 DEBUG/RELEASE；A0 首链路与 A10 仅 RELEASE，不据此开放 DEBUG |
| `definition_digest,dependency_manifest_digest,manifest_digest,result_write_digest` D | Engine 登记定义、依赖清单、成果清单、根 JSON 实际字节四类摘要 → 成果服务核对；依赖摘要对应 Start `manifest_digest`，成果清单另算。A10 只核资格和绑定，不能为原字节背书 |
| `submission_key,commit_key` 原键 | Engine 原意图 → 成果服务逐字比对；候选封存键为 `artifact-commit-v1-` 加原提交键 UTF-8 字节 SHA-256 小写十六进制。不得临时生成新键，编码与向量待签 |

**A0 复用结构**（单根 JSON，默认全必填非空；字段按 O 的原名，未明确的标识长度、策略版本编码及状态细分待签）。

| 结构 | 字段、来源和消费 |
|---|---|
| `WriteBinding` | Engine → 成果：上列原坐标和 `definition_digest,dependency_manifest_digest`，另 `source_kind=WORKFLOW,purpose=RELEASE,deadline_at` T、`project_ref~,budget_ref~` 原项目/预算引用；无项目/预算明确 null，不沿用 Start 的省略规则 |
| `Item` / `parts[]` | Engine 原字节 → 成果：`slot=1,name` 字符串、`media_type=application/json,size_bytes` 正整数字节数、`digest` D、`role=ROOT_RESULT,parts` 单项 `{part_no:1,size_bytes,digest}`；非空 ≤1 MiB 且受锁定策略限制，不重新编码或传父版本 |
| `Submission` / `uploads[]` | 成果原批次 → Engine：`submission_id,submission_key,manifest_digest,state,uploads`，状态按 F §4.2；计划项 `slot,upload_id,part_no,size_bytes,digest` 固定原段及期望字节，不代表已上传 |
| `Proof` | 成果不可变证明 → Engine、任务中心：`proof_ref,submission_id,root_result_ref,artifact_refs,manifest_digest,binding_digest,committed_at` T（时间项）；`artifact_refs` 单项 `{id,version_id,digest}`，根引用等于该成果版本，摘要等于 `result_write_digest`；`proof_ref` 不作 `Run.result_ref` |
| `Operation` | 成果封存操作 → Engine：`operation_id,submission_id,status,proof~,failure_code~`，状态 ACCEPTED/VERIFYING/SUCCEEDED/FAILED/RECOVERY_REQUIRED；仅 SUCCEEDED 有原 Proof，仅 FAILED 有登记失败码，未知不推断失败 |
| `FactCoordinates` | 原运行 → 成果 → Engine/任务中心：`task_id,attempt_id,source_kind=WORKFLOW,execution_id,epoch,purpose=RELEASE`；`execution_id=run_id`，`epoch` 原写入纪元，不替换为推进纪元 |

| 方法及相对路径 | 请求 Header / Path / Query / Body | 成功响应及校验 |
|---|---|---|
| POST `/artifact-submissions` | `Idempotency-Key=submission_key`；Body `binding:WriteBinding,manifest_schema_version,storage_policy_ref,manifest_digest` D（摘要项）、`items` 单个 Item | 201 `Submission`，`Location` 原批次；同键现时验权后回原受理、不延期，异参 `409002` |
| GET `/artifact-submissions/{submission_id}` | Path 原批次 ID | 200 `Submission`，只供原写方当前读权，不替代 FACT |
| PUT `/artifact-uploads/{upload_id}/parts/{part_no}` | Path 原上传 ID、段号 1；`Content-Type: application/octet-stream`、`Content-Length` 原字节数、`Content-Digest` RFC 9530 sha-256；Body 原段字节 | 200 `upload_id,part_no,state=VERIFIED,size_bytes,digest`；与原计划逐值匹配，未知不盲写 |
| GET 同一段路径 | 同 Path，无正文 | 200 同字段，`state=PENDING/INTENT/VERIFIED/UNKNOWN`，仅 VERIFIED 证明实际字节验真 |
| POST `/artifact-submissions/{submission_id}/commitments` | Path 原批次；`Idempotency-Key=commit_key`；Body `manifest_digest,binding_digest` D | 202 `operation_id,submission_id,status=ACCEPTED`，`Location` 原成果操作，受理非封存成功；后台最终提交重新取双证据 |
| GET `/artifact-operations/{operation_id}` | Path 成果操作 ID | 200 `Operation`，不能用 Engine 命令 ID；读权失效走独立事实权限 |
| GET `/artifact-commitments` 操作 07 | Query `FactCoordinates,evidence_use=FACT,proof_ref?`；有证明引用时精确查 | 200 原六坐标及 `checked_at,submission~,operation~,proof~,write_closure?`。有批次必有 Submission；未受理封存时操作 null，未证实提交时证明 null，COMMITTED 必须有原 Proof 与成功操作一致；不以 404、空操作推断未写 |

**止写与排空。** 任务中心依据原运行停止事实和写入意图登记唯一不可逆决定，不等待成果排空才签发。Engine → A10 `ARTIFACT_STOP_DECISION_READ` 请求 `phase,task_id,attempt_id,run_id,epoch,purpose,submission_key,commit_key`，成功回显加 `stop_decision_ref` 及公共证据；无决定 `409001`，读不创建决定。成果 → A10 `ARTIFACT_STOP_DECISION_VERIFY` 同坐标、不同 phase，另必带原 `stop_decision_ref`，独立验真，不复用 READ。

- Engine → 成果 `POST /artifact-write-closures`：`Idempotency-Key=stop_decision_ref`，Body `FactCoordinates,submission_key,commit_key,stop_decision_ref`，202 完整回显加 `closure_ref,closed_at` T（时间项）。同原围栏阻止迟到创建及最终提交，即便无批次也落止写；受理不是排空。此候选 202 未列 N §2.1 要求的 `operation_id,status,Location`，须联签明确例外或调整，不自行补造。
- 操作 07 FACT 仅独立关闭读权可回 `write_closure:{closure_ref,stop_decision_ref,submission_key,commit_key,closed_at,state,drained_at~}`。无可信记录省略；DRAINING 时 `drained_at=null`，DRAINED 才有 `closed_at <= drained_at <= checked_at`，全部物理写、旧写者及迟到提交已裁决。原 COMMITTED 与关闭并列。**无批次**仍以六坐标查，可信关闭时 `submission,operation,proof` 三项必须 null，`write_closure` 必有，不能用于 ACCEPTANCE。不能拿 Engine 命令排空字段或授权过期替代成果排空。

### J05 对账、接纳与根终态（E §4.5.3.2–4、§4.8、§4.9.1a；D §2.9；A §5.0.1、§5.0.3、A14；O 接纳保护三项交换；T 终态图）

**任务中心读取 Engine 专用证据。** 复用 2 的 Path，独立 mTLS、受众和对象级读权；请求 Header `X-Workflow-Run-View` 必为下述相应值，无头只取普通 Run，不可降级。未知值或错视图参数 `400003`。两视图均回 `task_id,attempt_id` R、`run_id,workflow_id,version_id` U、`purpose,state,execution_epoch` E（纪元项）、`checked_at` T，来自原主库快照。下列是各自独立增量，不得混入普通详情。

| 视图 / 位置 | 字段与类型 | 权威 → 消费及判定 |
|---|---|---|
| `ACCEPTANCE_EVIDENCE` 200 | `state=SUCCEEDED,proof_epoch` E、`result_ref,proof_ref,terminal_evidence_ref` 原引用、`output_digest` D、`reconciliation_decision_ref~` R、`terminal_committed_at` T | Engine 原终态 → 任务中心；`execution_epoch` 是推进纪元，`proof_epoch` 是原成果纪元。普通提交决定引用 null，对账提交必有原决定，即使纪元相同；跨纪元需明确批准。未成功 `409001`，不返部分证据 |
| `RECONCILIATION_EVIDENCE` Query | `evidence_ref?` 原快照引用 | 任务中心按原决定 → Engine；省略读当前，指定精确读原封存快照，不换最新。可见运行下缺失/已清理 `404002` 为待签例外，须与 E §4.2、X §2 统一适用口径 |
| 对账 200 | `definition_digest,manifest_digest,evidence_digest` D、`deadline_at,read_at` T、`evidence_ref` 原快照引用、`stop_reason~` CANCEL/DEADLINE/FAILURE、`stop_at~` T、`execution_stopped,graph_completed` 布尔、`consumed_decision_ref~` R | Engine 持久停止和原消费 → 任务中心；无停止事实时原因/时间为 null，未消费引用 null。原 `checked_at` 不随重查变化；仅无指定引用的当前一致读可用于核验未消费，`read_at` 不入摘要 |
| 对账 `node_facts[]` | `node_instance_key,node_execution_id` U（执行 ID）、`node_path` 原节点路径、`state` 节点枚举、`epoch` E、`evidence_ref` 原证据引用 | Engine 持久节点 → 任务中心核原策略及实际提交，不能以当前图替换原路径 |
| 对账 `call_facts[]` | `node_instance_key,node_execution_id,execution_epoch,invocation_id,resource_version_ref,action,call_key,request_digest,profile_revision,receipt_ref~,state` | 原运行取外层，其他坐标及五档状态沿用 J03；每个终结分支必有原回执/永久关闭证据，在途或未知可 null。任务中心独立查资源权威，不凭本地发送状态补负证 |
| 对账 `result_intent~` | `epoch,submission_key,commit_key,output_digest,proof_ref~,closure_ref~` | 原写入纪元、两键、原输出摘要及证明/关闭引用 → 任务中心查成果 FACT；仅持久证明从未出站时整体 null，未取得引用为 null。历史缺口不得伪造空数组或无意图 |

**治理策略。** 任务中心 → D §2.9 同版本 GET、四个坐标头同 J02（纪元取对账推进纪元），另必带 `X-Workflow-Version-View: RECONCILIATION_POLICY`，禁旧 grant。Definition → A10 `RECONCILIATION_POLICY_READ` 请求 `phase,caller_workload_id,task_id,attempt_id,run_id,execution_epoch,workflow_id,version_id`；主体取已验真的任务中心专用身份，回显加 `purpose,definition_digest,manifest_digest` 和公共证据。不回调 Engine/Definition，不授执行读权。

D 的 `ReconciliationPolicyEnvelope.data` 为上述六坐标、用途、双摘要、`policy_schema_version`（候选 1.0）、`policies,checked_at`；`policies[]` 按原 `node_path` UTF-8 逐段升序、前缀在先，一节点一项。`failure_policy.{rejected,not_executed}` 为 FAIL_SCOPE/FAIL_GRAPH/FOLLOW_BRANCH/RETRY/UNRESOLVED，`max_retries` 非负安全整数；`ancestor_policies[].{node_path,kind,on_child_failure}` 由内到外列全体祖先，严格前缀，`kind` SUBGRAPH/JOIN/ITERATION/LOOP，传播 FAIL_SCOPE/FAIL_GRAPH/CONTINUE/UNRESOLVED。无祖先为空数组，无法无损解释不得推导失败或重发。DB/DZ 未纳入此视图，不用完整 DSL 或旧策略替代。

**原决定消费。** Engine → A10 `RECONCILIATION_DECISION_READ`：Body `phase,task_id,attempt_id,run_id,execution_epoch`，回显加公共证据及 `decision_ref,expected_state=RECOVERY_REQUIRED,outcome,proof_epoch~,failure_code~,snapshot_ref,snapshot_digest,evidence_refs,evidence_digest`。任务中心锁定原快照和原外部权威证据，Engine 独立核验后在围栏内一次消费。`snapshot_ref/snapshot_digest` 对应原 `evidence_ref/evidence_digest`；决定的 `evidence_digest` 为独立证据集合摘要，不能互换。`evidence_refs[]` 每项 `kind,ref,digest`，类型 MCP/POLICY/ARTIFACT_PROOF/ARTIFACT_CLOSURE，按 kind/ref 排序且无重复，逐项核对原引用及 D。E §4.9.1a 的 JCS 编码、排序、微秒及测试向量待签，不能删除显式 null 或拿测试摘要当事实。

| `outcome` | `proof_epoch` / `failure_code` | 允许消费的事实 |
|---|---|---|
| SUCCEEDED | 原证明纪元 E / null | 原图完成、原成果证明及当前准入一致，无优先取消；不因此直接接纳根任务 |
| FAILED | null / 登记运行码 | 原失败策略足以终止，或已停止、排空且无待接纳成功证据的 RUNNING 截止，后者仅候选 408003 |
| CANCELLED | null / null | 原取消有效且已停、所有在途已裁决；未知副作用不落终态 |

未决、证据矛盾或仍需推进后继均保持 RECOVERY_REQUIRED。A10 在签发事务持久累计 `issued_until`（内部上界，不是响应字段），丢应答仍计入；原取消使非取消决定停刷，只有旧证据严格到期且当前未消费可证才可替换。已消费只查原事实，续期不换决定或证据集合。

**接纳与保护。** 任务中心在原运行绑定时按首次派发前锁定的配置计算 `accept_before`（原 `deadline_at + root_acceptance_grace` 与独立硬截止取早），不随补绑定、重取或首次取证失败延长。已成功未接纳仍是私有成果。

| 操作 | 请求位置与字段 | 成功响应、权威与消费 |
|---|---|---|
| 任务中心 → 成果 GET `/artifact-commitments` | Query `FactCoordinates,evidence_use=ACCEPTANCE,proof_ref` 必填，原 `epoch=proof_epoch` | 200 六坐标、`proof,evidence_ref,version_ids,retention_revision,checked_at,expires_at`；原 Proof、可保护的唯一确切版本数组及保留修订，不是保护或正文许可 |
| 任务中心 → 成果 PUT `/artifact-acceptance-holds/{acceptance_id}` | Path 原 ID 唯一幂等锚；Body `proof_ref,evidence_ref,retention_revision,version_ids,accept_before` | 200 `Hold={acceptance_id,hold_ref,status,proof_ref,version_ids,accept_before}`；原保护 HELD/RELEASED，同参只查现状不续期，异参 `409002`，与清理围栏串行 |
| 任务中心 → 成果 GET 同路径 | 仅原 ID，无 Query/Body | 200 同一 Hold，丢回执按原 ID 查；未知不得换 ID 或接纳 |
| 成果 → 任务中心 A14 GET `/artifact-acceptance-decisions/{acceptance_id}` | Path `acceptance_id`，AC `AcceptanceId` 1–128 字符；独立原决定读身份 | AC `AcceptanceDecisionSnapshot`：`acceptance_id,status,decision~`；UNKNOWN 时 null，终态回 `decision.{task_id,attempt_id,source_kind,purpose,execution_id,epoch,proof_ref,version_ids,hold_ref~,decided_at}`。ACCEPTED 必须同原 hold，CLOSED_WITHOUT_ACCEPTANCE 可无 hold；仅匹配的持久决定可释放，不以 TTL 或根终态替代 |

**阻断差异：** O 要求保护申请前经 A14 验 `PENDING`、原坐标、证明、版本和 `accept_before`。AC 现行路径仅 UNKNOWN/ACCEPTED/CLOSED_WITHOUT_ACCEPTANCE，且 `decision` 缺原截止；AC 的 `x-w1-joint-review.reviewOperation.successData` 已定义 WORKFLOW 候选的 PENDING（必含 `accept_before`、原证明/版本等），但未并入现行路径。UNKNOWN 不能替代 PENDING，不能从保护请求自证截止。须任务中心与成果联签候选接入、时窗及双端校验；新增枚举/必填项影响旧消费者，不静默扩展。单 ID 关闭不等于原运行接纳入口永久关闭；默认不重取。根取消先于接纳则关闭入口，接纳先提交则根成功不改写。资格暂失、保护未知或未决事实保持 RECONCILING；永久不可接纳或截止耗尽且全部事实收口才按 A §5.0.1 裁决根 FAILED。根取消/失败不改写 Engine SUCCEEDED 或私有成果。

## 5. 处置与冻结缺口（J06）

| 核验项 | 处置及兼容影响 |
|---|---|
| 九项固定字段与回显 | 保留原命名、方法、状态和对象读权。业务回显用于原绑定、幂等、围栏、证据一致性，不能删；认证上下文已有的租户、环境、主体不重复增写。`command_kind/kind`、`cancel_decision_ref/decision_ref`、`version_id/workflow_version_id`、`run_id/execution_id`、各域 `manifest_digest` 仅按明确映射比对，不静默改名 |
| 机器表面覆盖与语义校验 | B/Z 同有十项，目标新增批查及 DEBUG 差异；普通详情无证据视图。Schema 不能独立验证授权、原键、跨字段等值、UTC 微秒、int64 上界、历史完整性或不可逆提交。`Idempotency-Key`、`Location` 及游标只能按原用途消费。E §2.0 历史样本不替代 P01–P10 和真实跨域验收 |
| 文档示例 | E 各节请求/响应样本非完整正反矩阵，部分只给请求、未列失败；§2.9 示例 `traceparent: demo_001` 非 W3C。按 N §2.2、§3.1 补写合规追踪、完整状态/头、错误和分支样本属于文档补齐，不改变协议 |
| 待签线规 | E §4.10 的接纳/对账视图、策略读、对账决定、成果 A0 止写与保护、根终态等须对端逐项确认。新增枚举、强制字段、收紧格式或错误语义须先评审、同步双方契约和消费测试；不向九项生产报文写入候选项，不将 10/11 作为正式清单 |
| 生命周期与授权 | E §4.9–4.9.1a、I §3.4.2a：实际工作负载、证书、受众、动作、可信时钟误差、同步与治理时窗、根接纳宽限、事件/游标/回执/未决证据保留、容量退避和候选错误码由权威联签。命令保留至少覆盖重试窗，未决证据不按普通 TTL 清理；测试档数值不是生产默认。缺项不放行 |

## 6. 剩余项补验与联签交接

本节与[设计封版交接 C1–C7、G1–G5](design.md#设计封版与后续交接2026-12-27)及[待决契约落地结论](design.md#待决契约落地结论2026-12-27送审口径不是签认)配套：本轮 API 及流程设计已封版，C1–C7 已收敛为设计侧送审结论与隔离候选，下列实施门禁是后续阶段的交接材料，不因设计封版或送审落地而勾选或关闭。

**J01/J02：首期持久围栏设计已定，实施待签验。** 常规事务开始/发出 COMMIT 前的时钟校验、进程超时和回包均不足以证明不可逆提交严格早于期限。用户确认首期只采用持久围栏，由任务中心、Engine、存储及权限权威签认授权期限和撤权在该生效点的语义；证明先持久登记后请求 A10、全副本同围栏裁决、回执/拒绝事实与裁决原子提交、封闭和待裁决写互斥，以及旧写者和故障转移隔离。不能接受或证明该语义则阻断首期，不切换严格档。严格时限档仅留后续评审，届时须提供实际存储与可信时钟证据，证明所有新写的不可逆提交时刻严格早于正向授权到期（Start 同时早于原运行截止），并在封闭后用权威时间下界覆盖全部已签上界。两档都按原尝试或原决定取证，空查证、人工作业结束、进程时钟或租约过期不能代替完整历史和排空证据。

### J01 首批实施签验顺序（复用 P1-10-30）

依据 Engine §4.9C、引擎专项 §7.4、任务协调 §5.0.3、Identity §4/§4.1 和数据库规范 §4/§5；已确定 PostgreSQL 15+ 独立权威库、短事务和不得持锁访问网络，均是设计输入而非实际拓扑证明。原有运行父行与 `run_operation` 只能覆盖受理后的事实；未有 run_id 的 Start 仍需原尝试父围栏及待裁决记录。首期仅持久围栏，双档报文回放中的 `STRICT` 不作为首期运行或放行证据；终态对账及成果接纳的独立截止不在本次模式选择内。

**已有证据核对（2026-12-27）。** 引擎专项 §7.4、§9.2 的历史隔离库/独立入口记录说明既有运行持久化回归与旧宿主静态配置能力；默认宿主缺真实权威工厂时拒绝启动。[本地部署手册 §2.1](<../../../../deployment/本地部署手册.md>)明确旧全栈命令及探针不能证明现行架构就绪。相关产品验收清单 `P1-10-18`、`26`～`28`、`30`、`31`、`33` 均未测试；本次文档检索未发现本档已获准非生产联验环境、实际全副本/存储切换证明或故障注入授权。历史记录不充作签认、实际部署或测试结果；不启动旧宿主，不读取密钥或业务数据。

**本机隔离联验就绪预检（2026-12-27）。** 根据用户确认的本机非生产联验方向，先检查实际构建入口，不把现有代码反推设计。对当前默认 Engine 构建实际执行 `(cd dashu-ai-services/execution/dashu-workflow-engine && GOTOOLCHAIN=local GOPROXY=off GOSUMDB=off go run ./cmd/workflow-engine --check-assembly)`，退出 1，原始错误为“未装配生产权威适配器，拒绝启动”。`cmd/workflow-engine/main.go` 的 `deploymentAuthorities` 未装配时在读取环境配置、建立连接及监听前退出；本命令未读取凭据或业务数据，未启动服务。数据库只读布局检查 `PYTHONDONTWRITEBYTECODE=1 python3 dashu-ai-services/database/check_layout.py` 通过（13 份空库基线、20 份授权、4 组链接候选、11 份本地候选），只证明文件布局与归属，不证明持久围栏表、跨副本、实际数据库或恢复能力。本次不是 Case 运行，不填测试通过；未具备真实权威及隔离拓扑前不执行故障注入。

| 顺序（均属原 `P1-10-30`，非新增 Case） | 非生产复现点 | 双端必须提供的可核验结果 |
|---|---|---|
| 1 | 两个 Engine 实例在同一原尝试并发首次 Start（尚无 run_id），含同键同参、异参及多键 | 先登记待裁决再 A10；唯一原尝试及原绑定，已提交只回原回执；错键/摘要或待核对均不产生第二运行。 |
| 2 | A10 正向证据持久签发后丢回复，重复核验与原范围停签竞争 | 任务中心每次正向签发的上界及持久顺序，停签后无新签发；迟到回包仍计入原上界，不以响应是否送达判断是否签发。 |
| 3 | 先完成写入裁决再封闭；另一次先封闭再恢复待裁决写 | 第一种保留原状态、原回执、事件或拒绝事实；第二种无业务状态推进或成功回执。均提供同一范围的持久顺序、实际副本及事务确认依据；不能证明时保持 UNKNOWN。 |
| 4 | Identity 权威撤权分别先于 A10、发生于签发后裁决前、晚于裁决；依赖失联 | 撤权后的失效资格不得新准入；签发后在途按事先签认的权限边界处理，已知撤权或无法证明不得新放行；已裁决原事实不改写，独立获准事实读/停止处置仍可用。留撤权提交、在线验权、A10 签发、Engine 裁决及封闭顺序的权威引用；时钟相近不证明因果顺序。 |
| 5 | 分别在登记后、签发后、裁决提交未知及封闭后重启；旧写端复活及获准主库故障转移 | 原围栏、待裁决意图、回执/拒绝事实、墓碑完整，旧主和旧执行端无法越过；证据不足即停止新写及可信负证。记录真实部署修订、主库切换、前后持久水位及旧端拒绝证据。 |
| 6 | 时钟失信、单决定关闭、尝试关闭以及历史缺失的组合 | 核对同一作用域，时间下界覆盖原签发上界且围栏可证才登记排空；单决定不代整尝试；排空后独立重查全部原事实方可对账关闭。缺证留在 DRAINING 或待核对，不重派/清理。 |

**执行门禁。** 联验负责人先确认获准非生产环境及故障注入范围（暂停实例、丢响应、撤权、切换主库/恢复旧写端、时钟故障）、隔离测试主体、服务/契约修订、两个或以上实际 Engine 副本及存储切换/恢复拓扑、可信时钟及权威日志/审计证据访问方式。先完成实施边界签认再执行，不触达生产、不使用真实业务正文或员工凭据。证据逐项记录 Case、子场景、运行批次、脱敏原尝试/决定及请求摘要、A10 原签发和封闭时间对、Engine 原裁决和封闭证据、两端观察结果及权威来源引用；未知、未执行或故障注入未获准必须保留为阻断。`write_scope_empty:true` 或 `start_drained_at` 仍只按各自特殊条件消费，不能代替全副本证明。首批通过后依次验 `P1-10-26`（丢 202 查证）、`28`（取消/恢复竞态）、`31`（未绑定取消）、`33`（截止/负证）；再验 J02 `27`（独立版本/输入读权），并衔接 `18`、`22` 的真实接管和外部发送围栏，不把 J01 回执当外部发送授权。所有 Case 仍为未测试，静态设计不填造实际运行标识或结果。

**J03：业务权威资料仍缺。** 资源发布机器稿的 `res-v1/demo/rev-1` 是五档测试夹具，不是运行端点或已获准资源；控制面样例 `orders.read` 亦非 W1 准入证据。请资源发布权威交获准非生产环境和生效绑定、确切 `resource_version_ref,action,profile_revision`、原键绑定、请求摘要规则、查证/回执映射、事实读权和保留策略引用；请业务资源方交对应的独立查证契约、脱敏五档原回执，以及请求未达、丢回复、重复、迟到、撤权与清理等原故障记录。不得提交密钥或旧令牌，不沿普通 MCP 直调路径默认兑换节点委托。

**J04/J05：A0 评审材料已补齐，权威联签和接纳联验仍缺。** [A0 独立评审稿](../2026-12-28-implement-unified-artifact-service/api.md)是新编材料，不是历史原稿、全域线规或上线证明；该稿已于 2026-12-28 按设计交付封版归档，归档不等于契约冻结、实施准入或生产放行。其 OpenAPI 3.1 列 14 个正式设计目录操作和 3 个私有候选，全部默认禁用。与 [Engine W1 单根 JSON 子集](openapi.artifact-workflow-w1-review.yaml)对照，10 个候选动作的方法、路径、成功状态及 30 个 W1 Schema 结构一致；A0 自带 34 组样本复验通过（15 接受、19 拒绝）。Engine 子集 `paths` 仍为空，不复制任务中心 A14。四个写入阶段分别核对 Engine 原意图和 A10 当前资格；关闭 202 只表示止写受理，无批次 `FACT` 要求批次、操作和证明均为 null，且有可信关闭记录。`ACCEPTANCE` 只是取证，新建保护仍须查 A14 原 `PENDING`、证明、版本及原截止，释放只认同一原决定的持久终态。后续由成果和任务中心按 [A0 F01–F02](../2026-12-28-implement-unified-artifact-service/tasks.md) 联签 WORKFLOW A14、原截止与释放、关闭 202 回执口径、清单版本/编码及真实登记，并提供排空、保护与接纳实证；不把评审稿等同于权威归档。

**J04/J05：共享路由不得混用两个候选档。** [Harness Worker 归档](../2026-12-27-harness-worker-api/tasks.md)仅覆盖 BACKGROUND 文档候选，不是完整 A0 或 WORKFLOW 联签证据。依据成果 API 的 WORKFLOW/RELEASE 与 BACKGROUND 两节，复用路由时先按真实调用方身份、专用受众及原绑定确定候选档，再核对报文；`source_kind`、字段形状及段状态不选择身份，不允许错档后退回另一支。

| 共享交换 | 离线判别结果 |
|---|---|
| `POST /internal/v1/artifact-submissions` | WORKFLOW 的原运行绑定及 `ROOT_RESULT`、BACKGROUND 的原领取绑定及 `PRIMARY` 各自通过本档、被对端拒绝；混入 `claim_id` 的 WORKFLOW 报文两档均拒绝。样例清单版本只用于形状回放，不锁定 WORKFLOW 线上类型。 |
| `GET /internal/v1/artifact-uploads/{upload_id}/parts/{part_no}` | 同一个 `PENDING` 状态，WORKFLOW 返回清单期望长度和摘要，BACKGROUND 两字段为 null；交叉档互拒。`VERIFIED` 报文形状两档均可通过，不能据此判定来源或替代实际字节验证。 |
| `GET /internal/v1/artifact-commitments` | 带关闭记录的无批次 FACT 通过 WORKFLOW，不通过 BACKGROUND。两档的 `ACCEPTANCE` 都要求 `proof_ref`；缺参反例被 WORKFLOW `CommitmentQuery` 拒绝，但 BACKGROUND 机器稿的逐参数 Schema 未编码该条件（只有操作说明）。真实验收须断言按本档拒绝缺参，不把逐参数通过当成有效取证；本变更不修改 Worker 候选稿。 |

候选稿 `x-cross-profile-review` 内 7 份报文逐一对两个 Schema 执行，14 个断言全部符合预期（7 接受、7 拒绝）；另验证 `ACCEPTANCE` 缺参差异。形状核验不证明真实身份、阶段资格、关闭、排空或接纳。

**J05：A14 原决定与保护的成对回放。** 成果候选 `x-acceptance-interop-review` 直接定位任务协调机器稿的候选 `successData`，不复制 A14 Schema。12 组成对样本各自的报文形状均通过；按原坐标、ID、证明、版本集合、原截止、证据有效期或保护引用复核后，3 组满足相应门禁、9 组被拦截。另确认候选 `PENDING` 缺原截止时被候选 Schema 拒绝，而完整候选 `PENDING` 不被现行 `AcceptanceDecisionSnapshot` 接受，不能静默并入现行路径。

| 消费门禁 | 成对验证结果 |
|---|---|
| 新建保护 | 只有原 `PENDING`、原六坐标、原证明/版本、申请与证据及原截止都相符且尚在窗口内的样本通过。UNKNOWN、擅改截止、恰到截止、错纪元及证据先过期均阻断。已存在的幂等读回不是新建，仍仅查原 ID。 |
| 释放原保护 | 通过两种样本：查到精确 `ACCEPTED`（查询可晚于原截止）、查到同一原绑定的持久关闭且原 `hold_ref` 为 null（关闭后才查到原保护）。错保护引用、错版本集合、PENDING、UNKNOWN 均阻断；允许释放不是允许接纳或重开。 |
| 版本集合形状与原值分开核对 | 隔离 A14 `WORKFLOW/RELEASE` 候选和成果 `VersionSet` 均要求单个成果版本 UUID。历史上的不透明版本 ID 已不通过该候选；改用另一个合法 UUID 后，报文形状仍通过，但不得释放原保护。活动 A14 和其他来源不变；不重写版本值，必须与原证明及保护精确比对。 |

| 真实联验入口 | 最小证据与失败判据 |
|---|---|
| 任务中心、Engine、存储和权限 | 使用登记的非生产身份和全副本拓扑；注入过期前后、锁等待、A10/提交/202 丢回执、重启、故障转移与旧副本、取消/恢复先后顺序。保存原尝试、决定、纪元、权威时间上下界和持久事实；错坐标或提交不可证一律不能制造负证、重派或清理。 |
| Definition、任务中心和 Identity | 按调用方验证四坐标、视图头禁传、执行响应无布局、纯值输入和绑定前最小投影；以匹配和错档的已登记非生产主体验过期、撤权及依赖故障。只留脱敏的登记标识与拒绝证据，不留凭据。 |
| MCP 业务方和 Engine | 按获准的真实资源版本/动作，核对 Engine 与任务中心对同一原坐标的权威回执。`PENDING/UNKNOWN` 必须保持待核对；只有原键闭合且无迟到执行的权威证据才能认定 `NOT_EXECUTED`。 |
| 成果、Engine 和任务中心 | 同一尝试验证四阶段双证据、无批次止写与有/无批次排空、原封存回执丢失、`HELD` 丢回执、迟到保护和已成功未接纳。空查询、关闭受理、Engine `SUCCEEDED`、`PENDING/UNKNOWN` 或 TTL 均不得直接触发接纳或释放。 |

**复验边界。** 未访问真实服务。现有 `check_task_api.py` 已能读取新编 A0，Definition 对端也已按当前头组合及 `EngineVersionEnvelope` 核对。另按控制面 V1.0.10 第 17 项 `recordClaimEvent` 的领取事件线规同步控制面交接评审稿的 `ClaimEvent`，补回 `STARTED` 序号 1、`PROGRESS` 序号至少 2 的单报文约束；不改变公开基线，也不把连续性校验移入 Schema。只读总检查复跑结果：任务中心静态差异 0、对端静态差异 0，W1 单根 JSON / WORKFLOW A14 隔离候选差异 0，目录 74/74。退出码仍为 1，原因是 11 组明确列出的联签／冻结阻断，不是上述静态差异；未修改检查器或使用 `--sync`，该结果不等于生产接线或联验。

## 7. J01 可信负证和未绑定取消的成对回放

依据 E §4.5.1、§4.9B–C 与 A §5，先用 B/Z 的 `OriginalFactQuery` 和对应 `DispatchFact` 或 `CommandFact`、AT 的 `DispatchFactAuthorizationResult` 分别验证形状，再比对原查询、A10 授权回显及 Engine 事实。下列 `context` 是联验夹具模拟的证据条件，不是接口字段或可接受的调用方声明。两份 Engine 机器稿的部署契约档与 `STRICT`/`FENCE` 的提交模式相互独立，不从报文猜档。历史静态样本仍保留两种提交模式；W1 首期仅评审启用 `FENCE`，`STRICT` 样本用于后续设计回归，不是首期放行证据。

| 回放结果 | 允许的下一步 |
|---|---|
| `UNSTARTED` | 仅按原尝试未启动收口；不发取消命令、不重用原尝试，不直接授权新派发。 |
| `REASSESS_DECISION` | 只有针对原决定的可信 `NOT_RECORDED` 才能进入重新裁决；不得重用已封闭的决定或把原运行直接判为取消。 |
| `START_DRAINING` | 仅持久围栏档、在未绑定取消且不再需要签发其他决定时允许封闭整尝试。随后必须按原坐标重查，不能因 `start_drained_at` 收口。 |
| `RECONCILING` | 保留未决及原证据，不重派、不清理。包括只剩历史受理墓碑、授权范围串档、时间证据矛盾或有缺口。 |
| `UPPER_BOUND_PENDING` | 等值规则尚未联签时继续 `RECONCILING`。候选签认后，严格档按权威时间下界不早于原决定的签发上界比较；等值且同一决定停签、历史完整并可证从未提交、无迟到写时，才允许 `REASSESS_DECISION`。仅时钟等值不是负证，也不证明尝试级排空。 |

```yaml
j01_review:
  context: &j01_context
    history_complete: true
    never_committed: true
    no_late_commit_proven: true
    no_engine_registration: false
    no_issued_grant: false
    unbound_cancel: true
    other_decision_needed: false
    all_starts_decided: true
    shared_start_gate_proven: true
    authority_lower_at: '2026-12-27T09:00:12.000001Z'
  attempt_query: &j01_attempt {task_id: task-review, attempt_id: attempt-review}
  command_query: &j01_command
    <<: *j01_attempt
    run_id: '123e4567-e89b-12d3-a456-426614174000'
    command_kind: CANCEL
    decision_ref: decision-review
  attempt_auth: &j01_auth
    <<: *j01_attempt
    phase: DISPATCH_FACT_READ
    reader_subject_ref: coordinator-review
    contract_profile: BASELINE
    policy_revision: policy-review
    checked_at: '2026-12-27T09:00:07Z'
    expires_at: '2026-12-27T09:00:16Z'
    binding:
      workflow_id: '123e4567-e89b-12d3-a456-426614174001'
      version_id: '123e4567-e89b-12d3-a456-426614174002'
      definition_digest: &j01_digest 'sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa'
      manifest_digest: *j01_digest
      input_snapshot_ref: snapshot-review
      purpose: RELEASE
      release_ref: release-review
      dispatch_grant_ref: grant-review
      deadline_at: &j01_deadline '2026-12-27T09:00:10Z'
  attempt_closed: &j01_attempt_closed
    <<: *j01_auth
    write_closed_at: &j01_closed '2026-12-27T09:00:06Z'
    write_expires_upper_at: &j01_upper '2026-12-27T09:00:12Z'
  command_closed: &j01_command_closed
    <<: [*j01_command, *j01_attempt_closed]
  not_accepted: &j01_not_accepted
    <<: *j01_attempt
    status: NOT_ACCEPTED
    receipt: null
    binding: null
    checked_at: *j01_deadline
  not_recorded: &j01_not_recorded
    <<: *j01_command
    status: NOT_RECORDED
    receipt: null
    expected_execution_epoch: null
    checked_at: '2026-12-27T09:00:14Z'
  cases:
    - &j01_strict_start
      id: strict-start-at-deadline
      mode: STRICT
      query: *j01_attempt
      auth: *j01_auth
      fact: *j01_not_accepted
      context: *j01_context
      expected: UNSTARTED
    - {<<: *j01_strict_start, id: start-before-deadline, fact: {<<: *j01_not_accepted, checked_at: '2026-12-27T09:00:09.999999Z'}, expected: RECONCILING}
    - {<<: *j01_strict_start, id: start-no-all-replica-proof, context: {<<: *j01_context, no_late_commit_proven: false}, expected: RECONCILING}
    - {<<: *j01_strict_start, id: prior-acceptance-tombstone, fact: {<<: *j01_not_accepted, status: ACCEPTED_EVIDENCE_EXPIRED}, context: {<<: *j01_context, never_committed: false}, expected: RECONCILING}
    - &j01_fenced_start
      <<: *j01_strict_start
      id: fenced-start-attempt-sealed
      mode: FENCE
      auth: *j01_attempt_closed
      fact: &j01_start_sealed {<<: *j01_not_accepted, checked_at: '2026-12-27T09:00:14Z', write_sealed_at: '2026-12-27T09:00:09Z'}
    - {<<: *j01_fenced_start, id: command-seal-cannot-close-attempt, auth: *j01_command_closed, expected: RECONCILING}
    - {<<: *j01_fenced_start, id: seal-after-fact-check, fact: {<<: *j01_start_sealed, write_sealed_at: '2026-12-27T09:00:14.000001Z'}, expected: RECONCILING}
    - &j01_empty_start
      <<: *j01_fenced_start
      id: empty-scope-with-no-registration-or-grants
      auth: {<<: *j01_attempt_closed, write_expires_upper_at: *j01_closed}
      fact: {<<: *j01_not_accepted, write_scope_empty: true}
      context: {<<: *j01_context, no_engine_registration: true, no_issued_grant: true}
    - {<<: *j01_empty_start, id: empty-scope-with-prior-grant, auth: *j01_attempt_closed, context: {<<: *j01_context, no_engine_registration: true}, expected: RECONCILING}
    - &j01_preview
      <<: *j01_fenced_start
      id: unbound-cancel-precheck-only
      auth: *j01_auth
      fact: {<<: *j01_not_accepted, status: UNKNOWN, start_drained_at: *j01_deadline}
      expected: START_DRAINING
    - {<<: *j01_preview, id: precheck-still-needs-a-decision, context: {<<: *j01_context, other_decision_needed: true}, expected: RECONCILING}
    - &j01_strict_command
      id: strict-command-past-issuer-upper
      mode: STRICT
      query: *j01_command
      auth: *j01_command_closed
      fact: *j01_not_recorded
      context: *j01_context
      expected: REASSESS_DECISION
    - {<<: *j01_strict_command, id: strict-command-at-issuer-upper, context: {<<: *j01_context, authority_lower_at: *j01_upper}, expected: UPPER_BOUND_PENDING, expected_if_equality_signed: REASSESS_DECISION}
    - {<<: *j01_strict_command, id: strict-command-before-issuer-upper, context: {<<: *j01_context, authority_lower_at: '2026-12-27T09:00:11.999999Z'}, expected: RECONCILING}
    - {<<: *j01_strict_command, id: strict-command-at-upper-without-replica-proof, context: {<<: *j01_context, authority_lower_at: *j01_upper, no_late_commit_proven: false}, expected: RECONCILING}
    - {<<: *j01_strict_command, id: fenced-command-with-original-seal, mode: FENCE, fact: {<<: *j01_not_recorded, write_sealed_at: '2026-12-27T09:00:13Z'}}
    - {<<: *j01_strict_command, id: fenced-command-missing-engine-seal, mode: FENCE, expected: RECONCILING}
```

**前次复验。** 基础档和目标档分别通过 16 组报文形状及消费断言；每档 3 组可按原尝试未启动收口、2 组可重新裁决原命令、1 组只可进入排空、9 组继续待核对、1 组因严格档上界相等留待联签。另按原 Schema 验证：A10 单个封闭时间、负证携带 `start_drained_at`、命令模式携带 `start_drained_at`，以及两种围栏证明混用均被拒绝。

**本次边界复验。** 严格档在上界前、等值、上界后和等值但缺全副本约束四种情形，分别按签认前、模拟签认后回放，基础档与目标档合计 16 个断言通过。只有证据齐全的等值样本会随签认改变门禁，本次不改变实际签认状态。

**首期设计选型同步复验（2026-12-27）。** 持久围栏本地设计已选定，严格档不启用；本次未改变机器报文字段或重跑上述样本。引擎专项、总体、控制面专项及任务中心专项合计 51 张 Mermaid 图解析通过（含流程图，不是浏览器渲染）；双档 OpenAPI 3.1 验证通过，操作数仍为 10/11；OpenSpec 严格校验通过，任务仍为 7/11；任务中心目录 74/74、W1/A14 候选及双端静态差异均为 0，总检查因原 11 组联签/冻结阻断仍退出 1。

以上仅回放本地契约和消费断言，不证明任何签发、排空、主库时间、全副本提交约束或故障转移行为。`write_closed_at`/`write_expires_upper_at` 不替代 `writes_drained_at`/`reconciliation_closed_at`，任何样本都不授清理权。

## 8. J03 普通 MCP 原调用证据消费回放

依据 E §4.5.2、§4.5.3.4、§4.8 和 R §J03，复用资源发布 `x-w1-joint-review.normalizedLookupInput`、`normalizedLookupFact` 的五档测试夹具，以及 Engine 两档 `RECONCILIATION_EVIDENCE` 候选的 `call_facts` 条目 Schema。查证端先锁定原发布修订和历史传输映射，再核验权威来源、独立事实读权及九项原坐标。Engine 快照只提供事实索引：条目的原 `run_id` 来自外层，`node_instance_key` 来自 Engine 持久节点，不向原业务方补传；快照不带原结果摘要、失败分类或业务正文，也不能代替权威查证。`context` 仅表示联验时需要独立取证的条件，不是请求或回执字段。

| 回放结果 | 允许的下一步 |
|---|---|
| `KEEP_RECONCILING` | 原调用继续待核对。无权威结果时不伪造规范化成功报文；空返回、超时、状态码、终端工具名、请求 ID 或固定 TTL 均不能证明未执行。 |
| `RECORD_COMMITTED` / `RECORD_REJECTED` | 记录确切原纪元的已提交/已拒绝事实。只有已登记的安全失败分类且无未决副作用才接受 `REJECTED`。两者均不自动授权后继节点、重放或终态决定。 |
| `ORIGINAL_FACT_ALREADY_RECORDED` | 同一原回执再次到达只核对已登记原事实，不新增发送，不补第二次消费。 |
| `RECORD_FACT_WITHOUT_OUTPUT` | 有权读原事实但无权或无法读取结果正文时只登记回执和原引用，不以摘要生成正文或推进后继。 |
| `MAY_REASSESS_WITH_CLOSURE` | 只有权威永久封闭原键且能阻止迟到执行，才允许任务中心另作治理决定。纯读不得隐式封闭，W1 HTTP Resume 不适用。 |
| `RECHECK_EVIDENCE_SET` | 快照与权威原回执不一致时保留原索引及事实，重新核对并选定确切证据集。不以新快照替换已锁定决定的证据，也不直接消费旧决定。 |

```yaml
j03_review:
  original: &j03_original
    run_id: '00000000-0000-4000-8000-000000000001'
    node_execution_id: '00000000-0000-4000-8000-000000000002'
    execution_epoch: '1'
    invocation_id: inv-1
    resource_version_ref: res-v1
    action: demo
    call_key: key-1
    request_digest: 'sha256:44136fa355b3678a1146ad16f7e8649e94fb4fc21fe77e8310c060f61caaff8a'
    profile_revision: rev-1
  context: &j03_context
    locked_profile_available: true
    source_mapping_verified: true
    independent_fact_read: true
    terminal_receipt_verified: true
    authority_evidence_current: true
    current_execution_authorized: true
    current_execution_epoch: '2'
    output_readable: true
    no_unresolved_side_effect: true
    registered_failure_class: demo-terminal-review
    permanent_close_blocks_late_calls: false
    lookup_caused_closure: false
  facts:
    committed: &j03_committed
      <<: &j03_fact
        <<: *j03_original
        checked_at: '2026-12-27T02:00:00.000000Z'
      state: COMMITTED
      receipt_ref: receipt-review
      output_ref: output-review
      output_digest: 'sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa'
    rejected: &j03_rejected
      <<: *j03_fact
      state: REJECTED
      receipt_ref: failure-review
      failure_class: demo-terminal-review
    closed: &j03_closed
      <<: *j03_fact
      state: NOT_EXECUTED
      receipt_ref: closure-review
    pending: &j03_pending {<<: *j03_fact, state: PENDING, receipt_ref: null}
    unknown: &j03_unknown {<<: *j03_fact, state: UNKNOWN, receipt_ref: null}
  cases:
    - {id: request-not-arrived-and-lookup-empty, fact: null, expected: KEEP_RECONCILING}
    - {id: authority-unavailable-no-fabricated-reply, fact: null, expected: KEEP_RECONCILING}
    - {id: committed-snapshot-is-not-a-resource-receipt, fact: null, snapshot_fact: *j03_committed, expected: KEEP_RECONCILING}
    - {id: in-flight-pending, fact: *j03_pending, expected: KEEP_RECONCILING}
    - {id: authority-returns-unknown, fact: *j03_unknown, expected: KEEP_RECONCILING}
    - {id: response-lost-matching-old-epoch-commit, fact: *j03_committed, expected: RECORD_COMMITTED}
    - {id: duplicate-original-receipt, fact: *j03_committed, recorded_receipt: receipt-review, expected: ORIGINAL_FACT_ALREADY_RECORDED}
    - {id: late-request-blocked-by-permanent-key-closure, fact: *j03_closed, context: {<<: *j03_context, permanent_close_blocks_late_calls: true}, expected: MAY_REASSESS_WITH_CLOSURE}
    - {id: negative-label-without-late-request-fence, fact: *j03_closed, expected: KEEP_RECONCILING}
    - {id: reject-implicit-closure-from-read, fact: *j03_closed, context: {<<: *j03_context, permanent_close_blocks_late_calls: true, lookup_caused_closure: true}, expected: KEEP_RECONCILING}
    - {id: execution-revoked-fact-read-remains, fact: *j03_committed, context: {<<: *j03_context, current_execution_authorized: false}, expected: RECORD_COMMITTED}
    - {id: fact-read-revoked-even-with-receipt, fact: *j03_committed, context: {<<: *j03_context, independent_fact_read: false}, expected: KEEP_RECONCILING}
    - {id: immutable-output-unreadable, fact: *j03_committed, context: {<<: *j03_context, output_readable: false}, expected: RECORD_FACT_WITHOUT_OUTPUT}
    - {id: authoritative-registered-rejection, fact: *j03_rejected, expected: RECORD_REJECTED}
    - {id: unregistered-failure-class, fact: {<<: *j03_rejected, failure_class: other-review}, expected: KEEP_RECONCILING}
    - {id: rejection-still-has-unresolved-side-effect, fact: *j03_rejected, context: {<<: *j03_context, no_unresolved_side_effect: false}, expected: KEEP_RECONCILING}
    - {id: expired-authority-evidence, fact: *j03_committed, context: {<<: *j03_context, authority_evidence_current: false}, expected: KEEP_RECONCILING}
    - {id: original-profile-unavailable-no-fallback-to-latest, fact: *j03_committed, context: {<<: *j03_context, locked_profile_available: false}, expected: KEEP_RECONCILING}
    - {id: snapshot-and-authority-disagree, fact: *j03_committed, snapshot_fact: {<<: *j03_committed, receipt_ref: snapshot-other}, expected: RECHECK_EVIDENCE_SET}
    - {id: copied-request-is-not-verified-source, fact: *j03_committed, context: {<<: *j03_context, source_mapping_verified: false}, expected: KEEP_RECONCILING}
  coordinate_replacements:
    run_id: '00000000-0000-4000-8000-000000000011'
    node_execution_id: '00000000-0000-4000-8000-000000000012'
    execution_epoch: '2'
    invocation_id: inv-other
    resource_version_ref: res-other
    action: action-other
    call_key: key-other
    request_digest: 'sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb'
    profile_revision: rev-other
```

**复验结果。** 20 组消费断言和 40 次双档快照形状检查均通过，其中 13 组须保留待核对。另将九项原坐标分别替换在权威回执侧与 Engine 快照侧，18 个字段形状合法但不匹配的反例均被拦截，包括以当前纪元替换原纪元。双档均拒绝在快照条目中夹带原结果引用与摘要；发布夹具拒绝用快照条目冒充完整提交回执，也拒绝缺少关闭引用的 `NOT_EXECUTED`。

所有样本的发送侧期望均为不自动发送、不换键、不消费后继；上表的治理入口也不是执行许可。本回放不锁定实际 MCP 协议、传输错误码、授权或保留期限，不代替首个真实动作及八类故障联验。

## 9. J02 RELEASE 版本与纯值输入的组合读回

依据 E §4.5.1、§4.9A，D §2.9，A §5.0.3.1 及 I §3.4.2a，对同一原 RELEASE 运行回放以下门禁。使用 DB/DZ 的 `ENGINE_EXECUTION_READ` 四头和 `EngineVersionEnvelope`，AT 的 A10 `VersionExecutionReadRequest/Result`、A13 `ReleaseInputRequest/Result`，以及 IT/AT 的 `InputIdentityPeer200`；不以 GET 的联合成功 Schema 代替按角色检查。`context` 是离线证据假设，`cases.set` 按 JSON Pointer 替换夹具字段，`append_header` 保留真实重复头形态。样本不携带 Bearer；证书摘要和受众仅为测试值，双摘要是比较用标记，不是 DSL 的规范化摘要向量。

| 阶段 | 消费规则 |
|---|---|
| `BEFORE_READ` / `VERSION_HEADERS` | 必须先联签接入并持久绑定；按已验真的 Engine 身份验四个执行头，不允许重复头、旧 grant 或治理视图头，不以失败切换授权链。 |
| `VERSION_AUTH` / `VERSION_SHAPE` / `VERSION_BINDING` | Definition 验 A10 外层回显、内层完整原绑定、锁定契约档及有效期；Engine 按角色拒绝任何 `layout`，比对两级版本坐标及原双摘要。`RELEASE_CANDIDATE` 说明版本可供发布，不等于原发布已激活；须另查原绑定中的发布资格。内层历史 grant 引用只用于比对，不作当前凭据，也不要求原派发时间仍有效。 |
| `IDENTITY` / `INPUT_AUTHORITY` / `INPUT_SHAPE` / `INPUT_BINDING` / `INPUT_VALUES` | A13 用独立 RELEASE 身份，回显须匹配真实 TLS 叶证书、租户、环境、Engine、受众和当前时窗。仅收原快照的 `RELEASE` 纯值：双摘要、运行/纪元等逐项匹配，`material_refs=[]`，按封存输入类型验真，不将字符串转成数字。失败不回部分输入、不读缓存、不退回 DEBUG。 |
| `FINAL_FENCE` / `READBACK_GATE_PASSED` | 两次在线读取均成功后，再检查当前纪元、执行资格、取消和原截止。后者只表示通过本次模拟的调度前门禁，不代表节点可跳过逐次验权或立即发送。 |

```yaml
j02_review:
  context:
    joint_access_enabled: true
    binding_confirmed: true
    original_release_active: true
    a13_authority_available: true
    execution_authorized_after_reads: true
    cancelled_after_reads: false
    current_execution_epoch: '2'
    original_dispatch_expired_at: '2026-12-27T09:00:01Z'
    version_read_at: '2026-12-27T09:00:03Z'
    input_return_at: '2026-12-27T09:00:04Z'
    schedule_check_at: '2026-12-27T09:00:05Z'
  coordinates: &j02_execution
    task_id: task-review
    attempt_id: attempt-review
    run_id: &j02_run '00000000-0000-4000-8000-000000000001'
    workflow_id: &j02_workflow '00000000-0000-4000-8000-000000000002'
    version_id: &j02_version '00000000-0000-4000-8000-000000000003'
    execution_epoch: '2'
  headers:
    - [X-Workflow-Task-ID, task-review]
    - [X-Workflow-Attempt-ID, attempt-review]
    - [X-Workflow-Run-ID, *j02_run]
    - [X-Workflow-Execution-Epoch, '2']
  original: &j02_original
    workflow_id: *j02_workflow
    version_id: *j02_version
    definition_digest: &j02_definition_digest 'sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa'
    manifest_digest: &j02_manifest_digest 'sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb'
    input_snapshot_ref: snapshot-review
    purpose: RELEASE
    deadline_at: '2026-12-27T09:00:10Z'
    dispatch_grant_ref: original-grant-review
    release_ref: activated-release-review
  version_request: &j02_version_request
    <<: *j02_execution
    phase: EXECUTION_READ
    read_kind: VERSION
    engine_subject_ref: engine-review
  version_auth:
    <<: *j02_version_request
    contract_profile: BASELINE
    binding: *j02_original
    policy_revision: policy-review
    checked_at: '2026-12-27T09:00:02Z'
    expires_at: '2026-12-27T09:00:08Z'
  version_response:
    code: 0
    message: success
    data:
      workflow_id: *j02_workflow
      version_id: *j02_version
      purpose: RELEASE_CANDIDATE
      version_no: '1'
      source_revision: '1'
      definition_digest: *j02_definition_digest
      manifest_digest: *j02_manifest_digest
      created_at: '2026-12-27T08:59:00Z'
      dsl:
        schema_version: '1.0'
        workflow_id: *j02_workflow
        inputs: {limit: {type: integer, required: true}}
        outputs: {}
        policy: {}
        nodes: [{id: review, type: review-node, node_version: '1'}]
        edges: []
      dependency_manifest: []
      engine_compatibility: {dsl_schema_version: '1.0', node_registry_revision: review-registry, engine_contract_major: '1'}
  identity_binding: &j02_identity
    tenant_id: tenant-review
    environment_ref: env-review
    engine_ref: engine-review
    audience: 'dashu-task:INPUT_READ:RELEASE'
    certificate_thumbprint: dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd
  identity_response:
    code: 0
    message: success
    data: {<<: *j02_identity, expires_at: '2026-12-27T09:00:08Z'}
  input_request: &j02_input_request
    <<: *j02_execution
    phase: INPUT_READ
    input_snapshot_ref: snapshot-review
  input_response:
    <<: *j02_input_request
    purpose: RELEASE
    definition_digest: *j02_definition_digest
    manifest_digest: *j02_manifest_digest
    input_values: {limit: 2}
    material_refs: []
  cases:
    - {id: bound-release-after-original-dispatch-expired, expected: READBACK_GATE_PASSED}
    - {id: before-binding, set: {/context/binding_confirmed: false}, expected: BEFORE_READ}
    - {id: joint-access-not-enabled, set: {/context/joint_access_enabled: false}, expected: BEFORE_READ}
    - {id: do-not-fall-back-to-old-grant, set: {/headers: [[X-Workflow-Dispatch-Grant, original-grant-review]]}, expected: VERSION_HEADERS}
    - {id: execution-with-governance-view, append_header: [X-Workflow-Version-View, RECONCILIATION_POLICY], expected: VERSION_HEADERS}
    - {id: duplicate-lower-case-execution-epoch, append_header: [x-workflow-execution-epoch, '2'], expected: VERSION_HEADERS}
    - {id: a10-inner-version-mismatch, set: {/version_auth/binding/version_id: '00000000-0000-4000-8000-000000000004'}, expected: VERSION_AUTH}
    - {id: version-auth-expires-at-read, set: {/version_auth/expires_at: '2026-12-27T09:00:03Z'}, expected: VERSION_AUTH}
    - {id: layout-null-is-still-layout, set: {/version_response/data/layout: null}, expected: VERSION_SHAPE}
    - {id: empty-layout-is-still-layout, set: {/version_response/data/layout: {}}, expected: VERSION_SHAPE}
    - {id: debug-is-not-release-version, set: {/version_response/data/purpose: DEBUG}, expected: VERSION_BINDING}
    - {id: release-candidate-without-activated-original-release, set: {/context/original_release_active: false}, expected: VERSION_BINDING}
    - {id: definition-manifest-digest-drift, set: {/version_response/data/manifest_digest: *j02_definition_digest}, expected: VERSION_BINDING}
    - {id: debug-audience-cannot-read-release-input, set: {/identity_response/data/audience: 'dashu-task:INPUT_READ:DEBUG'}, expected: IDENTITY}
    - {id: trusted-response-for-other-leaf-certificate, set: {/identity_response/data/certificate_thumbprint: eeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee}, expected: IDENTITY}
    - {id: identity-expires-at-input-return, set: {/identity_response/data/expires_at: '2026-12-27T09:00:04Z'}, expected: IDENTITY}
    - {id: input-authority-unavailable-do-not-use-previous-response, set: {/context/a13_authority_available: false}, expected: INPUT_AUTHORITY}
    - {id: history-snapshot-has-material-do-not-silently-drop, set: {/input_response/material_refs: [material-review]}, expected: INPUT_SHAPE}
    - {id: input-echo-is-prior-epoch, set: {/input_response/execution_epoch: '1'}, expected: INPUT_BINDING}
    - {id: input-definition-digest-drift, set: {/input_response/definition_digest: *j02_manifest_digest}, expected: INPUT_BINDING}
    - {id: numeric-string-is-not-integer, set: {/input_response/input_values/limit: '2'}, expected: INPUT_VALUES}
    - {id: epoch-advanced-after-both-reads, set: {/context/current_execution_epoch: '3'}, expected: FINAL_FENCE}
    - {id: cancel-effective-after-both-reads, set: {/context/cancelled_after_reads: true}, expected: FINAL_FENCE}
    - {id: execution-revoked-after-both-reads, set: {/context/execution_authorized_after_reads: false}, expected: FINAL_FENCE}
    - {id: schedule-check-at-original-run-deadline, set: {/context/schedule_check_at: '2026-12-27T09:00:10Z'}, expected: FINAL_FENCE}
```

**复验结果。** 两个部署契约档分别按原档回显执行 25 个组合断言：每档 1 组通过调度前读回门禁、24 组在预期阶段被拦下。通过组的原派发授权已过期，但绑定和当前版本/输入读权仍有效。A10 内层版本错绑、A13 整数输入被替换为字符串均能通过单份报文 Schema，却不能通过组合核验。另有 4 组在两次读回成功后因纪元变化、取消、撤权或到达原截止在最终围栏被拦下。

本组版本样本使用两档均支持的 DSL 1.0，不替代目标 1.1 的节点锁、依赖键和编译验收，也不证明真实身份登记、撤权传播或运行调度。
