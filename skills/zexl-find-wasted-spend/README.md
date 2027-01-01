# zexl-find-wasted-spend

An agent skill that finds which LLM API spend (OpenAI, Anthropic, Gemini and OpenAI-compatible providers) did no useful work, and what to fix first. It works in Claude Code, Codex, Cursor and other tools that read skills.

## Install

```bash
npx skills add pra2107tham/zexl-skills
```

## What it needs

- A [Zexl](https://tryzexl.xyz) account. The first 7 days are free, with everything on and no card.
- The Zexl MCP server: `claude mcp add zexl -- uvx zexl-mcp`. The skill walks you through connecting it.
- No key in any file: the MCP server writes `ZEXL_API_KEY` to your `.env` itself, or reads `ZEXL_READ_KEY` from its own config.

Zexl records token counts, timings and salted hashes. Prompt and response text never leave your process.

## Try it

- "Why is our OpenAI bill so high this month?"
- "Which of our agents waste the most money, and what should I fix first?"
- "Why did Tuesday cost twice as much as a normal day?"

## Licence

Apache-2.0. See [LICENSE](../../LICENSE).

More: [tryzexl.xyz/docs](https://tryzexl.xyz/docs)
