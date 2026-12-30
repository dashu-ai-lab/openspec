# artifact-content-access Specification

## Purpose

规定受管 HTTPS 内容入口的逐次验权、全文／HEAD／单 Range 响应与传输内撤权复查，使持有票据 URL 不等于获得授权，且已交付字节之外的后续发送可被及时阻断。

## Requirements

### Requirement: ACA-01 内容入口逐次验权

`readArtifactContent` 与 `headArtifactContent` SHALL 在每次请求（含 HEAD 与单一 Range）先认证并在线检查票据、原版本摘要、当前主体与来源权限、可信设备证明和绝对截止，再读取确切版本；票据 URL 本身不是可单独转让的凭据，缺平台会话或受控短期内容读取凭据即拒绝。

#### Scenario: HEAD 无正文请求
- **WHEN** 调用方以 `HEAD /api/v1/artifact-access/{ticket_id}/content` 请求元数据
- **THEN** 与 GET 执行同一套票据、版本、权限、来源和设备核验，不因无正文跳过验权，返回无正文的已知 `200` 元数据

#### Scenario: 票据有效但当前权限已撤
- **WHEN** 票据未过期但来源或对象当前权限已被撤销，或设备证明不匹配
- **THEN** 拒绝内容访问且不发正文，不以旧票据、已验证缓存或当前 head 替代逐次核验

### Requirement: ACA-02 全文、单 Range 与内容头

逐次验权通过后 SHALL 返回全文 `200`、正确单范围 `206` 加 `Content-Range` 与实际长度、强 ETag 绑定不可变版本、`Content-Length`、允许名单内安全媒体类型与受控附件名；首期 MUST 拒绝多段 Range 与越界范围，不容许改读当前 head 或其他版本。

#### Scenario: 合法单范围读取
- **WHEN** 请求携带正确的单一 `Range` 且票据绑定该确切版本
- **THEN** 返回 `206`、`Content-Range`、该片段实际长度与强 ETag，只从所需段读取必要字节

#### Scenario: 越界或多段范围
- **WHEN** `Range` 越界、含多段或试图借 Range 推断对象大小、目录或其他版本
- **THEN** 按已冻结的协议例外拒绝，不泄露对象大小或底层定位，不回退为全文

### Requirement: ACA-03 版本绑定与禁止路径

内容读取 SHALL 只按票据绑定的确切 `id/version_id/digest` 从成果私有对象或认证密文读取；MUST NOT 使用对象存储预签名直链、URI 重定向、目录遍历、路径推断、可访问 URL 入库或 BFF 代理／转存正文。

#### Scenario: 以 URL 或对象键直接取内容
- **WHEN** 调用方绕过票据入口，直接请求对象存储 URL、私有对象键或本地路径
- **THEN** 拒绝访问；成果服务不签发预签名直链、不返回对象定位、不在元数据中保存可访问 URL

#### Scenario: 票据动作与读取不符
- **WHEN** `READ` 动作票据被用于下载，或 `DOWNLOAD` 动作被用于另一版本
- **THEN** 拒绝，不以 `READ` 绕过下载权限、不追认另一动作或另一版本

### Requirement: ACA-04 传输内撤权复查

内容传输 SHALL 按批准复查预算（候选为每 ≤1 MiB 发送预算或 ≤2 秒，先触发者）复查许可与截止；来源权限不可用同样停发；服务只承诺边界内停发，不宣称零时延撤权，验收记录可测的最大检测间隔与已交付量。

#### Scenario: 流中来源被撤权
- **WHEN** 已开始发送字节，在两次复查之间当前来源权限被撤销
- **THEN** 在下一复查边界停止继续发送，不伪造成功；已交付字节不可追回且如实记录

#### Scenario: 复查预算未冻结
- **WHEN** 部署未配置经安全与压测冻结的复查预算
- **THEN** 不静默放宽为不限量发送，按失败关闭或已批准隔离候选配置执行并登记待签状态

### Requirement: ACA-05 协议例外与待联签边界

条件头比较顺序、HEAD 与 Range 交互、`304` 或其他条件状态、`416` 等 Range 协议例外，以及传输体超限映射 SHALL 按联合冻结结果执行；冻结前不凭目录条目推定具体报文或自编错误码，405 保持无正文 + `Allow` 的协议层例外。

#### Scenario: 条件请求尚无冻结线规
- **WHEN** 调用方发送 `If-Range`／`If-Match` 等条件请求或触发 `416` 场景
- **THEN** 按已登记协议例外与三字段信封口径处理并登记待联签差异，不新增六位错误码、不擅自改写 HTTP 状态

#### Scenario: 内容传输发生业务错误
- **WHEN** 验权前业务错误或验权后的流式错误分别发生
- **THEN** 验权前按三字段信封与六位码返回、流式错误按文件传输契约处理，不以纯文本或仅 `message` 的 JSON 冒充错误码

### Requirement: ACA-06 追踪、缓存与脱敏

内容入口 SHALL 回传可信 `X-Request-ID`、`Cache-Control: no-store` 与适用 Trace Context，日志只记录有界关联字段与固定错误码， MUST NOT 打印正文、访问 URL／票据、token、密钥、完整密文或供应商原始报文。

#### Scenario: 传输被撤权中断后的诊断
- **WHEN** 撤权停发或依赖故障导致传输中断并需要诊断
- **THEN** 结构化日志记录请求号、追踪号与登记错误码，不含票据 URL、正文或凭据，且不把追踪元数据当授权或幂等依据
