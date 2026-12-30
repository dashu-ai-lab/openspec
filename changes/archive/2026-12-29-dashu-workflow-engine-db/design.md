# Design

## Context

动机见 [proposal.md](proposal.md#why)。权威基准依次为[总体方案 V3.5](<../../../../01-技术方案/大树总体技术方案-正式版-V3.5.md>) §11「数据所有权及库表设计规范（强制）」、[工作流引擎技术方案 V1.0](<../../../../01-技术方案/大树工作流引擎技术方案-正式版-V1.0.md>) §5.2/§5.4/§5.6.2/§7.2/§7.3/§7.4、[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7 与归档的[两级布局裁决](<../2026-12-28-database-service-layout/design.md>)；[Engine API 正式版 V1.0](<../../../../03-接口协议/02-服务 API 分册/大树 Workflow Engine API 接口详细设计-正式版-V1.0.md>)只用于稳定标识、幂等键域、纪元／事件序号、回执与错误语义对齐，[归档索引](<../../../../归档索引.md>)与[接口评审状态清单](<../../../../03-接口协议/04-索引与台账/接口评审状态清单.md>)用于门禁状态口径。

关键现状：方案 §7.4 给出 `workflow_run`、`node_execution`、`node_invocation`、`run_event`、`run_checkpoint` 五张字段级核心模型及另存的 `run_operation`，§5.6.2 明确运行控制与节点结果归 `workflow-execution`、受保护检查点正文归 `workflow-checkpoints` 或获准对象仓；[13 库归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)把两库都登记为「现行归属明确」，正式入口为 `database/dashu-workflow-engine/workflow-execution/workflow_execution.sql` 与 `database/dashu-workflow-engine/workflow-checkpoints/workflow_checkpoint_objects.sql`。`migrations/001`–`006`、`internal/application/persistent.go`、`persistent_progress.go` 与 PostgreSQL 19 隔离库试点只作历史实现证据，不作 DDL 来源；`W1-J01` 持久围栏、§2.10–2.12 待签增量、A10 原事实读权与 §4.9C 仍待联签，九项正式接口契约冻结 0/9。

## Goals / Non-Goals

**Goals:** 给出两库归属与独立事务边界、4 组 7 张首版目标表与候选清单、目录与逐字段中文注释契约、作用域／纪元／序号不变量、事务／幂等／恢复边界、检查点对象仓与敏感数据裁决，以及五类冲突、`WEDB-Q1`–`WEDB-Q4`、`WEDB-G1`–`WEDB-G3` 的可判定登记。

**Non-Goals:** 不写业务代码、迁移脚本或初始化 DDL、不执行正式空库初始化／回填／角色重授；不新建评审目录、索引或第二套正式基线，不在统一 `database/` 根保留 `schema.sql` 旧名入口与 `<库名>.sql` 并存；不改 Engine API 契约；不签认归属、不冻结结构、不启用候选、不宣称真实联验或放行；增量规格不并入 `openspec/specs/`。本轮用户裁决把正式入口也统一为 `<库名>.sql`（Schema 名形态），并把 `check_layout.py`、13 份基线与本仓现行文档的同步纳入范围，但本工作区不含 `dashu-ai-services` 仓，故跨仓脚本与基线改名只登记[同步清单与门禁](design.md#正式入口命名约定变更2026-12-29-用户裁决)、不在此宣称已落地或已过 `extra`；各模块代码仓库 6 份 `<库名>.sql` 已按后续用户裁决改名为 `schema.sql`（仅文件名与头部注释，DDL 正文不变），本轮 doc-only 不新增业务代码。

## Decisions

### D1 单一权威与设计分层：方案定归属，SQL 定字段

只写库归属、核心关系、业务约束、事务边界与注释契约；字段类型、默认值、索引、约束名、注释正文由各库 SQL 与评审字典维护，不出现 `CREATE TABLE` 或第二份字段字典。**取舍／备选：** 按 `migrations/001`–`006`、`persistent.go`／`persistent_progress.go` 或本机试点反推库表违反[提示词](prompt.md)与规范 §1 设计分工；在设计里写逐字段字典会与 SQL 双重维护，故都不选。

### D2 两库归属与独立事务边界

`dashu-workflow-engine` 拥有 `workflow-execution`（Schema `workflow_execution`）与 `workflow-checkpoints`（Schema `workflow_checkpoint_objects`）：前者闭合运行父行与租约／纪元、节点执行与调用意图、有序事件、检查点身份和命令回执；后者只闭合受保护检查点对象。两库各自独立数据库、所有者、连接、最小权限运行角色与本地事务，禁止跨库外键、JOIN、共享写账号与分布式事务，外部调用在事务外。专用对象角色只追加／只读，运行元数据角色不可直接读对象表；域外 `task_ref`／`version_ref`／`resource_ref`／`decision_ref`／`dispatch_grant_ref`／`evidence_ref`／`receipt_ref` 只存稳定引用。**归属冲突：** 方案 §7.4「运行数据库拟名 `dashu_workflow_execution`」与两个已登记逻辑库目录名、Schema 名不一致，只登记命名冲突交 `WEDB-Q1`，不改 13／7 计数与 12 部署单元、不新增第 14 库、不合并两库。**取舍／备选：** 把对象密文并进运行库省一库违反方案 §7.4「独立受保护 schema」与规范 §1；由定义域或控制面代管运行库违反方案 §7.3 与总体 §11，故都不选。

### D3 精简表清单：4 组 7 张首版目标表

按「一个不变量／一个生命周期一张表」收敛方案 §7.2/§7.4 与协议 §1.1 的必须保存事实为运行库 6 张、对象库 1 张。`W1-J01` 持久围栏所需的尝试级父围栏与决定级待裁决意图按方案 §7.4「实施评审候选，非 DDL」「本轮不新增表或字段定义」另记 2 张候选并默认关闭。审计意图不另立表，与状态、请求摘要、回执同事务写入 `run_operation` 的脱敏意图列；审计结果仍归审计域。**取舍／备选：** 按九项接口或节点拆表、为每种状态建镜像表违反方案 §5.4「可以省掉的机制」与规范 §1；把边状态、就绪集、变量池、作用域结果索引写成第二套权威违反方案 §5.6.2「派生索引丢失不得影响正确性」，故都不选。

### D4 目录与 SQL 命名契约两类路径的分工

按本轮用户裁决「改之前的约定，`<库名>.sql`」并选 Schema 名形态，正式空库入口统一为 `database/<工程标识>/<逻辑库>/<库名>.sql`，引擎两库是 `database/dashu-workflow-engine/workflow-execution/workflow_execution.sql` 与 `database/dashu-workflow-engine/workflow-checkpoints/workflow_checkpoint_objects.sql`；规范 §1 与方案 §7.4 原定的 `schema.sql` 入口名被覆盖，[13 库归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)的 Schema 名保持现值（含 `cp_catalog`／`cp_delivery` 历史前缀），13 份正式基线文件名、`check_layout.py` 的 `SCHEMAS`／`SERVICES`／expected／`extra` 登记、13 份基线首行库名注释与 DBA/CI 固定 `-f` 路径须同步，不保留旧名文件形成第二套入口。按[提示词](prompt.md)第 2 条与后续用户裁决「各代码仓库中的 `<库名>.sql` 改为 `schema.sql`」，代码目录评审稿为 `dashu-workflow-engine/database/workflow_execution/schema.sql` 与 `dashu-workflow-engine/database/workflow_checkpoint_objects/schema.sql`：一库一目录、按库名目录隔离、文件名统一为 `schema.sql`。**两类路径分工体现在名形态、位置、职责与门禁登记四层**：统一 `database/` 根下的是 `<库名>.sql` 正式基线（可初始化、进 `SCHEMAS` 登记），模块代码 `database/` 下的是 `schema.sql` 评审稿（标「评审稿，非冻结」，不冒充初始化入口、不参与通配执行、不进 `extra` 已登记集合）；同名 `schema.sql` 在统一根内属被覆盖的旧约定，不可并存。两类路径共用同一套结构口径，本轮 6 份代码目录 SQL 改名只改文件名与头部注释、DDL 正文不变，不按环境复制或改写 DDL、不设 `candidate/`／`_review/`／评审索引、不另写第二套正式基线；环境差异只在连接、账号、凭据与 `grants/`。由 DBA 在目标空库用 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 单事务执行正式入口，`check_column_notes` 逐字段注释门禁口径不变；跨仓脚本与 13 份基线的同步清单、`WEDB-Q1` 裁决覆盖关系与 `GATE_PENDING` 状态见[正式入口命名约定变更](design.md#正式入口命名约定变更2026-12-29-用户裁决)。**取舍／备选：** 按环境维护多套基线会造成结构漂移；用逻辑库目录名 `workflow-execution`／`workflow-checkpoints` 作文件名与身份先例及代码目录评审稿不一致，用户裁决取 Schema 名形态，故都不选。

### D5 字段级中文注释契约

每个字段正上方紧贴一行中文 `--` 注释「含义和用途；取值：范围、单位、是否可空等」；枚举、状态迁移、摘要格式（`sha256:` 加 64 位小写十六进制）、单位（`_ms`／`_bytes`）、上下限、默认值、条件必填与由哪类业务契约校验一并写出，不把约定写成数据库约束；`COMMENT ON TABLE` 保留但不替代行上注释。覆盖 7 张首版表，由 `check_column_notes` 逐字段校验并列入 `WEDB-G1` 销项证据；候选与评审稿不因签认状态豁免覆盖要求。**取舍／备选：** 在设计文档写字段字典违反规范 §1，不选。

### D6 作用域、业务唯一性与纪元／序号不变量

作用域由受信上下文的 `tenant_id`／`env_ref` 与稳定对象标识构成，不接受请求体身份字段；同域同库父子关系默认用作用域组合外键，引用侧索引按查询与删除验证补足。派发按 `(tenant, environment, task_id, attempt_id)` 唯一且同尝试换键 `409001`、重放返回原运行；节点执行按运行＋子图／迭代路径＋节点＋尝试号唯一且每次尝试独立；`call_id` 物理调用唯一；事件按 `(run_id, sequence)` 主键且按运行单调递增；检查点按运行＋序号唯一；`operation_id` 唯一且恢复决定在租户／环境内只消费一次。`execution_epoch` 严格递增不回退、旧纪元不得写入或推进；`event_seq` 与关键业务状态同事务提交，消费端按 `run_id`／事件序号去重。可空锚点、软删除重用与 `NULL` 唯一语义按规范 §3 显式裁决，状态迁移用当前状态、纪元或租约作写入条件。**取舍／备选：** 节点尝试原地更新、以 `next_index` 单游标或全量运行 State 快照替代已提交事实，分别违反方案 §7.4 与 §5.6.2，故不选。

### D7 事务、幂等、并发与恢复边界

遵循小事务、固定加锁顺序（尝试 → 决定 → 运行）、禁止持锁调用网络、即时权限与写后确认不从滞后副本读；逐场景见[事务边界与并发裁决](design.md#事务边界与并发裁决)。幂等键域为「租户＋环境＋稳定服务调用方＋操作类型＋原键」，规范化摘要绑定路径、目标、输入、版本与纪元条件，同键同参返原回执、异参 `409002`、未知按原键查证、不换键补发。回执「建议至少 7 天且覆盖最大重试／恢复窗口」与派发唯一约束「至少保持至任务中心不再派发该尝试」均标「建议／待签认」，不冻结时长；对象先写、元数据后提交，孤立对象不具备恢复资格。事务发件箱只由确有可靠投递需求的事实所有者域与业务状态同事务写入，不引入分布式提交或中央业务账本。**取舍／备选：** 全局事件账本被总体 §11 排除，封存／接管时持锁调用 A10 或网关违反规范 §4，故都不选。

### D8 精简、敏感数据、保留与恢复

不因九项接口、并行分支或候选迁移扩表，后续加表按规范 §5「上线后的结构变更」另评。不存根任务／审批／额度镜像、计量账本、模型／工具正文、敏感全文日志、明文 token／凭据、上游原始报文与第二主数据源；检查点状态正文上限 1 MiB、AES-256-GCM 认证域绑定完整坐标与密钥版本，只存 `checkpoint_id`、租户／环境／run／原纪元、`key_ref`、随机 `nonce`、认证密文与创建时间，密钥由受控配置注入不在数据库或日志保存。生产与非生产库、账号、凭据隔离，运行角色最小权限、迁移与运行角色分离。逐库由责任域定义 RPO/RTO 并演练备份与 PITR，恢复后核查关键约束、未决调用、回执、事件水位、检查点纪元与撤权记录；不得改写已提交终态、复活旧纪元写入或把孤立对象当恢复依据。**取舍／备选：** 把建议值写成冻结基线或把对象仓当对外成果仓会伪装放行结论、违反方案 §7.4「不把内部状态仓作为对外成果仓」，不选。

## 库表清单（业务事实级，不是 DDL）

> 本节只登记「必须保存的事实」「业务唯一键与作用域」「并发约束与裁决」，不定义字段类型、默认值、索引名或约束实现；事实名以 `lower_snake_case` 表达，最终以两库 `<库名>.sql` 及从 SQL 提取的评审字典为准（规范 §1/§2）。「基线状态」列：*首版*＝目标空库基线结构；*候选*＝设计登记但默认关闭。

### A · 运行父行与租约（`workflow-execution`／Schema `workflow_execution`）

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `workflow_run` | `run_id`、作用域、任务引用与可信派发尝试、确切工作流版本与双／定义摘要、执行纪元、租约持有者与截止、`purpose`／`status`、输入／输出引用、事件序号水位、起止及更新时间 | `(tenant, environment, task_id, attempt_id)` 派发唯一；`run_id` 主键 | 派发重放返回原运行，同尝试换键 `409001`、不登记别名；绑定未确认前不读封存内容、不调用节点；租约与纪元条件写隔离旧执行端，旧纪元不得写入或推进；终态不可恢复，未知外部结果保留 `RECOVERY_REQUIRED`；清理前核对未决调用与在途任务 | 首版 |

### B · 节点执行与受管调用（同库）

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `node_execution` | `node_execution_id`、作用域、`run_id`、节点 ID／子图或迭代路径、尝试号、状态、输入输出引用、错误码、起止时间 | 同运行＋路径＋节点＋尝试号唯一；`node_execution_id` 主键 | 每次尝试独立、每个成功节点独立提交；并行分支各写自己的输出，不覆盖全局；仅当前纪元持租实例可推进；边状态、就绪集与变量索引由已提交事实重建，不另存权威 | 首版 |
| `node_invocation` | `call_id`、作用域、`run_id`／`node_execution_id`、资源引用／版本／动作、幂等键与请求摘要、状态、回执引用与时间 | `call_id` 物理调用唯一；同节点可多次调用 | 发送前原子登记原调用意图与唯一发送资格，绑定运行、纪元、节点尝试、摘要、资源版本和期限；提交后在事务外发送，不持锁等待网络；已授予未确认的资格一律视为可能在途，未知结果不换键重发、按原调用键查证；不存计量账本或原始报文 | 首版 |

### C · 事件、检查点身份与命令回执（同库）

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `run_event` | 作用域、`run_id`、单调序号、`node_execution_id`、事件类型、限量元数据／引用 `jsonb`、`occurred_at`／`recorded_at` | `(run_id, sequence)` 主键；序号按运行单调递增 | 与关键业务状态同事务提交实现有序游标重放，消费端按 `run_id`／序号去重；`RESULT_AVAILABLE` 须有非空证据引用并受当前成果读权约束；无输入全文、凭据或上游报文，事件不替代授权 | 首版 |
| `run_checkpoint` | `checkpoint_id`、作用域、`run_id`、检查点序号、定义摘要、内核状态引用与格式版本、执行纪元、创建时点 | 同运行＋检查点序号唯一；`checkpoint_id` 主键 | 过期、未获准或不兼容快照不能恢复；接管只读原纪元已提交的有效检查点及后续事实，不以较早快照回滚已确认事实；对象先写、元数据后提交，孤立对象不具备恢复资格 | 首版 |
| `run_operation` | 引擎自有 `operation_id`、命令种类、原幂等键与规范化请求摘要、原 HTTP 状态、回执状态、脱敏审计意图与技术追踪引用、创建／更新时点 | `operation_id` 唯一；租户＋环境＋可信服务调用方＋命令种类＋原键唯一 | 先鉴权、再核对原键、最后判纪元；同键同参返回原回执、异参 `409002`、未知按原键查证；恢复决定在租户／环境内只消费一次；`202` 只表示已持久受理，不表示运行终态；临时 `503` 不缓存为永久幂等结果，清理前核对未决意图与保留窗口 | 首版 |

### D · 受保护检查点对象仓（`workflow-checkpoints`／Schema `workflow_checkpoint_objects`）

| 表 | 必须保存的事实 | 业务唯一键与作用域 | 并发约束与裁决 | 基线状态 |
|---|---|---|---|---|
| `checkpoint_object` | `checkpoint_id`、租户／环境／run／原纪元、`key_ref`、随机 `nonce`、AES-256-GCM 认证密文、创建时间 | `checkpoint_id` 唯一；作用域与运行库检查点身份按稳定 ID 对齐，无跨库外键 | 状态正文上限 1 MiB，认证域绑定完整坐标与密钥版本；专用对象角色只读追加，运行元数据角色不可读对象表；对象先写、元数据后提交，孤立对象不具备恢复资格；密钥由受控配置注入，不在数据库或日志保存 | 首版 |

### 方案 §7.4 → 设计基线映射

| 方案 §7.4 逻辑实体／存储位置 | 本设计基线表（所在库） | 裁决 |
|---|---|---|
| `workflow_run`、执行纪元、租约、派发幂等、结果引用 | `workflow_run`（`workflow-execution`） | 保留运行父行与作用域唯一派发；事件序号水位与状态同事务，不提前创建「已受理运行」只为取得锁 |
| `node_execution`、`node_invocation`：节点尝试、迭代、状态、调用 ID 及回执引用 | `node_execution`、`node_invocation`（同库） | 一次尝试一行、一次物理调用一行，发送意图与唯一发送资格同事务；不拆节点业务表、不存上游报文或计量账本 |
| `run_event`、事件序号支持增量查询 | `run_event`（同库） | `(run_id, sequence)` 主键，与关键业务状态同事务提交；消费去重，不把事件替代授权 |
| `run_checkpoint`、`workflow_checkpoint_objects.checkpoint_object` | `run_checkpoint`（运行库）、`checkpoint_object`（对象库） | 运行库只存检查点身份、摘要与格式版本；受保护正文独立对象仓，两库独立事务、无跨库外键 |
| `run_operation` 命令回执、恢复决定只消费一次 | `run_operation`（同库） | 回执、请求摘要与脱敏审计意图同一行；不另建逐接口命令表或根任务受理表 |
| `W1-J01` 尝试级父围栏与决定级待裁决意图 | 候选 `run_dispatch_fence`、`run_command_intent` | 方案明确「实施评审候选，非 DDL」「本轮不新增表或字段定义」；按 `WEDB-Q2` 与 `WEDB-G1` 另评，默认关闭、不进入基线 |
| 迁移 002–004／006 成果意图、恢复指针、暂停截止索引与同纪元成果对账 | 不纳入基线字段 | 方案 §7.4 指明 001–006 为历史实现证据、不是正式空库入口；`result_write_digest`／`RECONCILE_RESULT`／`result_proof_ref` 不写成基线，按历史证据冲突登记 |

## 不建表清单与候选状态

| 不建／不纳入 | 依据与替代 | 状态 |
|---|---|---|
| 定义／DSL／组件 Schema／节点能力目录表、封存版本副本 | 方案 §7.3「引擎不建定义表、不读定义库」、§7.1.1；只保留确切版本与双摘要引用，能力说明经 API 只读提供 | 首版不建 |
| 根任务／审批／额度镜像、计量账本、成果正文、第二身份源 | 方案 §7.2「不保存」、总体 §11「不复制各域完整业务日志」；任务中心、审批、计量、统一成果、身份各自为权威 | 首版不建 |
| 独立就绪队列权威、变量池权威、逐边状态镜像、每节点完整检查点、派生索引权威 | 方案 §5.4「可以省掉的机制」、§5.6.2「派生索引丢失不得影响正确性」；由已提交节点结果、选中出口与作用域坐标重建 | 首版不建 |
| 逐接口命令表、全局事件收件箱／发件箱、中央业务账本、跨域补偿表 | 规范 §1/§4 与总体 §11 工程门禁；`run_operation` 统一承载命令回执，发件箱只由事实所有者域按需同事务写入 | 首版不建 |
| 只读投影、SSE 投递收件箱、审计全文与凭据表 | 方案 §5.4、规范 §6；断线按 `run_event` 游标读回，审计结果归审计域，凭据不入日志或数据库 | 首版不建 |
| `result_write_digest`、`RECONCILE_RESULT`／`result_proof_ref` 及迁移 002–006 增量列 | 方案 §7.4「001–006 为历史实现证据，不是正式空库入口」 | 历史证据，不纳入基线 |
| `run_dispatch_fence`、`run_command_intent`（设计侧推断表名） | 方案 §7.4 `W1-J01`「实施评审候选，非 DDL」，物理表是否复用、约束、索引及迁移由数据库详细设计确认；`WEDB-Q2` 待签验 | 候选默认关闭 |
| 按环境复制的 DDL、`candidate/`／`_review/` 评审目录、第二套正式基线或残留旧名 `schema.sql` | [提示词](prompt.md)第 2 条、规范 §1、[三类目录语义](<../2026-12-28-database-directory-governance/design.md>) | 首版不建 |

## 事务边界与并发裁决

| 场景 | 必须同一事务成立的事实 | 并发与失败裁决 |
|---|---|---|
| 派发受理与运行绑定 | 派发唯一 `(tenant, environment, task_id, attempt_id)`、`run_id`、确切版本与摘要、初始状态、事件序号水位、原回执 | 同键同参返回原回执不新建运行、同尝试换键 `409001`；绑定未确认前不读封存内容、不调用节点；版本与输入读回在事务外核验 |
| 节点尝试提交 | 节点执行行、输入输出引用、状态、事件序号、必要检查点身份 | 每个成功节点独立提交；当前纪元与租约条件写，旧纪元迟到提交拒绝；派生索引不一致以提交事实重建，不重跑成功节点 |
| 受管外部调用 | 原调用意图、`call_id`、请求摘要、资源版本与期限、唯一发送资格、适用预算占位 | 运行围栏内原子登记后在事务外发送；已授予未确认视为可能在途，未知不换键重发、不盲目重试；取消／撤权／接管与发送资格串行裁决 |
| 事件游标与检查点 | `run_event` 单调序号、`run_checkpoint` 身份／摘要／格式版本与关键业务状态一致 | 同事务提交实现有序重放；对象先写、元数据后提交，孤立对象不具恢复资格；引用未提交、摘要不符或格式不兼容不得恢复 |
| 命令受理与查证 | `run_operation` 幂等键、规范化摘要、原 HTTP 状态、回执状态与脱敏审计意图 | 先鉴权、再核对原键、最后判纪元；同键同参返原回执、异参 `409002`、未知按原键查证；恢复决定在租户／环境内只消费一次 |
| 取消与在途结果 | 新派发阻断、在途调用占位、状态与事件、取消回执 | 取消先阻断新派发再核对在途结果，未查清不得标 `CANCELLED` 或普通失败，权威未知保留 `RECOVERY_REQUIRED`；不以异步封闭冒充即时跨域撤权 |
| 接管与故障恢复 | 新执行纪元、租约、当前版本／输入读权、双摘要与兼容性、原检查点及后续已提交事实 | 只从当前权威主库读，不用滞后副本领取；旧纪元不得写入或调度；证明 `NOT_SENT`、纯计算或可信回执后才受控恢复，不重发事务外副作用 |
| 幂等与未知结果 | 规范化请求摘要、持久回执、保留窗口与审计意图一致 | 整笔事务重试不重发事务外副作用；临时错误不缓存为永久结果；未确认副作用或恢复记录不按短期缓存清理 |

## 方案问题与协议问题登记

| 类别 | 问题 | 承接责任域与默认阻断 |
|---|---|---|
| 方案命名冲突 | 方案 §7.4「运行数据库拟名 `dashu_workflow_execution`」vs [13 库归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) 的 `workflow-execution`／`workflow_execution` 与 `workflow-checkpoints`／`workflow_checkpoint_objects` | 引擎服务＋数据库负责人；只登记命名差异交 `WEDB-Q1`，不改 13／7 计数、12 部署单元、`SERVICES`／`check_layout.py`，不新增第 14 库、不合并两库 |
| 目录口径冲突 | 规范 §1／方案 §7.4 原定的 `database/<工程标识>/<逻辑库>/schema.sql` 入口与 `check_layout.py` `extra` 门禁、[三类目录语义](<../2026-12-28-database-directory-governance/design.md#d2-评审区三分与归位规则>)、三部分现行 `prompt.md` 第 2 条 vs 两轮用户裁决：统一 `database/` 根正式入口 `<库名>.sql`（Schema 名形态）与「含跨仓脚本与基线」范围、各模块代码仓库文件名 `schema.sql`；归档材料中的旧名表述属历史证据 | 数据库负责人＋引擎服务；按[正式入口命名约定变更](design.md#正式入口命名约定变更2026-12-29-用户裁决)同步规范／方案／台账与 `check_layout.py` 登记、13 份基线名和固定 `-f` 路径，归档历史证据不改；评审稿仍标「评审稿，非冻结」、不进入 `extra` 已登记集合，不新建评审目录／索引、不新增第二套正式基线、不以新旧名并存伪装兼容；`WEDB-G1` 责任域签认与 `python3 dashu-ai-services/database/check_layout.py` 通过前不宣称已过 `extra` 门禁 |
| 协议冲突 | Engine API 九项正式接口契约冻结 0/9、§2.10–2.12 待签增量、`W1-J01`／A10／§4.5.1／§4.8／§4.9C 待联签、成果止写与终态对账交接 | 引擎服务＋任务中心＋身份／权限／成果／发布；未联签不启用对应分支，不把候选围栏、派发回执路由或成果摘要列写成已启用能力 |
| 门禁冲突 | `DG/CG/ID/CPDB/HWDB/WDDB/KDB-G*`、Q1–Q8、`W1-J01`–`J06`、`P0-BG`／`REL-05`／`P1-10-18` 状态 | 各责任域；全部保留 `GATE_PENDING`／待决，本变更不关闭、不勾选验收 Case，不把严格校验当作放行 |
| 历史证据冲突 | `migrations/001`–`006`、`persistent.go`／`persistent_progress.go`、历史 Go 持久仓与 PostgreSQL 19 隔离库试点可能被当作 DDL 来源 | 引擎服务＋数据库负责人；按[提示词](prompt.md)与规范 §1 只登记现状，候选默认关闭，不用历史迁移／回填／双读反推基线，不以隔离试点替代同条件复测 |

## Risks / Trade-offs

- [两库无跨库外键导致检查点对象与元数据短暂不一致] → 对象先写、元数据后提交，孤立对象不具备恢复资格；恢复前按 `checkpoint_id`、原纪元、摘要与格式版本复核，缺证保持待核对。
- [`W1-J01` 围栏缺表被误认为设计遗漏或被直接落库] → 显式登记 2 张候选及 `WEDB-Q2`，方案 §7.4 已声明「本轮不新增表或字段定义」；`WEDB-G1` 签认前不建表、不改迁移。
- [两类路径名形态分工后，双路径被误当同一份基线或门禁未同步] → 正式 `<库名>.sql` 与代码目录 `schema.sql` 在名形态、位置、职责、登记四层分离：评审稿标非冻结、不参与通配执行、不按环境复制、不进 `extra` 已登记集合，改名不动 DDL 正文；`WEDB-Q1` 裁决与[同步清单](design.md#正式入口命名约定变更2026-12-29-用户裁决)要求脚本登记、13 份基线与固定 `-f` 路径齐备，未落地前 `WEDB-G1` 默认阻断。
- [高事件／节点写入量诱发预分区或 GIN 索引冲动] → 方案 §7.4「研发阶段不要预建分区或 GIN 索引，先验证实际执行量与查询计划」；组合索引按作用域、过滤与排序实测。
- [密文对象仓被当作对外成果仓或密钥被入库] → 专用对象角色只读追加、运行元数据角色不可读对象表，密钥由受控配置注入；生产密钥管理、备份恢复与留存仍待专项验收。
- [doc-only 校验被误读为结构冻结或生产放行] → `WEDB-G1`–`WEDB-G3` 均 `GATE_PENDING`，严格校验与四制品齐全只证明材料完整，不勾选 `P0-*`／`REL-*` Case。

## Migration Plan

1. **设计裁决（本变更，doc-only）**：完成两库归属、7 张目标表与候选清单、目录/注释契约、事务边界、五类冲突与门禁登记；`openspec validate dashu-workflow-engine-db --strict` 与 `openspec status --change dashu-workflow-engine-db` 通过不等于签认或冻结。
2. **归属与结构签认（`WEDB-G1`）**：引擎服务、数据库负责人与任务中心／身份／成果等责任域签认库归属、目标表清单、名形态与跨仓脚本／13 份基线同步清单；期间不在未获授权的责任域仓库落地，不宣称 `extra` 已过。
3. **经授权的 SQL 交付与空库初始化**：按 `WEDB-Q1` 裁决与后续用户裁决产出代码目录 `<库名>/schema.sql` 评审稿（本轮 6 份已改名，不新建第二套），正式入口由 DBA 在独立空库以单事务执行对应 `<库名>.sql`，按 `grants/` 白名单显式授权，应用启动不改表结构；不执行历史迁移或回填。
4. **同条件复测与门禁**：`TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 隔离库复测、角色隔离、核心约束、事件水位、幂等与并发反例，核对字段行上中文注释与 `check_column_notes`。
5. **真实联验与放行（`WEDB-G2`／`WEDB-G3`）**：双实例接管、外部响应丢失、数据库提交应答丢失、迟到提交、取消与接管并发按方案 §5.6.4 顺序验证，再由有权发布人按适用验收 Case 放行；回退优先撤回应用流量或兼容读写，不以反向脚本当数据恢复。

## 校验与工具边界

`openspec validate dashu-workflow-engine-db --strict` 与 `openspec status --change dashu-workflow-engine-db` 只校验四制品与增量规格格式；相对链接、锚点与 `WEDB-01`–`WEDB-08` 对应靠静态复核。`check_layout.py` 的 `SCHEMAS`／`SERVICES` expected 文件名、`check_refs` 的 `declared` 断言与 `check_link`／`check_column_notes`／`extra` 口径须按 `<库名>.sql` 同步，输出计数 13／20／4／11 与 811／512 不变，隔离库执行或归档都不关闭 `GATE_PENDING` 门禁。

## 需求与设计裁决对应

| 规格要求 | 主要设计裁决 |
|---|---|
| `WEDB-01` | [D1](design.md#d1-单一权威与设计分层方案定归属sql-定字段)、[方案问题与协议问题登记](design.md#方案问题与协议问题登记)历史证据行 |
| `WEDB-02` | [D2](design.md#d2-两库归属与独立事务边界)、[方案 §7.4 → 设计基线映射](design.md#方案-74--设计基线映射) |
| `WEDB-03` | [D3](design.md#d3-精简表清单4-组-7-张首版目标表)、[库表清单](design.md#库表清单业务事实级不是-ddl)、[不建表清单与候选状态](design.md#不建表清单与候选状态) |
| `WEDB-04` | [D4](design.md#d4-目录与-sql-命名契约两类路径的分工) |
| `WEDB-05` | [D5](design.md#d5-字段级中文注释契约)、[校验与工具边界](design.md#校验与工具边界) |
| `WEDB-06` | [D6](design.md#d6-作用域业务唯一性与纪元序号不变量) |
| `WEDB-07` | [D7](design.md#d7-事务幂等并发与恢复边界)、[事务边界与并发裁决](design.md#事务边界与并发裁决) |
| `WEDB-08` | [D8](design.md#d8-精简敏感数据保留与恢复)、[Risks / Trade-offs](design.md#risks--trade-offs)、[阶段边界与门禁移交](design.md#阶段边界与门禁移交) |

## Open Questions

| 编号 | 待决项 | 承接责任域 | 默认阻断 |
|---|---|---|---|
| `WEDB-Q1` | 名形态已由本轮用户裁决为 Schema 名、正式入口统一 `<库名>.sql`，改造范围含 `check_layout.py` 与 13 份基线；覆盖此前「不对接、仅评审」口径，待责任域在 `WEDB-G1` 签认并落地[同步清单](design.md#正式入口命名约定变更2026-12-29-用户裁决)（设计侧裁决不是联签） | 数据库负责人＋引擎服务＋拥有 `dashu-ai-services` 的责任域 | 代码目录 6 份 SQL 已改名为 `schema.sql`（DDL 正文不变），仍位于统一 `database/` 根之外、不进入 `extra` 已登记集合、不新增第二套正式基线；本工作区无 `dashu-ai-services` 仓，跨仓脚本／13 份基线改名、`check_layout.py` 运行与同条件复测均未执行，未获责任域签认前不宣称已过 `extra` 门禁、结构冻结或放行 |
| `WEDB-Q2` | `W1-J01` 尝试级父围栏与决定级待裁决意图是否复用既有表、约束与索引，以及迁移/联验次序 | 引擎服务＋任务中心＋数据库负责人 | 2 张候选默认关闭、不进基线、不执行迁移；不以候选围栏冒充已联签能力 |
| `WEDB-Q3` | 回执与派发唯一约束保留窗口、事件／检查点对象清理水位及 RPO/RTO／PITR 参数 | 引擎服务＋数据库负责人 | 建议值标「建议／待签认」，未确认副作用或在途任务不得按短期缓存清理，不冻结时长或容量数值 |
| `WEDB-Q4` | 检查点对象仓密钥管理、备份恢复与生产放行证据，以及专用对象角色授权 | 引擎服务＋安全／运维责任域 | 密钥由受控配置注入不入库，不改 `grants/`，不把内部状态仓当对外成果仓、不宣称专项验收完成 |

## 阶段边界与门禁移交

| 门禁 | 内容 | 销项证据 | 状态 |
|---|---|---|---|
| `WEDB-G1` | 设计冻结、两库归属与 7 张目标表／目录注释契约签认、`WEDB-Q1`／`WEDB-Q2` 裁决、空库初始化与同条件复测 | 责任域联签、严格校验、DBA 执行记录与 `grants/`、隔离库角色/约束/并发/恢复复测证据 | `GATE_PENDING` |
| `WEDB-G2` | `W1-J01` 持久围栏、A10 原事实读权、§4.9C 排空与终态对账的联合签验，及候选启用评审 | 任务中心／身份／成果／引擎联签、双实例接管与取消竞态实测、结构变更评审记录 | `GATE_PENDING` |
| `WEDB-G3` | 真实联验与上线放行 | 有权发布人按适用验收 Case 与上线门禁给出，含 `P1-10-18` 双实例用例与密钥/恢复专项证据 | `GATE_PENDING` |

## 后续真实联验计划（未执行）

按[04 代码组织与分层规范 §3.1](<../../../../02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md#31-自动化联调测试规范强制>)登记六步，本变更设计阶段不执行、不勾选 `P0-*`／`REL-*` Case：自动数据注册（两库独立空库、最小角色与 `grants/`）→ 前置流程补齐（确切封存版本、派发授权与输入快照引用）→ 实际业务调用（派发、节点提交、受管调用、事件游标、取消与恢复）→ 断言（派发唯一、纪元／序号单调、同键同参回执、异参冲突、旧纪元拒绝、对象先写元数据后提交、跨租户拒绝）→ 复测（外部响应丢失、数据库提交应答丢失、迟到提交、取消与接管并发、对象不可读与格式不兼容）→ 收尾（清理临时实例与证据脱敏登记，不改写正式基线或门禁状态）。

## 实施核验记录（2026-12-29，apply 阶段）

> 口径提示：本节为 apply 阶段历史核验记录，其中「不对接、仅评审」与 `schema.sql` 正式入口表述已被后续[正式入口命名约定变更](design.md#正式入口命名约定变更2026-12-29-用户裁决)覆盖；保留原文以维持证据链，不作为现行约定；代码目录评审稿文件名亦在后续裁决中改为 `schema.sql`。

**用户裁决与授权（本轮 apply）：** `WEDB-Q1` 的代码目录同名 SQL 名形态裁决为 Schema 名形态（`workflow_execution`／`workflow_checkpoint_objects`），并明确授权跨仓写入 `dashu-workflow-engine/database/`。与规范 §1 入口命名、`check_layout.py` `extra` 门禁的对接方式在本轮后续裁决为「不对接、仅评审」（见下段）；`WEDB-Q2`–`WEDB-Q4` 与 `WEDB-G1`–`WEDB-G3` 保持待决／`GATE_PENDING`。跨仓交付按[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 在受影响仓库的合并请求中显式列出本变更 ID `dashu-workflow-engine-db`。

**`WEDB-Q1` 对接口径落地（设计侧裁决，非责任域联签）：** 名形态维持 Schema 名，不改任何 SQL 文件名、内容或路径；两份代码目录评审稿位于统一 `database/` 根之外，属「评审稿，非冻结」，不进入 `check_layout.py` 末尾 `extra = 所有 *.sql - expected` 的已登记集合、不需登记、不改 `check_layout.py`／`SERVICES`／`grants/`、不新增第二套正式基线；正式空库入口仍是[数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 与方案 §7.4 的 `database/dashu-workflow-engine/<逻辑库>/schema.sql`，`WEDB-G1` 责任域签认前不宣称已过 `extra` 门禁。**取舍／否决：** 改 `extra` 白名单登记评审稿、或把评审稿搬进服务目录改名 `schema.sql` 冒充基线，都会形成两份可初始化基线与结构漂移，违反规范 §1 与[定义服务统一一套 SQL 口径](<../2026-12-29-dashu-workflow-definition-db/design.md#d4-所有环境统一一套-sql>)，均不采用。将来转正式基线须另立变更：在统一入口建 `schema.sql`、登记 `SCHEMAS`／`SERVICES`、运行 `python3 dashu-ai-services/database/check_layout.py` 核对 13／20／4／11 计数与 `check_refs`／`check_column_notes`／`extra`，并留从 SQL 提取的评审字典；本工作区当前不存在统一 `database/` 根、`check_layout.py` 或引擎正式 `schema.sql`，故同条件复测与 G1 销项归拥有 `dashu-ai-services` 的责任域。本段只更新制品文字，`WEDB-Q2`–`WEDB-Q4` 与 `WEDB-G1`–`WEDB-G3` 状态不变。

**交付路径（评审稿，非冻结）：** `dashu-workflow-engine/database/workflow_execution/workflow_execution.sql`（6 张表）与 `dashu-workflow-engine/database/workflow_checkpoint_objects/workflow_checkpoint_objects.sql`（1 张表）：一库一目录、目录名与 SQL 文件名同为库名、所有环境共用同一套结构口径，无按环境副本、无 `candidate/`／`_review/`／评审索引、无第二套正式基线；本轮裁决前口径的正式空库入口为 `database/dashu-workflow-engine/<逻辑库>/schema.sql`，现行口径见[正式入口命名约定变更](design.md#正式入口命名约定变更2026-12-29-用户裁决)。

**静态核对：** 7 张表、108 个字段、108 条逐字段中文行上注释（无缺漏）、59 条 `pk_`／`uk_`／`fk_`／`ck_` 命名约束、11 个 `idx_`／`uk_` 索引、6 个作用域组合外键、7 条 `COMMENT ON TABLE`；全部 `REFERENCES` 限于各自单库 Schema，跨库外键计数为 0；候选围栏表与迁移 006 增量列不进入 DDL 正文，不以 `COMMENT ON COLUMN` 替代行上注释。

**隔离临时空库复核：** PostgreSQL 19.0 隔离实例的两个独立空库分别以 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f <同名 SQL>` 单文件执行成功；运行库 `6 表/99 字段/122 约束/23 索引/6 外键`，对象库 `1 表/9 字段/15 约束/2 索引/0 外键`，Schema 分别为 `workflow_execution` 与 `workflow_checkpoint_objects`。该执行只是设计侧语法与依赖自洽证据，不是 `TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN` 同条件复测，不构成 `WEDB-G1` 销项、建库、授权或结构冻结；实例已以 `pg_ctl stop -m fast` 停止。临时数据目录 `.tmp-wedb-pgcheck` 的删除曾受当前 safe-delete 工具链 `--file parameter is required` 参数错误阻挡，未绕过删除守卫，由用户在自己的终端按 `rm -rf .tmp-wedb-pgcheck` 清理；复核时该目录已不存在，不影响上述 DDL 自洽结论。

## 正式入口命名约定变更（2026-12-29 用户裁决）

**裁决内容与覆盖关系。** 用户裁决「要求改之前的约定，`<库名>.sql`」，名形态选「Schema 名（推荐）」、范围选「含跨仓脚本与基线」：正式空库入口由 `database/<工程标识>/<逻辑库>/schema.sql` 改为 `database/<工程标识>/<逻辑库>/<库名>.sql`，`<库名>` 取[13 库归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) Schema 列的现值；引擎两库为 `database/dashu-workflow-engine/workflow-execution/workflow_execution.sql` 与 `database/dashu-workflow-engine/workflow-checkpoints/workflow_checkpoint_objects.sql`。本裁决覆盖 `WEDB-Q1` 此前「不对接、仅评审」对接口径、规范 §1／§5、各服务方案与台账的入口名表述（只约束统一 `database/` 根，不覆盖代码目录口径）；改的是命名约定与门禁登记口径，不改 13 库／7 工程标识／12 部署单元计数、不改 `CREATE SCHEMA` 名（含 `cp_catalog`／`cp_delivery` 历史前缀）、表名、字段、DDL 正文、角色、授权内容与 DSN 语义，不新建第二套基线、不以统一根内新旧名并存伪装兼容；后续用户裁决另要求把各模块代码仓库的 `<库名>.sql` 改名为 `schema.sql`，见下段。归档材料与历史核验记录中的 `schema.sql` 表述作为历史证据保留。

**后续裁决：各代码仓库中的 `<库名>.sql` 改为 `schema.sql`。** 用户随后要求把各模块代码仓库内的同名 SQL 统一改名为 `schema.sql`，与统一 `database/` 根的正式入口 `<库名>.sql`（Schema 名形态）形成明确分工；三部分现行 `prompt.md` 第 2 条与[提示词](prompt.md)已同步为「各库的 SQL 文件名统一为schema.sql」。本轮落地 6 份（一库一目录、DDL 正文与逐字段中文注释不变，只改文件名与头部注释，并把「文件名与库名一致」注释改为「文件名统一为 schema.sql」、正式入口表述校正为 `<库名>.sql`）：`dashu-identity/database/identity_auth/schema.sql`、`dashu-workflow-definition/database/workflow_component_catalog/schema.sql`、`dashu-workflow-definition/database/workflow_definition/schema.sql`、`dashu-workflow-engine/database/workflow_execution/schema.sql`、`dashu-workflow-engine/database/workflow_checkpoint_objects/schema.sql`、`dashu-knowledge/database/knowledge/schema.sql`。该裁决不推翻上一轮正式入口 `<库名>.sql` 与下方跨仓改造清单；改名属文件名／注释级，不构成结构冻结、归属签认、`extra` 门禁通过或生产放行。并行活动变更 `dashu-resource-db`／`dashu-metering-db` 的制品由各自会话维护，其中「代码目录 `<模块>/database/<库名>/<库名>.sql`」表述需由责任会话按本裁决同步，本轮不代改以免覆盖并发写入。

**13 份正式基线名对照（库名取 Schema 名，目录层级不变）：**

| 工程标识 | 逻辑库目录 | `<库名>`（Schema） | 新基线文件名 |
|---|---|---|---|
| `dashu-identity` | `identity` | `identity_auth` | `identity_auth.sql` |
| `dashu-identity` | `directory-delivery` | `directory_delivery` | `directory_delivery.sql` |
| `dashu-task` | `task-runtime` | `task_runtime` | `task_runtime.sql` |
| `dashu-task` | `material-authority` | `task_material` | `task_material.sql` |
| `dashu-resource` | `resource-catalog` | `cp_catalog` | `cp_catalog.sql` |
| `dashu-resource` | `resource-release` | `cp_delivery` | `cp_delivery.sql` |
| `dashu-workflow-definition` | `workflow-definition` | `workflow_definition` | `workflow_definition.sql` |
| `dashu-workflow-engine` | `workflow-execution` | `workflow_execution` | `workflow_execution.sql` |
| `dashu-workflow-engine` | `workflow-checkpoints` | `workflow_checkpoint_objects` | `workflow_checkpoint_objects.sql` |
| `dashu-metering` | `metering` | `meter` | `meter.sql` |
| `dashu-metering` | `task-tariff` | `task_tariff` | `task_tariff.sql` |
| `model-gateway-adapter` | `execution-bounds` | `execution_caps` | `execution_caps.sql` |
| `model-gateway-adapter` | `gateway-dispatch` | `gateway_dispatch` | `gateway_dispatch.sql` |

**跨仓改造清单（本工作区不落地，需 `dashu-ai-services` 仓库路径或独立授权）：**

| 类别 | 位置 | 需要的动作 |
|---|---|---|
| 登记表 | `dashu-ai-services/database/check_layout.py` 的 `SCHEMAS`／`SERVICES` | 13 条基线 expected 路径与 `SERVICES`「工程标识 → 逻辑库 → Schema → 状态 → 依据」按上表文件名同步，`check_registry` 一致性复核；登记表键仍为 `<工程标识>/<逻辑库>` 两级 |
| 门禁语义 | 同脚本末尾 `extra = 所有 *.sql - expected`、`check_refs` 的 `declared`／`known`、`check_link`／`check_column_notes`／输出计数 | 以 `<库名>.sql` 为正式基线判定单库声明与字段行上中文注释；相对链接按 `os.path.relpath` 校验；计数保持「13 份空库基线，20 份授权，4 组链接候选，11 份本地候选，基线 811 / 新候选 512 个字段的行上注释」不变 |
| 13 份基线 | 统一 `database/` 根下的 `database/<工程标识>/<逻辑库>/schema.sql`（不含各模块代码仓库的 `schema.sql` 评审稿） | 按上表原地改名为 `<库名>.sql`，同步 13 份首行库名注释的入口表述（不动 DDL），旧名文件不保留 |
| 链接与授权 | 20 份 `grants/` 链接、31 份 `identity/candidate` 等链接候选、`_review/` 三类子区相对链接 | 由 `check_link` 复核；`grants/` 白名单与角色变量内容不变 |
| 初始化与测试入口 | 规范 §5 `-f` 路径、部署脚本、`TASK_TEST_DATABASE_DIR`／`TASK_TEST_POSTGRES_DSN`、`internal/task-coordinator/service_test.go` 的 `testDatabaseSQL` | 固定 `-f` 路径与路径解析同步到 `<库名>.sql`；按同条件复测并留证据，不改业务代码语义 |
| 验收与台账 | [全产品验收清单](<../../../../06-补充资料/01-专项与评审/大树全产品测试验收清单 V1.0.md>) §684、[归档索引](<../../../../归档索引.md>)、[接口评审状态清单](<../../../../03-接口协议/04-索引与台账/接口评审状态清单.md>) | 入口命名表述与口径说明同步；历史复测记录与 Case 状态不改 |

**本仓已同步（文档侧，本轮）：** [数据库设计规范 V1.1](<../../../../02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1／§5、[工作流引擎技术方案](<../../../../01-技术方案/大树工作流引擎技术方案-正式版-V1.0.md>) §7.4／§5.6.2、[任务中心方案](<../../../../01-技术方案/大树任务中心服务技术方案-正式版-V1.0.md>) §3.1、[资源管理方案](<../../../../01-技术方案/大树资源管理服务技术方案-正式版-V1.0.md>)、[统一成果方案](<../../../../01-技术方案/大树统一成果服务技术方案-正式版-V1.0.md>)、[身份认证方案](<../../../../06-补充资料/01-专项与评审/身份认证服务技术方案-正式版-V1.0.md>) §6.1、全产品验收清单 §684 的入口表述，归档索引与接口评审状态清单补口径说明，四制品与三部分现行 `prompt.md` 第 2 条按新约定改写，另有 6 份模块代码目录 SQL 已改名为 `schema.sql`；`openspec/changes/archive/` 下归档材料、历史核验记录与验收结论不改。

**门禁与证据边界。** `WEDB-Q1` 是设计侧用户裁决，不是责任域联签；`WEDB-Q2`–`WEDB-Q4`、`WEDB-G1`–`WEDB-G3` 与 `DG/CG/ID/CPDB/HWDB/WDDB/KDB-G*` 仍为待决／`GATE_PENDING`。本工作区不存在 `dashu-ai-services`、统一 `database/` 根、`check_layout.py` 或引擎正式基线；用户本轮提供的 `src/` 路径经复核仅含模块代码目录的 `schema.sql` 评审稿（如 `identity_auth/schema.sql`／`workflow_definition/schema.sql`／`workflow_execution/schema.sql`／`workflow_checkpoint_objects/schema.sql`）与历史 `schema/` 编号脚本，不含统一 `database/` 根、`check_layout.py` 与 13 份正式基线，故该路径不能替代 `dashu-ai-services`。`python3 dashu-ai-services/database/check_layout.py` 未运行、13 份基线未改名、`extra` 未复核、同条件复测未做；已落地的 6 份代码目录改名只是文件名与头部注释同步，不代表正式基线改名或门禁销项，不宣称已过 `extra` 门禁、归属签认、结构冻结、契约冻结或生产放行。需拥有 `dashu-ai-services` 的责任域提供有效仓库路径／访问后按上表落地，跨仓交付按[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 在受影响仓库的合并请求中显式列出本变更 ID `dashu-workflow-engine-db`。

## 归档记录（2026-12-29）

按[OpenSpec 约束 V1.0](<../../../../02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 以 `openspec archive dashu-workflow-engine-db --skip-specs -y` 归档为 `2026-12-29-dashu-workflow-engine-db`；归档输出 `Task status: ✓ Complete`、`Skipping spec updates (--skip-specs flag provided)`，另有非阻断提示（`proposal.md` 的 Why 超过 1000 字符）。归档前 `openspec validate dashu-workflow-engine-db --strict` 通过、4/4 制品齐全、23/23 任务完成（`openspec instructions apply` 为 `all_done`）、152 条相对链接与锚点可解析；`openspec/specs/` 仍只有 `control-panel-api-contract` 与 `workflow-definition-api`，增量规格未合并。

归档后按 `openspec/changes/archive/2026-12-29-dashu-workflow-engine-db/` 层级重写四件套的 89 条相对链接（根级文档 3 级上引改 4 级、增量规格 5 级改 6 级、归档相邻变更改同级／3 级上引、主规格 2 级改 3 级），并修正归档索引、接口评审状态清单、两个并行活动变更（`dashu-resource-db`／`dashu-metering-db`）共 8 份制品与两份引擎 `schema.sql` 头部依据路径中指向本变更的引用；归档后四件套与两份活动变更制品的相对链接／锚点复核 0 断链，[归档索引](<../../../../归档索引.md>)登记本轮引擎库表设计与命名约定裁决。归档索引与接口评审状态清单中 86 条使用旧目录名（`01-现行技术方案`／`02-约束与规范`／`03-接口与协议`）的历史断链属既有口径差异，不在本变更影响面，未改写。

**归档 ≠ 解除 ≠ 启用。** [D4 目录与 SQL 命名契约](<#d4-目录与-sql-命名契约两类路径的分工>)、[正式入口命名约定变更](<#正式入口命名约定变更2026-12-29-用户裁决>)、[库表清单](<#库表清单业务事实级不是-ddl>)、[不建表清单与候选状态](<#不建表清单与候选状态>)、[五类冲突登记](<#方案问题与协议问题登记>)、[`WEDB-Q1`–`WEDB-Q4`](<#open-questions>)、[`WEDB-G1`–`WEDB-G3`](<#阶段边界与门禁移交>)、[实施核验记录](<#实施核验记录2026-12-29apply-阶段>)与[后续真实联验计划（未执行）](<#后续真实联验计划未执行>)全部保留；跨仓 `check_layout.py`／13 份基线改名、同条件复测与门禁销项仍待拥有 `dashu-ai-services` 的责任域承接。`DG/CG/ID/CPDB/HWDB/WDDB/KDB-G*` 状态不变，未勾选任何验收 Case，不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行。
