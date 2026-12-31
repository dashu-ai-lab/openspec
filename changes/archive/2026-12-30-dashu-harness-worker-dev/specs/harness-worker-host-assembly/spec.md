# Spec Delta

## Purpose

规定启动组合根与窄端口装配、零业务库 journal 边界、模块与分层归位、代码与联调质量门禁以及六类冲突和 `GATE_PENDING` 的移交口径，保证实现精简、层次清晰、不耦合且不越权提级。

## ADDED Requirements

### Requirement: HWHA-01 单一组合根与窄端口装配（用户裁决 2026-12-30）

启动装配 SHALL 集中在 `cmd/harness-worker` 单一组合根，按 `Load()`／`Validate()`／`assemble()` 分离并注入窄端口；`internal/worker` 按「岗位/任务入口、可取消运行循环、接口适配、证据与回执分开」分层，基础设施实现应用窄端口，生产启动校验必要配置且演示/模拟适配器 MUST NOT 进生产装配，默认二进制不得在无注入时静默回落演示模式。

#### Scenario: 缺必要配置启动
- **WHEN** 生产装配缺少 CA／证书／私钥／令牌／journal 路径或 profile 与 driver 不一致
- **THEN** 进程拒绝启动并给出已登记错误码与可安全展示描述，不注入内存 fixture 或静态开发 token

#### Scenario: 装配完成
- **WHEN** 配置校验通过且 `PlanMaterializer` 与独立读凭据来源已注入
- **THEN** 组合根创建可取消运行循环与窄端口实现，不把数据库连接传入领域层

### Requirement: HWHA-02 零业务库独占 journal 与恢复记录边界

Worker SHALL 无业务数据库、无业务数据表，仅以每实例独占 flock 与 `state.json` 原子写（临时文件 `fsync` + rename + 目录 sync）保存一次 journal；journal 只记必要关联、原领取、实例、外部意图/调用关联与待核对引用，MUST NOT 成为任务、账本或成果权威，MUST NOT 存令牌、供应方原始响应、可执行代码、渲染后指令或完整提示词。

#### Scenario: 崩溃恢复
- **WHEN** 进程在 `EXECUTION_UNCERTAIN` 前写盘后崩溃并重启
- **THEN** 按独占锁读回原调用键与执行引用，不重复启动运行时、不自动重试业务

#### Scenario: 越权写入请求
- **WHEN** 代码试图把任务终态、账本事实或成果内容写入 journal
- **THEN** 该写入被拒绝且架构断言失败，journal 仍只保留恢复必要关联

### Requirement: HWHA-03 模块名归位与分层依赖

`go.mod` 模块名 SHALL 与目录名一致为 `dashu-harness-worker` 并同步全部导入前缀与测试断言；依赖方向 MUST 为传输→应用→领域、基础设施实现窄端口，长任务可对账、重试尊重幂等与租约、回执关联任务/请求/版本/归因，禁止直接替用户授权。

#### Scenario: 模块名一致性检查
- **WHEN** 运行静态检查与 `go test ./... -count=1`
- **THEN** 所有导入前缀与断言均为 `dashu-harness-worker`，无遗留 `harness-worker` 前缀

#### Scenario: 分层反向依赖
- **WHEN** 领域层出现传输层或基础设施的具体类型引用
- **THEN** 架构红线测试失败，装配不通过，不以编译通过替代分层约束

### Requirement: HWHA-04 Go 与 Node 质量门禁

新增或修改的手写 Go 代码 SHALL 满足 `gofmt`、单行 ≤120 列、单函数 ≤80 物理行、简体中文有效注释 ≥30%、业务魔幻数字具名常量、表驱动 `t.Run` 覆盖主路径/失败/边界并断言拒绝后的状态与副作用、禁用 `gomonkey` 及同类运行时打桩；每改动模块 MUST 跑 `go test ./...`、`go vet ./...`，涉并发/共享状态/重放加 `-race`，Node 侧跑 `node --test bridge.test.mjs sdk-probe.test.mjs`。

#### Scenario: 常规质量检查
- **WHEN** 提交新增或修改后的 Go 与 Node 代码
- **THEN** `GOTOOLCHAIN=local go test ./... -count=1`、`go vet ./...`、`go test -race ./...` 与 Node 测试全部通过，且静态检查报告行宽/函数长度/注释比例达标

#### Scenario: 工具链同条件复测缺失
- **WHEN** `GOTOOLCHAIN=go1.24.0` 同条件复测因环境未取得
- **THEN** 该阻塞被精确登记，不以本机其他版本结果冒充同条件复测，也不手写替代校验结论

### Requirement: HWHA-05 自动化联调与证据分级（04 §3.1）

联调入口 SHALL 自动准备隔离环境、按依赖顺序初始化并用所属服务正式管理接口注册与回读数据，补齐前置流程并等待真实回执，覆盖正常/无权/撤权/过期/重复/失败边界；DeepSeek 真实模型联调 MUST 从已配置密钥来源加载、走 Higress 受治理路径，以实际模型响应、调用关联 ID、可信计量与结算回执为证据，密钥明文不得进入文档/代码/日志/测试报告。

#### Scenario: 隔离联调
- **WHEN** 在隔离环境以正式业务用例准备数据并运行统一入口
- **THEN** 报告标明「模拟／真实组件集成／隔离端到端／正式验收」等级并给出原条件复测结果

#### Scenario: 环境不满足真实联调
- **WHEN** 无法取得受治理网关、授信额度或必需夹具环境变量
- **THEN** 精确记录阻塞项并推进其他任务，不以 Mock 端到端结果声称验收通过或放行

### Requirement: HWHA-06 六类冲突登记与不以实现反推规范

Worker SHALL 把归属冲突、方案命名与目录冲突、协议冲突、门禁冲突、历史证据冲突、版本状态冲突六类按「登记内容／默认阻断／责任域／所需证据」登记；发现冲突 MUST 先确认，MUST NOT 以实现反推规范，MUST NOT 静默改写正式方案、API 分册、Schema、OpenAPI 评审稿或 `openspec/specs/` 主规格正文。

#### Scenario: 文档目录引用漂移
- **WHEN** 正式文档内链接指向 `03-接口与协议`／`01-现行技术方案`／`05-部署与使用手册` 等不存在的目录
- **THEN** 只在冲突台账登记差异与责任域，不改文档正文、不以本地路径改写冒充台账「悬空链接 0」结论

#### Scenario: 代码现状与方案冲突
- **WHEN** 现有 `/readyz` 监听、随机 hex 幂等键或 10 秒停止窗口与正式设计口径不一致
- **THEN** 登记冲突与默认阻断行为并交责任域确认，不把代码现状认定为规范已变更

### Requirement: HWHA-07 候选默认关闭与门禁不提级（用户裁决 2026-12-30）

`REL-05`、P1-MCP／材料与工具选集、`ERR-01`／`IDEM-02`／`REV-03`／`SSE-04`／`AUD-05`、`BG-J01`–`BG-J05`／`D1`–`D18`／`BG-S01`–`BG-S31` 与 `P0-BG → P0-LOCAL → P1-MCP` 放行顺序 SHALL 一律仅登记为 `GATE_PENDING` 且默认关闭；静态校验、隔离测试与 `openspec validate dashu-harness-worker-dev --strict` 只证明材料满足工具校验，不得替代联签、真实联验或生产放行，归档不等于解除门禁。

#### Scenario: 候选开关配置
- **WHEN** 配置显式要求启用某个未冻结候选入口
- **THEN** 保持默认关闭、不注册候选路由、记录状态与差异，不改 `GATE_PENDING`

#### Scenario: 变更归档
- **WHEN** 本变更完成实施并进入归档流程
- **THEN** 门禁台账仍为 `GATE_PENDING`，增量规格不并入 `openspec/specs/`，不宣称上线放行
