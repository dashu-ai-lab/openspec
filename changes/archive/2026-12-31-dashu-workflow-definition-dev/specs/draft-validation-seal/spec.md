# Spec Delta

## Purpose

规定草稿保存、只读诊断、封存独立复核与锁版、1.1 双摘要与组件锁、目标环境能力确认、DEBUG 投影与调试受理门禁，使「先选版本，再决定是否封存」「封存不改变草稿状态」「校验只读、封存锁版」成为可复验的行为契约。

## ADDED Requirements

### Requirement: WDVS-01 版本选择优先与意图分离

设计态主路径 SHALL 先选版本再决定是否封存：已知确切 `version_id` 时不先列版本、不保存也不封存；`validateWorkflowDraft` 只对已保存修订按 `DEBUG` 或 `RELEASE` 诊断，返回 `200 valid:false` 显示问题且不生成版本、不作为封存凭据。

#### Scenario: 明确选用已封存版本
- **WHEN** 创作台明确选择有权访问的确切版本并请求 `getWorkflowVersion`
- **THEN** 按用途、环境、源修订及双摘要核对并返回确切详情或拒绝，不写草稿、不生成新版本

#### Scenario: 诊断结果被当作封存凭据
- **WHEN** 调用方以一次 `200 valid:true` 的诊断结果直接请求发布准备
- **THEN** 不复用该诊断作为封存凭据，发布准备另按确切版本详情与现时授权核对

### Requirement: WDVS-02 草稿保存与强 ETag

新建版本分支 SHALL 固定编辑快照，有未保存改动才按强 `If-Match` 保存；未完成的图可保存但不可封存，冲突或结果未知先停止，旧标签返回 `412/412001` 并保留本地改动，丢回执时先验当前权限再按有效原键与原请求恢复。

#### Scenario: 并发修改
- **WHEN** 另一主体已推进草稿修订后，本主体用旧强标签保存
- **THEN** 返回 `412/412001` 且不覆盖新修订，本地改动保留供合并比对

#### Scenario: 保存结果未知
- **WHEN** 保存提交超时或回执丢失
- **THEN** 按原键同参查证，不重复推进修订、不生成版本、不继续封存

### Requirement: WDVS-03 同一套规则只读校验

宿主 SHALL 用同一套图、端口、变量、依赖与能力规则提供只读 `ValidationResult`（`revision`、`mode`、`valid`、`issues[]`、可选 `dependency_manifest`），问题项含 `severity:ERROR|WARNING`、`path` JSON Pointer、`node_id` 与 `message`；诊断是图问题而非第二套业务错误码。

#### Scenario: 未完成图
- **WHEN** 草稿含空源码、未绑定输入、未知端口或作用域越界的节点
- **THEN** 返回 `200 valid:false` 并给出逐节点、逐字段问题，不写入任何版本或回执

#### Scenario: 依赖故障
- **WHEN** 校验所需目录、能力或资源权威不可用
- **THEN** 返回正式依赖错误而非 `valid:true` 或空问题列表，不伪造有效结果

### Requirement: WDVS-04 封存独立复核并锁版

`createWorkflowVersion` SHALL 以已确认修订、强 ETag、用途和独立幂等键发起，服务端按组件版本及摘要去重批查能力后独立复核全图、默认值、端口、作用域、类型、依赖与授权；提交时复核修订、强 ETag、草稿摘要及目录事实，全部通过才原子写不可变版本与回执。

#### Scenario: 复核发现图错误
- **WHEN** 独立复核发现图错误或组件／依赖事实失配
- **THEN** 返回 `409/409001`、不生成版本、不回退旧版，同一修订可按需再诊断

#### Scenario: 同键重放
- **WHEN** 封存以同一独立幂等键与同参重放
- **THEN** 只返回原 `201` 版本摘要及操作 ID，不新增版本、不改变草稿状态

### Requirement: WDVS-05 1.1 规范 DSL、组件锁与双摘要

1.1 封存 SHALL 固定规范 DSL、逐节点 `component_locks`（`node_path,type,node_version,contract_digest`）、依赖清单及节点归因，并以 RFC 8785 JCS 的 UTF-8 输出计算 `definition_digest` 与 `manifest_digest`；`layout` 不计入执行摘要，去重后依赖最多 100 项，`dsl_schema_version` 由 Definition 按实际保存修订读取。

#### Scenario: 锁与路径对账
- **WHEN** 1.1 封存提交漏锁、重复路径、多余锁或类型／版本不符
- **THEN** 拒绝封存且不生成版本，锁、归因与依赖按 `node_path` 及键的字节序对账

#### Scenario: 依赖超限或历史 1.0
- **WHEN** 去重后依赖达 101 项，或读取历史 1.0 版本
- **THEN** 前者图校验 `200 valid:false` 且封存拒绝、不返回截断清单；后者保持原摘要算法与内容，不补锁、不重算

### Requirement: WDVS-06 处理器、环境与资源权威确认

封存 SHALL 由引擎确认处理器与环境能力、由资源权威确认精确版本及权限；企业上下文类别仅按显式配置封存、缺省不启用，静态多库组合须取得知识域对原资源版本、目标环境及组合资格的证据，无法证明兼容时 MUST NOT 放行。

#### Scenario: 静态多库缺证
- **WHEN** 图为静态多库组合但缺知识服务确认的目标环境能力与组合资格证据
- **THEN** 拒绝封存并登记 `GATE_PENDING`，不以引擎处理器可用或资源登记替代组合证据、不新增通用知识验权路由

#### Scenario: 缺项、错序或权威未知
- **WHEN** 能力批查缺项、错序，或资源版本／权限权威未知
- **THEN** 返回 `503002/503003` 并失败关闭，不缓存正向结论、不以目录已发布放行

### Requirement: WDVS-07 DEBUG 投影与调试受理门禁

整图和单节点试运行 SHALL 共用完整 `DEBUG` 版本；`NODE` 仅适用 1.1 并传完整 `node_path`，只运行声明允许独立试运行的节点；`projectWorkflowDebugScope` 只接受任务中心专用身份及原员工委托，`updateWorkflowDebugAdmission` 按同一准入 ID 登记 `OPEN`，`202` 仅表示受理。

#### Scenario: 材料输入或范围不合法
- **WHEN** 调试请求含非空 `material_refs`、需材料的输入、非法 `node_path` 或多入口整图缺 `trigger_node_id`
- **THEN** 受理前返回 `400/400003` 并拒绝创建任务、快照或门禁，不放行未批准副作用

#### Scenario: CLOSED 证据不吻合
- **WHEN** 任务终态不明、查无记录、坐标或证据不吻合时请求关闭准入
- **THEN** 保留 `OPEN` 并按原意图继续核对，不因返回 `202` 关闭门禁，关闭后不得重开

### Requirement: WDVS-08 对账治理读权与执行读权隔离

`getWorkflowVersion` 的 `RECONCILIATION_POLICY` 专用视图 SHALL 经独立核验原绑定及任务中心对账资格，仅返回原双摘要、节点稳定路径和封存失败传播策略；`EXECUTION_READ/VERSION` 的现时执行读权与对账治理视图 MUST 相互隔离，缓存不能代替验权。

#### Scenario: 对账视图越界
- **WHEN** 以对账治理视图请求完整 DSL、输入、布局或执行权
- **THEN** 拒绝且不透出这些字段，不把对账资格当作运行许可

#### Scenario: 旧纪元或证据到期
- **WHEN** 执行读回使用旧纪元缓存、证据已到期或凭据混传
- **THEN** 拒绝读取并重新按确切版本、双摘要及原范围在线验权
