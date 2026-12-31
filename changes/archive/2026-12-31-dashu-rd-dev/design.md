# Design

## Context

动机见 [proposal.md](proposal.md#why)；权威基准依次为[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11/§11.1、[研发协作服务技术方案 V1.0](<../../../dashu-document/01-技术方案/大树研发协作服务技术方案-正式版-V1.0.md>) §1–§7、[API 主分册 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树研发协作服务 API 接口详细设计-正式版-V1.0.md>) §1–§4、[项目空间附件](<../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/研发协作/大树项目空间模块 API 接口详细设计 V1.0（评审稿）.md>)／[研发协作域附件](<../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/研发协作/大树研发协作域模块 API 接口详细设计 V1.0（评审稿）.md>)／[代码索引延期附件](<../../../dashu-document/03-接口协议/02-服务 API 分册/模块附件/研发协作/大树代码索引模块 API 接口详细设计 V1.0（评审稿）.md>)、[领域公共约定 V1.0](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树领域服务 API 公共约定-正式版-V1.0.md>)、[局部机器稿](<../../../dashu-document/03-接口协议/02-服务 API 分册/openapi.rd-project-handoff-v1-review.yaml>)、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、[01–07 约束](<../../../dashu-document/02-约束规范/>) 与[归档 `dashu-rd-db`／`research-api` 设计](<../archive/2026-12-29-dashu-rd-db/design.md>)。

关键现状：`dashu-rd` 是「候选工程名」升级目标，代码仓只有两份「评审稿，非冻结」的 `database/{project_management,rd_collaboration}/schema.sql`（2 库 10 表／130 字段／130 条逐字段中文注释／81 条命名约束），无 `go.mod`、组合根、`internal/`、测试与静态检查脚本；主分册 §2/§2.2 给 12 项宿主路由目录，§4 另记 3 项验收提交目录缺项、2 项跨域交接标识映射与 4 批 15 项逐接口线规送审清单；机器稿 1830 行仍为 `x-review-status: UNSIGNED`、8 块 10 条 `x-review-gaps`、`x-catalog-gaps` 3 条与 `x-review-recommendations` 10 条；[清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) `:23-26` 把研发协作 API 记为「设计定稿（仅设计基线）」、候选不挂载不注册、`P0-12` 与研发只读分析入口待联签；[归档 `research-api`](<../archive/2026-12-28-research-api/design.md#阶段边界与门禁移交>) 的 `RC-G1`–`RC-G5` 与[归档 `dashu-rd-db`](<../archive/2026-12-29-dashu-rd-db/design.md>) 的 `RDDB-Q1`–`Q5`／`G1`–`G3` 全为 `GATE_PENDING`。同期 [identity-dev](<../dashu-identity-dev/design.md>)、[归档 `harness-worker-dev`](<../archive/2026-12-30-dashu-harness-worker-dev/design.md>) 已形成「单一组合根＋6 个能力增量规格＋六类冲突台账＋门禁移交」的开发线先例。

## Goals / Non-Goals

**Goals:** 在「方案定行为、分册与附件定线规、SQL 定字段、代码只作适配」的前提下，把只有两份 SQL 评审稿的候选工程收敛为覆盖 12 项宿主目录与 6 个能力规格的可维护实现；让两域各自独立持久事实、单向依赖与启用门禁在代码结构上成立；以 43 个需求／86 个可判定场景和可复验任务固化行为，保持候选默认关闭与 `GATE_PENDING` 证据分级。

**Non-Goals:** 不改正式技术方案、API 主分册与三份模块附件、局部机器稿、[02 规范](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)、[评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、控制面公开 V1.0.10 与 `openspec/specs/` 主规格正文；不改写两份 `schema.sql` 评审稿、不执行正式空库初始化／角色重授／回填；不裁定 `RC-J01`–`RC-J08`／`RC-G1`–`RC-G5`、`RDDB-Q1`–`Q5`／`G1`–`G3`、`Q3`／`Q6` 的责任域取值；不注册 3 项验收提交目录缺项、`startIndexRun`、群聊/企业集成/外源项目接入与研发只读分析入口；不建设集中代码索引、Git 写入/推送/分支对账、独立 CI、任务或审批权威；不以静态校验、隔离测试或 `openspec validate --strict` 替代联签、真实联验与生产放行。

## Decisions

### D1 单一权威：原则上以技术方案文档为准（用户裁决 2026-12-30）
总体方案 §2/§11 定宿主与数据所有权，技术方案 §1–§7 定职责、生命周期与恢复，API 主分册 §1–§4 与三份附件／局部机器稿定字段级线规，[02–07 规范](<../../../dashu-document/02-约束规范/>) 定硬约束；发现差异按 [07 §2](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)「先确认、不得以实现反推规范」由 [proposal.md](proposal.md) 与 D10 台账承接，[提示词](prompt.md) 要求「发现设计方案不合理需和我确认」。**取舍／备选：** 以评审稿表名、机器稿候选字段或历史目录反推规范，会把「候选／送审口径」伪装成已冻结契约，故不选；也不静默改写文档正文来消除差异。

### D2 单宿主、单一组合根与窄端口分层（greenfield）
`cmd/rd-api` 作为唯一组合根分面 `Load()`／`Validate()`／`assemble()`，注入两域应用端口、各自独立数据库连接／最小角色与认证适配，统一 HTTP 监听；`internal/project` 与 `internal/rd` 各自按 transport／application／domain／infrastructure 分层，调用方定义端口、构造注入，`internal/platform/specconst` 只作公共带码错误设施；Go module 名统一 `dashu-rd`。同宿主经应用端口交接，组内调用与对外 API 执行同一业务验证，不调用自身 HTTP、不配环回地址或独立 Nacos 注册。**取舍／备选：** 两域各建进程/服务身份会把技术方案 §2「不拆部署单元」与 §5「不为模块配置环回地址」改掉；用共享 `internal/` 包互相导仓储会破坏领域和仓储独立，故都不选。

### D3 12 项宿主目录、公共线规与候选隔离
按 `(method, path, 归属域, 契约状态, 候选开关)` 建立目录并覆盖三字段 `code/message/data` 信封、已登记六位码＋可安全展示描述、`floor(code/1000)==HTTP`、`Idempotency-Key` 1–128 ASCII、强 `If-Match`／`ETag`、严格解码与 64 KiB／`limit` 1–100 上限、`405` 无正文＋`Allow`、未知路径 `404001`；公开 V1.0.10 只作只读投影核验。3 项验收提交目录缺项、15 项逐接口线规、2 项跨域交接标识映射、机器稿 `UNSIGNED` 与 `startIndexRun` 兼容记录只在目录／台账登记，默认关闭、不注册路由、不生成生产客户端。**取舍／备选：** 直接注册候选能把目录补齐但违反清单「候选不挂载、不注册」；完全不建骨架会让后续接入改路由表，故都不选。

### D4 两库独立归属与 `schema.sql` 唯一入口
按 [RDDB D2/D4](<../archive/2026-12-29-dashu-rd-db/design.md>)，`project_management` 归项目域、`rd_collaboration` 归研发域，各自独立库／连接／最小权限角色／本地事务，无跨库外键、JOIN、共享写角色或跨领域事务；`database/<库名>/schema.sql` 是唯一现行口径，两份评审稿只读对齐、不建 `<库名>.sql` 别名或第二套基线，环境差异只限连接、账号、凭据与授权。[02 §1](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) 的旧入口表述、[DCG `Q3`／`Q6`](<../archive/2026-12-28-database-directory-governance/design.md>) 名实不符与 13 库／7 工程标识计数按 D10 登记不改正文。**取舍／备选：** 合库省一个连接池但违反方案 §2／规范 §1；由成果或任务中心代管两域事实会形成第二权威，故都不选。

### D5 项目域权威、条件写与需求业务状态机
项目建档与唯一 `OWNER` 同事务；成员名册、SERVICE/CODE 关系、需求与不可变版本、分派、七态业务阶段由本域 `project_binding`／`project_service`／`requirement`／`requirement_version`／`project_operation` 承载；建档与分派独立幂等键、并发分派只一次成功、旧标签 `412001`、原 `assignment_id` 查证；验收提交只锁意图、标准摘要、轮次与证据引用，由审批权威受理决定，需求关闭须具名决定与当前版本／轮次／证据仍匹配；归档以同一项目修订串行裁决。**取舍／备选：** 把建档、分派与任务受理打包事务会抹掉部分成功与独立恢复；把任务终态或远端分支确认复制为业务阶段会违反 §6.1「业务状态与执行状态分离」，故都不选。

### D6 研发域绑定摘要、追溯去重与公开投影
`spec_binding` 由服务端计算规范化字段／排序去重 `paths`／`Ref` 的 `binding_digest`，同需求版本与原主线唯一且至多一个 `ACTIVE`，换版或基准／范围变更使旧绑定同事务转 `SUPERSEDED`；`trace_relation` 按 `source_event_id` 去重、证据类条件必填、交付 Commit 核对确切 ref 与完整对象 ID；`getTraceability` 省略参数时按权威确定当前对象、不按时间猜测，`completeness` 在权威未知时失败关闭，公开数组各至多 100 且按固定 Schema 投影。**取舍／备选：** 按最新时间或单独 `spec` Ref 猜当前绑定、把迟到事件当新事实、或用空证据数组表达权威故障，都会伪造权威结论，故都不选。

### D7 绝对不采用集中代码索引，代码理解留在隔离工作区（用户裁决 2026-12-30）
技术方案 §1 `:9`／§4.1／§6.1 RD-04 与总体方案 V3.5 明确首期取消服务端集中代码索引；`analysis_evidence_ref` 只保存 `task/attempt` 或桌面轮次、确切 `commit_sha`／`path_scope`／`profile_ref`、工作树快照与成果 `Ref`、影响分类与摘要，检索／AST／受控 LSP 由桌面或 Harness Worker 的隔离工作区按需执行。**取舍／备选：** 恢复 `startIndexRun`、建 `index_run`／`index_generation` 中心表或向量索引库，或把旧索引成功语义改成本地搜索成功，都是长期方向性裁决明确排除的方案；边界上仍保留[清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) `:105` 的延期兼容记录与「旧方案保留作延期评估」表述，不写成永久删除、不改协议。

### D8 事务、幂等、并发与恢复边界
按方案 §3 `:37` 与规范 §4：两张 `*_operation` 在本域事务内原子写状态、规范化请求摘要、稳定回执与最小审计意图，外部调用（资源中心、Identity、任务中心、审批、Git、成果、审计）在事务外，已知未决不得清除、每次重放与读取重新验权；同键同参恢复原回执、同键异参 `409002`、提交未知按原键查证不换键；建档/分派、归档/新受理、绑定/换版、解绑/撤权按当前修订与强条件写串行裁决，旧版本／旧轮次／旧执行代次回执只留历史。**取舍／备选：** 给未决命令加 TTL 自动清理会把提交未知推断为未执行；把两域与外部权威写入放进同一事务构成跨领域事务，故都不选。

### D9 带码错误包、公共线规与脱敏
按[05 错误码规范](<../../../dashu-document/02-约束规范/05 - 平台统一错误码规范 V1.2.md>) 与项目既有惯例（`dashu-artifact`／`dashu-knowledge`／`dashu-control-plane`／`dashu-metering` 均有 `internal/platform/specconst` 的 `Fault`／`CodedError`）补齐本仓同名同职责包，使各层 `error` 自带已登记六位码、可安全展示描述与 `Unwrap()` 原因链，传输层只做取码与映射；异常返回 MUST 同时带错误码与错误描述，同步错误满足 `floor(code/1000)==HTTP`。各仓为独立 Go module，`internal` 不可跨 module import，不引入其他服务的 `specconst`、不另造错误框架。**取舍／备选：** 让传输层从文案猜码或保留散落码字面量便于起步但无法跨层恢复；另建 `errcode`／`apierror` 会与四个既有仓库惯例割裂，故都不选。

### D10 六类冲突登记

| 冲突类别 | 登记内容 | 默认阻断 |
|---|---|---|
| 归属冲突 | 两域权威与不变量、BFF 零业务库、Git/任务/审批/成果/资源各持唯一权威；[DCG `Q3`／`Q6`](<../archive/2026-12-28-database-directory-governance/design.md>) 独立候选库名实不符、13 库／7 工程标识与 12 部署单元计数 | 不跨库直写、不代判权、不挂控制面、不写成第 14/15 个已登记逻辑库；责任域为两域／资源／任务中心／审批／Git 成果／数据库负责人，需归属联签 |
| 方案候选状态 | 技术方案 §3「逻辑实体/迁移对象（候选）不是直接执行的迁移 DDL」、§5 `:175` 候选工程名；两份 `schema.sql` 仍标「评审稿，非冻结」；`project_code` 引用态 vs 项目域权威关系 | 不把候选写成冻结结构、不启用候选、不改方案正文；责任域为架构／两域／数据库负责人，需 `RDDB-Q3` 与结构评审 |
| 目录口径冲突 | [02 §1／§5](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) 与归档设计仍写统一根 `<库名>.sql`／13 份基线名，`check_layout.py` 登记已废弃，唯一现行口径为代码仓 `./database/{库名}/schema.sql` | 不恢复统一根、不建别名或第二套基线、不静默改写正式规范；责任域为规范／数据库负责人，需 `RDDB-Q1` 同步口径 |
| 协议待联签 | 3 项验收提交目录缺项、15 项逐接口线规、2 项跨域交接标识映射、机器稿 `UNSIGNED`／10 条 `x-review-gaps`／3 条 `x-catalog-gaps`、`RC-J01`–`RC-J08`；`Idempotency-Key` 16–128 vs 1–128 ASCII、绑定摘要规范化字节规则、`acceptance_owner_ref` 类型、幂等保留窗口（候选至少 7 天） | 候选默认关闭、不宽松解码、不补造字段、不新增公开操作或正式状态枚举；责任域为项目管理／研发协作／控制面／任务中心／审批／接口规范，需 `RC-G1`–`RC-G3` 签认 |
| 门禁冲突 | `RC-G1`–`RC-G5`、`RDDB-G1`–`G3`、`P0-12`／`P1-12`／`REL-*`、联合复审 3a–3g、研发只读分析入口（`SEQ-11`）与 29 `startDevTask` 启用条件 | 全部 `GATE_PENDING`、候选不注册、不自行编号或推定冻结值、不宣称已验；责任域为联合评审方与有权发布人 |
| 历史证据冲突 | [归档 `rd-db`](<../archive/2026-12-29-dashu-rd-db/design.md>) 与 [research-api](<../archive/2026-12-28-research-api/design.md>) 增量规格未并入主规格；`_review/standalone/` 候选、旧索引附件 545 行与 `startIndexRun` 兼容记录、`SERVICES`／`REVIEW_ZONES` 登记 | 编号另起、不以历史评审稿或试点表名反推规范、不启用通配执行；责任域为规格与数据责任人 |

### D11 能力归属与需求编号
6 个能力分别以 `RDCA`／`RDPS`／`RDRL`／`RDSB`／`RDTR`／`RDHA` 前缀编号，避开归档 `RDDB-*` 与 `RC-*`，规格见 `specs/<capability>/spec.md`；每个需求 2 个可判定 WHEN/THEN 场景，[tasks.md](tasks.md) 逐项回链。**取舍／备选：** 沿用归档编号会与「未并入主规格」状态冲突，把多个行为塞进一个需求会让场景不可判定，故都不选。

### D12 质量门禁、证据分级与验收顺序
[04 §5](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) 只作用于新增/修改的手写 Go 代码；`go test ./... -count=1`／`go vet ./...`／`go test -race ./...`／`openspec validate dashu-rd-dev --strict` 为开发线门禁；证据按「模拟／真实组件集成／隔离端到端／正式验收」四级标注。技术方案 §7 `:314` 要求先核对领域业务规则、OpenAPI、身份受众和存储归属，再代码装配、权限与迁移联调，最后按 `P0-12` 与[全产品验收清单 §12.1](<../../../dashu-document/06-补充资料/01-专项与评审/大树全产品测试验收清单 V1.0.md>) 验证。**取舍／备选：** 以一次性改写存量凑注释比例、以隔离 PG 单文件自洽冒充同条件复测，或以静态校验替代 `P0-12` 真实联验，均不选。

### D13 本期范围调整：企业侧能力延期、协议暂不改
总体方案 V3.5 §2.3／§4.3／§14.3 与技术方案 §4.2／§6.1 明确本期企业侧能力、群聊/第三方渠道、外源项目系统与企业集成为延期或需独立获准，本期登录统一采用平台内部账号密码、协议暂时不改；`dashu-rd` 不注册企业连接入口、不把群聊或企业集成设为首验前置、不双写外部项目/需求系统，也不因范围收敛删除既有目标设计。**取舍／备选：** 把本期收敛写成协议删改，或以开关默认关闭冒充企业侧已注册，均超出裁决范围，故不选。

## 6 个能力与需求归属

| 能力增量规格 | 需求编号 | 主要代码承接 |
|---|---|---|
| [rd-contract-api](specs/rd-contract-api/spec.md) | `RDCA-01`–`07` | 宿主路由目录与状态标注、HTTP 信封/公共头/严格解码、幂等与条件写中间件、公开投影边界、失败关闭映射 |
| [rd-project-space](specs/rd-project-space/spec.md) | `RDPS-01`–`07` | 项目域 `cmd` 装配点、`internal/project` 应用用例与仓储、唯一 OWNER／名册／关系／需求首版／分派／归档意图、内容过滤 |
| [rd-requirement-lifecycle](specs/rd-requirement-lifecycle/spec.md) | `RDRL-01`–`07` | 七态业务阶段条件写、换版与旧批准失效、持久意图与待核对、验收提交交接与审批输入、责任评审门禁、多轮交付引用 |
| [rd-spec-binding](specs/rd-spec-binding/spec.md) | `RDSB-01`–`06` | `internal/rd` 绑定用例与仓储、绑定摘要规范化、`ACTIVE`／`SUPERSEDED` 条件写、精确读取与 `project_code` 引用验权 |
| [rd-traceability](specs/rd-traceability/spec.md) | `RDTR-01`–`07` | 源事件去重、关系种类与证据校验、`getTraceability` 聚合与 `completeness`、公开固定 Schema 投影、`analysis_evidence_ref` 引用登记 |
| [rd-host-assembly](specs/rd-host-assembly/spec.md) | `RDHA-01`–`09` | `cmd/rd-api` 组合根、`go.mod`、`internal/platform/specconst`、两库角色围栏与夹具、候选开关与 `GATE_PENDING` 台账、静态检查与门禁脚本 |

## Risks / Trade-offs

- [代码仓只有两份评审稿，无历史实现可复用，容易按 12 项目录或 15 项线规逐接口建表/建包] → D2/D3/D4 以 6 个能力和 10 张表为上限，两张 `*_operation` 是公共持久事实不是逐接口命令表；先落 RDCA 目录与 RDHA 架构红线再铺接口。
- [方案 §3 候选实体与 SQL 评审稿状态不同，且 02 §1／归档设计仍有旧入口表述] → D4/D10 按 `schema.sql` 唯一命名、只读对齐并逐条登记差异，不改正文、不建别名、不切换仓储；缺 DSN/角色的集成用例精确登记阻塞。
- [研发域与项目域同宿主，易被误读为共享连接、跨库外键或同进程可跳过验权] → D2/D4/D5 的应用端口交接与架构断言双重限定，组内交接执行同等验权、幂等与条件写；研发单向依赖项目权威。
- [`binding_digest` 规范化字节规则、`Idempotency-Key` 长度口径、`acceptance_owner_ref` 类型、强 ETag Schema 表达未联签] → D3/D6 以附件现有 1–128 ASCII 与 `Ref` 三元组为实现基线，差异与必补项交 `RC-G2`／`RC-G3`，不自造编号、不宽松解码、不保留别名双轨。
- [旧集中索引附件 545 行与 `startIndexRun` 兼容记录仍在清单中，可能被误当首期实现依据] → D7 按用户长期裁决只留工作区按需解析与 `analysis_evidence_ref` 引用，延期兼容记录保持原状态、不改协议、不写成永久删除。
- [3 项验收提交目录缺项与 15 项线规送审清单可能诱使实现提前注册路由] → D3 目录状态标注＋候选开关隔离，[RDHA-07](specs/rd-host-assembly/spec.md) 断言注册尝试被忽略、台账不提级。
- [`production` 装配通过不等于放行，静态校验与四制品齐全也不等于真实联验] → D12 四级证据标注与 D10 门禁台账，[RDHA-09](specs/rd-host-assembly/spec.md) 门禁移交由责任域给出首份交付物。

## Migration Plan

1. 静态基线：冻结 [proposal.md](proposal.md)、6 个增量规格、本设计与任务清单；记录 `openspec validate dashu-rd-dev --strict` 基线结果与仓内现状（仅 2 份 SQL、无 Go 代码），登记 D10 六类冲突与 `GATE_PENDING` 初值。
2. 组合根与分层：按 D2/D4 建立 `go.mod`（`dashu-rd`）、`Load()`／`Validate()`／`assemble()`、单私有监听、两库独立连接与最小角色围栏、`internal/platform/specconst`；先补架构红线与默认关闭断言，验证缺配置拒绝启动且不回落内存 fixture。
3. 契约与目录：按 RDCA 建立 12 项目录、三字段信封、六位码＋描述、公共头、严格解码与载荷/分页上限、幂等键域与强 `If-Match`、405/404 与失败关闭；候选路径只登记不注册，公开 V1.0.10 作只读投影核验。
4. 项目域：按 RDPS/RDRL 依次落地建档与唯一 OWNER、名册与关系、需求首版与首次分派原回执、七态业务阶段、换版与旧批准失效、暂停/取消/重开意图、验收提交交接与关闭/退回、归档恢复和内容过滤；每组自带表驱动用例与 `go test -race ./...`。
5. 研发域：按 RDSB/RDTR 落地当前权威核验、`binding_digest` 与 `SUPERSEDED`、精确读取、`project_code` 引用验权、源事件去重、证据类条件必填与 Commit 核对、`getTraceability` 完备性与公开投影、`analysis_evidence_ref`；不实现索引运行或 Git 写入/推送。
6. 质量与联调：按 D12 跑 Go 门禁与严格校验，按 [04 §3.1](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) 提供可重复联调入口（自动隔离环境、正式管理接口注册回读、前置流程补齐、实际业务调用、断言、复测与收尾），对照 `P0-12`／§12.1 判据只作设计侧核对不提级；缺外部夹具与两库正式角色证据精确登记为阻塞。
7. 回滚与门禁移交：组合根改造以 D2 前提交为回滚点、两库结构与两份 `schema.sql` 只读不新增迁移或别名、协议目标线规不改正式文档与机器稿；最终台账仍为 `GATE_PENDING`，不注册候选入口、不并入 `openspec/specs/`、不宣称联签或放行。

## 阶段边界与门禁移交

本变更只交付开发线实现口径与可复验证据；`RC-J01`–`RC-J08`、`RC-G1`–`RC-G5`、`RDDB-Q1`–`Q5`／`G1`–`G3`、`Q3`／`Q6`、机器稿 `UNSIGNED` 与 10 条 `x-review-gaps`、3 项验收提交目录缺项、15 项逐接口线规、2 项跨域交接标识映射、`P0-12`／`P1-12`／`REL-*`、联合复审 3a–3g 与研发只读分析入口全部保持 `GATE_PENDING` 或待签，责任域取值由签认方给出首份交付物。静态校验、隔离测试与 `openspec validate --strict` 只证明材料满足工具校验；归档不解除门禁，6 个增量规格不并入 `openspec/specs/`，不宣称责任域联签、契约冻结、结构冻结、真实联验或生产放行。
