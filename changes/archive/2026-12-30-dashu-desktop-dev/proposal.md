# Proposal

## Why

[大树桌面客户端详细设计-正式版-V1.2](<../../../dashu-document/01-技术方案/大树桌面客户端详细设计-正式版-V1.2.md>) §13/§14 与 `prompt.md` 指出：当前 `dashu-desktop` 仍以两套构建期工作台、本地 Mock 交办与只读受管页面为主，首批员工闭环（A 基础桌面、B0 共用准入、B1 自然语言办公）与 §12.4 已批准的 macOS 本机沙箱均未落地；同时代码存在超长压缩单行、Dify 残留、不可达恢复死代码与跨层直调，维护成本高。控制面已提供 121 操作的目标契约，但真实下游仅接线约 22 个，客户端必须按真实可用接口接入并诚实标注未接通能力，不能回退 Mock 或宣称未验收能力已上线。

## What Changes

- **统一单一工作台与精简清理**：合并 `__MANAGED_LOGIN__` 切出的两套工作台树，按 `app → application → data/domain → pages` 分层归位；移除 `open_dify_studio`、`CONTROL_DIFY_STUDIO_URL`、`plugin_host:'DIFY'` 等设计 §13 要求清理的残留与不可达的 `TaskRecoveryStore` 死代码；抽取重复的响应防迟到、指纹比对、UUID/origin/digest 校验与状态字典，拆分超长文件，格式化压缩单行代码；保留现有单测与 Rust 单测并通过 CI。
- **身份、环境与会话代次**：统一由 Identity 与 `/api/v2/environment`、`/api/v2/me` 提供可信主体和权限投影；密码/外部身份登录后按环境、租户、员工隔离缓存与订阅；切换作用域卸载旧工作台、丢弃迟到响应；权限降级、503 依赖不可用、撤权与退出登录分别呈现，不跨类型回退登录来源。
- **自然语言交办闭环（A/B0/B1）**：接入已真实接线的 `POST /task-drafts/preview`、`POST /tasks`、`GET /task-operations/{operation_id}`、`GET /tasks/{task_id}`、`GET /tasks/{task_id}/events`、`POST /tasks/{task_id}/cancellations` 与 `POST /tasks/{task_id}/continuations`；预览零副作用、显式确认后提交、`202` 仅表示受理且 `operation_id` 与 `task_id` 分离、事件断点回快照；成果预览/下载与访问票据因 `dashu-artifact` 尚无真实代码，明确标注「未接入」并零开发出站，不以 Mock 冒充实证。
- **Harness 对话与个人用量**：本机开发基线保留真实 SDK 对话、真流式、停止、逐轮模型与 Skill/MCP 勾选、本地历史；受管模式仅接真实可用目录与用量报表读（`GET /usage/employees`、`GET /usage/invocations/{invocation_id}`），模型网关委托、硬额度与跨重启企业历史保持显式未接入；未知用量不显示为零。
- **macOS 本机执行沙箱**：按 §12.4 实现经实际核验的 macOS OS 级隔离，原生宿主保留平台会话、Keychain/设备密钥与模型网关凭据，Node 桥、SDK、Harness 与获准工具在沙箱内；实现 Ensure/Inspect/Ready/Attach/Stop/Reclaim 生命周期、默认只读工作区、默认拒绝网络与工具、资源上限与退出回收；沙箱不可用或策略不符时拒绝执行，无绕过开关。
- **诊断与追踪**：区分服务端 `X-Request-ID`、本地诊断号与业务/追踪标识，错误按契约分类并给出可采取操作，不泄露凭据或栈信息。

## Capabilities

### New Capabilities

- `desktop-workbench-shell`：单一工作台外壳、按权限的导航、加载/空/拒绝/未接入/异常/会话失效状态区分、会话代次隔离、诊断标识与精简分层边界。
- `desktop-identity-environment`：可信登录来源、环境/租户/员工隔离、权限投影与撤权阻断、在途请求与缓存失效。
- `desktop-task-orchestration`：自然语言交办预览确认、异步受理与操作/任务分别读回、事件快照恢复、取消、续改与待核对恢复口径。
- `desktop-harness-runtime`：本机 Harness 逐轮对话与资源装配、流式与停止、会话历史、受管模式与个人用量展示边界。
- `desktop-execution-sandbox`：macOS 操作系统级执行隔离的生命周期、路径/网络/进程/资源策略、失败拒绝与回收验证口径。

### Modified Capabilities

无。[`control-panel-api-contract`](<../../specs/control-panel-api-contract/spec.md>)、[`workflow-definition-api`](<../../specs/workflow-definition-api/spec.md>) 与 [`artifact-db`](<../../specs/artifact-db/spec.md>) 仅作为契约与门禁对齐依赖，本变更不改其要求。

## Impact

- 代码范围：`dashu-desktop`（`src/app`、`src/application`、`src/data`、`src/domain`、`src/pages`、`src-tauri/src`、`runtime`、`tests`、构建配置与脚本），按用户决定不改动后端仓库。
- 契约基准：[桌面客户端详细设计 V1.2](<../../../dashu-document/01-技术方案/大树桌面客户端详细设计-正式版-V1.2.md>) §12–§15、`dashu-control-panel/openapi.control-v2-target.yaml`（1.0.10-review，103 路径/121 操作）、[桌面对外 HTTP API 详细设计：开放式任务主链路](<../../../dashu-document/03-接口协议/03-客户端消费说明/桌面对外 HTTP API 详细设计：开放式任务主链路.md>)、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、[04 代码组织与分层规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)、[07 OpenSpec 规范驱动开发约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)。
- 已确认的裁决：范围收敛为 A+B0+B1（W0–W4、B2、B3、C、D 留后续变更）；客户机只接后端约 22 个真实可用 `/api/v2` 操作，其余标注未接入且生产模式零 Mock 回退；本期实现 macOS OS 级沙箱；统一工作台并清理 Dify 残留与死代码。
- 需登记而不静默改写的冲突：V1.2 §12.2 的 4 处路径参数名与目标契约不一致（`{access_request_id}`／`{quota_change_request_id}`／`{version_id}`），客户端以 `openapi.control-v2-target.yaml` 的 `{approval_id}`／`{binding_version_id}` 为准并登记差异；成果下载/票据与 §12.5 服务端请求号在受管只读链路不可达，明确保留为下游缺口。
- 归档前的范围调整（经确认）：任务 6.2、6.3、6.4、8.1 所需的本机 Harness 真实运行标定记录、经批准的短期网关凭据与上游、以及 `identity-pilot`＋`task-bff-pilot`＋只读试点环境在本环境不存在；且 6.3 的「经宿主代理模型请求」与 `DDHR-03`/5.3 的「受管网关委托与短期凭据未接入、拒绝发送」需在规格层先裁决。故这四项从本变更移出，由后续变更承接，并在[任务清单](tasks.md)第 9 组与[证据台账](evidence.md)逐项登记未交付内容与承接口径；已交付的策略生成、生命周期、宿主凭据隔离、UI 四态与 macOS 逐项反例证据不变。此调整不宣称 B1 完整闭环、`P0-BG`/`P0-LOCAL` 通过或生产放行，也不以归档掩盖未交付内容。
