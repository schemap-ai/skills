![schemap skills](.github/og.png)

# schemap skills

Agent skills from [schemap](https://schemap.marlonmartin.com): interactive maps of any system, written by your coding agent.

| skill | what it does |
| --- | --- |
| [`schemap`](skills/schemap/SKILL.md) | maps a system as a typed `map.json`, then delivers an offline interactive `map.html` and a markdown-ready `map.svg` |

## Install

```bash
npx skills add schemap-ai/skills
```

The [skills CLI](https://skills.sh) copies the skill, its CLI (`bin/schemap.mjs`) included, into your agent's skills directory (`.claude/skills/schemap/` for Claude Code). Add `-g` to install for your user, `-a <agent>` to pick the agent, `-y` to skip prompts.

Requires Node.js 22.12 or later. Documentation: [schemap.marlonmartin.com/docs](https://schemap.marlonmartin.com/docs/)
