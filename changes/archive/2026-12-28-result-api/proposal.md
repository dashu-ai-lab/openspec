## Why

[统一成果技术方案 V1.0](<../../../../01-现行技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) 与 [成果 API 正式分册 V1.0](<../../../../03-接口与协议/02-服务 API 分册/大树统一成果服务 API 接口详细设计-正式版-V1.0.md>) 已定版为 14 项正式设计操作，但[接口评审状态清单](<../../../../03-接口与协议/04-索引与台账/接口评审状态清单.md>)明确接纳保护与决定交换仍待联合冻结，[A0 独立评审稿](../2026-12-28-implement-unified-artifact-service/api.md)也只是新编的覆盖与缺口台账：14 项正式操作、3 个默认关闭私有候选、`x-contract-status: JOINT_REVIEW_REQUIRED` 与 `x-default-enabled: false`，以及七项未冻结缺口（DEBUG、LOCAL、多文件、受管对象存储、超出小文本的 BACKGROUND、`manifest_schema_version`、08–14 读侧完整线规）。现稿中 W1 单根 JSON、P0_BG 小文本、A0 08–14 静态投影、A14 活动/隔离两档和 F01–F07 门禁分散在分册、模块附件、机器稿与相邻的 Engine、任务中心、企业知识变更里；逐字段权威、条件必填、重复或缺项、错误归属、来源闭包与读回复核各自未形成可判定规格。若据此直接实现，容易把 `manifest_digest` 与 `dependency_manifest_digest` 混用、把 `ACCEPTANCE` 限时完整性证据当作接纳保护、把止写 `202` 当作已排空，或把 W1/BG 的严格报文外推成 LOCAL 与多文件的已冻结线规。本变更以正式方案和分册为唯一基准，把逐字段裁决、失败出口、恢复规则、门禁移交与时序追踪固化为设计规格，供后续联合冻结与实施门禁使用。

## What Changes

- 按 RA-01 以成果分册 §接口目录的 14 项方法/路径为目录边界，逐项对照正式主方案 §§3–7、9–10、[A0 覆盖与缺口台账](../2026-12-28-implement-unified-artifact-service/api.md)、[A0 OpenAPI 3.1 评审稿](../2026-12-28-implement-unified-artifact-service/artifact-service.openapi.draft.yaml)、[W1 单根 JSON 候选](../2026-12-27-workflow-engine-api/openapi.artifact-workflow-w1-review.yaml)、[P0_BG 后台小文本候选](<../../../../03-接口与协议/02-服务 API 分册/openapi.worker-background-artifact-v1-review.yaml>)及控制面 V1.0.10 的 19–21 公开投影；按 `(method, path)` 与 `operationId` 去重，逐字段登记权威、消费方、必填/可空/缺省、边界、重复与缺项、错误及兼容影响，分开记录方案问题与协议问题。3 个私有候选（保护申请、原保护读取、原写入关闭）与任务中心 A14、Engine 只读证据端、公共约定各自独立归属，不进入 14 项正式目录。
- 按 RA-02～RA-04 收敛来源隔离写入、原键查证、事实/完整性/保护分层、逐 slot 来源闭包与逻辑头 CAS 的冲突：先按可信身份与原绑定判档，再比较报文；W1 RELEASE 单根 JSON 与 P0_BG 单 PRIMARY 各自独立，不外推 DEBUG、LOCAL、多文件或通用 BACKGROUND；`FACT`/`ACCEPTANCE`/保护/止写/原决定各用独立受众与原坐标，同键异参 `409002`、CAS 与状态冲突 `409001`、条件写 `412001` 不互代；A14 活动通用档与 W1 WORKFLOW 隔离档、`version_ids` 值域与 `PENDING` 不外推。逐 slot 来源按 `FOLLOW_SOURCE` 在线复核，缺证或无法证明 `INDEPENDENT` 时失败关闭。
- 按 RA-05～RA-06 固定 08–14 读侧的边界：只返回任务实际接纳的确切版本，head 只按获准原决定 CAS 推进，票据绑定当前主体/设备/动作/确切 Ref 与原绝对截止，内容 GET/HEAD 逐次核权且 BFF 不传正文；65,536 字节 reserve 上限是唯一已确认容量，其余容量、TTL、流中撤权预算和 HTTP 文件协议例外维持候选并写明责任方与阻断条件。错误码沿用[统一错误码 V1.2](<../../../../02-约束与规范/05 - 平台统一错误码规范 V1.2.md>)与[接口规范 V1.3](<../../../../02-约束与规范/03 - 接口与事件设计规范 V1.3.md>)，不自造编号。
- 按 RA-07 对齐正式分册、A0 台账与机器稿、受影响技术方案的时序；区分 `/api/v2` 公开、`/internal/v1` 私有、`/api/v1/artifact-access` 受管内容源、进程内应用端口及权威动作，标注候选与联签门槛，并把图映射到 RA-01–RA-07 与验收 Case。已正确或无关的图不重画。
- 仅交付设计、增量规格、静态核验口径与可复验的后续联验计划；不编写业务代码，不改部署、数据库、控制面 V1.0.10 公开目录或相邻服务正式线规，不挂载 3 个私有候选、不登记 25 项权限动作，不宣称联合冻结、契约启用、真实验收、上线或 OpenSpec 归档。F01–F07 门禁按[阶段边界与门禁移交](../2026-12-28-implement-unified-artifact-service/design.md#阶段边界与门禁移交)保留在后续实施／验收阶段，移交不等于解除。

## Capabilities

### New Capabilities

- `result-api`：统一成果私有协议的设计要求，覆盖目录与字段唯一归属、来源隔离写入与原键查证、事实/完整性/保护分层、来源闭包与逻辑头、读侧与受管内容访问、容量与错误门禁、协议与技术方案时序一致性。

### Modified Capabilities

无。`control-panel-api-contract`、`workflow-definition-api` 与 [A0 增量规格 `unified-artifact-service`](../2026-12-28-implement-unified-artifact-service/specs/unified-artifact-service/spec.md) 仅作为公开投影、执行绑定和首期范围的对齐依赖，其正式要求不变；本变更不合并进 `openspec/specs/`。

## Impact

涉及[成果 API 正式分册](<../../../../03-接口与协议/02-服务 API 分册/大树统一成果服务 API 接口详细设计-正式版-V1.0.md>)、[成果技术方案](<../../../../01-现行技术方案/大树统一成果服务技术方案-正式版-V1.0.md>) §§4.3/5.1/5.2/6.2、[A0 覆盖台账](../2026-12-28-implement-unified-artifact-service/api.md)与[机器稿](../2026-12-28-implement-unified-artifact-service/artifact-service.openapi.draft.yaml)、[领域服务 API 公共约定](<../../../../03-接口与协议/02-服务 API 分册/大树领域服务 API 公共约定-正式版-V1.0.md>)，以及总体图 2B、控制面专项 SEQ-01/07/10、Engine §4.5.3、Harness Worker、任务中心、企业知识 §4.3、桌面与计量方案里存在直接交接的时序。可信执行绑定与跨纪元决定涉及 Engine、任务中心；原运行原意图证据涉及 Engine；Worker 资格、网关送出事实与计量涉及任务中心、Higress 与计量；受限来源逐 slot 交接与读回复核涉及企业知识、源系统与成果；票据与设备证明涉及 Identity、统一权限、控制面和桌面。未确认的交接一律标为候选并保持阻断，不写成已生效契约；静态材料完成不改变 `REL-05/06/11/12/21`、`P0-08-*`、`P1-08-*`、`P1-10-*` 等 Case 状态。
