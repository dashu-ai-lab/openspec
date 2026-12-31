# Spec Delta

## Purpose

规定引擎宿主的单一组合根、分层与两库归属、事务幂等边界、候选隔离、质量门禁与冲突移交口径，使代码精简、层次清晰且两域不耦合可复验，同时不让静态校验或代码交付提级任何责任域门禁。

## ADDED Requirements

### Requirement: WEHA-01 单一组合根与生产配置校验

宿主 SHALL 以 `cmd/workflow-engine` 单一组合根分面 `Load()`／`Validate()`／`assemble()` 注入应用端口、两库独立连接与最小权限角色、认证适配及统一 HTTP 监听；缺 `DASHU_WORKFLOW_` 前缀的监听、非回环 TLS、`RUNTIME_DSN`／`CHECKPOINT_DSN` 独立账号、租户／环境／工作作用域、游标与检查点密钥时 MUST 带已登记错误码与错误描述拒绝启动，不回落内存 fixture 或静态开发身份。`--check-config`／`--check-assembly` 与 `/healthz`／`/readyz` 不作就绪或放行证明；两个探针为宿主级只读入口，位于 `/internal/v1` 契约目录之外、不带 `operationId`、不计入九项正式路由核对。

#### Scenario: 缺必需配置
- **WHEN** 生产装配缺少 `CHECKPOINT_ACTIVE_KEY` 或 TLS 证书配置
- **THEN** 启动以带码错误和描述拒绝并记录脱敏原因，不打开连接池或监听、不启用候选装配点

#### Scenario: 默认构建无权威工厂
- **WHEN** 默认构建不含真实权威工厂却尝试启动
- **THEN** 拒绝启动，且不把 `--check-config` 静态通过或 `/healthz` 存活当作依赖就绪

### Requirement: WEHA-02 分层、窄端口与模块名

宿主 SHALL 使用模块名 `dashu-workflow-engine` 并保持 transport → application → domain ← infrastructure 单向依赖，端口由调用方定义、构造注入；MUST NOT 互相导入仓储、直连本宿主 HTTP 回环、共享事务或配独立服务注册，组内交接走应用端口且执行与对外 API 同一业务验证。仓根桥接文件不得把旧实现作为事实来源继续扩散；`import` MUST 依次按 Golang 标准库、业务代码库（`dashu-workflow-engine/...`）、第三方库分组且组间空行分隔。

#### Scenario: 反向依赖注入
- **WHEN** 应用层导入基础设施仓储实现或传输层调用本宿主 HTTP 端口
- **THEN** 架构红线断言失败，拒绝该依赖方向且不改变领域权威归属

#### Scenario: 模块名旧口径
- **WHEN** 源码或分层断言仍引用迁移前 `dashu-ai/workflow-engine` 模块名
- **THEN** 静态断言失败并登记历史证据冲突，不以别名兼容层悄悄保留旧模块名

### Requirement: WEHA-03 两库独立归属与唯一 SQL 入口

`workflow_execution` 与 `workflow_checkpoint_objects` SHALL 各自独立数据库、所有者、连接、最小权限运行角色与本地事务；`database/{workflow_execution,workflow_checkpoint_objects}/schema.sql` 仅作评审稿只读对齐，不冒充初始化入口、不参与通配执行。MUST NOT 出现跨领域 SQL、跨库外键／JOIN、共享写账号、跨领域事务或通用跨模块权限；域外引用只存稳定引用，由权威接口校验。

#### Scenario: 跨库外键尝试
- **WHEN** 装配试图在 `run_checkpoint` 与 `checkpoint_object` 之间建立外键或跨库 JOIN 查询
- **THEN** 静态断言失败并拒绝执行，两库按稳定 ID 对齐、对象仓角色只追加／只读

#### Scenario: 运行身份执行 DDL
- **WHEN** 应用运行账号尝试执行建表或历史编号迁移脚本
- **THEN** 权限围栏拒绝并登记门禁冲突，迁移由独立身份执行、应用启动不改表结构

### Requirement: WEHA-04 事务、幂等与恢复裁决边界

宿主 SHALL 使用小事务、固定加锁顺序（尝试 → 决定 → 运行），禁止持锁调用网络；幂等键域为租户＋环境＋稳定服务调用方＋操作类型＋原键，规范化摘要绑定路径／目标／输入／版本／纪元条件且不含认证头、追踪上下文或服务器派生的 `run_id`；稳定服务调用方取在线身份权威返回的已验证工作负载标识，租户／环境由组合根配置注入。同键同参返原回执、异参 `409002`、未知按原键查证；Start／Cancel／Resume（含取消 `NOOP`）MUST 经同一命令回执端口登记。恢复决定在租户／环境内一次消费，状态迁移以当前状态／纪元／租约作写入条件，写后确认不从滞后副本读取。

#### Scenario: 加锁顺序倒置
- **WHEN** 写路径先锁运行父行再锁尝试／决定围栏
- **THEN** 事务边界断言失败并拒绝该实现，不引入分布式提交或中央业务账本

#### Scenario: 临时错误被缓存
- **WHEN** 命令提交返回临时 `503` 后同键重放
- **THEN** 按原键查证而非返回缓存的永久拒绝或永久幂等结果，不补发事务外副作用

### Requirement: WEHA-05 候选默认关闭与 GATE_PENDING 台账

`§2.10–2.12` 待签增量、`§2A` W2/W3、`W1-J01` 持久围栏、`§4.8／4.9A–4.9C` 联合评审候选、Graphon 候选内核、`408002/408003`、两张候选围栏表、W3 并行／人工介入／活动运行消费等待决定及未测试的 26 条适用 Case SHALL 全部默认关闭并逐项登记状态／差异／责任域／所需证据为 `GATE_PENDING`；MUST NOT 注册候选路由、生成生产客户端或提级门禁；26 条未测试适用 Case SHALL 逐项编号登记（开发线 `untested-case-01`…`untested-case-26`，不冒用验收清单 Case 编号）并逐项 `t.Run` 断言，不以聚合条目代替逐项登记。

#### Scenario: 候选开关复核
- **WHEN** 对候选清单与代码装配做表驱动 `t.Run` 断言
- **THEN** 每项均默认关闭且无候选路由注册，无条目被提级为已联签或已启用

#### Scenario: 候选内核启用企图
- **WHEN** 装配把 Graphon 候选内核登记为正式部署基线或替换现行 Go 主线
- **THEN** 门禁断言失败并拒绝启用，不因 Dify 依赖或独立试验宣称获准替换

### Requirement: WEHA-06 质量门禁与四级证据分级

新增／修改的手写 Go 代码 SHALL 通过 `gofmt`、行宽 ≤120、函数 ≤80 物理行、简体中文有效注释 ≥30%、具名常量、表驱动 `t.Run`、禁用 `gomonkey` 与 `import` 分组顺序，并提交 `go test ./... -count=1`／`go vet ./...`／`go test -race ./...`／`openspec validate dashu-workflow-engine-dev --strict` 结果；证据 MUST 按模拟／真实组件集成／隔离端到端／正式验收四级标注，`t.Skip` 不算通过，不提级证据。

#### Scenario: 静态检查反例
- **WHEN** 故意注入超长行、过长函数或 `gomonkey` 引用
- **THEN** 静态检查脚本非零退出，基线代码上通过，且反例不改动正式方案或规格正文

#### Scenario: 证据等级误标
- **WHEN** 隔离单元测试或 `openspec validate --strict` 结果被标注为正式验收
- **THEN** 证据分级断言失败并退回开发线等级，不勾选销项、不宣称真实联验

### Requirement: WEHA-07 六类冲突登记与门禁移交

宿主 SHALL 建立归属冲突／方案候选状态／目录口径冲突／协议待联签／门禁冲突／历史证据冲突六类台账，逐条写登记内容、默认阻断、责任域与所需证据；Dify 1.21.0 冻结源码、`kaiwu-workflow-engine` 模块名与旧 `migrations/` 路径、`<库名>.sql` 与 `schema.sql` 四层分工、`dashu-ai-services` 迁移前拓扑引用 MUST 登记而不静默改写。归档不解除不等于启用，增量规格不并入 `openspec/specs/`。

#### Scenario: 冲突台账复核
- **WHEN** 复核方案、API 分册与附件、机器稿、约束规范及 `openspec/specs/` 主规格的 diff
- **THEN** 六类条目可检索且无静默改写，候选与待联签项全部保持默认阻断

#### Scenario: 归档与放行
- **WHEN** 变更材料通过严格校验并进入归档
- **THEN** 只移交门禁、不解除 `GATE_PENDING`，不宣称契约冻结、责任域联签、真实联验或生产放行

### Requirement: WEHA-08 开发线台账与可复验联调入口

宿主 SHALL 提供 `docs/evidence-baseline.md`、`docs/fixture-blockers.md`、`docs/gate-pending.md`、`docs/conflict-register.md` 与静态检查／联调脚本，记录本机 Go 版本、四项门禁命令输出、跳过用例、缺失夹具及阻塞项；联调入口按正式管理接口或业务用例自动注册数据、回读标识、补齐前置、可重入且数据隔离。静态校验、隔离联调与严格校验 MUST NOT 作为责任域联签、真实联验或生产放行证据。

#### Scenario: 联调条件不具备
- **WHEN** 缺真实组件夹具、arm64 原生同条件复测或责任域联签
- **THEN** 阻塞项单列于 `fixture-blockers.md`／`gate-pending.md`，不以跨域直写业务表代替被测流程、不宣称验收完成

#### Scenario: 静态校验被当作放行证明
- **WHEN** 合并材料只含四项静态门禁输出与四件套
- **THEN** 门禁移交判据拒绝提级，注明「移交 ≠ 解除 ≠ 启用」并要求责任域签认方另行给出正式验收证据

