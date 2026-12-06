# AR-035 · Real screenshots, demo GIF, and case study

- Issue: https://github.com/alireza-moradbakhti/Cash-man/issues/36
- Phase / Sprint: Phase 4 · Polish & release / Sprint 6
- Estimate: 2 pts · P1
- Branch: `docs/AR-035-real-screenshots-demo-gif-case-study`
- Status: Ready for review

## Problem

The README shows a static SVG preview but no screenshots of the running app, no
demonstration of a real flow, and no written account of the product and
engineering decisions behind it. A portfolio release needs proof the app runs,
not only code and unit tests.

## Goals / Non-goals

- Goal: capture real screenshots from the running `alphaDebug` app on the
  emulator and commit them under `docs/images/`.
- Goal: record a short GIF covering one add-transaction flow and one
  goal-contribution flow.
- Goal: add a case study (problem, constraints, key decisions, trade-offs,
  results) and link it from the README with alt-texted images.
- Non-goal: store listing assets (delivered in AR-034 under `store/`).
- Non-goal: video with audio, UI redesign, or fabricated mockups.

## Acceptance criteria

- [x] Images live under `docs/images/` and are committed.
- [x] No fake screenshots: all images come from the running app.
- [x] README stays readable with images disabled.

## Definition of done

- [x] Acceptance criteria met
- [x] Tests added or updated for the new logic
- [x] `./gradlew :app:assembleAlphaDebug test` passes locally
- [x] CI green on the pull request

## Technical design

### Capture

- Device: `emulator-5554`, Android 16 (`alphaDebug`, mock API, seeded sample
  data). App id `com.cashman.app.alpha.debug`.
- Screens: dashboard, activity day groups, budgets, goals list, goal detail or
  add-money sheet. Dark theme first; one light-theme capture if the flow allows.
- Frames: `adb exec-out screencap -p` only — no mockups, no design-file renders.

### GIF

- Drive "Add transaction" and "Contribute to goal" with `adb shell input`
  while a screenshot loop records frames.
- Assemble with Pillow: resize to 360 px wide, quantize, 400–500 ms frame time,
  optimize for a small committed file.

### Case study

`docs/CASE_STUDY.md`: Problem, Constraints, Key decisions (offline-first Room
cache + outbox, safe-to-spend explainer, IRR integer money, alpha mock API, the
Cash-man rename), Trade-offs, Results (release artifacts, test coverage,
screens). README gains a short "Screenshots" section (real images + GIF with alt
text) and a case-study link. Text must stand alone if images fail to load.

## Data and migrations

None. Captures use the alpha mock fixtures; no personal data.

## Test plan

- `./gradlew :app:assembleAlphaDebug test -PbuildDate=20261206`.
- Install on `emulator-5554`; drive the two flows; inspect logcat for crashes.
- Verify PNG/GIF dimensions and that each image opens.
- Manually read README with images disabled (strip image markdown) to confirm
  the narrative is complete.

## Risks and open questions

- Emulator captures can include the status bar; crop or accept it, but do not
  fake a device frame.
- GIF size: keep the committed file small (< 5 MB); reduce frames or width if
  needed.
- Stacked base: `dev` lacks the Cash-man rename and the goals stack, so this
  branch stacks on `feat/AR-034-signing-versioning-store-assets`.
