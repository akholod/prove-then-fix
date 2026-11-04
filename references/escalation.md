# Escalation

Three doors lead here: the repro stays `NOT-YET-REPRODUCED` after honest iteration (P1), three
ranked hypotheses in a row failed (P3), or three fix attempts did not turn the repro green (P4).
In every case the agent stops, writes a dossier and asks a structured question. Guessing a fix at
this point produces a change nobody can verify.

A dead-end dossier is a result, not an apology. It saves the next person the same hours, it closes
issues that were already fixed, and it often names the one missing fact that makes the next
attempt a ten-minute job.

## The dossier

Written to `.prove-then-fix/notes.md` under a `## Escalation` heading, and repeated in the question
to the user. Every section is required; "could not reproduce" alone is not an escalation.

```
status:        NOT-YET-REPRODUCED | ROOT-CAUSE-UNKNOWN | FIX-ATTEMPTS-EXHAUSTED
hypothesis:    The bug is X, triggered by Y, observable as Z
observed:      <from the report, verbatim where possible>
expected:      <from the report>
environment:   version / branch / OS / browser / data set used
attempts:
  1. <command or action> → <result, one line>
  2. …
eliminated:
  - <hypothesis> — <what ruled it out>
missing:       <data, access, config, a reproduction from the reporter, …>
monitoring:    <targeted logging to add around the suspect path so the next occurrence carries
                the missing data; or "none useful">
questions:
  1. <a question whose answer would unblock the next attempt>
  2. <at most one more>
```

Keep `attempts` honest and complete: a variation you tried and dropped belongs there, because the
next reader will otherwise try it again.

## The question

Ask with a structured-question tool when the harness has one (Claude Code's `AskUserQuestion`,
for example); otherwise number the options in prose. Either way, the body is the dossier above,
compressed, and the options are:

1. **Provide the missing piece** — the reporter's data, an account, a trace, a build — and retry.
2. **Add the monitoring and close** — ship the targeted logging, wait for the next occurrence.
3. **Accept "not reproduced"** — close the task with the dossier as the record.
4. **Change the hypothesis** — the user suspects a different trigger; restart P0 with it.

Recommend one. Then stop: the next phase needs the answer. What each answer does to `state.json`
is in [report.md](report.md).

## Not an escalation

- A setup failure (server did not start, missing dependency, wrong port). Fix the setup; it is
  not evidence about the bug.
- "The test fails but I am not sure why." That is P1 work — run the "red for the right reason"
  checklist.
- Fewer than three fix attempts. Go back to P3 with what the failed attempt taught you.
