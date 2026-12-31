# Spec Delta

## Purpose

规定研发协作宿主的装配、分层、两库持久化、带码错误、候选隔离、质量门禁与冲突移交口径，使代码精简、层次清晰、两域不耦合且可复验，同时不让静态校验或代码交付提级任何责任域门禁。

## ADDED Requirements

### Requirement: RDHA-01 单一组合根与配置校验

宿主 SHALL 以单一组合根分面 `Load()`／`Validate()`／`assemble()` 注入两域应用端口、各自独立数据库连接与最小权限角色、认证适配及统一 HTTP 监听；缺环境、租户作用域、两库 DSN 角色围栏、TLS/CA、受众或秘密引用 MUST 带已登记错误码与描述拒绝启动，且不回落内存 fixture 或静态开发身份。

#### Scenario: 缺必需配置
- **WHEN** 生产装配缺少 `rd_collaboration` 的 DSN 角色围栏或 TLS/CA 配置
- **THEN** 启动以带码错误拒绝并记录脱敏原因，不注入演示适配器、不启用候选装配点

#### Scenario: 单监听装配
- **WHEN** 配置试图为项目管理与研发协作域各分配环回地址或独立 Nacos 注册
- **THEN** 按单宿主单私有业务监听拒绝该越界装配，不生成独立服务身份或域名

### Requirement: RDHA-02 分层、窄端口与模块名

宿主 SHALL 使用模块名 `dashu-rd` 并保持 transport → application → domain ← infrastructure 单向依赖，端口由调用方定义、构造注入；`internal/platform/specconst` 只作公共带码错误设施，两域 MUST NOT 互相导入仓储、直连对方 HTTP 或共享事务，组内交接走应用端口且执行与外部 API 同一业务验证。

#### Scenario: 反向依赖注入
- **WHEN** 项目域应用层导入研发域仓储，或研发域传输层直接调用本宿主 HTTP 端口
- **THEN** 架构红线断言失败，拒绝该依赖方向且不改变领域权威归属

#### Scenario: 组内端口交接
- **WHEN** 研发域创建绑定需要当前项目事实
- **THEN** 经同一应用端口在线核验并执行同等验权、幂等与条件写，不因同进程而跳过权威检查

### Requirement: RDHA-03 两域独立启用门禁与失败关闭

宿主 SHALL 让项目管理与研发协作分别启用、鉴权和判定业务就绪；研发启用以项目管理已启用为前置，研发停用先拦新受理和新写入且保留授权停止、原操作对账与历史查证，项目域停用则研发亦不得新受理或派发；宿主故障 MUST NOT 传播到不依赖项目事实的普通办公、工作流和获准成果访问链路。

#### Scenario: 研发域停用
- **WHEN** 研发域停用而项目域仍启用时读取项目详情或发起办公流程
- **THEN** 项目域正常服务且不得先查询研发规格或追溯，研发动作返回停用态而非伪空追溯

#### Scenario: 项目域停用
- **WHEN** 项目域停用后研发域收到新的规格绑定或追溯写入
- **THEN** 失败关闭且不得由项目域代写或返回空列表，已启用但不可用与明确拒绝分别响应

### Requirement: RDHA-04 两库独立归属与 schema.sql 唯一入口

宿主 SHALL 按[归档 `dashu-rd-db` 设计](<../../../archive/2026-12-29-dashu-rd-db/design.md>) 让 `project_management` 与 `rd_collaboration` 各自独立数据库、所有者、连接、最小权限运行角色与本地事务，不设跨库外键、JOIN、共享写账号或跨领域事务；`database/<库名>/schema.sql` 为唯一 SQL 入口，两份评审稿只读对齐。

#### Scenario: 跨库外键尝试
- **WHEN** 仓储层试图让 `rd_collaboration.spec_binding` 直接外键引用 `project_management.requirement`
- **THEN** 拒绝该跨库约束，域外只存稳定引用并由权威 API 在线校验

#### Scenario: 第二套基线
- **WHEN** 代码或夹具引用 `<库名>.sql` 别名、`candidate/*.sql` 或 `_review/standalone/` 候选 SQL
- **THEN** 静态断言失败且仅登记为文档口径差异，不改写两份 `schema.sql`、不恢复统一根

### Requirement: RDHA-05 事务、幂等与恢复裁决

宿主 SHALL 让 `project_operation`／`rd_operation` 在本域事务内原子写命令状态、规范化请求摘要、稳定回执与最小审计意图，外部调用在事务外且已知未决不得清除；建档与分派、归档与新受理、绑定与换版、解绑与撤权按当前修订／强 `If-Match` 条件写串行裁决，每次重放与读取重新验权。

#### Scenario: 同键同参与异参
- **WHEN** 持久命令以同键同参重放，随后以同键异参重试
- **THEN** 先恢复原状态码／正文／`Location`／`ETag`，再对异参返回 `409002`，不重新执行业务写

#### Scenario: 并发换版与绑定
- **WHEN** 需求换版与创建绑定并发到达同一需求修订
- **THEN** 只有与当前修订一致者提交，旧绑定同事务转 `SUPERSEDED`，未决命令保持 `RECONCILING` 并按原键查证

### Requirement: RDHA-06 带码错误包与脱敏日志

宿主 SHALL 沿用仓内既有 `internal/platform/specconst` 同名同职责惯例，使各层返回的 `error` 自带已登记六位码、可安全展示描述与 `Unwrap()` 原因链，传输层只取码映射、不猜码、不另造错误框架；业务审计与技术 Trace 分离，凭据、令牌、证明原文、需求与规格敏感正文 MUST NOT 进入日志或响应诊断字段。

#### Scenario: 跨层包装
- **WHEN** 仓储返回的带码错误经应用层包装后到达传输层
- **THEN** 沿用原码与可展示描述、原因链可 `Unwrap()`，且原因链原文不进响应正文

#### Scenario: 裸错误上抛
- **WHEN** 新增代码以 `errors.New`／`fmt.Errorf` 裸错误跨层上抛或使用未登记编号
- **THEN** 静态断言非零退出，不接受传输层从文案猜码作为替代

### Requirement: RDHA-07 候选默认关闭与 GATE_PENDING 台账

宿主 SHALL 为 3 项验收提交目录缺项、15 项逐接口线规、2 项跨域交接标识映射、机器稿 `UNSIGNED`／`x-review-gaps`、`startIndexRun` 兼容记录、群聊/企业集成/外源项目接入与 29 等未启用入口登记逐项状态、差异与责任域，全部默认关闭、不注册候选路由、不生成生产客户端、不提级 `RC-G1`–`RC-G5`／`RDDB-G*`／`P0-12`。

#### Scenario: 候选注册尝试
- **WHEN** 配置或测试试图注册验收提交候选路径或研发只读分析入口
- **THEN** 注册被忽略且台账仍为 `GATE_PENDING`，不借 06/07/26/29 代办、不新增公开操作

#### Scenario: 台账复核
- **WHEN** 交付前复核台账与候选开关
- **THEN** 无条目被提级或勾选，正式文档、机器稿与 `openspec/specs/` 主规格无改写 diff

### Requirement: RDHA-08 质量门禁与四级证据分级

宿主 SHALL 对新增／修改的手写 Go 代码落实 `gofmt`、≤120 列、函数 ≤80 行、简体中文有效注释 ≥30%、具名常量、表驱动 `t.Run`、禁用 `gomonkey`，并给出 `go test ./... -count=1`、`go vet ./...`、`go test -race ./...` 与 `openspec validate dashu-rd-dev --strict` 结果；证据按「模拟／真实组件集成／隔离端到端／正式验收」四级标注。

#### Scenario: 静态检查反例
- **WHEN** 故意注入超长行、超长函数、裸错误上抛或 `gomonkey` 依赖
- **THEN** 静态检查脚本非零退出，基线代码上通过，且不以一次性改写存量凑注释比例

#### Scenario: 测试与严格校验
- **WHEN** 开发线执行四项门禁命令
- **THEN** 输出齐全、跳过用例与缺失外部夹具精确标注条件与证据级别，不以 `t.Skip` 当作通过

### Requirement: RDHA-09 六类冲突登记与门禁移交

宿主 SHALL 分开登记归属冲突、方案候选状态、目录口径冲突、协议待联签、门禁冲突与历史证据冲突，逐条写登记内容、默认阻断、责任域与所需证据；原则上以正式技术方案文档为准，发现设计不合理处先请用户确认，不以实现反推规范、不静默改写文档正文、不宣称责任域联签、契约冻结、真实联验或生产放行。

#### Scenario: 方案与代码口径差异
- **WHEN** 现有评审稿、局部机器稿或历史目录与正式技术方案／API 分册不一致
- **THEN** 按文档为准登记差异与责任域并请确认，代码只作适配，不改文档正文或门禁状态

#### Scenario: 门禁移交
- **WHEN** 严格校验、隔离测试与四制品均完成，准备归档或合并
- **THEN** 只作材料完整性与开发线证据，`RC-G*`／`RDDB-G*`／`P0-12` 仍 `GATE_PENDING`，增量规格不并入 `openspec/specs/`，归档 ≠ 解除 ≠ 启用
