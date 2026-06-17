# Codex Orchestrator Setup

This is a cost-aware hub-and-spoke orchestrator setup for OpenAI Codex CLI. The main session handles judgment, planning, routing, integration, and final accountability. Bounded work is routed to lower-tier models via explicit selection (`gpt-5.4-mini` for grunt work, `gpt-5.4` for integration, `gpt-5.5` for judgment) governed by routing rules in `AGENTS.md`. The result: most tokens flow through cheap models, and the expensive model focuses on decisions that actually require it.

---

## Why the Orchestrator Pattern Still Applies

The fundamental cost driver in any frontier-model session is context volume, not output length alone. When the main model reads files, runs searches, parses test output, and edits code directly, every tool result re-enters the context window and gets re-encoded on each subsequent call. A modest multi-file task can burn tens of thousands of tokens at the highest per-token rate just on mechanical reading and editing work.

The orchestrator pattern fixes this by routing volume to cheaper models. File reads, log parsing, command-output summaries, and test execution go to `gpt-5.4-mini` at a fraction of the cost. Bounded multi-file edits go to `gpt-5.4`. The main `gpt-5.5` session sees only structured summaries, diffs, and failure reports — the output of the workers — and spends its budget on judgment: deciding what to build, sequencing dependencies, reviewing integrated results, and handling ambiguous situations. The saving compounds across a long session.

Codex has native subagent dispatch. The main session can spawn up to 8 parallel agent threads, each with its own model, reasoning effort, and sandbox policy. Custom agents are defined as TOML files in `~/.codex/agents/`; the kit ships 7 of these covering the standard hub-and-spoke roles. Three built-ins (`default`, `worker`, `explorer`) ship with Codex itself — custom files with matching names override them. Spawn is explicit: the orchestrator must ask Codex to spawn a subagent (e.g., `spawn one agent per review point`), and `/agent` inspects active threads.

Hub-and-spoke topology applies in both cases. Subagents report only to the orchestrator, never to each other. The orchestrator holds the task ledger. Only one entity decides what changed and why. This keeps the communication graph auditable and prevents emergent coordination bugs between parallel workers.

---

## What's in the Kit

### AGENTS.md Doctrine

`AGENTS.md.template` is the load-bearing file. Codex reads `AGENTS.md` at session start — it is the behavioral contract for every session in a given directory. The top portion of the template is generic orchestration doctrine: the hub-and-spoke contract, pattern selection rules, model routing table, Superpowers integration guidance, cost controls, safety rules, and red-flag checklist. This portion ships verbatim and requires no modification.

The bottom of the template has three TODO placeholder sections for per-user customization: `## About You`, `## Tech Stack Preferences`, and `## Working Conventions`. Fill these in before copying to `~/.codex/AGENTS.md`. The doctrine section benefits from knowing who you are, what stack you favor, and what habits you want reinforced; the more specific these sections are, the better the orchestrator honors them without repeated instruction.

### config.toml

`config.toml.template` covers the full Codex configuration: TUI status line layout, plugin enablement, MCP server definitions, sandbox mode, marketplace source paths, desktop feature flags, and explicit subagent limits. Codex uses TOML rather than JSON for configuration. The template strips all machine-specific project trust entries and replaces machine-resolved marketplace source paths with `<PATH_TO_CODEX_HOME>` placeholders. The `node_repl` MCP server block (which contains a binary hash in the source path) is also stripped — Codex regenerates it automatically.

Top-level settings (`personality`, `model`, `model_reasoning_effort`) are user preferences. The template defaults to `gpt-5.5` with medium reasoning for routine orchestration. Raise reasoning only for high-risk architecture, security, or ambiguous debugging work.

### Agents (`~/.codex/agents/`)

The kit's `agents/` directory contains 7 TOML files that define the orchestrator's worker subagents. Copy them to `~/.codex/agents/` and Codex picks them up automatically — no config wiring needed. Two of them (`explorer`, `worker`) override Codex's built-in agents with a stricter hub-and-spoke scope; the other five add new roles.

| Name | Model | Reasoning | Sandbox | Purpose |
|---|---|---|---|---|
| `explorer` | gpt-5.4-mini | low | read-only | Evidence-gathering, file inventory, targeted searches. Overrides built-in. |
| `test-runner` | gpt-5.4-mini | low | workspace-write | Runs test commands, summarizes pass/fail. Does not edit code. |
| `worker` | gpt-5.4-mini | medium | workspace-write | Tightly scoped 1-2 file edits. Overrides built-in. |
| `integrator` | gpt-5.4 | medium | workspace-write | Multi-file implementation keeping shared types and call sites consistent. |
| `reviewer` | gpt-5.4 | medium | read-only | Code review against acceptance criteria; prioritized findings with severity. |
| `fix-agent` | gpt-5.4-mini | medium | workspace-write | Scoped follow-up fixes for reviewer findings only. |
| `final-reviewer` | gpt-5.5 | medium | read-only | Top-tier merge-readiness review for broad or security-sensitive branches. |

### Skills (`~/.codex/skills/`)

Skills are reusable domain context bundles — NOT part of orchestration. Each skill is a directory containing a `SKILL.md` plus optional `references/` subdirectories. You invoke a skill in-session to load its domain knowledge into context; skills do not dispatch agents or modify routing behavior.

No example skill is shipped with this kit. The `skills/` directory is yours to populate with bundles specific to your own infrastructure, toolchain, or domain. See `skills/README.md` for the expected structure.

### Rules (`~/.codex/rules/`)

Codex rules files define sandbox allow/deny lists for shell commands. These are entirely machine-specific: paths to PowerShell, bash, and other executables differ per machine. The template ships a placeholder with a commented example. If you leave this file out entirely, Codex will apply its own defaults. Copy the template to `~/.codex/rules/default.rules` and add your machine's specific allow rules.

---

## Replication Steps

### 1. Install Codex CLI

Follow the official installation instructions at: https://github.com/openai/codex

Codex CLI requires Node.js. On Windows, the installer ships its own Node runtime; on other platforms, ensure Node 18+ is available.

### 2. Copy and fill in AGENTS.md

```
cp AGENTS.md.template ~/.codex/AGENTS.md
```

Open `~/.codex/AGENTS.md` and fill in the three TODO sections at the bottom:

- `## About You` — your role, how you like to work, what you want suppressed
- `## Tech Stack Preferences` — languages, frameworks, infra, libraries you favor
- `## Working Conventions` — branching strategy, testing expectations, deployment habits, schema-checking rules

The top portion of the file is the generic orchestration doctrine. Leave it as-is unless you want to change the routing policy itself.

### 3. Copy the agent definitions

```
mkdir -p ~/.codex/agents
cp agents/*.toml ~/.codex/agents/
```

These TOML files define the orchestrator's worker subagents — explorer, test-runner, worker, integrator, reviewer, fix-agent, final-reviewer. Codex picks them up automatically; no config wiring needed.

### 4. Copy and configure config.toml

```
cp config.toml.template ~/.codex/config.toml
```

Open `~/.codex/config.toml` and replace every occurrence of `<PATH_TO_CODEX_HOME>` with your actual Codex home path. On Windows this is typically `C:\Users\<username>\.codex`. On macOS/Linux it is typically `~/.codex` resolved to an absolute path.

The template sets these orchestration limits explicitly:

```toml
[agents]
max_threads = 6
max_depth = 1
job_max_runtime_seconds = 1800
```

Keep `max_depth = 1` unless you intentionally want recursive agent delegation. The hub-and-spoke pattern expects subagents to report back to the orchestrator, not spawn their own workers.

Adjust the top-level preferences if desired:
- `personality` — controls phrasing style; `"pragmatic"` is direct and terse
- `model` — the default session model; `"gpt-5.5"` is top tier
- `model_reasoning_effort` — `"medium"` is fine for everyday orchestration; raise only for high-risk work

### 5. Copy rules template (optional)

```
cp rules/default.rules.template ~/.codex/rules/default.rules
```

Add machine-specific allow rules for shell commands you want Codex to run without prompting. If you skip this step, Codex applies its built-in defaults.

### 6. Add your own skills (optional)

If you have domain-specific context bundles (deployment workflows, API references, infrastructure runbooks), create them as skill directories under `~/.codex/skills/`. Each skill needs at minimum a `SKILL.md` and optionally a `references/` subdirectory for supporting docs. See `skills/README.md` for details.

### 7. Enable plugins

The plugins listed in `config.toml.template` are provisioned by Codex automatically when the CLI installs:

- `documents@openai-primary-runtime`
- `spreadsheets@openai-primary-runtime`
- `presentations@openai-primary-runtime`
- `superpowers@openai-curated`
- `browser@openai-bundled`

These come from the marketplace source paths defined in `config.toml`. No separate install command is normally needed — enabling them in config is sufficient. If a plugin fails to load at startup, verify the marketplace source paths are correct for your install.

### 8. Install Playwright MCP (optional)

The `config.toml.template` already includes the Playwright MCP server entry. It uses `npx` so no separate global install is needed — `npx -y @playwright/mcp@latest` runs on demand. No action required beyond having Node.js available.

### 9. Launch and verify

Launch Codex. Give it a multi-file task and watch whether it routes the reading and searching work to `gpt-5.4-mini` before bringing conclusions back to the main session. If the orchestration doctrine is loading correctly, you should see model-tier delegation in the session trace for grunt work. If the main model is doing all the reads itself, check that `~/.codex/AGENTS.md` was copied correctly and is being picked up.

Use `/agent` in the Codex CLI to see active subagent threads during a session. To force a parallel test, ask Codex to "spawn one explorer for X and one for Y, then summarize" — single-threaded sessions are the default unless you explicitly ask for spawn.

---

## Customization Notes

- `personality = "pragmatic"` suppresses verbose explanations and favors direct output. Other valid values exist; change if this phrasing does not match your preference.
- `model = "gpt-5.5"` sets the session default to the highest tier. Drop to `model = "gpt-5.4"` for everyday work where top-tier judgment is not always needed — the routing table still escalates to `gpt-5.5` when warranted.
- `model_reasoning_effort = "medium"` is appropriate for most tasks. Raise it only for work requiring deep reasoning passes.
- The `skills/` directory is for your own custom skill bundles. Each skill is environment-specific by design — see `skills/README.md` for structure guidance.
- Skills in `~/.codex/skills/` are loaded on-demand, not automatically. You invoke them in session. There is no cost to having unused skills present.
- The `[notice.model_migrations]` block in `config.toml` tells Codex how to remap deprecated model names. Update this if OpenAI retires or renames models referenced in your AGENTS.md routing table.

---

## Caveats and Things to Watch Out For

**ORCHESTRATION BEHAVIOR NOT FULLY VALIDATED.** This kit has only had minimal smoke tests. The orchestration doctrine has not been exercised against a broad set of tasks — I ran out of model tokens before completing the planned behavioral tests. The configuration loads cleanly, but whether the model routing and subagent dispatch actually fire at the right boundaries in real use is unverified. Watch session behavior closely and expect to tune the routing rules and verify marketplace paths, plugin availability, and platform-specific behavior.

- **AGENTS.md loads automatically.** Codex reads it at session start without any flag. There is no `--agent` equivalent required. If your `~/.codex/AGENTS.md` has errors, they surface at session start.
- **Spawn is explicit.** Codex does not auto-parallelize. The orchestrator must explicitly ask for subagent dispatch (e.g., "spawn N agents for these N tasks"). Without that, claims of parallel work in chat output are rhetorical, not real.
- **max_depth is set to 1.** A subagent cannot spawn a deeper subagent unless you raise `agents.max_depth` in config. Keep this value unless you need recursive delegation.
- **max_threads is set to 6.** Up to 8 concurrent threads are supported; this kit caps concurrent agent work at 6.
- **job_max_runtime_seconds is set to 1800.** Long-running agents should stop after 30 minutes instead of silently burning budget.
- **Model names may change.** The routing table in `AGENTS.md` references `gpt-5.4-mini`, `gpt-5.4`, and `gpt-5.5` as of May 2026. If OpenAI retires or renames these models, update the routing table. The `[notice.model_migrations]` block in `config.toml` handles some remapping automatically, but the names in `AGENTS.md` must be updated manually.
- **Superpowers ships from the OpenAI marketplace.** The Codex Superpowers plugin is distributed as `superpowers@openai-curated`. Verify skill availability in your session before relying on specific skills.
- **Marketplace source paths are machine-resolved.** The `<PATH_TO_CODEX_HOME>` placeholders in `config.toml.template` must be replaced with absolute paths that exist on your machine. If Codex cannot find a marketplace source, plugins from that marketplace will fail to load silently or with a startup warning.
- **The `node_repl` MCP block is intentionally omitted.** It contained a binary path with a hash segment (`bin\3c238e29bbc930ff\node_repl.exe`) that is machine- and version-specific. Codex regenerates this block automatically; do not add it manually.
- **Rules files are machine-specific.** The source machine's `default.rules` contained PowerShell paths tied to one Windows installation. The template ships a placeholder only.
