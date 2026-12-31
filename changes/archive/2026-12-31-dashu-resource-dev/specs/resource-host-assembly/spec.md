# Spec Delta

## Purpose

规定资源管理服务单一组合根、分层窄端口、两库独立归属、事务幂等与恢复裁决、候选与冲突台账、代码质量门禁及四级证据分级，使开发线交付可复验且不提级验证门禁。

## ADDED Requirements

### Requirement: RHA-01 单一组合根与启动强制校验

`cmd/resource-api` SHALL 作为唯一组合根并分离 `Load()`／`Validate()`／`assemble()`，注入资源目录、发布、AI 评测与工作流发布的应用端口、各自独立数据库连接与最小角色、认证适配及统一私有监听；缺环境、受众与动作登记、mTLS 证书、秘密引用、权威目录或 DSN 角色围栏任一必要配置 MUST 带已登记错误码与描述拒绝启动，不回落内存 fixture 或演示适配器。

#### Scenario: 生产配置缺项
- **WHEN** 启动缺少任一必要证书、秘密引用、权威目录或最小权限角色围栏
- **THEN** 拒绝启动且不注入演示身份、静态开发 token 或环回 HTTP 地址

#### Scenario: 装配通过不等于放行
- **WHEN** 组合根通过全部启动校验
- **THEN** 只证明可装配，不放宽候选开关、不登记权限动作、不签发正式放行证据

### Requirement: RHA-02 分层、窄端口与模块名归位

Go 模块名 SHALL 统一为 `github.com/dashu-ai-lab/dashu-resource`，所有 Go 代码 import 本地代码包 SHALL 使用完整模块路径前缀 `github.com/dashu-ai-lab/dashu-resource/`，MUST NOT 使用短模块名 `dashu-resource/`；同宿主模块经调用方定义的应用端口交互，MUST NOT 调用自身 HTTP、访问对方仓储、共享数据库连接或持本域事务／锁等待外部调用；组内应用端口与对外 API 执行同一业务验证，不跨模块反向依赖或把数据库连接传入领域规则。

#### Scenario: 反向依赖注入
- **WHEN** 新增代码使目录域导入发布域仓储、共享写角色，或经自身 HTTP 完成组内调用
- **THEN** 架构红线测试失败并拒绝合并，改为经窄端口注入

#### Scenario: 外部调用持事务
- **WHEN** 某用例在持本域事务或锁期间调用审批权威、技术后端或目标读回
- **THEN** 静态断言与用例失败，外部副作用改到事务外执行

### Requirement: RHA-03 两库独立归属与唯一 SQL 入口

`database/cp_catalog/schema.sql`（4 表）与 `database/cp_delivery/schema.sql`（5 表）SHALL 是各逻辑库唯一基线入口且只读对齐；两库独立库、连接、最小权限角色与本地事务，无跨库外键、JOIN、共享写账号、跨域 SQL 或分布式事务；负责人集合、评测四类事实、入口探测／运行证据与恢复记录共 7 张候选默认关闭、不进入基线。

#### Scenario: 库目录盘点
- **WHEN** 对 `dashu-resource/database/` 下各逻辑库目录做命名与对象检查
- **THEN** 每库恰有一份 `schema.sql`，无 `<库名>.sql` 别名或第二份基线，且两库对象互不交叉

#### Scenario: 跨领域 SQL
- **WHEN** 装配或仓储代码试图跨 `cp_catalog`／`cp_delivery` 联表、共享写角色或开跨域事务
- **THEN** 角色围栏与架构断言拒绝，域外只保存稳定引用

### Requirement: RHA-04 事务、幂等与恢复裁决

持久命令 SHALL 按租户、环境、可信主体、操作及原键去重，在本域事务内原子写状态、输入摘要、回执与最小审计意图，外部副作用在事务外执行；已知未决不得清除、查询和重放重新验权，同键同参读原回执、同键异参 `409002`、提交未知按原键查证，不换键重做。

#### Scenario: 未决操作重启
- **WHEN** 宿主重启后扫描 `AUTHORIZING`／`QUEUED`／`RECONCILING` 未决操作
- **THEN** 依原操作、原键与当前权限查证后再决定恢复，不清除未决事实、不建第二操作

#### Scenario: 旧执行者迟到回执
- **WHEN** 旧执行代次的回执在新代次已接管后到达
- **THEN** 只用于原操作取证，不补记成功、不切指针、不清理当前目标或干预后继操作

### Requirement: RHA-05 候选默认关闭与 GATE_PENDING 台账

宿主 SHALL 把 11 项候选、§6 三项增量提案（负责人集合、`activation_evidence`、`restorations`）、9 项待补机器稿、`RS1`–`RS8`、`RM-G1`–`RM-G5`、`RDB-G1`–`RDB-G3` 与 `R-S1`–`R-S3` 登记为候选默认关闭或 `GATE_PENDING`／待签；候选不挂载、不注册、不生成生产客户端，不自行编号、不推定冻结值、不提级状态。

#### Scenario: 候选开关配置
- **WHEN** 配置试图启用任一未联签候选或把 `GATE_PENDING` 写成已签认
- **THEN** 开关被忽略且断言测试通过，台账不提级、无候选路由或放行证据

#### Scenario: 归档与放行
- **WHEN** 本变更完成静态校验与隔离测试并被要求归档
- **THEN** 归档不解除门禁、6 个增量规格不并入 `openspec/specs/`，不宣称责任域联签、真实联验或生产放行

### Requirement: RHA-06 六类冲突登记与技术方案为准

宿主 SHALL 建立归属／方案命名与目录／协议／门禁／历史证据／版本状态六类冲突台账，逐条给出登记内容、默认阻断、责任域与所需证据；遇方案、分册、清单与代码差异时以 `dashu-document` 正式技术方案、API 分册与约束规范正文为权威基准，MUST NOT 以实现反推规范或静默改写文档正文。

#### Scenario: SQL 命名口径差异
- **WHEN** 02 §1 的 `<库名>.sql` 旧入口表述、方案 §5 的 `resource-catalog/cp_catalog.sql` 路径或 `dashu-ai-services` 迁移前拓扑与现行唯一 `database/<库名>/schema.sql` 冲突
- **THEN** 按已裁决的 `schema.sql` 实现并登记差异与责任域，不改文档正文、不建兼容别名

#### Scenario: 精简提案未联签
- **WHEN** 技术方案 §1 的「2026-12-26 资源流程精简提案」或初稿直达响应头未联签
- **THEN** 只作台账登记，不启用直达响应头、不以三份模块附件的评审稿状态冒充已冻结字段正文

### Requirement: RHA-07 Go 质量门禁与带码错误设施

新增或修改的手写 Go 代码 SHALL 满足 04 §5 的 `gofmt`、≤120 列、函数 ≤80 行、简体中文有效注释 ≥30%、具名常量、表驱动 `t.Run` 与禁用 `gomonkey`；异常返回 MUST 同时带已登记六位错误码与可安全展示描述，收敛 `internal/resource-catalog/catalog.go` 的 `Code`／`errorText` 与 `internal/workflow-publication` 裸 `error` 为仓内单一 `internal/platform/specconst` 带码错误设施，传输层只做取码映射。

#### Scenario: 静态检查反例
- **WHEN** 故意注入超长行、超长函数、魔幻数字、裸错误跨层上抛或运行时打桩依赖
- **THEN** 静态检查脚本非零退出且指出具体文件，基线代码全部通过

#### Scenario: 门禁命令
- **WHEN** 变更进入合并前
- **THEN** 提供 `go test ./... -count=1`、`go vet ./...`、`go test -race ./...` 与 `openspec validate dashu-resource-dev --strict` 输出，缺项或失败不得合并，且无跨 module 导入其他服务 `specconst`

### Requirement: RHA-08 四级证据分级与门禁移交

开发线 SHALL 按 04 §3.1 把证据分为模拟、真实组件集成、隔离端到端与正式验收四级，提供自动隔离环境、正式管理接口注册与回读、前置流程补齐、实际业务调用、断言、复测与收尾的可重复联调入口；静态校验、隔离测试与 `openspec validate --strict` MUST NOT 作为联签、真实联验或生产放行证据，缺真实组件夹具、arm64 原生同条件复测、责任域联签与生产放行一律单列为阻塞或 `GATE_PENDING`。

#### Scenario: 门禁首份交付物
- **WHEN** `RS1`–`RS8`、`RM-G1`–`RM-G5` 或技术方案 §6 交付用例需要签认结论
- **THEN** 开发线只登记状态／差异／责任域，首份交付物由责任域签认方给出，不代签、不勾选销项

#### Scenario: 证据等级误标
- **WHEN** 报告把内存 fake、目录单测、管理配置读回或模拟回执写成真实组件集成或正式验收
- **THEN** 判定证据等级不符并要求更正，不据此放宽候选开关、验收结论或生产放行
