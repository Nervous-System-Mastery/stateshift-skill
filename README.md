# Stateshift skill for AI agents

An [Agent Skill](https://agentskills.io) that teaches any AI agent what to do when the person it's helping is anxious, panicking, overwhelmed, shut down, or can't sleep: slow down, write less, read which way they're dysregulated, and offer one short body-based practice.

The practices come from [Stateshift](https://stateshift.app) by Nervous System Mastery. Each has free audio, almost all of it guided by Jonny Miller or Kelly Wilde-Miller.

## Install

Claude Code: copy the `stateshift` folder into `~/.claude/skills/` (or a project's `.claude/skills/`).

Claude apps: zip the `stateshift` folder, then go to Customize → Skills → + → Upload a skill (code execution must be on under Settings → Capabilities).

Other agents that read Agent Skills: point them at `stateshift/SKILL.md`.

## Play the guided audio

Connect the Stateshift MCP server and the agent can play the practices itself:

```
https://mcp.stateshift.app/mcp
```

No sign-in. Without it, the skill links to each practice's free page or guides it in text.

## Licence

Skill text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The audio is not covered.
