# Design

## Context

动机见 [proposal.md](proposal.md#why)；权威基准依次为 [总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§8/§11/§11.1、[企业知识服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树企业知识服务技术方案-正式版-V1.0.md>) §1–§7、[企业上下文技术附件](<../../../dashu-document/01-技术方案/模块附件/企业知识/大树企业上下文模块技术方案 V1.0（评审稿）.md>)、[API 主分册 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树企业知识服务 API 接口详细设计-正式版-V1.0.md>) §1–§5 与逐接口定义索引、两份模块附件、[01](<../../../dashu-document/02-约束规范/01 - 整体服务分层、边界与职责规范 V1.0（评审稿）.md>)/[02](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)/[03](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>)/[04](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)/[05](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>)/[06](<../../../dashu-document/02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)/[07](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) 约束、[归档 knowledge-dev 设计](<../archive/2026-12-29-dashu-knowledge-dev/design.md>)、[归档 knowledge-api 门禁](<../archive/2026-12-28-knowledge-api/design.md>) 与[归档 knowledge-db 设计](<../archive/2026-12-29-dashu-knowledge-db/design.md>)。

关键现状：`dashu-knowledge` 是独立 Go module（61 个文件／约 7.7k 行／24 个测试文件，`go test ./... -count=1` 通过），`cmd/knowledge/{main,config,routes}.go` 已具备 `Load()`／`Validate()`／`assemble()` 形态、13 项 `Catalog` 与两个默认 `false` 的候选开关；`internal/application/{knowledge,context}` 已实现先限权后召回、原键幂等、强条件写、版本切换、只读解析与同进程 `KnowledgeBridge`；`internal/infrastructure/{identity,ragflow,contextstore}` 已是直接 HTTP 与 `database/sql` + `pgx/v5/stdlib` 适配器，`internal/platform/specconst` 已让 `Fault int` 实现 `error` 并带安全文案，`scripts/check_go_quality.py` 已有分层与行列静态门禁。缺口集中在 `assemble()`：`authority.FailClosed{}` 同时充当 `BindingAuthority`、`ResourceAuthority`、`CitationProjection`、`Verify`/`ConsumeApproval`/`VerifySourceRevision`/`VerifyBinding`/`CurrentPolicy`/`Facts`，使所有操作必失败；`internal/transport` 与 `internal/infrastructure/postgres` 为空目录；`identity.verifyPath` 与逐操作动作值仍是候选坐标，锁定检索阈值 0.2、权重 0.7/0.3、候选窗口 20 为试点初值；`openapi.knowledge-v1-review.yaml`、`database/knowledge/schema.sql` 均标评审稿、非冻结；`KN-G1`–`KN-G5`、`KDB-Q1/Q2/Q4/Q7`、`KDB-G1`–`G5` 与 `P0-14-*`／`P1-14-*`／`REL-11/12` 为 `GATE_PENDING`。

## Goals / Non-Goals

**Goals:** 在「方案定行为、分册与附件定线规、代码只作适配」前提下，把失败关闭骨架收口为可校验的 `production` 装配：权威端口实装且缺省失败关闭、13 项目录与候选开关隔离、带码错误与分层一致、三表事务和恢复对账可复验；以 5 个既有能力的增量需求与任务清单固化行为，保持精简、层次清晰、不耦合、可维护。

**Non-Goals:** 不改正式方案、API 分册、两份模块附件、约束规范、评审状态清单、`openapi.knowledge-v1-review.yaml`、`database/knowledge/schema.sql` 与 `openspec/specs/` 主规格正文；不裁定逐操作受众/动作、可信绑定事实、批准与源修订、精确正文复现、成果交接、收费模型与检索配置冻结值；不代签 `KN-G1`–`KN-G5`／`KDB-*`／`P0-14-*`／`REL-11/12`；不注册未联签候选、不新增公开 `/api/v2`、不建设集中代码索引或第二套错误框架；不以静态校验、隔离联调或严格校验替代联签、真实联验与生产放行。

## Decisions

### D1 单一权威：技术方案文档为准，六类冲突只登记
总体方案定职责与部署单元，知识服务技术方案 §1–§7 定行为与数值边界，API 主分册 §1–§5 与两份附件定字段级线规，02–07 定硬约束；差异按 07 §2「先确认、不得以实现反推规范」写入 [proposal.md](proposal.md#impact) 与 D10 台账。SQL 入口按既有裁决统一 `database/<库名>/schema.sql`，02 §1 的 `<库名>.sql` 口径、主分册 §3 失效 OpenAPI 链接、§5「增量规格未合并进 `openspec/specs/`」与 5 个主规格已并入的现状、附件 §6.1 `400003` 条件栏缺项，均只登记不改写。**取舍／备选：** 以试点常量、候选路径或 Go 端口名反推规范，或顺手改正文消除差异，都会破坏单一状态源并越权代签，故不选。

### D2 `production` 分面与唯一组合根
沿用现有 `Load()`／`Validate()`／`assemble()` 三面，新增 `production` 装配分面：`Validate()` 强制宿主受众、13 项动作映射、外部基址、权威坐标、DSN 最小角色、超时与候选开关；`assemble()` 只注入真实适配器且 `default: DENY`，缺项拒绝启动、不回落内存 fixture。现有「权威未签认」全量失败关闭桩保留为独立、可显式选择的降级分面，用于隔离测试证明反例，不进生产装配。「可装配」只证明启动校验通过，不写放行结论。**取舍／备选：** 把 `production` 做成开关组合或让桩作为默认生产路径，都会形成隐式降级；新开第二个组合根会破坏单一监听与目录去重，故都不选。

### D3 权威端口按信任边界逐项接线、失败关闭不降级为空
`BindingAuthority`、`ResourceAuthority`、`CitationProjection`、`Verify`/`ConsumeApproval`/`VerifySourceRevision`/`VerifyBinding`/`CurrentPolicy`/`Facts` 分别由窄端口适配器实现，坐标与逐操作受众/动作经配置注入，不放进领域规则；每个端口只返回可证事实或已登记依赖错误，用例层 `faultOr` 只接受已登记码。身份、绑定、ACL、投影四类事实互不代判，故障按责任映射 `503002`／`503003`／`502001`／`504001`／`404001`／`400003`，绝不投影为合法空。**取舍／备选：** 让一个「通用权威客户端」聚合所有事实会跨域合并权威并制造共享写角色；用旧缓存或索引结果容忍权威故障会直接违反 `KNA-02`，故都不选。

### D4 Identity/RAGFlow 适配器与候选坐标分离
保留 `identity.Client` 的受众、动作、委托、`WWW-Authenticate` 与错误映射，`ragflow.Client` 的锁定配置注入、`/api/v1/retrieval` 一次召回与 `BilledModel` 拒绝启用；验真路径、受众/动作实际值、逐操作登记、阈值 0.2／权重 0.7+0.3／候选窗口 20 只作为可注入坐标与试点初值，由 `KN-G1`／`KN-G5` 责任域给出首份交付物，不在代码中宣传为已签发值。凭据不进日志、追踪属性或下游转发。**取舍／备选：** 硬编码已签发受众或按厂商字段透传客户端配置，会提前冻结未联签契约并扩大检索范围，故不选。

### D5 检索与引用复核的固定顺序
按 `KNA-02`–`04`/[KNDA-01](specs/knowledge-access-api/spec.md)–`03` 保持「认证 → 可信锁版绑定 → 源 ACL 与授权文档集合 → 组合资格 → 每组一次原生召回 → 返回前逐条权限/精确版本/摘要复核 → 原窗口补位 → 最终 `limit`」；授权文档集合确证为空即合法空、零召回，错版与不可见隐藏为 `404001`，引用读回只复核所选引用、不重新召回、不替换当前版。收费出站意图未知只按原调用标识与输入摘要查证。**取舍／备选：** 调用前单独查版本代替可信绑定、以当前版补位、跨组比较异构分值或部分成功，都会伪造精确证据，故不选。

### D6 上下文解析与维护的在线验权收口
`KNOWLEDGE` 经同进程 `KnowledgeBridge` 复用检索用例，零 HTTP 回环、零清单表；类别启用由配置决定，未启用类别不触达其存储或依赖；`policy_revision`／`expires_at` 由 `CurrentPolicy` 在线给出并取最早期限。维护写命令先验权再按原键查证，批准绑定、源事件独立分支、强 `If-Match` 与版本同事务切换由真实适配与三表仓储共同兜底，失效与撤权不返历史正文。**取舍／备选：** 复用 HTTP 入口实现解析会绕过应用端口一致性；把批准或源修订存成本域「已确认」事实会代签权威，故都不选。

### D7 三表事务、`schema.sql` 命名与恢复对账
`contextstore` 保持三表、`(environment_ref, tenant_id, entry_id, version_id)` 组合键、唯一当前标记、部分唯一索引、`CONFIRMED` 回执与最小审计意图同事务；`knowledge-access` 零业务库。清理前导索引与 `state`/`invalidated_at`/`expires_at`/`created_at` 条件同序，恢复从独立权威对账到当前水位，覆盖不足则范围不可读。`database/knowledge/schema.sql` 只读对齐、不改 DDL 正文、不执行生产初始化或回填；`internal/infrastructure/postgres` 空目录按 D9 收敛或清理，不新建别名 SQL 入口。**取舍／备选：** 切到 02 §1 的 `<库名>.sql` 或按 Go 仓储反推改表，会违反统一命名裁决与 `KDB-Q4` 归属，故不选。

### D8 13 项目录、候选开关与限额分档
`Catalog` 与主分册 §2 的 13 项按方法和路径去重，两项迁移操作常开；`MountContext`／`MountMaterials` 只在 `KNOWLEDGE_ENABLE_CONTEXT_CANDIDATES`／`KNOWLEDGE_ENABLE_TASK_MATERIALS` 显式为 `true` 时挂载，交接候选不替代 BFF 公开聚合。64 KiB 请求体、10 秒截止、类内/跨类条数上限分开量测且多上限同时命中显式报错，不静默截断必需材料；公开 `/api/v2`、模块独立监听与独立网关注册一律不新增。**取舍／备选：** 把候选注册为默认开启以「方便联调」会提前冻结契约；把多上限折叠成单一最大值会掩盖冲突顺序，故都不选。

### D9 带码错误、公共头与分层收敛
沿用 `internal/platform/specconst.Fault` 承载「已登记六位码 + 可安全展示描述」，`floor(code/1000)==HTTP`，失败 `data:null`；传输层只取码映射、不猜码、不另造 `errcode` 包。每响应 `X-Request-ID`／`Cache-Control: no-store`，W3C `traceparent` 仅作诊断，405 无正文 + `Allow`，401 带 `WWW-Authenticate: Bearer`。`cmd → application → domain → infrastructure`/`*-access` 单向依赖由 `check_go_quality.py` 与架构红线测试守住，`internal/transport` 空目录按实际职责收敛或清理，不为凑目录新增空壳包。**取舍／备选：** 为「对齐归档设计 D2 的目录声明」新建空包会把空壳当成果；跨 module 导入其他服务 `specconst` 也不成立，故都不选。

### D10 六类冲突登记与门禁移交

| 冲突类别 | 登记内容 | 默认阻断 |
|---|---|---|
| 归属冲突 | Knowledge 只管知识访问与上下文；源原文/ACL 归源、索引归 RAGFlow、身份归 Identity、额度归计量、成果归统一成果、完整上下文清单归 Harness/Engine | 依赖未接线或权威不可用返回正式依赖错误，不代判权、不建集中代码索引、不写第二套账本；需 `KN-G1`–`G5` 联签与在线验权回执 |
| 方案命名与目录冲突 | 主分册 §3 失效 `dashu-ai-services/...` OpenAPI 链接、`internal/transport`／`internal/infrastructure/postgres` 空目录、02 §1 `<库名>.sql` vs `schema.sql` 裁决、库名 `knowledge` 与 13 库归属（`KDB-Q7`） | SQL 唯一命名不改 DDL、不建别名、不改文档正文、不切换仓储；责任域为文档/数据库维护方 |
| 协议冲突 | 附件 §6.1 `400003` 条件栏缺「确证不兼容组合」、私有契约待冻结、两份模块附件仍评审稿、公开动作不等于已登记私有动作、`x-contract-status` 未联签 | 按行为段实现并登记差异，不宽松解码、不补造字段、不保留旧 Governance 别名；责任域为契约联签方 |
| 门禁冲突 | `KN-G1`–`KN-G5`、`KDB-Q1/Q2/Q4/Q7`、`KDB-G1`–`G5`、`P0-14-*`／`P1-14-*`／`REL-11/12`、收费模型受管路由与计价上界 | 全部 `GATE_PENDING`、候选默认关闭，不自行编号、不推定冻结值、不勾选验收 Case；责任域为联合评审方 |
| 历史证据冲突 | 归档 knowledge-dev 的 5 个增量规格已并入主规格 vs 主分册 §5「未合并」；`context_operation` 设计侧推断表名与 `fk_count=0`；`schema.sql` 评审稿非冻结；Identity 验真路径与检索配置为候选坐标/试点初值 | 编号另起（D11），文档差异登记不改写，试点常量具名化不写成已签发值；责任域为规格与数据责任人 |
| 版本状态冲突 | 技术方案「设计定稿」vs「接口契约未冻结／未通过上线验收」；`openapi.knowledge-v1-review.yaml` 评审稿；定稿与启用分离、归档 ≠ 解除 ≠ 启用 | 交付件统一写「目标档/内部设计基线定稿/候选默认关闭」，不把定版写成已启用；责任域为发布责任域，需冻结清单与同条件复测 |

### D11 能力归属与需求编号
5 个既有能力增量规格分别以 `KNDA`（[knowledge-access-api](specs/knowledge-access-api/spec.md)）、`KNDR`（[knowledge-context-resolve](specs/knowledge-context-resolve/spec.md)）、`KNDM`（[knowledge-context-maintenance](specs/knowledge-context-maintenance/spec.md)）、`KNDP`（[knowledge-context-persistence](specs/knowledge-context-persistence/spec.md)）、`KNDH`（[knowledge-host-assembly](specs/knowledge-host-assembly/spec.md)）前缀编号，避开主规格 `KNA`/`KNC`/`KNM`/`KNP`/`KNH` 与归档 `KN-*`，全部用 `ADDED Requirements` 而不改主规格既有条款；每个需求 2 个可判定 WHEN/THEN 场景，[tasks.md](tasks.md) 逐项回链。**取舍／备选：** 复用归档编号会与「已并入主规格」状态冲突；把多个行为塞进一个需求会让场景不可判定，故都不选。

### D12 质量门禁、证据分级与本期范围
04 §5 只作用于新增/修改的手写 Go 代码；`go test ./... -count=1`／`go vet ./...`／`go test -race ./...`／`openspec validate dashu-knowledge-dev --strict` 为开发线门禁，证据按「模拟／真实组件集成／隔离端到端／正式验收」四级标注，缺 DSN 或外部权威精确登记阻塞。本期企业侧能力按 `延期` 保留目标设计、统一密码登录口径、协议暂不改，企业侧能力不作为本变更前置依赖；`GATE_PENDING` 状态不提级。**取舍／备选：** 以一次性改写历史存量凑注释比例、以隔离空库自洽冒充真实联验，均超出范围且削弱证据，故不选。

## Risks / Trade-offs

- [`production` 装配所需受众/动作/绑定事实仍待 `KN-G1`／`KN-G2` 联签] → D2/D4 用可注入坐标 + `default: DENY` 与显式降级分面分离「可装配」「已签认」「已启用」，缺证一律失败关闭，签认值列为门禁首份交付物。
- [把 `FailClosed` 换成真实适配器时，任一端口误返回空集合会直接变成合法空结果] → D3/D5 以窄端口逐项接线、`faultOr` 只收已登记码、整次拒绝与表驱动反例（错版、ACL 故障、组合不兼容、片段失效）守住不降级为空。
- [13 项候选开关与 `production` 校验共存，易在装配分叉中重复注册路由或回落桩] → D2/D8 保持 `Catalog` 唯一目录与 `catalogErrors()` 去重断言，默认启动仅两项可达、开启后 13 项、无公开路由，逐分面测试覆盖。
- [三表评审稿 DDL、02 §1 命名口径与 Go 运行时 SQL 长期漂移] → D7 统一 `schema.sql` 只读对齐、不切仓储不建别名，差异按 D10 登记，缺隔离空库的集成测试精确标注条件与证据等级。
- [锁定的检索阈值/权重/候选窗口与 Identity 验真路径易被误读为已冻结值] → D4 具名化为试点初值且只经配置注入，不写成规范结论，不接收厂商字段透传。
- [归档 knowledge-dev 与主规格已并入，而分册 §5 仍写「未合并」] → D10 版本状态冲突登记，不改正文；本变更 5 个增量规格不并入 `openspec/specs/`，不宣称契约冻结。
- [静态校验、隔离测试与 `openspec validate --strict` 易被当作放行证据] → D12 四级证据标注与 [KNDH-06](specs/knowledge-host-assembly/spec.md) 门禁移交，首份交付物由责任域签认方给出。

## Migration Plan

1. 静态基线：冻结 [proposal.md](proposal.md)、5 个增量规格、本设计与任务清单，运行现有 `go test ./... -count=1`、`go vet ./...`、`go test -race ./...` 与 `openspec validate dashu-knowledge-dev --strict` 记录基线，建立 D10 六类冲突台账与 `GATE_PENDING` 初值。
2. 组合根与装配分面：按 D2 分离 `production` 校验与 `--check-config` 类可复验分面，收敛 `internal/transport`／`internal/infrastructure/postgres` 空目录归属，保留 `FailClosed` 为隔离降级分面；验证缺配置拒绝启动且默认候选不注册。
3. 权威端口：按 D3/D4 逐项接线绑定、ACL、投影、批准、源修订、策略与材料事实，配置坐标与试点常量具名注入；验证任一权威故障按责任映射、无空集合降级、无演示凭据进生产装配。
4. 业务链收口：按 D5/D6 完成检索/引用复核与上下文解析、九项维护的在线验权，补表驱动 `t.Run` 反例与 `go test -race ./...` 并发用例；保持 `KNOWLEDGE` 同进程复用零 HTTP 回环。
5. 持久层与证据：按 D7/D12 核对三表事务、原键回执、清理索引与恢复对账，隔离 PostgreSQL 空库正反例与四级证据标注，缺 DSN/独立权威精确登记阻塞。
6. 质量与台账：按 D9/D12 跑 Go 门禁、静态检查脚本与严格校验，复核 D10 六类冲突、`schema.sql` 唯一命名、候选开关默认关闭与带码错误跨层一致；提供合并所需变更 ID、规格链接、校验输出与测试证据。
7. 回滚与门禁移交：组合根改造以 D2 前提交为回滚点，权威接线以单个窄端口为回滚单元，SQL 与正式文档不作迁移改写；最终台账仍为 `GATE_PENDING`，不注册候选入口、不并入主规格、不宣称联签或放行。

## Open Questions

以下为责任域门禁首份交付物的取值，不改变本设计的规格、方案与任务拆分，可由签认方在后续阶段给出；当前一律按 `default: DENY`／候选坐标处理：逐操作受众值与动作枚举、可信绑定与源修订取证口径、批准绑定与精确正文复现规则、`task-materials` 归属与分片水位、收费检索模型的受管路由与计价上界、检索阈值/混合权重/候选窗口的冻结值、`schema.sql` 的空库初始化与角色围栏结论。

## 阶段边界与门禁移交

本变更只交付开发线实现口径与可复验证据；`KN-G1`–`KN-G5`、`KDB-Q1/Q2/Q4/Q7`、`KDB-G1`–`G5`、`P0-14-*`／`P1-14-*`／`REL-11/12` 全部保持 `GATE_PENDING` 或待签，责任域取值由签认方给出首份交付物，不代签、不提级、不启用。静态校验、隔离测试与 `openspec validate --strict` 只证明材料满足工具校验；归档不解除门禁，5 个增量规格不并入 `openspec/specs/`，不宣称真实联验或生产放行。
