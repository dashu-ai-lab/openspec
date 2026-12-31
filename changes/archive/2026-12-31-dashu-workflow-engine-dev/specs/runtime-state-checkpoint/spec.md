# Spec Delta

## Purpose

规定引擎内部执行契约、检查点与副作用、崩溃恢复及四类确认的运行事实边界，使未知回执可显式待核对且状态只能由权威事实推进，同时不让静态校验或代码交付提级任何责任域门禁。

## ADDED Requirements

### Requirement: WERS-01 内部执行契约与运行状态权威

引擎 SHALL 以 `Start(run_spec)`／`Inspect(run_id)`／`Cancel(run_id)`／`ReadEvents(run_id, cursor)`／经授权的 `Resume(run_id, checkpoint, decision_ref)` 作为内部能力名，不把它们推导出新增公开 HTTP 路由；运行请求至少承载根任务引用、确切版本与双摘要、输入快照引用、`dispatch_grant_ref`、截止时间与预算引用，启动授权不得兑换网关凭据。

#### Scenario: 内部能力误报为路由
- **WHEN** 契约目录核对把 `ReadEvents` 或 `Resume` 登记为对外路径
- **THEN** 静态断言失败并只保留九项正式路由，不虚构服务内动作的 HTTP 入口

#### Scenario: 启动授权越权兑换
- **WHEN** 受理请求试图用 `dispatch_grant_ref` 换取模型网关 token 或客户端指定身份
- **THEN** 拒绝该装配并记录带码错误，不转发上游凭据给子节点、不另换平台工具凭据

### Requirement: WERS-02 检查点身份、对象先写与恢复资格

检查点 SHALL 保存确切定义摘要、覆盖的已提交进度、受保护状态引用与格式版本、检查点序号及执行纪元；受保护正文进独立 `workflow_checkpoint_objects` 对象仓且状态正文不超过 1 MiB。对象先行写入并校验、运行库元数据后提交，孤立对象不具恢复资格；引用未提交、摘要不符或格式不兼容 MUST 拒绝恢复，不以较早快照回滚已确认事实。

#### Scenario: 孤立对象
- **WHEN** 检查点对象写入成功但运行库 `run_checkpoint` 事务未提交
- **THEN** 该对象不被下游读取、不供恢复使用，恢复以运行库之后的已提交节点记录重建

#### Scenario: 旧格式快照
- **WHEN** 接管实例读到格式版本不兼容的检查点
- **THEN** 拒绝恢复并报缺口，不自动换处理器版本、不以较早快照回滚、不按 `next_index` 从头跑

### Requirement: WERS-03 副作用控制与唯一发送围栏

外部动作 SHALL 先在事务内原子登记调用意图及唯一发送资格，绑定运行、纪元、节点尝试、请求摘要、资源版本与期限，并在事务外由可信处理器核验现时资格后发出原请求；结果未知时不换键、不自动重做、不因网络超时再发模型请求。取消、撤权、接管与发送资格授予 MUST 串行裁决，已授予未确认一律视为可能在途。

#### Scenario: 模型请求超时
- **WHEN** 已登记 `call_id` 的模型调用响应超时
- **THEN** 保持原 `invocation_id` 与请求摘要按原键查证，不重发、不激活后继、不默认扣费成功

#### Scenario: 发送资格争用
- **WHEN** 旧实例在租约失效后试图获得新发送资格
- **THEN** 运行围栏拒绝授予且不提交推进，迟到结果只能作为查证证据

### Requirement: WERS-04 崩溃恢复与租约／纪元隔离

引擎 SHALL 以租约和执行纪元隔离旧执行端，纪元严格递增不回退；接管按原 `run_id`、原封存图、已提交节点输出与未完成调用记录重建可恢复进度，不重新发起根任务、不重跑已成功前缀、不重复解锁汇合。纯计算或已证明无副作用的节点可按限制重试，`RECOVERY_REQUIRED` 仅在取得可信结论后离开。

#### Scenario: 重启后重建
- **WHEN** 引擎实例崩溃后由另一实例按原 `run_id` 取得新纪元
- **THEN** 跳过已提交成功节点、以其原输出解锁依赖，不重发根任务、不重复派发已受理子任务

#### Scenario: 旧纪元迟到提交
- **WHEN** 恢复后的旧实例持旧纪元提交节点结果
- **THEN** 条件写被拒绝、事件与状态不变，且该结果不触发后继读取

### Requirement: WERS-05 暂停、安全 WAITING 恢复与决定一次消费

仅无其他可执行或在途工作时运行 SHALL 进入 `WAITING` 并释放租约；`resumeWorkflowRun` MUST 只受理安全 `WAITING`，校验检查点绑定原版本／输入、当前治理决定、回执、截止及未撤权限，在事务内一次消费恢复决定并分配新执行纪元，节点委托须在可信调用意图成立后重新申请。不得修改输入、选择另一版本或单节点强制重跑；恢复命令与取消 `NOOP` 均在同一键域下经命令回执端口登记，同键同参返原回执、不二次消费决定。

#### Scenario: 决定重复消费
- **WHEN** 同一 `decision_ref` 被第二次用于恢复决定消费
- **THEN** 返回 `409001`，不分配新纪元、不写恢复命令与事件

#### Scenario: 暂停期间撤权
- **WHEN** 长期人工等待期间原权限已撤销而任务中心未确认仍获准
- **THEN** 拒绝恢复，不维持无界租约或长期令牌、不以目录缓存或旧版本记录恢复权限

### Requirement: WERS-06 受理／调度／恢复／跨域等待分别确认

`DISPATCH` 授权 SHALL 只用于首次受理、不授予执行内容读权；任务中心持久绑定原任务与尝试后，首次加载、重启重载及获准恢复重载 MUST 按当前执行资格以 `EXECUTION_READ`／`read_kind=VERSION` 读取确切版本，输入读权走独立 `INPUT_READ` 端口且恢复采用新纪元。未绑定不读、不调度；未联签或核验不可用不得开放执行读取。实现以任务中心绑定权威端口确认持久绑定后才调用 `EXECUTION_READ`／`INPUT_READ`；恢复重载按同一端口与权威封存摘要复核并使用新纪元，不硬编码绑定标志。

#### Scenario: 以派发授权读封存内容
- **WHEN** 运行尚未完成原任务绑定即尝试 `getWorkflowVersion`
- **THEN** 拒绝读取与调度，不传 `X-Workflow-Dispatch-Grant` 冒充执行读权

#### Scenario: 跨域子任务等待
- **WHEN** 引擎提交受限异步子任务并已持久化调用意图与检查点
- **THEN** 原节点进入等待并释放该节点短期凭据，仅无其他可执行或在途工作时运行停驻，恢复在同一 `run_id` 内消费一次决定

### Requirement: WERS-07 未知回执显式待核对

权威事实 SHALL 只按 `COMMITTED`／`REJECTED`／`NOT_EXECUTED`／`PENDING`／`UNKNOWN` 五档登记；`NOT_EXECUTED` 仅在原业务键已被权威永久关闭时成立，`PENDING`／`UNKNOWN` 不返可推进结果、不新发、不自动恢复。超时、空结果、权威不可用或坐标冲突 MUST NOT 产生肯定结论；网络超时、HTTP 状态或 MCP 请求 ID 单独不足以证明未执行。

#### Scenario: 传输异常当作拒绝
- **WHEN** 外部权威返回连接超时而非终结拒绝
- **THEN** 记为 `UNKNOWN` 并保留原调用键查证，不写 `REJECTED`、不推进终态、不释放执行位

#### Scenario: 原调用事实锁定
- **WHEN** 对账原调用事实缺少 `node_execution_id`／`invocation_id`／`resource_version_ref`／`action` 任一坐标
- **THEN** 拒绝收口为 `COMMITTED`，不补造回执、不以历史缓存代替权威结论

