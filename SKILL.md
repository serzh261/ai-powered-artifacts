---
name: ai-powered-artifacts
description: Build AI-powered claude.ai artifacts ("Claude in Claude") that call the Anthropic API using the logged-in user's session — no API key, no metered billing, usage draws from the user's Claude plan quota. Use this skill whenever the user wants to build, duplicate, or debug an artifact that makes its own Claude API calls — batch scanners, AI report generators, web-search research tools, document builders, or anything modeled on the reference market-intelligence batch runner. Trigger on phrases like "AI-powered artifact", "Claude in Claude", "batch runner", "make it call Claude", "like the market intelligence tool", "use my plan instead of API", or any request to build an artifact that generates content via the API.
---

# Claude-Powered Artifacts (Session-Auth, No API Key)

Build React artifacts on claude.ai that call the Anthropic API using the logged-in user's session. No API key exists anywhere in the code. Usage bills against whoever runs the artifact — their Pro/Max/Team plan quota, not a metered API account.

Reference implementation: a multi-region market-intelligence batch scanner (web search, structured JSON extraction, Word export, ZIP download).

## Core mechanics (never deviate)

1. **Endpoint:** `https://api.anthropic.com/v1/messages` via plain `fetch`.
2. **No auth headers.** Only `"Content-Type": "application/json"`. Never add `x-api-key` or `Authorization` — the artifact sandbox injects session auth automatically.
3. **Model:** `"claude-sonnet-4-6"`. **max_tokens:** set explicitly (1000–4000 typical).
4. **Only works inside claude.ai artifacts.** Same code run locally or hosted returns 401. Don't promise portability.
5. **Whoever clicks Run pays.** Account identity comes from the browser session, not the code. Safe to share the .jsx — nothing secret in it.

Minimal call:

```javascript
const res = await fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "claude-sonnet-4-6",
    max_tokens: 2000,
    messages: [{ role: "user", content: prompt }]
  })
});
const data = await res.json();
if (data.error) throw new Error(data.error.message);
const text = (data.content || [])
  .filter(b => b.type === "text").map(b => b.text).join("\n");
```

## Web search

Add the tool to the request body:

```javascript
tools: [{ type: "web_search_20250305", name: "web_search", max_uses: 2 }]
```

- Each search injects 3–10K tokens of results as input — the dominant cost/quota driver. Keep `max_uses` low (1–2).
- Search-enabled responses return multiple content blocks; text answer is usually in the **last** text block. Parse from the end.
- Results are non-deterministic and the model can hallucinate source URLs. If output feeds humans, tell the user to spot-check links — do not claim verified sources.

## Structured JSON output

Demand raw JSON in the **system prompt**: "ENTIRE response must be raw JSON only. No prose, no markdown. Start with { end with }." Then parse defensively — the model still occasionally wraps or truncates. Use the brace-matching extractor with object-by-object salvage fallback: see `references/patterns.md` § JSON extraction.

## Mandatory resilience patterns (batch jobs)

Any artifact making more than ~3 calls MUST include all of these, or it will freeze or die silently:

1. **AbortController timeout per call** (60–90s). Untimed fetches hang forever on a stalled response.
2. **One retry with backoff** (2s), then log-and-skip. Never let one bad call kill the batch.
3. **Skip-and-continue loop.** Failed batch → log a warning, keep going. Empty results are acceptable.
4. **Pacing:** 500ms–1s between calls, 2–3s between major phases.
5. **Live log UI.** Timestamped color-coded log lines so the user can see progress vs. failure. Silence looks like a freeze.
6. **State lives in React state = lost on reload.** Warn the user in the UI not to reload mid-run; put the download button in their face at completion.

Full copy-paste implementations: `references/patterns.md`.

## Quota planning (the "cost" question)

There are no dollars — the cost is the runner's plan limits. Before building, estimate:

- Count total calls: (batches × regions) + summaries + retries.
- Search-enabled calls weigh ~8–20K input tokens each. Plain calls are cheap.
- ~20–30 search calls is a large chunk of an individual Pro session and can trip hourly caps mid-run. Design for it: the skip-and-continue pattern means a capped run limps to completion with thin results instead of hanging — completed docs stay downloadable.
- Advise running in a fresh session with no other Claude usage, or on a Team/Business account where quota pools.

## Output delivery

Artifacts can't write files — everything downloads via blob URLs:

- **Word docs:** build Word-flavored HTML (`xmlns:w` namespace header), save as `.doc`. Word opens it natively. Template in `references/patterns.md`.
- **Multiple files:** browsers block sequential downloads — bundle with JSZip loaded from cdnjs at click time, download one ZIP.
- **Never use localStorage/sessionStorage** — unsupported in artifacts. React state only.
- **Never use `<form>` tags** — onClick handlers only.

## Build checklist

When duplicating the batch-runner pattern for a new use case:

1. Define runs as a static config array (regions/topics/batches) — keep data out of logic.
2. Write two prompt builders: system (persona + capabilities + include/exclude + JSON schema + "raw JSON only") and user (date + targets + recency filter + max-N cap).
3. Wire `callAPI` with timeout/retry/parse from `references/patterns.md`.
4. Sequential run loop: batches → dedupe (normalized title prefix) → optional summary call (no search, short timeout) → build doc → push to docStore state.
5. UI: config summary card, Start button with call-count estimate, progress bar, results table, scan log, ZIP download on complete, Reset.
6. Sanity-check quota: total calls × search weight vs. the runner's plan.
7. Remind user: output is AI web research, not a vetted feed — spot-check before circulating.

## Known trade-offs to state up front

- Non-deterministic: two runs same day ≠ same results.
- No paywalled sources (GovWin, state portals behind login) — open web only.
- Recency filters are honor-system; the model judges dates from page text.
- Anthropic API/product details drift — verify current model strings and tool versions at docs.claude.com when reviving this skill after a long gap.
