按前几轮同一口径核查 dashu-workflow-engine 的两库基线。
发现 openspec 已迁到工作区根，且存在活动改进变更。我读取最新口径。
两库加载结果与归档设计文档声称完全一致。现在跑约束反例，重点验证作用域组合外键的边界与安全相关兜底。
代码侧 SQL 的列名与基线差异较大，我做决定性验证。
## 评估结论

**两库设计合理，DDL 层质量是这几轮里最高的：与权威方案、设计文档的计数和结构逐项吻合，无 P0，但有 2 个可改的 P1 完整性/安全兜底缺口。** 最大的非 DDL 风险是落地边界：这两份基线**不能直接跑现有 Go 实现**（已登记的阶段边界）。

隔离 PostgreSQL 两个独立空库分别 `--single-transaction -v ON_ERROR_STOP=1 -f` 加载成功：运行库 **6 表/99 字段/122 约束/23 索引/6 外键**，对象库 **1 表/9 字段/15 约束/2 索引/0 外键**，跨库外键 0；合计 7 表/108 字段/108 条行上中文注释/59 命名约束/11 显式索引/6 组合外键/7 COMMENT，与 `openspec/changes/archive/2026-12-29-dashu-workflow-engine-db/design.md:193-195` 完全一致。12 组反例后实例已停止，仓库文件未改动。

合理之处：双摘要格式、`purpose/release_ref`、`lease_pair`、纪元/序号边界、作用域组合主键与 6 个组合外键、`uk_run_operation_decision` 一次性恢复决定、`run_event.payload` 的 `jsonb_typeof` + 65536 字节 CHECK、`nonce=12 字节` 与 `ciphertext 1–1048576 字节` CHECK——约束下沉充分；技术方案 §7.4「研发阶段不要预建分区或 GIN 索引，先验证实际执行量与查询计划」也被遵守。字段名（`task_ref/attempt_ref/version_ref`、`sequence`、`event_type`）取自方案 §7.4 `:1081-1085`，符合「方案定归属、SQL 定字段」分工。

### P1：两处建议改 DDL

| # | 位置 | 问题与实测 |
|---|---|---|
| 1 | `workflow_execution/schema.sql:194,242` | **组合外键未覆盖 `run_id`**：`fk_node_invocation_node`、`fk_run_event_node` 只校验 `(environment_ref, tenant_id, node_execution_id)`，`node_invocation.run_id` 无 FK。实测可写入「`run_id`=运行 B、`node_execution_id` 属于运行 A」的调用行与事件行（同租户跨运行误关联）；跨租户/幽灵 run 则被 `fk_node_execution_run` 正确拒绝。方案 §7.4 要求「同域内以作用域组合外键防止跨环境引用」、规范 §3（`:30`）要求关系中落实作用域。建议把 `uk_node_execution_scope_id` 扩为 `(env,tenant,run_id,node_execution_id)` 唯一，两条 FK 同步改为含 `run_id` 的组合键。 |
| 2 | `workflow_checkpoint_objects/schema.sql:42-44,48,51` | **GCM nonce 复用无兜底**：注释明确「每次写入重新生成，不复用」，但 PK 是 `(env,tenant,checkpoint_id)`，无 `(key_ref, nonce)` 唯一；实测同一 `key-v1` 同一 12 字节 nonce 写入两个 `checkpoint_id` 成功。同一密钥下 nonce 复用是 AES-256-GCM 的密码学禁忌，规范 §3（`:29`）要求 UNIQUE 兜底。建议 `UNIQUE (key_ref, nonce)`（或含 env/tenant），由 `WEDB-Q4` 密钥管理签认。 |

### P2 / 观察（不判缺陷）

- `workflow_run.checkpoint_id`（运行库 `:68-69`）可指向不存在的检查点（实测成功），注释称「另库对象身份」而同库 `run_checkpoint` 用同一 ID；需先明确权威指向与「对象先写、元数据后提交」顺序，再定是否加同库 FK。
- `ck_node_execution_succeeded_result`（`:149`）实际只拒「SUCCEEDED + 失败码 + 无输出」，不保证成功必有 `output_ref`；`run_event.state`（`:225-226`）「仅状态类型填写」无 DDL 兜底；序号/纪元跨行单调由应用条件写承担。三者均属设计 D6「由业务契约校验」、规范 §3 的分工，符合口径。
- 对象库按 `created_at` 清理无索引（`enable_seqscan=off` 仍 Seq Scan），但 `WEDB-Q3` 保留窗口待决且方案禁止预建索引 → **不建议现在补索引**，应先给执行量/查询计划。
- 无 REVOKE/RLS/角色授权，与同批 12 份代码目录 `schema.sql` 惯例一致；方案 §7.4「专用对象角色只读追加、运行元数据角色不可直接读取对象表」由 `grants/` 与 `WEDB-Q4/G1` 承接。

### 落地边界（已登记，非 DDL 缺陷）

代码侧 SQL 的**表名与基线一致，字段名系统性不同**：实测 `task_id/attempt_id/version_id/result_ref`、`event_seq/kind`、`iteration_path/result_ref`、`checkpoint_seq`、`result_proof_ref` 共 11 列在基线不存在；代码探针 `internal/infrastructure/postgres/read_sql.go:36-44` 在基线上直接报 `column "resume_checkpoint_id" does not exist`。方案 §7.4 的字段名与基线一致，代码是历史 `migrations/001–006` 试点命名；`design.md:126`「历史证据冲突」明确「不用历史迁移／回填／双读反推基线」，`git status` 显示 `migrations/` 已删除。文件名 `schema.sql` 符合 `归档索引.md:55` 与 `design.md:201` 登记的后续用户裁决，`design.md:191` 的 `<库名>.sql` 属归档历史证据保留。`WEDB-Q1`–`Q4`、`WEDB-G1`–`G3` 全 `GATE_PENDING`。

### 优先级动作列表

1. 补 `run_id` 组合外键（含被引用侧唯一键），补 `(key_ref, nonce)` 唯一；同步行上注释与评审字典。
2. 在整改变更里明确 `workflow_run.checkpoint_id` 的权威指向、契约校验项与角色隔离证据归属（`WEDB-Q4`）。
3. `WEDB-Q3` 给保留窗口与执行计划后再评估清理索引；不预建分区/GIN。
4. `WEDB-G1` 同条件复测、结构冻结与 `grants/` 授权后，再谈「基线 ↔ 现有 Go 实现」的接线；未经签认不并入统一入口、不执行空库初始化。

本轮仅诊断与隔离实例验证，未修改任何 SQL、设计、规格、索引或台账文件；结论已追加到 `.workbuddy/memory/2026-12-29.md`。