# Feature: LiquidityFlowAuse — Edición Visual (P0 + P1)

## Objective
Convert the shipped zone/structure visualiser into a polished visual reading tool:
a chart-side dashboard, lifecycle-styled zones, demoted trade marks, controlled
drawing density, and organized inputs/theme. Scope stays exactly as declared in
README: **a zone/structure visualiser, NOT a measured entry system**. Zero new
trading logic; every measurement output must remain byte-identical in value.

## Problem / Why
The indicator's only honest value is reading clarity. Today drawing is functional
but noisy: zones all look alike regardless of state, signal labels compete with
the map, no at-a-glance state panel, drawing density unbounded near Pine limits.
Owner approved proposal "Edición Visual" (P0+P1) on 2026-11-16.

## Scope (authorized)
- T1 dashboard module (P0-1): new `src/modules/dashboard.pine`, table with active
  session, nearest liquidity zone per side + ATR distance (atrH4 anchor),
  live imbalance count, last structure break (side/age), module health.
- T2 zone states & decay (P0-2): `liquidity-zones.pine` + `imbalance-detector.pine`
  presentation only — color by lifecycle (active/mitigated/broken) + age fade.
- T3 signal demotion (P1-1): `signal-engine.pine` marks default OFF behind input,
  subtle dots when on.
- T4 density control (P1-2): draw only nearest N zones per side (default 6),
  within maxZoneDistanceATR; explicit Pine drawing budget.
- T5 inputs & theme (P1-3): input groups per module, color inputs, dark/light
  preset; README "how to read the chart" section.

## Constraints
- No new signal logic; no new claims. Measurement DIAG values unchanged.
- Pine v5; modules spliced at [CONCATENATION POINT] via `node scripts/build.mjs`.
- No package.json — run node scripts directly. Windows PowerShell 5.1: no `&&`.
- Repo language convention: neutral LatAm Spanish for docs/comments/AGENTS.md.
- Conventional commits, NO AI attribution (repo AGENTS.md rule).
- Each task = one work-unit PR stacked to main (user choice 2026-11-16).

## Tasks
- [x] T1 dashboard module — branch feat/visual-dashboard — commit 27e0515, PR #34 merged (ab3b30a)
- [x] T2 zone states & decay — branch feat/visual-zone-states — PR #35 merged (741c9f1)
- [x] T3 signal demotion — branch feat/visual-signal-demotion — commits 6f47eff + 371e269 (docs/spec) — PR #36
- [x] T4 density control — branch feat/visual-density — commits 1f9bdb1 (code) + 5ac7ae2 (smoke pin) — PR #37
- [ ] T5 inputs & theme + README — branch feat/visual-theme

## Acceptance criteria (per task and global)
- `node scripts/build.mjs` green; `node backtest/smoke.mjs` 0 failed;
  `node backtest/run.mjs validate` GATE RESULT PASS 9/9.
- CI green on each PR (ruleset require-ci-on-main enforces), then merge to main.
- Measurement outputs (DIAG/proximity/lifecycle state values) identical to
  pre-change baseline; new purely-visual outputs exempt.
- dist SHA changes as expected only via presentation-layer code.

## Checks
- Applicable functional checks: build + smoke + validate gate each task.
- Owner visual validation on TradingView at milestones (screenshots).

## Route
Delegated writer per task (writer trigger: 2+ non-trivial files per task),
sequential, one writer at a time; orchestrator owns PR create/watch/merge.
TDD mode: repo-convention functional checks (smoke suite alongside code), not
strict RED-GREEN — source: repo convention from 2026-09/10 sessions.

## Delivery
Forecast ~1,800–2,200 authored lines → chained PRs, strategy **stacked-to-main**
(user choice 2026-11-16). Slice boundaries = T1..T5, one PR each.

## Progress
- Feature doc created 2026-11-16. Next: T1.
- T1 DONE (2026-11-16): writer ses_e1952a1f6ffebZkXKKtSKl18Y3. Commit 27e0515 (feat/visual-dashboard, +638/−34, 12 files), PR #34, merged to main as ab3b30a. src/modules/dashboard.pine (155 spliced lines) + interface exports in 3 sibling modules + strategy mode table moved top_right→bottom_right + SHA pin af2c2e3b…0d6866. Verification: build exit 0 (1508 lines, plots 12/64), strategy parity 6/6 byte-identical, smoke TOTAL 2156 failed 0 (writer + parent spot check), validate PASS 9/9. CI build-and-smoke green. Review: assess high_risk/unassessable (runtime opencode ineligible) → review-pending, NOT approved; RDD left on.
- Lessons recorded: SHA pin (build.mjs + smoke regex + ROUTE-A + AGENTS + ci.yml) must move in the same change as any dist SHA change; smoke specOrder regex matches every `| N | `path` |` row anywhere in the spec — keep new spec tables free of that shape; nearest-zone scan already exists in liquidity-zones for T4 reuse.
- T2 DONE (2026-11-16): writer ses_e1936e688ffexwBWi0RjV3xz7R. Branch feat/visual-zone-states. Presentation-only layer in liquidity-zones.pine + imbalance-detector.pine: color by lifecycle state (active / mitigated / broken=gray) via shared "Zonas (visual)" inputs declared in liquidity-zones (zoneStateColors, zoneAgeFade, zoneBullColor, zoneBearColor) and read by imbalance-detector (atrChart precedent); sticky visual-only brokenBar field stamped on close-through (open beyond one edge, close beyond the other); age fade in 4 integer steps anchored to each module's own age-cull horizon (maxZoneAgeBars / maxFvgAgeBars); restyle via box.set_* on the existing handle (one box.new per module, unchanged). New dist SHA c3e5624b…6c3e88, pin moved in the same change (build.mjs + smoke regex + ROUTE-A + AGENTS; ci.yml carries only the suite count). Smoke zone-states section: 32 checks, TOTAL 2156 → 2188 failed 0. Verification: build exit 0 (1697 lines, plots 12/64), strategy parity 6/6 byte-identical, validate PASS 9/9. Measurement parity: backtest/modules/*.mjs untouched; JS ports assert-purged of every visual token. NOT owned by T2: the "Zonas (visual)" labels are Spanish while every pre-existing input label is English (orchestrator's explicit instruction for this group; T5 inputs & theme may want to reconcile). Pre-existing on main, out of T2 scope: full `--diagnostic` build exceeds the 64-plot budget (67/64); single-section diagnostic builds work.

- T2 SHIPPED (2026-11-17): PR #35, merged to main as 741c9f1, CI green. Parent spot check: smoke re-run TOTAL 2188 failed 0 (coincide); assess high_risk/unassessable → review-pending, NOT approved; RDD left on.

- T3 DONE (2026-12-21): writer ses_de6432270ffekvakPCxfwdjFaR; independent verifier ses_d6460dc1cffehf6KId3TbLy8Tt PASS on all 7 checks (diff scope, visual contract, ungated alerts, measurement purity, SHA pin coherence, suite count, commit hygiene). Branch feat/visual-signal-demotion, commits 6f47eff (code, 6 files, +156/−52) + 371e269 (spec sync), PR #36. src/modules/signal-engine.pine: showSignals default false, title "Show Signal Marks", group "Signal Engine"; label.new blocks removed; two global-scope plotshape dots (shape.circle, size.tiny, no text, color.new green/red 55) gated inline by longSignalFired/shortSignalFired and showSignals; alert()/alertcondition() untouched and ungated. New dist SHA 765e101e…304fc5, pin moved in the same commit (build.mjs + smoke regex + ROUTE-A ×2 + AGENTS.md; ci.yml suite count). Smoke new section signal-marks = 16 checks, TOTAL 2188 → 2204 failed 0. Verification: build exit 0 (1693 lines, plots 14/64), strategy parity 6/6 byte-identical, validate PASS 9/9 (writer + verifier + parent spot check). docs/technical-spec.md synced (§7.4.1 wording, §7.6 plotshape block, §8.1 showSignals, §9.1 palette, §9.2 drawing types, §9.3 art, §12 suite count 2,204; removed phantom labelSize from §8.1/§8.2). Known drift left on purpose: backtest/modules/signal-engine.mjs comments still name label.new and stale Pine line refs (232-234) — code carries no visual token; spec §8.1 "Visual" group still lists pre-existing phantom inputs (T5 scope). RDD: off (clone_local, owner decision); assess high_risk/unassessable (opencode not eligible) — ordinary repo policy applies (CI + merge), nothing natively approved.

- T3 SHIPPED (2026-12-22T02:48Z): PR #36, merged to main as 1b5606e, CI build-and-smoke green (7s). Parent spot check: build 1693 lines / plots 14/64, strategy parity 6/6 SHA 765e101e…304fc5, smoke TOTAL 2204 failed 0, validate PASS 9/9 (coincide). RDD off (clone_local) → ordinary repo policy; nothing natively approved.

- T4 DONE (2026-12-22): writer ses_d64549174ffebQnQy7fnceur4K. Branch feat/visual-density, commits 1f9bdb1 (code, 8 files, +555/−54) + 5ac7ae2 (smoke pin), PR #37. Shared inputs zoneDensityLimit (bool, default ON) and maxDrawnZonesPerSide (int, default 6, minval 1, maxval 12) in group "Zonas (visual)", declared in liquidity-zones.pine and read (not redeclared) by imbalance-detector.pine. Visibility = distance gate `|close − ancla| <= atrH4 * maxZoneDistanceATR` (na(atrH4) = within; anchors: liquidity center, imbalance avg(top, bottom)) AND per-side rank among the N nearest (sides: liquidity center < close = below/demand else above/supply; imbalance stored isBull; tie-break (distance, index), lower index keeps the slot). Helpers f_sideCutoffIndex / f_gapCutoffIndex: repeated scalar min-scan O(n·N), no array allocation; hidden = restyle existing box fully transparent (color.new(base, 100)), visible = unchanged T2/legacy style; pass gate zoneStateColors or zoneAgeFade or zoneDensityLimit; toggle OFF restores pre-T4 drawing. No new box.new, box.delete unchanged (2 per module), records keep 7 fields. Explicit budget in spec §5.3.1 (200 + 60 = 260 <= 500 allocated; drawn <= 2·N per module / 4·N both; 24/48 at N=12). New dist SHA e077fa81…984d6e, pin moved in the same commit (build.mjs + smoke regex + ROUTE-A ×2 + AGENTS.md; ci.yml/AGENTS/spec suite count 2,235). Smoke: new section density = 31 checks; zone-states edited 4→6 shared inputs (still 32); TOTAL 2204 → 2235 failed 0. Spec synced (§5.3.1, §8.1 inputs, §9.4, new §9.5, §12 counts 2,235 / 41 input / 86 color / 9 f_*). Verification: build exit 0 (1944 lines, plots 14/64), strategy parity 6/6 byte-identical SHA reproduced, validate PASS 9/9 (writer + verifier + parent spot checks). Independent verifier ses_d644804d0ffeL7VmBnUrJxRIhG: PASS on diff scope, measurement purity, inputs contract, algorithm (line-by-line + JS fuzz 40,169 cases 0 mismatches; far-zone-rank equivalence 60,000 cases 0 mismatches), mechanism, budget, SHA pin, suite count, spec counts, commit hygiene; its only literal FAIL was the brief's grep-zero clause colliding with the historical T3 SHA note in this doc (not a defect). Observation fixed in 5ac7ae2: the static check pinned the lexicographic advance but not the min-selection direction (d < bestDist) — same check, count unchanged. Known drift left on purpose: no Pine compiler, so helper runtime semantics await owner visual check in TradingView; §8.1 "Visual" group phantom inputs (T5); full `--diagnostic` plot overflow (67/64); backtest/modules/signal-engine.mjs stale comments. Also corrected the stale T2 checkbox (its SHIPPED record was already in this doc). RDD: off (clone_local, owner decision); assess high_risk/unassessable (opencode not eligible) — ordinary repo policy applies (CI + merge), nothing natively approved.

## Next step
T5 (inputs & theme + README "how to read the chart") next — not started. T4 delivered in PR #37.

Repository-relative locator: odd/tasks/visual-polish-p0-p1.md
