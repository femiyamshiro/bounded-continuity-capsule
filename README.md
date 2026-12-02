# Bounded Continuity Capsule

有界连续性胶囊是一份面向任务接续的 Codex Skill，适合跨会话、跨智能体或跨设备交接。胶囊保留任务目标、授权边界、证据、截止点和最小安全下一步。

1. 阅读 [Skill 入口](SKILL.md) 和 [协议 v1.0.1](references/protocol.md)。
2. 按 [胶囊模板](templates/capsule-template.md) 记录必要上下文，并链接权威原件。
3. 有重要新情况时，用 [增量模板](templates/delta-template.md) 更新对应字段。
4. 由接手方用 [接续验收模板](templates/acceptance-template.md) 核对目标、授权、证据和当前状态。

本发布提供 Codex 版工作流和空白模板。持久记忆的保存由宿主自己的记忆策略和授权管理。
