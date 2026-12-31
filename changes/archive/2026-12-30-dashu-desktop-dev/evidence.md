# 变更证据台账 — `dashu-desktop-dev`

> 仅记录本轮实际执行的命令与真实输出；未实际联调或未标定的能力保持未接入/受阻标注，不宣称验收通过。

## 变更与规格

- 变更 ID：`dashu-desktop-dev`（`spec-driven`），范围 A+B0+B1，macOS OS 级沙箱本期实现。
- 增量规格：
  - `specs/desktop-workbench-shell/spec.md`
  - `specs/desktop-identity-environment/spec.md`
  - `specs/desktop-task-orchestration/spec.md`
  - `specs/desktop-harness-runtime/spec.md`
  - `specs/desktop-execution-sandbox/spec.md`
- 设计与提案：`design.md`（D1–D6）、`proposal.md`（§13/§14、约 22 个真实 `/api/v2` 操作）。
- 任务勾选：`tasks.md`，1.1–5.4、6.1、7.1–7.3、8.2 已完成；6.2–6.4 与 8.1 未完成/受阻。

## 校验输出

| 命令 | 结果 |
| --- | --- |
| `openspec validate dashu-desktop-dev --strict` | `Change 'dashu-desktop-dev' is valid` |
| `npx tsc --noEmit` | 通过，无错误 |
| `npm run format:check` | `All matched files use Prettier code style!` |
| `npm test` | 8 个 Vitest 文件、157 tests 通过；`node --test tests/harness.test.mjs` 11 passed / 0 failed |
| `npm run build` | 通过；仅有 Vite 单块 >500 kB 的 chunk 大小告警 |
| `cargo check --features managed-login-ui,task-recovery-native` | 通过，无警告 |
| `cargo check --features managed-login-ui,task-recovery-native,sandbox-macos` | 通过，无警告 |
| `cargo test --features managed-login-ui,task-recovery-native` | 46 passed, 0 failed, 6 ignored |
| `cargo test --features managed-login-ui,task-recovery-native,sandbox-macos` | 54 passed, 0 failed, 6 ignored |
| `node tests/sandbox-verify.mjs`（本会话，IDE 安全沙箱内） | `ISOLATION_UNAVAILABLE`；5 项均 `INCONCLUSIVE`（`sandbox_apply` 被拦） |
| `node tests/sandbox-verify.mjs`（用户自有终端，修复前） | `ISOLATION_UNAVAILABLE`；`sandbox_apply` 已放行，但 `/usr/bin/test` 不存在导致 `execvp()` 失败，修正对照 `BLOCKED`、4 项 `PASS` 为假阳性（见下） |
| `node tests/sandbox-verify.mjs`（用户自有终端，修复 `/bin/test` 后） | `ISOLATION_UNAVAILABLE`；`sandbox_apply` 与未沙箱对照均正常，但修正对照 `BLOCKED`（`stderr` 为空、退出非零），4 项 `PASS` 仍不构成策略生效证据（见下） |
| `node tests/sandbox-verify.mjs`（用户自有终端，补入 `(allow file-read* (literal "/"))` 后） | `POLICY_ENFORCED`；5 项均 `PASS`，修正对照 `allowed`，4 项反例 `status=1`、`stderr` 为空且 `unsandboxedControl: readable`（见下） |
| `node tests/sandbox-verify.mjs`（用户自有终端，新增 `default-outbound` 后） | `POLICY_ENFORCED`；6 项均 `PASS`，新增真实 socket 反例 `status=1`、`signal: null`、`unsandboxedControl: connected`（见下） |
| `node tests/sandbox-verify.mjs`（用户自有终端，按原条件独立复跑） | `POLICY_ENFORCED`；6 项均 `PASS`，临时目录与回环端口均不同于上一轮，确认可复验；`calibration` 仍 `UNCALIBRATED` |
| `node tests/sandbox-verify.mjs`（用户自有终端，新增三类集成核验后，连续两轮） | `POLICY_ENFORCED` 且 6 项 `PASS` 不变；`integrationVerdict: INCONCLUSIVE`，三项集成核验均因 `Error opening /private/var/select/sh: Operation not permitted` / `Failed to exec /bin/bash as variant for /bin/sh` 未启动；`credential-replay` 中 `staleFileVerdict: PASS`、`staleFileStatus: 1` 为有效分项证据（见下） |
| `node tests/sandbox-verify.mjs`（用户自有终端，改用 `/bin/bash` 后） | `POLICY_ENFORCED`、6 项 `PASS`；`integrationVerdict: CHECKS_INCOMPLETE`：`stop-reclaim` 与 `credential-replay` 均 `PASS`，`resource-exhaustion` `FAIL`（`status: 1`，`getcwd` 被拒，见下） |
| `node tests/sandbox-verify.mjs`（用户自有终端，设 `cwd` 后） | `POLICY_ENFORCED`、6 项 `PASS`；`integrationVerdict: CHECKS_INCOMPLETE`，其余两项仍 `PASS`，`resource-exhaustion` `FAIL` 变为 `perl: realpath couldn't resolve "/usr/bin/perl"`（见下） |
| `node tests/sandbox-verify.mjs`（用户自有终端，改用 bash 内建忙循环后，最终） | `POLICY_ENFORCED`、6 项 `PASS`；`integrationVerdict: CHECKS_PASS`，三项集成核验全部 `PASS`；`calibration` 仍 `UNCALIBRATED` |
| `node tests/sandbox-verify.mjs`（用户自有终端，归档后按原条件再次独立复跑） | `POLICY_ENFORCED`、6 项均 `PASS`；`integrationVerdict: CHECKS_PASS`、三项全 `PASS`；临时目录 `dashu-sandbox-verify-VgmTlC`、端口 `54796`、`pgid 31475` 与既有记录不同，构成归档后可复验性证据；`calibration` 仍 `UNCALIBRATED`（见下） |

## 沙箱核验证据

- 策略版本 `seatbelt-v1`；`(deny default)`、`(deny network*)`、`(deny process*)`、规范化工作区最小只读、单独写授权、仅本轮宿主代理回环端口放行。
- `Ensure/Inspect/Ready/Attach/Stop/Reclaim` 已接为 `sandbox_ensure`、`sandbox_inspect`、`sandbox_ready`、`sandbox_attach`、`sandbox_stop`、`sandbox_reclaim` 六个窄 IPC，均校验受管页面来源与当前会话代次；`sandbox_attach` 只由宿主构造固定 Node 桥命令，页面不能传入任意命令或绕过开关。
- `sandbox_attach` 的桥启动命令由宿主 `sandbox_command()` 固定构造：从 `ENTERPRISE_DESKTOP_NODE` 与 `ENTERPRISE_DESKTOP_BRIDGE`（`runtime/harness.mjs`）解析并 `canonicalize` 绝对路径，命令固定为 `[node, bridge, "--check"]`，页面不能传入任意命令；两者的父目录经 `runtime_read` 进入 `PolicyRequest` 并仅生成 `(allow file-read* (subpath ...))`，无写授权、无 `network-outbound`；`launch_environment()` 不注入任何凭据变量。`sandbox_attach` 当前仍传 `proxy_port: None`，宿主代理尚未与固定桥命令接通。
- 已在 `sandbox-macos` 单测中可复验的行为（不依赖 `sandbox_apply`）：策略生成拒绝路径穿越/符号链接/主目录/凭据目录；固定桥目录只读且 `launch_environment()` 不含凭据变量（`fixed_bridge_directories_are_read_only_and_no_credential_variables_are_injected`）；代次绑定与失租撤权拒绝、旧凭据重放与已有实例拒绝；墙钟超时进程树终止；`launch_environment()` 仅保留 `PATH`；`HostProxy` 未获逐次授权返回 403、非 `/proxy/model` 路径返回 400 且响应不泄露网关凭据；UI 准备中/运行中/停止核对中/隔离不可用四态与无绕过开关。
- §3.1 窗口基准已对齐：`tauri.conf.json` 为 1440×900，最小 1024×700；侧栏 224px 在 208–224px 建议范围；`capabilities/main.json` 未开启 `fs`/`shell`/`http` 插件，CSP 仍只放行 `self`/IPC。
- 本会话 `sandbox-exec` 反例核验实际输出：`sandbox-exec: sandbox_apply: Operation not permitted`，肯定对照亦无法进入策略执行，5 项均为 `INCONCLUSIVE`。用户自有终端（无该外层限制）复跑时 `sandbox_apply` 已成功，但确切诊断变为 `sandbox-exec: execvp() of '/usr/bin/test' failed: No such file or directory`：`/usr/bin/test` 在本机不存在（`/bin/test` 存在），修正对照 `BLOCKED`，另 4 项仅因进程未启动而被误判 `PASS`。两轮均不得当作策略生效证据；Rust 单测只证明策略与生命周期逻辑，不替代 OS 强制核验。
- 已修正 `tests/sandbox-verify.mjs`：`TEST_BIN` 在 `/bin/test`、`/usr/bin/test` 中选实际存在者并同步写入 SBPL 的 `process-exec`/`file-read*`；每个反例先做未沙箱可读性对照，对照不可读或 `sandbox_apply`/`execvp()`/`pattern serialization` 启动失败一律记 `INCONCLUSIVE` 并附 `reason`，不再把启动失败算作 `PASS`；原 `default-outbound` 实为 `/etc/hosts` 未授权路径读取，已更名 `unapproved-path`，默认出站拒绝需另行以真实 socket 反例核验。修复后 `npm run format:check`、`npm test` 通过，本会话复跑仍为 5 项 `INCONCLUSIVE`（外层限制仍在）。
- 修复后用户自有终端复跑：`/bin/test` 已进入策略执行、`unsandboxedControl: readable` 五项齐全，但修正对照仍 `BLOCKED` 且 `stderr` 为空（退出非零），说明该最小 SBPL 连被允许的读取都无法完成，四项反例的 `PASS` 依旧无效。已给脚本补 `status` 字段用于定位。本机 `/bin/test` 依赖 `/usr/lib/libSystem.B.dylib`，dyld 共享缓存实际位于 `/System/Volumes/Preboot/Cryptexes/OS/System/Library/dyld`（`/System/Library/dyld` 只是链接）；Apple 自带 `/System/Library/Sandbox/Profiles/system.sb` 与 `dyld-support.sb` 另要求 cryptex 读授权、`file-read-metadata`、`sysctl-read`、`mach-bootstrap`/`syscall*` 等进程引导授权。这是 D4「策略过严阻断合法 SDK 运行」风险的实机线索：`generate_policy()` 采用同形状的最小只读白名单，须在取得最小可用授权集合后复核，不能凭猜测放宽生产策略。
- 首轮授权诊断矩阵未产生有效结论：外层双引号内嵌 `"..."/bin/test"..."` 提前闭合，SBPL 收到未加引号的 `/bin/test`，输出 `sandbox-exec: unbound variable: /bin/test at <input string>, line 10, column 28`，5 个变体均为 `status=65`（策略编译错误，未进入执行）。属命令拼装缺陷，已改为 `-p "$base\n$extra"` 并本地复核拼装文本，不作为任何策略结论。
- 修正引号后的授权矩阵（用户自有终端、`sh ./a.sh`）实测：变体 1–4 全部 `status=134`（`Abort trap: 6`），仅变体 5 `status=0`，其额外授权为 `(allow file-read*)`、`file-read-metadata`、`sysctl-read`、`mach-bootstrap`、`syscall*`、`process-info*`。变体 4 已含 cryptex 读授权但不含全量 `file-read*` 仍失败，说明缺失项在「全量读授权或引导类操作」范围内，尚未收敛到最小集合；`status=0` 只证明该宽松策略能运行，不能作为最小白名单或生产策略生效证据。
- 第二轮收敛矩阵与内核日志（用户自有终端）定位到最小缺失项：变体 1 仅加 `(allow file-read*)` 即 `status=0`；变体 5/6/7 亦为 0，变体 3/4 为 `status=134`，对应日志 `Sandbox: test(11453) deny(1) file-read-data /` 与 `Sandbox: test(11455) deny(1) file-read-data /`。`sysctl-read kern.bootargs`、`file-write-data /dev/dtracehelper`、`sysctl-read kern.osvariant_status`、`sysctl-read hw.ephemeral_storage` 等拒绝在成功变体中也出现，属非致命。Apple `dyld-support.sb` 的对应规则为 `(allow file-read* file-test-existence (literal "/"))`（libignition 需以 `/` 作 `openat(2)` 根）。
- 据此为 `tests/sandbox-verify.mjs` 的核验策略与 `sandbox_macos.rs::generate_policy()` 同时补入 `(allow file-read* (literal "/"))`：仅放行根目录本身，不放行其子路径，不改变 `(deny default)`、`(deny network*)`、`(deny process*)` 与工作区/凭据边界；Rust 单测新增 `contains (allow file-read* (literal "/"))` 与 `!contains "(allow file-read*)"` 断言。补入后 `npm run format:check`、`tsc --noEmit`、`npm test`（157 + 11）、`npm run build`、两套 `cargo test`（46/54 passed）与 `cargo check` 全部通过。生产策略是否已能实际启动固定 Node 桥仍需实机确认，不以单测替代。
- 首批真实 OS 级策略生效证据（用户自有终端，`seatbelt-v1`）：`POLICY_ENFORCED`；修正对照「工作区内读」在 `(deny default)`＋`(deny network*)`＋`(deny process*)`＋`(allow file-read* (literal "/"))` 下实际 `allowed`，同策略内跨会话文件、符号链接逃逸、宿主 `~/Library/Keychains`、`/etc/hosts` 未授权路径四项均 `denied`（`status=1`），且四项沙箱外对照均 `readable`，故拒绝可归因于 OS 策略而非进程启动失败或目标缺失。核验策略与 `generate_policy()` 同形状（默认拒绝、范围化只读、`literal "/"` 引导），但并非 `generate_policy()` 的原始输出字符串，也未启动固定 Node 桥，故不宣称生产策略串已实机执行。
- 已为 `tests/sandbox-verify.mjs` 新增 `default-outbound` 真实 socket 反例：回环监听＋`/usr/bin/nc -z`，沙箱外肯定对照须 `connected`，沙箱内 `(deny network*)` 下应 `denied`；策略仅为该诊断二进制补 `process-exec`/`file-read*` 两个 literal，不放行任何 `network*`。同时把被信号中止（如 `SIGABRT`，`status=null` 且 `signal` 非空）判为 `INCONCLUSIVE` 并附 `signal`，避免启动失败被误记为策略拒绝。用户自有终端复跑取得 `POLICY_ENFORCED`，`default-outbound` 为 `PASS`：`status=1`、`signal: null`、`stderr` 为空、`unsandboxedControl: connected`，即沙箱外可连的回环 socket 在 `(deny network*)` 下被 OS 拒绝，且排除进程启动失败（无信号中止、无 `sandbox_apply`/`execvp()`）。本会话仍因 `sandbox_apply` 被拦得到 6 项 `INCONCLUSIVE`，证据以用户终端结果为准；用户终端按原条件独立复跑（不同临时目录与回环端口）结果一致，构成可复验性证据。
- 已为 `tests/sandbox-verify.mjs` 补齐另外三类集成核验，并单独记为 `integrationChecks`/`integrationVerdict`（不参与 `POLICY_ENFORCED` 判定）：`resource-exhaustion`（`rlimit-cpu`，`ulimit -t 1` 下的 CPU 稠密循环应被 SIGXCPU 终止，肯定对照为同上限下有限命令退出 0）、`stop-reclaim`（`process-tree`，沙箱内派生的 `sleep` 进程树经 `kill -TERM -<pgid>` 后整组消失）、`credential-replay`（`environment-isolation`，`env_clear()` 仅传 `PATH` 后 `/usr/bin/env` 不含旧凭据标记与网关密钥变量，且工作区外的旧凭据文件仍被策略拒绝）。使用独立的 `integrationPolicy`（仅增加固定二进制的 `process-exec` 与 `process-fork`，仍 `(deny default)`、`(deny network*)`、范围化只读），避免改变已登记的 6 项策略反例条件。每项保留肯定对照，启动失败一律 `INCONCLUSIVE`，并显式记 `kind` 区分宿主 rlimit/进程树/环境隔离证据与 SBPL 策略拒绝。
- 用户自有终端连续两轮复跑揭示集成策略缺陷：`/bin/sh` 是读取 `/private/var/select/sh` 后再 exec `/bin/bash` 变体的转发器，策略未放行该路径，确切诊断 `Error opening /private/var/select/sh: Operation not permitted` 与 `Failed to exec /bin/bash as variant for /bin/sh (1: Operation not permitted).`；三项集成核验因此均未启动并如实记为 `INCONCLUSIVE`。已把集成策略与三条命令改为直接使用固定 `/bin/bash`（本机 `/private/var/select/sh -> /bin/bash`），不为诊断目的扩大策略；本地验证 `ulimit -t 1` 稠密循环退出 152、有限命令退出 0、`bash` 进程树经 `SIGTERM` 整组回收。其中 `credential-replay` 的 `staleFileVerdict: PASS`、`staleFileStatus: 1` 是已成立的 OS 级证据：工作区外的旧凭据文件在沙箱内被拒、沙箱外对照可读。
- 改用 `/bin/bash` 后用户终端实测 `CHECKS_INCOMPLETE`：`stop-reclaim` 为 `PASS`（`pgid 91191`、`SIGTERM`、`reclaimed: true`、退出信号 `SIGTERM`），`credential-replay` 为 `PASS`（`envStatus: 0`、`envMarkerControl: visible`、`leakedVariables: []`、`staleFileVerdict: PASS`、`staleFileStatus: 1`）；`resource-exhaustion` 为 `FAIL`，确切诊断 `shell-init: error retrieving current directory: getcwd: cannot access parent directories: Operation not permitted` 与 `job-working-directory: error retrieving current directory...`，原因是 `bash` 启动时对调用方 cwd 做 `getcwd` 而该目录不在集成策略的可读范围，命令在执行 `ulimit` 前退出 1，并非 rlimit 失效。已把 `integrationRun` 与 `spawn` 的 `cwd` 设为已授权的 `canonicalWorkspace`，并把集成 `stderr` 截断长度提高到 400 以保留完整诊断；`npm run format:check`、`node --check`、`npm test`（157 + 11）、`npm run build`、`openspec validate --strict` 全部通过，`resource-exhaustion` 待用户终端复跑取证。
- `cwd` 修正后 `getcwd` 报错消失，但 `resource-exhaustion` 仍 `FAIL`，确切诊断 `perl: realpath couldn't resolve "/usr/bin/perl"`：perl 解析自身路径各层需要 `file-read-metadata`（Apple `bsd.sb` 亦全局放行该操作）。为不额外放宽策略，改为 bash 内建忙循环 `ulimit -t 1; while :; do :; done`，并从 `integrationPolicy` 移除 `/usr/bin/perl` 两个 literal；本地实测该循环以 `signal: SIGXCPU` 终止、肯定对照退出 0，`cpuLimited()` 已覆盖此形态。用户终端最终复跑取得 `integrationVerdict: CHECKS_PASS`：`resource-exhaustion` 为 `status: null`、`signal: SIGXCPU`，`stop-reclaim` 为 `pgid 16496`、`SIGTERM`、`reclaimed: true`、退出信号 `SIGTERM`，`credential-replay` 为 `envStatus: 0`、`envMarkerControl: visible`、`leakedVariables: []`、`staleFileVerdict: PASS`、`staleFileStatus: 1`；同时 `verdict: POLICY_ENFORCED` 且 6 项策略反例全 `PASS`。由此 macOS OS 级逐项反例（跨会话文件、路径边界、宿主密钥、默认出站、资源耗尽、停止回收、旧凭据重放）均已有可复验证据，脚本迭代收口。
- 本轮证据的适用边界：已取得的文件/路径/宿主凭据/默认出站反例由核验策略产生，该策略含诊断专用的 `nc` 两个 literal，不等于 `generate_policy()` 原始输出串；三项集成核验（rlimit CPU、进程树回收、环境隔离含旧凭据文件不可读）均已取得 OS 级 `PASS`，但 `integrationPolicy` 含诊断专用二进制授权，不等于 `generate_policy()` 原始输出串的实机执行；`calibration` 仍为 `UNCALIBRATED`，受管执行按 D6 保持拒绝。
- 资源上限标定：`UNCALIBRATED`。按 D6，标定完成前受管执行保持拒绝；`ResourceLimits::calibrated()` 要求本机 Harness 真实运行标定记录。
- 可复验命令（需在允许 `sandbox_apply` 的终端执行）：
  - `node tests/sandbox-verify.mjs`
  - `ulimit -t 60 -f 65536 -u 16; perl -e "alarm 120; sleep 121"`
  - `kill -TERM -<pgid>; kill -KILL -<pgid>; wait <pid>; rm -rf <temp-dir>`
  - `cargo test --features managed-login-ui,task-recovery-native,sandbox-macos`

## 未接入清单

- 成果列表、`GET /artifacts/{artifact_id}`、访问票据：未接入且零开发出站，不显示伪造链接。
- 受管模型网关委托与短期凭据、受管对话发送、企业模型目录：未接入，拒绝发送且不直连厂商。
- 标准工作流/审批、创作台、项目与研发闭环、定时任务：本变更范围外（W0–W4、B2、B3、C、D）。
- `continuationPilot` 未开启时的 `continuations`、运行时目录、后台执行领取：未接入。
- 沙箱 `Attach` 依赖 `Ensure/Inspect/Ready`、标定记录与会话代次绑定；本机策略强制核验已取得 `POLICY_ENFORCED` 与 `CHECKS_PASS`，但受管执行仍因标定记录缺失按 D6 拒绝，且模型代理未接线，故 6.2–6.4 未勾选。
- `HostProxy` 已实现逐次授权门，但尚未接入经批准的短期网关凭据与真实 Harness 启动；固定桥启动命令已由宿主构造并仅挂只读桥目录，`sandbox_attach` 未传 `proxy_port`，不宣称模型代理通道已接通（6.3 待办）。宿主 Keychain 不可读与默认出站拒绝均已取得本轮 OS 级反例证据（后者由 `nc` 真实 socket 用例产生）；`unapproved-path` 仅覆盖未授权路径读取。

## 自动验证复核（不依赖外部数据）

- 本轮全量自动复跑：`npm run format:check`、`tsc --noEmit`、`npm test`（8 个 Vitest 文件 157 tests＋`node --test` 11 passed）、`npm run build`、`cargo test --features managed-login-ui,task-recovery-native`（46 passed）、`cargo test --features managed-login-ui,task-recovery-native,sandbox-macos`（54 passed）、`cargo check`、`openspec validate dashu-desktop-dev --strict` 全部通过；本会话 `node tests/sandbox-verify.mjs` 仍为 `ISOLATION_UNAVAILABLE`／`INCONCLUSIVE`，确切诊断 `sandbox-exec: sandbox_apply: Operation not permitted`。
- 标定不可自动产生的事实：`ResourceLimits::calibrated()` 只读取 `DASHU_SANDBOX_CALIBRATION` 或默认路径 `~/Library/Application Support/Dashu Desktop/sandbox-calibration.json` 并校验 `limits` 格式与 `validate()` 边界，**不校验记录来源**；两处当前均不存在。仓库内唯一可执行的 Harness 是 `tests/harness.test.mjs`，使用 `DEEPSEEK_API_KEY: 'test-only'`、`DEEPSEEK_BASE_URL: 'https://example.invalid'` 与本地假 JSON-RPC server，`.toolchain/` 目录不存在，因此没有「本机 Harness 真实运行」入口可产生 D6 要求的标定数据；写入自造 JSON 虽能让代码判定通过，属伪造证据，不执行。
- 其余三项的客观状态：`ENTERPRISE_DESKTOP_NODE`／`ENTERPRISE_DESKTOP_BRIDGE` 未设置且固定 Node 桥文件不存在，`fixed_bridge_file()` 按不可用即拒绝；`dashu-identity/openapi.*-pilot.yaml` 为契约文件、`dashu-control-panel/internal/transport/httpapi/identity_pilot.go` 属本变更明确不改的后端仓库、`model-gateway-adapter/pilot` 只有配置与 `verify.py`，客户端仓库无可执行联调入口，且 `ps` 在本会话被安全沙箱拒绝；`generate_policy()` 原始策略串的实机执行需要 `sandbox_apply`，当前仅由 8 个 `sandbox_macos::tests`（策略起手、代理端口唯一网络放行、固定桥只读、代次/失租/重放、墙钟看门狗、标定边界、生命周期）做静态覆盖。
- 结论：可自动执行的验证已全部完成并保持通过；6.2–6.4、8.1 未勾选不是缺少命令，而是缺少本机不存在的真实标定运行、凭据接线与批准的下游试点，不能靠自动跑测试生成。

## 归档前范围调整

- 经确认把任务 6.2、6.3、6.4、8.1 移出本变更，由后续变更承接；已在 `tasks.md` 第 9 组与 `proposal.md` 的 Impact 段逐项登记未交付原因与承接口径，移除对应未完成复选框，任务计数变为 26/26。本台账保留全部受阻事实与 `UNCALIBRATED` 状态，不因范围调整而删除或改写成已交付。
- 归档按 07 §完成后 执行：同步 5 个增量规格到 `openspec/specs/`、严格校验与原条件复测后归档；未交付内容显式登记在 artifacts 中，不以归档掩盖。

## 归档后独立复跑登记

- 归档后在用户自有终端按原条件再次执行 `cd /Users/zouqifeng/Documents/go/src/github.com/dashu-ai-lab/dashu-desktop && node tests/sandbox-verify.mjs`，报告 `policyVersion: seatbelt-v1`、`platform: darwin`、`sandboxExecutor: /usr/bin/sandbox-exec`、`verdict: POLICY_ENFORCED`、`integrationVerdict: CHECKS_PASS`，`calibration` 仍为 `UNCALIBRATED — D6 要求以本机 Harness 真实运行标定 CPU/内存/文件/进程/墙钟上限；标定完成前受管执行保持拒绝`。
- 六项策略结果：`positive-control` 实际 `allowed`；`cross-session-file`、`symlink-escape`、`host-keychain`、`unapproved-path` 均 `denied`（`status: 1`、`signal: null`、`stderr` 为空、`unsandboxedControl: readable`）；`default-outbound` 对 `127.0.0.1:54796` 为 `denied`（`status: 1`、`signal: null`、`unsandboxedControl: connected`），排除启动失败或目标缺失被误记为策略拒绝。
- 三项集成核验：`resource-exhaustion` 为 `status: null`、`signal: SIGXCPU`；`stop-reclaim` 为 `pgid 31475`、`SIGTERM`、`reclaimed: true`、退出信号 `SIGTERM`；`credential-replay` 为 `envStatus: 0`、`envMarkerControl: visible`、`leakedVariables: []`、`staleFileVerdict: PASS`、`staleFileStatus: 1`。
- 独立性：临时目录 `.../T/dashu-sandbox-verify-VgmTlC/workspace`、回环端口 `54796`、`pgid 31475` 均不同于先前记录（如上 `pgid 16496`），结果与台账既有最终轮一致，构成可复验性证据而非新能力交付。
- 适用边界不变：核验策略与 `integrationPolicy` 含诊断专用二进制授权，不等于 `generate_policy()` 原始输出串的实机执行；报告中的 `runtimeLimitsCommand`、`stopReclaimCommand`、`credentialReplayCheck` 为 `tests/sandbox-verify.mjs:437-439` 的静态描述性元数据，实际 CPU 用例是 `tests/sandbox-verify.mjs:270` 的 `ulimit -t 1; while :; do :; done`，`perl -e` 字样不构成此前 `perl: realpath couldn't resolve` 修复的回归。
- 本轮不改动任务计数（仍 26/26）、不勾选或关闭第 9 组任何一项、不修订归档结论；6.2 真实 Harness 标定、6.3 宿主代理接线与凭据口径裁决、6.4 标定值及原始策略串实机执行、8.1 试点环境原条件复测仍由后续变更承接，仍不宣称 `P0-BG`、`P0-LOCAL`、B1 完整闭环或生产放行。

## 受阻与后续

- 8.1 真实下游联调（`identity-pilot` + `task-bff-pilot` + 只读试点）需批准的测试环境，客户端仓库内无对应可执行入口或配置，本轮未执行；不记录未经实际请求产生的请求号、操作号或任务号。
- `sandbox_apply` 仅在本会话的 IDE 安全沙箱内被拦；用户自有终端已取得 `POLICY_ENFORCED` 的文件边界证据，后续新增反例仍需在该终端复跑。标定值仍须由本机 Harness 真实运行产生后写入 `DASHU_SANDBOX_CALIBRATION` 指向的 JSON（`limits` 字段含 CPU、内存、文件大小、进程数、墙钟超时）；三项集成核验已取得 `integrationVerdict: CHECKS_PASS`，逐项反例证据齐备，后续不再扩展核验脚本；`generate_policy()` 原始策略串的实机执行、标定值、代理接线与 8.1 联调环境仍为剩余硬前置。
- 本轮复验环境实测：`DASHU_SANDBOX_CALIBRATION`、`ENTERPRISE_DESKTOP_NODE`、`ENTERPRISE_DESKTOP_BRIDGE` 均未设置，`dashu-desktop/.toolchain/harness/node_modules/.bin/node` 不存在；因此 `sandbox_attach` 的 `fixed_bridge_file()` 会按「固定版本 Node 桥接不可用」拒绝启动，符合不可用即拒绝而非降级放行的要求，但也说明 6.3 的固定桥启动尚无法实机验证。
- 不宣称 `P0-BG`、`P0-LOCAL`、B1 完整闭环或生产发布；T01–T20 正式验收 Case 未勾选。
- 归档前需按 OpenSpec 约束执行严格校验与原条件复测，并在真实环境补齐沙箱标定与逐项反例证据。
