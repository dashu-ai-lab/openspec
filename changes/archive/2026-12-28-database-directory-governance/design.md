## Context

[总体方案 V3.5](<../../../../01-现行技术方案/大树总体技术方案-正式版-V3.5.md>) §2.0.1 给出 12 个核心部署单元及工程标识，§2/§11 要求每域独立库／访问身份、域内独立仓储与事务、禁止跨库 JOIN／外键／共享写账号；[数据库设计规范 V1.1](<../../../../02-约束与规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 定义统一 SQL 入口为 `dashu-ai-services/database/<逻辑库>/schema.sql`，`grants/` 按白名单显式授权，新库登记 `database/check_layout.py`，并禁止通配执行候选、历史、测试或授权 SQL。

`dashu-ai-services/database/check_layout.py` 当前登记 13 份空库基线（`SCHEMAS`）、20 份授权（`GRANTS`）、4 组链接候选（`CANDIDATES`）、11 份本地候选（`LOCAL_CANDIDATES`）；`check_refs` 阻止引用其他库、`check_link` 校验符号链接相对路径、`check_column_notes` 校验字段行上中文注释，末尾 `extra = 所有 *.sql - expected` 拒绝未登记 SQL。实测输出「13 份空库基线，20 份授权，4 组链接候选，11 份本地候选，基线 811 / 新候选 512 个字段的行上注释，检查通过」。

[database-service-layout 设计](<../2026-12-28-database-service-layout/design.md#d2-布局方案两级-database工程标识逻辑库>)已裁决两级布局 `database/<工程标识>/<逻辑库>/schema.sql`、13 个逻辑库归 7 个服务/组件组、`SERVICES` 归属表、`DG-G1`–`DG-G5` 门禁与 Q1–Q7 待决项；其 `DSL-07` 明确不改 `candidate/` 内容，`Q6` 把根级 11 份本地候选的长期归属留给各服务责任人。**该文件只解决「库属于哪个服务」，没有解决「目录名表达什么状态与语义」**，本变更是其命名语义层的承接，不推翻其裁决。

现状误导性可量化为五类：`database/` 根层把 13 个正式逻辑库目录、跨服务评审区 `candidate/` 与 `check_layout.py` 平铺；根级 `candidate/` 的 14 个子目录中 `task-runtime`、`workflow-definition`、`resource-catalog`、`resource-release`、`gateway-dispatch` 与正式逻辑库目录重名；`context`→`enterprise_context`、`project`→`project_management`、`rd`→`rd_collaboration`、`approval`→`review`、`authorization`→`iam` 五组目录名与 `CREATE SCHEMA`／归属 Schema 名不一致；6 份 `schema.sql` 声明独立候选库而 5 份增量文件只在已有库基线上追加，目录层无区分；`identity/candidate/`（31 份指向 `access/dashu-identity/schema/candidate/` 的链接候选，属 `identity_auth`）与根级 `candidate/` 同名不同义。归属与状态只能靠 `check_layout.py` 四张登记表反推。

本轮用户意见「全面治理」，遵循[服务分层规范](<../../../../02-约束与规范/01 - 整体服务分层、边界与职责规范 V1.0（评审稿）.md>) §3、[领域驱动设计规范](<../../../../02-约束与规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>) §5 与[OpenSpec 约束 V1.0](<../../../../02-约束与规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1：只做设计裁决、分类登记、影响清单与门禁移交，不移动目录、不改 SQL、不改登记脚本或部署配置，不以代码或目录现状反推规范。

## Goals / Non-Goals

**Goals:**

- 给出三类目录语义的可判定命名规则，使「正式基线／单库评审索引／跨服务评审区」「独立库／增量」「已归属／未定归属」在目录层可区分，并逐项消歧同名目录与名实不符的 Schema。
- 把 4 组链接候选、11 份本地候选按「链接候选／独立候选库／已有库增量」三类登记归位规则，界定 `check_layout.py` 登记表、`SERVICES` 与链接/注释的最小改动集及不改动项。
- 把命名签认、结构与链接重建、文档口径同步、检查脚本与空库复验、真实联验放行分五段，固化 `CG-G1`–`CG-G5` 及其与 `DG-G1`–`DG-G5`、`ID-G1` 的承接关系和默认阻断行为。

**Non-Goals:**

- 不移动或重命名现有目录，不写 DDL／SQL 迁移，不改 `check_layout.py`、`grants/`、`candidate/`、`schema.sql` 内容，不改部署脚本、证书、角色变量或隔离库 DSN。
- 不重命名 `CREATE SCHEMA` 名（含 `cp_catalog`／`cp_delivery` 历史前缀）、表名、字段或授权脚本正文；不执行历史迁移、回填、双读或角色重新授权；不删除、不启用、不合并任何候选。
- 不改控制面公开 V1.0.10、身份认证服务 API 契约与相邻服务正式线规，不新增服务、逻辑库、第二套契约或新状态枚举；不把根级评审区并入服务目录，不改 `DSL-02` 两级布局裁决。
- 不代责任域裁决 `Q6` 长期归属或 `Q1`–`Q7` 既有待决项，不勾选责任域签认、结构冻结、契约冻结、真实联验、`P0-BG`／`REL-05` 通过或生产放行。

## Decisions

### D1 三类目录语义与状态显式化

以 `DSL-02` 的两级布局为正式基线层，另设两类评审层，共三类语义：`database/<工程标识>/<逻辑库>/`（正式空库基线，`SCHEMAS`）、`database/<工程标识>/<逻辑库>/candidate/`（单库评审索引，符号链接指向领域仓，`CANDIDATES`）、`database/_review/`（根级跨服务／未定归属评审区，显式非服务目录，`LOCAL_CANDIDATES` 与 3 组 V4 链接候选）。`_review/` 的下划线前缀表达「不是工程标识」，使根层出现服务目录时不会被误读为第 8 个服务。**取舍／备选：** 备选 A 是保留 `candidate/` 原名仅补一份 README 说明，改动最小但目录名仍与单库 `candidate/` 同名、状态仍不可判定，不选；备选 B 是把评审区按候选库名拆进各服务目录，会提前替责任域裁决 `Q6` 且把未定归属文件伪装成已归属，不选；备选 C 是把 11 份本地候选直接删除或并入基线，违反「仅用于评审，不能成为初始化入口」与 `DSL-07`，不选。

### D2 评审区三分与归位规则

根级评审区按登记类型分三层子区，保持 13／20／4／11 计数与 `check_refs` 单库 `allowed` 语义不变：

| 子区 | 内容 | 数量 | 登记归属 | 归位条件 |
|---|---|---|---|---|
| `_review/link-candidates/` | `approval/approval_service.sql`、`audit/audit_service.sql`、`authorization/` 3 份，指向 `access/dashu-control-plane/schema/v4` | 5 份链接 | `CANDIDATES` 中 `iam`／`review`／`audit` 三组 | 保持符号链接与相对路径校验，历史 V4 副本只作评审/迁移证据，不作为目标归属依据 |
| `_review/standalone/` | `artifact`、`scheduler`、`evaluation`、`context`、`project`、`rd` 六份 `schema.sql` | 6 份本地候选 | `LOCAL_CANDIDATES`，各声明独立 Schema | `Q6` 签认后才可讨论是否升为正式基线；当前禁止默认安装 |
| `_review/increments/` | `task-runtime/task_continuation_outbox.sql`、`workflow-definition/design_space.sql`、`resource-catalog/owners.sql`、`resource-release/activation.sql`、`gateway-dispatch/invocation_gate.sql` | 5 份本地候选 | `LOCAL_CANDIDATES`，挂已有 13 库基线 | 目录名改为其目标逻辑库名并在子区内显式标为增量；不进入 `extra` 未登记集合 |

`_review/increments/` 与正式逻辑库目录的同名现象由**上级 `_review/` + 子区名**消除；`context`／`project`／`rd`／`approval`／`authorization` 五组名实不符由分区登记表的「目标 Schema」列显式表达，本轮不改名。**取舍／备选：** 备选是给每份候选改名为 `<schema>_<用途>.sql`，会波及 `LOCAL_CANDIDATES` 键、首行注释与归档链接，且在未签认前制造第二轮改名，不选；按类型分区只动上层目录名与登记键，影响面最小。

### D3 唯一权威登记与同名消歧

`check_layout.py` 的 `SERVICES` 表（承接 `DSL-04`）扩展为「工程标识 → 逻辑库 → Schema → 状态（`BASELINE`／`CANDIDATE`）→ 依据」，并新增 `REVIEW_ZONES` 分区登记（三类子区 → 登记表 → 目标 Schema → 归位条件），作为「目录 → 服务 → Schema → 状态」唯一权威；`SCHEMAS`／`GRANTS`／`CANDIDATES` 键按 `DSL-04` 改为 `<工程标识>/<逻辑库>`，`LOCAL_CANDIDATES` 键随 `_review/` 分区同步但值不变。`identity/candidate` 与根级评审区的差异登记为：前者属 `identity_auth`、是 `CANDIDATES` 第 4 组、31 份符号链接；后者跨服务／未定归属、含 5 份 V4 链接与 11 份本地候选。**取舍／备选：** 备选是在 `database/` 另建 README 归属表，会与脚本双重维护且不参与门禁，不选。

### D4 登记脚本与链接的最小变更集

`check_refs` 的 `known` 集合仍由 `SCHEMAS.values()`、`CANDIDATES` 首列与 `LOCAL_CANDIDATES.values()` 构成并额外保留 `cp_integration`；`check_link` 仍按 `os.path.relpath(src, dst.parent)` 校验；`check_column_notes` 与 `extra` 检查语义不变；脚本仍不连接数据库、不执行 SQL。重建 20 份 `grants/`、31 份 `identity/candidate` 与 5 份 V4 链接候选的相对路径，13 份 `schema.sql` 首行库名注释只改目录表述，不动 DDL。输出计数保持「13 份空库基线、20 份授权、4 组链接候选、11 份本地候选」，新增服务计数需另按 `Q5` 裁决。**取舍／备选：** 备选「改成复制源文件到统一目录」破坏单文件候选与领域仓链接明确分开的约束并产生双份正文，不选。

### D5 引用同步清单（CG-G3 承接，本变更只登记）

| 类别 | 位置 | 需要的动作 |
|---|---|---|
| 登记脚本 | `check_layout.py` 四张登记表、`SERVICES`／`REVIEW_ZONES`、输出计数 | 键改造与分区登记，门禁函数语义不变 |
| 链接与注释 | 20 份 `grants/` 链接、31 份 `identity/candidate` 等链接候选、13 份 `schema.sql` 首行库名注释 | 按新层级重建相对路径，由 `check_link` 复核；注释只改目录表述 |
| 规范与总体 | [数据库设计规范 V1.1](<../../../../02-约束与规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1、[总体方案 V3.5](<../../../../01-现行技术方案/大树总体技术方案-正式版-V3.5.md>) §2.0.1/§11 | 补三类目录语义与评审区说明，不改领域库隔离约束 |
| 服务方案 | [任务中心方案 §3.1](<../../../../01-现行技术方案/大树任务中心服务技术方案-正式版-V1.0.md>)、[资源管理方案](<../../../../01-现行技术方案/大树资源管理服务技术方案-正式版-V1.0.md>)、[引擎方案 §7.4](<../../../../01-现行技术方案/大树工作流引擎技术方案-正式版-V1.0.md>)、[身份方案 §6.1](<../../../../06-补充资料/01-专项与评审/身份认证服务技术方案-正式版-V1.0.md>) | 只改目录表述，不改库归属与表设计 |
| 验收与台账 | [全产品验收清单](<../../../../06-补充资料/01-专项与评审/大树全产品测试验收清单 V1.0.md>) §684/§686、[归档索引](<../../../../归档索引.md>)、[接口评审状态清单](<../../../../03-接口与协议/04-索引与台账/接口评审状态清单.md>) | 只补口径说明与归属登记，不改复测结论或 Case 状态 |
| 测试与部署 | `TASK_TEST_DATABASE_DIR`、`TASK_TEST_POSTGRES_DSN`、`dashu-ai-services/task/dashu-task/internal/task-coordinator/service_test.go:277` | 根级统一 SQL 目录不变、无需改代码，但须同条件复测；部署脚本未直引具体逻辑库目录，登记为「无须改动但须复验」 |
| 明确不在影响面 | [身份认证服务 API 协议](<../../../../03-接口与协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>)、[控制面公开 V1.0.10](<../../../../03-接口与协议/01-平台权威契约/大树控制面 API 协议-正式版-V1.0.10.md>) | 不含库目录，不改任何方法、路径、字段或 Schema |

**目标目录树（仅示意，本变更不落地）：**

```text
dashu-ai-services/database/
├── check_layout.py                    # 根级：归属、状态与校验唯一权威
├── _review/                           # 根级：跨服务/未定归属评审区，显式非服务目录
│   ├── link-candidates/               #   5 份控制面 V4 符号链接候选
│   ├── standalone/                    #   6 份独立候选库 schema.sql
│   └── increments/                    #   5 份已有库评审增量
├── dashu-identity/     { identity/(含 candidate/), directory-delivery/ }
├── dashu-task/         { task-runtime/, material-authority/ }
├── dashu-resource/     { resource-catalog/, resource-release/ }
├── dashu-workflow-definition/ { workflow-definition/ }
├── dashu-workflow-engine/     { workflow-execution/, workflow-checkpoints/ }
├── dashu-metering/     { metering/, task-tariff/ }
└── model-gateway-adapter/     { execution-bounds/, gateway-dispatch/ }
```

每个 `<逻辑库>/` 内仍为 `schema.sql`、`grants/`（按需）与 `candidate/`（按需）；13 份空库基线、20 份授权、4 组链接候选、11 份本地候选数量不变。

### D6 阶段边界与门禁

设计裁决（本变更 doc-only）／命名与归属签认（`CG-G1`）／结构与链接重建（`CG-G2`）／文档口径同步（`CG-G3`）／检查脚本与空库复验（`CG-G4`）／真实联验与放行（`CG-G5`）六段分开；严格校验与静态核对只证明材料完整，不改 `check_layout.py`／`schema.sql`／`grants/`／`candidate/`、不移动目录、不勾选验收 Case，增量规格不并入 `openspec/specs/`。`CG-G1` 承接 `DG-G1` 与 `Q6`，`CG-G2`–`CG-G5` 与 `DG-G2`–`DG-G5` 一一对应且不越过其销项证据；`ID-G1` 与 `P0-BG`／`REL-05` 状态不因本设计改变。

### D7 差异登记（只登记，不改正式文档）

| 差异 | 现状 | 处置 |
|---|---|---|
| 目录表述 | 数据库设计规范 §1 为 `<逻辑库>`；`DSL-02` 裁决 `<工程标识>/<逻辑库>` | `CG-G3` 同步现行口径，历史记录仅补归属说明 |
| 状态不可判定 | 目录名无正式/评审、独立库/增量、归属标识 | 由三类语义分区与 `SERVICES` 状态列表达，不改 SQL |
| 验收量口径 | 验收清单 §684 历史「14 份基线」与现行 13 份（企业集成延期） | 只补说明，不改复测结论与 Case 状态，承接 `Q4` |
| 历史引用 | Governance/控制面 V4 副本、`cp_` 前缀 | 只作迁移证据与术语标注，不作为目标归属依据（`Q2`） |

## Risks / Trade-offs

- [根级评审区被误并入服务目录] → `_review/` 显式非服务目录，`REVIEW_ZONES` 登记与 `LOCAL_CANDIDATES` 键、11 份本地候选数量不变，承接 `Q6`。
- [分区改名被当作候选启用或基线扩容] → 仅改上层目录名与登记键；`check_refs` 的 `declared` 断言（`schema.sql` 声明单库、增量不声明）与 `extra` 检查不变，候选仍禁止默认安装。
- [5 份增量子目录与正式逻辑库目录同名造成新一轮混淆] → 上级 `_review/` + `increments/` 两层显式限定，并在登记表列明目标 Schema 与归位条件。
- [`cp_catalog`／`cp_delivery` 等历史前缀被顺手改名] → 明确只加服务目录层与评审区层，Schema 名、表名、授权正文一律不动，改名属 DDL／迁移变更需另评（`Q2`）。
- [文档全量替换波及历史复测记录与归档证据] → 只改现行口径，历史记录补归属说明，不动验收结论与 Case 状态。
- [目录治理被当作结构冻结或放行] → 六段门禁与 `CG-G1`–`CG-G5` `GATE_PENDING` 显式区分；静态校验只证明材料完整，不勾选 `P0-*`／`REL-*` Case。
- [符号链接相对路径重建出错] → 由 `check_link` 逐条按 `os.path.relpath(src, dst.parent)` 复核，禁止通配执行候选、历史、测试或授权 SQL。

## Migration Plan

1. **设计裁决（本变更，不执行）**：只完成三类语义命名、评审区三分、唯一权威登记形状、引用同步清单、差异与门禁登记；`openspec validate database-directory-governance --strict` 与 `openspec status --change database-directory-governance` 通过不等于命名签认或结构冻结。
2. **命名与归属签认（CG-G1）**：服务责任人、数据库负责人与安全复核 `SERVICES` 13 行与 `REVIEW_ZONES` 三类分区，逐项签认 `Q6` 长期归属、`Q1`／`Q3` 送审口径及 `_review/` 命名；未签认的目录保持现有位置，不启用改名。
3. **结构与链接重建（CG-G2）**：按签认结果建立 `<工程标识>/` 与 `_review/` 三类子区，移动 13 个逻辑库目录与 16 个评审区 SQL 条目；同步 `check_layout.py` 的 `SERVICES`／`REVIEW_ZONES` 与四张登记表键，重建 `grants/`、`identity/candidate` 与 5 份 V4 链接候选的相对路径及 13 份 `schema.sql` 首行注释，运行 `python3 dashu-ai-services/database/check_layout.py` 复核。全程不执行 `psql`、不重授正式角色、不改 DDL。
4. **文档与引用同步、检查脚本与空库复验（CG-G3／CG-G4）**：按引用同步清单改现行方案／规范／台账口径；复验 `TASK_TEST_DATABASE_DIR`、`TASK_TEST_POSTGRES_DSN` 与隔离 PostgreSQL 15+ 空库初始化，核对 13 库、20 份角色授权、`PUBLIC` 权限回收与关键读写，按同条件复测并安全清理。
5. **回退与恢复**：改名属布局变更，回退优先撤回未签认分组并恢复 `SCHEMAS`／`LOCAL_CANDIDATES`／链接登记到签认前状态，不删历史事实、不做反向脚本当数据恢复；真实联验与放行（CG-G5）仍按[全产品验收清单](<../../../../06-补充资料/01-专项与评审/大树全产品测试验收清单 V1.0.md>)与上线门禁由有权发布人放行。

## 阶段边界与门禁移交

| 门禁 | 承接责任域 | 销项证据 | 默认阻断 | 承接 |
|---|---|---|---|---|
| `CG-G1` | 各服务责任人、数据库负责人、安全复核 | `SERVICES` 13 行与 `REVIEW_ZONES` 三类分区逐项签认、`Q6` 长期归属决定 | `GATE_PENDING`，未签认不命名、不移动 | `DG-G1`／`Q6` |
| `CG-G2` | 数据库负责人、运维 | 目录与链接重建记录、`check_link` 与计数复核 | `GATE_PENDING`，未重建不写文档口径 | `DG-G2` |
| `CG-G3` | 方案／规范／台账责任域 | 引用同步清单逐项回签 | `GATE_PENDING`，未同步不宣称口径一致 | `DG-G3` |
| `CG-G4` | 运维／测试责任域 | `check_layout.py` 通过、隔离空库与角色复验、`TASK_TEST_*` 同条件复测 | `GATE_PENDING`，未复测不勾选验收 Case | `DG-G4` |
| `CG-G5` | 有权发布人 | 真实联验与上线门禁结论 | `GATE_PENDING`，未放行不启用候选 | `DG-G5` |

**移交 ≠ 解除 ≠ 启用。** 本变更不关闭 `DG-G1`–`DG-G5`、`ID-G1` 或 `Q1`–`Q7`；候选默认关闭，`P0-BG`／`REL-05`、12 部署单元与控制面公开 V1.0.10 状态不变。

## 后续真实联验计划（未执行）

1. 按 `CG-G2` 后目录运行 `python3 dashu-ai-services/database/check_layout.py`，核对 13／20／4／11 计数、`check_refs` 单库引用、`check_column_notes` 行上注释与 `extra` 未登记 SQL。
2. 按 `check_link` 逐条复核 20 份授权、31 份 `identity/candidate` 与 5 份 V4 链接候选的相对路径，验证门禁反例（跨库引用、非符号链接、未登记 SQL）被正确拒绝。
3. 在隔离 PostgreSQL 15+ 空库按 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测，核对 `PUBLIC` 权限回收、角色隔离与关键读写；候选仍不参与默认安装。
4. 用归属反例复核「逻辑库 ≠ 服务」：13 库不合并为 12 个服务库，`_review/` 不计入部署单元，`cp_integration` 归档库不复活。

## 校验与工具边界

按[OpenSpec 约束 V1.0](<../../../../02-约束与规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2，在 `dashu-ai-document/` 下执行 `openspec validate database-directory-governance --strict` 与 `openspec status --change database-directory-governance`（必要时 `openspec instructions <artifact> --change database-directory-governance --json`）；`python3 dashu-ai-services/database/check_layout.py` 用于确认本轮未改动数据库布局。工具不可用时记录阻塞并修复环境，不以手工目录或口头确认代替校验。严格校验只证明材料完整，不等于归属签认、链接重建、空库复验、真实联验或可上线。

## Open Questions

| 编号 | 待决项 | 承接责任域与默认阻断 |
|---|---|---|
| Q1 | 根级评审区命名取 `_review/` 还是其它显式非工程标识前缀 | 数据库负责人／运维复核；未签认保持 `candidate/` 现名 |
| Q2 | 5 份已有库评审增量是长期留在 `_review/increments/`，还是签认后并入对应 `<逻辑库>/candidate/` | 各服务责任人；本变更不改 `LOCAL_CANDIDATES` 键 |
| Q3 | 6 份独立候选库 `schema.sql` 的长期归属与升基线条件（含 `enterprise_context`／`project_management`／`rd_collaboration` 名实不符） | 各服务责任人／数据库负责人；承接 `DG-G1` 的 `Q6`，候选默认关闭 |
| Q4 | 3 组控制面 V4 链接候选（`iam`／`review`／`audit`）保留为评审证据还是另立归档区 | 身份／控制面／运维复核；历史副本不作目标归属证据 |
| Q5 | `SERVICES` 状态列与 `REVIEW_ZONES` 字段形态、`check_layout.py` 输出是否追加服务／分区计数 | 数据库负责人；承接 `DG-G1` 的 `Q5`，改动须保持 `check_refs`／`extra` 门禁语义 |
| Q6 | `identity/candidate` 与根级评审区的命名消歧是否只靠上级目录，还是补显式状态前缀 | Identity／数据库负责人；31 份链接候选内容与数量不变 |
| Q7 | `cp_catalog`／`cp_delivery` 等历史前缀与能力目录名是否将来另评改名 | 资源管理／数据库负责人；承接 `DG-G1` 的 `Q2`，另评需 DDL／迁移变更 |
| Q8 | 分区后隔离库复测的 DSN、角色变量与 `TASK_TEST_DATABASE_DIR` 证据形式 | 运维／测试责任域；承接 `DG-G1` 的 `Q7`，未同条件复测不宣称空库基线与角色隔离通过 |

## 归档记录（2026-12-28）

按[OpenSpec 约束 V1.0](<../../../../02-约束与规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)以 `openspec archive database-directory-governance --skip-specs -y` 归档为 doc-only 变更 `2026-12-28-database-directory-governance`；归档输出 `Task status: ✓ Complete`、跳过规格更新。归档前 `openspec validate database-directory-governance --strict` 通过、4/4 制品齐全、14/14 任务完成（`openspec instructions apply` 为 `all_done`）、四件套 60 处相对链接与锚点全部可解析、`python3 dashu-ai-services/database/check_layout.py` 通过（13 份空库基线、20 份授权、4 组链接候选、11 份本地候选）；严格校验与静态核对只是材料完整性证据。

归档后已把本变更四件套的相对链接按 `openspec/changes/archive/2026-12-28-database-directory-governance/` 层级迁移并复核 60 条链接全部可解析，同时在[归档索引](<../../../../归档索引.md>)与[接口评审状态清单](<../../../../03-接口与协议/04-索引与台账/接口评审状态清单.md>)登记本轮命名语义裁决与 CG-G1–CG-G5 移交。

**归档 ≠ 解除 ≠ 启用。** 增量规格未合并进 `openspec/specs/`；[三类目录语义](<#d1-三类目录语义与状态显式化>)、[评审区三分](<#d2-评审区三分与归位规则>)、Q1–Q8 待决项、[差异登记](<#d7-差异登记只登记不改正式文档>)、[引用同步清单](<#d5-引用同步清单cg-g3-承接本变更只登记>)、CG-G1–CG-G5 五行 `GATE_PENDING` 与[后续真实联验计划（未执行）](<#后续真实联验计划未执行>)全部保留。13 个逻辑库目录、根级 `candidate/` 16 个 SQL 条目、`identity/candidate/` 31 份链接候选、`check_layout.py`、`grants/`、13 份 `schema.sql` 首行注释、领域仓源 SQL、部署配置与方案/台账现行口径均未改动；`DG-G1`–`DG-G5`、`ID-G1`、12 部署单元、控制面公开 V1.0.10 与 `P0-BG`/`REL-05` 状态不变，未勾选任何验收 Case，不宣称责任域签认、结构冻结、契约冻结、真实联验或生产放行。
