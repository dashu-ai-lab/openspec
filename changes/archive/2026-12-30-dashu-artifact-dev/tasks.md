# Tasks

> 范围与门禁：按[提案](proposal.md)与[设计](design.md)实现 14 项正式目录、单一宿主装配与 17 张表评审稿基线对齐；未冻结候选默认关闭。按用户 2026-12-30 裁决（建议 A）只实现可证形状，未覆盖档位显式失败关闭，不自造字段／错误码／状态枚举，不以 A0 评审稿当冻结基线，裁定来源与联签结论列为门禁首份交付物。每完成一组须运行该组对应测试与 `openspec validate dashu-artifact-dev --strict`；F01–F07、`R1`–`R8`／`RA-G1`–`RA-G5`、`ASDB-Q1`–`Q5`／`ASDB-G1`–`G3`、`Q3`／`Q6`、`IDEM-02`／`REV-03`、`P0-BG`／`REL-05`／`REL-06`／`REL-11/12` 不因代码交付提级，静态校验与隔离测试不作放行证据。按用户 2026-12-30「全部按你的建议处理」，第 ⑥／⑦ 条裁决（先验 `P0-BG`、三档独立线规与第 11／12 条实现口径）为已定案口径，门禁不因此提级、责任域取值不由本变更裁定。

## 1. 静态基线、分层骨架与组合根

- [x] 1.1 按 D1 可证形状边界，以分册 1–207 的 W1／BACKGROUND 报文、接口目录、[A0 覆盖台账](<../archive/2026-12-28-implement-unified-artifact-service/api.md>) 投影、公共约定与两份分支评审 OpenAPI 只读产出「可证形状清单／缺口清单」（14 项方法／路径／状态语义、3 个默认关闭私有候选、六位码与可证字段），按设计 D10 登记六类冲突（用户 2026-12-30 裁决的唯一现行 SQL 口径、17 表基线、工程标识、`Q3`／`Q6` 三线分离与第 5 条建议 A 标为已定案口径），并把「裁定来源与联签结论」列为门禁首份交付物，验证清单可复验且 0 次契约文件改写、0 次把评审稿标为冻结基线，逐接口节「未单列响应约定」与历史 monorepo 路径的阻塞被精确登记；按 D13 记录三档独立线规、按可信身份判档与第 11／12 条缺口及首份交付物责任域，验证 0 次合并档位线规、0 次裁定对象 SDK／桶或受众／动作实际值。
- [x] 1.2 按 D2 建立 `go.mod`／`go.sum`、`cmd/artifact-service`、`internal/domain`／`application`／`transport`／`infrastructure` 分层与唯一组合根，验证 `go build ./...` 通过且静态断言 `domain` 不导入 `transport`／`infrastructure`、`transport` 不直操作数据库、无第二组合根或监听。
- [x] 1.3 锁定具名常量与窄端口（坐标、Ref、清单、状态机、摘要、票据时效、超时、容量），按 [AHA-01](specs/artifact-host-assembly/spec.md) 验证构造函数注入覆盖数据库、对象、KMS 与四个外部权威客户端，且第三方 SDK 对象未渗入领域模型。
- [x] 1.4 实现 D11 的静态检查脚本（行宽 ≤120 列、函数 ≤80 行、中文有效注释 ≥30%、具名常量、无 `gomonkey`、分层断言）并补齐 README 的隔离运行与复验说明，验证脚本对本组新增代码 0 违规、README 所列命令可原样执行且 `go test ./... -count=1` 通过。

## 2. 公共 HTTP 底座、逐动作授权与启动配置

- [x] 2.1 按 [AHA-04](specs/artifact-host-assembly/spec.md)／[ASA-01](specs/artifact-submission-api/spec.md) 实现三字段信封、六位错误码与同步状态等式、层间「错误码 + 可安全展示描述 + 原因链」的统一异常映射、`X-Request-ID`／`Cache-Control: no-store`／`WWW-Authenticate`／W3C `traceparent` 与 405 无正文 + `Allow`，验证表驱动 `t.Run` 覆盖裸错误上抛、缺／重复／非法请求号、追踪重建、401／405／503 与状态等式，405 无新增编号或正文。
- [x] 2.2 按 [AHA-02](specs/artifact-host-assembly/spec.md) 实现 `default: DENY` 的逐操作受众／允许调用方／动作／对象范围／阶段配置表与「认服务／认动作／认对象／认阶段」验权，验证覆盖同监听跨受众调用、旧阶段证据复用、自报身份头、追踪头误参与授权与缺受众／空白名单的拒绝启动。
- [x] 2.3 按 [AHA-05](specs/artifact-host-assembly/spec.md) 实现独立前缀配置校验（受众、动作表、DSN、固定叶证书／CA、外部基址、超时、候选开关默认 `false`）、`--check-config`／`--check-assembly` 与 `/healthz`／`/readyz` 分面就绪，验证 `cmd/artifact-service/config_test.go` 覆盖缺配置、错证书、演示凭据回退、探针越权以及 Engine 证据端不可用时已接纳读链不被摘除。
- [x] 2.4 按 [AHA-03](specs/artifact-host-assembly/spec.md) 实现专用 HTTPS 出站客户端（TLS 1.3、固定 CA／叶证书、握手／响应头超时、禁重定向）与结构化诊断日志，验证 `httptest` 覆盖 3xx、握手超时、坏响应映射 `502001`／`504001`／`503003`、无请求内回环及日志不含票据 URL、正文、token 或密钥。
- [x] 2.5 按 [AHA-09](specs/artifact-host-assembly/spec.md)／D1 把可证形状集中在 `transport` 窄映射并附静态对照，未覆盖档位或缺少可证形状的请求显式失败关闭（`400003`／`503003` 等已登记码），验证表驱动 `t.Run` 覆盖通用／LOCAL／多文件档位请求、示例报文字段被误用、`manifest_schema_version` 未知值与条件头未冻结情形，且静态断言 0 次自造字段／必填性／成功状态码／`Location` 格式／错误码／状态枚举、0 次把 `artifact-service.openapi.draft.yaml` 当冻结基线；按 D13／AHA-09 以可信服务身份与任务中心原始 claim 判档、`source_kind` 只比对、阶段证据不跨阶段／跨档复用，验证跨档外推形状与自报档位被失败关闭且 0 次合并档位线规。

## 3. 持久层对齐评审稿与内容／密钥端口

- [x] 3.1 按 [APA-01](specs/artifact-persistence-alignment/spec.md) 静态核对 `database/artifact/schema.sql` 仍标「评审稿，非冻结」且 17 表／242 字段／242 条逐字段中文行上注释／命名约束与显式索引覆盖不变，验证 0 缺漏、0 次 DDL 正文改写；按[归档映射](<../archive/2026-12-29-dashu-artifact-db/design.md#方案-7--设计基线映射>) 把方案 §7.1 的 18 行＋3 行逻辑契约逐行核对到 17 表（含 `execution_fence`／`integrity_check`），并按 D1 登记 §2.2／§7.1 历史入口与 §4.1 小对象 `BYTEA` 措辞差异，措辞订正明确另立 doc-only 变更。
- [x] 3.2 按 [APA-02](specs/artifact-persistence-alignment/spec.md)／[APA-03](specs/artifact-persistence-alignment/spec.md) 编写作用域组合键、状态／摘要不变量与原命令回执的运行时 SQL 及隔离测试夹具，验证跨租户／跨批次误关联、未知填零、同键异参 `409002`、`execution_fence` 不含 epoch 唯一与单连接原子事务的隔离 PostgreSQL 空库正／反例。
- [x] 3.3 按 [APA-04](specs/artifact-persistence-alignment/spec.md)／D7 实现 `INLINE`／`OBJECT` 共用的窄端口：段事实、密钥引用、认证摘要与 `storage_locator_ref` 在同一 content 写角色同一连接事务原子登记，密文字节由受管加密侧／私有对象承载，锁外单次条件写 → 确切 `object_version` 与认证解密／摘要读证 → 提交段事实；`INLINE` 承载未获 `ASDB-Q3`／F03／F04 签认前失败关闭或仅隔离候选开启，验证段 nonce 唯一、AAD 绑定、丢应答只按原私有键查证、未知不换键覆盖、0 次新增 `ciphertext`／`wrapped_key bytea` 列，且库存不含密文／明文正文或供应商原始报文。
- [x] 3.4 按 [APA-05](specs/artifact-persistence-alignment/spec.md)／[APA-06](specs/artifact-persistence-alignment/spec.md)／[APA-07](specs/artifact-persistence-alignment/spec.md) 实现最小角色门禁、KMS 包封引用、保留 hold／`retention_event` 墓碑与敏感数据边界，验证角色越权启动被拒、密钥失败不降级明文、清理不以空对象列表作安全证据、恢复后旧票据／旧租约不复活，不执行正式空库初始化／回填／重授角色。

## 4. 01–07 提交、分段、封存受理与查证

- [x] 4.1 按 [ASA-01](specs/artifact-submission-api/spec.md)／[ASA-03](specs/artifact-submission-api/spec.md) 实现 01–02 创建与批次读回（`Idempotency-Key=submission_key`、65,536 字节边界、`Location`、固定 `uploads` 计划），验证表驱动 `t.Run` 覆盖 `201`、同键同参重放不延期、异参 `409002`、清单超限 `400003`、slot 不连续 `400001` 与响应不含桶名／路径／秘密。
- [x] 4.2 按 [ASA-02](specs/artifact-submission-api/spec.md)／D5 实现 LP(x) 编码、`submission_key`／`commit_key` 派生与 `manifest_digest`／`request_digest`／`content_digest` 分工，验证跨语言向量一致、同执行换身份／换键 `409001`、`sha256:` 71 字符格式、动态 token／时钟／追踪头不进入业务摘要。
- [x] 4.3 按 [ASA-04](specs/artifact-submission-api/spec.md) 实现 03–04 段上传与只读查证（`Content-Length`、`Content-Digest`、固定段计划、四条段态），验证 `VERIFIED` 才带实际长度／摘要、`PENDING` 且仍有当前写资格才允许续写原字节、`INTENT`／`UNKNOWN`／超时／`404001` 均不触发第二次物理写。
- [x] 4.4 按 [ASA-05](specs/artifact-submission-api/spec.md) 实现 05–06 封存受理与原操作读回（`commit_key`、`202 Location`、五条操作状态），验证 `202` 不生成证明、仅 `SUCCEEDED` 附 `proof`、仅 `FAILED` 附 `failure_code`、未知不伪造失败或空证明。
- [x] 4.5 按 [ASA-06](specs/artifact-submission-api/spec.md)／[ASA-07](specs/artifact-submission-api/spec.md)／[ASA-08](specs/artifact-submission-api/spec.md) 实现 07 `FACT`／`ACCEPTANCE` 分层、阶段独立资格核验与错误分类映射，验证原六坐标＋`evidence_use` 校验、`proof_ref` 错配不回其他证明、越界不披露存在性、`404`／超时不推断未写、权威故障 `503001`–`503003`／`502001`／`504001` 分流且不重发外部副作用。

## 5. 事务、三层证据、跨纪元围栏与恢复

- [x] 5.1 按 [ACT-01](specs/artifact-commit-transaction/spec.md)／D6 实现创建批次事务与统一锁序，验证并发同键只一批次／一预占／一原命令回执、锁内 0 次网络调用、跨域 JOIN／共享写账号静态断言为 0。
- [x] 5.2 按 [ACT-02](specs/artifact-commit-transaction/spec.md)／[ACT-03](specs/artifact-commit-transaction/spec.md) 实现最终短事务、锁外核验与锁内复核，验证一项校验失败整批无成功、事务回滚但对象暂存不报告 `SUCCEEDED`、head 不在此事务推进、锁等待超时重新取证、`COMMIT` 应答丢失只按原键查证。
- [x] 5.3 按 [ACT-04](specs/artifact-commit-transaction/spec.md) 实现原提交事实／本次完整性证据／当前查证授权三层分离与 `integrity_check` 只追加，验证内容已销毁仍可查墓碑原事实、proof 不授正文或恢复许可、ETag／旧缓存／当前 head／调用者摘要均不能替代核验。
- [x] 5.4 按 [ACT-05](specs/artifact-commit-transaction/spec.md)／[ACT-06](specs/artifact-commit-transaction/spec.md)／[ACT-07](specs/artifact-commit-transaction/spec.md) 实现跨纪元围栏、原键查证与取消边界，验证旧纪元未关闭时第二份可接纳正式批次被拒、epoch 不改写、未知／错配不创建替代成果或重发动作、取消不改写 `COMMITTED` 且不发布或列为员工可读、无获准 head 时不按时间挑版本。

## 6. 08–12 读侧、head 决定与票据

- [x] 6.1 按 [AVI-01](specs/artifact-visibility-api/spec.md)／[AVI-02](specs/artifact-visibility-api/spec.md)／[AVI-03](specs/artifact-visibility-api/spec.md) 实现列表、确切版本与当前 head 元数据，验证 `limit` 默认 50／上限 100、稳定游标绑定主体与权限修订、权限来源故障 `503002`／`503003` 不返回空列表、已接纳普通读零次调用 Engine、无获准 head 不挑版本、`DEBUG` 与取消／隔离批次不可见。
- [x] 6.2 按 [AVI-04](specs/artifact-visibility-api/spec.md) 实现 head 决定 CAS 与原回执原子提交，验证首次 `expected_head_ref` 明确为 null、CAS 冲突 `409001`、同键异参 `409002`、普通续改身份 `403001`、后续 head 推进不改第一次决定回执。
- [x] 6.3 按 [AVI-05](specs/artifact-visibility-api/spec.md)／[AVI-08](specs/artifact-visibility-api/spec.md) 实现票据签发、绝对截止与控制面消费归属边界，验证唯一 `READ|DOWNLOAD` 动作、主体／设备／确切 Ref 绑定、同参重放每次验权、已过期 `409001` 无旧 URL、A4 证据错绑不转交 URL、公开 `Ticket` 三字段与 121 项基线不变、BFF 不代理或落库正文。
- [x] 6.4 按 [AVI-06](specs/artifact-visibility-api/spec.md)／[AVI-07](specs/artifact-visibility-api/spec.md) 实现来源闭包锁定、`FOLLOW_SOURCE` 撤权传播与续改边界，验证仅撤权一项来源即阻断列表／详情／票据／HEAD／Range／下载／续改且旧票据不豁免、空来源只由可信执行事实证明、`INDEPENDENT` 不由本域指定、并发同父续改形成不可变分支且旧尝试原键不能获得新写许可。

## 7. 13–14 受管内容与流内撤权

- [x] 7.1 按 [ACA-01](specs/artifact-content-access/spec.md)／[ACA-02](specs/artifact-content-access/spec.md) 实现 GET／HEAD／单 Range 逐次验权与响应形状，验证 HEAD 不跳过验权、全文 `200`、单范围 `206` + `Content-Range`、强 ETag、实际长度与安全媒体类型／附件名、多段与越界被拒且不泄露对象大小。
- [x] 7.2 按 [ACA-03](specs/artifact-content-access/spec.md)／[ACA-04](specs/artifact-content-access/spec.md) 实现版本绑定、禁止路径与流内撤权复查，验证无预签名直链／重定向／目录遍历、票据动作错配被拒、撤权后在复查边界停发并如实记录最大检测间隔与已交付量、未冻结复查预算不静默放宽为不限量发送。
- [x] 7.3 按 [ACA-05](specs/artifact-content-access/spec.md)／[ACA-06](specs/artifact-content-access/spec.md) 实现协议例外、追踪／缓存头与脱敏日志，验证条件头／`416`／HEAD-Range 交互按已登记例外处理且不新增错误码、405 无正文 + `Allow`、验权前错误用三字段信封、流式错误按文件传输契约处理，日志不含 URL／票据／正文／凭据。

## 8. 候选开关、门禁登记与集成核验

- [x] 8.1 按 [ACT-08](specs/artifact-commit-transaction/spec.md)／[AHA-06](specs/artifact-host-assembly/spec.md)／D10 实现默认 `false` 的显式候选开关与 W1 止写／关闭查证、A0 保护申请／查询、A4 私有动作证据及 F01–F07 缺口分支，验证默认启动只有 14 项可达、3 个私有候选 `404001`、显式开启仍逐动作验权且只返回本域可证事实或 `503003`，不新增公开 `/api/v2` 路由、不签发责任域受众值。
- [x] 8.2 按 [APA-08](specs/artifact-persistence-alignment/spec.md) 汇总 D10 六类冲突与 F01–F07、`R1`–`R8`／`RA-G1`–`RA-G5`、`ASDB-Q1`–`Q5`／`ASDB-G1`–`G3`、`Q3`／`Q6`、`IDEM-02`／`REV-03`、`P0-BG`／`REL-05`／`REL-06`／`REL-11/12` 的待决／`GATE_PENDING` 台账，按三线分离把 `ASDB-Q1` 首份交付物写实为「统一成果＋运维＋数据库负责人＋安全的归属签认单（Schema 名／建议库名／升基线条件／是否及何时进 13 库归属映射与 `REVIEW_ZONES`）」、`ASDB-Q3`／F03／F04 首份交付物写实为「`INLINE` 密文字节承载与 KMS 包封策略」，另写实「未定义形状的裁定来源与联签结论」（由责任域决定分册补章／A0 台账升级／新正式 OpenAPI 稿，本变更不指定载体）；验证每条含承接位置、默认阻断行为、责任域与所需证据类型，本变更 0 次归属登记／计数／Deployment 改写、0 次候选升基线，且无条目被提级或勾选；第 11／12 条按第 ⑦ 条裁决登记为「不裁定对象 SDK／桶与受众／动作实际值、只放待签发占位配置」，首份交付物分别归 F03／F04／F06 与安全／运维评审、Identity 联签责任域，验证 0 次硬编码候选动作／受众值、0 次把候选阈值设为线上默认。
- [x] 8.3 按 [AHA-08](specs/artifact-host-assembly/spec.md) 与[04 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>) 准备可重复执行的隔离联调入口：自动注册隔离身份／绑定／授权／策略与获批测试额度，自动补齐前置流程，沿用同一真实对象执行创建→分段→封存→原键读回→接纳证据→撤权复测→收尾并记录请求号与断言；验证候选路由仅在显式开启时执行，未具备外部授权／真实网关证据／权威环境时精确登记阻塞，不伪造成功或以跨域直写业务表准备数据；证据准备按 D13 先验 `P0-BG`／`REL-05` 的 `A0 → A1 → A4 小文本 + A6 最小读回`，`A2` W1 小 JSON 并行、`A3` 不阻塞，各档独立验收且不勾选适用 Case。
- [x] 8.4 在 `dashu-artifact` 运行 `go test ./... -count=1`、`go vet ./...`、`go test -race ./... -count=1` 与静态检查脚本，验证表驱动 `t.Run` 覆盖主路径、失败、边界、权限、幂等、并发、撤权且四项检查全通过，输出可复验统计与证据等级标注。
- [x] 8.5 执行 `openspec validate dashu-artifact-dev --strict` 与 `openspec status --change dashu-artifact-dev`，核对 4 类制品与 6 个能力增量规格、14 项目录与 3 个默认关闭私有候选、D10 冲突登记表及门禁移交状态完整，形成合并请求所需变更 ID、规格链接、校验输出与测试证据台账；未完成或受阻的适用 Case 保持未勾选。

## Workflow follow-up

- 由责任域按 F01–F07 与 `R1`–`R8`／`RA-G1`–`RA-G5` 联签实际受众、绑定、私有线规与首份交付物后，另立变更决定候选启用。
- 满足项目上线门禁并复测适用 Case 后，再按用户授权归档本变更；归档不关闭门禁、不把增量规格并入 `openspec/specs/`。
