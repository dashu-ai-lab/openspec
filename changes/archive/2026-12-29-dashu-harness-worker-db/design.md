# Design

## Context

动机见 [proposal.md](proposal.md#why)。本设计只记录形成方案所需的现状与约束。

- [总体方案 V3.5](<../../../../01-技术方案/大树总体技术方案-正式版-V3.5.md>) §11「数据所有权及库表设计规范（强制）」明确：控制面不作为业务核心数据存储中心，表数不是架构目标，必须先证明数据归属和持久化理由；「任务/编排域」只持久化自身负责的跨引擎根任务及必要恢复位置，大树工作流引擎、Harness、CI 各自拥有内部执行状态；跨域经小粒度 Go interface / 服务 API，不允许共享数据库直写、跨库 JOIN、跨库外键或分布式事务，不预建全局事务事件库。§11.1 的域名表把 `harness-worker.prod.ai.example.com` 注为「服务端隔离执行器；仅消费队列时不开放监听端口」。
- [Harness Worker 技术方案 V1.0](<../../../../01-技术方案/Harness Worker 技术方案-正式版-V1.0.md>) §1 规定 Worker 独立部署、主动领取，不提供业务 HTTP 入站接口、不持有任务权威状态、不直接访问领域数据库，「精简取舍」明确不新增消息队列、Agent 服务、调度器或业务数据表；§3.4「恢复记录只记必要关联，不重复建设账本」明确 **Worker 无业务数据库**，实例独占 journal 持久记录原领取及实例、必要的外部调用意图/稳定调用键、成果提交键及待核对引用，未知结果按原标识查证，不得用重启替代对账，不重复持久化模型请求/响应或计量账本；§3.5 要求每实例配置独占 journal、不共享 journal、不因监控新增 Worker 业务监听端口。
- [Harness Worker API 正式版 V1.0](<../../../../03-接口协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>) 文首与 §4 规定 `P0_BG_TARGET_V1` 为候选未联签、`BG-J01`–`BG-J05` 仍为文档候选、不新增 Worker 入站或公开路由；§4 领取恢复要求「将首次发送和原键保留在实例独占 journal」，Sandbox Runtime 门禁「不接受沙箱、SDK、Worker journal 或控制 PUT 的受理回执作为生效证明」；§5 结论为「Worker 无业务数据库，独占 journal 仅保存原领取、实例、外部意图/调用关联与待核对引用，不能成为任务、账本或成果权威」。[后台目标档归档材料](<../2026-12-27-harness-worker-api/specs/harness-worker-background-contract/spec.md>) 的 `HW-01`–`HW-06` 把领取、门禁、停止、成果与终态分权列为已归档的设计口径。
- [数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 要求「控制面零业务库、零下游数据库连接与凭据」，统一 SQL 入口为 `database/<工程标识>/<逻辑库>/schema.sql`，字段行上中文注释为必须，设计分工为「方案只写库归属、核心关系、业务约束和事务边界；字段、类型、默认值、索引和约束由各库 SQL 维护」；§4 规定幂等范围、持久回执与事务发件箱只归确有可靠投递需求的所有者域。
- [两级布局裁决](<../2026-12-28-database-service-layout/design.md#d2-布局方案两级-database工程标识逻辑库>)与[归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)登记 13 个逻辑库归 7 个工程标识，不含 `dashu-harness-worker`；[三类目录语义](<../2026-12-28-database-directory-governance/design.md#d1-三类目录语义与状态显式化>)区分正式基线、单库评审索引与根级评审区；[身份逻辑库设计](<../2026-12-28-identity-db/design.md>)给出 5 组 18 张目标表与 `dashu-identity/database/identity_auth/identity_auth.sql` 评审稿先例；[已归档的控制面零业务库裁决](<../2026-12-29-dashu-control-plane-db/design.md#d2-控制面零业务库裁决与不建表清单>)给出无逻辑库模块的先例与两类路径分工。
- 本轮[提示词](prompt.md)要求「各模块库表置于代码 `database` 目录、按库名目录隔离、SQL 文件名与库名一致、逐字段中文注释」，并要求以技术方案而非代码为基准、当前不编码。Worker 工程当前无 `database/` 目录与 `schema.sql`，只有每实例独占的本地 journal 恢复记录；该目录要求与零业务库约束必须在设计侧显式裁决，不能靠生成一份空 SQL、把 journal 快照当库表或复制身份库口径绕过。

## Goals / Non-Goals

**Goals:**

- 给出 Worker 库表设计的唯一权威与「零业务库」可判定结论，以及不建表清单、journal 与权威库的分工。
- 给出「领域 → 权威数据 → 工程标识／逻辑库 → Worker 行为」映射，承接 13／7 归属登记与送审状态，不改 12 部署单元。
- 给出代码目录 `<模块>/database/<库名>/<库名>.sql` 与统一空库入口 `schema.sql` 的分工、逐字段中文注释契约、事务/幂等/事件归属与敏感数据口径。
- 登记方案、协议与目录口径冲突，移交 `HWDB-G1`–`HWDB-G5` 门禁与后续可复验计划；本轮 doc-only。

**Non-Goals:**

- 不编写业务代码、DDL、SQL 评审稿或迁移脚本；不执行 `psql`、不回填、不重授角色、不改 journal 实现。
- 不修改 `database/check_layout.py`、`schema.sql`、`grants/`、`candidate/`／`_review/`、部署配置与 Worker 工程目录。
- 不改写总体方案、Worker 技术方案、[Worker API 正式版 V1.0](<../../../../03-接口协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>)、控制面公开 V1.0.10、各域 API 契约、[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) 与[归档索引](<../../../../归档索引.md>)现行口径。
- 不代责任域签认、不冻结结构或契约、不启用候选、不宣称空库同条件复测、真实联验或生产放行；增量规格不并入 `openspec/specs/`。

## Decisions

### D1 单一权威与设计分层：方案定归属，SQL 定字段

以总体 §11、[Worker 方案 V1.0](<../../../../01-技术方案/Harness Worker 技术方案-正式版-V1.0.md>) §1/§3.4/§3.5、各模块技术方案与[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§6 为唯一基准；[Worker API 正式版 V1.0](<../../../../03-接口协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>)只用于稳定标识、原键幂等作用域、回执与依赖错误语义对齐。本文只写库归属、journal 边界、核心关系、业务约束、事务边界与注释契约，不出现 `CREATE TABLE`、字段类型或默认参数，不维护第二份字段字典；`Q1`–`Q8`、送审归属、期限候选均显式标状态。**取舍／备选：** 备选「按现有 `internal/worker/journal.go`、候选迁移或本机试点反推库表清单」违反提示词「不以代码为基准」和规范 §1 设计分工，且会把本地恢复快照与 13 份空库基线混为一谈，故不选；备选「在设计里写逐字段字典」与 SQL 双重维护，故不选（同 [control-plane-db D1](<../2026-12-29-dashu-control-plane-db/design.md#d1-单一权威与设计分层方案定归属sql-定字段>)）。

### D2 Worker 零业务库裁决与不建表清单

`dashu-harness-worker` 无自有逻辑库、无空库初始化入口、无 `database/` 目录与同名 SQL，不配置领域数据库 DSN、驱动或 Repository；不建业务表、任务/租约/纪元/回执镜像、编排状态域、全局幂等表、全局事件收件箱或发件箱、计量账本与成果元数据、沙箱实例与容量登记、执行描述与单向帧/监控日志表、只读投影、权限缓存权威或第二身份源。持久受理、领取与租约、锁版配置与执行绑定、委托与网关准入、模型预占与结算、成果确切版本与保护证明、部署门禁与停止/容量证据分别归任务中心、Identity、Higress/计量、统一成果与部署运行管理方；Worker 以原键实时查证，依赖不可用按正式依赖错误返回，不伪造空列表或本地终态。**取舍／备选：** 备选「为每次领取在 Worker 存一份受理表以简化重试」违反 [Worker 方案 §3.4](<../../../../01-技术方案/Harness Worker 技术方案-正式版-V1.0.md>)「不重复建设账本」与 [API §5](<../../../../03-接口协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>)「不能成为任务、账本或成果权威」，并引入第二主数据源，故不选；备选「把每实例 journal 登记为逻辑库并纳入 `check_layout.py`」制造零业务库例外且把恢复关联冒充初始化入口，故不选；备选「为监控新增业务监听端口与日志表」违反 Worker 方案 §3.5／§5，故不选。

### D3 独占 journal 与权威库分工

按 [Worker 方案 §3.4／§3.5](<../../../../01-技术方案/Harness Worker 技术方案-正式版-V1.0.md>)、[API §4 领取恢复](<../../../../03-接口协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>) 与 §5：每个有效 `run_key` 独占一份 journal，只记原领取及实例、必要的外部调用意图/稳定调用键、成果提交键及待核对引用；首次可能出站前持久保存查证所需调用关联，宿主直接发起的 Git 写入、成果提交及其他外部写操作仍持久登记原意图和原键；明确只读、无计费、无业务副作用的普通 MCP 调用不要求每次新增持久写入意图，含计费或可能写入的调用不能按只读处理。journal 不共享、不跨 `run_key` 复用、不作权威账本、不重复持久化模型请求/响应或计量账本、不承担字段行上中文注释与 `check_column_notes` 覆盖，也不是 Sandbox Runtime 门禁生效证明或任务中心取证依据；未知结果按原标识查证，不以重启替代对账，权威回执不由 Worker 仿造。**取舍／备选：** 备选「把 journal 抽成共享持久服务以支持跨 Worker 恢复」违反 §3.5「不共享 journal」与总体 §11「不预建全局事务事件库」，并扩大 Worker 可信边界，故不选；备选「取消调用意图记录，只靠下游幂等」与 §3.4「出站前持久保存查证所需调用关联」冲突，无法处理未知物理发送，故不选。

### D4 库归属与持久化责任映射

以总体 §11 的强制表格为责任基线，承接[两级布局归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)。13 个逻辑库归 7 个工程标识，`SCHEMAS`／`GRANTS` 键按两级目录，`SERVICES`／`REVIEW_ZONES` 为唯一权威；Worker 不是其中任何一库的拥有者，也不持有连接身份。

| 工程标识／权威域 | 逻辑库（Schema） | 权威数据（总体 §11 口径） | Worker 行为 | 归属状态 |
|---|---|---|---|---|
| `dashu-harness-worker` | 无 | 无自有业务权威；仅每 `run_key` 独占 journal 恢复关联 | 主动领取、独立续租、两类读回、门禁核验、单向输出、停止交付、按原键查证 | 零业务库（强制） |
| `dashu-task` | `task-runtime`（`task_runtime`）、`material-authority`（`task_material`） | 根任务、受理与回执、领取/租约/纪元、执行绑定、锁版配置、材料授权、网关授权事实 | `claimNextBackgroundTask`／`renewWorkerClaim`／`recordWorkerClaimEvent`／读回与报告，不复制任务状态 | 现行明确 |
| `dashu-identity` | `identity`（`identity_auth`）、`directory-delivery`（`directory_delivery`） | 工作负载身份、任务委托及短期凭据、领取窗口验真、凭证代次与撤权、目录投递检查点 | 申请领取窗口与执行读回凭据、委托签发/兑换，不读身份库 | `identity` 现行明确；`directory-delivery` 送审 Q3 |
| `dashu-metering` + Higress／`model-gateway-adapter` | `metering`（`meter`）、`task-tariff`（`task_tariff`）、`execution-bounds`（`execution_caps`）、`gateway-dispatch`（`gateway_dispatch`） | 硬额度、真实归因、预占与结算账本、费率版本、网关 `OPEN`／派遣意图／首次物理发送权与回执 | 宿主代理逐次带网关令牌，出站前只在 journal 保留调用关联，不记计量账本 | `task-tariff` 送审 Q1；网关扩展 2 库送审 Q3，不计 12 部署单元 |
| `dashu-resource`／`dashu-workflow-definition` | `resource-catalog`（`cp_catalog`）、`resource-release`（`cp_delivery`）、`workflow-definition`（`workflow_definition`） | 资源登记与封存治理版本、发布操作与目标回执、设计态定义与锁版 | 按精确 Ref 取获准资源、平台指令与锁版计划，不存资产原文或定义副本 | 现行明确；`cp_` 仅历史术语 |
| `dashu-workflow-engine` | `workflow-execution`（`workflow_execution`）、`workflow-checkpoints`（`workflow_checkpoint_objects`） | 运行态执行、检查点与恢复位置 | 不镜像引擎内部状态，混合流程经任务中心子任务权威查询 | 现行明确 |
| 统一成果 `dashu-artifact-service` | 自有权威（不在 13 库归属表内） | 成果版本、封存受理、分段证明、接纳与保护 | 按原调用／原段提交、取得非空确切版本 Ref 后才报告成功 | 按成果域权威契约 |
| 部署运行管理方／Sandbox Runtime | 自有部署权威（不在 13 库归属表内） | `PREPARE` 创建资格、`EXECUTE` 实际应用、不可变 UID、不可逆 `CLOSE`、停止与容量证据 | 只读取门禁事实，不把受理回执或 journal 当生效证明 | 按部署方契约 |
| 统一权限／审批／审计／知识／研发协作 | 企业权威或经评审的自建缺口 | 角色与委托策略、审批请求与决议、审计意图与结果、知识引用、项目规格与 Git 事实 | 在线核验、按需取证、按受控步骤提交候选，不复制外部事实 | 优先复用企业能力，缺口另评 |

**取舍／备选：** 备选「把 13 个逻辑库合并为 12 个服务库」违反 §11「每域独立库及访问身份」并改变已验证空库基线与授权矩阵，故不选（同 [DSL D1](<../2026-12-28-database-service-layout/design.md#d1-唯一权威与逻辑库--服务>)）；备选「按本轮提示词重画一张新的归属表」会与 `SERVICES` 双重维护且无门禁效力，故只引用、不复制为第二权威；备选「因 Worker 有内部执行状态就给它单列一个逻辑库」误读总体 §11「Harness 各自拥有内部执行状态」，该状态由 §3.4 的每实例 journal 承载而非业务库，故不选。

### D5 目录与 SQL 命名契约两类路径的分工

提示词要求的**代码目录评审稿**采用 `<模块>/database/<库名>/<库名>.sql`：一库一目录，目录名与 SQL 文件名同为库名，先例为 `dashu-identity/database/identity_auth/identity_auth.sql`（[identity-db ID-10](<../2026-12-28-identity-db/proposal.md>)）。**正式空库初始化入口**仍是[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 的 `database/<工程标识>/<逻辑库>/schema.sql`，由 DBA 用 `psql -X --single-transaction -v ON_ERROR_STOP=1` 执行，配 `grants/` 白名单授权、`check_layout.py` 登记与 `check_refs`／`check_link`／`check_column_notes`／`extra` 门禁。评审稿只作设计侧 DDL 自洽证据，不冒充初始化入口、不参与通配执行、不进入 Worker 目录；同一逻辑库的结构结论须一致，冲突以规范与统一入口为准并登记差异。三类目录语义（正式基线／单库 `<逻辑库>/candidate/` 评审索引／根级 `_review/`）不变。**取舍／备选：** 备选「让代码目录 SQL 直接成为初始化入口」会绕过 `SERVICES` 归属登记、`grants/` 与空库复验门禁，违反规范 §1 与 §5，故不选；备选「为 Worker 也生成一份空 `<库名>.sql` 占位或把 journal 目录改名成 `database/<库名>/`」制造零业务库例外并诱导后续加表，故不选。

### D6 字段级中文注释契约

按提示词第 3 条与[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1，凡有逻辑库的模块，其每个字段正上方紧贴一行中文 `--` 注释，格式为「含义和用途；取值：范围、单位、是否可空等」；有枚举、格式、上下限、默认值或条件必填时写出影响使用的规则，未由 DDL 限定的值说明由哪类业务契约校验，不把约定写成数据库约束；既有 `COMMENT ON COLUMN` 保留但不能替代行上注释。覆盖 13 份基线及新候选字段，由 `check_column_notes` 逐字段校验并列入 `HWDB-G1` 销项证据；Worker 无逻辑库，因此没有字段级基线，不在本文维护手写字段清单或 journal 快照字典。**取舍／备选：** 备选「为满足提示词逐字段注释要求，给 Worker 造空表或对 journal 快照套 `check_column_notes`」与 D2 零业务库冲突且把本地恢复记录升格为库表契约，故不选。

### D7 事务、幂等与事件归属

按总体 §11 工程门禁、[Worker API 正式版 V1.0](<../../../../03-接口协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>) 与[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §4：幂等键域为「租户＋原环境＋可信调用者＋操作＋目标」，权威域保存规范化请求摘要与稳定回执；重放重新鉴权，同键同参同结果、同键异参冲突（如已登记 `409002`）、提交未知先按原键查证，保留窗口至少覆盖公布的最长重试窗口；领取窗口确空才换新键，超窗、换证或身份连续性未知不做写式重放，历史回执不替代当前授权。事务发件箱只由确有可靠投递需求的事实所有者域与业务状态同事务写入，消费端按 `source + event_id` 去重，不承诺全局顺序；跨域只以稳定操作 ID、来源校验、一次性审批消费与对账衔接。域内小事务、固定加锁顺序、禁止持锁调用网络；即时权限与写后确认不从滞后副本读。Worker 不持有任何下游 DSN 或凭据，与权威域无同事务关系，因此无本地数据库事务边界；journal 与权威库不构成事务发件箱。**取舍／备选：** 备选「用 Worker 全局幂等表统一各域回执」违反 [API §5](<../../../../03-接口协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>) 与零业务库，并让 Worker 成为跨域写中心，故不选；备选「在 Worker 建中央业务账本做跨域补偿」被总体 §11 明确排除，故不选。

### D8 精简、敏感数据、保留与恢复

库表按「一个不变量／一个生命周期一张表」精简，不因接口数、单向帧类型或候选迁移扩表；候选默认关闭并登记状态，后续加表按规范 §5「上线后的结构变更」另评。凭据、原始令牌、渲染后的指令、制品或工具正文、完整提示词、内部推理与敏感全文不得进入结构化库表、日志、审计、用量数据或恢复记录；生产与非生产的库、账号、网络授权及凭据隔离，运行角色最小权限、迁移与运行角色分离。各权威库自行定义 RPO/RTO，演练备份、PITR 与密钥访问；恢复后核查约束、账本、未决预占、回执、事件水位与撤权/删除记录，无法证明撤权事实未丢失时冻结敏感准入并对账。[Worker API §4](<../../../../03-接口协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>) 的 20 秒出口保护与 40 秒停止交付预留、首期时间档及总体 §2 的留存提案仍是「期限候选／建议开发基线，待实测与下游 SLA 确认」，本设计不冻结任何时长。**取舍／备选：** 备选「把期限候选写成冻结基线以便一次评审」会把待实测项伪装成放行结论，故不选。

## 不建表清单与候选状态

| 候选/提议 | 依据 | 裁决 |
|---|---|---|
| Worker 业务库、编排状态域、全局幂等表、全局事件收件箱/发件箱 | 总体 §11、[Worker 方案 §1/§3.4](<../../../../01-技术方案/Harness Worker 技术方案-正式版-V1.0.md>)、[API §5](<../../../../03-接口协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>) | 明确禁止 |
| 任务/租约/纪元/回执镜像、锁版配置副本、权限或资源只读投影、第二身份源 | 总体 §11「来源不可用则明确显示不可用/过期，不以本地冗余副本冒充真相」、[HW-04](<../2026-12-27-harness-worker-api/specs/harness-worker-background-contract/spec.md>) 成果与终态分权 | 明确禁止 |
| 计量账本、网关派遣/发送权、成果版本与保护证明、部署门禁与容量证据镜像 | [Worker 方案 §3.4](<../../../../01-技术方案/Harness Worker 技术方案-正式版-V1.0.md>)「不重复建设账本」、总体 §5.2.1 网关物理发送边界 | 明确禁止，仍归各权威域 |
| 执行描述/单向帧日志表、逐接口命令表、限流计数表、监控业务表 | 规范 §1「表数不是架构目标」、[Worker 方案 §3.3/§3.5](<../../../../01-技术方案/Harness Worker 技术方案-正式版-V1.0.md>) 有界脱敏输出与「不为监控新增 Worker 业务监听端口」 | 不进基线 |
| 把每实例 journal 登记为逻辑库、共享 journal 或按库名生成空 `<库名>.sql` 占位 | [Worker 方案 §3.5](<../../../../01-技术方案/Harness Worker 技术方案-正式版-V1.0.md>)、[两类路径分工](<#d5-目录与-sql-命名契约两类路径的分工>) | 明确禁止，journal 保持本地恢复关联 |
| `cp_catalog`／`cp_delivery` 改名、13 库合并、候选库转正 | [两级布局裁决](<../2026-12-28-database-service-layout/design.md>)、[目录治理](<../2026-12-28-database-directory-governance/design.md>) | 不在本变更内，送审项保持 `GATE_PENDING` |

## 方案问题与协议问题登记

| 类别 | 问题 | 承接责任域与默认阻断 |
|---|---|---|
| 方案冲突 | 提示词要求「各模块库表置于代码 `database` 目录」，而总体 §11／[Worker 方案 §1/§3.4](<../../../../01-技术方案/Harness Worker 技术方案-正式版-V1.0.md>) 规定 Worker 零业务库 | Worker + 数据库负责人；按 D2 拒绝为 Worker 生成 SQL，目录契约仅适用于有逻辑库的模块（本变更只登记，不改正式文档） |
| 目录口径冲突 | 代码目录 `<库名>.sql` 评审稿 vs 规范 §1 统一入口 `schema.sql`，以及 `check_layout.py` 未登记新 SQL 的 `extra` 门禁 | 数据库负责人；按 D5 分工，评审稿不进统一入口、不参与 `psql` 执行，冲突未签认前不启用 |
| 归属冲突 | `task-tariff`、`directory-delivery`、网关扩展 4 库为送审口径，`Q1`–`Q8` 待决 | 各服务责任人；不冒称签认、不改 12 部署单元与 13 库计数 |
| 协议冲突 | `P0_BG_TARGET_V1` 与 `BG-J01`–`BG-J05` 为文档候选，20 秒出口保护／40 秒停止交付预留与下游 SLA 未实测 | Worker + 任务中心 + 网关/计量；不把期限候选写成冻结基线，不新增 Worker 持久化 |
| 证据状态冲突 | 本地 journal 快照、旧协调实现、探针夹具与候选迁移仍可能被当作 DDL 或库表清单来源 | Worker 责任人；按 D1/D3 只作静态佐证，不以历史证据反推库表 |
| 取证冲突 | Sandbox Runtime 门禁与任务中心独立取证不接受 Worker journal 或受理回执作为生效证明 | 部署运行管理方 + 任务中心；journal 只作 Worker 侧查证关联，不冒充权威证据 |

## Risks / Trade-offs

- [提示词目录要求被误读成「给 Worker 建库」] → D2 明确零业务库与不建表清单，D5 限定目录契约适用对象；Worker 工程无 `database/` 与同名 SQL。
- [每实例 journal 被当作业务库或权威账本] → D3 明确其唯一用途、独占性与排除项，D7 把幂等/事件责任归还权威域。
- [代码目录评审稿绕过统一入口与角色授权] → D5 保持 `schema.sql` 为唯一初始化入口，`grants/` 与 `check_layout.py` 门禁不变，评审稿标注「评审稿、非冻结」。
- [归属映射以送审口径冒充签认] → D4 逐行保留状态列，引用 `SERVICES`／`REVIEW_ZONES` 单一权威，不新增库或服务。
- [零业务库被当作「不需要恢复与对账」] → D3／D8 把出站前调用关联、未知结果原键查证与恢复演练责任分别落到 Worker 与各权威库。
- [跨库 JOIN、共享写账号或分布式事务从执行需求回流] → 总体 §11 工程门禁与规范 §3 组合作用域、独立库/角色约束；架构依赖测试持续阻断。
- [doc-only 静态核对被当成放行] → `HWDB-G1`–`HWDB-G5` 与 `P0-BG`／`REL-05`／`BG-S*` 状态不变，严格校验只证明材料完整。

## Migration Plan

本变更为设计侧裁决，无结构迁移。后续阶段顺序（均未执行）：

1. **设计冻结（HWDB-G1）**：Worker、数据库负责人与各领域责任人签认零业务库结论、journal 边界、归属映射与目录/注释契约；复核 `check_layout.py` 计数与 `check_column_notes` 覆盖。
2. **领域空库初始化（HWDB-G2）**：由 DBA 按规范 §5 为各逻辑库创建独立空库和所有者，收回 `PUBLIC` 连接权限，用 `psql -X --single-transaction -v ON_ERROR_STOP=1` 执行 `database/<工程标识>/<逻辑库>/schema.sql`，再按 `grants/` 白名单显式授权；Worker 不在此步获得任何库、角色或 DSN。
3. **契约与适配器冻结（HWDB-G3）**：Worker 仅以调用方定义的小粒度 interface 与真实适配器接入权威 API；`P0_BG_TARGET_V1` 逐环境登记、双后端复验、原键恢复窗口与错误码由权威域公布并验证，journal 快照结构与权威回执分开冻结。
4. **同条件复测与门禁（HWDB-G4）**：按[本地部署手册](<../../../../deployment/本地部署手册.md>)与[04 代码组织与分层规范 §3.1](<../../../../02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) 的联调口径做空库、约束反例、跨租户拒绝、幂等重放、撤权与恢复复核；`P0-BG` 先验、`P0-LOCAL` 独立验，不以 Mock 或组件测试替代目标验收。
5. **回退与放行（HWDB-G5）**：回退优先撤回应用流量或兼容读写，必要时向前修复；保留 journal 和原围栏、不清空现场重跑。放行由有权发布人按《大树全产品测试验收清单》适用 Case 与上线门禁给出。

## 校验与工具边界

按[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2，在 `dashu-document/` 下执行 `openspec validate dashu-harness-worker-db --strict` 与 `openspec status --change dashu-harness-worker-db`（必要时 `openspec instructions <artifact> --change dashu-harness-worker-db --json`）；`python3 database/check_layout.py` 只用于确认本轮未改动数据库布局，不以手工目录或口头确认代替校验。严格校验只证明材料完整，不等于设计冻结、责任域联签、契约冻结、真实联验或生产放行。

## Open Questions

| 编号 | 待决项 | 承接责任域 | 默认阻断 |
|---|---|---|---|
| Q1 | 代码目录 `<库名>.sql` 评审稿是否纳入 `check_layout.py` 登记或被 `extra` 视为未登记 SQL | 数据库负责人 | 未裁决前评审稿不并入统一入口、不执行门禁豁免 |
| Q2 | Worker journal 快照版本与权威回执的兼容性窗口、最低保留时长 | Worker + 任务中心 | 未冻结前不新增持久化职责、不把期限候选写成基线 |
| Q3 | 送审归属 `task-tariff`、`directory-delivery` 与网关扩展 4 库的签认顺序 | 各服务责任人 | 保持 `GATE_PENDING`，不改 13 库计数与 12 部署单元 |
| Q4 | `P0_BG_TARGET_V1` 逐环境登记、双后端复验与 20/40 秒实测的联签入口 | Worker + 任务中心 + 网关/计量 | 候选默认关闭，不启用后台目标档 |
| Q5 | 确无复用持久执行能力时的「最小编排状态域」是否可能落到 Worker | Worker + 任务中心 | 未评审前不建表，不把编排状态放执行器 |
| Q6 | 企业集成延期库与 `_review/` 候选是否随本轮目录契约补评审稿 | 企业集成 + 数据库负责人 | 不启用、不回填、不改候选状态 |
| Q7 | 部署运行管理方与统一成果服务的自有权威库是否需额外归属登记 | 部署方 + 成果域 + 数据库负责人 | 不新增工程标识或逻辑库计数，按各自契约另评 |

**移交 ≠ 解除 ≠ 启用。** `DG-G1`–`DG-G5`、`CG-G1`–`CG-G5`、`ID-G1`、`CPDB-G1`–`CPDB-G5`、`Q1`–`Q8`、`P0-BG`／`REL-05`／`BG-S*`、12 部署单元、13 个逻辑库、Worker API 正式版 V1.0 与控制面公开 V1.0.10 状态不因本变更改变。

## 阶段边界与门禁移交

| 门禁 | 内容 | 销项证据 | 状态 |
|---|---|---|---|
| `HWDB-G1` | 设计冻结、零业务库结论、journal 边界、归属映射与目录/注释契约签认 | 责任域联签、四制品严格校验、`check_layout.py` 计数与注释覆盖 | `GATE_PENDING` |
| `HWDB-G2` | 各领域独立空库初始化与最小权限授权，Worker 无库/角色/DSN | DBA 执行记录、`grants/`、CI 空库与角色隔离验证 | `GATE_PENDING` |
| `HWDB-G3` | 契约、适配器、原键恢复窗口与事件信封冻结 | 权威域公布值、逐环境登记与双后端复验证据 | `GATE_PENDING` |
| `HWDB-G4` | 空库同条件复测、约束反例、幂等重放与撤权恢复 | 复测日志、`P0-BG`／`P0-LOCAL` 独立证据 | `GATE_PENDING` |
| `HWDB-G5` | 真实联验与上线放行 | 有权发布人按适用验收 Case 与上线门禁给出 | `GATE_PENDING` |

## 后续真实联验计划（未执行）

1. 静态核对 Worker 工程无 `database/`、无 PostgreSQL 驱动/Repository/DSN 配置，journal 每 `run_key` 独占且不共享；架构依赖测试与 `go vet`/`race`/`build` 通过。
2. 对 13 份空库基线复核独立库、所有者、运行角色与 `check_refs` 单库 `allowed`、`check_link`、`check_column_notes`、`extra` 门禁；注入跨库引用、断链、多余 SQL 与缺注释字段断言拒绝。
3. 以隔离空库执行 `psql -X --single-transaction -v ON_ERROR_STOP=1`，并注入跨租户拒绝、重复写、同键异参、并发唯一键与撤权恢复反例；不得用候选、历史、测试或授权 SQL 通配执行。
4. 按 [04 代码组织与分层规范 §3.1](<../../../../02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) 完成自动数据注册、前置流程补齐、实际业务调用、断言、复测和收尾；覆盖[Worker 方案 §5](<../../../../01-技术方案/Harness Worker 技术方案-正式版-V1.0.md>) 的领取→`STARTED`→独立续租→实际就绪→模型调用准入及结算→安全停止→持久化成果→任务中心终态，以及领取、输出、停止、成果回执丢失与 Worker 重启的 journal 原键查证；流程或验收口径调整先更新规格再改代码。
5. 恢复演练后核查账本、未决预占、回执、事件水位与撤权事实，再按上线门禁放行；上述证据均不在本变更内产生。

## 实施核验记录（2026-12-29，doc-only 设计侧）

按 `/opsx:apply dashu-harness-worker-db` 执行 `tasks.md` 的 20 项静态核验，未编写业务代码、DDL 或迁移，未改动方案、协议、部署配置与既有 `database/` 布局。

| 任务组 | 核对证据 | 结果 |
|---|---|---|
| 1.1–1.3 | [总体方案 V3.5](<../../../../01-技术方案/大树总体技术方案-正式版-V3.5.md>) §11.1 域名表 12 行核心部署单元（含 `harness-worker.prod.ai.example.com` 注「仅消费队列时不开放监听端口」）、§11 数据所有权强制表；[两级布局归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) 13 行、7 个工程标识且 Worker 不在其中；[Worker 方案](<../../../../01-技术方案/Harness Worker 技术方案-正式版-V1.0.md>) §1（`50`）、§3.4（`249`）、§3.5（`274`）、§5（`303`）；[Worker API 正式版 V1.0](<../../../../03-接口协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>) §1 `Idempotency-Key`（`36`）、§4 领取恢复（`1372`）、门禁取证（`1228`）、`409002`（`419`）、§5（`1731`）；[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1（`11`/`12`/`14`）、§4（`37`）、§5（`41`/`42`/`44`）、§6（`48`）、[领域驱动规范 §5](<../../../../02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)（`92`–`98`）、[OpenSpec 约束 §2](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)（`14`/`16`）、[`HW-01`–`HW-06`](<../2026-12-27-harness-worker-api/specs/harness-worker-background-contract/spec.md>)；[归档索引](<../../../../归档索引.md>) §46–§49 与[接口评审状态清单](<../../../../03-接口协议/04-索引与台账/接口评审状态清单.md>) `20`–`21` 的候选与门禁状态 | 零业务库、统一入口、设计分工、字段行上注释、原键幂等作用域、发件箱归属与依赖错误语义逐条一致；`P0_BG_TARGET_V1`／`BG-J01`–`BG-J05` 仍为文档候选，不以代码反推规范 |
| 1.4 | `dashu-harness-worker/` 无 `database/` 目录与任何 `*.sql`；`go.mod` 仅 `module harness-worker` 与 `go 1.24.0`，无外部依赖；Go 源码无 `database/sql`／`postgres`／`pgx`／`DSN`／`CREATE TABLE` 命中；`internal/worker/journal.go` 只用 `encoding/json`／`os`／`filepath`／`syscall` 等标准库以 `worker.lock` 与 `state.json` 维护本地快照（`151`–`168`），`ReconciliationAnchor` 注释明确「只读对账坐标，不代表仍有执行授权」「不包含任务输入或凭据」（`44`/`71`）；`GOTOOLCHAIN=local go test ./... -count=1` → `ok harness-worker/cmd/harness-worker`、`ok harness-worker/internal/worker` | 架构红线与每 `run_key` 独占 journal 的本地恢复定位保持，未改代码或配置 |
| 2.1–2.4 | [D2](<#d2-worker-零业务库裁决与不建表清单>)/[D3](<#d3-独占-journal-与权威库分工>)/[D4](<#d4-库归属与持久化责任映射>) 与[不建表清单](<#不建表清单与候选状态>) 6 行裁决；逐行比对归档[归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) 的 13 个逻辑库名与 13 个 Schema 名，全部一致，7 个工程标识一致；`task-tariff`（送审 Q1）、`directory-delivery`（送审 Q3）、网关扩展 2 库（送审 Q3，不计 12 部署单元）状态保留；D4 另列统一成果、部署运行管理方与企业权威行，均标注「不在 13 库归属表内」 | 零业务库、journal 四类恢复关联与六类排除项可判定，Worker 不在归属表内，跨域只保留稳定引用，未新增服务或逻辑库 |
| 3.1–3.4 | [D5](<#d5-目录与-sql-命名契约两类路径的分工>)/[D6](<#d6-字段级中文注释契约>)；[三类目录语义](<../2026-12-28-database-directory-governance/design.md#d1-三类目录语义与状态显式化>)（`30`–`32`）与[已归档的控制面 D4/D5](<../2026-12-29-dashu-control-plane-db/design.md#d4-目录与-sql-命名契约两类路径的分工>)；先例 `dashu-identity/database/identity_auth/identity_auth.sql` 目录名与文件名一致，含 16 张表、208 条中文「取值」行上注释，全工作区仅此一份代码目录 `database/<库名>/<库名>.sql` 评审稿；[方案问题与协议问题登记](<#方案问题与协议问题登记>) 6 行冲突含目录口径与 `extra` 未登记 SQL 风险 | 两类路径分工可判定，未静默改写规范或门禁脚本，未为 Worker 创建目录/SQL/空占位/DSN |
| 4.1–4.4 | [D7](<#d7-事务幂等与事件归属>)/[D8](<#d8-精简敏感数据保留与恢复>)；增量规格 8 项 `HWDB-01`–`HWDB-08`、18 个场景且每个场景含 WHEN/GIVEN 与 THEN；[Open Questions](<#open-questions>) Q1–Q7 均有承接责任域与默认阻断；[Worker API §4](<../../../../03-接口协议/02-服务 API 分册/大树 Harness Worker API 接口详细设计-正式版-V1.0.md>) 20 秒出口保护／40 秒停止交付预留（`1433`/`1434`/`1453`/`1454`/`1702`）与总体 §2 留存提案仍标「期限候选／待实测／建议基线」 | 事务、幂等、事件与恢复责任归权威域，Worker 无本地数据库事务边界，未把待决项写成冻结基线 |
| 5.1–5.2 | [Migration Plan](<#migration-plan>) 5 段、[阶段边界与门禁移交](<#阶段边界与门禁移交>) 5 行 `HWDB-G1`–`HWDB-G5` 均 `GATE_PENDING`、[后续真实联验计划（未执行）](<#后续真实联验计划未执行>) 5 步；[04 代码组织与分层规范](<../../../../02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) §3.1 六步口径一致 | 计划与门禁只登记，未执行真实联验、未勾选 `P0-*`/`REL-*`／`BG-S*` Case |
| 5.3–5.4 | `openspec validate dashu-harness-worker-db --strict` → `Change 'dashu-harness-worker-db' is valid`；`openspec status --change dashu-harness-worker-db` → `4/4 artifacts complete`；四制品 125 个相对链接与文档锚点全部可解析；`HWDB-01`–`HWDB-08` 在提案、规格、设计、任务中一致；`git status` 显示本轮只新增本变更目录下四制品（`prompt.md` 为既有暂存项），`openspec/specs/` 仍只有 2 份既有规格 | 只证明材料完整与交付边界 |

**工具边界与被阻断命令**：`dashu-ai-services/database/check_layout.py` 与统一入口 `schema.sql` 不在当前工作区，本轮未执行，相关门禁不解除。`GOTOOLCHAIN=go1.24.0 go test ./... -count=1` 因工具链解压需写入工作区外 `/Users/zouqifeng/Documents/go/pkg/mod/golang.org/toolchain@...` 被安全沙箱阻断（`operation not permitted`），改用已安装 `go1.27.5` 并以 `GOTOOLCHAIN=local` 执行同名测试通过；该结果只作设计侧静态证据，不是项目锁定工具链下的同条件复测。并行会话期间 [控制面变更](<../2026-12-29-dashu-control-plane-db/design.md>) 已按 doc-only 归档，本变更中相关引用已改指归档路径；`deployment/` 等目录的既有改动与 `dashu-workflow-definition-db` 的新材料均非本轮产出。以上静态核验不等于责任域联签、结构冻结、契约冻结、空库同条件复测、真实联验或生产放行，`HWDB-G1`–`HWDB-G5` 与 `P0-BG`／`REL-05`／`BG-S*` 状态不变。

## 归档记录（2026-12-29）

按[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)以 `openspec archive dashu-harness-worker-db --skip-specs -y` 归档为 doc-only 变更 `2026-12-29-dashu-harness-worker-db`；归档输出 `Task status: ✓ Complete`、`Skipping spec updates (--skip-specs flag provided)`，另有一项非阻断提示（`proposal.md` 的 Why 超过 1000 字符），与[已归档的控制面库表设计](<../2026-12-29-dashu-control-plane-db/design.md#归档记录2026-12-29>)同类。归档前 `openspec validate dashu-harness-worker-db --strict` 通过、4/4 制品齐全、20/20 任务完成（`openspec instructions apply` 为 `all_done`）、154 条相对链接与 47 个锚点全部可解析；`openspec/specs/` 仍只有 `control-panel-api-contract` 与 `workflow-definition-api`。

归档后已把本变更四件套的相对链接按 `openspec/changes/archive/2026-12-29-dashu-harness-worker-db/` 层级迁移（根级文档 3 级上引改 4 级、归档相邻变更改同级引用、主规格 2 级上引改 3 级、增量规格 5 级上引改 6 级），复核 154 条链接与 47 个锚点全部可解析，同时在[归档索引](<../../../../归档索引.md>)登记本轮 Worker 库表设计裁决。

**归档 ≠ 解除 ≠ 启用。** 增量规格未合并进 `openspec/specs/`；[零业务库裁决](<#d2-worker-零业务库裁决与不建表清单>)、[独占 journal 与权威库分工](<#d3-独占-journal-与权威库分工>)、[13 库／7 工程标识归属映射](<#d4-库归属与持久化责任映射>)、[目录与 SQL 命名契约](<#d5-目录与-sql-命名契约两类路径的分工>)、[字段注释契约](<#d6-字段级中文注释契约>)、[不建表清单](<#不建表清单与候选状态>)、[六类冲突登记](<#方案问题与协议问题登记>)、[Q1–Q7 待决项](<#open-questions>)、[HWDB-G1–HWDB-G5](<#阶段边界与门禁移交>)五行 `GATE_PENDING`、[实施核验记录](<#实施核验记录2026-12-29doc-only-设计侧>)与[后续真实联验计划（未执行）](<#后续真实联验计划未执行>)全部保留。Worker 工程无 `database/`、无 `*.sql`、无数据库驱动/DSN，每 `run_key` 独占 journal 保持本地恢复关联定位；13 个逻辑库目录、`check_layout.py`、`grants/`、部署配置、方案/台账现行口径、Worker API 正式版 V1.0、控制面公开 V1.0.10、12 部署单元与 `P0-BG`／`REL-05`／`BG-S*` 状态均未改动；`DG-G1`–`DG-G5`、`CG-G1`–`CG-G5`、`ID-G1`、`CPDB-G1`–`CPDB-G5` 不变，未勾选任何验收 Case，不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行。
