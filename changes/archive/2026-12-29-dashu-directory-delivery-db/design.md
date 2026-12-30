# Design

## Context

[总体方案 V3.5](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1 把 `dashu-identity` 列为接入域核心部署单元（企业登录、员工组织关系、设备、会话与短期执行凭据），§11「数据所有权及库表设计规范（强制）」在 `:1650` 起要求每域独立库／访问身份、域内独立仓储和事务、禁止跨域共享数据库直写、跨库 JOIN、跨库外键、共享写账号与分布式数据库事务，并明确「表数不是架构目标，必须先证明数据归属和持久化理由」；只读投影须登记来源、同步水位、最大允许延迟、撤权及删除传播和重建方式，不得反写或用于替代实时验权。

[身份认证服务技术方案 V1.0（正式版）](<../../../../dashu-document/06-补充资料/01-专项与评审/身份认证服务技术方案-正式版-V1.0.md>) §1 界定身份服务不负责模型/工具业务准入、角色与资源授予、配额与任务状态；§6 的 6 组「聚合／表（建议）」登记「必须保存的事实和并发约束」，其中 `identity_event_inbox / outbox / audit_index` 一行要求「接受回执、水位、权威版本、主体范围、业务与技术关联；发件箱同事务，至少一次投递并去重」，并明确「建议关系数据库保存权威状态；缓存仅辅助限流与短期重复检测，不充当权威状态」「`503` 与无响应必须保留原键核对；同键异参只说明冲突，不说明首笔未生效」「服务重启不得丢弃已使用的一次性码、已撤销状态或已发签发据」；§5/§5.1 要求撤权事务原子提交权威拒绝标记或单调修订与审计／发件箱条目、平台身份撤权提交之后开始的新准入必须拒绝、定期全量／增量核对并维护水位、超期告警及补偿队列、目录状态超过核验新鲜度时受影响敏感操作拒绝放行；§6.1 指定独立身份库、所有者及最小权限运行角色并要求正式空库与历史兼容分离，§6.1.1 明说历史试点兼容记录「不作为正式上线步骤」。

[身份认证服务 API 协议-正式版-V1](<../../../../dashu-document/03-接口协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>) §0 的 `id`／`time`／`Idempotency-Key` 与 `409002`、§2.9 `syncEmployeeBinding` 的 `source_revision`（正 int64、源事件排序与去重坐标，不是客户端编辑前置条件）／`active`／`verified_until`（试点最多 15 分钟）／目标增量 `directory_ref`／`directory_member_ref`、§4.1 的 `target_kind`／`reason`／`evidence_ref`、§4.2 的「收件箱按来源+作用域+事件 ID 去重，只有验真并可靠持久接收后确认」与 §5 的 `identity.revocation-committed.v1` 信封，只用于稳定标识、幂等键域、撤权目标与事件信封语义对齐；字段及报文唯一正文仍在该协议，且 §2.9 目标增量标为「未实现」、§4.1 标为「待独立审核」。

[13 库归属映射](<../../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) `:65` 把 `directory-delivery`（Schema `employee_org_sync`）归 `dashu-identity`，依据 `access/dashu-identity/internal/directorycheckpoint/001_checkpoint.sql` 与 `binding_sync_test.go`，登记为**「送审口径，Q3 复核」**；[两级布局裁决 D3](<../../archive/2026-12-28-database-service-layout/design.md#d3-归属登记13-个逻辑库7-个服务组件分组>) `:44` 说明「按 `access/dashu-identity/internal/directorycheckpoint` 归 `dashu-identity`」，[identity-db 设计 D2](<../../archive/2026-12-28-identity-db/design.md#d2-库归属按库名目录隔离角色与三类目录语义>) `:37` 明确「同工程标识下另有 `directory-delivery/`（Schema `employee_org_sync`），两个逻辑库按库名目录隔离，分别持有独立 `schema.sql`」，但该设计只覆盖 `identity_auth` 的 5 组 18 张目标表（首版 16、候选 2）；[三类目录语义裁决](<../../archive/2026-12-28-database-directory-governance/design.md#d1-三类目录语义与状态显式化>)与 Q3/Q6 只解决目录语义层，不给第二库的表清单。

约束来自[数据库设计规范 V1.1](<../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7（先定归属再建表、字段行上中文注释、命名／主键／时间／枚举、作用域组合外键、索引与事务、空库初始化与恢复、敏感数据分类与保留）、[接口与事件设计规范 V1.3](<../../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>) §2/§4、[服务分层规范](<../../../../dashu-document/02-约束规范/01 - 整体服务分层、边界与职责规范 V1.0（评审稿）.md>) §3、[领域驱动设计规范](<../../../../dashu-document/02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>) §5、[OpenSpec 约束 V1.0](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1/§2，以及[归档索引](<../../../../dashu-document/归档索引.md>)与[接口评审状态清单](<../../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)的状态口径。[计量侧最终裁决](<../../archive/2026-12-29-dashu-metering-db/prompt.md>)与前几轮[最新一轮目录与命名契约](<../../archive/2026-12-29-dashu-model-gateway-adapter-db/design.md#d4-目录与-sql-命名契约及历史口径差异>)已废弃 `dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 正式入口、13 份基线名、`check_layout.py` 登记与跨仓改造清单；模块代码仓 `./database/{库名}/schema.sql` 是唯一现行口径。

现状证据（只读）：`dashu-identity/database/` 下只有 `identity_auth/schema.sql`（16 张首版表、208 字段），**没有 `database/directory_delivery/schema.sql`**；这是 13 个逻辑库里唯一缺 `schema.sql` 的一库。`internal/directorycheckpoint/001_checkpoint.sql` 建 `directory_delivery.binding_checkpoint` 4 列并以 `to_regnamespace('identity_auth')` 守卫「不得安装在身份库」，注释要求目录工作负载角色只有 `SELECT`／`INSERT`／`UPDATE(last_confirmed_position)`、无 `DELETE`／DDL；`source.go` 以 `<from>:<through>` 作为 `AckRef`，用 `ON CONFLICT DO NOTHING` 与 `WHERE last_confirmed_position=$4` 比较并推进，登记 `ErrJournalGap`／`ErrJournalOrder`／`ErrCheckpoint` 并声明「日志位置不是按员工的来源修订」；`runner.go` 的四态 `draining/idle/retrying/blocked` 与「未知数据库结果从新源读取、不重发旧 ACK」；`internal/pgstore/binding_sync.go` 使用独立 ingestion 连接与角色、15 分钟核验上限、同版本同字段返原事实不延长核验时限、旧版本／同版本异参拒绝与不连续时撤销相关会话；`internal/identity/binding_sync.go` 定义 `BindingSnapshot`／`BindingReceipt`／`AckRef` 与 `BindingSyncUnconfirmed`；`internal/pgstore/binding_management.go` 调用 `identity_auth.create_managed_binding`／`unlink_managed_binding`，回执按环境、租户、审计主体与幂等键隔离。以上均属目录侧工作库与 `identity_auth` 的历史实现／测试夹具证据，**不是规范来源**。动机与范围见 `proposal.md`。

## Goals / Non-Goals

**Goals:**

- 给出 `directory-delivery` 送审归属（Q3 复核）与两库隔离裁决，明确本变更只补第二库、不改 `identity_auth` 既有基线、不改 13 库／7 工程标识计数、不新增第 14 库。
- 按身份方案 §6 的「必须保存的事实」与 checkpoint／绑定同步语义，收敛出 4 组 8 张首版表的「必须保存的事实／业务唯一键与作用域／并发约束／首版或候选状态」，并逐表证明持久化理由。
- 给出 `./database/{库名}/schema.sql` 唯一现行口径、SQL 评审稿头部契约、字段级中文注释契约、作用域组合外键与状态／期限不变量、事务幂等与传播水位、精简敏感数据与恢复边界。
- 分开登记六类冲突、`DDDB-Q1`–`DDDB-Q5`、`DDDB-G1`–`DDDB-G3` 门禁与后续可复验计划；静态核验与隔离临时空库执行只作设计侧自洽证据。

**Non-Goals:**

- 不写业务代码、迁移脚本或初始化 DDL；不改 `identity_auth/schema.sql`、`internal/*`、既有授权配置、部署配置或测试夹具路径；不执行回填／双读／角色重授／正式空库初始化。SQL 评审稿按用户「补齐」授权单独交付，仍标「评审稿，非冻结」，不冒充初始化入口。
- 不以候选迁移编号、`001_checkpoint.sql` 历史结构、`pgstore` 写路径或隔离试点结果反推技术方案；不把 §6.1.1 历史兼容当作正式上线步骤。
- 不代责任域裁决 `Q3` 送审归属，不改 `identity-db` 的 `ID-G1`–`ID-G5` 与 Q1–Q9，不改既有 `DG/CG/CPDB/...-G*`、`P0-BG`／`REL-05` 与控制面公开 V1.0.10；不勾选任何验收 Case。
- 不新增第 14 库、第二套正式基线、全局事件收件箱、逐接口命令表或独立部署单元；不把候选表、目录新鲜度／保留窗口、私有线规或协议评审稿写成冻结结论；增量规格不并入 `openspec/specs/`。

## Decisions

### D1 单一权威与设计分层：方案定归属，SQL 定字段

以总体方案 V3.5、身份认证服务技术方案 V1.0、数据库设计规范 V1.1、各约束规范、13 库归属映射与归档索引为唯一基准；API 协议只用于稳定标识、`Idempotency-Key` 键域、`source_revision` 排序／去重坐标、撤权目标枚举与事件信封语义对齐。设计只写**库归属、核心关系、业务约束和事务边界**以及「必须保存的事实」与字段级注释契约；字段类型、默认值、行上中文注释正文、索引、约束名与执行计划由 `database/employee_org_sync/schema.sql` 及其评审字典维护，不在本文复制第二份字段字典（数据库规范 §1「设计分工」）。因此下表使用事实名与业务键，不出现 `CREATE TABLE`、具体类型或默认参数；身份方案 §7 与 API §0 的时长只标「评审候选值，不是生产承诺」并进入 Open Questions。

**取舍／备选：** 备选「按 `001_checkpoint.sql` 的 4 列结构与 `pgstore` 表名直接复制成目标基线」会把试点命名、编号脚本与 `identity_auth` 写路径固化为规范，且与最终裁决的代码仓目录口径冲突，故不选；备选「在本设计直接写逐字段字典」会与 `schema.sql` 双重维护、违反规范 §1 且随结构演进漂移，故不选。

### D2 归属裁决与两库隔离：只补第二库，不改既有基线

`employee_org_sync`（13 库映射历史名 `directory-delivery`）归 `dashu-identity` 是[13 库归属映射](<../../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) `:65` 的**送审口径，Q3 复核**，不是责任域签认；归属依据只是 `internal/directorycheckpoint/` 与 `binding_sync_test.go` 的位置证据。`identity_auth` 与 `employee_org_sync` 两库**分别持有独立 `schema.sql`、独立数据库、所有者、连接、最小权限运行角色与本地事务**；两库按库名目录隔离，不设跨库外键／JOIN／共享写账号／分布式事务，本文件及 SQL 评审稿不引用 `identity_auth` 任何表。第二库只承载员工组织关系同步侧的进度、世代、最小投影、回执与传播水位；身份主库的账号、凭据、绑定权威、会话、委托与撤权事实仍由 `identity_auth` 独占。

本变更**只补第二库**：不改 `identity_auth` 既有基线（5 组 18 张目标表、首版 16 张裁决），不改 13 库／7 工程标识与 12 核心部署单元计数，不新增第 14 库，不合并两库，不把第二库挂到控制面或新增独立部署。域外标识（`employee_id`、`directory_member_ref`、`revocation_ref`、`task`／审批／计量／成果引用）只存稳定引用并由权威 API 在线校验；生产与非生产的库、账号、网络授权及凭据隔离，迁移角色与运行角色分离，PostgreSQL 15+ 为选型基线，新服务使用自有 Schema 不依赖不受控 `search_path`／`public`。

**取舍／备选：** 备选「把员工组织关系同步进度并进 `identity_auth` 省一个连接池」直接违反总体 §11「每域独立库」、`identity-db` D2 与 `001_checkpoint.sql` 的命名空间守卫；备选「据第二库缺 `schema.sql` 主张新增第 14 个逻辑库」违反 13 库归属映射，故均不选。

### D3 精简首版表清单：4 组 8 张表与候选状态

按 §6 的「必须保存的事实」与 checkpoint／绑定同步语义，以「一个不变量／一个生命周期一张表」收敛为 4 组 8 张首版表：A 检查点与发布世代 2 张、B 员工与组织绑定同步事实 3 张、C 稳定命令去重与回执 1 张、D 撤权／传播水位与来源引用时点 2 张。`employee_binding_anchors` 为「一来源键一员工、一成员键一主体」的不可变锚点，用作用域组合外键兜住 `employee_binding_facts` 的换绑反例；`delivery_generations` 以「作用域＋发布代次＋序号」承载权威日志区间与来源摘要；`delivery_source_refs` 按数据库规范 §1 登记来源、同步水位、最大允许延迟、撤权／删除传播与重建依据。逐表事实、业务键、并发约束与状态见[库表清单](<#库表清单业务事实级不是-ddl>)。

目录别名映射、漏送／跳号补偿队列、域内事务发件箱只作**候选默认关闭**：前者须「权威证据支持、受审计、带唯一性及撤销规则」且契约未冻结前不开放自动归并（§2.3）；后者对应 §5「补偿队列」与 §6「发件箱同事务、至少一次投递并去重」，但按总体 §11 只在确有可靠事件投递需求时由所属域使用事务发件箱，本轮不预建全局事件库。

**取舍／备选：** 备选「严格照 `001_checkpoint.sql` 只保留 1 张 4 列表」无法承载 §6 的接受回执、权威版本、主体范围、业务与技术关联及撤权／传播水位；备选「照 `identity_auth` 的 18 张表在第二库做镜像」制造第二主数据源并违反 §6.1「不另造第二个主数据源」；备选「按 §2.8/§2.9/§4.1 逐接口建命令表」会使表数随接口增长，故都拒绝。表数不作为架构目标（总体 §11）。

### D4 目录与 SQL 命名契约及历史口径差异

沿用[计量侧最终裁决](<../../archive/2026-12-29-dashu-metering-db/prompt.md>)与前几轮[最新一轮 D4](<../../archive/2026-12-29-dashu-model-gateway-adapter-db/design.md#d4-目录与-sql-命名契约及历史口径差异>)：以 `dashu-identity/database/employee_org_sync/schema.sql` 为唯一交付位置，一库一目录、目录名为库名（`employee_org_sync`）、文件名统一 `schema.sql`、DDL 正文不变、逐字段中文行上注释齐备；所有环境共用同一套结构口径，环境差异只限连接、账号、凭据与授权。`dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 正式入口、13 份基线名、`check_layout.py` 登记／跨仓改造清单一并废弃，不恢复跨仓脚本、不设 `candidate/`／`_review/` 或评审索引、不另写第二套基线。

SQL 评审稿头部 MUST 注明「评审稿，非冻结」、依据、`./database/{库名}/schema.sql` 唯一现行口径、不冒充正式空库入口、不启用候选、对象限于 `employee_org_sync` 单库 Schema；`001_checkpoint.sql` 与 `GATEWAY_TEST_*`／`TASK_TEST_*` 式的测试夹具路径只作历史证据，不冒充初始化入口。历史逻辑库名 `directory-delivery` 与现行库名 `employee_org_sync` 的新旧名对照、以及 `identity_auth/` 与 `employee_org_sync/` 两目录并存，登记为[目录口径冲突](<#方案问题与协议问题登记>)与 [D9 改名裁决](<#d9-库名改名裁决与新旧名对照2026-12-29用户裁决>)并交 `DDDB-Q3`，签认前不改写代码测试路径、不执行正式空库初始化。

**取舍／备选：** 备选「恢复统一根 `<库名>.sql` 以兼容 `check_layout.py`」会推翻最终裁决并在既有 12 份 `schema.sql` 之外制造第二套入口；备选「直接把 `001_checkpoint.sql` 复制进 `database/` 当基线」违反 D1 与一库一文件命名契约，故只登记不执行。

### D5 字段级中文注释契约

凡首版 8 张表的每个字段 MUST 在 SQL 正上方紧贴一行中文 `--` 注释（含义和用途；取值：范围、单位、是否可空等）。状态枚举与一次性迁移（`ACTIVE`／`BLOCKED`、`OPEN`／`CONFIRMED`／`ABANDONED`、`OBSERVED`／`APPLIED`／`REJECTED`／`RETRACTED`、`ACCEPTED`／`APPLIED`／`REJECTED`／`UNKNOWN`、`PENDING`／`CONFIRMED`／`FAILED`／`UNKNOWN`、`FRESH`／`STALE`／`UNKNOWN`）、发布代次 `generation_no` 与序号 `sequence_no`／`last_confirmed_position`（正整数、0 不作世代）、`sha256:` 加 64 位小写十六进制的摘要格式、UTC `timestamptz` 时点与有效期（`published_at`／`expires_at`／`verified_until`／`occurred_at`／`recorded_at`／`committed_at`／`confirmed_at`）、条件必填（`block_reason`、两处 `confirmed_at`、`response_code`／`receipt_ref`、`last_confirmed_position` 等）以及「窗口／码值／码名／最大允许延迟由逐连接目录契约与平台统一错误码规范校验，不由 DDL 冻结」一并写出。覆盖由 `check_column_notes` 口径逐字段校验，不以 `COMMENT ON COLUMN` 替代、不在设计文档维护第二份手写字段字典；`COMMENT ON TABLE` 作为表用途补充保留。

**取舍／备选：** 备选「等候选表冻结后统一补注释」会让首版基线的状态、期限与摘要语义不可判定；备选「把约定全写成 CHECK」会把未冻结的业务窗口固化为 DDL，故均不选。

### D6 作用域、唯一性、状态与期限不变量

作用域由可信服务上下文的 `tenant_id`／`environment_ref` 与稳定对象标识（`connection_id`、`provider_subject_id`、`source_ref`、`operation_id`、`revocation_ref`）构成，不由报文自报身份。业务键：`delivery_checkpoints` 按「租户＋环境＋连接」唯一并用 `checkpoint_generation` 作比较并推进条件写；`delivery_generations` 按「作用域＋发布代次＋序号」唯一、来源引用唯一、区间 `position_from ≤ position_through`；`employee_binding_anchors` 按「作用域＋来源键」唯一且「作用域＋成员键」唯一，锚点一经登记不可改写；`employee_binding_facts` 按「作用域＋来源键＋来源修订」唯一并由锚点组合外键禁止换绑；`organization_relation_facts` 按「作用域＋成员键＋组织单元＋来源修订」唯一；`delivery_command_receipts` 按「租户＋环境＋操作＋操作 ID」唯一；`revocation_propagation` 按「租户＋环境＋撤权引用」唯一；`delivery_source_refs` 按「作用域＋来源引用」唯一、「作用域＋发布代次＋序号」唯一。

同域父子关系用作用域组合外键兜底（7 条 `fk_` 全部指向 `employee_org_sync` 内同作用域父表），引用侧索引按查询与删除验证；用 `NOT NULL`／`UNIQUE`／`CHECK` 兜底取值、摘要格式、状态枚举、区间、有效期与条件必填，不用可空列绕过唯一性，不以空串、零值或伪造日期代替未知事实；状态迁移只按当前状态或世代条件写，重复／迟到事件不回退权威终态。同键同参返原回执、同键异参拒绝、未知按原键查证；`UNKNOWN` 只表达待查证，不与已确认撤权或已确认水位混记。

**取舍／备选：** 备选「用可空锚点或 `jsonb` 承载成员键／员工映射以便半空回填」违反规范 §2/§3 且会造成跨租户误关联；备选「给未决回执加 TTL 自动清理」会在未知结果时丢失去重围栏，故均不选。

### D7 事务边界、幂等、并发与恢复

遵循「先识别不变量，再选择事务边界」（领域驱动设计规范 §5）、小事务与固定加锁顺序、禁止持锁调用网络（数据库规范 §4）。逐场景裁决见[事务边界与并发裁决](<#事务边界与并发裁决>)：检查点读取→权威日志下一条→提交同步快照→匹配回执→比较并推进水位，各自闭合于 `employee_org_sync` 本地小事务；跨域与 `identity_auth` 只经稳定引用、在线校验与显式对账，外部调用在事务外，不设分布式事务。版本竞争、死锁与可序列化冲突按明确错误与重试预算整笔事务重试，不重发事务外副作用。

幂等按「操作＋租户＋环境＋稳定操作 ID」唯一，请求摘要用服务端秘密保护的规范化摘要（不保存可离线猜测的裸摘要），持久回执与保留窗口一致，重复不延长 `verified_until`／`expires_at`；提交结果未知先按原键核对，窗口未知／届满显示待核对并停止自动重放。发布代次／序号与 `source_revision` 由权威源单调推进，漏送、跳号或来源切换先核对权威快照；撤权传播水位与权威不可用失败关闭分开记录，无法证明撤权事实未丢失时切换后冻结敏感准入并对账（§6，数据库规范 §5.4）。RPO/RTO、PITR、保留与清理窗口均标「建议／待签认」。

**取舍／备选：** 备选「把 Identity 在线核验或厂商调用放进检查点行锁内」违反禁止持锁调用网络；备选「未知确认按上次 ACK 重发或换键补发」直接违反 `source.go` 注释与 §6「保留原键核对」，故均不选。

### D8 精简、敏感数据与差异／门禁移交

不存明文凭据／令牌／一次性码、员工敏感全文、厂商原始报文与验签原始字节、组织目录正文／部门权限、跨域业务镜像或第二主数据源；业务、审计与技术日志分离，审计只留脱敏编码与稳定引用。生产／非生产库、账号、凭据隔离；最小权限运行角色与迁移角色分离，白名单授权由 DBA 显式执行。归属冲突（Q3）、方案与评审稿状态、目录与历史夹具口径冲突、协议待联签（§2.9 目标增量、§4.1 撤权授权矩阵、§5.2 待冻结项与逐连接事件线规）、门禁冲突（`ID-G1`–`ID-G5`、Q1–Q9 与 `DG/CG/CPDB/...-G*`、`P0-BG`／`REL-05`）与历史证据冲突分开登记，交 `DDDB-Q1`–`Q5` 与 `DDDB-G1`–`G3`，均 `GATE_PENDING`；增量规格不并入 `openspec/specs/`，归档 ≠ 解除 ≠ 启用。

**取舍／备选：** 备选「以四制品齐全、严格校验或隔离库执行通过作为结构冻结」混淆材料完整性与责任域签认；备选「顺手把目录新鲜度、补偿队列与候选表一并定版」跨责任域且超出 doc-only，故均不选。

### D9 库名改名裁决与新旧名对照（2026-12-29，用户裁决）

用户于 2026-12-29 裁决把第二逻辑库由 `directory-delivery`（Schema `directory_delivery`／中文「目录投放」）改名为**「员工组织关系同步」**，英文库名／Schema 名／代码目录名统一为 `employee_org_sync`；中文「目录投放」在现行交付物中统一改为「员工组织关系同步」。同日经用户确认，英文库名由较长的过渡名 `employee_org_relation_sync` 收敛为 `employee_org_sync`（保留同步语义并与 `employee_binding_*`／`org_unit_ref` 命名族一致），中文别名、库归属与两库隔离边界不变。企业目录／组织目录／目录权威等业务术语不变，仍指权威组织目录而非文件系统目录。本裁决只换库名与 Schema 名，不改 8 张首版表名及其 `delivery_` 前缀、83 条命名约束、7 个索引、101 字段与逐字段中文行上注释语义。

**落地范围（现行口径）**：`dashu-identity/database/employee_org_sync/schema.sql`（`CREATE SCHEMA`、全部表限定名、8 条 `COMMENT ON TABLE` 与头部注释）；`internal/directorycheckpoint/001_checkpoint.sql`、`source.go`、`internal/pgstore/binding_sync_test.go` 中的 Schema 引用；本变更 `design.md`／`proposal.md`／增量规格与[归档索引](<../../../../dashu-document/归档索引.md>) `:62` 的现行口径表述及指向新目录的相对链接。

**保持不动（历史证据与门禁）**：[13 库归属映射](<../../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) `:65` 与其 `Q2` 改名待决、全部归档四制品与 `Q3` 送审口径、`dashu-task/internal/task-coordinator/service_test.go` 的 13 库归属登记键、活跃变更目录名与 `specs/directory-delivery-db/`、`internal/directorycheckpoint/` 包路径与测试夹具路径、`prompt.md`／`tasks.md` 的指令与任务原文，以及[实施核验记录](<#实施核验记录2026-12-29用户补齐授权>)中的历史执行记录。历史证据里的 `directory_delivery`／`directory-delivery` 是改名前的真实记录，不回填改写、不以旧名并存伪装兼容。

**门禁状态**：本裁决由用户授权，不等同 `Q2`／`DDDB-Q3`／`DG-G2` 的责任域签认；归属登记同步、角色重授、DDL 迁移、正式空库初始化与 `TASK_TEST_*` 同条件复测仍由各责任域承接，`DDDB-Q1`–`Q5`、`DDDB-G1`–`G3` 与 `Q2`／`DG-G*` 一律维持待决／`GATE_PENDING`。SQL 仍标「评审稿，非冻结」，改名不宣称结构冻结、契约冻结、真实联验或生产放行；新旧名对照登记为[目录与历史夹具口径冲突](<#方案问题与协议问题登记>)并交 `DDDB-Q3`。

## 库表清单（业务事实级，不是 DDL）

> 本节只登记「必须保存的事实」「业务唯一键与作用域」「并发约束与裁决」，不定义字段类型、默认值、索引名或约束实现；字段名以 `lower_snake_case` 表达事实，最终以 `dashu-identity/database/employee_org_sync/schema.sql` 及从 SQL 提取的评审字典为准（数据库规范 §1/§2）。「基线状态」列：*首版*＝评审稿落地的目标结构；*候选*＝设计登记但默认关闭、不进入基线。全部对象限于 `employee_org_sync` 单库 Schema。

### A · 员工组织关系同步检查点与发布世代

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `delivery_checkpoints` | 租户、环境、连接、检查点世代、最后确认的权威日志序号（水位）、确认头摘要、状态与阻断理由、确认与登记 UTC 时点 | `(tenant_id, environment_ref, connection_id)`；世代用于比较并推进条件写 | 只由确认回执单调推进水位，提交结果未知从新源读取权威头、不重发旧确认；缺口／乱序／核对失败 `ACTIVE`→`BLOCKED` 单向、阻断后须诊断并新开世代；不存员工快照 | 首版 |
| `delivery_generations` | 作用域、发布代次与序号、权威日志覆盖区间、来源稳定引用与摘要、状态、发布／有效期／确认／登记 UTC 时点 | `(tenant_id, environment_ref, connection_id, generation_no, sequence_no)` 唯一；`source_ref` 作用域内唯一；区间左闭右闭 | 权威源为每个连接单调推进，不能以到达时间替代；`OPEN`→`CONFIRMED`／`ABANDONED` 一次性、终态不改写；漏送／跳号须先核对权威快照；有效期大于发布时点、窗口由逐连接契约定版 | 首版 |

### B · 员工与组织绑定同步事实（最小投影，不替代权威）

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `employee_binding_anchors` | 作用域、外部身份主体（来源键）、权威目录稳定成员键、稳定内部员工引用、登记来源修订与登记时点 | `(tenant_id, environment_ref, connection_id, provider_subject_id)` 唯一；成员键作用域内唯一 | 一来源键一员工、一成员键一主体；跨应用并发首次建档只产生一个主体；锚点不可随纠正改写、目录同步不得自动换绑；不建 `identity_auth` 跨库外键、不存敏感全文 | 首版 |
| `employee_binding_facts` | 作用域、来源键／成员键／员工引用、所属代次与序号、`source_revision`、`active`、核验有效期、规范化快照摘要、同步状态、来源引用、业务与登记时点 | `(tenant_id, environment_ref, connection_id, provider_subject_id, source_revision)` 唯一；锚点与代次作用域组合外键 | 同版本同字段返原事实且不延长核验时限；旧版本、同版本异参拒绝；`OBSERVED`→`APPLIED`／`REJECTED` 一次性、结果未知不写终态；禁止按姓名／邮箱／手机号兜底；只作最小投影、不用于实时验权或反写身份主库 | 首版 |
| `organization_relation_facts` | 作用域、成员键与组织单元稳定引用、关系类型、代次与序号、来源修订、`active`、关系摘要、状态、业务与登记时点 | `(tenant_id, environment_ref, connection_id, directory_member_ref, org_unit_ref, source_revision)` 唯一；与代次作用域组合外键 | 调岗由权限域基于当前目录重新判定、不误撤独立有效授权；`OBSERVED`→`APPLIED`／`RETRACTED` 一次性；重复／迟到不回退权威终态；不建企业目录完整副本、部门权限或角色镜像 | 首版 |

### C · 稳定命令去重与持久回执

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `delivery_command_receipts` | 租户、环境、稳定操作名与操作 ID、服务端秘密保护的规范化请求摘要、回执状态、脱敏结论编码、回执稳定引用、来源修订、业务／登记时点与保留窗口截止 | `(tenant_id, environment_ref, operation, operation_id)` 唯一；幂等键不跨环境复用 | 同键同参返原回执、同键异参拒绝、未知按原键查证；`ACCEPTED`→`APPLIED`／`REJECTED`／`UNKNOWN` 一次性；终态编码／回执引用条件必填，重复不延长任何有效期；清理前核查去重／围栏 | 首版 |

### D · 撤权／传播水位与来源引用时点

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `revocation_propagation` | 作用域、权威撤权稳定引用、`target_kind`／`target_id`／`reason`／`evidence_ref`、来源修订、传播序号、传播状态、最后确认水位、权威提交／确认 UTC 时点、有效期与登记时点 | `(tenant_id, environment_ref, revocation_ref)` 唯一；`(target_kind, target_id, sequence_no)` 作用域内唯一 | 权威撤权事实属 `identity_auth`，本表只作传播与对账，不替代在线生效证明；`PENDING`→`CONFIRMED`／`FAILED`／`UNKNOWN` 一次性，仅 `CONFIRMED` 可写水位与确认时点；已确认撤权与权威不可用失败关闭分开记录；异步通知只用于在途取消、对账和审计 | 首版 |
| `delivery_source_refs` | 作用域、来源稳定引用与类型、规范化来源摘要、发布代次与序号、源事件业务时点、核验新鲜度有效期、新鲜度状态、登记时点 | `(tenant_id, environment_ref, connection_id, source_ref)` 唯一；`(generation_no, sequence_no)` 作用域内唯一；代次与检查点作用域组合外键 | 登记来源、同步水位、最大允许延迟与重建依据；序号由权威源单调推进，漏送／跳号／来源切换先核对权威快照；`FRESH`→`STALE` 单向、`UNKNOWN` 失败关闭；不存厂商原始报文或全局事件收件箱 | 首版 |

### 身份方案 §6 与 checkpoint 夹具 → 设计基线映射

> 左列为权威方案条款或只读夹具事实线索，右列为本设计收敛的表／裁决；夹具只作事实线索，差异显式登记，绝不反推为规范。

| 方案条款／只读夹具事实线索 | 设计基线 | 裁决与差异 |
|---|---|---|
| §6 `identity_event_inbox / outbox / audit_index`：「接受回执、水位、权威版本、主体范围、业务与技术关联；发件箱同事务，至少一次投递并去重」 | `delivery_checkpoints`（水位）、`delivery_command_receipts`（接受回执）、`delivery_source_refs`（权威版本／来源引用与 UTC 时点）、`employee_binding_anchors`／`facts`（主体范围）、`revocation_propagation`（业务与技术关联及传播水位） | 按「一个不变量一张表」拆分；只在员工组织关系同步侧保存最小事实，不复制 `identity_auth` 收件箱／发件箱／审计索引三表；`delivery_outbox` 候选默认关闭 |
| §6「建议关系数据库保存权威状态；缓存仅辅助限流与短期重复检测，不充当权威状态」「服务重启不得丢弃已撤销状态或已发签发据」 | 8 张首版表全部持久；`delivery_command_receipts`、`revocation_propagation`、`delivery_checkpoints` 保留去重／撤权／水位事实 | 不建限流计数表或纯缓存表；不建一次性码表（身份凭据类严格不建）；再启动按原键与新源查证 |
| §5/§5.1 撤权原子提交权威拒绝事实、提交后新准入必须拒绝；§5 维护水位、超期告警及补偿队列、厂商事件先验来源与连接归属 | `revocation_propagation`、`delivery_checkpoints`、`delivery_source_refs` | 在线验权点仍由 `identity_auth` 权威状态承担；补偿队列候选默认关闭；不建全局事件收件箱、不存厂商原始报文 |
| §2.1/§2.3 权威目录命名空间与稳定成员键、跨应用并发首次建档只产生一个主体、禁止自动换绑、别名映射须权威证据 | `employee_binding_anchors`、`employee_binding_facts.directory_member_ref` | 只存稳定引用与不可变锚点；别名／多目录自动归并候选默认关闭，不按姓名／邮箱／手机号兜底 |
| §6.1 独立身份库／所有者／最小权限运行角色、正式空库与 §6.1.1 历史兼容分离 | [D2](<#d2-归属裁决与两库隔离只补第二库不改既有基线>)、[D4](<#d4-目录与-sql-命名契约及历史口径差异>) | 第二库独立库／所有者／连接／运行角色与本地事务；不回填、不双读、不改在用账号库；§6.1 原统一根入口表述已由最终裁决废弃 |
| API §2.9 `source_revision`／`active`／`verified_until`、目标增量 `directory_ref`／`directory_member_ref`，`employee_id` 只作一致性断言 | `employee_binding_facts`、`delivery_source_refs` | `source_revision` 为排序／去重坐标不是编辑前置条件；`active` 只表本连接绑定有效，不是员工状态写接口；15 分钟与新鲜度窗口标「建议／待签认」 |
| API §4.1 `target_kind`／`reason`／`evidence_ref`；§5 `identity.revocation-committed.v1` 信封与 `source + event_id` 去重 | `revocation_propagation` | 目标／原因／证据枚举与协议对齐，不新增字段或事件类型；信封字段仍以协议 §5 为唯一正文，不承诺全局顺序 |
| `001_checkpoint.sql`：`CREATE SCHEMA directory_delivery`、`REVOKE ALL ... FROM PUBLIC`、`to_regnamespace('identity_auth')` 守卫 | `schema.sql` 仅建 `directory_delivery` 单 Schema 并 `REVOKE ALL ON SCHEMA ... FROM PUBLIC` | **差异 1**：历史夹具的 `to_regnamespace('identity_auth')` 检测不作为目标基线；本文件不引用任何跨库对象，隔离由独立库／角色与 [D2](<#d2-归属裁决与两库隔离只补第二库不改既有基线>) 保证 |
| `001_checkpoint.sql` `binding_checkpoint` 4 列（作用域 3 列＋`last_confirmed_position>0`） | `delivery_checkpoints` 10 字段、`delivery_generations` 14 字段 | **差异 2**：目标基线补检查点世代、确认头摘要、状态／阻断理由、确认与登记 UTC 时点、发布代次／序号与来源摘要；不照抄 4 列历史结构，仍保留「水位正整数」「一连接一条当前水位」语义 |
| `001_checkpoint.sql` 注释「目录工作负载角色只有 schema USAGE 与 `SELECT`/`INSERT`/`UPDATE(last_confirmed_position)`，无 `DELETE`／DDL」 | [D2](<#d2-归属裁决与两库隔离只补第二库不改既有基线>)／[D8](<#d8-精简敏感数据与差异门禁移交>) 的最小权限运行角色与迁移角色分离 | **差异 3**：具体表级授权与角色变量不写入 `schema.sql`，由 DBA 按白名单显式执行（数据库规范 §1/§5）；本变更不重授角色 |
| `source.go`：`AckRef="<from>:<through>"`、`ON CONFLICT DO NOTHING`／`WHERE last_confirmed_position=$4` 比较并推进、`ErrJournalGap`／`ErrJournalOrder`／`ErrCheckpoint`、日志位置不等于按员工的来源修订 | `delivery_checkpoints.checkpoint_generation`／`last_confirmed_position`／`block_reason`、`delivery_generations.position_from`／`position_through`、`delivery_command_receipts.operation_id` | **差异 4**：`AckRef` 是源所有的进程内令牌，不落库为新字段；位置与 `source_revision` 分成两套坐标，分别由「代次区间」与「绑定事实修订」承载；缺口／乱序以 `BLOCKED` 与候选补偿队列承接 |
| `runner.go` 四态 `draining/idle/retrying/blocked` 与「未知数据库结果从新源读取、不重发旧 ACK」 | `delivery_checkpoints.state`、`delivery_command_receipts.receipt_state='UNKNOWN'`、[事务边界与并发裁决](<#事务边界与并发裁决>) | **差异 5**：Runner 循环状态不落库为表；只保留 `ACTIVE`／`BLOCKED` 与待查证回执两类可判定事实，重试／退避由应用承担 |
| `internal/pgstore/binding_sync.go`：独立 ingestion 连接与角色、15 分钟上限、同版本同字段返原事实不延长核验时限、旧版本／同版本异参拒绝、不连续时撤销相关会话 | `employee_binding_facts`、`delivery_command_receipts`、`revocation_propagation` | **差异 6**：`identity_employee_binding` 的读写与会话撤销留在 `identity_auth`，不搬到第二库；第二库只存最小投影、回执与传播水位 |
| `internal/identity/binding_sync.go` `BindingSnapshot`／`BindingReceipt`／`AckRef`／`BindingSyncUnconfirmed`；`binding_management.go` `identity_auth.create_managed_binding`／`unlink_managed_binding` 回执作用域 | `delivery_command_receipts`、`employee_binding_facts` | **差异 7**：`registered`／`unlinked` 只证明登记命令已提交、不代表目录事实仍有效；第二库不新建管理绑定／解绑命令表，不复制 `identity_auth` 管理回执 |

## 不建表清单与候选状态

| 不建／不纳入对象 | 依据与替代 | 状态 |
|---|---|---|
| 身份凭据／令牌／一次性码、密码校验材料、会话与委托、刷新凭证族 | §6 的凭据类事实属 `identity_auth`；[D2](<#d2-归属裁决与两库隔离只补第二库不改既有基线>) 两库隔离 | 严格不建 |
| `identity_auth` 18 张目标表镜像（含 `identity_revocations`、`identity_event_inbox`、`identity_outbox`、`identity_audit_index`）、管理绑定／解绑命令表 | §6.1「不另造第二个主数据源」、总体 §11 不复制他域数据；权威在线验权仍读 `identity_auth` | 严格不建 |
| 审批／权限／任务／计量／成果跨域镜像、设备受管权威、组织目录正文／部门权限／角色镜像 | 总体 §11 数据所有权表、身份方案 §1/§3.1；域外只存稳定引用 | 严格不建 |
| 企业目录完整副本、员工敏感全文、姓名／邮箱／手机号匹配表 | §2.3 禁止按姓名／邮箱／手机号合并；数据库规范 §6 最小采集 | 严格不建，只留稳定成员键与组织单元引用 |
| 厂商原始报文、验签原始字节、上游密钥／Bearer、敏感全文日志 | API §4.2「受控收件箱最短留存」与数据库规范 §6；本库不设收件箱 | 严格不建 |
| 全局事件收件箱、逐接口命令表、第二套基线、控制面业务库或身份只读投影 | 总体 §11「不预建控制面的全局事务事件库」、数据库规范 §1、领域驱动设计规范 §5 | 严格不建 |
| 目录别名映射／多目录自动归并 | §2.3「契约未冻结前不开放该连接的自动入驻」，须权威证据、唯一性与撤销规则 | 候选默认关闭 |
| 漏送／跳号补偿队列 | §5「超期告警及补偿队列」；真实缺口径与逐连接新鲜度未定版 | 候选默认关闭 |
| 域内事务发件箱（`delivery_outbox`） | §6「发件箱同事务，至少一次投递并去重」；总体 §11 只在确有可靠投递需求时由所属域使用，信封以 API §5 为准 | 候选默认关闭 |
| `001_checkpoint.sql` 4 列历史结构、`identity_auth` 命名空间守卫、编号迁移与测试夹具路径 | 历史夹具证据，不冒充初始化入口、不反推为规范 | 历史证据，不作目标入口 |

## 事务边界与并发裁决

| 场景 | 必须同一事务成立的事实 | 并发与失败裁决 |
|---|---|---|
| 检查点读取与下一条权威日志 | 当前世代、最后确认水位、确认头摘要一致 | 每批次重新读取持久进度；权威日志位置必须大于当前水位，且不得暴露「之后仍有更小位置可见」的头；缺口／乱序 `ErrJournalGap`／`ErrJournalOrder` 阻断，不伪造停用／活跃快照 |
| 快照提交与回执匹配 | 同步事实、来源修订、`active`／核验有效期、规范化摘要与持久回执一致 | 同版本同字段返原事实不延长核验时限；旧版本拒绝、同版本异参拒绝；回执不匹配为结果未知，不推进水位、不换键补发 |
| 检查点确认（比较并推进） | 世代条件写、水位单调推进、确认与登记时点一致 | `INSERT ... ON CONFLICT DO NOTHING` 或按 `last_confirmed_position` 条件更新；行数不符即陈旧确认冲突；提交结果未知从新源读取权威头、不重发旧 ACK |
| 发布代次与序号 | 代次、序号、权威日志覆盖区间、来源引用与摘要一致 | 权威源为每个连接单调推进、不能以到达时间替代；`OPEN`→`CONFIRMED`／`ABANDONED` 一次性；漏送、跳号或来源切换先核对权威快照 |
| 首次建档与锚点 | 稳定来源键、目录成员键、内部员工引用一致 | 按稳定目录键与外部身份键串行；并发首次建档只产生一个主体；映射歧义／权威不可用不签发、不覆盖历史绑定、不自动换绑 |
| 幂等与未知结果 | 规范化请求摘要、持久回执、保留窗口一致 | 同键同参返原回执、异参拒绝；提交未知按原坐标查证，窗口未知／届满显示待核对并停止自动重放；不换键、不重发事务外副作用 |
| 撤权传播与对账 | 权威撤权引用、目标／原因／证据、传播序号与水位一致 | 权威事实属 `identity_auth`；`PENDING`→`CONFIRMED`／`FAILED`／`UNKNOWN` 一次性，仅 `CONFIRMED` 写水位；已确认撤权与权威不可用失败关闭分开记录；异步通知不替代在线验权 |
| 跨库／跨域与恢复 | 第二库本地事务；与 `identity_auth`、目录权威、任务／计量／网关无分布式事务 | 外部调用在事务外、禁止持锁调用网络；恢复后核查检查点、未决回执、传播水位与撤权记录回放，缺证则冻结敏感准入并对账；RPO/RTO 与 PITR 标「建议／待签认」 |

## 字段级中文注释契约（按库表清单逐表覆盖）

> 本节落实[数据库设计规范 V1.1](<../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1「字段行上注释（必须）」与 `DDDB-05`；不在此复制字段字典，字段类型、默认值与索引仍归 `schema.sql`。`DDDB-G1` 复核时须逐表逐字段核对下表覆盖范围与注释格式。

| 覆盖对象（4 组 8 张表） | 行上中文注释必写要素（示例口径，不是字段清单） |
|---|---|
| A `delivery_checkpoints`、`delivery_generations` | 作用域三列由可信上下文给出、不接受自报；`checkpoint_generation` 与 `generation_no`／`sequence_no`／`last_confirmed_position` 正整数、0 不作世代、序号单位；`ACTIVE`／`BLOCKED` 与 `OPEN`／`CONFIRMED`／`ABANDONED` 状态与一次性迁移；`sha256:` 摘要格式；发布／有效期／确认／登记 UTC 时点；`block_reason` 与 `confirmed_at` 条件必填；最大允许延迟与窗口由逐连接目录契约校验 |
| B `employee_binding_anchors`、`employee_binding_facts`、`organization_relation_facts` | 来源键不是员工键、禁止按姓名／邮箱／手机号合并；成员键与员工引用只存稳定引用且不建 `identity_auth` 跨库外键；`source_revision` 单调推进、旧版本／同版本异参拒绝；`active` 只表本连接绑定有效、不表未知；`verified_until` UTC 与 15 分钟试点上限标待定版；`MEMBER_OF`／`MANAGER_OF`、`OBSERVED`／`APPLIED`／`REJECTED`／`RETRACTED` 状态迁移；最小投影不用于实时验权 |
| C `delivery_command_receipts` | 幂等作用域「租户＋环境＋操作＋操作 ID」、同键同参／异参／未知裁决；`sha256:` 规范化请求摘要由服务端秘密保护；`ACCEPTED`／`APPLIED`／`REJECTED`／`UNKNOWN` 状态与 `response_code`／`receipt_ref` 条件必填；码值由平台统一错误码规范与业务契约校验；`expires_at` 保留窗口覆盖最长重试窗口但时长待签认 |
| D `revocation_propagation`、`delivery_source_refs` | `target_kind`／`reason` 与 API §4.1 枚举对齐、证据引用不能是未校验 payload；`PENDING`／`CONFIRMED`／`FAILED`／`UNKNOWN` 与 `FRESH`／`STALE`／`UNKNOWN` 状态迁移、水位与确认时点条件必填；`DIRECTORY_SNAPSHOT`／`DIRECTORY_JOURNAL`／`AUTHORITY_READBACK` 来源类型；`sha256:` 摘要、`committed_at`／`occurred_at`／`verified_until` UTC 时点与有效期、新鲜度由逐连接契约校验；权威撤权事实属 `identity_auth` |

注释格式统一为 `-- 含义和用途；取值：范围、单位、是否可空等。`：有枚举、格式、上下限、默认值或条件必填时写出影响使用的规则；未由 DDL 限定的值由哪类业务契约校验须在注释中说明；`NOT NULL`／`UNIQUE`／`CHECK` 等兜底与注释口径须一致；既有 `COMMENT ON TABLE` 保留但不能替代行上注释。按 `check_column_notes` 口径逐字段校验通过后，`DDDB-G1` 才允许把字段级基线送数据库负责人复核。

## 方案问题与协议问题登记

| 类别 | 问题 | 承接责任域 | 默认阻断 |
|---|---|---|---|
| 归属冲突 | `directory-delivery` 归 `dashu-identity` 为[两级布局 Q3](<../../archive/2026-12-28-database-service-layout/design.md#open-questions>) `:135` 送审口径，未责任域签认；[三类目录语义 Q6](<../../archive/2026-12-28-database-directory-governance/design.md#open-questions>) 长期归属亦待决 | Identity／目录责任方／运维／数据库负责人 | 不物理移动目录、不改 13 行归属登记、不新增第 14 库、不代签 `DG-G1`／`CG-G1` |
| 方案与评审稿状态 | 身份方案 §1/§6 为正式版且 2026-12-25 设计评审通过，但 API 契约未冻结、`P0-BG / REL-05` 未通过；本轮 SQL 为「评审稿，非冻结」；无第二库独立技术方案分册 | Identity／方案责任域／数据库负责人 | 不把评审稿当实施规格、不补写方案分册、不改字段与报文、不宣称结构或契约冻结 |
| 目录与历史夹具口径冲突 | 统一 `database/` 根 `<库名>.sql` 与 `check_layout.py` 登记已废弃，现行口径为 `./database/{库名}/schema.sql`；历史逻辑库名 `directory-delivery` 与现行库名 `employee_org_sync`（Schema／代码目录）需新旧名对照，归档归属登记与测试夹具路径仍用旧名；`001_checkpoint.sql` 是 `internal/` 下编号夹具 | 数据库负责人／Identity | 不恢复统一根、不改测试夹具路径、不写第二套基线、不以旧名并存伪装兼容，交 `DDDB-Q3` |
| 协议待联签 | API §2.9 目标增量标「未实现」、§4.1 与目录查询 §3.1 标「待独立审核」、§5.2 待冻结项含厂商事件与逐连接目录新鲜度；撤权授权矩阵与在线消费证据未联签 | Identity／目录责任方／权限／任务／计量／网关／审计 | 候选默认关闭、不注册写操作、不自造状态／事件类型或错误码、不勾选 `SSE-04` 类专项 |
| 门禁冲突 | `identity-db` 的 `ID-G1`–`ID-G5` 与 Q1–Q9 不变，`DG/CG/CPDB/HWDB/WEDB/KDB/MDB/MGADB-G*`、`P0-BG`／`REL-05` 均 `GATE_PENDING` 或原状态 | 各门禁承接责任域／有权发布人 | 本变更不代签、不销项、不以静态核验或隔离库执行提前放行，不勾选 Case |
| 历史证据冲突 | `001_checkpoint.sql`／`runner.go`／`source.go` 的目录侧工作库语义、`pgstore/binding_sync.go` 的 `identity_auth` 写路径、`binding_management.go` 的 026/027 候选管理与 028/029 候选迁移均属历史证据；隔离 SQL 验证不等于真实联验 | Identity／数据库负责人／验收责任域 | 不以历史实现或试点反推基线，不执行历史迁移、回填、双读、角色重授或正式空库初始化 |

## Risks / Trade-offs

- [Q3 送审归属未签认即被当成责任域结论] → 保持 13 库／7 工程标识与 12 部署单元计数，`DDDB-G1` 默认阻断，只登记差异并把签认交 `DDDB-Q1`。
- [第二库评审稿被读作第 14 个逻辑库或 `identity_auth` 基线变更] → [D2](<#d2-归属裁决与两库隔离只补第二库不改既有基线>) 与 SQL 头部同时声明只补第二库、不改第一库、不设跨库引用。
- [历史夹具被当作目标基线] → [身份方案 §6 与 checkpoint 夹具 → 设计基线映射](<#身份方案-6-与-checkpoint-夹具--设计基线映射>) 明列 7 项差异，`001_checkpoint.sql` 4 列结构、`to_regnamespace` 守卫与 `AckRef` 进程内令牌均不落库。
- [最小投影被误用于实时验权或反写身份主库] → `employee_binding_facts`／`organization_relation_facts` 注释与 `COMMENT ON TABLE` 显式限定；只读投影登记来源、水位、最大允许延迟与重建方式，权威在线验权仍归 `identity_auth`。
- [未冻结的目录新鲜度／保留窗口被写进 CHECK] → 只约束「有效期大于业务时点」等可判定关系，具体 15 分钟／24 h／30 s 类数值与最大允许延迟标「建议／待签认」并交 `DDDB-Q4`。
- [候选表未进基线造成后续加表锁与兼容窗口] → 按数据库规范 §5.2「先扩展、再兼容读写、按稳定键限批限速幂等回填、核对后切读写」，评估锁、WAL、复制延迟与中止条件；候选默认关闭。
- [作用域组合外键与索引扩大写面] → 7 条 FK 全部同 Schema 同作用域，引用侧索引由既有 `pk_`／`uk_` 前缀覆盖，不重复创建；显式 7 个索引对应真实查询／新鲜度／待办路径。
- [静态核验或隔离库执行被当作冻结或放行] → `DDDB-Q1`–`Q5`、`DDDB-G1`–`G3` 全 `GATE_PENDING`，严格校验与四制品齐全只证明材料完整，增量规格不并入 `openspec/specs/`。

## Migration Plan

1. **设计裁决（本变更，doc-only）**：完成送审归属与两库隔离、4 组 8 表与候选清单、命名／注释契约、事务与传播水位、六类冲突与门禁登记；四制品静态核验与隔离临时空库单文件执行不等于签认或冻结。
2. **归属与结构签认（`DDDB-G1`）**：Identity、目录责任方、运维、数据库负责人与安全复核 `Q3` 送审口径、8 表清单、目录／注释契约与 `DDDB-Q1`／`Q3`；期间不改 `internal/*`、既有授权配置、测试夹具路径，不宣称门禁已过。
3. **经授权的 SQL 评审稿与空库初始化**：按最终裁决已交付仍标「评审稿，非冻结」的 `database/employee_org_sync/schema.sql`；正式初始化时由 DBA 为第二库创建独立空库与所有者、收回 `PUBLIC` 连接权限、以 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 执行同一份结构，随后按白名单显式授权最小权限运行角色，应用启动不改表结构，不执行历史迁移或回填。`identity_auth` 基线不动，两库不共用连接与角色。
4. **同条件复测与门禁**：逐字段中文注释、跨库外键 0、作用域组合键、同键异参／重放反例、缺口／乱序阻断、锚点换绑反例、有效期与新鲜度、传播水位 `UNKNOWN` 与失败关闭、角色隔离与关键读写路径在隔离库复测；核对既有同域测试未回归，但不把测试夹具执行当作同条件复测结论。
5. **候选、真实联验与放行（`DDDB-G2`／`DDDB-G3`）**：候选启用、目录权威接线、私有线规联签、撤权在线消费矩阵与故障切换／PITR／RPO/RTO 实测按各自责任域另评；回退优先撤回应用流量或兼容读写，保留回执与撤权事实，不以反向脚本当数据恢复。

## 校验与工具边界

按[OpenSpec 约束 V1.0](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2，合并前本应执行 `openspec validate dashu-directory-delivery-db --strict` 与 `openspec status --change dashu-directory-delivery-db`；本轮环境明确不提供 `openspec` CLI，按用户要求不运行，只做四制品相对链接、锚点、`DDDB-01`–`DDDB-08` 与[需求与设计裁决对应](<#需求与设计裁决对应>)的静态复核，并在[实施核验记录](<#实施核验记录2026-12-29用户补齐授权>)登记工具不可用。逐字段中文行上注释按 `check_column_notes` 口径静态核对、覆盖 `database/employee_org_sync/schema.sql` 的 8 张首版表；统一 `database/` 根的 `SCHEMAS`／`SERVICES` expected 文件名、`check_refs`／`check_link`／`extra` 与输出计数属已废弃口径，不再作为门禁依据。隔离临时 PostgreSQL 空库单事务执行只作设计侧 DDL 自洽证据，隔离库执行或归档都不关闭 `GATE_PENDING` 门禁。

## 需求与设计裁决对应

| 规格要求 | 主要设计裁决 |
|---|---|
| `DDDB-01` | [D1](<#d1-单一权威与设计分层方案定归属sql-定字段>)、[身份方案 §6 与 checkpoint 夹具 → 设计基线映射](<#身份方案-6-与-checkpoint-夹具--设计基线映射>)、[方案问题与协议问题登记](<#方案问题与协议问题登记>)历史证据行 |
| `DDDB-02` | [D2](<#d2-归属裁决与两库隔离只补第二库不改既有基线>)、[Risks / Trade-offs](<#risks--trade-offs>)、[方案问题与协议问题登记](<#方案问题与协议问题登记>)归属冲突行 |
| `DDDB-03` | [D3](<#d3-精简首版表清单4-组-8-张表与候选状态>)、[库表清单](<#库表清单业务事实级不是-ddl>)、[不建表清单与候选状态](<#不建表清单与候选状态>) |
| `DDDB-04` | [D4](<#d4-目录与-sql-命名契约及历史口径差异>)、[校验与工具边界](<#校验与工具边界>) |
| `DDDB-05` | [D5](<#d5-字段级中文注释契约>)、[字段级中文注释契约](<#字段级中文注释契约按库表清单逐表覆盖>) |
| `DDDB-06` | [D6](<#d6-作用域唯一性状态与期限不变量>)、[库表清单](<#库表清单业务事实级不是-ddl>) |
| `DDDB-07` | [D7](<#d7-事务边界幂等并发与恢复>)、[事务边界与并发裁决](<#事务边界与并发裁决>) |
| `DDDB-08` | [D8](<#d8-精简敏感数据与差异门禁移交>)、[方案问题与协议问题登记](<#方案问题与协议问题登记>)、[阶段边界与门禁移交](<#阶段边界与门禁移交>) |

## Open Questions

| 编号 | 待决项 | 承接责任域 | 默认阻断 |
|---|---|---|---|
| `DDDB-Q1` | `Q3` 送审归属由 Identity／目录责任方／运维／数据库负责人复核签认；13 库／7 工程标识与 12 部署单元计数承接顺序，以及 `identity-db` 的 `ID-G1` 与 `DG-G1`／`CG-G1` 的先后 | 各服务责任人／数据库负责人／运维 | 不物理移动目录、不改归属登记、不新增第 14 库、不合并两库、不挂控制面；本变更不代签 |
| `DDDB-Q2` | 权威目录命名空间与稳定成员键证据形式、逐连接目录新鲜度与最大检测时限、漏送／跳号核对权威快照与补偿队列启用条件、只读投影重建方式 | 目录责任方／租户管理员／Identity | 超期或不可核验时受影响敏感操作失败关闭；不推断在职／离职、不自动归并多目录、补偿队列候选默认关闭 |
| `DDDB-Q3` | `directory-delivery` → `employee_org_sync` 改名与 13 库归属登记／`Q2`／`DG-G2` 的承接顺序、`001_checkpoint.sql` 与 `internal/directorycheckpoint` 测试夹具、`binding_sync*_test.go` 与新 `database/employee_org_sync/schema.sql` 的接线方式；发布代次／序号与 `source_revision` 两套坐标的长期对齐 | Identity／数据库负责人 | 不改代码测试路径、不恢复统一根、不写第二套基线、不以候选迁移编号当正式入口、不执行正式空库初始化 |
| `DDDB-Q4` | 幂等键保留窗口、核验有效期、脱敏诊断与审计留存、清理路径、RPO/RTO／PITR／主副切换一致性实测、最小权限运行角色与白名单授权证据 | 数据责任人／安全及合规／运维／数据库负责人 | 建议值标「建议／待签认」不冻结数值；不删除仍会使历史写取得准入的去重／围栏记录，不重授正式角色 |
| `DDDB-Q5` | API §2.9 目标增量、§4.1 撤权授权矩阵与适用入口在线拒绝证据、§5.2 待冻结项、逐连接事件线规与目录查询 §3.1 接口的联合签验；候选启用与真实联验放行 | Identity／目录责任方／权限／任务／计量／网关／审计／有权发布人 | 候选默认关闭、不注册写操作、不勾选 `P0-*`／`REL-*`／`BG-*` Case，不宣称契约冻结或生产放行 |

## 阶段边界与门禁移交

| 门禁 | 内容 | 销项证据 | 状态 |
|---|---|---|---|
| `DDDB-G1` | 设计冻结、`Q3` 归属与 8 表清单／目录注释契约签认、`DDDB-Q1`／`Q3`／`Q4` 裁决、SQL 评审稿复核、正式空库初始化与同条件复测 | 责任域联签、四制品相对链接与逐字段中文注释核验记录、DBA 单事务执行与角色隔离记录、隔离库作用域／组合外键／幂等／缺口乱序／换绑／新鲜度反例、既有同域测试未回归证据 | `GATE_PENDING` |
| `DDDB-G2` | 目录权威接线、候选启用与私有线规联合签验、撤权在线消费矩阵与 `ID-G*`／`DG-G*`／`CG-G*` 状态承接 | 目录责任方／Identity／权限／任务／计量／网关／审计联签、漏送与迟到事件实测、传播水位与在线拒绝证据、结构变更评审记录 | `GATE_PENDING` |
| `DDDB-G3` | 真实联验与上线放行 | 有权发布人按适用验收 Case 与上线门禁给出，含 `P0-BG`／`REL-05`、故障切换／PITR／RPO/RTO 实测与同条件复测 | `GATE_PENDING` |

**移交 ≠ 解除 ≠ 启用。** 本变更只交付设计裁决、增量规格、静态核验口径、任务清单与 SQL 评审稿；候选默认关闭，控制面公开 V1.0.10、12 部署单元、13 库／7 工程标识与相邻服务正式线规不变，增量规格不并入 `openspec/specs/`。本变更不关闭 `ID-G1`–`ID-G5`、Q1–Q9、`DG/CG/CPDB/...-G*` 或 `P0-BG`／`REL-05`。

## 后续真实联验计划（未执行）

按[04 代码组织与分层规范 §3.1](<../../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)登记六步，本变更设计阶段不执行、不勾选 `P0-*`／`REL-*`／`BG-*` Case：自动数据注册（第二库独立空库、最小角色与白名单授权、逐字段注释门禁）→ 前置流程补齐（真实目录权威快照／日志、可信连接与环境登记、`identity_auth` 在线核验入口）→ 实际业务调用（检查点推进、发布代次、绑定快照提交与回执匹配、撤权传播、来源新鲜度读回）→ 断言（同键同参原回执且不延长有效期、同键异参拒绝、跨租户与换绑拒绝、缺口／乱序阻断、`UNKNOWN` 不写成已确认、只投影获准列）→ 复测（提交未知、进程重启、漏送／迟到事件、目录不可用、退出与撤权竞争、传播水位对账）→ 收尾（清理隔离实例与证据脱敏登记，不改写正式基线或门禁状态）。

## 实施核验记录（2026-12-29，用户「补齐」授权）

**静态核验范围。** 复核[任务清单](tasks.md) 5 组 20/20 项设计裁决与静态核验任务（全部 `[x]`），逐项对照总体方案 §2/§2.0.1/§11、身份方案 §1/§6/§6.1/§6.1.1、API 协议 §0/§2.9/§4.1/§4.2/§5、数据库设计规范 §1–§7、OpenSpec 约束 §1/§2 与[计量侧最终裁决](<../../archive/2026-12-29-dashu-metering-db/prompt.md>)；本轮未编写业务代码、迁移脚本或初始化 DDL，未改 `identity_auth/schema.sql`、`internal/*`、既有授权配置、测试夹具路径、`openspec/config.yaml` 与[归档索引](<../../../../dashu-document/归档索引.md>)，未运行 `openspec` CLI（环境不可用，按用户要求不运行）。

**交付物与静态计数。** [SQL 评审稿](<../../../../dashu-identity/database/employee_org_sync/schema.sql>) `dashu-identity/database/employee_org_sync/schema.sql`：8 张首版表、101 个字段、101 条逐字段中文行上注释（无缺漏、格式含「；取值：」）、83 条 `pk_`／`uk_`／`ck_`／`fk_` 命名约束（8 主键／8 唯一／60 检查／7 组合外键）、7 个显式 `idx_` 索引、8 条 `COMMENT ON TABLE`；7 条外键全部指向 `employee_org_sync` 内同作用域父表，跨库外键与 `identity_auth` 引用计数为 0；无 `jsonb` 藏业务唯一键／授权字段／凭据，无 `COMMENT ON COLUMN` 替代行上注释，3 项候选不入库。增量规格 8 条 `DDDB-01`–`DDDB-08`、15 个 `#### Scenario`（各含 WHEN 与 THEN），`DDDB-Q1`–`Q5` 与 `DDDB-G1`–`G3` 在四制品中一致。

**隔离临时空库复核。** PostgreSQL 19 纯空库（`.tmp-directory-pgcheck`，空 `search_path`、未预装扩展）以 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f ...directory_delivery/schema.sql` 单文件执行成功：8 表／101 字段／178 条 `pg_constraint`（83 命名 + 95 `NOT NULL`）／23 个索引／7 外键／0 跨库外键，仅 1 个 Schema `directory_delivery`。正向链路覆盖 8 张表；8 类反例均按契约拒绝：错误 `sha256:` 摘要、状态与阻断理由条件必填、跨作用域组合外键、同一成员键指向第二主体、同一来源键换绑、同键复用异参、零值水位冒充已确认、来源引用引用不存在代次。该结果只是设计侧语法与依赖自洽证据，不是 `TASK_TEST_*`／`GATEWAY_TEST_*` 同条件复测，不构成 `DDDB-G1` 销项、正式建库、授权或结构冻结。临时实例已以 `pg_ctl stop -m fast` 停止；`.tmp-directory-pgcheck` 目录删除受 safe-delete 守卫 `--file parameter is required` 阻挡，未绕过删除守卫。

**阶段边界。** `DDDB-Q1`–`DDDB-Q5`、`DDDB-G1`–`DDDB-G3` 与既有 `ID-G1`–`ID-G5`、Q1–Q9、`DG/CG/CPDB/...-G*` 仍为待决／`GATE_PENDING`；正式空库初始化、角色隔离与白名单授权、目录权威接线、候选启用、私有线规联签、真实联验与放行仍由责任域承接。SQL 仍标「评审稿，非冻结」，严格校验替代、四制品齐全与隔离执行都不代表责任域联签、结构冻结、契约冻结、真实联验或生产放行。

## OpenSpec CLI 复核补记（2026-12-29，追加证据，不改写历史行）

**本节只追加后续复核证据。** 上文 `:229`／`:270` 的「本轮环境明确不提供 `openspec` CLI，按用户要求不运行，只做静态复核」属当时实施事实，作为历史证据保留不改；复核订正的只是当时「环境不可用」的判断与命令 ID，不回填、不改写既有计数、改名裁决与静态核对结论。

**实测：** `/Users/zouqifeng/.volta/bin/openspec` 为 2.4.2、可用；`openspec validate 2026-12-29-dashu-directory-delivery-db --strict` 返回 `has issues`、退出码 1，只有 1 条 WARNING（`directory-delivery-db/spec.md` 的 `DDDB-01` 需求文本 >500 字符，建议移入 Scenario 或拆分），无 ERROR；`openspec status --change 2026-12-29-dashu-directory-delivery-db` 为 4/4 制品齐全。上文 `:229` 的 `dashu-directory-delivery-db` 不是有效 change ID，正确 ID 为完整目录名 `2026-12-29-dashu-directory-delivery-db`（`validate` 与 `status --change` 均用此 ID）。**严格校验仍为未通过（exit 1），不写成「校验通过」**；1 条 WARNING 登记由 `DDDB-G1` 承接，不改 `GATE_PENDING` 状态、不勾验收 Case。同批 `2026-12-29-dashu-rd-db`／`2026-12-29-dashu-artifact-service-db` 的 `validate --strict` 同为 exit 1（各 2 条 WARNING）、`status` 同为 4/4，一并统一口径；`归档索引.md` 三条活跃变更条目的「严格校验工具环境不可用已登记」同样作当时实施记录保留，另以索引补记登记。

**边界：** 本补记只订正文档证据口径，未修改 `database/employee_org_sync/schema.sql`、增量规格、任务清单、正式方案／API／规范与门禁状态；隔离库单事务加载与反例只证明 DDL 自洽，不构成同条件复测、结构冻结、契约冻结或放行。`DDDB-Q1`–`DDDB-Q5`、`DDDB-G1`–`DDDB-G3` 与既有 `ID-G1`–`ID-G5` 仍为待决／`GATE_PENDING`。

## 评审复核补记（2026-12-29，P1 结构冲突待决登记，doc-only，不改历史行与 DDL）

**本节只追加后续复核证据与待决登记。** 上文 `:95`／`:272`／`:274`／`:282` 的改名裁决、静态计数、隔离执行记录与 CLI 复核补记均属当时实施事实，作为历史证据保留不改；本补记不改 `DDDB-Q1`–`Q5`／`DDDB-G1`–`G3` 待决项与门禁表正文，不改 `GATE_PENDING` 状态，不勾验收 Case。

**P1 结构冲突（交 `DDDB-Q3`／`DDDB-G1` 裁决，裁决前不改 DDL）。** `dashu-identity/database/employee_org_sync/schema.sql:191` 的 `uk_employee_binding_facts_subject_employee UNIQUE (tenant_id, environment_ref, connection_id, provider_subject_id, employee_id)` 把「一来源键＋一员工」永久锁成单行，与 `:190` 主键含 `source_revision`、本文 `:119` 库表清单与 D6 `:73` 的业务唯一键「作用域＋来源键＋来源修订」及「由锚点组合外键禁止换绑」、`:174` 字段注释的「排序与去重坐标，旧版本／同版本异参拒绝」、API 协议 §2.9 的 `source_revision` 语义，以及 D3 `:51` 的同步事实最小投影口径冲突。隔离 PG 19 空库实测：同一 `subj1/emp1` 写入 `source_revision=2`（改用新 `generation_no`／`sequence_no` 排除 `uk_employee_binding_facts_generation` 干扰）报 `duplicate key value violates unique constraint "uk_employee_binding_facts_subject_employee"`，落库只剩 revision=1 一行；对照 `organization_relation_facts` 同键 revision=1/2 两行均可写；换绑到 `emp2` 由 `fk_employee_binding_facts_anchor`（`:207`）以 `violates foreign key constraint` 拒绝。故该唯一键冗余且阻断按 `source_revision` 推导的合法新修订事实，属需责任域裁决的结构层 P1，结构层无 P0，不能判为「无需调整」。

**A 方向可行性补证（隔离实例，事务内验证后回滚，实例已停止）。** 在事务内 `ALTER TABLE ... DROP CONSTRAINT uk_employee_binding_facts_subject_employee` 后，7 条组合外键数量不变，`fk_employee_binding_facts_anchor` 仍有效：组合外键要求的是**被引用侧**唯一索引，由 `uk_employee_binding_anchors_subject_employee`（`schema.sql:146`）提供，与事实表这条唯一键无关。同一 `subj1/emp1` 的 revision=1/2 两行可写、换绑 `emp2` 仍被该组合外键拒绝，事实表保持 2 行／1 个 `employee_id`；命名约束 83→82（唯一 8→7）、索引 23→22，其余表、字段、注释、索引与 schema 级 REVOKE 均不变。

**两个裁决方向（复核建议 A，不代裁决）。** 方向 A：删该唯一键，换绑由锚点组合外键兜住，由 `DDDB-G1` 重跑反例与计数证据；计数订正按「追加补记、不改写历史行」口径处理 `:95`／`:272` 与 `归档索引.md:62` 的静态计数表述，不覆盖原始实施核验行。方向 B：若确认为「当前态单行表」，须改主键去掉 `source_revision`、补 `updated_at` 与可重复状态迁移口径、说明多修订由 `delivery_generations`／`delivery_source_refs` 承载并改写相关字段注释；与现有一次性 `sync_state` 迁移及 `organization_relation_facts` 多修订口径不符，改动显著更大，不建议。

**P2 表述／证据差（登记即可）。** `:274` 实施核验记录仍写 `...directory_delivery/schema.sql` 与「仅 1 个 Schema `directory_delivery`」，`:15` 仍写夹具建 `directory_delivery.binding_checkpoint`，实测夹具为 `employee_org_sync.binding_checkpoint`（4 列，与基线 `delivery_checkpoints` 不同名）；`:95` 已登记改名裁决、`DDDB-Q3` 已承接夹具接线，属历史证据表述未同步。CLI 不可用口径已由 `:282` 补记订正，不再列为待办。按「归档历史证据保留」口径登记，不回写已归档材料。

**边界：** 本补记只做 doc-only 登记，未修改 `database/employee_org_sync/schema.sql`、增量规格、任务清单、正式方案／API／规范、测试夹具路径与门禁状态；未执行正式空库初始化或同条件复测。`DDDB-Q1`–`DDDB-Q5`、`DDDB-G1`–`DDDB-G3` 与既有 `ID-G1`–`ID-G5` 仍为待决／`GATE_PENDING`；隔离实例单事务加载与反例只证明 DDL 自洽，不构成责任域联签、结构冻结、契约冻结或放行。

## 归档记录（2026-12-29）

**命令与输出。** 用户授权归档本变更，走 `openspec-archive-change` 流程：`list --json` 确认 root 与 change，`status --json` 为 4/4 制品 `done`、`list --json` 为 20/20 任务 complete，`instructions archive --json` 无 context／guidance／lifecycle，归档目标 `openspec/changes/archive/2026-12-29-dashu-directory-delivery-db` 空闲。Delta 规格 `specs/directory-delivery-db/spec.md` 只有 8 条 ADDED Requirements、主规格不存在，按本变更 D8／阶段边界「增量规格不并入 `openspec/specs/`」与上一轮归档先例选择**不同步**；执行 `openspec archive 2026-12-29-dashu-directory-delivery-db --skip-specs -y`，输出 `Task status: ✓ Complete`／`Skipping spec updates (--skip-specs flag provided)`、`proposal.md` 的 Why 超 1000 字符为 non-blocking warning、退出码 0。归档前 `validate --strict` 仍为 `has issues`／退出码 1（1 条 WARNING `DDDB-01` 文本 >500 字符、0 ERROR），不拆分规格需求文本，由 `DDDB-G1` 承接；`openspec/specs/` 仍只有 `control-panel-api-contract` 与 `workflow-definition-api`。

**层级迁移与改指（CLI 未自动做）。** 归档目录加深一级后四制品 90 条含路径相对链接全部失效，按统一规则给 `../` 前缀各加一级（`design.md` 29／`proposal.md` 25／`specs/directory-delivery-db/spec.md` 10／`tasks.md` 18／`prompt.md` 8），迁移后 127 条相对链接／57 个锚点 0 失效、37 条纯锚点链接不变。`openspec/changes/archive/2026-12-29-unify-artifact-identifier/` 四制品中 6 条指向本 change 的路径改指归档目录后 0 失效；`dashu-document/归档索引.md` `:62` 标题去掉「活跃变更」、路径改指归档目录并追加归档登记，`:63` 补记的 `design.md:229` 引用同步改指。

**边界。** 归档只移动目录、迁移链接与追加登记，未修改 `dashu-identity/database/employee_org_sync/schema.sql`（SHA-256 仍为 `f4415b0e…`）、增量规格、任务清单、正式方案／API／规范、测试夹具路径与门禁状态。`DDDB-Q1`–`DDDB-Q5`、`DDDB-G1`–`DDDB-G3` 与既有 `ID-G1`–`ID-G5` 全为待决／`GATE_PENDING`；P1 结构冲突仍交 `DDDB-Q3`／`DDDB-G1` 裁决、裁决前不改 DDL，候选默认关闭、增量规格未并入 `openspec/specs/`，SQL 仍标「评审稿，非冻结」。归档 ≠ 解除 ≠ 启用，不代表责任域联签、结构冻结、契约冻结、同条件复测、真实联验或放行；归档不关门禁。
