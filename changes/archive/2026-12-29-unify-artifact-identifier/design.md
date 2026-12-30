# Design

## Context

动机见 [proposal.md](proposal.md#why)。权威基准依次为[总体方案 V3.5](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11.1、[成果技术方案 V1.0](<../../../../dashu-document/01-技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) §2.1/§2.2、[成果 API 分册](<../../../../dashu-document/03-接口协议/02-服务 API 分册/大树统一成果服务 API 接口详细设计-正式版-V1.0.md>) 文首、[领域 API 公共约定](<../../../../dashu-document/03-接口协议/02-服务 API 分册/大树领域服务 API 公共约定-正式版-V1.0.md>)、[归档索引](<../../../../dashu-document/归档索引.md>) 与 [OpenSpec 约束 V1.0](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1/§2。

关键现状：总体方案 §2 的 12 个核心部署单元中，第 12 行原为 `统一成果服务 dashu-artifact-service`，其余 11 个均为 `dashu-<领域>`；§2.0.1 主分册表与 §11.1 域名表沿用同一标识。全仓静态清点 `dashu-artifact-service` 共 63 行／20 个文件：现行材料 12 类、归档与历史证据 8 类。历史来源可追溯：成果方案 §2.1 原写「建议仓库 `dashu-ai-services/execution/dashu-artifact-service`（本机分组目录，不改变既有模块标识）」、§2.2 目录树同形；[归档变更 `implement-unified-artifact-service`](<../2026-12-28-implement-unified-artifact-service/design.md>) 的能力名 `unified-artifact-service`、机器稿 `artifact-service.openapi.draft.yaml`、Go module `dashu-ai/artifact-service`、进程 `artifact-service` 与 `cmd/artifact-service/` 形成一致的历史链条。因此该后缀是沿用既有模块标识，不是拼写偏差。

2026-12-29 用户裁决「统一为 `dashu-artifact`」。当前成果服务尚未落地为可运行工程：成果仓只有 `database/artifact/schema.sql` 评审稿（无 `go.mod`、`cmd/`、`internal/` 或线规机器稿），活跃变更 `2026-12-29-dashu-artifact-service-db` 为 doc-only 设计裁决，此时收敛标识的改动面最小。控制面[目标机器稿](<../../../dashu-control-plane/openapi.control-v2-target.yaml>) 8 处与[交接机器稿](<../../../dashu-control-plane/openapi.control-v2-handoff-review.yaml>) 6 处的 `x-target-domain-service`／`x-target-deployment-unit`／`x-target-domain-owners`／`x-target-deployment-units` 是目标归属登记，不是已接线服务；[生成脚本](<../../../dashu-control-plane/generate_control_protocol.py>) 的领域→部署单元映射与 `op()` owner 值同形。按 OpenSpec 约束 §1，工程标识属正式部署口径，须以独立变更登记差异，不以代码或目录现状反推规范。

## Goals / Non-Goals

**Goals:** 给出工程标识唯一形态、现行材料同步清单、目录／变更／能力名改法、历史证据与工程内部命名边界、差异登记、校验口径与 `AID-G1`–`AID-G3` 门禁移交，使「哪些引用必须同步、哪些历史证据不动」可判定、可复验。

**Non-Goals:** 不改业务行为、数据模型、接口语义、验收结论与门禁状态；不改 `database/artifact/schema.sql` 的 DDL 正文、17 张表、242 字段与 242 条逐字段中文行上注释；不改 12 部署单元、13 逻辑库／7 工程标识计数、控制面公开 V1.0.10 的 103 条路径／121 个操作、成果 API 分册字段与报文；不改归档四件套、历史复测记录与 `.workbuddy/memory/`；不改工程内部 Go module／进程／`cmd/` 名；不写业务代码、不执行迁移／回填／角色重授／正式空库初始化，不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行；增量规格不并入 `openspec/specs/`。

## Decisions

### D1 唯一权威与设计分层：方案定标识，清单定同步面

只以总体方案 §2／§2.0.1／§11.1 与成果方案 §2.1／§2.2 裁定工程标识，本设计只登记形态、同步清单与边界，不写业务规则、不维护第二份字段字典；机器稿 `x-target-*` 值与生成脚本映射表属现行口径的下游表达，不作权威来源。**取舍／备选：** 以控制面机器稿或成果仓目录现状反推标识，违反 OpenSpec 约束 §1「不得以实现反推规范」；把命名裁决写成接口变更会越过本变更边界，故都不选。

### D2 工程标识唯一形态 `dashu-artifact`

统一成果部署单元工程标识取 `dashu-artifact`，与 `dashu-identity`／`dashu-task`／`dashu-resource`／`dashu-knowledge`／`dashu-rd` 等同一 `dashu-<领域>` 形态，并与自有逻辑库／Schema `artifact`、建议库名 `dashu_artifact`、域名 `artifact.prod.ai.example.com` 自然对齐；不新增部署单元、不改第 12 行职责与独立部署理由。原 `dashu-artifact-service` 只在归档四件套与历史复测记录中作历史证据。**取舍／备选：** 保留原名并只在台账登记特例，可零改动但把不一致带入后续实施；只改新交付物而保留正式方案原名会形成双名，故都不选。

### D3 现行材料同步清单与不改动项

按 `AID-03` 逐类同步现行口径字面量；控制面 `x-target-*` 字段名不变，仅值随标识同步，`op()` 映射与 domain→deployment 映射表同步，方法、路径、字段、Schema、错误码、操作计数与「TARGET_DOWNSTREAM_GAP」状态一律不动。成果方案 §2.1 的「不改变既有模块标识」改写为「按 2026-12-29 命名统一裁决取 `dashu-artifact`；原标识只在归档四件套与历史复测记录作历史证据保留」，并注明 Go module／进程／`cmd/` 属工程内部命名、不在统一范围。**取舍／备选：** 全仓一次性替换会波及归档证据与历史复测记录，违反既有治理口径，故不选。

### D4 目录、活跃变更与能力名

`dashu-artifact-service/` → `dashu-artifact/`；`2026-12-29-dashu-artifact-service-db` → `2026-12-29-dashu-artifact-db`；能力目录 `specs/artifact-service-db/` → `specs/artifact-db/`。四制品内的 SQL 路径、变更 ID、能力名与相对链接按现行路径同步，`ASDB-01`–`ASDB-08` 需求编号、`ASDB-Q*` 与 `ASDB-G*` 门禁编号保持不变（属需求编号，不是工程标识）。归档索引 :60 的登记条目与链接同步，:63 的 CLI 复核补记作历史证据保留。**取舍／备选：** 连 `ASDB-*` 一起改名会切断需求追溯且无收益；改 SQL DDL 正文会伪装结构变更，故都不选。

### D5 历史证据与工程内部命名边界

`openspec/changes/archive/` 全部四件套（含 `implement-unified-artifact-service`、`result-api`、`dashu-harness-worker-db`、`dashu-rd-db`）、归档索引 :63、[directory-delivery-db 实测行](<../2026-12-29-dashu-directory-delivery-db/design.md>)、接口评审状态清单的历史复测记录与 `.workbuddy/memory/` 不改。Go module `dashu-ai/artifact-service`、进程 `artifact-service`、`cmd/artifact-service/`、`artifact-service.openapi.draft.yaml`、能力名 `unified-artifact-service` 属工程内部／历史能力命名，不参与 §2 部署单元标识形态判断。新旧名映射由 `AID-Q2` 登记，不另建映射表文件。**取舍／备选：** 把内部命名也统一会波及归档四件套与历史机器稿正文、超出用户裁决范围；新建映射表会与归档索引双重维护，故都不选。

### D6 校验、差异与门禁移交

严格校验用可用的 OpenSpec 2.4.2 CLI 并捕获真实退出码；既有变更的长需求文本 WARNING 与 `has issues`／退出码 1 如实登记为未通过，不借改名销项。相对链接、机器稿 YAML 结构、SQL 路径与字段注释口径以静态核对复核，工具阻塞单独登记。六类冲突分开登记并给出 `AID-Q1`–`AID-Q3` 与 `AID-G1`–`AID-G3`，均保持待决／`GATE_PENDING`；严格校验、四制品齐全或归档都不关闭门禁。**取舍／备选：** 以管道输出的尾部命令退出码当作校验通过，或把归档证据改写为新名以「消除残留」，分别违反证据口径与历史不改约定，故都不选。

## 影响清单

> 「同步」列为改名前该文件中的 `dashu-artifact-service` 字面量出现次数；改名后现行材料同名残留应为 0。

### 现行口径（已同步）

| 类别 | 位置 | 同步 |
|---|---|---:|
| 总体方案 | [大树总体技术方案-正式版-V3.5.md](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2 表、§2.0.1 表、§11.1 域名表 | 3 |
| 成果方案 | [大树统一成果服务技术方案-正式版-V1.0.md](<../../../../dashu-document/01-技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) §2.1 建议仓库、§2.2 目录树首行 | 2 |
| API 分册 | [成果 API 分册](<../../../../dashu-document/03-接口协议/02-服务 API 分册/大树统一成果服务 API 接口详细设计-正式版-V1.0.md>) 文首物理部署归属 | 1 |
| 公共约定 | [领域服务 API 公共约定](<../../../../dashu-document/03-接口协议/02-服务 API 分册/大树领域服务 API 公共约定-正式版-V1.0.md>) 宿主表与模块入口表 | 2 |
| 归档索引 | [归档索引](<../../../../dashu-document/归档索引.md>) `:38` 表、`:60` 现行登记条目 | 2 |
| 控制面目标机器稿 | [openapi.control-v2-target.yaml](<../../../dashu-control-plane/openapi.control-v2-target.yaml>) | 8 |
| 控制面交接机器稿 | [openapi.control-v2-handoff-review.yaml](<../../../dashu-control-plane/openapi.control-v2-handoff-review.yaml>) | 6 |
| 生成脚本 | [generate_control_protocol.py](<../../../dashu-control-plane/generate_control_protocol.py>) `op()` owner 值与映射表 | 6 |
| 成果库 SQL | `dashu-artifact/database/artifact/schema.sql` 头部依据行 | 1 |
| 成果仓目录 | `dashu-artifact-service/` → `dashu-artifact/` | — |
| 活跃变更 | `2026-12-29-dashu-artifact-service-db/` → `2026-12-29-dashu-artifact-db/`，四制品合计 | 24 |
| 能力目录 | `specs/artifact-service-db/` → `specs/artifact-db/` | — |

### 历史证据（保留不改）

| 类别 | 位置 | 口径 |
|---|---|---|
| 归档四件套 | `openspec/changes/archive/2026-12-28-implement-unified-artifact-service/`、`2026-12-28-result-api/`、`2026-12-29-dashu-harness-worker-db/`、`2026-12-29-dashu-rd-db/` 等 | 旧标识作命名来源与归属证据 |
| CLI 复核补记 | [归档索引](<../../../../dashu-document/归档索引.md>) `:63` | 旧 change ID 属当时实测记录，只追加证据不覆盖原文 |
| 实测行 | [directory-delivery-db design](<../2026-12-29-dashu-directory-delivery-db/design.md>) 复核补记 | 三条 change 的 `validate` 结果属历史证据 |
| 台账与记忆 | [接口评审状态清单](<../../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 历史行、`.workbuddy/memory/` | 历史复测记录不改 |
| 工程内部命名 | Go module `dashu-ai/artifact-service`、进程 `artifact-service`、`cmd/artifact-service/`、能力 `unified-artifact-service`、机器稿 `artifact-service.openapi.draft.yaml` | 不在 §2 部署单元标识形态范围 |

## 差异登记

| 类别 | 问题 | 承接与默认阻断 |
|---|---|---|
| 命名来源冲突 | 成果方案 §2.1 原写「不改变既有模块标识」，与用户 2026-12-29 裁决相反 | 现行方案按 D3 改写；归档材料保留原表述，`AID-Q1` 登记 |
| 现行／历史口径差异 | 归档四件套与历史复测记录仍写旧标识与旧 change ID | `AID-Q2` 登记新旧名映射，不全局替换、不改写证据 |
| 工具阻塞 | `generate_control_protocol.py` 在本环境以 `python3` 运行报源码编码 SyntaxError，无法执行 `--check` 生成一致性复核 | 改以 YAML 结构与字面量静态核对；`AID-Q3` 登记，不谎报生成校验通过 |
| 协议待联签 | 控制面 `x-target-*` 属目标归属登记，`R1`–`R8`／`RA-G1`–`RA-G5` 与 `SSE-04` 等状态不变 | 成果／控制面责任域；`AID-G2` 默认阻断，不宣称接线 |
| 门禁状态 | 既有 `ASDB-*`、`RDDB-*`、`DDDB-*`、`DG/CG/CPDB-*` 与 `Q3`／`Q6` 送审口径不变 | `AID-G1`–`AID-G3` 全 `GATE_PENDING`，不销项 |
| 历史证据冲突 | 归档索引 :63 与实测行的 `has issues`／退出码 1 结论与「制品齐全」并存 | 按 D6 如实登记严格校验未通过，不改历史行、不勾选 Case |

## 校验与工具边界

按 OpenSpec 约束 §2 使用 `/Users/zouqifeng/.volta/bin/openspec`（2.4.2）执行 `openspec validate <change-id> --strict` 与 `openspec status --change <change-id>`，独立捕获退出码，不以管道尾部命令的退出码替代。相对链接与锚点、机器稿 YAML 结构、成果 SQL 路径与逐字段中文注释口径以静态脚本复核。本变更四制品齐全不代表责任域回签、结构冻结、契约冻结、真实联验或可上线。

## Open Questions

| 编号 | 待决项 | 承接责任域与默认阻断 |
|---|---|---|
| `AID-Q1` | 成果方案 §2.1 原「不改变既有模块标识」表述与用户裁决的新旧口径是否需要责任域补签 | 成果／架构责任域；签认前现行方案按 D3 生效，不回退改名 |
| `AID-Q2` | 归档四件套与历史复测记录中旧标识／旧 change ID 的长期映射与查阅说明 | 文档治理／数据库负责人；只登记映射，不改写历史证据 |
| `AID-Q3` | `generate_control_protocol.py --check` 的环境编码阻塞何时修复，以及生成物一致性复验形式 | 控制面／工具责任域；修复前以静态核对为限，不宣称生成校验通过 |

## Migration Plan

1. **设计裁决（本变更，doc-only）**：只完成标识形态、同步清单、边界、差异与门禁登记；严格校验通过不等于责任域回签或结构冻结。
2. **现行口径同步（本轮已按用户裁决执行）**：按 D3／D4 同步方案、分册、索引现行行、机器稿、生成脚本、目录、活跃变更与能力名，静态复核链接、YAML 结构与 SQL 路径。
3. **责任域回签（`AID-G1`）**：成果、控制面、运维与数据库责任域回签工程标识与新旧名映射，确认控制面公开 V1.0.10 操作数与成果 API 分册正文未变。
4. **生成物同条件复验（`AID-G2`）**：在可运行生成脚本的环境复跑 `--check` 与 `--check-handoff`，核对 103 条路径／121 个操作与 `x-target-*` 值；候选与门禁仍默认关闭。
5. **真实联验与放行（`AID-G3`）**：由有权发布人按上线门禁与适用验收 Case 给出证据，归档不关闭门禁。

## 阶段边界与门禁移交

| 门禁 | 阶段与销项证据 | 状态 |
|---|---|---|
| `AID-G1` | 工程标识与新旧名映射由成果／控制面／运维／数据库责任域回签；确认 12 部署单元、13／7 计数与控制面公开 V1.0.10 不变 | `GATE_PENDING` |
| `AID-G2` | 生成脚本 `--check`／`--check-handoff` 同条件复跑、`x-target-*` 与协议待联签项联合签验、`AID-Q3` 销项 | `GATE_PENDING` |
| `AID-G3` | 真实联验与上线放行，含 `P0-BG`／`REL-05`、`R1`–`R8`／`RA-G1`–`RA-G5` 状态承接 | `GATE_PENDING` |

## 实施核验记录（2026-12-29）

- **现行口径同步：** 12 类现行材料与 3 处改名按 D3／D4 完成；改名后现行材料 `dashu-artifact-service`／`artifact-service-db` 残留 0（仅归档索引 `:63` 与 [directory-delivery-db 实测行](<../2026-12-29-dashu-directory-delivery-db/design.md>) 保留历史证据）。
- **机器稿结构：** 两份控制面 YAML 可按 `yaml.safe_load` 解析，`openapi.control-v2-target.yaml` 103 条路径、`openapi.control-v2-handoff-review.yaml` 23 条路径；新标识出现 8／6 处，旧标识 0 处，字段名与操作计数未变。
- **变更校验：** `openspec status --change 2026-12-29-dashu-artifact-db` 与 `--change 2026-12-29-dashu-directory-delivery-db` 均 4/4 制品齐全；`openspec validate 2026-12-29-dashu-artifact-db --strict` 返回 `has issues`、退出码 1，2 条 WARNING（`ASDB-01`／`ASDB-03` 需求文本 >500 字符）；`directory-delivery-db` 1 条 WARNING（`DDDB-01`）。以上为既有长需求文本告警，按 D6 如实登记为**严格校验未通过**，不借改名销项。
- **本变更校验：** `openspec validate 2026-12-29-unify-artifact-identifier --strict` 输出 `is valid`、退出码 0；`openspec status --change` 为 4/4 制品齐全。这只是材料完整性证据。
- **工具阻塞：** `python3 dashu-control-plane/generate_control_protocol.py --check` 在本环境报 `SyntaxError: Non-UTF-8 code starting with '\xe8' ... on line 857, but no encoding declared`（`-X utf8`／`PYTHONUTF8=1` 亦同），未执行生成一致性复核；已按 D6 改以静态核对并交 `AID-Q3`。
- **阶段边界：** 以上只作命名同步与材料完整性证据，不构成正式空库初始化、角色授权、同条件复测、真实联验或 `AID-G1` 销项；`AID-Q1`–`AID-Q3`、`AID-G1`–`AID-G3` 仍为待决／`GATE_PENDING`，不勾选 `P0-*`／`REL-*`／`BG-*` Case，归档不关闭门禁。

## 归档记录（2026-12-29）

按 [OpenSpec 约束 V1.0](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 以 `openspec archive 2026-12-29-unify-artifact-identifier --skip-specs -y` 归档为同名 doc-only 变更；归档输出 `Task status: ✓ Complete`、`Skipping spec updates (--skip-specs flag provided)` 与 `Change '2026-12-29-unify-artifact-identifier' archived as '2026-12-29-unify-artifact-identifier'`。归档前 `openspec status --change` 为 4/4 制品齐全、`openspec validate 2026-12-29-unify-artifact-identifier --strict` 输出 `is valid`／退出码 0（0 WARNING），20/20 任务完成；增量规格按同批 doc-only 口径未并入 `openspec/specs/`。

**归档层级迁移：** 归档目录加深一级，四制品 38 条含路径的相对链接按文件存在性重算；同期归档的 `2026-12-29-dashu-directory-delivery-db` 使 6 条原本指向活跃变更的链接需按新落位再次修正；[归档索引](<../../../../dashu-document/归档索引.md>) `:64` 的 6 条路径同步改指归档目录，结论、计数、承接登记与门禁状态不变。迁移后复核 51 条相对链接与锚点 0 失效，四制品仍为 4/4 齐全。

**工具边界：** 归档后 `openspec validate 2026-12-29-unify-artifact-identifier --strict` 与 `status --change` 报 `Unknown item`（CLI 只列活跃变更与现行能力），改以 `openspec validate --all --strict` 复核：退出码 1、3 条 WARNING（`2026-12-29-dashu-artifact-db` 的 `ASDB-01`／`ASDB-03` 需求文本 >500 字符，`workflow-definition-api` 主规格 Purpose 占位），`Totals: 1 passed, 2 failed (3 items)`。以上为既有问题，按 D6 如实登记，不借归档销项；`generate_control_protocol.py --check` 的环境编码阻塞仍由 `AID-Q3` 承接。

**阶段边界：** 归档不关闭 `AID-Q1`–`AID-Q3`、`AID-G1`–`AID-G3` 与既有 `ASDB-*`、`RDDB-*`、`DDDB-*`、`DG/CG/CPDB-*`、`R1`–`R8`／`RA-G1`–`RA-G5`、`Q3`／`Q6`、`P0-BG`／`REL-05`；候选默认关闭，归档 ≠ 解除 ≠ 启用。四制品齐全、严格校验与静态核对只作材料完整性证据，不代表责任域联签、结构冻结、契约冻结、同条件复测、真实联验或生产放行。
