---
name: setup-engineering-skills
description: 为当前仓库初始化工程技能配置。首次使用工程技能，或需要调整文档位置、工作项管理方式时使用。
---

# 初始化工程技能配置

为当前仓库配置工程文档的位置和工作项的访问方式，引导 Agent 按需查阅其他仓库和系统中的资料。

## 流程

### 1. 确认资料位置

在用户指定的文档仓库中查找业务术语、架构决策、业务方案、需求规格和开发规格。用户明确文档与代码共库时，使用当前仓库。缺少仓库地址或本地路径、找不到所需资料时，请用户补充。

确认项目使用 Jira 还是 local 管理工作项。

### 2. 评审并写入文档索引

按以下格式展示文档索引草稿，并说明选定的工作项系统。切换系统时，一并说明将被替换的配置。用户确认后再将索引写入当前仓库的 `.engineering-skills/context.md`。

复用已确认的文档位置，按文档仓库根目录换算路径。只列项目采用的字段。单领域填写术语表路径，多领域填写索引路径和术语表目录。

~~~markdown
# Engineering Context

## 文档仓库

- docs-repo: <文档仓库链接>
- docs-repo-local-path: <文档仓库根目录的本地绝对路径>

业务术语、架构决策和文档交付物的路径均相对于 `docs-repo-local-path`。

## 业务术语

- glossary-path: <业务术语表路径>
- glossary-map-path: <业务术语索引路径>
- glossary-folder: <各领域业务术语表目录>

## 架构决策

- adr-path: <架构决策记录文件或目录>

## 文档交付物

- solution-folder: <业务方案目录>
- prd-folder: <需求规格目录>
- spec-folder: <开发规格根目录，不含版本号和用户故事编号>
~~~

### 3. 生成工作项配置

根据用户选择，用 [Jira](issue-tracker-jira.md) 或 [local](issue-tracker-local.md) 模板生成 `.engineering-skills/issue-tracker.md`。沿用同一系统已有的项目设置，填入已知信息，缺项在实际使用时按需补充。

### 4. 建立 Agent 入口

在当前仓库根目录的 `AGENTS.md` 中创建或原位更新以下章节，保留其他内容。

~~~markdown
## Engineering skills

- 查找业务术语、架构决策、业务方案、需求规格或开发规格时，读取 `.engineering-skills/context.md` 获取文档位置。
- 查询、创建、关联或更新工作项时，读取 `.engineering-skills/issue-tracker.md` 获取操作约定。
~~~

若 Git 尚未忽略 `.engineering-skills/`，将其加入当前克隆的 `.git/info/exclude`。核对两个入口、文档路径和工作项系统，用 `git check-ignore` 验证两个配置文件均已忽略。
