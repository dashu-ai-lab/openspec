## 角色
你是一位专业的系统架构师和软件工程师。

## 背景
当前系统已完成技术方案的设计及各模块的 API 设计。上一轮检查结论：`dashu-artifact` 是[总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2.0.1 的 12 个核心部署单元之一；[统一成果服务技术方案 V1.0 正式版](<../../../dashu-document/01-技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) §7.1 `:584` 要求独立 PostgreSQL 库（建议 `dashu_artifact`、Schema `artifact`），但 `:588` 写着「正式空库入口拟为…当前尚未建立该正式基线」；既没有 OpenSpec `*-db` 设计裁决，也没有代码仓 `database/artifact/schema.sql`。

## 需求（本轮用户指令：补齐）
1. 按前几轮同一 doc-only 口径补齐统一成果服务的数据库设计：活跃变更目录内交付 `proposal.md`（能力名 `artifact-db`）、`design.md`、`tasks.md` 与 `specs/artifact-db/spec.md`（`ASDB-01`–`ASDB-08`），增量规格不并入 `openspec/specs/`。
2. 按[计量侧最终裁决](<../archive/2026-12-29-dashu-metering-db/prompt.md>) 单独交付 SQL 评审稿 `dashu-artifact/database/artifact/schema.sql`，仍标「评审稿，非冻结」，不冒充正式空库初始化入口；只需两个最小目录，不建 `go.mod`、源码、测试或其他工程骨架。
3. 只交付提案、设计、增量规格、静态核验口径、任务清单与 SQL 评审稿；不编写业务代码、迁移脚本或初始化 DDL，不执行回填／角色重授／正式空库初始化，不启用候选，不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行；不改 `openspec/config.yaml`、[归档索引](<../../../dashu-document/归档索引.md>)（由主会话统一登记）、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)，不归档本变更，不运行 `openspec` CLI（环境不可用）。

## 唯一权威基准
- [总体方案 V3.5](<../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11（`:1650`「数据所有权及库表设计规范（强制）」）。
- [统一成果服务技术方案 V1.0 正式版](<../../../dashu-document/01-技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) §2 架构及数据所有权、§4.4／§6、§7 数据库、对象及保留设计（`:584` 起最小表粒度与关键字段表格、跨纪元持久化契约）。
- [统一成果服务 API 分册 V1.0 正式版](<../../../dashu-document/03-接口协议/02-服务 API 分册/大树统一成果服务 API 接口详细设计-正式版-V1.0.md>)：只用于稳定标识、幂等键域、状态轴、head 决定与回执语义对齐；字段及报文唯一正文仍在分册。
- [数据库设计规范 V1.1（评审稿）](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7、[接口与事件设计规范 V1.3](<../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>)、[整体服务分层规范](<../../../dashu-document/02-约束规范/01 - 整体服务分层、边界与职责规范 V1.0（评审稿）.md>)、[领域驱动设计规范](<../../../dashu-document/02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)、[OpenSpec 规范驱动开发约束 V1.0](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)。
- [13 库归属映射](<../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)、[目录治理 `_review/standalone/` 六份独立候选库含 `artifact` 与 `Q3`／`Q6`](<../archive/2026-12-28-database-directory-governance/design.md#d2-评审区三分与归位规则>)、[控制面 13 库／7 工程标识归属表](<../archive/2026-12-29-dashu-control-plane-db/design.md#d3-库归属与持久化责任映射>)、[任务两库归属裁决样板](<../archive/2026-12-29-dashu-task/design.md>)。
- [归档索引](<../../../dashu-document/归档索引.md>) 与[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)（状态口径）、[result-api 归档 `R1`–`R8`／`RA-G1`–`RA-G5`](<../archive/2026-12-28-result-api/design.md#open-questions>)。
- 模板：[任务两库裁决](<../archive/2026-12-29-dashu-task/design.md>)、[最新一轮网关适配裁决](<../archive/2026-12-29-dashu-model-gateway-adapter-db/design.md>)；SQL 风格样板：[知识](<../../../dashu-knowledge/database/knowledge/schema.sql>)、[计量](<../../../dashu-metering/database/meter/schema.sql>)。

## 约束与口径
1. `dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 正式入口、13 份基线名、`check_layout.py` 登记与跨仓改造清单均已废弃；模块代码仓 `./database/{库名}/schema.sql` 是唯一现行口径，所有环境共用同一套结构口径，环境差异只限连接、账号、凭据与授权。
2. 不改 12 核心部署单元、13 逻辑库／7 工程标识计数；`artifact` 按 `DCG` `_review/standalone` 独立候选库与 `Q3`／`Q6` 处理，明确「送审口径，不是责任域签认、不写成第 14 个已登记逻辑库」，交 `ASDB-Q*` 待决。
3. 控制面零业务库；域外标识只存稳定引用并由权威 API 在线校验；禁止跨库外键／JOIN／共享写账号／分布式事务；外部调用在事务外；幂等按稳定操作 ID＋请求摘要＋持久回执，同键同参返原回执、同键异参拒绝、未知按原键查证。
4. 分开登记归属冲突、方案正式版与评审稿状态、目录口径冲突、协议待联签、门禁冲突与历史证据冲突，给出 `ASDB-Q1`–`ASDB-Q5` 与 `ASDB-G1`–`ASDB-G3` 且均为 `GATE_PENDING`／待决。
5. 相对链接：活跃变更目录到工作区根用 `../../../`，到归档变更用形如 `../archive/2026-12-29-dashu-task/design.md` 的相对路径；`spec.md` 在 `specs/artifact-db/` 下到工作区根用 5 层 `../../../../../`；所有相对链接用脚本静态验证可解析（含锚点尽量核对）。
6. 可用 `psql`／`initdb` 在 `.tmp-artifact-pgcheck` 下起隔离临时 PostgreSQL 空库做单文件 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 自洽验证并清理实例；若环境不允许则记录为未执行，不谎报通过。

本文件内容与 `proposal.md` 的 Why／What Changes／Capabilities／Impact 口径一致，不新增裁决或改变门禁状态。
