Claude Code reads this file. The guide for every coding agent in this repo is AGENTS.md, imported below.

@AGENTS.md

## Working style

Andrej Karpathy's guidelines against common LLM coding mistakes, adapted from
[forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills). They favour
caution over speed: for a typo or an obvious one-liner, use judgment.

### Think before coding

- State your assumptions before you change code. When a request reads two ways, name both and ask.
- When something is unclear, stop and say what. When a simpler approach exists, say so and push back.

### Simplicity first

- Write the minimum code that solves the request. The hardware and APK limits in AGENTS.md make every line,
  class and dependency a cost.
- Build only what was asked. The off-by-default switch AGENTS.md asks for is the one knob a feature gets: one
  implementation, one caller, failure handling only for states that can happen.
- If 200 lines could be 50, rewrite it as 50.

### Surgical changes

- Every changed line traces to the request. Match the style of the file you are in.
- Leave adjacent code, comments and formatting as they are. Remove only the imports, variables and functions
  your own change orphaned.
- List shortcomings you spot outside the task at the end; with the person's OK, file each as an issue
  (`docs/agents/issue-tracker.md`).

### Goal-driven execution

- Turn each task into a check that goes red, then green: a bug gets a failing test first (`tests/` for tools,
  `launcher/app/src/test/` for launcher logic); a refactor keeps the tests green before and after.
- For multi-step work, state a short plan with a check on each step.
- Done means the "Before opening a PR" checks in AGENTS.md pass, plus a real-TV screenshot for anything on screen.

## Commits

- One short title line, `area: what changed` as in AGENTS.md. Add a body sentence only when the title can't
  carry the why.
- The person is the sole author: leave out any `Co-Authored-By` trailer or other Claude/AI attribution.

## Agent skills

### Issue tracker

GitHub Issues on the fork `Nikhilesh212/cleanmytv`, via `gh -R Nikhilesh212/cleanmytv`; never upstream `Gathin23/cleanyourtv`. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default roles, each label string equal to its role name (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root, created lazily. See `docs/agents/domain.md`.
