# Spec Delta

## Purpose

规定组件定义库对类型／版本／配置／行为／表单的唯一声明、组件声明语法 V1、代码节点与固定动作工具节点、画布实例与资源引用以及环境能力批查口径，使「组件是类型、画布节点是一次配置、执行器负责运行」的分工可被独立校验。

## ADDED Requirements

### Requirement: WCCD-01 唯一声明与登记即发布

`workflow_component_catalog.component_definition` SHALL 以 `(type, node_version)` 唯一保存一版声明，类型、版本与 `description` 以独立列为准不在 `jsonb` 重复；登记在同一目录事务内比较 `expected_registry_revision`、插入不可变版本、切换当前指针并推进修订，已发布执行契约 MUST NOT 原地改写或物理删除。

#### Scenario: 版本占用或修订冲突
- **WHEN** `registerWorkflowComponentVersion` 提交的 `(type, node_version)` 已存在或目录修订已推进
- **THEN** 返回 `409/409001`，不插入半成功条目、不改写已发布声明、不清除当前指针

#### Scenario: 同键重放
- **WHEN** 专用维护身份以同一 `Idempotency-Key` 与同参重放登记
- **THEN** 返回原 `201`、`Location` 与原结果，目录修订不二次推进

### Requirement: WCCD-02 组件声明语法 V1

声明对象 SHALL 恰含 `definition_version, type, node_version, title, category, description, behavior, ports, config_schema, input_schema, output_schema, bindings, ui, rules`；三类 Schema 为 JSON Schema Draft 2020-12 对象 Schema 且 `$ref` 仅指向同声明本地片段，`behavior.executor` 只接受受审注册键、`rules` 只接受已注册规则键，禁止在声明内插入代码或外部引用。

#### Scenario: 未知键或外部引用
- **WHEN** 登记请求含未声明顶层键、未知 `executor`／`rules` 键，或 Schema 含外部文件／网络 `$ref`
- **THEN** 拒绝登记且不推进目录修订，不宽松解码、不忽略未知字段

#### Scenario: 三个版本独立
- **WHEN** `definition_version=1` 的声明携带 `node_version:"2"` 与流程 DSL `schema_version:"1.1"`
- **THEN** 分别按声明语法版本、组件业务语义版本、流程图语法版本解释，不互相覆盖或推断

### Requirement: WCCD-03 目录读取与可用性分离

`listWorkflowComponents` SHALL 按 `type ASC` 返回当前可发现的每类型一个已发布版本与 `registry_revision`，每页重新判权且游标固定目录修订；`getWorkflowComponentAvailability` SHALL 对目录、处理器、环境、授权分别给出 `PASS/FAIL`，`sandbox_required` 由确切声明与安全策略推导，所有必需项通过才 `AVAILABLE`。

#### Scenario: 可发现但不可用
- **WHEN** 组件可发现但环境未就绪或处理器不兼容
- **THEN** 列表仍显示该组件并给出原因，标为不可用而非可运行，禁止新增、试运行与发布

#### Scenario: 沙箱检查类别不符
- **WHEN** `sandbox_required:true` 的返回为 `NOT_APPLICABLE`，或 `false` 的返回为 `PASS/FAIL`
- **THEN** 判定依赖结果不可判定并返回 `503/503002` 或 `503/503003`，不返回部分可用

### Requirement: WCCD-04 代码节点首期对齐

`code` 节点 SHALL 在 `config` 保存 `code_language`、源码 `code` 与具名输出声明 `outputs`，通过 DSL `inputs` 绑定同名参数；默认 `python3`、可切换 `javascript`，新节点源码与输入输出声明为空且允许保存未完成草稿，校验时拒绝空源码、未命名或未绑定输入及缺失输出声明。

#### Scenario: 双语言准入
- **WHEN** 目标环境仅 Python3 或仅 JavaScript 通过运行时及隔离验收
- **THEN** 组件保持 `DISABLED`，未达标不显示为可运行，事实未知按 `503002/503003` 处理

#### Scenario: 源码与错误回执
- **WHEN** 保存、封存或单节点调试处理含源码的节点配置
- **THEN** 源码仅对有权读取定义的主体可见，不写入日志、追踪属性或错误回执，下游按声明输出名引用且不强制包裹 `result`

### Requirement: WCCD-05 固定动作工具节点

工具节点 SHALL 在搭建时选择获准且可用的工具与具体动作并锁定资源版本和动作契约，动作参数按所选动作 Schema 生成表单且可填常量或引用已执行上游输出；运行时 MUST NOT 通过输入变量切换工具，凭据只以受管引用绑定，真实密钥不进 DSL、模型上下文、节点输出或调试日志。

#### Scenario: 运行时切换动作
- **WHEN** 上游输出或输入变量试图在运行时改变工具、动作、资源版本或凭据
- **THEN** 拒绝执行与封存，不以 LLM 提供的参数改动作或凭据，不伪造成功输出

#### Scenario: 写入动作试运行
- **WHEN** 试运行命中创建工单、发通知等写副作用动作且未获批准或结果未知
- **THEN** 按适用失败策略处理且不盲目重试，不把调用失败当作空结果

### Requirement: WCCD-06 画布实例、资源引用与连线

节点实例 SHALL 按声明开放的字段校验，`inputs` 表达式在 `literal`／`var`／`object` 中三选一，`resource_ref:{resource_id,version}` 与 `tool_action_ref:{resource_id,version,action}` 不得混填；控制边规定运行时机且数据引用不得代替连线，非回环图禁止环，动态出口按配置生成且未知端口、重复标识或必需分支缺边均拒绝。

#### Scenario: 保存与封存的资源精度
- **WHEN** 草稿保存暂缺资源版本、随后封存同一节点
- **THEN** 保存允许暂缺，封存 MUST 锁定精确版本及动作并验权，执行前再重验，1.0 旧动作引用不改写

#### Scenario: 未知扩展与伪造输出
- **WHEN** 节点填入组件声明未开放的顶层扩展字段，或普通执行节点用 `outputs` 伪造处理器结果
- **THEN** 拒绝该实例且不生成可封存版本，未知字段不降级忽略

### Requirement: WCCD-07 逐节点能力批查与环境兼容

封存前的引擎能力批查 SHALL 使用 Definition 专用受众与 mTLS，按 `(type, node_version, contract_digest)` 去重批查并核对请求与回包同长度、同顺序、逐项吻合；代码节点另验语言、执行隔离配置和按节点尝试独立沙箱，MUST NOT 以任一单实例支持代替目标环境能力或用历史 PASS 放行。

#### Scenario: 回包错序或缺项
- **WHEN** 能力回包缺项、重复、错序、非法枚举或与 `sandbox_required` 不符
- **THEN** 返回 `503002/503003` 并阻断封存，不返回部分可用、不从历史结果推导 PASS

#### Scenario: 目录已发布代替授权
- **WHEN** 组件已登记发布但权限撤销、环境停用或处理器不可用
- **THEN** 各权威即时生效，封存与执行不得靠目录已发布状态放行

### Requirement: WCCD-08 历史兼容与 1.1 图边界

历史 `workflow-local-v1` 五类节点 SHALL 沿用原协议及兼容规则，旧 `mcp_tool` 不自动转换为工具节点；1.1 声明 `mode=WORKFLOW|CHATFLOW` 与 `triggers:[{node_id}]`，允许合规多根触发器但每次只选一个入口，节点深度最多 8 层、全图节点 500、边 2500，`container` 只用于明确支持子图的组件。

#### Scenario: 旧目录与新图混跑
- **WHEN** 原五类目录内容与修订不变且新图引入 `code` 或其他 1.1 类型
- **THEN** 旧实例不接收新类型、原有可执行图仍能保存校验封存；新实例未确认契约摘要时拒绝而非忽略未知字段

#### Scenario: 跨层引用与越界规模
- **WHEN** 子图与父图跨层直连、变量越域读取，或节点／边数量超出 1.1 上限
- **THEN** 图校验给出 `ERROR` 问题项并拒绝封存，不静默降为串行、不默认插入 `join` 或 `aggregate` 节点
