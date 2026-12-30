# Design

## Context

动机见 [proposal.md](proposal.md#why)。权威基准依次为[总体方案 V3.5](<../../../../01-技术方案/大树总体技术方案-正式版-V3.5.md>) §11「数据所有权及库表设计规范（强制）」、[工作流定义服务技术方案 V1.0](<../../../../01-技术方案/大树工作流定义服务技术方案-正式版-V1.0.md>) §1/§2/§3/§4/§5、[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7、归档的[两级布局裁决](<../2026-12-28-database-service-layout/design.md>)；[Definition API 正式版 V1.0](<../../../../03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>)只用于稳定标识、强 ETag、幂等键域、门禁坐标与回执语义对齐，[归档索引](<../../../../归档索引.md>)和[接口评审状态清单](<../../../../03-接口协议/04-索引与台账/接口评审状态清单.md>)用于门禁状态口径。

关键现状：方案 §3/§5 要求组件目录库与设计态定义库两库各自空库基线与最小授权，[13 库归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)只登记 `workflow-definition` 一库；`cmd/workflow-definition-migrate`、`internal/infrastructure/postgres.go` 与候选 `design_space.sql` 只作现状，不作 DDL 证据。[D1–D6 待联签契约](<../2026-12-28-workflow-definition-api-joint-contracts/design.md>)与 `DG/CG/ID/CPDB-*` 门禁仍待决。

## Goals / Non-Goals

**Goals:** 给出两库归属与送审冲突、5 组 11 张目标表（首版 10、候选 1）、目录与逐字段中文注释契约、事务／幂等／生命周期门禁口径，以及两库统一 SQL 文件的可判定证据。

**Non-Goals:** 不写业务代码或迁移脚本、不执行正式空库初始化／回填／角色重授；不新建评审目录、索引或第二套 `schema.sql` 基线；不改 `grants/`／`check_layout.py`／`SERVICES` 登记与部署配置；不改正式方案与接口契约；不签认归属、不冻结结构、不启用候选、不宣称真实联验或放行；增量规格不并入 `openspec/specs/`。本轮两份 SQL 属设计交付，只在隔离临时空库复核自洽。

## Decisions

### D1 单一权威与设计分层：方案定归属，SQL 定字段

只写库归属、核心关系、业务约束、事务边界与注释契约；字段类型、默认值、索引、约束名、注释正文由各库 SQL 与评审字典维护，不出现 `CREATE TABLE` 或第二份字段字典。**取舍／备选：** 按 `postgres.go`／`workflow-definition-migrate`／候选 SQL 反推库表违反[提示词](prompt.md)与规范 §1 设计分工；在设计里写逐字段字典会与 SQL 双重维护，故都不选。

### D2 两库归属裁决与送审冲突

`dashu-workflow-definition` 拥有组件目录库 `workflow-component-catalog`（Schema `workflow_component_catalog`，核心表 `component_definition`）与设计态定义库 `workflow-definition`（Schema `workflow_definition`）；前者闭合目录登记、修订与当前指针，后者闭合空间／成员、定义归属、唯一草稿、不可变版本、操作与准入事实、发布意图及生命周期门禁。两库各自独立数据库、所有者、连接、运行角色与本地事务，禁止跨库外键、JOIN、共享写账号与分布式事务，外部调用在事务外。

**归属冲突：** 13 库归属映射只登记 `workflow-definition`（依据 `LOCAL_CANDIDATES["workflow-definition/design_space.sql"]`），没有 `workflow-component-catalog`。按「逻辑库 ≠ 服务」「不新增逻辑库」边界**只登记送审口径**：不写成第 14 个已登记库、不改 `SERVICES`／`check_layout.py` 计数、不改 12 部署单元，也不为规避冲突把组件声明并入定义库；`WDDB-Q1`／`WDDB-G1` 签认后才讨论归属登记落地。本轮两份 SQL 是设计侧结构表达，不构成建库、登记或签认。**取舍／备选：** 直接加进 `SERVICES` 越过 `DG-G1` 联签；合并两库违反方案 §3 与总体 §11；交给引擎／控制面代管违反方案 §1，故都不选。

### D3 精简表清单：5 组 11 张目标表

按「一个不变量／一个生命周期一张表」收敛方案 §2/§3/§4 与协议 §1.1/§2B 的必须保存事实为 5 组 11 张目标表（首版 10、候选默认关闭 1）。审计意图不另立表，与状态、请求摘要、回执同事务写入 `workflow_operations` 的脱敏意图列，审计结果仍归审计域；候选 `component_seal_block` 对应方案 §3「后续开放门槛」的持久阻断新封存。**取舍／备选：** 按 32 项接口或节点拆表违反方案 §3 与规范 §1；把空间／草稿／版本／操作／门禁塞进通用状态表或 `jsonb` 违反规范 §2 并破坏组合外键与门禁串行读，故都不选。

### D4 所有环境统一一套 SQL

两库各一份 `dashu-workflow-definition/database/<库名>/<库名>.sql`：一库一目录，目录名与 SQL 文件名同为库名（按身份先例 `identity_auth.sql` 采用 Schema 名形态）。**不管什么环境都统一这一套 SQL**：开发／测试／生产等目标空库都执行同一份文件，不按环境复制、派生或改写 DDL，不设 `candidate/`／`_review/`／评审索引，也不另写 `database/dashu-workflow-definition/<逻辑库>/schema.sql` 第二套基线；环境差异只在连接、账号、凭据与 `grants/` 授权配置。由 DBA 用 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f <库名>/<库名>.sql` 在目标空库单事务执行，`check_column_notes` 逐字段注释门禁口径不变，`grants/`／`check_layout.py`／`SERVICES` 不改；规范 §1 入口命名与归档目录裁决不在本变更内改写，与门禁脚本的对接由 `WDDB-Q2` 裁决。「非冻结」只表示签认状态（`WDDB-G1` 仍 `GATE_PENDING`），不代表另有一套正式 SQL。**取舍／备选：** 按环境维护多套基线或另设评审目录与索引会造成结构漂移，违反本轮「统一一套 SQL」口径；用 kebab-case 逻辑库目录名作文件名与身份先例不一致，正式名形态由 `WDDB-Q2` 裁决，故都不选。

### D5 字段级中文注释契约

每个字段正上方紧贴一行中文 `--` 注释「含义和用途；取值：范围、单位、是否可空等」；枚举、格式、上下限、默认值、条件必填与由哪类业务契约校验一并写出，不把约定写成数据库约束；`COMMENT ON TABLE` 保留但不替代行上注释。覆盖 10 张首版表，由 `check_column_notes` 逐字段校验并列入 `WDDB-G1` 销项证据；送审库不因归属待签认而豁免。**取舍／备选：** 在设计文档写字段字典违反规范 §1，不选。

### D6 作用域、业务唯一性与不可变版本

作用域由受信上下文的 `environment_ref`、`tenant_id` 与稳定对象标识构成，不接受请求体身份字段；同域同库父子关系默认用作用域组合外键，引用侧索引按查询与删除验证补足，域外只存稳定引用。组件声明 `(type, node_version)` 唯一且已发布执行契约不可覆盖或物理删除；个人空间按企业＋员工唯一原子初始化，成员每人一条且最后一位有效管理员受保护；一工作流恰一份草稿且草稿与空间各自修订独立；版本按 `version_id`／`version_no` 唯一、不可修改或删除，1.0 不补锁、不重算摘要，1.1 组件锁与节点归因按 `node_path` 一一对应、依赖去重最多 100 项；操作／幂等与两阶段门禁坐标各自唯一。可空锚点、软删除重用与 `NULL` 唯一语义按规范 §3 显式裁决，状态迁移用当前状态、修订或强 ETag 作写入条件。**取舍／备选：** 草稿与版本合为可更新行、目录修订与可用性一起存进组件声明，分别违反方案 §2 与 §2A.1，故不选。

### D7 事务、幂等、并发与生命周期门禁

遵循小事务、固定加锁顺序、禁止持锁调用网络、即时权限与写后确认不从滞后副本读；逐场景见[事务边界与并发裁决](design.md#事务边界与并发裁决)。幂等键域为「租户＋环境＋稳定业务调用者／原员工稳定主体＋操作＋键」，规范化请求摘要与稳定回执同事务写入，先鉴权、再核对原键、最后判当前强 ETag；同键同参返原回执、异参 `409002`、未知按原键查证、不换键补发。`OPEN`／`CLOSED` 各用独立稳定键、坐标不可改写、`CLOSED` 不可重开；成功、已确认拒绝、未知三分支分别结算。事务发件箱只由确有可靠投递需求的事实所有者域与业务状态同事务写入，跨域只以稳定操作 ID、原员工委托引用、一次性审批消费与对账衔接，不引入分布式提交。**取舍／备选：** 全局事务事件账本被总体 §11 排除，封存时持锁调用引擎批查违反规范 §4，故都不选。

### D8 精简、敏感数据、保留与恢复

不因 32 项接口或候选迁移扩表，后续加表按规范 §5「上线后的结构变更」另评。不存员工令牌、短期委托、凭据明文、审批／权限副本、组件源码的日志或错误回执副本、模型／工具正文与第二主数据源；发布委托恢复只存原员工主体引用、租户／环境与操作坐标等非凭据事实。生产与非生产库、账号、凭据隔离，运行角色最小权限、迁移与运行角色分离。协议 §1 幂等键「建议至少 7 天且覆盖最大重试窗口」与留存提案均标「建议／待签认」，不冻结时长或容量数值；各权威库自行定义 RPO/RTO 并演练备份与 PITR，恢复后核查封存版本与双摘要、未决在途、回执、门禁水位与撤权记录，不得改写封存版本、复活归档空间或重开已关闭门禁。**取舍／备选：** 把建议值写成冻结基线会把待签认项伪装成放行结论，不选。

## 库表清单（业务事实级，不是 DDL）

> 本节只登记「必须保存的事实」「业务唯一键与作用域」「并发约束与裁决」，不定义字段类型、默认值、索引名或约束实现；事实名以 `lower_snake_case` 表达，最终以两份 `<库名>/<库名>.sql` 及从 SQL 提取的评审字典为准（规范 §1/§2）。「基线状态」列：*首版*＝目标空库基线结构；*候选*＝设计登记但默认关闭。归属状态列于各组标题，送审不等于已登记。

### A · 组件目录（送审库 `workflow-component-catalog`／Schema `workflow_component_catalog`）

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `component_definition` | 一行一个组件版本：`type`＋`node_version`、`title`／`category`／`description`（独立列，去首尾空白后 1–500 字符、不计入执行摘要）、`behavior`（executor／effect／failure）、`ports`、配置／输入／输出 JSON Schema、`bindings`／`ui`／`rules`（结构化声明 `jsonb`，有版本与大小边界）、适用模式、`contract_digest`、目录可见状态与登记证据 | `(environment_ref, type, node_version)` 唯一；已发布执行契约不可更新或物理删除；类型／版本／用途说明以独立列为准，不在 `jsonb` 重复 | 登记即发布、候选不入正式目录；凭 `expected_registry_revision` 比较修订，版本占用或修订冲突 `409001`、不插半成功条目，同键重放返回原结果；下架只禁新选用与新封存，历史精确读取保留；目录修订、当前指针、环境状态不进入组件摘要 | 首版（库归属送审） |
| `component_registry_revision` | 目录单调修订、当前可发现版本的类型指针、登记／指针切换事件、操作者与原因、修订证据引用 | `(environment_ref, registry_revision)` 唯一；每类型至多一个当前已发布指针 | 目录记录变更与目录修订在本库同一事务内提交，修订漂移时游标 `400003` 并从第一页重读；维护身份可读当前修订，不取得员工可用性权限；不缓存授权或可用结论 | 首版（库归属送审） |

### B · 空间与归属（`workflow-definition`／Schema `workflow_definition`）

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `workflow_spaces` | `space_id`、`kind`（PERSONAL／SHARED）、`status`（ACTIVE／ARCHIVED）、名称与说明、企业／租户／环境作用域、空间修订与强 ETag 绑定事实、归档理由与证据引用 | `(environment_ref, tenant_id, space_id)`；个人空间按 `(environment_ref, tenant_id, employee_ref)` 唯一原子初始化 | 首次进入由 BFF 内部调用 `ensurePersonalWorkflowSpace`，普通 GET 不初始化；所有成员变更、改名、改说明与归档推进空间修订并按强 ETag 条件写；归档后禁止新建、迁入与成员变更、不级联删除或停用、不开放自助恢复；空间角色不授予资源／调试／发布权 | 首版 |
| `workflow_space_members` | 空间成员关系：`space_id`、`member_ref`、`role`（ADMIN／EDITOR／RUNNER）、成员状态与关系证据 | `(environment_ref, tenant_id, space_id, member_ref)` 唯一，每人一条 | 只接纳同企业有效员工、禁止自报租户；重复关系 `409001`；禁止降级或移除最后一位有效管理员、成员退出须先交接；退出成功后的重放仅在仍获回执访问权时返回原回执；成员变化不自动取消已受理任务 | 首版 |

### C · 定义身份与唯一草稿

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `workflow_definitions` | `workflow_id`、`space_id` 归属、`owner_ref`、名称、状态（ACTIVE／ARCHIVED）、工作流自身修订、生命周期纪元与在途事实、创建／更新时点 | `(environment_ref, tenant_id, workflow_id)`；归属变更按原 ID 不复制应用 | 迁入只更新归属并推进修订、不放开历史内容、不转移凭据；跨边界对象不可见 `404001`；归档不承担撤销、取消、回滚或物理删除；空间修订不替代草稿修订 | 首版 |
| `workflow_drafts` | 一工作流唯一可变草稿：`workflow_id`、草稿 `revision`、规范 `dsl`、仅设计态 `layout`、`draft_digest`、强 ETag 绑定事实、保存／编辑事实 | `(environment_ref, tenant_id, workflow_id)` 一行；强标签绑定服务端确定的资源类型、对象 ID 与当前修订 | 影响 DSL／布局／草稿元数据的写均推进修订；按当前草稿强 ETag 条件更新，新写入携带过期标签 `412001` 且保留本地编辑；未完成图可保存但不可封存；独立诊断只读、不生成版本或校验票据；迁入提交时复核修订仍匹配 | 首版 |

### D · 不可变封存版本

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `workflow_versions` | 一行一不可变封存版本：`version_id`、`version_no`、`source_revision`、`purpose`（DEBUG／RELEASE_CANDIDATE）、`dsl_schema_version`、验证并补齐默认值后的规范 DSL、可选 `layout`、`definition_digest`／`manifest_digest`、1.1 `dependency_manifest`／`component_locks`／`node_dependency_keys`／`engine_compatibility`、创建时点 | `(environment_ref, tenant_id, workflow_id, version_id)`；`(workflow_id, version_no)` 唯一 | 封存服务端独立完整校验后原子写版本与回执，失败不生成版本、不回退旧版；提交时复核草稿修订、强 ETag、摘要与目录事实；历史版只读、禁止修改或物理删除；1.0 不补锁、不重算摘要，1.1 组件锁与节点归因按 `node_path` 一一对应、依赖去重最多 100 项、布局不计入执行摘要；不拆节点业务库、不重复保存组件声明 | 首版 |

### E · 操作、回执、交接与生命周期门禁

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `workflow_operations` | 本域 `operation_id`、`kind`（CREATE／SAVE／SEAL／PUBLISH／ARCHIVE）、`state`（PENDING／CONFIRMED／REJECTED／RECONCILING）、关联 `workflow_id`／`version_id`、稳定业务调用者／原员工稳定主体、幂等键、服务端保护的规范化请求摘要、可重放稳定回执、脱敏审计意图与技术追踪引用、创建／更新时点 | 操作＋租户＋环境＋稳定业务调用者／原员工稳定主体＋键唯一；`operation_id` 唯一 | 先鉴权、再核对原键、最后判当前强 ETag；同键同参返回原状态／正文／业务响应头，异参 `409002`，提交未知先按原键查证、不换键补发；旧键授权重放不因标签推进改为 `412001`；临时 `503` 不缓存为永久幂等结果；清理前核对未决意图与保留窗口 | 首版 |
| `workflow_publication_handoffs` | 发布意图：本域 `operation_id` 作为固定下游键、原 `release_target_ref`、目标元组（环境／绑定／发布材料）、双摘要、固化的原 `{publication}` 原材料、可能已写入标记、交接状态（PENDING／RECONCILING／REJECTED／CONFIRMED）、`downstream_ref`、永久拒绝证据引用、原员工主体引用（非凭据） | 同一 `operation_id` 一行；下游键与原材料一经固化不可换键重发 | 首次提交与 `PUBLICATION_PENDING`、`PUBLISH` 意图、下游键在同一本地事务登记后才返回 `202`；已尝试或无法证明未尝试先持久标记再查证；`ABSENT` 且满足全部条件才可同键同材料重交；`UNKNOWN`／ID 不符／证据不足保留在途；确认发布域持久受理纳入 LIFECYCLE 才结算本地在途 | 首版（交接候选未联签不启用） |
| `workflow_lifecycle_gates` | 统一串行门禁边界：迁入／归档的生命周期阻断与执行纪元、调试受理与发布生效的 `admission_id`、`state`（OPEN／CLOSED）、完整坐标（原员工、确切版本与规范范围；或动作、绑定、操作、版本、双摘要）、在途意图、`evidence_ref`、两阶段独立稳定键、关闭墓碑 | `admission_id`＋原意图完整坐标唯一；生命周期操作按原幂等操作与单调纪元绑定 | 门禁先持久阻断再核对权威事实；`OPEN` 事务内检查工作流与所属空间的门禁并登记在途，重复只返回当前 `state` 不发过期许可；`CLOSED` 仅凭权威终态或同意图永久拒绝证据写入墓碑且不可重开；成功／已确认拒绝／未知三分支分别提交变更回执、持久拒绝、保留阻断对账；旧写入口不得绕过 | 首版（目标增量待联调验收） |
| `component_seal_block` | 后续开放组件在线下架时，按组件版本持久阻断新封存的围栏事实、纪元、证据引用与解除条件 | `(environment_ref, type, node_version)` 唯一 | 先在定义库持久阻断新封存再更新目录；封存提交与阻断在定义库内串行；仅在确认未下架且旧执行者已不能提交时解除，未知按原键查证并保留阻断 | 候选（首期不开放，默认关闭） |

### 方案 §3 → 设计基线映射

| 方案 §3 逻辑实体／存储位置 | 本设计基线表（所在库） | 裁决 |
|---|---|---|
| `workflow-component-catalog` 库／`workflow_component_catalog.component_definition`（目标） | `component_definition`、`component_registry_revision`（送审库） | 保留一行一组件版本与结构化声明，补目录修订／当前指针；库归属登记为送审口径，不改 13 库计数 |
| `workflow-definition` 库：空间与成员、定义归属、唯一草稿、不可变版本、操作回执及准入事实 | `workflow_spaces`、`workflow_space_members`、`workflow_definitions`、`workflow_drafts`、`workflow_versions`、`workflow_operations`、`workflow_lifecycle_gates` | 按不变量拆表，空间／工作流／草稿各自修订，门禁与在途事实显式持久；不按接口或节点拆表 |
| 封存内容：规范 DSL、依赖清单、组件锁、节点归因及双摘要 | `workflow_versions` | 单版本行保存完整已封存集合，`jsonb` 只装边界清晰、有版本的快照，不藏业务唯一键或凭据；不拆节点业务库、不复制组件声明 |
| 发布意图：本域操作、固定下游键、目标、提交材料及交接回执 | `workflow_operations`、`workflow_publication_handoffs` | 回执与幂等共用操作行，交接材料与状态单独登记；`operation_id` 作为下游键，不换键重发、不保存员工令牌 |
| 后续开放门槛：按组件版本持久阻断新封存 | `component_seal_block`（候选） | 首期不开放组件在线下架，候选默认关闭，按 `WDDB-G1` 门禁另评 |

## 不建表清单与候选状态

| 不建／不纳入 | 依据与替代 | 状态 |
|---|---|---|
| 节点业务表、逐接口命令表、校验票据表、目录修订的逐事件多表 | 方案 §3「不拆节点业务库」、§4.1「校验只读」「独立诊断非前置」、规范 §1「表数不是架构目标」；封存内容在 `workflow_versions` 一行，诊断不落库 | 首版不建 |
| 组件可用性／环境状态／授权结论表、审批与权限副本、活动发布绑定、批准决定 | 方案 §2A.1「可缓存不可变契约，不缓存授权或可用结论」，§1「不承担」；由引擎能力查询、统一权限在线 Check、资源／发布／审批权威 API 消费 | 首版不建 |
| 任务／attempt／租约、引擎日志镜像、成果元数据、第二身份源、只读投影 | 总体 §11「不复制各域完整业务日志」与方案 §1；任务中心、引擎、统一成果、身份各自为权威 | 首版不建 |
| 全局事件收件箱／发件箱、中央业务账本、跨域补偿表 | 总体 §11 工程门禁；只在确有可靠投递需求时由事实所有者域同事务写发件箱 | 首版不建 |
| 组件声明副本、草稿与版本合一的通用状态表、可用性缓存权威 | 方案 §2A.1「不另拆组件定义库服务」、§2「封存不覆盖历史」、规范 §2 `jsonb` 边界 | 首版不建 |
| `component_seal_block` 与候选增量 `design_space.sql` | 方案 §3「首期不开放组件在线下架」；候选默认关闭、不进入统一 SQL 基线 | 候选默认关闭 |
| 组件目录库 `workflow-component-catalog` 的目录登记与 DDL | 方案 §3/§5 要求，但[13 库归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)未登记 | 送审口径，`WDDB-Q1` 待签认 |

## 事务边界与并发裁决

| 场景 | 必须同一事务成立的事实 | 并发与失败裁决 |
|---|---|---|
| 组件版本登记 | 不可变 `component_definition` 行、目录修订与当前指针切换、目录变更留痕 | 同库事务比较 `expected_registry_revision`，版本占用或修订冲突 `409001`、不插半成功条目；同键重放返回原结果；环境能力检查在事务外 |
| 空间与成员变更 | 空间修订、成员关系、可重放回执与门禁在途一致 | 强 ETag 条件写，所有成员变更推进空间修订；最后一位有效管理员保护；并发 `412001` 保留本地改动；退出后重放按当前权限返原回执 |
| 草稿条件保存 | 唯一草稿修订、`dsl`／`layout`／`draft_digest`、强 ETag 绑定、保存回执 | 首次保存按当前草稿修订条件更新；同键同参返回原回执不再次推进修订，异参 `409002`；未知先按原键查证；诊断只读不写 |
| 封存版本 | 独立完整校验后的规范 DSL、组件锁／归因／依赖清单、双摘要、版本行与回执 | 外部批查在事务外，提交时复核草稿修订、强 ETag、摘要与目录事实；图错误 `409001` 不生成版本、失败不回退旧版；同键重放只返回原回执 |
| 发布提交与交接 | `PUBLICATION_PENDING`、发布意图、固定下游键、原引用与可重放回执 | 首次登记后才返回 `202`；与生命周期门禁同一串行边界；门禁先取得则返回 `409001` 不产生受理，受理在先则迁入／归档按在途事实拒绝 |
| 交接查证与重交 | 可能已写入标记、固化的原目标元组与材料、下游引用与结算 | 未知先查证不重发；`ABSENT` 且原键有效、账本窗口完整、无受理／无批准消费、复验授权与绑定代次后才可同键同参重交；`UNKNOWN`／ID 不符／证据不足保留在途 |
| 两阶段门禁 | 完整坐标、`OPEN` 在途登记或 `CLOSED` 墓碑、审计意图一致 | 同阶段原键重试、`OPEN`／`CLOSED` 各用独立稳定键；换键且坐标冲突 `409001`、异参 `409002`；`CLOSED` 不可重开，未知、过期、仅查无记录不关闭 |
| 迁入与归档 | 门禁先阻断、原意图与纪元、归属／状态变更、可重放响应或持久拒绝 | 成功时事务内校验归属／纪元／ETag 后提交并释放本操作门禁；已确认冲突持久拒绝并只释放本操作门禁；权威或提交结果未知返回 `503002`／`503003` 保留阻断、按原意图对账，接管排除旧纪元 |
| 幂等与未知结果 | 规范化请求摘要、持久回执、保留窗口与审计意图一致 | 先鉴权、再核对原键、最后判强 ETag；同键同参返原回执、异参拒绝、未知按原键查证，不换键、不重发事务外副作用 |

## 统一一套 SQL 的生成与复核（本轮用户授权）

按[提示词](prompt.md)第 1/2/3 条与[身份逻辑库先例](<../2026-12-28-identity-db/design.md#sql-基线评审稿生成本轮用户授权非冻结>)，在定义服务代码目录按库名目录隔离生成两份所有环境共用的统一 SQL：`dashu-workflow-definition/database/workflow_component_catalog/workflow_component_catalog.sql`（送审库，2 表／30 字段／21 条命名约束／3 个索引）与 `dashu-workflow-definition/database/workflow_definition/workflow_definition.sql`（8 表／119 字段／83 条命名约束／7 个索引）。合计 10 张首版表、149 个字段、149 条逐字段中文行上注释、104 条 `pk_/uk_/fk_/ck_` 约束、10 个索引、10 条 `COMMENT ON TABLE`；`component_seal_block` 候选不入库，全部引用限于各自单库 Schema，不设按环境副本或第二套 `schema.sql` 基线。

以隔离临时 PostgreSQL 19 空库分别执行 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f <同名 SQL>`，两份单文件均成功且无语法或依赖错误，临时实例已清理。该执行只证明设计侧 DDL 自洽，不是 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测，不构成 `grants/` 授权、结构冻结、真实联验或 `WDDB-G1` 销项；`WDDB-Q1` 送审归属、`WDDB-Q2` 正式名形态与 `WDDB-G1`–`WDDB-G2` 仍为 `GATE_PENDING`／待决。生成两份 SQL 不等于建库、登记 `SERVICES`、改 `check_layout.py` 或启用候选；`WDDB-Q2` 只裁决与门禁脚本的对接方式，不改变统一一套 SQL 的口径。

## 方案问题与协议问题登记

| 类别 | 问题 | 承接责任域与默认阻断 |
|---|---|---|
| 方案冲突 | 方案 §3/§5 两库各自空库基线 vs [13 库归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)只登记 `workflow-definition` | 定义服务＋数据库负责人；只记送审口径，未签认前不纳入 `SERVICES`、不改 13／7 计数与 12 部署单元、不合并两库 |
| 目录口径统一裁决 | 归档目录分类与规范 §1 的 `schema.sql` 入口命名 vs 本轮「所有环境统一一套 SQL」 | 数据库负责人；不新建评审目录／索引、不新增第二套基线，`grants/`／`check_layout.py`／`SERVICES` 不改，与门禁脚本的对接由 `WDDB-Q2` 裁决，未裁决前不宣称已过 `extra` 门禁 |
| 协议冲突 | [D1–D6 待联签](<../2026-12-28-workflow-definition-api-joint-contracts/design.md>)、§0 的 32 项「目标联调待验收」、首期禁用组件在线下架 | 定义服务＋身份／权限／发布／任务中心／控制面；未联签不启用对应分支，不把交接候选或 `component_seal_block` 写成已启用能力 |
| 门禁冲突 | `DG/CG/ID/CPDB-*`、Q1–Q8 与 `P0-BG`／`REL-05` 状态 | 各责任域；全部保留 `GATE_PENDING`／待决，本变更不关闭、不勾选验收 Case |
| 历史证据冲突 | `postgres.go`、`workflow-definition-migrate`、`design_space.sql` 与本机试点可能被当作 DDL 来源 | 定义服务＋数据库负责人；按[提示词](prompt.md)只登记现状，候选默认关闭，不用历史迁移／回填／双读反推基线 |

## Risks / Trade-offs

- [两库归属冲突被误读成可增第 14 库或合并为一库] → 送审口径登记 + `WDDB-Q1`／`WDDB-G1` 默认阻断，13／7 计数与部署单元不变。
- [按环境复制 SQL 或另设评审目录导致结构漂移] → 两库各一份文件、所有环境共用，`grants/` 只配授权不改 DDL；结构未冻结与归属送审仍由 `WDDB-G1`／`WDDB-Q1` 阻断。
- [封存快照被原地改写、草稿被复制或门禁被瞬时查询替代] → 版本不可变、一工作流唯一草稿、组合外键/强 ETag 条件写、`workflow_lifecycle_gates` 坐标唯一与纪元/在途事实。
- [敏感 DSL 与委托事实从日志、回执或恢复流程泄漏] → 禁凭据／令牌／源码副本进入日志与错误回执，恢复后核查撤权、在途与门禁水位。
- [静态核对或临时空库执行被当成放行] → `WDDB-G1`–`WDDB-G2` 与 `P0-BG`／`REL-05` 状态不变，严格校验只证明材料完整。

## Migration Plan

本变更为设计侧裁决，无结构迁移；后续顺序（均未执行）：

1. **`WDDB-G1` 设计冻结与送审签认**：责任域签认两库归属、11 张目标表、目录与注释契约、契约/适配器与幂等窗口；由 DBA 按规范 §5 建独立空库、收回 `PUBLIC`、单事务执行同一套 `<库名>/<库名>.sql` 并按 `grants/` 授权（各环境文件内容一致）；完成约束反例、跨租户拒绝、强 ETag 并发、幂等重放、门禁竞争与恢复的同条件复测。送审库须先完成 `WDDB-Q1`。
2. **`WDDB-G2` 回退与放行**：回退优先撤回应用流量或兼容读写，必要时向前修复，不以反向脚本当数据恢复、不改封存版本；由有权发布人按《大树全产品测试验收清单》适用 Case 与上线门禁放行。

## 校验与工具边界

按[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 执行 `openspec validate dashu-workflow-definition-db --strict`、`openspec status --change dashu-workflow-definition-db` 与相对链接核对；两份 SQL 另以隔离临时空库单文件 `psql` 复核语法与依赖。`grants/` 与 `check_layout.py` 不在当前工作区，其与统一一套 SQL 的对接由 `WDDB-Q2` 裁决，相关门禁本轮不解除。严格校验只证明材料完整，不等于设计冻结、责任域联签、契约冻结、真实联验或生产放行。

## Open Questions

| 编号 | 待决项 | 承接责任域 | 默认阻断 |
|---|---|---|---|
| `WDDB-Q1` | 组件目录库 `workflow-component-catalog` 的登记顺序与是否纳入 `SERVICES`（送审口径，不改 13／7 计数） | 定义服务＋数据库负责人 | 未签认不纳入 `SERVICES`、不改 `check_layout.py`、不执行正式空库初始化或角色授权；两份 SQL 不构成建库或签认 |
| `WDDB-Q2` | 统一一套 SQL 与门禁脚本／规范 §1 入口命名的对接方式，以及目录名形态（Schema 名 vs 逻辑库名） | 数据库负责人＋定义服务 | 本轮按 Schema 名形态、`<库名>/<库名>.sql` 落地；不改 `check_layout.py`／`SERVICES`，不新增第二套 SQL |

## 阶段边界与门禁移交

| 门禁 | 内容 | 销项证据 | 状态 |
|---|---|---|---|
| `WDDB-G1` | 设计冻结、两库归属送审、目标表与目录/注释契约签认、空库初始化与同条件复测、契约与门禁坐标冻结 | 责任域联签、严格校验、DBA 执行记录与 `grants/`、隔离库角色/约束/并发/恢复复测证据 | `GATE_PENDING` |
| `WDDB-G2` | 真实联验与上线放行 | 有权发布人按适用验收 Case 与上线门禁给出 | `GATE_PENDING` |

**移交 ≠ 解除 ≠ 启用。** 本变更交付设计裁决、增量规格、两库统一 SQL 文件与后续联验计划；`DG/CG/ID/CPDB-*`、`WDDB-Q1`–`WDDB-Q2`、Q1–Q8、`P0-BG`／`REL-05`、12 部署单元、13 个逻辑库、Definition API 的 11／32 项操作与控制面公开 V1.0.10 状态不变；候选默认关闭，增量规格不并入 `openspec/specs/`。

## 后续真实联验计划（未执行）

1. 静态核对定义服务工程无其它新增文件、无把 `postgres.go`／`workflow-definition-migrate`／`design_space.sql` 当作 DDL 来源；架构依赖、分层与 `go vet`/`build` 通过。
2. 复核两库独立库/角色与 `check_column_notes` 门禁；隔离空库注入跨租户拒绝、同键异参、过期强 ETag、封存快照改写、门禁 `CLOSED` 重开与撤权恢复反例，按 [04 代码组织与分层规范 §3.1](<../../../../02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) 完成自动数据注册、前置流程补齐、实际业务调用、断言、复测与收尾。
3. 恢复演练后核查封存版本与双摘要、未决在途、回执、门禁水位与撤权事实，再按上线门禁放行；上述证据均不在本变更内产生。

## 归档记录（2026-12-29）

按[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 以 `openspec archive dashu-workflow-definition-db --skip-specs -y` 归档为 doc-only 变更 `2026-12-29-dashu-workflow-definition-db`；归档输出 `Task status: ✓ Complete`、`Skipping spec updates (--skip-specs flag provided)`，另有一项非阻断提示（`proposal.md` 的 Why 超过 1000 字符）。归档前 `openspec validate dashu-workflow-definition-db --strict` 通过、4/4 制品齐全、8/8 任务完成（`openspec instructions apply` 为 `all_done`）；107 条相对链接与 25 个锚点可解析；两份 SQL 静态审计为 10 表／149 字段／149 字段注释／104 命名约束／10 索引／10 条 `COMMENT ON TABLE`，并在隔离临时 PostgreSQL 19 空库分别单事务执行成功（catalog 2 表/45 约束/5 索引；definition 8 表/169 约束/19 索引），临时实例已清理。`openspec/specs/` 仍只有 `control-panel-api-contract` 与 `workflow-definition-api`。

归档后已把本变更四件套与[提示词](prompt.md)的相对链接按 `openspec/changes/archive/2026-12-29-dashu-workflow-definition-db/` 层级迁移（根级文档 3 级上引改 4 级、归档相邻变更改同级引用、增量规格 5 级上引改 6 级），共重写 82 条链接，复核 107 条链接与 25 个锚点全部可解析；同时更新[已归档知识库变更](<../2026-12-29-dashu-knowledge-db/design.md>)内指向本变更的 4 条链接与两份 SQL 文件头的依据路径，并在[归档索引](<../../../../归档索引.md>)登记本轮工作流定义库表设计裁决。

**归档 ≠ 解除 ≠ 启用。** 增量规格未合并进 `openspec/specs/`；[两库归属与送审冲突](<#d2-两库归属裁决与送审冲突>)、[所有环境统一一套 SQL](<#d4-所有环境统一一套-sql>)、[5 组 11 张目标表](<#库表清单业务事实级不是-ddl>)、[事务边界与并发裁决](<#事务边界与并发裁决>)、[五类冲突登记](<#方案问题与协议问题登记>)、[统一一套 SQL 的生成与复核](<#统一一套-sql-的生成与复核本轮用户授权>)、[`WDDB-Q1`–`WDDB-Q2`](<#open-questions>)、[`WDDB-G1`–`WDDB-G2`](<#阶段边界与门禁移交>)两行 `GATE_PENDING` 与[后续真实联验计划（未执行）](<#后续真实联验计划未执行>)全部保留。两套逻辑库各一份 `<库名>/<库名>.sql` 仍是所有环境共用的唯一一套，未新增第二套 `schema.sql` 基线、`candidate/`／`_review/` 评审目录或索引文件；`grants/` 与 `WDDB-Q2` 门禁脚本对接口径不变，13 个逻辑库／7 工程标识、`SERVICES`／`check_layout.py`／部署配置、方案与接口现行口径、12 部署单元、控制面公开 V1.0.10 与 `P0-BG`／`REL-05` 状态均未改动；`DG/CG/ID/CPDB-*` 不变，未勾选任何验收 Case，不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行。
