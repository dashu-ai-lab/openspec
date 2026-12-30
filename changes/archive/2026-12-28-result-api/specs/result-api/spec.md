## ADDED Requirements

### Requirement: RA-01 目录分档与字段唯一归属

统一成果 API 设计 MUST 以正式技术方案与成果 API 正式分册为唯一基准，逐操作记录方法、路径、`operationId`、调用者、受众、动作、字段权威、消费方、必填/可空/缺省、边界、状态、错误、幂等与恢复，并将 14 项正式设计操作、3 个默认关闭私有候选、控制面公开投影、任务中心 A14、Engine 只读证据端与公共约定分开。按 `(method, path)` 和 `operationId` 去重，逐字段 MUST 说明命名、来源、缺失行为与兼容影响；方案问题与协议问题分别登记。不得以实现决定设计、以静态机器稿当作全域线规，或把同宿主应用端口写成 HTTP 路由。

#### Scenario: 目录与机器稿不一致
- **WHEN** 对照分册 §接口目录、[A0 台账](../../../2026-12-28-implement-unified-artifact-service/api.md)、[A0 机器稿](../../../2026-12-28-implement-unified-artifact-service/artifact-service.openapi.draft.yaml)与控制面 19–21 公开投影
- **THEN** 14 项正式设计操作保持方法、路径与 `operationId`；保护申请、原保护读取、原写入关闭只作 `x-contract-status: JOINT_REVIEW_REQUIRED` 且 `x-default-enabled: false` 的私有候选，公开 `/api/v2` 不因映射新增入口，A14 与 Engine 证据端不列入成果入站目录。

#### Scenario: 同名字段出现在不同权威
- **WHEN** `manifest_digest`、`dependency_manifest_digest`、`content_digest`、`result_write_digest` 或 `version_ids` 在方案、分册、机器稿与对端契约中同时出现
- **THEN** 指明各自权威、覆盖内容、消费方与可否互代；成果清单摘要不与 Definition 依赖清单摘要、文档版本摘要或片段正文摘要混用，W1 单 UUID 版本集不外推到 A14 通用不透明集，缺可验证对端不得复用。

### Requirement: RA-02 按可信来源隔离写入并按原键查证

成果服务 SHALL 先按真实 mTLS、专用 Bearer、原绑定与 `source_kind` 判档，再由 WORKFLOW、BACKGROUND、LOCAL 各自的实时资格与原意图核验决定推进；不得根据报文形状或 Schema 匹配回退到较弱分支。清单、逐 slot 来源、固定段号、长度、摘要与实际字节 MUST 在创建时锁定；写命令使用原 `submission_key`／`commit_key`，段 PUT 以路径加锁定清单绑定原键。应答未知只允许按原键只读查证，不得换键、重跑外部动作或据失败响应推断未写。

#### Scenario: 错源、错设备或跨阶段复用证据
- **WHEN** 已认证 Worker 请求 WORKFLOW 写入、LOCAL 请求设备与原领取不符，或把上一阶段的 Engine 原意图与任务中心 A10 判定复用至另一阶段
- **THEN** 本次推进被拒绝且不回退另一分支，锁外核验在各自不可逆准入点严格复核有效期、回显和本地围栏；不因拒绝推断原物理对象未写。

#### Scenario: 丢回执、段状态未知与跨纪元补提交
- **WHEN** 创建、段上传、封存受理或最终提交的应答丢失，或旧纪元迟到写入要求补提交
- **THEN** 只按原 `submission_id`、`upload_id + part_no`、`operation_id` 与提交键查证；W1 与 BG 分别按本档规则解释 `PENDING/INTENT/VERIFIED/UNKNOWN`，只有 `VERIFIED` 证明实际字节，未获独立恢复决定或原写未证实收口不得跨纪元补提交，已有原证明不改写。

#### Scenario: 无批次但已有可信止写记录
- **WHEN** 获独立关闭事实读权的 `FACT` 在原批次尚未创建时按原六坐标查询
- **THEN** 返回标准成功信封且批次／操作／证明三项为 `null`、`write_closure` 非空；只有权威 `DRAINED` 才证明排空，不得虚构批次、封存证明或可接纳引用，也不适用于 `ACCEPTANCE`。

### Requirement: RA-03 事实、完整性、接纳保护与止写分层

成果服务 SHALL 把原提交事实、本次限时完整性证据、当前查证/读取授权、接纳保护和清理关闸分为不同动作与受众。`FACT` 不证明内容当前完整；`ACCEPTANCE` 须精确匹配原 `proof_ref` 并只出 `evidence_ref`、版本集、保留修订与期限，不授内容访问、恢复或保护。保护申请、原保护读取和原决定查询 MUST 使用同一 `acceptance_id` 与独立身份；释放只接受同 ID、完整原绑定且必要时匹配 `hold_ref` 的权威持久 `ACCEPTED` 或 `CLOSED_WITHOUT_ACCEPTANCE`。

#### Scenario: 保护回执丢失且决定先关闭
- **WHEN** 任务中心未收到保护回执、已持久关闭同一 `acceptance_id`，随后保护申请迟到
- **THEN** 只按原 ID 查原保护，不换 ID 重取或接纳该 ID；成果服务核实匹配的原关闭决定后释放迟到保护，`PENDING`、`UNKNOWN`、错误、到期、根终态、TTL 或 Engine `SUCCEEDED` 均不释放。

#### Scenario: A14 错档或止写受理被当作排空
- **WHEN** W1 WORKFLOW 隔离档的 `PENDING`、`accept_before`、`checked_at` 被带入 A14 活动通用档，或止写返回 `202` 后即要求清理
- **THEN** 两档分别验收且不出正向证据：活动档保持 `UNKNOWN/ACCEPTED/CLOSED_WITHOUT_ACCEPTANCE` 与不透明版本 ID，单 UUID 必须等于原证明且与原保护一致；止写 `202` 只证明受理，不加 `operation_id/status/Location`，只有独立授权的 `FACT` 给出 `DRAINED` 才是排空依据。

### Requirement: RA-04 逐 slot 来源闭包、撤权与逻辑头 CAS

成果服务 SHALL 在封存清单时按文件 slot 冻结最小来源引用及其摘要并纳入 `manifest_digest` 与 `request_digest`；无法精确归因时使用真实来源并集，空外部来源也须权威证明。读取、签票、兑付、分享与续改取材 MUST 对实际接收主体在线复核原版本、相应摘要和当前适用策略：默认 `FOLLOW_SOURCE`，`INDEPENDENT` 只能由所有适用来源权威批准，不能由执行端、成果服务或任务所有者自报。逻辑头只按任务中心原决定与 `expected_head_ref` 条件比较推进，续改绑定确切父版本且只追加不可变版本。

#### Scenario: 单项来源撤权而任务权限不变
- **WHEN** 成果申报引用两个获准来源，任务权保持不变时只撤销其中一个来源
- **THEN** 列表、历史版本详情、旧票据、HEAD、GET、Range、流中续发、下载与续改均按适用策略拒绝；权限权威故障明确失败而不返回空列表或空来源，已交付字节不可追回但后续请求拒绝，原提交证明不改写、任务成功不改判。

#### Scenario: 同原 head 并发决定或无法证明独立派生
- **WHEN** 两项 CAS 决定以同一原 head 并发推进，或受限内容无法证明独立披露及精确读回证据
- **THEN** 仅一项成功，冲突原回执持久化为 `409001`，同键异参 `409002`，后续 head 不改写第一次回执；缺可验证对端的成果不披露、不再注入，`INDEPENDENT` 分类或批准失效同样阻断受影响成果。

### Requirement: RA-05 按确切已接纳版本和实时权限提供受管读取

成果服务 SHALL 让 08 列表、09 指定版本、10 当前 head、11 head 决定、12 票据、13 GET 与 14 HEAD 各自按当前主体、设备、任务接纳事实与来源约束在线核权。历史列表固定当时接纳的原 Ref，详情只返回明确获准 head；票据 MUST 绑定实际员工/设备、动作、确切版本与摘要及原绝对截止且不续期；内容请求先核权后读取，BFF 不代理或落库正文，不跳转对象供应商。

#### Scenario: 旧票据、范围与撤权并发
- **WHEN** 员工持仍在有效期的票据请求 HEAD、GET 或单个 Range，而当前任一适用来源权限已撤回或票据绑定不符
- **THEN** 拒绝读取且不泄露对象大小或字节；流中发生撤权则在批准的有界复查边界内停止继续传输，不伪造 HTTP 状态或成功回执；多段 Range、越界或改读当前 head 均不允许。

#### Scenario: 普通读取时 Engine 或来源权威故障
- **WHEN** 已接纳成果的普通读链遇到 Engine 单纯不可用，或列表时权限来源返回未知/故障
- **THEN** 普通读不回查 Engine，仍按任务持久接纳事实与当前可见性提供确切版本；权限来源故障则失败关闭，不伪装成合法空列表、隐藏总数或改用当前 head 兜底。

### Requirement: RA-06 容量、错误线规与候选门禁

本设计 MUST 只把 reserve 独立清单请求体的 65,536 字节上限视为已确认取舍；1 MiB／8 MiB 段、1–100 项、单项 100 MiB、合计 512 MiB、票据 TTL、流中撤权复查、读证时窗与保留参数均为候选，不写成线上默认。错误沿用已登记错误码并按责任域区分，HTTP 文件协议例外与容量、时窗、权限动作 MUST 保持待联签；3 个私有候选、全部档位及 25 项权限动作默认关闭，[F01–F07 门禁移交](../../../2026-12-28-implement-unified-artifact-service/design.md#阶段边界与门禁移交)不等于解除或启用。

#### Scenario: 多种上限同时命中
- **WHEN** 清单请求体、文件数、名称长度、段数、单项与合计大小以及流中撤回预算同时接近候选阈值
- **THEN** 各上限分开量测并同时生效，超限在受理或预占前以 `400003` 拒绝，不自动拆批、截断或静默裁剪必需材料；网关限体映射与超限错误顺序仍标为待联签，不以任一候选阈值宣称完整政策已就绪。

#### Scenario: 静态校验通过但未联签
- **WHEN** 机器稿、正反样本、Mermaid 解析或 `openspec validate --strict` 通过，而权限动作、HTTP 例外、A14 两档与跨域证据未签认
- **THEN** 仅记录静态自洽证据；`400001/400002/400003`、`403001`、`404001`、`409001/409002`、`412001`、`503001–503004`、`504001` 按责任域不互代，不登记权限、不挂载候选、不提升验收 Case、不宣称契约冻结或生产放行。

### Requirement: RA-07 协议与技术方案时序一致

交付 MUST 把已核验协议同步到直接受影响的正式技术方案和模块时序，标清调用方、`/api/v2` 与 `/internal/v1` 与 `/api/v1/artifact-access` 分层、进程内应用端口、权威动作、原键查证及正常/拒绝/恢复分支；已对齐或无关的图只记录核验结论。机器稿、静态样本、图与 RA-01–RA-07 及验收 Case MUST 可互相追溯，未联签调用明确标为候选并列明责任方和证据门槛。

#### Scenario: 两端时序对同一交接表述不同
- **WHEN** 核对成果主方案 §4.3/§6.2、总体图 2B、控制面 SEQ-01/07/10、Engine、Harness Worker、任务中心、企业知识与桌面方案中的同一成果交接
- **THEN** 两端对方向、坐标、调用条件、原键查证与结果分支一致；不补造操作、不把候选画成上线调用，无法确认的分支有候选标记、责任方和阻断条件。

#### Scenario: 静态核验与真实联验分离
- **WHEN** 设计阶段完成目录、字段、样本、机器稿与图的静态对照并写出后续联验计划
- **THEN** 静态通过不提级 `REL-05/06/11/12/21`、`P0-08-*`、`P1-08-*`、`P1-10-*` 等 Case，也不执行或勾选真实三来源联验、权限登记、装配接线、OpenSpec 归档或上线放行。
