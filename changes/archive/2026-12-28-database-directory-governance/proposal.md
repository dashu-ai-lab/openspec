## Why

[database-service-layout 设计裁决](<../2026-12-28-database-service-layout/design.md#d2-布局方案两级-database工程标识逻辑库>)只回答了「13 个逻辑库归哪个服务」，未治理命名语义层：`dashu-ai-services/database/` 根级把 13 个正式逻辑库目录、跨服务评审区 `candidate/` 与 `check_layout.py` 平铺在同一层，根级 `candidate/` 下又混装 5 份控制面 V4 链接候选、6 份独立候选库 `schema.sql` 与 5 份已有库评审增量，其中 5 个子目录与正式逻辑库目录重名、3 个目录名与其 `CREATE SCHEMA` 名不一致，`identity/candidate/` 与根级 `candidate/` 同名不同义。仅看目录树无法判定「正式基线／评审候选」「独立库／增量」「已归属／未定归属」，归属只能靠 `check_layout.py` 四张登记表反推，误导性极强。

按用户本轮「全面治理」意见与[OpenSpec 约束 V1.0](<../../../../02-约束与规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1，本变更承接 `database-service-layout` 的 `Q6`、`DG-G1`–`DG-G5`，把命名语义分层、候选区分类、同名消歧、唯一权威登记与门禁分期一次性收口为设计侧裁决，供责任域签认后再实施；本轮 doc-only，不移动或改名目录、不写 DDL、不改 `check_layout.py` 或部署配置。

## What Changes

- **CG-01 三类命名语义分层**：以「正式基线／单库评审索引／跨服务评审区」三类为唯一目录语义，`database/<工程标识>/<逻辑库>/` 承接 `DSL-02`；评审区加显式状态标识，使正式与评审、独立库与增量、已归属与未定归属在目录层可判定，不以目录现状反推规范。**BREAKING**（仅对 `DG-G2` 之后的目录路径与登记键，不改变 SQL、Schema 名或 DSN 语义）。
- **CG-02 候选区三分**：把 4 组链接候选（`CANDIDATES`）、6 份独立候选库 `schema.sql`、5 份已有库评审增量（`LOCAL_CANDIDATES` 其余项）按类型分区登记并给出归位规则；保持 13／20／4／11 计数与「仅用于评审，不能成为初始化入口」语义，禁止通配执行候选、历史、测试或授权 SQL。
- **CG-03 唯一权威与同名消歧**：`check_layout.py` 的 `SERVICES` 归属表扩展为「工程标识 → 逻辑库 → Schema → 状态 → 依据」，新增评审区分区登记；`identity/candidate` 与根级评审区的层级、归属、用途显式区分；`cp_catalog`／`cp_delivery` 等历史前缀只作术语标注，不改名、不做 V4 接管。
- **CG-04 影响面与登记脚本边界**：登记 `CANDIDATES`／`LOCAL_CANDIDATES` 键、`check_link` 相对路径、`check_refs` 已知 Schema 集、`check_column_notes`、`extra` 未登记 SQL 检查、13 份 `schema.sql` 首行注释、[数据库设计规范 V1.1](<../../../../02-约束与规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1、[归档索引](<../../../../归档索引.md>) 与[接口评审状态清单](<../../../../03-接口与协议/04-索引与台账/接口评审状态清单.md>) 的最小同步集；`TASK_TEST_DATABASE_DIR` 根级入口、部署脚本、身份认证服务 API 契约与控制面公开 V1.0.10 明确不在影响面。
- **CG-05 门禁分期与承接**：把命名签认、结构与链接重建、文档口径同步、检查脚本与空库复验、真实联验与放行分为 `CG-G1`–`CG-G5`，与 `DG-G1`–`DG-G5`、`ID-G1` 显式对应，均记 `GATE_PENDING`；移交 ≠ 解除 ≠ 启用，不因本变更关闭任一既有门禁。
- **CG-06 不改动项**：不改 `schema.sql` 结构、`CREATE SCHEMA` 名、表名、字段、角色、授权内容、领域仓源 SQL、符号链接语义、隔离库 DSN 语义、12 部署单元清单、验收清单 Case 状态与 `P0-BG`／`REL-05`；不删除、不启用、不回填任何候选。
- **CG-07 阶段边界**：只交付提案、设计、增量规格、静态核验口径与可复验的后续计划；不移动目录、不改 `check_layout.py`、不改方案与台账正文、不宣称责任域联签、结构冻结、真实联验或生产放行，增量规格不并入 `openspec/specs/`。

## Capabilities

### New Capabilities

- `database-directory-governance`：统一数据库目录的命名语义与候选区治理设计，覆盖三类目录语义、候选区分类与归位、唯一权威登记、同名消歧、影响面清单、门禁分期与不改动项。

### Modified Capabilities

无。已归档的 [`database-service-layout`](<../2026-12-28-database-service-layout/specs/database-service-layout/spec.md>) 与 [`identity-db`](<../2026-12-28-identity-db/specs/identity-db/spec.md>) 增量规格、[`control-panel-api-contract`](<../../../specs/control-panel-api-contract/spec.md>)、[`workflow-definition-api`](<../../../specs/workflow-definition-api/spec.md>) 仅作为布局裁决、门禁承接与阶段解耦口径的对齐依赖，其正式要求不变；本变更不合并进 `openspec/specs/`。

## Impact

涉及 `dashu-ai-services/database/` 根级 `candidate/`（14 个子目录、16 个 SQL 条目：5 份链接候选与 11 份本地候选）、`identity/candidate/` 31 份链接候选、`check_layout.py` 的 `SCHEMAS`／`GRANTS`／`CANDIDATES`／`LOCAL_CANDIDATES` 四张登记表、13 份 `schema.sql` 首行注释、[总体方案 V3.5](<../../../../01-现行技术方案/大树总体技术方案-正式版-V3.5.md>) §2.0.1/§11、[数据库设计规范 V1.1](<../../../../02-约束与规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1、[服务分层规范](<../../../../02-约束与规范/01 - 整体服务分层、边界与职责规范 V1.0（评审稿）.md>)、[领域驱动设计规范](<../../../../02-约束与规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)、[OpenSpec 约束 V1.0](<../../../../02-约束与规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)、[全产品验收清单](<../../../../06-补充资料/01-专项与评审/大树全产品测试验收清单 V1.0.md>) §684/§686、[归档索引](<../../../../归档索引.md>) 与[接口评审状态清单](<../../../../03-接口与协议/04-索引与台账/接口评审状态清单.md>) 的目录与状态口径。

`DG-G1` 归属签认、`Q6` 根级本地候选长期归属、命名方案与各服务责任人、数据库负责人、运维及验收责任域的签认和证据由对应责任域提供；本变更只登记设计侧裁决与阻断条件，不跨责任域代签。`DSL-02` 两级布局、`DSL-07` 不改动项、`ID-G1`、`P0-BG`／`REL-05`、12 部署单元与控制面公开 V1.0.10 状态不因本设计改变。
