# Tasks

> 范围与门禁：按[提案](proposal.md)、[设计](design.md) 与 5 个既有[能力增量规格](specs/knowledge-host-assembly/spec.md) 完成 `dashu-knowledge` 全宿主开发收口；每完成一组须运行该组对应 Go 测试与 `openspec validate dashu-knowledge-dev --strict`；候选默认关闭、`KN-G1`–`KN-G5`／`KDB-*`／`P0-14-*`／`REL-11/12` 台账不因代码交付提级，静态校验、隔离测试与严格校验不作联签、真实联验或生产放行证据；未通过、未测试或阻塞的适用项不得勾选完成。

## 1. 静态基线、冲突台账与可复验入口

- [x] 1.1 按 [KNDH-05](specs/knowledge-host-assembly/spec.md) 与 D10 建立六类冲突台账（归属／方案命名与目录／协议／门禁／历史证据／版本状态），逐条写登记内容、默认阻断、责任域与所需证据，并单列 SQL 命名裁决、主分册 §3 失效链接、§5「未合并」现状、附件 §6.1 `400003` 缺项与两个空目录；验证仓内可检索到 6 类条目，且 `dashu-document` 正式方案、API 分册、附件、02 规范、`openapi.knowledge-v1-review.yaml`、`database/knowledge/schema.sql` 与 `openspec/specs/` 主规格无静默改写 diff。
- [x] 1.2 按 [KNDH-05](specs/knowledge-host-assembly/spec.md) 建立 `GATE_PENDING` 与候选开关清单（`KN-G1`–`KN-G5`、`KDB-Q1/Q2/Q4/Q7`、`KDB-G1`–`G5`、`P0-14-*`／`P1-14-*`／`REL-11/12`、10 项上下文候选、`task-materials` 交接候选、收费检索模型路线与试点常量）；验证默认关闭断言测试通过、无候选路由注册、无条目被提级。
- [x] 1.3 记录开发线基线：运行 `go test ./... -count=1`、`go vet ./...`、`go test -race ./...` 与 `openspec validate dashu-knowledge-dev --strict`，把输出、本机 Go 版本、跳过用例与缺失夹具写入证据台账；验证四项命令结果齐全、阻塞项单列，不以 `t.Skip` 当作通过。
- [x] 1.4 按 [KNDH-06](specs/knowledge-host-assembly/spec.md) 复核 `scripts/check_go_quality.py` 的 `gofmt`、≤120 列、函数 ≤80 行、简体中文有效注释 ≥30%、具名常量、表驱动 `t.Run`、禁用 `gomonkey` 与分层红线规则，并补 `production` 装配与空目录收敛后的检查范围；验证脚本在故意注入的反例上非零退出、在基线代码上通过。

## 2. `production` 组合根、分层收敛与候选开关

- [x] 2.1 按 [KNDH-01](specs/knowledge-host-assembly/spec.md) 与 D2 在 `cmd/knowledge` 保持 `Load()`／`Validate()`／`assemble()` 单一组合根并新增 `production` 装配分面与 `--check-config` 式可复验入口，强制校验宿主受众、13 项逐操作动作映射、外部与权威基址、DSN 最小角色、超时与候选开关；验证缺任一项时带已登记错误码与描述拒绝启动，且不回落演示身份、固定凭据或全量失败关闭桩。
- [x] 2.2 按 [KNDH-01](specs/knowledge-host-assembly/spec.md)／D3 把 `authority.FailClosed` 收敛为「权威未签认」的独立隔离降级分面，装配分面判定与默认关闭断言表驱动化；验证 `production` 装配不注入桩、隔离分面仍能证明全部反例失败关闭，且「装配可用」不改写台账状态。
- [x] 2.3 按 [KNDH-04](specs/knowledge-host-assembly/spec.md) 与 D9 收敛或清理 `internal/transport` 与 `internal/infrastructure/postgres` 空目录，补 `cmd → application → domain → infrastructure`/`*-access` 单向依赖与知识访问零数据库凭据的架构红线测试；验证反向依赖、数据库驱动进领域、生产装配含 Mock/示例数据三类反例使断言按预期失败。
- [x] 2.4 按 [KNDH-02](specs/knowledge-host-assembly/spec.md) 与 D8 保持 `Catalog` 13 项无重复私有路由，两项迁移操作常开、`MountContext`／`MountMaterials` 受两个开关控制且默认 `false`；验证默认启动仅两项可达、显式开启后 13 项按方法和路径去重、无公开 `/api/v2` 路由与模块独立监听，且 `catalogErrors()` 断言通过。
- [x] 2.5 按 [KNDH-04](specs/knowledge-host-assembly/spec.md) 补 64 KiB 请求体、10 秒截止、类内/跨类条数上限分开量测与多上限同时命中显式报错的表驱动用例；验证超限与组合命中反例返回已登记错误码，不静默截断必需材料、不把故障投影为空页。

## 3. 权威端口接线与候选坐标

- [x] 3.1 按 [KNDA-01](specs/knowledge-access-api/spec.md) 与 D3 逐项实装 `BindingAuthority`、`ResourceAuthority`、`CitationProjection` 及 `Verify`／`ConsumeApproval`／`VerifySourceRevision`／`VerifyBinding`／`CurrentPolicy`／`Facts` 窄端口适配器，坐标与逐操作受众/动作经配置注入、`default: DENY`；验证任一端口未登记或不可核验时只返回已登记依赖错误，不返回空集合、索引结果或旧缓存。
- [x] 3.2 按 [KNDH-03](specs/knowledge-host-assembly/spec.md) 与 D4 复核 `identity.Client` 的受众、服务身份、环境、精确动作、`X-Task-Delegation` 验真与 `401001`／`401002`／`403001`／`503002`／`502001`／`504001` 映射、401 带 `WWW-Authenticate: Bearer`；验证错受众、过期、缺委托、上游不可用与错误原文不外传，且验真路径仍登记为候选坐标。
- [x] 3.3 按 [KNDA-03](specs/knowledge-access-api/spec.md) 与 D4 复核 `ragflow.Client` 锁定配置注入、`/api/v1/retrieval` 每组一次召回、`BilledModel` 拒绝启用与坏响应/超时映射；验证阈值 0.2、权重 0.7/0.3、候选窗口 20 仅作具名试点初值、无厂商字段透传、无长期密钥或员工令牌入库。
- [x] 3.4 按 [KNDA-01](specs/knowledge-access-api/spec.md) 补权威坐标缺失、故障与降级分面切换的表驱动 `t.Run` 测试（主路径/失败/边界/并发）；验证 `faultOr` 只接受已登记码、`production` 与隔离分面互不串用，且 `go test -race ./...` 覆盖并发装配路径。

## 4. 检索与精确引用复核链路

- [x] 4.1 按 [KNDA-01](specs/knowledge-access-api/spec.md)／[KNDA-02](specs/knowledge-access-api/spec.md) 与 D5 接通「认证 → 可信锁版绑定 → 源 ACL 与授权文档集合 → 组合资格 → 每组一次原生召回 → 返回前逐条复核 → 原窗口补位 → 最终 `limit`」；验证自报 `resource_ids` 作版本凭证、错版 `404001`、不兼容 `400003`、能力不可核 `503003`、ACL 故障 `503002`、确证空集合零召回六类反例。
- [x] 4.2 按 [KNDA-02](specs/knowledge-access-api/spec.md) 与 `KNA-04` 落地引用读回每次在线核验资源权限、当前文档 ACL 与原精确版本；验证撤权、失效、错版 `404001`、依赖故障 `503002`／`503003`，不返回旧摘录、不以当前版替换、不重新召回且不泄露隐藏对象。
- [x] 4.3 按 [KNDA-03](specs/knowledge-access-api/spec.md) 验证收费出站关闭与诊断脱敏：请求或配置不接收厂商密钥/费用预算字段，出站意图已登记且结果未知只按原调用标识与输入摘要查证，不换键重发、不重跑已提交节点；验证结构化日志与诊断不含查询原文、摘录、令牌、委托或凭据，且可由 `X-Request-ID` 定位结论。
- [x] 4.4 以 `openapi.knowledge-v1-review.yaml` 为只读基准做两项路径、请求/响应字段、错误码与公开投影的静态核对，并把核对结果与差异写入本组证据文件；验证无旧 Governance 字段/别名、无自造错误码，且评审稿正文无改写。

## 5. 上下文解析与九项维护在线验权

- [x] 5.1 按 [KNDR-01](specs/knowledge-context-resolve/spec.md)／[KNDR-02](specs/knowledge-context-resolve/spec.md) 与 D6 接通类别启用配置、可信绑定、逐类限权、当前策略修订与最早期限；验证未启用 `403001`、缺绑定或错版 `404001`／`503003`、授权依赖 `503002`／`503003`、非法类别 `400003`、无部分成功与不把故障当合法空，且未选类别的调用计数为 0。
- [x] 5.2 按 [KNDR-02](specs/knowledge-context-resolve/spec.md) 验证 `KNOWLEDGE` 经同进程 `KnowledgeBridge` 复用、HTTP 回环计数为 0、`ContextItem` 必带 `citation_id`、`ref.digest` 与 `content_digest` 不互代、响应无 `Location`／`manifest_id`／游标/清单，且打开、注入、换接收人或恢复沿原引用在线复核。
- [x] 5.3 按 [KNDM-01](specs/knowledge-context-maintenance/spec.md) 接实 `approval_ref` 绑定与批准消费未知查证、可信源失效独立分支；验证绑定不匹配 `400003`／`403001`、不自动提升个人范围、自报 `source_event_id`／错修订／乱序重放被拒且不绕开条件写与在线验权。
- [x] 5.4 按 [KNDM-02](specs/knowledge-context-maintenance/spec.md) 接实原键幂等、单个带双引号强 `If-Match`、内容/失效互斥与版本同事务切换；验证同键同参原回执、同键异参 `409002`、缺头 `400002`、弱标签/通配符/列表 `400003`、失配 `412001`、提交未知只按原键查证，且撤权或失效后详情/列表返回 `404001` 不泄露历史正文。
- [x] 5.5 按 D6 补本组表驱动 `t.Run` 与 `go test -race ./...` 并发用例（版本切换竞态、批准重放、源事件乱序、撤权后重放），并把调用计数与 0 业务写入断言写入测试报告；验证组内全部测试通过且候选开关仍默认关闭。

## 6. 三表事务、恢复对账与隔离联调

- [x] 6.1 按 [KNDP-01](specs/knowledge-context-persistence/spec.md) 与 D7 核对 `database/knowledge/schema.sql` 仍为「评审稿、非冻结」且三表/字段中文注释/约束/索引/0 FK 计数不变，SQL 入口唯一 `schema.sql`；验证静态计数与逐字段注释 0 缺漏、无 `<库名>.sql` 别名、无 DDL 正文改写、不执行生产初始化或回填。
- [x] 6.2 按 [KNDP-01](specs/knowledge-context-persistence/spec.md) 在 `production` 装配下接通 `contextstore` 的作用域组合键、唯一当前版本、`CONFIRMED` 回执、规范化 `request_digest` 与最小审计意图同事务；验证并发纠正只生成一条新当前版本、历史行不覆盖、失败事务整笔回滚，且 `go test -race ./...` 覆盖该竞态。
- [x] 6.3 按 [KNDP-02](specs/knowledge-context-persistence/spec.md) 补清理前导索引与 `state`/`invalidated_at`/`expires_at`/`created_at` 条件同序的代表性 `EXPLAIN` 核对、恢复独立权威对账至当前水位与缺口范围不可读反例；验证索引命中、0 新增表、旧正文不复活，不把隔离空库结果写成生产同条件复测。
- [x] 6.4 按 [KNDP-02](specs/knowledge-context-persistence/spec.md) 与 D12 提供可重复的隔离 PostgreSQL 联调入口并标注四级证据；验证缺 `KNOWLEDGE_TEST_POSTGRES_DSN` 或独立对账权威时精确登记阻塞与证据等级，不以 `t.Skip`、单测或静态核对冒充正式验收。

## 7. 公共线规、带码错误与 Go 质量门禁

- [x] 7.1 按 [KNDH-03](specs/knowledge-host-assembly/spec.md) 与 D9 统一三字段信封、已登记六位码 + 可安全展示描述、`floor(code/1000)==HTTP`、失败 `data:null`；验证层间 `error` 沿用 `internal/platform/specconst.Fault`、传输层只取码映射不猜码、无第二套错误框架，且 `503002` 不写成 `403001`。
- [x] 7.2 按 [KNDH-03](specs/knowledge-host-assembly/spec.md) 补 `X-Request-ID`／`Cache-Control: no-store`／`Content-Type`、W3C `traceparent`／`tracestate` 接续与重建、405 无正文 + `Allow`、`429`／`503` `Retry-After` 的表驱动用例；验证伪造请求号与不可信追踪头不参与身份、授权或幂等判定。
- [x] 7.3 按 [KNDH-06](specs/knowledge-host-assembly/spec.md) 与 D12 跑通 `gofmt`、静态检查脚本、`go test ./... -count=1`、`go vet ./...`、`go test -race ./...` 与 `openspec validate dashu-knowledge-dev --strict`；验证六项输出齐全、行宽/函数长度/注释比例/具名常量/表驱动断言达标，且缺项或失败不得合并。

## 8. 集成核验与门禁移交

- [x] 8.1 按 D5–D9 做跨组集成核验：13 项目录与候选开关、`production` 装配与降级分面、检索/引用/解析/维护的权威链、三表事务与带码错误的联合断言；验证 `go test ./... -count=1`、`go test -race ./...` 与静态检查在组合场景下不出现级联回归，且无公开路由或第二套错误框架。
- [x] 8.2 按 [KNDH-05](specs/knowledge-host-assembly/spec.md) 与 D10 复核六类冲突与 `GATE_PENDING` 台账、SQL 命名裁决、试点常量与候选坐标标注、候选默认关闭、`production` 装配不等于放行、正式文档与主规格无改写；验证台账仍为 `GATE_PENDING`、无条目被提级或勾选。
- [x] 8.3 按 [KNDH-06](specs/knowledge-host-assembly/spec.md) 输出合并所需变更 ID、5 个增量规格链接、`openspec validate dashu-knowledge-dev --strict` 输出、四级证据标注与阻塞清单；验证 `openspec status --change "dashu-knowledge-dev"` 显示全部制品完成，且静态校验、隔离联调与严格校验不写成联签、真实联验或生产放行证据。

## Workflow follow-up

- 评审通过后按 `/opsx:apply dashu-knowledge-dev` 实施；实施中范围变化先更新 OpenSpec 制品。
- 合并前给出变更 ID、规格链接、`openspec validate dashu-knowledge-dev --strict` 输出与测试证据；工具不可用记阻塞，不手工替代。
- 完成后按 `/opsx:archive dashu-knowledge-dev` 归档并核验归档结果；归档不解除 `KN-G1`–`KN-G5`、`KDB-*` 与 `P0-14-*`／`REL-11/12`，5 个增量规格不并入 `openspec/specs/`，不宣称联签、真实联验或生产放行。
