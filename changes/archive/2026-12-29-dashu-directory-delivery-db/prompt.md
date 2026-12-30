## 角色

你是一位专业的系统架构师和软件工程师。

## 背景

「大树」项目已完成技术方案设计与各模块 API 设计；前几轮已按同一 doc-only 口径为 13 个逻辑库中的 12 个交付库表设计裁决与代码仓 `./database/{库名}/schema.sql` 评审稿。`directory-delivery`（Schema `directory_delivery`）归 `dashu-identity` 是[13 库归属映射](<../../archive/2026-12-28-database-service-layout/design.md#归属映射设计裁决送审口径不是签认>)的「送审口径，Q3 复核」；[identity-db 设计 D2](<../../archive/2026-12-28-identity-db/design.md#d2-库归属按库名目录隔离角色与三类目录语义>)明确两库按库名目录隔离、分别持有独立 `schema.sql`，但该设计只覆盖 `identity_auth` 的 18 张目标表。第二库既无库表设计裁决、也无 `database/directory_delivery/schema.sql`，是 13 库中唯一缺 `schema.sql` 的一库。

## 需求（用户已指令「补齐」）

1. 按前几轮同一 doc-only 口径，给 `directory-delivery` 归属与精简表清单裁决，交付活跃变更 `2026-12-29-dashu-directory-delivery-db/` 的 proposal.md / design.md / tasks.md / `specs/directory-delivery-db/spec.md`。
2. 按用户「补齐」授权单独交付代码仓 `dashu-identity/database/directory_delivery/schema.sql` 评审稿，头部注明「评审稿，非冻结」、依据、唯一现行口径、不冒充正式空库入口、不启用候选、对象限于单库 Schema。
3. 每个字段正上方紧贴一行中文 `--` 注释（含义和用途；取值：范围、单位、是否可空等），写出状态枚举与迁移、发布代次／序号、`sha256:` 摘要格式、UTC 时点与有效期、条件必填与由业务契约校验的部分。
4. 作用域由可信上下文 `tenant_id`／`environment_ref` 与稳定对象标识构成；用 `NOT NULL`／`UNIQUE`／`CHECK` 与 `pk_`/`uk_`/`ck_`/`fk_` 命名约束、作用域组合外键兜底；不设跨库引用，`COMMENT ON TABLE` 保留但不替代行上注释。

## 约束

1. 满足[数据库设计规范 V1.1](<../../../../dashu-document/02-约束规范/02 - 数据库设计规范 V1.1（评审稿）.md>) §1–§7 与各约束规范；库表精简、维护性好。
2. **不以代码为基准，而以技术方案为基准**：[身份认证服务技术方案-正式版-V1.0](<../../../../dashu-document/06-补充资料/01-专项与评审/身份认证服务技术方案-正式版-V1.0.md>) §1/§6/§6.1/§6.1.1、[总体方案 V3.5](<../../../../dashu-document/01-技术方案/大树总体技术方案-正式版-V3.5.md>) §2/§2.0.1/§11 与[身份认证服务 API 协议 V1](<../../../../dashu-document/03-接口协议/01-平台权威契约/身份认证服务 API 协议-正式版-V1.md>)（只用于稳定标识、幂等键域、撤权目标与事件信封语义对齐）为唯一权威基准；`internal/directorycheckpoint/001_checkpoint.sql`、`runner.go`、`source.go`、`internal/pgstore/binding_sync*.go`、`internal/identity/binding_sync.go` 及同域测试只作只读事实线索，不反推为规范、不照抄历史结构当目标基线，只作事实线索并登记差异。
3. 当前不需要编码，保证方案与协议合理性；严格不建身份凭据／令牌／一次性码、会话与委托、`identity_auth` 18 张表镜像、审批／权限／任务／计量／成果跨域镜像、企业目录完整副本与员工敏感全文、厂商原始报文、全局事件收件箱、逐接口命令表与第二套基线。

## 约定与最终裁决（沿用前几轮）

模块代码仓 `./database/{库名}/schema.sql`（相对模块代码根）是唯一现行口径：一库一目录、目录名为库名（Schema 名）、文件名统一 `schema.sql`，所有环境共用同一套结构口径，环境差异只限连接、账号、凭据与授权。`dashu-ai-services` 仓、统一 `database/` 根 `<库名>.sql` 正式空库入口、13 份基线名、`check_layout.py` 登记与跨仓改造清单均已废弃（见[计量侧最终裁决](<../../archive/2026-12-29-dashu-metering-db/prompt.md>)）。

`identity_auth` 与 `directory_delivery` 两库分别持有独立 `schema.sql`、独立库／所有者／连接／最小权限运行角色与本地事务；本变更只补第二库，不改 `identity_auth` 既有基线、不改 13 库／7 工程标识计数、不新增第 14 库。归属冲突（Q3）、方案与评审稿状态、目录与历史夹具口径冲突、协议待联签、门禁冲突与历史证据冲突分开登记，交 `DDDB-Q1`–`DDDB-Q5` 与 `DDDB-G1`–`DDDB-G3`，均待决／`GATE_PENDING`。不运行 `openspec` CLI（环境不可用），不改 `openspec/config.yaml`、不归档本变更、不改[归档索引](<../../../../dashu-document/归档索引.md>)、增量规格不并入 `openspec/specs/`。
