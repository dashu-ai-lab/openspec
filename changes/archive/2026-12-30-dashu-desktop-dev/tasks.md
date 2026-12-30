# Tasks

> 范围与门禁：按[提案](proposal.md)与[设计](design.md)收敛为 A+B0+B1、只接约 22 个真实下游 `/api/v2` 操作、本期实现 macOS OS 级沙箱、统一工作台并清理冗余。每完成一组须运行该组对应测试与 `openspec validate dashu-desktop-dev --strict`；未实际联调的能力保持未接入标注，不勾选 T01–T20 正式验收 Case。
>
> 范围调整（归档前）：6.2、6.3、6.4、8.1 四项所需真实标定运行、短期网关凭据与批准的下游试点在本环境不存在，且 6.3 与 `DDHR-03` 的「受管网关委托与短期凭据未接入」存在规格冲突；经确认移出本变更，由后续变更承接并在第 9 组显式登记，不以勾选或归档掩盖未交付内容。

## 1. 单一工作台骨架与分层端口

- [x] 1.1 在 `src/application/ports.ts` 定义 `SessionPort`、`TaskPort`、`CatalogPort`、`UsagePort`、`HarnessPort`、`SandboxPort` 及统一错误/状态类型，验证 `tsc --noEmit` 通过且 `src/pages` 不直接出现 `invoke(` 或裸 `fetch(`。
- [x] 1.2 改造 `src/app/App.tsx`、`src/app/Workbench.tsx` 与 `src/pages/ManagedLogin.tsx`：登录接纳后挂载同一工作台树，移除 `__MANAGED_LOGIN__` 切出的第二套页面与 `app → pages` 直接导入，验证受管与本地开发入口共用 `WorkbenchFrame`/`WorkbenchPage` 的 SSR 渲染测试通过。
- [x] 1.3 按 `DDWS-02` 实现分区六态（加载、已授权含真空列表、无权、未接入、依赖异常、会话失效）与未接入占位组件，验证未读取分区不渲染 0 条、未接通按钮禁用且零开发调用的单元测试通过。
- [x] 1.4 为 1.1–1.3 补齐 `tests/workbenchShell.test.ts`（导航共享、六态渲染、分层静态断言），验证 `npx vitest run tests/workbenchShell.test.ts` 与 `npm run build` 通过。

## 2. 身份、环境与会话代次隔离

- [x] 2.1 按 `DDID-01`/`DDID-02` 统一 `SessionPort` 到 `/api/v2/environment`、`/api/v2/me` 与 Identity 登录来源发现/密码会话，禁止来源故障跨账号类型回退与前端自报身份，验证错证书/错身份/未装配密码接口均拒绝的单元测试通过。
- [x] 2.2 按 `DDID-03`/`DDID-04` 实现一次 `/me` 接纳后按需读取分区事实、权限投影降级（`503/503002` → `policyUnavailable`）与撤权即时失效，验证管理导航投影与撤权拒绝的单元测试通过。
- [x] 2.3 按 `DDWS-03` 抽取 `useGenerationSafeQuery`，在登录/退出/切换环境与租户时递增代次并丢弃迟到响应与事件，同作用域标签切换不触发重新登录，验证乱序响应与作用域切换单测通过。
- [x] 2.4 为 2.1–2.3 补齐 `tests/sessionIsolation.test.ts`（个人/企业租户隔离、迟到响应丢弃、撤权阻断、环境显示不混淆租户类型），验证 `npx vitest run tests/sessionIsolation.test.ts` 通过。

## 3. 真实接口白名单、诊断与恢复记录

- [x] 3.1 按 `D2` 拆分 `src/data/controlApi.ts` 为 `data/http.ts`、`data/tasks.ts`、`data/catalog.ts`、`data/usage.ts`，仅保留真实可用 `/api/v2` 白名单并移除 v1 回退与 Mock 分支；`409/412/429/503`、`Idempotency-Key`、`ETag/If-Match` 与 `X-Request-ID` 映射集中到 `data/http.ts`，验证 `tests/controlApi.test.ts` 迁移后全部通过。
- [x] 3.2 按 `DDWS-04` 实现服务端请求号与独立本地诊断号分流及错误分类文案，受管只读原生 IPC 无请求号时只显示本地诊断号，验证不伪造请求号、不泄露凭据的单元测试通过。
- [x] 3.3 按 `D3` 启用 `task-recovery-native` 并将 `src-tauri/src/task_recovery.rs` 经窄 IPC 暴露，删除不可达的 TypeScript `TaskRecoveryStore`、`ManagedTaskForm`、`TaskRecoveryPanel`，验证 `cd dashu-desktop/src-tauri && cargo test --features managed-login-ui,task-recovery-native` 通过且恢复记录仅存脱敏元数据。
- [x] 3.4 按 `DDTS-03` 实现事件序号/游标续读与 `409/409001` 快照有界恢复，验证旧尝试/旧版本事件不覆盖新状态、再次不可续读给出提示的单元测试通过。

## 4. 自然语言交办闭环与未接入标注

- [x] 4.1 按 `DDTS-01` 接入 `POST /api/v2/task-drafts/preview` 与显式确认后 `POST /api/v2/tasks`，预览零副作用、摘要变化或模式未接通阻止提交，验证 T01 相关单测通过且自由对话不建正式任务。
- [x] 4.2 按 `DDTS-02` 实现 `202` 受理回执的 `operation_id`/`Location`/`task_id` 分离保存、可信完整回执直接读原任务、写入未决时按原键查证或安全重放，验证重启与应答丢失场景单测通过且不建第二任务。
- [x] 4.3 按 `DDTS-02`/`DDTS-03` 接入取消请求与 `continuations`（后端 `continuationPilot` 未开启时标未接入），验证重复点击取消不新增动作、取消受理不等于停止或计量结清。
- [x] 4.4 按 `DDTS-04` 将成果列表、`GET /artifacts/{artifact_id}` 与 `access-tickets` 标注未接入并零开发出站，验证页面不展示伪造票据或下载链接；普通续改与同根重试的路径分别由单测覆盖。
- [x] 4.5 补齐 `tests/taskOrchestration.test.ts`（T01/T02/T11 预览、受理分离、事件恢复、取消、续改、票据未接入），验证 `npx vitest run tests/taskOrchestration.test.ts` 与 `npm run build` 通过。

## 5. Harness 对话与个人用量

- [x] 5.1 保留并接入真实本机 SDK 对话、流式、停止、逐轮模型与 Skill/MCP 多选装配到本地 Harness 端口，验证 `node --test tests/harness.test.mjs` 全部通过且未勾选 MCP 不进入工具集。
- [x] 5.2 按 `DDHR-02` 修复本地历史恢复把 `running` 归一为 `interrupted` 并确保下一轮不复用旧进程/凭据，验证 `tests/chatHistory.test.ts` 与进程回收断言通过。
- [x] 5.3 按 `DDHR-03` 将受管模型网关委托与短期凭据标未接入、拒绝发送且不直连厂商，接入 `GET /api/v2/usage/employees` 与 `GET /api/v2/usage/invocations/{invocation_id}` 只读展示，验证未知费用不显示为零、越权查询拒绝的单元测试通过。
- [x] 5.4 拆分 `src/pages/Workspace.tsx` 与 `src/pages/EmployeeWork.tsx` 到 `pages/home`、`pages/catalog`、`pages/harness`、`pages/settings`、`pages/tasks`，移除 Dify 插件宿主筛选与旧厂商表单，验证 SSR 渲染测试与 `npm run build` 通过。

## 6. macOS 执行沙箱与生命周期

- [x] 6.1 按 `D4` 在 `src-tauri/src` 新增 macOS Seatbelt 策略生成器与 `SandboxProvider` 探测：解析并规范化工作区与符号链接、默认 `(deny default)`、最小只读挂载、单独写入授权、禁 `network*` 与未批准 `process*`，验证策略生成单元测试拒绝路径穿越与符号链接逃逸。
> 6.2–6.4 已移出本变更范围，由后续变更承接；本组仅保留 6.1 作为已交付的策略生成与探测实现。承接口径见第 9 组。

## 7. 代码精简与质量门禁

- [x] 7.1 移除 `open_dify_studio`、`CONTROL_DIFY_STUDIO_URL`、`plugin_host:'DIFY'`、`WorkspaceLink` 及 `demoRegistry.ts` 生产引用，验证全仓搜索无生产 Dify 新流程入口且 `cargo check --features managed-login-ui,task-recovery-native` 通过。
- [x] 7.2 抽取 `validators.ts`（UUID/origin/digest/规范路径）、`statusLabels.ts` 与 `useGenerationSafeQuery` 公共实现，合并 TS/Rust 重复的校验与防迟到样板，验证相关单测通过。
- [x] 7.3 按 100 列风格格式化压缩单行 TS/TSX/MJS 并拆分 `managed_login_https.rs` 测试到独立 `#[cfg(test)]` 子模块，新增 `format:check` 脚本，验证 `npm run format:check`、`npm test` 与 `cargo test --features managed-login-ui,task-recovery-native` 全部通过。

## 8. 集成核验与证据记账

> 8.1 已移出本变更范围，由后续变更承接；本组仅保留 8.2 的校验与证据记账。承接口径见第 9 组。
- [x] 8.2 执行 `openspec validate dashu-desktop-dev --strict` 并核对第 1–7 组测试输出、沙箱核验证据与未接入清单，形成合并请求所需变更 ID、规格链接、校验输出与测试证据台账；未完成或受阻的适用 Case 保持未勾选。

## 9. 移出本变更范围、由后续变更承接（不构成已交付）

- 6.2 剩余部分：`Ensure/Inspect/Ready/Attach/Stop/Reclaim`、可配置 `ResourceLimits`、进程树回收、超时/失租/撤权重放测试与「标定前拒绝受管执行」已实现并验证；仅缺 `D6` 要求的本机 Harness 真实运行标定记录（`UNCALIBRATED`）。后续变更须在具备真实 Harness 运行环境时完成标定与留档，不得用夹具或自造 JSON 代替。
- 6.3 剩余部分：宿主固定桥命令、只读桥目录、凭据不进沙箱、宿主密钥不可读与默认出站拒绝的 OS 级反例均已实现并取证；仅缺「模型请求经宿主代理」的接线。`HostProxy::start` 需要上游 URL 与 `credential`，而 `DDHR-03`/5.3 明确受管网关委托与短期凭据未接入且拒绝发送，故需先在规格层裁决凭据接线口径，再由后续变更实现。
- 6.4 剩余部分：UI 四态、无绕过开关、窗口基准、macOS 逐项反例（`POLICY_ENFORCED` 六项与 `CHECKS_PASS` 三项）已完成；仅缺标定值与 `generate_policy()` 原始策略串的实机执行核验，随 6.2 的标定与后续变更补齐。
- 8.1 全部：需在批准的测试环境以 `identity-pilot`＋`task-bff-pilot`＋只读试点启动真实下游并自动注册测试数据、执行预览→确认→提交→事件读回→取消→诊断复测→收尾，记录请求号、操作号、任务号与断言结果；客户端仓库无对应可执行入口，后端仓库不在本变更范围内。
- 上述四项不作为本变更的完成项，不勾选、不宣称 B1 完整闭环或 `P0-BG`/`P0-LOCAL` 通过；详见[证据台账](evidence.md)与[提案](proposal.md)的范围调整登记。

## Workflow follow-up

- 评审通过后按 `/opsx:apply` 实施；提交前按[07 OpenSpec 约束](<../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)执行严格校验与原条件复测。
- 完成且证据满足门禁后使用 `/opsx:archive dashu-desktop-dev` 归档；本次归档按确认结果同步 5 个增量规格到 `openspec/specs/`，未交付内容按第 9 组显式登记，不通过归档掩盖。
