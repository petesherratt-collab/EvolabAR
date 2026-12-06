# Status

**Reviewed:** 2026-12-06 · evolab codex/causal-1-3@2050f87 (main unchanged at 4f875b9) · Adaptive_Router main@51900b2 (unchanged) · change-signals main@1bed3e4 (unchanged), data@0c45d82

**Heading:** Both lines now reach the same position from their own tasks: combining model answers has not raised accuracy, and code is the comparator a model must survive. Confidence medium. Last prediction (H-004): weak HIT. Record: 1 invalid hit, 2 misses, 1 weak hit.

## Needs your decision
1. **CONTESTED S-09, now resolvable.** EvoLab's 1.6 ran. With complete identical evidence, all four conditions tied on 36/36 tasks. Suggestion: lift CONTESTED and revise S-09 to "neither line has measured combining answers raising accuracy over a single strong reader; the Router uses agreement as a check and a flag".
2. **CONTESTED S-07, now resolvable.** EvoLab made a rule-based selector a mandatory comparator and built a code-only reporting baseline. Suggestion: lift CONTESTED and reword S-07 to "a model must survive a deterministic comparator; where rules are public, code is also the ceiling".
3. **New CONTESTED S-08.** EvoLab no longer gates tasks against scripts; it publishes every rule. Retire S-08, or keep only its observed parts?
4. **CONTESTED S-05, carried.** Suggestion: retire.
5. **Hub repo.** Still at 2b6903b. The three patches from 2 December were not applied; this review adds a fourth commit. Push not permitted from here.
6. **Carried:** project instructions call the Router closed.
- No BALANCE flag. No new proposals. HOLD D-0025/D-0035 (change-signals) waits for 2027-01-05.

## Admitted this review
- D-0028 → S-09 evidence (1.6: four-way ties on identical packets)
- D-0029 → S-07 evidence (code as mandatory comparator and ceiling)
- D-0030 → S-04 refined (certificate-or-abstain proof contract)
- D-0031 → S-02 refined (self-consistent answer contradicting its rationale)
- D-0032 → S-08 CONTESTED
- D-0033 → S-06 refined (bands did not order errors)

## Rejected this review
- D-0034 coverage and abstention accounting: fails test 1 (Cross-line); the Router already reports served share

## Line-only activity
- EvoLab: 1.6 pilot ($1.83), 36-task study ($7.17), repair comparisons ($0.72, $3.25), precision reviews, offline acquisition feasibility and revision V2, selection design (proposed, not authorised). Total paid ≈ $13 in four days.
- Router: no commits since 2026-11-25.
- change-signals: daily polls only; step-B majority rule in force.

## Synthesis size and balance
- Entries: Shared method 4 · Connections 2 · Tensions 2 · Open problems 2 · Joint experiments 0 (total 10; ±0). Contested: S-05, S-07, S-08, S-09 (two of them resolvable).
- Entries citing EvoLab 10/10 · Router 10/10
- Admissions over the last 5 reviews: 6 · 5 · 5 updates · 2 updates · 6 updates. This review: EvoLab-sourced 6, Router-sourced 0.
- Proposals hosted: EvoLab 0 · Router 0
- Balance judgement: the swing to EvoLab follows activity, not distortion. Router evidence still carries S-07 and S-09 and the Router's paused witness design frames S-04. Router terms are kept in its own entries.
