# prove-then-fix

An agent skill for fixing bugs the verifiable way: **build a reproduction that fails while the bug
exists, fix with the reproduction frozen, then prove the fix** — repro green unchanged, existing
tests unchanged, and reverting the fix makes the repro red again. If the bug cannot be reproduced,
the agent escalates with a dossier instead of guessing.

Zero dependencies beyond a shell and git. Works on Claude Code, Codex, OpenCode and any harness
that reads `SKILL.md`. No hooks, no MCP, no plugin framework.

## Install

One clone serves every harness that reads the Agent Skills location:

```bash
git clone https://github.com/akholod/prove-then-fix ~/.agents/skills/prove-then-fix
ln -s ../../.agents/skills/prove-then-fix ~/.claude/skills/prove-then-fix   # Claude Code does not scan ~/.agents
```

pi, OpenCode and Codex discover `~/.agents/skills/` on their own. Per-harness directories work
too (`~/.claude/skills`, `~/.pi/agent/skills`, `~/.config/opencode/skills`; Codex's
`~/.codex/skills` is deprecated in favour of `~/.agents/skills`), as does
`npx skills add akholod/prove-then-fix`.

## Use

The skill does not auto-trigger on "fix this": the full reproduce → fix → prove loop is
deliberate overhead, and you decide when a bug deserves it. A typo or a compiler error does not; a
bug report with symptoms and no test does. Invoke it explicitly:

| Harness | Invocation |
| --- | --- |
| Claude Code | `/prove-then-fix <issue url, bug report or description>` |
| pi | `/skill:prove-then-fix <issue url, bug report or description>` |
| OpenCode | `/skills` → pick `prove-then-fix`, then type the bug after the `@prove-then-fix` mention |
| Codex | `$prove-then-fix <…>` or ask for the skill by name |

The agent works in `.prove-then-fix/` at the repo root (kept out of git via `.git/info/exclude`),
and ends with a report whose every line is a command, an exit code or a hash.

## Layout

| | |
| --- | --- |
| `SKILL.md` | the contract, the phases, the rationalisations to refuse |
| `references/repro-ladder.md` | ranked reproduction formats, the "red for the right reason" checklist, pass-then-invert, flaky bugs |
| `references/browser.md` | app profile, Playwright config in the workspace, driving the browser by hand, before/after video |
| `references/advisor.md` | the adversarial second opinion: prompt, executors (`codex exec` first), how to read the answer |
| `references/escalation.md` | the dossier and the structured question when a bug does not reproduce |
| `references/report.md` | `state.json` schema, the final report, the retain-or-discard rule |
| `docs/design.md` | design rationale and the research it draws on (Russian) |

## Why

Two measurements drove the design. Patches that pass an agent-written repro test still break hidden
tests 22–33% of the time, and iterating code until that test passes makes it worse
([Test Overfitting on SWE-bench](https://arxiv.org/abs/2511.16858)). Reproducing a bug and fixing it
are different tasks whose success does not correlate per sample
([SWT-Bench](https://arxiv.org/abs/2406.12952)). So the reproduction gets its own phase, its own
adversarial review, and a causality check after the fix.
