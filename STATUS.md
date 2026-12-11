# Status

**Reviewed:** 2026-12-11 · evolab codex/causal-1-3@0582758 (main 4f875b9) · Adaptive_Router main@d78b054, ccr-23487558@a5e0c6b · change-signals main@0e45d0e, data@072799c

**Heading:** Both lines have run out of tasks where code already knows the answer and are moving to real work; the open joint question is how to show a check is worth having when natural errors are rare. Confidence medium. Last prediction (H-005): HIT. Record: 1 invalid hit, 2 misses, 1 weak hit, 1 hit.

## Needs your decision
1. **Four CONTESTED entries, unchanged since 6 December.** S-09 and S-07 have more supporting evidence this review; S-08 and S-05 are as before. Suggestions stand: lift CONTESTED and reword S-09 and S-07; retire S-08 and S-05. Reply "go with your suggestions" to apply them.
2. **Hub repo still at 2b6903b.** Five commits now wait as patches (0001–0005). Push is not permitted from here.
3. **Carried:** project instructions call the Router closed.
- No BALANCE flag. No new proposals. HOLD D-0040 (change-signals step A) waits for 2027-01-05.

## Admitted this review
- D-0036 → S-09 evidence (split evidence cost no accuracy; review changed nothing)
- D-0037 → S-07 evidence (models beat rule heuristics, not the exact planner)
- D-0038 → new S-11 (error-catchers tested only on planted faults, or not at all)
- D-0039 → S-02 refined (two programs sharing a fault agree on every input)

## Held / rejected this review
- HOLD D-0040: one live step-A code attempt got 29/49 (base rate 25) and was rejected. Waiting for 2027-01-05.
- REJECT D-0041 "cost per accepted repair" as S-10's shared unit: fails test 3 (New)

## Line-only activity
- EvoLab: acquisition V2 pilot ($0.07), collaboration review ($0.36), distributed information ($0.08), real-defect maintenance tasks M01–M05 and a paid repair campaign ($0.29; solo 1/5, team 0/5, nine stopped at token limits). v3 maintenance pilot ($3 cap) prepared, not run.
- Router: rule probes V10–V35 (independent second program, holds, recovery, repairs); safety net made default; product-path smoke tests V1–V7. V25 onwards and the smoke tests are on the branch, not main. A pressure-test review of the 25 November findings was added.
- change-signals: Amendment 4 fixed two Router faults that had blocked step-A code writing; health check added.

## Synthesis size and balance
- Entries: Shared method 4 · Connections 2 · Tensions 2 · Open problems 3 · Joint experiments 0 (total 11; +1). Contested: S-05, S-07, S-08, S-09.
- Entries citing EvoLab 11/11 · Router 11/11
- Admissions over the last 5 reviews: 5 · 5 updates · 2 updates · 6 updates · 4 (one new). This review: EvoLab-sourced 2, Router-sourced 1, both 1.
- Proposals hosted: EvoLab 0 · Router 0
- Balance judgement: both lines active and both shaping entries. No distortion found.
