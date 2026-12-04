# State, baseline, causality, report

## `state.json`

Written at the end of every phase. A new session reads it and resumes at `phase`. `hypothesis`
stays the literal `"sealed"` until P2 has passed, then holds the one-line hypothesis; the sealed
file's path is not written here (the advisor reads this file).

```json
{
  "version": 1,
  "workspace": "/abs/path/<invocation dir>/.prove-then-fix",
  "targets": ["web"],
  "hypothesis": "sealed",
  "symptoms": ["<each thing the reporter saw>", "…"],
  "toolchain": { "deps_dir": "<outside the repo, or null when the project has everything>" },
  "phase": "understand | repro | advisor | root-cause | fix | verify | retain | report | escalated",
  "iteration": 1,
  "fix_attempts": 0,
  "baseline": {
    "ref": "<sha from git stash create, or HEAD>",
    "git_status": "clean | dirty: <paths>",
    "test_command": "pnpm test -- --reporter=json",
    "scope": "full | <packages/dirs> — <why scoped>",
    "exit_code": 0,
    "failing": ["<test id>", "…"],
    "summary_file": "baseline.txt",
    "gates": [
      { "command": "eslint . --ignore-pattern '.prove-then-fix/**'", "exit_code": 0, "findings": [],
        "workspace_filter": "flag | path filter | none" }
    ]
  },
  "repro": {
    "rung": 3,
    "format": "playwright e2e",
    "status": "DETERMINISTIC | RATE-BASED | NOT-YET-REPRODUCED",
    "rate": null,
    "command": "npx playwright test -c .prove-then-fix/repro/playwright.config.ts",
    "files": { "repro/orders.repro.ts": "<sha256>", "repro/playwright.config.ts": "<sha256>" },
    "expected_assertion": "archived filter returns no active orders",
    "signature": "received: 3",
    "red":   { "exit_code": 1, "signature_matched": true, "at": "2026-11-04T10:12:00Z" },
    "green": null
  },
  "advisor": [
    { "n": 1, "executor": "senior", "runId": "<id, background runs only>", "objections": 1, "outcome": "experiment run, objection did not hold" }
  ],
  "root_cause": "src/orders/query.ts:88 — status filter applied after pagination",
  "fix_patch": "fix.patch",
  "causality": null,
  "retained": null,
  "prevention": null
}
```

`fix_attempts` counts across iterations; a new iteration resets the repro and nothing else.
Otherwise the three-attempt stop could be dodged by declaring the repro wrong.

## Hashes

Hash the files **you authored**, listed explicitly in `repro.files` at red — never "everything
under `repro/`", because runner output (`test-results/`, `.last-run.json`, caches) changes on every
run and would turn each rerun into a false iteration failure. Recompute exactly that list before
P4 exits and again in P5:

```bash
cd .prove-then-fix && (sha256sum repro/orders.repro.ts repro/playwright.config.ts 2>/dev/null \
  || shasum -a 256 repro/orders.repro.ts repro/playwright.config.ts)     # macOS has no sha256sum
```

A mismatch on that list is an iteration failure: revert the fix, start a new iteration.

## Baseline

Taken in P0, before any change, so that "no new failures" in P5 is a comparison and not an
opinion:

- **Dirty tree.** If `git status --porcelain` shows changes, ask the user to commit or stash them,
  or snapshot with `git stash create` (prints a sha without touching the tree; on a clean tree it
  prints nothing, use `HEAD`). Store it as `baseline.ref`. Every later diff is against that ref,
  so the user's own edits stay out of the fix patch and the report.
- **Test command.** Take it from the project: `package.json` scripts (`test`, `test:unit`),
  `Makefile`, `pyproject.toml`, `Cargo.toml`, CI config. Prefer a reporter that lists test IDs
  (`--reporter=json`, `--reporter=list`, `-v`); counts hide a regression when one test starts
  failing while a flaky one starts passing.
- **Record** the command, exit code and the **list of failing test IDs** in `state.json`, and the
  raw summary in `baseline.txt`. A baseline that is already red is fine — it is the thing you
  compare against, not a verdict on the repo.
- **Gates.** Run the project's other checks the same way (lint, typecheck, format check, from
  `package.json` scripts or CI) and record each command with its findings. Workspace files must
  not show up in them; [repro-ladder.md](repro-ladder.md#project-checks-that-scan-the-workspace)
  says how without editing the project's config.
- **Scope** if the full suite takes more than about five minutes: run the packages or directories
  the bug touches, record the scope and the reason under `decisions:`.

In P5, compare failing-ID sets. A test that fails now and did not fail in the baseline is rerun
three times before it counts as new; one that fails every time is a regression, and the fix is not
done.

**Adjacent entry points.** For each function you changed, list its callers (`git grep -n
'<symbol>'`, or a code index when you have one). For each public entry point among them — a
route, a CLI command, an exported API — run the existing test that covers it, or make one manual
call. Name them in the report under `adjacent entry points checked:`.

## Causality check

Commands below assume the workspace sits at the target's root. When it sits above it (the skill
was invoked in a parent folder), run each git command as `git -C <target>` and give the patch by
absolute path, `"$PTF/fix.patch"`: `git -C` changes directory before reading its arguments. A fix
spanning several targets gets one baseline ref and one `fix-<target>.patch` per target.

The repro went green after the fix. The check establishes that the *fix* did it: remove the fix,
leave the repro untouched, and the signature must come back.

1. After the fix, make new files visible to diff and capture the fix as a patch against the
   baseline ref:
   ```bash
   git add -N <new product files>
   git diff "$BASE_REF" -- . ':!.prove-then-fix' > .prove-then-fix/fix.patch
   ```
   For a fix that is already committed: `git show <sha> -- . ':!.prove-then-fix' > .prove-then-fix/fix.patch`.
2. Remove it: `git apply -R .prove-then-fix/fix.patch`.
3. Run the repro with the P1 command. Red is not "non-zero exit"; red is the recorded
   **signature** in the output (`grep -F`). `RATE-BASED`: at least one signature hit within N runs
   using `rate.sh`.
4. Restore: `git apply .prove-then-fix/fix.patch`. Run the repro once more and confirm green.
   Record both results under `causality` in `state.json`.

This keeps the dev server, `node_modules` and the workspace in place (a fresh worktree has none of
them, and `.prove-then-fix/` is not in git), and it does not disturb changes the user had before
P0 because the patch is taken against the baseline ref. The same patch drives the "before" video
in [browser.md](browser.md).

## Final report

The last message of the task, and a copy at the end of `notes.md`. It is written for someone who
did not watch the session, so it carries commands, exit codes and hashes rather than adjectives.
Keep every line; write `n/a` rather than dropping one, so a missing check is visible.

```
verdict:        fixed | not reproduced | escalated
hypothesis:     The bug is X, triggered by Y, observable as Z
not reproduced: <reported symptoms the repro did not show, and why> | none
scope:          since <version>, affects <who>
root cause:     <file:line> — <why>
repro:          .prove-then-fix/repro/<path> · rung <n> <format> · DETERMINISTIC | RATE-BASED n/N
                <command> · signature "<string>"
red:            exit <n> · signature matched · sha256 <short>
green:          exit 0 · same sha256
causality:      fix removed → signature back (yes/no) · fix.patch <n> files
baseline tests: <command> · scope <full|…> · new failures: none | <ids> · adjacent entry points checked: <which>
gates:          <command> · new findings: none | <list> · workspace findings filtered: yes/no
attempts:       <n> fix attempts across <m> iterations
retained:       moved to <tests path> | kept in workspace — <reason>
prevention:     <guard added: what> | not needed — <reason>
media:          media/before.mp4, media/after.mp4 | none — <reason>
device check:   <device · steps to confirm by hand> | n/a — not a device-specific report
cleanup:        dev server stopped · instrumentation reverted · workspace kept
diff:           <git diff --stat $BASE_REF -- . ':!.prove-then-fix'>
decisions:      <every call made without asking: thresholds, scope, ordering, defaults>
risks:          <what could still be wrong, what was not verified>
open:           <questions deferred, items postponed>
```

## Retain or discard — the rule

Move the repro into the project's test tree when **all** of:

- deterministic (`DETERMINISTIC`, not a forced rate);
- cheap enough for CI (no external service, no multi-minute setup, no real browser if the suite
  has none);
- asserting a stable contract (a public behaviour, not a layout detail that changes weekly).

Otherwise keep it in the workspace and say why in `retained:`. A `RATE-BASED` repro never goes to
CI as-is; its forcing recipe might.

**Prevention guard.** Separately from the regression test, ask whether something cheaper and
broader would fail if the same class of defect came back: a type that makes the bad state
unrepresentable, a lint rule, a boundary validation, a contract test at the seam. Record yes with
the artifact, or no with the reason. "No" is a fine answer; silence is not.

## After an escalation answer

When the user picks an option, record it in `notes.md` under the dossier and set `phase`
accordingly: "provide the missing piece" → back to `repro` with `iteration + 1`; "change the
hypothesis" → `understand`; "add monitoring" or "accept not reproduced" → `report`, with the
dossier as the body. The workspace stays; it is the record of what was tried.
