# knowledge-host-assembly Specification

## Purpose

规定 `dashu-knowledge` 单一宿主装配、13 项目录与候选开关、直接外部 HTTP 适配器、公共请求可排查性和 Go 工程质量门禁。

## Requirements

### Requirement: KNH-01 单一宿主监听与目录分档

宿主 SHALL 仅暴露一个私有 HTTP 监听（`/internal/v1`），按 [API 主分册 §2](<../../../../../dashu-document/03-接口协议/02-服务 API 分册/大树企业知识服务 API 接口详细设计-正式版-V1.0.md>) 实现 13 项方法/路径且无重复路由；两项知识访问迁移操作为设计基线，10 项上下文候选与 `GET /internal/v1/task-materials` 交接候选在代码层完整实现并受显式配置开关控制，默认不注册。宿主 MUST NOT 新增公开 `/api/v2` 路由、模块独立监听、环回地址或独立网关注册。

#### Scenario: 未联签环境的候选路由
- **WHEN** 宿主以默认配置启动且未开启候选开关
- **THEN** 仅两项知识访问迁移操作可达，候选路径返回 404 或不注册，不暴露半成品能力

#### Scenario: 显式开启候选的隔离环境
- **WHEN** 隔离测试环境显式开启上下文与交接候选开关
- **THEN** 13 项目录全部可达且无重复 `(method, path)`，调用方身份与动作仍逐项校验

### Requirement: KNH-02 Identity 与 RAGFlow 直接 HTTP 适配器

宿主 SHALL 直接通过 HTTP 适配器调用 Identity 校验证书受众、服务身份、环境、精确动作及适用 `X-Task-Delegation` 委托，并调用 RAGFlow `/api/v1/retrieval` 执行受限数据集检索，映射为可信范围、原生候选窗口与排序；租户、环境与主体 MUST 来自认证结果，不接受正文或自报头扩权。适配器 MUST 将上游故障按责任映射为 `401001`/`401002`/`403001`/`503002`/`503003`/`502001`/`504001`，401 带 `WWW-Authenticate: Bearer`，不透传上游原文或密钥。

#### Scenario: 受托服务凭据缺少适用委托
- **WHEN** 代员工或任务访问且无有效签名委托或等效可信身份绑定
- **THEN** 返回 `403001` 或 `401001`，不进入检索路径，BFF 不转发桌面令牌

#### Scenario: RAGFlow 返回不符合契约的响应
- **WHEN** 上游检索响应结构或字段不符合锁定版本契约
- **THEN** 映射为 `502001`、`data:null`，不外传上游原文，不降级为空结果

### Requirement: KNH-03 公共请求号、追踪与错误头

每个响应 SHALL 回传合法 `X-Request-ID`（1–128，`[A-Za-z0-9_.:-]+`）与 `Cache-Control: no-store`，有 JSON 正文时 `Content-Type: application/json`；`traceparent`/`tracestate` 按 W3C 信任边界接续或重建，不用于身份、授权或幂等判定。方法不允许返回无正文 `405` 并带 `Allow`、`X-Request-ID`、`Cache-Control: no-store`；`429`/`503` 可带 `Retry-After`。错误码 MUST 为已登记六位整数且 `floor(code / 1000)` 等于实际 HTTP 状态，失败 `data` 固定 `null`。

#### Scenario: 路径匹配但方法不支持
- **WHEN** 对已注册路径发送契约未声明的 HTTP 方法
- **THEN** 返回无正文 `405`，带 `Allow`、`X-Request-ID`、`Cache-Control: no-store`，不返回数字错误码

#### Scenario: 请求号无效或缺失
- **WHEN** 入站 `X-Request-ID` 缺失、重复或格式非法
- **THEN** 可信入口生成新请求号并在响应头回传，不因追踪头错误而用业务成功码掩盖鉴权失败

### Requirement: KNH-04 分层边界与 Go 质量门禁

代码 SHALL 按 `cmd`（启动装配）→ `application`（用例与端口）→ `domain`（纯规则与状态）→ `infrastructure`/`transport`（HTTP、Identity、RAGFlow、数据库适配）分层，依赖只向核心收敛；生产装配 MUST NOT 含 Mock、示例数据或固定凭据。手写 Go 代码每行 ≤120 列、单函数 ≤80 物理行、有效中文注释 ≥30%、业务常值具名化，采用表驱动 `t.Run` 测试并禁用 `gomonkey`；每个改动模块运行 `go test ./...`、`go vet ./...` 与并发场景 `go test -race ./...`。

#### Scenario: 分层依赖静态检查
- **WHEN** 检查包导入关系与生产装配
- **THEN** `domain` 不导入 `transport` 或 `infrastructure`，`transport` 不直接操作数据库，无 Mock 进入生产入口

#### Scenario: 代码规范与测试门禁
- **WHEN** 执行格式、行列/注释统计与测试命令
- **THEN** 行宽、函数长度、注释比例与具名常量全部达标，`go test ./...`、`go vet ./...`、`go test -race ./...` 均通过

### Requirement: KNH-05 交接候选、限额与门禁移交边界

`GET /internal/v1/task-materials` 交接候选默认关闭，不作为知识分片权威，公开 `GET /api/v2/task-materials` 仍由 BFF 聚合且必需来源失败不得投影为空页。64 KiB 请求、10 秒截止与类内/跨类条数上限为候选起点，多种上限同时命中时分开量测、不静默截断必需材料。代码交付 MUST NOT 解除 `KN-G1`–`KN-G5`、`KDB-Q1/Q2/Q7`、`KDB-G1`–`G5`，不勾选 `P0-14-*`/`P1-14-*`/`REL-11/12` 验收 Case。

#### Scenario: 多种上限同时命中
- **WHEN** 请求字节、截止时限与候选条数候选阈值同时触发
- **THEN** 显式返回对应错误而非静默丢弃必需材料，上限冲突顺序仍登记待联签

#### Scenario: 代码交付后门禁状态
- **WHEN** 全部代码与单测完成
- **THEN** 候选生产开关仍默认关闭，真实验收 Case 与责任域门禁不因静态通过或组件测试提级
