# Spec Delta

## Purpose

规定统一成果部署单元工程标识的唯一形态、现行材料同步清单、目录／变更／能力名改法、历史证据与工程内部命名边界，以及校验和门禁移交口径，使「工程标识叫什么、哪些引用必须同步、哪些历史证据不动」在冻结前可判定、可复验，且不以改名改写业务契约或销项既有门禁。

## ADDED Requirements

### Requirement: AID-01 唯一权威与设计分层

工程标识裁决 MUST 以[总体方案 V3.5](<../../../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11.1、[成果技术方案](<../../../../../../dashu-document/01-技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) §2.1/§2.2、[归档索引](<../../../../../../dashu-document/归档索引.md>) 与 [OpenSpec 约束 V1.0](<../../../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1 为唯一基准。本变更 MUST 只裁决标识形态与同步边界，MUST NOT 改写业务行为、数据模型、接口语义或验收结论。

#### Scenario: 以代码目录现状反推标识
- **WHEN** 有人以成果仓目录名、控制面机器稿的 `x-target-*` 值或生成脚本映射表反推工程标识，或提议再次保留 `-service` 后缀
- **THEN** 以总体方案 §2 与用户 2026-12-29 裁决为准并登记差异，不静默改写正式方案，不改 12 部署单元计数

#### Scenario: 把命名变更当作业务变更
- **WHEN** 有人要求借本变更改方法、路径、字段、Schema、错误码、DDL 正文或验收 Case
- **THEN** 判定超出本变更范围，按 `AID-06` 拒绝并另立开发变更

### Requirement: AID-02 工程标识唯一形态

统一成果部署单元工程标识 SHALL 为 `dashu-artifact`，与其部署单元 11 个 `dashu-<领域>` 形态一致。原 `dashu-artifact-service` MUST NOT 出现在现行方案、契约机器稿、目录名、活跃变更名或能力名中，仅可作为归档四件套与历史复测记录里的历史证据出现。

#### Scenario: 现行材料出现旧标识
- **WHEN** 静态核对在现行方案、分册、索引现行行、目标／交接机器稿、生成脚本、成果 SQL 头部或活跃变更四制品中发现 `dashu-artifact-service`
- **THEN** 判为未同步，按 `AID-03`／`AID-04` 清单逐项改正并复核相对链接

#### Scenario: 复用扩展命名比对
- **WHEN** 有人以 `dashu-ai-services` 仓名、`dashu-ai-admin-web` 或工程内部 `artifact-service` 进程名主张其余服务也带后缀
- **THEN** 明确比对范围只限 §2 的 12 个部署单元工程标识，仓名与进程名不参与该形态判断

### Requirement: AID-03 现行材料同步清单

现行口径 MUST 同步总体方案 3 处、成果方案 2 处、成果 API 分册 1 处、领域 API 公共约定 2 处、归档索引现行行 2 处、控制面目标机器稿 8 处、交接机器稿 6 处、生成脚本 6 处与成果库 SQL 头部 1 处。控制面 `x-target-domain-service`、`x-target-deployment-unit`、`x-target-domain-owners`、`x-target-deployment-units` 的值 MUST 随标识同步，方法、路径、字段、Schema、错误码与操作计数 MUST NOT 改变。

#### Scenario: 机器稿字段被当作新契约
- **WHEN** 有人把 `x-target-deployment-unit: dashu-artifact` 读作新增部署单元、新增路由或已接线服务
- **THEN** 按总体 §2 与 API 分册文首判定为同一第 12 部署单元的标识同步，不增加公开操作、不宣称实施或放行

#### Scenario: 生成脚本与机器稿不一致
- **WHEN** `generate_control_protocol.py` 的领域→部署单元映射或 `x-target-*` 生成值与两份机器稿中的值不一致
- **THEN** 判为未同步并逐项核对；脚本因环境编码问题无法运行时，改以静态一致性核对并登记工具阻塞，不谎报生成校验通过

### Requirement: AID-04 目录、变更与能力名

成果仓目录 SHALL 为 `dashu-artifact/`；活跃变更 SHALL 为 `2026-12-29-dashu-artifact-db`，能力目录 SHALL 为 `specs/artifact-db/`。四制品中的路径、变更 ID、能力名与相对链接 MUST 同步，改目录 MUST NOT 改动 `database/artifact/schema.sql` 的 DDL 正文、17 张表、242 字段与 242 条逐字段中文行上注释。

#### Scenario: 相对链接因改名失效
- **WHEN** 活跃变更或归档索引条目内指向成果仓 SQL、变更目录或能力目录的相对链接在改名后无法解析
- **THEN** 按现行路径修正并逐条静态核对，不以口头确认代替链接校验

#### Scenario: 改名被当作结构变更
- **WHEN** 有人借目录改名调整表结构、字段注释、约束名、`CREATE SCHEMA` 名或 `artifact` 库归属
- **THEN** 按最终裁决与 `AID-06` 拒绝；SQL 仍标「评审稿，非冻结」，库归属仍为 `Q3`／`Q6` 送审口径

### Requirement: AID-05 历史证据边界

`openspec/changes/archive/` 全部四件套、[归档索引 CLI 复核补记](<../../../../../../dashu-document/归档索引.md>)、[directory-delivery-db 实测行](<../../../2026-12-29-dashu-directory-delivery-db/design.md>)、历史复测记录与 `.workbuddy/memory/` MUST NOT 因本变更改写。工程内部 Go module `dashu-ai/artifact-service`、进程 `artifact-service`、`cmd/artifact-service/`、`artifact-service.openapi.draft.yaml` 与能力名 `unified-artifact-service` SHALL 保留。

#### Scenario: 全局替换波及归档
- **WHEN** 有人提议对 `openspec/changes/archive/` 或历史复测记录做一次全仓字符串替换
- **THEN** 按既有治理口径拒绝；旧标识在归档材料中作历史证据，由 `AID-Q2` 登记差异与新旧名映射

#### Scenario: 内部命名被误判为工程标识
- **WHEN** 有人以 `cmd/artifact-service/` 或 Go module 名称主张工程标识未统一
- **THEN** 明确其属工程内部命名、不参与 §2 部署单元标识形态，不改名、不新增映射表

### Requirement: AID-06 不改动项与计数

12 个核心部署单元、13 逻辑库／7 工程标识、控制面公开 V1.0.10 的 103 条路径／121 个操作、成果 API 分册字段与报文、`R1`–`R8`／`RA-G1`–`RA-G5`、`Q3`／`Q6` 送审状态、`P0-BG`／`REL-05` 与既有 `ASDB-*`、`RDDB-*`、`DDDB-*` 门禁 MUST NOT 改变。本变更 MUST NOT 编写业务代码、执行迁移／回填／角色重授／正式空库初始化，增量规格 MUST NOT 并入 `openspec/specs/`。

#### Scenario: 改名被当作归属签认
- **WHEN** 有人主张工程标识统一即等于 `artifact` 库升为第 14 个已登记逻辑库或 `ASDB-G1` 销项
- **THEN** 拒绝；送审口径、门禁 `GATE_PENDING` 与 13／7 计数不变，不勾选验收 Case

#### Scenario: 严格校验被当作放行
- **WHEN** `openspec validate` 与 `status` 显示制品齐全或本变更无 WARNING
- **THEN** 只证明材料完整；不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行

### Requirement: AID-07 校验与工具边界

严格校验 MUST 使用可用的 OpenSpec 2.4.2 CLI 并记录真实退出码与 WARNING；既有变更的长需求文本 WARNING 与 `has issues`／退出码 1 MUST 如实登记为未通过，不借改名销项。相对链接、机器稿 YAML 结构、SQL 路径与字段注释口径 MUST 以静态核对或可执行工具复核，工具不可用时记录阻塞。

#### Scenario: CLI 校验输出被截断误读
- **WHEN** 管道输出使 `validate` 的退出码被 `tail` 等命令覆盖，或把 `has issues`／退出码 1 记作通过
- **THEN** 以独立执行并捕获退出码的结果为准，登记 WARNING 条数与真实退出码

#### Scenario: 机器稿结构被破坏
- **WHEN** 字面量同步后两份控制面机器稿无法按 YAML 解析，或 `x-target-*` 字段数量与改名前后不一致
- **THEN** 判为同步失败并回滚该处字面量，不以「仅改字符串」为由跳过结构复核

### Requirement: AID-08 差异登记与门禁移交

命名来源、现行／历史口径差异、工具阻塞、协议待联签、门禁状态与历史证据冲突 MUST 分开登记，给出 `AID-Q1`–`AID-Q3` 与 `AID-G1`–`AID-G3`，均保持待决／`GATE_PENDING`。归档不关闭门禁，责任域回签、新旧名映射生效确认与真实联验由后续独立变更承接。

#### Scenario: 差异被当作已解决
- **WHEN** 有人把归档材料中的旧标识或 CLI 复核补记里的旧 change ID 记为「待清理的残留」
- **THEN** 按 `AID-05` 判为历史证据，只登记差异与映射，不改写、不销项门禁

#### Scenario: 门禁被提前勾选
- **WHEN** 有人以静态核对、目录改名或四制品齐全作为 `AID-G1` 的销项证据
- **THEN** 拒绝；销项须由成果／控制面／数据库责任域给出回签与同条件复测证据
