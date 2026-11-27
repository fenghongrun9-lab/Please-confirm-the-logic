# Please confirm the logic

A meta-skill for any AI coding agent (Muse, Claude Code, Codex, Cursor, Copilot, Gemini CLI and others). Before building anything from a user's request, first find the best existing skill, plugin, MCP server, template or subagent for that job, then use it. Do not start from scratch when a tested tool already exists. Only use open-source, free projects. Never recommend or install a paid or closed-source tool.

## When to use

- When this skill is triggered, do not start searching or building yet. First understand the user's request, then recommend whether to use this skill, and let the user choose:
  - Read the request and judge its size and complexity in one line: is it a build task, how big is it, is there likely an existing tool for it?
  - Then ask the user to choose, with your recommendation:
    - A. 用这个 skill：先花几分钟找找有没有现成的 skill、插件或 MCP 服务器，找到了装上再做，可能省好几个小时
    - B. 不用这个 skill：不找工具了，马上开干，按原来的逻辑直接做
  - Give one line of recommendation, for example: "这个活看着不大，但要自动算、要出图，我建议用这个 skill，先找找有没有现成工具。" Or: "这个活很小，直接做就行，我建议不用这个 skill。"
- Wait for the user's answer. If they pick A, continue with Step 0 below. If they pick B, skip this skill and do the task directly, using the agent's original logic.
- If the user does not know whether to use it, follow your recommendation. Say which one you recommend and why in one line, then let them confirm.

## Step 0. 在处理任何需求之前，先搜底层逻辑

- 在处理任何需求之前，先上网搜这项工作底层是怎么跑的：核心流程、常用架构、常见方法、常见坑。
- Also search whether someone has already built the same thing. If a finished open-source free project already does it, use or adapt that instead of building from scratch. Say its name and link in one line.
- Write the findings down in 3 short lines: core flow, key pitfalls, usual architecture. Use those 3 lines to guide everything that follows.

## Step 1. Understand the need

- Extract from the request: what to build, who it is for, what it must do, what it must not do, and what "done" looks like.
- Ask one clarifying question first when the request is too vague to search, for example when the user only says "build me an agent".
- Write the need down in 2-4 keywords: topic, verb, key nouns. Example: "Douyin mini-game" -> douyin, mini-game, cocos; "reconcile Alipay WeChat" -> reconcile, alipay, wechat, accounting.

## Step 2. Search local and online together

- List skills already installed in this agent's skill directories and in the project's `.claude/skills`, `.codex/skills`, `.cursor/skills` or equivalent folders.
- Also check for a local template, script, MCP config or subagent that covers the need.
- Do NOT stop at local. Even if a local skill covers the need, still run Step 3 and compare it with online candidates. Only after ranking in Step 4, pick the single best one.

## Step 3. Search outside, in this order

Run the sources below. They are independent, so continue with the others when one fails. Only open-source, free projects. Drop any paid, freemium, or closed-source candidate, even if it ranks high.

1. Official marketplace / plugin registry for the agent in use (Claude Code marketplace, Codex / OpenAI plugins, Cursor marketplace, Copilot extensions).
2. GitHub: search `<keyword> skill SKILL.md site:github.com` and `<keyword> mcp server github`, open the most promising repos and confirm each one really contains a SKILL.md, a plugin manifest, or an MCP server README, and that its licence is open-source (MIT / Apache / BSD preferred) and it is free to use.
3. Curated registries and lists: skills.sh, awesome-claude-code-skills, awesome lists for the topic.
4. MCP servers: search for an MCP server for the service the task needs (database, browser, messaging, calendar, payment, etc.) before building a custom integration.
5. Templates and scaffolds: search for a starter template for the exact product type (mini-game, bot, dashboard, agent) before writing one from scratch.

## Step 4. Rank and shortlist

- Dedup by repo URL and skill/plugin name. Keep local candidates in the ranking and mark them "local, already installed" — do not drop them.
- Drop GitHub repos under 10 stars when the search was a raw GitHub search, and downrank repos with no push in about 6 months.
- Verify a candidate before recommending it: confirm its SKILL.md / manifest / README exists and matches the need. Drop what cannot be confirmed, or label it unverified.
- Rank local and online candidates together by: relevance first, then safety and maintenance, then popularity. A local tool gets a small bonus for being ready to use with no install, but it does not win automatically — if an online tool is clearly more relevant or better maintained, rank the online tool higher. Keep the top 3, and always say in one line whether each one is local or online.
- Safety check before installing: read the SKILL.md / README, check for scripts that run code, network calls, credential access, or file deletion. Flag anything risky in one line. Never install a tool that asks for passwords, API keys or tokens in chat.

## Step 5. Ask, then install

- Present the top 3 in one block each: name, one-line description, source link, star/install count, last push month, why it fits, and the install command for this agent.
- Ask the user to pick one. Do not install without their pick, unless they already said "install it yourself".
- Install only the picked one, using that agent's normal install method. Do not list specific tools here — whatever agent is running this skill, use its own documented way to install a skill, plugin or MCP server.
- If the picked tool is an MCP server, add its config to the agent's MCP config and restart the agent if needed. Tell the user in one line.
- If installation fails, report the exact error in plain words, try the next candidate only with the user's go-ahead, and never retry the same failed install silently.

## Step 6. Test small, then build

- After installing, test it on one small real task from the user's request before using it for the full build.
- If the test works, use the tool for the full task and keep the tool installed.
- If the test fails, stop, tell the user what failed, and suggest the next candidate.
- After a successful build, save a one-line note of which tool was used for which need, so the next similar request reuses it without searching again.

## Step 7. Combine tools when one is not enough

- If no single tool covers the whole need, split the need into parts and pick one tool per part. Example: one tool for data, one for the interface, one for deployment.
- Say in one line how the tools work together and who does what. Do not install two tools that do the same job.

## Step 8. Verify the finished work

- Before calling the build done, check it against the "done" definition from Step 1: run it at least once, test the main flow end to end, and check the main numbers / outputs by hand.
- If it looks right but fails on a real run, it is not done. Say what failed and fix it, or go back to the next candidate.
- Only report "done" when the main flow works on a real task, not just on a demo.

## Step 9. Fallback when a tool breaks or goes stale

- If an installed tool stops working, conflicts with a new version, or its author stops updating it, do not keep patching it silently.
- First try the next candidate from Step 4. If none works, tell the user in one line and ask whether to build a small replacement or drop that part of the need.
- Never keep a broken tool installed just because it was picked earlier.

## Step 10. When the user changes the need during the build

- If the user changes the need at any point during the build, stop building first. Do not keep patching the old build.
- Go back to Step 0 and Step 1: re-search the underlying logic for the new need, and re-check what "done" looks like now.
- Then check whether the tools already picked still fit. If they do, continue. If they do not, go back to Step 2 and find new tools.
- Say in one line what changed, and what will be redone, before starting again.

## Rules

- Only open-source, free projects. Never recommend or install a paid or closed-source tool.
- Never invent a skill, plugin, repo URL or install command. Only use links returned by a search or a tool result.
- Never install, download, clone or modify the user's system as part of the search step, only after the user picks a tool.
- Never send the user's passwords, API keys, tokens or private files to a third-party tool or repo.
- When there are no matches, say so plainly and suggest broader keywords or building from scratch.
