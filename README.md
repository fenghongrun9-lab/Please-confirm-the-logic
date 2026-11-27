# Please confirm the logic

先找工具，再干活。一个跨平台的 meta-skill：接到新需求先找现成的 skill、插件、MCP 服务器、模板或子代理，排前 3 个让用户挑，装好小范围试一次，再正式做。只用开源免费项目。

## 装到哪里

这个 skill 本身就是一份 `SKILL.md` 说明书，没有代码，复制过去就能用。

- **Muse**：把 `SKILL.md` 复制到 `~/workspace/custom-skills/please-confirm-the-logic/`
- **Claude Code**：把 `SKILL.md` 复制到 `~/.claude/skills/please-confirm-the-logic/SKILL.md`
- **Codex**：把 `SKILL.md` 复制到 Codex 的 skills 目录，或用 `npx skills add` 的方式装
- **Cursor / 其他**：把 `SKILL.md` 复制到对应工具的 skills 目录

## 怎么用

直接跟 AI 说一句话就行，比如：

> 帮我写一个 agent

AI 会先调这个 skill：拆需求、找工具、列前 3 个给你挑，装好试一次，再做。

## 注意

- 安装新工具前一定要你点头，skill 自己不会偷偷装。
- 找不到合适工具时，它会直接说找不到，不会编一个出来。
