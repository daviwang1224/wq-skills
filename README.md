# WQ Skills

**一个产品研发管理者的 AI 工作实践。**

我做产品，也带研发团队。这里收录了我在日常工作中使用的 AI Skills。

我一直在思考，AI 除了提高工作效率，还能在多大程度上帮助我理解问题、改善判断，以及改进自己的工作方式。

在这个过程中，我把一些反复使用的方法整理成了技能，也会学习和引入其他人的优秀实践，根据自己的工作需要进行调整。

目前，我主要关注通用能力和软件工程两个方向，同时也在探索 AI 在市场分析和团队管理中的应用。

这些技能会随着我的工作和认识不断更新。欢迎挑选适合你的部分，按照自己的需要使用和修改。

## 如何使用

每个技能都有独立的目录，`SKILL.md` 包含技能说明和使用方法。

选择需要的技能，按照所使用的 AI 助手的安装方式导入完整目录即可。部分技能依赖特定工具、数据源或个人配置，使用前请根据自己的工作环境调整。

<a name="技能索引"></a>

## 通用能力

我在不同工作场景中都会用到的一些思考方法和 AI 协作方式。

- [in-your-own-words](skills/general/in-your-own-words/SKILL.md) 复述目标和问题，确认双方理解一致。
- [steel-man](skills/general/steel-man/SKILL.md) 检验正反双方的论据，找出可能改变判断的关键因素。
- [grilling](skills/general/grilling/SKILL.md) 通过逐轮追问，检验想法和计划是否经得起推敲。
- [think2do](skills/general/think2do/SKILL.md) 澄清目标和约束，比较备选方案并给出建议。
- [init-wq-agents](skills/general/init-wq-agents/SKILL.md) 将我的默认协作规则写入 `AGENTS.md`，保留已有项目规则。
- [wq-workflow](skills/general/wq-workflow/SKILL.md) 记录工作进展和未决问题，支持跨会话交接。
- [wq-retro](skills/general/wq-retro/SKILL.md) 从一次协作中提炼可复用的判断和做法。

## 软件工程

目前整理了工程项目配置、需求分析、规格编写、编码测试和项目文档管理等实践。

我把这组技能设计成从需求到交付的几个可组合步骤。需求文档（PRD）说明业务问题和规则，用户故事用于跟踪交付，也关联代码分支和提交，开发规格（SPEC）指导相应代码仓库中的实现与验证。项目可以用 Jira 或约定的文件管理任务。前端、后端和全栈开发规格共用一个入口，按需选择模板。技能只约定必要的边界，具体方案结合项目资料确定。完整设计见[工程技能工作流设计](skills/engineering/engineering-design.md)。

- [setup-engineering-skills](skills/engineering/setup-engineering-skills/SKILL.md) 初始化本地工程配置、Jira 或 local 工作项模板，并在根目录 `AGENTS.md` 建立配置入口。
- [domain-modeling](skills/engineering/domain-modeling/SKILL.md) 结合业务场景和代码，维护术语表与架构决策记录（ADR）。
- [to-prd](skills/engineering/to-prd/SKILL.md) 根据业务方案和讨论结论编写或修订需求规格说明书（PRD），供评审、开发、任务拆解和验收。
- [to-issue](skills/engineering/to-issue/SKILL.md) 根据 PRD 拆分 Epic 和用户故事，按项目配置登记到 Jira 或 local 工作项。
- [to-spec](skills/engineering/to-spec/SKILL.md) 根据用户故事、PRD 和代码现状编写前端、后端或全栈 SPEC，并按需维护接口契约。
- [implement](skills/engineering/implement/SKILL.md) 按目标仓库关联的 SPEC 实施代码，在用户故事分支上完成测试、审查和提交。
- [init-product-docs](skills/engineering/init-product-docs/SKILL.md) 在独立的产品文档仓库中建立管理和技术文档目录。
- [init-project-docs](skills/engineering/init-project-docs/SKILL.md) 为项目建立标准版或精简版文档结构。

## 组织管理

主要用于日常工作记录、团队总结、绩效评价和文字表达。

- [wq-worklog](skills/management/wq-worklog/SKILL.md) 将手动记录或钉钉会议纪要整理成每日工作日志。
- [monthly-summary-assistant](skills/management/monthly-summary-assistant/SKILL.md) 结合飞书日志和工作知识库，撰写月度总结和下月计划。
- [wq-performance-eval](skills/management/wq-performance-eval/SKILL.md) 根据团队工作日志生成月度评价、成员评分和改进建议。
- [my-writing](skills/management/my-writing/SKILL.md) 把阅读笔记、个人观点和零散想法整理成中文文章。

## 工具与维护

日常工作和维护这个技能库时用到的一些辅助工具。

- [reading-marker](skills/tooling/reading-marker/SKILL.md) 标记长文中的关键内容，方便复述和摘录。
- [oss-scanner](skills/tooling/oss-scanner/SKILL.md) 检查 Maven、Gradle 和 npm 依赖的开源许可证风险。
- [writing-for-agents](skills/tooling/writing-for-agents/SKILL.md) 编写供 AI 使用的技能说明、协作指令和参考文档。
- [skill-import](skills/tooling/skill-import/SKILL.md) 从 GitHub 或本地引入技能，翻译英文内容并登记来源。
- [skill-update](skills/tooling/skill-update/SKILL.md) 对比上游版本与本地修改，提出更新建议并按授权修订。

## 来源与致谢

感谢 Matt Pocock 公开分享他的工程实践。这个仓库中的部分技能来自他的技能库。

[Matt Pocock's Skills](https://github.com/mattpocock/skills) · [外部技能来源记录](skills/tooling/imports.md)

## 许可证

MIT License
