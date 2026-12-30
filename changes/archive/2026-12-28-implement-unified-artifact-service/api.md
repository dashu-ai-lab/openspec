# A0 统一成果服务 API 覆盖与缺口台账

本页是新编的独立 OpenSpec 评审稿，已于 2026-12-28 按设计交付封版归档（`--skip-specs`，见[归档说明](design.md#归档说明)），不是找回原稿；归档不等于已完整冻结、实施准入或发布证明。首期设计包含 WORKFLOW、BACKGROUND、LOCAL、多文件和受管对象存储；所有档位在本稿均不启用。机器稿：[OpenAPI 3.1](artifact-service.openapi.draft.yaml)；标明 `x-contract-status: JOINT_REVIEW_REQUIRED` 和 `x-default-enabled: false`。`paths` 有 14 个正式设计操作及 3 个私有候选；后者供联签/校验定位，不计正式目录、不发布。`x-profile-coverage` 描述经过可信身份判档后可核验的部分，`x-unfrozen-coverage` 和 `x-peer-contracts` 是缺口/跨域依赖，不是请求字段、默认值或开放路由。

## 依据与优先级

| 代号 | 权威材料 | 用法 |
|---|---|---|
| D | [成果技术方案](<../../../../01-现行技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) §§3–7、9–10 | 独立领域、三来源、批次/存储、授权、读取及退出门禁；逻辑字段、候选容量不等于完整 wire schema |
| A | [成果 API 正式分册](<../../../../03-接口与协议/02-服务 API 分册/大树统一成果服务 API 接口详细设计-正式版-V1.0.md>) | 14 项目录、W1、原写关闭、接纳保护和后台分面，以及控制面和读侧边界 |
| W1 | [WORKFLOW 单根 JSON 机器候选](../2026-12-27-workflow-engine-api/openapi.artifact-workflow-w1-review.yaml) | 严格单根小 JSON，把有依据的 Schema 以 `W1` 前缀收录；`manifest_schema_version` 的类型和值仍未决 |
| BG | [后台小文本机器候选](<../../../../03-接口与协议/02-服务 API 分册/openapi.worker-background-artifact-v1-review.yaml>) | `P0_BG_TARGET_V1`、仅 RELEASE 单 PRIMARY，以 `BG` 前缀收录；网关/任务资格、A14 是外部权威，不收进本服务入站 |
| T | [任务协调模块 A14](<../../../../03-接口与协议/02-服务 API 分册/模块附件/任务中心/大树任务协调模块 API 接口详细设计 V1.0（评审稿）.md>)；[活动 OpenAPI 及隔离 WORKFLOW 候选](<../../../../../dashu-ai-services/task/dashu-task/openapi.task-coordination-v1-review.yaml>) | `AcceptanceDecisionFact` 活动字段对照；`x-w1-joint-review.reviewOperation.successData` 另管 PENDING、原截止和查证时刻 |
| CP | [控制面正式协议](<../../../../03-接口与协议/01-平台权威契约/大树控制面 API 协议-正式版-V1.0.10.md>) 19–21 / §3.4；[联合评审](<../../../../03-接口与协议/01-平台权威契约/大树控制面 API 交接契约修订（联合评审稿）.md>) §6.9 A4 | 仅用于稳定消费映射；公开 121 项基线与 `Ticket` 不变 |

共同约束（D §5.2、A）：实际授权由信任上下文取得，禁止自报身份/设备/租户头；写命令 POST 原 `Idempotency-Key`（16–128 ASCII），段 PUT 使用原路径和锁定清单，保护 PUT 使用原 ID。业务 JSON 标准信封 `code/message/data`；失败 `data:null`，状态真实，401 的 `WWW-Authenticate`、405 无正文并带 `Allow`。响应回传 `X-Request-ID`、`Cache-Control: no-store`、适用 Trace Context；追踪不参与身份或幂等。严格 JSON、独立受众、固定源、不重定向。业务格式与大小、可见性和冲突、依赖故障使用已有错误码；不得用失败/404 证明未写，HTTP 文件协议例外尚未冻结。

## A0 01–07 提交与查证

| 编号 / operationId | 有机器形状的部分 | 仍缺／联签项 |
|---|---|---|
| 01 `reserveArtifactSubmission` | 201 + 原批次 Location；W1 原运行绑定和单根项；BG 原领取、调用、模型和单 PRIMARY；独立 JSON 原始 UTF‑8 正文 65,536 字节上限（含边界，解析前；超限不受理、不拆批） | W1 `manifest_schema_version` 类型/值，通用 LOCAL/多文件和逐 slot 来源/父链外部线规，Body 超限网关映射；65,536 不是文件大小上限 |
| 02 `getArtifactSubmission` | 原批次只读；W1 上传计划为每原段号/长度/摘要，BG 为固定存储分面、段大小/数/截止 | 通用上传计划及 `storage_kind` 值域；失租走治理 FACT，不沿用旧凭据 |
| 03 `uploadArtifactPart` | 固定路径、二进制、`Content-Length`、RFC 9530 `Content-Digest`；两档各为段 1，只有 VERIFIED 表示实际字节 | 通用零长度允许规则、分段上限、条件写实际对象能力、段/主体/字节匹配需运行验证 |
| 04 `getArtifactPart` | W1 非 VERIFIED 仍回期望长度/摘要；BG 非 VERIFIED 二者为 null。重试必须保留原段与资格；BG 只有权威 PENDING 加锁复验可续写 | 形状有重叠，不能以报文推断身份；其他档状态/值未定 |
| 05 `commitArtifactSubmission` | 原 commit 键，JSON `manifest_digest,binding_digest`；202 + 原操作 Location，只是受理 | 规范编码/跨语言向量与其余档位的完整证明尚待联签 |
| 06 `getArtifactOperation` | W1 内嵌原证明及按状态 null、`failure_code`；BG 仅 `SUCCEEDED` 有 `proof_ref,artifact_refs`，未知不伪造失败 | 通用/LOCAL 逐状态回执，保留、跨纪元联验 |
| 07 `lookupArtifactCommitment` | 原六坐标 + `evidence_use`；ACCEPTANCE/精确 FACT 传原 `proof_ref`。W1 使用展开坐标/`checked_at`；另有可信关闭、没有批次且三项为 null 的 FACT。BG 使用外层 `evidence_use`；FACT 三选一，ACCEPTANCE 仅 `proof+integrity` | 档位/用途不能只看 Schema；07 不能授权恢复/内容访问，ACCEPTANCE 不持有保护。通用/LOCAL 完整报文、时窗和权威故障仍待联签 |

W1 写四阶段以 Engine 只读原意图和 A10 分别核验；WORKFLOW 的 `execution_id=run_id`，依据本档为 UUID。BG 用 A10 之外的独立 Worker 资格端，由任务中心核验可信网关送出和空来源；`execution_id=claim_id`。各写阶段有效证据不得跨阶段复用。BACKGROUND 存储策略的媒体类型、大小以获批锁定值为准，不取 W1 的 JSON 约束。LOCAL 按已认证员工、设备、受管原生执行和原 claim 核验；真实本机路径、普通 UI 或 Worker 资格均不可替代。

多文件及对象存储尚无完整入站报文。D §§3.2/4.1–4.5/6.1.1/7 的已知设计：冻结逐 slot 来源/父版本、完整摘要、固定段号和长度，保守使用真实来源全集，只有权威可证明空外部来源；全部文件可用且通过扫描才原子提交。对象段条件创建、核实确切版本并查原键，未知不得换键重传或提前释放容量。小对象 1 MiB、8 MiB 大对象段、最多 100 项／单项 100 MiB／合计 512 MiB 是方案初始容量候选，不当成默认线上策略。LOCAL 设备证明、真实来源/网关证据承载、多文件完整清单和通用证明、供应商/桶策略/密钥/扫描/保留均未冻结。DEBUG 默认不启用，对员工正式读取不可见。

## A0 私有候选：保护与关闭

| 路由 | 状态与可核验部分 | 不代表 |
|---|---|---|
| `PUT /internal/v1/artifact-acceptance-holds/{acceptance_id}` `acquireArtifactAcceptanceHold` | W1、BG 分别用 `{proof_ref,evidence_ref,retention_revision,version_ids,accept_before}`；200 原 Hold。路径是唯一幂等锚点；按独立保护写身份。与清理关闸同围栏，核实原持久登记和证据有效 | 不授读取权、不替下一次接纳续期，不存在主动释放命令 |
| `GET /internal/v1/artifact-acceptance-holds/{acceptance_id}` `getArtifactAcceptanceHold` | 无 Query/Body；独立保护读身份；200 原 `acceptance_id,hold_ref,status,proof_ref,version_ids,accept_before`，`HELD/RELEASED` | 不是重做 PUT；未知/404/超时不是可换 ID 的证明 |
| `POST /internal/v1/artifact-write-closures` `closeArtifactOriginalWrite` | W1 原运行/原键的专用停止候选；锁外 A10 STOP 核验，围栏内关闭，即使原批次尚未创建。202 仅受理，授权的原 FACT `DRAINED` 才证明排空；关闭不覆写已成功的原 proof | 不纳入 14 操作，不授执行/删除/读取；止写 `202` 的专用例外已在评审稿登记：按原坐标走独立授权的 `FACT`，不加操作 ID、状态或 `Location`；仍待成果、任务中心、Engine 与接口规范联签，未获批不得启用 |

`components.schemas.AcceptanceBinding` 是与任务活动 A14 `AcceptanceDecisionFact` 对照的内部通用投影：`acceptance_id` 在 A14 外层，同一 `task_id,attempt_id,source_kind,purpose,execution_id,epoch,proof_ref,version_ids` 在决定内，活动决定另含 `hold_ref,decided_at`。保留活动类型及 WORKFLOW `execution_id` 小写 UUID 条件，通用 `version_ids` 为最多 100 项非空唯一的不透明 ID 集（规范升序和 int64 上界另验）；W1 保护/取证用 `W1VersionSet` 单个成果 UUID，BG 单元素不透明版本 ID。不要把 A14 通用集收紧为 W1，也不把受众、授权、证据或保留信息推断为 A14 固有字段。

A14 `GET /internal/v1/artifact-acceptance-decisions/{acceptance_id}` 属任务中心。活动报文只有 UNKNOWN/ACCEPTED/CLOSED_WITHOUT_ACCEPTANCE；W1 `PENDING`、`accept_before`、`checked_at` 只取隔离候选，不能外推至 BACKGROUND/LOCAL 或向活动响应添加字段。新建保护前的 A14 原登记核对与本域围栏裁决分离；释放只接受同 ID、确切绑定匹配的持久 ACCEPTED（须匹配 `hold_ref`）或 CLOSED_WITHOUT_ACCEPTANCE（无 `hold_ref` 的迟到保护按原绑定规则处理）。PENDING、UNKNOWN、失败、到期及根终态均不释放。W1 获准重取须确认旧 ID 已关闭且未接纳，并留用原证明、版本和总截止；未签前禁用。实际认证、在线原绑定和同一事务必须另验。

## A0 08–14

读侧均不以普通运行详情、旧票据、其他版本或 Engine 当前可用性替代已持久接纳的原 Ref；任务及来源权限逐次核对，未知失败关闭，输出不含对象定位、正文（13 除外）或隐藏对象信息。包结构/字段按 D §5.2/§6 与 CP 已知消费映射做静态投影，不推定完整私有线规。

| 编号 / operationId | 已知请求及响应投影 | 核心拒绝和缺口 |
|---|---|---|
| 08 `listTaskArtifactVersions` | `task_id`，稳定 `cursor`、`limit` 默认 50、上限 100（映射 CP 19）；200 `{items:[Artifact],next_cursor}`，无下一页 null，合法空集 `[]`。Artifact 为 `id,version_id,digest,name,media_type,size_bytes` | 只返回任务实际接纳原版本，无隐藏总数或名称；权限来源故障不伪装空列表。私有过滤全集、游标格式/保护策略待联签 |
| 09 `getArtifactVersion` | `artifact_id,version_id`，200 确切 `Artifact`；不含正文或底层地址 | 不用 head 替代；私有材料调用资格、权限证明承载与隐藏映射待联签 |
| 10 `getArtifact` | `artifact_id`；200 当前明确批准的 head `Artifact`，未批准不挑最新 | 失效不降级历史或其他对象；无 head 状态/错误及身份档待联签 |
| 11 `acceptArtifactHeadDecision` | `artifact_id`、原 `Idempotency-Key`，`decision_ref,expected_head_ref`（首次明确 null）、`new_head_ref,accepted_task_id,accepted_attempt_id`；200 原决定回执和此次确切 Ref | 同一原 head 的 CAS 冲突回执持久化（409001），同键异参 409002；以后 head 不改原回执。200 完整字段、治理验真与原键派生未冻结 |
| 12 `issueArtifactAccessTicket` | `artifact_id`、原 `Idempotency-Key`，`version_id,digest,action=READ\|DOWNLOAD`；200 `url,expires_at,artifact` 仅可证的基础字段（CP 21 不加字段） | 私有回执必须有绑定同一原动作、URL、原绝对截止和确切 Ref 的权威证据；缺证不转交。A4 承载、设备证明、固定 Content origin、原键过期查证、TTL 仍待联签；通用 409 不可换键 |
| 13 `readArtifactContent` | `ticket_id`，单 `Range` 及 `If-Range` 评审，逐次授权后 200 全文或 206 片段；强 ETag、实际 Content-Length、206 Content-Range，安全媒体类型和附件名 | 禁止多段/越界和错权限，不泄露对象大小；若已开始流，在批准复查边界内停发，不能伪造成功。条件处理、416 等 HTTP 例外、预览类型和流限值待签 |
| 14 `headArtifactContent` | `ticket_id`；同票据及当前权限，无正文的已知 200 元数据；条件响应形状未冻结 | 不因无正文而跳过验权；条件头/比较顺序、HEAD/Range 交互、304 或其他状态和错误承载待签，不凭目录推定具体报文 |

## 七项 A0 缺口的送审清单

以下是 D、A 已确定的行为及待交付的线规，不增开路由，也不扩展 W1 或 P0_BG 的成功报文。机器稿 `x-unfrozen-coverage` 对应这七项；各项均未冻结。

| 缺口 / 门禁 | 本轮可确认的设计边界 | 责任域须提交的线规和首验 |
|---|---|---|
| DEBUG · F01/F02/F07 | `DEBUG` 是隔离用途，不是第四种来源。按已封存的 DEBUG 版本与原运行判档；W1 RELEASE 写资格及普通 08–14 正式成果读链均不能借用（D §§3.1、6.1；A 的 W1 章节）。 | Engine、任务、Identity、成果提交 DEBUG 写资格、原证明/接纳、隔离读取及保留线规。沿用 `P1-10-12/14` 验整图及获准单节点，不执行上下游或生成正式成功；即使封存，也不能用普通正式列表/票据取到调试成果。 |
| LOCAL · F01/F02/F04/F07 | 原绑定含 `task_id/attempt_id/claim_id/epoch/device_ref/effective_runtime_config_ref`；只信实际员工、设备和原生受管导出证据，正文不由控制面代理（D §§3.1、4.5、5.1）。失租后只授权治理查证，不恢复旧设备写权。 | LOCAL、Identity、任务、成果提交设备/原生导出证据、当前写资格、01–07 逐状态回执及查证/保护线规。`REL-06` 使用真实受管设备生成并接纳确切文件；验错设备、自报路径、失租和丢回执重启。同名文件不能替代原版本。 |
| 多文件 · F02/F04/F07 | `slot` 从 1 连续唯一、升序规范编码；锁定逐项原字节长度/摘要、固定段、确切父版本与真实来源闭包。不能精确归因时用实际来源并集，空集也要有权威证明；默认 `FOLLOW_SOURCE`，所有适用权威批准才可用 `INDEPENDENT`。所有段验证、全项扫描通过后，在同一成果事务提交全部版本、证明与原回执（D §§3.2、4.4、5.2、6.1.1）。 | 成果、任务及来源权威提交清单/角色/分段/源闭包及全批证明 Schema、原键与摘要向量，包括 65,536 字节清单边界。按 `P1-08-01` 与 D §9.2 验并发同键、失段/坏摘要/扫描失败整批无成功，丢提交回执仍查到原 Ref 集。 |
| 受管对象存储 · F03/F04/F06/F07 | 小对象认证密文与段事实同事务；对象分支先留原写意图，再锁外条件创建，核验确切对象版本和真实字节。超时、普通 404、ETag 或对象列表空均不作否定/完整性证据；未知保留占用，写、读、清理角色分离（D §§4.1–4.4、7.2–7.3）。 | 成果、存储、DB、安全提交实际供应方条件创建/版本语义、策略值域、密钥/扫描/角色/保留及恢复参数；1 MiB 和 8 MiB 仍是候选，不设为线上默认。真实 PG＋对象存储验写成功丢应答后只查原段且无第二次物理创建，再验损坏、保护/清理竞争、备份恢复。 |
| BACKGROUND 超出小文本 · F01/F02/F07 | 通用后台独立核对原领取、Worker/泳道、锁版配置、真实工具调用与受管文件集；非空来源据权威读取回执累计。`P0_BG_TARGET_V1` 仍是单 `PRIMARY` 小文本、`EMPTY_EXTERNAL`；不扩字段、不向 Worker 完成报告加 `proof_ref`（D §§3.1、6.1.1、9.1；A 的 BACKGROUND 章节）。 | Worker、网关、计量、任务、成果与来源权威提交多调用和非空来源承载、通用文件/证明及接纳保护；`REL-05` 仍只验小文本。按 D §9.1 多文件导出另验真实模型与只读工具、非空来源、多文件、计量闭合及回读；丢回执不补发调用或重传未知段。 |
| W1 `manifest_schema_version` · F02 | A 的 W1 01 要求此字段；现稿的非 null 约束只是结构占位，`unresolved-fixture-only` 不可发到线上，BG 的 `1` 不得借用。清单版本不是 DSL 版本、存储策略版本或 Definition 依赖清单版本。 | 成果与 Engine 共同提交类型、允许值及其清单规范编码、未知版本处置及兼容/保留规则。同一向量给出确切输入、规范字节、`manifest_digest` 与原键，双端一致；另验省略/null/未知版本、版本变更不可视为同参、历史原键读回不重写。原向量和类型未签前不配置默认或自动协商。 |
| 08–14 读侧 · F01/F05/F06/F07 | 已接纳后普通读不调用 Engine；权限权威故障不回假空。历史按确切 Ref，head 只按批准 CAS；票据回执必须证明同一原动作、URL、原绝对截止及版本。A4 缺证/错绑时控制面 `502001` 且不转发 URL，公开 `Ticket` 仍是原三字段（D §6；CP §3.4、A4）。 | 成果、任务、Identity、控制面、桌面提交私有游标、治理回执及验真、A4 证据和设备承载、固定源、完整 HEAD/Range/条件响应及撤权预算。`REL-11/12` 和 `P0-08-01～05`、`P1-08-01～03` 验跨设备/租户拒绝、旧票据不续期、获准后撤权、历史 Ref 与 CAS、已接纳时 Engine 单纯故障不阻普通读。 |

联签按[任务清单](tasks.md#2-联签与实施准入)分别收证。A14/权限前置与故障顺序见[接纳联签设计](design.md#a14-联签与权限登记)。

## 校验边界

- OpenSpec 1.3.0：归档前在文档库根运行 `openspec validate implement-unified-artifact-service --strict`，通过（归档后改用 `validate --all --strict`）；本机默认 `openspec` 因 `libllhttp` 不可用，按下方当前复跑方式以可加载 `libllhttp` 的 Node 直接执行 OpenSpec 1.3.0 CLI。
- OpenAPI 3.1：`python -m openapi_spec_validator --schema 3.1 artifact-service.openapi.draft.yaml`，通过（`openapi-spec-validator` 0.9.0，在变更目录运行；阶段解耦后按下方当前复跑方式复跑为 `OK`）。按 JSON Schema Draft 2020-12、启用格式断言对 `x-review-vectors` 逐项执行：34 组（15 正、19 反）符合预期（`jsonschema` 4.26.0，阶段解耦后复跑 34/34、不符合预期 0）。另对照正式目录 14 项、3 个默认关闭私有候选、W1/BG 原组件；任务 `check_task_api.py` 的 `check_acceptance_contract` A14 定向对照通过。
- 任务中心完整校验复跑：基础档 58/58、Worker 目标档 5/5、计量交接 11/11，合计 74 条目录记录，不等于挂载数。任务中心、对端及 W1 单根 JSON／WORKFLOW A14 隔离候选的静态差异均为 0；A14 隔离候选三个状态的 `version_ids` 均要求恰一个 UUID，未收紧活动通用 A14 或 BACKGROUND。即使 A0 评审稿存在，校验器也独立检查 W1 子集。
- 静态校验已通过（74/74，任务中心、对端与 W1/A14 差异 0）；11 组门禁已移交实施／验收阶段并标为 `GATE_PENDING`，见[任务中心校验与阻断记录](../2026-12-27-task-center-api/design.md#校验与阻断记录)，逐组承接待办对照见[承接落点映射](../2026-12-27-task-center-api/design.md#承接落点映射活跃-change-对照)。A0 尚待冻结 DEBUG、LOCAL、多文件、受管对象存储、超出小文本的后台分支、W1 `manifest_schema_version` 与读侧完整线规；A14 实际联签和权限动作联合登记仍未完成。本稿不替代权威机器归档或全域真实联验。
- 阶段解耦复验（2026-12-27）：2.1 改为只验收设计交付、静态契约一致性与[门禁移交登记](design.md#阶段边界与门禁移交)，F01–F02 的责任域签认与真实联验整体移交后续实施／验收阶段，`tasks.md` 新增不计完成度的第 3 节交接清单。复跑 `check_task_api.py` 为 74/74、任务中心与对端静态差异 0、W1/A14 隔离对照 0、11 组 `GATE_PENDING` 独立打印且退出 0；`generate_schedule_contract.py --check` 返回 0；`openspec validate --all --strict` 5 passed；`instructions apply --change implement-unified-artifact-service --json` 进度 5/10（2.1a、2.1b、2.2、2.3、2.4 仍未完成）。机器稿 14 项正式设计操作、3 个默认关闭私有候选、`x-contract-status: JOINT_REVIEW_REQUIRED` 与 `x-default-enabled: false` 均未改动；未登记权限、未挂载候选、未运行 `--sync`、未执行真实联验。已定位可用的 `openapi-spec-validator` 0.9.0 环境并据实复跑：OpenAPI 3.1 为 `OK`；`x-review-vectors` 34 组（15 正、19 反）以 `jsonschema` 4.26.0、Draft 2020-12 加格式断言逐项执行，不符合预期 0；两项结论与 1.3 原记录一致。移交 ≠ 解除 ≠ 启用。

- 封版归档复验（2026-12-28）：`tasks.md` 第 1、2 节按设计/送审材料交付与移交登记口径为 10/10，F01–F07 门禁整体移交第 3 节与[阶段边界与门禁移交](design.md#阶段边界与门禁移交)；`openspec archive implement-unified-artifact-service --skip-specs -y` 归档为 `2026-12-28-implement-unified-artifact-service`。归档后 `check_task_api.py` 74/74、三类静态差异 0、11 组 `GATE_PENDING` 且退出 0，`generate_schedule_contract.py --check` 返回 0，`openspec validate --all --strict` 4 passed，OpenAPI 3.1 `OK`，34 组样本不符合预期 0，`openspec/specs` 仍只有两项；全库链接与归档稿相对链接已同步，详见[归档说明](design.md#归档说明)。归档 ≠ 责任域签认 ≠ 契约冻结 ≠ 启用 ≠ 放行。

**当前复跑方式（2026-12-28）：** 默认 `openspec`（Node 25.9.0）缺 `libllhttp.9.3.dylib` 不可用，OpenSpec 1.3.0 需由可正常加载 `libllhttp` 的 Node（本机为 24.22.3，位于 `~/.local/deepseek-harness/node_modules/node/bin/node`）直接执行 CLI 入口。下列命令以工作区相对路径书写，`NODE` 按本机实际位置填入，`CLI` 由 `brew --cellar openspec` 定位。

```bash
# 在工作区根目录执行
python3 -B dashu-ai-services/task/dashu-task/check_task_api.py
python3 -B dashu-ai-services/task/dashu-task/generate_schedule_contract.py --check
cd dashu-ai-document
NODE="<填入可正常加载 libllhttp 的 Node 二进制路径>"
CLI="$(brew --cellar openspec)/1.3.0/libexec/lib/node_modules/@fission-ai/openspec/dist/cli/index.js"
"$NODE" "$CLI" validate --all --strict
```

A0 评审稿的机器验证在变更目录执行：`openapi-spec-validator` 0.9.0 本机位于 uv 缓存 venv `~/.cache/uv/environments-v2/check-workflow-api-65e68eacad0aef07`（Python 3.12.13），默认 `python3` 未装该包；34 组结构样本用同一 venv 的 `jsonschema` 4.26.0，以 Draft 2020-12 并启用格式断言逐项对 `x-review-vectors` 的 `schema`/`data`/`valid` 执行，断言实际结果与 `valid` 一致。

```bash
# 从工作区根目录执行
cd dashu-ai-document/openspec/changes/archive/2026-12-28-implement-unified-artifact-service
VENV="<填入含 openapi-spec-validator 0.9.0 的 venv 路径>"
"$VENV/bin/python" -m openapi_spec_validator --schema 3.1 artifact-service.openapi.draft.yaml
```

这些样本不证明作用域、当前资格、摘要等值、int64 上界、时间排序/宽限、并发、真正排空、保护/清理串行、网络故障或实际可读性。真实联验沿用 [tasks.md](tasks.md) 的原 Case，待 F01–F07 分别关闭。只有授权方明确联签且真实验证放行后才能实施上线；本稿无相关结论。
