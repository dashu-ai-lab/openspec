# Tasks

## 1. 基线与证据复核（propose 阶段，只读）

- [x] 1.1 按 `IWDB-04` 与[评审结论](prompt.md)复核两份 `schema.sql` 的静态口径：目录库 133 行／2 表／21 命名约束／3 显式索引／1 外键，定义库 455 行／8 表／83 命名约束／7 显式索引／9 外键，合计 10 表／104 命名约束／10 显式索引／10 条 `COMMENT ON TABLE`／10 组合外键、跨 Schema 引用 0，与[归档设计](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#统一一套-sql-的生成与复核本轮用户授权>) `:129` 一致；以只读静态核对记录验证，不改动任何仓库文件。
- [x] 1.2 按 `IWDB-02`／`IWDB-04` 对照[评审结论](prompt.md)的 `indkey::text` 实证（`idx_component_definition_by_type` 与 `pk_component_definition` 均为 `1 2 3`、同为 btree）、[数据库设计规范 V1.1](<../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §4 `:35` 与目录库 `:69`／`:89` 源码，确认定义库 7 个索引 0 组重复、9 个外键父侧有索引、listing 游标与三个 `uk_` 反例结论；以逐项证据对照清单验证，不新建 PostgreSQL 实例。
- [x] 1.3 按 `IWDB-01`／`IWDB-05` 核对状态与口径：两份 `schema.sql` 仍为 11:57、头部 `:2`／`:5` 旧口径，[归档索引](<../../../归档索引.md>) `:52` 仍写 `<库名>.sql` 旧路径与「不另写第二套 `schema.sql` 基线」；对照[最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)、规范 §1 `:11`／§5 `:41`、[归档设计 D4](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#d4-所有环境统一一套-sql>) 与[阶段边界与门禁移交](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#阶段边界与门禁移交>)；以「继续补评估维度、P0 未落地、两行 GATE_PENDING」逐项核对记录验证。
- [x] 1.4 按 `IWDB-06` 在 `dashu-document/` 下执行 `openspec validate improve-dashu-workflow-definition-db --strict` 与 `openspec status --change improve-dashu-workflow-definition-db`，复核四制品相对链接/锚点；以严格校验无错误、4/4 制品、7 要求／14 场景且链接 0 失效验证，结果只证明材料完整。

## 2. P0 口径同步（经用户授权后实施，只改活动文件表述）

`/opsx:apply` 视为对[评审结论](prompt.md)第 1 项口径同步的授权；授权边界、落地明细与裁决登记见[实施核验记录](design.md#实施核验记录2026-12-29apply-阶段口径订正与裁决登记评审稿非冻结)。不是 `WDDB-Q1`／`WDDB-Q2` 签认，P1／P2 仍只登记、不改表结构，两行 `GATE_PENDING` 不变。

- [x] 2.1 按 `IWDB-01` 与[设计 D2](design.md#d2-p0只订正活动文件表述ddl-正文不变)把两份 `schema.sql:2` 及 `workflow_definition/schema.sql:5` 的头部旧口径同步为[最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>)的 `./database/{库名}/schema.sql` 唯一现行口径；以磁盘仍为 `schema.sql`、DDL 正文 SHA-256 前后一致、149 字段／149 注释计数不变的对照记录验证。
- [x] 2.2 按 `IWDB-01` 同步[归档索引](<../../../归档索引.md>) `:52` 的两条旧路径与「不另写第二套 `schema.sql` 基线」表述，补后续裁决说明；以 `:52` 12 条链接与锚点 0 失效、其它历史条目与归档四件套未改动验证。
- [x] 2.3 按 `IWDB-05` 把与规范 §1 `:11`／§5 `:41` 及归档 D4 旧入口表述的差异登记为「待责任域同步」，指名 `WDDB-Q2` 承接；以[差异登记与门禁移交](design.md#差异登记与门禁移交)条目、正式规范文本与 `check_layout.py` 未改动验证，不宣称已过 `extra` 门禁。
- [x] 2.4 按 `IWDB-06` 复跑 DDL 正文静态计数、目录库 `:69`／`:89` 索引清单与 `:52` 链接复核；以 10／149／149／104／10／10／10 计数不变、无第二套 SQL 或评审目录、`git status` 不含归档四件套/部署配置改动验证。

## 3. P1 冗余索引登记裁决（不改表结构）

- [x] 3.1 按 `IWDB-02` 与[设计 D3](design.md#d3-p1冗余索引登记裁决不擅自删除)把 `idx_component_definition_by_type` 的重复列序、`indkey::text` 证据与规范 §4 `:35` 依据登记到 `WDDB-Q2`／`WDDB-G1` 待决；以裁决登记条目、承接责任域与默认阻断清单验证，不改磁盘索引。
- [x] 3.2 按 `IWDB-02` 登记「删除会使显式索引计数 10→9」对[归档设计](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#统一一套-sql-的生成与复核本轮用户授权>) `:129` 与[归档索引](<../../../归档索引.md>) `:52` 计数的影响，以及写放大/磁盘/维护成本评估口径；以计数对照表与评估项清单验证，不改归档计数证据。
- [x] 3.3 按 `IWDB-02` 复核定义库 7 个索引同法检查 0 组重复、显式索引仍为 10、`WDDB-G1`／`WDDB-G2` 状态不变；以索引清单与门禁状态核对记录验证，不用删索引销项。

## 4. P2 不可变强制力度登记（不改表结构）

- [x] 4.1 按 `IWDB-03` 对照[评审结论](prompt.md)的 `UPDATE workflow_versions SET definition_digest` 成功反例与[归档设计 D5](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#d5-字段级中文注释契约>) `:37`／[D6](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#d6-作用域业务唯一性与不可变版本>)业务约束定位；以「力度差而非 DDL 缺陷」对照记录验证，不新建迁移脚本或触发器。
- [x] 4.2 按 `IWDB-03` 与[设计 D4](design.md#d4-p2不可变强制力度只登记不把约定写成约束)把是否补触发器、迁移/运行角色、恢复例外与写放大评估登记为 `WDDB-Q2`／`WDDB-G1` 待决；以 Open Questions 条目与承接责任域验证，裁决前不补触发器、不改版本表。
- [x] 4.3 按 `IWDB-03` 复核 `workflow_versions`／`component_definition` 无新增触发器或约束、`WDDB-G1` 销项证据未变；以 catalog/DDL 对象清单与门禁状态核对记录验证。

## 5. 正向维度与协议承载复核（保持不动）

- [x] 5.1 按 `IWDB-04` 复核 9 个外键被引用侧命中父表主键/唯一索引、listing 索引以 `(created_at|updated_at DESC, id DESC)` 收尾、方案 §3 `description` 边界与 D6「1.0 不补锁」反例，以及三个 `uk_` 反例；以逐项对照清单验证，不新增索引或 CHECK。
- [x] 5.2 按 `IWDB-04` 用[Definition API 正式版 V1.0](<../../../03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>) §1.1 的 `Receipt`／`Version`／`Draft` 复核 `caller_ref`、`downstream_ref`、`version_id`、`origin_employee_ref`、`audit_intent_ref`、`trace_ref` 承载位与同库推导、`engine_compatibility` 只验 `jsonb_typeof` 形状；以抽样对照清单验证，不逐字段补列、不改 API 契约。
- [x] 5.3 按 `IWDB-04` 复核 10 表／149 字段／149 注释／104 命名约束／10 显式索引／10 条 `COMMENT ON TABLE`／10 组合外键、跨库外键 0、无含可空键列的 `UNIQUE`；以静态计数与 catalog 对照记录验证，「协议承载抽样」不冒充完整逐字段对照清单。

## 6. 门禁顺序、交付边界与静态回归

- [x] 6.1 按 `IWDB-05` 与[设计 D6](design.md#d6-门禁顺序与阶段边界先订正后裁决再签认与复测)复核顺序「口径同步 → P1/P2 裁决登记 → `WDDB-Q1`／`WDDB-Q2` 签认 → `WDDB-G1` 同条件复测」及默认阻断（不初始化空库、不并入统一入口、不改 `SERVICES`／`check_layout.py`／`grants/`／部署配置、不新增第 14 库）；以[Migration Plan](design.md#migration-plan)与[差异登记与门禁移交](design.md#差异登记与门禁移交)逐项核对记录验证。
- [x] 6.2 按 `IWDB-07` 复核归档四件套正文、`WDDB-Q1` 送审归属、13 库／7 工程标识、12 部署单元、候选默认关闭、`P0-BG`／`REL-05`、`WDDB-G1`／`WDDB-G2` 两行 `GATE_PENDING` 与 `openspec/specs/` 两项未变；以 `git status`、[阶段边界与门禁移交](<../archive/2026-12-29-dashu-workflow-definition-db/design.md#阶段边界与门禁移交>)与 `openspec list --specs` 输出对照验证。
- [x] 6.3 按 `IWDB-06` 复跑 `openspec validate improve-dashu-workflow-definition-db --strict`、`openspec status --change improve-dashu-workflow-definition-db` 与四制品相对链接/锚点复核；以校验无错误、4/4 制品、链接 0 失效和「隔离临时空库自洽 ≠ `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测」的显式区分验证，不勾选验收 Case。

## Workflow follow-up

- 由定义服务责任人、数据库负责人与各责任域完成 `WDDB-Q1`／`WDDB-Q2` 裁决及[Open Questions](design.md#open-questions) 的 `IWDB-Q1`–`IWDB-Q3` 后，再按 `WDDB-G1`–`G2` 推进结构冻结、空库同条件复测、真实联验与放行；本变更不代替责任域联签。
- 归档在评审与验收证据齐备后按[OpenSpec 约束 V1.0](<../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 进行，增量规格不并入 `openspec/specs/`；归档不关闭任何 `GATE_PENDING` 门禁。
