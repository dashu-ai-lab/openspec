# Design

## Context

- 设计基线为[桌面客户端详细设计 V1.2](<../../../dashu-document/01-技术方案/大树桌面客户端详细设计-正式版-V1.2.md>) §12–§15、[桌面对外 HTTP API 详细设计：开放式任务主链路](<../../../dashu-document/03-接口协议/03-客户端消费说明/桌面对外 HTTP API 详细设计：开放式任务主链路.md>)、[接口评审状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)、[04 代码组织与分层规范](<../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>) 与[07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)。
- `dashu-control-panel/openapi.control-v2-target.yaml`（`1.0.10-review`，103 路径/121 操作）是目标契约，其中仅约 22 个操作在 `identity-pilot`＋`task-bff-pilot`＋三个可选只读试点下有真实下游接线；`dashu-artifact`、`dashu-rd`、`dashu-integration` 无业务代码，成果票据与下载无真实兑现。
- `dashu-desktop` 现有约 9500 行：`vite.config.mts` 的 `__MANAGED_LOGIN__` 切出两套工作台树，`src/pages` 直调原生命令且混有本地 Mock，`src/data/controlApi.ts`（825 行）内含不可达的 TypeScript 恢复链，`src-tauri/src/task_recovery.rs`（505 行）未被编译特性启用也未注册 IPC，`src-tauri/src/managed_login_https.rs`（2275 行，约 40% 为测试）、`src/pages/Workspace.tsx`（627 行）、`src/pages/EmployeeWork.tsx`（490 行）存在大量压缩单行与重复逻辑；`open_dify_studio` 与 Dify 表单残留仍在。本机 Harness 对话、流式、停止、逐轮模型与 Skill/MCP 装配、受管浏览器/密码登录及 Secure Enclave DPoP 已有真实实现，应保留并复用。
- 用户已裁决：范围收敛为 A+B0+B1，只接真实可用接口，本期实现 macOS OS 级沙箱，统一工作台并清理冗余。

## Goals / Non-Goals

**Goals:**
- 单一工作台与清晰分层，页面/适配/领域/原生桥职责可说明、可自动检查，代码精简可维护。
- A/B0/B1 首批闭环在真实下游接线范围内可用：身份/环境、预览确认、任务受理与事件读回、取消、个人用量与诊断；本机 Harness 对话保留真实流式与逐轮装配。
- macOS 操作系统级沙箱覆盖 `INTERACTIVE` 与 `LOCAL`，宿主凭据与沙箱边界可验证，具备 Ensure/Inspect/Ready/Attach/Stop/Reclaim 生命周期。
- 所有未接通能力诚实标注、生产模式零 Mock 回退、零伪造票据与请求号。

**Non-Goals:**
- 不改动后端仓库与已冻结契约/规范文档；不补齐成果域、审批、资源发布、研发与群协同的后端能力。
- 不实现 W0–W4 创作台发布/调试、B2 负责人审批、B3 资源治理、C 研发闭环、D 协作与定时计划调度；这些批次的目标路由继续标注未接入。
- 不实现 Windows/Linux 沙箱、安装包、公证与自动更新；不宣称 `P0-BG`/`P0-LOCAL`/B1 员工闭环已完成正式联验或获得生产放行。
- 不实现通用 HTTP 代理、客户端直接授予 grant 或自建增量 `/catalog/changes` 日志。

## Decisions

### D1 单一工作台与端口注入

- 移除 `__MANAGED_LOGIN__` 切出的第二套页面树：`ManagedLogin` 仅负责登录发现、PKCE/密码交换与权限准入，接纳后挂载同一个 `WorkbenchFrame`/`WorkbenchPage`。
- `src/app` 只做装配与路由，不直接从 `../pages/*` 导入业务组件；`src/application` 定义端口（`SessionPort`、`TaskPort`、`CatalogPort`、`UsagePort`、`HarnessPort`、`SandboxPort`）与用例/Hook；`src/data` 实现 HTTP/IPC 适配器与错误映射；`src/domain` 保存纯状态机、快照校验与校验器；`src/pages` 只消费端口与展示条件状态。
- 生产装配只接 `/api/v2` 与受控原生命令；本地夹具仅留在 `tests/` 与显式开发脚本中，不进入生产 bundle。
- 已考虑并否决：保留两套工作台通过条件编译拼接（与 V1.2 §12.1.1「不重新构建」冲突）；让页面直接调用 `managed_*` IPC（与 §12.1 分层冲突）。

### D2 真实接口白名单与契约收敛

- 客户端目标接口以 `openapi.control-v2-target.yaml` 为准。本轮接入白名单：
  - 身份/环境：`GET /api/v2/environment`、`GET /api/v2/me`，Identity `/api/v1/identity/login-providers`、`POST /api/v1/identity/password-sessions`；
  - 任务主链：`POST /api/v2/task-drafts/preview`、`POST /api/v2/tasks`、`GET /api/v2/task-operations/{operation_id}`、`GET /api/v2/tasks/{task_id}`、`GET /api/v2/tasks/{task_id}/events`、`POST /api/v2/tasks/{task_id}/cancellations`、`POST /api/v2/tasks/{task_id}/continuations`（需后端 `continuationPilot` 开启，否则标注未接入）；
  - 目录与用量只读：`GET /api/v2/resources`、`GET /api/v2/resources/{resource_id}`、`GET /api/v2/usage/employees`、`GET /api/v2/usage/invocations/{invocation_id}`；
  - 工作流草稿现有三项仅保留为未接入标注之外的既有试点读写入口，不扩展校验/试运行/发布。
- 成果列表、`GET /artifacts/{artifact_id}`、`POST /artifacts/{artifact_id}/access-tickets` 与 `LOCAL`/`BACKGROUND` 委托保持未接入：目标契约虽存在，但下游无实现及真实票据兑现能力；页面不发起请求、不展示下载链接。
- V1.2 §12.2 与契约的 4 处路径参数名差异（`{access_request_id}`/`{quota_change_request_id}`/`{version_id}` vs `{approval_id}`/`{binding_version_id}`）按目标契约实现并登记，不静默改写方案文档；它们所属批次本轮不接线。
- 统一写请求 `Idempotency-Key`、草稿 `ETag/If-Match`、`409/412/429/503` 错误映射、`X-Request-ID` 与本地诊断号分流；`409/409001` 事件游标丢弃并从 `snapshot_sequence` 有界恢复。

### D3 恢复记录单一实现

- 启用 `task-recovery-native` 特性并把 `src-tauri/src/task_recovery.rs` 经窄 IPC 暴露为受管写入前的最小待核对记录（按环境、租户、员工、命令与幂等键隔离，仅存受控诊断元数据）；删除 `src/data/controlApi.ts` 中不可达的 TypeScript `TaskRecoveryStore` 与仅由测试夹具构造的 `ManagedTaskForm`/`TaskRecoveryPanel`。
- 提交未知时先按原 `operation_id` 查证，再在契约允许窗口内用原输入、原幂等键安全重放；窗口未知或届满显示待核对，不换键、不重建、不自动切模式。

### D4 macOS 操作系统级沙箱

- **机制选择**：以 macOS Seatbelt（`/usr/bin/sandbox-exec -p <SBPL profile>`，按轮生成策略）作为初始 OS 隔离实现，由 Rust 宿主拉起固定版本 Node 桥接与 Harness；不启用 Tauri `fs`/`shell`/`http` 插件，保持 `capabilities/main.json` 仅 `core:default` 与 CSP 限制。
- **策略**：`(deny default)` 起手，按规范化并解析符号链接后的绝对路径允许最小只读范围（运行时、SDK、用户明确选定的工作区）；写入须单独授权且限定到明确子路径；禁止 `network*` 与未批准 `process*`；模型调用仅经本轮宿主代理（宿主持有短期网关凭据，沙箱内不可见）；子进程在启动前设置 CPU、内存、文件大小、进程数与墙钟超时上限，退出时回收整棵进程树与临时目录。
- **生命周期**：`Ensure`（探测沙箱能力与策略版本）→ `Inspect/Ready`（核对工作区、授权与代次）→ `Attach`（启动沙箱会话）→ `Stop`（阻断新调用→终止→确认停止）→ `Reclaim`（回收临时资源与记录证据）。任何一步失败即拒绝执行，无无沙箱绕过开关；沙箱不可用不影响不依赖执行的目录、待办与设置分区。
- **已考虑并否决**：仅靠 Harness profile 禁用工具（进程内白名单，非 OS 边界）；App Sandbox entitlement（作用于整个应用，与宿主 Keychain/网络需求冲突且需签名与打包）；Virtualization.framework 轻量 VM（需镜像与较重运维，作为 Seatbelt 被系统移除时的备选迁移路径）。
- **隐私与诊断**：沙箱拒绝信息与本地诊断号可展示，不记录工作区正文、提示词、密钥或宿主路径以外的敏感内容。

### D5 代码精简与验证入口

- 拆分超长文件：`src/pages/Workspace.tsx` 按工作台分区拆为 `pages/home`、`pages/catalog`、`pages/harness`、`pages/settings`；`src/pages/EmployeeWork.tsx` 去掉 Mock 后并入 `pages/tasks`；`src/data/controlApi.ts` 拆为 `data/http.ts`（信封、幂等、诊断、游标）、`data/tasks.ts`、`data/catalog.ts`、`data/usage.ts`；Rust 侧把 `managed_login_https.rs` 的测试拆出到独立 `#[cfg(test)]` 子模块文件。
- 抽取公共构件：`useGenerationSafeQuery`（代次与请求指纹防迟到）、`validators.ts`（UUID/origin/digest/规范路径）、`statusLabels.ts`（任务状态与错误分类文案），并统一 `isObject`/`record` 断言。
- 移除 Dify 残留（`open_dify_studio`、`CONTROL_DIFY_STUDIO_URL`、`plugin_host:'DIFY'`、`WorkspaceLink` 与治理表单中的 Dify 项）及 `demoRegistry.ts` 生产引用；格式化压缩单行 TS/TSX/MJS，新增格式检查脚本并接入 `npm test`。
- 测试分层：Vitest 覆盖端口/用例/状态渲染与协议契约；`node --test tests/harness.test.mjs` 覆盖 SDK 桥；`cargo test --features managed-login-ui,task-recovery-native,sandbox-macos` 覆盖原生登录、会话代次、恢复记录与沙箱策略；macOS 沙箱集成核验覆盖跨会话文件访问、宿主密钥不可读、默认出站拒绝、符号链接逃逸、资源耗尽、停止回收与旧凭据重放。

### D6 待定项的定版口径（用户确认采用建议方案）

原 Open Questions 三项不再悬置，按以下建议方案定版，不改变规格行为与任务分组：

1. **Seatbelt 弃用与长期可用窗口**：采用「Seatbelt + `Ensure/Inspect` 运行时探测 + 不可用即拒绝执行 + 轻量 VM 作为后续迁移路径」。不预设弃用时间表，也不因系统告警自动降级放行；探测与拒绝逻辑本身即为放行边界，策略版本随候选记录并按原版本复测。
2. **CPU、内存、进程数与墙钟上限**：以本机 Harness 真实运行标定为唯一取值来源，实现可配置上限并在沙箱集成核验中记录标定值作为该候选的可复验证据；标定完成前受管执行保持拒绝，不放宽上限。
3. **V1.2 R10 视觉、窗口尺寸与异常文案**：沿用 §3.1 建议基准（1440×900 逻辑像素、最小 1024×700、侧栏 208–224px、证据区 320–400px）与 §12.4 错误分类文案，细节留作后续原型评审；身份、权限与预算安全边界不因此改变。

## Risks / Trade-offs

- [Risk] `sandbox-exec` 被 Apple 标记弃用，未来 macOS 版本可能失效 → [Mitigation] 通过 `SandboxProvider` 隔离机制，`Ensure/Inspect` 运行时探测并在不可用时明确拒绝执行；文档记录向轻量 VM 迁移的路径，不把探测成功当作发布验收。
- [Risk] Seatbelt SBPL 策略过宽导致文件/进程逃逸或过严阻断合法 SDK 运行 → [Mitigation] 最小白名单＋规范化路径＋逐 OS 版本集成反例核验，策略版本随候选记录并支持按原版本复测。
- [Risk] 真实下游仅约 22 个操作，成果域零代码导致 B1 的「真实成果预览/下载/续改」端到端无法闭环 → [Mitigation] 严格按白名单接真实可用链路，成果与票据标未接入、零伪造链接；将 B1 完整闭环所受阻的下游缺口精确登记，不勾选未测验收 Case。
- [Risk] 受管只读原生 IPC 不传递 `X-Request-ID`，T12 服务端请求号不可用 → [Mitigation] 展示独立本地诊断号并明确服务端请求号不可用，不伪造；请求号透传作为后续后端增量登记。
- [Risk] 删除两套工作台与 Mock 分支会改变既有开发态测试夹具 → [Mitigation] 先迁移测试到端口 Fake，保持既有单测主题和断言意义，禁止以 Mock 通过率冒充受管链路验收。
- [Risk] 单一工作台合并涉及大量文件，易引入回归 → [Mitigation] 按分组小步提交，每组自带测试与格式检查；受管登录、会话代次与原生权限代码保持最小必要改动。

## Migration Plan

1. 先建立端口与单一工作台骨架，将受管页面与既有本地开发页面收敛到同一路由树，保持现有测试可通过。
2. 接入真实接口白名单与恢复记录窄 IPC，移除 Mock 交办/审批/登记与成果伪造入口，标注未接入能力。
3. 实现 macOS Seatbelt 沙箱与生命周期，补齐原生与集成核验；将本机 Harness 对话接入沙箱与宿主代理。
4. 按模块拆分超长文件、抽取公共 hook/校验器、清理 Dify 残留并统一格式与检查脚本。
5. 在批准的测试环境以真实下游试点（identity-pilot＋task-bff-pilot＋只读试点）执行自动数据注册、预览→确认→提交→事件→取消→诊断复测与收尾；记录证据等级与阻塞项。
6. 回滚策略：全部改动限于 `dashu-desktop` 仓库，按分组提交可逐组 revert；沙箱策略版本不匹配时默认拒绝执行而非降级放行；不触发后端迁移或生产数据变更。

