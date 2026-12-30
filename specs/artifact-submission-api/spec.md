# artifact-submission-api Specification

## Purpose

规定统一成果服务执行写入与原事实查证的目录、报文、原键幂等、状态轴与证据分层，使创建、分段、封存受理和最终提交各阶段可被独立核验，且失败或查无不会被误当作未写入。

## Requirements

### Requirement: ASA-01 01–07 操作目录与统一信封

宿主 SHALL 提供 `reserveArtifactSubmission`、`getArtifactSubmission`、`uploadArtifactPart`、`getArtifactPart`、`commitArtifactSubmission`、`getArtifactOperation`、`lookupArtifactCommitment` 七项操作，方法与路径严格按成果 API 分册接口目录；成功响应为 `code/message/data` 三字段，失败为已登记六位码且 `data:null`，真实 HTTP 状态，不给 405 加错误码或正文。

#### Scenario: 路径匹配但方法不支持
- **WHEN** 对已登记成果路径发出目录未定义的 HTTP 方法
- **THEN** 返回无正文 `405` 并带 `Allow`、`X-Request-ID` 与 `Cache-Control: no-store`，不返回三字段信封

#### Scenario: 失败响应被当作成功
- **WHEN** 任一 01–07 操作发生格式、认证、可见性、冲突或依赖故障
- **THEN** 按责任域返回已登记六位码与可安全展示 `message`，`data:null`，不把 HTTP 状态改写为 `200`

### Requirement: ASA-02 原键、摘要与清单派生

创建 MUST 以 `LP(x)` 长度前缀编码派生原 `submission_key`，封存用由原提交键固定域分隔派生的 `commit_key`；`manifest_digest`、`request_digest`、`content_digest` 各司其职，摘要统一 `sha256:` 加 64 位小写十六进制；清单 Body 按解析前实际 UTF-8 字节计上限 65,536 字节（含边界），`slot` 从 1 连续升序且同一 slot 唯一。

#### Scenario: 清单超限或 slot 不合规
- **WHEN** 创建请求正文超过 65,536 字节，或清单 slot 不连续／重复
- **THEN** 在受理与容量预占前以 `400003`／`400001` 拒绝，不自动拆批、不截断、不创建批次

#### Scenario: 用非原派生键或换身份重放
- **WHEN** 调用方改换员工、持有者、项目或自造幂等键以图同一执行产生第二份正式批次
- **THEN** 以原键域与执行围栏拒绝（`409001`），不以新键补造已登记成果

### Requirement: ASA-03 创建受理与同键重放

`reserveArtifactSubmission` SHALL 要求 `Idempotency-Key=submission_key`（16–128 ASCII），成功返回 `201`、`Location` 指向原批次、`data` 含 `submission_id`、`submission_key`、`manifest_digest`、`state`、`uploads`；`uploads` 回显锁定的固定段计划，不含底层桶名、路径或厂商秘密。

#### Scenario: 同键同参在重新核权后重放
- **WHEN** 创建应答丢失，原调用方以同一 `submission_key` 与同一规范化请求摘要重发且当前验权通过
- **THEN** 返回原受理回执与不变的分路和期限，不创建第二批次、不延期

#### Scenario: 同键异参
- **WHEN** 同一 `Idempotency-Key` 携带不同清单摘要、绑定或坐标
- **THEN** 返回 `409002`，不改原回执、不换键重试

### Requirement: ASA-04 段上传与原段查证

`uploadArtifactPart` SHALL 以 `application/octet-stream`、`Content-Length` 与 `Content-Digest` 按原 `upload_id + part_no` 及锁定长度／摘要校验原字节，只有可信物理结果才返回 `200` 与 `{upload_id,part_no,state:VERIFIED,size_bytes,digest}`；段态为 `PENDING|INTENT|VERIFIED|UNKNOWN`。

#### Scenario: 段读回与续写判定
- **WHEN** PUT 应答丢失后以同一 `upload_id + part_no` 只读查证
- **THEN** 只有 `VERIFIED` 带已确认实际长度与摘要；`PENDING` 仅在权威确认从未启动且无在途写者并仍有当前段写资格时才允许续写原字节

#### Scenario: 未知段被要求重写
- **WHEN** 段态为 `INTENT`／`UNKNOWN`，或 GET 超时、返回 `404001`
- **THEN** 不再次物理写、不换段键、不推进封存，保留原状态与占额

### Requirement: ASA-05 封存受理与原操作状态

`commitArtifactSubmission` SHALL 要求 `Idempotency-Key=commit_key` 且仅在全段 `VERIFIED` 时受理，返回 `202`、`Location` 指向 `operation_id` 与 `{operation_id,submission_id,status:ACCEPTED}`；`getArtifactOperation` 返回 `ACCEPTED|VERIFYING|SUCCEEDED|FAILED|RECOVERY_REQUIRED`，仅 `SUCCEEDED` 的 `proof` 非空、仅 `FAILED` 的 `failure_code` 非空。

#### Scenario: 把受理当作提交成功
- **WHEN** 调用方以 `202 ACCEPTED` 或 `getArtifactOperation` 的受理态宣称成果已提交并据此上报成功
- **THEN** 服务只返回原操作状态与受理回执，不生成证明、不授接纳或读取许可，`SUCCEEDED` 才附原不可变证明

#### Scenario: 未确证结果被伪造为失败
- **WHEN** 封存或最终提交应答丢失、操作事实未确证
- **THEN** 保持原操作意图与 `RECOVERY_REQUIRED`／`UNKNOWN` 口径，不伪造 `FAILED`、空证明或「未提交」结论

### Requirement: ASA-06 FACT 与 ACCEPTANCE 证据分层

`lookupArtifactCommitment` SHALL 要求原六坐标 `task_id,attempt_id,source_kind,execution_id,epoch,purpose` 与 `evidence_use`；`FACT` 只读主库原批次／操作／证明，`ACCEPTANCE` 与精确 FACT 须带原 `proof_ref`，`ACCEPTANCE` 另返回 `evidence_ref`、`version_ids`、`retention_revision`、`checked_at`、`expires_at`，且 MUST NOT 授内容访问、恢复许可或接纳保护。

#### Scenario: 无原证明发现后取完整性证据
- **WHEN** 任务中心尚无可信 `proof_ref`，先用 `FACT` 按原坐标发现原证明，再以该 `proof_ref` 发起 `ACCEPTANCE`
- **THEN** `FACT` 只回原提交事实，`ACCEPTANCE` 在锁外核验确切对象版本、逐段与整文件摘要、扫描与保留状态后出限时完整性证据，不写保护

#### Scenario: 查证失败或证据错绑
- **WHEN** 给定 `proof_ref` 与原坐标或原提交不匹配，或 `404001`、超时、原事实暂不可核查
- **THEN** 不回其他证明、不发正向完整性证据、不推断未写也不推断可接纳

### Requirement: ASA-07 阶段独立授权与在线资格

创建、分段、封存受理、最终提交 SHALL 分别核验调用方 mTLS（或 LOCAL 已验证员工与设备证明）、独立受众短期 Bearer、当前阶段与原绑定／清单／摘要／策略／有效期；证据 MUST NOT 跨阶段或跨段复用、不缓存、不因排队或等锁延长有效期，资格与阶段授权失效即失败关闭。

#### Scenario: 阶段证据被复用
- **WHEN** 调用方以创建阶段的任务中心资格或 Engine 原意图证明用于封存受理或最终提交
- **THEN** 拒绝该次推进，只按原键只读查证，不以拒绝准入推断原写未发生

#### Scenario: 权威资格不可用
- **WHEN** Identity、任务中心资格端或 Engine 证据端不可用或返回未确证结果
- **THEN** 按责任域返回 `503002`／`503003`／`504001`，停止推进写入且不重发外部副作用

### Requirement: ASA-08 错误分类与排他语义

服务 SHALL 区分格式错误（`400001`–`400003`）、认证（`401001/401002`）、可见但无资格（`403001`）、越界或不可见（`404001`）、可见原状态或坐标冲突（`409001`）、同键异参（`409002`）、容量（`429001/429002`、`503004`）与权威故障（`503001`–`503003`、`502001`、`504001`），且普通 `404`、超时、对象列表缺项或失败响应 MUST NOT 作为物理写未发生的证明。

#### Scenario: 越界请求探测原事实
- **WHEN** 无资格或跨租户调用方以合法原坐标请求查证或读回
- **THEN** 返回 `404001` 且不披露原坐标对应的存在性、状态或摘要，不向越界请求回显原事实

#### Scenario: 未知操作被当成可重放写入
- **WHEN** 提交未知后调用方换 `submission_key`／`commit_key` 或重发原业务动作
- **THEN** 只按原键与原执行坐标主库查证，不换键重建、不重跑模型／MCP／工具动作
