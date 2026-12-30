## Why

[总体方案 V3.5](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11（数据所有权及库表设计规范在 `:1650`）把 `dashu-identity` 列为接入域核心部署单元，要求每域独立库／访问身份、域内独立仓储与事务、禁止跨库 JOIN／外键／共享写账号，且「表数不是架构目标，必须先证明数据归属和持久化理由」。[身份认证服务技术方案 V1.0（正式版）](<../../../../dashu-document/06-补充资料/01-专项与评审/身份认证服务技术方案-正式版-V1.0.md>) §1/§6/§6.1/§6.1.1 界定身份服务边界与「必须保存的事实和并发约束」，明确建议关系数据库保存权威状态、缓存不充当权威、服务重启不得丢弃已撤销状态或已发签发据，并要求正式空库与历史兼容分离；[身份认证服务 API 协议-正式版-V1](<../../../../dashu-document/03-接口协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>) §0/§2.9/§4.1/§4.2/§5 给出稳定标识、幂等键域、`source_revision` 排序／去重坐标、撤权目标与事件信封语义。

[13 库归属映射](<../../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>) `:65` 把 `directory-delivery`（Schema `employee_org_sync`）归 `dashu-identity`，登记为**「送审口径，Q3 复核」**，依据是 `access/dashu-identity/internal/directorycheckpoint/001_checkpoint.sql` 与 `binding_sync_test.go`；[identity-db 设计 D2](<../../archive/2026-12-28-identity-db/design.md#d2-库归属按库名目录隔离角色与三类目录语义>) `:37` 明确「同工程标识下另有 `directory-delivery/`，两个逻辑库按库名目录隔离，分别持有独立 `schema.sql`」，但该设计只覆盖 `identity_auth` 的 5 组 18 张目标表。现状 `dashu-identity/database/` 下只有 `identity_auth/schema.sql`，第二库既没有库表设计裁决、也没有 `database/employee_org_sync/schema.sql`，只有 `internal/directorycheckpoint/001_checkpoint.sql`、`runner.go`、`source.go` 与 `internal/pgstore/binding_sync*.go`、`internal/identity/binding_sync.go` 等测试夹具／历史实现证据。这是 13 个逻辑库里唯一缺 `schema.sql` 的一库；用户已指令「补齐」。

前几轮最终裁决（见[计量侧最终裁决](<../../archive/2026-12-29-dashu-metering-db/prompt.md>)）已废弃 `dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 正式入口、13 份基线名、`check_layout.py` 登记与跨仓改造清单，模块代码仓 `./database/{库名}/schema.sql` 是唯一现行口径，所有环境共用同一套结构口径，环境差异只限连接、账号、凭据与授权。按[数据库设计规范 V1.1](<../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7、[接口与事件设计规范 V1.3](<../../../../dashu-document/02-约束规范/03 - 接口与事件设计规范 V1.3.md>)、[服务分层规范](<../../../../dashu-document/02-约束规范/01 - 整体服务分层、边界与职责规范 V1.0（评审稿）.md>)、[领域驱动设计规范](<../../../../dashu-document/02-约束规范/06 - 领域驱动设计规范 V1.0（评审稿）.md>)与[OpenSpec 约束 V1.0](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>) §1/§2，本轮按同一 doc-only 口径给出归属与精简表清单裁决，并按用户「补齐」授权单独交付 `database/employee_org_sync/schema.sql` 评审稿；本变更 doc-only，不代责任域签认。

## What Changes

- **DDDB-01 唯一权威与设计分层**：以总体方案 V3.5、身份认证服务技术方案 V1.0、数据库设计规范 V1.1、各约束规范、[归档索引](<../../../../dashu-document/归档索引.md>)与[接口评审状态清单](<../../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)为唯一基准；API 协议只用于稳定标识、幂等键域、撤权目标与事件信封语义对齐。设计只写库归属、核心关系、业务约束、事务边界与字段注释契约；字段类型、默认值、索引、约束名与注释正文归 `schema.sql`。`001_checkpoint.sql`、`runner.go`、`source.go`、`binding_sync*.go`、`binding_management.go` 及同域测试只作只读事实线索与差异登记，绝不反推为规范、不照抄其历史结构当目标基线。
- **DDDB-02 归属与两库隔离**：现行库名 `employee_org_sync`（13 库映射历史名 `directory-delivery`）归 `dashu-identity` 是「送审口径，Q3 复核」，不是责任域签认；`identity_auth` 与 `employee_org_sync` 两库分别持有独立 `schema.sql`、独立库／所有者／连接／最小权限运行角色与本地事务，不设跨库外键、JOIN、共享写账号或分布式事务，不引用 `identity_auth` 任何表。本变更只补第二库，不改 `identity_auth` 既有基线、不改 13 库／7 工程标识计数、不新增第 14 库、不合并两库、不改 12 核心部署单元。
- **DDDB-03 精简首版表清单与不建表清单**：按身份方案 §6 的「必须保存的事实」与 checkpoint／绑定同步语义收敛为 4 组 8 张首版表——员工组织关系同步检查点与发布世代、员工与组织绑定同步事实（稳定锚点＋最小投影）、稳定命令去重与持久回执、撤权／传播水位与来源引用时点；逐项给「首版／候选默认关闭」裁决。3 项候选（目录别名映射、漏送补偿队列、域内事务发件箱）默认关闭；严格不建身份凭据／令牌／一次性码、会话与委托、`identity_auth` 18 张表镜像、审批／权限／任务／计量／成果跨域镜像、企业目录完整副本与员工敏感全文、厂商原始报文、全局事件收件箱、逐接口命令表与第二套基线。
- **DDDB-04 目录与 SQL 命名契约**：唯一现行口径为 `./database/{库名}/schema.sql`（相对模块代码根），即 `dashu-identity/database/employee_org_sync/schema.sql`；一库一目录、目录名为库名、文件名统一 `schema.sql`，头部注明「评审稿，非冻结」、依据、不冒充正式空库入口、不启用候选、对象限于单库 Schema。所有环境共用同一套结构口径，环境差异只限连接、账号、凭据与授权；不恢复统一 `database/` 根、不设 `candidate/`／`_review/`／评审索引、不另写第二套基线。
- **DDDB-05 字段级中文注释契约**：每个字段正上方紧贴一行中文 `--` 注释（含义和用途；取值：范围、单位、是否可空等），写出状态枚举与一次性迁移、发布代次／序号、`sha256:` 加 64 位小写十六进制摘要格式、UTC 时点与有效期、条件必填以及由业务契约校验而非 DDL 限定的部分；`COMMENT ON TABLE` 保留但不替代行上注释，不在设计文档维护第二份手写字段字典。
- **DDDB-06 作用域、唯一性与状态／期限不变量**：作用域由可信上下文 `tenant_id`／`environment_ref` 与稳定对象标识构成，不接受报文自报主体；用 `NOT NULL`／`UNIQUE`／`CHECK`／`pk_`／`uk_`／`ck_`／`fk_` 命名约束与作用域组合外键兜底，不用可空列绕过唯一性，不以空串、零值或伪造日期代替未知事实；一来源键一员工锚点、一成员键一主体、同键同参返原回执、同键异参拒绝、未知按原键查证；域外标识只存稳定引用并由权威 API 在线校验。
- **DDDB-07 事务、幂等、并发与恢复边界**：员工组织关系同步事实闭合于 `employee_org_sync` 本地小事务，比较并推进（compare-and-advance）条件写、固定加锁顺序、外部调用在事务外、提交结果未知从新源读取权威头而不重发旧确认；发布代次／序号与 `source_revision` 由权威源单调推进，漏送／跳号先核对权威快照；撤权传播水位与在线拒绝事实分开记录，权威不可用失败关闭；幂等按稳定操作 ID＋请求摘要＋持久回执，重复不延长有效期。
- **DDDB-08 精简、敏感数据、差异与门禁移交**：业务、审计与技术日志分离，生产／非生产库与账号隔离，迁移与运行角色分离；分开登记归属冲突（Q3）、方案与评审稿状态、目录与历史夹具口径冲突、协议待联签、门禁冲突（`ID-G1`–`ID-G5`、Q1–Q9 与既有 `DG/CG/CPDB/...-G*`）与历史证据冲突，给出 `DDDB-Q1`–`DDDB-Q5` 与 `DDDB-G1`–`DDDB-G3`，均待决／`GATE_PENDING`；只交付提案、设计、增量规格、静态核验口径、任务清单与 SQL 评审稿，不写业务代码、迁移脚本或初始化 DDL，不改 `identity_auth/schema.sql`、`internal/*`、既有授权配置或测试夹具路径，不执行回填／角色重授／正式空库初始化，不启用候选，不宣称责任域联签、结构冻结、契约冻结、真实联验或生产放行，增量规格不并入 `openspec/specs/`。

## Capabilities

### New Capabilities

- `directory-delivery-db`：`dashu-identity` 第二逻辑库 `employee_org_sync`（13 库映射历史名 `directory-delivery`）库表设计的唯一权威与送审归属／两库隔离边界、精简首版表与候选清单、目录与 SQL 命名契约、字段级中文注释、作用域／状态／期限不变量、事务幂等与传播水位、精简敏感数据口径以及阶段门禁，覆盖「哪些员工组织关系同步事实该持久化、由哪一库拥有、SQL 建在何处、候选与门禁如何移交」的可判定口径。

### Modified Capabilities

无。[`identity-db` 设计](<../../archive/2026-12-28-identity-db/design.md>)、[两级布局裁决](<../../archive/2026-12-28-database-service-layout/design.md>)、[三类目录语义裁决](<../../archive/2026-12-28-database-directory-governance/design.md>)、[计量最终裁决](<../../archive/2026-12-29-dashu-metering-db/design.md>)与[最新一轮四制品](<../../archive/2026-12-29-dashu-model-gateway-adapter-db/design.md>)仅作为「13 库／7 工程标识与 Q3 送审口径、`identity_auth` 18 张表既有基线、代码仓 `database/<库名>/schema.sql` 最终裁决、逐字段中文注释先例、送审口径不是签认」的对齐依赖，其正式要求不变；本变更**不改 `identity-db` 既有裁决**（`ID-G1`–`ID-G5`、Q1–Q9 不代签、不销项），不合并进 `openspec/specs/`。

## Impact

涉及[总体方案 V3.5](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11、[身份认证服务技术方案 V1.0](<../../../../dashu-document/06-补充资料/01-专项与评审/身份认证服务技术方案-正式版-V1.0.md>) §1/§6/§6.1/§6.1.1、[身份认证服务 API 协议](<../../../../dashu-document/03-接口协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>) §0/§2.9/§4.1/§4.2/§5（只用于稳定标识、幂等键域、撤权目标与事件信封语义对齐，字段及报文唯一正文仍在该协议）、[数据库设计规范 V1.1](<../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7、[OpenSpec 约束 V1.0](<../../../../dashu-document/02-约束规范/07 - OpenSpec 规范驱动开发约束 V1.0.md>)、[归档索引](<../../../../dashu-document/归档索引.md>)与[接口评审状态清单](<../../../../dashu-document/03-接口协议/04-索引与台账/接口评审状态清单.md>)的数据归属与门禁状态口径；以及 `dashu-identity/database/employee_org_sync/schema.sql` 评审稿交付、逐字段中文注释核验与隔离临时 PostgreSQL 空库自洽验证。统一 `database/` 根 `<库名>.sql` 正式入口、13 份基线名与 `check_layout.py` 登记已由前几轮最终裁决废弃。

归属签认、结构冻结、目录权威接线、私有线规联签、空库同条件复测与放行证据由各责任域提供；本变更只登记设计侧裁决与阻断条件，不跨责任域代签。总体 §2 的 12 个核心部署单元、13 个逻辑库归 7 个工程标识、控制面零业务库与公开 V1.0.10、`ID-G1`–`ID-G5`／Q1–Q9、`DG/CG/CPDB/...-G*` 与 `P0-BG`／`REL-05` 状态不因本设计改变。
