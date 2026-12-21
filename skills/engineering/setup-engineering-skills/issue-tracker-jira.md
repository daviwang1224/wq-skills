# Jira 工作项配置模板

将项目实际值填入本模板，作为当前仓库 `.engineering-skills/issue-tracker.md` 的内容。它是工作项操作的 Jira 适配配置，通用工作项拆分规则由 `to-issue` 提供。

## 后端与访问

- 工作项后端：Jira
- Jira 版本：8.8.1
- Jira 站点：<待确认>
- Jira 项目键：<待确认>
- Jira Server 参考资料：<项目提供的版本资料目录或文档位置>
- Jira 字段与接口配置文件：<本地配置文件路径，只记录路径>
- 凭据来源：<现有适配方式或本地文件路径，只记录来源，不复制账号、密码或令牌>
- 工作项链接格式：<待确认>
- Epic reporter username：<当前执行人的 Jira Server username>
- 读取方式：<已确认的 Jira 集成或本地 REST 访问方式>
- 创建与关联方式：<已确认的创建工作项和建立事项链接方式>
- 更新方式：<实际可用的方式及权限；不支持时注明>
- 冲刺操作：<实际操作方式；不使用时注明>

通过本地 REST 使用凭据时，技能只在当前进程中使用凭据。Epic reporter username 是成员本地配置，必须与 Jira `GET /rest/api/2/myself` 返回的 `name` 一致。不得用显示名称或其他账号代替。

展示写入方案时，单独列出完整 Epic reporter username，并将其纳入本次用户确认。

## 工作项类型与字段映射

以下是当前 KMMOM3 项目已核实的映射。若其他项目使用本模板，按项目配置替换。运行时创建元数据与映射冲突时，以核验结果为准并暂停写入。

| 工作项 | Jira 字段 | 当前映射与填写约定 |
| --- | --- | --- |
| Epic | `project` | 项目键 `KMMOM3` |
| Epic | `issuetype` | Epic，类型 ID `10000` |
| Epic | `summary` | 需求标题 |
| Epic | `customfield_10104` | 史诗名称，与概要一致 |
| Epic | `reporter` | 本地配置的 Epic reporter username |
| Epic | `customfield_10202` | PRD 文件名前缀中的需求编号 |
| Epic | `description` | 业务问题、解决思路摘要、PRD 版本及可选分享链接 |
| 用户故事 | `project` | 项目键 `KMMOM3` |
| 用户故事 | `issuetype` | 用户故事，类型 ID `10001` |
| 用户故事 | `summary` | 业务行为概要 |
| 用户故事 | `customfield_10102` | Epic Link |
| 用户故事 | `customfield_10202` | PRD 文件名前缀中的需求编号 |
| 用户故事 | `description` | 业务结果、交付范围、PRD 章节、验收条件及依赖 |
| 用户故事 | `customfield_10106` | Story Point 估算，按方案中用户确认的值填写 |

Epic 与用户故事必填字段、可写字段、字段类型及用户值每次都以 Jira 创建元数据核验。优先级、版本、模块、assignee、责任人 `customfield_10257` 和 Sprint 不自动填写，除非用户在本次方案中明确指定。assignee 与责任人是不同字段。

## Jira 内容与依赖格式

- Jira Server 8.8.1 的 issue description 使用字符串和 Jira Wiki Markup。
- PRD 分享链接可选。需求编号从 PRD 文件名前缀读取，不要求写在 PRD 正文中。
- 为每条新用户故事提出 Story Point 建议，并展示参照、理由和信心。用户确认方案后才写入。当前已核实的项目样例使用整数，未确认项目采用的点数刻度。
- 估算时优先读取同项目已完成且有估点的用户故事，只使用概要、描述、验收条件和 Story Point 作比较。
- 明确依赖使用 Jira 事项链接，不用描述文本代替。当前实例使用“关联的问题”，以前置事项作为 `outwardIssue`、依赖事项作为 `inwardIssue`，并在描述中保留可读的方向和原因。

## 操作约定

- 查找当前用户：`GET /rest/api/2/myself`。
- 读取创建元数据：`GET /rest/api/2/issue/createmeta`。
- 搜索工作项：`GET /rest/api/2/search`，读取完整分页结果。预检只读。
- 读取单个工作项：`GET /rest/api/2/issue/{key}`。
- 读取事项链接类型：`GET /rest/api/2/issueLinkType`。
- 创建工作项：`POST /rest/api/2/issue`。
- 创建事项链接：`POST /rest/api/2/issueLink`。
- 仅调用上述配置中已确认可用的操作。字段对象和用户标识遵循 Jira Server 8.8.1，不使用 Jira Cloud 的 `accountId` 或 ADF 格式。
- 用户明确确认完整写入方案前，只进行只读查询。确认后重新核对事项和创建元数据，再创建已确认的新 Epic、用户故事和依赖链接。不得自动修改、删除或流转已有工作项。
- 写入失败或超时时停止后续操作，通过只读核对已成功项后再恢复，不自动删除或回滚已创建工作项。

## 工作项关联

- 一份 PRD 对应一个 Epic。Epic 关联需求编号、摘要、PRD 版本和可用分享链接。
- 一个 Epic 汇总该需求的用户故事。用户故事表达可独立验证的业务结果、交付范围、验收条件和依赖。
- 按分工需要在用户故事下创建子任务，不强制拆分。
- 接口契约、各端 SPEC 和 MR 通过项目配置的稳定链接或标识关联。
- 状态、负责人、Sprint 与其他工作流规则：<填写已确认的项目约定>
