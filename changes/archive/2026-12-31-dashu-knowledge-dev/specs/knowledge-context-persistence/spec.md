# Spec Delta

## ADDED Requirements

### Requirement: KNDP-01 生产装配下三表事务与可复验回执

`production` 装配 SHALL 保持 `glossary_version`／`memory_version`／`context_operation` 三表最小边界与 `database/knowledge/schema.sql` 唯一命名；版本切换、状态、规范化 `request_digest`、可重放稳定 `receipt` 与脱敏最小 `audit_intent` MUST 在同一本地事务写入，`CONFIRMED` 必有持久回执，知识访问路径 MUST NOT 获得业务库连接、凭据或派生缓存。

#### Scenario: 并发纠正与当前标记切换
- **WHEN** 同 entry 的并发纠正与当前标记切换进入 `production` 装配的事务路径
- **THEN** 只生成一条新当前版本、历史行不覆盖、命令回执可原键重放，且 `go test -race ./...` 覆盖该竞态

#### Scenario: 知识访问路径检查
- **WHEN** 对装配后的知识访问路径作依赖与凭据静态核验
- **THEN** 无数据库连接或凭据进入该路径，无引用/摘录/ACL 副本、无结果缓存与专用失效队列表

### Requirement: KNDP-02 清理路径、恢复对账与证据等级

清理与恢复对账 SHALL 具备与 `state`／`invalidated_at`／`expires_at`／`created_at` 条件同序的前导索引且不重复主键/唯一索引；从备份恢复 MUST 从独立于待恢复副本的权威对账至当前水位，覆盖不足或权威故障时受影响范围保持不可读、历史正文不复活，缺隔离空库或权威夹具时 MUST 精确登记阻塞与证据等级。

#### Scenario: 权威日志有缺口的恢复
- **WHEN** 恢复删除前的记忆备份且独立恢复事实不连续
- **THEN** 受影响范围不开放读取、旧正文不复活，报告标注为隔离组件证据而非生产验收

#### Scenario: 缺外部夹具
- **WHEN** 隔离联调缺少 `KNOWLEDGE_TEST_POSTGRES_DSN` 或独立对账权威
- **THEN** 精确标注跳过原因与证据等级，不以 `t.Skip` 或单测结果冒充同条件复测与放行
