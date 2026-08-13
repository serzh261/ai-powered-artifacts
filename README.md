# ai-powered-artifacts

A reusable [Claude skill](https://docs.claude.com) for building **AI-powered apps that run entirely inside claude.ai artifacts** — no API key, no backend, no infrastructure.

The app calls the Anthropic API using whoever is logged in. Nothing secret exists in the code, so the artifact can be shared like a document. Usage draws from each runner's existing Claude plan instead of a metered API account — which removes the usual blockers to internal AI tooling: procurement, billing setup, secrets management, and security review of keys.

## What the skill covers

- **Core mechanics** — session-auth API calls from React artifacts, model/token settings, what breaks portability
- **Web search integration** — tool config, multi-block response parsing, token-weight and hallucination caveats
- **Structured JSON output** — prompting for raw JSON plus defensive brace-matching extraction with salvage fallback
- **Batch resilience patterns** — per-call timeouts, retry-then-skip, pacing, live scan logs, reload-safety (the difference between a demo and a tool people trust)
- **Quota planning** — sizing a run against the runner's plan so a capped run finishes thin instead of hanging
- **Output delivery** — Word-flavored HTML export, ZIP bundling via JSZip, artifact sandbox constraints

Reference implementation: a multi-region market-intelligence batch scanner (web research → dedupe → summarize → Word reports → one-click ZIP).

## Structure

```
SKILL.md                  # The skill: mechanics, rules, build checklist
references/patterns.md    # Copy-paste implementations of every pattern
```

## Using it

Drop the folder into your Claude skills directory (Claude Code, Cowork, or claude.ai project skills), then describe the tool you want — "build a batch scanner for X" — and the skill guides the build.

## Why publish a skill instead of an app

Building one AI tool is a win. Codifying the pattern so the next tool is a conversation instead of a project — that's the actual enablement work. This repo is the playbook, not the output.

## Caveats

- Only works inside claude.ai artifacts — the same code returns 401 anywhere else
- Output of search-enabled tools is AI web research, not a vetted feed; spot-check sources
- API details drift; verify current model strings and tool versions at docs.claude.com

---

**Sergei Sukiasyan** · [LinkedIn](https://www.linkedin.com/in/sergei-sukiasyan/) · [GitHub](https://github.com/serzh261)
