## ADDED Requirements

### Requirement: DSL-01 唯一权威与「逻辑库 ≠ 服务」

统一数据库目录设计 MUST 以[总体方案 V3.5 正式版](<../../../../../../01-现行技术方案/大树总体技术方案-正式版-V3.5.md>) §2.0.1/§2/§11、[数据库设计规范 V1.1](<../../../../../../02-约束与规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1、`dashu-ai-services/database/check_layout.py` 现登记事实、[全产品验收清单](<../../../../../../06-补充资料/01-专项与评审/大树全产品测试验收清单 V1.0.md>) §684/§686 与[归档索引](<../../../../../../归档索引.md>) 为唯一基准。设计 MUST 明确 13 份空库基线是逻辑库而非 13 个服务，一个工程标识可持有多个独立库，但每库 MUST 保持独立数据库、所有者、最小权限运行角色与 `grants/` 授权，禁止跨库外键、JOIN、共享写账号与分布式事务。系统 MUST NOT 把 13 个逻辑库合并为 12 个服务库、把复用扩展库挂到控制面，MUST NOT 以代码或目录现状反推规范，MUST NOT 改 §2.0.1 的 12 部署单元清单。

#### Scenario: 逻辑库数量被当成服务数量
- **WHEN** 以 `check_layout.py` 的 13 份空库基线推断存在 13 个服务，或为凑「一服务一库」把 `task-runtime` 与 `material-authority` 合成一个库，或把 `model-gateway-adapter` 的两个扩展库挂到控制面
- **THEN** 按 §2/§11「同部署不合并权威」「每域独立库及访问身份」与 §105 复用基础设施另计拒绝；归属表标注 7 个服务/组件分组与「逻辑库 ≠ 服务」，保持每库独立库、所有者、运行角色与授权，不改 12 部署单元清单

#### Scenario: 以目录现状反推规范
- **WHEN** 用现有能力目录名、`cp_` 前缀、`governance/dashu-governance` 或控制面 V4 副本推断目标归属或宣布「现行布局即服务划分结论」
- **THEN** 归为历史证据与差异登记，以现行方案、`check_layout.py` 登记与领域仓源文件为准；不改写规范结论、不改验收 Case 状态

### Requirement: DSL-02 服务目录布局裁决

推荐布局 MUST 为两级 `database/<工程标识>/<逻辑库>/schema.sql`：只新增服务目录层并把现有 13 个能力目录原样移入，逻辑库目录名、`CREATE SCHEMA` 名（含 `cp_catalog`／`cp_delivery`）、表名、字段、角色、授权内容与 DSN 语义 MUST 全部保持现值；`check_layout.py` 与根级 `database/candidate/` MUST 保持根级。设计 MUST 记录备选方案及取舍：一级前缀平铺仍需额外归属登记且目录名与 §2.0.1 工程标识不直接对应；只补登记不改目录只是过渡手段；不按 12 部署单元合并领域库。系统 MUST NOT 在本变更中移动目录、重命名逻辑库或 Schema、新增/删除逻辑库、改任何 DDL。

#### Scenario: 顺手把历史前缀与能力名改成服务化名称
- **WHEN** 借按服务分组之机把 `cp_catalog`／`cp_delivery` 改名、把 `directory-delivery`／`execution-bounds` 改成服务名，或调整 `CREATE SCHEMA` 与表名
- **THEN** 按 Q2 拒绝并登记为另评的 DDL/迁移变更；本变更只加一层服务目录，SQL 结构、Schema 名、授权正文与迁移角色一律不动，不执行历史迁移或回填

#### Scenario: 分组被理解为可以放宽隔离
- **WHEN** 同一工程标识目录下多个逻辑库被要求共用一个所有者/运行角色、跨库外键或在同库用不同 Schema 冒充数据库隔离
- **THEN** 按数据库规范 §1 与总体 §11 拒绝：每逻辑库仍独立数据库与访问身份、独立 `grants/` 白名单，`check_refs` 仍禁止引用其他库；分组只改目录表述

### Requirement: DSL-03 归属登记与送审口径

设计 MUST 给出 13 个逻辑库的「工程标识 → 逻辑库 → Schema → 依据」映射并落到 `check_layout.py` 新增的 `SERVICES` 归属表作为唯一权威；每行依据 MUST 指向现行方案、登记脚本或领域仓源文件。以下 MUST 标为送审口径而非签认：`task-tariff` 推荐归 `dashu-metering`（Q1）、`directory-delivery` 归 `dashu-identity`（Q3）、`execution-bounds`／`gateway-dispatch` 归 `model-gateway-adapter` 且不计 12 部署单元（Q3）；`cp_catalog`／`cp_delivery` 前缀 MUST 只作历史术语标注。企业集成延期库 MUST 保留在 `archive/database/integration`，不进入新库初始化。系统 MUST NOT 用 Governance/控制面 V4 历史副本作目标归属证据，MUST NOT 代责任域签认 Q1／Q3，MUST NOT 另建与 `SERVICES` 双重维护的 README 归属表。

#### Scenario: 未签认归属被物理移动
- **WHEN** 在 `task-tariff` 目标归属或 `directory-delivery`／网关扩展分组未回签时，直接按送审口径建立目录并移动链接
- **THEN** `DG-G1` 默认阻断：保持现有位置与历史证据，只登记送审口径与承接责任域；签认后再进入 DG-G2，不以静态核对或脚本计数替代签认

#### Scenario: 历史副本被当成目标归属
- **WHEN** 用 `governance/dashu-governance/schema/007_task_tariffs.sql`、`access/dashu-control-panel/archive/schema-v4` 或已归档的拆分迁移方案判定费率/资源库的目标服务
- **THEN** 按归档索引「Governance 保留为迁移证据」标注为历史证据，目标归属以现行方案、`SERVICES` 依据列与责任域签认结果为准；不改 Schema 名、不复活延期集成库

### Requirement: DSL-04 登记脚本与链接的最小变更集

落地时 `check_layout.py` MUST 新增 `SERVICES` 归属表，`SCHEMAS`／`GRANTS`／`CANDIDATES` 的键 MUST 从 `<逻辑库>` 改为 `<工程标识>/<逻辑库>`；`check_refs` 的已知 Schema 集与单库 `allowed` 语义、`check_link` 的 `os.path.relpath` 相对链接校验、`check_column_notes` 的行上中文注释校验、末尾「发现未登记 SQL」检查 MUST 全部保持原语义，脚本 MUST NOT 连接数据库或执行 SQL。20 份 `grants/`、4 组链接候选（含 31 份 `identity/candidate`）与 11 份本地候选的计数、源文件位置与符号链接形式 MUST 保持不变；链接相对路径 MUST 按新层级重建并由 `check_link` 逐一复核。系统 MUST NOT 通配执行候选、历史、测试或授权 SQL，MUST NOT 把编号初始化脚本放进统一入口，MUST NOT 复制领域仓源 SQL 到统一目录。

#### Scenario: 链接重建后门禁语义被放宽
- **WHEN** 为让分组后脚本通过而放宽 `check_refs`、跳过 `check_link`、允许 `extra` 中的未登记 SQL，或把候选/授权脚本改为通配执行
- **THEN** 拒绝：门禁语义与输出计数（13 份空库基线、20 份授权、4 组链接候选、11 份本地候选）保持原值；逐项重建相对链接、注入跨库引用/断链/多余 SQL 反例断言拒绝

#### Scenario: 符号链接正文被复制成第二份
- **WHEN** 把 `grants/` 或 `candidate/` 链接替换为领域仓文件副本，或把 001–008 编号初始化脚本迁入统一入口
- **THEN** 按数据库规范 §1 与 `check_layout.py`「单文件候选与领域仓链接明确分开」拒绝；保持符号链接与源文件唯一正文，`extra` 检查会拒绝未登记 SQL

### Requirement: DSL-05 引用同步清单与边界

设计 MUST 按引用同步清单登记最小改动集：`check_layout.py`、20 份授权与候选链接、13 份 `schema.sql` 首行注释、[数据库设计规范](<../../../../../../02-约束与规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1、[总体方案](<../../../../../../01-现行技术方案/大树总体技术方案-正式版-V3.5.md>) §11、[任务中心方案 §3.1](<../../../../../../01-现行技术方案/大树任务中心服务技术方案-正式版-V1.0.md>)、[资源管理方案](<../../../../../../01-现行技术方案/大树资源管理服务技术方案-正式版-V1.0.md>)、[引擎方案 §7.4](<../../../../../../01-现行技术方案/大树工作流引擎技术方案-正式版-V1.0.md>)、[身份方案 §6.1](<../../../../../../06-补充资料/01-专项与评审/身份认证服务技术方案-正式版-V1.0.md>)、验收清单 §684/§686、归档索引与[接口评审状态清单](<../../../../../../03-接口与协议/04-索引与台账/接口评审状态清单.md>)。`TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 仍指向根级统一 SQL 目录、部署脚本当前未直引具体逻辑库目录，MUST 登记为「无须改动但须复验」；[身份认证服务 API 协议](<../../../../../../03-接口与协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>) 与[控制面公开 V1.0.10](<../../../../../../03-接口与协议/01-平台权威契约/大树控制面 API 协议-正式版-V1.0.10.md>) MUST 明确不在影响面。系统 MUST NOT 全量替换历史复测记录、改写验收结论与 Case 状态，MUST NOT 改任何方法、路径、字段或 Schema。

#### Scenario: 历史复测记录被批量改写
- **WHEN** 为统一路径把验收清单 §684 的「14 份基线」、2026-12-24 复测结论或已归档证据整段替换成新目录表述
- **THEN** 只补归属/口径说明并登记 Q4，历史记录维持原证据；现行 13 份（企业集成延期）与历史 14 份差异不改写结论，不勾选 Case

#### Scenario: 无关契约被牵连修改
- **WHEN** 要求同步改身份认证服务 API 契约、控制面公开 V1.0.10 的字段/错误码，或修改部署脚本中的证书、角色变量与 DSN 语义
- **THEN** 按影响面边界拒绝：这些位置不含库目录引用或已静态核对为无须改动；只做同条件复测与证据登记，不改正式线规

### Requirement: DSL-06 分阶段与门禁

设计 MUST 把设计裁决（本变更）／归属联签与结构改名（DG-G1、DG-G2）／文档与引用同步及空库复验（DG-G3、DG-G4）／真实联验与放行（DG-G5）四段分开，逐段登记承接责任域、销项证据与默认阻断行为，五行 MUST 记为 `GATE_PENDING`。严格校验与静态核对 MUST NOT 当作归属签认、结构冻结、链接重建、空库复验或放行证据；移交 ≠ 解除 ≠ 启用。

#### Scenario: 静态校验被用作放行证据
- **WHEN** `openspec validate database-service-layout --strict` 通过或归属表/引用清单静态核对完成后，要求把 `DG-G1–DG-G5` 批量销项、把候选标为已启用或勾选 `P0-*`/`REL-*`
- **THEN** 明确静态校验只证明材料完整；门禁仍为 `GATE_PENDING`，签认、链接重建、隔离库复验与放行由各责任域在承接阶段完成，本变更不代签

#### Scenario: 跨段动作被提前执行
- **WHEN** 在 DG-G1 签认前重建链接、在 DG-G2 门禁未过时执行 `psql` 或重授正式角色、在 DG-G4 复测前宣称空库基线与角色隔离通过
- **THEN** 按各段默认阻断行为停止并回到对应门禁；不执行 DDL、不改正式角色、不宣称验收通过，缺证时保持「未通过/未测试」状态

### Requirement: DSL-07 不改动项与兼容

本变更及后续结构改名 MUST NOT 改变 `schema.sql` 结构、`CREATE SCHEMA` 名、表名、字段、`grants/` 与 `candidate/` 内容、领域仓源 SQL、角色变量、隔离库 DSN 语义、12 部署单元清单与控制面公开 V1.0.10；历史编号脚本、Governance/控制面 V4 副本 MUST 只作迁移证据，MUST NOT 执行历史迁移、回填、双读或角色重新授权；根级 `database/candidate/` 的 11 份本地候选 MUST 保持现名与 `LOCAL_CANDIDATES` 键，不并入服务目录。

#### Scenario: 分组被当作结构冻结或版本升级
- **WHEN** 以「目录已按服务划分」为由调整 Schema 名、字段、授权矩阵、DSN 或把候选本地文件归档进服务目录，或要求升主版本/新增状态枚举
- **THEN** 明确改名属布局变更、不涉及已冻结结构；只登记差异与另评入口，不改 DDL、不自造枚举、不启用候选、不宣称结构冻结

#### Scenario: 企业集成延期库被复活
- **WHEN** 为凑齐服务目录把 `archive/database/integration` 迁回统一入口或把验收清单「14 份基线」当成现行应有 14 份
- **THEN** 按 `check_layout.py` 注释与总体 §2 延期口径拒绝；现行 13 份基线不变，差异登记为历史复测口径说明（Q4）

### Requirement: DSL-08 阶段边界与交付物

本变更 MUST 只交付提案、设计、增量规格、静态核验口径与可复验的后续计划：MUST NOT 移动目录、写 DDL、修改 `check_layout.py`、`grants/`、`candidate/`、`schema.sql` 内容或部署配置，MUST NOT 启用候选、宣称责任域联签、结构冻结、契约冻结、真实联验、`P0-BG`／`REL-05` 通过、生产放行或 OpenSpec 归档；严格校验 MUST NOT 当作门禁解除，增量规格 MUST NOT 并入 `openspec/specs/`。`identity-db` 变更的 `ID-G1`、控制面公开 V1.0.10 与 `P0-BG`／`REL-05` 状态 MUST 保持不变。

#### Scenario: 提案阶段被要求直接落地
- **WHEN** 要求在本变更中直接建立服务目录、迁移 13 个库、重建链接或修改 `check_layout.py`
- **THEN** 按用户本轮「先出设计提案」的选择与 OpenSpec 约束 §1 拒绝：本轮只完成裁决、映射、影响清单与门禁移交；实施按 DG-G1–DG-G5 承接

#### Scenario: 严格校验被当作门禁解除
- **WHEN** `openspec validate database-service-layout --strict` 与 `openspec status` 通过后，要求宣布目录归属问题已解决、关闭 `DG-G1–DG-G5` 或勾选验收 Case
- **THEN** 明确只证明材料完整；候选默认关闭、门禁仍 `GATE_PENDING`、`identity-db` 的 `ID-G1` 与相邻服务正式线规不变，后续联验计划只登记不执行
