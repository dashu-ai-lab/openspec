先核对 13:57 之后文件是否已被调整，再决定这轮是「同步后复核」还是继续补评估维度。
上一轮未查索引与主键重复、协议字段承载，这轮补上。我用 catalog 精确比对索引键，并跑几处协议边界反例。
**评审结论：DDL 结构层仍无 P0，但本轮发现一个此前漏报的 P1 冗余索引；上一轮的 P0 口径同步建议尚未落地。所以需要调整，且调整集比上一轮多一项登记裁决，但依然不动表结构、不动归档四件套。**

## 一、状态核对

两份 `schema.sql` 仍是 11:57，头部旧口径未同步；`归档索引.md` 14:00 的改动是新增 `:58` 任务中心归档条目、`:57` 计量条目改指归档路径，**`:52` 工作流定义条目仍写旧路径**。`openspec/changes` 下现已无活动变更（全部归档），`:52` 12 个链接、`:58` 7 个链接均 0 失效。归档后 `openspec validate` 不再识别该 change（增量规格未并入 `openspec/specs/`），属正常。

## 二、本轮新发现：P1 冗余索引

`workflow_component_catalog/schema.sql:89` 的显式索引与主键完全重复：

```sql
CONSTRAINT pk_component_definition PRIMARY KEY (environment_ref, type, node_version),  -- :69
CREATE INDEX idx_component_definition_by_type
    ON workflow_component_catalog.component_definition (environment_ref, type, node_version);  -- :89
```

catalog 实证（`indkey::text` 均为 `1 2 3`，同为 btree）：

```
idx_component_definition_by_type | 主键 f | 唯一 f | 1 2 3 | CREATE INDEX ... (environment_ref, type, node_version)
pk_component_definition          | 主键 t | 唯一 t | 1 2 3 | CREATE UNIQUE INDEX ... (environment_ref, type, node_version)
```

规范 §4 `:35` 明确「主键、唯一约束已有索引，不重复创建」。这是**冗余索引**（写放大、磁盘与维护成本），不影响数据正确性。上一轮我用 `indkey`/`indclass` 直接比较的 catalog 查询漏报，改用 `indkey::text` 才确认。注意：删除它会使显式索引计数 10→9，与归档设计 `:129` 和归档索引 `:52` 的「10 个索引」不符，因此**宜登记裁决，不宜擅自删**。定义库 7 个索引经同样检查无重复（0 个）。

## 三、本轮补评的正向维度

| 维度 | 结果 |
|---|---|
| 引用侧索引（规范 §3 `:31`） | 9 个外键的被引用侧**全部**命中父表主键/唯一索引，`父侧有索引 = t` |
| 稳定排序游标（规范 §4 `:34`） | 所有 listing 索引以 `(created_at\|updated_at DESC, id DESC)` 收尾，覆盖完整排序键 |
| 方案 §3 `description` 边界 | `ck_component_definition_description CHECK (char_length(btrim(description)) BETWEEN 1 AND 500)` 精确落地；全空白反例被拒 |
| D6「1.0 不补锁」 | `ck_workflow_versions_1_1_locks` 拒 1.0 携带 `component_locks`，反例通过 |
| 协议↔DDL 承载（API §1.1 `Receipt`/`Version`/`Draft`） | `caller_ref` 注释明确「稳定业务调用者／原员工稳定主体与代理服务稳定主体组合」；`downstream_ref`（operations 与 handoffs）、`version_id`、`origin_employee_ref`、`audit_intent_ref`、`trace_ref` 均有承载位，属基线承载/同库推导，**不需逐字段补列**；`engine_compatibility` 只验 `jsonb_typeof` 形状，符合 D5 |

上一轮的计数与反例结论继续成立：10 表／149 字段／149 注释／104 命名约束／10 显式索引／10 `COMMENT ON TABLE`／10 组合外键，跨库外键 0，无含可空键列的 `UNIQUE`；`uk_component_registry_current`、`uk_workflow_spaces_personal_active`、`uk_workflow_versions_no` 反例均按预期拒绝。

## 四、完整问题清单

| 级别 | 问题 | 归属 |
|---|---|---|
| P0 口径 | 两份 `schema.sql:2`（及 `workflow_definition/schema.sql:5`）与 `归档索引.md:52` 仍是 `<库名>/<库名>.sql` 正式基线旧口径，与最终裁决 `archive/2026-12-29-dashu-metering-db/prompt.md:21` 及实际 `schema.sql` 文件名冲突 | **应改活动文件** |
| P1 结构 | `idx_component_definition_by_type` 与主键重复（规范 §4 `:35`） | `WDDB-Q2`／`WDDB-G1` 裁决 |
| P2 登记项 | 不可变封存版本/组件声明无触发器强制，实测 `UPDATE workflow_versions SET definition_digest` 成功；归档设计 D5 `:37` 又明确「不把约定写成数据库约束」 | `WDDB-Q2`／`WDDB-G1` 裁决 |

## 五、建议动作

1. **落地上一轮第 1–2 项**（仍未做）：同步两份 `schema.sql:2`、`:5` 到最终裁决口径（DDL 正文不变）；更新 `归档索引.md:52` 路径与「不另写第二套 `schema.sql`」表述，补后续裁决说明，登记与规范 §1／§5、归档 D4 的差异。
2. 把冗余索引与不可变版本强制力度一并登记到 `WDDB-Q2`／`WDDB-G1` 待决，注明删索引会改计数，不改门禁状态。
3. 不改归档四件套正文，不改 `WDDB-Q1` 送审归属、13／7 计数、12 部署单元与候选默认关闭状态。

## 六、边界

`WDDB-G1`／`WDDB-G2` 两行仍 `GATE_PENDING`；严格校验、4/4 制品、8/8 任务、107 条链接与隔离空库执行只证明材料完整，不是 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测，不代表责任域联签、结构冻结、真实联验或放行。

本轮仅做只读诊断与隔离实例验证（临时实例已清理），未修改任何文件，只追加 `.workbuddy/memory/2026-12-29.md` 评审记录。要我按第 1 项直接落地口径同步吗？