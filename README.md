# prove-then-fix

A bug-fixing skill for coding agents that refuses to touch your code until it can **prove the bug
exists**, and refuses to call the job done until it can **prove the fix caused the green**.

Works on Claude Code, pi, OpenCode and Codex. Needs a shell and git, nothing else. No hooks, no
MCP, no plugin framework — one `SKILL.md` with a few reference files.

## The problem it solves

"Fix this bug" is a task with no check attached. The report describes symptoms; nothing stops an
agent from editing something plausible, running the suite, and declaring victory. Agents are
measurably good at tasks that come with a verifier and measurably bad at tasks that do not — and
a plain bug report is the second kind.

This skill turns the report into the first kind. Before any product code changes, the agent
builds a **reproduction**: something executable that fails while the bug exists and passes once
it is gone. A unit test, an e2e test, a shell script, a `curl` with an assertion — the format
does not matter, the exit code does. From then on the task has a check, and the rest of the
workflow is about making sure that check cannot be gamed.

## What happens when you run it

```
 you: /prove-then-fix https://github.com/acme/shop/issues/412

 P0  Understand     hypothesis "bug X, triggered by Y, observable as Z"; test baseline taken
 P1  Reproduce      repro written in .prove-then-fix/repro/, must fail for the RIGHT reason
 P2  Advisor gate   a second model tries to refute the repro; objections become experiments
 P3  Root cause     "cause at file:line, because …" — written before the first edit
 P4  Fix            minimal diff, repro frozen, at most 3 attempts
 P5  Verify         repro green unchanged · suite unchanged · fix removed → repro red again
 P6  Retain         keep the repro as a regression test, or explain why not
 P7  Report         commands, exit codes, hashes — no adjectives

     Cannot reproduce? → a dossier with every attempt and one or two precise questions,
                         instead of a guess.
```

Each phase writes its state to `.prove-then-fix/state.json`, so a new session picks up where the
last one stopped.

## Quick start

**Install once, for every harness** that reads the Agent Skills location:

```bash
git clone https://github.com/akholod/prove-then-fix ~/.agents/skills/prove-then-fix
ln -s ../../.agents/skills/prove-then-fix ~/.claude/skills/prove-then-fix   # Claude Code does not scan ~/.agents
```

pi, OpenCode and Codex discover `~/.agents/skills/` by themselves. Per-harness directories work
too (`~/.claude/skills`, `~/.pi/agent/skills`, `~/.config/opencode/skills`), as does
`npx skills add akholod/prove-then-fix`. Restart the agent after installing.

**Invoke it explicitly.** The skill never auto-triggers on "fix this": the full loop is deliberate
overhead, and you decide which bugs deserve it.

| Harness | Invocation |
| --- | --- |
| Claude Code | `/prove-then-fix <issue url, bug report or description>` |
| pi | `/skill:prove-then-fix <issue url, bug report or description>` |
| OpenCode | `/skills` → pick `prove-then-fix`, then type the bug after the `@prove-then-fix` mention |
| Codex | `$prove-then-fix <…>` or ask for the skill by name |

Give it whatever you have: an issue link, a pasted report, a Slack message, or one sentence like
*"the Save button stays disabled after editing the email field and tabbing away"*.

## What you get back

A fix in your working tree, and a report where every line is checkable:

```
verdict:        fixed
hypothesis:     Save stays disabled, triggered by blur on the email field, observable as
                button[type=submit] keeping the disabled attribute
root cause:     src/settings/Form.tsx:88 — dirty flag computed before the blur handler commits
repro:          .prove-then-fix/repro/settings-save.repro.ts · rung 3 playwright e2e · DETERMINISTIC
                npx playwright test -c .prove-then-fix/repro/playwright.config.ts · signature "toBeEnabled"
red:            exit 1 · signature matched · sha256 9f1c…
green:          exit 0 · same sha256
causality:      fix removed → signature back (yes) · fix.patch 1 file
baseline tests: pnpm test · scope full · new failures: none · adjacent entry points checked: /settings, PATCH /api/profile
attempts:       1 fix attempt across 1 iteration
retained:       moved to e2e/settings-save.spec.ts
prevention:     not needed — the regression test covers the only entry point
media:          media/before.mp4, media/after.mp4
diff:           src/settings/Form.tsx | 4 ++--
decisions:      used chromium only for the repro; full suite took 3m so not scoped
risks:          none open
```

Everything the agent produced along the way lives in one folder in the directory you invoked it
from (not inside a sub-repo, unless you say so), kept out of git through `.git/info/exclude`:

```
.prove-then-fix/
  state.json      phase, attempts, commands, repro file hashes, baseline ref
  baseline.txt    the project's test output before any change
  fix.patch       the product diff — replayed for the causality check and the "before" video
  repro/          the reproduction you can read, rerun, and keep
  media/          screenshots, before/after video (browser bugs)
  notes.md        iteration log, advisor answers, escalation dossier
```

Delete the folder when you are done with it, or keep it as the record of what was tried.

## When to use it — and when not

**Use it for** a bug report with symptoms and no test: wrong output, a crash, a regression, a
flaky failure, "it works on my machine". Anything where the question *"how do we know it is
fixed?"* has no answer yet.

**Skip it for** a typo, a compiler error, a lint failure, a feature request, a refactor. Those
already have a verifier, or need a different workflow. Your agent handles them fine without this.

## How it keeps the agent honest

Three rules do most of the work:

- **Red for the right reason.** Before running the repro, the agent writes down the exact failure
  it expects — a literal string that appears only when the described bug fires. A 404, a timeout,
  a missing fixture or "no tests found" also exit non-zero, and none of them count. The check is a
  `grep`, not a judgment call.
- **The repro is frozen once the fix starts.** Loosening an assertion to get green is the oldest
  trick there is. If the repro turns out to be wrong, the iteration fails: the fix is reverted and
  a new red is required. The attempt counter does not reset, so a "wrong" repro cannot buy more
  tries.
- **Green is not proof.** After the fix, the agent reverts it with `git apply -R`, reruns the
  untouched repro and expects the failure back; then it restores the fix. It also diffs the
  project's failing-test list against the baseline it took before touching anything. Both checks
  exist because agent-written repro tests pass 22–33% of patches that still break hidden tests.

Plus an **adversarial second opinion** on the reproduction itself (the advisor's only job is to
refute it; "looks good" carries no weight), a **three-attempt limit** before the agent stops and
asks a human, and an **escalation dossier** — attempts, eliminated hypotheses, what is missing,
monitoring to add — when a bug will not reproduce. A dead end written down is a result; a guessed
fix is not.

## What it needs

| | |
| --- | --- |
| **Required** | a shell, git |
| **Browser bugs** | Playwright in the project (route B) or `playwright-cli` (route A); without either, the visual part is skipped and the report says so |
| **Advisor** | pi/OpenCode: a read-only agent on another model; Claude Code: `codex exec` if installed; otherwise a clean-context subagent, otherwise the agent's own separate pass |
| **Video** | Playwright's recorder plus `ffmpeg` for the MP4; otherwise screenshots |
| **JSON in scripts** | `jq` if present, else `python3` or `grep` |

Every optional tool is probed in a way that cannot install anything, and the fallback is taken
silently.

## Browser bugs

When the project already has Playwright, the reproduction is an e2e test in the workspace with its
own config that inherits yours — one browser, headless, list reporter, no retries, no video on the
assertion run. Before/after videos for the PR are recorded afterwards in a separate slowed-down
run: the "before" against the reverted patch, the "after" with it restored, same data and same
viewport in both. Attaching them to the PR is yours to do; the files wait in `media/`.

Without Playwright, the agent drives the app by hand, inspects the real DOM rather than trusting
a snapshot, and still finishes with an assertion — a screenshot alone never counts as a
reproduction.

## Repository layout

| | |
| --- | --- |
| `SKILL.md` | the contract, the eight phases, the rationalisations to refuse |
| `references/repro-ladder.md` | reproduction formats ranked by strength, the "red for the right reason" checklist, pass-then-invert, flaky bugs, bisection |
| `references/browser.md` | app profile, workspace Playwright config, driving the browser by hand, before/after video |
| `references/advisor.md` | the adversarial prompt and the executor order per harness |
| `references/escalation.md` | the dossier and the structured question when a bug does not reproduce |
| `references/report.md` | `state.json` schema, baseline, causality check, the final report, retain-or-discard |
| `evals/evals.json` | test prompts for iterating on the skill |
| `docs/design.md` | design rationale and the research behind it (Russian) |

## Why it is built this way

Two measurements drove the design. Patches that pass an agent-written reproduction test still
break hidden tests 22–33% of the time, and iterating code until that test passes makes it *worse*
([Test Overfitting on SWE-bench](https://arxiv.org/abs/2511.16858)). Reproducing a bug and fixing
it are different tasks whose success does not correlate per sample
([SWT-Bench](https://arxiv.org/abs/2406.12952)). So the reproduction gets its own phase, its own
adversarial review, a freeze during the fix, and a causality check afterwards. The
pass-then-invert technique for hard-to-write failing tests comes from
[AssertFlip](https://arxiv.org/abs/2507.17542).

## License

MIT — see [LICENSE](LICENSE).
