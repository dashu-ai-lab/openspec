# artifact-commit-transaction Specification

## Purpose

规定成果提交事务、统一锁序、锁外核验与锁内复核、完整性证据三层、跨纪元围栏与原键恢复，使成果域的既成事实与员工可见性、任务终态和接纳保护各自独立判定。

## Requirements

### Requirement: ACT-01 创建批次事务与统一锁序

创建批次 SHALL 在 `artifact` 单库本地事务内按原键读主库、核当前准入，并同事务插入 `submission`、冻结 `submission_item` 与 `upload_part`、容量预占与 `artifact_operation` 原命令回执；统一锁序为配额行 → 批次父行 → 逻辑成果按 ID 顺序 → 冻结清单项／段／操作及 hold 按稳定主键顺序，禁止跨库外键、JOIN、共享写账号或分布式事务。

#### Scenario: 并发同键创建
- **WHEN** 多个请求以同一原 `submission_key` 与同参并发创建
- **THEN** 唯一索引兜底后按新快照读同原键返回同一受理回执，只产生一个批次、一份预占与一个原命令回执

#### Scenario: 持锁发起远端核验
- **WHEN** 实现试图在配额行或批次父行锁内调用任务中心、Engine、身份、对象存储或 KMS
- **THEN** 判定违反锁外核验边界并拒绝该实现路径，外部调用一律在事务外

### Requirement: ACT-02 最终提交事务与可见性分离

最终短事务 SHALL 在锁后重查原回执、原清单、活动资格证据时间、全段版本及本地 hold，同事务追加逻辑成果（head 初始为空）、不可变版本、内容定位、`submission_item` 版本关联、`commitment` 与证明明细、额度转占用和原操作终态；MUST NOT 在该事务推进 head。

#### Scenario: 事务回滚但对象已暂存
- **WHEN** 元数据事务回滚而私有对象条件创建已发生
- **THEN** 对象保持不可见暂存，不据对象存在、ETag 或供应商 `200` 报告提交成功，原操作不置 `SUCCEEDED`

#### Scenario: 提交应答丢失
- **WHEN** `COMMIT` 原操作 `202` 应答丢失或最终提交回执丢失
- **THEN** 按原 `commit_key`／原 `operation_id`／原坐标主库只读查证，不换键重建、不修补错误摘要、不重跑执行

### Requirement: ACT-03 锁外核验与锁内复核

资格与证据 SHALL 在事务外读取并逐项比对原绑定、策略修订、`checked_at`／`expires_at` 与阶段；锁内只复核本地事实、主库时钟、双方证据及本地围栏，不延长查证授权总截止；权限或依赖不可用时失败关闭。

#### Scenario: 锁等待导致资格过期
- **WHEN** 锁外取证后因排队或等锁超过在线资格有效期
- **THEN** 重新取证并在锁内复核时效，不以排队时间续长证据期限

#### Scenario: 一项校验失败
- **WHEN** 全段 `VERIFIED`、顺序、整文件 SHA-256、扫描、确切对象版本或可读性任一不通过
- **THEN** 不部分提交正式批次，保持原操作意图或 `RECOVERY_REQUIRED`，不生成 `commitment`

### Requirement: ACT-04 完整性证据三层

服务 SHALL 分离原提交事实（不可变 `commitment`、原绑定、Ref、摘要、原回执）、本次完整性证据（锁外读确切对象版本、认证解密、逐段与整文件原字节摘要，记录 `checked_at`／`expires_at`）与当前查证／读取授权（每次查证均核验）；每次查证都不读正文给调用方、不以旧校验缓存、ETag、当前 head 或调用者摘要替代核验。

#### Scenario: 内容已销毁但审计查证
- **WHEN** 版本内容按获准保留规则已销毁，独立查证身份请求原事实
- **THEN** 仍按审计权限返回不可变墓碑与原证明事实，不返回正文、不伪造新的完整性证据

#### Scenario: 证明被当作访问凭证
- **WHEN** 调用方持 `proof_ref` 或 `ACCEPTANCE` 证据请求读取正文或恢复写入
- **THEN** 拒绝并说明证明不是访问凭证或恢复许可，读取另经当前主体与来源权限核验

### Requirement: ACT-05 跨纪元接管与执行围栏

`execution_fence` SHALL 按不含 `execution_epoch` 的原坐标唯一，保证同一任务尝试与执行 ID 在跨纪元恢复期间只有一个可接纳正式批次；原证明中的 epoch 永不改写，当前纪元的新租约不授予旧纪元写权，恢复决定只授权指定原坐标。

#### Scenario: 旧纪元未安全关闭时并发准入
- **WHEN** 旧纪元未关闭或恢复决定未授权指定原坐标，却有请求试图以新 epoch 产生第二份可接纳正式批次
- **THEN** 由围栏作用域唯一键与批次组合外键拒绝，不按时间排序 last-writer-wins、不改写原证明中的 epoch

#### Scenario: 确定未提交后的补提交
- **WHEN** 查证确定未提交、旧写闸门已关闭且无在途写，并已获任务中心独立批准
- **THEN** 成果域先持久关闭原批次并保留防重记录，才允许以当前纪元提交已保存且摘要一致的原产物

### Requirement: ACT-06 原键查证与恢复边界

应答丢失、进程重启、对象写不明、接纳决定回执丢失 SHALL 只按原 `submission_key`／`commit_key`／`operation_id`／`proof_ref`／原私有对象键查证；可信终局不明时保留原意图、占额与 hold 待权威对账，不以普通 `404`、超时、对象列表缺项或本地授权过期推断未写或已排空。

#### Scenario: 未知或证明错配
- **WHEN** 查证结果为未知、证明错配、内容损坏或授权不可确认
- **THEN** 保留原键与 hold，不宣布成功、不创建替代成果、不重发模型／MCP／工具动作

#### Scenario: 恢复后复用原事实
- **WHEN** 已提交完整且获准的恢复按原坐标查回原 `proof_ref` 与确切 Ref 集
- **THEN** 复用原 Ref 且新纪元只推进执行状态，重复或迟到决定不覆盖取消或新尝试

### Requirement: ACT-07 取消、撤权与既成事实

`COMMITTED` 只表示确切文件版本及证明已在成果域提交，不是员工可见、任务成功或已取消状态；在新写闸门之后发生的取消 MUST NOT 改写既成 `COMMITTED` 事实、原证明或版本，读取端仍按当前业务状态与源权限在线拦截。

#### Scenario: 取消与最终提交竞态
- **WHEN** 已登记写意图且最后在线查证之后发生取消，私有 `COMMITTED` 事实形成
- **THEN** 拒绝后续新段与封存准入、不声称可原子撤销已物理写入，且不把该成果发布或列为员工可读

#### Scenario: 以时间选版本代替治理决定
- **WHEN** 逻辑成果尚无获准 head，或有人提议按提交时间把最新版本设为 head
- **THEN** head 保持为空且不挑选版本，只经独立 head 决定 CAS 推进

### Requirement: ACT-08 接纳保护与清理互斥候选

成果服务的 3 个 A0 私有候选（`closeArtifactOriginalWrite`、`acquireArtifactAcceptanceHold`、`getArtifactAcceptanceHold`）与 W1 关闭查证分支 SHALL 只在显式开启的候选分支中存在，默认关闭且不并入 14 项正式目录；A14 决定查询属任务中心权威，不由本服务实现或注册。候选实现须以原 `acceptance_id` 为唯一幂等锚点，与清理关闸用同一围栏串行裁决，释放只接受经 A14 查得的权威持久 `ACCEPTED` 或 `CLOSED_WITHOUT_ACCEPTANCE`。

#### Scenario: 未开启候选却请求保护
- **WHEN** 默认配置下请求 `PUT /internal/v1/artifact-acceptance-holds/{acceptance_id}` 或止写候选路径
- **THEN** 返回 `404001`，不注册、不启用，也不改写原提交证明

#### Scenario: 以 TTL 或根任务状态释放保护
- **WHEN** 显式开启候选隔离验证时以票据 TTL、超时、根任务 `FAILED`／`CANCELLED` 或 Engine `SUCCEEDED` 请求释放
- **THEN** 不释放；仅查同一 `acceptance_id` 的权威持久决定事实，且 `PENDING`／`UNKNOWN`／错误／到期都不释放
