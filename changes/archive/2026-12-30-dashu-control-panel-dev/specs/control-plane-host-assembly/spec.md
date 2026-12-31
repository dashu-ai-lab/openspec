# Spec Delta

## Purpose

规定控制面单一组合根、启动配置、逐操作装配、存量整改与质量门禁的可观察约束，使生产与试点装配严格隔离、目录与分层可静态复验，且候选开关、六类冲突登记与门禁移交不因代码交付被提级。

## ADDED Requirements

### Requirement: CPH-01 单一组合根与分层归位

宿主 SHALL 以 `cmd/control-plane-api` 为唯一组合根并只承载单一监听，配置读取 `Load()`、静态校验 `Validate()` 与 `assemble()` 分离；依赖方向为 `transport → application → domain`，`infrastructure` 实现应用窄端口并在启动注入。领域代码 MUST NOT 依赖 HTTP 框架、数据库驱动、配置中心或第三方 SDK；模块名与目录名统一为 `dashu-control-panel`，`go.mod` 保持零外部依赖。

#### Scenario: 分层依赖与组合根静态断言
- **WHEN** 运行架构红线测试与 `go list -deps` 检查新增／修改后的代码
- **THEN** 仅允许 `domain`/`application`/`transport`/`infrastructure` 的依赖矩阵，无第二组合根或监听、无非标准库依赖、无 `database/sql`／`/persistence/`／`/migrations`

#### Scenario: 领域包直接处理 HTTP 或装配
- **WHEN** `internal/domain` 或 `internal/application` 中出现 `net/http` 路由注册、配置读取或依赖装配代码
- **THEN** 判为分层违反并拒绝合入，能力归位到 `transport` 或 `cmd` 后重新校验

### Requirement: CPH-02 production 启动配置强制校验（用户裁决 2026-12-30）

`CONTROL_MODE` SHALL 支持 `local-demo`／`local-target`／`identity-pilot`／`task-bff-pilot` 与新增 `production`，未知模式一律拒绝且不回落 demo。`production` 启动 MUST 校验真实 Identity 与领域依赖基址、独立受众、TLS 1.3 与 CA／客户端证书、环境与秘密引用、逐动作白名单；缺项即拒绝启动，不注入内存 fixture、静态开发 token 或 pilot 适配器。模式可用不等于放行，真实链路验收与上线门禁仍待签认。

#### Scenario: 完整生产配置启动检查
- **WHEN** 以完整 `production` 配置执行 `--check-config` 与 `--check-assembly`
- **THEN** 两项只校验不监听、复用同一安全装配并成功返回，缺受众／证书／依赖基址的任一组合均拒绝启动

#### Scenario: 生产配置缺项或试图回落
- **WHEN** 生产配置缺独立受众或客户端证书，或实现试图在生产模式注入 `demo.NewPanel`／`targetdemo.New` 与静态 token
- **THEN** 装配被拒绝且不回落到 `local-demo`，错误登记为 `500002` 类托管配置问题，不宣称生产放行

### Requirement: CPH-03 试点模式与候选开关隔离

四种本地／试点模式 SHALL 保持显式 opt-in、默认关闭与按 pilot 隔离的证书／凭据；`CONTROL_RESOURCE_READ_PILOT`／`CONTROL_WORKFLOW_DRAFT_PILOT`／`CONTROL_USAGE_REPORT_PILOT` 及 24 项交接评审、D1–D5、Web 管理准入、W3/W2 与申请办理精简候选均为显式开关控制且默认 `false`。候选未开启时路由 MUST NOT 注册，按 `404001` 拒绝，正式 103/121 目录不变。

#### Scenario: 默认启动的路由清点
- **WHEN** 以默认配置启动并清点已注册路由与开关
- **THEN** 仅正式目录与所选试点装配可达，候选路径返回 `404001`，`production` 装配不含任何 fixture 或 pilot 适配器

#### Scenario: 程序化配置绕过开关
- **WHEN** 直接构造 `Config` 试图在 `local-target` 或 `production` 下启用 pilot／候选能力
- **THEN** 装配层二次校验拒绝该组合，架构测试覆盖该绕过路径，不签发权限、不注册候选路由

### Requirement: CPH-04 逐操作装配与生成产物一致

宿主 SHALL 由同源模型生成 `contract_gen.json`／`ports_gen.go`／`examples_gen.json` 等运行时元数据，按 121 项 `(method, path, operationId)` 装配路由、`x-permission-action`、`x-authority` 与 `x-implementation-status`；窄端口经构造函数／`Mount*` 显式叠加，不重复注册路由。`generate_target_runtime.py --check` 与契约测试 MUST 能复验目录、示例与错误集合一致。

#### Scenario: 生成元数据与运行时目录比对
- **WHEN** 执行 `generate_target_runtime.py --check` 并比对运行时路由表
- **THEN** 121 项操作、方法、路径、分组、权限动作与错误集合一致且 0 次契约文件改写，手写漂移被精确登记

#### Scenario: 同一操作被重复装配
- **WHEN** 两个 `Mount*` 叠加重复注册同一 `(method, path)`，或候选路由与正式目录冲突
- **THEN** 装配校验拒绝并指出冲突操作，不产生后注册覆盖先注册的隐式行为

### Requirement: CPH-05 精简代码与 Go 质量门禁

新增或修改的手写 Go 代码 SHALL 满足 `gofmt`、单行 ≤120 列（Tab 按 8 列）、单函数／方法 ≤80 物理行、简体中文有效注释行 ≥非空行 30%、业务魔幻数字具名常量、表驱动 `t.Run` 覆盖主路径／失败／边界、禁用 `gomonkey` 及同类运行时打桩；`go test ./... -count=1`、`go vet ./...`、`go test -race ./... -count=1` 与静态检查脚本 MUST 通过。

#### Scenario: 静态检查脚本运行
- **WHEN** 对本变更新增／修改的 Go 代码运行静态检查脚本与三组 Go 命令
- **THEN** 输出可复验统计且行宽／函数长度／注释比例／具名常量／分层断言 0 违规，四项检查全通过

#### Scenario: 以运行时打桩补足测试
- **WHEN** 单测使用 `gomonkey` 或同类运行时打桩替代构造函数／接口注入的 Fake
- **THEN** 静态门禁拒绝该测试实现，改为窄端口注入后重跑权限、幂等、状态流转与拒绝后副作用断言

### Requirement: CPH-06 存量整改与架构红线同步（用户裁决 2026-12-30）

装配文件与架构红线测试 SHALL 从 `internal/bootstrap` 归入 `cmd/control-plane-api`，`go.mod` 模块名改为 `dashu-control-panel` 并同步 53 个 Go 文件导入前缀与 `architecture_test.go` 的硬编码断言；`/api/v1` 到 `/api/v2` 的自动双轨映射 MUST 删除且不保留别名，空的 `persistence/postgres` 历史空壳不复活。整改只改变装配位置、标识与兼容路由，不改变正式 `/api/v2` 行为。

#### Scenario: 模块名与导入前缀核对
- **WHEN** 静态检索 `go.mod`、Go 导入与架构测试中的模块前缀
- **THEN** 均为 `dashu-control-panel`，旧 `control-plane-api/` 前缀命中 0 次，架构红线断言随新前缀仍可执行

#### Scenario: v1 双轨与空壳目录核对
- **WHEN** 检索路由注册代码与 `internal/infrastructure/persistence/postgres`
- **THEN** `add()` 的 `/api/v1` 自动映射命中 0 次、空壳目录不产生新文件或数据库依赖，正式目录仅 `/api/v2`

### Requirement: CPH-07 六类冲突登记与门禁移交

宿主 SHALL 按六类口径登记归属、方案命名与目录、协议、门禁、历史证据与版本状态冲突，并逐条给出承接位置、默认阻断行为、责任域与所需证据；`CPDB-G1`–`G5`、Q1–Q6、J1–J4、D1–D5、幂等保留期与预览／游标／预算 `proposed` 值、`M0`–`M3` 与 `P0-BG`／`P0-LOCAL`／`P1-MCP` 放行顺序保持 `GATE_PENDING`。`openspec validate dashu-control-panel-dev --strict` 通过只证明材料自洽。

#### Scenario: 冲突与门禁台账复核
- **WHEN** 汇总六类冲突表与门禁台账并核对归档裁决
- **THEN** 每条含承接位置、默认阻断、责任域与证据类型，无条目被提级或勾选，且不以代码现状裁定正式文档差异

#### Scenario: 严格校验被当作放行
- **WHEN** 有人以 `openspec validate --strict`、契约静态检查或隔离测试结果宣称联签、真实联验或生产放行
- **THEN** 该结论被拒绝并登记为门禁冲突，仍需责任域签认、真实链路验收矩阵与上线门禁证据

### Requirement: CPH-08 可重复联调入口与证据分级

按[04 §3.1](<../../../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) 的联调入口 SHALL 自动准备隔离环境、用正式管理接口／业务用例注册数据、补齐前置流程、执行同一真实对象的调用与撤权复测、可重入且数据隔离、收尾并留存证据；报告标明模拟组件、隔离端到端与正式验收的证据等级，MUST NOT 跨域直写业务表、用 Mock 结果补齐缺口或伪造成功。

#### Scenario: 隔离环境可重入复验
- **WHEN** 同一隔离入口连续执行两次完整链路并做撤权复测
- **THEN** 数据注册、前置流程、请求号／调用号／断言与收尾记录完整且无残留冲突，失败仍尝试清理并精确登记阻塞

#### Scenario: 权威条件未具备
- **WHEN** 缺外部授权、真实领域依赖、获批测试额度或权威环境却请求 C 级真实联调证据
- **THEN** 精确登记阻塞条件且不勾选适用 Case，只保留 A／B 级证据，不提级 `GATE_PENDING`、不宣告真实联验通过
