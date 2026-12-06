# Cash-man: case study

**A save-first money app that answers one question: “Can I spend this?”**

Cash-man is a personal finance Android app for people who abandon budgeting
apps. It replaces category tables and guilt dashboards with a single
safe-to-spend number, updated as transactions and savings goals change. This
page records the problem, the constraints, the decisions that shaped the
codebase, and what the result looks like.

- Code: [alireza-moradbakhti/Cash-man](https://github.com/alireza-moradbakhti/Cash-man)
- Board: [Cash-man — Product Roadmap](https://github.com/users/alireza-moradbakhti/projects/6)
- Client/server contract: [docs/API_CONTRACT.md](API_CONTRACT.md)

## The problem

Most budgeting apps assume the user wants to be an accountant: enter every
transaction, pick a category, study charts. The people this app targets do not
want a ledger; they want to know whether they can afford lunch without wrecking
the month. That question is hard because the honest answer depends on income,
committed spending, days left, and money already set aside for goals.

The second constraint is local money. Iranian rial amounts are large integers
with no fraction digits. A “0.5” anywhere in the stack is a rounding lie, and a
dashboard that shows `12,400,000` must not also compute with `Double`.

## Constraints

- **Solo build on a six-sprint timeline.** Every architectural choice had to
  pay for itself within the MVP.
- **Backend in parallel.** A friend was building the real API while the app was
  being written; the UI could not wait for it.
- **Offline is a feature, not a fallback.** Cached data must open without a
  network, and writes must survive a dead connection.
- **Privacy by default.** No analytics SDK, no ads, no bank credentials, no SMS
  parsing (a Play-policy risk). Sample data is synthetic.
- **A shipping artifact.** The deliverable is a signed APK and AAB, not a
  prototype video.

## Key decisions

### 1. The server is the source of truth; Room is a cache

Reads observe Room. A refresh pulls the server snapshot into Room, and the UI
re-renders from the local database. Writes are optimistic: the local row changes
immediately and a `sync_outbox` entry is pushed by WorkManager. Conflicts are
last-write-wins with tombstones, so deletes do not resurrect.

The gain is a UI that never blocks on the network and a sync model that survives
the backend being finished later. The cost is that two devices editing the same
row can silently lose one edit; a conflict log is the next step.

### 2. Contract-first with a mock API on alpha

Alpha runs against a Ktor `MockEngine` that serializes the same models and error
envelope as the real API. Switching to the remote backend is a DI binding, not a
rewrite. `docs/API_CONTRACT.md` is the handoff document and stays additive.

This unblocked every screen before the server existed. The risk is drift between
the mock and the real API, which the contract doc and shared serializers reduce
but do not eliminate.

### 3. Safe-to-spend is a pure domain calculation

The headline number is computed in pure Kotlin from income, committed spending,
goal set-asides, and days remaining. It has no Android dependencies and is
unit-tested directly. The dashboard explains its inputs with small chips
(“33% of income”, “26 days left”) instead of hiding the math behind a number.

### 4. Money is `Long` minor units

Amounts are integers in the currency’s minor unit. IRR has zero decimal digits,
so formatting, parsing, and arithmetic are centralized in `:core:money` and
tested against zero-decimal cases. No `Double`, no floating-point drift.

### 5. Boundaries enforced by the compiler

Eighteen Gradle modules: `feature:*` depends only on `:core:domain`, and
`:core:network` is never imported by a feature. Hilt lives only in Android
modules; shared Kotlin modules take plain constructors so a future KMP target
does not inherit the Android DI graph.

### 6. Design tokens before screens

The Compose design system implements the supplied visual language — gradients,
large rounded cards, custom rings and category icons — as shared components,
with light and dark palettes checked on every screen. Release engineering was
treated as part of the product: six stage/build variants, deterministic APK
names, R8 with an archived mapping, and signing secrets read from the
environment or a gitignored `.env` with a debug fallback.

## Trade-offs

| Decision | What it buys | What it costs |
|---|---|---|
| Room cache + outbox | Instant reads, queued offline writes | Last-write-wins can drop a concurrent edit |
| Mock API on alpha | Full UI before the server exists | Synthetic data, contract drift risk |
| One safe-to-spend number | A clear daily answer | Category detail moves to secondary screens |
| Integer minor units | Exact IRR math | Explicit conversion at every boundary |
| Eighteen modules | Compiler-enforced boundaries | More Gradle wiring and boilerplate |
| Emulator captures | Real UI, reproducible assets | No device frame; capture timing is manual |

The screenshots and GIFs on this page were captured from the `alphaDebug` build
on an Android 16 emulator against the mock API, with synthetic demo data. No
mockups or design-file renders were used.

## Results

The MVP runs end to end against the mock API: onboarding and session gate,
dashboard, activity with day grouping, category budgets, savings goals with
contributions, streaks, and projections, plus profile and settings.

<p align="center">
  <img src="images/phone-dashboard.png" alt="Cash-man dashboard: safe-to-spend card, monthly totals, budgets, and recent activity" width="30%">
  <img src="images/phone-activity.png" alt="Activity screen: transactions grouped by day with monthly totals" width="30%">
  <img src="images/phone-goal.png" alt="Savings goal detail: progress, projection, and contribution history" width="30%">
</p>

Adding an expense and contributing to a goal, recorded from the running app:

<p align="center">
  <img src="images/demo-add-transaction.gif" alt="Adding a Dining expense of 450,000 IRR and seeing it appear in Activity" width="38%">
  <img src="images/demo-goal-contribution.gif" alt="Contributing 1,000,000 IRR to a savings goal and watching progress and projection update" width="38%">
</p>

<p align="center">
  <img src="images/phone-dashboard-dark.png" alt="Dashboard in dark theme" width="30%">
  <img src="images/phone-goal-dark.png" alt="Goal detail in dark theme" width="30%">
</p>

By the numbers:

- 18 Gradle modules, 255 Kotlin files, 64 JVM test classes plus instrumented
  Room migration tests.
- Room schema v1–v3 with migration coverage for the sync-ready tables.
- Signed `prodRelease` artifacts: a 3.0 MB APK and a 6.9 MB AAB, certificate
  `CN=Cash-man`, keystore kept outside the repository.
- CI builds and tests the alpha variant on every pull request; a `v*` tag
  produces a preview APK, the Play-upload AAB, and an archived R8 mapping.
- The scrum board tracks the work as 44 issues and 147 story points across six
  two-week sprints and four phase milestones.

## What I would do next

1. **Wire the real backend** and run a two-device offline conflict matrix; add a
   conflict log before calling sync “done”.
2. **Re-capture on hardware** with the status bar and a real keyboard, and add
   an instrumented screenshot test so the visual system cannot regress.
3. **Close the product loop**: CSV import/export, a six-month trend, and Play
   internal testing with crash reporting that stores no user data.
