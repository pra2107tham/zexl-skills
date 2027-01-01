---
name: zexl-find-wasted-spend
description: Finds which LLM API spend (OpenAI, Anthropic, Gemini, OpenRouter, Groq, Together AI, DeepSeek) did no useful work (retries, agent loops, requests paid for twice, abandoned streams, cut-off answers asked for again, prompt cache misses, growing context) and says what to fix first, using the Zexl MCP server. Use when the user asks why their AI or LLM API bill is high, where their LLM spend is wasted, what to cut first, or why one day cost more, and wants this without logging prompt text.
---

# Find wasted LLM spend with Zexl

Zexl records only token counts, timings and salted hashes of each model call, never prompt or
response text. Its MCP server reads the results. This skill uses only the tools that server
provides.

## 1. Check the Zexl MCP server is there

Look for a tool named `zexl_status`. If it is missing, tell the user to add the server and
restart their AI tool:

```bash
claude mcp add zexl -- uvx zexl-mcp
```

For other clients, the JSON config is `{"mcpServers": {"zexl": {"command": "uvx", "args": ["zexl-mcp"]}}}`.
Stop here until it is added.

## 2. Check it is connected and has data

Call `zexl_status`.

- **Not connected:** call `zexl_connect_start` with the project name and show the user the link
  and the code. When they say they approved, call `zexl_connect_finish` with the absolute path
  of the project's `.env` file. Never print the key or ask the user to paste it.
- **Connected, but no calls yet:** call `zexl_setup_guide` and make the change it describes: add
  the `zexl` dependency and `import zexl.auto` at the entry point, before the first model client is
  created.
  Show the user the diff. Ask them to run the app once, then call `zexl_check_connection`.
  Waste findings need real traffic, so stop and tell the user to come back after a few days
  of normal use.

## 3. Get the overview

Call `zexl_spend_summary` (default: last 30 days, production). Report in three lines: total
spend, wasted spend and its share, and the largest waste type. If the user asked about a
different environment or period, pass `environment` (`production`, `staging`, `development`,
`all`) and `days` (1 to 365).

## 4. Rank what to fix

Call `zexl_top_waste` with `limit` 5. For each finding, give the dollar size, the feature, the
plain explanation and the fix it returns. Lead with the biggest one.

The waste categories are:

| Category | What it means |
|---|---|
| `retry` | The same request sent again, often after a timeout |
| `loop` | An agent repeating the same step |
| `abandoned` | A streamed answer closed before it finished |
| `truncate_redo` | An answer cut off at the token limit and asked for again |
| `paid_twice` | A request that was already answered, sent and paid for again within 20 hours |
| `cache_miss` | A repeated prompt prefix that did not hit the provider's prompt cache (checked for OpenAI and Anthropic) |
| `context_growth` | History growing on every step of a run |

## 5. Show the evidence for the top finding

Call `zexl_pattern_runs` with the `category` and `feature` of the top finding. Take the worst
run and call `zexl_run_detail` with its run id. Point to the steps marked as repeats, retries,
failures or cut-off answers.

## 6. Find the code and propose the fix

Search the codebase for the feature name. By default it is the `module.function` that made
the call, or a label set with `zexl.feature("...")` or `zexl.run("...")`.

Call `zexl_findings` for the finding's id, then `zexl_remedy` with it. It returns the fix Zexl
worked out from this feature's own calls, with the numbers behind it. Follow that brief. Where it
has none, propose the smallest change that removes the waste, for example:

- `retry`: add backoff and an idempotency check, or raise a client timeout that fires too early.
- `loop`: add a step limit, or stop when the agent repeats the same tool call.
- `truncate_redo`: raise `max_tokens` for that call, or ask for shorter output.
- `paid_twice`: keep the finished answer and give it again, or mark each job done before the
  queue can hand it over a second time. Leave features that repeat on purpose alone.
- `cache_miss`: move changing content (dates, ids) after the stable prefix; on Anthropic add
  `cache_control` to the stable blocks.
- `context_growth`: trim or summarise history, and wrap the work in `zexl.run()` so the run
  stays grouped.
- `abandoned`: cancel the request when the user leaves, or stop streaming answers nobody reads.

Show the diff and let the user decide. Do not change how the app calls the provider beyond
the fix they approve.

## Other questions

- **Which feature, model, customer or person spends most:** `zexl_breakdown` with `by` set to
  `feature`, `model`, `customer` or `actor`.
- **Why one day cost more:** `zexl_explain_spike`, with `day` as YYYY-MM-DD or omitted for the
  highest day.
- **Where this month will end:** `zexl_forecast`.

## When something fails

- A tool says the read key is missing or revoked: run step 2 again, or ask the user to create
  a read key in the Zexl dashboard (Settings > API keys, "Read figures (MCP server, AI
  assistants)") and add it with `claude mcp add zexl -e ZEXL_READ_KEY=<their key> -- uvx zexl-mcp`.
  The user types the key; never ask for it in the chat.
- Figures look empty: the dashboard's environment may not match the key. Try `environment`
  `all`.
- A model shows $0: Zexl has no price for it. Tell the user to set one in Settings > Model
  prices.
