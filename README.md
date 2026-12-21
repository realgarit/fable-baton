<p align="center">
  <img src="assets/hero.gif" alt="fable-baton: Fable conducts, tiered agents play" width="100%">
</p>

<p align="center">
  <a href="https://github.com/realgarit/fable-baton/actions/workflows/ci.yml"><img src="https://github.com/realgarit/fable-baton/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href=".claude-plugin/plugin.json"><img src="https://img.shields.io/badge/version-1.6.0-e8825a" alt="Version 1.6.0"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-c9b9a8" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Claude_Code-plugin-2e2118" alt="Claude Code plugin">
</p>

<p align="center">
  <strong>Fable holds the baton. The orchestra plays.</strong><br>
  A Claude Code plugin that keeps Fable on judgment while Opus, Sonnet, and Haiku subagents do the labor.
</p>

<p align="center">
  <a href="#why">Why</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#what-youll-see">What you'll see</a> ·
  <a href="#benchmark">Benchmark</a> ·
  <a href="#install">Install</a> ·
  <a href="#day-to-day">Day-to-day</a> ·
  <a href="#alternatives">Alternatives</a>
</p>

---

## Why

| Problem | What fable-baton does |
|---|---|
| **Fable quota is capped.** On Claude Max, Ultra, and Team premium seats, Fable 5.2 is limited to 50 percent of weekly usage limits. Pro plans use pay-as-you-go credits for it. | Routes searching, editing, testing, and verification to the cheapest tier that can do them well, so Fable lasts longer as your daily model. |
| **Mid-session switcheroo.** When Fable quota runs out or a safeguard trigger fires, an older Opus takes over your session and holds the context from there. | Keeps Fable on planning, tradeoffs, and review while Opus handles heavy or safeguard-sensitive work as a subagent. |
| **Policies fade in long sessions.** A one-time startup prompt loses weight over dozens of turns and after compaction. | Reinforces delegation on every prompt and watches consecutive inline tool calls with a deterministic streak counter. |

The tiers are Opus, Sonnet, and Haiku today. Later this should open up to other models and structures.

---

## How it works

```mermaid
flowchart LR
    U["Your prompt"] --> F["Fable (conductor)<br/>judgment & review"]
    F -->|"discovery & checks"| S["scout · Haiku"]
    F -->|"scoped edits & tests"| E["executor · Sonnet"]
    F -->|"hard & sensitive work"| A["architect · Opus"]
    F -->|"evidence & diffs"| V["verifier · Haiku"]
    S -.->|"report"| F
    E -.->|"diff & output"| F
    A -.->|"analysis & risks"| F
    V -.->|"PASS / FAIL"| F
    H["PostToolUse hook<br/>ignores agent_id calls"] -.->|"streak >= 4"| F
```

### Four tiered agents

| Agent | Model | Owns |
|---|---|---|
| `scout` | Haiku | Discovery, finding and reading files, summarizing code paths and logs, simple checks. Keep reads scoped under Haiku 5.5's 100K input price jump. |
| `executor` | Sonnet | Scoped implementation of designed work, tests, routine edits, local refactors, clear-failure fixes. |
| `architect` | Opus | Complex implementation, deep debugging, high-risk changes, safeguard-sensitive work, reviewing cheaper agents. |
| `verifier` | Haiku | Post-work checks: tests green, diff matches plan, no regressions. Verifies, never fixes. |

### Three layers of enforcement

A startup policy alone is not enough. Models drift back to doing everything inline as a session goes on. We watched it happen in real sessions.

| Layer | Hook | What it does |
|---|---|---|
| **Policy** | `SessionStart` | Loads the full orchestration policy when the session starts. |
| **Reminder** | `UserPromptSubmit` | Re-asserts the delegation rules on every prompt. |
| **Counter** | `PostToolUse` | Counts consecutive inline tool calls in the main session (ignoring subagent calls carrying `agent_id`) and injects a delegation notice once a streak hits the threshold (default `4`, override with `FABLE_BATON_TRIPWIRE`, resets on any `Agent`/`Task` call). |

The model can still ignore a notice. Ignoring a fresh instruction mid-streak is much harder than forgetting something from page one.

### Special handling

- **High-risk areas** (auth, billing, migrations, concurrency, public APIs): Fable decides, `architect` executes or reviews, `verifier` confirms with concrete evidence.
- **Security and safeguard-sensitive sessions** (scans, audits, vulnerability triage, sensitive biology research): even cheap hands-on steps go to agents from the first step. Fable stays at planning and synthesis. On Fable 5.2, cybersecurity triggers fall back to Opus 4.8 and biology triggers fall back to Opus 5, locking the session to the fallback until switched back.
- **Setup skill (`baton-setup`)**: sets your default model to `fable` (with Opus and Sonnet `fallbackModel` for overload and unavailable errors such as `529`, not `429` rate limits or weekly quota caps). It keeps a deliberate Opus setting and checks for `CLAUDE_CODE_SUBAGENT_MODEL` and `CLAUDE_CODE_SUBAGENT_EFFORT` overrides.

### Other session models

The routing table assumes Fable is on top. Run a session on another model and the hooks detect it and adapt the policy and nudges so the cost logic stays correct:

| Session model | What changes |
|---|---|
| **Sonnet** | `scout` and `verifier` (Haiku) keep their jobs. Edits happen inline (`executor` is kept only for context isolation or parallel edit streams). `architect` (Opus) is reserved for problems Sonnet could not solve or high-risk review. |
| **Opus** | Everything below stays delegated. `architect` becomes a second-opinion tool instead of an escape hatch. |
| **Haiku** | Delegation flips from saving cost to buying capability. Nontrivial work routes up to `executor` or `architect`. |

> **Note:** Current Claude Code builds do not tell hooks the session model at startup, so the plugin reads it from the session transcript. Fresh sessions have no transcript yet, so `SessionStart` injects a self-apply fallback listing every tier's override and asks the model to apply its own. From the second prompt on, transcript detection confirms or replaces that choice. Resumed sessions get the right adaptation at session start.

---

## What you'll see

Every prompt gets a short delegation reminder. After four inline tool calls in a row, the counter fires and resets as soon as an agent takes over:

<p align="center">
  <img src="assets/fable-baton-demo.gif" alt="fable-baton terminal replay showing tripwire firing at 4 inline calls and resetting on delegation" width="100%">
</p>

*Recreated replay. The notice wording matches the real hook output, and subagent tool calls carrying `agent_id` never affect the parent streak counter.*

---

## Benchmark

Numbers from a small controlled test, run **2026-07-13** on **Claude Code 2.1.197** with **plugin v1.3.0**. Project: zero-dependency Node.js library with a test suite. Tasks: fix two seeded bugs, implement a feature from a spec in `TODO.md`, and review the codebase for bugs. Each task ran headless via `claude -p`, twice with the plugin off and twice with it on, same session model (Fable 5) in both. All 12 runs passed external checks (including hidden tests on the feature task).

| Task | Plugin off (total cost) | Plugin on (total cost) | Plugin on (cost split) | Fable output tokens (off / on) |
|---|---|---|---|---|
| `bugfix` | $0.96 | $1.15 | Fable $0.92, Sonnet $0.19, Haiku $0.04 | 2.4k / 2.2k |
| `feature` | $1.52 | $1.50 | Fable $1.05, Sonnet $0.39, Haiku $0.06 | **6.1k / 3.4k (-44%)** |
| `review` | $2.13 | $2.71 | Fable $1.61, Opus $1.05, Haiku $0.05 | **13.7k / 8.5k (-38%)** |

Values are per-run averages over two reps. Total API cost comes out about the same and sometimes higher, because orchestration adds coordination overhead. What shifts is where the tokens land: Fable's output tokens drop substantially on larger tasks while work moves to Sonnet, Haiku, and Opus. If you pay per token through the API and only care about the bill, this plugin will not save you money on small tasks. If you are on a subscription where Fable quota runs out first, this tradeoff keeps Fable conducting longer.

Treat these numbers as directional: `n=2` per cell on one small project, real variance between reps (one review run cost $3.25, the other $2.16), and the runs predate Fable 5.2, the 5.5 model pricing, Claude Code's `medium` default effort on Fable 5.2, and the `effort: max` frontmatter added to the cheaper agents in v1.5.1. The benchmark harness is not shipped with the plugin.

---

## Install

In any Claude Code session:

```text
/plugin marketplace add realgarit/fable-baton
/plugin install fable-baton@fable-baton
```

Then ask Claude to **"run baton-setup"**. It edits `model: "fable"` in `~/.claude/settings.json` (with your approval and a timestamped backup) and verifies the install. Restart your session, run `/model`, and confirm the Default row names Fable.

> **Upgrading from an older setup?** If `~/.claude/settings.json` has `model: "best"`, note that since Claude Code 2.1.321 that alias resolves to Opus. Run `baton-setup` again or change it to `"fable"` yourself.

**Requirements**

- Claude Code with plugin support
- A subscription or API access that includes Fable. Without it, keep Opus as your model; orchestration still works with Opus conducting.

---

## Day-to-day

| Action | How |
|---|---|
| Normal use | Nothing to do. Every new session starts with the policy loaded and the four agents ready. |
| Confirm it is active | Ask *"which subagent types are available?"* and look for `scout`, `executor`, `architect`, and `verifier`. |
| Tune the streak threshold | Set `FABLE_BATON_TRIPWIRE` in your shell or Claude Code `env` settings (default `4`). |
| Pause for one session | Say *"don't delegate in this session"*. Your instructions always win over the policy. |

---

## Alternatives

- [fable-advisor](https://github.com/DannyMac180/fable-advisor) keeps day-to-day work on other vendors' models and calls Fable at decision points. Choose it for multi-vendor routing. fable-baton keeps Fable conducting the whole session, so context never leaves it.
- Claude Code's built-in `/advisor` feature is deprecated and scheduled to turn off on January 5, 2027, so it is no longer a long-term built-in option for split-tier runs.
- Claude Code's experimental Agent Teams (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) fits peer-to-peer work where agents message each other directly. fable-baton stays hierarchical with one conductor holding the context.
- [claude-code-workflow-orchestration](https://github.com/barkain/claude-code-workflow-orchestration) ships eight agents and adaptive nudges. Choose it for complex workflow graphs.
- [fable5-orchestrator](https://github.com/Rylaa/fable5-orchestrator) is close in spirit, with a requirements ledger and per-workflow verification. fable-baton stays smaller on purpose: four agents, one policy, three enforcement layers, zero config.

<details>
<summary><strong>Uninstall</strong></summary>

```text
/plugin uninstall fable-baton
```

To restore your old default model, copy `model` back into `~/.claude/settings.json` from the `settings.json.baton-backup-*` file that `baton-setup` created.

</details>

---

## License

MIT
