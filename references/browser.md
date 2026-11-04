# Browser bugs

Two routes. **B** is the default when the project already has a working Playwright setup
(fixtures, auth, seeded data): the repro is an e2e test in the workspace. **A** is for exploration
when there is no harness or the path to the bug is unknown: drive the app until the bug is on
screen, then turn what you found into B if you can.

Either way, the gate is an assertion. A screenshot or a video shows a human what happened; it does
not fail when the bug exists, so it cannot be the repro by itself.

## Who starts the app

If the project's Playwright config has a `webServer`, let it start the app: it already knows the
command, the port and the readiness URL, and a second starter would collide on the port
(`EADDRINUSE`). Set `reuseExistingServer: true` in the workspace config so a dev server the user
already runs is used as-is.

Only when there is no `webServer` (route A, or a non-Playwright project) do you start the app
yourself, from a profile.

## Profile: how the app starts

Ask once, store in `.prove-then-fix/profile.json`, never ask again:

```json
{
  "baseUrl": "http://localhost:5173",
  "start":   { "command": "pnpm dev", "cwd": "." },
  "ready":   { "url": "http://localhost:5173/", "failure": ["EADDRINUSE", "Failed to compile", "ERR_PNPM"] },
  "stop":    { "command": "" }
}
```

Rank candidates from `package.json` scripts, a `Makefile`, `docker-compose.yml` or a `Procfile`,
and execute nothing while asking — starting a candidate can rebuild `node_modules`, bind a port or
touch a database.

`ready.failure[]` is the field that earns its place. A listening port is not readiness: a dev
server that binds 5173, prints `ready in 210 ms` and then fails to compile looks exactly like a
healthy server serving a blank page, and a blank page looks exactly like a real bug. Poll the URL
and watch the log for the failure markers. Copy the values from the profile into the script by
hand (or with `jq` if it is installed; it is not a requirement):

```bash
# .prove-then-fix/start.sh — values copied from profile.json
START='pnpm dev'; CWD='.'; READY_URL='http://localhost:5173/'
FAIL='EADDRINUSE|Failed to compile|ERR_PNPM'
LOG=.prove-then-fix/server.log

(cd "$CWD" && sh -c "$START") > "$LOG" 2>&1 &
echo $! > .prove-then-fix/server.pid
for i in $(seq 1 120); do
  curl -sf "$READY_URL" >/dev/null && { echo READY; exit 0; }
  grep -qE "$FAIL" "$LOG" && { echo "BUILD FAILED — see $LOG"; exit 1; }
  sleep 1
done
echo "NOT READY after 120s — see $LOG"; exit 1
```

Stop with `stop.command` when one exists; otherwise `kill "$(cat .prove-then-fix/server.pid)"`.
Stop the server at the end of the task either way — a forked dev server holding the port is the
next session's `EADDRINUSE`.

## Route B: e2e test in the workspace

The workspace is outside the project's `testDir`, so give it its own config that inherits the
project's. Several inherited settings are wrong for a repro and need overriding — each override
below exists because the default broke a real run:

```ts
// .prove-then-fix/repro/playwright.config.ts
import { defineConfig } from '@playwright/test';
import base from '../../playwright.config';            // adapt the path and the export shape

const one = base.projects?.find(p => p.name === 'chromium') ?? base.projects?.[0];

export default defineConfig({
  ...base,
  testDir: '.',                                         // __dirname is undefined in "type": "module"
  testMatch: /.*\.repro\.(ts|js)$/,
  outputDir: '../runs/assert',                          // runner artifacts never land under repro/ (hashes)
  reporter: 'list',                                     // 'html' opens a server on failure and blocks the shell
  retries: 0,                                           // a retry hides a flaky red
  projects: one ? [one] : undefined,                    // one browser, not three; fewer install surprises
  webServer: base.webServer && { ...base.webServer, cwd: '../..', reuseExistingServer: true },
  use: { ...base.use, headless: true, video: 'off' },   // no window to pop, no video on the assertion run
});
```

Then look at `base` for anything path-relative — `globalSetup`, `globalTeardown`, a `setup` project
with its own `testDir`/`testMatch`, `storageState` — and make those absolute (`path.resolve`
against the project root), because they now resolve against `.prove-then-fix/repro/`. An auth
setup project that silently finds nothing is the usual reason a repro "cannot log in".

Run `--list` first and confirm the test is actually discovered: a config that finds zero tests
still exits non-zero, which looks like red and is not.

```bash
npx playwright test -c .prove-then-fix/repro/playwright.config.ts --list
npx playwright test -c .prove-then-fix/repro/playwright.config.ts
```

Reuse the project's fixtures (login, seeded data) by importing its `test` object instead of
`@playwright/test`. Assert on what a person sees: text, enabled/disabled, URL, row count, a
computed style. `toBeVisible()` is a reasonable default; `toHaveAttribute('hidden')` is not.

No `slowMo` on the assertion run. Slow motion changes timing and hides race conditions, which are
exactly the bugs that need an honest run.

Probe for Playwright with `grep -q '"@playwright/test"' package.json`, not `npx playwright
--version`: in a project without it, `npx` may try to download the package.

## Route A: drive the app by hand

Use `playwright-cli` if installed (`playwright-cli open <url>`, `snapshot`, `click`, `fill`,
`screenshot`, `run-code`) or a short Playwright script. Discipline that keeps this honest:

- **Inspect the real DOM before asserting.** A snapshot says what exists, not what a person sees:
  `opacity: 0`, white-on-white and `z-index: -1` all read as "present". Dump the structure once,
  then build the check from what you saw. Prefer the element's own state, `offsetWidth > 0` or a
  computed style over a bare `hidden` attribute.
- **Prefer locators over coordinates.** They auto-wait, auto-scroll and pierce open shadow DOM;
  coordinate clicks into overlays land on the wrong element.
- **Filter dev-server noise.** A favicon 404 and a framework dev-mode warning belong to no bug. If
  nothing else is in the console, say the console is clean.
- **Open every file you captured.** Read the PNG; for a video, extract frames (`ffmpeg -i in.webm
  -vf fps=1 frame-%03d.png`) and read the middle ones, not only the first and last.
- Finish by writing the DOM check as a script or test — that is the repro; the screenshot is its
  illustration.

## Before/after video

Record only after P5 step 3 has established the causality check, and in a **separate** run from
the assertion: `slowMo` is for human eyes.

```ts
// .prove-then-fix/repro/playwright.demo.config.ts
import { defineConfig } from '@playwright/test';
import base from './playwright.config';
export default defineConfig({
  ...base,
  outputDir: process.env.PTF_MEDIA_DIR ?? '../media/run',   // Playwright wipes outputDir on each run
  use: { ...base.use, video: { mode: 'on', size: { width: 1280, height: 800 } },
         launchOptions: { slowMo: 400 } },
});
```

Recipe, so the two recordings differ only in the code:

1. Reset the test data.
2. Remove the fix with `git apply -R .prove-then-fix/fix.patch` (the same patch the causality
   check used, see [report.md](report.md)). Wait for the dev server to reload. Record **before**:
   ```bash
   PTF_MEDIA_DIR=../media/before npx playwright test -c .prove-then-fix/repro/playwright.demo.config.ts
   ```
   Confirm the bug happened in the application's state (database row, API response), not only
   on the video.
3. Restore with `git apply .prove-then-fix/fix.patch`, wait for reload, reset the data again,
   record **after** into `PTF_MEDIA_DIR=../media/after`. Confirm the fix in the same state.
4. Same scenario, same data, same viewport in both. The first and last frames should look at the
   same place in the DOM so a viewer can compare.
5. The video is `video.webm` inside a per-test subfolder of `outputDir`. Encode for a PR:
   ```bash
   ffmpeg -i media/before/<test>/video.webm -vf scale=1280:-2 -c:v libx264 -pix_fmt yuv420p \
     -crf 28 -movflags +faststart media/before.mp4
   ```
   About 30 seconds, around 1 MB. Watch both files before handing them over.

Attaching the files to a PR or issue is outside this skill; they sit in `media/` for the user or
another skill to deliver.
