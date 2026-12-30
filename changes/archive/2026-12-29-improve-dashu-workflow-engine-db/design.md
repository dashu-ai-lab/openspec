# Design

## Context

动机见 [proposal.md](proposal.md#why)，要求见[增量规格](specs/workflow-engine-db-conformance/spec.md)；本文只记录形成整改方案所需的现状证据、约束与技术裁决。

- [评审结论](prompt.md)以隔离 PostgreSQL 两个独立空库分别 `--single-transaction -v ON_ERROR_STOP=1 -f` 加载并跑 12 组反例，运行库 6 表/99 字段/122 约束/23 索引/6 外键，对象库 1 表/9 字段/15 约束/2 索引/0 外键，静态合计 7 表/108 字段/108 条行上中文注释/59 命名约束/11 显式索引/6 组合外键/7 `COMMENT`、跨库外键 0，与[归档设计实施核验记录](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#实施核验记录2026-12-29apply-阶段>) `:193-195` 逐项吻合，DDL 层无 P0。12 组反例后实例已停止，仓库文件未改动。
- 唯一权威依次为[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §11、[工作流引擎技术方案 V1.0](<../../../dashu-document/01-技术方案/大树工作流引擎技术方案-正式版-V1.0.md>) §5.6.2/§7.4（含「同域内以作用域组合外键防止跨环境引用」「研发阶段不要预建分区或 GIN 索引」与 `:1081-1085` 的事实级字段示例）、[数据库设计规范 V1.1](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §3 `:29-30`／§4、[归档设计](<../archive/2026-12-29-dashu-workflow-engine-db/design.md>) D2/D5/D6/D8 与[OpenSpec 约束 V1.0](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2；[评审结论](prompt.md)只作证据、不作新权威，[归档增量规格](<../archive/2026-12-29-dashu-workflow-engine-db/specs/workflow-engine-db/spec.md>) `WEDB-06`／`WEDB-08` 仍为既有要求。
- 实测 P1-1：[运行库 SQL](<../../../dashu-workflow-engine/database/workflow_execution/schema.sql>) `:141` 的 `uk_node_execution_scope_id` 为 3 列唯一，`:194` 的 `fk_node_invocation_node` 与 `:242` 的 `fk_run_event_node` 只校验 `(environment_ref, tenant_id, node_execution_id)`；可写入「`run_id`=运行 B、`node_execution_id` 属运行 A」的调用行与事件行；`node_invocation` 无 `run_id` 外键，幽灵 run＋有效 `node_execution_id` 同样可写，跨租户与幽灵 run 只在 `node_execution`／`run_event` 等有运行外键的表被 `fk_node_execution_run`／`fk_run_event_run` 拒绝。实测 P1-2：[对象库 SQL](<../../../dashu-workflow-engine/database/workflow_checkpoint_objects/schema.sql>) `:48-53` 只有 `pk_checkpoint_object (environment_ref, tenant_id, checkpoint_id)`，同一 `key-v1` 同一 12 字节 nonce 写入两个 `checkpoint_id` 成功，而注释 `:42` 明写「每次写入重新生成，不复用」。
- P2 观察（不判缺陷）：`workflow_run.checkpoint_id`（运行库 `:68-69`）可指向不存在的检查点；`ck_node_execution_succeeded_result`（`:149`）只拒「SUCCEEDED＋失败码＋无输出」；`run_event.state`（`:225-226`）「仅状态类型填写」无 DDL 兜底；序号/纪元跨行单调由应用条件写承担；对象库按 `created_at` 清理无索引（`enable_seqscan=off` 仍 Seq Scan）；引擎两库无 REVOKE/RLS/角色授权属现状而非全批惯例（同批 12 份代码目录评审稿中 10 份同样无 RLS，任务中心 `task_material`／`task_runtime` 两份按域要求启用 14 条 RLS 策略）。
- 落地边界（已登记，非 DDL 缺陷）：代码侧 SQL 表名与基线一致、字段名系统性不同（评审列 10 项／9 个不同名、按出现次数 11 处；`event_seq` 在 `workflow_run`:63、`kind` 在 `run_operation`:303 已存在属按表错位，探针另有 `resume_checkpoint_id`／`result_write_started`／`result_write_digest` 未计入，去重后至少 12 个不同列名与基线按表不符），[代码探针](<../../../dashu-workflow-engine/internal/infrastructure/postgres/read_sql.go>) `:36-44` 报 `column "resume_checkpoint_id" does not exist`。方案 §7.4 `:1081-1085` 与基线只有部分字段名一致（`env_ref`／`path_ref`／`status`／`error_code` 对 `environment_ref`／`iteration_path_key`／`state`／`failure_code`），按[归档设计库表清单](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#库表清单业务事实级不是-ddl>) `:51`「最终以两库 SQL 及从 SQL 提取的评审字典为准」，字段名不要求取自方案；代码是历史 `migrations/001`–`006` 试点命名；[归档设计](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#方案问题与协议问题登记>) `:126` 明确「不用历史迁移／回填／双读反推基线」，`migrations/` 已删除。文件名 `schema.sql` 符合[归档索引](<../../../dashu-document/归档索引.md>) `:55` 与[归档设计](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#正式入口命名约定变更2026-12-29-用户裁决>) `:201` 的后续裁决，`:191` 的 `<库名>.sql` 属归档历史证据保留。
- `WEDB-Q1`–`WEDB-Q4` 仍待决（`WEDB-Q1` 为设计侧用户裁决、非责任域联签），`WEDB-G1`–`WEDB-G3` 三行 `GATE_PENDING`；本工作区不含 `dashu-ai-services`、统一 `database/` 根、`check_layout.py`、`grants/` 或从 SQL 提取的评审字典。归档四件套与台账作历史证据不改。

## Goals / Non-Goals

**Goals:**

- 把[评审结论](prompt.md)的 2 项 P1 完整性/安全兜底缺口、4 项 P2 观察、清理索引顺序与落地边界，收敛为 `IWEDB-01`–`IWEDB-08` 可判定要求与按顺序可复验的任务。
- 明确「哪些补 DDL 兜底、哪些只登记裁决、哪些保持不动」，并给出每项的静态计数、catalog 与隔离实例反例复验方式，含计数差的影响登记。
- 保持「评审稿，非冻结」阶段边界：不改归档材料、不解除门禁、不把严格校验或隔离实例自洽当放行、不在 `WEDB-G1` 前接线。

**Non-Goals:**

- 本轮 `propose` 不改任何 SQL、设计、规格、索引、台账或 Go 代码；不编写业务代码、迁移或回填；不执行正式空库初始化或 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测。
- 不改写[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>)、[引擎技术方案 V1.0](<../../../dashu-document/01-技术方案/大树工作流引擎技术方案-正式版-V1.0.md>)、[数据库设计规范 V1.1](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)、[归档索引](<../../../dashu-document/归档索引.md>)与归档四件套；不在设计文档维护第二份手写字段字典或评审字典。
- 不代责任域裁决 `WEDB-Q3`／`WEDB-Q4`，不冻结结构或契约、不启用候选围栏、不新增第 14 库、不改 `SERVICES`／`check_layout.py`／`grants/`／部署配置、不勾选验收 Case；增量规格不并入 `openspec/specs/`。

## Decisions

### D1 唯一权威与整改分层：DDL 兜底、裁决登记、正向保持三层

以第一节列出的方案、规范、归档设计与[OpenSpec 约束 V1.0](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 为唯一基准，[评审结论](prompt.md)只作证据。按证据强弱分三层：**可即时补的 DDL 兜底**（P1-1 组合外键覆盖 `run_id`、P1-2 `UNIQUE (key_ref, nonce)`，均由规范 §3 `:29-30` 明文要求且有实测反例）；**须裁决的登记项**（P2 权威指向与契约校验项、`WEDB-Q3` 保留窗口/清理计划、`WEDB-Q4` 密钥域与角色隔离证据、评审字典跨仓同步、基线↔Go 接线）；**已正向验证并保持的维度**（双摘要、`purpose/release_ref`、`lease_pair`、纪元/序号边界、`uk_run_operation_decision`、payload/nonce/密文 CHECK、命名口径、门禁状态）。**取舍／备选：** 备选「按评审结论把 P2 也写成 FK/CHECK/索引」越过 `WEDB-G1` 且违反[归档设计 D6](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#d6-作用域业务唯一性与纪元序号不变量>)「由业务契约校验」分工；备选「因是评审稿而全部只登记不改」把 GCM nonce 复用与同租户跨运行误关联留在基线上，违反规范 §3，故都不选。

### D2 P1-1：被引用侧唯一键与两条外键同步覆盖 run_id

把 `uk_node_execution_scope_id` 扩为 `UNIQUE (environment_ref, tenant_id, run_id, node_execution_id)`，`fk_node_invocation_node` 与 `fk_run_event_node` 同步改为 4 列同序引用该唯一键；被引用侧唯一索引由约束自动创建，运行库 catalog 索引总数 23 不变。`run_event.node_execution_id` 可空、`run_id` 非空，默认 `MATCH SIMPLE` 下仅节点级事件参与节点外键校验，运行级仍由 `fk_run_event_run` 闭合，语义不变。现状 `node_invocation` 无 `run_id` 外键，实测「幽灵 run＋有效 `node_execution_id`」可写入；4 列组合外键同时闭合该缺口，无需另建 `fk_node_invocation_run`。按规范 §3 `:30`「外键不会自动创建引用侧索引」，把 `idx_node_invocation_node` 列序复核为 `(environment_ref, tenant_id, run_id, node_execution_id, state)`、`idx_run_event_node` 复核为 `(environment_ref, tenant_id, run_id, node_execution_id)`（各仍为既有 11 个显式索引之一，仅列序变化），`idx_node_invocation_run` 保持原状以覆盖按运行查调用。**取舍／备选：** 只改两条外键而不扩被引用侧唯一键会触发 `there is no unique constraint matching given keys`；用 CHECK 或应用先查再插代替违反 §3 `:29`；把 `node_execution_id` 改 `NOT NULL` 破坏节点级/运行级事件区分，故都不选。**复验：** 同租户跨运行误关联与 `node_invocation` 幽灵 run 均被新增 4 列组合外键拒、跨租户仍由既有节点外键拒、可空节点级事件仍可写；6 组合外键、跨库外键 0、7 表/108 字段不变。

### D3 P1-2：全局密钥域 nonce 唯一兜底，不减弱到作用域版本

在 `checkpoint_object` 补命名约束 `uk_checkpoint_object_nonce UNIQUE (key_ref, nonce)`：`key_ref` 是密钥版本引用而非密钥正文，`WEDB-Q4` 的密钥域尚未签认，因此取覆盖「同一密钥版本全局」的最强且密码学正确的兜底；含 env/tenant 的作用域版本在密钥跨租户共享时仍允许同密钥 nonce 复用，全局 `UNIQUE (nonce)` 又会在不同密钥下误拒。DDL 只做兜底，nonce 仍由应用每次写入重新生成，`ck_checkpoint_object_nonce`（12 字节）与 `ck_checkpoint_object_ciphertext_size`（1–1048576 字节）不变，密钥不入数据库或日志。该约束使命名约束 59→60、对象库 catalog 索引 2→3（约束自带唯一索引），显式 `idx_`/`uk_` 索引仍为 11；由 `WEDB-Q4` 密钥管理签认，签认前不减弱，若将来确证密钥按租户隔离再另立变更评估放宽。**取舍／备选：** 备选「只靠注释与应用重新生成」违反 §3 `:29`「必须用 UNIQUE/CHECK 等约束兜底；不能只在应用先查再插」；备选「作用域窄化」保留密码学禁忌；备选「新增密钥表/生成函数在库内发 nonce」违反[归档设计 D8](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#d8-精简敏感数据保留与恢复>)「密钥由受控配置注入」，故都不选。全局唯一冲突带来的跨租户存在性提示不构成授权，角色隔离仍由 `grants/` 与 `WEDB-Q4`／`WEDB-G1` 承接。

### D4 P2：权威指向、契约校验项与角色隔离证据只登记

登记三项待决：`workflow_run.checkpoint_id` 注释称「另库对象身份」而同库 `run_checkpoint` 与另库 `checkpoint_object` 用同一 ID，需先明确权威指向与「对象先写、元数据后提交」顺序，再定是否加同库 FK；`ck_node_execution_succeeded_result`、`run_event.state` 取值域与序号/纪元跨行单调属[归档设计 D6](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#d6-作用域业务唯一性与纪元序号不变量>)「由业务契约校验」的分工，列成契约校验项清单而不补 CHECK；引擎两库无 REVOKE/RLS 属现状而非全批惯例（同批 12 份中任务中心两份按域要求启用 RLS），方案 §7.4「专用对象角色只读追加、运行元数据角色不可直接读取对象表」由 `grants/` 与 `WEDB-Q4`／`WEDB-G1` 承接。**取舍／备选：** 备选「立即补同库 FK/CHECK/RLS」在权威指向未决前可能锁死对象先写顺序，且把「无授权」写成 DDL 强制越过分阶段门禁；备选「判为 P0 缺陷」与[评审结论](prompt.md)的 DDL 层无 P0 结论冲突，故都不选。

### D5 清理索引在保留窗口与执行计划之后

对象库按 `created_at` 清理无索引（`enable_seqscan=off` 仍 Seq Scan）登记为 `WEDB-Q3` 待决；按规范 §4「组合索引按作用域、过滤和排序实测」「无依据不预分区」与方案 §7.4「研发阶段不要预建分区或 GIN 索引，先验证实际执行量与查询计划」，须先给保留窗口、执行量与代表性数据下的 `EXPLAIN` 计划再评估清理索引，不预建分区/GIN/清理索引，不改 11 个显式索引清单、不冻结时长或容量数值。**取舍／备选：** 备选「立即补 `created_at` 索引」缺执行量证据且与 `WEDB-Q3` 未决状态冲突；备选「预分区/GIN」被方案明令禁止，故都不选。

### D6 落地边界与门禁顺序：先 DDL 兜底、后裁决登记、再签认复测与接线

代码侧至少 12 个不同列名差异、[代码探针](<../../../dashu-workflow-engine/internal/infrastructure/postgres/read_sql.go>)报错、`migrations/` 删除与文件名裁决按[归档设计](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#方案问题与协议问题登记>) `:126` 与[正式入口命名约定变更](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#正式入口命名约定变更2026-12-29-用户裁决>) `:201` 登记为阶段边界，不以历史迁移/回填/双读反推基线，不改 Go 代码、不启用候选、不把评审稿改回 `<库名>.sql`。顺序固定为「两处 P1 整改＋注释/字典同步 → P2、`WEDB-Q3`／`WEDB-Q4` 裁决登记 → `WEDB-G1` 同条件复测、结构冻结、`grants/` 授权 → 再谈基线↔现有 Go 实现接线」；未签认不并入统一入口、不执行空库初始化、不改 `SERVICES`／`check_layout.py`／`grants/`／部署配置。**取舍／备选：** 备选「先改 Go 代码接线再补签认」与[OpenSpec 约束 V1.0](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2「发现冲突先确认，不得以实现反推规范」冲突；备选「用严格校验/隔离实例自洽充当同条件复测」混淆证据性质，故都不选。

### D7 注释/评审字典同步与证据性质

约束语义变更后同步 `run_id`／`node_execution_id`／`key_ref`／`nonce` 等字段正上方中文 `--` 注释，维持[归档设计 D5](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#d5-字段级中文注释契约>)的「含义和用途；取值：范围、单位、是否可空等」与 `check_column_notes` 逐字段口径，108 字段/108 注释一一对应，不以 `COMMENT ON COLUMN` 替代；从 SQL 提取的评审字典不在本工作区，跨仓同步登记为 `WEDB-Q4`／`WEDB-G1` 承接，不另写第二份字典。`openspec validate improve-dashu-workflow-engine-db --strict`、4/4 制品、任务清单、相对链接复核与隔离实例反例只证明材料完整与 DDL 自洽，不等于 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、责任域联签、结构冻结、契约冻结、真实联验或放行。

## Risks / Trade-offs

| 风险 | 缓解 |
|---|---|
| 组合外键扩列后误伤运行级事件或产生锁/写放大 | 保持 `MATCH SIMPLE` 与可空 `node_execution_id`，引用侧索引按 §3 `:30` 复核并以同租户跨运行、跨租户、幽灵 run、可空四类反例复验；catalog 索引总数 23 不变 |
| `UNIQUE (key_ref, nonce)` 被误读为密钥入库或跨租户授权 | 只存密钥版本引用，密钥由受控配置注入；全局唯一冲突不构成读权，`grants/` 与 `WEDB-Q4`／`WEDB-G1` 角色隔离证据另行承接 |
| 命名约束 59→60、对象库索引 2→3 被当作结构漂移或归档计数失配 | 在[差异登记与门禁移交](#差异登记与门禁移交)与任务里显式登记计数差及成因，7 表/108 字段/108 注释/11 显式索引/6 组合外键/7 `COMMENT`/跨库外键 0 不变，归档四件套正文不改 |
| P2 观察项被误判为必改缺陷，进而补同库 FK/CHECK/RLS 或清理索引 | 按 D4/D5 只登记权威指向、契约校验项、`WEDB-Q3` 执行计划与角色隔离证据归属，裁决前不改 DDL、不预建分区/GIN |
| 代码侧至少 12 个不同列名差异被当作「改基线去适配 Go」的理由 | 按 D6 与[归档设计](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#方案问题与协议问题登记>) `:126` 登记为阶段边界，接线留到 `WEDB-G1` 之后另立变更 |
| 评审字典跨仓同步被写成已落地或另生成第二份字典 | 本工作区不含字典，只登记 `WEDB-Q4`／`WEDB-G1` 承接与默认阻断，`check_column_notes` 口径不变 |
| 严格校验/隔离实例反例被当作 `WEDB-G1` 销项或放行证据 | 按 D7 明示证据性质，`WEDB-Q1`–`Q4`、`WEDB-G1`–`G3` 保持待决／`GATE_PENDING`，增量规格不并入 `openspec/specs/` |

## Migration Plan

1. **提案阶段（本轮，doc-only）**：交付 `proposal.md`、`specs/workflow-engine-db-conformance/spec.md`、`design.md`、`tasks.md`；执行 `openspec validate improve-dashu-workflow-engine-db --strict` 与 `openspec status --change improve-dashu-workflow-engine-db`，复核 4/4 制品、要求/场景与相对链接；不改 SQL、归档材料与台账。
2. **两处 P1 整改（经后续阶段授权实施）**：按 D2/D3 扩 `uk_node_execution_scope_id` 与两条组合外键、复核引用侧索引列序、补 `uk_checkpoint_object_nonce` 并按 D7 同步行上注释；以隔离临时空库两库单文件单事务执行、catalog 计数与「同租户跨运行误关联」「同密钥 nonce 复用」正反例验证，登记 59→60、对象库 2→3 计数差。**实施形态：** 只直改两份 `schema.sql` 基线正文后在全新空库重新单文件初始化，不是在线 `ALTER TABLE ... ADD CONSTRAINT` 升级脚本；已有试点库的历史脏数据会使 `ADD CONSTRAINT` 失败，故不写升级脚本、不做回填，与 [D6](<#d6-落地边界与门禁顺序先-ddl-兜底后裁决登记再签认复测与接线>)「不执行历史迁移／回填」口径一致。
3. **裁决登记（不改结构）**：把 P2 权威指向与契约校验项、`WEDB-Q3` 保留窗口/执行计划、`WEDB-Q4` 密钥域与角色隔离证据、评审字典跨仓同步、基线↔Go 接线写入承接清单；不补同库 FK/CHECK/RLS、不补清理索引、不改门禁状态。
4. **归属签认与同条件复测（阻断项）**：由引擎服务、数据库负责人与安全/运维责任域裁决 `WEDB-Q3`／`WEDB-Q4`，补 `grants/`／角色隔离证据，按 `WEDB-G1` 用 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 复测注释覆盖、组合外键、唯一兜底、事件水位、幂等与恢复；反例可整理为 CI 夹具但不勾选验收 Case。
5. **回退与放行边界**：评审稿从未进入生产，两处 P1 整改的回退即撤回未签认的 DDL 修订并保留归档历史证据，不写反向脚本作为数据恢复；结构冻结后基线↔现有 Go 实现接线另立变更，真实联验与上线放行仍由有权发布人按 `WEDB-G2`／`WEDB-G3` 与适用验收 Case 给出。

## 差异登记与门禁移交

| 类别 | 差异／整改 | 承接 | 默认阻断 |
|---|---|---|---|
| P1 完整性（补 DDL） | `uk_node_execution_scope_id` 3→4 列、`fk_node_invocation_node`／`fk_run_event_node` 含 `run_id`，一并闭合 `node_invocation` 幽灵 run 引用，引用侧索引列序复核 | `IWEDB-02`／D2／`WEDB-G1` | 不改 7 表/108 字段/6 组合外键/跨库外键 0，不引入触发器或跨库引用 |
| P1 安全兜底（补 DDL） | 取全局密钥域 `uk_checkpoint_object_nonce UNIQUE (key_ref, nonce)`；含 env/tenant 的作用域版本（密钥跨租户共享时仍可复用）与全局 `UNIQUE(nonce)`（不同密钥下误拒）均否决并登记为 `WEDB-Q4` 签认备选；命名约束 59→60、对象库 catalog 索引 2→3 | `IWEDB-03`／D3／`WEDB-Q4` | 密钥不入库、签认前不减弱到作用域版本、不改 12 字节/1 MiB CHECK、不改 `grants/` 或密钥注入方式 |
| 注释与字典（同步/登记） | 行上中文注释随约束语义同步；评审字典跨仓同步只登记 | `IWEDB-04`／D7／`WEDB-Q4`／`WEDB-G1` | 不生成第二份字典、不改 `check_column_notes` 口径、不以 `COMMENT ON COLUMN` 替代 |
| P2 登记项 | `checkpoint_id` 权威指向、契约校验项、角色隔离证据、引擎两库无 REVOKE/RLS 属现状（非全批惯例） | `IWEDB-05`／D4／`WEDB-Q4` | 不补同库 FK/CHECK/RLS、不改 `grants/`、不宣称专项验收完成 |
| 清理索引 | `created_at` 清理 Seq Scan、保留窗口与执行计划待决 | `IWEDB-06`／D5／`WEDB-Q3` | 不预建分区/GIN/清理索引，11 个显式索引清单不变 |
| 落地边界 | 代码侧至少 12 个不同列名差异、探针报错、`migrations/` 删除、`schema.sql` 后续裁决 | `IWEDB-07`／D6 | 不用历史迁移/回填/双读反推基线，不改 Go 代码、不并入统一入口、不执行空库初始化 |
| 门禁与台账 | `WEDB-Q1`–`Q4`、`WEDB-G1`–`G3`、13 库/7 工程标识/12 部署单元、验收 Case | `IWEDB-08`／D6 | 全待决／`GATE_PENDING`，归档四件套与台账结论不改，增量规格不并入 `openspec/specs/` |

**移交 ≠ 解除 ≠ 启用。** 本变更不改动既有 `DG/CG/ID/CPDB/HWDB/WDDB/KDB/RDB/MDB/TDB/WEDB-*` 门禁状态、`WEDB-Q1` 送审归属、候选围栏默认关闭、`SERVICES`／`check_layout.py`／`grants/`／部署配置与控制面公开 V1.0.10 状态。

## 需求与设计裁决对应

| 要求 | 设计裁决 | 复验方式 |
|---|---|---|
| `IWEDB-01` | [D1](<#d1-唯一权威与整改分层ddl-兜底裁决登记正向保持三层>)、[D5](<#d5-清理索引在保留窗口与执行计划之后>) | 静态计数与归档 `:193-195` 对照、隔离实例 catalog、既有正反例清单 |
| `IWEDB-02` | [D2](<#d2-p1-1被引用侧唯一键与两条外键同步覆盖-run_id>) | 4 列唯一/外键与引用侧索引列序核对、同租户跨运行／`node_invocation` 幽灵 run／跨租户／可空语义反例组 |
| `IWEDB-03` | [D3](<#d3-p1-2全局密钥域-nonce-唯一兜底不减弱到作用域版本>) | 同密钥同 nonce 被拒、不同密钥/nonce 可写、字节数与密文大小 CHECK 反例 |
| `IWEDB-04` | [D7](<#d7-注释评审字典同步与证据性质>) | 108/108 行上注释与 `check_column_notes` 口径、跨仓字典登记清单 |
| `IWEDB-05` | [D4](<#d4-p2权威指向契约校验项与角色隔离证据只登记>) | 幽灵 `checkpoint_id` 与契约校验项清单、`WEDB-Q4` 承接条目 |
| `IWEDB-06` | [D5](<#d5-清理索引在保留窗口与执行计划之后>) | Seq Scan 现状、`WEDB-Q3` 待决登记与 11 显式索引清单 |
| `IWEDB-07` | [D6](<#d6-落地边界与门禁顺序先-ddl-兜底后裁决登记再签认复测与接线>) | 至少 12 个不同列名差异与探针报错对照、命名裁决与归档历史证据清单 |
| `IWEDB-08` | [Goals / Non-Goals](<#goals--non-goals>)、[Migration Plan](<#migration-plan>)、[阶段边界与门禁移交](#阶段边界与门禁移交) | 严格校验、4/4 制品、门禁状态与 `openspec list --specs` 输出对照 |

## 实施核验记录（2026-12-29，apply 阶段，两处 P1 整改与裁决登记，评审稿非冻结）

**授权边界：** `/opsx:apply` 视为对[Migration Plan](<#migration-plan>)第 2 步两处 P1 整改、第 3 步裁决登记与[评审结论](prompt.md)优先级动作列表的实施授权，作用于两份 `schema.sql` 评审稿正文、行上中文注释与本变更活动材料；不是 `WEDB-Q3`／`WEDB-Q4` 责任域签认，`WEDB-G1`–`G3` 三行 `GATE_PENDING` 不变，归档四件套、正式规范、方案、API 契约、台账与部署配置未改写。

**DDL 改动明细（直改基线正文，非在线升级）：** 运行库 `uk_node_execution_scope_id` 3→4 列 `(environment_ref, tenant_id, run_id, node_execution_id)`；`fk_node_invocation_node`（`:194`）与 `fk_run_event_node`（`:242`）同步改为同序 4 列引用该唯一键；引用侧 `idx_node_invocation_node` 改为 `(environment_ref, tenant_id, run_id, node_execution_id, state)`、`idx_run_event_node` 改为 `(environment_ref, tenant_id, run_id, node_execution_id)`，`idx_node_invocation_run` 保持原状。对象库补 `uk_checkpoint_object_nonce UNIQUE (key_ref, nonce)`。行上注释同步 `node_invocation`／`run_event` 的 `run_id`／`node_execution_id` 与对象库 `key_ref`／`nonce`，未用 `COMMENT ON COLUMN` 替代。**实施形态**为基线正文直改＋两个全新隔离空库分别 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 重新单文件初始化，未生成在线 `ALTER TABLE ... ADD CONSTRAINT` 升级脚本、未在已有试点库执行 `ADD CONSTRAINT`、未做回填。

**静态与 catalog 对照（整改前 → 整改后）：** 7 表／108 字段／108 条行上中文注释／11 个显式 `idx_`／`uk_` 索引／6 个组合外键／7 条 `COMMENT ON TABLE`／跨库外键 0 不变；命名约束 59→60（对象库 6→7），对象库 catalog 约束 15→16、索引 2→3（唯一约束自带索引），运行库 catalog `6|99|122|23|6` 与 53 条命名约束／23 索引不变。以上两处计数差成因已在[差异登记与门禁移交](<#差异登记与门禁移交>)登记，[归档设计](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#实施核验记录2026-12-29apply-阶段>) `:193-195` 的整改前计数作历史证据不改。

**约束/索引列序实证：** `pg_get_constraintdef` 显示两条 `fk_` 与 `uk_node_execution_scope_id` 均为 4 列同序、`confrelid::regclass::text` 仍为 `workflow_execution.node_execution`；`pg_constraint` 中 6 个外键的 `conkey` 长度分别为 3/4/3/4/3/3；`pg_indexes` 显示两个引用侧索引已含 `run_id` 前导列序，显式索引数量未增加。

**反例组与正反例结果（隔离实例，实例已以 `pg_ctl stop -m fast` 停止）：**

| 组别 | 结果 |
|---|---|
| `IWEDB-02`（tasks 2.3） | 同租户跨运行调用行／事件行、`node_invocation` 幽灵 run＋有效节点、跨租户调用行均被 4 列组合外键拒绝；正向同运行调用行、可空 `node_execution_id` 的 `RUN_STATE` 事件、正向节点级事件可写 |
| `IWEDB-03`（tasks 3.2） | 同 `key-v1` 同 12 字节 nonce 写两个 `checkpoint_id` 被 `uk_checkpoint_object_nonce` 拒；不同 `key_ref` 同 nonce、同 `key_ref` 不同 nonce 正常追加；11/13 字节 nonce 与超 1 MiB 密文仍被 `ck_checkpoint_object_nonce`／`ck_checkpoint_object_ciphertext_size` 拒 |
| `IWEDB-05`（tasks 5.1） | 幽灵 `checkpoint_id`、`SUCCEEDED` 无 `output_ref`、非状态类型事件填写 `state` 仍可写，按[归档设计 D6](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#d6-作用域业务唯一性与纪元序号不变量>)「由业务契约校验」只登记，不补同库 FK／CHECK |
| `IWEDB-06`（tasks 5.3） | `enable_seqscan=off` 下 `created_at` 清理路径仍为 Seq Scan，登记为 `WEDB-Q3` 待决，保留窗口／执行量与 `EXPLAIN` 计划由责任域给出，不预建分区/GIN/清理索引，11 个显式索引清单不变 |

**裁决登记清单（只登记，不改结构）：**

| 登记项 | 承接 | 默认阻断 |
|---|---|---|
| 全局密钥域唯一、含 env/tenant 作用域备选否决与全局 `UNIQUE(nonce)` 否决 | `IWEDB-03`／[D3](<#d3-p1-2全局密钥域-nonce-唯一兜底不减弱到作用域版本>)／`WEDB-Q4` | 签认前不减弱兜底，不改 `grants/` 或密钥注入方式；见[差异登记与门禁移交](<#差异登记与门禁移交>) P1 安全兜底行 |
| `workflow_run.checkpoint_id` 权威指向、「对象先写、元数据后提交」顺序、`ck_node_execution_succeeded_result`／`run_event.state` 与序号／纪元单调契约校验项 | `IWEDB-05`／[D4](<#d4-p2权威指向契约校验项与角色隔离证据只登记>)／`WEDB-Q4`／`WEDB-G1` | 不补同库 FK/CHECK/RLS，不改归档 D6 结论 |
| 角色隔离证据：引擎两库无 REVOKE/RLS 属现状，同批 12 份评审稿中任务中心两份按域要求启用 14 条 RLS 策略 | `IWEDB-05`／`grants/`／`WEDB-Q4`／`WEDB-G1` | 不改 `grants/`／角色授权，不宣称专项验收完成 |
| 评审字典跨仓同步与 `check_column_notes` 复核证据 | `IWEDB-04`／[D7](<#d7-注释评审字典同步与证据性质>)／`WEDB-Q4`／`WEDB-G1` | 本工作区不生成第二份字典、`check_layout.py` 未改动，不宣称字典已同步 |
| `IWEDB-Q1`–`IWEDB-Q4` 承接责任域与[阶段边界与门禁移交](<#阶段边界与门禁移交>)三行 `GATE_PENDING` | `IWEDB-08`／[Open Questions](<#open-questions>) | 不改归档四件套正文与台账结论，Q1–Q4 仍待决／三行门禁 `GATE_PENDING` |

**落地边界与门禁顺序复核：** 代码侧至少 12 个不同列名差异（含 `event_seq`／`kind` 按表错位与 4 个探针专用列）、[代码探针](<../../../dashu-workflow-engine/internal/infrastructure/postgres/read_sql.go>) `:36-44`、`migrations/` 已删除（模块 `git status` 9 条 staged deletion）、`schema.sql` 文件名裁决与[归档设计](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#方案问题与协议问题登记>) `:126` 口径按 [D6](<#d6-落地边界与门禁顺序先-ddl-兜底后裁决登记再签认复测与接线>) 复核；不改 Go 代码、不启用候选、不并入统一入口、不执行正式空库初始化，不改 `SERVICES`／`check_layout.py`／`grants/`／部署配置。顺序为「两处 P1 整改＋注释/字典同步 → P2 与 `WEDB-Q3`／`WEDB-Q4` 裁决登记 → `WEDB-G1` 同条件复测、结构冻结、`grants/` 授权 → 再谈基线↔现有 Go 接线」，`WEDB-Q1`／`Q2` 与 `WEDB-G2`／`G3` 状态不变。

**静态 ≠ 放行。** `openspec validate improve-dashu-workflow-engine-db --strict`、4/4 制品、相对链接/锚点复核、任务清单、静态计数与隔离实例正反例只证明材料完整与 DDL 自洽，不构成 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、`WEDB-G1` 销项、责任域联签、结构冻结、契约冻结、真实联验或生产放行；`openspec/specs/` 仍只有 `control-panel-api-contract` 与 `workflow-definition-api`，增量规格不并入。临时隔离目录 `.tmp-wedb-apply` 的删除受 safe-delete 工具链 `--file parameter is required` 阻挡时，由用户在自己的终端清理，不绕过删除守卫。

## Open Questions

下列均为责任域承接的待决项，不改变本变更的规格、所选方案与任务分解；默认阻断见[差异登记与门禁移交](#差异登记与门禁移交)。

| 编号 | 待决项 | 承接责任域 |
|---|---|---|
| `IWEDB-Q1` | `WEDB-Q4` 对密钥域、全局 `UNIQUE (key_ref, nonce)` 与角色隔离证据的签认时机与证据形式（不改变本变更选定的全局兜底） | 引擎服务＋安全／运维责任域 |
| `IWEDB-Q2` | `WEDB-Q3` 保留窗口数值、执行量与 `EXPLAIN` 查询计划的证据形式与清理索引评估时点 | 引擎服务＋数据库负责人 |
| `IWEDB-Q3` | 从 SQL 提取的评审字典所在仓与跨仓同步时机、`check_column_notes` 复核证据 | 数据库负责人＋拥有 `dashu-ai-services` 的责任域 |
| `IWEDB-Q4` | `WEDB-G1` 之后基线↔现有 Go 实现接线所需的新变更 ID、契约签认与授权边界 | 引擎服务＋数据库负责人 |

## 阶段边界与门禁移交

| 门禁 | 内容 | 销项证据 | 状态 |
|---|---|---|---|
| `WEDB-G1` | 设计冻结、两库归属与 7 张目标表／目录注释契约签认、`WEDB-Q1`／`WEDB-Q2` 裁决、空库初始化与同条件复测，并承接本变更 `WEDB-Q3`／`WEDB-Q4` 登记 | 责任域联签、严格校验、DBA 执行记录与 `grants/`、隔离库角色/约束/并发/恢复复测证据 | `GATE_PENDING` |
| `WEDB-G2` | `W1-J01` 持久围栏、A10 原事实读权、§4.9C 排空与终态对账的联合签验及候选启用评审 | 任务中心／身份／成果／引擎联签、双实例接管与取消竞态实测、结构变更评审记录 | `GATE_PENDING` |
| `WEDB-G3` | 真实联验与上线放行 | 有权发布人按适用验收 Case 与上线门禁给出，含 `P1-10-18` 双实例用例与密钥/恢复专项证据 | `GATE_PENDING` |

`WEDB-G1`／`WEDB-G2`／`WEDB-G3` 三行仍为 `GATE_PENDING`；严格校验、4/4 制品、任务与隔离实例执行只证明材料完整，不是 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测，不代表责任域联签、结构冻结、契约冻结、真实联验或放行；归档不关闭门禁。

## 校验与工具边界

按[OpenSpec 约束 V1.0](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 执行 `openspec validate improve-dashu-workflow-engine-db --strict`、`openspec status --change improve-dashu-workflow-engine-db` 与四制品相对链接/锚点复核；SQL 侧只做静态计数、约束/索引列序与[评审结论](prompt.md)既有隔离实例反例的只读对照，本轮不新建 PostgreSQL 实例、不改 `grants/`／`check_layout.py`／部署配置。严格校验只证明材料完整，不等于设计冻结、责任域联签、契约冻结、真实联验或生产放行；增量规格不并入 `openspec/specs/`。
