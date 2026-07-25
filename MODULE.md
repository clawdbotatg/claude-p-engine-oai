# engine-oai — a generic OpenAI-style chat-completions engine (protocol v0)

## What it is

An **engine module**: it ships one executable, `engine`, speaking the
claude-p-agent engine protocol v0 (JSON request on stdin → JSONL out, last
line `{"type":"result","text","state"}` — contract: `PLAN-ENGINES.md` in the
brain repo). It turns any OpenAI-compatible `/chat/completions` route —
Bankr, OpenRouter, a local proxy — into an alternate brain engine, selected
explicitly with `ENGINE=engine-oai` in `.env` or `run_turn(engine="engine-oai")`.
Installing it activates nothing.

It is a **chat engine**: no tools, no file access, no cwd. Right for cheap /
fast channels (summaries, naming, small talk); wrong for any work that
touches the body. The kernel enforces the edges (claude-only options
hard-error; self-modification stays on the claude engine).

Conversation state is the message history, stored by the kernel as this
engine's opaque blob per `remember=` key (`.memory/<key>@engine-oai.state`),
truncated to the last `OAI_ENGINE_HISTORY` messages. The system prompt
(persona + channel policy) is never stored — it's rebuilt every turn.

Uses no other attachment points: no `env` hook, no `hooks.json`, no
long-lived process. Stdlib only.

## What it needs

Env vars (values in the brain's gitignored `.env`):

- `OAI_ENGINE_BASE_URL` — e.g. `https://llm.bankr.bot/v1` or
  `https://openrouter.ai/api/v1` (full `/chat/completions` URL also accepted)
- `OAI_ENGINE_API_KEY`
- `OAI_ENGINE_MODEL` — e.g. `qwen3-coder`
- `OAI_ENGINE_AUTH` — `bearer` (default) or `x-api-key` (Bankr uses `x-api-key`)
- optional: `OAI_ENGINE_HISTORY` (default 40), `OAI_ENGINE_TIMEOUT` (default 120s)

## Wiring

Set the env vars in `.env`. That's all. To make it the default engine add
`ENGINE=engine-oai` — otherwise it only runs when a caller passes
`engine="engine-oai"` (e.g. `adapters/run.py` from a cron job).

## How to verify

```bash
python3 -c 'import agent; print(agent.run_turn("Say exactly: engine online", engine="engine-oai"))'
```

And the memory round-trip:

```bash
python3 -c 'import agent; print(agent.run_turn("My number is 42. Remember it.", engine="engine-oai", remember="oai-check"))'
python3 -c 'import agent; print(agent.run_turn("What is my number?", engine="engine-oai", remember="oai-check"))'
python3 -c 'import agent; agent.forget("oai-check")'
```

## What can go wrong

- **This is metered spend.** Unlike the claude engine (subscription), every
  turn bills the API key. A chatty adapter pointed here runs up a bill; the
  `usage` event line reports token counts per turn — watch it.
- **No tools means confidently wrong self-reports.** The model can't read
  the repo, so if the persona says "read the file", it will hallucinate.
  Don't route body-work or file questions here.
- **History truncation is dumb** (last N messages). Long threads silently
  forget their beginning; the model never says so.
- **Key in `.env`** — standard secret hygiene; it must never be committed
  (the brain's `.gitignore` covers `.env`).
- A wrong `OAI_ENGINE_AUTH` yields HTTP 401/403 with the provider's body in
  the error — the engine dies loudly with it; nothing is retried.
- Provider outages / model renames surface as HTTP errors on the next turn;
  there is no fallback to claude — by design, so routing stays explicit.

## How to uninstall

`tools/module remove engine-oai`, delete the `OAI_ENGINE_*` lines (and any
`ENGINE=engine-oai`) from `.env`, and remove stale blobs:
`rm .memory/*@engine-oai.state`.
