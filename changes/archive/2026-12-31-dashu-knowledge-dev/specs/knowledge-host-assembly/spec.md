# Spec Delta

## ADDED Requirements

### Requirement: KNDH-01 production 装配强制校验

宿主 SHALL 保持唯一私有 `/internal/v1` 监听与 `Load()`／`Validate()`／`assemble()` 单一组合根，并新增 `production` 装配分面：启动强制校验宿主受众、13 项逐操作动作映射、Identity/RAGFlow/权威基址、DSN 最小角色、超时与候选开关，缺项带已登记错误码与可安全展示描述拒绝启动；生产装配 MUST NOT 注入演示身份、固定凭据、示例数据或全量失败关闭桩，且「装配可用」不等于门禁放行。

#### Scenario: 缺必要配置启动
- **WHEN** `production` 模式缺少受众、动作映射、权威基址或 DSN 角色围栏任一项
- **THEN** 拒绝启动并给出六位错误码与描述，不回落试点适配器、不硬编码已签发受众值

#### Scenario: 装配校验通过
- **WHEN** `production` 组合根通过全部启动校验
- **THEN** 只证明可装配，`KN-G1`–`KN-G5`、`KDB-G*`、`P0-14-*`／`REL-11/12` 状态不变，候选开关不自动开启

### Requirement: KNDH-02 13 项目录与候选默认关闭

宿主 SHALL 按主分册 §2 保持 13 项无重复私有路由：两项知识访问迁移操作常开，10 项上下文候选与 `GET /internal/v1/task-materials` 由显式配置开关控制、默认不注册；`task-materials` 不作为知识分片权威，公开 `/api/v2/task-materials` 仍由 BFF 聚合且必需来源失败不得投影为空页，不新增公开路由、模块独立监听或独立网关注册。

#### Scenario: 默认启动
- **WHEN** 未设置上下文候选与交接候选开关而启动宿主
- **THEN** 仅两项迁移操作可达，10 项上下文候选与交接候选不注册，目录静态核对仍为 13 项

#### Scenario: 隔离环境显式开启
- **WHEN** 隔离环境显式开启两个候选开关
- **THEN** 13 项路由无重复且限于 `/internal/v1`，交接分支只返回本域可证事实或 `503003`，不替代 BFF 聚合

### Requirement: KNDH-03 三字段信封、带码错误与公共头

每个响应 SHALL 回传合法 `X-Request-ID`、`Cache-Control: no-store`，有 JSON 正文时 `Content-Type: application/json`；异常返回 MUST 同时带已登记六位错误码与可安全展示描述，层间错误沿用仓内带码错误包而不新造框架，`floor(code/1000)` 等于实际 HTTP 状态、失败 `data` 固定 `null`；401 带 `WWW-Authenticate: Bearer`，方法不允许返回无正文 `405` 并带 `Allow`，追踪头不参与身份、授权或幂等判定。

#### Scenario: 上游错误跨层上抛
- **WHEN** Identity 或 RAGFlow 适配器返回未登记原文错误、超时或凭据过期
- **THEN** 按责任映射为 `401001`／`401002`／`403001`／`503002`／`503003`／`502001`／`504001` 与安全文案，不透传上游原文或密钥、不从文案猜码

#### Scenario: 方法不允许
- **WHEN** 对已登记路径使用不允许的方法
- **THEN** 返回无正文 `405` 且带 `Allow`、`X-Request-ID` 与 `Cache-Control: no-store`，不触发业务写入

### Requirement: KNDH-04 分层边界、限额与空目录收敛

代码 SHALL 保持 `cmd` 装配启动、`application` 用例与窄端口、`domain` 纯规则、`infrastructure`／`*-access` 适配的单向依赖，收敛或清理 `internal/transport` 与 `internal/infrastructure/postgres` 空目录；64 KiB 请求体、10 秒截止与类内/跨类条数上限分开量测，多上限同时命中显式报错、不静默截断必需材料。

#### Scenario: 反向依赖注入
- **WHEN** 新增代码使领域或应用包导入传输、基础设施或数据库驱动
- **THEN** 架构红线静态检查非零退出并指出具体文件，改为经窄端口注入

#### Scenario: 多上限同时命中
- **WHEN** 请求同时触及载荷、时限与类内/跨类条数上限
- **THEN** 分开量测并显式报告已登记错误，不静默截断必需材料或把故障投影为空页

### Requirement: KNDH-05 六类冲突登记与门禁不提级

开发交付 SHALL 建立归属、方案命名与目录、协议、门禁、历史证据、版本状态六类冲突台账，逐条写登记内容、默认阻断、责任域与所需证据；原则上以技术方案文档为准，SQL 入口统一 `database/<库名>/schema.sql`，差异只登记不改写正式正文、不切换仓储、不代签；`KN-G1`–`KN-G5`、`KDB-Q1/Q2/Q4/Q7`、`KDB-G1`–`G5` 与 `P0-14-*`／`P1-14-*`／`REL-11/12` 保持 `GATE_PENDING` 或待签。

#### Scenario: 发现文档与代码不一致
- **WHEN** 方案、分册、附件、清单与代码出现链接、命名、线规或状态差异
- **THEN** 按六类登记冲突与责任域，以文档正文为权威基准，不静默改写、不以实现反推规范、不勾选验收 Case

#### Scenario: 归档或严格校验完成
- **WHEN** 变更归档或 `openspec validate dashu-knowledge-dev --strict` 通过
- **THEN** 台账仍为 `GATE_PENDING`，增量规格不并入 `openspec/specs/` 主规格，静态校验与隔离测试不写成联签、真实联验或生产放行证据

### Requirement: KNDH-06 Go 质量门禁与四级证据分级

新增或修改的手写 Go 代码 SHALL 满足 `gofmt`、每行 ≤120 列、单函数 ≤80 物理行、简体中文有效注释 ≥30%、业务常值具名化、表驱动 `t.Run` 与禁用 `gomonkey`；交付件 MUST 提供 `go test ./... -count=1`／`go vet ./...`／`go test -race ./...`／`openspec validate dashu-knowledge-dev --strict` 输出，并按「模拟／真实组件集成／隔离端到端／正式验收」四级标注证据，缺项或失败不得勾选完成。

#### Scenario: 静态检查反例
- **WHEN** 故意注入超长行、超长函数、魔幻数字或运行时打桩依赖
- **THEN** 质量脚本非零退出且指出具体文件，基线代码全部通过

#### Scenario: 门禁命令缺项
- **WHEN** 合并前缺少任一门禁命令输出或存在未标注的跳过用例
- **THEN** 对应任务保持未勾选，精确登记阻塞与证据等级，不宣称同条件复测或生产放行
