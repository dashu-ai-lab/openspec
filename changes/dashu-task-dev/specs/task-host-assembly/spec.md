# Spec Delta

## Purpose

规定任务中心宿主装配、分层依赖、两库唯一 SQL 入口、代码质量门禁、六类冲突与 `GATE_PENDING` 台账、四级证据分级及可复验入口边界，使工程侧交付可校验且不提级为联签、真实联验或生产放行。

## ADDED Requirements

### Requirement: TKHA-01 单一组合根与 production 强制校验

`cmd` SHALL 收敛 `Load()`／`Validate()`／`assemble()` 单一组合根，注入模块应用端口、独立数据库连接与最小角色、认证适配及统一 HTTP 监听；新增 `production` 模式须在启动强制校验环境、TLS/CA 与客户端证书、可信身份受众、两库 DSN 角色围栏、秘密引用与必需权威地址，缺项拒绝启动且不回落试点、内存 fixture 或静态角色。

#### Scenario: 生产配置缺项
- **WHEN** `production` 模式缺少任一必要证书、权威地址、秘密引用或角色围栏
- **THEN** 带已登记错误码与可安全展示描述拒绝启动，不注入演示身份、不删除演示模式校验后放行

#### Scenario: 装配通过被当作放行
- **WHEN** `production` 装配通过全部启动校验
- **THEN** 只证明可装配，不放宽候选开关、不签发正式放行证据，`REL-05` 与 `P0-BG` 状态不变

### Requirement: TKHA-02 分层、窄端口与架构红线

宿主 SHALL 保持 `cmd` 只做装配启动、`internal/task-coordinator` 承载 HTTP／领域契约与窄端口、`internal/task-authorization` 只读判定、`internal/task-private` 做边界适配、`scheduler` 独立领域与仓储；事务由应用用例划边界，MUST NOT 把连接池传入纯领域规则、让请求处理器直接更新账本或产生反向依赖。

#### Scenario: 反向依赖注入
- **WHEN** 新增代码使授权模块依赖协调器仓储，或把 `*sql.DB` 传入纯判定规则
- **THEN** 架构红线测试失败并拒绝合并，改为通过窄端口注入

#### Scenario: 未装配操作
- **WHEN** 某内部操作缺少完整适配器与授权链，或依赖端口未装配
- **THEN** 返回带已登记错误码与错误描述的依赖错误且不注册可用路由，不伪造成功、不回落本地 Mock

### Requirement: TKHA-03 两库唯一 SQL 入口与命名差异登记

每个逻辑库 SHALL 以 `database/<库名>/schema.sql` 为唯一仓内基线入口，即 `database/task_runtime/schema.sql` 与 `database/task_material/schema.sql`；两库各自独立连接、最小角色与本地事务，MUST NOT 跨库外键、JOIN、共享写账号或分布式事务；方案 §3.1 的 `dashu-ai-services/database/<工程>/<逻辑库>/<库名>.sql` 属迁移前拓扑，按状态清单四层分工用户裁决已定案，只登记差异、不改正文、不建别名。

#### Scenario: 库目录盘点
- **WHEN** 对 `dashu-task/database/` 下各逻辑库目录做命名检查
- **THEN** 每库恰有一份 `schema.sql` 作为基线，无 `<库名>.sql` 或第二套并行入口，材料库 `access_facts` 不含任务 ID

#### Scenario: 历史拓扑口径不一致
- **WHEN** 主方案 §3.1、02 规范 §1 或归档设计仍写统一根 `<库名>.sql` 与 `check_layout.py` 入口
- **THEN** 按已裁决的 `schema.sql` 实现并在冲突台账登记差异与责任域，不静默改写方案正文、不以文档表述回退代码目录命名

### Requirement: TKHA-04 带码错误与代码质量门禁

层间错误 SHALL 沿用仓内 `internal/task-coordinator` 的 `Fault int` 具名带码错误类型与已登记六位码，异常返回须同时带错误码与错误描述，不另造第二套错误框架、不跨独立 Go module 导入其他服务的 `specconst`；新增或修改的手写 Go 代码须满足 04 §5 的 `gofmt`、≤120 列、函数 ≤80 行、简体中文有效注释 ≥30%、具名常量、表驱动 `t.Run` 与禁用 `gomonkey`。

#### Scenario: 静态检查反例
- **WHEN** 故意注入超长行、超长函数、魔幻数字、裸 `error` 上抛或运行时打桩依赖
- **THEN** 静态检查脚本非零退出且指出具体文件，基线代码全部通过

#### Scenario: 门禁命令
- **WHEN** 变更进入合并前
- **THEN** 提供 `go test ./... -count=1`、`go vet ./...`、`go test -race ./...`、`gofmt -l` 与 `openspec validate dashu-task-dev --strict` 输出，缺项或失败不得合并

### Requirement: TKHA-05 六类冲突与 11 组 GATE_PENDING 台账

宿主 SHALL 建立归属／方案命名与目录／协议／门禁／历史证据／版本状态六类冲突台账，逐条给出登记内容、默认阻断、责任域与所需证据；11 组门禁（A08-R、计划权限 8 项、A0 全域覆盖、C02 原窗口、A14 契约冻结、材料来源投影、额度预检、A14 权限 1 项、计量交接 11 项、Worker 目标档、工作流权限 5 项）MUST 保持 `GATE_PENDING`。

#### Scenario: 差异被静默消除
- **WHEN** 机器稿与主分册字段、路径或 7 份仓内机器稿＋控制面交接稿 8 个坐标的数量口径出现差异，或 C01–C03／A10／W1／W3 待联签项与代码不一致
- **THEN** 按正式方案、API 主分册与约束规范正文为权威基准逐项登记，不以实现反推规范、不改写正式文档或 `openspec/specs/` 主规格

#### Scenario: 门禁条目被提级
- **WHEN** 静态校验、隔离测试或目录通过被要求写成某组门禁已解除
- **THEN** 台账状态不变并给出所需联签与真实联验证据，移交不等于解除、不等于启用

### Requirement: TKHA-06 候选默认关闭与归档边界

25 项权限动作、`A01`–`A14`、`P0_BG_TARGET_V1` 五项、EVENT 与 `startIndexRun` 延期项、研发主线私有候选及 `TC-01`–`TC-07` 增量规格 SHALL 保持未登记、不挂载、不并入 `openspec/specs/`；归档 MUST NOT 解除门禁、勾选未测验收 Case 或宣称责任域联签、真实联验与生产放行。

#### Scenario: 候选开关配置
- **WHEN** 配置试图启用任一未冻结候选入口或把 `GATE_PENDING` 写成已签认
- **THEN** 开关被忽略且断言测试通过，不生成候选路由、生产客户端或放行证据

#### Scenario: 归档被要求销项
- **WHEN** 本变更完成静态校验与隔离测试并被要求归档
- **THEN** 归档只办制品移交，6 个增量规格按既定口径处理，未交付内容显式登记、不以归档掩盖

### Requirement: TKHA-07 四级证据分级与门禁移交

开发线证据 SHALL 按「模拟／真实组件集成／隔离端到端／正式验收」四级标注，并写明自动数据注册、前置流程补齐、实际业务调用、断言、复测与收尾；静态校验、隔离测试与 `openspec validate --strict` MUST NOT 作为联签、真实联验或生产放行证据，缺条件精确登记阻塞。

#### Scenario: 证据等级误标
- **WHEN** 报告把内存 fake、夹具测试或目录静态检查写成真实组件集成或正式验收
- **THEN** 判定证据等级不符并要求更正，不据此放宽候选开关或验收结论

#### Scenario: 门禁首份交付物
- **WHEN** 11 组门禁、`BG-M04` 或 `REL-05` 需要签认结论
- **THEN** 开发线只登记状态／差异／责任域，首份交付物由责任域签认方给出，不代签、不提级

### Requirement: TKHA-08 开发线台账与可复验入口

宿主 SHALL 建立 `docs/evidence-baseline.md`、`docs/fixture-blockers.md`、`docs/gate-pending.md`、`docs/conflict-register.md` 四件套，登记 `go 1.24.0` 冻结工具链、测试输出与跳过用例；工具环境路径常量 MUST 按现行工作区布局修复并复跑，契约登记值与机器稿正文不变；真实缺夹具与工具链阻塞精确登记，不以手工目录或口头确认代替校验。

#### Scenario: 契约静态检查入口归位
- **WHEN** `check_task_api.py` 的 `CONTROL`／`DOCS` 等路径常量被改指现行工作区布局后复跑
- **THEN** 以脚本真实输出登记 74/74 目录对应、0 静态差异与 11 组 `GATE_PENDING` 独立打印，按四级证据分级标为目录自洽，不解除门禁、不登记权限动作、不改写契约登记值或机器稿正文

#### Scenario: 缺外部夹具或工具链不一致
- **WHEN** 集成测试缺 `TASK_TEST_POSTGRES_DSN`／`TASK_TEST_DATABASE_DIR`，或本机工具链与 `go 1.24.0` 不一致
- **THEN** 精确跳过并登记阻塞与证据等级，不以 `t.Skip` 当作通过、不以其他版本结果冒充同条件复测
