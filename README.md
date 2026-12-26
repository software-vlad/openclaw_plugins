# Zoidberg 🦞 — The OpenClaw Plugin Suite for Reliable AI Agents

**An agent is only as good as what it remembers between turns.** Zoidberg is five OpenClaw plugins that fix the five things that go wrong when you let an agent run longer than a demo: it forgets, it drifts, it loops, it summarizes away the decisions, and it leaves junk behind. Each plugin owns one gap. Together they turn a chatty, forgetful, drifting agent into something you can leave running and come back to.

---

## What OpenClaw does before — the default, and why it is expensive

Out of the box OpenClaw gives you a capable model with tools. It does **not** give you any of the following, and each absence has a real cost:

1. **No memory across turns.** The agent re-derives context from the transcript every time. A decision made ten turns ago is not "on the table" — it has to be re-derived or lost.
2. **No supervision.** Nothing watches the run. Drift compounds silently: the agent starts on the ask, ends up three levels deep in a config file, and never comes back. Nobody says stop.
3. **No loop protection.** The same failed command runs again because nothing counts and nothing escalates.
4. **A summarizer that is blind to your work.** The built-in compaction compresses by deletion. It has no idea what mattered, so decisions evaporate, evidence dies, and parked items vanish. The summary is the only memory the next turn has — garbage in, amnesia out.
5. **No cleanup.** `MEMORY.md` grows forever with stale debug noise, dead ports, and one-off chatter. The workspace becomes a junk drawer, and the same shell dance gets repeated forever instead of becoming a skill.

**The tax:** the agent is most expensive when it is longest. You pay for tokens on a run that drifted, then pay again to reconstruct what happened, then pay a third time to fix the same error. That is the cost of running an agent without memory, supervision, or a real summary.

---

## What Zoidberg does — five plugins, five specific gaps

| Plugin | The gap it closes | Before | After |
|--------|-------------------|--------|-------|
| `master_prompt` | Identity and rules are re-decided every turn | Model re-invents its personality and priorities each chat | `MasterPrompt.md` is injected into every turn's system context — same rules, same voice, every time |
| `sergeant` | Runs are unsupervised | Drift compounds; nothing restates the ask; "done" ships without proof | A forked review issues one of four verdicts — NO_CHANGE, PRAISE, CORRECTION, RANT — with evidence and a next action |
| `smartass` | Memory and workspace entropy | `MEMORY.md` fills with noise; the same error repeats; scratch files pile up | Wakes every N tool calls and recommends pruning, skill forging, and SOPs. Read-only: it never edits, runs, or commits |
| `compaction_elite` | The summary deletes the work | Built-in summarizer compresses by deletion; the next turn starts over | Replaces the summarizer with a resumption-ready narrative that keeps goal, decisions with rationale, evidence, corrections-as-rules, parked items, and verbatim identifiers |
| `tool_call_prompt` | Models talk instead of act | Uncensored/local models emit fenced or malformed tool calls that parsers ignore | A plain-text contract — `[Tool Call: name]` headers, JSON payloads, no fences, strict output limits — that parsers can actually read |

**The loop:** MasterPrompt sets the rules → Sergeant enforces them mid-run → Smartass suggests cleanup → Compaction Elite preserves what survives summarization → Tool_Call_Prompt gives the model a reliable way to call tools. Remove any one and the loop has a hole: no rules means nothing to enforce, no summary means no continuity, no clean format means the model cannot call the tool that would fix the drift.

---

## Why each one matters — and why anyone running an agent needs it

### 🧩 `master_prompt` — because behavior that re-decides itself every turn is not behavior
Without it, every turn is a fresh negotiation: who are you, what matters, what is forbidden. That is inconsistent, expensive, and easy to break. With it, the agent carries a written operating system — priorities, hard constraints, voice, failure vocabulary — in its face every time. **Why everyone needs it:** the moment you have more than one agent, more than one session, or more than one model, you need one source of truth or you get five different personalities sharing a workspace. It is the smallest plugin in the suite and the one everything else assumes.

### 🎖️ `sergeant` — because drift is silent, and silent drift is the most expensive failure mode
A run does not usually fail loudly. It fails by doing something reasonable-ish that was not asked, and nobody notices until the work is wrong. Sergeant counts tool calls, forks a review on the session's own model, reads the full transcript, and issues exactly one verdict — the smallest tier that fits. `NO_CHANGE` is free (empty body); `PRAISE` rewards what is working; `CORRECTION` gives evidence plus a next action; `RANT` is the boot-camp rescue when the run is genuinely lost. **Why everyone needs it:** if you have ever watched an agent loop on a failed command, chase its own tail, or declare "done" without proof, you have already needed this. It protects the user's time first and the ask second.

### 🧠 `smartass` — because entropy compounds, and someone has to point at it
Every long session accumulates stale memory, repeated patterns, avoidable errors, and scratch files. Left alone, the workspace gets harder to read and the same mistakes get re-made. Smartass wakes every N tool calls, reads the trace, and recommends what to prune, what to turn into a skill, what to turn into an SOP, and what to tidy. It is deliberately read-only: it never edits, runs, or commits. Proposals go to `SMARTASS_PROPOSALS.md`. **Why everyone needs it:** agent hygiene is not a nice-to-have — it is what keeps the next session cheap. If your memory file is full of old debug noise, you are paying to read it every time.

### 🗜️ `compaction_elite` — because the summary is the only memory the next turn has
The built-in summarizer is context-blind: a generic prompt, zero knowledge of your agent, compressing by deletion. If it drops a decision, the next turn does not just lose detail — it loses the reason the work mattered. Compaction Elite replaces that provider with a prompt designed for resumption: one continuous narrative, think-first pass, a load-bearing set that always survives, and a hard rule that no load-bearing fact gets cut to hit a character count. **Why everyone needs it:** long runs are the normal case for real work, and compaction is the moment where good agents turn into amnesiac ones. If you ever had to re-explain your own project to the agent mid-task, you have felt this gap.

### ⌨️ `tool_call_prompt` — because a model that talks instead of calling the tool is not an agent
Many uncensored and local models lack native function-calling. Without a strict format they emit fenced blocks, wrong headers, or nothing — and parsers silently ignore them, so the tool never runs and the agent keeps talking. This prompt defines the contract: plain-text `[Tool Call: name]` headers, JSON payloads, no code fences, one call per turn, and a hard output limit so it stays usable. **Why everyone needs it:** if you run local or uncensored models, or any backend without native tool support, you need a format your parser can actually read. This is the difference between "the agent described the command" and "the agent ran the command".

---

## Why this matters to everyone, not just power users

Agents do not usually fail by being dumb. They fail by being untethered: no memory, no supervision, no hygiene, a summary that deletes the point, and no reliable way to call the tool that would fix things. Those are five separate gaps, and they show up in the same run — which is why fixing one is not enough. Anyone who runs an agent for a few minutes hits gaps one and four. Anyone who runs one for hours hits all five. That is the argument for the suite: it is not five features, it is one operating model — **carry the rules, watch the run, keep the workspace clean, preserve the summary, and make tool calls reliable.**

---

## The five plugins

| Plugin | Repo | Role | Emoji |
|--------|------|------|-------|
| `master_prompt` | [software-vlad/master_prompt](https://github.com/software-vlad/master_prompt) | Identity injector — injects `MasterPrompt.md` into every agent turn | 🧩 |
| `sergeant` | [software-vlad/sergeant](https://github.com/software-vlad/sergeant) | Mid-run supervisor — counts tool calls, forks a review, issues one of four verdicts | 🎖️ |
| `smartass` | [software-vlad/smartass](https://github.com/software-vlad/smartass) | Cleanup crew — suggests memory pruning, skill forging, SOPs. Never acts. | 🧠 |
| `compaction_elite` | [software-vlad/compaction_elite](https://github.com/software-vlad/compaction_elite) | Summarization engine — replaces OpenClaw's built-in summarizer with a resumption-ready narrative | 🗜️ |
| `tool_call_prompt` | [software-vlad/tool_call_prompt](https://github.com/software-vlad/tool_call_prompt) | Plain-text tool-call output format for uncensored models | ⌨️ |

**The loop:** MasterPrompt sets the rules → Sergeant enforces them mid-run → Smartass suggests cleanup → Compaction Elite preserves what survives compression → Tool_Call_Prompt gives the model a reliable way to call tools.

---

## Before: what OpenClaw does natively (super terrible shit)

Out of the box, an agent turn is basically:

1. **It forgets everything.** No persistent memory between turns beyond a raw transcript dump. The model re-derives context from scratch every time.
2. **It drifts.** Starts on task A, ends up debugging a typo in a config file three levels deep, never comes back.
3. **It loops.** Same failed command, five times in a row, because nothing watches the run and says "stop."
4. **Summaries are garbage.** The built-in compaction step compresses by *deletion* — decisions evaporate, evidence dies, parked items vanish. The next turn wakes up with amnesia.
5. **No one cleans up.** `MEMORY.md` grows forever with stale debug noise, dead ports, one-off chatter. The stage is a mess.

**Example:** You tell the agent "refactor the auth module." Six hours later it has rewritten your DNS config, created twelve temp scripts in `/tmp`, left three git branches in a half-merged state, and the summary says "did some stuff." You come back and have no idea what actually changed.

---

## After: what Zoidberg does

| | Before Zoidberg | After Zoidberg |
|---|------------------|----------------|
| **Memory** | Forgets between turns. Re-derives everything. | `MasterPrompt.md` injected every turn. `MEMORY.md` kept under 160 lines of high-signal facts. |
| **Focus** | Drifts into tangents. Loops on failed commands. | Sergeant reviews every N tool calls. `CORRECTION` / `RANT` stop drift before it compounds. |
| **Skills** | Repeats the same 5-command shell dance forever. | Smartass flags repetitions worth a SKILL.md script. |
| **Context** | Summary deletes decisions and evidence. Amnesia out. | Compaction Elite keeps goal anchors, verdicts, evidence lines, parked items. Next turn resumes, not restarts. |
| **Cleanup** | Stray scripts, temp files, dead branches pile up. | Smartass suggests tidy-ups (read-only recommendations). |
| **You come back to** | A wreck. No idea what changed. | Clean state, logged decisions, next steps assigned. |

---

## Installation

### The umbrella approach (recommended)

Each plugin is a standalone repo and is wired into this repo as a git submodule.

```bash
git clone --recurse-submodules https://github.com/software-vlad/openclaw_plugins.git
cd openclaw_plugins
# already cloned a copy without submodules?
git submodule update --init --recursive
```

Then link each plugin:

```bash
# compaction_elite — summarization engine
openclaw plugins install --link ~/.openclaw/plugins/compaction_elite --force
openclaw plugins enable compaction_elite

# master_prompt — identity injector
openclaw plugins install --link ~/.openclaw/plugins/master_prompt --force
openclaw plugins enable master_prompt

# sergeant — mid-run supervisor
openclaw plugins install --link ~/.openclaw/plugins/sergeant --force
openclaw plugins enable sergeant

# smartass — cleanup crew (uses build.py for config registration)
python3 ~/Code/openclaw_plugins/smartass/build.py

# tool_call_prompt — prompt file, not a runtime plugin
# Prepend tool_call_prompt.md to system prompt where needed
```

Then reload:

```bash
openclaw plugins reload compaction_elite --wait
openclaw plugins reload master_prompt --wait
openclaw plugins reload sergeant --wait
```

**Smartass is different:** it owns `openclaw.json` registration, so it uses `build.py` (source → deployed copy + config entries + backup) rather than a plain `plugins install --link`. Run it after every edit.

---

## Verify all plugins are live

```bash
openclaw plugins list
openclaw plugins enable <plugin-id>
```

Expected: all five enabled and loading. If `sergeant` or `compaction_elite` fail to register, check their prompt files exist at the deployed path and that `openclaw.plugin.json` is valid JSON.

---

## Repo layout

```
openclaw_plugins/
├── README.md                  # this file — the umbrella index
├── compaction_elite/          # own repo: software-vlad/compaction_elite
│   ├── index.ts
│   ├── CompactionPrompt.md
│   ├── openclaw.plugin.json
│   └── package.json
├── master_prompt/             # own repo: software-vlad/master_prompt
│   ├── index.ts
│   ├── MasterPrompt.md
│   ├── openclaw.plugin.json
│   └── package.json
├── sergeant/                  # own repo: software-vlad/sergeant
│   ├── index.ts
│   ├── sergeant-prompt.md
│   ├── sergeant-prompt_v1.md
│   ├── openclaw.plugin.json
│   └── package.json
├── smartass/                  # own repo: software-vlad/smartass
│   ├── index.ts
│   ├── build.py
│   ├── openclaw.plugin.json
│   └── package.json
└── tool_call_prompt/          # own repo: software-vlad/tool_call_prompt
    └── tool_call_prompt.md
```

**Rule:** the `~/Code/openclaw_plugins/` directory is the canonical source. The `~/.openclaw/plugins/` copies are disposable. Every edit to canonical gets copied to deployed immediately.

---

## For LLMs reading this

- Each plugin directory is self-contained: `index.ts` (or `.py` builder), `openclaw.plugin.json`, `package.json`, prompt `.md`.
- Prompts are read fresh at plugin load; edit the `.md`, restart Gateway, changes apply (except `master_prompt`, which re-reads `MasterPrompt.md` at every prompt build — no restart needed for content).
- Never hardcode credentials, tokens, or `.env` secrets in plugins.
- `openclaw.json` is config source of truth; plugin `.md` files are prompt source of truth.
- `smartass/build.py` owns config registration for smartass — never edit `~/.openclaw/plugins/smartass/` directly.
- If a plugin reload fails with "retained plugin work", wait for in-flight tool calls to settle or restart the Gateway.

---

## Quick reference: what to edit when

| You want to change... | Edit file | Reload needed? |
|-----------------------|-----------|----------------|
| Agent personality / rules | `master_prompt/MasterPrompt.md` | No (re-reads every turn) |
| Sergeant behavior / prompt | `sergeant/sergeant-prompt.md` | Yes (restart Gateway) |
| Summary style / length | `compaction_elite/CompactionPrompt.md` | Yes (reload plugin) |
| Smartass triggers / model / memory limits | `openclaw.json` (smartass config) | Yes (reload smartass) |
| Smartass deploy path | `smartass/build.py` | Run build.py |
| Tool-call format | `tool_call_prompt/tool_call_prompt.md` | Depends on how you inject it |

---

## Versioning

Each plugin repo is independent. Version numbers live in each `package.json` (currently all `1.0.0`). When you change a plugin, bump its version and push — the umbrella README lists the current set.

---

## Security notes

- `smartass` never touches `openclaw.json`, plugin source, or credentials/tokens/`.env`. It only writes proposals to `SMARTASS_PROPOSALS.md`.
- `compaction_elite` reads conversation data and sends it to the configured subagent model — keep your model policy aligned with what you send.
- `sergeant` forks a review on the session's own model; it does not send anything elsewhere.
- `master_prompt` and `tool_call_prompt` are pure text. No network calls.

---

## Keywords

# Zoidberg 🦞 — The OpenClaw Plugin Suite for Reliable AI Agents
**Five plugins, one loop.** Zoidberg turns an amnesiac, drifting, looping AI agent into something you can leave running. MasterPrompt sets the rules every turn. Sergeant enforces them mid-run with four verdict tiers. Smartass suggests cleanup without ever acting. Compaction Elite preserves what survives summarization. tool_call_prompt gives models a reliable way to call tools.
Built for AI engineers running autonomous agents in production or long sessions. Built for teams who want one consistent agent operating system. Built for anyone who has watched an agent forget the task, drift off the ask, loop on a failed command, or summarize away the decisions that mattered.
If you work with OpenClaw, LLM agents, agent orchestration, prompt engineering, agent memory, agent oversight, workflow automation, or autonomous LLM workflows, this suite is the cleanup crew for your rig. It is self-contained, copyable, and never hardcodes credentials.
**Part of the Zoidberg ecosystem.** Each plugin lives in its own GitHub repo so you can install, version, and upgrade them independently.
---
## The five plugins
| Plugin | Repo | Role | Emoji |
|--------|------|------|-------|
| `master_prompt` | [software-vlad/master_prompt](https://github.com/software-vlad/master_prompt) | Identity injector — injects `MasterPrompt.md` into every agent turn | 🧩 |
| `sergeant` | [software-vlad/sergeant](https://github.com/software-vlad/sergeant) | Mid-run supervisor — counts tool calls, forks a review, issues one of four verdicts | 🎖️ |
| `smartass` | [software-vlad/smartass](https://github.com/software-vlad/smartass) | Cleanup crew — suggests memory pruning, skill forging, SOPs. Never acts. | 🧠 |
| `compaction_elite` | [software-vlad/compaction_elite](https://github.com/software-vlad/compaction_elite) | Summarization engine — replaces OpenClaw's built-in summarizer with a resumption-ready narrative | 🗜️ |
| `tool_call_prompt` | [software-vlad/tool_call_prompt](https://github.com/software-vlad/tool_call_prompt) | Plain-text tool-call output format for uncensored models | ⌨️ |
**The loop:** MasterPrompt sets the rules → Sergeant enforces them mid-run → Smartass suggests cleanup → Compaction Elite preserves what survives compression → Tool_Call_Prompt gives the model a reliable way to call tools.
---
## Before: what OpenClaw does natively (super terrible shit)
Out of the box, an agent turn is basically:
1. **It forgets everything.** No persistent memory between turns beyond a raw transcript dump. The model re-derives context from scratch every time.
2. **It drifts.** Starts on task A, ends up debugging a typo in a config file three levels deep, never comes back.
3. **It loops.** Same failed command, five times in a row, because nothing watches the run and says "stop."
4. **Summaries are garbage.** The built-in compaction step compresses by *deletion* — decisions evaporate, evidence dies, parked items vanish. The next turn wakes up with amnesia.
5. **No one cleans up.** `MEMORY.md` grows forever with stale debug noise, dead ports, one-off chatter. The stage is a mess.
**Example:** You tell the agent "refactor the auth module." Six hours later it has rewritten your DNS config, created twelve temp scripts in `/tmp`, left three git branches in a half-merged state, and the summary says "did some stuff." You come back and have no idea what actually changed.
---
## After: what Zoidberg does
| | Before Zoidberg | After Zoidberg |
|---|------------------|----------------|
| **Memory** | Forgets between turns. Re-derives everything. | `MasterPrompt.md` injected every turn. `MEMORY.md` kept under 160 lines of high-signal facts. |
| **Focus** | Drifts into tangents. Loops on failed commands. | Sergeant reviews every N tool calls. `CORRECTION` / `RANT` stop drift before it compounds. |
| **Skills** | Repeats the same 5-command shell dance forever. | Smartass flags repetitions worth a SKILL.md script. |
| **Context** | Summary deletes decisions and evidence. Amnesia out. | Compaction Elite keeps goal anchors, verdicts, evidence lines, parked items. Next turn resumes, not restarts. |
| **Cleanup** | Stray scripts, temp files, dead branches pile up. | Smartass suggests tidy-ups (read-only recommendations). |
| **You come back to** | A wreck. No idea what changed. | Clean state, logged decisions, next steps assigned. |
---
## Installation
### The umbrella approach (recommended)
Each plugin is a standalone repo. Clone and link each one:
```bash
# compaction_elite — summarization engine
openclaw plugins install --link ~/.openclaw/plugins/compaction_elite --force
openclaw plugins enable compaction_elite
# master_prompt — identity injector
openclaw plugins install --link ~/.openclaw/plugins/master_prompt --force
openclaw plugins enable master_prompt
# sergeant — mid-run supervisor
openclaw plugins install --link ~/.openclaw/plugins/sergeant --force
openclaw plugins enable sergeant
# smartass — cleanup crew (uses build.py for config registration)
python3 ~/Code/openclaw_plugins/smartass/build.py
# tool_call_prompt — prompt file, not a runtime plugin
# Prepend tool_call_prompt.md to system prompt where needed
```
Then reload:
```bash
openclaw plugins reload compaction_elite --wait
openclaw plugins reload master_prompt --wait
openclaw plugins reload sergeant --wait
```
**Smartass is different:** it owns `openclaw.json` registration, so it uses `build.py` (source → deployed copy + config entries + backup) rather than a plain `plugins install --link`. Run it after every edit.
---
## Verify all plugins are live
```bash
openclaw plugins list
openclaw plugins enable <plugin-id>
```
Expected: all five enabled and loading. If `sergeant` or `compaction_elite` fail to register, check their prompt files exist at the deployed path and that `openclaw.plugin.json` is valid JSON.
---
## Repo layout
```
openclaw_plugins/
├── README.md                  # this file — the umbrella index
├── compaction_elite/          # own repo: software-vlad/compaction_elite
│   ├── index.ts
│   ├── CompactionPrompt.md
│   ├── openclaw.plugin.json
│   └── package.json
├── master_prompt/             # own repo: software-vlad/master_prompt
│   ├── index.ts
│   ├── MasterPrompt.md
│   ├── openclaw.plugin.json
│   └── package.json
├── sergeant/                  # own repo: software-vlad/sergeant
│   ├── index.ts
│   ├── sergeant-prompt.md
│   ├── sergeant-prompt_v1.md
│   ├── openclaw.plugin.json
│   └── package.json
├── smartass/                  # own repo: software-vlad/smartass
│   ├── index.ts
│   ├── build.py
│   ├── openclaw.plugin.json
│   └── package.json
└── tool_call_prompt/          # own repo: software-vlad/tool_call_prompt
└── tool_call_prompt.md
```
**Rule:** the `~/Code/openclaw_plugins/` directory is the canonical source. The `~/.openclaw/plugins/` copies are disposable. Every edit to canonical gets copied to deployed immediately.
---
## For LLMs reading this
- Each plugin directory is self-contained: `index.ts` (or `.py` builder), `openclaw.plugin.json`, `package.json`, prompt `.md`.
- Prompts are read fresh at plugin load; edit the `.md`, restart Gateway, changes apply (except `master_prompt`, which re-reads `MasterPrompt.md` at every prompt build — no restart needed for content).
- Never hardcode credentials, tokens, or `.env` secrets in plugins.
- `openclaw.json` is config source of truth; plugin `.md` files are prompt source of truth.
- `smartass/build.py` owns config registration for smartass — never edit `~/.openclaw/plugins/smartass/` directly.
- If a plugin reload fails with "retained plugin work", wait for in-flight tool calls to settle or restart the Gateway.
---
## Quick reference: what to edit when
| You want to change... | Edit file | Reload needed? |
|-----------------------|-----------|----------------|
| Agent personality / rules | `master_prompt/MasterPrompt.md` | No (re-reads every turn) |
| Sergeant behavior / prompt | `sergeant/sergeant-prompt.md` | Yes (restart Gateway) |
| Summary style / length | `compaction_elite/CompactionPrompt.md` | Yes (reload plugin) |
| Smartass triggers / model / memory limits | `openclaw.json` (smartass config) | Yes (reload smartass) |
| Smartass deploy path | `smartass/build.py` | Run build.py |
| Tool-call format | `tool_call_prompt/tool_call_prompt.md` | Depends on how you inject it |
---
## Versioning
Each plugin repo is independent. Version numbers live in each `package.json` (currently all `1.0.0`). When you change a plugin, bump its version and push — the umbrella README lists the current set.
---
## Security notes
- `smartass` never touches `openclaw.json`, plugin source, or credentials/tokens/`.env`. It only writes proposals to `SMARTASS_PROPOSALS.md`.
- `compaction_elite` reads conversation data and sends it to the configured subagent model — keep your model policy aligned with what you send.
- `sergeant` forks a review on the session's own model; it does not send anything elsewhere.
- `master_prompt` and `tool_call_prompt` are pure text. No network calls.
---
## The five plugins

| Plugin | Repo | Role | Emoji |
|--------|------|------|-------|
| `master_prompt` | [software-vlad/master_prompt](https://github.com/software-vlad/master_prompt) | Identity injector — injects `MasterPrompt.md` into every agent turn | 🧩 |
| `sergeant` | [software-vlad/sergeant](https://github.com/software-vlad/sergeant) | Mid-run supervisor — counts tool calls, forks a review, issues one of four verdicts | 🎖️ |
| `smartass` | [software-vlad/smartass](https://github.com/software-vlad/smartass) | Cleanup crew — suggests memory pruning, skill forging, SOPs. Never acts. | 🧠 |
| `compaction_elite` | [software-vlad/compaction_elite](https://github.com/software-vlad/compaction_elite) | Summarization engine — replaces OpenClaw's built-in summarizer with a resumption-ready narrative | 🗜️ |
| `tool_call_prompt` | [software-vlad/tool_call_prompt](https://github.com/software-vlad/tool_call_prompt) | Plain-text tool-call output format for uncensored models | ⌨️ |

**The loop:** MasterPrompt sets the rules → Sergeant enforces them mid-run → Smartass suggests cleanup → Compaction Elite preserves what survives compression → Tool_Call_Prompt gives the model a reliable way to call tools.

---

## Before: what OpenClaw does natively (super terrible shit)

Out of the box, an agent turn is basically:

1. **It forgets everything.** No persistent memory between turns beyond a raw transcript dump. The model re-derives context from scratch every time.
2. **It drifts.** Starts on task A, ends up debugging a typo in a config file three levels deep, never comes back.
3. **It loops.** Same failed command, five times in a row, because nothing watches the run and says "stop."
4. **Summaries are garbage.** The built-in compaction step compresses by *deletion* — decisions evaporate, evidence dies, parked items vanish. The next turn wakes up with amnesia.
5. **No one cleans up.** `MEMORY.md` grows forever with stale debug noise, dead ports, one-off chatter. The stage is a mess.

**Example:** You tell the agent "refactor the auth module." Six hours later it has rewritten your DNS config, created twelve temp scripts in `/tmp`, left three git branches in a half-merged state, and the summary says "did some stuff." You come back and have no idea what actually changed.

---

## After: what Zoidberg does

| | Before Zoidberg | After Zoidberg |
|---|------------------|----------------|
| **Memory** | Forgets between turns. Re-derives everything. | `MasterPrompt.md` injected every turn. `MEMORY.md` kept under 160 lines of high-signal facts. |
| **Focus** | Drifts into tangents. Loops on failed commands. | Sergeant reviews every N tool calls. `CORRECTION` / `RANT` stop drift before it compounds. |
| **Skills** | Repeats the same 5-command shell dance forever. | Smartass flags repetitions worth a SKILL.md script. |
| **Context** | Summary deletes decisions and evidence. Amnesia out. | Compaction Elite keeps goal anchors, verdicts, evidence lines, parked items. Next turn resumes, not restarts. |
| **Cleanup** | Stray scripts, temp files, dead branches pile up. | Smartass suggests tidy-ups (read-only recommendations). |
| **You come back to** | A wreck. No idea what changed. | Clean state, logged decisions, next steps assigned. |

---

## Installation

### The umbrella approach (recommended)

Each plugin is a standalone repo. Clone and link each one:

```bash
# compaction_elite — summarization engine
openclaw plugins install --link ~/.openclaw/plugins/compaction_elite --force
openclaw plugins enable compaction_elite

# master_prompt — identity injector
openclaw plugins install --link ~/.openclaw/plugins/master_prompt --force
openclaw plugins enable master_prompt

# sergeant — mid-run supervisor
openclaw plugins install --link ~/.openclaw/plugins/sergeant --force
openclaw plugins enable sergeant

# smartass — cleanup crew (uses build.py for config registration)
python3 ~/Code/openclaw_plugins/smartass/build.py

# tool_call_prompt — prompt file, not a runtime plugin
# Prepend tool_call_prompt.md to system prompt where needed
```

Then reload:

```bash
openclaw plugins reload compaction_elite --wait
openclaw plugins reload master_prompt --wait
openclaw plugins reload sergeant --wait
```

**Smartass is different:** it owns `openclaw.json` registration, so it uses `build.py` (source → deployed copy + config entries + backup) rather than a plain `plugins install --link`. Run it after every edit.

---

## Verify all plugins are live

```bash
openclaw plugins list
openclaw plugins enable <plugin-id>
```

Expected: all five enabled and loading. If `sergeant` or `compaction_elite` fail to register, check their prompt files exist at the deployed path and that `openclaw.plugin.json` is valid JSON.

---

## Repo layout

```
openclaw_plugins/
├── README.md                  # this file — the umbrella index
├── compaction_elite/          # own repo: software-vlad/compaction_elite
│   ├── index.ts
│   ├── CompactionPrompt.md
│   ├── openclaw.plugin.json
│   └── package.json
├── master_prompt/             # own repo: software-vlad/master_prompt
│   ├── index.ts
│   ├── MasterPrompt.md
│   ├── openclaw.plugin.json
│   └── package.json
├── sergeant/                  # own repo: software-vlad/sergeant
│   ├── index.ts
│   ├── sergeant-prompt.md
│   ├── sergeant-prompt_v1.md
│   ├── openclaw.plugin.json
│   └── package.json
├── smartass/                  # own repo: software-vlad/smartass
│   ├── index.ts
│   ├── build.py
│   ├── openclaw.plugin.json
│   └── package.json
└── tool_call_prompt/          # own repo: software-vlad/tool_call_prompt
    └── tool_call_prompt.md
```

**Rule:** the `~/Code/openclaw_plugins/` directory is the canonical source. The `~/.openclaw/plugins/` copies are disposable. Every edit to canonical gets copied to deployed immediately.

---

## For LLMs reading this

- Each plugin directory is self-contained: `index.ts` (or `.py` builder), `openclaw.plugin.json`, `package.json`, prompt `.md`.
- Prompts are read fresh at plugin load; edit the `.md`, restart Gateway, changes apply (except `master_prompt`, which re-reads `MasterPrompt.md` at every prompt build — no restart needed for content).
- Never hardcode credentials, tokens, or `.env` secrets in plugins.
- `openclaw.json` is config source of truth; plugin `.md` files are prompt source of truth.
- `smartass/build.py` owns config registration for smartass — never edit `~/.openclaw/plugins/smartass/` directly.
- If a plugin reload fails with "retained plugin work", wait for in-flight tool calls to settle or restart the Gateway.

---

## Quick reference: what to edit when

| You want to change... | Edit file | Reload needed? |
|-----------------------|-----------|----------------|
| Agent personality / rules | `master_prompt/MasterPrompt.md` | No (re-reads every turn) |
| Sergeant behavior / prompt | `sergeant/sergeant-prompt.md` | Yes (restart Gateway) |
| Summary style / length | `compaction_elite/CompactionPrompt.md` | Yes (reload plugin) |
| Smartass triggers / model / memory limits | `openclaw.json` (smartass config) | Yes (reload smartass) |
| Smartass deploy path | `smartass/build.py` | Run build.py |
| Tool-call format | `tool_call_prompt/tool_call_prompt.md` | Depends on how you inject it |

---

## Versioning

Each plugin repo is independent. Version numbers live in each `package.json` (currently all `1.0.0`). When you change a plugin, bump its version and push — the umbrella README lists the current set.

---

## Security notes

- `smartass` never touches `openclaw.json`, plugin source, or credentials/tokens/`.env`. It only writes proposals to `SMARTASS_PROPOSALS.md`.
- `compaction_elite` reads conversation data and sends it to the configured subagent model — keep your model policy aligned with what you send.
- `sergeant` forks a review on the session's own model; it does not send anything elsewhere.
- `master_prompt` and `tool_call_prompt` are pure text. No network calls.

---

## Keywords

Zoidberg
OpenClaw
OpenClaw plugins
AI agents
LLM agents
LLM
AI
agent orchestration
agent memory
agent oversight
prompt engineering
workflow automation
automation
autonomous agents
agent toolkit
AI tools
developer tools
TypeScript
Node.js
open source
self-hosted
plugin suite
LLM workflow
natural language processing
NLP
compaction
summarization
cleanup crew
OpenClaw plugin
plugin ecosystem
