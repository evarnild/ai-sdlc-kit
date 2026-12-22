# AI-native SDLC kit — user guide

This guide is for the person who owns a project built with the kit: the
human at the gates. It explains what the kit is, how a change moves from an
idea to `main`, what you decide at each step, and what the agents do on
your behalf.

Inside a project, three files hold the binding rules: `intents/README.md`,
`REVIEW-POLICY.md` and `CLAUDE.md`. If this guide and those files ever
disagree, the project files win.

---

## Contents

1. [The idea in one page](#1-the-idea-in-one-page)
2. [Install and create a project](#2-install-and-create-a-project)
3. [What's in a new project](#3-whats-in-a-new-project)
4. [Roles](#4-roles)
5. [The lifecycle, step by step](#5-the-lifecycle-step-by-step)
6. [Types: choosing the right path](#6-types-choosing-the-right-path)
7. [Gates and `metadata.yml`](#7-gates-and-metadatayml)
   - [Maintainers, computers and holders](#maintainers-computers-and-holders)
8. [`check:intent`: the type check](#8-checkintent-the-type-check)
   - [Dependencies: `blocked_by`](#dependencies-blocked_by)
   - [Architecture and the size budget](#architecture-and-the-size-budget)
9. [Review: tiers, passes, verdicts](#9-review-tiers-passes-verdicts)
   - [KonMari: tidying a reviewed change](#konmari-tidying-a-reviewed-change)
10. [Live checks](#10-live-checks)
11. [Merging](#11-merging)
12. [Parallel sessions](#12-parallel-sessions)
13. [Auto mode: `/auto`](#13-auto-mode-auto)
   - [Several at once: `/drain` and the inbox](#several-at-once-drain-and-the-inbox)
14. [The grid and the scan](#14-the-grid-and-the-scan)
15. [Your first intent: §1](#15-your-first-intent-1)
16. [A worked example](#16-a-worked-example)
17. [Everyday commands](#17-everyday-commands)
18. [FAQ and troubleshooting](#18-faq-and-troubleshooting)
19. [Glossary](#19-glossary)

---

## 1. The idea in one page

AI agents can write most of the code. What they can't do is decide **what
is worth building** or **take responsibility** for what ships. The kit
splits the work along that line:

- **Every change starts as an intent**, a short written statement of the
  problem and the outcome. Nothing is built without one.
- **Each stage leaves a file the next stage reads**:

  ```
  intent.md  →  spec.md  →  plan.md  →  code + tests  →  review.md  →  merge
  ```

  The chain is the audit trail: who asked for what, who approved it, and
  what was checked.
- **Humans sit at the gates.** You accept the intent, accept the spec,
  approve the plan, and approve the merge. Agents draft, build and review
  between the gates.
- **Effort matches risk.** A README typo takes the short path, and a change
  to how the product handles user data takes the long one. The **type** of
  a change and the **tier** of its review decide which.
- **Claims are checked, not trusted.** `npm run check:intent` verifies that
  the gates were passed before code arrived. The review re-runs everything
  itself and mutation-tests the changed lines.
- **The architecture is kept, not hoped for.** Written principles
  (`docs/architecture.md`), a per-file size budget, a review pass for
  placement and duplication, and a KonMari step that tidies each change
  before you approve it.
- **The steps can run on their own.** `/auto <id>` carries an accepted
  intent from spec to a merge-ready branch, stopping only for your
  decisions; `/drain` does that for every accepted intent; and `/spawn` runs
  several intents at once in their own worktrees.
- **Progress is measured.** `/grid` scores the project on six stages and
  five levels, and always reads throughput beside the revert rate.

There are no pull requests. Merges are local, and the review report is a
committed file. The kit is built for a solo owner or a small team working
with agents.

---

## 2. Install and create a project

### Requirements

- Node 22 or later, and git.
- Claude Code. Codex is optional; the kit ships agents for both.

### Install the skill (once)

```bash
git clone https://github.com/evarnild/ai-sdlc-kit ~/.claude/skills/new-sdlc-project
```

On Windows, use `%USERPROFILE%\.claude\skills\new-sdlc-project`. The folder
must be named `new-sdlc-project`.

### Create a project

In any Claude Code session:

```
/new-sdlc-project invoice-bot, Python + FastAPI, reads supplier invoices
```

Claude asks only for what's missing (usually just the name), then runs the
scaffold. You can also run it yourself:

```bash
node ~/.claude/skills/new-sdlc-project/scaffold.mjs invoice-bot \
  --parent ~/src \
  --description "Reads supplier invoices and drafts booking entries." \
  --stack "Python + FastAPI"
```

The scaffold:
- copies the kit;
- fills in the name, owner, date and path;
- writes you into `maintainers.yml` (see [Maintainers](#maintainers-computers-and-holders));
- runs `git init` on `main`;
- runs `npm run verify` (the kit's own tests, about two minutes);
- makes one commit.

It refuses to overwrite a folder that already exists.

| Flag | Meaning |
| --- | --- |
| `--parent <dir>` | where the project folder goes (default: the current directory) |
| `--description "..."` | one sentence for `README.md` and `CLAUDE.md` |
| `--stack "..."` | the intended stack; §1 confirms it |
| `--owner "..."` | name in the grid and skill metadata (default: `git config user.name`) |
| `--handle "..."` | your handle in `maintainers.yml` (default: the owner's first name, lowercased) |
| `--computer "..."` | this computer's label there (default: the host name) |
| `--no-codex` | leave out `.codex/agents/` and `AGENTS.md` |
| `--no-commit` | stage the files but don't commit |
| `--dry-run` | show what would be filled in, and create nothing |

### Then

Open a **new Claude Code session in the project folder**. The project's
skills (`/intent`, `/spec`, `/build-plan`, `/review`, `/konmari`, `/deliver`,
`/auto`, and the rest) and agents only load there. Then
start §1 (see [section 15](#15-your-first-intent-1)).

---

## 3. What's in a new project

```
CLAUDE.md            context for agents: commands, how work flows, architecture
AGENTS.md            the same for Codex
sdlc.md              the one-page process for you
OVERVIEW.md          a short snapshot you edit; the queue itself is generated
maintainers.yml      who may record gates: handle, hash of the git email, computers
REVIEW-POLICY.md     tiers, review passes, live checks, merge rules
intents/
  README.md          types, gates, who edits what
  _templates/        intent.md, spec.md, plan.md, review.md, metadata.yml
docs/architecture.md the architecture principles, Enforced or Judged; §1 fills in the layers
docs/sdlc-grid.md    where the project stands on the L0–L4 grid
scripts/             check-intent, blockers, size budget, queue, inbox, maintainers, hold, push-branch, deliver, drain, spawn, sessions, sdlc-scan, and their tests (Node only)
scripts/size-baseline.json  the line ceiling of every source file over 500 lines (empty at first)
.claude/skills/      /intent /spec /build-plan /review /live-check /konmari /deliver /spawn /sessions /auto /drain /grid
.claude/agents/      <name>-implementer, <name>-reviewer, <name>-konmari, <name>-live-checker
.claude/settings.json  hooks that log what each session is doing (for /sessions)
.codex/agents/       the same agents for Codex
package.json         npm scripts: verify, check:intent, size:baseline, queue, inbox, whoami, hold, push-branch, deliver, spawn, sessions, sdlc:scan, test:kit
```

The kit's scripts need no `npm install`. Your product's stack arrives with
§1, which extends `npm run verify` to build, lint and test it.

---

## 4. Roles

| Role | Who | Does | Never does |
| --- | --- | --- | --- |
| **Maintainer** (the owner) | you, and anyone else in `maintainers.yml` | accepts intents and specs, approves plans, live-check results and merges | — |
| **Coordinator** | the Claude Code session in the main checkout | runs the skills (`/intent`, `/spec`, `/build-plan`, `/review`, `/live-check`, `/konmari`, `/spawn`, `/sessions`, `/auto`, `/drain`, `/grid`); records a gate when you ask; pushes intent branches with `push-branch`; ships when you ask | merges, pushes `main` or records gates on its own initiative |
| **Spawned session** | a Claude Code session in an intent's worktree (`/spawn`) | the implementer for that one intent; may draft its missing spec or plan | merges, works on other intents |
| **Implementer** | the `<name>-implementer` agent, in its own branch or worktree | builds an approved plan, tests first; appends to `## Progress`; sets `status: in-review` | edits the plan, records gates (a subagent never does), touches `main`, merges, pushes anything but its own branch (through `npm run push-branch`) |
| **Reviewer** | the `<name>-reviewer` agent, called by `/review` | runs the passes, read-only; reports findings | modifies files (only `/review` writes `review.md` and `review-history.md`) |
| **KonMari agent** | the `<name>-konmari` agent (Opus), called by `/konmari` or `/auto` after a review reaches attest or escalate | tidies the intent's own diff: duplication, dead code, names; writes `konmari.md` | changes behaviour, a test assertion, the spec, the plan or a gate; adds a dependency; ships |
| **Live checker** | the `<name>-live-checker` agent, called by `/live-check` or `/auto` | runs the owed live check without having seen the diff; records evidence outside the repo | edits a tracked file, pushes, records a gate |

Two rules matter more than the rest:

1. **Never `git checkout` a branch in the main checkout.** It belongs to
   the coordinator, and another session may be working there.
   Implementation happens in worktrees.
2. **Agents act on outward or irreversible steps only when you ask, in the
   current conversation, for that change.** This covers merging, pushing,
   deleting a branch and removing a worktree. "Go ahead" in reply to a
   proposal counts. A standing instruction or a memory does not. The one
   exception is an intent's own branch, pushed through `npm run push-branch`:
   never forced, never `main`.

---

## 5. The lifecycle, step by step

```
 you               agents                         files
 ───               ──────                         ─────
 describe it  →    /intent drafts           →     intent.md, metadata.yml
 ACCEPT       ─────────────────────────────→     intent_accepted: <stamp>
                   spec drafted (features)  →     spec.md
 ACCEPT       ─────────────────────────────→     spec_accepted: <stamp>
                   plan drafted             →     plan.md
 APPROVE      ─────────────────────────────→     plan_approved: <stamp>
                   implementer builds       →     code, tests, ## Progress
                   /review                  →     review.md (verdict)
                   /konmari (tidy-up)       →     konmari.md, ## KonMari check
                   /live-check (if owed)    →     evidence, ## Live check result
 APPROVE IT   ─────────────────────────────→     live_checked: <stamp>  (if owed)
 MERGE        ─────────────────────────────→     merge commit, merged:, delivered:, status: done
```

### Step 1: Intent

Run `/intent` and describe what you want in your own words. A flag sets the
type: `--feature`, `--fix`, `--refactor`, `--adjust` or `--exp`.

```
/intent --fix the bot replies in English when the invoice is in German
```

The skill:
- takes the id from `npm run queue -- --next-id`;
- reads what already exists (`OVERVIEW.md`, the queue, earlier intents,
  `docs/`, and the code for a fix);
- asks **at most one round** of questions;
- creates `intents/<id>-<slug>/intent.md` and `metadata.yml`, with
  `blocked_by:` filled in when the intent cannot be built until another one
  is merged (see [Dependencies](#dependencies-blocked_by)).

There is no queue row to add: `npm run queue` is generated from the
`metadata.yml` files, and lists the intent once it is committed.

Anything it filled in without being told is listed under **Assumptions I
made**. Read that list.

**Your gate:** if the problem statement is right and the work is worth
doing, record `intent_accepted: <stamp>`. See
[section 7](#7-gates-and-metadatayml) for how.

What a good intent looks like:
- the **Problem** states a problem, not a solution;
- someone other than you could check the **Outcome**;
- the **Constraints** name the data, cost and autonomy limits that apply;
- a fix has a **reproduction** and names **the test that will fail first**.

### Step 2: Spec (features only)

`spec.md` decides **what** gets built. It opens with **Decisions**: the open
questions, each with options and a recommendation, and the weak points. Answer
those ("all recommended" is enough) and skim the rest:
- the sources that apply;
- numbered behaviours (B1, B2, …);
- the interpretations of anything ambiguous;
- the **acceptance criteria**, each mapped to a test or a live check;
- the non-functional points (boundaries, data, model use, autonomy);
- what is out of scope.

Run `/spec <id>`. It drafts the spec against current `main`, asks only
about the intent's open design questions, and stamps the file. Edit it until
it's right.

**Your gate:** `spec_accepted: <stamp>`.

### Step 3: Plan

`plan.md` decides **how** it will be built. It too opens with **Decisions**:
the gaps it found, each with a recommendation. Then:
- the goal and the risks;
- **Verified against the codebase**: every file and symbol the plan relies
  on, re-read on current `main`;
- **Where this goes**: the modules it touches, each new module with its
  one-sentence job, why there (against `docs/architecture.md`), and a
  `budget:` line for any big file that must grow past its ceiling (see
  [the size budget](#architecture-and-the-size-budget));
- small ordered subtasks;
- the test contract;
- the validation steps.

Run `/build-plan <id>`. It has no question round: a question at plan time
means the spec (or a fix's intent) is incomplete, so it stops and says so.

**Your gate:** `plan_approved: <stamp>`. No code before this. `check:intent`
fails a change whose code came first.

If the plan finds a hard prerequisite (this cannot be built correctly until
another intent is merged), it records it in `blocked_by:`.

If the plan turns out wrong mid-build, the implementer stops and reports.
You fix the plan and re-approve it; the build doesn't push through.

### Step 4: Build

Ask the coordinator to build it: "implement §4", or run `/spawn 4` to build
it in its own worktree alongside other work (see
[section 12](#12-parallel-sessions)). Either way the branch is
`<prefix>/<id>-<slug>`, and the approved plan goes to the implementer
agent. `/spawn` refuses while a `blocked_by` blocker hasn't merged. The
implementer:

- writes tests first (for a fix: a test that fails before the fix);
- commits early and often;
- fakes or records model calls and external APIs in tests, never calling
  them live;
- appends a dated entry to `plan.md` → `## Progress` per phase;
- finishes with `npm run verify` green, `check:intent` not failing, and
  `status: in-review`.

### Step 5: Review

Run `/review` (optionally `/review <branch>`) from the coordinator. It:
- runs `npm run verify` and `npm run check:intent`;
- decides the **tier**;
- runs the **ten passes**;
- writes `intents/<id>-<slug>/review.md` with a **verdict** and a
  **live-check** line.

See [section 9](#9-review-tiers-passes-verdicts).

| Verdict | Means | You do |
| --- | --- | --- |
| `rework` | something must change | the implementer fixes it, then `/review` again (round 2, 3, …) |
| `attest` | no findings that need rework | read the report; merge if you agree |
| `escalate` | the tier is Reviewed | read the report, including `## Read before approving`, then merge; read the diff only if the header says `diff-read: needed` |

### Step 5a: KonMari (feature, fix, refactor)

Once the review says `attest` or `escalate`, run `/konmari <id>` (`/auto`
runs it for you). A fresh agent tidies **this intent's own change**:
duplication inside the diff and with code it copies, dead code, names that
differ from their neighbours. Behaviour doesn't change. The coordinator
re-runs `verify`, `check:intent` and the mutants the review killed, and
reverts the tidy-up if anything fails. It is not a review round and never
stops the run. The live check and your reading then cover the tidied code.
See [KonMari](#konmari-tidying-a-reviewed-change).

### Step 6: Live check (when owed)

If the report says `live-check: owed`, run `/live-check <id>` (`/auto` does it
for you). A fresh agent does the steps and records evidence, and you get a
private page. Look at it, do any `owner only` steps, and say you approve;
`live_checked: <stamp>` is then recorded. See [section 10](#10-live-checks).

### Step 7: Merge

Commit `review.md` (and the `live_checked:` date) to the branch. Then run
`/deliver 4` (or `/deliver 4 --dry-run` to only ask "can it ship?"). Before
merging, it checks three things and refuses if any fails:
- the review covers exactly what is being merged (plus the KonMari commits
  `konmari.md` lists);
- `check:intent` passes;
- no live check is outstanding.

Then it:
1. merges with `--no-ff`;
2. runs `verify` on `main`;
3. sets `merged:`, `delivered:` and `status: done`;
4. pushes, if there is a remote;
5. removes the intent's worktree, its branch (also on `origin`) and its
   live-check evidence folder.

See [section 11](#11-merging).

---

## 6. Types: choosing the right path

| Type | Branch | Artefacts | Gates you record | Use for |
| --- | --- | --- | --- | --- |
| **feature** | `feat/<id>-<slug>` | intent, spec, plan | intent, spec, plan | new behaviour, a new integration, anything with a design question |
| **fix** | `fix/<id>-<slug>` | intent, plan | intent, plan | a live defect; it carries a test that fails first |
| **refactor** | `refactor/<id>-<slug>` | intent, plan | intent, plan | structure changes that hold behaviour constant |
| **adjustment** | `adjust/<id>-<slug>` | intent | intent | wording, README, config, constants: at most 5 files and 60 lines, no core code |
| **experiment** | `exp/<id>-<slug>` | intent | intent | throwaway probes such as a prompt trial or a model comparison; never merged into core code as-is |

**When in doubt, it's a feature.** The heavy path costs a little time; the
light path on the wrong change costs a defect.

Points to know:

- **Fixes link to their cause.** If an earlier intent introduced the
  defect, record `follows_up: <id>` in the fix's metadata. The scan uses it
  to count follow-ups per review tier, which shows whether reviews are
  catching enough. Set it only for a real cause.
- **Adjustments are kept honest.** If one grows past 5 files or 60 lines, or
  touches core code, `check:intent` reports a ROUTE. Re-declare it as a fix
  or a feature.
- **Refactors must not lose test lines.** Deleting lines from an existing
  test is a ROUTE: behaviour may have changed. A renamed test file triggers
  this too; say so in `review.md`.
- **Wrong after merge?** Revert and keep the original intent, or open a new
  forward-fix intent. Never rewrite a merged intent's folder.

---

## 7. Gates and `metadata.yml`

`metadata.yml` is a deliberately flat file. The kit parses it without a YAML
library.

```yaml
id: 4
slug: german-replies
holder: ada@desk         # the computer doing the work
type: fix
status: in-progress      # draft | accepted | in-progress | in-review | done | abandoned | deferred
title: Reply in the invoice's language
review_tier:             # empty = path table decides; set only to raise (attested | reviewed)
intent_accepted: 2026-10-20T08:12Z ada@desk
spec_accepted:           # feature only
plan_approved: 2026-10-21T14:05Z by-agent ada@desk
live_checked:            # only when review.md says live-check: owed
merged:
delivered:               # written by /deliver: when, and who asked
konmari:                 # empty, or skip (your words in a comment); not a gate
auto_authorized:         # /auto only; not a gate
auto_round:
auto_stopped:
follows_up: 2
links:
  - intents/2-intake
blocked_by:              # hard prerequisites; not a gate
  - 3    needs the language detector §3 adds
```

### The gates

| Gate | Meaning |
| --- | --- |
| `intent_accepted` | the work is worth doing, and the problem statement is right |
| `spec_accepted` | this is what we will build |
| `plan_approved` | this is how; no code before this |
| `live_checked` | I read the live-check result, did the owner-only steps, and approve it |
| (merge) | I read the report (at the Reviewed tier, the hunks it quotes) and take responsibility |

A gate counts **only when it holds a stamp**: the UTC time to the minute and
the person, `2026-10-20T08:12Z ada@desk` when you wrote it, or
`2026-10-20T08:12Z by-agent ada@desk` when an agent wrote it on your request.
The older `YYYY-MM-DD` and `YYYY-MM-DD by-agent` stay valid. `yes`, `TBD`, `~` and `approved`
don't count, and `check:intent` FAILs them.

### Who records a gate

**You do.** It's a one-line edit, and you can commit it with the rest.

You can also let an agent record it for you:
- you ask, in the current conversation, for **that gate on that intent**.
  "Accept §4's intent" or "approve the plan for §4" both work, and so does
  "yes" in reply to a message that proposed recording that gate (it covers
  every gate that message named, and nothing more);
- the agent writes the stamp with `by-agent` and your name from
  `npm run whoami` (never from a message), and the commit
  subject says so, for example `§4: plan approved (recorded on the owner's
  request)`;
- a standing instruction, a memory, a `CLAUDE.local.md` brief or a request
  made in another session doesn't count. A subagent never records a gate:
  your request isn't in its conversation;
- `/auto <id>` is a request for exactly one gate, that intent's
  `plan_approved` (see [section 13](#13-auto-mode-auto)). `/drain` is the
  same request for every accepted, unmerged intent.

**`live_checked:` stays your decision.** An agent runs the steps, and that run
is the evidence; the gate is your approval of it.

Why so strict? A gate an agent records on autopilot drifts into a
formality. You end up approving things you haven't read, and later nobody
can tell which approvals were deliberate.

### Maintainers, computers and holders

`maintainers.yml` lists who may record gates, one line per git email:

```yaml
maintainers:
  - ada    sha256:<hash of the lowercased git email>    desk,laptop
```

- The address itself is never written. The hash is not a secret: someone who
  already knows the address can check it.
- Each clone names its own computer once: `git config <name>.computer desk`.
  The scaffold does this for the first clone. `npm run whoami` prints who the
  clone is, or what is missing.
- **To add a person or a computer**, run `npm run whoami -- --hash` in that
  clone and add the line it prints.
- **Any maintainer may record any gate**, in their own conversation. If another
  person holds the intent, the agent says so and asks for a yes first.
- **The holder** (`holder:` on `main`) is the `<handle>@<computer>` doing the
  work. `/intent`, `/spawn`, `/auto` and `npm run hold` write it, on `main` and
  never on a branch. `/spawn`, `/auto` and `/drain` leave alone an intent
  someone else holds.
- **To take an intent over**, ask for it on the computer that will do the work:
  `npm run hold -- <id>`. It commits the new holder on `main` and, when the
  intent has a branch, first brings that branch up to `origin`'s copy, writes
  the same line there and pushes it, so the other computer sees the handover.
  `npm run hold -- <id> --check` writes nothing and says whether the intent is
  yours, free or held by someone else.
- `npm run sdlc:scan` flags a gate, `holder:` or `delivered:` stamp whose
  person isn't in `maintainers.yml`.

---

## 8. `check:intent`: the type check

```bash
npm run check:intent              # working tree vs. main (includes uncommitted and untracked files)
npm run check:intent -- <branch>  # a branch, read from git; works from any checkout
npm run check:intent -- --base <ref>
```

It verifies that:
- the branch name carries an intent id, and its prefix matches the declared
  type;
- `intents/<id>-*/` holds the artefacts the type needs;
- the gates the type needs are recorded **before code changed**, by someone
  in `maintainers.yml`;
- the change's **shape** fits its type (adjustment size, a fix carrying a
  test, a refactor not deleting test lines, core code changing with tests);
- a live check the review says is owed has been recorded;
- every `blocked_by` blocker is merged on `main`, and the record names real
  intents;
- no budgeted file grew past its ceiling in `scripts/size-baseline.json`
  without a `budget:` line in the plan;
- `konmari:` is empty or `skip`;
- in branch mode, inside the branch's own checkout, `review.md`,
  `review-history.md` and `metadata.yml` have no uncommitted changes.

| Result | Exit | Meaning | What to do |
| --- | --- | --- | --- |
| **PASS** | 0 | all good | carry on |
| **ROUTE** | 2 | the declared type doesn't fit what arrived | re-declare the type (and add the missing artefacts), or explain in `review.md` why it's fine |
| **FAIL** | 1 | something blocks | fix what the error says |

What counts as **code**, **core code** and a **test** is defined at the top
of `scripts/intent-check-lib.mjs`:
- **test**: `*.test.*`, `*.spec.*`, `test_*.py`, `*_test.py`, `*_test.go`,
  and anything under `tests/`, `test/` or `__tests__/`;
- **code** (what the gates guard): anything outside `intents/` and `docs/`
  that isn't markdown or a test. A test written before the plan is approved
  is harmless; a config file is not;
- **core code**: `src/` by default. §1 narrows it to the modules whose
  mistakes cost most.

### Dependencies: `blocked_by`

When one intent cannot be built correctly until another is merged, record
it in the waiting intent's `metadata.yml`, one blocker per line:

```yaml
blocked_by:
  - 13    its test checks the growth §13 adds
```

- **It is not a gate.** Any agent drafting or revising an intent, spec or
  plan writes it without your yes, and it never blocks recording a gate.
  Related work that doesn't block goes in `links:`.
- **A blocker is cleared** when `main`'s `metadata.yml` for it has a
  non-empty `merged:`, whatever its branch says.
- **It holds back building, not drafting.** Spec and plan can go ahead.
  `npm run spawn` refuses the intent, `/auto` stops before spawning with
  `auto_stopped: blocked by <n>`, and `check:intent` FAILs the branch.
- **A broken record fails too**: an id that exists nowhere, a non-numeric
  id, or the intent's own id.
- `npm run queue` shows `blocked by §14 (§13)`: the direct open blockers,
  then those reached through them. Cycles and broken records are listed
  under "Problems".
- There is no override flag. Editing `blocked_by` is the override.

### Architecture and the size budget

`docs/architecture.md` is the one place the project's architecture
principles are written. Each is marked:
- **Enforced**: a lint rule, a test or `check:intent` fails when it breaks;
- **Judged**: review pass 10 reads the plan's "Where this goes" section and
  the diff against it.

The kit ships generic principles (logic in the core, one source of truth,
no duplicated code, modules with one job, few dependencies, testable logic,
written-down decisions). The layers and what each may import are §1's to
fill in. A new layer, boundary or exception goes into the file, with its
reason, in the change that needs it.

**The size budget** keeps big files from growing unnoticed:
- a hand-written source file over **500 lines** gets a ceiling in
  `scripts/size-baseline.json`;
- a change may not grow a file past its ceiling, and a ceiling may rise by
  at most **50 lines per intent**, and only with a line in the plan's
  "Where this goes": `budget: src/core/engine.py +30: <reason>`;
- a change that shrinks a budgeted file lowers its ceiling in the same
  commit (`npm run size:baseline -- --write`). The ceiling never goes back
  up without a `budget:` line;
- an adjustment or experiment has no plan, so an over-budget one is a ROUTE.

Which files count is set at the top of `scripts/size-budget-lib.mjs`
(`BUDGETED`, `BUDGET_EXCLUDE`). The default covers source files in common
languages under `src/`, `scripts/`, `server/`, `tools/`, `lib/` and `app/`,
and leaves out tests, generated and vendored code. §1 narrows it to the
stack. The baseline starts empty (`{}`), so the budget applies from the
first file that crosses 500 lines.

---

## 9. Review: tiers, passes, verdicts

### Tiers: how hard you look

| Tier | You do | Typical paths |
| --- | --- | --- |
| **Automated** | merge once `verify` and `check:intent` are green | `intents/**`, `docs/**`, README wording |
| **Attested** | read the report, not the diff | most of `src/`, tests, scripts, build config |
| **Reviewed** | read the report, including the risky hunks it quotes; the diff only when `diff-read: needed` | the review policy itself, the kit's checker, agents, skills, hook settings, lint guardrails; anything that handles **model prompts, user-facing output sent without a human in between, credentials, or personal data** |

Three inputs decide the tier, in order:
1. **paths**: the highest tier any touched path asks for;
2. **the intent**: `review_tier:` can raise it;
3. **the report**: a CRITICAL or HIGH finding, or a relevant "Not checked"
   item, escalates it.

**Nothing lowers a tier automatically.** Only an edit to `REVIEW-POLICY.md`
can, and that edit is itself Reviewed-tier.

Attested is available only while the project has a meaningful test suite
run by `npm run verify`. Before §1 adds yours, any `src/` change is reviewed
as Reviewed.

**Approving means:** "I read what the checker did, I accept its scope
including the Not-checked list, and I take responsibility." That the AI
missed something is not a defence.

### The ten passes

| # | Pass | Asks |
| --- | --- | --- |
| 1 | Intent and plan match | does the diff do what the intent and plan say, and nothing more? |
| 2 | Type check | what does `check:intent` say? |
| 3 | Behaviour against the spec | is every acceptance criterion (or the fix's reproduction) met in code and tests? |
| 4 | **Mutation testing** | do the tests prove the behaviour, or only pass? |
| 5 | Conventions | do `CLAUDE.md`'s boundaries and conventions hold? |
| 6 | Numbers in prose | can every measurement in the docs be reproduced? |
| 7 | Documentation | do `README.md` and `CLAUDE.md` still describe what exists? |
| 8 | Guardrails and hygiene | lint, warning cap, dependencies justified, no secrets or user data committed, no unescaped input reaching a shell, SQL or HTML |
| 9 | Repository footguns | recurring bug classes specific to this project; this list grows from findings |
| 10 | **Architecture** | does the code sit in the right layer and module, against `docs/architecture.md` and the plan's "Where this goes"? Is anything duplicated? Does the KonMari record stay within its reach? |

**Pass 4, mutation testing**, matters most. For every changed line of
behaviour, the reviewer:
1. breaks the line on purpose (`>` to `>=`, a condition deleted, an early
   return);
2. runs the full suite;
3. records the result. If a test fails, the mutant is **killed**, which is
   good. If everything stays green, the mutant **survived**: no test guards
   that line, and that's a HIGH finding.

Mutations come from the diff, one per changed line, not from a mental list
of what the feature should do. The reviewer restores each file from a
backup and ends with a clean `git status`.

**Pass 10, architecture**, cites principles by number. A wrong layer, a
misplaced module or duplicated code is "Needs rework:". A real trade-off, a
new exception or a new layer is "Needs decision:", and once you decide it
goes into `docs/architecture.md`.

### Findings and severities

- **CRITICAL**: leaks data or credentials, sends something wrong to a user,
  or loses data.
- **HIGH**: wrong behaviour, or behaviour the tests don't prove (a surviving
  mutant).
- **MEDIUM**: correct but fragile, or misleading docs.
- **LOW**: stale docs, or something minor.

Findings are numbered (F1, F2, …). Each finding that needs rework says which kind: **"Needs rework:"** when the
spec, the plan or a test determines the fix, and **"Needs decision:"** when
the fix picks between behaviours or changes the spec or plan.

Style preferences are **nits**, not findings. They go in one line at the
end, or are left out.

### The report

`review.md` opens with three plain lines (what changed, the verdict in words,
what you do next), then a machine-readable header:

```
verdict: attest | escalate | rework
tier: automated | attested | reviewed
reviewed-commit: <hash>
round: <n>
run: auto | manual
sampled: no
live-check: owed | not-needed
diff-read: not-needed | needed — <reason>
```

Then what you need to decide: Findings, The change (in plain words), Read
before approving, Live check and Not checked. Below a `---` line comes the
evidence: Passes, Type check, Mutants, and Verified myself vs. taken on trust.

**Read before approving** replaces reading the diff. On the Reviewed tier it
quotes every risky hunk, says why each is right, and gives a second reading by
a fresh reviewer that hasn't seen the report. `diff-read: needed` is for the
rare change that can't be reviewed this way.

**Read the "Not checked" section.** It lists what the review could not
assess: behaviour that needs a live model, an external API, mutants it
couldn't run. An empty Not-checked section is almost always wrong. This
list is also the backlog for improving the harness.

`review.md` holds only the current round. Earlier rounds move to
`review-history.md`, with one line each left under `## Earlier rounds`.

### Against rubber-stamping

- **Sampling.** Every fifth approved manual change, and every third
  approved `/auto` change (attested and reviewed alike), is marked `sampled: yes`. After the merge, you
  read its full diff and say what you found; the coordinator records
  `sample-result:`. Anything you find that the review
  missed is a defect in the review: add a pass or a rule, or move the path
  to Reviewed.
- **Quality per tier.** The scan counts follow-up fixes and reverts per
  tier and per run kind (auto or manual). If attested changes need follow-ups more often than reviewed ones,
  the tier boundary is in the wrong place.
- **Time-to-approve is not measured.** Fast approval is not the goal.

### KonMari: tidying a reviewed change

Agents like to duplicate code. The KonMari step is the last of six steps
for AI-assisted work (align, test-build, tear-down, amend, check, KonMari):
once the change works and is reviewed, ask for a Marie-Kondo-style clean-up
of what was just written.

- **When.** After a review round reaches `attest` or `escalate`, for a
  feature, fix or refactor; `/auto` runs it, or you run `/konmari <id>`.
  Never for an adjustment or experiment. `konmari: skip` in `metadata.yml`
  (with your words in a comment) skips it for one intent.
- **Reach.** Only the lines the intent added or changed, existing code they
  duplicate, dead code the change left, and names or patterns that differ
  from their neighbours. A bigger cleanup it notices goes into the record
  as a proposed `refactor` intent.
- **Held constant.** No test assertion changed or case deleted, no new
  dependency, no lint suppression, no warning-cap rise, no file moved out of
  its layer. A ceiling in the size baseline may only go down.
- **Checked.** The coordinator re-runs `verify`, `check:intent` and every
  mutant the review killed on a changed file, and the reviewer reads only
  the tidy-up commits. A `## KonMari check` section is appended to
  `review.md`.
- **Discarded, never blocking.** If any check fails, the tidy-up commits
  are reverted (`outcome: discarded` with a `reason:` line) and the work
  goes on as if nothing had been tidied.
- **The record.** `intents/<id>-<slug>/konmari.md` holds `outcome: kept`,
  `discarded` or `nothing to tidy`, the tidy-up commits under
  `## Tidied` (and their reverts under `## Reverted`), what was looked at
  and left, and proposed refactors. `/deliver --dry-run` reports the outcome.
- **Not a review round.** `reviewed-commit` stays where it was; `/deliver`
  accepts the commits `konmari.md` lists after it, and no others.

---

## 10. Live checks

Some behaviour only shows when the thing runs: model output on real input,
a third-party API, a UI, a hook. A **live check** is a run by a fresh agent
that hasn't seen the diff, approved by you before the merge.

The review sets `live-check: owed` when any of these holds:
1. the diff touches a runtime path the project lists (§1 names the entry
   points, UI and integration adapters);
2. the diff touches `.claude/settings.json`, whose hooks run in every
   session;
3. a "Not checked" item is behaviour only a live run can show.

The report's `## Live check` section then gives you:

```
- owed: rule 3 — reply language depends on the live model
- steps:
  1. [agent] make run → paste fixtures/invoice-de.txt into the console → send
- you should see: the reply is in German and names the supplier
```

Each step carries a tag:
- `agent`: the agent does it and the evidence settles it;
- `agent, owner judges`: the agent records it and you judge how it looks or
  reads;
- `owner only`: something only you can do, such as an interactive Claude Code
  session, your own machine settings, or a real account.

`/live-check <id>` (which `/auto` runs) then:
1. launches the `<name>-live-checker` agent with the steps and the acceptance
   criteria, but not the diff, the plan or the review;
2. re-runs at least two steps itself; a mismatch stops;
3. turns a confirmed failure into a finding, which goes back to rework;
4. publishes a private page with the evidence, commits a small copy under
   `intents/<id>-<slug>/live-check/` (`result.md` and a few reduced
   screenshots, so a maintainer on another computer can read it too), and
   writes `result:` into `review.md`.

`result:` is `pass`, `fail`, or `pass pending owner` when the agent's steps
passed but an `owner only` or `agent, owner judges` step is still yours. If the
artifacts server isn't available, the page is a local HTML file in the
intent's `live-check/` folder instead. The agent's raw evidence lives outside
the repo, in `../<name>-wt/live-checks/`, and `/deliver` deletes it: copy
anything worth keeping into `docs/` first.

You look at the evidence, do the `owner only` steps and approve, for example by
saying "live check approved" in your `/deliver` message. Any maintainer may
approve it. If something is wrong, leave `live_checked:` empty and say what; it
goes back to rework. If the evidence for a judged step isn't enough, say so and
that step becomes `owner only`.

**The agent's run is evidence, never the gate.** `check:intent` fails until
your approval is recorded.

Once the project has an automated end-to-end suite, it may stand in for a
live check, but only when the check is owed by the path rule alone, a named
scenario covers the changed behaviour, the change is neither new nor
visual, and `/review` ran the suite itself and it passed.

---

## 11. Merging

Merges are local: there is no PR. You can merge yourself, or ask the
coordinator to: "merge §4". **Each request covers one change.**

Before merging, the coordinator checks the following, and refuses naming the
check that failed:

1. **The committed review covers what is being merged.**
   - The branch's committed `review.md` says `attest` or `escalate`.
   - Its `reviewed-commit` is an ancestor of the branch. A rebase since the
     review means a new round.
   - Every commit since the reviewed commit touches only that intent's
     `review.md`, `review-history.md`, `metadata.yml`, `konmari.md` or
     `live-check/` files, or is a KonMari tidy-up
     commit (or its revert) that `konmari.md` lists. A merge commit, or any
     other commit, blocks.
2. `npm run check:intent <branch>` reports PASS, or ROUTE with the reason
   stated in `review.md`.
3. No live check is outstanding.

Then it:
1. merges with `git merge --no-ff`;
2. runs `npm run verify` on `main`;
3. sets `merged: <hash>`, `delivered: <stamp>` and `status: done` in a
   bookkeeping commit;
4. pushes, if the repository has a remote;
5. removes the intent's worktree, deletes its branch (and `origin`'s copy, once
   its tip is in `main`) and its live-check evidence folder.

`/deliver <id>` does all of this as tested code (`npm run deliver`), stopping at
the first step that fails; re-running it resumes there. `/deliver <id>
--dry-run` changes nothing and reports what would happen. If you approve
the live-check result, say so in the same message ("live check approved,
/deliver 4"), and it records the gate with your words. A worktree folder something still holds
open is reported as "left for you": close it, then run
`npm run deliver -- <id> --cleanup`.

**Commit `review.md` and any `live_checked:` date to the branch first.** The
merge check reads the branch from git, so it can't see uncommitted files.

Anything that releases or deploys stays a separate human gate.

---

## 12. Parallel sessions

Several intents can run at once, each in its own git worktree with its own
Claude Code session. The session in the main checkout stays the
**coordinator**.

```bash
npm run spawn -- <id>           # worktree ../<name>-wt/<id>-<slug> on the intent's branch
npm run spawn -- <id> --remove  # after merge; refuses if unmerged, dirty or holding a link
npm run sessions                # every worktree: status, gates, ±main, dirty, session state
npm run queue                   # every intent by status (In flight, Queued, Shipped, Stopped)
npm run inbox                   # what waits on you, ranked, with the words that move it
```

`/spawn <id>` refuses an intent whose `blocked_by` blockers haven't merged
yet (see [Dependencies](#dependencies-blocked_by)). Otherwise it creates the
worktree, runs `npm run setup:worktree` if the
project defines one (§1 does, once the stack has dependencies), reserves a
port (5200 + id mod 100) and writes a `CLAUDE.local.md` brief there. If the
gate the type needs is already recorded, it also launches the implementer in
the background and offers `/review` when it finishes. Otherwise it hands
over: open `claude` in the worktree.

`/sessions` turns the table into what needs you now (a session waiting on a
permission prompt shows as `needs you`), what is ready for review, which
sessions are behind `main` and need a rebase, and what is stale. Hooks in
`.claude/settings.json` log each session's start, prompts (by length only,
never their text), turn ends and notifications to
`.git/<name>-sessions.jsonl`, which is never committed.

**Two computers.** With an `origin` remote, an intent's branch is pushed while
it is in progress: by `/spawn`, by the coordinator after each commit it makes
there, and by the implementer after each phase. The only way is `npm run
push-branch -- <id>`, which never forces and never touches `main`. `queue` and
`sessions` fetch first (`--no-fetch` skips that) and show the other computer's
intents as `elsewhere`. Without a remote, nothing is pushed.

Keep it to about three sessions at once: reviews and merges are serial, so
more mostly adds rebases.

---

## 13. Auto mode: `/auto`

`/auto <id>`, typed in the coordinator for an accepted intent, runs the
steps without a prompt between them: spec, plan, spawn, implement, review,
rework, for at most three review rounds. It ends at **"ready: `/deliver
<id>`"** and never ships.

- **What your message authorises:** recording that intent's
  `plan_approved` (as `by-agent`, with a comment naming your message), and
  nothing else. `spec_accepted`, `live_checked` and `/deliver` stay yours.
- **A feature stops once at the spec** for your `spec_accepted`; a yes
  continues the run.
- **The coordinator re-checks the review.** It re-runs `verify`,
  `check:intent` and every surviving mutant itself before writing
  `review.md`. Any mismatch stops the run.
- **It tidies before it stops.** An `attest` or `escalate` verdict first
  runs the KonMari step, so the live check and your reading cover the
  tidied code. It doesn't use a review round, and a failed tidy-up is
  reverted rather than stopping the run.
- **Rework or decision.** Each finding says "Needs rework:" (the spec, the
  plan or a test determines the fix) or "Needs decision:" (it picks between
  behaviours or changes the spec or plan). The first kind goes back to the
  implementer; the second stops the run for you.
- **It waits for blockers.** Spec and plan go ahead, but it stops before
  spawning while a `blocked_by` blocker is unmerged (`blocked by <n>`) or
  the record is broken; `/auto <id>` resumes once they are cleared.
- **It runs the live check** with a fresh agent, then stops for your approval
  with the page link and the result.
- **It stops** for your questions, a decision, an `escalate` verdict that says
  `diff-read: needed` (read the diff, then `/auto <id>` again), a spec or plan amendment, running
  out of rounds, an owed live check, a CRITICAL finding, a red it cannot
  trace, a re-check or live check mismatch, a rejected branch push, a plan that exists unapproved, a blocked ship
  dry-run, a worktree held by another session, or a fourth open session.
- **Every stop is visible.** It writes `auto_round` and `auto_stopped` into
  `metadata.yml`, and `npm run sessions` and `npm run queue` show
  `auto · r<n> · <reason>`. Closing the session pauses the run; `/auto
  <id>` in a new one resumes from the recorded round.
- **Sampling is tighter.** Reviews of auto runs say `run: auto`, and every
  third approved one gets a post-merge full read (every fifth for manual
  runs).

### Several at once: `/drain` and the inbox

`/drain` (or `/drain 4 7`) runs `/auto`'s steps for every accepted, unmerged
intent that can move, up to three at once, blockers first and one heavy step
at a time. Your message authorises `plan_approved` for the intents accepted at
that moment, and nothing else; one accepted later needs a new `/drain`.

Stops that need no answer from you resume on their own: a blocker that has
merged, a spec or live check whose gate you have since recorded, a closed
session. A ready intent gets one `/deliver --dry-run` per drain, and another
only after `main` moves.

It ends when nothing can move, with `npm run inbox`: every intent that waits on
you, why, and the words that move it. `npm run sessions` shows the same list
under "Waiting on you". One message may answer several:
"spec accepted 7, live check approved 4, /deliver 5". Words that name no id
authorise nothing.

It never merges or rebases on its own, and it skips intents another person
holds. A branch left behind `main` by a merge shows in the inbox as
`rebase <id>`, for you to ask for. The drain keeps no file of its own: a new
coordinator session picks up with `/drain`, from each `metadata.yml`.

---

## 14. The grid and the scan

`docs/sdlc-grid.md` scores the project on six stages:

| Stage | L1 · by hand | L2 · codified | L3 · triggered | L4 · closed loop |
| --- | --- | --- | --- | --- |
| Intent | intents written with an assistant, type declared, accepted | `/intent` produced it (stamped) | a report or monitor drafts the intent | intents drafted and ranked unattended |
| Design | `spec.md` by hand | `/spec` produced it (stamped) | accepting an intent fires the spec | specs unattended; only concerns reach you |
| Build | context file; plan approved before code | shared agents; hooks block unsafe actions | a spec fires plan generation | approved plans built unattended where checks carry it |
| Test | one-command verify; failing test first; security check | protected tests; eval suites | a change fires verification | verification repairs itself within limits |
| Deploy | written review policy; agentic review on every change | tiers applied automatically; gates as hooks | a verified change fires review | everything up to release unattended |
| Maintain | findings written as fix intents | scheduled evals or soak runs | a failure fires diagnosis | findings written back as intents |

A level counts only when its trace exists:
- **L2 requires a generated-by stamp.** Files a skill produced start with
  `<!-- generated-by: <project>/<skill>@<version> -->`. Keep the stamp when
  you edit such a file. The scan counts specs and plans made by `/spec` and
  `/build-plan` apart from hand-written ones.
- **L3 requires a trigger** (a hook or a schedule) with a run log.

Run `/grid` every few weeks, or at the start of each quarter. It:
- reads `npm run sdlc:scan` (agent-readiness, intents by type and status,
  stamps, verdicts, throughput, intent-reference rate, reverts, quality per
  tier);
- re-scores each stage;
- adds a dated row to the measures table;
- proposes **the two stages to move next**.

The rules it follows:
- never read throughput without the revert rate beside it;
- don't skip L1;
- don't automate a stage past the point where its output can be checked;
- if levels climb for two quarters while outcomes don't move, say so.

---

## 15. Your first intent: §1

A new project has no product code and an undecided (or tentative) stack.
§1 is the feature that sets the project up. Start it with:

```
/intent --feature choose the stack and build the project skeleton for <what it does>
```

By the time §1 merges, it should have:

1. **Picked the stack** and built a minimal skeleton that runs.
2. **Extended `npm run verify`** to build, lint and test the product, so
   there is still **one** command. Keep the kit's own tests in it.
3. **Added lint with a warning ratchet**, if you want guardrails such as
   file length, function length and complexity. Put the warnings under a
   cap (`--max-warnings N`, or your linter's equivalent) set at today's
   count. Lower the cap when warnings go away, and never raise it.
4. **Written `CLAUDE.md` → "Architecture"**: the modules, the boundary
   between pure tested logic and I/O, and the conventions worth knowing.
5. **Narrowed `CORE_CODE`** in `scripts/intent-check-lib.mjs` to the modules
   whose mistakes cost most.
6. **Named the live-check paths** in `REVIEW-POLICY.md` → "Live checks",
   rule 1: entry points, UI, integration adapters.
7. **Replaced the "by meaning" list** in the Reviewed tier with real paths:
   prompts, user-facing output, credential handling, personal data.
8. **Defined `npm run setup:worktree`** if a fresh worktree needs its
   dependencies installed (`npm ci`, `uv sync`, …) before `verify` passes,
   so `/spawn` can prepare one.
9. **Filled in `docs/architecture.md`**: the layers, what each may import,
   and which principles a lint rule or test enforces (prove each import
   rule fires with a test).
10. **Narrowed the size budget**: `BUDGETED` and `BUDGET_EXCLUDE` in
    `scripts/size-budget-lib.mjs` to the stack's source files (generated
    code excluded), then `npm run size:baseline -- --write`.

§1 changes the review policy and the checker, so it is a Reviewed-tier
change: read the hunks its report quotes.

---

## 16. A worked example

You notice the bot answers German invoices in English.

```
you   > /intent --fix the bot replies in English when the invoice is in German

claude  Created intents/4-reply-language/ (fix). The defect looks like it
        came from §2's prompt change, so I set follows_up: 2. The
        reproduction uses fixtures/invoice-de.txt, and the failing-first
        test is tests/test_reply.py::test_reply_matches_invoice_language.
        Assumptions: German only for now; other languages are out of scope.
        Next: accept the intent.

you   > accept §4's intent, then /build-plan 4

claude  Recorded intent_accepted: 2026-10-20T08:12Z by-agent ada@desk. Plan drafted
        in intents/4-reply-language/plan.md: 3 subtasks, the language
        detection in src/core/language.py, the prompt in
        src/prompts/reply.md. Note that the prompt path is Reviewed tier.

you   (read the plan, tweak a subtask)
you   > approve the plan for §4 and implement it

claude  Recorded plan_approved: 2026-10-20T09:30Z by-agent ada@desk. Branch fix/4-reply-language in a worktree;
        the implementer wrote the failing test first (red), then the fix
        (green). verify green, check:intent PASS, status: in-review.

you   > /review

claude  verdict: escalate · tier: reviewed (src/prompts/** is Reviewed).
        0 findings. 4 of 4 mutants killed. Not checked: the live model's
        output. live-check: owed. The prompt change is quoted under
        "Read before approving"; second reading: agrees.

you   > /live-check 4

claude  A fresh agent ran it: make run → fixtures/invoice-de.txt → a German
        reply naming the supplier. result: pass. I re-ran the step and got the
        same. Page: <link>. Approve it or tell me what is wrong.

you   (read the report and the page)
you   > live check approved, /deliver 4

claude  live_checked recorded with your words. Checks pass: review
        committed at the reviewed commit, check:intent PASS. Merged
        (a1b2c3d), verify green on main, metadata updated, worktree and
        branch removed. No remote, so nothing pushed.
```

---

## 17. Everyday commands

| Command | What it does |
| --- | --- |
| `/intent [--type] <text>` | draft an intent |
| `/spec <id>` | draft a feature's spec |
| `/build-plan <id>` | draft the plan |
| `/review [branch]` | run the review policy and write `review.md` |
| `/live-check <id>` | run an owed live check with a fresh agent and publish the evidence |
| `/konmari <id>` | tidy a reviewed change; reverted if any check fails |
| `/deliver <id> [--dry-run]` | merge a reviewed intent, bookkeep, push, clean up |
| `/spawn <id> [--remove]` | a worktree and a session for one intent |
| `/sessions` | what every session is doing, and what needs you |
| `/auto <id>` | spec → plan → build → review on its own, up to "ready: /deliver" |
| `/drain [<id> …]` | `/auto` for every accepted intent that can move |
| `/grid` | refresh `docs/sdlc-grid.md` |
| `npm run verify` | the one check before a change is done |
| `npm run queue [-- --next-id]` | every intent by status, generated from `metadata.yml` |
| `npm run inbox` | what waits on you, and the words that move it |
| `npm run whoami [-- --hash]` | who this clone is; `--hash` prints its `maintainers.yml` line |
| `npm run hold -- <id> [--check]` | take an intent over from another computer, or only report its holder |
| `npm run push-branch -- <id>` | push the intent's own branch |
| `npm run check:intent [-- <branch>]` | does this change match its intent (gates, shape, blockers, size budget)? |
| `npm run size:baseline [-- --write]` | measure the size budget; `--write` rewrites `scripts/size-baseline.json` |
| `npm run sdlc:scan [-- --since YYYY-MM-DD] [--json]` | the evidence for the grid |
| `npm run test:kit` | the kit's own tests |

Phrases the coordinator understands as explicit requests:
- "accept §N's intent", "accept the spec for §N", "approve the plan for §N"
- "implement §N"
- "review §N", or `/review`
- "/deliver N" (add "live check approved" when you approve its result)
- "/auto N", "/drain"

---

## 18. FAQ and troubleshooting

**`check:intent` says the branch "carries no intent id".**
You're on `main` or on a branch without `<prefix>/<id>-<slug>`. That is
expected on `main`. Work happens on intent branches.

**FAIL: "Code changed before the gate was passed".**
A gate the type needs is empty, and code already moved. Record the gate
if you really approve, or move the code off the branch until you do.

**ROUTE on a refactor that only renamed a test file.**
A rename shows as lines deleted from the old path. Say so in `review.md`;
a ROUTE with a stated reason can merge.

**FAIL: "review.md or metadata.yml has changes not committed".**
The merge check reads git, not your disk. Commit the report and the date
to the branch, then re-run.

**"This clone has no computer name", or "This git email is not in
maintainers.yml".**
Run `git config <name>.computer <label>`, or add the line that `npm run whoami
-- --hash` prints to `maintainers.yml`. A fresh clone needs this once.

**FAIL: "§N is blocked by §M, which is not merged into main".**
§M is in `blocked_by:`. Ship §M first, or, if it isn't really a hard
prerequisite, remove the line (related work belongs in `links:`).

**FAIL: "Size budget: … has N lines, over its ceiling".**
The change grew a big file. Move the new code somewhere it belongs, or add
`budget: <path> +<n>: <reason>` under the plan's "Where this goes" and raise
the ceiling in `scripts/size-baseline.json` by at most 50.

**`/deliver` refuses: "changed since the reviewed commit besides …".**
A commit arrived after the review that isn't the review, the metadata, the
live-check evidence or a KonMari commit listed in `konmari.md`. Run a new review round.

**`/spawn` or `/auto` refuses: "§N is held by …".**
Another computer (or person) holds it. If you mean to take it over, push any
unpushed work from that computer first, then ask for `npm run hold -- <id>` on
this one. `-- --check` only reports.

**The live check says `pass pending owner`.**
The agent's steps passed; a step only you can do, or one whose look you judge,
is still open. Do it from the page's instructions, then approve.

**`/review` says `rework`, but the only error is an owed live check.**
That one isn't rework: the live check is yours to approve. The review notes it
and carries on.

**The skills don't show up.**
Start Claude Code **in the project folder**. Project skills load from
`.claude/skills/` in the working directory.

**Can I skip the spec for a small feature?**
Make it an adjustment if it fits (at most 5 files and 60 lines, no core
code). Otherwise it's a feature, and the spec can be short. The gate is
about deciding, not about length.

**Can an agent merge or push for me automatically?**
No. Each merge, push, branch deletion or worktree removal needs your
explicit request, in the current conversation, for that change. The exception
is an intent's own branch, which `npm run push-branch` pushes. `/auto`
stops at "ready: `/deliver <id>`"; the ship is always your message.

**Where did `plan.md` go?**
Earlier versions of the kit had a hand-kept root `plan.md` holding the
queue. The queue is now generated from `metadata.yml` (`npm run queue`), so
it can't drift, and `OVERVIEW.md` holds the short snapshot.

**How do I change the rules?**
Edit `REVIEW-POLICY.md`, `intents/README.md` or the skills through an
intent of their own. Those paths are Reviewed tier. If you change a rule in
`scripts/intent-check-lib.mjs`, change the matching text in
`intents/README.md` in the same commit.

**Where do the kit's improvements come from?**
The kit was first built for [heraklios](https://github.com/evarnild/heraklios).
New projects get a frozen copy of the template at scaffold time. Updating
the skill (`git pull` in `~/.claude/skills/new-sdlc-project`) changes only
projects created afterwards.

---

## 19. Glossary

- **Intent**: a written statement of a problem and the outcome wanted.
  The unit of work, with id `§N`.
- **Type**: feature, fix, refactor, adjustment or experiment. Decides the
  artefacts and gates.
- **Gate**: a human decision recorded in `metadata.yml` as a time and a person
  (with `by-agent` when an agent wrote it on your request).
- **Coordinator**: the Claude Code session in the main checkout. It runs
  the skills, and is the only session that runs `/spawn`, `/review`,
  `/live-check`, `/auto` and `/drain`.
- **Queue**: the intents by status, generated by `npm run queue` from each
  `metadata.yml`. Nobody edits it.
- **Tier**: how much human reading a merge needs: Automated, Attested or
  Reviewed.
- **Verdict**: the review's conclusion: attest, escalate or rework.
- **ROUTE**: `check:intent`'s signal that the declared type doesn't fit
  the change.
- **Mutant, killed or survived**: a deliberately broken line, and whether
  the tests noticed.
- **Live check**: a fresh agent running the change for real before the merge,
  and your approval of its evidence.
- **Maintainer**: someone in `maintainers.yml`; may record any gate.
- **Holder**: the `<handle>@<computer>` doing an intent's work.
- **Inbox**: what waits on a maintainer, from `npm run inbox`.
- **Gate stamp**: the `<UTC time> [by-agent] <handle>@<computer>` value that
  records a gate.
- **Generated-by stamp**: the `generated-by` line that marks a skill-produced
  file (evidence for L2).
- **Live checker**: the `<name>-live-checker` agent that runs an owed live
  check without seeing the diff.
- **`elsewhere`**: an intent in progress on another computer, as `queue` and
  `sessions` show it, from its pushed branch.
- **Follow-up fix**: a fix intent whose `follows_up:` names the intent that
  caused the defect.
- **Core code**: the paths in `CORE_CODE` whose changes need tests and
  can't be adjustments.
- **Blocker**: an intent named in another's `blocked_by:`; it must be
  merged before the other is built.
- **Size budget**: the line ceiling, in `scripts/size-baseline.json`, of
  every source file over 500 lines.
- **Where this goes**: the plan section that places the change, against
  `docs/architecture.md`.
- **KonMari**: the tidy-up step after review; its record is `konmari.md`.
