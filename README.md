# Zexl agent skills

Agent skills for [Zexl](https://tryzexl.xyz), which finds the waste in your AI bill: the model calls you paid for that did no useful work. They work in Claude Code, Codex, Cursor and other tools that read skills.

## Install

```bash
npx skills add pra2107tham/zexl-skills
```

## Skills

| Skill | What it does |
|---|---|
| [zexl-find-wasted-spend](skills/zexl-find-wasted-spend) | Finds the spend that bought nothing (retries, loops, requests paid for twice, abandoned streams, cache misses, growing context, cut-off answers asked again), then traces it to your code and proposes a fix. |

They need a Zexl account (the first 7 days are free, with everything on and no card: see [pricing](https://tryzexl.xyz/pricing)) and the Zexl MCP server:

```bash
claude mcp add zexl -- uvx zexl-mcp
```

Docs: [tryzexl.xyz/docs](https://tryzexl.xyz/docs)

## Licence

Apache-2.0
