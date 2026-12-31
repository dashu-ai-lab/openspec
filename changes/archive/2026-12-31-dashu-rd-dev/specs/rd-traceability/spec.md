# Spec Delta

## Purpose

规定研发协作域对源事件去重、交付追溯引用、当前证据完备性与按需代码理解证据的行为，使历史迟到事件、缺失证据、未知权威和公开投影边界都能按可判定口径处理，且不建设任何集中代码索引能力。

## ADDED Requirements

### Requirement: RDTR-01 追溯关系登记与源事件去重

研发域 SHALL 允许获准的任务、审批、交付或成果权威服务按事件类型登记追溯关系，`source_event_id` 按可信源、租户、环境唯一，来源从认证取得；同源同内容返回原关系、异内容返回 `409002`，未知写按原请求重放，MUST NOT 写任务或审批状态、不新增交付事实副本。

#### Scenario: 同源事件重复投递
- **WHEN** 同一可信源以相同 `source_event_id` 与规范化关系内容重复登记
- **THEN** 返回原关系与 `source_event_id`，不新增关系行、不产生第二次下游写入

#### Scenario: 同源异参
- **WHEN** 同一 `source_event_id` 携带不同 `relation` 或不同 `delivery_round`
- **THEN** 返回 `409/409002`，原关系不变且不换键吸收新事实

### Requirement: RDTR-02 关系种类、证据类条件必填与轮次代次

研发域 SHALL 支持 `TASK`／`APPROVAL`／`COMMIT`／`PR`／`CHECK`／`TEST`／`ARTIFACT`／`ACCEPTANCE` 八类关系并验证源对象、绑定、轮次与代次；交付类必填 `delivery_round`、评审前事件为 `null`，执行事件必填 `attempt_id`，证据类必须有可读不可变 `evidence_ref`，`occurred_at` 不作排序裁决依据。

#### Scenario: 证据类缺证据引用
- **WHEN** `COMMIT`／`CHECK`／`TEST` 等证据类关系未携带 `evidence_ref`，或交付类缺 `delivery_round`
- **THEN** 按 `400002`／`400003` 拒绝，不落关系行、不生成伪证据

#### Scenario: 迟到事件与旧代次
- **WHEN** 历史版本、旧轮次或旧执行代次的迟到关系事件到达
- **THEN** 可入历史但标注旧坐标，不推进当前需求阶段、不按 `occurred_at` 覆盖新事实

### Requirement: RDTR-03 交付 Commit 与检查引用核对

研发域 SHALL 对交付 Commit／检查引用核对仓库、确切 ref 与完整 `commit_sha`，只接受 Git 权威确认的完整对象 ID，不接受分支名替代；MUST NOT 凭摘要认定检查通过、不读取独立 CI 运行，MR 与检查是否必需由受信仓库策略决定。

#### Scenario: 分支名代替对象 ID
- **WHEN** 交付关系以 `ai/task-123/r2` 等分支名代替 40／64 位完整对象 ID
- **THEN** 拒绝且不留交付事实，不补造路径或改查其他提交

#### Scenario: 检查未知
- **WHEN** 适用 Git 原生检查读取失败或策略未知
- **THEN** 展示缺项并保持「未知」，不写 `COMPLETE`、不把 HTTP 受理或推送成功当作检查通过

### Requirement: RDTR-04 getTraceability 当前对象与权限过滤

研发域 SHALL 在省略 `requirement_version_id`／`delivery_round`／`binding_id` 时依据项目、任务权威确定当前对象，不选最新时间；显式历史查询须验权，歧义返回 `409001`，每条证据附 `binding_id`、`delivery_round`、`attempt_id`（不适用为 `null`），敏感项按源权限过滤且不能安全分割时拒绝。

#### Scenario: 歧义查询
- **WHEN** 私有扩展查询同时指向多个候选对象且权威无法唯一确定当前对象
- **THEN** 返回 `409/409001` 与错误描述，不按时间顺序挑一个、不合并多个轮次证据

#### Scenario: 无权证据过滤
- **WHEN** 当前主体对部分证据无源权限，且响应无法安全分割
- **THEN** 整段拒绝并失败关闭，不泄露无权项数量、摘要或异常原因

### Requirement: RDTR-05 完备性判定与缺项

研发域 SHALL 输出 `completeness` 为 `NOT_READY`（无规格）／`INCOMPLETE`（已确认缺项）／`COMPLETE`（当前适用证据齐备）与 `missing_kinds`；授权或必要权威未知返回对应 `503` 并失败关闭，`COMPLETE` MUST NOT 表示审批通过或验收关闭。

#### Scenario: 权威不可用
- **WHEN** 判定当前证据时成果、Git 或审批权威不可用
- **THEN** 返回对应 `503` 与错误描述，不伪造缺项、空证据数组或 `COMPLETE`

#### Scenario: 缺项已确认
- **WHEN** 当前轮次适用的测试或验收证据明确缺失
- **THEN** 返回 `INCOMPLETE` 与 `missing_kinds`，不自动重跑、不写仓、不推进需求阶段

### Requirement: RDTR-06 公开投影固定 Schema 边界

研发域 SHALL 让公开 `getTraceability` 保持 V1.0.10 固定字段投影：私有 kind 按 `COMMIT`／`REVIEW`／`TEST`／`ACCEPTANCE`／`ARTIFACT`／`DEPLOYMENT`（`INDEX` 仅历史）投影，`PR` 的评审证据投影 `REVIEW`、`CHECK` 的测试类事实投影 `TEST`，任务与审批关系分别投影 ID 列表；公开数组各至多 100 且 MUST NOT 凭关系类型生成证据。

#### Scenario: 检查冒充测试
- **WHEN** `CHECK` 类关系中非测试类事实试图投影为公开 `TEST` 证据
- **THEN** 不生成该证据项，公开数组也不新增 `kind`、不改字段形状

#### Scenario: 公开数组超限
- **WHEN** 当前适用证据超过公开数组 100 项上限
- **THEN** 不宣称全集、不用于验收放行，按固定 Schema 与已有状态冲突或依赖错误处置

### Requirement: RDTR-07 工作区按需理解与禁止集中索引

研发域 SHALL 只用 `analysis_evidence_ref` 保存 `task/attempt` 或桌面轮次、确切 `commit_sha`／`path_scope`／`profile_ref`、工作树快照引用、成果 `Ref` 与 `MODIFY`／`REGRESSION`／`UNCONFIRMED` 影响分类；MUST NOT 建设集中源码/索引数据库、向量索引库、`index_run`／`index_generation` 中心表、`startIndexRun` 协调或独立 CI 运行记录。

#### Scenario: 权限不足或解析失败
- **WHEN** 隔离工作区逐仓验权不足、解析器失败或影响未知
- **THEN** 证据标 `UNCONFIRMED` 并绑定确切 `commit/path/profile`，不表示无影响、不回退其他提交

#### Scenario: 旧索引候选请求
- **WHEN** 调用方请求启动集中索引运行或向本域派发索引任务
- **THEN** 该候选保持延期、不注册路由、不生成 `run_id` 或索引代次，不把旧索引成功语义改成本地搜索成功
