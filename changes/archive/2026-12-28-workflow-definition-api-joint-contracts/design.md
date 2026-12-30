## Context

[Definition API V1.0](<../../../../03-接口与协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>) 已正式定稿，32 项操作的设计评审通过；目标联调 31 项待验收、组件在线弃用首期不适用。[归档复核记录](<../2026-12-27-workflow-definition-api/design.md>)保留六组未决项。本变更为这些未决项提供可执行的推荐设计（D1–D6），不是重新设计 Definition，也不推定任何其他责任域已签认。当前没有真实接线授权或生产实测证据。

## Goals / Non-Goals

- 复用现行领域权威与已登记的路径，补齐主体、对象、动作、原意图、权威证据和失效边界。只有缺少必要语义时才提出最小私有候选。
- 将已隔离的 J02 候选字段约束同步到三份机器描述，验证不影响活动 `paths`。其余候选由责任域按本设计逐项联签后才进入机器契约的活动分支。
- 不新增 Definition 业务 API、公开控制面路径、平台错误码或运行状态；不动代码、实际配置、W1/W3 开放范围及产品验收状态，不以现行实现为设计事实。

## Decisions

### D1. 设计态在线判权：可信原员工 + 现时对象动作

**现有契约。** [统一权限 API §3.1](<../../../../03-接口与协议/02-服务 API 分册/企业复用与网关扩展/大树统一权限服务 API 接口详细设计 V1.0（评审稿）.md>)的 `POST /internal/v1/authorization/check` 已登记 Definition 调用方，专用受众、mTLS、短期 Bearer；只读 POST，不传幂等键。请求 `{subject_ref,object_kind,object_ref,object_version?,action,scope,tool_key?}`，`200 data={decision:ALLOW|DENY,policy_revision,checked_at,subject_ref,object_ref,action}`。`scope` 按权威规定的 `resource_id/project_ref/environment_ref/data_scope_ref` 构造，缺省不是通配，不虚构 `space_id` 作为既有 Scope 字段。能力投影和策略修订号不授对象权。该通用路径未登记独立 operationId，不能套用管理台 `adminAccessCheck`。

**签发与验真。** [Identity §3.4.3](<../../../../03-接口与协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>)已确定 BFF→Definition 采用服务身份和原员工委托。现有 `issueWorkflowDraftCredentials`/`verifyWorkflowDraftCredentials` 仅是固定 `workflow-definition-management` 受众、最多 30 秒、三个操作（列表、草稿读/写）的试点，禁止直接扩大试点枚举。推荐以同一签发/验真机制注册独立生产凭据档；绑定实际 BFF 工作负载、接收方受众、原员工、租户、环境、被允许的路由动作、确切对象或受限范围及到期。Definition 每次调用验真并据服务端对象查现时权限；Definition→统一权限另外登记出站身份及原员工绑定，`subject_ref` 只用于核对，不得转发上一跳 Bearer、Cookie。凭据有效不等于对象许可；不使用 DEBUG、运行或发布委托代替。

动作映射供权威注册。推荐以现有 `short` 类型承载以下稳定逻辑 action，`object_ref` 取实际权威 ID；对象类型及动作名称均为候选注册值（不因此直接生效）。W1 的归属对象由可信 `owner_ref` 解析为 `WORKFLOW_OWNER`，目标空间模型为 `WORKFLOW_SPACE`；两者按原部署档确定，不回退或把空间 ID 冒充组织。列表的范围取实际权限集合，禁止自造通配 ID。

| Definition 操作 | 候选 `object_kind` / `action` 与判定对象 |
|---|---|
| `createWorkflowDefinition` | `WORKFLOW_OWNER` 或 `WORKFLOW_SPACE` / `workflow.definition.create`；核对实际目标归属，不能隐式扩大。 |
| `listWorkflowDefinitions`、`getWorkflowDefinition` | 归属范围 / `workflow.definition.list`；逐对象及详情为 `WORKFLOW_DEFINITION` / `workflow.definition.read`，定义元数据读不授草稿读。 |
| `getWorkflowDraft`、`replaceWorkflowDraft` | `WORKFLOW_DEFINITION` / `workflow.draft.read`、`workflow.draft.write`，服务端取实际归属。 |
| `validateWorkflowDraft`、`createWorkflowVersion` | `WORKFLOW_DEFINITION` / `workflow.draft.validate.DEBUG` 或 `.RELEASE`、`workflow.version.seal.DEBUG` 或 `.RELEASE_CANDIDATE`，`object_version` 取确切已保存修订；校验与封存分别授予。 |
| `listWorkflowVersions`、`getWorkflowVersion`（员工视图） | `WORKFLOW_DEFINITION` / `workflow.version.list`；`WORKFLOW_VERSION` / `workflow.version.read`（并绑定父工作流），逐版本过滤、不授执行读取。 |
| `submitWorkflowPublication`、`getWorkflowDefinitionOperation` | `WORKFLOW_VERSION` / `workflow.publication.submit`，锁定相应获批目标；`WORKFLOW_OPERATION` / `workflow.operation.read`，同时核原意图及当前对象披露权。批准、生效和回执阅读不互授。 |
| §2B.1 | `WORKFLOW_COMPONENT` / `workflow.component.list`、`workflow.component.read`、`workflow.component.availability`；精确读取绑定组件版本；登记等维护按专用服务身份及对应能力，在线弃用首期禁用。 |
| §2B.2 | `WORKFLOW_SPACE` / `workflow.space.create`、`workflow.space.list`、`workflow.space.read`、`workflow.space.update`、`workflow.space.members.read`、`workflow.space.members.manage`、`workflow.space.leave`、`workflow.space.archive`；个人空间初始化只允许本人受信归属，团队空间创建按可信范围；成员管理仍需最后管理员等业务校验。`WORKFLOW_DEFINITION` / `workflow.definition.transfer` 与目标 `WORKFLOW_SPACE` / `workflow.space.receive` 双判（D4）；`workflow.definition.archive` 单独授权。空间角色不授资源或发布权。 |

**顺序与错误。** 每页、每次读和重放均复核原主体和对象；已认证明确无权按既有规则 `403001` 或隐藏 `404001`，依赖未知 `503002/503003`，列表整次失败而非假空页或部分结果。只有实际入站认证无效/确认过期才 `401001/401002`（带 `WWW-Authenticate`）。写入先当前鉴权，再查稳定主体域原键及请求摘要，最后首次写判断当前强标签；同键同参返回原回执，异参 `409002`，新写旧标签 `412001`。迁入后重放只核原意图与当前结果披露权，不重执行迁入。授权判定点采用提交前的最终在线权威复验；其前生效的撤权必须阻止本次动作，其后撤权阻止后续访问。若责任域要求直到本地落库前的撤权都赢，则必须另联签权威串行提交协议；短 TTL、重复检查及本地 ETag 无法独自保证。

**完成条件。** BFF、Identity、统一权限及 Definition 签认生产档签发/验真字段、实际受众、工作负载、动作枚举及对象主体映射、在线撤权和判定点；校验同键换令牌/不同员工、撤权读回、逐对象权威失败等反例。已知试点不自动升为生产档，不发明新公开路径。

### D2. 执行读权与治理查证：同一路径、不同凭据和证据截止

使用 Definition §2.9 `GET /internal/v1/workflow-definitions/{workflow_id}/versions/{version_id}`，双路径 UUID，无 Query、Body。四头 `X-Workflow-Task-ID`、`X-Workflow-Attempt-ID` 统一为 `WorkflowRef`（1–128 字符 `[A-Za-z0-9_.:-]`），`X-Workflow-Run-ID` 为 UUID，`X-Workflow-Execution-Epoch` 是无前导零的正 int64 十进制（另校验 ≤9223372036854775807）。先验真工作负载和接收方受众，再选分支；不凭头切换身份，不混传旧 grant、员工委托。

| 链路 | Identity §3.4.2a 隔离测试受众（非生产登记） | 权威判定 |
|---|---|---|
| Engine→Definition | `dashu-workflow-definition:VERSION_EXECUTION` | 已完成原运行绑定，当前执行/恢复资格及执行纪元。 |
| Definition→任务中心 A10 | `dashu-task:EXECUTION_READ:VERSION` | `EXECUTION_READ/VERSION`，取真实 Engine 工作负载。 |
| 对账任务中心→Definition | `dashu-workflow-definition:RECONCILIATION_POLICY` | 明确视图头 `RECONCILIATION_POLICY`，第四头是对账推进纪元，不授执行权。 |
| Definition→任务中心 A10 | `dashu-task:RECONCILIATION_POLICY_READ` | 仅持久绑定、原对账资格和原策略，独立于运行租约。 |
| Engine→任务中心 A13 | `dashu-task:INPUT_READ:RELEASE` | 原输入快照的独立读取权限，不由版本许可推导。 |

**执行读取。** A10 `POST /internal/v1/workflow-runtime-authorizations`（任务中心协调 API；只读，无幂等键）请求严格为 `{phase:"EXECUTION_READ",read_kind:"VERSION",task_id,attempt_id,run_id,execution_epoch,workflow_id,version_id,engine_subject_ref}`，末项取已认证 Engine 身份。返回回显全部请求字段，另含 `contract_profile`、`binding`、`policy_revision`、`checked_at`、`expires_at`。`binding` 必含 `workflow_id,version_id,definition_digest,manifest_digest,input_snapshot_ref,purpose,deadline_at,dispatch_grant_ref`，可选 `budget_ref`；RELEASE 必含 `release_ref`，DEBUG 禁带。BASELINE 禁 `scope`；TARGET DEBUG 必含原 `GRAPH`（按需 `trigger_node_id`）或 `NODE`（非空 `node_path`，1–9 段），RELEASE 禁带 `scope`。档位只取持久绑定，运行 `RELEASE` 对应封存 `RELEASE_CANDIDATE`，不得按字面相等误拒。Definition 先查当前执行资格、双摘要和时窗再返回不含任何 `layout` 的 `EngineVersionEnvelope`；Engine 核对双摘要及本地执行围栏，然后才编译或复用计划。A13 `POST /internal/v1/workflow-release-inputs/read` 只读原输入快照，按 `INPUT_READ`、相同六坐标及 `input_snapshot_ref` 验权，RELEASE 值输入、`material_refs:[]`，不改过去的绑定或执行档。

**治理查证。** A10 同路径但独立请求 `{phase:"RECONCILIATION_POLICY_READ",caller_workload_id,task_id,attempt_id,run_id,execution_epoch,workflow_id,version_id}`，末项之外的身份 `caller_workload_id` 取已验真对账工作负载。响应完整回显并附 `purpose,definition_digest,manifest_digest,policy_revision,checked_at,expires_at`，不含 `binding` 或执行档。任务中心不回调 Definition/Engine，不要求历史执行/员工浏览资格仍有效。Definition 解析原封存规则，不用新版本重算历史策略。

**实际修订点。** 旧治理候选 `ReconciliationPolicyEnvelope` 仅向任务中心返回 `checked_at`，不能表示 A10 可能早于最大年龄失效的授权证据。D2 推荐在尚未启用的独立治理视图增加必填 `expires_at`，取原 A10 有效截止、Definition 当前凭据/政策界限及本档最大年龄的最早值，绝不延长或重新签发旧证据。`checked_at` 原样取 A10 证据，不以转发时间刷新。响应 `data` 严格为 `{task_id,attempt_id,run_id,execution_epoch,workflow_id,version_id,purpose,definition_digest,manifest_digest,policy_schema_version,policies,checked_at,expires_at}`。修订两份 Definition OpenAPI 的 `x-w1-joint-review` 和任务中心 OpenAPI 的同名治理阶段扩展；统一四头中两引用的格式、证据 UTC 六位微秒 `Z` 精度，保持活动 `paths` 不变。任务中心收到策略后按时间界限及坐标核对，过期同意图重查，不能据过期证据签终态。

J02 原策略投影 `policy_schema_version="1.0"`：每封存节点唯一记录 `{node_path, failure_policy:{rejected,not_executed,max_retries},ancestor_policies}`，路径按分段 UTF-8 升序、前缀在先；祖先由内向外完整严格前缀，每项 `{node_path,kind,on_child_failure}`。失败枚举 `FAIL_SCOPE|FAIL_GRAPH|FOLLOW_BRANCH|RETRY|UNRESOLVED`；重试额外次数为非负安全整数；祖先种类 `SUBGRAPH|JOIN|ITERATION|LOOP`，传播取 `FAIL_SCOPE|FAIL_GRAPH|CONTINUE|UNRESOLVED`。无法无损表达标 `UNRESOLVED`、无法解释旧规则拒绝；缺原事实、完整传播链或排空证据，不签 `FAILED`、不授重发。正文禁止 DSL、布局、输入、凭据。`FAIL_SCOPE` 遇祖先 `CONTINUE` 不证明整图失败。

**专用测试档。** 沿用 Engine §4.9.1a `W1-TEST-01`：同步总预算 6 秒、证据最大年龄 5 秒、单侧时钟偏差 100ms；时间上界（当前时刻+误差）必须严格小于有效截止。执行额外受原运行截止、执行资格限制；治理不继承已结束运行的截止。此档优先于 D5 通用 10 秒预算，不逐跳重置。只读重查建议 1/2/4 秒退避、上限 30 秒、加抖动，5 分钟后转持久后台待核对，不删除未决证据。拒绝旧纪元 `403001`、不可见 `404001`、可披露父对象下确切版本不存在 `404002`、可披露绑定冲突 `409001`、错视图/混传 `400003`、缺项 `400002`，A10 非法请求形状按既有 `400001`；权限未知 `503002`，其他依赖未知 `503003`。认证错误按通则，时钟失准或证据过期不得作为事实不存在。

**证据与签认。** [Engine API §4.9.1a、§4.9A](<../../../../03-接口与协议/02-服务 API 分册/大树 Workflow Engine API 接口详细设计-正式版-V1.0.md>)、[任务协调 API A10](<../../../../03-接口与协议/02-服务 API 分册/模块附件/任务中心/大树任务协调模块 API 接口详细设计 V1.0（评审稿）.md>)及 [Identity §3.4.2a](<../../../../03-接口与协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>)。实际受众/证书映射、撤权传播、权威时间、保留窗、源绑定与策略可解释性仍须 J02/J06 签认；新增候选 `expires_at` 不进入活动响应。活跃执行响应 Schema 的封闭性需按原兼容规则评审，不能在 V1.0 静默拒绝既有可选响应字段。

### D3. 异步发布委托恢复：权威引用、分动作签发与原键查证

**不改变既有提交。** Definition §2.10 `submitWorkflowPublication` 仅收 `reason` 与控制面 §77A 原 `release_target_ref`，原员工写权限与原幂等键先验。首次本地意图、发布在途、下游键＝本域 `operation_id` 同事务持久受理，再 `202`；原响应丢失且无 ID 仍有权限和有效键才同参重放，有 ID 查 §2.11。不得保存员工令牌或短委托。Identity §3.4.3 已要求受控发布授权引用在线恢复，但未登记引用创建、签发验真线规，不能借草稿或 DEBUG 试点凭据。

**最小私有候选：** 优先以 Identity 现有受控授权引用机制承载以下三项语义；若无等价登记，采用下面候选路径/操作（非已生效路线，三方确认后才同步 Identity、资源发布机器契约）。候选均为内部 POST、专用 Bearer 及 mTLS、`X-Request-ID`/Trace 通则、JSON 三字段响应；租户、环境、原员工、代理及调用工作负载从可信凭据解析，禁止自报。`Idempotency-Key` 仅用于创建引用的写请求，使用原本域操作 UUID；后两项只读核验/短时签发，不创建新的业务操作。

| 候选操作及边界 | 请求与成功 `data` |
|---|---|
| `createWorkflowPublicationAuthorization` · `/internal/v1/identity/workflow-publication-authorizations`；Definition 携当前已验证原员工和专用 Identity 受众 | 请求 `{operation_id,workflow_id,version_id,definition_digest,manifest_digest,release_target_ref,intent_digest}`。返回 `{publication_authorization_ref,operation_id,intent_digest}`；绑定原员工、稳定代理、租户环境及原意图，不授对象写权。 |
| `issueWorkflowPublicationCredential` · `/internal/v1/identity/workflow-publication-credentials`；仅 Definition 专用恢复工作负载 | 请求 `{publication_authorization_ref,operation_id,action,intent_evidence,material_digest?,downstream_key?}`。`action=RESOLVE|SUBMIT|LOOKUP`；RESOLVE 禁后两字段，另两动作必带原固定材料摘要和下游键。返回 `{delegation,action,operation_id,checked_at,expires_at}`，仅内存持有。 |
| `verifyWorkflowPublicationCredential` · `/internal/v1/identity/workflow-publication-credential-verifications`；仅发布域专用工作负载 | 请求 `{delegation,action,definition_workload_id}`；后两项从实际路由及已认证连接取得。返回已验证 `{employee_ref,tenant_id,environment_ref,definition_workload_id,operation_id,action,workflow_id,version_id,definition_digest,manifest_digest,release_target_ref,material_digest?,downstream_key?,checked_at,expires_at}`；发布域将验证结果与本次真实请求、原账本和固定材料核对后执行独立对象授权。RESOLVE 禁后两可选字段，另两动作必含。不要求发布请求额外传原本域 operation_id 或原始委托中的其他坐标。 |

`operation_id/workflow_id/version_id` 为 UUID，摘要为 `sha256:` + 64 位小写十六进制，`release_target_ref` 与 `downstream_key` 沿用发布目标稿（前者 1–128 字符 `[A-Za-z0-9_.:-]`，后者 16–128 `[A-Za-z0-9_-]`），引用 `publication_authorization_ref` 是权威生成的不可解析 1–128 字符 `WorkflowRef`，`delegation` 和 `intent_evidence` 是不透明短期凭据及权威证据。`material_digest` 限定为固定 `{environment_ref,binding_id,publication}` 的规范编码摘要，原五元组由引用和可信委托独立绑定；发布域以实际路径、可信环境和请求材料重算摘要，不要求现行 SUBMIT 请求增加额外字段。编码向量待 Identity、Definition 与发布域共同联签。未列字段拒绝，时间为 RFC3339 UTC；`checked_at<expires_at`、TTL 不超过当前服务凭据、原受控授权引用及当前政策最早截止，不从已过期的首次员工令牌续签。生产期限不借用 DEBUG 30 秒、输入 5 分钟、J02 5 秒。

**受理与引用创建之间的竞态。** 首次当前员工鉴权后固定原请求摘要和本域 UUID；原键持久占用同一 UUID（内部准备记录，不是已受理、不可派发）。以该 UUID 幂等创建 Identity 引用，后端核验真实原员工及稳定代理；同 UUID 异参拒绝。Definition 在同一事务提交原意图/引用/发布在途及原回执后才可返回 `202` 或请求签发恢复委托。未提交准备记录、异常孤儿引用不签发，权威回收必须证明未受理、无下游尝试；原键恢复不重复创建。签发必须由 Identity 核实原引用、原员工资格当前有效，并校验 `intent_evidence`。推荐由 Definition 的意图权威在核对已提交原记录、当前门禁纪元和允许动作后独立签发短期证据，载荷绑定引用、UUID、原意图摘要、阶段、纪元、相应固定材料摘要/下游键、签发时刻和截止；Identity 只认可特定权威签发者及专用受众，证据过期或不符拒绝。该证明不能由普通 BFF 或恢复执行者自行签名，也不是员工授权；实际签名载体、密钥隔离、撤权传播上界及围栏需联签，不凭自报员工/操作 ID 签发。生产登记未确认不启用，使用参考签发模型不等于可以绕过在线权限服务。

**发布域动作映射与查证。** 发布域每跳使用专用受众/mTLS 和 `X-Governance-Delegation`，在线验真后独立判原员工当前对象动作；查证权不授写权，批准已消费不阻断仍获准查证。复用原私有接口，不另建发布写入口：

| 动作 | 已有契约及恢复规则 |
|---|---|
| `RESOLVE` | `POST /internal/v1/workflow-publication-targets/resolve` 传 `{release_target_ref,workflow_id,version_id,definition_digest,manifest_digest}`；成功回显并附 `environment_ref,binding_id,publication`。`publication` 锁定 `approval_id,action:PUBLISH,resource_version_id,binding_version_id,input_digest,expected_generation`，随后固化，不重解析。 |
| `SUBMIT` | 发送前持久标记可能已写入，唯一 `POST /internal/v1/delivery-bindings/{binding_id}/operations` 传原 `{publication}`、原下游键。目标稿 `202 {operation_id,status:QUEUED}`；批准消费未知 `504001` 时只保存可披露 `X-Operation-ID`。 |
| `LOOKUP` | `POST /internal/v1/workflow-publication-operations/lookup`，原五元组加 `downstream_key,environment_ref,binding_id,publication`；只读无幂等键。响应 `{downstream_key,decision,operation_id}`；`ACCEPTED/PENDING` ID 必有，余者为 `null`。原 ID 不可被新 ID 覆盖。 |

原提交已受理且纳入 `LIFECYCLE` 才原子结算本地在途并 `CONFIRMED`；`PENDING` 记录原下游 ID，继续查证；`NOT_ACCEPTED` 需永久拒绝并排除受理。`ABSENT` 仅在从未取得下游 ID、原键有效、权威账本窗口完整且无原受理/消费/在途消费、复验当前写权原批准与代次时，同键同材料重交。已见下游 ID 后 `ABSENT`、`UNKNOWN`、撤权、委托续取失败、权威超时均不得重交。未尝试时可保持本域 `PENDING`，已尝试或不能证明未尝试保持 `RECONCILING`；永久拒绝前必须排除所有旧执行者提交。`CONFIRMED` 仅交接确认，不能推断环境生效；未决记录不能用普通 TTL 清理。

错误遵循正式接口：身份无效/过期 `401001/401002`，无权/隐藏 `403001/404001`，可披露原意图冲突 `409001`，同键异材 `409002`，权威未知 `503001/503002/503003`；错误体 `data:null`，不将这些错误直接转为下游永久拒绝。不另定义错误码。依据 [Identity §3.4.3](<../../../../03-接口与协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>)、[发布模块 API §5.0.5 及私有交接](<../../../../03-接口与协议/02-服务 API 分册/模块附件/资源管理/大树发布模块 API 接口详细设计 V1.0（评审稿）.md>)。待 Identity、Definition、发布及审批责任方确认原意图证明、发布授权引用生命周期、三个动作受众/权限、材料摘要规范编码和写前围栏；不把候选路径注册为运行服务。

### D4. 迁入的目标空间依赖权：一次固定集合，不复制授权

保留 `transferWorkflowToSharedSpace`：`POST /internal/v1/workflow-definitions/{workflow_id}/space-transfers`，原 `Idempotency-Key` + 草稿 `If-Match`，正文 `{target_space_id}`，成功 `200 Draft` 与新 ETag。仅个人→共享、从未正式发布且无在途调试/发布。现有资源 `resolveSealedDependencies`（`GET /internal/v1/versions/{version_id}/dependencies`）可提供获准的封存根依赖闭包；`getAuthorizedResourceVersion`（`GET /internal/v1/resources/{resource_id}/versions/{version_id}`）给确切版本治理事实，但其当前调用登记不能被直接用作 Definition 的授权。`checkWorkflowPublicationAuthority`（`POST /internal/v1/workflow-publication-checks`，`kind:LIFECYCLE`）查 `active_release,publication_pending,ever_published`，不是可授权性。不得用最新版本、目录可见、发起员工本人或全体成员的可用性代替目标授权。

**主体裁决。** 从 Definition 权威空间记录得到精确目标主体映射及当前共享空间修订，由统一权限权威确认真实授权主体（现行 Grant 仅 `EMPLOYEE/ORGANIZATION`）与目标范围，不把 `space_id` 伪装成项目或组织 ID。当已登记的 `authorization/check` 足以证明确切版本、工具动作、目标范围和允许授予语义时复用；否则最小补口为权限域只读批查候选 `checkWorkflowSpaceTransferDependencies` · `POST /internal/v1/workflow-space-transfer-dependency-checks`（不计入 Definition 或公开目录）。资源域提供确切资源事实，不复制权限表。

- 调用方仅登记 Definition 工作负载、专用受众/mTLS、原迁入意图受限凭据；Header 沿用通则，不用幂等键。无 Path/Query。请求 `{operation_ref,epoch,workflow_id,draft_revision,draft_digest,source_space_id,target_space_id,target_space_revision,dependency_set_digest,items}`。对象 ID 为 UUID；修订和纪元为正十进制字符串；摘要沿用 SHA256；`operation_ref` 按稳定 `WorkflowRef`。`items` 为固定排序去重的 `{kind,resource_id,version,action?,tool_key?,interface_digest?,artifact_digest?}` 数组，字段按资源类型规则，必需的版本、动作或摘要不可缺，集合摘要绑定规范编码和全部元素（编码向量待联签）。Definition 从锁定草稿、确切依赖及资源权威构造，而非客户端传入。
- `200 data` 必须回显所有原请求坐标及集合摘要（不重复返回依赖原文），另含 `{target_subject_ref,effective_scope,resource_revision,policy_revision,checked_at,expires_at,items:[{key,decision:ALLOW|DENY}]}`。`key` 为规范化依赖元素摘要，顺序同请求、每元素恰一项；`ALLOW` 仅代表该目标主体和范围已有适用授权或当前权威明确允许授予，不代表已授运行权。不可把可申请或审批待定当许可。错项、缺项、重项、混合快照或未知策略失败关闭；空集合只在锁定草稿可证明无依赖时接受，不能用资源权威空响应代替。无业务写入，不创建 Grant。
- 操作在权威时窗内出具证据，提交截止为入口截止、凭据到期、证据到期、门禁期限的最早值，并留出时钟/提交余量；`policy_revision/checked_at` 本身不是租约。实际 TTL、主体映射及原意图证明方式须责任域确认，未知不启用。

**落库裁决。** 先验源转移、目标接收和原键，新写才判草稿 ETag；取得原意图生命周期门禁，锁定源归属/草稿修订/目标 `ACTIVE/SHARED` 修订，锁外取发布、调试事实和完整依赖授权证据；提交前复验当前员工及目标依赖证据，再于本地事务比较门禁所有者、纪元、源归属、目标修订、草稿强标签及依赖摘要。成功仅原子更新原工作流归属、递增草稿修订和审计、回执并释放本操作门禁。不跨库复制应用、改绑依赖、转移凭据或改写历史版本。明确依赖不可授权 `409001`，持久拒绝且只释放本操作门禁；草稿强标签失配 `412001`；权威未知或证据失效 `503002/503003`，未知保留原阻断、按原意图查证，接管递增纪元使旧提交无效；不把暂时故障固化终态。拒绝信息使用既有脱敏分类，不泄露依赖或人员标识。D1 的最终权威复验判定点同样适用。

依据 [Definition API §2B.2–2B.4](<../../../../03-接口与协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>)、[资源目录 API §1.6/§1.9](<../../../../03-接口与协议/02-服务 API 分册/模块附件/资源管理/大树资源目录模块 API 接口详细设计 V1.0（评审稿）.md>)、[统一权限 API §3.1](<../../../../03-接口与协议/02-服务 API 分册/企业复用与网关扩展/大树统一权限服务 API 接口详细设计 V1.0（评审稿）.md>)。目标空间主体映射、版本/工具证据与最终判定点需 Definition、统一权限、资源域共同确认；发布及调试权威需提供原在途证据，无旧入口旁路。

### D5. 通用联调参数档 `DEF-TEST-01`（建议，不是生产默认）

依据 Definition §1、§3，控制面 W1/W3 机读建议（10,000ms、65,536 字节、游标 10 分钟、幂等键 7 天）与[接口规范 §2、§3](<../../../../02-约束与规范/03 - 接口与事件设计规范 V1.3.md>)。不把相邻服务读回限额或专有测试档当作 Definition 生产默认。目标环境验证整个链路采用同一 `DEF-TEST-01` 档并报告最小有效上限。

| 参数 | 首轮建议 | 线规与边界 |
|---|---|---|
| 通用同步请求总截止 | 10,000 ms | 入口开始，包括授权、依赖、持久化和响应；下游取剩余预算与专用上限的较小者。D2 `W1-TEST-01` 保持 6 秒。上游超时 `504001`，确认权限/其他依赖故障 `503002/503003`。写超时只查原状态或原键恢复。 |
| JSON 请求载荷 | 65,536 字节 | 完整 UTF-8 正文含 DSL、布局、转义/空白；先流式限制且不信任 `Content-Length`，首轮禁压缩请求正文。65,536 仅通过容量检查，65,537 拒绝，建议 `400003`、非法 JSON `400001`。如网关仅支持裸 413，须先签认映射；不得截断草稿。专用端点若有更小限制取较小者，读回大小不是写入限制。合法草稿往返边界不满足则另议专属上限，不默认扩大。 |
| 游标 | 600 秒，自首签；最长 2,048 字符 | 不透明、完整性保护，绑定稳定主体、租户/环境、列表对象、筛选、排序续点及适用目录/成员修订；每页复核权限，不因翻页延长期限。过期、篡改、失配、适用修订漂移 `400003`，从第一页重读，末页 `next_cursor:null`；依赖未知不返回空页。`limit` 1–100 默认 50 不变。 |
| 幂等保留 | 至少 604,800 秒（7 天） | 自首次持久受理起且不短于最长重试/追账窗口；未决发布、未核对键及防重证据不得按 TTL 清除。客户端自首次发送保守计时；过窗口或不知原结果只查证，不换键补写。先当前验权，再原键，再新写 ETag。 |

桌面/Web 新键建议 16–128 位 `[A-Za-z0-9_-]`（如 UUID），BFF 原样转发；Definition 内部既有 1–256 字符约束不变，不据内部约束放宽旧公开入口。不同员工即使同键同参也隔离，跨对象同键异参仍 `409002`。真实网关联测 65,535/65,536/65,537 字节、分块及多字节；599/600 秒游标边界及跨主体/撤权；超时后实际提交、进程重启/换令牌、键窗口外查证及未决清理。生产值须按实测确认并正式公布，未签认不写入生产配置。

### D6. W3 历史回执兼容：统一双 ID 和 ACCEPTED

控制面 §42A 早期候选列表漏列 `status`，但[接口规范 §2.1](<../../../../02-约束与规范/03 - 接口与事件设计规范 V1.3.md>)要求异步 `202` 含 `operation_id,status`；早期 W3 机器稿、后续目标公开稿与任务中心私有稿均规定 `operation_id,status,task_id` 与 `status=ACCEPTED`。因此采用三字段方案，澄清候选漏列而不是发明第二种成功状态。

`POST /api/v2/workflow-definitions/{workflow_id}/versions/{version_id}/debug-runs` 只在任务中心持久受理后返回 `202`，`Location: /api/v2/task-operations/{operation_id}`、`Cache-Control:no-store`、`X-Request-ID`，正文 `{code:0,message:"success",data:{operation_id,status:"ACCEPTED",task_id}}`。两 ID 独立、不透明；BFF 校验内部回执并改写公开 Location，不补造 `ACCEPTED` 或 ID。缺字段、未知状态或 Location 不匹配则 `502001`（`data:null`），仅有权披露的已分配原操作 ID 用 `X-Operation-ID` 返回；未知时按原键查证。`ACCEPTED` 不表示任务成功，任务、事件、成果和取消沿用原入口。

早期候选仅 `input_values` 与可选 `material_refs`，后续目标才允许 `scope`，默认按既有整图规则；非空材料/确需材料在受理前拒绝 `400003`，非 DEBUG/禁调按原契约 `409001`，不混入 W1。双端严格 Schema 可能不兼容：联测旧两字段解析器与三字段生成客户端；已识别旧候选客户端可将双 ID 旧回执仅作查证线索，不合成成功、不自动重交；服务端不随客户端任意切换响应。待控制面与任务中心签认 §42A 候选文字补齐、Location、错误映射及客户端兼容。**已定稿的 V1.0.10 公开契约和两个 W3 机器候选当前均不改活动字段。**

## Risks / Trade-offs

- 设计态/迁入最终权威判定点不是跨库事务。若责任域要求提交与撤权的绝对串行，需要另行设计而非伪造原子性。
- 委托引用可恢复不等于永久写授权；Identity 和发布域分别核验，权威未知不猜永久失败。Reference 与固化原材料的精确绑定及证明载体是启用前置。
- J02 增加有效截止仅修订未启用候选，活动联合不变；现有机器消费者必须按专用候选校验，不将治理策略作完整 DSL。
- 65,536 字节可能不能容纳全部合法草稿，先验证真实往返边界；没有实测不得声称生产上限足够。

## Migration Plan

1. 以 D1–D6 为联合评审材料，先对照现行正式契约和两份候选流程，静态检查 J02 三份扩展；不注册新入口、不配置生产受众、不激活治理视图。
2. 责任域分别签认下面清单中的实际承载方式、值和例外；必要时按正式接口规范补齐候选逐接口报文、错误与机器描述，再变更正式契约并验证兼容。
3. 按适用 Case 实测及故障复验，取得实际配置与接线证据后分支放行。回退候选不回滚现行 V1.0；任何状态未知保持失败关闭及原意图查证。

## Sign-off and Verification

| ID | 推荐决定已明确 | 责任域待签认/实测 | 关键反例 |
|---|---|---|---|
| D1 | 设计态原员工 + 在线对象判权，重放先验权 | Identity、BFF、Definition、统一权限：生产凭据档实际枚举/受众/撤权及判定点 | 试点凭据不能跨操作、跨员工同键隔离、列表一项未知整次失败 |
| D2 | 现时执行与对账治理隔离；治理有效截止显式回传 | 任务中心、Engine、Identity、Definition：J02/J06 生产映射、时钟、查证窗与策略解释 | 旧纪元缓存、证据到期界限、混传、终止/排空缺证均拒绝 |
| D3 | 原授权引用、三动作委托与原下游键 | Identity、Definition、发布、审批：引用创建及权威证明、受众、原意图账本与材料摘要编码 | 丢响应、撤权、已见 ID 后 ABSENT、迟到写、并发重交最多一次消费 |
| D4 | 目标主体授权的获准事实，门禁内固定依赖集合 | Definition、统一权限、资源：主体映射、证据读回及判定点；任务中心/发布：在途权威 | 员工可用而目标不可授、错工具、缺项、保存/归档/回滚竞争 |
| D5 | `DEF-TEST-01` 通用档并遵守更窄档 | 控制面、Definition、上下游部署方：实际限额、时间窗与负载 | 字节和时效临界值、超时后提交、跨实例及保留窗口外查证 |
| D6 | 三字段受理回执，不合成历史成功 | 控制面、任务中心、桌面/Web：兼容与 Location、缺字段错误 | 双 ID 旧报文、未知状态、错 Location、不必要任务重发 |

六项均是推荐设计收敛，签认状态为待实际责任域确认；不把签认材料已齐解释为已签署。后续测试不能以静态 Schema、图语法或历史隔离测试代替；责任域确认和适用验收在后续实施／验收阶段完成，本变更按设计交付封版归档不等于门禁解除。

### 本轮设计与静态验证证据

- 三份 YAML 修改前后比较根中除 `x-w1-joint-review` 外的完整语义及该扩展其他候选，全部保持相等；候选仍为 `candidate-not-enabled`、`activePathUnchanged:true`。两份 Definition 活动操作数仍为 11/32，Task 活动操作数仍为 5。正文 §0 的 32 项与机器映射一致。
- 隔离 J02 正反例共 46 正例、198 反例，JSON Schema Draft 2020-12 及显式日期格式校验通过。包括缺/非法 `expires_at`、过长/非法引用、无六位微秒或非 Z 时区、额外 DSL 字段等。独立再次检查 4 正例、18 反例通过；按设计公式验证到期前 101ms 与 100ms 的边界（不是运行实现测试）。
- 任务中心单独的阶段、读取及输入身份检查通过；全量 `check_task_api.py` 因其原有引用 `artifact-service.openapi.draft.yaml` 缺失中止。单独跨服务版本读取检查仍报两份 Definition 各 4 个组合/投影错误：脚本 `check_version_headers` 按旧规则不允许禁用集合出现治理视图头，且期望 Engine 返回通用 `VersionEnvelope`，与已封版的 `EngineVersionEnvelope` 独立禁布局规则冲突。这些活动契约在本轮前后相等，不能为让旧脚本通过而删除禁用规则或放宽 Engine 响应。补齐该依赖及更新旧校验器列入实施复验，未修改代码，未宣称全量检查通过。
- `openspec validate workflow-definition-api-joint-contracts --strict --no-interactive` 通过（Volta Node）。源文档只同步待联签候选与状态入口，本次未涉及真实签认、配置、接线及产品测试。

### 续办：跨域静态校验工具修复

- 仅修订 `dashu-ai-services/task/dashu-task/check_task_api.py` 校验工具，不改变正式/候选 OpenAPI、业务代码或上线门禁。`check_version_headers` 按已封版的五个活动参数与四个调用分支核对；四分支均禁止治理视图头，Engine 检查独立 `EngineVersionEnvelope` Schema 禁止 `layout`（含 null），活动 200 联合仍由 `VersionEnvelope` 与历史 DEBUG 投影构成，不能再加入重叠的 Engine 子集或治理候选。新增 D2 三份隔离扩展的字段、时限形状及不激活检查；不把 Schema 校验当作真实时钟、撤权或运行授权证据。
- A14 自身报文、身份和门禁独立校验。旧 `implement-unified-artifact-service/artifact-service.openapi.draft.yaml` 不存在于当前工作区或可查的该路径 Git 历史；不伪造完整 A0，也不以 P0-BG 候选替换 WORKFLOW。完整稿存在时继续原跨来源检查，缺失时明确列为冻结阻塞并使用现有 [WORKFLOW/RELEASE 单根 JSON 子集](<../2026-12-27-workflow-engine-api/openapi.artifact-workflow-w1-review.yaml>)继续对照接纳证据、保护和 A14 隔离候选，不等同完整 A0。
- Definition 两档、D2 候选和 A14 自身静态检查通过；43 项内存负例均被正确拒绝，独立再次核对两档各 5 项、共 10 项负例全部拒绝（测试改动不写入协议）；新变更和既有正式规格的 OpenSpec 严格校验均通过。全量命令 `PYTHONDONTWRITEBYTECODE=1 python3.11 dashu-ai-services/task/dashu-task/check_task_api.py` 不再提前崩溃，完成目录和所有分册核验，退出码 1，未使用 `--sync`。原先 Definition 两档各四项组合/投影旧规则错误不再出现。
- 当时的全量结果仍报告 A0 机器稿缺失、W1 A14 三个候选的 `version_ids` 元素与成果 `VersionSet` 类型不符，以及任务中心共享线规、追踪、共享路径与目录差异；A08-R 和权限登记也未完成。当前结果以下一节为准。

### 续办：A0 评审稿与任务中心静态复验

- [A0 机读评审稿](../2026-12-28-implement-unified-artifact-service/artifact-service.openapi.draft.yaml)已补齐原引用路径，是新评审稿，不是找回旧稿，也不是权威归档；列出 14 项正式设计操作和 3 项默认关闭的私有候选。A14 仍属任务中心入站。WORKFLOW A14 隔离候选的 `PENDING`、`ACCEPTED`、`CLOSED_WITHOUT_ACCEPTANCE` 均要求 `version_ids` 恰含一个 UUID，与成果 W1 `VersionSet` 对齐；活动通用 A14 与 BACKGROUND 不收紧，W1 子集仍独立校验。
- `PYTHONDONTWRITEBYTECODE=1 python3.11 dashu-ai-services/task/dashu-task/check_task_api.py` 复跑：基础档 58/58、Worker 目标档 5/5、计量交接 11/11，共 74 条目录记录，不是挂载数。共享 `Task`／`ClaimEvent`、计量目录、追踪头及 Worker 同路径候选替位已对齐，任务中心、对端和 W1/A14 静态差异均为 0。未使用 `--sync`；Definition V1.0 的 32 项正式接口和控制面 V1.0.10 公开契约不变。
- 静态校验已通过（74/74，差异 0）；11 组门禁已移交实施／验收阶段并标为 `GATE_PENDING`，见[任务中心校验与阻断记录](../2026-12-27-task-center-api/design.md#校验与阻断记录)，逐组承接待办对照见[承接落点映射](../2026-12-27-task-center-api/design.md#承接落点映射活跃-change-对照)。A0 的 DEBUG、LOCAL、多文件、受管对象存储、超出小文本的后台分支、W1 `manifest_schema_version` 与读侧完整线规仍待冻结；W1 单根 JSON 和后台小文本均不能替代全域验收。A14 实际联签、25 项权限动作联合登记及其他候选门禁仍开放。未完成生产接线、真实联验或归档，不据静态结果启用候选。

## 阶段边界与门禁移交

本 change 的交付边界是 D1–D6 的设计收敛、隔离机器候选修订、静态正反例与可追溯的签认材料（`proposal.md`、`tasks.md` 第 1–2 节及上述证据）。3.1–3.4、3.6、3.7 原列的责任域联签、权限登记、全域 A0 契约冻结、实际接线、参数实测与适用 Case 验收属于实施／验收阶段，不应作为本轮设计变更的完成条件。因此把这些门禁**整体移交**给后续实施／验收 change 与 [全产品测试验收清单](<../../../../06-补充资料/01-专项与评审/大树全产品测试验收清单 V1.0.md>)，由 `tasks.md` 第 4 节登记为不计入完成度的交接清单；收证入口沿用[任务中心 3.1c 联签交接单](../2026-12-27-task-center-api/design.md#31c-联签交接单均未解除)与[承接落点映射](../2026-12-27-task-center-api/design.md#承接落点映射活跃-change-对照)，勾选移交不代签、也不启动实施。

**移交 ≠ 解除 ≠ 启用。** 下表逐项保留承接位置、默认阻断行为与所需证据类型，口径与 [Sign-off and Verification](#sign-off-and-verification) 一致；25 项权限动作仍不登记、候选仍为 `candidate-not-enabled`、活动路径与响应不变、Definition V1.0 的 32 项与控制面 V1.0.10 公开契约不变。`check_task_api.py` 把 11 组门禁标为 `GATE_PENDING` 独立打印、不计入静态失败退出码；74/74 与三类静态差异 0 不等于已联签或已验收。

| 门禁原子项 | 承接位置 | 默认阻断行为（原样保留） | 所需证据类型 |
|---|---|---|---|
| 3.1 · D1/D4 身份与迁入授权 | 后续 Identity／权限／资源／Definition 实施 change；D1、D4 行与 `P1-10-06/07/10/13/14/15` | 试点凭据不跨操作、跨员工同键隔离，列表一项未知整次失败；员工可用而目标不可授、错工具、缺项、保存/归档/回滚竞争均拒绝；不伪造跨库事务原子性 | 生产凭据档实际枚举/受众/撤权及判定点、目标空间主体映射、证据读回与在途权威；撤权、迁入依赖、门禁竞争、旧入口复验记录 |
| 3.2 · D2 执行读权与治理查证 | 后续任务中心／Definition／Engine／Identity 实施 change；D2 行、`P1-10-42`、`P0-10-09`、`P1-10-14` | 旧纪元缓存、证据到期界限、混传、终止/排空缺证均拒绝；治理视图头在四分支禁用，独立 `EngineVersionEnvelope` 禁带 `layout` | J02/J06 生产映射、时钟与查证窗、策略解释；错版、旧纪元、缓存、排空及无执行权治理读回的实际运行证据，不以静态 Schema 替代 |
| 3.3 · D3 发布委托恢复 | 后续 Identity／Definition／发布／审批实施 change；D3 行、`P0-10-03/04/05/06`、`P1-10-15` | 丢响应、撤权、已见 ID 后 ABSENT、迟到写、并发重交最多一次消费；委托引用可恢复不等于永久写授权，权威未知不猜永久失败 | 引用创建及权威证明、分动作受众、原意图账本与材料摘要编码；断链、并发重交、批准消费唯一性、发布门禁的运行证据 |
| 3.4 · D5/D6 参数档与历史回执 | 后续控制面／Definition／任务中心／客户端实施 change；D5、D6 行、`P1-10-10/15` | 65,536 字节未实测不得声称生产上限足够；双 ID 旧报文、未知状态、错 Location、不必要任务重发均按兼容边界处理；`DEF-TEST-01` 不是生产默认 | 实际限额、时间窗与负载，字节/时效临界值、超时后提交、跨实例及保留窗口外查证；网关、参数、严格 Schema 兼容实测与放行档生产值 |
| 3.6 · 全域 A0、WORKFLOW A14 与 25 项权限登记 | 后续成果／任务中心等责任域实施 change；[承接落点映射](../2026-12-27-task-center-api/design.md#承接落点映射活跃-change-对照) 的组 2/8/9/11 与 A0 归档稿 | 不以部分候选、评审稿或静态对齐替代完整 A0 与真实联验；`UNKNOWN/PENDING`、止写 `202` 或 TTL 不释放保护；缺项默认 DENY，登记不解锁挂载 | 全域 A0 权威机器契约冻结、WORKFLOW A14 实际联签、25 项逐动作登记单/策略版本、证书与受众绑定、错档/撤权/依赖不可用不披露证据，全量检查留证 |
| 3.7 · 正式契约更新与承接变更归档 | 后续实施／验收 change；[OpenSpec 约束](<../../../../02-约束与规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) | 责任域实际签认及适用验收完成前不更新正式协议和机读契约、不宣称交付；本 doc-only 变更的封版归档不触发该项 | 正式协议与机读契约修订、严格校验输出、适用 Case 验收证据与放行记录，再按承接变更归档 |

销项按 [回签和解除门禁规则](../2026-12-27-task-center-api/design.md#回签和解除门禁规则) 分层判定：只有对应权威方明确签认、所需报文与授权／联验证据齐备且按原条件复跑通过，才记录该原子项解除；不同组、不同阶段不连带解锁，也不与各交接原子项合并为单一判断。用户本地审核、责任域签认和真实联验分别记录，不相互替代；本轮未取得能解除门禁的新签认。

## 归档说明

**归档记录（2026-12-28）。** 本变更按 D1–D6 设计交付完成办理归档为 `openspec/changes/archive/2026-12-28-workflow-definition-api-joint-contracts`，使用 `--skip-specs`：本轮是设计收敛与机读候选修订，未把增量规格并入现行 `openspec/specs`（仍只有 `control-panel-api-contract` 与 `workflow-definition-api`）。归档前 `tasks.md` 为 16/16、`openspec validate --all --strict` 3 passed；归档后复跑 2 passed、`check_task_api.py` 74/74 且三类静态差异 0、11 组 `GATE_PENDING` 独立打印且退出 0、`generate_schedule_contract.py --check` 返回 0，范围内链接与锚点有效（仅剩与本次无关的既有断链）。全库 18 处指向本变更的链接与归档稿内 31 处相对链接已同步；[任务中心承接落点映射](../2026-12-27-task-center-api/design.md#承接落点映射活跃-change-对照) 已注明 3.2/3.6/3.7 现为归档稿的收证口径而非活跃承接入口，A0 归档稿台账中的 3.6 引用也同步为归档稿标签。

**移交 ≠ 解除 ≠ 启用。** D1–D6 责任域签认、25 项权限动作登记、全域 A0 契约冻结、实际接线、参数实测与适用 Case 验收仍按[阶段边界与门禁移交](#阶段边界与门禁移交) 和[交接清单](tasks.md#4-交接清单实施验收阶段不计入本-change-完成度) 在承接阶段逐项完成；候选仍为 `candidate-not-enabled`、活动路径与响应不变、Definition V1.0 的 32 项与控制面 V1.0.10 公开契约不变。归档不宣称责任域已签认、契约已冻结、候选已启用、适用验收通过或生产放行；正式协议与机读契约更新及承接变更归档（原 3.7）仍是后续阶段的准入条件。
