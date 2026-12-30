# Design

## Context

动机见 [proposal.md](proposal.md#why)；本设计只记录现状证据与形成整改方案所需的约束。

- [评审结论](prompt.md)对 `dashu-knowledge/database/knowledge/schema.sql`（整改前 210 行，「评审稿，非冻结」）在隔离临时 PostgreSQL 空库以 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 加载成功，随后 15 组反例：静态计数 3 表／55 字段／55 条行上中文注释／24 命名约束（pk 3／uk 1／ck 20／fk 0）／9 显式索引／3 条 `COMMENT`，catalog 62 约束、13 索引，与[归档设计](<../2026-12-29-dashu-knowledge-db/design.md#sql-基线评审稿生成本轮用户授权非冻结>) `:137-143` 一致；实例已停止，仓库文件未改动。正向反例全部通过：双当前版本、双 ACTIVE 词项、`confidence='1.5'`、同键重放与同键异参均被拒，同事务切换与跨租户同 entry/version 允许，`fk_count=0` 且全部对象限于 `knowledge` 单库。
- `internal/knowledge-access` 的 Go 代码与 OpenAPI 无任何 SQL/DB 引用，与[归档设计 D2](<../2026-12-29-dashu-knowledge-db/design.md#d2-知识访问零业务库与上下文最小持久域>)一致，不存在 identity 那种「运行时代码与基线两套结构」冲突；知识服务方案 §3 及[企业上下文模块技术附件](<../../../../01-技术方案/模块附件/企业知识/大树企业上下文模块技术方案 V1.0（评审稿）.md>) §2 仍是库表清单的权威，`context_operation` 为设计侧推断表名（[D3](<../2026-12-29-dashu-knowledge-db/design.md#d3-精简表清单3-组-3-张目标表>)）。
- [企业上下文模块 API 附件](<../../../../03-接口协议/02-服务 API 分册/模块附件/企业知识/大树企业上下文模块 API 接口详细设计 V1.0（评审稿）.md>) §1 `:11` 定义 `Ref={id,version_id,digest}` 三字段必填；§5 `:174` 的 `MemoryEntry.digest` 必填、`:176` 明确 `ref.digest` 为权威版本摘要且不等同正文摘要、`:93` 明确 `content_digest` 只覆盖展示 UTF-8 字节；§4 要求「比较原 `version_id` 和权威摘要」，[归档设计 D8](<../2026-12-29-dashu-knowledge-db/design.md#d8-精简敏感数据保留与恢复>)要求沿原引用复核权限、精确版本及摘要。[归档设计](<../2026-12-29-dashu-knowledge-db/design.md#库表清单业务事实级不是-ddl>) `:88` 库表清单 B 亦要求「期限、**摘要**、当前标记与状态」。
- [数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1/§3/§4/§6 规定方案定归属与约束、SQL 定字段、`NOT NULL`／`UNIQUE`／`CHECK` 兜底、同域同库默认作用域组合外键、组合索引按实测、主键/唯一约束已有索引不重复创建、按时清理并明确索引与备份各自的保留路径。[企业知识服务技术方案 V1.0](<../../../../01-技术方案/大树企业知识服务技术方案-正式版-V1.0.md>) §4.3 明确排除专用失效队列与反向清单索引。
- [最终裁决](<../2026-12-29-dashu-metering-db/prompt.md>)以各模块代码仓 `./database/{库名}/schema.sql` 为唯一现行口径，`<库名>.sql` 正式入口、13 份基线名与 `check_layout.py` 登记一并废弃；磁盘 `database/knowledge/schema.sql` 合规，[归档设计](<../2026-12-29-dashu-knowledge-db/design.md>) `:60/:137/:241` 与[归档索引](<../../../../归档索引.md>) `:53` 曾写 `knowledge.sql`，属文档未同步（与 identity-db 同类），本轮用户授权整改后 `:53` 已同步为 `schema.sql` 口径，归档四件套表述保留历史证据。
- `knowledge` 库名／Schema 是送审命名（`KDB-Q1/Q2/Q7`），13 库归属映射、DCG `Q3`（`context`→`enterprise_context` 名实不符）、`SERVICES`／`REVIEW_ZONES`、12 部署单元与 `grants/` 未签认；[归档设计](<../2026-12-29-dashu-knowledge-db/design.md#阶段边界与门禁移交>) `:208-218` 的 `KDB-G1`–`G5` 全 `GATE_PENDING`，`CREATE SCHEMA knowledge`（SQL `:22`）无 AUTHORIZATION/REVOKE 由 `KDB-G2` 承接。目录 `database/` 仍是未跟踪目录，归档四件套按既有口径作历史证据不改。

## Goals / Non-Goals

**Goals:**

- 把[评审结论](prompt.md)的 1 个 P1 字段缺口、5 类 P2 兜底/清理缺口、文件名与措辞漂移、归属与门禁状态，收敛为 `IDB-01`–`IDB-07` 可判定要求与按顺序可复验的任务。
- 明确「哪些差距补在 DDL、哪些只登记待裁决、哪些只同步文档」，并给出每项反例与执行计划的复验方式。
- 保持「评审稿、非冻结」阶段边界：整改不制造第 14 个已登记逻辑库、不解除门禁、不把静态证据当放行。

**Non-Goals:**

- 本轮 `propose` 不改任何 SQL、归档设计/规格/任务、索引、台账与部署配置，不编写业务代码、迁移或回填；不执行正式空库初始化或同条件复测。
- 不改写[企业上下文模块 API 附件](<../../../../03-接口协议/02-服务 API 分册/模块附件/企业知识/大树企业上下文模块 API 接口详细设计 V1.0（评审稿）.md>)、[企业知识服务 API 正式版 V1.0](<../../../../03-接口协议/02-服务 API 分册/大树企业知识服务 API 接口详细设计-正式版-V1.0.md>)与正式技术方案；不在本文维护第二份手写字段字典。
- 不代责任域裁决 `KDB-Q1/Q2/Q4/Q7`，不冻结结构或契约，不启用候选，不勾选 `P0-14-*`／`P1-14-*`／`REL-11/12` Case；增量规格不并入 `openspec/specs/`。

## Decisions

### D1 唯一权威与整改分层：P1 补 DDL，口径差只登记

以总体方案 V3.5 §8/§11、[企业知识服务技术方案 V1.0](<../../../../01-技术方案/大树企业知识服务技术方案-正式版-V1.0.md>) §3/§4.3/§5、[企业上下文模块 API 附件](<../../../../03-接口协议/02-服务 API 分册/模块附件/企业知识/大树企业上下文模块 API 接口详细设计 V1.0（评审稿）.md>) §1/§4/§5、[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) 与[归档设计](<../2026-12-29-dashu-knowledge-db/design.md>)为基准；[评审结论](prompt.md)只作证据，不作新权威。按证据强弱分三层：**可即时补的 DDL 缺口**（`memory_version.digest`、`content_digest` 独立 CHECK、`synonyms` 类型、CONFIRMED 回执、事件去重、清理索引）；**须裁决的口径差**（同域多态引用、`Ref` 单列编码契约、保留窗口）；**仅文档同步**（文件名、D6 措辞）。**取舍／备选：** 备选「把评审结论全部写成冻结 DDL 立即执行」越过 `KDB-Q1`／`Q7` 签认并把 `KDB-Q4` 待决口径固化，故不选；备选「因是评审稿而全部只登记不改」会让 API 附件 §4 的精确版本/摘要复核缺持久依据，故不选。

### D2 P1：权威摘要与正文摘要双轨，不合并语义

`memory_version` 补 `digest varchar(71) NOT NULL` + `^sha256:[0-9a-f]{64}$` 格式 CHECK，与 `glossary_version.digest`／`ck_glossary_version_digest` 同形；`content_digest` 复用等价格式但另立独立 CHECK `ck_memory_version_content_digest_format`，使 `ck_memory_version_content_digest` 在 `content IS NULL` 时不再因整体为真而放行任意字符串（`content_ref` 分支可写 `GARBAGE-NOT-A-DIGEST` 已实测）。`ck_memory_version_content_xor`、`content` 非空时必填正文摘要的规则保持，新增字段按规范 §1 补行上中文注释并同步[归档设计](<../2026-12-29-dashu-knowledge-db/design.md#d6-字段级中文注释契约>)的注释契约口径。**取舍／备选：** 备选「把 `content_digest` 复用为 `digest`」与 API 附件 `:176`「不等同片段正文摘要」和 `content_digest` 字段注释「不与权威版本摘要互代」冲突，故不选；备选「用 `ETag`／`version_id` 代替摘要」与[归档设计 D7](<../2026-12-29-dashu-knowledge-db/design.md#d7-事务幂等版本并发与事件归属>)冲突，故不选。

### D3 P2：数据库兜底补缺口，应用语义不入库

按规范 §3 `:29` 用 `CHECK`／`UNIQUE` 兜底，不只在应用先查再插：`synonyms` 加 `jsonb_typeof(synonyms) = 'array'`（NULL 允许，`synonyms` 字段注释已称「jsonb 字符串数组」）；`context_operation` 加 `state <> 'CONFIRMED' OR receipt IS NOT NULL`（整改前实测 CONFIRMED + NULL 回执可入库，与规范 §4 `:36`「持久回执」冲突）；`source_event_id` 加部分唯一索引（整改前实测同一 `evt-1` 两行），仅对非空可信源事件生效，不改[归档设计 D7](<../2026-12-29-dashu-knowledge-db/design.md#d7-事务幂等版本并发与事件归属>)「源事件不替代在线验权、乱序重放不绕过条件写」。**取舍／备选：** 备选「把同键异参 `409002` 也写成数据库约束」会把应用层按 `request_digest` 恢复原回执与拒绝异参的语义错误地转给 `uk_context_operation_idempotency`，故不选；备选「对 `source_event_id` 建全列唯一」会让大量 NULL 行冲突，故用部分唯一索引。

### D4 同域多态引用：登记偏差，交 KDB-Q4 裁决

`context_operation.entry_id/version_id` 可引用 `ghost-entry/ghost-version`，[归档设计](<../2026-12-29-dashu-knowledge-db/design.md#sql-基线评审稿生成本轮用户授权非冻结>) `:142` 称「因候选目标可选不建跨表外键」，但两张版本表与本表是**同库同域**，规范 §3 `:30` 默认要求作用域组合外键，且 `kind` 已能判定目标表；这是术语/口径偏差而非跨库引用需求。方案固定为：**先登记、后裁决** —— 本变更保持 `fk_count=0` 与候选默认关闭，把「按 `kind` 分两对可空组合外键（含环境/租户作用域）」作为备选交 `KDB-Q4`；裁决前不补 FK、不改跨库边界。**取舍／备选：** 备选「立即补两对组合外键」在未签认的物理表归属上固化设计推断，故不选；备选「维持无 FK 且不登记」把规范默认要求的偏离隐去，会让 `KDB-G1` 缺核对项，故不选。

### D5 清理路径：索引同序、执行计划可复核，不扩表

整改前 `invalidated_at` 完全无索引，实测 `enable_seqscan=off` 下仍 Seq Scan+Filter；`expires_at`/`created_at` 仅在组合索引第 6/3 列，清理与[归档设计 D8](<../2026-12-29-dashu-knowledge-db/design.md#d8-精简敏感数据保留与恢复>)恢复对账需全索引扫描。方案为补与清理条件同序的前导索引并按规范 §4 `:34` 提供代表性数据与参数下的 `EXPLAIN ANALYZE` 计划（写操作只在隔离测试库复核），同时按 §4 `:35` 检查不与 PK/UK 索引重复、评估写放大；保留期数值不冻结。**取舍／备选：** 备选「建专用失效队列表或反向清单索引」被方案 §4.3 明确排除；备选「把过期列一律改为主键前缀」破坏作用域组合键与稳定排序游标，故不选。

### D6 文档同步与门禁顺序：先签认，后同步，最后复测

按[最终裁决](<../2026-12-29-dashu-metering-db/prompt.md>)，SQL 侧 `schema.sql` 合规，已按本轮用户授权同步的是[归档索引](<../../../../归档索引.md>) `:53` 与活动材料的文件名表述；归档四件套（含 `:60/:137/:241` 与[实施核验记录](<../2026-12-29-dashu-knowledge-db/design.md#实施核验记录2026-12-29doc-only-设计侧>)）按既有口径保留历史证据不改。[归档设计 D6](<../2026-12-29-dashu-knowledge-db/design.md#d6-字段级中文注释契约>) `:64` 称「同范围同语言规范化词项仅一条有效记录由业务契约校验而不写成数据库约定」，而 `uk_glossary_version_active_term` 与归档设计 `:142` 已用部分唯一索引实现；按规范 §3 `:29`「必须用 UNIQUE 兜底」**DDL 侧更合理**，登记为待同步措辞而非删除索引。`Ref={id,version_id,digest}` 压成 `source_ref`／`content_ref`／`approval_ref` 单列 varchar 无编码契约，属 D3 已登记「物理表名与字段无权威依据」与 `KDB-Q4` 待签认的建模口径，不判为冻结缺陷。顺序固定为 `KDB-Q1/Q2/Q7` → 文档同步与 `grants/`／角色隔离证据 → `KDB-G4` 同条件复测，未签认不并入统一入口、不执行空库初始化；本轮用户授权只对「评审稿，非冻结」内的 P1/P2 整改与文件名同步开例外（见[实施核验记录](<#实施核验记录2026-12-29本轮用户授权整改评审稿非冻结>)），不代签认、不改变上述顺序对正式初始化、授权与复测的阻断。**取舍／备选：** 备选「先改 DDL 再补签认」与[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2「发现冲突先确认，不得以实现反推规范」冲突；备选「按 D6 措辞删索引」违反规范 §3，故都不选。

## Risks / Trade-offs

| 风险 | 缓解 |
|---|---|
| 新增 `digest NOT NULL` 与 `content_digest` 独立 CHECK 改变评审稿计数与既有反例样本 | 只在空库评审稿上改，同步行上注释、计数与复验记录；按规范 §5 首版空库初始化口径不写历史迁移/回填，实例复测后清理 |
| 部分唯一索引与状态 CHECK 增加写放大，或未覆盖 NULL 语义 | 索引仅对非空/目标状态生效，逐项写反例（数组形状、CONFIRMED 无回执、`evt-1` 重复）并评估执行计划与维护成本 |
| `KDB-Q4` 裁决若要求组合外键，会影响 `fk_count=0` 的既有结论与归档计数 | 本变更只登记备选，裁决后另按变更更新规格与任务；不改写归档历史证据 |
| 文件名/D6 措辞同步被误读为结构或归属签认 | 明确「SQL 侧合规、仅文档同步」「归档四件套不改」，同步项附 `KDB-Q1/Q2/Q7` 默认阻断 |
| 静态校验、隔离空库自洽与 15 组反例被当作放行证据 | 按 `IDB-06` 明示不等于 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测，`KDB-G1`–`G5` 保持 `GATE_PENDING` |

## Migration Plan

1. **提案阶段（本轮，doc-only）**：交付 `proposal.md`、`specs/database-baseline-conformance/spec.md`、`design.md`、`tasks.md`；执行 `openspec validate improve-database --strict` 与 `openspec status --change improve-database`，核对 4/4 制品、7 要求／14 场景与相对链接；不改 SQL、归档材料、索引与台账。
2. **归属签认（阻断项）**：由知识服务责任人、数据库负责人与各责任域裁决 `KDB-Q1`／`Q2`／`Q7`（含新库名与 13 库映射、DCG `Q3` 的承接），`KDB-Q4` 裁决同域引用与 `Ref` 编码契约；未签认不进入第 3 步。
3. **SQL 与文档整改**：按 `IDB-01`→`IDB-05` 顺序补字段/CHECK/索引、同步[归档索引](<../../../../归档索引.md>)与活动材料表述、登记 D6 措辞差异；逐项以反例、静态计数与代表性执行计划复验，新增字段补行上中文注释。
4. **授权与同条件复测**：按 `KDB-G2` 补 `grants/` 与角色隔离证据，按 `KDB-G4` 用 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测核心约束、注释覆盖、条件写并发、幂等重放与撤权恢复；反例可整理为 CI 夹具但不勾选验收 Case。
5. **回退与放行边界**：评审稿从未进入生产，回退即撤回未签认的 DDL/文档改动并保留归档历史证据；不写反向脚本作为数据恢复。真实联验与上线放行仍由有权发布人按 `KDB-G5` 与适用验收 Case 给出。

## 差异登记与门禁移交

| 类别 | 差异 | 承接 | 默认阻断 |
|---|---|---|---|
| 字段缺口（P1） | `memory_version` 缺权威 `digest`；`content_digest` 格式 CHECK 在 `content_ref` 分支可绕过 | `IDB-01`／`KDB-G1` | 未补前 `content_ref` 分支无可返回版本摘要，不得宣称 §4 精确版本/摘要复核成立 |
| 兜底与清理（P2） | 数组形状、CONFIRMED 回执、事件去重、`invalidated_at` 等无前导索引 | `IDB-02`／`IDB-04`／`KDB-G4` | 反例与执行计划未复验不销项 |
| 口径偏差 | 同域多态引用无 FK、`Ref` 单列编码契约 | `KDB-Q4` | 裁决前不加 FK、不改基线计数 |
| 文档漂移 | `knowledge.sql` vs `schema.sql`；D6 措辞 vs 部分唯一索引 | `IDB-05`／`KDB-Q2` | 归档四件套作历史证据不改，磁盘文件名不回退 |
| 归属与门禁 | `knowledge` 送审命名、`grants/` 缺失、`CREATE SCHEMA` 无 AUTHORIZATION | `KDB-Q1`／`Q2`／`Q7`／`KDB-G1`–`G5` | 全 `GATE_PENDING`，未签认不并入统一入口、不执行空库初始化 |

**移交 ≠ 解除 ≠ 启用。** 本变更不改动 `KDB-Q1`–`Q7`、`KDB-G1`–`G5`、`KN-G1`–`G5` 与既有 `DG/CG/ID/CPDB/WDDB/HWDB/RDB/MDB/TDB-*` 门禁状态，不改 13 库／7 工程标识、12 部署单元、`SERVICES`／`REVIEW_ZONES`、`check_layout.py`、企业知识服务 API 正式版 V1.0 与控制面公开 V1.0.10 状态。

## 需求与设计裁决对应

| 要求 | 设计裁决 | 复验方式 |
|---|---|---|
| `IDB-01` | [D2](<#d2-p1权威摘要与正文摘要双轨不合并语义>) | 缺/非法 `digest`、非法 `content_digest` 反例与 `content_ref` 分支 Ref 复核 |
| `IDB-02` | [D3](<#d3-p2数据库兜底补缺口应用语义不入库>) | 非数组 `synonyms`、CONFIRMED 无回执、重复 `evt-1`、同键重放/异参反例 |
| `IDB-03` | [D4](<#d4-同域多态引用登记偏差交-kdb-q4-裁决>) | `fk_count`、幽灵引用核对与 `KDB-Q4` 裁决记录 |
| `IDB-04` | [D5](<#d5-清理路径索引同序执行计划可复核不扩表>) | `EXPLAIN ANALYZE` 计划、索引列序与 PK/UK 重复检查 |
| `IDB-05` | [D6](<#d6-文档同步与门禁顺序先签认后同步最后复测>) | 相对链接/锚点复核、归档四件套不改的文件清单 |
| `IDB-06` | [Migration Plan](<#migration-plan>)、[差异登记与门禁移交](<#差异登记与门禁移交>) | 严格校验、4/4 制品、门禁状态表与未执行复测的显式登记 |
| `IDB-07` | [Goals / Non-Goals](<#goals--non-goals>)、[D1](<#d1-唯一权威与整改分层p1-补-ddl口径差只登记>)、[实施核验记录](<#实施核验记录2026-12-29本轮用户授权整改评审稿非冻结>) | 交付边界清单：仅本变更四制品、经授权的 `schema.sql` 评审稿与[归档索引](<../../../../归档索引.md>) `:53` |

## 实施核验记录（2026-12-29，本轮用户授权整改，评审稿非冻结）

**授权边界：** 用户本轮「按你的建议修复」授权按[评审结论](prompt.md)优先级在 `dashu-knowledge/database/knowledge/schema.sql` 这一「评审稿，非冻结」内落地 P1→P2 的 DDL 整改与[归档索引](<../../../../归档索引.md>) `:53` 文件名同步；**该授权不是责任域签认**：`KDB-Q1/Q2/Q7`、`KDB-Q4` 仍待裁决，任务 2.1／2.2、5.3、6.1 仍阻断，13／7 归属计数、12 部署单元、`grants/`／角色隔离、`TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测与 `KDB-G1`–`G5` 状态不变。归档四件套、归档设计 D6 措辞、正式方案与 API 契约均未改写。

**整改明细与静态口径：** `memory_version` 增 `digest varchar(71) NOT NULL` 及字段正上方中文注释，新增 `ck_memory_version_digest`、`ck_memory_version_content_digest_format`、`ck_glossary_version_synonyms`、`ck_context_operation_confirmed_receipt` 四条 CHECK，同步 `content_digest`／`synonyms`／`state`／`source_event_id` 四处注释；新增 `uk_memory_version_source_event`（部分唯一）与 `idx_glossary_version_invalidated`、`idx_memory_version_invalidated`、`idx_memory_version_expiry`、`idx_context_operation_retention` 四个与清理条件同序的部分索引。整改后 236 行、3 表／56 字段／56 条行上中文注释（19／20／17）／28 命名约束（pk 3／uk 1／ck 24／fk 0）／14 显式索引／3 条 `COMMENT`；catalog 3 表／56 字段／67 约束／18 索引／0 FK，`memory_version.digest` 为 `NOT NULL`，按 `(indrelid, indkey)` 精确核对非部分索引 0 组重复、部分索引 8 个，全部对象限于 `knowledge` 单 Schema。

**反例与计划证据：** 隔离 PostgreSQL 19 空库（复用 `.tmp-pgcheck/data`，端口 55441，新建 `fixcheck` 库）`psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 加载成功；13 组正反例全部符合预期：缺/非法 `digest`、`GARBAGE-NOT-A-DIGEST`、非数组 `synonyms`、CONFIRMED 无回执、重复 `evt-1`、同键异参、双 ACTIVE 词项被各自约束拒绝；合法 `content_ref` 分支（digest 必填、content_digest 可空）、合法数组同义词、CONFIRMED 带回执、多个 NULL 事件行与跨租户同事件坐标、幽灵引用（`fk_count=0` 待 `KDB-Q4`）均按设计允许。`SET enable_seqscan=off` 下 `EXPLAIN (ANALYZE, COSTS OFF)` 的四条清理路径分别命中 `idx_glossary_version_invalidated`（Bitmap Index Scan）、`idx_memory_version_invalidated`（Bitmap Index Scan）、`idx_memory_version_expiry` 与 `idx_context_operation_retention`（Index Only Scan），不再是整改前的 Seq Scan+Filter／全索引扫描；无专用失效队列表或反向清单索引，3 张目标表与候选默认关闭状态不变。临时实例已 fast stop。

**静态 ≠ 放行。** 以上只作设计侧 DDL 自洽、约束兜底与索引路径证据，不构成 `KDB-G4` 同条件复测、CI 夹具、`KDB-G1` 销项或责任域联签；严格校验、链接复核与任务勾选只证明材料完整，不宣称结构冻结、契约冻结、真实联验或生产放行，增量规格不并入 `openspec/specs/`。

## Open Questions

下列均为责任域承接的既有待决项，不改变本变更的规格、所选方案与任务分解；默认阻断见[差异登记与门禁移交](<#差异登记与门禁移交>)。

| 编号 | 待决项 | 承接责任域 |
|---|---|---|
| `IDB-Q1` | `KDB-Q4` 对同域多态引用是否采用两对可空作用域组合外键、以及 `Ref` 三字段压成单列 varchar 的编码契约 | 知识服务＋数据库负责人 |
| `IDB-Q2` | 清理索引对应的保留窗口数值、执行计划目标与是否落成 CI 夹具 | 运维／测试责任域（`KDB-G4`） |
| `IDB-Q3` | `KDB-Q1/Q2/Q7` 签认后的正式名形态、`grants/` 与角色隔离证据形式（`KDB-G2`） | 数据库负责人＋知识服务 |

## 归档记录（2026-12-29）

按[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)以 `openspec archive improve-dashu-knowledge-db --skip-specs -y` 归档为 doc-only 变更 `2026-12-29-improve-dashu-knowledge-db`；输出 `Task status: 16/20 tasks`、`Warning: 4 incomplete task(s) found. Continuing due to --yes flag.`、`Skipping spec updates (--skip-specs flag provided)`。归档前 `openspec validate improve-dashu-knowledge-db --strict` 通过、4/4 制品、7 要求／14 场景；归档后 `openspec list` 显示无活动变更，`openspec/specs/` 仍只有 `control-panel-api-contract` 与 `workflow-definition-api`。

CLI 不改写相对链接：按归档层级迁移四制品 67 条链接／21 个锚点（根级文档 3 级上引改 4 级、增量规格 5 级改 6 级、`../archive/<name>` 改同级 `../<name>`、主规格 2 级改 3 级、跨仓 `src/` 4 级改 5 级），复核 `checked 67 missing 0 bad-anchor 0`；[归档索引](<../../../../归档索引.md>) `:53` 的两处活动路径引用改指归档路径并新增本变更条目。自引用 `[提示词](prompt.md)` 与指向本变更 `design.md` 的同级引用不变。

**归档 ≠ 解除 ≠ 启用。** 4 项未完成原样保留：2.1／2.2 责任域签认（`KDB-Q1/Q2/Q7`／`KDB-Q4`）、5.3 `grants/`／角色隔离证据（`KDB-G2`）、6.1 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测（`KDB-G4`）；不以归档掩盖未交付内容。[实施核验记录](<#实施核验记录2026-12-29本轮用户授权整改评审稿非冻结>)的 P1/P2 整改、13 组正反例与 4 条清理路径执行计划只作设计侧自洽证据；`KDB-Q1`–`Q7`、`KDB-G1`–`G5`、`KN-G1`–`G5`、`IDB-Q1`–`Q3` 仍为待决／`GATE_PENDING`，`fk_count=0`、`context_operation` 设计侧推断表名与 `Ref` 单列编码契约交 `KDB-Q4` 裁决。13 库／7 工程标识、12 部署单元、`SERVICES`／`REVIEW_ZONES`、`check_layout.py`、部署配置、企业知识服务 API 正式版 V1.0、控制面公开 V1.0.10 与 `P0-14-*`／`P1-14-*`／`REL-11/12` 状态均未改动；未勾选验收 Case，不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行。
