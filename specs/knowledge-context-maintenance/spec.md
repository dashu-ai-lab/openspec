# knowledge-context-maintenance Specification

## Purpose

规定词库与记忆九项维护接口的原键幂等、强条件写、批准与可信源事件、版本切换及失效语义，确保历史正文不被普通读路径召回。

## Requirements

### Requirement: KNM-01 词库维护与版本原子切换

宿主 SHALL 提供 `GET`/`POST /internal/v1/glossary-entries`、`GET`/`PATCH /internal/v1/glossary-entries/{entry_id}`；创建要求 `scope_kind`、`scope_ref`、`language`、`term`、`definition`、`synonyms`、`source_ref:Ref`，返回 `201` + 详情 `Location` + 强 `ETag`；修改要求内容字段至少一项或单独 `state:INVALIDATED`，不得混改，返回 `200` + 新强 `ETag`。同范围同语言规范化词项仅一条有效记录，新版本在同一事务切换唯一当前标记且不覆盖历史。

#### Scenario: 同范围同语言重复有效词项
- **WHEN** 以新键在已有有效词项的范围与语言下创建规范化词项相同的条目
- **THEN** 写被拒绝且不产生新版本，不自动提升个人范围

#### Scenario: 内容与失效混改
- **WHEN** `PATCH` 同时传入 `definition` 与 `state:INVALIDATED`
- **THEN** 返回 `400003`，不写版本、不消费批准

### Requirement: KNM-02 记忆维护与内容互斥

宿主 SHALL 提供 `POST`/`GET /internal/v1/memory-entries`、`GET /internal/v1/memory-entries/{entry_id}`、`POST /internal/v1/memory-entries/{entry_id}/corrections` 与 `/invalidations`；`content_ref` 与 `content` 恰选其一，`confidence` 为 0..1 十进制字符串，`expires_at` 为 UTC RFC 3339；创建与纠正默认要求 `source_ref`，仅经可信员工确认的自有短文本可省略并由同事务按稳定原键生成本域来源 Ref。纠正生成新版本并沿用原范围、期限与置信度，不覆盖历史。

#### Scenario: 内容字段同时或均未给出
- **WHEN** 创建记忆同时传 `content` 与 `content_ref`，或两者都不传
- **THEN** 返回 `400003`，不写版本；外部 `content_ref` 无 `source_ref` 同样拒绝

#### Scenario: 纠正沿用原约束
- **WHEN** 以强 `If-Match` 纠正个人记忆内容
- **THEN** 生成新 `version_id` 与强 `ETag`，旧版本停止召回，范围、期限与置信度保持不变

### Requirement: KNM-03 原键幂等与强条件写

写命令 MUST 先核验当前操作权限，再按租户、环境、可信调用方、操作与 `Idempotency-Key` 及规范化请求摘要查证：同键同参恢复原回执且不重复写或消费批准，同键异参 `409002`，提交未知只按原键查证、不换键重发。条件写要求单个带双引号强 `If-Match`：缺头 `400002`、弱标签/通配符/列表 `400003`、失配 `412001`。`X-Request-ID` MUST NOT 用作幂等键，恢复回执中的内容仍须满足当前读取许可。

#### Scenario: 回执丢失后同键查证
- **WHEN** 创建或纠正已提交但响应丢失，以原键与原输入重试且仍获准
- **THEN** 恢复原 `201`/`200` 回执，版本与批准消费均不重复

#### Scenario: 同键异参与旧条件写
- **WHEN** 保持原 `Idempotency-Key` 改变正文，或带旧强标签而当前版本已推进
- **THEN** 分别返回 `409002` 与 `412001`，不覆盖数据、不消费批准

### Requirement: KNM-04 批准绑定与可信源事件

共享范围维护 SHALL 具备当前维护权限并核验 `approval_ref:Ref` 确实绑定原对象、范围、动作与原输入摘要，不自动提升范围；批准消费未知只按原键查证，不重复消费。可信源失效事件是记忆的独立分支，仅接受实际源权威提供且与目标条目相关的可证源修订，自报 `source_event_id`、错修订或乱序重放 MUST NOT 绕开条件写与在线验权。

#### Scenario: 批准消费未知
- **WHEN** 共享记忆写已发出批准消费但结果未知，调用方以新键重试
- **THEN** 只按原坐标查证，不再次消费批准，不将未知标成提交成功

#### Scenario: BFF 自报可信源事件
- **WHEN** 非源权威的调用方在普通失效中传入 `source_event_id` 或事件指向错误源修订
- **THEN** 拒绝该写，不绕过强 `If-Match` 与批准要求

### Requirement: KNM-05 失效、撤权与历史正文隔离

失效与纠正 MUST 保留最小元数据并在同一事务清除当前标记，失效回执不含 `definition`/`synonyms` 或 `content`；普通列表与详情读仅返回当前、可见、有效版本，撤权或失效后返回 `404001` 且不泄露历史正文。允许 `null` 的字段与可省略字段须区分，未明确允许的 `null` 与未知字段返回 `400001`。

#### Scenario: 读取已失效记忆详情
- **WHEN** 记忆条目已失效，调用方以原 `entry_id` 请求详情
- **THEN** 返回 `404001`、`data:null`，不返回 `content`、`content_ref` 或历史摘要正文

#### Scenario: 失效词库回执
- **WHEN** 以独立 `state:INVALIDATED` 成功失效词库条目
- **THEN** 返回 `200` 与元数据，回执不含 `definition` 与 `synonyms`
