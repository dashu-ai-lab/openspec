# Spec Delta

## Purpose

规定 Go 常驻宿主与沙箱内一次性 Node.js 执行入口之间「一次描述输入、单向事件/结果」的线规、校验、序号与脱敏行为，并禁止自研双向 RPC 握手。

## ADDED Requirements

### Requirement: HWEC-01 一次性执行描述输入校验（用户裁决 2026-12-30）

宿主 SHALL 向每个一次性入口提交符合 [输入 Schema V1](<../../../../../dashu-document/03-接口协议/02-服务 API 分册/harness-worker-input-v1.schema.json>) 的单个 JSON 描述：`schema_version` 为 1、13 个必填字段、`additionalProperties: false`、不超过 256 KiB；入口接收后 MUST 再次校验，拒绝重复键、尾随第二对象、未知字段与非整数纪元，`workspace_handle` 等句柄仅作本次受管不透明标识，不解释为路径。

#### Scenario: 合法描述启动
- **WHEN** 宿主提交通过 13 字段校验且大小不超过 256 KiB 的唯一描述
- **THEN** 入口加载固定版本 SDK/Runtime 并启动本次执行，不等待后续启动请求

#### Scenario: 未知字段或尾随第二对象
- **WHEN** 描述含未知字段、`plaintext` 凭据字段、重复键、非整数 `epoch` 或尾随第二对象
- **THEN** 入口拒绝本次描述、不启动 Harness、不产生业务出站

### Requirement: HWEC-02 无双向 RPC 的一次性入口（用户裁决 2026-12-30，BREAKING）

Worker SHALL 以「一次描述输入 + 单向事件/结果 + 可信运行时停止」完成执行；MUST NOT 实现或保留 `adapter/hello`／`run/start`／`run/cancel` 双向 JSON-RPC 握手、启动请求关联 ID、取消 RPC 或本地 RPC 状态机，且 MUST NOT 改动 SDK/Runtime 原生协议。

#### Scenario: 启动路径
- **WHEN** 沙箱入口进程被拉起
- **THEN** 入口从一次性描述取得全部执行参数，仅向外输出事件与结果帧，不发起握手请求或等待宿主 RPC 应答

#### Scenario: 需要停止执行
- **WHEN** 宿主收到撤权、租约到期或关闭决定
- **THEN** 由可信运行时停止与回收沙箱，不向入口发送取消 RPC、不依赖入口自报已停止

### Requirement: HWEC-03 单向事件帧与 `READY` 首帧

Worker SHALL 输出符合 [输出 Schema V1](<../../../../../dashu-document/03-接口协议/02-服务 API 分册/harness-worker-output-v1.schema.json>) 的 `EVENT` 帧（6 必填字段、可选 `invocation_refs`／`artifact_refs`、4 种 `kind`、`sequence` 从 1 连续递增、单个 JSON 对象加 `LF`、按 UTF-8 字节计长）；成功装配后的首个事件 MUST 是 `READY` 且只出现一次，`READY` 不构成授权凭据、隔离证明或任务状态。

#### Scenario: 正常事件序列
- **WHEN** 入口装配成功并依次观察到进度、工具或成果
- **THEN** 输出 `READY` 后按 `sequence` 连续递增输出 `PROGRESS`／`TOOL_OBSERVED`／`ARTIFACT_OBSERVED`，每帧一对象加 `LF`

#### Scenario: 把 READY 当作执行许可
- **WHEN** 执行围栏或执行控制门禁尚未核验通过而入口已发出 `READY`
- **THEN** 宿主不因此允许首次业务出站，仍等待独立门禁与可信 `Inspect`

### Requirement: HWEC-04 结果末帧与状态—原因组合

`RESULT` SHALL 为末帧且只出现一次，含 8 个必填字段，`state` 取 `COMPLETED`／`FAILED`／`STOPPED`／`UNKNOWN`，`reason` 按 4 条 `if/then` 与状态绑定或为 `null`；结果是本地运行结果，MUST NOT 等同任务终态。

#### Scenario: 明确成功
- **WHEN** 本次执行完成且结果事实明确
- **THEN** 输出 `state: COMPLETED` 的结果末帧，随后不再输出任何事件或结果帧

#### Scenario: 状态与原因不匹配
- **WHEN** 结果帧声明 `UNKNOWN` 却给出与组合约束不符的 `reason`，或出现第二个结果帧
- **THEN** 宿主阻断新出站并统一停止，不降级解释该帧、不把未知态当作终态

### Requirement: HWEC-05 序号、围栏、超限与异常阻断

Worker SHALL 校验每帧的 `run_key`、递增 `sequence`、版本与格式；单帧超过 256 KiB、`summary` 超过 512 字符、序号跳变/回退、重复最终结果与围栏错误 MUST 触发阻断新出站与统一停止，MUST NOT 降级兼容旧形状。

#### Scenario: 序号跳变
- **WHEN** 事件帧的 `sequence` 相对上一帧跳号或回退
- **THEN** 宿主丢弃该帧并停止本次执行，不继续消费后续帧

#### Scenario: 摘要超限
- **WHEN** 事件 `summary` 超过 512 字符或单帧超过 256 KiB
- **THEN** 宿主拒绝该帧、封闭出站并保留原意图供恢复，不截断后当作有效帧

### Requirement: HWEC-06 输出与日志脱敏边界

事件与结果帧以及结构化日志 MUST NOT 含完整提示词、工具原文、内部推理、秘密、令牌或供应方原始响应；`summary` 为可安全展示的脱敏摘要，追踪元数据只用于诊断，不得用于身份、授权、审批、额度或幂等判定。

#### Scenario: SDK 返回内部推理内容
- **WHEN** SDK/Runtime 输出含内部推理、完整提示词或工具原文
- **THEN** Worker 仅以固定脱敏摘要生成事件帧，不把原文写入输出或结构化日志

#### Scenario: 诊断字段尝试参与判定
- **WHEN** 请求携带 W3C `traceparent` 等追踪元数据而授权回执缺失
- **THEN** Worker 不以追踪字段替代授权判定，按失败关闭处理

### Requirement: HWEC-07 契约档与冻结版本可追溯

Worker SHALL 以 `P0_BG_TARGET_V1` 为唯一目标契约档，`harness_plan.schema_version` 为 1、`effective_runtime_config_ref.version_id` 为 `v2`、SDK/Runtime 同为 `0.3.0-rc.4`；旧兼容形状 MUST NOT 作为目标档降级路径，冻结组件版本 MUST NOT 被浮动标签或 `latest` 替换。

#### Scenario: 版本不匹配
- **WHEN** 描述、运行配置或 SDK manifest 的版本与冻结口径不一致
- **THEN** Worker 拒绝执行并停止，不回落旧形状、不重拉浮动版本

#### Scenario: 契约档外候选
- **WHEN** 请求试图启用 `P1-MCP` 工具选集或材料映射等目标档外候选
- **THEN** Worker 保持候选默认关闭，仅登记 `GATE_PENDING`，不注册入口、不扩工具集合
