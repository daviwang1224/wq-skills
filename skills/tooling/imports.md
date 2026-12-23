# 外部技能导入记录

每个导入技能一行，由 `skill-import` 登记、`skill-update` 维护。

| 技能 | 来源位置 | 本地位置 | 导入日期 | 已评审来源版本 |
|------|----------|----------|----------|----------------|
| grilling | `D:\5_github\agent-skills\mattpocock\skills\skills\productivity\grilling\SKILL.md` | `skills/general/grilling/` | 2026-12-12 | `26fa27ad68141638ee4bc87a99b37dbca79a13da` |
| domain-modeling | `D:\5_github\agent-skills\mattpocock\skills\skills\engineering\domain-modeling\SKILL.md` | `skills/engineering/domain-modeling/` | 2026-12-13 | `26fa27ad68141638ee4bc87a99b37dbca79a13da` |
| writing-for-agents | `D:\5_github\agent-skills\mattpocock\skills\skills\productivity\writing-for-agents\SKILL.md` | `skills/tooling/writing-for-agents/` | 2026-12-13 | `26fa27ad68141638ee4bc87a99b37dbca79a13da` |
| handoff | `D:\5_github\agent-skills\mattpocock\skills\skills\productivity\handoff\SKILL.md` | `skills/general/handoff/` | 2026-12-14 | `26fa27ad68141638ee4bc87a99b37dbca79a13da` |

## 填写规则

- **技能**：`SKILL.md` 中的 `name`。
- **来源位置**：GitHub 技能地址或本地路径。
- **本地位置**：相对仓库根目录的技能路径。
- **导入日期**：首次导入日期，格式为 `YYYY-MM-DD`，后续保留。
- **已评审来源版本**：实际导入的 Git commit 或可回溯版本；无法确定写“未知”，不以 HEAD 冒充含未提交修改的工作区版本。

检查更新不改版本；全部变化已决定采纳或跳过，且修改验证完成后才更新版本。历史来源与日期不明时写“未知”。

[返回工具与维护](../../README.md#工具与维护)
