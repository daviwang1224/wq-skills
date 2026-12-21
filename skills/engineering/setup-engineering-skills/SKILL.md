---
name: setup-engineering-skills
description: 在当前代码仓库初始化工程技能所需的项目资料和工作项配置，并建立根目录 AGENTS.md 入口。首次在项目中使用工程技能，或需要重新生成本地配置时调用。
---

为当前代码仓库初始化工程技能配置。成员可选用此技能，配置保存在仓库根目录的 .engineering-skills/ 中，包含 project.md 和 issue-tracker.md。需求文档与工作项记录仍保存在各自约定的权威位置。

本地配置可删除后重新生成。只将本地配置目录加入当前克隆的 Git 忽略规则，保留其他项目规则，并在根目录 AGENTS.md 建立统一入口。

## 初始化流程

### 1. 查明仓库与资料位置

检查当前仓库及用户指定的项目资料，读取已有的 AGENTS.md、README.md、工程文档和 .engineering-skills/ 配置。沿用对话中已经确认的信息，不重复询问。

确认以下信息：

- 当前仓库用途。
- 技术文档根目录 docs-dir、需求编号与文档命名规范位置，以及业务方案、PRD、业务术语、ADR、SPEC 和接口契约相对该目录的位置。
- 项目统一使用 Jira 或 local 工作项，只选择一种。
- 所选工作项方式的项目参数、工作项层级、状态含义、文档关联方法及实际可用的操作方式。

目录和仓库链接由用户提供或确认。项目文档与代码共库时，docs-dir 可使用仓库内的相对路径，例如 docs/。信息不足以确定文档位置或工作项方式时，只询问尚未明确且会影响配置的内容。

### 2. 生成项目配置

根据已确认的信息生成 .engineering-skills/project.md，使用以下格式：

~~~markdown
# Project

- Repository purpose: <当前仓库用途>
- docs-dir: <技术文档根目录>
- Requirement naming standard: <需求编号与文档命名规范位置；没有时删除此行>
- Documentation repository: <仓库链接；没有时删除此行>

| Document | Path relative to docs-dir |
| --- | --- |
| Business plans | 01-需求/01-业务方案/ |
| PRD | 01-需求/02-需求规格/ |
| Business glossary | 01-需求/业务术语表.md |
| ADR | 02-设计/01-架构设计/架构决策.md |
| SPEC and API contracts | 03-开发/开发规格/<版本号>/<用户故事编号>/ |
~~~

按用户确认的实际目录修订表格。只写当前仓库和团队共享文档的定位信息，不复制正式文档。

### 3. 生成工作项配置

根据项目统一选定的唯一方式，将 [issue-tracker-jira.md](issue-tracker-jira.md) 或 [issue-tracker-local.md](issue-tracker-local.md) 中的模板填入项目参数，生成 .engineering-skills/issue-tracker.md。生成内容明确标记工作项后端为 Jira 或 local。模板中未确认的值标为“待确认”，不推测项目标识、目录、工作流或接入能力。

Jira 配置记录项目标识、Jira 版本参考资料、配置文件位置、工作项层级、字段映射、状态含义，以及当前实际可用的读取、创建、关联、更新和冲刺操作方式。记录本地凭据的现有适配方式或文件位置，不复制凭据内容。记录当前执行人的 Epic reporter username，使用 Jira Server 用户名，并在可连接 Jira 时核对其与当前用户的 name 一致。只记载已确认可用的集成与权限。没有程序化接入时，记录人工操作方法及其限制。

local 配置记录团队共享工作项目录、编号与文件约定、状态和负责人表示方式、依赖与文档关联方法，以及实际维护流程。沿用同一套工作项语义：PRD 对应 Epic，Epic 汇总用户故事；需要单独分工或跟踪时，在用户故事下创建子任务。

用户故事表达可独立验证的业务结果、交付范围、验收条件和依赖，关联对应 PRD 内容。PRD、Epic、用户故事、子任务、SPEC、接口契约及 MR 通过项目采用的链接或标识关联。按团队实际分工创建子任务，不把每个用户故事强制拆成子任务。

### 4. 写入本地配置、忽略规则和 Agent 入口

将两个配置文件写入当前仓库根目录下的 .engineering-skills/。该目录只存放可重新生成的定位与工作项配置。

将 .engineering-skills/ 加入当前克隆的 .git/info/exclude。若已被 Git 忽略则保留现状，不改写仓库 .gitignore。写入前读取已有配置和忽略规则，保留其他内容；已有配置包含未在本次确认的信息时，先纳入草案，不直接丢弃。

在当前仓库根目录 AGENTS.md 中创建或更新以下章节。已有 ## Engineering skills 章节时原位更新；保留其他章节。文件不存在时创建：

~~~markdown
## Engineering skills

- 涉及 PRD、设计或 SPEC 时，读取 .engineering-skills/project.md 定位共享技术文档。
- 涉及工作项的读取、创建、关联和更新时，读取 .engineering-skills/issue-tracker.md。
~~~

入口只使用相对路径。成员本机的目录、访问方式等差异记录在 project.md 或 issue-tracker.md，不写进共享入口。

### 5. 核验初始化结果

- 确认 project.md 中的 docs-dir、文档相对路径与用户确认的信息一致。
- 确认 project.md 指向已确认的需求编号与文档命名规范。
- 确认 issue-tracker.md 只使用已选择的 Jira 或 local 模板，且工作项后端、层级、状态与操作方式准确。
- Jira 模式下核对 issue-tracker.md 记录的 Jira 配置文件和凭据来源位置，并确认配置文件可访问。只检查凭据来源配置，不显示或复制凭据值。
- Jira 模式下确认 Epic reporter username 已在本地配置中记录；可连接时核对其与当前 Jira 用户 name 一致。无法核对时明确标为待确认。
- 确认根目录 AGENTS.md 只有一个有效的 ## Engineering skills 入口，其他章节均保留。
- 用 git check-ignore 确认 .engineering-skills/project.md 和 .engineering-skills/issue-tracker.md 被忽略。
- 检查本地可访问的目录与链接；无法验证的外部访问能力要在结果中明确说明。
