# Spec Delta

## Purpose

规定 `dashu-workflow-definition` 单一组合根、四模块分层与窄端口、两库唯一 SQL 入口、事务幂等与恢复裁决、候选门禁台账、六类冲突登记及四级证据分级，使工程侧交付可复验且不提级为联签、真实联验或生产放行。

## ADDED Requirements

### Requirement: WDHA-01 单一组合根与 production 强制校验

`cmd` SHALL 收敛 `Load()`／`Validate()`／`assemble()` 单一组合根，注入四模块应用端口、两库独立连接与最小角色、认证适配及统一 HTTP 监听；`production` 模式 MUST 强制校验环境、TLS 1.3 双向证书与 CA、可信身份受众、两库 DSN 角色围栏、秘密引用与必需权威，缺项拒绝启动且不回落演示适配器或内存 fixture。

#### Scenario: 缺生产权威或配置
- **WHEN** `production` 模式缺 `deploymentAuthorities`、客户端 CA、DSN 角色围栏或任一必需配置
- **THEN** 带已登记错误码与可安全展示描述拒绝启动，不监听、不连接数据库、不注入静态角色

#### Scenario: 静态配置校验分面
- **WHEN** 以 `--check-config` 运行且配置完整
- **THEN** 只报告静态校验通过并明示「未连接权威、不代表已就绪」，不启动宿主、不注册路由

### Requirement: WDHA-02 四模块归位、窄端口与架构红线

宿主 SHALL 由 `cmd` 只做装配启动，`internal/{transport,application,domain,infrastructure,bootstrap}` 分别承担契约、用例与端口、领域规则、外部适配与宿主运行时；组件目录、空间与定义、校验与封存、发布交接四模块按调用方定义的应用端口直连，跨宿主才用私有 HTTP／可靠消息。

#### Scenario: 反向依赖或跨领域 SQL
- **WHEN** 领域或用例反向依赖传输层、请求处理器直接更新仓储，或新增跨库外键、JOIN、共享写角色与跨领域事务
- **THEN** 架构红线断言失败并拒绝合并，改为窄端口注入与各自本地事务

#### Scenario: 模块名归位
- **WHEN** 检查 `go.mod` 模块名与 Go 导入前缀
- **THEN** 与目录 `dashu-workflow-definition` 一致，仓内不再出现迁移前 `dashu-ai-workflow-definition` 前缀或 `kaiwu-workflow-definition` 残留

### Requirement: WDHA-03 两库唯一 SQL 入口与只读对齐

每个逻辑库 SHALL 以 `database/<库名>/schema.sql` 为唯一仓内基线，即 `database/workflow_definition/schema.sql` 与 `database/workflow_component_catalog/schema.sql`；两库各自独立数据库、连接、角色与事务，候选 `component_seal_block` 默认关闭且不进入基线，不改写两份 SQL、不建 `<库名>.sql` 别名。

#### Scenario: 库目录盘点
- **WHEN** 对 `dashu-workflow-definition/database/` 做命名与归属检查
- **THEN** 每库恰一份 `schema.sql`、无第二套并行入口、无跨库引用，定义库与目录库表集与归档口径一致

#### Scenario: 文档旧入口表述
- **WHEN** 02 §1 的 `<库名>.sql` 统一入口或 `dashu-ai-services` 迁移前拓扑路径与现行口径不一致
- **THEN** 按状态清单统一 SQL 入口四层分工裁决实现并在冲突台账登记差异，不静默改写方案正文、不回退代码目录命名

### Requirement: WDHA-04 事务幂等、租约与恢复裁决

持久命令 SHALL 按租户、环境、可信主体、动作及原键去重，状态、请求摘要、回执与审计意图同事务写入且重放先验权；外部调用在事务外，发布恢复按固定作用域与租约逐轮领取，已尝试或不能证明未尝试时接管 MUST 先查证，未知保留意图并排除旧纪元提交。

#### Scenario: 重启与换令牌
- **WHEN** 进程重启、切换同一代理服务实例或换令牌后重放原键
- **THEN** 键域不变、只返回原回执或正式依赖错误，不重复提交、不生成第二笔在途

#### Scenario: 恢复循环故障
- **WHEN** 某作用域的发布恢复依赖不可用或轮询异常退出
- **THEN** 报告非敏感分类且不影响其他作用域后续轮次，未确认的交接继续由租约和原键恢复，不猜测结果

### Requirement: WDHA-05 带码错误与代码质量门禁

层间 `error` SHALL 沿用仓内具名带码错误分类与 `registeredErrors` 已登记六位码，不另造第二套错误框架或跨独立 Go module 导入其他服务的错误包；新增或修改的手写 Go 代码须满足 04 §5 的 `gofmt`、≤120 列、函数 ≤80 行、简体中文有效注释 ≥30%、具名常量、表驱动 `t.Run` 与禁用 `gomonkey`。

#### Scenario: 静态检查反例
- **WHEN** 故意注入超长行、超长函数、魔幻数字、裸 `error` 跨层上抛或运行时打桩依赖
- **THEN** 静态检查脚本非零退出并指出具体文件，基线代码全部通过

#### Scenario: 合并前门禁命令
- **WHEN** 变更进入合并前
- **THEN** 提供 `go test ./... -count=1`、`go vet ./...`、`go test -race ./...`、`gofmt -l` 与 `openspec validate dashu-workflow-definition-dev --strict` 输出，缺项或失败不得合并

### Requirement: WDHA-06 候选默认关闭与 GATE_PENDING 台账

宿主 SHALL 建立 `GATE_PENDING` 台账并保持候选默认关闭，覆盖 `x-workflow-first-phase-enabled: false` 的在线下架、D1–D6 待决契约、`WDDB-G1/G2`、A10／A11／A12 待登记项、W1 11 项与目标增量 21 项的送审状态差、静态多库组合兼容性证据缺项、`DEF-TEST-01` 未签认生产参数与全部目标联调待验收项。

#### Scenario: 候选注册尝试
- **WHEN** 装配配置试图启用在线下架、异步发布委托恢复或未联签的目标增量分支
- **THEN** 候选保持默认关闭、不注册路由、不生成生产客户端，并登记责任域与所需证据

#### Scenario: 台账提级
- **WHEN** 静态校验、隔离测试或严格校验通过
- **THEN** 台账仍为 `GATE_PENDING`，不勾选销项、不自行编号、不推定冻结值、不宣称已验

### Requirement: WDHA-07 六类冲突登记

宿主 SHALL 建立归属／方案命名与目录／协议／门禁／历史证据／版本状态六类冲突台账，逐条给出登记内容、默认阻断、责任域与所需证据；迁移前 `kaiwu-workflow-definition` 的模块名、`migrations/` 旧路径与旧 DSL 结构差异 MUST 逐项登记，不以改写方案正文消除。

#### Scenario: 迁移前实现与现行契约冲突
- **WHEN** 旧实现的模块边界、DSL 校验或封存／交接口径与正式版契约不一致
- **THEN** 以现行契约为准实现并把差异登记为历史证据冲突，不复用迁移前实现作事实来源

#### Scenario: 责任域取值未签认
- **WHEN** 设计态在线判权、执行读权、迁入依赖判权或发布委托恢复的责任域取值未定
- **THEN** 默认失败关闭并登记所需联签与真实联验证据，不代签、不择一实现

### Requirement: WDHA-08 四级证据、开发线台账与门禁移交

宿主 SHALL 在 `docs/evidence-baseline.md`、`docs/fixture-blockers.md`、`docs/gate-pending.md`、`docs/conflict-register.md` 建立开发线台账，并按「模拟／真实组件集成／隔离端到端／正式验收」四级标注证据；静态校验、隔离联调与严格校验 MUST NOT 作责任域联签、真实联验或生产放行证据。

#### Scenario: 缺真实组件夹具或同条件复测
- **WHEN** 缺外部 DSN／二进制夹具、arm64 原生同条件复测、责任域联签或生产放行证据
- **THEN** 单列为阻塞或 `GATE_PENDING`，不提级证据、不以 `t.Skip` 当作通过、不勾选销项

#### Scenario: 阶段边界与回滚
- **WHEN** 开发线实现与门禁核对完成并准备归档
- **THEN** 组合根改造以改造前提交为回滚点、两库 SQL 以 `schema.sql` 现状为基线不新增别名，归档不解除门禁、6 个增量规格不并入 `openspec/specs/`
