# Dose Log: Project Memory

## What This Is
A small Progressive Web App for logging a daily medication dose against a rule-based
taper plan. Replaced an earlier chess app (removed). Hosted free on GitHub Pages and
installed to the owner's Android home screen.

## Owner
GitHub: mrjsm2024
Repo: workout-tracker (name kept for the URL)
Live URL: https://mrjsm2024.github.io/Workout-Tracker/ (capital W and T: Pages paths are case-sensitive)

## Tech
- Single file `app/index.html` (vanilla HTML/CSS/JS). No build step, no dependencies.
- `app/manifest.json` + `app/icon-*.png` make it installable. `app/sw.js` is a
  network-first service worker for offline use.
- Deploy: `.github/workflows/deploy.yml` uploads `./app` to GitHub Pages on push to
  `claude/coding-guide-beginners-p5oQx` (the default branch) or `main`.

## Data
- Stored only in the phone's localStorage (key `doselog.v1`). Nothing is sent anywhere.
- Backup: Back up shares `dose-log-backup-DATE.txt` (JSON inside, text/plain) so Chrome on Android opens the share
  sheet directly (it refuses to share .json files and fell back to a download). Owner picks Drive, taps Save. Restore
  accepts .txt and older .json backups. Export CSV is for the prescriber.
- Repo is public: keep the medication name and any personal data OUT of the code.
  The display name is typed into the app and stored locally.

## UI notes
- Import links: `#import=<base64url JSON>`, either rows `[[date, dose, reason, note], ...]` or a compact run
  `{s: startDate, d: [dose per consecutive day], n: [extra rows]}` (`expandImport()`). Import only fills days that have
  no entry and keeps anything already logged (conflicts are listed in the confirm sheet). Never overwrite or double-count.
- Trends compares rolling 7-day and 28-day windows (`rollingWindows()`), not Monday weeks; the chart has an 8 / 16 / All
  weeks toggle and there is a month-by-month table (per-7-day average uses logged days only). History folds weeks older than 8.
- CSV export is one row per day (status, total, doses, reasons, notes, felt, tags, day note).
- Data completeness: a day with no entry is "not logged", never "off" (History pill, calendar dashes, copied log).
  Today shows a one-at-a-time catch-up card for unlogged days in the last 7 (`gapDays()`); answers: took 0.125,
  off day, other, skip (`S.skipped[date]`), or mark all as off. The plan engine treats unlogged days as off, so
  the hero warns when gaps exist.
- Daily check-in = morning reasons + note (`S.symptoms[date] = {tags, note}`; tags from `SYMPTOM_TAGS`, canonical order:
  Slept badly, Dreading the day, In pain, Anxious now, Stressful event, Other; old names mapped in `migrate()` via `OLD_TAGS`)
  plus an "Overall" row (`S.checkins[date]`: ok/some/rough, shown as OK / So-so / Rough). Shown in History, day sheet, Trends (14-day counts) and the copied log.
- Backup: after the share sheet returns, the app asks "Did the backup save?" and only records `lastBackup` on yes.
  Today shows backup age plus entries added since (`e.at > lastBackup`). Use `logicalOf()` for any date derived from a
  timestamp (6 AM day cutoff), never `slice(0, 10)`.
- Copy log opens a range sheet (14 days, 30 days, everything, summary only); `logText(range)` always starts with a SUMMARY.
- Trends: partial weeks are drawn at 50% opacity; `trendInsight()` compares this week so far with the same days last week.
- No native alert/confirm anywhere. Use `askConfirm()` (bottom sheet, returns a Promise), `showToast(text, undoFn)`,
  and `makeSheet()`. One history entry stands in for "a sheet is open" so the Android back button closes the
  sheet; `releaseMarker()` defers `history.back()` so close-then-open never races. Do not call `history.back()` elsewhere.
- Tapping any day (timeline, History calendar, History rows, Today's entries) opens `openDay()`: view, edit, delete
  (with Undo), add, set the day's check-in. Logging goes through `openLog()` presets (`PRESETS`), not an inline form.
- Manifest `shortcuts` (long-press the icon) launch `?action=take|off|sos`, handled by `handleLaunchAction()`;
  take and off always ask for confirmation.
- Visual system: tokens on :root (light) and prefers-color-scheme dark; cards with soft shadow, 20px radius;
  icon bottom nav; per-tab large title. `APP_VERSION` is shown in Settings, bump it on each release.
- Today hero card changes by state (green = dose due, neutral = off/logged) and shows the current cycle as a
  pattern chain (`currentCycle()` + `chainHtml()`): from the last dose (whole high run) to the next 0.125, with
  today ringed and planned days dashed (from `projection()`, simulated, never saved). Off runs of 4+ collapse to "off ×N".
- Today: one-tap "I took 0.125" / "Confirm off day" from the plan card, undo toast after every save,
  a "What's going on this morning?" card (six large reason buttons in a 2x3 grid, multi-select, always visible; note box
  appears once a reason is picked; small Overall row at the bottom), a visible "Log a different dose" card (preset chips:
  SOS, 0 mg off day, sleep, late, other med, other amount; the `off` preset saves a 0 mg off entry for any date), and a floating "+ Log" button
  that opens `openLog()` (PRESETS order: SOS first, tremor last).
- Logging a dose above 0 removes that day's "off" entry (`autoRemoved`); Undo puts it back. Existing data is never auto-cleaned.
- Plan tab (`renderPlan()`): every scenario drawn as a chain by `simulatePattern()`, which runs the real engine on a
  blank simulated state (swaps `S`, restores it in `finally`). Plus widening ladder, hard limits, warning signs.
- Dose colours (display only, rules still use `dayType()`): `doseLevel()` maps a day total to d125 / d25 / d375 / d5
  (tokens `--d125` etc. plus `--dX-ink` for chip text). "Cool to warm" (owner's pick from a preview of 11 options): teal 0.125,
  blue 0.25, purple 0.375, crimson 0.5+ (lighter = lower in both modes; only the warning-sign dose is red). All pairs pass
  the normal-vision check (dataviz validator). `--d125-text` is a darker teal for dashed planned/"or off" chip labels.
  Use `doseLegend()` for every legend. Chips, History calendar, day grid and weekly stack all use these.
- Trends is a dashboard: status line (tap to expand the warning-sign rows), 4 tiles (step tile jumps to Plan), one sticky
  range bar (8 / 16 / All weeks, `chartWeeks`) driving the taper curve, day grid and weekly chart; taper curve is one clean line like a price chart
  (owner's preference: no extra lines, dots or markers) with 1W / 2W / 3W / 4W averaging toggles (`curveWin`, default 21
  days: almost as smooth as 4W on the owner's every-other-day rhythm, reacts a week sooner), a big current value and the
  change over the visible range. mg only (the % view was removed Nov 1: owner found it unhelpful). Default window comes from
  the current step (`WIN_FOR`: a whole number of dose cycles, so a steady schedule draws a flat line: 3W at every 3rd, 4W at
  every 4th). "Is it working?" card (`monthCheck()`): dose days and mg this month vs the same days last month (full months
  once a month ends); month table is folded. The Steps card lives on the Plan tab (`stepsCardHtml()` / `bindSteps()`).
  Plan patterns are simulated at the current step. Plan folds sleep, tremor and other-med scenarios under "More situations".
- Check-ins appear in History, the copied log, and the Widening card (last 14 days).

## Phase plan (from Dec 11, 2026; owner's "PHASE-BASED TAPER (FINAL)" spec; replaces every earlier stabilization spec)
- `PHASES_FROM` = 2026-12-11. From then `planFor()` -> `phasePlan()` and `checks()` -> `phaseChecks()`; earlier days keep the
  legacy engine below. `settings.intervals` stays as legacy, read-only data; intervals with `auto: true` never take effect
  (`intervalOn()`/`stepPlan()` skip them; the Settings step select is disabled).
- `S.phases`: records {id, kind main|half|monitor, name, cycle, doseDays, length, maxGap, earliest, status, start, end, extra,
  travel, decisions[]}, seeded once in `migrate()` from `PHASE_TABLE` (phase 0 Stabilization active from Dec 11, the rest
  proposed). Every dose is 0.125 ("Quarter tablet"). Day in cycle = ((date - actual start) mod cycle) + 1 (`phaseDay()`).
- Nothing advances on its own. At the end a phase is held (pattern repeats) and Today shows the review card (`reviewDue()`).
  Only `decide()` changes phases, on a review button, with Undo: start next (start date defaults to the day after the
  phase end), Hold 14 more days (`extra`), Hold for travel (`travel`, no end), Stop (phases 6 and 7 -> "Off · monitoring",
  28 days, daily check-in, review at the end). After any hold, starting the next phase offers the half step (`HALF_STEPS`
  H1-H4, inserted before the target phase); after one half step, the normal next phase. Later earliest dates shift
  (`projectedStarts()`). Dates are labelled "earliest", never "due".
- SOS = 0.25 replacing the day's tablet; tablet + SOS = 0.375 warns. Missed dose: late the same day only. Warnings never
  block (`phaseWarnings()`, `phaseChecks()`): day total above 0.25; two dose-free days in a row in 0-4 and H1-H3
  (`NO_TWO_SKIPS`); gap longer than the phase's maxGap; more than 1 SOS in a phase (hold recommended); two holds in a
  row (contact prescriber). Milestone banners (`milestones()`): Dec 15-18, Dec 17, Dec 24, end of phase 4 and 6.
- Symptom tracker `S.tracker[date] = {morning|midday|evening: {activation, vibration, tingling, tinnitus, breathing, chest,
  neck, pelvic, sleep (0-10), note, done, at}, doseTime}` (`TRACK`, `SLOTS`). Dec 11 needs all three, later days the
  morning one (`slotRequired()`). Card on Today, also from the day sheet (`openTracker()`). Dose time auto-fills from the log.
- Review (`openReview()`, `phaseStats()`): a sparkline per symptom (day average of the check-ins), first vs last week,
  dose days vs skip days (actual intake), SOS count, decisions with notes.
- Data flags `S.flags` (`FLAG_SEEDS`, seeded once): Nov 20 duplicate, Nov 28 total 0.5, Oct 9 other medication (text built from the entry note, so no medication name sits in the code), Oct 12 and Oct 26
  reason. Actions: Mark duplicate (2+ entries), Exclude from totals, Confirm, Undo; reason flags also Edit reason. Entries
  are never changed: `isExcluded()` drops them from `dayInfo().total` and every total. Editing a reason keeps `origReason`.
- `load()` keeps an untouched copy of pre-phase data in localStorage `doselog.v1.before-phases`.
- Test: the Dec 10 backup gives 7/14/21/28-day totals 1 / 2 / 2.75 / 3 mg (`windowTotal()`), ending Dec 10.

## Legacy rules (v3, Nov 1 to Dec 10, 2026; in `planCore()`, legacy `checks()`, `warningSigns()`)
- The rules apply only from the plan start date (`inPlan()`, `planDay()`). Days before it (owner's earlier routine,
  Jul 10 to Sep 29) are kept for charts and totals, but the plan engine and warning signs ignore them.
- Day: a dose before 6 AM, or marked "haven't slept yet", belongs to the previous day.
- Day types by total: off 0, bridge 0.125, high 0.25 to 0.375, very high above 0.375.
- After a bridge (scheduled, late or tremor): next 0.125 after the current interval.
- After a single 0.25 day: off days = max(2, interval - 1). After a day above 0.25 (0.375 sleep exception included) or
  2+ high days in a row (`heavyRun()`): max(3, interval - 1). Then 0.125 (`offDaysAfter()`). The Oct 28 optional
  "3rd off day" rule (`skip3`) is superseded and removed.
- Interval "none": no scheduled 0.125, nothing follows a high day.
- Tremor dose: warn if any dose yesterday.
- "Other medication" entries (reason othermed) are notes only: dose 0, amount + name in the note.
  The day after one, a due 0.125 shows as "0.125 or off" (owner decides).
- Steps (v3): every 3rd day from Nov 1 (`PHASE3_START`), then planned steps in `settings.intervals` with `auto: true`:
  every 4th Nov 16, weekly Nov 30, none Dec 14 (`PHASE3_STEPS`, 14 days apart). Planned steps start on their date by
  themselves, no widen button. "Hold this step 1 more week" shifts all future steps +7 days (`shiftSteps()`, with Undo).
  Settings "Current step" restarts the ladder from today (`scheduleSteps()`). High days never change the step.
- Hard limits (warn, never block): above 0.25/day unless sleep exception (max 0.375), 0.125 two days
  in a row, 4th high day in a row, sleep exception two nights in a row or more than 2 in rolling 30 days.
- Warning signs: 2+ tremor doses in rolling 30 days; more than one very high day; 3+ high days within
  7 days that aren't one consecutive run; high days rising across three consecutive 28-day blocks.
- Trends tab: weekly mg stacked bar chart (Mon to Sun, bridge vs high, last 12 weeks) with tap readout
  and table; weekly totals are also appended to the copied log.
- Bridge start: Sep 30, 2026 (settings.startDate). Old data is migrated in `migrate()` (v3 rewrites intervals from Nov 1).
