# Tasks

## 1. 基线与证据复核（propose 阶段）

- [x] 1.1 按 `IDB-01`/`IDB-07` 与[评审结论](prompt.md)复核 `dashu-knowledge/database/knowledge/schema.sql` 的 3 表／55 字段／55 条行上中文注释／24 命名约束／9 索引计数、catalog 62 约束与 13 索引、以及 15 组反例结论；以逐项静态核对记录验证，不改动任何仓库文件。
- [x] 1.2 按 `IDB-01` 用[企业上下文模块 API 附件](<../../../../03-接口协议/02-服务 API 分册/模块附件/企业知识/大树企业上下文模块 API 接口详细设计 V1.0（评审稿）.md>) §1 `:11`／§4 `:176`／§5 `:174`、[归档设计](<../2026-12-29-dashu-knowledge-db/design.md#库表清单业务事实级不是-ddl>) `:88` 与 `schema.sql:115-116`/`:54-55,71` 逐条对照权威摘要／正文摘要分工；以「digest 必填、ref.digest 不等同 content_digest、content_digest 只覆盖展示 UTF-8 字节」三条款对照清单验证。
- [x] 1.3 按 `IDB-05`/`IDB-06` 对照[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1/§3/§4/§6、[最终裁决](<../2026-12-29-dashu-metering-db/prompt.md>)、[归档索引](<../../../../归档索引.md>) `:53` 与[归档设计](<../2026-12-29-dashu-knowledge-db/design.md#阶段边界与门禁移交>) `:208-218`；以「schema.sql 合规、文件名为文档漂移、KDB-G1–G5 全 GATE_PENDING」逐项核对记录验证。
- [x] 1.4 按 `IDB-07` 在 `dashu-document/` 下执行 `openspec validate improve-database --strict` 与 `openspec status --change improve-database`，并复核四制品相对链接/锚点；以严格校验无错误、4/4 制品、7 要求／14 场景且链接 0 失效验证，结果只证明材料完整。

## 2. 归属与口径裁决（责任域签认，仍阻断）

用户本轮「按你的建议修复」只授权在评审稿内整改并同步文件名，见[实施核验记录](design.md#实施核验记录2026-12-29本轮用户授权整改评审稿非冻结)；不代责任域签认，本组两项保持未完成。

- [ ] 2.1 按 `IDB-06` 由知识服务责任人、数据库负责人与各责任域给出 `KDB-Q1`／`KDB-Q2`／`KDB-Q7` 的签认记录，明确 `knowledge` 新命名与 13 库归属映射、DCG `Q3`、`SERVICES`／`REVIEW_ZONES`、12 部署单元的承接顺序；以签认记录与「未签认则不建库、不改 check_layout.py、不执行空库初始化」的默认阻断清单验证。
- [ ] 2.2 按 `IDB-03` 把同域多态引用的规范 §3 `:30` 口径偏差与「按 `kind` 分两对可空组合外键」备选交 `KDB-Q4` 裁决，并登记 `Ref` 单列编码契约；以裁决记录、承接责任域与「裁决前 `fk_count=0` 不变、无跨库外键」核对结果验证，不擅改 DDL。

## 3. P1 权威版本摘要整改

- [x] 3.1 按 `IDB-01` 与[设计 D2](design.md#d2-p1权威摘要与正文摘要双轨不合并语义)在 `memory_version` 补 `digest varchar(71) NOT NULL`、`^sha256:[0-9a-f]{64}$` 格式 CHECK 与字段正上方一行中文 `--` 注释；以字段、约束、注释三者一致且逐字段注释 0 缺漏的静态核对验证。
- [x] 3.2 按 `IDB-01` 为 `content_digest` 补独立格式 CHECK，保持 `ck_memory_version_content_xor` 与 `content` 非空时正文摘要必填规则；以缺 `digest`、非法 `digest`、`content_ref` 分支写 `GARBAGE-NOT-A-DIGEST`、合法 `content_ref` 分支四类隔离空库反例（前三类被拒、第四类入库）验证。
- [x] 3.3 按 `IDB-01` 同步[归档设计](<../2026-12-29-dashu-knowledge-db/design.md#库表清单业务事实级不是-ddl>)库表清单 B 摘要口径在本变更活动材料中的表述与 SQL 计数/注释记录；以清单与约束计数一致、归档四件套未改动验证。

## 4. P2 兜底与清理路径整改

- [x] 4.1 按 `IDB-02` 与[设计 D3](design.md#d3-p2数据库兜底补缺口应用语义不入库)补 `synonyms` 数组形状、`CONFIRMED → receipt IS NOT NULL` 与 `source_event_id` 部分唯一索引，逐项补/改行上中文注释；以非数组 `{"not":"an array"}`、CONFIRMED 无回执、重复 `evt-1` 被拒且多个 NULL 事件行允许的反例验证。
- [x] 4.2 按 `IDB-02` 复核 `uk_context_operation_idempotency` 键域与同键异参 `409002` 的应用层判定未变；以同键同参/异参反例与 `request_digest` 查证口径对照记录验证，不把回执差异写成数据库约束。
- [x] 4.3 按 `IDB-04` 与[设计 D5](design.md#d5-清理路径索引同序执行计划可复核不扩表)为 `invalidated_at` 及到期/创建时点补与清理条件同序的前导索引，检查不与 PK/UK 索引重复；以代表性数据与参数下的 `EXPLAIN ANALYZE` 计划（写操作只在隔离测试库复核）、扫描行数与写放大评估记录验证。
- [x] 4.4 按 `IDB-04` 复核方案 §4.3 排除的专用失效队列与反向清单索引未新建、3 张目标表清单与候选默认关闭状态不变；以索引/表清单逐项对照与 `enable_seqscan=off` 计划复核验证。

## 5. 命名、文档与门禁同步

- [x] 5.1 按 `IDB-05` 与[设计 D6](design.md#d6-文档同步与门禁顺序先签认后同步最后复测)在 `KDB-Q1/Q2/Q7` 签认后同步[归档索引](<../../../../归档索引.md>) `:53` 与活动材料的文件名表述；以相对链接/锚点复核 0 失效、磁盘仍为 `database/knowledge/schema.sql`、归档四件套未改动验证。
- [x] 5.2 按 `IDB-05` 登记[归档设计 D6](<../2026-12-29-dashu-knowledge-db/design.md#d6-字段级中文注释契约>) `:64` 措辞与 `uk_glossary_version_active_term`（`schema.sql:84-86`）的偏差为「按规范 §3 `:29` 同步措辞而非删索引」；以偏差登记条目、索引仍存在且双 ACTIVE 词项反例仍被拒验证。
- [ ] 5.3 按 `IDB-06` 补 `grants/`／角色隔离证据与 `CREATE SCHEMA` 无 AUTHORIZATION/REVOKE 的 `KDB-G2` 承接记录；以授权白名单、运行/迁移角色分离的证据清单验证，不宣称 `grants/` 已生效或门禁已销项。
- [x] 5.4 按 `IDB-06` 复核[差异登记与门禁移交](design.md#差异登记与门禁移交)五行状态；以 `KDB-G1`–`G5`、`KN-G1`–`G5` 仍 `GATE_PENDING`、13 库／7 工程标识、12 部署单元与 `P0-14-*`／`P1-14-*`／`REL-11/12` 未变、增量规格不并入 `openspec/specs/` 的核对清单验证。

## 6. 同条件复测与集成核对（未签认则阻断）

- [ ] 6.1 按 `IDB-06` 用 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 在 `KDB-G4` 口径下做同条件复测，覆盖注释覆盖、唯一当前版本与条件写并发、幂等重放、撤权恢复与本次新增反例；以复测日志与「隔离临时空库自洽 ≠ 同条件复测」的显式区分验证，不勾选验收 Case。
- [x] 6.2 按 `IDB-07` 复跑 `openspec validate improve-database --strict`、`openspec status --change improve-database` 与四制品相对链接/锚点复核；以校验无错误、4/4 制品、链接 0 失效验证，结果只证明材料完整。
- [x] 6.3 按 `IDB-07` 复核交付边界与静态回归：`internal/knowledge-access` 仍无 SQL/DB 引用、DDL 全部对象限于 `knowledge` 单库、无跨库外键/JOIN、`git status` 不含归档四件套/台账/部署配置的改动；以目录清单、catalog 查询与工作区状态对照记录验证。

## Workflow follow-up

- 由知识服务、数据库负责人与各责任域完成 `KDB-Q1`–`Q7` 裁决及 `KN-G1`–`KN-G5` 私有契约联签后，再按 `KDB-G1`–`G5` 推进结构冻结、空库同条件复测、真实联验与放行；本变更不代替责任域联签。
- 归档在评审与验收证据齐备后按[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 进行，增量规格不并入 `openspec/specs/`；归档不关闭任何 `GATE_PENDING` 门禁。
