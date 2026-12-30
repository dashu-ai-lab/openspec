## 1. 目录与字段核验

- [x] 1.1 按 RA-01 逐项对照成果技术方案 V1.0 §§3–7、9–10、成果 API 正式分册 §接口目录的 14 项方法/路径、[A0 台账](../2026-12-28-implement-unified-artifact-service/api.md)、[A0 机器稿](../2026-12-28-implement-unified-artifact-service/artifact-service.openapi.draft.yaml)的 17 个 `operationId`、[W1 单根 JSON 候选](../2026-12-27-workflow-engine-api/openapi.artifact-workflow-w1-review.yaml)、[P0_BG 小文本候选](<../../../../03-接口与协议/02-服务 API 分册/openapi.worker-background-artifact-v1-review.yaml>)与控制面 V1.0.10 的 19–21 公开投影；按 `(method, path)` 和 `operationId` 去重并登记调用者、受众、动作、契约状态和字段唯一正文。另行确认 3 个私有候选、A14、Engine 只读证据端、公共诊断及 `/api/v1/artifact-access` 内容源的独立归属，不提前纳入正式目录。
- [x] 1.2 对范围内 Header、Path、Query、Body、响应对象和错误逐字段走查，记录命名、类型/边界、权威、消费方、条件必填、可空、缺省、重复与缺项、兼容影响及正反例；核对 `manifest_digest` 与 `dependency_manifest_digest`、`content_digest` 与 `result_write_digest`、W1 单 UUID 与 A14 通用 `version_ids` 的覆盖差异，以及 `next_cursor`、`next_cursor=null`、UTC RFC 3339 与 RFC 9530 `Content-Digest` 的适用条件，分开登记方案问题和协议问题。

## 2. 收敛协议与交接

- [x] 2.1 按 RA-02 核验三来源判档与四阶段写入：先按可信 mTLS、专用 Bearer 和原绑定选档，WORKFLOW 核 Engine 原意图与任务中心 A10、BACKGROUND 核实时资格与 `CONFIRMED gateway_fact`、LOCAL 核实际设备与受管原生执行证据；锁定逐 slot 清单、固定段、长度/摘要与实际字节，覆盖原 `submission_key`/`commit_key`、65,536 字节上限、同键异参 `409002`、非法派生键 `409001`、跨阶段证据复用和跨纪元补提交。关联 `P0-10-06/09`、`P1-10-07/08/09`、`P1-08-01` 与 W1 `2.1e/2.3`。
- [x] 2.2 按 RA-02、RA-03 核验段状态和原事实查证：W1/BG 分别解释 `PENDING/INTENT/VERIFIED/UNKNOWN`，只有 `VERIFIED` 证明实际字节；BG 只有权威 `PENDING` 加锁复验且资格有效时才续写原段。核验 05 `commitArtifactSubmission` 的 `202` 与 06 原操作回执、07 `FACT` 展开坐标与 `ACCEPTANCE` 精确证明、无批次关闭 FACT 三项为 `null` 的分支，以及止写 `202` 只受理、仅权威 `DRAINED` 证明排空。关联 `P1-10-18/35/39/46–48`。
- [x] 2.3 按 RA-03 核验 A14 活动通用档与 W1 WORKFLOW 隔离档、保护三项交换和原决定释放：单一 UUID 等于原证明且与原保护一致，`PENDING`/`accept_before`/`checked_at` 不外推；同 `acceptance_id` 的 PUT/GET 幂等、A14 原持久 `ACCEPTED`（匹配 `hold_ref`）或 `CLOSED_WITHOUT_ACCEPTANCE`（迟到保护按原绑定）才释放，止写 `202` 专用例外不加 `operation_id/status/Location`。覆盖错档、错 `proof_ref`、错纪元、关闭先行、回执丢失、默认重取拒绝及权限/主库故障不折叠为 `UNKNOWN`。
- [x] 2.4 按 RA-04、RA-05 核验逐 slot 来源闭包、撤权、逻辑头与 08–14 读侧：`FOLLOW_SOURCE` 逐来源在线复核、`INDEPENDENT` 需全部权威批准、文档版本摘要不代替正文摘要、知识 A0 交接候选默认禁用；08 只返回任务实际接纳确切版本，09/10 分离，11 原决定 CAS 冲突回执与判决同事务，12 票据绑定主体/设备/动作/确切 Ref 与原绝对截止，13–14 逐次核权、Range 先核权后回内容、BFF 不传正文。关联 `P0-08-01～05`、`P1-08-01～03`、`REL-11/12/21` 与知识 `P0-14-*`/`P1-14-*`。
- [x] 2.5 按 RA-06 核对容量、错误线规与门禁：65,536 字节为唯一已确认取舍，1 MiB/8 MiB、1–100 项、100 MiB/512 MiB、票据 TTL、流中撤权预算、读证时窗和保留均为候选；错误码按统一错误码 V1.2 与接口规范 V1.3 的责任域区分，HTTP 文件协议例外与容量冲突顺序待联签；F01–F07 与 [阶段边界与门禁移交](../2026-12-28-implement-unified-artifact-service/design.md#阶段边界与门禁移交)、25 项权限动作及 3 个默认关闭候选保持原状，不因静态核验解除或启用。

## 3. 对齐评审契约与时序

- [x] 3.1 用可确认的裁决更新成果正式分册、[A0 台账](../2026-12-28-implement-unified-artifact-service/api.md)与机器稿的静态对照记录；校验目录、引用、Schema、正反报文与既有 34 组结构样本（15 正、19 反）的对应关系。候选区分已确认与待联签，记录责任方、证据和阻断行为；不更改公开 `/api/v2` 121 项、Engine 九路由、任务中心 A14 活动档或 14 项正式目录，不把 3 个私有候选或公共诊断写入正式机器稿。
- [x] 3.2 按 RA-07 核对成果主方案 §4.3/§4.2/§5.2.1/§6.2/§6.1.1/§6.3、总体图 2B、控制面专项 SEQ-01/07/10、Engine §4.5.3/§4.5.3.1、Harness Worker、任务中心、企业知识 §4.3、计量与桌面方案中的直接交接图；同步方法/路径、进程内端口、当前授权、精确版本证据、拒绝与恢复分支，仅在必要时补最小时序。区分 `/api/v2` 公开、`/internal/v1` 私有、`/api/v1/artifact-access` 受管内容源与权威动作，校验 Mermaid 并记录图到 RA-01–RA-07 与验收 Case 的映射；正确或无关的图不重画，未冻结调用标为候选。

## 4. 验证与移交

- [x] 4.1 静态核对正式方案、API 分册、A0 台账/机器稿、报文和时序的一致性，按[校验与工具边界](design.md#校验与工具边界)执行 `openspec validate result-api --strict` 与 `openspec status --change result-api`，汇总 R1–R8 待决项、RA-G1–G5 门禁、责任方及影响；对照接口评审状态清单与归档索引，确认未变更业务代码、部署、数据库或公开线规，也未按本轮结论把私有候选标为通过。
- [x] 4.2 写明后续真实联验的可复验步骤：自动注册隔离主体、两员工与设备、已批准资源和非敏感文件，补齐三分支绑定、权限登记、对象/PG、接纳、计量和受管内容源前置；实际调用四阶段写入、接纳保护与员工读回，注入丢回执、错版/错档、单项来源撤权、流中撤权、权威故障和备份恢复，断言原键、物理次数、精确 Ref、权限、排空和计量事实；按同条件复测并安全清理。设计阶段只记录计划，不执行或标记 `REL-05/06/11/12/21`、`P0-08-*`、`P1-08-*`、`P1-10-*` 等真实联验通过。
