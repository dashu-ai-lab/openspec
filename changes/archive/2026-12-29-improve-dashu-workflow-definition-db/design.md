# Design

## Context

动机见 [proposal.md](proposal.md#why)；本文只记录现状证据与形成整改方案所需的约束。

- [评审结论](prompt.md)要求「先核对 13:57 之后文件是否已被调整，再决定这轮是『同步后复核』还是继续补评估维度」。本轮核对结论为**继续补评估维度**：两份[目录库 SQL](<../../../../dashu-workflow-definition/database/workflow_component_catalog/schema.sql>)与[定义库 SQL](<../../../../dashu-workflow-definition/database/workflow_definition/schema.sql>)仍为 11:57，头部旧口径未同步；[归档索引](<../../../归档索引.md>) 14:30 的改动是新增任务中心归档条目与计量条目改指归档路径，`:52` 工作流定义条目仍写 `workflow_component_catalog.sql`／`workflow_definition.sql` 旧路径与「不另写第二套 `schema.sql` 基线」。上一轮 P0 口径同步两项建议均未落地。
- 静态复核（本轮，只读）：目录库 133 行／2 表／21 条命名约束／3 个显式索引／1 个外键／2 条 `COMMENT ON TABLE`，定义库 455 行／8 表／83 条命名约束／7 个显式索引／9 个外键／8 条 `COMMENT ON TABLE`；合计 10 表／104 命名约束／10 显式索引／10 条 `COMMENT ON TABLE`／10 个组合外键，跨 Schema 引用 0，与[归档设计](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#统一一套-sql-的生成与复核本轮用户授权>) `:129` 的 149 字段／149 注释／104 约束／10 索引／10 条表注释一致。
- [评审结论](prompt.md)的 catalog 实证：`idx_component_definition_by_type`（目录库 `:89`）与 `pk_component_definition`（`:69`）的列均为 `(environment_ref, type, node_version)`，`indkey::text` 均为 `1 2 3`、同为 btree，构成规范 §4 `:35` 的冗余索引；上一轮用 `indkey`／`indclass` 直接比较漏报，改用 `indkey::text` 才确认。定义库 7 个索引同法检查 0 组重复。
- [评审结论](prompt.md)的正向维度：9 个外键被引用侧全部命中父表主键/唯一索引（规范 §3 `:31`）；所有 listing 索引以 `(created_at|updated_at DESC, id DESC)` 收尾（§4 `:34`）；`ck_component_definition_description CHECK (char_length(btrim(description)) BETWEEN 1 AND 500)` 精确落地方案 §3 的 `description` 边界；`ck_workflow_versions_1_1_locks` 拒 1.0 携带 `component_locks`；`uk_component_registry_current`、`uk_workflow_spaces_personal_active`、`uk_workflow_versions_no` 反例均按预期拒绝；`UPDATE workflow_versions SET definition_digest` 实测成功。
- 协议↔DDL 承载抽样：[Definition API 正式版 V1.0](<../../../03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>) §1.1 的 `Receipt`／`Version`／`Draft` 中，`caller_ref` 注释明确「稳定业务调用者／原员工稳定主体与代理服务稳定主体组合」，`downstream_ref`（operations 与 handoffs）、`version_id`、`origin_employee_ref`、`audit_intent_ref`、`trace_ref` 均有承载位或可由同库推导；`engine_compatibility` 只验 `jsonb_typeof` 形状，符合[归档设计 D5](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#d5-字段级中文注释契约>)。
- [最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)：各模块代码仓 `./database/{库名}/schema.sql` 为唯一现行口径，`<库名>.sql` 正式空库入口、13 份基线名与 `check_layout.py` 登记／跨仓改造清单一并废弃。[数据库设计规范 V1.1](<../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 `:11`／§5 `:41` 与[归档设计 D4](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#d4-所有环境统一一套-sql>)仍写旧入口，属待责任域同步的阶段差，归档四件套按既有治理口径作历史证据不改。`WDDB-Q1`／`WDDB-Q2` 待决、[阶段边界与门禁移交](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#阶段边界与门禁移交>)两行 `GATE_PENDING` 不变。

## Goals / Non-Goals

**Goals:**

- 把[评审结论](prompt.md)的 1 项 P0 口径冲突、1 项 P1 冗余索引、1 项 P2 强制力度登记项与已正向验证的维度，收敛为 `IWDB-01`–`IWDB-07` 可判定要求与按顺序可复验的任务。
- 明确「哪些只订正活动文件表述、哪些只登记裁决、哪些保持不动」，并给出每项静态/catalog/反例的复验方式。
- 保持「评审稿，非冻结」阶段边界：不改表结构、不改归档四件套、不解除门禁、不把静态证据当放行。

**Non-Goals:**

- 本轮 `propose` 不改任何 SQL 正文、索引、触发器、归档设计/规格/任务/提示词、[归档索引](<../../../归档索引.md>)与部署配置；不编写业务代码、迁移或回填；不执行正式空库初始化或同条件复测。
- 不改写[工作流定义服务技术方案 V1.0](<../../../01-技术方案/大树工作流定义服务技术方案-正式版-V1.0.md>)、[Definition API 正式版 V1.0](<../../../03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>)、[数据库设计规范 V1.1](<../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) 与[最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)；不在设计文档维护第二份手写字段字典。
- 不代责任域裁决 `WDDB-Q1`／`WDDB-Q2`，不冻结结构或契约、不启用候选、不新增第 14 个已登记逻辑库、不勾选 `P0-BG`／`REL-05` Case；增量规格不并入 `openspec/specs/`。

## Decisions

### D1 唯一权威与整改分层：口径订正、裁决登记、正向保持三层

以总体方案 V3.5 §11、[工作流定义服务技术方案 V1.0](<../../../01-技术方案/大树工作流定义服务技术方案-正式版-V1.0.md>) §3/§5、[数据库设计规范 V1.1](<../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>)、[最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)与[归档设计](<../archive/2026-12-29-dashu-workflow-definition-db/design.md>)为基准；[评审结论](prompt.md)只作证据、不作新权威。按证据强弱分三层：**可即时订正的表述**（P0 两份头部与[归档索引](<../../../归档索引.md>) `:52`）；**须裁决的结构/力度**（P1 冗余索引、P2 不可变强制，交 `WDDB-Q2`／`WDDB-G1`）；**已正向验证并保持的维度**（外键父侧索引、稳定排序游标、`description` 与 1.0 锁边界、协议字段承载、计数与反例基线）。调整集比上一轮多一项冗余索引登记裁决，但依然不动表结构、不动归档四件套。**取舍／备选：** 备选「按评审结论直接删索引并补触发器」把未签认口径固化并改变归档计数，越过 `WDDB-G1`，故不选；备选「因是评审稿而全部只登记不改」会让 P0 口径冲突继续误导后续评审，故不选。

### D2 P0：只订正活动文件表述，DDL 正文不变

同步两份 `schema.sql:2` 与 `workflow_definition/schema.sql:5` 的头部注释到最终裁决口径：代码目录 `./database/{库名}/schema.sql` 是唯一现行口径，磁盘文件名统一 `schema.sql`，一库一目录、DDL 正文不变；`<库名>.sql` 正式入口、13 份基线名、`check_layout.py` 登记与跨仓改造清单已废弃，不存在「另有一套正式 SQL」。[归档索引](<../../../归档索引.md>) `:52` 的两条 `<库名>.sql` 路径改为 `.../schema.sql`、更新「不另写第二套 `schema.sql` 基线」表述、补后续裁决说明，并登记与规范 §1 `:11`／§5 `:41`、[归档设计 D4](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#d4-所有环境统一一套-sql>) 旧入口表述的差异；`:52` 既有 12 条链接与锚点须保持可解析。**取舍／备选：** 备选「改文件名回 `<库名>.sql` 以对齐旧头部」违反最终裁决并与全仓 12 份代码目录评审稿形态不一致；备选「顺手改写归档四件套使之统一」违反归档历史证据不改口径，且与[归档索引](<../../../归档索引.md>) 后续裁决条目「本索引上文各归档条目的 `schema.sql` 表述作为历史证据保留不改」冲突，故都不选。

### D3 P1：冗余索引登记裁决，不擅自删除

`idx_component_definition_by_type` 与主键索引列序完全相同，按规范 §4 `:35`「主键、唯一约束已有索引，不重复创建」判为 P1 冗余索引（写放大、磁盘与维护成本），不影响数据正确性。删除会使显式索引计数 10→9，与[归档设计](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#统一一套-sql-的生成与复核本轮用户授权>) `:129` 和[归档索引](<../../../归档索引.md>) `:52` 的「10 个索引」不符，且会改变 `WDDB-G1` 销项所需的计数证据；因此**宜登记裁决，不宜擅自删**：在 `WDDB-Q2`／`WDDB-G1` 待决项写明重复对象、`indkey::text` 证据、删除备选、计数影响与写放大评估口径，裁决前保持磁盘结构与计数不变，不改门禁状态。上一轮漏报原因是比较 `indkey`／`indclass` 而非 `indkey::text`，复核方式一并登记。**取舍／备选：** 备选「立即删除并同步两处计数」在归属未签认时把评审稿结构当可冻结对象，故不选；备选「维持无重复判断、不登记」会让 `WDDB-G1` 缺核对项，故不选。

### D4 P2：不可变强制力度只登记，不把约定写成约束

实测 `UPDATE workflow_versions SET definition_digest` 成功，说明不可变封存版本与已发布组件声明没有数据库级触发器强制；[归档设计 D5](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#d5-字段级中文注释契约>) `:37` 明确「不把约定写成数据库约束」、[D6](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#d6-作用域业务唯一性与不可变版本>)把不可变性作为业务约束与事务裁决，故这是**力度差**而非 DDL 缺陷。登记为 `WDDB-Q2`／`WDDB-G1` 待决：若裁决要求数据库强制，须另评触发器对迁移/运行角色、恢复例外、写放大与封存重放的影响并另立变更；本变更不补触发器、不改版本表、不改写归档设计结论。**取舍／备选：** 备选「按规范 §3 `:29` 用约束兜底立即补触发器」忽略 D5 已登记的例外与候选未冻结状态，故不选；备选「判为 P0 结构缺陷」与 `WDDB-G1` 未签认阶段和评审结论不符，故不选。

### D5 正向维度与协议承载保持，不扩列不扩索引

沿用[评审结论](prompt.md)的计数与反例基线：10 表／149 字段／149 注释／104 命名约束／10 显式索引／10 条 `COMMENT ON TABLE`／10 组合外键、跨库外键 0、无含可空键列的 `UNIQUE`；9 个外键父侧有索引、listing 索引稳定排序游标收尾、方案 §3 `description` 边界与 D6「1.0 不补锁」反例通过；三个 `uk_` 反例按预期拒绝。[Definition API 正式版 V1.0](<../../../03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>) §1.1 的 `Receipt`／`Version`／`Draft` 字段已有承载位或可由同库推导，`engine_compatibility` 只验 `jsonb_typeof` 形状符合 D5，属基线承载/同库推导，不需逐字段补列；`Ref` 编码契约若需逐字段核对，另按 WDDB-Q2 承接，不在本变更补列或写 CHECK。**取舍／备选：** 备选「按协议对象逐字段补列」会制造第二份字段字典并违反规范 §1 设计分工；备选「顺带优化重复索引或补清理索引」会把已正向验证的维度变成结构改动，故都不选。

### D6 门禁顺序与阶段边界：先订正、后裁决、再签认与复测

顺序固定为「P0 表述订正（活动文件，不涉结构与归属）→ P1/P2 裁决登记 → `WDDB-Q1`／`WDDB-Q2` 归属与契约签认 → `WDDB-G1` 同条件复测 → `WDDB-G2` 真实联验与放行」。表述订正不改变结构或归属状态，可在后续阶段经本轮用户授权实施；P1/P2 只登记，未签认不执行正式空库初始化、不并入统一入口、不改 `SERVICES`／`REVIEW_ZONES`／`check_layout.py`／`grants/`／部署配置，不把 `workflow-component-catalog` 写成第 14 个已登记逻辑库。**取舍／备选：** 备选「先改 DDL 再补签认」与[OpenSpec 约束 V1.0](<../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2「发现冲突先确认，不得以实现反推规范」冲突；备选「用严格校验/隔离空库自洽充当复测」混淆证据性质，故都不选。

## Risks / Trade-offs

| 风险 | 缓解 |
|---|---|
| 头部与 `:52` 表述订正被读成第二套正式基线或结构冻结 | 只改活动文件注释与台账表述，DDL 正文与计数以 SHA/静态复核比对不变；附 `WDDB-Q1`／`WDDB-Q2` 默认阻断与「归档四件套不改」清单 |
| 冗余索引登记后有人按规范 §4 `:35` 直接删除，导致计数 10→9 与归档证据不符 | 在差异登记与 Open Questions 写明计数影响、`indkey::text` 证据与承接责任域，裁决前不改磁盘索引 |
| P2 力度差被误判为必须即时补触发器 | 引用归档设计 D5 `:37` 与 D6 的业务约束定位，登记触发器备选的角色/恢复/写放大评估，不在本变更改 DDL |
| 规范 §1／§5 与归档 D4 旧入口表述被静默改写 | 只登记「待责任域同步」差异，正式规范文本与 `check_layout.py` 登记原样保留，不宣称已过 `extra` 门禁 |
| 协议字段承载抽样被当作完整逐字段对照清单 | 标明基线承载/同库推导与 D5 形状校验口径，逐字段清单留待 WDDB-Q2 承接，不补列、不改 API 契约 |
| 严格校验、4/4 制品、8/8 任务、107 条链接与隔离空库自洽被当作放行证据 | 按 `IWDB-06` 明示不等于 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测，`WDDB-G1`–`G2` 保持 `GATE_PENDING` |

## Migration Plan

1. **提案阶段（本轮，doc-only）**：交付 `proposal.md`、`specs/workflow-definition-db-conformance/spec.md`、`design.md`、`tasks.md`；执行 `openspec validate improve-dashu-workflow-definition-db --strict` 与 `openspec status --change improve-dashu-workflow-definition-db`，核对 4/4 制品、7 要求／14 场景与相对链接；不改 SQL 正文、索引、归档材料与台账。
2. **P0 表述订正（经用户授权后实施）**：按 D2 改两份 `schema.sql` 头部 `:2`／`:5` 与[归档索引](<../../../归档索引.md>) `:52`，以 DDL 正文不变、`:52` 链接/锚点 0 失效、归档四件套未改动验证。
3. **P1/P2 裁决登记**：把冗余索引与不可变强制力度写入 `WDDB-Q2`／`WDDB-G1` 承接清单，注明删除会使计数 10→9、不改门禁状态；不删索引、不补触发器、不改表结构。
4. **归属签认与同条件复测（阻断项）**：由定义服务责任人、数据库负责人与各责任域裁决 `WDDB-Q1`／`WDDB-Q2`，补 `grants/`／角色隔离证据，按 `WDDB-G1` 用 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 复测注释覆盖、组合外键、唯一键、强 ETag 并发、幂等重放与恢复；反例可整理为 CI 夹具但不勾选验收 Case。
5. **回退与放行边界**：评审稿从未进入生产，表述订正的回退即撤回未签认的注释/台账改动并保留归档历史证据；不写反向脚本作为数据恢复。真实联验与上线放行仍由有权发布人按 `WDDB-G2` 与适用验收 Case 给出。

## 差异登记与门禁移交

| 类别 | 差异 | 承接 | 默认阻断 |
|---|---|---|---|
| P0 口径（应改活动文件） | 两份 `schema.sql:2`／`:5` 与[归档索引](<../../../归档索引.md>) `:52` 仍是 `<库名>.sql` 正式基线旧口径，与[最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)及磁盘 `schema.sql` 冲突 | `IWDB-01`／D2／`WDDB-Q2` | 只订正表述，DDL 正文与归档四件套不改；规范 §1／§5、归档 D4 差异只登记 |
| P1 结构（登记裁决） | `idx_component_definition_by_type` 与主键重复（规范 §4 `:35`） | `IWDB-02`／`WDDB-Q2`／`WDDB-G1` | 裁决前不删索引、不改 10→9 计数、不改门禁状态 |
| P2 登记项（登记裁决） | 不可变封存版本/组件声明无触发器强制，D5 `:37` 明确不写成数据库约束 | `IWDB-03`／`WDDB-Q2`／`WDDB-G1` | 裁决前不补触发器、不改版本表与归档结论 |
| 协议承载（保持） | API §1.1 字段属基线承载/同库推导，`engine_compatibility` 只验形状 | `IWDB-04`／D5 | 不逐字段补列、不写成冻结缺陷 |
| 规范与归档阶段差 | 规范 §1 `:11`／§5 `:41` 与归档 D4 旧入口表述 | `IWDB-05`／`WDDB-Q2` | 不静默改写正式规范、`check_layout.py` 与归档四件套 |
| 归属与门禁 | 送审库归属、`grants/`、同条件复测与两行门禁 | `IWDB-07`／`WDDB-Q1`／`WDDB-G1`–`G2` | 全 `GATE_PENDING`，未签认不并入统一入口、不执行空库初始化 |

**移交 ≠ 解除 ≠ 启用。** 本变更不改动 `WDDB-Q1`–`WDDB-Q2`、`WDDB-G1`–`WDDB-G2` 与既有 `DG/CG/ID/CPDB/HWDB/WEDB/RDB/MDB/TDB/KDB-*` 门禁状态，不改 13 库／7 工程标识、12 部署单元、`SERVICES`／`REVIEW_ZONES`、`check_layout.py`、部署配置、Definition API 正式版 V1.0 与控制面公开 V1.0.10 状态。

## 需求与设计裁决对应

| 要求 | 设计裁决 | 复验方式 |
|---|---|---|
| `IWDB-01` | [D2](<#d2-p0只订正活动文件表述ddl-正文不变>) | 两份头部与 `:52` 文本对照、DDL 正文 SHA/计数不变、链接锚点复核 |
| `IWDB-02` | [D3](<#d3-p1冗余索引登记裁决不擅自删除>) | `indkey::text` 比对、10→9 计数影响登记、磁盘索引清单 |
| `IWDB-03` | [D4](<#d4-p2不可变强制力度只登记不把约定写成约束>) | `UPDATE ... SET definition_digest` 反例、D5 `:37`／D6 对照与裁决登记 |
| `IWDB-04` | [D5](<#d5-正向维度与协议承载保持不扩列不扩索引>) | 计数/反例静态复核、协议 §1.1 字段承载清单 |
| `IWDB-05` | [D1](<#d1-唯一权威与整改分层口径订正裁决登记正向保持三层>)、[D6](<#d6-门禁顺序与阶段边界先订正后裁决再签认与复测>) | 差异登记清单、默认阻断与门禁状态表 |
| `IWDB-06` | [Goals / Non-Goals](<#goals--non-goals>)、[Migration Plan](<#migration-plan>)、[实施核验记录](<#实施核验记录2026-12-29apply-阶段口径订正与裁决登记评审稿非冻结>) | 严格校验、4/4 制品、任务与交付边界清单 |
| `IWDB-07` | [阶段边界与门禁移交](<#阶段边界与门禁移交>) | 归档四件套、`openspec/specs/` 与台账状态的未改动清单 |

## 实施核验记录（2026-12-29，apply 阶段，口径订正与裁决登记，评审稿非冻结）

**授权边界：** `/opsx:apply` 视为对[评审结论](prompt.md)「按第 1 项直接落地口径同步」的实施授权，只作用于两份 `schema.sql` 头部注释与[归档索引](<../../../归档索引.md>) `:52` 的活动文件表述；P1／P2 仍只登记裁决。该授权不是责任域签认：`WDDB-Q1`／`WDDB-Q2` 仍待决，`WDDB-G1`／`WDDB-G2` 两行 `GATE_PENDING` 不变，归档四件套、正式规范、API 契约与部署配置未改写。

**P0 口径订正明细：** 目录库 `schema.sql:2` 与定义库 `schema.sql:2` 改为[最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)的 `./database/{库名}/schema.sql` 唯一现行口径，明列 `<库名>.sql` 正式入口、13 份基线名与 `check_layout.py`／跨仓改造清单已废弃；定义库 `:5` 把「另有一套正式 SQL／不改变 `SERVICES/check_layout.py` 登记」改为「本文件即唯一现行口径，不另设正式入口」。[归档索引](<../../../归档索引.md>) `:52` 两条 `<库名>.sql` 路径改为 `.../schema.sql`、「不另写第二套 `schema.sql` 基线」改为「不另写第二套基线 SQL」，并补后续裁决说明、规范 §1 `:11`／§5 `:41` 与归档 D4 的差异由 `WDDB-Q2` 承接、P1／P2 只登记和「归档不关闭门禁」；`:52` 12 条链接与锚点 0 失效，其它历史条目未改。

**DDL 正文与静态口径：** 两份 SQL 从首个 `SET` 起的正文 SHA-256 前后完全相同（目录库 `5a1cc7a6c6f04d365fbc05db79244e431086594193359eac3678007220c6c33b`／124 行，定义库 `c43e5b2821e7baaa9a20b826c713191e8f8c87d30bba86788f4e60ba8079c33c`／446 行）；10 表／149 字段／149 条行上中文注释／104 命名约束／10 显式索引／10 条 `COMMENT ON TABLE`／10 组合外键、跨 Schema 引用 0、函数与触发器 0，无第二套 SQL 或评审目录。

**P1／P2 裁决登记清单（不改磁盘结构）：**

| 登记项 | 证据与影响 | 承接 | 默认阻断 |
|---|---|---|---|
| `IWDB-Q1` 冗余索引 | `idx_component_definition_by_type` 与 `pk_component_definition` 均为 `(environment_ref, type, node_version)`，catalog `indkey::text` 均为 `1 2 3`、同为 btree；规范 §4 `:35` | `WDDB-Q2`／`WDDB-G1` | 不删索引、不改门禁状态 |
| 删除的计数影响 | 显式索引计数 10→9，与[归档设计](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#统一一套-sql-的生成与复核本轮用户授权>) `:129` 和[归档索引](<../../../归档索引.md>) `:52` 的「10 个索引」不符；需评估写放大、磁盘与维护成本 | `WDDB-Q2`／`WDDB-G1` | 不改归档计数证据，裁决后另立变更 |
| `IWDB-Q2` 不可变强制力度 | `UPDATE workflow_versions SET definition_digest` 实测成功，D5 `:37` 明确不把约定写成数据库约束、D6 定位为业务约束；若补触发器须另评迁移/运行角色、恢复例外与写放大 | `WDDB-Q2`／`WDDB-G1` | 不补触发器、不改版本表、不改归档结论 |

以上登记只写入本变更活动材料，未改写归档设计 [Open Questions](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#open-questions>) 与[阶段边界与门禁移交](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#阶段边界与门禁移交>)的正文。

**正向维度与协议承载复核：** 10 条 `fk_` 组合外键的被引用列全部命中父表 PK／UK 键集（14 组）；三条 `*_listing` 索引以 `updated_at DESC, ... DESC`／`created_at DESC, ... DESC` 收尾；`ck_component_definition_description`、`ck_workflow_versions_1_1_locks`、`uk_component_registry_current`、`uk_workflow_spaces_personal_active`、`uk_workflow_versions_no` 均在；`caller_ref`／`downstream_ref`／`version_id`／`origin_employee_ref`／`audit_intent_ref`／`trace_ref` 均有承载位，`engine_compatibility` 只验 `jsonb_typeof` 形状。**精度补正：** [评审结论](prompt.md)的「9 个外键被引用侧全部命中」对应定义库 9 条 `fk_`；两库静态合计 10 条组合外键，父侧结论同样成立，属计数范围差而非 DDL 缺陷，四制品的 9／10 表述据此理解。

**文档、门禁与工具复核：** 四制品相对链接/锚点 0 失效；`openspec validate improve-dashu-workflow-definition-db --strict` 通过、`openspec status` 4/4 制品、`openspec list --specs` 仍只有 `control-panel-api-contract` 与 `workflow-definition-api`；归档四件套正文、13 库／7 工程标识、12 部署单元、候选默认关闭、`P0-BG`／`REL-05` 与两行 `GATE_PENDING` 未变，`git status` 不含正式规范、API、部署配置或归档材料的改动；本轮未新建 PostgreSQL 实例、未做 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测。

**静态 ≠ 放行。** 口径订正、裁决登记、严格校验与静态核对只证明材料完整与表述一致，不构成 `WDDB-G1` 销项、责任域联签、结构冻结、契约冻结、真实联验或生产放行；增量规格不并入 `openspec/specs/`。归档时若把 `归档索引` 或其它文件指向本变更活动路径的引用改指归档路径，须按既有层级迁移并复核链接。

## Open Questions

下列均为责任域承接的既有待决项，不改变本变更的规格、所选方案与任务分解；默认阻断见[差异登记与门禁移交](<#差异登记与门禁移交>)。

| 编号 | 待决项 | 承接责任域 |
|---|---|---|
| `IWDB-Q1` | `WDDB-Q2`／`WDDB-G1` 是否删除 `idx_component_definition_by_type`、如何同步 10→9 计数与写放大评估 | 定义服务＋数据库负责人 |
| `IWDB-Q2` | 不可变封存版本/组件声明是否补数据库级触发器强制，以及迁移/运行角色与恢复例外口径 | 定义服务＋数据库负责人（`WDDB-G1`） |
| `IWDB-Q3` | 规范 §1／§5 与归档 D4 旧入口表述的同步时机，及 `Ref` 编码契约是否需要逐字段对照清单 | 数据库负责人＋定义服务（`WDDB-Q2`） |

## 阶段边界与门禁移交

| 门禁 | 内容 | 销项证据 | 状态 |
|---|---|---|---|
| `WDDB-G1` | 设计冻结、两库归属送审、目标表与目录/注释契约签认、空库初始化与同条件复测、契约与门禁坐标冻结 | 责任域联签、严格校验、DBA 执行记录与 `grants/`、隔离库角色/约束/并发/恢复复测证据 | `GATE_PENDING` |
| `WDDB-G2` | 真实联验与上线放行 | 有权发布人按适用验收 Case 与上线门禁给出 | `GATE_PENDING` |

`WDDB-G1`／`WDDB-G2` 两行仍为 `GATE_PENDING`；严格校验、4/4 制品、8/8 任务、107 条链接与隔离空库执行只证明材料完整，不是 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测，不代表责任域联签、结构冻结、真实联验或放行。候选 `component_seal_block` 默认关闭，`WDDB-Q1` 送审归属、13／7 计数、12 部署单元与候选默认关闭状态不变；归档不关闭门禁。

## 校验与工具边界

按[OpenSpec 约束 V1.0](<../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 执行 `openspec validate improve-dashu-workflow-definition-db --strict`、`openspec status --change improve-dashu-workflow-definition-db` 与四制品相对链接/锚点复核；SQL 侧只做静态计数、`indkey::text` 证据与[评审结论](prompt.md)既有隔离空库反例的只读对照，本轮不新建 PostgreSQL 实例、不改 `grants/`／`check_layout.py`。严格校验只证明材料完整，不等于设计冻结、责任域联签、契约冻结、真实联验或生产放行；增量规格不并入 `openspec/specs/`。
