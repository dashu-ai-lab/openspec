# Tasks

> 范围与门禁：按[提案](proposal.md)、[设计](design.md) 与 6 个能力增量规格实现 `dashu-workflow-definition` 全宿主开发；每完成一组须运行该组对应 Go 测试与 `openspec validate dashu-workflow-definition-dev --strict`；候选默认关闭、`GATE_PENDING` 台账不因代码交付提级，静态校验、隔离测试与严格校验不作联签、真实联验或生产放行证据；未通过、未测试或阻塞的适用项不得勾选完成。

## 1. 静态基线、冲突台账与可复验入口

- [x] 1.1 按 [WDHA-07](specs/workflow-definition-host-assembly/spec.md) 与 D12 建立六类冲突台账（归属／命名目录／协议／门禁／历史证据／版本状态），逐条写登记内容、默认阻断、责任域与所需证据，并把迁移前 `kaiwu-workflow-definition` 的模块名、`migrations/` 旧路径、旧 DSL 结构及 02 §1／`dashu-ai-services` 拓扑引用单列；验证仓内可检索到 6 类条目且 `dashu-document` 正式方案、API 分册、两份 OpenAPI、02 规范与 `openspec/specs/` 主规格无静默改写 diff。
- [x] 1.2 按 [WDHA-06](specs/workflow-definition-host-assembly/spec.md) 建立 `GATE_PENDING` 与候选开关清单（`x-workflow-first-phase-enabled: false` 在线下架、D1–D6、`WDDB-G1/G2`、A10/A11/A12、W1 11 项与目标增量 21 项送审状态差、静态多库组合兼容性证据缺项、`DEF-TEST-01` 生产参数、§0 目标联调待验收项）；验证默认关闭断言测试通过且无候选路由注册、无条目被提级。
- [x] 1.3 记录开发线基线：运行 `go test ./... -count=1`、`go vet ./...`、`go test -race ./...` 与 `openspec validate dashu-workflow-definition-dev --strict`，把输出与本机 Go 版本、跳过用例及缺失夹具写入 `docs/evidence-baseline.md` 与 `docs/fixture-blockers.md`；验证四项命令结果齐全、阻塞项单列，不以 `t.Skip` 当作通过。
- [x] 1.4 按 [WDHA-08](specs/workflow-definition-host-assembly/spec.md) 建立 `docs/evidence-baseline.md`、`docs/fixture-blockers.md`、`docs/gate-pending.md`、`docs/conflict-register.md` 四本台账并给出「模拟／真实组件集成／隔离端到端／正式验收」四级标注口径；验证四份文档可检索到编号、证据等级、责任域与阻塞原因，且无条目被写成联签或放行结论。
- [x] 1.5 按 [WDHA-05](specs/workflow-definition-host-assembly/spec.md) 与 04 §5 提供行宽 ≤120、函数 ≤80 行、简体中文有效注释 ≥30%、`gofmt`、具名常量、表驱动 `t.Run` 与禁用 `gomonkey` 的静态检查脚本；验证脚本在故意注入的反例上非零退出、在基线代码上通过，并检查层间无裸 `errors.New`／`fmt.Errorf` 跨层上抛。

## 2. 单一组合根、分层归位与模块名

- [x] 2.1 按 [WDHA-02](specs/workflow-definition-host-assembly/spec.md) 与 D3 把 `go.mod` 模块名改为 `dashu-workflow-definition` 并同步全部 Go 导入前缀与测试硬编码断言；验证 `go test ./... -count=1` 通过且仓内不再出现 `dashu-ai-workflow-definition/internal/...` 前缀。
- [x] 2.2 按 [WDHA-01](specs/workflow-definition-host-assembly/spec.md) 收敛 `Load()`／`Validate()`／`assemble()` 单一组合根与 `--check-config` 静态校验分面，复用 TLS 1.3 双向证书、`verify-full` DSN 围栏、OTLP 与游标密钥校验并补 `production` 必需权威检查；验证缺 `deploymentAuthorities`、CA、角色围栏或秘密引用任一配置时带已登记错误码与描述拒绝启动，且 `--check-config` 明示「未连接权威、不代表已就绪」。
- [x] 2.3 按 [WDHA-02](specs/workflow-definition-host-assembly/spec.md) 建立组件目录、空间与定义、校验与封存、发布交接四模块窄端口装配点及架构红线断言；验证反向依赖、`*sql.DB` 进纯领域规则、跨领域 SQL／JOIN／共享写角色三类反例使断言按预期失败。
- [x] 2.4 按 [WDHA-04](specs/workflow-definition-host-assembly/spec.md) 复用 `internal/bootstrap` 的 `runPublications` 租约恢复与固定作用域扫描，补「某作用域故障不影响其他轮次、未知意图按原键查证、接管排除旧纪元」的表驱动用例；验证 `go test -race ./...` 覆盖并发装配与恢复循环，且取消后未确认交接不被猜测结算。
- [x] 2.5 按 [WDHA-01](specs/workflow-definition-host-assembly/spec.md)／[WDHA-02](specs/workflow-definition-host-assembly/spec.md) 补 `healthz`／`readyz` 与统一 HTTP 监听的分面测试；验证就绪接口只暴露布尔状态、不回显数据库错误，且未装配操作返回已登记依赖错误、不注册可用路由。

## 3. 32 项契约目录与公共线规

- [x] 3.1 按 [WDCA-01](specs/workflow-definition-contract-api/spec.md) 与 D4 建立覆盖 API §0 的 32 项 `(method, path, operationId, 设计评审, 目标联调, 候选开关)` 目录，区分 W1 11 项与目标增量 21 项并对照两份 OpenAPI 逐项核对；验证 33／12 处 `operationId` 匹配、状态标注齐全，且公开 §42A 11 项与三项受管适配不被用来推导内部状态。
- [x] 3.2 按 [WDCA-02](specs/workflow-definition-contract-api/spec.md) 实现首期禁用入口不注册、不授权、无旧路径／脚本／直写旁路，并核对 `x-workflow-first-phase-enabled: false`；验证 `deprecateWorkflowComponentVersion` 返回未注册路径错误、目录修订不变，且登记、读取、封存与历史精确读取不受影响。
- [x] 3.3 按 [WDCA-03](specs/workflow-definition-contract-api/spec.md) 与 D10 统一 `code`／`message`／`data` 三字段信封、异常「已登记六位码＋可安全展示描述」与 `floor(code/1000)==HTTP`；验证 `503002` 不写成 `403001`、缺条件头 `400002` 与非法格式 `400003` 分档正确，且 `registeredErrors` 内 14 个码无自行编号或纯文本 `http.Error`。
- [x] 3.4 按 [WDCA-04](specs/workflow-definition-contract-api/spec.md) 实现公共头、`401` 的 `WWW-Authenticate` 两分支、`Cache-Control: no-store` 与每入口 `X-Request-ID`／`traceparent` 重建，禁止采信请求体身份字段与代理裸身份头；验证伪造 `tenant_id`、`X-Request-ID: untrusted` 与 `X-Service-Identity` 不被采信，且 `tenant_id`／`environment_ref` 只由受信上下文决定。
- [x] 3.5 按 [WDCA-05](specs/workflow-definition-contract-api/spec.md) 实现幂等键域（原员工稳定主体＋代理服务稳定主体组合）、规范化摘要、「先验权 → 原键 → 新写 ETag」顺序、同键同参原回执、同键异参 `409002` 与原键查证；验证不同员工同键隔离、换令牌／重启不改键域、提交结果未知不换键重做且不重复推进修订。
- [x] 3.6 按 [WDCA-06](specs/workflow-definition-contract-api/spec.md) 实现严格解码（未知字段、重复键、非规范 UUID、显式 `null`、未列出查询参数）、强标签绑定资源类型／对象 ID／当前修订及草稿／空间标签分用；验证标签跨类型复用与旧键授权重放分别返回 `412001` 与原回执，不静默覆盖、不回放他人回执。
- [x] 3.7 按 [WDCA-07](specs/workflow-definition-contract-api/spec.md) 与 [WDCA-08](specs/workflow-definition-contract-api/spec.md) 落地 `DEF-TEST-01` 边界档（10,000 ms、65,536／65,537 字节、600 秒游标、7 天键保留、`limit` 默认 50 上限 100）、专用受众分离与目标／W1 线规分离；验证 65,535/65,536/65,537 字节、游标漂移、受众混用、旧 W3 两字段回执与 `workflow-node-capabilities` 旧响应五类反例被拒绝，且不补造字段、不改形历史回执。

## 4. 组件声明库、画布实例与能力批查

- [x] 4.1 按 [WCCD-01](specs/component-catalog-declaration/spec.md) 与 D5 实现 `(type, node_version)` 唯一不可变声明、`description` 独立列（1–500 字符、不计入执行摘要）与登记即发布的目录事务（`expected_registry_revision` 比较、插入、指针切换、修订推进）；验证版本占用／修订冲突 `409001` 不插入半成功条目、同键重放返回原 `201` 与 `Location`，且已发布声明不可原地改写。
- [x] 4.2 按 [WCCD-02](specs/component-catalog-declaration/spec.md) 实现声明语法 V1 的必填顶层键、JSON Schema 2020-12 对象 Schema、仅本地 `$ref`、受审 `executor` 与已注册 `rules` 键，并区分 `definition_version`／`node_version`／`schema_version`／`registry_revision`；验证未知键、外部引用、未知执行键与规则键被拒，且三个版本互不推断。
- [x] 4.3 按 [WCCD-03](specs/component-catalog-declaration/spec.md) 实现目录按 `type ASC` 分页与每页判权、游标固定目录修订、Engine `contract_digest` 精确读取及可用性的目录／处理器／环境／授权四项 `PASS/FAIL`；验证可发现但不可用仍显示原因、`sandbox_required` 推导与检查类别不符返回 `503002/503003`，修订漂移 `400003` 从第一页重读。
- [x] 4.4 按 [WCCD-04](specs/component-catalog-declaration/spec.md) 实现 `code` 节点的 `code_language`／`code`／具名 `outputs` 与 DSL `inputs` 绑定、Python3／JavaScript 双语言同一可用性、源码与语言参与摘要；验证未完成草稿可保存但校验被拒、仅单语言就绪保持 `DISABLED`、未绑定输入／缺输出声明／类型错误被拒，且源码不进日志、追踪属性或错误回执。
- [x] 4.5 按 [WCCD-05](specs/component-catalog-declaration/spec.md) 实现固定动作工具节点的工具／动作／资源版本锁定、动作 Schema 表单、常量或上游输出绑定与受管凭据引用；验证运行时切换工具／动作／凭据被拒、真实密钥不进 DSL 或调试日志，写副作用试运行未获批准或结果未知不伪造成功、不盲目重试。
- [x] 4.6 按 [WCCD-06](specs/component-catalog-declaration/spec.md) 实现节点实例字段白名单、`literal`／`var`／`object` 三选一表达式、`resource_ref` 与 `tool_action_ref` 不混填、控制边与动态出口生成、非回环图禁环及失败／时限规则；验证保存暂缺版本而封存锁精确版本并验权、未知扩展字段与伪造 `outputs` 被拒、超时按原调用标识对账不自动重发。
- [x] 4.7 按 [WCCD-07](specs/component-catalog-declaration/spec.md)／[WCCD-08](specs/component-catalog-declaration/spec.md) 与 D7 实现能力批查去重、同长度同顺序逐项吻合、代码节点独立沙箱检查、历史五类目录兼容与 1.1 图边界（深度 8、节点 500、边 2500、`mode`／`triggers`）；验证缺项／重复／错序／非法枚举收敛为 `503002/503003`，旧目录与新图混跑互不污染，跨层直连与越界规模给出 `ERROR` 且拒绝封存。

## 5. 草稿、只读校验、封存与调试门禁

- [x] 5.1 按 [WDVS-01](specs/draft-validation-seal/spec.md) 实现版本选择优先与诊断／封存意图分离；验证已知 `version_id` 不先列版本、不写草稿，`200 valid:true` 诊断不被当作封存凭据，发布准备另按确切版本详情与现时授权核对。
- [x] 5.2 按 [WDVS-02](specs/draft-validation-seal/spec.md) 实现固定编辑快照、按强 `If-Match` 保存、未完成图可保存不可封存与丢回执恢复；验证并发修改返回 `412001` 且保留本地改动，保存结果未知按原键同参查证、不重复推进修订或生成版本。
- [x] 5.3 按 [WDVS-03](specs/draft-validation-seal/spec.md) 实现同一套图／端口／变量／依赖／能力规则的只读 `ValidationResult`（`severity`、`path`、`node_id`、`message`）与问题项；验证未完成图返回 `200 valid:false` 且不写版本或回执，依赖故障返回正式依赖错误而非 `valid:true` 或空问题列表。
- [x] 5.4 按 [WDVS-04](specs/draft-validation-seal/spec.md)／[WDVS-05](specs/draft-validation-seal/spec.md) 与 D6 实现封存独立复核、原子写版本与回执、1.1 规范 DSL／`component_locks`／归因／双摘要（RFC 8785 JCS、`layout` 不计入、100 项上限、按字节序对账）；验证图错误 `409001`、同键重放原 `201`、锁漏项或类型不符被拒、101 项依赖 `valid:false` 且封存拒绝，历史 1.0 不补锁不重算。
- [x] 5.5 按 [WDVS-06](specs/draft-validation-seal/spec.md) 与 D7 落地引擎处理器与环境确认、资源权威版本与权限确认、企业上下文类别显式配置及静态多库组合证据门禁；验证缺知识域组合资格证据、能力回包缺项／错序或权威未知一律 `503002/503003` 失败关闭并登记 `GATE_PENDING`，不新增通用知识验权路由、不以目录已发布放行。
- [x] 5.6 按 [WDVS-07](specs/draft-validation-seal/spec.md) 实现 `DEBUG` 整图／单节点投影、`GRAPH`／`NODE` 范围与 `node_path` 纯值输入、材料输入拒绝、`updateWorkflowDebugAdmission` 的 `OPEN`／`CLOSED` 同准入 ID 与证据核对；验证非空 `material_refs` 受理前 `400003` 且不创建任务／快照／门禁，`CLOSED` 证据不吻合保留 `OPEN`，`202` 不关闭门禁。
- [x] 5.7 按 [WDVS-08](specs/draft-validation-seal/spec.md) 实现 `RECONCILIATION_POLICY` 专用视图与 `EXECUTION_READ/VERSION` 现时执行读权隔离；验证对账视图不返回完整 DSL／输入／布局／执行权，旧纪元缓存、证据到期与凭据混传被拒且重新在线验权，`go test -race ./...` 覆盖封存与投影并发路径。

## 6. 空间、成员与统一生命周期门禁

- [x] 6.1 按 [WDSG-01](specs/design-space-governance/spec.md) 实现个人空间唯一初始化、唯一可变草稿与空间／工作流各自修订，保持设计态无 task／attempt；验证 `ensurePersonalWorkflowSpace` 同键重放不产生第二空间、普通 GET 不初始化，切换视图或迁入不复制草稿、不覆盖历史封存。
- [x] 6.2 按 [WDSG-02](specs/design-space-governance/spec.md)／[WDSG-03](specs/design-space-governance/spec.md) 实现 `PERSONAL`／`SHARED` 边界、`ADMIN/EDITOR/RUNNER` 角色模板、成员强 ETag 写与空间修订推进、列表按 `updated_at,space_id DESC`／`member_ref ASC` 及游标绑定；验证个人空间加成员被拒、`RUNNER` 不读草稿、最后管理员保护与退出后重放仅在仍有权时返回原 `{space_id}`。
- [x] 6.3 按 [WDSG-04](specs/design-space-governance/spec.md) 实现个人到共享迁入的源转移权／目标接收权、草稿强 ETag、原 ID 归属更新与修订推进、迁入审计及目标空间依赖可授权性核对；验证目标不可授权 `409001` 不自动改绑、权威不可用 `503002/503003` 保留原意图，且不改封存快照、不迁移资源授权。
- [x] 6.4 按 [WDSG-05](specs/design-space-governance/spec.md) 与 D8 实现统一生命周期门禁的持久阻断、`OPEN` 原意图登记、多目标按工作流 ID 升序、`CLOSED` 仅凭权威终态或永久拒绝证据、两阶段独立稳定键与旧纪元排除；验证在途受理与归档双向竞争、未获齐不部分提交、超时／查无记录不释放门禁。
- [x] 6.5 按 [WDSG-06](specs/design-space-governance/spec.md) 实现空间归档前置确认、归档后默认隐藏与禁止新建／迁入／成员变更、工作流归档由发布域停用生效绑定并返回原回执与新草稿 `ETag`；验证仍有生效发布或在途试运行时持久拒绝且只给可披露阻塞类别，成功时只释放本操作门禁、不级联删除或开放自助恢复。
- [x] 6.6 按 [WDSG-07](specs/design-space-governance/spec.md) 实现原员工委托与统一权限服务在线判权、BFF 零业务表转发、对象隐藏与职责边界断言；验证权威不可用不返回列表／对象／旧回执、对象不可见 `404001`，且无写任务终态、对象授权表、活动发布绑定或批准决定的能力。

## 7. 发布意图、交接状态机与恢复

- [x] 7.1 按 [WDPH-01](specs/publication-handoff/spec.md) 实现 `RELEASE_CANDIDATE` 确切版本详情单次读回、`release_target_ref` 仅取审批原输入读回、批准绑定确切版本与计划及材料／目标／代次／权限变化重核；验证无有效引用不提交、不拼装、不走通用写入口，草稿编辑不改变待审版本。
- [x] 7.2 按 [WDPH-02](specs/publication-handoff/spec.md) 与 D9 实现有权发布员提交、与迁入及归档门禁串行检查、同事务登记意图／在途／原意图、`operation_id` 作固定下游键、双摘要核对与原材料固化；验证 `202` 只显示意图受理、生命周期在途竞争被排斥，且外部调用在事务外、不保存员工令牌。
- [x] 7.3 按 [WDPH-03](specs/publication-handoff/spec.md) 实现 `PENDING`／`RECONCILING`／`REJECTED`／`CONFIRMED` 状态机、仅 `CONFIRMED` 给 `downstream_ref` 与另查发布域生效；验证下游 `UNKNOWN`／查证失败／ID 不符不重交、仅确切版本切换且必需入口确认新代次才显示生效，持久受理与首次生效 `OPEN` 之间不提前结算。
- [x] 7.4 按 [WDPH-04](specs/publication-handoff/spec.md) 实现严格重交条件（仅 `ABSENT`、从未取得 ID、原键有效、账本窗口完整、复验授权／批准／绑定代次）、先持久标记可能已写入与接管先查证；验证已见 ID 后 `ABSENT` 不重交、委托失效或续取失败不构成永久拒绝、异步发布委托恢复未联签分支不启用。
- [x] 7.5 按 [WDPH-05](specs/publication-handoff/spec.md) 实现 `updateWorkflowPublicationAdmission` 的 `OPEN`／`CLOSED` 门禁、发布域独立提交／重试／接管／回滚与纯停用例外；验证先到 `CLOSED` 阻止迟到 `OPEN`、关闭后不得重开，坐标／证据不符或未知保留原门禁，`go test -race ./...` 覆盖并发结算。
- [x] 7.6 按 [WDPH-06](specs/publication-handoff/spec.md)／[WDPH-07](specs/publication-handoff/spec.md) 实现 `Receipt` 五类 `kind`／四类 `state`、原键恢复、已知 ID 只查原操作、未知显式待核对及职责边界／脱敏／失败关闭；验证已知 ID 重试不重取引用／不重复消费批准、部分同步不显示生效、权威不可用返回 `503002/503003` 且不透出无权标识。

## 8. 两库口径、带码错误与静态门禁

- [x] 8.1 按 [WDHA-03](specs/workflow-definition-host-assembly/spec.md) 与 D11 只读核对 `database/workflow_definition/schema.sql`（8 表）与 `database/workflow_component_catalog/schema.sql`（2 表），确认两库独立连接／角色／事务、无跨库外键与 JOIN、候选 `component_seal_block` 不入基线；验证每库恰一份 `schema.sql`、无 `<库名>.sql` 别名或第二套入口，两份 SQL 与两份 OpenAPI 无改写 diff。
- [x] 8.2 按 [WDHA-03](specs/workflow-definition-host-assembly/spec.md)／[WDHA-07](specs/workflow-definition-host-assembly/spec.md) 把 02 §1 的 `<库名>.sql` 旧入口与 `dashu-ai-services` 迁移前拓扑引用按状态清单四层分工裁决及 knowledge `C-04` 同类裁决登记为命名目录冲突；验证台账逐条给出责任域与所需证据，且正式文档正文与 `openspec/specs/` 主规格无静默改写。
- [x] 8.3 按 [WDHA-05](specs/workflow-definition-host-assembly/spec.md) 与 D10 复核 10 个 `domain.Err*` 具名哨兵与 `registeredErrors` 14 个已登记六位码的层间映射、异常「码＋可安全展示描述」与原因链不进响应正文；验证表驱动 `t.Run` 覆盖裸错误跨层上抛、跨层包装沿用原码、未知编号收敛且无第二套错误框架或跨 module 导入。
- [x] 8.4 按 [WDHA-08](specs/workflow-definition-host-assembly/spec.md) 把本组与前七组的静态检查、表驱动用例结论、缺失外部夹具与四级证据等级写入 `docs/` 四本台账并给出可重复执行入口；验证四份文档命令可原样运行、每一证据条目标注等级，缺 DSN／二进制与 arm64 同条件复测单列为阻塞而非 `t.Skip` 通过。

## 9. 质量门禁、隔离联调与门禁移交

- [x] 9.1 按 [WDHA-05](specs/workflow-definition-host-assembly/spec.md)／[WDHA-08](specs/workflow-definition-host-assembly/spec.md) 与 D14 跑通 `gofmt -l`、静态检查脚本、`go test ./... -count=1`、`go vet ./...`、`go test -race ./...`、`openspec validate dashu-workflow-definition-dev --strict`；验证六项输出齐全、行宽／函数长度／注释比例／具名常量／表驱动断言达标，并把 `go 1.24.0` 同条件复测与缺失外部夹具精确登记为阻塞。
- [ ] 9.2 按 [WDHA-08](specs/workflow-definition-host-assembly/spec.md) 与 04 §3.1 提供可重复隔离联调入口：自动隔离环境、用正式管理接口登记并回读组件／草稿／版本、补齐前置流程等待真实回执、覆盖正常／无权／撤权／过期／重复／依赖失败边界、复测与收尾；验证报告按四级证据标注且密钥、源码与敏感原文不进入文档、代码、日志或测试报告。
- [x] 9.3 对照 API §0 的 32 项目标联调状态、[状态清单](<../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>) 与 [D1–D6 签认单](<../archive/2026-12-28-workflow-definition-api-joint-contracts/design.md>) 做设计侧判据核对，输出逐项状态／差异／责任域；验证台账仍为 `GATE_PENDING`、无条目提级或勾选，静态核对不写成联签、真实联验或生产放行证据。
- [x] 9.4 按 [WDHA-06](specs/workflow-definition-host-assembly/spec.md)／[WDHA-07](specs/workflow-definition-host-assembly/spec.md)／[WDHA-08](specs/workflow-definition-host-assembly/spec.md) 复核六类冲突与 `GATE_PENDING` 台账、候选默认关闭、两库 `schema.sql` 与层间带码裁决落实、`production` 装配不等于放行、正式文档与主规格无改写；验证 `openspec status --change "dashu-workflow-definition-dev"` 显示全部制品完成、`openspec validate dashu-workflow-definition-dev --strict` 通过，且无 `GATE_PENDING` 被解除或归档前置放行声明。

## Workflow follow-up

- 9.2 当前状态：`scripts/integration_entry.py` 与 `docs/integration-report.md` 已固定可重复入口、仓内门禁 6/6 与四级证据标注；04 §3.1 要求的正式管理接口登记回读、前置流程真实回执及真实边界仍待 `WD-B01`–`WD-B07` 夹具与责任域联签齐备，按 WDHA-08 保持未勾选、`GATE_PENDING` 不销项，不以静态／隔离证据提级。
- 评审通过后按 `/opsx:apply dashu-workflow-definition-dev` 实施；实施中范围变化先更新 OpenSpec 制品。
- 合并前给出变更 ID、规格链接、`openspec validate dashu-workflow-definition-dev --strict` 输出与测试证据；工具不可用记阻塞，不手工替代。
- 完成后按 `/opsx:archive dashu-workflow-definition-dev` 归档并核验归档结果；归档不解除门禁，6 个增量规格不并入 `openspec/specs/`，不宣称联签、真实联验或生产放行。
