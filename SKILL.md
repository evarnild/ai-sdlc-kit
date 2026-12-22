---
name: new-sdlc-project
description: Create a new project with the AI-native SDLC kit (intents/ with types and gates, REVIEW-POLICY.md, sdlc.md, the /intent /spec /build-plan /review /live-check /konmari /deliver /spawn /sessions /auto /drain /grid skills, implementer, reviewer, KonMari and live-checker agents for Claude and Codex, maintainers.yml with named gates and holders, check:intent with blocked_by and a size budget, docs/architecture.md, a generated queue, sdlc:scan), git-initialised, verified and committed in one step. Use when the user wants to start a new project or repo "with the AI SDLC", "with intents and review gates", or "with the SDLC kit".
metadata:
  version: 0.5.0
  source: https://github.com/evarnild/ai-sdlc-kit
---

# Create a project with the AI-native SDLC

Everything is in this skill's folder (normally
`~/.claude/skills/new-sdlc-project/`):

- `scaffold.mjs` copies, fills, initialises git, verifies and commits. It
  needs Node 22 or later and git.
- `template/` is the kit, with `{{NAME}}`, `{{OWNER}}`, `{{DATE}}`,
  `{{PATH}}`, `{{DESCRIPTION}}` and `{{STACK_*}}` placeholders and
  `__NAME__` file names.

## 1. Get the inputs (one question round at most)

- **name** (required): kebab-case; it becomes the project folder. If the
  user didn't give one, ask; never invent one.
- **where** (optional): the parent folder. Default: the current working
  directory. If that is itself inside a git repository, ask where the
  project should go instead.
- **description** (optional): one sentence on what the project is. Use it
  only if the user said it; otherwise leave it out (the template says §1
  writes it).
- **stack** (optional): only if the user already named one (for example
  "Python + FastAPI"). Without it, §1 decides.
- **Codex agents**: included by default. Pass `--no-codex` only if the user
  says so.

Don't ask about anything else. The conventions are fixed: local merges,
committed `review.md`, a generated queue (no root `plan.md`). If the user gave everything in the
request, ask nothing.

## 2. Run it

```bash
node "<this skill's folder>/scaffold.mjs" <name> [--parent <dir>] \
  [--description "<one sentence>"] [--stack "<stack>"] [--no-codex]
```

Other flags:
- `--owner "<name>"` overrides the owner, which defaults to `git config
  user.name`;
- `--handle <h>` and `--computer <c>` name the first maintainer in
  `maintainers.yml` (defaults: the owner's first name, and the host name);
- `--dry-run` shows what would be filled;
- `--no-commit` skips the commit.

The script refuses if the folder already exists; never delete it to make
room. If `npm run verify` fails, the repo is left uncommitted. Report the
output; don't patch the template silently.

## 3. Report

Tell the user:
- the path and the commit hash;
- the test count from `verify` (it takes about two minutes);
- the `maintainer:` line, and that `maintainers.yml` holds a hash of their git
  email, never the address. If it says none, relay the fix it names;
- the next step: start a **new** Claude Code session in the project folder
  (its skills only load there), then run `/intent --feature` for §1 (stack
  and skeleton).

## Keeping the template current

The template is a frozen copy, last brought up to date with heraklios
`main` at `9a5fa08` (2026-12-21, after its §112). Its orchestrator UI, e2e
helpers and Unity scripts stay out: they need the Agent SDK, a browser or a
game engine. `/drain` runs three intents at once, not heraklios's five. Port an improvement to the kit into
`template/` deliberately:
- merge three ways (`git merge-file`) from that heraklios commit, so the kit's
  stack-neutral wording survives, then update the commit above;
- keep the placeholders;
- run `node scaffold.mjs tmp-check --parent <a temp dir>` to prove the
  template still verifies, then delete that folder;
- bump `version` above, and the version and stamps of each skill you changed.
