# Tasks

> 口径提示：本变更是 doc-only 命名治理裁决。以下任务均为设计裁决、现行口径同步与静态核验；不编写业务代码、迁移脚本或初始化 DDL，不改业务契约语义、验收结论与门禁状态，不执行回填／角色重授／正式空库初始化，不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行。

## 1. 基线与红线核验（只读）

- [x] 1.1 按 `AID-01` 对照[总体方案 V3.5](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11.1、[成果技术方案](<../../../../dashu-document/01-技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) §2.1/§2.2、[归档索引](<../../../../dashu-document/归档索引.md>) 与 [OpenSpec 约束 V1.0](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1/§2，确认 12 部署单元工程标识形态、唯一例外与历史来源；以逐条出处核对清单验证，不以机器稿或目录现状反推规范。
- [x] 1.2 按 `AID-02`／`AID-06` 逐项核对控制面公开 V1.0.10 的 103 条路径／121 个操作、成果 API 分册字段与报文、13 逻辑库／7 工程标识计数、`Q3`／`Q6` 送审口径与 `R1`–`R8`／`RA-G1`–`RA-G5`、`P0-BG`／`REL-05` 状态；以「不改计数、不改契约、不改门禁」断言验证。
- [x] 1.3 按 `AID-03`／`AID-05` 全仓清点 `dashu-artifact-service` 共 63 行／20 个文件，按「现行口径 12 类／历史证据 8 类」分类，并确认工程内部 Go module、进程、`cmd/` 名与归档能力名不在统一范围；以[影响清单](design.md#影响清单)逐行对照验证。

## 2. 现行口径同步

- [x] 2.1 按 `AID-02`／`AID-03` 同步总体方案 3 处、成果方案 2 处、成果 API 分册 1 处、领域 API 公共约定 2 处与归档索引 `:38`／`:60` 两行；以现行材料旧标识残留 0、归档索引 `:63` 历史证据保留验证。
- [x] 2.2 按 `AID-03` 同步[控制面目标机器稿](<../../../dashu-control-panel/openapi.control-v2-target.yaml>) 8 处、[交接机器稿](<../../../dashu-control-panel/openapi.control-v2-handoff-review.yaml>) 6 处与[生成脚本](<../../../dashu-control-panel/generate_control_protocol.py>) 6 处；`x-target-*` 字段名、方法、路径、字段、Schema、错误码与操作计数不变，以 YAML 可解析与路径计数 103／23 验证。
- [x] 2.3 按 `AID-03` 把成果方案 §2.1「不改变既有模块标识」改写为「按 2026-12-29 命名统一裁决取 `dashu-artifact`；原标识只在归档四件套与历史复测记录作历史证据保留」，并注明 Go module／进程／`cmd/` 属工程内部命名；以新旧口径可判定且未波及归档材料验证。

## 3. 目录、变更与能力名

- [x] 3.1 按 `AID-04` 把成果仓 `dashu-artifact-service/` 改名为 `dashu-artifact/`，同步 `database/artifact/schema.sql` 头部依据行；DDL 正文、17 张表、242 字段、242 条逐字段中文行上注释与命名约束计数不变，以 SQL 结构静态核对验证。
- [x] 3.2 按 `AID-04` 把活跃变更 `2026-12-29-dashu-artifact-service-db` 改名为 `2026-12-29-dashu-artifact-db`、能力目录 `artifact-service-db/` 改为 `artifact-db/`，四制品内的 SQL 路径、变更 ID、能力名与相对链接同步；`ASDB-01`–`ASDB-08`、`ASDB-Q*`／`ASDB-G*` 编号不变，以 `openspec status --change` 4/4 制品齐全与链接核对验证。
- [x] 3.3 按 `AID-05` 复核归档 `openspec/changes/archive/` 全部四件套、归档索引 `:63`、[directory-delivery-db 实测行](<../2026-12-29-dashu-directory-delivery-db/design.md>)、接口评审状态清单历史行与 `.workbuddy/memory/` 未被改写；以历史证据保留清单验证，不做全仓字符串替换。

## 4. 校验、差异与门禁移交

- [x] 4.1 按 `AID-07` 实测 `/Users/zouqifeng/.volta/bin/openspec` 2.4.2：`openspec validate 2026-12-29-unify-artifact-identifier --strict` 输出 `is valid`／退出码 0，`openspec status --change` 4/4 制品齐全；以独立捕获退出码验证，不把管道尾部退出码当作校验结果。
- [x] 4.2 按 `AID-07` 如实登记既有 `2026-12-29-dashu-artifact-db` 的 2 条长需求文本 WARNING 与 `2026-12-29-dashu-directory-delivery-db` 的 1 条 WARNING，均为 `has issues`／退出码 1（严格校验未通过）；以[实施核验记录](design.md#实施核验记录2026-12-29) 的退出码与 WARNING 条数验证，不借改名销项。
- [x] 4.3 按 `AID-07`／`AID-Q3` 登记 `python3 generate_control_protocol.py --check` 的环境编码 SyntaxError 阻塞，改以 `yaml.safe_load` 结构解析、字面量计数与相对链接静态核对；不谎报生成一致性复核通过，不绕过工具阻塞。
- [x] 4.4 按 `AID-08` 编写[差异登记](design.md#差异登记)、[Open Questions](design.md#open-questions) 与[阶段边界与门禁移交](design.md#阶段边界与门禁移交)，分开六类冲突并给出 `AID-Q1`–`AID-Q3`、`AID-G1`–`AID-G3`，均保持待决／`GATE_PENDING`；以逐行「类别 → 问题 → 承接与默认阻断」可判定验证。
- [x] 4.5 按 `AID-06`／`AID-08` 复核增量规格未并入 `openspec/specs/`、未改 `openspec/config.yaml`、未勾选 `P0-*`／`REL-*`／`BG-*` Case、未启用候选、未宣称责任域联签／结构冻结／契约冻结／真实联验／生产放行；以静态清单验证，归档不关闭门禁。

## Workflow follow-up

- 由成果、控制面、运维、数据库与文档治理责任域回签 `AID-Q1`／`AID-Q2` 的新旧名映射，并在可运行生成脚本的环境复跑 `--check`／`--check-handoff` 消解 `AID-Q3`；本变更不代替责任域回签。
- `AID-G1`–`AID-G3` 全为 `GATE_PENDING`；既有 `ASDB-*`、`RDDB-*`、`DDDB-*`、`DG/CG/CPDB-*`、`R1`–`R8`／`RA-G1`–`RA-G5`、`SSE-04`、`P0-BG`／`REL-05` 与 12 部署单元／13 逻辑库状态不变，严格校验或归档都不关闭门禁。
