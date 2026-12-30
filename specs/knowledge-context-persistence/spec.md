# knowledge-context-persistence Specification

## Purpose

规定 `context` 模块三张最小持久化表的事实边界、作用域唯一性、事务与恢复语义，保证知识访问零业务库且上下文历史正文不可复活。

## Requirements

### Requirement: KNP-01 三表最小持久化与归属边界

`context` 持久化 SHALL 仅含 `glossary_version`、`memory_version`、`context_operation` 三张表，按 `dashu-knowledge/database/knowledge/schema.sql`（评审稿、非冻结）维护；每个字段正上方保留一行中文 `--` 注释。`knowledge-access` MUST 零业务库、零下游数据库连接与凭据，不建引用/摘录/ACL 副本、RAGFlow 索引副本、结果缓存、派生缓存、清单表、entry 主表或专用失效队列。禁止跨库外键、JOIN、共享写账号与分布式事务。

#### Scenario: 知识访问不持有业务库
- **WHEN** 部署或静态检查 `knowledge-access` 运行依赖
- **THEN** 不存在业务数据库连接、凭据或建表语句，源许可与精确引用只经应用端口在线校验

#### Scenario: 评审稿边界
- **WHEN** 读取 `database/knowledge/schema.sql`
- **THEN** 只含 3 张目标表与逐字段中文注释，标注「评审稿，非冻结」，不冒充统一初始化入口或生产结构冻结

### Requirement: KNP-02 作用域、唯一当前版本与并发约束

版本表 SHALL 以 `(environment_ref, tenant_id, entry_id, version_id)` 为主键、每 entry 至多一个当前版本，同范围同语言规范化词项至多一条有效记录；作用域与当前标记切换 MUST 在同一事务完成，纠正生成新版本不覆盖历史。摘要格式 `sha256:` 加 64 位小写十六进制，`digest` 为权威版本摘要、`content_digest` 仅覆盖展示 `content` 的 UTF-8 字节，互不替代。

#### Scenario: 并发写入两个当前版本
- **WHEN** 同一 entry 的两笔写事务同时尝试将不同版本置为当前
- **THEN** 仅一笔提交成功，另一笔被唯一当前版本约束拒绝，不产生双当前行

#### Scenario: 摘要格式与互斥
- **WHEN** 写入非法摘要格式、`content` 与 `content_ref` 同时为空或同时非空
- **THEN** 数据库约束拒绝该写，不进入当前版本

### Requirement: KNP-03 持久命令、原键与审计意图同事务

`context_operation` SHALL 按「租户＋环境＋可信主体＋操作＋原键」唯一，保存规范化 `request_digest`、状态、可重放稳定 `receipt`、脱敏最小 `audit_intent` 与确有外部副作用时的原调用标识及输入摘要；状态、摘要、回执与审计意图 MUST 同事务写入。`CONFIRMED` 必须有持久回执；外部调用在事务外执行，已知未决不得清除，重放先验当前权限再按原键查证。

#### Scenario: 已确认命令缺少回执
- **WHEN** 尝试将 `context_operation.state` 置为 `CONFIRMED` 而 `receipt` 为空
- **THEN** 约束拒绝该写，避免无回执的已确认状态

#### Scenario: 可信源事件去重
- **WHEN** 同一非空 `source_event_id` 在同一租户环境重复落库
- **THEN** 部分唯一索引拒绝重复行，多条 NULL 事件坐标允许共存

### Requirement: KNP-04 敏感数据、清理路径与恢复对账

持久化 MUST NOT 存明文凭据、员工令牌、短期委托、厂商长期密钥、完整提示词、查询原文、摘录、未经许可的第三方敏感正文或源 ACL；技术 Trace 与业务审计分离。清理与恢复对账 SHALL 具备与 `state`/`invalidated_at`/`expires_at`/`created_at` 条件同序的前导索引且不重复 PK/UK 索引。从备份恢复 MUST 从独立于待恢复副本的权威对账删除、纠正与撤权至当前水位，覆盖不足或权威故障时受影响范围保持不可读，不复活失效历史正文。

#### Scenario: 恢复备份存在权威日志缺口
- **WHEN** 恢复删除前记忆备份且独立权威日志无法覆盖至当前水位
- **THEN** 受影响范围保持不可读，不复活失效历史正文，不建专用失效队列或反向清单索引

#### Scenario: 清理路径可复核
- **WHEN** 对失效或过期列执行代表性清理查询
- **THEN** 命中候选前导索引而非全表扫描，不新建专用失效队列表
