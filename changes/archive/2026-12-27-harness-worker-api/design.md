## Context

本变更在既有提案基础上同步现行技术方案的受影响时序、API 评审正文与后台目标候选机器稿。技术方案原有定版不等于接口已联签；涉及后台候选线规的修订保持待签。以[总体 V3.5](<../../../../01-现行技术方案/大树总体技术方案-正式版-V3.5.md>)、[Worker V1.0](<../../../../01-现行技术方案/Harness Worker 技术方案-正式版-V1.0.md>)、[任务中心 V1.0](<../../../../01-现行技术方案/大树任务中心服务技术方案-正式版-V1.0.md>)、[统一成果 V1.0](<../../../../01-现行技术方案/大树统一成果服务技术方案-正式版-V1.0.md>)的责任和流程为准。报文交叉核对[Worker API 评审稿](<../../../../03-接口与协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>) §1–4、[任务协调 API](<../../../../03-接口与协议/02-服务 API 分册/模块附件/任务中心/大树任务协调模块 API 接口详细设计 V1.0（评审稿）.md#412-后台执行协调harness-worker>) §4.12/§5.6、[Identity API](<../../../../03-接口与协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>) §3.4.1，以及网关、计量、成果的权威分册及其 OpenAPI。未检查业务代码。

## Goals / Non-Goals

- **目标：** 闭合 `P0_BG_TARGET_V1` 的可追溯正常与恢复链；主图详细描述一次，其余图保留所属边界，通过稳定操作名引用。使调用方能区分已确认、明确拒绝和未知，并知道由谁查何种原事实。
- **非目标：** 不改变控制面 W1 V1.0.10，不把私有 API 暴露给桌面或 BFF；不新增路由、身份代理、启动 RPC 或通用诊断。涉及字段的修订仅限本设计列出的后台候选契约。`LOCAL`、`INTERACTIVE`、Engine 自有节点及研发协作的非首批能力单列，不继承联签结论。不在本轮编码、改部署配置、联调或放流。

## Decisions

| 编号 | 发现与裁决 | 处理方式 / 权威 |
|---|---|---|
| D1 | Worker API §1.1 已区分目标必填与兼容可选，但未在该表明确两份机器稿的归属：`openapi.worker-task-background-target-v1-review.yaml` 将目标 `X-Worker-Claim-Admission` 标为必填；`openapi.task-coordination-v1-review.yaml` 的兼容形状标为可选。这不是目标契约冲突。 | **补分册引用，不改机器稿。** 区分工作负载凭据与窗口凭据；目标正文保持 `{}`，错绑、未授权或超窗不回退试点。原证书和原窗口仍有效才可用原键恢复；有原坐标可查当前资格，仅原键且超窗交任务中心受限查证，无记录不等于空。窗口可供多次顺序轮询，不逐次签发。 |
| D2 | Worker 技术方案 §2 把 `STARTED` 未确认简写为「按原领取查证」，容易把现时租约读回当作事件证明。Worker API §4.4 已将两类原事实分开。 | **补图与说明。** 领取确认即启独立续租，直接 `recordWorkerClaimEvent(STARTED)`；原事件应答未知按现有幂等规则核对同一 `event_id`、序号和原请求，仅在原契约许可时同键同参。领取 GET 只能查当前资格；无法确认事件接纳，不发读回凭据，按结束路径收口。不新设事件查证 API。 |
| D3 | 总体及 Worker 主图省略了签发/验真/读回的不同发起方，可能将 `runtimeRead` 的 `phase=EXECUTE`、`ISSUE` 或换得令牌误画为执行权。 | **补图。** STARTED 受理后分别签发 `taskRecovery`、`runtimeRead`，各用对应受众读回，核对原四元组、原登记和锁定 v2 Ref/摘要与完整计划。随后签发唯一原委托，不能用代读或网关凭据替代。网关 `OPEN` 是在原领取持久化后、首次实际授权前确认的前置事实；任务中心域外调用，不持写锁，不规定它必须等待 `ISSUE`。首次 `EXCHANGE` 核对持久原委托引用、真实截止及 `OPEN` 后才登记 `EXECUTE`，不靠另一次正常路径 GET。 |
| D4 | 图中 `PREPARE`、控制 PUT 受理、`READY`、实际应用混写；控制面 SEQ-10 将后台 SDK 描述为直连模型。 | **补图。** 任务中心直接投递原 `run_key + revision`，部署方在 `PREPARE` 后允许一次原实例准备；`EXECUTE` 先到不能对未绑定实例放行。用单次输入、单向本地 `READY`，宿主经可信 Inspect 确认原 UID 和实际许可并复核租约、授权和时限。数据面为 Harness → 本次私网 HTTPS 代理 → Higress，网关令牌留在宿主。先到请求只能有界等待，不新增启动或取消 RPC。 |
| D5 | 总体图 2B 画成 Worker 报告附停止回收证据；SEQ-10 容易把部署 `CLOSE` 推迟到结果报告后。两者与 Worker §2.2、Worker API §4.3 及任务中心方案不一致。 | **修正图，不改 `/results`。** 正常宿主先封闭出站、停止、保护待交付内容并回收原实例，再在当前权限内交付和报告。取消、撤权、失租等由任务中心独立登记/投递 `CLOSE`，不等报告，不可复活。任务中心独立查部署停止和容量、网关闭合集合与计量、成果接纳保护；证据未齐可持久受理已知合法意图而保持 `RECONCILING`。worker 不上报部署证据字段或申请成果保护。 |
| D6 | 控制面 SEQ-06 画成网关循环登记计量恢复，与总体 §2 图 2B、计量方案 §4.1 不同。 | **修正图。** 已持久占额由计量权威按原 `invocation_id` 自主恢复，不要求网关再登记。可信完整闭合可直接查计量，只有账务未决时复用仍可验真的原闭合证据。未见确定事实不重发、不释放。 |
| D7 | 工作流和研发分支的抽象箭头可能让读者把子任务提交当作 Worker 推送，或把候选能力画为首批已启用。 | **局部修图。** 工作流引擎只提交和跟踪原后台子任务，Worker 向任务中心主动领取；研发 `LOCAL` 与 `BACKGROUND` 分开，后台引用主图，Git 交付、MR 授权和工作流续办仍由各自方案定义。 |

### 方案未展开的接口细节

按「技术方案确定职责和阶段 → 权威接口分册与目标 OpenAPI 核对报文 → 用异常场景回查方案」处理。已有约定直接补齐；与方案冲突时记录差异、建议和受影响图；缺少权威约定或涉及兼容变化时留待联签，不用试点或示例推定线上承诺。公共错误信封、鉴权和追踪沿用[接口与事件设计规范](<../../../../02-约束与规范/03 - 接口与事件设计规范 V1.3.md>)与[平台错误码规范](<../../../../02-约束与规范/05 - 平台统一错误码规范 V1.2.md>)，不为每条接口复制一份通用错误表。

| 编号 | 核验发现与建议细化 | 回写与验证 |
|---|---|---|
| D8 | Worker API §1.1 的领取响应示例包含 `material_refs` 成员，但 Worker 正式方案 §2.1.1 的 `REL-05` 不接纳材料；目标 OpenAPI 对领取输入的额外结构限制只显式钳住 `runtime_resources`，不能代替首批业务准入。 | **补示例与资格说明。** 目标成功示例使用空材料、空运行资源、有效 v2 Ref；保留确空时 `claim`、`input`、`effective_runtime_config_ref` 同为 `null` 的独立分支。材料、模板、工具或显式企业上下文由既有预览、提交、派发规则拒绝，不能因示例或结构校验通过而放行，也不裁剪输入。候选时序 A 只展开 REL-05。 |
| D9 | Worker API §1.5 把 `200` 概括为处理回执及任务快照，§4.3 又强调失租禁止提交；没有显式说明「首次写入」「查原回执」「读最新状态」三者不同。目标 `completeWorkerClaim` 已定义原坐标、原键原报文及现时查证权限。 | **补线规及收口分支。** 新报告需当前有效租约及报告权；成功需非空确切 Ref；`FAILED` 才传六位 `failure_code`。`200` 的 `data` 是既有 `Task` 形状，不另包回执对象。原报告已持久化时，原键原报文只读回原处理事实，即使旧租约已失效也不复活；无权或权威未知不披露，同键异参 `409002`。当前状态按既有任务权威读回，不把较新的尝试快照塞进原回执。候选时序 B 单列两种权限和 `RECONCILING`。 |
| D10 | Worker 报告仅带 `artifact_refs`，成果 `ACCEPTANCE` 读取却必须有 `proof_ref`。原图把 `FACT` 与 `ACCEPTANCE` 合成一步，没交代证明缺失时如何接续。 | **反向补方案及图，不扩报文。** 任务中心缺证明时按原 `task_id/attempt_id/claim_id/epoch` 和成果用途查 `FACT`（其中 `execution_id=claim_id`）；原证明确认后以其 `proof_ref` 查 `ACCEPTANCE`，核对确切 Ref 集，再按已登记的原 `acceptance_id` 核对保护。已有可信原证明无需补一次 FACT；404、超时、证明不匹配或未决不得推成未写或完成。修订 Worker §2.2、任务中心收口与成果方案 §4.3。 |

### 联签前复审裁决

| 编号 | 最小修订 | 静态反例 |
|---|---|---|
| D11 | **已初始化未授执行权。** 任务中心原子关闭原坐标授权资格并确证从未提交 `EXECUTE` 后，可用可信原 `CLOSED + gate_ref + items: []`、原初始化绑定及原计量空集走未开始的取消/恢复。OPEN 回执丢失时，只有原网关权威在同一精确绑定返回唯一且无冲突的门禁／关闭引用，才能补记发现值；不重开网关，不混作 `NEVER_OPENED`，不接纳成功，仍独立验证停止、容量与恢复条件。 | `OPEN` 先提交、`EXCHANGE` 尚未授权，随后取消。 |
| D12 | **网关调用关联与发送事实分权。** 仅后台目标档成功模型响应由 Higress 对可信宿主返回 `X-Dashu-Invocation-ID`（SSE 在响应头，非每帧）；宿主只从该受信响应取 `invocation_id`，不向沙箱透传。成果写入绑定保留 `invocation_id` 和 `model_ref`，删除无法由 Worker 提供的 `gateway_receipt_ref`。任务中心沿用 `readGatewaySendReceipt` 的现行查证路径，后台目标投影附 `background_binding={tenant_id,environment_ref,task_id,attempt_id,claim_id,epoch,model_ref}`，与原 `invocation_id`、发送 `CONFIRMED` 一并核对；只有授权的任务中心可读该投影。通过既有 `getWorkerArtifactEligibility` 逐阶段返回 `gateway_fact={dispatch_ref,request_digest,state:CONFIRMED,model_ref}`，绑定已有 invocation、清单及过期字段；成果服务比较原提交与阶段事实。可复用已验证的不可变发送事实，不缓存当前资格，不授 Worker/成果网关读权，不当作结算或终态。 | 缺关联、错调用、错模型或发送未知时不得推进成果，不猜测引用。 |
| D13 | **原段状态。** 后台 GET 段返回 `PENDING/INTENT/VERIFIED/UNKNOWN`；`PENDING` 仅权威确证原段未启动且无在途写者，`INTENT` 禁止再写。仅 `VERIFIED` 返回实际长度和摘要；其他状态二者为 `null`，期望值仍取原清单。现时有权且 PUT 内再次确认原段仍可唯一写入时，才能续写原 `upload_id+part_no`；PUT 的 200 仍只允许 `VERIFIED`。 | PUT 未到达→PENDING→原段续写；在途或 UNKNOWN 不重复物理写。 |
| D14 | **证据空值。** `RUNNING/STOPPED` 要可信原 backend、UID、证据；`NEVER_CREATED` 要原登记 backend、不可逆封闭及从未提交创建的证据，UID 为 `null`；已定位原作用域但事实未齐允许 `200 UNKNOWN` 且 UID/backend 可空，不释放、不再派。权威不可用仍按依赖错误。 | 创建回执丢失且原 UID 尚未知。 |
| D15 | **先到 EXECUTE。** 部署方把最后已应用的 `PREPARE` 创建资格与 `EXECUTE` 决定分开保留。`EXECUTE` 在绑定前仅 `PENDING`；其续租版本不刷新创建资格，也不回退为 `PREPARE`。未消费的原 `PREPARE` 过期而仍不能完成合法原实例绑定时，独立封闭并按原意图核对，不重建、不续活。 | 已收到 `EXECUTE(r+1)`，但原 UID 未绑定且原创建许可过期。 |
| D16 | **短租约。** 沿用 `expires_at−90s` 保守基准及下一次发起上界 `基准+10s`。若可信领取/续租回执到达时已超过该发起上界，或不能在旧保护期内完成门禁更新，不启动/续活业务出站，封闭并按原围栏收口；不从回执到达重计，不补发追赶。 | 权威提交时只获 76 秒，下一次发起上界已在提交前。 |
| D17 | **宿主与部署边界。** 正常由可信 Worker 受控停止和保护待交付内容；宿主失联时部署方依据原 `CLOSE` 或独立到期机制先封闭并对原 UID 独立停止、持久取证，再清理。证据及必须保留的待交付内容未安全保护时保留未决和占位；部署方不替 Worker 写成果或报告。 | 失联且删除临时卷会毁损唯一证据。 |
| D18 | **执行读回与预览过期分离。** 目标操作仅接受 `EXECUTE`，原预览期限不是拒绝依据。现时租约、锁版配置／发布围栏及权限仍独立复验，不恢复 `CONFIRM`。 | 预览期限已过，受理的原后台尝试、当前租约和锁版配置仍有效。 |

仅修订后台目标候选的回执投影、成果绑定、原段查询状态与部署证据约束；无新路由，不改 W1、旧试点或其他执行档。各方仍须联签，真实权限和网关响应头装配不在本轮实现。

### 操作映射

下表只存已有操作标识、方向和必须在图上保留的语义。机器稿未完全覆盖同档操作的部分列为联签核对项，不用试点形状运行时兜底。

| 操作标识或方法与路径 | 方向 / 使用边界 |
|---|---|
| `issueWorkerClaimAdmission` / `verifyWorkerClaimAdmission` | Worker→Identity 签发窗口；任务中心→Identity 按原档验真，不是 Worker 代验。 |
| `claimNextBackgroundTask` / `readWorkerClaim` / `renewWorkerClaim` / `recordWorkerClaimEvent` | Worker→任务中心；申请分配、需时查询原领取、独立续租、事件接纳分别定义。`CONTINUE` 有条件续期；`CANCEL` 不延长。 |
| `issueWorkerExecutionReadCredential` / `verifyWorkerDirectExecutionReadTarget` | Worker→Identity 每次签发单独受众；任务中心→Identity 按原领取和用途验真。 |
| `readCurrentTaskExecutionBinding` / `readEffectiveRuntimeConfig` | Worker→任务中心；分别用 `taskRecovery`、`runtimeRead`，不是通用协调令牌。 |
| `issueRuntimeDelegation` / `exchangeWorkloadGatewayToken` / `checkWorkerRuntimeAuthorization` | 前两项 Worker→Identity；第三项 Identity→任务中心。网关实际调用经 Identity 按原委托再次验权；不是 Worker 直接判定自己有权。 |
| `initializeAttemptInvocationGate` / `closeAttemptInvocations` / `readAttemptInvocationClosure` | 任务中心→网关，按原四元组和各自原键；`CLOSING` 或未知时原闭合查询，不当 `CLOSED`。 |
| `applyWorkerExecutionControl` / `readWorkerExecutionEvidence` | 任务中心→原部署域；`taskControlWrite` 与证据只读受众分离。宿主只走内部 Sandbox Runtime `Inspect`，不调用任务中心专用的证据 GET。 |
| `reserveArtifactSubmission` / `uploadArtifactPart` / `commitArtifactSubmission` / `getArtifactOperation` | Worker→统一成果，独立写受众，须持续具备当前资格；封存 `202` 只受理，原操作确认成功才拿确切 Ref。 |
| `lookupArtifactCommitment` / `acquireArtifactAcceptanceHold` / `getArtifactAcceptanceHold` | 任务中心→统一成果；分别按原坐标查 `FACT` 或按原 proof 查 `ACCEPTANCE`，接纳保护与完整性证明分离。 |
| `completeWorkerClaim` / `readAttemptMeteringFacts` | 前者 Worker→任务中心提交合法已知意图；后者任务中心→计量，按原绑定与可信关闭事实核对原占额、结算或释放。 |

### 候选时序 A：原领取到首个业务出站

详细版用于 Worker §2；总体图 2B 和 SEQ-10 采用所属主流程所需箭头，首次调用以外的网关准入另见 SEQ-06。不改变原部署受众、期限或权限登记。`PREPARE` 与生命周期操作不是新的 Worker HTTP 接口。

```mermaid
sequenceDiagram
  participant W as Go Worker 宿主
  participant T as 任务中心
  participant I as Identity
  participant D as 原部署域
  participant G as Higress
  participant S as 原沙箱和 SDK
  W->>W: 预检原登记、实际隔离和空闲 slot
  opt 无原档有效轮询窗口
    W->>I: issueWorkerClaimAdmission
    I-->>W: 本次叶证书及登记绑定的短期窗口或拒绝
  end
  break 未取得有效原档窗口
    W->>W: 不轮询；已发出的未知请求保留原键
  end
  W->>T: claimNextBackgroundTask（窗口头、原键、空对象）
  T->>I: verifyWorkerClaimAdmission
  I-->>T: 验真结果
  T-->>W: 可信非空原领取、锁版引用，或确空
  break 确空、拒绝或领取未确认
    Note over W,T: 确空才以新键轮询；未知在有效原窗口按原键查证，窗外不写式重放
  end
  T->>D: applyWorkerExecutionControl（PREPARE）
  D-->>T: 控制受理，不证明已生效
  Note over W,T: 确认领取即独立 renewWorkerClaim；不依赖 SDK 输出，CANCEL 或未及时确认即封闭
  W->>T: recordWorkerClaimEvent（STARTED，原事件）
  T-->>W: 接纳仅表示准备开始
  break STARTED 拒绝或未确认
    Note over W,T: 按原事件核对，不以领取 GET 代替；不申请读回凭据
  end
  W->>I: issueWorkerExecutionReadCredential（taskRecovery）
  I-->>W: 独立受众凭据
  W->>I: issueWorkerExecutionReadCredential（runtimeRead）
  I-->>W: 独立受众凭据
  W->>T: readCurrentTaskExecutionBinding
  T->>I: verifyWorkerDirectExecutionReadTarget（taskRecovery）
  I-->>T: 验真结果
  T-->>W: 原执行绑定或拒绝
  W->>T: readEffectiveRuntimeConfig（EXECUTE 用途）
  T->>I: verifyWorkerDirectExecutionReadTarget（runtimeRead）
  I-->>T: 验真结果
  T-->>W: 锁版 v2 完整计划或拒绝
  break 错绑、摘要不一致、缺计划或依赖未知
    Note over W,T: 阻断并核对原领取，不补默认值
  end
  W->>I: issueRuntimeDelegation
  I->>T: checkWorkerRuntimeAuthorization（ISSUE）
  T-->>I: 固定签发上界或拒绝，不授权执行
  I-->>W: 持久原委托引用或拒绝
  Note over T,G: OPEN 可先准备，但必须在首次实际执行授权前确认
  T->>G: initializeAttemptInvocationGate（原围栏及原键）
  G-->>T: 可信 OPEN 和原 gate_ref，或未知
  W->>I: exchangeWorkloadGatewayToken
  I->>T: checkWorkerRuntimeAuthorization（EXCHANGE，真实原委托截止）
  T-->>I: 复核原授权；OPEN 与真实绑定确立才登记 EXECUTE
  I-->>W: 模型网关凭据或拒绝
  break 委托、兑换或 OPEN 未确认
    Note over W,G: 保持业务出口关闭，只核对原委托及原决定
  end
  T->>D: applyWorkerExecutionControl（EXECUTE，原版本）
  D-->>T: 控制受理，不表示已放行
  W->>D: 内部 Sandbox Runtime Ensure 和 Attach（有效 PREPARE 下的唯一实例）
  W->>S: 一份执行描述与受保护装配通道
  S-->>W: 单向 READY（实际装配就绪，不是授权）
  W->>D: 内部 Inspect（原 UID、实际应用决定及期限）
  D-->>W: 原实例的实际门禁事实或未知
  break 许可未应用、时限不足、租约或授权不能确认
    W->>W: 拒绝业务出站，按原围栏收口
  end
  S->>W: 本次私网 HTTPS 模型请求（早到仅有界等待）
  W->>G: 通过宿主代理附网关凭据，进入既有逐次验权和计量准入
  G-->>W: 成功响应含 X-Dashu-Invocation-ID，或拒绝／待核对
  W-->>S: 转回本次模型响应，不透传内部关联头
```

`Ensure` 只消耗独立的有效创建许可；若控制 `EXECUTE` 先送达，部署方只能保留决定，绑定原 UID 并实际应用前保持封闭。图中等待和失败分支进入下图的收口，不是提前释放容量。REL-05 不发材料、企业模板、显式企业上下文或工具请求；平台指令来自原登记随附的锁版只读制品，不从 BFF 或 `/catalog` 下载。

### 候选时序 B：关闭、成果报告与权威终态

```mermaid
sequenceDiagram
  participant W as Go Worker 宿主
  participant T as 任务中心
  participant D as 原部署域
  participant F as 统一成果服务
  participant G as Higress
  participant M as 计量服务
  par 宿主收口及有权交付
    W->>W: 封闭新出站，中止需关闭的在途连接，保存原调用关联
    W->>D: 内部 Stop、Inspect，按原 UID 核验进程与网络
    D-->>W: 原停止事实或未知
    W->>W: 保护必要证据及待交付内容
    W->>D: 内部 Reclaim（仅原实例，未证保留占位）
    opt 已知完成且仍有原成果写资格
      W->>F: reserveArtifactSubmission → uploadArtifactPart → commitArtifactSubmission（原键及原段）
      loop 每次实际写入及成果内部最终提交前
        F->>T: getWorkerArtifactEligibility（原调用、清单及阶段）
        opt 尚无已验证的原不可变发送事实
          T->>G: readGatewaySendReceipt（原 invocation_id，任务中心目标投影）
          G-->>T: 原绑定及发送事实，或未决
        end
        T-->>F: 资格及 gateway_fact，或不返回肯定证据
      end
      Note over W,F: 原段应答未知先 getArtifactPart；仅确证 PENDING 且有权才原段续写
      F-->>W: 封存 202，仅受理
      W->>F: getArtifactOperation（原 operation_id）
      F-->>W: 持久提交证明和确切版本 Ref，或待核对
    end
    opt 当前租约有效、有报告权且意图明确
      W->>T: completeWorkerClaim（原结果键，成功须附已持久化的 Ref）
      T-->>W: 200 + 原处理 Task（可为 RECONCILING）
    end
    opt 原报告应答未知且仍有现时查证权限
      W->>T: completeWorkerClaim（同原坐标、原键原报文）
      T-->>W: 原持久处理事实或未决；旧领取不新写
    end
    Note over W,T: 无有效租约不新增报告；未决不补造结果，原回执不当作最新状态
  and 权威关闭与独立查证
    T->>T: 正常收口、报告或取消、撤权、失租、恢复触发原 CLOSE；不等待 Worker
    T->>D: applyWorkerExecutionControl（CLOSE，原版本）
    D-->>T: 受理不是停止或释放
    opt Worker 失联或无法完成收口
      D->>D: 独立封闭、停止原实例并安全保全证据，再回收
    end
    T->>D: readWorkerExecutionEvidence（原围栏及原实例）
    D-->>T: 停止和容量分别查证；原 UID 未知可返回 UNKNOWN
    T->>G: closeAttemptInvocations（原调用绑定）
    G-->>T: 可信 CLOSED 或 NEVER_OPENED；CLOSING 或未知须查原关闭
    opt 可信完整 CLOSED
      T->>M: readAttemptMeteringFacts（原绑定）
      M-->>T: 原调用全集的权威计量事实或未决
      opt 原坐标授权已关闭且确证未提交 EXECUTE
        T->>T: 原门禁 CLOSED 空集与计量空集匹配后，仅按未开始取消或恢复
      end
    end
    opt 成功待接纳或失租需原成果事实
      opt 尚无可信原 proof_ref
        T->>F: lookupArtifactCommitment（FACT，仅按原成果坐标）
        F-->>T: 原提交证明或原批次及操作状态，不授接纳
      end
      opt 具备现时接纳资格及可信原 proof_ref
        T->>F: lookupArtifactCommitment（ACCEPTANCE，原 proof_ref）
        F-->>T: 原版本集及限时完整性证据，或未决
        opt 已核对版本一致、已持久登记原接纳决定且可申请保护
          T->>F: acquireArtifactAcceptanceHold（原 acceptance_id）
          F-->>T: HELD 或未决；未知按原保护 ID 查证
        end
      end
    end
    T->>T: 分别收口停止、计量、成果保护及取消竞争；保持未决或裁决终态
  end
```

可信 `NEVER_OPENED` 与停止证据是不同事实，不由空响应替代。只剩账务未决时复用原可信闭合事实而不重关网关；无可靠停止/未创建和恢复判定不得重派，容量凭独立释放事实处理。成功证明或 `HELD` 不授员工读取权。失租时 Worker 不写结果；任务中心可以按原领取和原成果 `FACT` 继续恢复。

### 逐图同步清单

| 技术方案与原位置 | 文档实施时的替换或保留 | 裁决 |
|---|---|---|
| [Worker §2、§2.1、§2.2](<../../../../01-现行技术方案/Harness Worker 技术方案-正式版-V1.0.md>) | 以 A/B 修订主图，保留锁定资源、非首批可选 MCP、SDK 及原结束路径说明；STARTED 查原事件，分离沙箱与代理、控制与证据。 | D1–D5 |
| [总体图 2B、§5.2.1、§6 混合流程](<../../../../01-现行技术方案/大树总体技术方案-正式版-V3.5.md>) | 仅替换图 2B 后台分支及闭环，保留独立计量核对；§5.2.1 区分桌面回环与后台私网 HTTPS；混合流程画原子任务受理及等待、引用 A/B，保留同一工作流 run 的原等待/恢复约束。 | D1–D7 |
| [控制面 SEQ-06、SEQ-10、SEQ-11](<../../../../01-现行技术方案/大树控制面专项设计-正式版-V1.3.md>) | SEQ-10 保留公开受理/查询及根预算条件，按 A/B 替换后台私有段；SEQ-06 改为可信宿主代理调用并去除网关重复登记恢复；SEQ-11 分开 LOCAL 与后台主动领取，MR 不标默认动作。 | D1–D7 |
| [任务中心 §4.2–4.3、§4.5](<../../../../01-现行技术方案/大树任务中心服务技术方案-正式版-V1.0.md>) | 后台恢复后的新围栏须重新走 A；§4.3 对齐 B 中首次写入、原回执查证及原成果证明发现；§4.5 引用 A/B，不复制时序。保留 WORKFLOW 专用时序。 | D2、D4、D5、D9、D10 |
| [统一成果 §4.3、§4.5](<../../../../01-现行技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) | 在共用写入图补后台有权报告/无权恢复和缺证明时的 `FACT` → `ACCEPTANCE` 分支，以 B 为边界；跨纪元和读侧保持原流程，不借机恢复旧写权。 | D5、D10 |
| [工作流引擎 §5.3](<../../../../01-现行技术方案/大树工作流引擎技术方案-正式版-V1.0.md>)、[研发协作 §4.2](<../../../../01-现行技术方案/大树研发协作服务技术方案-正式版-V1.0.md>) | 引擎仅引用总体 §6，保持引擎自有时序不改；研发正文保留 Worker 主图引用，原 Git 键及 ref 查证不代表终态；不把研发列入 REL-05。 | D7 |
| [计量 §4.1](<../../../../01-现行技术方案/大树计量服务技术方案-正式版-V1.0.md>)、桌面 LOCAL/INTERACTIVE、知识及调度相邻图 | 计量图作为 D6 权威参考；其他图不消费本轮后台目标协议，不移植私有门禁。 | 无需重绘 |

## Risks / Trade-offs

- **合同先于部署能力。** 领取 60 秒、单次请求 3 秒、滚动租约 90 秒、候选 20 秒独立失联保护与 40 秒停止交付预留沿用 Worker API §4.1–4.2，不视为实测。保护按权威提交的保守基准、时钟误差及实际阻断耗时核验，不从网络回执到达重新计时；未知不发、不延长。
- **缩减往返不能删门禁。** 保留两类独立受众、可信 Inspect、部署只读证据和计量查证；减少的是例行领取 GET、额外启动/取消 RPC 和无依据的重复查证。各图只展开本域相关箭头。

## Migration Plan

文档同步按 D1–D18 落到 API 评审稿、目标候选机器稿及表列图，继续标注待联签。Higress、任务中心、Worker 和成果服务须对同一候选版本成组签认；既有隔离试验的原意图仍按原版本核对与收口，不跨候选形状或档位复用原键。真实启用只能在联签和验收后对新登记、新意图开放；回退停止目标派发但保留原档恢复，不切换旧意图的档、围栏、slot 或 backend。W1 客户端无需迁移。

## Open Questions

1. 任务中心同档操作的来源、受众和适用响应已列入 BG-J01 核对表并通过本地文档审核；正式契约签认及实际受众装配仍待确认。目标 OpenAPI 单列领取、读回、结果、授权；领取 GET、续租、事件沿用协调操作及目标语义，不增加路由。
2. Docker/gVisor 和 Kubernetes/gVisor 均须给出独立于 Worker 的出口封闭、停止、容量及原证据留存；同时证明运行跨首个租期、证书和原委托上界足够。达不到候选上界不启用，不能静态确认。
3. 成果写入、网关闭合、计量以及接纳保护需按同一原坐标实际联验；受众、环境、证据读回和 release 门禁以各权威方联签为准。

## Joint Sign-off

**状态（2026-12-27）：BG-J01–BG-J05 经用户本地审核全部同意，文档候选版已封版并归档。** 归档保留本变更的候选规范，不并入现行 `openspec/specs`。本稿作为后续联验的文档基线，不对外发送。各责任域未签认，正式后台契约未冻结、未启用，不构成上线放行。范围仅限 `P0_BG_TARGET_V1` 的 D1–D18 与 `REL-05` 首批单模型后台链路；不改变 W1 V1.0.10、旧试点、其他执行档及公开目录，不新增路由。

**封版材料：** 本设计的 D1–D18、候选时序 A/B、逐图同步清单、[Worker API 评审稿](<../../../../03-接口与协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>)及[验收清单](<../../../../06-补充资料/01-专项与评审/大树全产品测试验收清单 V1.0.md>)。候选机器稿为[任务中心目标稿](<../../../../../dashu-ai-services/task/dashu-task/openapi.worker-task-background-target-v1-review.yaml>)、[统一成果稿](<../../../../03-接口与协议/02-服务 API 分册/openapi.worker-background-artifact-v1-review.yaml>)和[部署证据稿](<../../../../03-接口与协议/02-服务 API 分册/openapi.worker-deployment-evidence-v1-review.yaml>)。以当前工作区的同批稿件为审核对象，无需外部工单或共享链接。

| 审核项 | 责任域 | 确认的文档口径 | 用户审核 | 责任域签认 |
|---|---|---|---|---|
| BG-J01 · D1–D4、D7–D8 | 任务中心、Worker、Identity、网关、部署 | 目标档操作目录、调用主体与受众；目标领取窗口必填，`STARTED` 原事件独立查证，委托、`OPEN`、实际许可不能互相替代；首批越界拒绝、不裁剪，工作流和研发相邻分支不继承启用结论。 | 同意 | 未签认 |
| BG-J02 · D5–D6、D9–D11 / `BG-S27` | 任务中心、Worker、部署、网关、计量、统一成果 | 区分首次结果写入、原报告回执与当前任务状态；已 `OPEN` 未提交 `EXECUTE` 须按原绑定取可信闭合及计量空集，再独立核对停止和容量，不当作 `NEVER_OPENED` 或成功；原成果事实、接纳保护与计量证据各自独立。 | 同意 | 未签认 |
| BG-J03 · D12–D13 / `BG-S28`–`BG-S29` | 网关、Worker、任务中心、统一成果 | JSON/SSE 调用关联头只给可信宿主，任务中心核对网关原发送事实后分阶段给成果侧；不扩大查证权、不替代结算。段 GET 区分四态，仅确无在途且有权并经 PUT 原子复验可续原段。 | 同意 | 未签认 |
| BG-J04 · D14–D15、D17 / `BG-S30` | 部署（证据按两种后端区分）、任务中心、Worker | 原 UID 未知不释放、不重派；待绑定 `EXECUTE` 不刷新原 `PREPARE`；失联由部署方独立封闭出站、停止原实例并保全证据，不代写成果或结果。 | 同意 | 未签认 |
| BG-J05 · D16、D18 / `BG-S31` | 任务中心、Worker、Identity、部署 | 短租约错过原发起上界即封闭，不补发续活；锁版 `EXECUTE` 读回不因原预览到期而拒绝，当前租约、权限与围栏仍须独立复验。 | 同意 | 未签认 |

责任域列说明契约归属，不是发送名单。封版后如变更已审核条目，应记录差异并重新审核受影响项。用户审核结论、责任域签认和真实联验分别记录，不相互替代。

### BG-J01 核对表：任务中心侧操作

路径均相对 `/internal/v1`。**目标稿**为上列任务中心目标 OpenAPI；**协调稿**为[任务协调 OpenAPI](<../../../../../dashu-ai-services/task/dashu-task/openapi.task-coordination-v1-review.yaml>)及[协调分册 §4.12](<../../../../03-接口与协议/02-服务 API 分册/模块附件/任务中心/大树任务协调模块 API 接口详细设计 V1.0（评审稿）.md#412-后台执行协调harness-worker>)。前三类 Worker 受众均须与原 Worker Workload mTLS 叶证书绑定并在线验真，不接受桌面、BFF 或 `X-Task-Delegation` 替代；Identity 走独立对端认证。

| 线规来源 | 操作与现有路径 | 调用方与专用凭据 | 适用回执及边界 |
|---|---|---|---|
| 目标稿 | `claimNextBackgroundTask` · `POST /worker-claims` | Worker · `workerRuntime`，另须 `X-Worker-Claim-Admission` | `200` 为持久领取决定：三项齐全或三项均为 `null`；依赖故障走该操作错误响应，不当作确空。原窗口外不写式重放。 |
| 目标稿 | `readCurrentTaskExecutionBinding` · `GET /tasks/{task_id}/attempts/{attempt_id}/execution-binding` | Worker · `taskRecovery` | `200` 为原绑定和锁版引用，不授执行权；旧纪元 `409001`，无权 `403001` 或隐匿 `404001`。 |
| 目标稿 | `readEffectiveRuntimeConfig` · `GET /runtime-configs/{config_id}/versions/{version_id}` | Worker · `runtimeRead` | 仅 `phase=EXECUTE`；`200` 为锁版 v2 完整配置。失租或围栏冲突 `409001`；原预览到期不单独拒绝。 |
| 目标稿 | `completeWorkerClaim` · `POST /worker-tasks/{task_id}/claims/{claim_id}/results` | Worker · `workerRuntime` | `200` 为原报告处理的 `Task`，可为 `RECONCILING`；旧租约失效不准新写，有现时查证权限才可取已持久原回执。同键异参 `409002`。 |
| 目标稿 | `checkWorkerRuntimeAuthorization` · `POST /worker-runtime-authorizations` | Identity · `identityRuntimePeer` 固定叶证书 | `200` 为当前授权核验事实，不等于已执行或可出站；不接受 Worker Bearer。策略源不可用走 `503002`。 |
| 协调稿 | `readWorkerClaim` · `GET /worker-tasks/{task_id}/claims/{claim_id}` | Worker · `workerRuntime` | `200` 为原 `Claim` 的当前事实，不证明 `STARTED` 受理；过期或撤权不发新委托，不据此开工。 |
| 协调稿 | `renewWorkerClaim` · `POST /worker-tasks/{task_id}/claims/{claim_id}/renewals` | Worker · `workerRuntime` | `200` 为 `Claim` 与 `next_action`；当前 `CANCEL` 优先于历史 `CONTINUE`，不延长租约。旧纪元 `409001`，同键异参 `409002`。 |
| 协调稿 | `recordWorkerClaimEvent` · `POST /worker-tasks/{task_id}/claims/{claim_id}/events` | Worker · `workerRuntime` | `200` 为事件受理的任务快照，不授出站权；未知按原 `event_id`、序号和原报文查证，不用领取 GET 代替。同键异参 `409002`。 |

协调稿仅为后三项提供沿用的线规；对重叠操作以目标稿为准。尤其领取窗口头在目标档是必填，协调稿的可选形状和历史描述都不是目标档降级路径。表中只列核对所需的关键响应，完整错误码仍按各自操作定义；实际受众装配待联验。

### 静态验证与真实联验交接

- Mermaid 11.17.2 官方解析：相关方案和本设计共 72 张图通过，其中 31 张流程图、35 张时序图、4 张状态图及 2 张 ER 图；只核验解析，未验证 SVG 渲染。
- 三份候选 OpenAPI 通过 YAML 唯一键、内部引用和 JSON Schema 校验；33 个正反报文断言覆盖领取确空与非空、`EXECUTE` 参数、成果段、发送事实和双后端证据。Worker API §1.1–§1.7 的例文另通过 41 项结构校验，并核对七项操作的凭据受众及共享原领取和锁版配置引用。目标领取窗口必填、协调兼容稿可选。在线权限、真实状态与业务准入仍须独立核验。
- D1–D18 已按权威分册复核：窗口缺失或过期、`STARTED` 未确认、许可未应用或迟到、`REL-05` 输入越界、失租后的原报告回读、成果证明未知均按文档反例走查。部署证据区分 `UNKNOWN`、`NEVER_CREATED` 与依赖错误；通用 `CONFIRM` 例不作为后台目标例。
- 双后端各自按下表补齐证据。在同一受管测试环境用同一账号和一个原任务走 `REL-05`：先完成自动注册测试登记与 slot、根预算、权限和 v2 配置前置；再走实际领取、网关调用、计量、成果接纳及桌面授权读回；随后按原坐标注入失联、乱序/迟到与不确定回执，按相同前置复验，核对原占位、原成果并清理。断言以[跨服务验收方案](<../../../../06-补充资料/01-专项与评审/大树P0-BG跨服务交接与故障恢复验收方案 V1.0（评审稿）.md>)及验收清单 `BG-S10`–`BG-S15`、`BG-S27`–`BG-S31` 为准；本轮均未执行。

| 环境档 | 需记录的主体与版本 | 需回收的独立证据 | 当前状态 |
|---|---|---|---|
| Docker/gVisor | 待绑定实测环境、原 Worker 登记与 slot、任务中心和部署主体及受众、Docker/runsc、Higress 和应用版本 | 原容器 ID、出站确实封闭与实测耗时、进程树停止、容量释放、证据保全及清理支持 | 未实测；实际环境、版本和证据未提供 |
| Kubernetes/gVisor | 待绑定实测集群、原 Worker 登记与 slot、任务中心和部署主体及受众、Kubernetes/RuntimeClass/runsc、Higress 和应用版本 | 原 Pod UID、出站确实封闭与实测耗时、进程树停止、容量释放、证据保全及清理支持 | 未实测；实际环境、版本和证据未提供 |

两档均须按原环境验证真实受众装配、Higress JSON/SSE 响应头、20 秒出口保护及 40 秒停止交付预留；目前没有真实跨服务回执，不据此签认、冻结或启用。
