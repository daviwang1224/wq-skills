# Matt Pocock 的软件工程思想演进

2026 年 1 月，Matt Pocock 在一篇文章里给出了几行可以放进 Ralph 循环的提示词，让 Agent 先做出一条能从头跑到尾的功能。到了 4 月，他介绍的 `to-tickets` 已经把同一个要求写进了任务拆分。什么时候能发现方向错了，开始取决于任务怎么切。[曳光弹开发](https://www.aihero.dev/tracer-bullets) · [to-tickets](https://www.aihero.dev/skills-to-tickets)

沿着他的文章和技能读下去，还能看到类似的变化。开发者过去靠经验做出的判断，哪些可以交给 Agent 反复执行，哪些需要人在场？下文按文章的发表时间梳理这条线索，技能实现以[本仓库引入时的版本](https://github.com/mattpocock/skills/blob/26fa27ad68141638ee4bc87a99b37dbca79a13da/README.md)为准。

## 思想来源与同行交流

```mermaid
graph TD
    subgraph 经典软件工程思想
        A[Kent Beck]
        B[John Ousterhout]
        C[Eric Evans]
        D[David Thomas / Andrew Hunt]
        K[Martin Fowler]
    end

    subgraph 当代工程实践
        E[Geoffrey Huntley]
        F[Dex Horthy]
        G[Kyle]
        H[Armin Ronacher]
        I[Mario Zechner]
    end

    subgraph AI 工程技能
        J[Matt Pocock]
    end

    A -->|持续设计与测试驱动开发| J
    B -->|深模块与设计两次| J
    C -->|统一语言与领域建模| J
    D -->|曳光弹开发| J
    K -->|限界上下文的阐释| J
    E -->|Ralph Loop| J
    F -->|show-me| J
    G -->|指令预算| J
    H <-->|公开讨论| I
    H <-->|访谈与交流| J
    I <-->|访谈与交流| J
```

单向箭头指向采用这些方法的 Matt，双向箭头表示公开交流。Mario 曾撰文回应 Armin 对模型接口的看法，也在介绍 Pi 时引用过 Armin 的开发经验。[Mario 的回应](https://mariozechner.at/posts/2025-11-22-armin-is-wrong/) · [Pi 的设计记录](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/)

## 2026 年 1 月 · Agent 独立工作时，谁来发现错误？

Geoffrey Huntley 的 Ralph Loop 让编程 Agent 反复领取任务、执行、再开始下一轮。Matt 在 1 月 8 日发布的教程里建议，先和 Agent 一起跑几轮，观察它在哪里走偏，再决定能否放手。人离开以后，进度记录要告诉下一轮做过什么，类型检查和测试则要让它知道刚才有没有改坏东西。[Geoffrey 的复盘](https://ghuntley.com/loop/) · [Matt 的 Ralph 教程](https://www.aihero.dev/tips-for-ai-coding-with-ralph-wiggum)

如果 Agent 把数据库、接口和页面各写了一大堆，最后才第一次试着把它们连起来，反馈依然来得太迟。1 月 22 日，Matt 从 David Thomas 和 Andrew Hunt 的《程序员修炼之道》里找到了办法，先打出一颗能穿过各层的“曳光弹”。他把这个方法写成了一段可以直接放进 Ralph 循环的指令。[Tracer Bullets](https://www.aihero.dev/tracer-bullets) · [关于反馈速度的引用](https://github.com/mattpocock/skills/blob/26fa27ad68141638ee4bc87a99b37dbca79a13da/README.md#L171)

## 2026 年 4 月 · 怎样切出一个可以独立验收的任务？

在 4 月发表的 `to-tickets` 指南里，曳光弹成为拆分任务的依据。每张任务单都要能独立演示或验证，还得让一个全新的上下文窗口装得下。[任务拆分指南](https://www.aihero.dev/skills-to-tickets)

以订单取消为例。第一张任务单可以只支持一位用户取消自己的未支付订单，刷新后仍能看到“已取消”。这一步就能暴露页面、权限、数据写入之间的误解。已支付订单的退款规则可以留到下一张任务单。

Matt 也给这个方法划了边界。如果要替换所有模块都依赖的一个接口，一次改名就会让大量调用失效。他建议先让新旧接口共存，分批迁移调用者，最后移除旧接口。两种拆法都让团队有机会逐步验证改动。[大范围重构的例外](https://www.aihero.dev/skills-to-tickets)

如果连“什么时候允许取消”都没有定，Matt 会先用 `grill-me` 追问。但“用户看完这个弹窗会不会误解”就值得先做个原型。**有的问题靠讨论就能决定，有的问题要等人看到结果才能回答。** [grill-me](https://www.aihero.dev/skills-grill-me)

## 2026 年 7 月 · 代码写得越快，如何让系统仍然容易改？

**让人和 Agent 说同一种业务语言。** Matt 用自己维护的课程管理软件举例。同一个操作，过去每次都得解释一遍课程、章节和文件之间的关系，给它一个共同认可的名字以后，后续对话就能直接使用。Eric Evans 的统一语言在 `domain-modeling` 中变成了项目术语表。遇到同一个词在不同业务中含义不同，技能还引用了 Martin Fowler 对限界上下文的解释。[Matt 的例子](https://github.com/mattpocock/skills/blob/26fa27ad68141638ee4bc87a99b37dbca79a13da/README.md#L134) · [domain-modeling](https://www.aihero.dev/skills-domain-modeling) · [Fowler 的引用位置](https://github.com/mattpocock/skills/blob/26fa27ad68141638ee4bc87a99b37dbca79a13da/skills/engineering/domain-modeling/SKILL.md#L12)

**把设计选择摆在一起比较。** John Ousterhout 建议把同一个问题设计两次。Matt 在 `codebase-design` 中安排至少三个 Agent 独立提出差异足够大的接口，再比较各自替调用者隐藏了多少复杂性、未来的改动会集中在哪里。一个很实用的检验是，假如删掉这个模块，它承担的复杂性会消失，还是会散落到每个调用者手里？[Design It Twice](https://github.com/mattpocock/skills/blob/26fa27ad68141638ee4bc87a99b37dbca79a13da/skills/engineering/codebase-design/DESIGN-IT-TWICE.md) · [codebase-design](https://www.aihero.dev/skills-codebase-design)

**给设计留出持续改进的机会。** Matt 在技能库中引用 Kent Beck 每天投入系统设计的建议。读他的 `tdd` 技能，可以看到具体的节奏。先通过公开接口写一个会失败的测试，再做最小实现，测试通过后整理设计。只要外部行为符合约定，内部就有调整的余地。[持续设计](https://github.com/mattpocock/skills/blob/26fa27ad68141638ee4bc87a99b37dbca79a13da/README.md#L185) · [tdd](https://github.com/mattpocock/skills/blob/26fa27ad68141638ee4bc87a99b37dbca79a13da/skills/engineering/tdd/SKILL.md)

## 2026 年 11 月 · 代码能跑以后，人还需要理解多少？

11 月 24 日，Matt 发布了与 Armin Ronacher、Mario Zechner 的访谈。Armin 认为，编写代码的成本下降，团队就有机会把节省下来的精力投入软件质量。Mario 仍会亲自阅读影响 Pi 核心的改动。他想保留对代码库的理解，给下一次设计决策留好基础。至于 HTML 导出，他更关心结果是否正确。[三人访谈](https://www.aihero.dev/armin-ronacher-and-mario-zechner-on-coding-with-agents~fn8vd)

把 Mario 的取舍带回评审现场。看一段运行演示，也许就能确认导出功能交付了。若改动影响所有插件依赖的接口，维护者还得知道下次扩展它会牵动哪些代码。

## 写给 Agent 的说明，写给人的说明

- **给 Agent 减少常驻指令。** 他在 1 月的 AGENTS.md 指南里引用 Kyle 对指令预算的讨论。`writing-for-agents` 进一步考虑人的记忆负担。拆出去的文档越多，越需要让读者在做决定时知道该查哪一份。`grill-with-docs` 则把澄清后的术语和重要设计决策分别写进术语表和决策记录。[Kyle 原文](https://www.humanlayer.dev/blog/writing-a-good-claude-md) · [AGENTS.md 指南](https://www.aihero.dev/a-complete-guide-to-agents-md) · [writing-for-agents](https://www.aihero.dev/skills-writing-for-agents) · [grill-with-docs](https://www.aihero.dev/skills-grill-with-docs)
- **给评审者补上理解改动的线索。** Dex Horthy 的 `show-me` 用伪代码、调用树和前后对照解释代码。Matt 把这套表达方法放进 `pr` 技能的变更摘要。读者可以先看调用关系变在哪里，再决定哪些实现值得细读。[pr 技能的致谢](https://github.com/mattpocock/skills/blob/26fa27ad68141638ee4bc87a99b37dbca79a13da/skills/engineering/pr/CREDITS.md)

## 本仓库的取舍

本仓库引入了 Matt 的 `grilling`、`domain-modeling` 和 `writing-for-agents`。对 `to-tickets` 的两条要求则做了拆分。用户故事负责保证业务结果能独立演示或验证，开发规格负责控制一次 Agent 会话需要完成的工作量。一个用户故事可以对应多份开发规格。[引入记录](../../../tooling/imports.md) · [任务拆分的取舍](../../../../README.md) · [按需加载资料的设计决策](../../../../docs/决策/ADR-003-通过上下文指引按需加载资料.md)

[返回人物志](人物志.md#agent-技能与工作流)
