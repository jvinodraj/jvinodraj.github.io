PAGE: 5k-sub20-tracker.html on jvinodraj.github.io (static, GitHub Pages)
Shared assets: assets/site.css, assets/site.js, assets/analytics.js, theme via
localStorage 'theme' + data-theme on <html>.
Stack: single HTML file (2408 lines), inline CSS (tracker-* classes) and one IIFE script, no libs
(CDN only: @garmin/fitsdk module for .fit import, jszip script at l.145).
Storage: localStorage key '5k-sub20-tracker-v1', DATA_VERSION 1.
Last verified against the uploaded file: 2026-12-06.

TABS (anchor href -> section id), current = 9
Dashboard #tab-dashboard | Baseline #tab-baseline | Training Plan #tab-training-plan |
Log Workout #tab-log-workout | Load Management #tab-load-management |
Exercise Progression #tab-exercise-progression | Benchmarks #tab-benchmarks |
Analytics #tab-analytics | Settings #tab-settings
Spec wants 11 (adds Workout Calendar, A-skip Challenge). Today #calendar-list sits inside
#tab-training-plan (l.349) and #askip-section inside #tab-exercise-progression (l.477).
No ARIA tab roles, no hash routing (no hashchange / location.hash).

DATA MODEL (AppData, from defaultData() l.544)
version, settings{startDate, customStartDistanceKm, theme, paused}, assessments[],
programme{weeks[]}, workouts[], exerciseLogs[], readiness[], benchmarks[],
phaseStatus{}, currentWeek.
(Earlier note listed askipLog[] and calendarCompletions{}; not in defaultData. Verify before relying on them.)
PHASES: 6 x 4 weeks (Foundation, Strength & economy, Speed development,
Speed endurance, Race conditioning, Peak & taper). Deload every 4th week.
Goal: 5K < 20:00 (4:00/km). 20:00 exactly is NOT achieved; 19:59 is.

KNOWN ISSUES (status verified 2026-12-06; propose fixes only after my approval)
1. [VALID] Tab switch never re-renders: switchTab (l.606) builds 'render' + 'Tab-load-management'
   (hyphenated); hooks at l.2396-2404 are camelCase (renderTabLoadManagement). Load Management,
   Benchmarks, Analytics stay empty until something else triggers them.
2. [NOT REPRODUCED] renderPrescriptions() (l.1075) has no self-call; only caller is l.2398.
   Original claim: infinite recursion. Do not act on it.
3. [VALID] Benchmarks table is never rendered on load; renderBenchmarks is reassigned at
   l.2122-2123 (first def l.2081); saveBenchmark uses the global `event` (l.2105) and inline onclick.
4. [STALE] defaultData is a function returning a fresh object; no shared-object mutation.
5. [VALID] 12 x `|| null` parsing (l.778-787 and others) turns a valid 0 (pain, squat reps) into null.
6. [PARTLY STALE] Weekly distance, time to sub-20 and readiness are now computed in renderDashboard.
   Still open: class 'tracker-readiness-green' vs CSS '.tracker-readiness.green' (dot uncoloured);
   headline "Readiness: Green" is hard-coded; timeToSub20 uses `toLose <= 0` so 20:00 reads
   "Achieved"; "~N weeks" uses an unsupported 5 s/week constant; PB shows 0:00 when blank;
   "Adherence" tile is really completed-weeks %.
7. [STALE] .tracker-expandable uses <details>/<summary> correctly (l.1790).
8. [VALID] Undefined styles: .tracker-section-head, .tracker-btn.active, phase-status colours
   (.tracker-phase-status.<state>), .tracker-status.paused.
9. [VALID] fmtMmSs defined twice (l.704, l.736); the first is dead code.
10. [VALID] Charts (drawChart l.2166): only first/last x labels, no y values, sized once, no resize handling.

NEW FINDINGS (2026-12-06)
11. Tab bar: .tracker-tabs has flex-wrap: wrap, so tabs wrap into several rows at 375px.
12. 11 x <table class="tracker-table"> with no overflow wrapper (horizontal overflow risk).
13. Inputs use font-size .9rem (iOS zoom on focus); ~80 inline style="" attributes; message divs not aria-live.
14. Dashboard lacks today's workout, latest load recommendation, phase progress bars, planned vs actual km.
15. jszip <script> (l.145) is render-blocking (no defer).

OUTSTANDING / UNVERIFIED
- assets/5k-sub20-tracker-og.png existence not verified (not in uploads).
- Spec section 19 disclaimer text and per-panel empty states not checked.
- Data fields for today's workout / planned km on the dashboard not located.

HANDOFF STATUS
UI/UX handoff issued 2026-12-06: Part A fixes (A1-A8) + Part B redesign (B1-B7). Awaiting dev agent.