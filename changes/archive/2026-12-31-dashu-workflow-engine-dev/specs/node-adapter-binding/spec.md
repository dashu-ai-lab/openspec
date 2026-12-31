# Spec Delta

## Purpose

规定节点运行时适配、处理器精确绑定、目标环境能力确认、受管资源逐次授权与非可信代码隔离边界，使外部动作只经统一资源适配且结果可归因，同时不让静态校验或代码交付提级任何责任域门禁。

## ADDED Requirements

### Requirement: WENB-01 处理器精确绑定与语义不切换

引擎 SHALL 按 `type + node_version + contract_digest` 把节点绑定到目标环境实际装配的处理器，处理器须自行声明其支持的具体契约摘要；多个节点实例可复用同一处理器但各自持有配置与输入。兼容实现 MUST 通过同一语义与状态格式验收，运行中不切换语义；处理器不得直接推进其他节点或从能力目录读一个摘要就宣称支持。

#### Scenario: 摘要不符
- **WHEN** 封存清单的 `contract_digest` 与处理器声明支持的摘要不一致
- **THEN** 拒绝正式调度并给出 `node_id` 与配置／端口路径诊断，不回退其他版本、不执行任何资源节点

#### Scenario: 处理器越权推进
- **WHEN** 某节点处理器试图直接调用后继节点
- **THEN** 架构断言失败并拒绝该绑定，后继只由调度器读已提交结果后解锁

### Requirement: WENB-02 Definition 同版契约与目标环境能力确认

Definition 发布校验与 Engine 编译校验 SHALL 使用同一版本化 DSL 与节点能力契约及一致性测试向量；引擎在派发或恢复时重新匹配三元组与 `schema_version`，按当前执行读权经 `getWorkflowVersion`／`getWorkflowComponentVersion` 核对，不读取定义库、不自建 HTTP 回环。§2.11 能力批查与 §2.12 DEBUG 范围扩展 MUST 保持候选默认关闭，不作正式依赖。

#### Scenario: 调试与正式语义分歧
- **WHEN** 同一 DSL 与输入分别在 DEBUG 和 RELEASE 用途下执行
- **THEN** 采用相同执行语义与同版契约，不因用途静默改变已发布版本行为

#### Scenario: 候选批查冒充正式依赖
- **WHEN** 引擎装配把 `checkWorkflowNodeCapabilities` 作为 W1 发布校验前置
- **THEN** 候选默认关闭断言失败并拒绝接线，不以批查结果替代目标环境能力确认

### Requirement: WENB-03 受管资源逐次授权与调用结果归因

外部节点 MUST 在调用前按当前权限、资源版本、时限与预算逐次在线验权，并记录持久调用意图及稳定调用键；调用结果按原 `invocation_id`、请求摘要、资源版本与动作归因，模型经 Higress 计量、普通业务 MCP 按批准连接直调。`dispatch_grant_ref` 只能用于任务中心 WORKFLOW 在线验权的 `DISPATCH` 阶段，启动授权不得兑换网关凭据。

#### Scenario: 调用前撤权
- **WHEN** 节点获得发送资格后、实际调用前权限被撤销
- **THEN** 现时资格复核失败并拒绝发出，不沿用目录缓存、不虚构已批准连接

#### Scenario: 结果坐标冲突
- **WHEN** 可信回执的 `resource_version_ref` 或 `action` 与原调用意图不一致
- **THEN** 不补提交结果、不激活后继，按原键查证并保留待核对状态

### Requirement: WENB-04 统一资源访问边界

所有外部动作 SHALL 只经资源适配器，解析固定资源引用、按需申请并使用短期委托、返回结构化结果／可信回执／错误分类；引擎 MUST NOT 复制完整 Dify SaaS 平台、另建审批引擎、任务协调中心、第二套企业资源权威库、模型网关或知识检索内核，也不得把凭据、运行时主机地址或后端管理凭据写进 DSL 与变量池。

#### Scenario: 第二权威库接线
- **WHEN** 装配试图为受管资源建立引擎本地资源镜像表或权威库
- **THEN** 分层与归属断言失败并拒绝接线，域外只保留稳定引用、由权威接口校验

#### Scenario: DSL 携带凭据
- **WHEN** 封存 DSL 或变量表达式中出现凭据或员工当前权限字段
- **THEN** 编译阶段拒绝并登记错误描述，不把上游凭据转发给子节点

### Requirement: WENB-05 节点证明与发送前查验

`verifyWorkflowNodeProof` SHALL 仅由任务中心专用受信工作负载读取、不允许 BFF 调用；`ISSUE/EXCHANGE` 要求原意图尚为 `INTENT`，`VERIFY` 要求同一原调用已持久登记为 `DISPATCHED` 且尚未确认结果，工具调用必填 `tool_ref`，只读不需幂等键。租约过期、节点已结束、进入待核对、取消或纪元不符时 MUST NOT 返回正向证明；该检查不授权最终物理发送、不创建二次调用；原调用阶段、纪元与权威事实 MUST 从事务内已持久登记的调用意图回读，工作负载取在线身份校验结果，租约以运行库数据库时间判定，不采信请求自报值或固定 `leaseValid=true`。

#### Scenario: BFF 调用证明接口
- **WHEN** 非任务中心专用工作负载身份请求节点证明
- **THEN** 返回 `403001` 或 `404001` 与错误描述，不回显 `execution_subject_ref`

#### Scenario: 原调用已确认结果
- **WHEN** 对已持久确认结果的原调用发起 `VERIFY`
- **THEN** 返回 `403001`，不签发正向证明、不代替撤权复核

### Requirement: WENB-06 非可信代码沙箱契约

`code`、用户脚本或可执行插件 MUST 按节点执行尝试经统一 Sandbox Runtime 契约（Ensure／Inspect-Ready／Attach／Stop／Reclaim）创建独立沙箱，按绑定传纯值参数、调用 `main` 并逐项校验具名输出；默认无网络出口、不继承服务凭据、限制文件访问／时间／内存／输出大小。不得伪造 Harness claim／纪元或把标准流程改派 Harness；Python3 与 JavaScript 任一明确失败则该项 `FAIL`。

#### Scenario: 隔离能力未验收
- **WHEN** 语言运行时或 gVisor 隔离能力未通过验收
- **THEN** 拒绝执行并报缺口，不退回宿主进程、不以另一语言成功替代该项 `FAIL`

#### Scenario: 输出声明不符
- **WHEN** 脚本返回缺少具名输出变量或类型不符
- **THEN** 判为节点失败且不得视作成功，不继续解锁后继

### Requirement: WENB-07 处理器与能力缺口门禁

已持久受理后发现兼容处理器或目标环境能力缺口时，引擎 SHALL 保留原运行并按权威事实失败或待核对，暂停并报缺口；MUST NOT 自动迁移定义、另选版本、重跑前缀或以单实例支持冒充整体就绪。已知旧能力缺失在派发准入阻断，未装配的依赖不得以模拟适配器进入生产装配。

#### Scenario: 接管实例缺兼容处理器
- **WHEN** 接管实例无法读取旧状态版本所需处理器
- **THEN** 暂停并报缺口、拒绝接管，不自动换版、不声明可继续推进

#### Scenario: 演示适配器进入生产
- **WHEN** 缺少权威工厂的装配试图注入内存 fixture 或静态开发身份
- **THEN** 启动以带码错误与描述拒绝，不打开连接池或监听、不注册候选路由

