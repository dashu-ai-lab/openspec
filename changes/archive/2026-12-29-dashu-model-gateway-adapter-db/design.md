# Design

## Context

[总体方案 V3.5](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11 规定 12 核心部署单元、每域独立库与访问身份、禁止跨库 JOIN／外键／共享写账号，§105 明确 `model-gateway-adapter` 为不计核心部署单元的 Higress 数据面受信扩展；[13 库归属映射](<../2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) `75`–`76` 把 `execution-bounds`（`execution_caps`）与 `gateway-dispatch`（`gateway_dispatch`）归该扩展目录，两行均为「送审口径，Q3 复核；不计 12 部署单元」，[控制面 D3 归属表](<../2026-12-29-dashu-control-plane-db/design.md#d3-库归属与持久化责任映射>)明确「不直连网关数据面；按模型网关契约消费」。

[模型网关技术方案 V1.0（评审稿）](<../../../../dashu-document/01-技术方案/企业复用与网关扩展/大树模型网关适配服务技术方案 V1.0（评审稿）.md>) §1.1 `:39` 回答「复用网关域自身的 PostgreSQL 发送日志和能力数据，多副本共享权威主库；不读取或修改其他领域数据库」；§1.3 定义数据所有权；§2 `:60-70` 给出三类逻辑实体候选（`execution_caps.attestations/publication_heads`、`gateway_send_intent`、`gateway_receipt`，后两者注明「逻辑名，物理表以现有实现迁移为准」）并要求「仅为无法复用的持久事实建表」；§3.2/§3.4 给出 `PREPARED`→`SEND_INTENT`、故障注入与恢复协议；§3.5.2.1 步骤二 `:268-269` 要求两类数据库连接与角色不能共用；§6.1 把「门禁、发送日志、供应端取密、证据回读、结算及恢复」列为第 4 步「部分发送日志已有实现、缺口按接口契约补齐」。

[数据库设计规范 V1.1](<../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1 规定设计分工与逐字段中文行上注释，§3/§4 规定作用域组合外键、约束兜底、小事务与幂等，§5/§6 规定首版空库、角色分离与敏感数据。前几轮[计量 D4](<../2026-12-29-dashu-metering-db/design.md#d4-目录与-sql-命名契约统一代码仓口径>)与[归档索引](<../../../../dashu-document/归档索引.md>) `:55` 已把 `./database/{库名}/schema.sql`（相对模块代码根）定为唯一交付位置，废弃 `dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 与 `check_layout.py` 登记。

现状证据：`model-gateway-adapter/` 有 `dispatch/`、`cmd/execution-bounds-read/`、`pilot/`、`openapi.execution-bounds-v1-review.yaml` 与 `go.mod`，**没有 `database/` 目录、没有任何 `.sql` 文件**；其余 7 个服务工程各有 1–2 份 `database/<库名>/schema.sql`。`dispatch/postgres.go:32-48` 要求 `gateway_dispatch.intents/scopes` 为持久表、主库非备库、`fsync`/`full_page_writes` 开启、三个函数具备 `EXECUTE` 且运行角色不持有表级权限；`dispatch/bounds_postgres.go:35-51` 对 `execution_caps.attestations/publication_heads` 与三个函数有同类要求；`dispatch/bounds_read.go:48-76` 定义独立只读投影；`dispatch/postgres_test.go:74`、`dispatch/capability_test.go:55-62` 以 `GATEWAY_TEST_POSTGRES_DSN`／`GATEWAY_TEST_BOUNDS_SCHEMA_DIR` 读取 `schema/001_dispatch_intents.sql`、`008_execution_bounds.sql`、`009_execution_bounds_publication.sql`，缺文件时 `t.Fatal`。技术方案 §3.5.2.1 `:250` 把 `schema/` 登记为「已有：数据库迁移基线」，与当前工作区文件缺失、与最终裁决的代码仓 `database/<库名>/schema.sql` 口径均存在可登记差异。动机与范围见 `proposal.md`。

## Goals / Non-Goals

**Goals:**

- 给出两库归属、首版目标表／受限函数清单与不建表清单，明确「逻辑库 ≠ 服务」、Q3 送审、不计 12 部署单元与不挂控制面。
- 给出代码仓 `database/<库名>/schema.sql` 唯一交付位置、历史迁移／测试夹具口径差异、逐字段中文注释契约。
- 给出作用域、业务键、状态／期限不变量、独立事务与幂等、持久与角色围栏、精简敏感数据与恢复边界。
- 登记冲突、`MGADB-Q1`–`Q5`、`MGADB-G1`–`G3` 门禁与后续可复验计划；`openspec validate --strict` 与四制品静态核对只作为材料完整性证据。

**Non-Goals:**

- 不写 DDL／SQL 迁移、不创建 `database/` 目录或 `schema.sql`、不改 `dispatch/*.go` 与测试夹具路径、不改 `go.mod`／部署配置／证书／角色变量或 DSN（本条限于本变更的设计裁决阶段；两份 `schema.sql` 评审稿由用户后续指令按 [D4](design.md#d4-目录与-sql-命名契约及历史口径差异) 交付，见[实施核验记录](design.md#实施核验记录2026-12-29用户裁决落地)）。
- 不执行空库初始化、回填、双读、角色重授、历史迁移合并、隔离 PostgreSQL 复测或双 Higress 真实联验。
- 不改 13 库归属登记、12 部署单元清单、控制面公开 V1.0.10、网关 API 分册（评审稿）字段与报文、Higress 送审口径与 `SSE-04`；不代责任域裁决 `Q3`，不勾选 `P0-*`／`REL-*`／`BG-*` Case。
- 不新增能力目录之外的第 14 库、第二套正式基线、独立 Deployment 或常驻服务工程；不把 `cmd/gateway-dispatch` 候选入口或回执／围栏候选写成已实现服务。

## Decisions

### D1 单一权威与设计分层：方案定归属，SQL 定字段

以总体方案 V3.5、模型网关技术方案（评审稿）、数据库设计规范 V1.1、服务分层／领域驱动规范、13 库归属映射与归档索引为唯一基准；网关 API 分册（评审稿）只用于 `INTENT`／`SENT`／`CONFIRMED`／`UNKNOWN`／`FAILED` 状态轴、`ACTIVE`／`REVOKED`／`EXPIRED` 能力状态、120 秒有效期、`invocation_id`／`dispatch_ref`／`request_digest` 等稳定标识对齐。设计只写库归属、核心关系、业务约束、事务边界与字段注释契约；字段类型、默认值、索引、约束名和注释正文由各库 SQL 维护，评审字典从 SQL 提取。`dispatch/` 代码、测试夹具与 `pilot/verify.py` 是消费方证据，不是规范来源；构造函数已存在不等于基线已冻结。

**取舍／备选：** 备选「按现有 Go 构造函数与测试中引用的迁移文件反推 DDL」会把试点命名与历史编号脚本固化为规范，且与最终裁决的代码仓目录口径冲突，故不选；备选「按 5 项私有接口逐接口建命令表」违反方案 §2「优先复用既有权威，仅为无法复用的持久事实建表」，故不选。

### D2 两库归属与独立事务边界

`model-gateway-adapter` 是 `execution-bounds`（`execution_caps`）与 `gateway-dispatch`（`gateway_dispatch`）两库的事实所有者，均为 13 库归属映射已登记逻辑库、Q3 送审口径、不计 12 部署单元；不新增第 14 库、不合并、不挂控制面、不因 Sidecar 伴随容器新增独立部署单元。两库各自独立数据库、所有者、连接、最小权限运行角色与本地事务，禁止跨库外键、JOIN、共享写账号与分布式事务；发送日志写入角色、能力发布角色与 `PostgresBoundsReader` 只读角色三者分离，且不与计量／任务／身份库或 Governance 历史账号混用。`gateway.go` 的 `Execute` 编排「能力核验 → 首次验权 → 持久准备 → 合并准入 → 出站前复核 → `mark` → 唯一物理发送」，两库状态由应用顺序衔接，不由数据库跨库事务衔接。

**取舍／备选：** 备选「能力数据与发送日志合库以省一个连接池」直接违反 §3.5.2.1 步骤二 `:269`「不能与发送日志共用连接池」与总体 §11 每域独立库；备选「把两扩展库挂控制面凑 12 服务」违反[控制面零业务库 D2](<../2026-12-29-dashu-control-plane-db/design.md>)与 §105，故均不选。

### D3 精简表清单：2 库 4 张首版表与 6 个受限函数

按方案 §2 三类逻辑实体与代码消费的最小协议，首版基线取 2 库 4 张表：`gateway_dispatch.scopes`（租户／环境／运行角色的授权范围）、`gateway_dispatch.intents`（原调用键、摘要、状态、双随机数与围栏）、`execution_caps.publication_heads`（配置范围、发布世代、`blocked` 撤权与发布者）、`execution_caps.attestations`（观察确认、能力上界、有效期与撤销时点）。状态迁移只经 6 个 `SECURITY DEFINER` 受限函数：`prepare_intent(text,text,text,text,text,text)`、`mark_send_intent(text,text,text,text,text,text,text,timestamptz)`、`intent_state(text,text,text)`；`publication_state(text,text,text,text)`、`publish_bounds(text,text,text,text,bigint,timestamptz,jsonb)`、`revoke_bounds(text,text,text,text)`。函数签名作为设计侧契约，函数体、表字段与约束名由 SQL 维护；不把 `dispatch`／`owner` 随机数暴露给普通运行角色，只读接口只投影特定列。

**取舍／备选：** 备选「把方案 §2 `gateway_receipt`、§3.2 开门／关门集合、`NOT_SENT_FENCE` 与 §6.1 第 4 步证据回读一并纳入首版」会把尚未冻结的私有线规与联审候选写成已签认表结构，且与方案 §2「逻辑实体候选，不是已经执行的 SQL 迁移」冲突；本设计登记为候选默认关闭，按 §6.1 顺序另评。备选「只留 `schema/001|008|009` 三份编号脚本」不符合最终裁决的一库一目录唯一入口，见 D4。

### D4 目录与 SQL 命名契约及历史口径差异

沿用[计量 D4](<../2026-12-29-dashu-metering-db/design.md#d4-目录与-sql-命名契约统一代码仓口径>)最终裁决：以 `model-gateway-adapter/database/gateway_dispatch/schema.sql` 与 `model-gateway-adapter/database/execution_caps/schema.sql` 为唯一交付位置，一库一目录、目录名为 Schema 名、文件名统一 `schema.sql`、DDL 正文不变、逐字段中文行上注释齐备，所有环境共用同一套结构口径，环境差异只限连接、账号、凭据与授权。统一 `database/` 根 `<库名>.sql` 入口、13 份基线文件名与 `check_layout.py` 的 `SCHEMAS`／`SERVICES`／expected／`extra` 均已废弃，不恢复跨仓脚本、不设 `candidate/`／`_review/` 或评审索引。

`schema/001_dispatch_intents.sql`、`008_execution_bounds.sql`、`009_execution_bounds_publication.sql` 与 `GATEWAY_TEST_BOUNDS_SCHEMA_DIR`／`GATEWAY_TEST_POSTGRES_DSN` 只是隔离库测试夹具入口，不冒充初始化入口；[引擎设计](<../2026-12-29-dashu-workflow-engine-db/design.md>) `:218-219` 把两库文件名登记为 `execution_caps.sql`／`gateway_dispatch.sql` 属归档历史证据，不作为目标命名。设计侧裁决「唯一结构基线 = 两份代码仓 `database/<库名>/schema.sql`」，测试夹具与基线如何接线属 `MGADB-Q1`，签认前不改代码测试路径、不执行正式空库初始化、不以新旧名并存伪装兼容。

**取舍／备选：** 备选「恢复统一 `database/` 根 `<库名>.sql` 以兼容 `check_layout.py`」会推翻前几轮最终裁决并在 12 份已落地 `schema.sql` 之外制造第二套入口；备选「直接把测试读取的 `../schema` 改成 `../database/<库名>`」属代码改动、超出 doc-only 边界且未获 Q3 归属签认，故只登记不执行。

### D5 字段级中文注释契约

凡首版 4 张表的每个字段 MUST 在各库 SQL 正上方紧贴一行中文 `--` 注释（含义和用途；取值：范围、单位、是否可空等）。`PREPARED`／`SEND_INTENT` 状态与一次性迁移、`ACTIVE`／`REVOKED`／`EXPIRED` 能力状态、`sha256:` 加 64 位小写十六进制的摘要格式、`dispatch`／`owner` 各 16 字节密码学随机数、发布 `revision`（`0` 为未发布）、`blocked` 持久撤销、`expires_at > confirmed_at` 且不超过 120 秒、撤销时点、资源 `jsonb` 数组单元素与 256 KiB 边界、以及「由业务契约校验而非 DDL 限定」的部分一并写出。覆盖由 `check_column_notes` 口径逐字段校验，不以 `COMMENT ON COLUMN` 替代、不在设计文档维护第二份手写字段字典。

**取舍／备选：** 备选「等候选表冻结后统一补注释」会让首版基线的状态、期限与摘要语义不可判定；备选「在设计里写字段字典」违反规范 §1 `:12` 设计分工，故均不选。

### D6 作用域、唯一性、状态与期限不变量

作用域由可信服务上下文的 `tenant_id`／`environment_ref` 与稳定对象标识构成，不由报文自报身份。`scopes` 按「租户＋环境＋运行角色」授权；`intents` 按「租户＋环境＋`invocation`」绑定原调用，并把 `request_digest`、锁定模型／配置与围栏摘要、`dispatch`／`owner` 双随机数、`PREPARED`→`SEND_INTENT` 一次性状态迁移纳入业务唯一性；`publication_heads` 按 `(tenant_id, environment_ref, lane_key, profile_digest)` 唯一，`attestations` 与发布头同键绑定。观察时点取自发布主库 `clock_timestamp()`，`expires_at` 必须大于 `confirmed_at` 且相差不超过 120 秒，`revision=0` 不能作为能力世代，`blocked` 撤销不能被续期覆盖，`IntentState` 不设自动 TTL 删除（永久去重保留另行设计）。用 `NOT NULL`／`UNIQUE`／`CHECK` 与作用域组合外键兜底，引用侧索引按查询与删除验证，不用可空列、空串、零值或伪造日期绕过唯一性；同键同参重验权后恢复原回执、同键异参拒绝。

**取舍／备选：** 备选「用 JSON 扩展字段承载配置摘要与资源上界」会把业务唯一键与授权字段藏进 `jsonb`，违反规范 §2 `:25`；备选「给未决意图加 TTL 自动清理」直接违反 `postgres.go` 注释「回收必须由经过设计和审计的永久去重保留机制承担」，故均不选。

### D7 事务、幂等、持久与角色围栏

`prepare` 与 `mark` 各自独立显式事务、`Read Committed`、`SET LOCAL synchronous_commit = on`，提交不可靠按 `ErrUncertain` 失败关闭；`journalCommand` 不设数据库重试循环，错误交上层按原调用查证。外部 Identity 双验权、计量合并准入与供应端请求 MUST 在事务外，禁止把网络准入或供应商请求放在数据库行锁内。持久表（`relpersistence='p'`）、WAL／`fsync`／`full_page_writes`、非备库、登录身份直接参与 `SECURITY DEFINER` 范围检查、运行角色非对象所有者／无角色成员／不持底层表权限，共同构成运行时围栏；只读能力入口是可读不可写且无三个发布函数 `EXECUTE` 的独立角色。未知发送保持原状态供恢复、不重发、不换键，主备切换须保证已确认意图不丢失并隔离旧主，从旧备份恢复须先查证全部未决调用并建立禁止重发边界；RPO/RTO、PITR 与保留窗口标「建议／待签认」。

**取舍／备选：** 备选「用 `synchronous_commit=off` 或读副本降低延迟」会丢失已确认意图或读到旧世代，违反 `postgres.go`/`bounds_read.go` 预检；备选「由应用启动时自动迁移与授权」违反规范 §1 `:13`／§5 `:41` 迁移与运行角色分离，故均不选。

### D8 精简、敏感数据与差异／门禁移交

不存明文 token／Bearer、厂商密钥、原始请求与供应商响应正文、敏感全文日志、模型／提示词／工具正文、跨域镜像或第二主数据源；业务、审计和技术日志分离。生产／非生产库、账号、凭据隔离；`grants/` 式白名单授权、迁移与运行角色分离、只读角色不获写能力。归属冲突（Q3）、方案评审稿状态、目录与历史迁移口径冲突、协议待联签（Sidecar 5 项必附条件、`SSE-04`、私有线规）、门禁冲突（`DG/HG/CPDB/HWDB/WEDB/MDB-G*`、`P0-BG`／`REL-05`）与历史证据冲突分开登记，交 `MGADB-Q1`–`Q5` 与 `MGADB-G1`–`G3`，均 `GATE_PENDING`；增量规格不并入 `openspec/specs/`，归档 ≠ 解除 ≠ 启用。

**取舍／备选：** 备选「以严格校验通过、四制品齐全或测试夹具可跑作为结构冻结」混淆材料完整性与责任域签认；备选「顺手把 Sidecar 送审、私有线规与回执候选一并定版」跨责任域且超出 doc-only，故均不选。

## 库表清单（业务事实级，不是 DDL）

### A · 派遣意图与授权范围（`gateway-dispatch`／Schema `gateway_dispatch`）

| 表／函数 | 必须保存的事实／动作 | 业务键与并发约束 | 基线状态 |
|---|---|---|---|
| `scopes` | 租户、环境、允许写意图的运行角色 | 「租户＋环境＋角色」唯一，由数据库所有者预置；删除授权范围使原在途意图不可被绕过 | 首版表 |
| `intents` | 原调用标识、规范化 `request_digest`、锁定配置／围栏摘要、`dispatch` 与 `owner` 双随机数、状态与时点 | 「租户＋环境＋`invocation`」唯一；同键同参恢复原状态、同键异参拒绝；`PREPARED`→`SEND_INTENT` 只迁移一次；无自动 TTL 删除 | 首版表 |
| `prepare_intent` / `mark_send_intent` / `intent_state` | 持久准备、一次性消费首次许可、按原键查证状态 | `SECURITY DEFINER` 内加锁与范围检查；函数只投影获准列，原执行随机数对运行角色不可读 | 首版函数 |

### B · 运行能力确认与发布世代（`execution-bounds`／Schema `execution_caps`）

| 表／函数 | 必须保存的事实／动作 | 业务键与并发约束 | 基线状态 |
|---|---|---|---|
| `publication_heads` | 租户、环境、通道、`profile_digest`、发布者、世代 `revision`、`blocked` 撤权 | 按 `(tenant_id, environment_ref, lane_key, profile_digest)` 唯一；`revision=0` 为未发布；`blocked` 一旦持久不可被续期清除 | 首版表 |
| `attestations` | 观察确认时点、有效期、资源上界 `jsonb`、撤销时点 | 与发布头同作用域键绑定；`expires_at > confirmed_at` 且 ≤120 秒；撤销后同代不续期；`jsonb` 单元素、正整上限、≤256 KiB | 首版表 |
| `publication_state` / `publish_bounds` / `revoke_bounds` | 查发布世代与阻断、提交观察确认、持久撤销 | `SECURITY DEFINER` 内按主库时钟复核新鲜度；发布者与函数所有者登录角色分离 | 首版函数 |

**只读投影：** `dispatch/bounds_read.go` 的 `CurrentBounds` 在同一主库快照 JOIN 两张表，过滤 `revision>0`、`NOT blocked`、`revoked_at IS NULL`、确认时点 ≤ 语句时点 < 有效期；不新增表、不复制权威、不读副本。

### 方案 §2 → 设计基线映射

| 方案 §2 实体 | 设计基线 | 说明 |
|---|---|---|
| `execution_caps.attestations/publication_heads` | B 组 2 表 + 3 函数 | 方案明确到物理 Schema 名，代码只读／发布协议与之一致 |
| `gateway_send_intent`（逻辑名） | A 组 `scopes` + `intents` + 3 函数 | 「物理表以现有实现迁移为准」，按消费方最小协议收敛 |
| `gateway_receipt`（逻辑名） | 候选，默认关闭 | §6.1 第 4 步「证据回读」与 API §3.4 `GatewaySendReceipt` 线规未冻结，不建首版表 |
| §3.2 开门／关门集合、`NOT_SENT_FENCE`／`FINAL_NO_CHARGE` | 候选，默认关闭 | 任务中心私有门禁与计量释放证据的联审候选，不以候选扩表 |
| §2「仅为无法复用的持久事实建表」 | 不建表清单 | 外域事实走权威 API，不复制账本／身份／任务状态 |

## 不建表清单与候选状态

| 不建对象 | 依据与替代 | 状态 |
|---|---|---|
| 计量账户／账本／锁价快照／费率版本 | 方案 §1.3「不承担外域职责」；由 `meter`／`task_tariff` 权威 API 校验 | 拒绝，不入库 |
| 任务／身份／审批／额度镜像、员工与委托凭据 | 规范 §1 `:9` 优先访问权威 API；方案 §3.2 只保留稳定引用 | 拒绝，不入库 |
| 供应商原始请求／响应正文、模型与提示词正文、厂商密钥／Bearer | 规范 §6 `:48`、方案 §3.5.2 步骤三与 API §3.4「无正文/密钥」 | 拒绝，不入库 |
| 逐接口私有操作命令表、全局事件收件箱、平行统计库、第二主数据源 | 方案 §2 精简原则与规范 §4 `:37` 事务发件箱只在确需可靠投递时同域写入 | 拒绝，不入库 |
| `gateway_receipt`、用量证据、开门／关门集合、未发送围栏 | §6.1 第 4 步与私有线规未冻结；按方案「逻辑名」与联审候选口径另评 | 候选，默认关闭 |
| `schema/001|008|009_*.sql` 编号迁移、`execution_caps.sql`／`gateway_dispatch.sql` 旧名 | 前者是测试夹具，后者是[引擎设计](<../2026-12-29-dashu-workflow-engine-db/design.md>) `:218-219` 归档历史证据 | 历史证据，不作目标入口 |

## 事务边界与并发裁决

| 场景 | 裁决 |
|---|---|
| 持久准备 | `gateway_dispatch.prepare_intent` 独立显式事务提交；唯一键决定能否请求准入，同键重放按 `ErrReplay` 查原调用 |
| 首次发送权 | 出站前 Identity 复核后 `mark_send_intent` 一次性状态迁移；提交 `true` 也须本地 `Commit` 成功才出站；回放不返回 `true` |
| 能力观察与发布 | 主库 `clock_timestamp()` 作观察起点，`publish_bounds` 提交世代与上界；`revoke_bounds` 持久撤销与刷新互斥 |
| 查证与恢复 | `intent_state`／`publication_state` 只读投影；提交未知、重启、断流、结算回执丢失一律按原键查证，未知保留原状态与占额 |
| 跨库／跨域 | 两库各自本地事务；与 Identity、计量、任务中心、供应端无分布式事务，外部调用在事务外；禁止持锁调用网络 |
| 角色与所有权 | 三类运行角色互不共用；登录身份参与范围检查，拒绝 `SET ROLE`、角色成员、对象所有者与表级直写权限；迁移／授权由 DBA 独立完成 |

## 方案问题与协议问题登记

| 类别 | 问题 | 承接责任域 | 默认阻断 |
|---|---|---|---|
| 归属冲突 | 两扩展库归 `model-gateway-adapter` 为 `Q3` 送审口径，未签认；不计 12 部署单元 | 网关适配／运维／数据库负责人 | 不物理移动目录、不改归属登记、不新增第 14 库、不挂控制面 |
| 方案状态 | 模型网关技术方案与 API 分册均为评审稿／联评候选，§3.5 物理部署须先签认 | 网关适配／Identity／计量／任务中心 | 不把评审稿当实施规格，不改字段与报文，不开放生产路由 |
| 目录口径 | 代码测试读 `../schema/001|008|009_*.sql`、归档设计登记 `<库名>.sql`，最终裁决为 `database/<库名>/schema.sql` | 网关适配／数据库负责人 | 不改测试路径、不恢复统一根、不写第二套基线，交 `MGADB-Q1` |
| 协议待联签 | Sidecar 5 项必附条件、`SSE-04`、私有门禁／证据线规、`X-Dashu-Invocation-ID` 目标投影 | Higress／网关适配／计量／任务中心 | 候选默认关闭，不注册监听、不建 Service、不勾选 `SSE-04` |
| 门禁状态 | `DG/HG/CPDB/HWDB/WEDB/MDB-G*` 与 `P0-BG`／`REL-05` 均保持原状态 | 验收责任域／有权发布人 | 不以静态校验或归档提前销项，不勾选 Case |
| 历史证据 | Governance 历史引用、编号迁移线索、`pilot/verify.py` 隔离双实例试点 | 网关适配／数据库负责人 | 不以历史实现或试点结果反推基线，不执行历史迁移、回填或双读 |

## Risks / Trade-offs

- [Q3 归属未签认即把两库目录物理移动或改挂控制面] → 保持 13 库／7 工程标识与 12 部署单元计数，`MGADB-G1` 默认阻断，只登记差异。
- [测试夹具口径与唯一基线入口并存，产生双份 DDL 或漏改测试] → 设计侧明确唯一结构基线；`MGADB-Q1` 裁决接线方式前不改代码、不执行初始化，禁止通配执行候选／历史／测试 SQL。
- [首版 4 表被误读为已覆盖回执、围栏与门禁] → 候选清单与方案 §6.1 第 4 步显式标注「未实现、默认关闭」，私有线规冻结前不扩表、不新增状态枚举。
- [为降低延迟放宽 `synchronous_commit`／读副本或让应用自动迁移授权] → 构造函数预检与 D7 围栏拒绝，迁移与运行角色分离由 DBA 承担。
- [把 `SECURITY DEFINER` 函数签名当作已验证的函数体] → 设计只登记契约签名，函数体、约束、索引与 `grants/` 授权在经授权的 SQL 交付与隔离库复验中验证。
- [严格校验／四制品齐全被当作结构冻结或放行] → `MGADB-G1`–`G3` 全 `GATE_PENDING`，归档不关门禁，增量规格不并入 `openspec/specs/`。

## Migration Plan

1. **设计裁决（本变更，doc-only）**：完成两库归属、4 表／6 函数与候选清单、目录与注释契约、事务与角色围栏、六类冲突与门禁登记；`openspec validate dashu-model-gateway-adapter-db --strict` 通过不等于签认或冻结。
2. **归属与结构签认（`MGADB-G1`）**：网关适配、运维、数据库负责人与安全复核 `Q3` 送审口径、目标表清单、命名口径与 `MGADB-Q1`；期间不落地目录与 SQL、不改代码测试路径、不宣称门禁已过。
3. **经授权的 SQL 交付与空库初始化**：按最终裁决产出两份 `database/<库名>/schema.sql` 评审稿（仍标非冻结），由 DBA 在两个独立空库以 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 执行同一份结构，收回 `PUBLIC` 并按白名单显式授权三个运行角色；应用启动不改表结构，不执行历史迁移或回填。
4. **同条件复测与门禁**：以 `GATEWAY_TEST_POSTGRES_DSN`／`GATEWAY_TEST_BOUNDS_SCHEMA_DIR` 隔离库复测逐字段中文注释、跨库外键 0、作用域组合键、同键异参／重放反例、能力撤销与 120 秒有效期、角色围栏与 `SECURITY DEFINER` 越权反例、WAL／持久表预检；核对 `go test`、`go vet`、`go test -race`。
5. **真实联验与放行（`MGADB-G2`／`MGADB-G3`）**：按方案 §3.5.3 阻断与 §3.4 故障注入、§6.1 第 4/5/6 步与适用验收 Case 验证双 Higress 实例竞争、崩溃恢复、唯一物理发送、许可回包丢失、能力撤销与结算回执，再由有权发布人放行；回退优先撤回应用流量或兼容读写，不以反向脚本当数据恢复。

## 校验与工具边界

按[OpenSpec 约束 V1.0](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §2 执行 `openspec validate dashu-model-gateway-adapter-db --strict` 与 `openspec status --change dashu-model-gateway-adapter-db`；相对链接、锚点、`MGADB-01`–`08` 对应靠静态复核。逐字段中文行上注释按 `check_column_notes` 口径核验、覆盖两份 `database/<库名>/schema.sql` 的 4 张首版表；统一 `database/` 根的 `SCHEMAS`／`SERVICES` expected 文件名、`check_refs`／`check_link`／`extra` 与输出计数属已废弃口径，不再作为门禁依据。`openapi.execution-bounds-v1-review.yaml` 与 `pilot/verify.py` 只校验协议／隔离试点，不校验库表命名或字段注释；隔离库执行或归档都不关闭 `GATE_PENDING` 门禁。

## 需求与设计裁决对应

| 规格要求 | 主要设计裁决 |
|---|---|
| `MGADB-01` | [D1](design.md#d1-单一权威与设计分层方案定归属sql-定字段)、[方案问题与协议问题登记](design.md#方案问题与协议问题登记)历史证据行 |
| `MGADB-02` | [D2](design.md#d2-两库归属与独立事务边界)、[方案 §2 → 设计基线映射](design.md#方案-2--设计基线映射) |
| `MGADB-03` | [D3](design.md#d3-精简表清单2-库-4-张首版表与-6-个受限函数)、[库表清单](design.md#库表清单业务事实级不是-ddl)、[不建表清单与候选状态](design.md#不建表清单与候选状态) |
| `MGADB-04` | [D4](design.md#d4-目录与-sql-命名契约及历史口径差异) |
| `MGADB-05` | [D5](design.md#d5-字段级中文注释契约)、[校验与工具边界](design.md#校验与工具边界) |
| `MGADB-06` | [D6](design.md#d6-作用域唯一性状态与期限不变量) |
| `MGADB-07` | [D7](design.md#d7-事务幂等持久与角色围栏)、[事务边界与并发裁决](design.md#事务边界与并发裁决) |
| `MGADB-08` | [D8](design.md#d8-精简敏感数据与差异门禁移交)、[Risks / Trade-offs](design.md#risks--trade-offs)、[阶段边界与门禁移交](design.md#阶段边界与门禁移交) |

## Open Questions

| 编号 | 待决项 | 承接责任域 | 默认阻断 |
|---|---|---|---|
| `MGADB-Q1` | 两份 `database/<库名>/schema.sql` 与 `schema/001|008|009_*.sql` 测试夹具、`GATEWAY_TEST_BOUNDS_SCHEMA_DIR` 的接线方式及是否保留编号迁移为历史证据 | 网关适配＋数据库负责人 | 不改代码测试路径、不恢复统一根、不写第二套基线、不执行正式空库初始化 |
| `MGADB-Q2` | `Q3` 送审归属由网关适配／运维／运维复核签认；两扩展库「不计 12 单元」与 Sidecar 伴随容器的部署归属如何登记 | 网关适配＋运维＋数据库负责人 | 不物理移动目录、不改归属登记、不新增第 14 库、不挂控制面、不新增独立 Deployment |
| `MGADB-Q3` | 回执、用量证据、开门／关门集合、`NOT_SENT_FENCE`／`FINAL_NO_CHARGE` 候选的物理表名／字段、启用次序与私有线规冻结 | 网关适配＋计量＋任务中心 | 候选默认关闭、不进基线、不执行迁移，不新增正式状态枚举 |
| `MGADB-Q4` | 意图状态永久去重保留窗口、能力确认／撤销审计留存、RPO/RTO／PITR 与同步复制、旧主隔离参数；并发持久准备的回执稳定性（P2 观察：`prepare_intent` 无行 `FOR UPDATE` 时第二个事务 INSERT 撞 `pk_intents` 抛 `unique_violation`、NULL `reservation` 触发 `ck_intents_marked`，均由 `journalCommand` 映射 `ErrUnavailable` 失败关闭），是否用 `EXCEPTION WHEN unique_violation` 或 `INSERT ... ON CONFLICT` 转稳定 `REPLAY`／`CONFLICT` 及由此对 `ErrUncertain` 查证路径与并发回执断言的影响 | 网关适配＋数据库负责人＋运维 | 建议值标「建议／待签认」，不冻结数值，不以短期缓存清理未决意图；裁决前保持 6 个函数体与 4 表／6 函数结构不变，不改 DDL |
| `MGADB-Q5` | 三个运行角色的最小授权范围、`SECURITY DEFINER` 函数所有者与登录角色分离证据、生产密钥与备份恢复证据 | 网关适配＋安全／运维责任域 | 不改动既有授权配置、不重授正式角色、不把只读投影当实时权威、不宣称专项验收完成 |

## 阶段边界与门禁移交

| 门禁 | 内容 | 销项证据 | 状态 |
|---|---|---|---|
| `MGADB-G1` | 设计冻结、`Q3` 归属与 4 表／6 函数／目录注释契约签认、`MGADB-Q1`／`Q2`／`MGADB-Q4` 并发回执稳定性裁决、两份 `schema.sql` 交付与空库初始化、同条件复测 | 责任域联签、严格校验、逐字段注释核验记录、DBA 单事务执行与角色隔离记录、隔离库约束／重放／撤销／越权反例与并发持久准备回执稳定性复测证据 | `GATE_PENDING` |
| `MGADB-G2` | 回执／围栏／门禁候选与私有线规联合签验、Sidecar 5 项必附条件、`SSE-04` 协议放行、`HG-G*`／`DG-G*` 状态承接 | 网关适配／计量／Identity／任务中心联签、§3.4 故障注入与双实例竞争实测、结构变更评审记录 | `GATE_PENDING` |
| `MGADB-G3` | 真实联验与上线放行 | 有权发布人按适用验收 Case 与上线门禁给出，含 `P0-BG`／`REL-05`、真实供应端请求与预占／结算回执证据 | `GATE_PENDING` |

## 后续真实联验计划（未执行）

按[04 代码组织与分层规范 §3.1](<../../../../dashu-document/02-约束规范/04 - 代码组织与分层规范 V1.0（评审稿）.md>)登记六步，本变更设计阶段不执行、不勾选 `P0-*`／`REL-*`／`BG-*` Case：自动数据注册（两库独立空库、最小角色与白名单授权、持久表与 WAL 参数）→ 前置流程补齐（可信 Higress 来源与持有者证明、锁版路由／能力实例、计量 `reservation-admissions` 服务端）→ 实际业务调用（首次验权、持久准备、合并准入、出站前复核、`SEND_INTENT` 与唯一物理发送、能力发布／撤销）→ 断言（同键同参原状态且许可不重放、同键异参拒绝、跨租户拒绝、16 次同调用仅 1 次测试出站、撤销后供应端请求数为零、三角色越权被拒）→ 复测（`mark` 提交未知、进程重启、断流、许可回包丢失、能力世代撤销、结算回执丢失与恢复后未决调用查证）→ 收尾（清理隔离实例与证据脱敏登记，不改写正式基线或门禁状态）。

## 实施核验记录（2026-12-29，用户裁决落地）

用户后续指令「数据库设计需放在代码的 database 目录下」与 [D4](design.md#d4-目录与-sql-命名契约及历史口径差异)／`MGADB-04` 一致，按经授权交付两份仍标「评审稿，非冻结」的结构基线：[派遣库](<../../../../model-gateway-adapter/database/gateway_dispatch/schema.sql>) `database/gateway_dispatch/schema.sql`（`scopes`／`intents` 与 3 个受限函数）、[能力库](<../../../../model-gateway-adapter/database/execution_caps/schema.sql>) `database/execution_caps/schema.sql`（`publication_heads`／`attestations` 与 3 个受限函数）。一库一目录、目录名为 Schema 名、文件名统一 `schema.sql`，不恢复统一 `database/` 根、不另设候选或第二套基线；`schema/001|008|009_*.sql` 测试夹具接线仍属 `MGADB-Q1`，未改代码测试路径。

隔离 PostgreSQL 19 两个独立纯空库（空 `search_path`、未预装扩展）按 `psql -X --single-transaction -v ON_ERROR_STOP=1 -f` 分别加载成功：派遣库 2 表／14 字段／23 约束／0 外键／3 函数，能力库 2 表／18 字段／27 约束／1 作用域组合外键／3 函数，跨库外键 0；32 个字段的中文行上注释齐备，6 个函数签名与 `dispatch/*.go` 的权限预检逐字一致，函数默认 `PUBLIC EXECUTE` 已逐个收回。`scopes` 与 `intents` 不建引用外键，以便删除授权范围即时撤权，范围由三个受限函数在语句内以 `session_user` 复核；`attestations` 以四列组合外键绑定发布头。

24 项隔离实例反例全部符合契约：`NewPostgresJournal` 权限预检（含对象所有者围栏）通过；`prepare_intent` 的 `NEW`／同键同参 `REPLAY`／目标环境已预置 `scopes` 时换环境或换摘要 `CONFLICT`／无授权范围或跨租户 `UNAVAILABLE`（换环境且目标环境未预置范围时先返回 `UNAVAILABLE`，与 `CONFLICT` 同为拒绝，仅前提不同）；`mark_send_intent` 超 2 分钟与过期许可、`owner` 错配、首次成功与重放拒绝；`intent_state` 只投影获准列、删除授权范围后零行、运行角色直改表被拒；`publish_bounds` 首次世代 1／续期世代 2／旧世代、过期观察与撤销后续期拒绝，`expires_at = confirmed_at + 2 minutes` 与未撤销状态成立；`publication_state` 撤销后 `(2, true)`、只读投影有效与撤销后零行、只读角色不具三个发布函数 `EXECUTE`。

以上只作隔离实例 DDL 自洽证据，未落成 CI 夹具或验收 Case，实例复测后已停止。`MGADB-Q1`–`MGADB-Q5` 与 `MGADB-G1`–`MGADB-G3` 全 `GATE_PENDING`，21/21 设计核验任务与「增量规格不并入 `openspec/specs/`」口径不变；DBA 正式空库初始化、三个运行角色白名单授权与 `GATEWAY_TEST_POSTGRES_DSN` 同条件复测仍待授权。本条不代表责任域联签、结构冻结、真实联验或生产放行。

复核登记（2026-12-29，只读评审反馈）：无 P0、不调整 DDL；1 个 P2 并发回执稳定性观察项只登记为 `MGADB-Q4`／`MGADB-G1` 待决，1 处证据表述精度差按「目标环境已预置 `scopes`」补正前提，结论与门禁状态不变。`GatewaySendReceipt` 的 `UNKNOWN`／`provider_ref`／`usage_ref` 属响应读模型，按 `gateway_receipt` 候选默认关闭不补列；`schema/001|008|009_*.sql` 测试夹具目录仍由 `MGADB-Q1` 承接，不执行正式空库初始化或 `GATEWAY_TEST_POSTGRES_DSN` 同条件复测。

## 归档记录（2026-12-29）

按[OpenSpec 约束 V1.0](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)以 `openspec archive dashu-model-gateway-adapter-db --skip-specs -y` 归档为 doc-only 变更 `2026-12-29-dashu-model-gateway-adapter-db`；归档输出 `Task status: ✓ Complete`、跳过规格更新，仅有一项非阻断提示（`proposal.md` 的 Why 超过 1000 字符），与已归档的 `database-service-layout` 同类。归档前 `openspec validate dashu-model-gateway-adapter-db --strict` 通过、4/4 制品齐全、21/21 任务完成（`openspec instructions apply` 为 `all_done`）、四件套相对链接可解析。

归档后已把四件套的 71 处相对链接按 `openspec/changes/archive/2026-12-29-dashu-model-gateway-adapter-db/` 迁移并复核全部链接与锚点 0 失效；增量规格未合并进 `openspec/specs/`，主规格仍只有 `control-panel-api-contract`／`workflow-definition-api` 两项。归档索引与接口评审状态清单未在本轮追加登记。

**归档 ≠ 解除 ≠ 启用。** `Q3` 送审归属、`MGADB-Q1`–`MGADB-Q5`、`MGADB-G1`–`MGADB-G3` 全 `GATE_PENDING`；候选默认关闭，`schema/001|008|009_*.sql` 测试夹具接线、`MGADB-Q4` 并发回执稳定性裁决、DBA 正式空库初始化与 `GATEWAY_TEST_POSTGRES_DSN` 同条件复测均待授权；两份 `schema.sql` 仍标「评审稿，非冻结」，4 表／6 函数结构与门禁状态不变。12 部署单元、13 库／7 工程标识、控制面公开 V1.0.10 与 `P0-BG`／`REL-05`／`SSE-04` 状态不变，不勾选责任域联签、结构冻结、契约冻结、真实联验或生产放行。
