# Spec Delta

## ADDED Requirements

### Requirement: KNDR-01 类别启用与逐类限权在线取权威

只读解析 SHALL 由显式配置决定 `GLOSSARY`／`MEMORY`／`KNOWLEDGE` 启用集合，并在每次请求由可信身份与当前策略核验实际主体、任务/会话、项目范围与逐类许可；未启用类别 `403001`、缺可信绑定或错版整次 `404001`／`503003`、授权依赖不可用 `503002`／`503003`，MUST NOT 返回部分成功或把故障当合法空。

#### Scenario: 未启用类别请求
- **WHEN** 运行端请求的 `kinds` 含未登记或未启用的类别
- **THEN** 返回 `403001` 且不读取该类别存储或检索依赖，不返回混合候选的部分结果

#### Scenario: 仅启用词库
- **WHEN** 解析仅请求且获准 `GLOSSARY`
- **THEN** 不访问记忆版本表与 RAGFlow，知识引用不出现在 `items`，且无上下文清单写入

### Requirement: KNDR-02 同进程复用、策略修订与有效期复核

含 `KNOWLEDGE` 且无该批已有节点结果时，解析 SHALL 通过同进程应用端口复用检索规则（零 HTTP 回环）；`policy_revision` 与 `expires_at` 取本次权威策略修订与不晚于最早授权/来源期限的时效，打开、注入、换接收人或恢复 MUST 沿原引用在线复核当前权限、精确版本与相应摘要。

#### Scenario: 混合候选复用
- **WHEN** 请求且获准 `KNOWLEDGE` 且该批尚无已提交节点结果
- **THEN** 经同进程端口返回带 `citation_id` 的 `ContextItem`，无 HTTP 回环、无 `Location`／`manifest_id`／游标，`ref.digest` 与 `content_digest` 不互代

#### Scenario: 撤权后再次注入
- **WHEN** 解析候选在换接收人或后续注入时源权限已撤销
- **THEN** 必需证据阻断、仅可剔除可独立分离且确认为无权的可选内容，权限依赖不可用显式失败而非空结果
