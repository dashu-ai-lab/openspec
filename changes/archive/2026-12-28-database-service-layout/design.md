## Context

[总体方案 V3.5 正式版](<../../../../01-现行技术方案/大树总体技术方案-正式版-V3.5.md>) §2.0.1 给出 12 个核心部署单元及工程标识，§105 明确统一权限／审批／审计与 `model-gateway-adapter` 不计核心部署单元、复用基础设施另计，§2 规定「每个部署单元持有适用的数据库连接与隔离角色；同一物理 PostgreSQL 实例可承载多个领域库」「同部署不合并权威」，§11「数据所有权及库表设计规范（强制）」要求每域独立库／访问身份、域内独立仓储和事务、禁止跨库 JOIN／外键／共享写账号。

[数据库设计规范 V1.1](<../../../../02-约束与规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 定义统一 SQL 入口为 `dashu-ai-services/database/<逻辑库>/schema.sql`，`grants/` 按白名单显式授权，新库登记 `database/check_layout.py`，并禁止通配执行候选、历史、测试或授权 SQL。该脚本当前登记 13 份空库基线（`SCHEMAS`）、20 份授权（`GRANTS`）、4 组链接候选（`CANDIDATES`）、11 份本地候选（`LOCAL_CANDIDATES`）；`check_refs` 阻止引用其他库、`check_link` 校验符号链接相对路径、`check_column_notes` 校验字段行上中文注释，末尾 `extra = 所有 *.sql - expected` 拒绝未登记 SQL。实测 `python3 dashu-ai-services/database/check_layout.py` 输出「13 份空库基线，20 份授权，4 组链接候选，11 份本地候选，基线 811 / 新候选 512 个字段的行上注释，检查通过」。

现状的 13 个目录名按能力/领域命名，且 Schema 名带旧阶段痕迹：`resource-catalog`→`cp_catalog`、`resource-release`→`cp_delivery`（旧控制面 V4 前缀，见 `access/dashu-control-panel/schema/v4` 与 `archive/schema-v4`），`task-tariff`→`task_tariff`（`governance/dashu-governance/schema/007_task_tariffs.sql` 历史实现，同时被 `metering/dashu-metering/internal/task-tariff/postgres.go` 消费），`directory-delivery`→`directory_delivery`（`access/dashu-identity/internal/directorycheckpoint/001_checkpoint.sql`），`execution-bounds`→`execution_caps`、`gateway-dispatch`→`gateway_dispatch`（`execution/model-gateway-adapter/schema` 与 `dispatch/`）。归属信息散落在 `check_layout.py`、[任务中心方案 §3.1](<../../../../01-现行技术方案/大树任务中心服务技术方案-正式版-V1.0.md>) 的「按库维护 SQL」表、[资源管理方案](<../../../../01-现行技术方案/大树资源管理服务技术方案-正式版-V1.0.md>)「空库初始化」、[引擎方案 §7.4](<../../../../01-现行技术方案/大树工作流引擎技术方案-正式版-V1.0.md>)、[身份方案 §6.1/§6.1.1](<../../../../06-补充资料/01-专项与评审/身份认证服务技术方案-正式版-V1.0.md>) 与[全产品验收清单](<../../../../06-补充资料/01-专项与评审/大树全产品测试验收清单 V1.0.md>) §684/§686；[归档索引](<../../../../归档索引.md>) 明确 Governance 技术方案/API 与旧拆分方案仅作历史对照与迁移证据。

本轮用户意见是「数据库应该按服务划分目录、现有目录名看不出属于哪个服务」，并选择**先出设计提案**。因此本变更按[OpenSpec 约束 V1.0](<../../../../02-约束与规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1 建立唯一变更 `database-service-layout`，遵循[服务分层规范](<../../../../02-约束与规范/01 - 整体服务分层、边界与职责规范 V1.0（评审稿）.md>) §3、[领域驱动设计规范](<../../../../02-约束与规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>) §5 与[接口与事件设计规范 V1.3](<../../../../02-约束与规范/03 - 接口与事件设计规范 V1.3.md>)：只做设计裁决、归属登记、影响清单与门禁移交，不移动目录、不改 SQL、不改登记脚本或部署配置，不以代码或目录现状反推规范。

## Goals / Non-Goals

**Goals:**

- 给出「按服务划分目录」的可判定布局方案与 13 个逻辑库的「工程标识 → 逻辑库 → Schema → 依据」唯一归属映射，明确「逻辑库 ≠ 服务」与 12 核心部署单元／复用扩展的边界。
- 界定 `check_layout.py`、`grants/`、`candidate/` 链接、方案与验收文档、隔离库测试入口的最小改动集，并列出不改动项（DDL、Schema 名、角色、授权内容、DSN 语义）。
- 把归属联签、结构改名、引用同步与空库复验、真实联验分四段，固化 `DG-G1–DG-G5` 门禁与默认阻断行为。

**Non-Goals:**

- 不移动或重命名现有目录，不写 DDL／SQL 迁移，不改 `check_layout.py`、`grants/`、`candidate/`、`schema.sql` 内容，不改部署脚本、证书、角色变量或隔离库 DSN。
- 不重命名 `CREATE SCHEMA` 名（含 `cp_catalog`／`cp_delivery` 等历史前缀）、表名、字段或授权脚本正文；不执行历史迁移、回填、双读或角色重新授权。
- 不改控制面公开 V1.0.10、身份认证服务 API 契约与相邻服务正式线规，不新增服务、逻辑库、第二套契约或新状态枚举；不把根级 `database/candidate/` 本地候选并入服务目录。
- 不代责任域裁决 `task-tariff` 目标归属、不勾选责任域签认、结构冻结、真实联验、`P0-BG`／`REL-05` 通过或生产放行，不宣称 OpenSpec 归档。

## Decisions

### D1 唯一权威与「逻辑库 ≠ 服务」

以总体方案 §2.0.1 工程标识清单、§2/§11 领域库归属、数据库设计规范 §1、`check_layout.py` 现登记事实为唯一基准；验收清单 §684/§686 与归档索引为状态口径。明确 13 份空库基线是**逻辑库**而非 13 个服务：一个工程标识可持有多个独立库（如 `dashu-task` 的任务运行与材料授权），同一物理 PostgreSQL 实例可承载多个领域库，但每库仍独立数据库、所有者、运行角色与 `grants/` 授权，禁止跨库外键／JOIN／共享写账号。**取舍／备选：** 备选「把 13 个逻辑库合并为 12 个服务库，一个服务一库」违反 §11「每域独立库及访问身份」并会改变已验证的空库基线与授权矩阵，故不选；备选「按 12 部署单元直接建 12 个目录、把复用扩展库塞进控制面」违反 §2.5「控制面零业务库」与 §105 复用基础设施另计，故不选。

### D2 布局方案：两级 `database/<工程标识>/<逻辑库>/`

推荐只**新增一层服务目录**，把现有 13 个能力目录原样移入对应工程标识目录：目录名自带服务、逻辑库名保持不变，从而不改 `CREATE SCHEMA` 名、SQL 结构、表名、字段、角色、授权内容与 DSN 语义；`check_layout.py` 与根级 `database/candidate/` 保持根级。`database/<逻辑库>/schema.sql` 的规范表述在 DG-G3 同步为 `database/<工程标识>/<逻辑库>/schema.sql`。

**取舍／备选：** 备选 B 是一级前缀平铺 `database/<工程标识>-<逻辑库>/`（如 `dashu-task-runtime`），改动面最小但仍需一份归属登记才能回答「哪个服务有哪些库」，且目录名冗长、与 §2.0.1 工程标识不能直接对应；备选 C 是只补归属登记不改目录（用户本轮已否掉作为主方案），保留为 DG-G1 之前的过渡登记手段。两级布局直接满足「按服务划分目录」，且 `check_link` 已按 `os.path.relpath(src, dst.parent)` 动态校验链接，分组后重建链接可由同一脚本复验，故选择 A。方案 A 的代价是 20 份授权与候选链接需按新层级重建、13 份 `schema.sql` 首行库名注释需同步，均为 DG-G2／DG-G3 的可核验机械改动，不涉及 DDL 语义。

### D3 归属登记：13 个逻辑库、7 个服务/组件分组

`check_layout.py` 新增 `SERVICES` 归属表（工程标识 → 逻辑库列表 → 是否计入 12 部署单元），作为「目录 → 服务 → Schema」唯一权威；`SCHEMAS`／`GRANTS`／`CANDIDATES` 的键从 `<逻辑库>` 改为 `<工程标识>/<逻辑库>`，`Path` 拼接天然支持两级键。`check_refs` 的 `known` 集合仍由 `SCHEMAS.values()` 与候选 Schema 构成，`allowed` 仍为单库 Schema；`check_column_notes` 与末尾未登记 SQL 检查保持原语义；`LOCAL_CANDIDATES`（根级 `database/candidate/` 下 11 份本地候选）键不变。归属表每行的「依据」列必须指向现行方案、`check_layout.py` 登记或领域仓源文件，不以历史 Governance/控制面 V4 副本作为目标归属证据。**取舍／备选：** 备选是在 `database/` 另建一份 README 归属表，但会与 `check_layout.py` 双重维护且不参与门禁，故不选；表格在本设计登记，落地时由脚本自身表达。

### D4 待裁决归属与历史术语只标注、不改语义

`task-tariff` 推荐归 `dashu-metering`（`metering/dashu-metering/internal/task-tariff/postgres.go` 与任务中心方案 §3.1「费率、计量分别维护，任务中心通过领域接口读取，不直接写账本」），但 `governance/dashu-governance/schema/007_task_tariffs.sql` 是历史实现证据，目标费率域归属须责任域签认（Q1）；`directory-delivery` 按 `access/dashu-identity/internal/directorycheckpoint` 归 `dashu-identity`；`execution-bounds`／`gateway-dispatch` 归 `model-gateway-adapter` 复用扩展目录，明确不计入 12 核心部署单元、不新增独立服务；`cp_catalog`／`cp_delivery` 前缀仅作历史术语标注，不改名、不做 V4 接管。企业集成延期库保留在 `archive/database/integration`（`check_layout.py` 注释「不进入新库初始化」），不因分组复活。**取舍／备选：** 备选「顺手把 cp_ 前缀和目录名改成服务化名称」会把目录布局变更升级为 Schema／DDL 变更，需历史数据迁移与角色重授，超出本变更边界，故不选，登记为 Q2 后续另评。

### D5 登记脚本与链接的最小变更集

`SERVICES` 归属表 + 四张登记表键改造 + 链接相对路径重建 + `check_layout.py` 输出计数保持「13 份空库基线、20 份授权、4 组链接候选、11 份本地候选」；脚本不连接数据库、不执行 SQL 的约束不变。所有 `grants/` 与 `candidate/` 链接仍是符号链接，源文件仍在 `access/`、`task/`、`resource/`、`execution/` 等领域仓；重建按 `check_link` 计算的相对路径逐一核对，禁止通配执行候选、历史、测试或授权 SQL，不允许把编号初始化脚本放进统一入口。**取舍／备选：** 备选「改成复制源文件到统一目录」会破坏单文件候选与领域仓链接明确分开的现有约束并产生双份正文，故不选。

### D6 引用同步与复验边界

按「引用同步清单」逐项登记方案、规范、验收台账、归档索引与接口评审状态清单的目录表述，以及 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 隔离库复测入口；`dashu-ai-services/task/dashu-task/internal/task-coordinator/service_test.go:277` 读取 `TASK_TEST_DATABASE_DIR` 指向完整统一 SQL 目录，分组后仍是根级 `dashu-ai-services/database/`，无需改代码但须同条件复测。部署脚本当前未直引具体逻辑库目录（已静态核对），登记为「无须改动但须复验」；身份认证服务 API 契约与控制面公开 V1.0.10 不含库目录，明确不在影响面。**取舍／备选：** 备选「把所有文档中的 `<逻辑库>` 一次性全量替换」会波及历史复测记录与已归档证据，故只改现行口径、历史记录仅补归属说明。

### D7 阶段边界与门禁

设计裁决（本变更 doc-only）／归属联签与结构改名（DG-G1、DG-G2）／文档与引用同步及空库复验（DG-G3、DG-G4）／真实联验与放行（DG-G5）四段分开；严格校验与静态核对只证明材料完整，不改 `check_layout.py`／`schema.sql`／`grants/`／`candidate/`、不移动目录、不勾选验收 Case，增量规格不并入 `openspec/specs/`。`identity-db` 变更的 `ID-G1` 与 `P0-BG`／`REL-05` 状态不因本设计改变。

## 归属映射（设计裁决，送审口径不是签认）

> 「工程标识」列取自总体方案 §2.0.1；`model-gateway-adapter` 为不计核心部署单元的 Higress 数据面受信扩展（§105）。Schema 名一律保持现值。

| 工程标识 | 逻辑库目录 | Schema | 归属依据 | 裁决状态 |
|---|---|---|---|---|
| `dashu-identity` | `identity` | `identity_auth` | `check_layout.py` `GRANTS["identity"]` 指向 `access/dashu-identity/schema`；身份方案 §6.1 唯一空库入口 | 现行归属明确 |
| `dashu-identity` | `directory-delivery` | `directory_delivery` | `access/dashu-identity/internal/directorycheckpoint/001_checkpoint.sql`、`binding_sync_test.go` | 送审口径，Q3 复核 |
| `dashu-task` | `task-runtime` | `task_runtime` | `GRANTS["task-runtime"]` 指向 `task/dashu-task/schema`；任务中心方案 §3.1「任务运行」 | 现行归属明确 |
| `dashu-task` | `material-authority` | `task_material` | `GRANTS["material-authority"]` 指向 `task/dashu-task/schema/material-authority`；任务中心方案 §3.1「材料授权」 | 现行归属明确 |
| `dashu-resource` | `resource-catalog` | `cp_catalog` | `GRANTS["resource-catalog"]` 指向 `resource/dashu-resource/schema`；资源管理方案「空库初始化」 | 现行归属明确；`cp_` 前缀仅历史术语 |
| `dashu-resource` | `resource-release` | `cp_delivery` | `GRANTS["resource-release"]` 同上 | 现行归属明确；`cp_` 前缀仅历史术语 |
| `dashu-workflow-definition` | `workflow-definition` | `workflow_definition` | `LOCAL_CANDIDATES["workflow-definition/design_space.sql"]`；服务仓 `execution/dashu-workflow-definition` | 现行归属明确 |
| `dashu-workflow-engine` | `workflow-execution` | `workflow_execution` | `GRANTS["workflow-execution"]` 指向 `execution/dashu-workflow-engine/migrations`；引擎方案 §7.4 | 现行归属明确 |
| `dashu-workflow-engine` | `workflow-checkpoints` | `workflow_checkpoint_objects` | `migrations/005_checkpoint_objects.sql`、`grant_checkpoint_objects.sql`；引擎方案 §7.4 | 现行归属明确 |
| `dashu-metering` | `metering` | `meter` | `metering/dashu-metering/schema/metering_service.sql`、`internal/metering/` 预算/用量/结算 | 现行归属明确 |
| `dashu-metering` | `task-tariff` | `task_tariff` | `metering/dashu-metering/internal/task-tariff/postgres.go`；任务中心方案 §3.1「费率、计量分别维护」；`governance/schema/007_task_tariffs.sql` 为历史证据 | **送审口径，Q1 待责任域签认** |
| `model-gateway-adapter` | `execution-bounds` | `execution_caps` | `execution/model-gateway-adapter/schema/008_execution_bounds.sql`、`dispatch/bounds_*.go` | 送审口径，Q3 复核；不计 12 部署单元 |
| `model-gateway-adapter` | `gateway-dispatch` | `gateway_dispatch` | `execution/model-gateway-adapter/schema/001_dispatch_intents.sql`、`dispatch/postgres.go`；Governance 历史引用仅作证据 | 送审口径，Q3 复核；不计 12 部署单元 |

**目标目录树（仅示意，本变更不落地）：**

```text
dashu-ai-services/database/
├── check_layout.py                    # 根级：归属登记与校验
├── candidate/                         # 根级：跨服务/未定归属的本地候选，保持现名
├── dashu-identity/     { identity/, directory-delivery/ }
├── dashu-task/         { task-runtime/, material-authority/ }
├── dashu-resource/     { resource-catalog/, resource-release/ }
├── dashu-workflow-definition/ { workflow-definition/ }
├── dashu-workflow-engine/     { workflow-execution/, workflow-checkpoints/ }
├── dashu-metering/     { metering/, task-tariff/ }
└── model-gateway-adapter/     { execution-bounds/, gateway-dispatch/ }
```

每个 `<逻辑库>/` 内仍为 `schema.sql`、`grants/`（按需）与 `candidate/`（按需）；13 份空库基线、20 份授权、4 组链接候选、11 份本地候选数量不变。

## 引用同步清单（DG-G3 承接，本变更只登记）

| 类别 | 位置 | 需要的动作 |
|---|---|---|
| 登记脚本 | `dashu-ai-services/database/check_layout.py` | 新增 `SERVICES`；`SCHEMAS`／`GRANTS`／`CANDIDATES` 键改两级；`check_refs`／`check_link`／`check_column_notes`／`extra` 语义不变；输出计数不变 |
| 链接与注释 | 20 份 `grants/` 链接、31 份 `identity/candidate` 等链接候选、13 份 `schema.sql` 首行库名注释 | 按新层级重建相对路径，由 `check_link` 复核；注释只改目录表述，不动 DDL |
| 规范与总体 | [数据库设计规范 V1.1](<../../../../02-约束与规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1、[总体方案 V3.5](<../../../../01-现行技术方案/大树总体技术方案-正式版-V3.5.md>) §11 | 把 `database/<逻辑库>/schema.sql` 统一为 `database/<工程标识>/<逻辑库>/schema.sql`；每库独立库/角色/最小权限口径不变 |
| 服务方案 | [任务中心方案 §3.1](<../../../../01-现行技术方案/大树任务中心服务技术方案-正式版-V1.0.md>) 表、[资源管理方案](<../../../../01-现行技术方案/大树资源管理服务技术方案-正式版-V1.0.md>)「空库初始化」、[引擎方案 §7.4](<../../../../01-现行技术方案/大树工作流引擎技术方案-正式版-V1.0.md>)、[身份方案 §6.1](<../../../../06-补充资料/01-专项与评审/身份认证服务技术方案-正式版-V1.0.md>) | 路径表补工程标识层；「分别使用独立库和最小角色」「不要求历史迁移或回填」等语义不改 |
| 验收与台账 | [全产品验收清单](<../../../../06-补充资料/01-专项与评审/大树全产品测试验收清单 V1.0.md>) §684/§686、[归档索引](<../../../../归档索引.md>)、[接口评审状态清单](<../../../../03-接口与协议/04-索引与台账/接口评审状态清单.md>) | 登记归属裁决与门禁移交；历史复测记录「14 份基线」与现行 13 份（企业集成延期）口径差异只补说明，不改写证据 |
| 测试与部署入口 | `TASK_TEST_DATABASE_DIR`（`dashu-ai-services/task/dashu-task/internal/task-coordinator/service_test.go:277`）、`TASK_TEST_POSTGRES_DSN`、隔离容器复测 | 仍指向根级统一 SQL 目录，无须改代码；按同条件复测并留证据 |
| 明确不在影响面 | [身份认证服务 API 协议](<../../../../03-接口与协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>)、[控制面公开 V1.0.10](<../../../../03-接口与协议/01-平台权威契约/大树控制面 API 协议-正式版-V1.0.10.md>)、部署脚本 | 不含库目录引用，不改任何方法、路径、字段或 Schema；部署脚本静态核对后登记「无须改动但须复验」 |

## Risks / Trade-offs

- [两级布局被误读为「13 个服务」或合并领域库] → 归属表显式标注 7 个服务/组件分组与「逻辑库 ≠ 服务」，保持每库独立数据库、所有者、运行角色与 `grants/`；不改 §2.0.1 的 12 部署单元清单。
- [相对链接重建遗漏导致 `check_layout.py` 门禁失败或角色授权错位] → 由 `check_link` 逐一校验 `os.path.relpath`、末尾 `extra` 拒绝未登记 SQL，DG-G2 要求 20 份授权/4 组链接候选逐项复核并在隔离库验证角色隔离；禁止通配执行授权 SQL。
- [`task-tariff` 归属未签认即被物理移动] → 列为 Q1 送审口径、`DG-G1` 默认阻断；签认前保持现有位置与历史证据，不以 Governance 旧副本推断目标归属。
- [`cp_catalog`／`cp_delivery` 等历史前缀被顺手改名] → 明确只加服务目录层，Schema 名、表名、授权正文一律不动；改名属 DDL/迁移变更需另评（Q2）。
- [文档全量替换波及历史复测记录与归档证据] → 只改现行口径，历史记录补归属说明，不动验收结论与 Case 状态；验收清单「14 份基线」与现行 13 份差异登记为口径说明（企业集成延期，旧结构在 `archive/database/integration`）。
- [目录布局改动被当作结构冻结或放行] → 四段门禁与 `DG-G1–DG-G5` `GATE_PENDING` 显式区分；静态校验只证明材料完整，不勾选 `P0-*`/`REL-*` Case。
- [根级 `database/candidate/` 被误并入服务目录] → 明确其为跨服务/未定归属本地候选，`LOCAL_CANDIDATES` 键与 11 份本地候选数量不变。

## Migration Plan

1. **设计裁决（本变更，不执行）**：只完成归属映射、布局方案、引用同步清单、差异与门禁登记；`openspec validate database-service-layout --strict` 与 `openspec status --change database-service-layout` 通过不等于归属签认或结构冻结。
2. **归属联签（DG-G1）**：服务责任人、数据库负责人与安全复核 `SERVICES` 表 13 行，逐项签认 Q1／Q3 的送审口径；未签认的逻辑库保持现有位置，不启用改名。
3. **结构改名与链接重建（DG-G2）**：按签认结果建立 `<工程标识>/` 目录并移动 13 个逻辑库目录；同步 `check_layout.py` 的 `SERVICES` 与四张登记表键，重建 `grants/`、`candidate/` 符号链接相对路径和 13 份 `schema.sql` 首行注释；`check_refs`／`check_link`／`check_column_notes`／`extra` 与输出计数保持原语义，运行 `python3 dashu-ai-services/database/check_layout.py` 复核。全程不执行 `psql`、不重授正式角色、不改 DDL。
4. **文档与引用同步、空库复验（DG-G3／DG-G4）**：按引用同步清单改现行方案/规范/台账口径；复验 `TASK_TEST_DATABASE_DIR`、`TASK_TEST_POSTGRES_DSN` 与隔离 PostgreSQL 15+ 空库初始化，核对 13 库、20 份角色授权、`PUBLIC` 权限回收与关键读写，按同条件复测并安全清理。
5. **回退与恢复**：改名属布局变更，回退优先撤回未签认分组并恢复 `SCHEMAS`／链接登记到签认前状态，不删历史事实、不做反向脚本当数据恢复；真实联验与放行（DG-G5）仍按[全产品验收清单](<../../../../06-补充资料/01-专项与评审/大树全产品测试验收清单 V1.0.md>)与上线门禁由有权发布人放行。

## 校验与工具边界

按[OpenSpec 约束 V1.0](<../../../../02-约束与规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2，在 `dashu-ai-document/` 下执行 `openspec validate database-service-layout --strict` 与 `openspec status --change database-service-layout`（必要时 `openspec instructions <artifact> --change database-service-layout --json`）；`python3 dashu-ai-services/database/check_layout.py` 用于确认本轮未改动数据库布局。工具不可用时记录阻塞并修复环境，不以手工目录或口头确认代替校验。严格校验只证明材料完整，不等于归属签认、链接重建、空库复验、真实联验或可上线。

## Open Questions

| 编号 | 待决项 | 承接责任域与默认阻断 |
|---|---|---|
| Q1 | `task-tariff` 目标归属：`dashu-metering` 送审口径 vs 独立费率域／任务中心；Governance 历史实现不作为目标证据 | 计量／任务中心／数据库负责人；未签认保持现有位置，不物理移动 |
| Q2 | `cp_catalog`／`cp_delivery` 等历史 Schema 前缀与能力目录名是否将来另评改名 | 资源管理／数据库负责人；本变更明确不改，另评需 DDL/迁移变更 |
| Q3 | `directory-delivery` 归 `dashu-identity`、`execution-bounds`／`gateway-dispatch` 归 `model-gateway-adapter`（不计 12 单元）三组送审口径 | Identity／网关适配／运维复核；未签认保持现有位置 |
| Q4 | 验收清单 §684 历史「14 份基线」与现行 13 份（企业集成延期）口径如何登记 | 验收责任域／数据库负责人；只补说明，不改复测结论与 Case 状态 |
| Q5 | `SERVICES` 归属表的字段形态与 `check_layout.py` 输出是否需要追加服务计数 | 数据库负责人；改动须保持 `check_refs`／`extra` 门禁语义 |
| Q6 | 根级 `database/candidate/` 的 11 份本地候选长期归属（跨服务/未定归属） | 各服务责任人；本变更不改 `LOCAL_CANDIDATES` 键 |
| Q7 | 改名后隔离库复测的 DSN、角色变量与 `TASK_TEST_DATABASE_DIR` 证据形式 | 运维／测试责任域；未同条件复测不宣称空库基线与角色隔离通过 |

## 差异登记（只登记，不改正式文档）

- 数据库设计规范 §1 与总体方案 §11 用 `<逻辑库>` 表述，服务方案却按服务描述库归属；本变更给出两级布局与 `SERVICES` 归属表作为唯一裁决入口，不改写规范结论。
- `check_layout.py` 现有 `SCHEMAS`／`GRANTS`／`CANDIDATES` 以能力目录为键，与 §2.0.1 工程标识清单无映射；归属表补齐「目录 → 服务 → Schema」，落地时由脚本自身表达，不另建 README 双份维护。
- 验收清单 §684 记「14 份基线」而现行脚本为 13 份（企业集成延期、旧结构在 `archive/database/integration`）；登记为历史复测口径差异，Q4 复核，不改证据。
- `cp_catalog`／`cp_delivery`、`task_tariff` 的 Governance/控制面 V4 引用与当前目标归属不一致；按归档索引「Governance 保留为迁移证据」标注，不作目标归属证据，不改 Schema 名。

## 阶段边界与门禁移交

| 门禁 | 承接责任域 | 销项所需证据 | 默认阻断行为 | 状态 |
|---|---|---|---|---|
| DG-G1 归属裁决与签认 | 各服务责任人／数据库负责人／安全 | `SERVICES` 13 行逐项签认、Q1／Q3 送审口径回签、12 部署单元与复用扩展边界确认 | 不移动目录、不改登记表、不启用分组 | `GATE_PENDING` |
| DG-G2 结构改名与链接重建 | 数据库负责人／各服务责任人 | 两级目录落地、`grants/` 与候选链接相对路径逐项复核、`check_layout.py` 门禁与输出计数、隔离库角色隔离证据 | 不执行 `psql`、不重授正式角色、不改 DDL | `GATE_PENDING` |
| DG-G3 文档与引用同步 | 方案/规范/台账维护责任域 | 引用同步清单逐项核对，现行口径统一、历史证据不被改写、控制面公开 V1.0.10 与身份 API 契约不变 | 不改验收结论与 Case 状态、不自造状态枚举 | `GATE_PENDING` |
| DG-G4 空库与测试复验 | 运维／测试责任域 | 隔离 PostgreSQL 15+ 空库初始化、20 份角色授权、`PUBLIC` 回收、关键读写、`TASK_TEST_DATABASE_DIR` 同条件复测与清理 | 不以静态校验替代空库与角色隔离证据 | `GATE_PENDING` |
| DG-G5 真实联验与放行 | 验收责任域／有权发布人 | 按全产品验收清单适用 Case 与上线门禁放行，`P0-BG`／`REL-05` 状态按原门禁 | 不勾选 Case、不宣称生产放行 | `GATE_PENDING` |

**移交 ≠ 解除 ≠ 启用。** 本变更只交付设计裁决、增量规格、静态核验口径与后续计划；候选默认关闭，`identity-db` 的 `ID-G1`、控制面公开 V1.0.10、12 部署单元与相邻服务正式线规不变，增量规格不并入 `openspec/specs/`。

## 后续真实联验计划（未执行）

1. 在隔离 PostgreSQL 15+ 上按签认后的两级目录逐一初始化 13 个空库，核对独立库/所有者/运行角色、`grants/` 白名单、`PUBLIC` 连接权限回收与每库 `CREATE SCHEMA` 名称未变。
2. 用 `python3 dashu-ai-services/database/check_layout.py` 复核 13 份基线、20 份授权、4 组链接候选、11 份本地候选、行上中文注释与「无未登记 SQL」，并注入跨库引用、断链、多余 SQL 三类反例断言门禁拒绝。
3. 按 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 复跑任务中心结果生命周期与材料撤权回归，以及整仓 `go test`、`go vet`、`go test -race`；复验部署脚本与身份空库初始化入口，确认无须改动与无回归。
4. 注入归属反例：把逻辑库目录放错服务、跨服务链接指向错仓、候选 SQL 落入统一入口、Schema 名被改名，断言登记脚本或权限检查拒绝且不留部分完成事实。
5. 按同一组条件复测并安全清理隔离库与角色；设计阶段只记录以上可复验步骤，不执行、不勾选 `P0-*`/`REL-*`/`BG-*` Case，不以静态校验替代真实联验。

## 归档记录（2026-12-28）

按[OpenSpec 约束 V1.0](<../../../../02-约束与规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)以 `openspec archive database-service-layout --skip-specs -y` 归档为 doc-only 变更 `2026-12-28-database-service-layout`；归档输出 `Task status: ✓ Complete`、跳过规格更新，仅有一项非阻断提示（`proposal.md` 的 Why 超过 1000 字符），与已归档的 `research-api` 同类。归档前 `openspec validate database-service-layout --strict` 通过、4/4 制品齐全、14/14 任务完成（`openspec instructions apply` 为 `all_done`）、四件套相对链接全部可解析、`python3 dashu-ai-services/database/check_layout.py` 通过（13 份空库基线、20 份授权、4 组链接候选、11 份本地候选）；严格校验与静态核对只是材料完整性证据。

归档后已把本变更四件套的 77 处相对链接按 `openspec/changes/archive/2026-12-28-database-service-layout/` 迁移并复核全部链接可解析，同时在[归档索引](<../../../../归档索引.md>)与[接口评审状态清单](<../../../../03-接口与协议/04-索引与台账/接口评审状态清单.md>)登记本轮设计裁决与 DG-G1–DG-G5 移交。

**归档 ≠ 解除 ≠ 启用。** 增量规格未合并进 `openspec/specs/`；[归属映射](<#归属映射设计裁决送审口径不是签认>) 13 行的送审口径、Q1–Q7 待决项、[差异登记](<#差异登记只登记不改正式文档>)、[引用同步清单](<#引用同步清单dg-g3-承接本变更只登记>)、DG-G1–DG-G5 五行 `GATE_PENDING` 与[后续真实联验计划（未执行）](<#后续真实联验计划未执行>)全部保留。13 个逻辑库目录、`dashu-ai-services/database/check_layout.py`、`grants/`、`candidate/`、13 份 `schema.sql` 首行注释、领域仓源 SQL、部署配置与方案/台账现行口径均未改动，`identity-db` 的 `ID-G1` 同样不变；12 部署单元、控制面公开 V1.0.10 与 `P0-BG`/`REL-05` 状态不变，未勾选任何验收 Case，不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行。
