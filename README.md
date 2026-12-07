# Agent Audit Kit

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Python](https://img.shields.io/badge/python-3.9%2B-green.svg)](README.md) [![Stdlib only](https://img.shields.io/badge/runtime-stdlib-brightgreen.svg)](README.md)

Two standalone checks for AI agents that modify themselves or run on a schedule — plus a self-check that proves the install actually works.

> One of a three-part chain: [agent-self-audit](https://github.com/mike22890/agent-self-audit) (is the guardrail actually used?) → **this one** (did a self-change get evidence, and is a scheduled agent silently failing?) → [agent-delivery-gate](https://github.com/mike22890/agent-delivery-gate) (is the deliverable real?).

**Proof, not promise.** Run this after cloning:

```
$ python scripts/selfcheck.py
[PASS] 独立导入: _h.HOME=<temp dir>
[PASS] cron 体检: exit=0, checks=1, red=0
[PASS] 缺证据拒绝: exit=2 (期望 2)
[PASS] 有探针放行: exit=0, 落账=True
[PASS] 清理测试账: 测试账目已删除

5 项，FAIL 0
```

Five PASS means the scripts are live in an isolated home, not broken or wired to nothing. If any fails, the install is broken — do not wire it into an agent.

Most "agent guardrail" packages ship a skill file you drop in and hope for the best. This one ships runnable commands with a `selfcheck` that fails loudly if the tools are broken or wired to nothing.

## Why

An agent that edits its own instructions, or runs jobs on a cron, fails in ways a normal program does not:

- A scheduled agent "succeeds" after a 429, an empty answer, or a skipped main task. Exit code 0 proves little.
- Self-improvement loops keep changes when a noisy score went up. That is uncontrolled multiple comparisons — the proposer gets all the attention, the acceptor is the silent weak point.
- Installing an audit tool and never running it is the same as not installing it.

This kit gives you one command for each, and one command that proves both work.

## Install

No dependencies. Python 3.9+. No network, no API key.

```bash
git clone https://github.com/mike22890/agent-audit-kit.git
cd agent-audit-kit
python scripts/selfcheck.py
```

Expected: five `PASS` lines, exit code 0. If you see `FAIL`, the install is broken — do not wire these into anything until it is green.

The scripts find the agent home in this order: `HERMES_HOME` env var → `%LOCALAPPDATA%\hermes` → `~/.hermes`. Override with `--home` on `selfcheck` to test against a throwaway directory.

## Tools

### `cron_watchdog.py` — catch silent scheduled-agent failures

Reads `cron/jobs.json` and `cron/executions.db`. Read-only; never edits cron config.

```bash
python scripts/cron_watchdog.py           # human-readable
python scripts/cron_watchdog.py --strict  # exit 1 if any RED
python scripts/cron_watchdog.py --json    # machine-readable
```

Five checks: job enabled but no execution record; never succeeded across multiple failures; failure rate over a recent window; schedule time already passed; no heartbeat configured (`monitor_script` / `monitor_url` empty).

Two details that matter:
- Failure rate uses the **last 10 runs**, not all history. Old quota failures from months ago should not mark a recovered job as broken today.
- Low-frequency jobs (monthly, biweekly) are judged on consecutive failures, not a ratio. Three runs with one failure is noise, not a disease.

A job whose first scheduled run has not arrived yet is reported as OK, not RED.

### `accept_gate.py` — a pre-commit gate for self-modification

An agent may propose changes to its own instructions. This gate decides whether a change is allowed to persist. It does not judge whether the change is good — it checks whether you brought evidence that could judge it.

Two kinds of evidence, either one accepted:

- `ab`: a paired A/B artifact (same scenario, with/without the change, positions swapped, blind judge, control pair).
- `probe`: a rerunnable command that outputs a comparable number or PASS/FAIL before and after.

```bash
python scripts/accept_gate.py --change "tighten stop rule" --evidence probe --probe "python tests/stop.py" --why "zero refusals is a failure mode"
python scripts/accept_gate.py --check   # who calls this gate? prints wiring status
```

Without evidence it exits 2 and refuses. With evidence it appends to `persona/accept-gate.jsonl`. `--check` prints honestly if nothing calls the gate — a script that exists but is never invoked is not a gate.

This is the acceptor half of a self-improvement loop. The proposer is usually not the bottleneck.

## What this does NOT do

- It does not fix persona drift, tone, or "the agent sounds like an assistant under load." That is a context-architecture problem; no gate fixes it.
- It does not install itself into any agent. Wire it to a cron or a hook yourself. `--check` tells you whether you did.
- It does not score whether a change helped. Pair it with a post-hoc verifier; a gate checks evidence presence, not truth.

## Design notes

- `cron_watchdog.py` exits 0 by default even with YELLOW findings, so it can run in a chain without breaking builds. `--strict` makes RED fatal.
- All findings carry a reason and a number, not a vibe.
- No hardcoded usernames, drive letters, or personal data anywhere in the source.
- The self-check runs in a temporary directory and deletes the test ledger it writes.

## License

MIT
