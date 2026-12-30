# metering-persistence-alignment Specification

## Purpose

规定运行时持久层与两库评审稿目标结构的对齐口径和账务不变量，使预占、锁价、账本、命令回执与结算事实在 `meter` 本地事务内闭合，且不因实现交付把未冻结的结构基线写成已签认结论。

## Requirements

### Requirement: MPA-01 评审稿为持久层唯一目标结构

运行时持久层、角色门禁与测试夹具 SHALL 以 `dashu-metering/database/meter/schema.sql`（7 张表）与 `dashu-metering/database/task_tariff/schema.sql`（`versions` 16 字段）为唯一目标结构改写；旧列口径 `meter.balances` 可写余额表、`scope_kind`/`hard_limit`/`enabled`、7 列 `task_tariff.versions` 与 `../../schema/metering_service.sql` 历史夹具入口 MUST NOT 保留。两份 DDL 正文、逐字段中文行上注释与命名约束 MUST NOT 被代码交付改写或复制为第二份字段字典。

#### Scenario: 旧列名出现在运行时 SQL
- **WHEN** 静态核查在 `internal/metering`、`internal/task-tariff` 或测试中命中 `meter.balances`、`scope_kind`、`hard_limit`、`delta_reserved` 等旧列／旧表
- **THEN** 判定为未对齐并拒绝通过，不新增兼容视图或按配置切换双结构、不以旧迁移结构反推目标行为

#### Scenario: 评审稿被要求改字段
- **WHEN** 为方便实现有人提议在 `database/meter/schema.sql` 增删字段、索引或注释，或把 `schema.sql` 改名为历史编号脚本
- **THEN** 只登记差异并交 `MDB-Q4`/`MDB-G1`，DDL 保持「评审稿，非冻结」，代码适配目标结构而非反向改 DDL

### Requirement: MPA-02 两库归属与独立事务边界

`metering`（Schema `meter`）与 `task-tariff`（Schema `task_tariff`）SHALL 各由 `dashu-metering` 以独立数据库、所有者、连接、最小权限运行角色与本地事务访问；MUST NOT 出现跨库外键、JOIN、共享写账号或分布式事务。准入事务只保存可独立回读的不可变锁价快照，历史结算不访问当前费率库也不依赖其在线；`task-tariff` 的 `Q1` 送审归属仍为未签认口径。

#### Scenario: 结算时提议跨库联查
- **WHEN** 有人建议在结算事务中 JOIN `task_tariff.versions` 重算历史价格，或用同一写角色同时连两库
- **THEN** 拒绝并沿用 `invocations` 的 `price_snapshot`／`locked_tariff_version`，不新增共享账号、不建跨库事务

#### Scenario: 同一连接承载两个库
- **WHEN** 组合根把 `METERING_TASK_READ_DSN` 同一连接同时用于预算读取与费率读取之外的账务写入
- **THEN** 按两库独立连接与最小角色拆分，启动时校验连接目标与角色权限，不把只读角色升级为写账角色

### Requirement: MPA-03 账户与 append-only 账本不变量

`accounts` SHALL 按作用域／主体／单位／币种／周期／配置修订业务唯一，UTC 左闭右开周期且 `period_starts_at < period_ends_at`，`absolute_limit >= 0`，定点 `numeric(38,12)`；`ledger` 按账户＋事件键唯一且 append-only，同调用每账户只一笔 `HOLD`、一次结算或释放，纠正只追加冲正。`meter.balances` 只作由账本汇总的余额视图，MUST NOT 成为第二张可写账表。

#### Scenario: 重复事件键或原地改账
- **WHEN** 同一账户＋事件键被二次写入，或对 `ledger` 执行 UPDATE/DELETE
- **THEN** 由唯一约束与 `deny_ledger_mutation()` 触发器拒绝，不双计、不覆写历史、不用人工改余额解除冻结

#### Scenario: 未决占额定点值校验
- **WHEN** 写入 `RESERVED/RECONCILING` 时 `held_units` 与 `bound_units` 分别为 `"100"` 与 `"100.00"`，或 `"100"` 与 `"99.99"`
- **THEN** 前者按定点等价通过，后者由业务／运行校验拒绝，不以浮点、字符串比较或零值填补未知

### Requirement: MPA-04 调用、准入、结果核对与持久命令

`invocations` SHALL 在租户＋环境内以 `invocation_id` 唯一并约束物理调用、预占、出站、账本与回执一一对应；`invocation_scope` 存不可变适用范围与账户命中集合，`invocation_admissions` 存唯一首次发送权与原派发绑定，`invocation_resolution` 按原调用＋证据引用唯一并登记相反证据与恢复决定，`reservation_commands` 按「租户＋环境＋稳定调用方＋操作＋原键」唯一并持久原 HTTP 状态、规范化摘要与稳定回执。

#### Scenario: 同调用换派发或摘要冲突
- **WHEN** 持久层收到同 `invocation_id` 但不同 `dispatch_id`、`request_digest` 或原键的请求
- **THEN** 由组合外键、唯一约束与命令摘要比对拒绝并映射 `409001`／`409002`，不新增预占、不生成第二份许可

#### Scenario: 临时错误被缓存为永久回执
- **WHEN** 命令因 `503001`/`503002`/`503003`/`504001`/`502001` 失败，随后以原键查证
- **THEN** 只查回持久原回执或保持未决，不把临时结果写为终态、不换键盲重放事务外副作用

### Requirement: MPA-05 费率版本与不可变锁价快照

`task_tariff.versions` SHALL 保持版本唯一、`btree_gist` 时段不重叠、append-only，含币种、计量单位、分项费率、最小计费单位、定点精度、舍入方式与舍入时点；版本须覆盖调用与对账保留窗口。准入在 `meter` 事务内保存不可变锁价快照（资源／模型版本、供应商、计价单位、币种、分项、精度与舍入），预占按适用最高收费情形向上取足最小计费单位，结算按原快照规则舍入。

#### Scenario: 版本时段重叠或回填旧窗口
- **WHEN** 新费率版本与既有 `resource_scope` 的 `[effective_at, ends_at)` 重叠，或试图回填已结束窗口
- **THEN** 由排除约束与禁改触发器拒绝，不覆盖历史、不挑最新版本、不影响已提交调用的锁价快照

#### Scenario: 定点算例与舍入时点
- **WHEN** 按 M-05 算例上界 `0.484`、最终实耗 `0.2024` 分别预占与结算
- **THEN** 预占为 `0.49`、结算为 `0.20`、释放差额 `0.29`，不以缓存折扣低峰值假设、不用当前费率替换原版本

### Requirement: MPA-06 锁序、恢复与写后确认

事务 SHALL 遵循账户 → 调用 → 命令的固定加锁次序、小事务、禁止持锁调用网络；余额、即时权限与写后确认 MUST NOT 从滞后副本读。到点按持久下次查证时间扫描 `RESERVED`/`RECONCILING`，未知保留全额占额、依赖故障退避、证据冲突持久隔离升级；恢复后核查关键约束、账本、未决预占、原费率与锁价快照、回执与事件水位、撤权与周期归属，不改写已提交终态、不复活旧发送权。

#### Scenario: 持锁期间调用外部权威
- **WHEN** 有人在账户行锁内发起 Identity／网关证据 HTTP 调用，或建议两库两阶段提交
- **THEN** 装配与静态检查拒绝该路径，外部验真放在事务外并在事务内二次查状态，不制造跨库分布式事务

#### Scenario: 重启后未决调用恢复
- **WHEN** 进程重启且持久层存在 `RESERVED`/`RECONCILING` 调用与持久下次查证时间
- **THEN** 按原 `invocation_id`、原账户、原锁价快照与原命令键继续查证，不以超时判零实耗、不自动重派、不清除未决占额

### Requirement: MPA-07 精简、敏感数据、注释覆盖与门禁状态

持久层 MUST NOT 保存任务／身份／审批／额度镜像、网关 `SEND_INTENT` 与物理发送事实、供应商原始报文、模型／工具正文、敏感全文日志、明文 token／凭据或第二主数据源；域外标识只存稳定引用。8 张首版表与 119 个字段的逐字段中文行上注释、57 条命名约束、8 个显式索引、5 个外键与 4 个函数／触发器的覆盖口径 MUST 保持；候选 `quota_fulfillment`/`usage_projection` 默认关闭。

#### Scenario: 隔离空库自洽复测通过
- **WHEN** 目标空库单文件加载、逐字段注释计数与反例拒绝在隔离环境通过
- **THEN** 只记录结构与运行时 SQL 自洽证据；不执行正式空库初始化／回填／角色重授，不宣称 `MDB-Q1`–`MDB-Q5`、`MDB-G1`–`MDB-G3` 解除、`Q1` 归属签认、结构冻结或生产放行

#### Scenario: 敏感正文被要求入库
- **WHEN** 有人提议为诊断或恢复保存供应商原始回执、密钥或模型正文，或另建逐接口命令表
- **THEN** 按不建表清单拒绝，只保留稳定引用与脱敏最小审计意图，不新增第 9 张基线表或候选启用登记
