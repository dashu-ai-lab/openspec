# Design

## Context

动机见 [proposal.md](proposal.md#why)。权威基准依次为[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11、[成果技术方案 V1.0 正式版](<../../../dashu-document/01-技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) §1–§10、[成果 API 分册 V1.0 正式版](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树统一成果服务 API 接口详细设计-正式版-V1.0.md>) 接口目录与逐接口定义索引、[A0 覆盖台账](<../archive/2026-12-28-implement-unified-artifact-service/api.md>) 与 `artifact-service.openapi.draft.yaml`（`JOINT_REVIEW_REQUIRED`／默认关闭）、两份分支评审 OpenAPI、[领域 API 公共约定](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树领域服务 API 公共约定-正式版-V1.0.md>)、[03 接口与事件设计规范 V1.3](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>)／[05 错误码规范 V1.2](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>)／[04 代码组织与分层规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)／[07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)，以及[成果库表归档设计](<../archive/2026-12-29-dashu-artifact-db/design.md>)；[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 与[归档索引](<../../../dashu-document/归档索引.md>) 用于门禁口径。「定稿与启用分离」「归档 ≠ 解除 ≠ 启用」贯穿全文。

关键现状：`dashu-artifact` 只有 `database/artifact/schema.sql`（17 表／242 字段／评审稿，非冻结），无 `go.mod`、`cmd`、`internal` 与任何路由或适配器；14 项正式目录在[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 标「✅ 通过」但分册 208–708 逐接口节明确「未单列响应约定；以原协议或权威分册为准」，字段形状主要来自 1–207 的 W1 单根 JSON、BACKGROUND 小文本与 A0 台账，通用／LOCAL／多文件完整线规未冻结（该缺口已由用户 2026-12-30 按建议 A 定案为「可证部分先实现、未覆盖档位失败关闭、缺口登记交门禁」，见 D1）；`manifest_schema_version` 类型与值、条件头／Range／416、票据 TTL 与复查预算、对象供应方／SDK／桶／扫描策略、容量与 RPO／RTO 均为评审候选。方案 §9.1 的 A0–A7、F01–F07、§9.2 的 14 行验收矩阵与 `R1`–`R8`／`RA-G1`–`RA-G5`、`ASDB-Q1`–`Q5`／`ASDB-G1`–`G3` 仍待决；`P0-BG`／`REL-05`／`REL-06` 未因设计定版或 A0 归档而解除。控制面 19–21 公开投影与 121 项基线不变，[desktop-dev](<../dashu-desktop-dev/proposal.md>) 已把成果预览／下载标为「未接入、零开发出站」。

## Goals / Non-Goals

**Goals:** 交付 14 项正式目录的单一宿主实现、统一 HTTP 语义与逐动作授权；落实原键／摘要派生、三条状态轴、创建与最终提交事务、锁外核验与锁内复核、三层证据和跨纪元围栏；把运行时持久层、角色门禁与隔离夹具对齐 17 张表评审稿；把未冻结候选做成默认关闭的显式开关并逐项登记冲突与门禁；满足 Go 精简分层与可复验的静态／测试门禁。

**Non-Goals:** 不改 `dashu-document` 正式方案、成果 API 分册与模块附件、A0 归档机器稿、控制面目标契约或其他服务仓库；不改 `database/artifact/schema.sql` 的 DDL 正文与逐字段中文注释，不执行正式空库初始化／回填／角色重授／同条件复测结论；不签发责任域实际受众与动作值、不冻结私有线规、不把 3 个私有候选计入 14 项目录、不新增控制面公开 `/api/v2` 路由；不宣称 F01–F07、`R1`–`R8`、`ASDB-*`、方案 §9.2 验收矩阵或全产品上线门禁通过，不以严格校验、隔离空库自洽或 Mock 联调充当真实三分支联验；增量规格不并入 `openspec/specs/`。

## Decisions

### D1 单一权威与设计分层：方案定行为、分册定报文、SQL 定字段

按[提示词](<../../dashu-artifact-dev/prompt.md>)与 [07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2，目标行为由总体方案与成果技术方案决定，方法与业务路径、状态语义由成果 API 分册接口目录决定，形状可证部分由 W1／BACKGROUND 报文与 A0 台账投影，字段类型、约束名与注释正文由 `schema.sql` 维护；现有 SQL 评审稿、归档机器稿与本机隔离库只作历史或结构证据。发现冲突时登记差异交门禁并请责任方确认，不以代码反推规范、不在设计文档写第二份字段字典。**可证形状边界（第 5 条裁决，用户 2026-12-30 按建议 A）：** 14 项在[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 的「✅ 通过」只是分册目录级评审，表头明确「详细线规仍受 A0 门禁约束」；分册页首、逐接口定义索引的免责声明（「本节未单列响应约定」「不据此推断可省略公共鉴权」「不以本示例推定正式响应或必填字段」）与 [A0 覆盖台账](<../archive/2026-12-28-implement-unified-artifact-service/api.md>) 的「有机器形状的部分／仍缺联签项」「已知请求及响应投影／核心拒绝和缺口」共同说明字段级 wire 契约并未齐备。实现只取四类可证来源：分册 1–207 的 W1 单根 JSON 与 BACKGROUND 小文本报文表、A0 台账投影、[领域 API 公共约定](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树领域服务 API 公共约定-正式版-V1.0.md>)、分册接口目录的方法／路径／状态语义；未决形状集中在 `transport` 窄映射层并附静态对照，未覆盖档位或缺少可证形状的请求显式失败关闭（`400003`／`503003` 等已登记码），不自造字段、必填性、成功状态码、`Location` 格式、错误码或状态枚举，不以 Go 代码给 A0 门禁未联签项定版。未定义形状最终由责任域联签后的权威正文裁定，本变更不指定载体文件（成果 API 分册补章／A0 台账升级／新正式 OpenAPI 稿由责任域决定），「裁定来源与联签结论」列为门禁首份交付物。**取舍／备选：** 备选 B「等责任域补齐完整分册／A0 线规再开工」会阻塞本变更开发；备选 C「把 `artifact-service.openapi.draft.yaml` 当临时形状基线」与其 `x-contract-status: JOINT_REVIEW_REQUIRED`／`x-default-enabled: false` 及「归档不等于实施准入」冲突、易被误读为已冻结，故都不选。用分册 208–708 的示例报文（统一 `Host: example.invalid`）直接生成正式响应 Schema，或按方案 §7.1 的 18 行逻辑记录反推表结构，同样违反「本节未单列响应约定」声明与用户确认的 SQL 唯一现行口径裁决；18 行只作事实清单逐行核对，方案 §4.1 小对象 `BYTEA` 与 §7.1 历史入口措辞只登记差异、措辞订正另立 doc-only 变更。档位判定、三档独立线规与验收优先顺序另见 D13。

### D2 从零建立单一组合根与精简分层

以 `cmd/artifact-service`（配置、装配、单一 HTTPS 监听、探针、安全停机）→ `internal/application`（Reserve／Upload／Commit／Lookup／VisibleRead／Ticket／Retention 用例与事务边界）→ `internal/domain`（坐标、Ref、清单、状态机、摘要与票据时效不变量）＋ `internal/transport`（按分面区隔的 handler）＋ `internal/infrastructure`（postgres／objectstore／cryptography／identityhttp／taskauthorityhttp／engineproofhttp）落地；全部 14 项路由挂在同一监听，受管内容走单独 HTTPS 入口，按分面区隔而非另开进程。依赖经构造函数注入窄端口，锁定 `go.mod`／`go.sum`（Go 1.24、pgx v5.8.0 为方案候选基线，实施时以实际冻结依赖写入）。工程标识统一为 `dashu-artifact`；`dashu-ai/artifact-service`、进程 `artifact-service` 与 `cmd/artifact-service/` 按 [2026-12-29 标识统一裁决](<../archive/2026-12-29-unify-artifact-identifier/design.md#d2-工程标识唯一形态-dashu-artifact>) 属工程内部命名、不在统一范围，本变更不改它们、不改 12 部署单元计数。**取舍／备选：** 按 14 项操作拆多个二进制／监听可简化权限代码，但违反分册「逻辑领域分面，不代表独立进程或域名」与方案 §8.1 单一二进制；用 HTTP 回环在同一进程复用读侧能力会造成请求内回环与权限重复判定，故都不选。

### D3 逐动作授权与阶段核验的静态落地，不作签发

按 `default: DENY` 在操作表登记「受众、允许调用方、动作、对象范围、阶段、身份类型」，运行时按「认服务／认动作／认对象／认阶段」核验 mTLS 工作负载（或 LOCAL 已验证员工与设备证明）、独立受众短期 Bearer、可信租户／环境与确切绑定；创建、分段、封存受理、最终提交分别取证且不跨阶段复用，资格不缓存、不因排队续期，锁外远端核验、锁内本地复核。追踪头与自报身份头绝不参与授权；配置缺受众、动作白名单或证书即拒绝启动。**取舍／备选：** 把责任域待联签的受众／动作值写成已签发凭据，或用单一「成果写入」受众贯穿四个阶段，分别越过「实际登记值待 Identity 联签」与方案 §4.3 独立授权要求，故都不选；实际受众、绑定事实、期限与签认列为门禁首份交付物，按[knowledge-dev 裁决口径](<../archive/2026-12-29-dashu-knowledge-dev/proposal.md>) 失败关闭／默认阻断为实现口径。

### D4 统一 HTTP 底座与层间带码异常

按 [03 §2.1／§2.2](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>) 与 [05 错误码规范](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>) 集中实现 `code/message/data`、六位码与同步状态等式、`X-Request-ID`／`Cache-Control: no-store`／`traceparent`／`WWW-Authenticate`、严格 JSON 与 405 无正文 + `Allow`；应用、领域、基础设施与适配层的错误统一包装为「已登记错误码 + 可安全展示描述 + 原因链」，未知原因按责任域收敛。**取舍／备选：** 让驱动／上游错误原样上抛或只在 HTTP 层贴码，会让内部错误丢码、失败响应出现纯文本 `http.Error`；给 405 补三字段或自编 405xxx 编号，违反接口规范协议层例外，故都不选。

### D5 原键、摘要、状态轴与幂等回执

领域层按 LP(x) 派生 `submission_key`／`commit_key`，分离 `manifest_digest`／`request_digest`／`content_digest`；创建与封存的 POST 必填原 `Idempotency-Key`，段 PUT 以路径＋锁定清单绑定原键，保护 PUT 用路径 ID。三条状态轴各自演化为 `RESERVED/RECEIVING/VERIFYING/COMMITTED/QUARANTINED/RECOVERY_REQUIRED`、`PENDING/INTENT/VERIFIED/UNKNOWN`、`ACCEPTED/VERIFYING/SUCCEEDED/FAILED/RECOVERY_REQUIRED`；幂等键域为「租户＋环境＋稳定调用方＋操作种类＋原键」，规范化摘要排除凭据、时钟与追踪头。`201`／`202` 与 `Location` 只表示受理，操作终态才附原不可变证明。**取舍／备选：** 受理即生成 `proof_ref` 或失败响应即置 `FAILED`，分别破坏方案 §4.4「提交受理与实际封存分开」与「未知不得伪造失败」，不选。

### D6 事务、锁序、三层证据与跨纪元围栏

创建批次事务在同库原子写入批次、冻结清单项／段、容量预占与原命令回执；最终短事务按方案 §4.4 统一锁序原子追加逻辑成果（head 初始为空）、不可变版本、内容定位、`commitment`、额度转占用与原操作终态，不推进 head。锁外完成全段 `VERIFIED`、顺序、整文件 SHA-256、扫描、确切 `object_version` 与可读性核验，锁内只复核本地事实、主库时钟、双方证据与本地围栏；一项失败整批不提交。证据分原提交事实、本次完整性证据、当前查证／读取授权三层；`execution_fence` 按不含 epoch 的原坐标唯一，旧纪元不改写原证明，恢复决定只授权指定原坐标。**取舍／备选：** 把远端资格调用放进事务、以对象存在／ETag／供应商 `200` 报告成功、用含 epoch 的唯一键保证跨纪元互斥、或以时间排序选 head，分别违反锁外核验、§4.4／§4.5.1／§6.3，均不选。

### D7 持久层对齐评审稿与两分支内容端口

运行时 SQL、启动角色校验与隔离夹具改为 `database/artifact/schema.sql` 的目标结构（4 组 17 张表），DDL 正文不动、门禁保持 `GATE_PENDING`；作用域组合外键、`pk_/uk_/ck_/fk_` 约束、条件必填与 `sha256:` 格式由目标结构兜底，原键／清单／请求摘要／已提交证明／原回执／版本事实不可改写。方案 §7.1 的 18 行＋3 行逻辑契约按[归档映射](<../archive/2026-12-29-dashu-artifact-db/design.md#方案-7--设计基线映射>) 逐行核对到 17 表，只作「必须保存的事实清单」，不按行建表。

**`INLINE` 承载口径（用户确认 2026-12-30）：** 方案 §4.1「小对象 `BYTEA` 同事务」与 §7.1 `inline_payload.ciphertext bytea`／`key_envelope.wrapped_key bytea` 被评审稿取代：`upload_part.storage_kind='INLINE'` 只保留 `key_ref`／`envelope_ref`／`nonce`／`crypto_schema`／`cipher_digest`／`stored_size_bytes` 等可核对事实，`artifact_version.storage_locator_ref` 与 `key_envelope.wrapped_key_ref` 为稳定引用。密文字节由受管加密侧／私有对象承载；段事实、密钥引用、认证摘要与定位在同一 content 写角色同一连接事务内原子登记，物理字节在锁外单次条件写并读证后提交段事实，与 `OBJECT` 分支共用锁外核验／锁内复核；不经数据库 `BYTEA` 落密文、不加列、不改 DDL。承载位置与 KMS 包封策略列为 `ASDB-Q3`／F03／F04 首份交付物，确认前 `INLINE` 分支失败关闭或仅隔离候选开关开启；方案措辞订正另立 doc-only 变更。每段 nonce 唯一、AAD 绑定作用域／批次／slot／part_no／长度／摘要／密钥版本，密钥只经 KMS 包封引用。角色按 §7.2 分面、独立连接池、原子事务单连接、迁移角色不由运行宿主持有。**取舍／备选：** 双结构兼容层、把供应商原始报文或密文字节正文入库、为锁行授予整表 UPDATE，分别造成两套账务口径、违反精简敏感数据边界与 §7.2，均不选；按 18 行逐行建表会丢掉 `execution_fence`／`integrity_check` 的跨纪元与三层证据约束，亦不选。

### D8 读侧当前权限、来源闭包与受管内容

列表／版本／当前 head／head 决定／票据逐次在线核验任务中心已接纳确切 Ref、当前主体、对象与来源权限，普通读取不回查 Engine；head 由任务中心独立决定按原 head CAS 条件推进，锁外核验后锁内按 D6 锁序原子提交终结回执。票据绑定确切 `version_id/digest`、唯一动作、主体与设备、绝对截止，原期限永不续长；受管内容入口对 GET／HEAD／单 Range 逐次验权，强 ETag 绑定不可变版本，按复查预算停发。封存时冻结逐 slot 来源集合与摘要，默认 `FOLLOW_SOURCE`，混合来源逐项在线确认、任一撤权即阻断所有读侧入口，旧票据不豁免；`INDEPENDENT` 不由本服务或执行端指定。**取舍／备选：** 用当前 head 或目录缓存代替确切版本／来源在线核验、把票据 URL 当可转让 bearer 秘密、让 BFF 代理正文，分别扩大可见范围或绕过逐次授权，均不选。

### D9 直接适配器、无回环与依赖就绪分面化

按方案 §2.1／§8.1 直接实现 Identity、任务中心资格与可见性只读端、Engine 只读证据端、对象存储与 KMS 的专用 HTTPS 客户端（TLS 1.3、固定 CA／叶证书、有界超时、禁重定向），远端核验只在事务外；证明端不回调协调器、任务中心可见性端不回查成果服务同一请求、探针不递归检查对端整个 `/readyz`。就绪检查按分面登记：Engine 证据端不可用只关闭依赖它的 WORKFLOW 写入与新任务接纳，不摘除已接纳员工读与受管内容流量；`--check-config` 只验静态参数，`--check-assembly` 复用正式安全装配但不监听／不迁移／不调用工具。**取舍／备选：** 定义失败关闭空端口等待后续接线，会重复 knowledge-dev 明确拒绝的「仅定义端口」方案；用通用 `/readyz` 递归探活则放大单点故障，故都不选。

### D10 候选开关与六类冲突登记

`EnableWorkflowClosure`、`EnableAcceptanceHold`、`EnableBackgroundCandidate`、`EnableLocalMultiFile`、`EnableObjectBranch`、`EnableExtendedReadContracts` 等开关默认 `false`；候选分支在代码层实现但仅隔离显式开启时注册，且仍逐动作验权。按[成果库表归档设计](<../archive/2026-12-29-dashu-artifact-db/design.md#d8-精简敏感数据与差异门禁移交>) 的六类口径登记。

**用户裁决与归属三线分离（2026-12-30，按建议处理）：** ①`dashu-ai-services` 已不存在，`./database/{库名}/schema.sql` 是唯一现行口径；②17 张表评审稿为运行时唯一目标结构，方案 §7.1 的 18 行只作事实清单逐行核对，`INLINE` 承载按 D7 收敛；④工程标识统一为 `dashu-artifact`，Go module／进程／`cmd` 目录按既有裁决属工程内部命名、不改。③`Q3`／`Q6` 归属按三线分离：**开发线**（本变更）只读对齐现行 SQL，不动 12 部署单元、13 库／7 工程标识、`SERVICES`／`SCHEMAS` 登记、归属登记或 Deployment 定义，`Q3`／`Q6` 措辞保持「送审口径，不是责任域签认」，因 `dashu-artifact` 本就是总体 §2.0.1 的 12 单元之一，开发宿主不新增部署单元；**签认线**把 `ASDB-Q1` 首份交付物写实为统一成果＋运维＋数据库负责人＋安全的签认单（Schema 名 `artifact`／建议库名 `dashu_artifact`、升基线条件、是否及何时进入 13 库归属映射与 `REVIEW_ZONES`），由 `ASDB-G1` 承接裁决、`ASDB-G3` 作为上线放行前置，不阻塞本变更开发；**登记线**若签认要求正式升基线或改计数，仿 `2026-12-29-unify-artifact-identifier` 另立 doc-only 变更，不在本变更夹带。三线均不代签、不写第 14 个已登记逻辑库、不物理移动 `_review/standalone` 候选、不启用候选升基线。

| 冲突类别 | 登记内容 | 默认阻断 |
|---|---|---|
| 归属冲突 | `artifact` 库按 `Q3`／`Q6` 为送审口径；12 部署单元、13 库／7 工程标识、控制面零业务库不变；`ASDB-Q1` 首份交付物为归属签认单 | 按三线分离，不改归属登记、不新增第 14 个已登记逻辑库或独立 Deployment、不物理移动目录、不代签 |
| 方案命名与目录冲突 | 方案 §2.2 `dashu-ai-services/database/artifact/`、§7.1 历史正式空库入口、统一根 `<库名>.sql` 与现行 `./database/{库名}/schema.sql` 冲突；用户确认后者唯一现行 | 以现行代码仓口径为唯一交付位置，只登记差异、不恢复旧名、不建第二套基线，措辞订正另立 doc-only 变更 |
| 协议冲突 | 14 项「✅ 通过」只代表分册目录级评审；分册 208–708 未单列响应约定，W1／BACKGROUND 报文只覆盖各自分支；3 个私有候选（`closeArtifactOriginalWrite`／`acquireArtifactAcceptanceHold`／`getArtifactAcceptanceHold`）不计目录，A14 决定查询属任务中心；`manifest_schema_version`、条件头／416／票据 TTL／对象策略未冻结；裁定来源与联签结论为门禁首份交付物 | 按第 5 条裁决的可证形状边界：未覆盖档位显式 `400003`／`503003` 失败关闭，未联签不启用候选、不自造字段／必填性／状态码／错误码、不新增正式状态枚举或公开路由，不指定载体文件 |
| 门禁冲突 | F01–F07、`R1`–`R8`／`RA-G1`–`RA-G5`、`ASDB-Q1`–`Q5`／`ASDB-G1`–`G3`、`IDEM-02`／`REV-03`、`P0-BG`／`REL-05`／`REL-06`／`REL-11/12` 与 §9.2 的 14 行验收矩阵 | 保持待决／`GATE_PENDING`，不勾选 Case、不把严格校验当放行 |
| 历史证据冲突 | A0 归档机器稿 `x-review-vectors` 34 组结构样本、W1 单根 JSON 候选、旧 monorepo 路径、评审稿 SQL 状态 | 只作离线静态基准与结构自洽证据，不改名归档材料、不伪造联验结论 |
| 版本状态冲突 | `schema.sql` 仍标「评审稿，非冻结」；方案 §8.2 容量与 §7.3 RPO／RTO 未测量；§4.1 阈值与 `INLINE` 密文字节承载位置未冻结 | 不冻结结构、不把候选阈值设为线上默认、不加 `ciphertext` 列；承载位置交 `ASDB-Q3`／F03／F04，未确认前 `INLINE` 失败关闭或仅隔离候选启用 |

**剩余冲突按建议口径定案（用户 2026-12-30「全部按你的建议处理」）：** 原 16 条中 1–5 条已定案，第 6–10、13–16 条按当前登记口径执行（第 6／8／9 条按 D1「可证即实现、否则失败关闭并登记」细分执行；第 13 条的 8 组依赖开发顺序不变，验收与证据顺序按 D13；第 14 条门禁不提级）。第 11 条归入「版本状态冲突」：65,536 字节清单上限按已确认取舍实现，1 MiB／8 MiB／100 项／512 MiB、媒体类型与扫描、供应方／镜像／SDK／桶／KMS、RPO／RTO、并发与 p95 均不设线上默认，`EnableObjectBranch` 等开关默认 `false`，隔离测试不擅自选定 SDK／桶，交 F03／F04／F06 与安全／运维评审；第 12 条归入「协议冲突」与 D3 门禁：`default: DENY` 本地操作表只放待签发占位配置，不硬编码 `artifact.write`／`artifact.background.write` 等候选动作与实际受众，实际受众／绑定／期限与签认由 Identity 联签责任域提供首份交付物、不接正式流量。两条只定实现口径、不代责任域拍板，仍归入既有六类冲突登记，不新增第七类、不改 14 项正式目录；`ASDB-Q1` 归属签认单、`ASDB-Q3`／F03／F04 的 `INLINE` 承载与 KMS 包封策略、「裁定来源与联签结论」三项门禁首份交付物状态不变。

### D11 精简代码、静态门禁与可重复联调

按 [04 规范 §3.1／§5](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) 落地 `gofmt`、≤120 列、函数 ≤80 行、中文有效注释 ≥30%、具名常量、表驱动 `t.Run`、禁用 `gomonkey`、`go test ./... -count=1`／`go vet ./...`／`go test -race ./... -count=1`；联调入口自动注册隔离身份／绑定／授权／策略与测试额度、自动补齐前置流程，沿用同一真实对象执行创建→分段→封存→原键读回→接纳证据→撤权复测→收尾，并标明模拟／真实组件／隔离端到端／正式验收的证据等级。**取舍／备选：** 用固定成功响应、跨域直写业务表或 Mock 结果补齐联调缺口，违反 §3.1 与 [07 约束 §3](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) 放行边界，不选。

### D12 观测、日志与回滚边界

采用 W3C Trace Context／OTel，后台原操作以 Span Link 关联；日志只记有界 `request_id`／`trace_id`／`span_id`、租户与环境、任务／执行坐标、批次／操作／证明／版本标识、状态、固定错误码与耗时，未知持续增长时告警并暂停新增写。回退先撤流量与开放开关，不回滚已提交回执、不删除持久对象、不复活旧票据／旧租约或解除 `GATE_PENDING`。

### D13 验收优先顺序与档位判定口径

按总体方案 §2「同部署不合并权威」、§2.0.1、§11 域内事务、§14.3「先验 `P0-BG`／`REL-05`，再独立验 `P0-LOCAL`」与成果方案 §1.1／§9.1，以及任务中心／Harness Worker／Engine／桌面端／控制面各模块方案，选「先验 BACKGROUND 小文本、三档独立线规」：验收与证据准备按 `A0 → A1 → A4 小文本 + A6 最小读回` 先收敛 `P0-BG`／`REL-05`，`A2` W1 小 JSON 并行准备、`A3` 不阻塞；实现仍按 Migration Plan 与 `tasks.md` 的 8 组依赖顺序，验证优先不等于勾选 §9.2 Case 或提级门禁。`P0-LOCAL` 与多文件／通用档各自独立验收，门禁继续 `GATE_PENDING`。

档位 SHALL 由可信服务身份与任务中心原始 claim 判定，`source_kind` 只作原六坐标比对、不以请求体选档；W1／BACKGROUND／LOCAL／多文件／通用档线规相互独立，按 D1 只用该档可证形状，阶段证据不跨阶段／跨档复用，A0 台账与两份分支评审 OpenAPI 仅作送审投影，以方案定行为／分册定目录、以 SQL 定字段。未冻结档位显式失败关闭并登记 D10 协议冲突，不因同部署合并权威、不把 `artifact-service.openapi.draft.yaml` 当冻结基线。

**取舍／备选：** W1 先行会与总体方案 §14.3 与成果方案 §9.1 的 P0 优先顺序冲突；把 W1／BG／LOCAL／多文件／通用档合成一份线规契约，或用 `source_kind`／自报身份头判档，会跨档外推 `write_closure`／期望长度／`null`／`evidence_use` 等不兼容形状并违反 §2「同部署不合并权威」与 §11 域内事务，故都不选。

## 14 项操作与能力归属

| 能力 | 操作（省略前缀与 `operationId` 映射） |
|---|---|
| `artifact-submission-api` | 01–07：`POST /internal/v1/artifact-submissions`、`GET .../artifact-submissions/{submission_id}`、`PUT|GET .../artifact-uploads/{upload_id}/parts/{part_no}`、`POST .../artifact-submissions/{submission_id}/commitments`、`GET .../artifact-operations/{operation_id}`、`GET .../artifact-commitments` |
| `artifact-commit-transaction` | 无独立路由；为 01–07 提供创建／最终提交事务、三层证据、跨纪元围栏与恢复边界 |
| `artifact-visibility-api` | 08–12：`GET .../tasks/{task_id}/artifacts`、`GET .../artifacts/{artifact_id}/versions/{version_id}`、`GET .../artifacts/{artifact_id}`、`POST .../artifacts/{artifact_id}/head-decisions`、`POST .../artifacts/{artifact_id}/access-tickets` |
| `artifact-content-access` | 13–14：`GET|HEAD /api/v1/artifact-access/{ticket_id}/content` |
| `artifact-persistence-alignment` | 无独立路由；为全域提供 17 表对齐、两分支存储、角色、密钥与保留不变量 |
| `artifact-host-assembly` | 14 项路由注册、受众／动作／阶段分发、公共 HTTP 语义、外部适配器、候选开关与质量门禁 |

控制面 19–21 的公开方法与路径仍由 `dashu-control-plane` 目标契约承载，BFF 只转换已授权元数据与票据；本变更不改控制面代码。W1 止写与关闭查证、A0 保护申请／查询、A14 决定交换相关私有候选仅由 D10 开关注册，不计入上表。

## Risks / Trade-offs

- [分册 208–708 逐接口形状未冻结，W1／BACKGROUND 报文只覆盖各自分支，代码必须选定具体响应形状] → 按 D1 已确认的可证形状边界：只实现 1–207、A0 台账投影与公共约定可证的字段／状态／错误分类，未决形状集中在 `transport` 窄映射层并附静态对照，未覆盖档位显式失败关闭，逐项登记 D10 协议冲突并联签结论首份交付物，不自造字段或错误码、不以评审稿当冻结基线。
- [各档形状不兼容且容量／对象／密钥策略、受众／动作实际值未联签，可能跨档外推或把候选值当线上默认] → 按 D13 以可信服务身份与任务中心原始 claim 判档、三档独立线规与失败关闭，按 D10 第 11／12 条裁决只放待签发占位配置、开关默认 `false`、候选阈值不设线上默认；不以请求体 `source_kind` 选档、不硬编码已签发受众值、不擅自选定 SDK／桶，首份交付物归 F03／F04／F06 与安全／运维评审、Identity 联签责任域。
- [从零宿主同时承担 14 项路由、mTLS 受众与受管内容入口，握手或配置失误放大为全宿主不可用] → 启动配置与逐动作白名单强校验、`--check-assembly` 复用正式安全装配、按分面就绪与按路由证书固定，测试覆盖缺受众／错证书／错阶段证据。
- [评审稿 `schema.sql` 仍非冻结且 `Q3`／`Q6` 归属未签认，运行时 SQL 对齐后可能需随签认再调整] → 只把列与约束映射集中在仓储层并附静态断言，不改 DDL 正文，差异交 `ASDB-Q1`／`ASDB-Q4`／`ASDB-G1`。
- [未冻结候选在代码层存在分支可能被误认为已启用] → `default: DENY` ＋ 显式开关默认 `false`，默认路由清点只有 14 项可达，逐项登记门禁与首份交付物。
- [对象供应方、SDK、密钥与扫描策略未冻结，大对象分支与流中撤权预算无实测] → 窄端口后以失败关闭或隔离候选配置实现，不设线上默认阈值、不宣称 RPO／RTO 或零时延撤权，交 F03/F04/F06 与安全／运维评审。
- [方案 §4.1 小对象 `BYTEA` 与评审稿 `INLINE` 无密文字节列口径不同，承载位置未定义会使 13–14 内容读链无字节可读] → 按 D7 由受管加密侧／私有对象承载、库内只留可核对事实与稳定引用，承载与 KMS 包封策略列 `ASDB-Q3`／F03／F04 首份交付物，确认前 `INLINE` 失败关闭或仅隔离候选开启，不加列、不改 DDL、不擅自改写方案。
- [三分支真实联调、撤权传播、跨纪元恢复与 Go 并发测试规模较大] → 每组任务自带表驱动 `t.Run` 与隔离 PostgreSQL 空库正／反例，`go vet`／`go test -race`／静态分层断言同时通过；隔离自洽不作放行证据。
- [未具备获准测试额度、真实网关证据、设备证明或权威环境] → 精确记录阻塞条件与已完成步骤，继续推进不受阻塞工作；不以跨域直写业务表、夹具或 Mock 结果勾完验收 Case。

## Migration Plan

1. **静态基线核对（无写操作）**：按 D1 可证形状边界产出「可证形状清单／缺口清单」，核对 14 项目录方法／路径／状态语义、1–207 的 W1／BACKGROUND 报文与公共约定、A0 台账 14 项正式操作＋3 个默认关闭私有候选、六位码与共享 Schema、17 张表评审稿的字段级中文注释与命名约束，登记 D10 六类冲突并把裁定来源与联签结论列为门禁首份交付物；`openspec validate --strict` 只产离线证据。
2. **骨架与公共底座**：建立 D2 分层与组合根、锁定依赖、D4 三字段信封／错误码／追踪／405、D3 受众与动作白名单及启动配置校验。
3. **持久层对齐**：按 D7 编写运行时 SQL、角色门禁与隔离测试夹具并加载同一份 `schema.sql` 做正／反例；18 行＋3 行逻辑契约逐行核对到 17 表，`INLINE` 承载位置未获 `ASDB-Q3`／F03／F04 签认前按失败关闭或隔离候选开关处理；不改 DDL、不加 `ciphertext` 列、不执行正式空库初始化／回填／重授角色。
4. **按能力组落地**：01–07 提交与查证 → 事务／三层证据／跨纪元围栏 → 08–12 读侧与票据 → 13–14 受管内容；每组自带单测、集成反例与契约静态核对，按 D11 门禁执行。
5. **候选与门禁**：候选分支由 D10 开关控制，仅在隔离环境显式开启验证本域事实或显式依赖错误；完成 14 项路由清点、冲突与门禁台账、`openspec validate dashu-artifact-dev --strict` 与状态复核。
6. **联调与证据**：按 [04 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>) 运行可重复联调入口并标证据等级，按 D13 以 `A0 → A1 → A4 小文本 + A6 最小读回` 先收敛 `P0-BG`／`REL-05` 证据、`A2` W1 小 JSON 并行准备且 `A3` 不阻塞，各档独立验收；未具备权威条件时保留阻塞登记，不勾选 `P0-BG`／`REL-05`／`REL-06`／`REL-11/12` 与 §9.2 适用 Case。
7. **回滚**：本变更只改 `dashu-artifact` 代码与测试，不涉及生产 DDL 与数据回填；回滚即恢复上一候选版本并撤销该监听的路由注册，不改写已提交证明与版本终态、不复活旧票据或旧写权、不清理未确认副作用或在途调用；候选开关与门禁状态随版本回退，不因回滚解除 `GATE_PENDING`。

## 阶段边界与门禁移交

实现完成只证明材料、代码与隔离测试自洽；责任域实际受众／动作值、W1 与 BACKGROUND 之外的完整私有线规、对象与密钥策略、撤权封闭生效边界、幂等键保留期、真实三分支联验与生产放行分别由对应权威域按 F01–F07、`R1`–`R8`／`RA-G1`–`RA-G5`、`ASDB-Q1`–`Q5`／`ASDB-G1`–`G3`、`IDEM-02`／`REV-03` 与全产品上线门禁收证。本变更不代签、不冻结结构或契约、不启用候选、不把增量规格并入 `openspec/specs/`；归档不关闭门禁。
