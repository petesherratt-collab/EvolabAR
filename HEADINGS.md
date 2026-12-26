# Headings

Append-only. Each review scores the previous prediction before writing a new heading.

## H-001 · 2026-11-17

**Previous prediction:** none (first review).

**Heading:** Interpretation. Joint work is gated on EvoLab's next generator version. Until a development run shows tasks hard enough to leave headroom, no cross-line experiment has anything to measure. The Router is closed and contributes constraints (S-02, S-05), not new results.

**Basis:** D-0005, D-0006, D-0007, D-0008; S-04, S-05, S-06.

**Confidence:** Medium. EvoLab's development results explicitly recommend a new generator version before evaluation. Peter could still authorise evaluation on causal-1.0 or move EvoLab elsewhere.

**Prediction:** By the next review, EvoLab commits a new generator version identifier (successor to `causal-1.0`) with an evidence-budget rule derived mechanically from each task's minimum sufficient cost.

**What would change it:** EvoLab generates an evaluation seed for causal-1.0 without a new version, or the Router opens a successor question under its reopening conditions.

## H-002 · 2026-11-18

**Previous prediction (H-001):** EvoLab commits a successor to causal-1.0 with a budget derived mechanically from minimum sufficient cost. **Scored HIT, but invalid as a test.** causal-1.1 (2026-11-12) set each budget to the minimum sufficient cost plus a frozen 2/3/4-unit reserve. That was committed before H-001 was written, which happened because the first review read only `main`. The heading was right about EvoLab and wrong about the Router: it said the Router would stay quiet, and the Router reopened on 2026-11-15.

**Heading:** Interpretation. Both lines have adopted a code-only floor (S-07). The joint work is moving towards one question: where does reading by a model beat a program written by someone who knows the format? The Router has measured part of the answer on prose (S-08). EvoLab has shown its current task text gives models nothing to do beyond what a script does. EvoLab's own question, whether communication beats a strong single agent, is at risk of being reframed in Router terms (see BALANCE in STATUS).

**Basis:** D-0009, D-0010, D-0011, D-0012, D-0013; S-07, S-08, S-09, S-10.

**Confidence:** Medium. Both repos' latest handoff and results documents name this as the next step. One session produced both code-only arms, so the convergence partly reflects a single direction of work, not two independent lines arriving at it.

**Prediction:** By the next review, EvoLab commits a generator version whose acceptance audit rejects tasks that `scripted_code`, or a stronger script, already solves.

**What would change it:** EvoLab pays for another development run on a generator that has not been checked against `scripted_code`. Or the Router's next work moves away from reading steps, for example to cheaper learning rosters only.

## H-003 · 2026-11-22

**Previous prediction (H-002):** EvoLab commits a generator version whose acceptance audit rejects tasks `scripted_code` already solves. **Scored MISS.** Causal-1.6 went the other way. It disclosed the numeric probability model, separated reasoning from acquisition, and has no code-only gate (D-0018). This says H-002 over-read a convergence that came from a single session working both repos. EvoLab's own line moved to isolating its own question.

**Heading:** Interpretation. The lines are moving apart again. The Router has paused with a bounded claim (write the job as code once, keep models for what is new) and will not restart without a real task that repeats. EvoLab is isolating communication under identical evidence, with code's answer known in advance as a ceiling. No joint front is active. For now the hub mainly holds constraints and corrections (S-07, S-09 contested).

**Basis:** D-0017, D-0018, D-0019, D-0021, D-0022; S-07, S-09, S-10.

**Confidence:** Medium. The Router's pause note is explicit. EvoLab's 1.6 pilot is prepared but unauthorised, so its direction is set but its result is unknown.

**Prediction:** By the next review, no new Router experiment plan is frozen. Only tools or examples are added.

**What would change it:** The Router restarts on a real repeating task. Or 1.6 pilot results show a communication effect under identical packets, which would make S-09 a live joint question.

## H-004 · 2026-12-02

**Previous prediction (H-003):** no new Router experiment plan frozen; only tools or examples added. **Scored MISS.** The Router restarted on 2026-11-25 and froze six plans that day (flag fallback, race alongside, agreement race, Phase C, long stream, fast adoption). Second miss in a row, and both misses under-predicted the Router. The Router moves in single-day bursts from one work session, which a two-week view of its pause note did not anticipate. The heading has now turned each review (gated → converging → apart → now). The turns follow those bursts, not changes in either line's question.

**Heading:** Interpretation. The Router has a real task and is now measuring outside both repos, with nothing decisive due before 2027-01-05. EvoLab has not moved since 2026-11-21 and waits on your decision to fund the 1.6 pilot. The only live joint front is agreement and disagreement (S-06, S-09): the Router now uses agreement as a check and a flag, not as a way of combining answers, and EvoLab's 1.6 would test combination under identical evidence.

**Basis:** D-0023, D-0024, D-0025; S-06, S-09.

**Confidence:** Low. Two predictions in a row have missed, and both lines now depend on events outside the repos (your authorisation; a daily feed).

**Prediction:** By the next review, the Router's new commits concern change-signals or `real_tasks/` and it freezes no new plan on a synthetic bench.

**What would change it:** The Router returns to synthetic benches (for example, more adoption-timing runs). Or the 1.6 pilot runs and shows a communication effect under identical packets, which would make S-09 a live joint question.

## H-005 · 2026-12-06

**Previous prediction (H-004):** the Router's new commits concern change-signals or `real_tasks/` and it freezes no new plan on a synthetic bench. **Scored HIT, weakly.** The Router made no commits at all, so only the negative half was tested. The heading itself was wrong about EvoLab: it said EvoLab was waiting, and EvoLab ran its whole 1.6 programme within four days. The hub's misses keep coming from burst activity in whichever line it calls quiet. Record: 1 invalid hit, 2 misses, 1 weak hit.

**Heading:** Interpretation. The two lines have reached the same position from different tasks, this time through EvoLab's own work, not a shared session. Combining model answers has not raised accuracy in either line (S-09). Code is the comparator a model must survive and, where rules are public, the ceiling (S-07). EvoLab's next question is evidence selection, measured against an exact planner and an adaptive rule-based selector. The open joint question is where a model beats a strong public-rule policy at all.

**Basis:** D-0028, D-0029, D-0030, D-0032; S-07, S-09.

**Confidence:** Medium. Both lines' own reports state the conclusions. Low only on timing, because both lines move in bursts.

**Prediction:** By the next review, EvoLab implements the adaptive public-rule selector (marked "implementation pending") before any paid acquisition-selection run.

**What would change it:** EvoLab funds a paid selection run without that comparator, or a model condition beats the adaptive selector on evidence quality at equal cost.

## H-006 · 2026-12-11

**Previous prediction (H-005):** EvoLab implements the adaptive public-rule selector before any paid acquisition-selection run. **Scored HIT.** The acquisition V2 pilot (frozen 7 December) ran bundle-aware gain per cost, cheapest, random and the exact planner on the same worlds as the model arms. Two hits in a row now; the heading's read on EvoLab's method held even through a fast burst.

**Heading:** Interpretation. Both lines have exhausted the tasks where code already knows the answer and are moving to real work. EvoLab now repairs real defects in its own code, its first task with no code ceiling. The Router hardens its product path and waits on change-signals, where step A looks like a judgement code cannot capture. The joint question is shifting from "does combining models help?" (answered no so far, S-09) to "how do you show a check is worth having when natural errors are rare?" (S-11).

**Basis:** D-0036, D-0037, D-0038, D-0040; S-07, S-09, S-11.

**Confidence:** Medium. Both lines' own reports say further synthetic runs are not justified. Timing is still burst-driven.

**Prediction:** By the next review, EvoLab runs its prepared v3 maintenance pilot ($3 cap) and reports official accepted repairs per arm with the secondary diagnostic kept separate.

**What would change it:** EvoLab returns to a synthetic causal task family, or change-signals' read shows step A adopted as code.

## H-007 · 2026-12-26

**Previous prediction (H-006):** EvoLab runs its v3 maintenance pilot ($3 cap). **Scored MISS.** The branch holding it has no commits since 2026-12-10. EvoLab moved on its older evolutionary lab instead, and the Router moved to the owner's bank data. The heading was right that work would turn to real tasks, and wrong about which line would do it first. Record: 1 invalid hit, 3 misses, 1 weak hit, 1 hit.

**Heading:** Interpretation. Both lines have now tested models against cheap code on repeated runs. In both, code or independent checking carried the result: newcomers in EvoLab, an adopted program and cross-provider agreement in the Router. The joint question is narrowing to how well checks work on errors that arise naturally in programs, and to how many runs a comparison needs.

**Basis:** D-0042, D-0043, D-0044, D-0045; S-07, S-09, S-11, S-12.

**Confidence:** Medium. The Router's evidence is on real data across several runs. The EvoLab half comes from work done in the hub's own conversation, so the convergence is weaker than it looks.

**Prediction:** By the next review, the Router commits bank weekly V11 results with 0 wrong answers served unmarked.

**What would change it:** An audit meets a natural program error, or the change-signals read on 2027-01-05 shows models agreeing where no program can be written.
