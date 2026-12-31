# Spec Delta

## Purpose

规定身份认证服务宿主装配、分层依赖、模块名与测试夹具、代码质量门禁以及冲突与候选台账的边界，使生产装配可校验、试点开关互不串用且开发线交付不提级验证门禁。

## ADDED Requirements

### Requirement: IDHA-01 单一组合根与 production 强制校验

`cmd/identity-api` SHALL 收敛为单一组合根并分离 `Load()`／`Validate()`／`assemble()`；新增 `production` 模式须在启动强制校验环境、唯一默认个人租户、认证策略、真实权威目录与连接、TLS/CA/客户端证书固定值、秘密引用与各 `IDENTITY_*_POSTGRES_DSN` 角色围栏，缺项拒绝启动且不回落试点或内存 fixture。

#### Scenario: 生产配置缺项
- **WHEN** `production` 模式缺少任一必要证书、秘密引用、权威目录或角色围栏
- **THEN** 带已登记错误码与可安全展示描述拒绝启动，不注入演示身份、静态开发 token 或 pilot 适配器

#### Scenario: 模式可用不等于放行
- **WHEN** `production` 装配通过全部启动校验
- **THEN** 只证明可装配，不放宽候选开关、不签发正式放行证据，`P0-BG / REL-05` 与 `P0-LOCAL` 状态不变

### Requirement: IDHA-02 窄端口分层与依赖方向

身份服务 SHALL 保持 `cmd` 装配启动、`internal/identity` 只承载 HTTP/领域契约与窄端口、`internal/pgstore` 与 `internal/provider/*` 单向作适配层、事务由应用用例划边界；MUST NOT 把数据库连接传入领域、让请求处理器直接更新账本、跨域共享内部包反向依赖或让核心规则依赖传输框架。

#### Scenario: 反向依赖注入
- **WHEN** 新增代码使 `internal/identity` 导入 `internal/pgstore` 或把 `*pgxpool.Pool` 传入领域规则
- **THEN** 架构红线测试失败并拒绝合并，改为通过窄端口注入

#### Scenario: 未装配处理器
- **WHEN** `Options.Operations` 未安装某内部操作的完整适配器与授权链
- **THEN** 该操作返回 `503/503002` 且不注册可用路由，浏览器路由返回裸 `503`，不伪造成功

### Requirement: IDHA-03 模块名归位与测试夹具可运行

身份服务 SHALL 把 `go.mod` 模块名统一为 `dashu-identity` 并同步全部 Go 导入前缀与测试硬编码断言；被删除 `schema/` 造成的 `../../schema/...` 与 `candidate/*.sql` 夹具引用以及不存在的 `./internal/task-coordinator` 依赖 MUST 被替换为仓内可复验夹具或精确登记为阻塞，不得假装测试已通过。

#### Scenario: 旧导入前缀残留
- **WHEN** 变更后仍存在 `identity-api/internal/...` 导入前缀
- **THEN** 静态检查断言失败且 `go test ./... -count=1` 无法编译通过，要求同步归位

#### Scenario: 缺外部夹具
- **WHEN** 集成测试缺少 `IDENTITY_TEST_POSTGRES_DSN`／`IDENTITY_TEST_BINARY` 等条件
- **THEN** 精确跳过并登记阻塞与证据等级，不以跳过当作通过、不按 `go1.24.0` 以外工具链结果冒充同条件复测

### Requirement: IDHA-04 代码质量与错误语义门禁

新增或修改的手写 Go 代码 SHALL 满足 04 §5 的 `gofmt`、≤120 列、函数 ≤80 行、简体中文有效注释 ≥30%、具名常量、表驱动 `t.Run`（主路径/失败/边界）与禁用 `gomonkey`；异常返回 MUST 同时带已登记六位错误码与可安全展示描述，层间 `error` 按 [IDCA-08](<../identity-contract-api/spec.md>) 使用 `internal/platform/specconst` 带码错误类型，禁止裸上抛或纯文本 `http.Error`。

#### Scenario: 静态检查反例
- **WHEN** 故意注入超长行、超长函数、魔幻数字或运行时打桩依赖
- **THEN** 静态检查脚本非零退出且指出具体文件，基线代码全部通过

#### Scenario: 门禁命令
- **WHEN** 变更进入合并前
- **THEN** 提供 `go test ./... -count=1`、`go vet ./...`、`go test -race ./...` 与 `openspec validate dashu-identity-dev --strict` 输出，缺项或失败不得合并

### Requirement: IDHA-05 候选默认关闭与 GATE_PENDING 台账

身份服务 SHALL 把 Web §1A 十项、`tenant_kind`、多目录归并/别名映射、`P0_BG_TARGET_V1`、`worker-claim-admissions`、W1 受众迁移、目录候选与 `409003` 登记为候选默认关闭、不挂载、不注册、不生成生产客户端；`ID-G1`–`ID-G5`、`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05`、`Q1`–`Q8` 与 `P0-BG / REL-05`／`P0-LOCAL` 保持 `GATE_PENDING` 或待签。

#### Scenario: 候选开关配置
- **WHEN** 配置试图启用任一未冻结候选入口或把 `GATE_PENDING` 写成已签认
- **THEN** 开关被忽略且断言测试通过，台账不提级、不生成候选路由或放行证据

#### Scenario: 归档与放行
- **WHEN** 本变更完成静态校验与隔离测试并被要求归档
- **THEN** 归档不解除门禁、增量规格不并入 `openspec/specs/`，不宣称责任域联签、真实联验或生产放行

### Requirement: IDHA-06 六类冲突以技术方案文档为准

身份服务 SHALL 建立归属／方案命名与目录／协议／门禁／历史证据／版本状态六类冲突台账，逐条给出登记内容、默认阻断、责任域与所需证据；遇到方案/分册/清单/代码差异时以 `dashu-document` 正式技术方案、API 分册与约束规范正文为权威基准，MUST NOT 以实现反推规范或静默改写文档正文。

#### Scenario: 代码与方案冲突
- **WHEN** 试点 `409001`、单字段来源回执或历史表名与正式分册目标线规/库表归属不一致
- **THEN** 按文档目标线规实现并登记差异与责任域，不改分册正文、不用代码现状宣称规范已改

#### Scenario: 状态双源
- **WHEN** 技术方案措辞、API 分册接口级审核状态与评审状态清单状态不一致
- **THEN** 台账按清单单一状态源与分册逐接口状态表并列登记，不以「设计评审通过」写成「已启用／已冻结／已放行」

### Requirement: IDHA-07 证据分级与门禁移交

身份服务 SHALL 按 04 §3.1 把联调证据分为模拟、真实组件集成、隔离端到端与正式环境验收四级并写明自动数据注册、前置流程补齐、实际业务调用、断言、复测与收尾；静态校验、隔离测试与 `openspec validate --strict` MUST NOT 作为联签、真实联验或生产放行证据，缺条件精确登记阻塞。

#### Scenario: 门禁首份交付物
- **WHEN** 五组送审签认单或 `P0-BG / REL-05` 需要签认结论
- **THEN** 开发线只登记状态/差异/责任域，首份交付物由责任域签认方给出，不代签

#### Scenario: 证据等级误标
- **WHEN** 报告把内存 fake 或夹具测试写成真实组件集成或正式验收
- **THEN** 校验判定证据等级不符并要求更正，不据此放宽候选开关或验收结论

### Requirement: IDHA-08 SQL 入口唯一命名

身份服务 SHALL 把每个逻辑库的仓内 SQL 基线统一命名为 `database/<库名>/schema.sql`，不得为同一库再建立 `<库名>.sql` 别名或并行入口；迁移检查点文件不属于空库基线，与 02 §1 及归档设计的命名口径差异 MUST 只登记而不改写文档正文。

#### Scenario: 库目录盘点
- **WHEN** 对 `dashu-identity/database/` 下各逻辑库目录做命名检查
- **THEN** 每个目录恰有一份 `schema.sql` 作为基线，无 `identity_auth.sql` 或其他 `<库名>.sql` 入口

#### Scenario: 文档口径不一致
- **WHEN** 02 §1 或归档 `identity-db` 设计仍写 `<库名>.sql`／`identity_auth.sql` 为统一入口
- **THEN** 按已裁决的 `schema.sql` 实现并登记差异与责任域，不改文档正文、不以文档表述回退代码目录命名
