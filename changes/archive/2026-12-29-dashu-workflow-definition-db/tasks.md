# Tasks

## 1. 基线与红线核验

- [x] 1.1 按 WDDB-01 对照[总体方案 V3.5](<../../../../01-技术方案/大树总体技术方案-正式版-V3.5.md>) §11、[工作流定义服务技术方案 V1.0](<../../../../01-技术方案/大树工作流定义服务技术方案-正式版-V1.0.md>) §1/§2/§3/§5、[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7、[Definition API 正式版 V1.0](<../../../../03-接口协议/02-服务 API 分册/大树 Workflow Definition API 接口详细设计-正式版-V1.0.md>) §1/§2B 与[提示词](prompt.md)，确认 12 部署单元／13 逻辑库归 7 工程标识、两库要求、方案定归属与 SQL 定字段、字段行上中文注释、独立库／角色与门禁分期；以逐条出处核对记录验证，不以 `postgres.go`／`workflow-definition-migrate`／候选 `design_space.sql` 反推规范，不改任何代码、配置或候选。

## 2. 设计裁决

- [x] 2.1 按 WDDB-02/WDDB-03/WDDB-06 编写[两库归属裁决](design.md#d2-两库归属裁决与送审冲突)、[库表清单](design.md#库表清单业务事实级不是-ddl)、[方案 §3 → 设计基线映射](design.md#方案-3--设计基线映射)与[不建表清单](design.md#不建表清单与候选状态)：5 组 11 张目标表（首版 10、候选 1）逐表登记事实／业务键／并发约束／基线状态，组件目录库只记送审口径；以[作用域、业务唯一性与不可变版本](design.md#d6-作用域业务唯一性与不可变版本)及组合外键、强 ETag 条件写、禁止原地更新封存快照三类反例可判定验证，不按接口或节点拆表、不改 13／7 计数。
- [x] 2.2 按 WDDB-04/WDDB-05/WDDB-07 编写[所有环境统一一套 SQL](design.md#d4-所有环境统一一套-sql)、[字段级中文注释契约](design.md#d5-字段级中文注释契约)与[事务边界与并发裁决](design.md#事务边界与并发裁决)：所有环境统一一套 `<库名>/<库名>.sql`（无第二套基线或评审目录）、`check_column_notes` 覆盖、九类场景同一事务事实、外部调用在事务外、两阶段门禁独立键与生命周期三分支；以身份先例 `identity_auth.sql`、规范 §1 和协议 §2.10／§2B.4 逐项对照记录验证，不静默改写规范或门禁脚本。

## 3. 冲突登记与门禁

- [x] 3.1 按 WDDB-08 在[方案问题与协议问题登记](design.md#方案问题与协议问题登记)分开五类冲突（两库 vs 13 库归属、归档目录分类 vs 统一一套 SQL、D1–D6 待联签与首期禁用下架、既有门禁状态、历史代码／候选证据）并指名承接责任域与默认阻断；配合[Open Questions](design.md#open-questions) 的 `WDDB-Q1`–`WDDB-Q2`、[阶段边界与门禁移交](design.md#阶段边界与门禁移交)的 `WDDB-G1`–`WDDB-G2`、[Migration Plan](design.md#migration-plan)与[后续真实联验计划（未执行）](design.md#后续真实联验计划未执行)；以每行「问题 → 责任域 → 默认阻断」可判定、两行门禁均为 `GATE_PENDING` 且 `DG/CG/ID/CPDB-G*`、Q1–Q8 不受影响验证，不勾选 `P0-*`／`REL-*` Case。

## 4. 统一一套 SQL 的生成与复核

- [x] 4.1 按 WDDB-09 与[提示词](prompt.md)第 1/2/3 条生成 `dashu-workflow-definition/database/workflow_component_catalog/workflow_component_catalog.sql` 与 `dashu-workflow-definition/database/workflow_definition/workflow_definition.sql`：一库一目录、文件名与库名一致、所有环境共用、不按环境复制 DDL、不另设评审目录或第二套基线、只含首版 10 张目标表、每个字段正上方紧贴一行中文 `--` 注释，并按规范 §2–§4 落地命名约束、作用域组合外键、业务唯一键、条件 CHECK 与引用侧索引；以逐字段注释无缺漏、两库表清单与设计逐表一致、全部引用限于各自单库 Schema、候选不入库验证，不改既有代码或既有 DDL、不新建第三个库目录。
- [x] 4.2 用隔离临时 PostgreSQL 空库对两份 SQL 分别执行 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f <同名 SQL>`，记录表数／字段数／约束数／注释覆盖并清理临时实例；在[设计](design.md#统一一套-sql-的生成与复核本轮用户授权)登记路径、计数与阶段边界，以单文件执行无语法或依赖错误验证 DDL 自洽，明确该执行不是 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、不构成 `WDDB-G1` 销项、建库、授权或结构冻结。

## 5. 校验与交付边界复核

- [x] 5.1 在 `dashu-document/` 下执行 `openspec validate dashu-workflow-definition-db --strict` 与 `openspec status --change dashu-workflow-definition-db`，核对四制品顺序、能力路径 `workflow-definition-db`、规格场景格式与全部任务完成状态；以命令输出无错误且 4/4 制品齐全验证，结果只证明材料完整。
- [x] 5.2 静态复核四制品与两份 SQL的相对链接与锚点、`WDDB-01`–`WDDB-09` 逐项对应、10／1 基线状态与两库送审结论一致；以核对清单验证未新增第二套 `schema.sql` 基线或评审目录、未改 `grants/`／`check_layout.py`／`SERVICES`／部署配置与 Definition API 正式版 V1.0、未启用候选、未把增量规格并入 `openspec/specs/`、`WDDB-Q1`–`WDDB-Q2` 与 `WDDB-G1`–`WDDB-G2` 仍为 `GATE_PENDING`。

## Workflow follow-up

- 由定义服务责任人、数据库负责人与各责任域签认两库归属、目标表清单和目录/注释契约后再进入实施；本变更不代替责任域联签。
- 两份 SQL 是所有环境共用的唯一一套；正式空库初始化、候选启用与结构冻结仍按 `WDDB-Q1`–`WDDB-Q2`、`WDDB-G1`–`WDDB-G2` 及独立变更授权进行。
- 归档在评审与验收证据齐备后按[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 进行；归档不关闭任何 `GATE_PENDING` 门禁。
