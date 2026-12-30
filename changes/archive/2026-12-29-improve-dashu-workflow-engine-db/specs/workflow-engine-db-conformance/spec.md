# Spec Delta

## Purpose

规定工作流引擎两库代码目录 `schema.sql` 评审稿与权威方案、数据库设计规范及归档设计的一致性口径：作用域组合外键覆盖度、GCM nonce 唯一兜底、逐字段中文注释与评审字典同步、P2 裁决登记、清理索引顺序、落地边界与门禁顺序在责任域签认前后均可判定、可复验，且不把评审稿写成已冻结基线或直接接入现有 Go 实现。

## ADDED Requirements

### Requirement: IWEDB-01 正向基线与计数影响保持

[评审结论](<../../prompt.md>)已验证的双摘要格式、`purpose/release_ref`、`lease_pair`、纪元/序号边界、6 个作用域组合外键、`uk_run_operation_decision`、`run_event.payload` 的 `jsonb_typeof` 与 65536 字节 CHECK、`nonce` 12 字节与 `ciphertext` 1–1048576 字节 CHECK MUST 作为基线保持。7 表／108 字段／108 条行上中文注释／11 个显式索引／6 组合外键／7 条 `COMMENT ON TABLE` 与跨库外键 0 MUST 不变，只登记两处整改引起的命名约束 59→60 与对象库 catalog 索引 2→3；MUST NOT 新增表、字段、分区或 GIN 索引。

#### Scenario: 与归档设计计数和结构逐项复核
- **WHEN** 以[归档设计实施核验记录](<../../../archive/2026-12-29-dashu-workflow-engine-db/design.md#实施核验记录2026-12-29apply-阶段>) `:193-195` 对照两份 `schema.sql` 的静态计数与隔离空库 catalog
- **THEN** 运行库 6 表/99 字段/122 约束/23 索引/6 外键、对象库 1 表/9 字段/15 约束/2 索引/0 外键在整改前后除登记的两处计数差外一致，跨库外键仍为 0，既有正反例结论不变

#### Scenario: 按结论扩表或预建索引
- **WHEN** 以高事件／节点写入量或协议字段承载为由要求新增表、字段、分区、GIN 索引或第二套基线
- **THEN** 按方案 §7.4「研发阶段不要预建分区或 GIN 索引，先验证实际执行量与查询计划」拒绝，只保留证据与登记项，不改 7 表/108 字段口径

### Requirement: IWEDB-02 作用域组合外键覆盖 run_id

`uk_node_execution_scope_id` MUST 扩为 `(environment_ref, tenant_id, run_id, node_execution_id)` 唯一，`fk_node_invocation_node` 与 `fk_run_event_node` MUST 用同一 4 列组合引用命中该唯一键，引用侧索引列序 MUST 按[数据库设计规范 V1.1](<../../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §3 `:30` 复核。可空 `node_execution_id` 与默认 `MATCH SIMPLE` 语义 MUST 保持不变，`node_invocation` 现状无 `run_id` 外键的幽灵 run 引用 MUST 由该组合外键一并拒绝，MUST NOT 引入跨库外键或以应用层先查再插替代。

#### Scenario: 同租户跨运行误关联
- **WHEN** 在同一租户与环境写入 `run_id` 属运行 B、`node_execution_id` 属运行 A 的 `node_invocation` 或 `run_event` 行
- **THEN** 由含 `run_id` 的组合外键拒绝，调用行与事件行都不能跨运行误挂；跨租户仍由既有节点外键拒绝，`node_invocation` 的幽灵 run 引用被该组合外键一并拒绝（该表现状无 `run_id` 外键）

#### Scenario: node_invocation 幽灵 run 引用
- **WHEN** 在没有 `run_id` 外键的现状下写入 `run_id` 不存在于 `workflow_run`、`node_execution_id` 却有效的 `node_invocation` 行
- **THEN** 整改前该行可写入（`fk_node_execution_run` 只约束 `node_execution`，不能替 `node_invocation` 兜底），整改后由含 `run_id` 的 4 列组合外键一并拒绝，不新增 `fk_node_invocation_run` 或跨库引用

#### Scenario: 用 CHECK 或窄键替代组合外键
- **WHEN** 提议只加 `run_id` CHECK、只扩两条外键而不扩被引用侧唯一键，或把 `node_execution_id` 改为非空以强制校验
- **THEN** 按 §3 `:29-30` 的约束兜底与作用域组合外键口径拒绝，被引用侧唯一键与两条外键同步扩列，可空节点级事件语义不变

### Requirement: IWEDB-03 GCM nonce 唯一兜底

`checkpoint_object` MUST 有 `UNIQUE (key_ref, nonce)` 命名约束，使同一密钥版本下 12 字节 nonce 全局不可复用；同 `key_ref` 同 nonce 写入两个 `checkpoint_id` MUST 被拒，不同 `key_ref` 或不同 nonce MUST 可写。`ck_checkpoint_object_nonce` 的 12 字节与 `ck_checkpoint_object_ciphertext_size` 的 1–1048576 字节边界 MUST 不变，密钥正文 MUST NOT 入数据库或日志，密钥域签认由 `WEDB-Q4` 承接。

#### Scenario: 同密钥 nonce 复用
- **WHEN** 对同一 `key-v1`、同一 12 字节 nonce 写入两个不同 `checkpoint_id` 的受保护检查点对象
- **THEN** 唯一约束拒绝第二行，消除 AES-256-GCM 同密钥 nonce 复用；密钥仍由受控配置注入，不新增密钥表或凭据列

#### Scenario: 不同密钥或不同 nonce 正常追加
- **WHEN** 使用不同 `key_ref` 或不同 nonce 追加对象，或写入 11/13 字节 nonce 与超 1 MiB 密文
- **THEN** 正常追加不被唯一约束误拒，字节数与密文大小 CHECK 仍按预期拒绝；不因唯一兜底改动 `pk_checkpoint_object` 或对象先写／元数据后提交顺序

#### Scenario: 以应用层重新生成或作用域窄化替代唯一兜底
- **WHEN** 以「注释已声明每次写入重新生成」为由拒绝补 `UNIQUE`，或要求改成含 env/tenant 的作用域版本
- **THEN** 按 §3 `:29`「必须用 UNIQUE/CHECK 等约束兜底」保留全局密钥域唯一，作用域窄化备选只登记为 `WEDB-Q4` 签认项，签认前不减弱兜底

### Requirement: IWEDB-04 行上注释与评审字典同步

约束语义变更后 `run_id`／`node_execution_id`／`key_ref`／`nonce` 等字段正上方的中文 `--` 注释 MUST 同步为「含义和用途；取值：范围、单位、是否可空等」口径；108 字段与 108 条行上注释 MUST 一一对应，`check_column_notes` 校验口径 MUST 不变，MUST NOT 以 `COMMENT ON COLUMN` 替代行上注释或在本工作区另写第二份评审字典。

#### Scenario: 逐字段注释覆盖复核
- **WHEN** 整改后以 `check_column_notes` 口径静态核对两份 `schema.sql`
- **THEN** 108 字段／108 条行上中文注释无缺漏，注释中的组合外键作用域、nonce 唯一兜底与「由业务契约校验」表述与 DDL 一致，7 条 `COMMENT ON TABLE` 不变

#### Scenario: 第二份字典或跨仓字典改写
- **WHEN** 要求在本工作区生成从 SQL 提取的评审字典，或直接改写跨仓字典文件
- **THEN** 只把跨仓同步登记为 `WEDB-Q4`／`WEDB-G1` 承接项并保留默认阻断，不新建字典、不改 `SERVICES`／`check_layout.py`、不宣称字典已同步

### Requirement: IWEDB-05 P2 观察项只登记裁决

`workflow_run.checkpoint_id` 的权威指向与「对象先写、元数据后提交」顺序、`ck_node_execution_succeeded_result` 与 `run_event.state` 及序号／纪元单调的契约校验项、角色隔离证据归属 MUST 明确登记并交 `WEDB-Q4`／`WEDB-G1`；裁决前 MUST NOT 补同库 FK、CHECK、RLS 或触发器，MUST NOT 把[归档设计 D6](<../../../archive/2026-12-29-dashu-workflow-engine-db/design.md#d6-作用域业务唯一性与纪元序号不变量>)的业务约定写成数据库约束。

#### Scenario: 幽灵检查点引用与契约校验项
- **WHEN** `workflow_run.checkpoint_id` 指向不存在的检查点，或 `SUCCEEDED` 无 `output_ref`、状态类型事件填写 `state`、跨行序号由应用条件写维护
- **THEN** 按「由业务契约校验」的分工只登记权威指向、校验项与承接责任域，不判为 DDL 缺陷，不改[归档设计 D6](<../../../archive/2026-12-29-dashu-workflow-engine-db/design.md#d6-作用域业务唯一性与纪元序号不变量>)结论

#### Scenario: 要求立即补同库外键或角色授权
- **WHEN** 以「注释称另库对象身份」或「无 REVOKE/RLS」为由要求在本变更补同库 FK、CHECK 或 `grants/` 授权
- **THEN** 明确引擎两库无 REVOKE/RLS 属现状而非全批惯例（同批 12 份评审稿中任务中心两份按域要求启用 RLS），角色隔离与授权由 `grants/` 与 `WEDB-Q4`／`WEDB-G1` 承接，不改 DDL、不宣称专项验收完成

### Requirement: IWEDB-06 清理索引在保留窗口与执行计划之后

对象库按 `created_at` 清理无索引（`enable_seqscan=off` 仍 Seq Scan）MUST 只登记为 `WEDB-Q3` 待决项；MUST 先给出保留窗口、执行量与 `EXPLAIN` 查询计划再评估清理索引，MUST NOT 预建分区、GIN 索引或改动 11 个显式索引清单。

#### Scenario: 清理路径执行计划复核
- **WHEN** 复核 `created_at` 清理路径在无索引下仍为 Seq Scan
- **THEN** 记录现状与 `WEDB-Q3` 承接责任域，等保留窗口与执行计划证据齐备后再评估，不改索引、不冻结时长或容量数值

#### Scenario: 要求立即补清理索引
- **WHEN** 以规范 §4 索引口径要求立即为 `created_at` 建索引、分区或 GIN 索引
- **THEN** 按方案 §7.4「先验证实际执行量与查询计划」拒绝，不把研发阶段预估写成已证明收益，不新增第 12 个显式索引

### Requirement: IWEDB-07 落地边界与代码侧差异显式登记

代码侧 SQL 与基线的表名一致但字段名系统性不同（至少 12 个不同列名与基线按表不符，含 `event_seq`／`kind` 的按表错位与 4 个探针专用列，[代码探针](<../../../../../dashu-workflow-engine/internal/infrastructure/postgres/read_sql.go>)在基线上报 `column "resume_checkpoint_id" does not exist`）MUST 登记为阶段边界而非 DDL 缺陷；MUST NOT 用历史 `migrations/`、回填或双读反推基线，MUST NOT 为接线改写 Go 代码或把 `schema.sql` 改回 `<库名>.sql`。

#### Scenario: 基线被要求直接跑现有 Go 实现
- **WHEN** 以[评审结论](<../../prompt.md>)的列名差异（至少 12 个不同列名）与探针报错要求把基线改成历史迁移命名，或把代码探针直接接到基线
- **THEN** 按[归档设计历史证据冲突](<../../../archive/2026-12-29-dashu-workflow-engine-db/design.md#方案问题与协议问题登记>) `:126` 与「方案定归属、SQL 定字段」分工拒绝，只登记差异与承接责任域，不启用候选或历史迁移

#### Scenario: 文件名与入口口径被改写
- **WHEN** 提议把代码目录 `schema.sql` 改回 `<库名>.sql` 以对齐[归档设计](<../../../archive/2026-12-29-dashu-workflow-engine-db/design.md#归档记录2026-12-29>)的历史表述，或把评审稿并进统一 `database/` 根
- **THEN** 保留[归档设计](<../../../archive/2026-12-29-dashu-workflow-engine-db/design.md#正式入口命名约定变更2026-12-29-用户裁决>) `:201` 登记的后续裁决与归档历史证据，不新增第二套入口、不宣称 `extra` 门禁已过

### Requirement: IWEDB-08 门禁顺序、交付边界与既有状态不动

顺序 MUST 为「两处 P1 整改与注释/字典同步 → P2、`WEDB-Q3`／`WEDB-Q4` 裁决登记 → `WEDB-G1` 同条件复测、结构冻结与 `grants/` 授权 → 再谈基线↔现有 Go 实现接线」；`WEDB-Q1`–`Q4`、`WEDB-G1`–`G3` 的待决／`GATE_PENDING` 状态、13 库/7 工程标识/12 部署单元与验收 Case 状态 MUST 不变。严格校验、4/4 制品与隔离实例反例 MUST NOT 被当作责任域联签、结构冻结、真实联验或放行，增量规格 MUST NOT 并入 `openspec/specs/`。

#### Scenario: 提案阶段被要求直接改 DDL
- **WHEN** 在 `propose` 阶段要求按[评审结论](<../../prompt.md>)立即修改两份 `schema.sql`、台账或 Go 代码
- **THEN** 只交付提案、增量规格、设计与任务（doc-only），DDL 与登记改动留待后续阶段按既定顺序进行；四制品与严格校验只作材料完整性证据

#### Scenario: 门禁未销项即要求接线或初始化
- **WHEN** 在 `WEDB-G1` 未同条件复测、未结构冻结、未给 `grants/` 授权前要求并入统一入口、执行空库初始化或开始 Go 实现接线
- **THEN** 保持 `WEDB-Q1`–`Q4` 待决与 `WEDB-G1`–`G3` 三行 `GATE_PENDING`，维持「评审稿，非冻结」，不勾选 `P0-*`／`REL-*` Case，不改 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 复测结论与归档四件套正文

#### Scenario: 归档或合并增量规格
- **WHEN** 归档本变更或被要求把 `workflow-engine-db-conformance` 合并进 `openspec/specs/`
- **THEN** 按 `--skip-specs` 的既有 doc-only 口径保留增量规格不合并，`openspec/specs/` 仍只有 `control-panel-api-contract` 与 `workflow-definition-api`；归档不关闭任何 `GATE_PENDING` 门禁
