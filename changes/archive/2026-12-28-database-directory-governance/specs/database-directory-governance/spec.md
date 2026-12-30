## ADDED Requirements

### Requirement: 三类目录语义与状态显式化（CG-01）

统一数据库目录MUST只表达三类语义：正式空库基线 `database/<工程标识>/<逻辑库>/`、单库评审索引 `database/<工程标识>/<逻辑库>/candidate/`、根级跨服务／未定归属评审区（显式非工程标识前缀）。目录命名MUST使「正式基线／评审候选」「独立库／增量」「已归属／未定归属」三层状态可判定，MUST NOT以目录现状反推规范，MUST NOT改变 `DSL-02` 两级布局裁决、`CREATE SCHEMA` 名或 DSN 语义。

#### Scenario: 根层服务目录与评审区可区分

- **WHEN** 在 `database/` 根层同时出现 7 个服务/组件目录与跨服务评审区
- **THEN** 评审区MUST带显式非工程标识前缀且MUST NOT被登记为第 8 个服务目录，`SERVICES` 归属表MUST NOT包含该评审区

#### Scenario: 逻辑库与服务不合并

- **WHEN** 按工程标识分组 13 个逻辑库
- **THEN** 每个逻辑库MUST保持独立数据库、所有者、运行角色与授权隔离，MUST NOT合并为「一服务一库」，MUST NOT改变 13 份空库基线计数

### Requirement: 评审区三分与归位规则（CG-02）

根级评审区MUST按登记类型分为链接候选、独立候选库、已有库增量三类子区；5 份控制面 V4 符号链接候选、6 份独立候选库 `schema.sql`、5 份已有库评审增量MUST分别登记目标 Schema 与归位条件。候选MUST保持「仅用于评审，不能成为初始化入口」语义，MUST NOT默认安装、通配执行候选／历史／测试／授权 SQL，MUST NOT删除或启用任何候选；13／20／4／11 计数与 `check_refs` 单库 `allowed` 语义MUST不变。

#### Scenario: 增量与独立库在目录层可区分

- **WHEN** 某候选目录名与 13 个正式逻辑库目录之一重名
- **THEN** 该候选MUST位于评审区增量子区内，其登记项MUST不含 `CREATE SCHEMA` 声明且列明目标逻辑库，MUST NOT被计入空库基线

#### Scenario: 未签认候选不升为基线

- **WHEN** `Q6` 长期归属未签认时尝试安装独立候选库 `schema.sql`
- **THEN** MUST被「禁止默认安装」与未登记 SQL 检查阻断，候选仍由 `LOCAL_CANDIDATES` 登记，不改变 `SCHEMAS`

### Requirement: 唯一权威登记与同名消歧（CG-03）

`check_layout.py` MUST以 `SERVICES`（工程标识 → 逻辑库 → Schema → 状态 → 依据）与 `REVIEW_ZONES`（三类子区 → 登记表 → 目标 Schema → 归位条件）作为「目录 → 服务 → Schema → 状态」唯一权威；MUST显式区分 `identity/candidate`（属 `identity_auth`、`CANDIDATES` 第 4 组、31 份符号链接）与根级评审区（跨服务／未定归属、5 份 V4 链接与 11 份本地候选）。`cp_catalog`／`cp_delivery` 等历史前缀只作术语标注，MUST NOT改名、MUST NOT做 V4 接管。

#### Scenario: 同名目录按上级语义判定

- **WHEN** 读取名为 `candidate/` 的目录
- **THEN** 其归属与用途MUST由上级目录及登记表共同判定，MUST NOT仅凭目录名推断属于某个服务；`SERVICES`／`REVIEW_ZONES` MUST与四张登记表一致

#### Scenario: 名实不符以登记表为准

- **WHEN** `context`／`project`／`rd`／`approval`／`authorization` 目录名与目标 Schema 不一致
- **THEN** MUST在登记表列明 `enterprise_context`／`project_management`／`rd_collaboration`／`review`／`iam`，MUST NOT以目录名改写 `CREATE SCHEMA` 名

### Requirement: 登记脚本与链接的最小变更集（CG-04）

`check_refs` 的已知 Schema 集与单库 `allowed` 语义、`check_link` 的 `os.path.relpath(src, dst.parent)` 校验、`check_column_notes` 的行上注释校验、`extra` 未登记 SQL 检查MUST保持原语义；脚本MUST继续不连接数据库、不执行 SQL。20 份 `grants/` 链接、31 份 `identity/candidate` 链接候选与 5 份 V4 链接候选MUST按新层级重建相对路径并逐条复核，13 份 `schema.sql` 首行注释只改目录表述、不动 DDL；输出计数MUST保持「13 份空库基线、20 份授权、4 组链接候选、11 份本地候选」。

#### Scenario: 链接重建后门禁仍生效

- **WHEN** 分区后运行 `python3 dashu-ai-services/database/check_layout.py`
- **THEN** 跨库引用、非符号链接、字段行上注释缺失与未登记 SQL MUST仍被拒绝，且输出计数MUST NOT变化

#### Scenario: 复制源文件被禁止

- **WHEN** 把 `grants/` 或 `candidate/` 符号链接替换为领域仓文件副本，或把历史编号初始化脚本迁入统一入口
- **THEN** MUST被 `check_link` 与 `extra` 检查拒绝，单文件候选与领域仓链接明确分开的约束MUST NOT被绕过

### Requirement: 引用同步与影响面边界（CG-05）

`CG-G3` MUST按引用同步清单逐项同步登记脚本、链接与注释、规范与总体、服务方案、验收与台账、测试与部署入口；历史复测口径只补说明、不改结论与 Case 状态。`TASK_TEST_DATABASE_DIR` MUST仍指向根级统一 SQL 目录；[身份认证服务 API 协议](<../../../../../../03-接口与协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>) 与[控制面公开 V1.0.10](<../../../../../../03-接口与协议/01-平台权威契约/大树控制面 API 协议-正式版-V1.0.10.md>) MUST不在影响面，MUST NOT改任何方法、路径、字段或 Schema。

#### Scenario: 隔离库测试入口不变

- **WHEN** 按新层级执行隔离库初始化复测
- **THEN** `TASK_TEST_DATABASE_DIR` MUST仍指向 `dashu-ai-services/database/` 根级目录，无需改代码但MUST同条件复测，部署脚本未直引具体逻辑库目录须登记为「无须改动但须复验」

### Requirement: 门禁分期与承接关系（CG-06）

命名与归属签认、结构与链接重建、文档口径同步、检查脚本与空库复验、真实联验与放行MUST分为 `CG-G1`–`CG-G5` 五段，每段MUST登记承接责任域、销项证据与默认阻断行为，状态均为 `GATE_PENDING`；`CG-G1` MUST承接 `DG-G1`／`Q6`，`CG-G2`–`CG-G5` MUST与 `DG-G2`–`DG-G5` 一一对应且MUST NOT越过其销项证据。移交MUST NOT等于解除或启用，本变更MUST NOT关闭 `DG-G1`–`DG-G5`、`ID-G1` 或 `Q1`–`Q7`。

#### Scenario: 静态校验不解除门禁

- **WHEN** `openspec validate ... --strict`、4/4 制品、任务完成度与 `check_layout.py` 全部通过
- **THEN** 只证明设计材料完整，`CG-G1`–`CG-G5` 与 `DG-G1`–`DG-G5` MUST仍为 `GATE_PENDING`，MUST NOT勾选责任域签认、结构冻结、真实联验或生产放行

### Requirement: 不改动项与阶段边界（CG-07）

本变更MUST只交付提案、设计、增量规格、静态核验口径与可复验的后续计划；MUST NOT移动或改名目录、MUST NOT写 DDL／SQL 迁移、MUST NOT改 `check_layout.py`／`grants/`／`candidate/`／`schema.sql` 内容与部署配置、MUST NOT改方案与台账正文、MUST NOT启用候选、MUST NOT把增量规格并入 `openspec/specs/`。`P0-BG`／`REL-05`、12 部署单元清单与控制面公开 V1.0.10 状态MUST不变。

#### Scenario: 归档不关闭门禁

- **WHEN** 本变更按 `--skip-specs` 归档为 doc-only 变更
- **THEN** 四份制品与 `CG-G1`–`CG-G5` 门禁MUST保留，候选默认关闭，数据库目录与 `check_layout.py` MUST原状保留，MUST NOT宣称设计冻结或生产放行
