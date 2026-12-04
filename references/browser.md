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
against the project root), because they now resolve against `.prove-then-fix/repro/`. In a
`"type": "module"` project `__dirname` does not exist, and in a CommonJS one `import.meta` does
not. Commands in this skill run from the invocation directory, so resolve the target against
`process.cwd()` in both. Relative paths in these examples (`../..`) assume the workspace sits at
the target's root; one level up, they gain the target's folder (`../../web/playwright.config`). An auth
setup project that silently finds nothing is the usual reason a repro "cannot log in".

Run `--list` first and confirm the test is actually discovered: a config that finds zero tests
still exits non-zero, which looks like red and is not.

```bash
PW='npx playwright'    # project has Playwright; else PW="$DEPS/node_modules/.bin/playwright"
$PW test -c .prove-then-fix/repro/playwright.config.ts --list
$PW test -c .prove-then-fix/repro/playwright.config.ts
```

Reuse the project's fixtures (login, seeded data) by importing its `test` object instead of
`@playwright/test`. Assert on what a person sees: text, enabled/disabled, URL, row count, a
computed style. `toBeVisible()` is a reasonable default; `toHaveAttribute('hidden')` is not.

No `slowMo` on the assertion run. Slow motion changes timing and hides race conditions, which are
exactly the bugs that need an honest run.

Probe for Playwright with `grep -q '"@playwright/test"' package.json`, not `npx playwright
--version`: in a project without it, `npx` may try to download the package.

### No Playwright in the project

Install it outside the repo and link `node_modules` into `repro/` (recipe in
[repro-ladder.md](repro-ladder.md#tools-the-project-does-not-have)). There is no base config to
inherit, so the workspace config stands alone and starts the app from the profile:

```ts
// .prove-then-fix/repro/playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
import path from 'node:path';
const root = path.resolve('.');      // the target, relative to the invocation dir: 'web' from apps/

export default defineConfig({
  testDir: '.', testMatch: /.*\.repro\.(ts|js)$/,
  outputDir: '../runs/assert', reporter: 'list', retries: 0,
  use: { baseURL: 'http://localhost:4173', headless: true, video: 'off' },
  projects: [{ name: 'repro', use: { ...devices['Pixel 7'] } }],   // touch bug; 'Desktop Chrome' otherwise
  // example for a Vite app: take the build and serve commands from the profile
  webServer: { command: 'pnpm build && pnpm preview --port 4173 --strictPort', cwd: root,
               url: 'http://localhost:4173', reuseExistingServer: false, timeout: 180_000 },
});
```

Serving a build rather than a dev server means every `git apply` in P5 needs a rebuild; with
`reuseExistingServer: false` and the build inside `command`, each run rebuilds by itself.

## Touch, gestures and transient UI

Each rule below is an objection an advisor raised against a real repro that the first version
missed:

- **Assert while the state should exist.** A tooltip, a popover or a pressed state can be hidden
  by the event that ends the gesture (PrimeVue hides tooltips on `click`, which a touch release
  synthesises). Check it while the finger is still down, not after release; otherwise a correct
  fix can still fail the repro.
- **Confirm the target of coordinate input.** CDP touch events go to a point, not an element.
  Before the gesture, assert `document.elementFromPoint(x, y)` is the element you mean (or inside
  it).
- **Wait for values to settle.** Scroll position, layout and animations change over several
  frames. Poll until two reads in a row match (or a timeout), then assert; one sample can catch
  the middle of a transition.
- **Log the event chain.** Record the `touchstart`/`pointerdown`/`contextmenu`/`click` sequence
  the page received; it shows whether the emulated gesture is the gesture the report describes.

Long-press in Chromium, held for a set time:

Chromium only, and the project must use a touch profile (`hasTouch: true`, as the phone devices
have); on a desktop profile touch listeners may not fire the way they would on a phone.

```ts
const btn = page.getByRole('button', { name: 'Brand info' });
const box = (await btn.boundingBox())!;
const x = box.x + box.width / 2, y = box.y + box.height / 2;
expect(await page.evaluate(([x, y]) => document.elementFromPoint(x, y)?.closest('button')?.ariaLabel,
  [x, y])).toBe('Brand info');                           // the point really is on the button
const cdp = await page.context().newCDPSession(page);
const pt = [{ x, y }];
await cdp.send('Input.dispatchTouchEvent', { type: 'touchStart', touchPoints: pt });
await page.waitForTimeout(1000);
await expect(page.getByRole('tooltip')).toBeVisible();   // asserted while the finger is down
await cdp.send('Input.dispatchTouchEvent', { type: 'touchEnd', touchPoints: [] });
```

## Viewport from the evidence, not a guess

Layout bugs on phones often depend on the width, so take it from what the reporter had, in this
order, and record the value and its source under `decisions:`:

1. The device model in the report → its CSS viewport (Playwright's `devices[...]` has most).
2. A screen recording or screenshot: frame width in pixels ÷ the device pixel ratio. A 1080 px
   wide recording from a DPR 2.625 phone is 411 CSS px. Use `ffprobe` for the frame size.
3. Only when the frame is scaled or cropped: calibrate on a known element — measure a fixed-width
   element (a button, an icon) on the frame and in your run, and scale. Text is a poor ruler:
   fonts render differently on the device.

If the bug does not reproduce at the chosen width, try the neighbouring common widths (360, 390,
412, 430) before concluding it is not a width problem.

## Emulation is not the device

A phone profile (`devices['Pixel 7']`: touch, no hover, mobile viewport) reproduces what depends
on media queries and touch events. It does not reproduce the browser's own gesture handling:
long-press, context menus, text selection, scroll inertia and click synthesis differ between CDP
emulation and Chrome on Android or Safari on iOS. When the report came from a real device:

- every symptom from the report that emulation did not show goes under `not reproduced:` in the
  report (for example: "QA's long-press opened the brand page; in emulation it opens the dialog");
- the report gets a `device check:` line with the device and the steps to confirm the fix by hand.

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

Record in a **separate** run from the assertion (`slowMo` is for human eyes), inside the P5
causality check: "before" right after the reverted run has shown the signature, "after" right
after the restored run is green. If the signature did not come back, record nothing: the causality
check failed, and a "before" video would illustrate a bug that was not there.

```ts
// .prove-then-fix/repro/playwright.demo.config.ts
import { defineConfig } from '@playwright/test';
import base from './playwright.config';
export default defineConfig({
  ...base,
  outputDir: process.env.PTF_MEDIA_DIR ?? '../media/run',   // Playwright wipes outputDir on each run
  use: { ...base.use, video: 'on',      // size follows the viewport; a phone profile stays a phone
         launchOptions: { slowMo: 400 } },
});
```

Recipe, so the two recordings differ only in the code:

1. Reset the test data.
2. With the fix removed by the causality check (`git apply -R .prove-then-fix/fix.patch`, see
   [report.md](report.md)) and the app reloaded or rebuilt, record **before**:
   ```bash
   PTF_MEDIA_DIR=../media/before $PW test -c .prove-then-fix/repro/playwright.demo.config.ts
   ```
   Confirm the bug happened in the application's state (database row, API response), not only
   on the video.
3. After the causality check restores the fix (`git apply .prove-then-fix/fix.patch`) and the app
   reloads or rebuilds, reset the data again and record **after** into
   `PTF_MEDIA_DIR=../media/after`. Confirm the fix in the same state.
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
