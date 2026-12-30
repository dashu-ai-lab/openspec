# Tasks

## 1. 基线与证据复核（只读，不改仓库文件）

- [x] 1.1 按 `IWEDB-01` 与[评审结论](prompt.md)复核两份 `schema.sql` 的静态口径：运行库 6 表/99 字段/122 约束/23 索引/6 外键，对象库 1 表/9 字段/15 约束/2 索引/0 外键，合计 7 表/108 字段/108 条行上中文注释/59 命名约束/11 显式索引/6 组合外键/7 条 `COMMENT ON TABLE`、跨库外键 0；以与[归档设计](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#实施核验记录2026-12-29apply-阶段>) `:193-195` 的逐项对照清单验证，不改动任何 SQL 或台账。
- [x] 1.2 按 `IWEDB-02`／`IWEDB-03` 对照[评审结论](prompt.md)的 12 组反例与[数据库设计规范 V1.1](<../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §3 `:29-30`，确认 `uk_node_execution_scope_id` 为 3 列、`fk_node_invocation_node`（`:194`）／`fk_run_event_node`（`:242`）不含 `run_id`、`node_invocation` 无 `run_id` 外键（实测幽灵 run 可写）、`checkpoint_object` 无 `(key_ref, nonce)` 唯一；以两处 P1 的源码行号＋实测写入结果对照表验证，不新建 PostgreSQL 实例。
- [x] 1.3 按 `IWEDB-07` 核对落地边界：代码侧至少 12 个不同列名差异（`event_seq`／`kind` 属按表错位，另有 4 个探针专用列）、[代码探针](<../../../dashu-workflow-engine/internal/infrastructure/postgres/read_sql.go>) `:36-44` 的 `resume_checkpoint_id` 报错、`migrations/` 删除、`schema.sql` 文件名与[归档索引](<../../../dashu-document/归档索引.md>) `:55`／[归档设计](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#正式入口命名约定变更2026-12-29-用户裁决>) `:201` 后续裁决一致；以「不用历史迁移／回填／双读反推基线」的逐项核对记录验证。
- [x] 1.4 按 `IWEDB-08` 执行 `openspec validate improve-dashu-workflow-engine-db --strict`、`openspec status --change improve-dashu-workflow-engine-db` 与四制品相对链接/锚点复核，并用 `openspec list --specs` 确认 `openspec/specs/` 仍只有两项；以严格校验无错误、4/4 制品、8 要求/19 场景且链接 0 失效验证，结果只证明材料完整。

## 2. P1-1 作用域组合外键覆盖 run_id（经授权后实施）

- [x] 2.1 按 `IWEDB-02` 与[设计 D2](design.md#d2-p1-1被引用侧唯一键与两条外键同步覆盖-run_id)把[运行库 SQL](<../../../dashu-workflow-engine/database/workflow_execution/schema.sql>) `:141` 的 `uk_node_execution_scope_id` 扩为 `(environment_ref, tenant_id, run_id, node_execution_id)`，并把 `:194`／`:242` 两条组合外键同步改为同序 4 列引用；以隔离临时空库 `--single-transaction -v ON_ERROR_STOP=1 -f` 单文件执行成功、`confrelid`／`conkey`／`confkey` 列序对照与 6 组合外键/跨库外键 0 计数不变验证；并核对实施形态为基线正文直改＋全新空库重新初始化，未生成在线 `ALTER` 升级脚本、未在已有试点库执行 `ADD CONSTRAINT`。
- [x] 2.2 按 `IWEDB-02` 复核引用侧索引：`idx_node_invocation_node` 为 `(environment_ref, tenant_id, run_id, node_execution_id, state)`、`idx_run_event_node` 为 `(environment_ref, tenant_id, run_id, node_execution_id)`、`idx_node_invocation_run` 保持原状，显式索引仍为 11、运行库 catalog 索引仍为 23；以 §3 `:30` 引用侧索引对照清单与 `indkey::text` 比对记录验证，不新增索引。
- [x] 2.3 按 `IWEDB-02` 跑反例组：同租户跨运行误关联（调用行与事件行）与 `node_invocation` 幽灵 run 被新增 4 列组合外键拒绝、跨租户仍由既有节点外键拒绝、可空 `node_execution_id` 的运行级事件仍可写、正向同运行节点关联可写；以反例语句与结果清单验证，实例复测后停止，不勾选验收 Case。

## 3. P1-2 GCM nonce 唯一兜底（经授权后实施）

- [x] 3.1 按 `IWEDB-03` 与[设计 D3](design.md#d3-p1-2全局密钥域-nonce-唯一兜底不减弱到作用域版本)在[对象库 SQL](<../../../dashu-workflow-engine/database/workflow_checkpoint_objects/schema.sql>) `:48-53` 补 `uk_checkpoint_object_nonce UNIQUE (key_ref, nonce)` 命名约束；以隔离临时空库单文件单事务执行成功、catalog 唯一约束与自带唯一索引清单、命名约束 59→60／对象库 catalog 索引 2→3 的计数差登记验证，不新增字段或密钥表，并复核同一「空库重新初始化、非在线 `ALTER` 升级」实施形态。
- [x] 3.2 按 `IWEDB-03` 跑正反例：同一 `key-v1` 同一 12 字节 nonce 写两个 `checkpoint_id` 被拒、不同 `key_ref` 或不同 nonce 正常追加、11/13 字节 nonce 与超 1 MiB 密文仍被 `ck_checkpoint_object_nonce`／`ck_checkpoint_object_ciphertext_size` 拒绝；以反例语句与结果清单验证，`pk_checkpoint_object` 与「对象先写、元数据后提交」顺序不变。
- [x] 3.3 按 `IWEDB-03` 把全局密钥域唯一的选择、含 env/tenant 作用域备选与 `WEDB-Q4` 签认项写入[差异登记与门禁移交](design.md#差异登记与门禁移交)；以登记条目、承接责任域与默认阻断清单验证，签认前不减弱兜底、不改 `grants/` 或密钥注入方式。

## 4. 行上注释、评审字典与计数证据同步

- [x] 4.1 按 `IWEDB-04` 与[设计 D7](design.md#d7-注释评审字典同步与证据性质)同步 `run_id`／`node_execution_id`／`key_ref`／`nonce` 等字段正上方中文 `--` 注释到新的组合外键作用域与 nonce 唯一兜底语义；以 108 字段/108 条行上中文注释一一对应、`check_column_notes` 口径复核、7 条 `COMMENT ON TABLE` 不变验证，不以 `COMMENT ON COLUMN` 替代。
- [x] 4.2 按 `IWEDB-04` 把「从 SQL 提取的评审字典」跨仓同步登记为 `WEDB-Q4`／`WEDB-G1` 承接项；以[归档设计 D5](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#d5-字段级中文注释契约>)对照与「本工作区不生成第二份字典、`check_layout.py` 未改动」核对记录验证，不宣称字典已同步。
- [x] 4.3 按 `IWEDB-01` 复跑整改后静态计数与 catalog 对照，登记 7 表/108 字段/108 注释/11 显式索引/6 组合外键/7 `COMMENT`/跨库外键 0 不变与 59→60、对象库 2→3 两处计数差的成因；以整改前后计数对照表与[归档设计](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#实施核验记录2026-12-29apply-阶段>) `:193-195` 逐项比对验证，不改归档计数证据。

## 5. P2 裁决登记与清理索引顺序（不改结构）

- [x] 5.1 按 `IWEDB-05` 与[设计 D4](design.md#d4-p2权威指向契约校验项与角色隔离证据只登记)登记 `workflow_run.checkpoint_id` 的权威指向与「对象先写、元数据后提交」顺序、`ck_node_execution_succeeded_result`／`run_event.state` 与序号/纪元单调的契约校验项清单；以幽灵 `checkpoint_id` 写入实测与[归档设计 D6](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#d6-作用域业务唯一性与纪元序号不变量>)「由业务契约校验」分工对照记录验证，不补同库 FK 或 CHECK。
- [x] 5.2 按 `IWEDB-05` 把角色隔离证据（引擎两库无 REVOKE/RLS 属现状，同批 12 份评审稿中 10 份同样无 RLS、任务中心两份按域要求启用 14 条 RLS 策略，不构成对引擎的要求；方案 §7.4 专用对象角色只读追加）登记为 `grants/` 与 `WEDB-Q4`／`WEDB-G1` 承接；以承接清单与 `grants/`／角色授权未改动验证，不宣称专项验收完成。
- [x] 5.3 按 `IWEDB-06` 与[设计 D5](design.md#d5-清理索引在保留窗口与执行计划之后)把 `created_at` 清理 Seq Scan（`enable_seqscan=off` 仍 Seq Scan）登记为 `WEDB-Q3` 待决，注明须先给保留窗口、执行量与 `EXPLAIN` 计划；以登记条目、11 个显式索引清单与「无分区/GIN/清理索引」核对记录验证，不冻结时长或容量数值。
- [x] 5.4 按 `IWEDB-08` 把 `IWEDB-Q1`–`IWEDB-Q4` 的承接责任域与[阶段边界与门禁移交](design.md#阶段边界与门禁移交)三行 `GATE_PENDING` 逐项登记；以[Open Questions](design.md#open-questions) 与[差异登记与门禁移交](design.md#差异登记与门禁移交)对照清单验证，不改归档四件套正文与台账结论。

## 6. 门禁顺序、落地边界与静态回归

- [x] 6.1 按 `IWEDB-07` 与[设计 D6](design.md#d6-落地边界与门禁顺序先-ddl-兜底后裁决登记再签认复测与接线)复核落地边界：至少 12 个不同列名差异、探针报错、`migrations/` 删除、文件名裁决与[归档设计](<../archive/2026-12-29-dashu-workflow-engine-db/design.md#方案问题与协议问题登记>) `:126` 历史证据冲突口径；以「不改 Go 代码、不启用候选、不并入统一入口、不执行空库初始化」逐项核对记录验证。
- [x] 6.2 按 `IWEDB-08` 与[Migration Plan](design.md#migration-plan)复核顺序「两处 P1 整改＋注释/字典同步 → P2 与 `WEDB-Q3`／`WEDB-Q4` 裁决登记 → `WEDB-G1` 同条件复测、结构冻结、`grants/` 授权 → 再谈基线↔现有 Go 实现接线」及默认阻断；以顺序清单、`WEDB-Q1`／`Q2` 与 `WEDB-G2`／`G3` 状态、`SERVICES`／`check_layout.py`／`grants/`／部署配置未改动清单验证。
- [x] 6.3 按 `IWEDB-08` 复跑 `openspec validate improve-dashu-workflow-engine-db --strict`、`openspec status --change improve-dashu-workflow-engine-db`、四制品相对链接/锚点与 `openspec list --specs`；以校验无错误、4/4 制品、链接 0 失效、`openspec/specs/` 仍只有 `control-panel-api-contract` 与 `workflow-definition-api` 验证，不勾选 `P0-*`／`REL-*` Case。
- [x] 6.4 按 `IWEDB-08` 与[设计 D7](design.md#d7-注释评审字典同步与证据性质)登记证据性质：严格校验、任务清单、静态计数与隔离实例反例只作材料完整与 DDL 自洽证据，不等于 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测、责任域联签、结构冻结、契约冻结、真实联验或放行；以证据性质登记条目与三行 `GATE_PENDING` 复核记录验证，增量规格不并入 `openspec/specs/`。

## Workflow follow-up

- 由引擎服务、数据库负责人与安全／运维责任域完成 `WEDB-Q3`／`WEDB-Q4` 裁决、[Open Questions](design.md#open-questions) 的 `IWEDB-Q1`–`IWEDB-Q4` 与 `WEDB-G1` 同条件复测后，再按 `WEDB-G2`／`WEDB-G3` 推进真实联验与放行；本变更不代替责任域联签。
- `WEDB-G1` 结构冻结与 `grants/` 授权后，基线↔现有 Go 实现的接线须另立变更并显式列出本变更 ID；归档按[OpenSpec 约束 V1.0](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 以 `--skip-specs` 进行，增量规格不并入 `openspec/specs/`，归档不关闭任何 `GATE_PENDING` 门禁。
