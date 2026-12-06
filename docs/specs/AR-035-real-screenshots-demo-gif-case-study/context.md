# Context — AR-035 · Real screenshots, demo GIF, and case study

## Starting point

- Base: `feat/AR-034-signing-versioning-store-assets` at `bff9f74` (stacked
  PR #102). `dev` does not yet contain the Cash-man rename or the goals stack,
  and this task must capture the goal-contribution flow.
- Working tree carries the user's uncommitted AR-046 screenshot modification and
  untracked `.tmp/` / `docs/api/`; none are staged.

## Relevant code

- `README.md` — current hero uses `docs/images/banner.svg`; needs a real
  screenshot section and a case-study link.
- `docs/images/banner.svg`, `preview.svg` — existing static assets (kept).
- `app/src/main/java/com/cashman/app/navigation/CashmanApp.kt` — app shell and
  routes used to plan the capture path.
- `feature/dashboard`, `feature/transactions`, `feature/budgets`,
  `feature/goals` — screens to capture.
- Alpha API mode is mock (`MockApiStore`), so the emulator has deterministic
  sample data; `com.cashman.app.alpha.debug`.

## Conventions

- Images must be real captures; no design-file rendering or mockups.
- No personal data, amounts are sample IRR fixtures only.
- README must stay understandable without images (alt text + prose).
- Never commit `.env`, keystores, `.tmp/`, or the user's AR-046 screenshot.

## Dependencies

- `emulator-5554` (Android 16), ADB, Pillow 13 for GIF assembly.
- Filter/FFmpeg unavailable, so frames are captured via ADB and assembled with
  Pillow instead of `screenrecord` conversion.

## Decisions log

1. **Stacked on AR-034** instead of `dev`: the captured UI only exists on the
   goals stack, and the brand/package rename is also unmerged.
2. **ADB frame loop + Pillow** over `adb screenrecord`: no ffmpeg/gifski on the
   machine, and short flows do not need 30 fps.

## Verification log

- Device: `emulator-5554` online, Android 16 (Pixel 9 Pro AVD).
- Board: AR-035 moved to In Progress; stale Todo items with shipped PRs
  (#23/#28/#57) could not be bulk-updated — classifier blocked the write.
- Installed `cashman-alpha-debug-1-20261206.apk`; `MainActivity` cold-started in
  2.8 s. Onboarding name entry, demo sign-in (`demo@cashman.app`), expense entry,
  goal creation, and three contributions all rendered without a crash.
- Captured states: dashboard, activity (6 entries), goal list, goal detail,
  add-expense sheet (Dining, 450,000 IRR), contribution sheet (1,000,000 IRR),
  plus dark-theme dashboard/activity/goal. Android 16 system night mode toggled
  with `cmd uimode night`.
- Emulator IME was disabled for captures: the floating text-selection toolbar
  covered the sheet otherwise, and `input text` works without it.
- GIFs are assembled from real captured states (Pillow), not interpolated:
  `demo-add-transaction.gif` (4 frames) and `demo-goal-contribution.gif`
  (5 frames). ADB frame loops ran at ~1.2 fps, too choppy for a smooth
  animation, so key states are held instead.
- Output: six 720×1606 PNGs and two 420×937 GIFs under `docs/images/`
  (~3.9 MB total); GIFs 264 KB and 351 KB.
- Gate: `./gradlew :app:assembleAlphaDebug test -PbuildDate=20261206` —
  BUILD SUCCESSFUL in 41 s (636 tasks). `adb logcat -b crash` shows only a
  pre-existing Bluetooth stack crash, no `com.cashman` fatal.
- README image-disabled pass: screenshots section keeps full alt text and prose;
  both GIFs sit in a table with descriptive alt text.
- PR #103: Alpha build & test pass, 7m20s (run 47598079273).
