# ai-sdlc-kit

A Claude Code skill, `/new-sdlc-project`, that starts a new repository
already set up with an AI-native SDLC. Every change goes from an intent,
through spec and plan, to an agentic review and a human-approved merge. The
gates are recorded in files and enforced by a script.

**Read the [user guide](GUIDE.md)** for the whole process: roles, gates,
review tiers, mutation testing, live checks, merging, and a worked example.

The kit was first built for and battle-tested on
[heraklios](https://github.com/evarnild/heraklios), then made
stack-agnostic.

## What a new project gets

| Piece | What it does |
| --- | --- |
| `intents/` + templates | one folder per piece of work: `intent.md`, `spec.md`, `plan.md`, `review.md`, `metadata.yml` |
| five types | feature, fix, refactor, adjustment, experiment; each type decides which artefacts and gates apply |
| gates | `intent_accepted`, `spec_accepted`, `plan_approved`, `live_checked`, each stamped with the time and the person (`2026-12-21T10:42Z ada@desk`) |
| gate recording | you record a gate, or an agent does on your explicit request in the current conversation, marked `by-agent`; a subagent never does |
| `npm run check:intent` | fails a branch whose code arrived before its gates, an open `blocked_by` blocker, or a file grown past its size budget; routes a change whose shape doesn't fit its declared type |
| `npm run queue` | the intent queue, generated from every `metadata.yml` (on `main` and on unmerged branches); nobody edits it |
| `REVIEW-POLICY.md` | three review tiers (Automated, Attested, Reviewed), ten review passes including mutation testing and architecture, live checks, merge preconditions. You read the report, which quotes every risky hunk with a second reading, not the diff |
| `/intent`, `/spec`, `/build-plan` | draft the intent, the spec and the plan, each stamped by a versioned skill |
| `/review` | runs the review policy and writes `review.md`; findings say "Needs rework:" or "Needs decision:" |
| `/live-check` | a fresh agent that hasn't seen the diff runs an owed live check and records evidence; you approve the result |
| `maintainers.yml`, `npm run whoami`, `npm run hold` | who may record gates, from which computer, and which computer holds each intent; for one person on two computers, or a small team |
| `npm run push-branch` | the one push an agent may make: the intent's own branch, never forced, never `main`; `queue` and `sessions` then show work in progress on the other computer |
| `/deliver` (`npm run deliver`) | merges a reviewed intent: preconditions, `--no-ff`, verify, bookkeeping, push, worktree and branch removal; stops at the first failing step |
| `/spawn`, `/sessions` | one worktree and Claude Code session per intent, and a coordinator view of what every session is doing (fed by hooks) |
| `blocked_by` | one intent's hard prerequisites; `queue` shows the chain, `spawn` and `/auto` wait for them to merge |
| `docs/architecture.md` + size budget | numbered principles, *Enforced* or *Judged*; the plan's "Where this goes"; per-file line ceilings in `scripts/size-baseline.json` |
| `/konmari` | after an attest or escalate review, a fresh agent tidies the intent's own diff (duplication, dead code); the coordinator re-checks and reverts it if anything breaks |
| `/auto` | carries an accepted intent from spec to "ready: `/deliver`" without prompts between steps, stopping only for your decisions |
| `/drain`, `npm run inbox` | `/auto` for every accepted intent that can move, up to three at once, ending in one ranked list of what waits on you |
| `/grid` | scores the project on an L0–L4 grid |
| implementer, reviewer, KonMari and live-checker agents | for Claude Code (`.claude/agents/`) and Codex (`.codex/agents/`) |
| `npm run sdlc:scan` | the evidence behind the grid: intents, stamps, verdicts, throughput beside revert rate, quality per tier and run kind, sampling |
| `sdlc.md` | the step-by-step version for the human |

The kit itself needs only **Node 22 or later** and **git**: no `npm install`,
and its tests run on `node:test`. The product's stack is the first
intent's decision (§1), so the kit works for Python, TypeScript, Go or
anything else.

Merges are local by design (no PR ceremony). The review report is a
committed `review.md`.

## Install

```bash
git clone https://github.com/evarnild/ai-sdlc-kit ~/.claude/skills/new-sdlc-project
```

On Windows, the target is `%USERPROFILE%\.claude\skills\new-sdlc-project`.
The folder name must be `new-sdlc-project`, the skill's name.

## Use

In Claude Code:

```
/new-sdlc-project invoice-bot, Python + FastAPI, reads supplier invoices
```

Or run the script directly:

```bash
node ~/.claude/skills/new-sdlc-project/scaffold.mjs invoice-bot \
  --parent ~/src --description "Reads supplier invoices." --stack "Python + FastAPI"
```

| Flag | Default |
| --- | --- |
| `--parent <dir>` | the current directory |
| `--description "..."` | a placeholder that §1 replaces |
| `--stack "..."` | undecided; §1 chooses |
| `--owner "..."` | `git config user.name` |
| `--handle "..."` | the first maintainer's handle: the owner's first name, lowercased |
| `--computer "..."` | this computer's label in `maintainers.yml`: its host name |
| `--no-codex` | Codex agents and `AGENTS.md` included |
| `--no-commit` | one scaffold commit made |
| `--dry-run` | — |

The scaffold writes you into `maintainers.yml` as a handle, a computer label and
a SHA-256 hash of your git email. The address itself is never written, but
anyone who already knows it can check it against the hash.

Then open Claude Code **in the new folder** (its skills load there) and run
`/intent --feature` for §1, choosing the stack and building the skeleton.

## License

MIT
