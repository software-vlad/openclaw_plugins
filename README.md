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
