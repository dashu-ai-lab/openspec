我按与上一轮相同的口径核查 dashu-knowledge 的库表基线：先定位 SQL 与设计依据。
设计依据与代码侧已核清。现在用隔离临时库实跑 DDL 与反例，验证自洽性与疑点。
## 评审结论

**比 dashu-identity 那轮干净得多：设计合理，DDL 层无 P0，只有 1 个 P1 字段缺口和若干 P2 兜底缺口。** 主要风险不在 DDL，而在归属/命名未签认与文档漂移。

隔离临时 PostgreSQL 空库用 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 加载 `database/knowledge/schema.sql` 成功：**3 表 / 55 字段 / 55 条行上中文注释 / 24 命名约束（pk 3、uk 1、ck 20、fk 0）/ 9 显式索引 / 3 条 COMMENT**，与 `dashu-document/openspec/changes/archive/2026-12-29-dashu-knowledge-db/design.md:137-143` 声称完全一致；catalog 62 约束、13 索引（含 PK/UK）。随后 15 组反例，实例已停止，仓库文件未改动。

合理之处：`internal/knowledge-access` 的 Go 代码与 OpenAPI **无任何 SQL/DB 引用**，与 D2「知识访问零业务库」一致，不存在 identity 那种「运行时代码与基线两套结构」冲突；作用域组合主键、两个部分唯一索引（每 entry 唯一当前版本、同范围同语言唯一有效词项）、幂等键域 `(environment_ref, tenant_id, actor_ref, kind, idempotency_key)`、摘要格式与条件必填 CHECK，均与技术方案 §3、附件 §2、API 契约对齐。正向反例全部通过：双当前版本/双 ACTIVE 词项被拒、同事务切换可行、`confidence='1.5'` 被拒、同键重放与同键异参被唯一键拒（由应用层按 `request_digest` 区分原回执/`409002`，符合 D7）、跨租户同 entry/version 允许、`fk_count=0` 且全部对象限于单库。

### P1：唯一实质字段缺口

| 位置 | 问题 |
|---|---|
| `schema.sql:115-116`、`:135-143` | `memory_version` 只有可空的 `content_digest`，**缺权威版本 `digest`**；而 `glossary_version` 有 `digest varchar(71) NOT NULL` + 格式 CHECK（`:54-55,71`）。API 附件 `§5:174` 的 `MemoryEntry.digest` 必填、`§5:176` 明确 `ref.digest` 为权威版本摘要且不等同正文摘要、`§5:93` 明确 `content_digest` 只覆盖展示 UTF-8 字节；`design.md:88` 库表清单 B 要求「期限、**摘要**、当前标记与状态」；DDL 自身注释 `:115` 也写「不与权威版本摘要互代」。实测 catalog：glossary 有 `digest`、memory 只有 `content_digest`。后果：`content_ref` 分支无可返回的版本摘要，附件 §4「核对版本与摘要」与 D8 `:72`「沿原引用复核权限、精确版本及摘要」缺持久依据。 |

建议加 `digest varchar(71) NOT NULL` + 格式 CHECK，并给 `content_digest` 补独立格式 CHECK（`:139` 的 CHECK 在 `content` 为 NULL 时整体为真，实测 `content_ref` 分支可写 `GARBAGE-NOT-A-DIGEST`）。

### P2：兜底与清理路径（均已复现）

| 位置 | 问题与实测 |
|---|---|
| `:50-51` | `synonyms jsonb` 无 `jsonb_typeof='array'` CHECK，注释称「jsonb 字符串数组」；实测可存 `{"not":"an array"}`。 |
| `:168-169,180-181` | 无 `state='CONFIRMED' → receipt IS NOT NULL` 兜底；实测 CONFIRMED + NULL 回执可入库（规范 §4「持久回执」）。 |
| `:170-173,199`、`design.md:142` | 多态同域引用 `entry_id/version_id` 无 FK；实测可引用 `ghost-entry/ghost-version`。设计称「因候选目标可选不建跨表外键」，但两张版本表是**同库同域**，规范 §3（`:30`）默认要求组合外键；`kind` 已能判定目标表。属术语/口径偏差，交 `KDB-Q4` 裁决。 |
| `:125-126` | `source_event_id` 无部分唯一索引；实测同一 `evt-1` 两行，可信源失效事件去重靠应用（D7「乱序重放不绕过条件写」）。 |
| `:152,206-210` | `invalidated_at` 完全无索引，`enable_seqscan=off` 下仍是 Seq Scan+Filter；`expires_at`/`created_at` 仅在组合索引第 6/3 列，需全索引 Bitmap 扫描。方案 §3「失效/删除按保留策略清理」与 D8 恢复对账缺高效路径。 |
| `:52-53,111-112,60-61` | API 附件 §1 `:11` 定义 `Ref={id,version_id,digest}` 三字段必填，DDL 把 `source_ref`/`content_ref`/`approval_ref` 压成单列 varchar 且无编码契约。属 D3 已登记「物理表名与字段无权威依据」、`KDB-Q4` 待签认的建模口径，**不判为已冻结缺陷**。 |

### 归属、命名与文档漂移（阻断落地，非 DDL 缺陷）

- `schema.sql:1-9` 与 `KDB-Q1/Q2/Q7`：`knowledge` 库名/Schema 是**送审命名**，13 库归属映射、DCG `Q3`（`context`→`enterprise_context` 名实不符）、`SERVICES`/`REVIEW_ZONES`、12 部署单元、`grants/` 均未签认；`KDB-G1`–`G5` 全 `GATE_PENDING`，`database/` 仍是未跟踪目录。
- **文件名漂移**：`design.md:60,137,241` 与 `归档索引.md:53` 仍写 `database/knowledge/knowledge.sql`「文件名与库名一致」，磁盘实为 `schema.sql`；`schema.sql:2` 与规范 §1（`:11`）「代码仓库 `database/<库名>/schema.sql` 为评审稿、13 份正式基线按 `<库名>.sql`」一致，属文档未同步（与 identity-db 同类）。
- `CREATE SCHEMA knowledge`（`:22`）无 AUTHORIZATION/REVOKE、目录无 `grants/`：设计 `:8` 明确由 grants/ 按需配置、`KDB-G2` 承接，符合阶段边界。
- **一处文档措辞不宜照改**：`design.md:64` D6 称「同范围同语言规范化词项仅一条有效记录由业务契约校验而不写成数据库约定」，但 DDL `:84-86` 与 `design.md:142` 均用部分唯一索引实现；按规范 §3（`:29`）「必须用 UNIQUE 兜底，不能只在应用先查再插」，**DDL 侧更合理**，应同步 D6 措辞而非删索引。

### 优先级动作列表

1. **P1**：补 `memory_version.digest`（NOT NULL + 格式 CHECK）、`content_digest` 独立格式 CHECK；同步 `design.md:88` 库表清单 B 与 `KDB-Q4`。
2. **P2**：补 `synonyms` 类型 CHECK、`CONFIRMED→receipt` 兜底、`source_event_id` 部分唯一、失效/保留清理索引；裁决同域多态引用是否用两对可空组合 FK；明确 `Ref` 编码契约。
3. **门禁**：先 `KDB-Q1/Q2/Q7` 归属签认，再同步 `design.md`/归档索引文件名、补 `grants/` 与角色隔离证据、按 `KDB-G4` 做同条件复测；未签认不并入统一入口、不执行空库初始化。

已将结论追加到 `.workbuddy/memory/2026-12-29.md`；本轮为诊断与隔离实例验证，未修改任何 SQL、设计、规格、索引或台账文件。