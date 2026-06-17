# codex-orchestration

A replication kit for a cost-aware hub-and-spoke orchestrator setup on OpenAI Codex CLI. Drop this kit into your Codex home directory to route bounded work to lower-tier models (`gpt-5.4-mini`, `gpt-5.4`) instead of spending top-tier tokens on mechanical work. The main session handles judgment, planning, routing, and final accountability; subagents handle file reads, searches, edits, and test execution.

> **STATUS: VALIDATED BASELINE.** The kit loads cleanly on Codex CLI `0.134.0`, strict config validation passes, and a non-editing smoke test verified that the main session can dispatch exactly one custom `explorer` subagent while staying read-only. This is a working baseline, not a guarantee that every future task will route perfectly; watch real sessions and tune the routing doctrine as needed.

## Validated defaults

- Default session model: `gpt-5.5`
- Default reasoning effort: `medium`
- Desktop service tier: `fast`
- Subagent concurrency cap: `max_threads = 6`
- Delegation depth: `max_depth = 1`
- Per-agent runtime cap: `job_max_runtime_seconds = 1800`
- Superpowers plugin: enabled through `superpowers@openai-curated`

## What's in here

- `SETUP.md` — full replication guide (read this first)
- `AGENTS.md.template` — orchestrator doctrine + customization TODOs
- `config.toml.template` — Codex config with sanitized paths, medium reasoning, fast service tier, and explicit subagent limits
- `agents/` — 7 TOML files defining subagent roles (explorer, test-runner, worker, integrator, reviewer, fix-agent, final-reviewer)
- `rules/default.rules.template` — sandbox rules placeholder
- `skills/` — drop your own custom skill bundles here (see `skills/README.md`)

## Quick start

1. Read `SETUP.md`.
2. Install Codex CLI.
3. Copy `AGENTS.md.template` → `~/.codex/AGENTS.md` and fill in the TODOs.
4. Copy `agents/*.toml` → `~/.codex/agents/`.
5. Copy `config.toml.template` → `~/.codex/config.toml` and edit marketplace source paths.
6. Optionally add your own skill bundles under `skills/`.
7. Launch Codex.

## Smoke tests

After installing the kit, run:

```powershell
codex --strict-config doctor --summary
```

Expected baseline: config loads with `0 fail`.

For behavioral validation, start a read-only Codex exec session and ask it to use exactly one custom `explorer` subagent to summarize this README. In the validated run, Codex spawned the custom `explorer`, reported the repository purpose, and made no file edits.

## License

MIT — see [LICENSE](LICENSE).

Eric Paul <ericallenpaul@hotmail.com>
