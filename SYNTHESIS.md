# Synthesis: EvoLab × Adaptive Router

Reflects the commits in `sources.lock` (main plus active work branches in each
repo; last reviewed 2026-12-26).
Every entry cites committed files. Observed results, deterministic derivations
and interpretations are kept separate. Interpretations are marked.

## 1. Shared method

### S-01 · Models propose; deterministic code decides; no LLM judge
Both lines give models a proposal role only and leave scoring, acceptance and
authority to deterministic code. Neither uses a model-based grader.
- `evolab@111c4f4:README.md` ("The local model is a proposal generator. Deterministic code owns…")
- `evolab@111c4f4:COLLECTIVE_INTELLIGENCE_B0_PROTOCOL.md` §4.1, §13
- `Adaptive_Router@06f1d55:BUILD_HISTORY.md` Standing rule 10; "Core methodological principle"
- Decision: D-0001

### S-02 · Output conformance is not semantic correctness
Both lines found that a correctly shaped output can still be wrong. EvoLab
requests strict JSON Schema output, but its local semantic checks stay
authoritative. The Router's contracts catch format and type failures but admit
same-typed wrong values.
- `evolab@111c4f4:COLLECTIVE_INTELLIGENCE_B0_PROTOCOL.md` amendment 0.1-C
- `Adaptive_Router@06f1d55:RESEARCH_ENDPOINT_2026-09-22.md` "What remains useful"; `README.md` "Explicit runtime requests"
- Decision: D-0002

Refined 2026-12-06 (D-0031): EvoLab found a final report whose free-text
rationale was correct (both XORs, the intersection, 7/11) while its structured
diagnosis and probabilities named a different candidate. The defect was in the
provider's raw response, not the parser. The diagnosis was the highest-probability
candidate, so an internal-consistency check passed it; that check passed all 312
reports, including all 17 posterior mismatches. Schema conformance and agreement
between output fields are both distinct from correctness.
- `evolab@2050f87:collective_runs/CAUSAL_V16_OUTPUT_CONSISTENCY_AUDIT_20261204_REPORT.md`

Refined 2026-12-11 (D-0039): the Router's rule check compares an adopted
program with a second, independently written program on 200 generated inputs. When
a planted second program shared the planted fault (rule probes V19), the two agreed
on every input and the check could not see the fault; the 25% audit sample let 18
late-fault answers through. Agreement between two model-written programs is not
correctness, as agreement between a report's own fields was not in EvoLab (D-0031).
- `Adaptive_Router@d78b054:FAST_PATH_RULE_PROBES_V19_PLAN.md`; `BUILD_HISTORY.md` "Rule probes V19"

### S-03 · Prospective freezes, preserved failures, no silent reruns
Both lines freeze rules before generation, keep failed and invalid attempts with
their cost, and treat negative results as results. Retries get new identities.
- `evolab@111c4f4:COLLECTIVE_INTELLIGENCE_B0_PROTOCOL.md` §12.5, amendments 0.1-E, 0.1-F; `collective_runs/DEVELOPMENT_RESULTS_20261111.md`
- `Adaptive_Router@06f1d55:RESEARCH_ENDPOINT_2026-09-22.md` "Conditions for reopening"; `BUILD_HISTORY.md` Standing rules 1, 16
- Decision: D-0003

### S-07 · A model condition must beat a code-only floor — CONTESTED (2026-11-22)
Both lines now run a condition with no model: a program written by someone who
knows the task format, seeing only what the agents see. EvoLab states the rule
directly: a model condition is worth its compute only where it beats this
program.
Observed (EvoLab, causal-1.0 development split only): `scripted_code` reached
Brier loss 0 on all nine tasks at exactly the minimum sufficient cost. No model
condition beat it on any task.
Observed (Router, planned jobs V3, 8 shapes, 160 jobs): keyword rules frozen
before the texts existed read 148/160 texts correctly. Models reading the same
jobs (ceiling arm D) read 160/160. The planning router beat code-only on
correctness (+6.3 points, interval +1.3 to +11.3). The plain whole-task race did
not clear zero (+4.4, interval −0.6 to +9.4). Code-only was about 10,000 times
faster.
Provenance: both arms came from one work session (branch `ccr-23487558-3yzwx4`
in both repos), following a suggestion made in the hub conversation on
2026-11-17. The hub is not an independent witness for this entry.
- `evolab@ac36da7:CODE_ONLY_CONDITION_AMENDMENT_0_1_G.md`; `collective_runs/SCRIPTED_DEVELOPMENT_RESULTS_20261117.md`
- `Adaptive_Router@dcecd34:README.md` "Planned jobs V3"; `FAST_PATH_PLANNED_V3_PLAN.md`; `code_only_v1_scores.json`
- Decision: D-0009

**Further Router evidence (2026-11-22, D-0021).** On real data (the owner's
Monzo export, 1,934 test transactions), a code-only lookup table got 84.6%,
models alone 63.6%, and code first with the race for new merchants 94.9%. A
model was needed for 3% to 16% of transactions. The Router's bounded claim at
its pause: write the job as code once, and keep models for what is new.
- `Adaptive_Router@2e46cee:RESEARCH_PAUSE_2026-11-21.md`; `REAL_BANK_V1_PLAN.md`; `real_bank_v1_summary.json`

**New evidence (2026-11-22), contesting the EvoLab half of this entry (D-0018).**
EvoLab's causal-1.6 design (branch `codex/causal-1-3-development`) has no
code-only condition, and that branch does not contain amendment 0.1-G.
Observed: 1.6 discloses the numeric probability model to every agent, and its
reasoning experiment gives every condition the same fixed packet. It scores
each report's squared distance from the exact posterior given the acquired
evidence. That posterior is used only as an offline diagnostic.
Interpretation: in 1.6 the code-only answer is known in advance, and EvoLab
treats it as a ceiling to measure distance from, not a floor to beat. That is
a different use of code than the Router's. Whether "both lines require a model
condition to beat code" still holds for EvoLab is for Peter to decide.
- `evolab@dd8a47d:CAUSAL_1_6_DEVELOPMENT_DESIGN.md` "Questions and comparisons", "Scores and interpretation"

**New EvoLab evidence (2026-12-06, D-0029). Resolvable: see STATUS.**
Observed: EvoLab now uses code in both roles. As a comparator to beat: its
acquisition-selection design makes an adaptive public-rule selector a
"mandatory stronger deterministic comparator", and a deterministic proof-contract
baseline solved every supported reporting case (16/72 episodes, 22.2% coverage)
with no model. As a ceiling: an exact planner on the same public model sets the
expected-quality limit, which EvoLab states no model can beat. In the 36-task
study the public decoder recovered the correct regime in all eight acquisition
reports the models got wrong.
Interpretation: the EvoLab half of S-07 holds again, in a wider form. Both lines
require a model condition to survive a deterministic comparator, and EvoLab adds
code as a known ceiling where the rules are fully public.
- `evolab@2050f87:CAUSAL_ACQUISITION_SELECTION_DESIGN_20261205.md` (proposed design, not executed)
- `evolab@2050f87:collective_runs/CAUSAL_V16_RELATIONAL_PROOF_CONTRACT_REPORT_20261204.md`
- `evolab@2050f87:collective_runs/ACQUISITION_REVISION_V2_REPORT_20261205.md`; `collective_runs/CAUSAL_V16_EXPLORATORY_36_REPORT_20261204.md`

**Further EvoLab evidence (2026-12-11, D-0037).** In the acquisition V2 pilot
(six known-profile tasks, $0.07) both model conditions had lower realised gap
(0.094) than three rule-based selectors on the same worlds: cheapest package
0.271, random 0.204, bundle-aware gain per cost 0.169. They spent more evidence
than gain per cost. The exact public planner remains a full solution, and EvoLab
concludes a further model study "needs the separate research rationale". In the
distributed-information pilot, a lossless deterministic reference "already solves
every world". Observed: on EvoLab's public-rule tasks models can beat simple rule
selectors but not the exact rule-based optimum.
- `evolab@0582758:collective_runs/ACQUISITION_V2_PILOT_20261207_REPORT.md` "Deterministic comparisons"; `collective_runs/DISTRIBUTED_INFORMATION_PILOT_20261209_REPORT.md`

**Further EvoLab evidence (2026-12-26, D-0042).** EvoLab put a local model in a
search role: Gemma 3 4B proposed trading strategies on a five-field grammar, and
code checked, scored and selected them.
Observed: against 21 runs per seed of plain mutate/crossover code, neither model
arm separated on training fitness (2 of 6 runs above the operator median in
each). The model ended above all 21 on one market of three and at or below the
median on the other two. None of its 12 runs beat all 21 on test return.
Observed: adding random newcomers to the plain code, with no model, met its
frozen test on 12 new markets (training 7 better, 1 worse, 4 tied, p = 0.035;
test 7, 0, 5, p = 0.008).
Interpretation: the Router's endpoint says a model-search role "must survive
comparison with ordinary deterministic code". Here it did not, reliably. The
floor should also be the best cheap code, not the first code tried. One
small grammar only. This sits beside the Router's closed local-authority line
and does not reopen it.
Provenance: EvoLab's long-run line was designed and written up in the hub's own
conversation. The hub is not an independent witness for this evidence.
- `evolab@4056c99:OPERATOR_SPREAD_RESULTS.md`; `NEWCOMERS_RESULTS.md`; `LONG_RUN_CLOSING_SUMMARY.md`
- `Adaptive_Router@21bcb39:RESEARCH_ENDPOINT_2026-09-22.md` "Conditions for reopening"

## 2. Connections

### S-04 · EvoLab supplies a task family with a mechanically exact answer
`causal-1.0` generates fictional fault-isolation tasks whose correct answer and
evidence-conditioned posterior are computed by an exact oracle, without model
judgment. The generator is frozen and passed a 225-task offline audit and
public-view leakage probes. For this task family, a successor Router question
could state the "completely specified bounded correctness claim" its reopening
conditions require.
Boundary: this is a validator for EvoLab's synthetic domain only. It does not
supply a semantic validator for the Router's own workloads (structured JSON,
labels, bullets).
Interpretation: the nearer Router analogue is the paused verifiable-witness
design (`d2174f1`), which also separates finding an answer from checking it.
- `evolab@111c4f4:COLLECTIVE_INTELLIGENCE_B0_PROTOCOL.md` amendments 0.1-D, 0.1-E; `collective_runs/CAUSAL_GENERATOR_AUDIT_DEV.md`
- `Adaptive_Router@06f1d55:RESEARCH_ENDPOINT_2026-09-22.md` "Conditions for reopening"
- `Adaptive_Router@d2174f1:VERIFIABLE_WITNESS_ROUTING_V1_PLAN.md`
- Decisions: D-0004 (original framing rejected), D-0005

Refined 2026-12-06 (D-0030): EvoLab has implemented, offline, the pattern the
Router's paused verifiable-witness design proposed. A model may submit one
structured certificate or abstain. A deterministic verifier checks it against the
purchased evidence and builds every final field from the verified result. A
rejected certificate yields no report and no fallback answer. Bounded: no
model-generated certificate has been evaluated; the one supplied certificate was
constructed offline; scope is easy/moderate relational packets (16/72 episodes).
- `evolab@2050f87:CAUSAL_1_6_RELATIONAL_PROOF_CONTRACT.md`; `collective_runs/CAUSAL_V16_RELATIONAL_PROOF_CONTRACT_REPORT_20261204.md`
- `Adaptive_Router@d2174f1:VERIFIABLE_WITNESS_ROUTING_V1_PLAN.md`

### S-08 · The Router's unseen-text method is a ready-made gate for EvoLab's next generator — CONTESTED (2026-12-06)
Observed (EvoLab): in causal-1.0 the evidence text is templated and names the
candidate groups outright. EvoLab's own recommendation is that the next
generator fail any task `scripted_code` (or a stronger script) already solves,
using varied wording, mappings that must be inferred and noisy channels.
Observed (Router): on prose written by a model outside the roster and
hand-checked, frozen keyword rules failed on complaints with no complaint word,
places missing from their lists, negations and meetings described only by
subject. Models did not fail on these texts.
Interpretation: the Router's V3 procedure is a working protocol for that EvoLab
gate. Freeze the script before the text exists, have an out-of-roster model write
the text, then hand-check it. Its failure list shows which text features defeat
a template reader. Whether the same features defeat a script that has to *buy*
evidence, as opposed to reading prose, is untested.
- `evolab@ac36da7:collective_runs/SCRIPTED_DEVELOPMENT_RESULTS_20261117.md` "Reading"
- `Adaptive_Router@dcecd34:README.md` "Planned jobs V3"; `FAST_PATH_PLANNED_V3_PLAN.md`
- Decision: D-0011

**CONTESTED (2026-12-06, D-0032).** EvoLab's next designs went the other way.
Causal-1.6 and acquisition revision V2 disclose every rule publicly, so code
always succeeds and sets the ceiling. None gates tasks against a script. The
features that defeated models were not textual: in the 36-task study all eight
wrong acquisition reports came from the five tasks combining a stale cache with
inverted calibration (post hoc, five tasks), and the public decoder read each one
correctly. The Router found keyword code defeated by wording (negation, missing
words). Observed: what defeats code and what defeats models differ between the
two lines' tasks. The interpretation above, that the Router's V3 procedure is the
gate for EvoLab's next generator, no longer matches EvoLab's direction.
- `evolab@2050f87:CAUSAL_ACQUISITION_REVISION_V2.md`; `collective_runs/CAUSAL_V16_EXPLORATORY_36_REPORT_20261204.md` "The recurring error pattern"
- `evolab@dd8a47d:CAUSAL_1_6_DEVELOPMENT_DESIGN.md`

## 3. Tensions

### S-05 · Router requires a deterministic baseline; B0 has none — CONTESTED (2026-11-18)
Observed: the Router's reopening conditions require a deterministic baseline
arm, and any model-search role must survive comparison with ordinary
deterministic code. B0's four conditions are all model-backed (§9). No
deterministic acquisition policy is defined.
Observed: EvoLab's oracle computes exact candidate posteriors from any purchased
evidence set.
Interpretation: a deterministic policy that buys evidence along the oracle's
minimum sufficient path would likely reach near-zero loss on `causal-1.0`
tasks. This is not a defect in B0, whose question is collective versus single
agent. But any joint experiment run in EvoLab's arena must include such an arm,
or it cannot satisfy the Router's conditions.
- `Adaptive_Router@06f1d55:RESEARCH_ENDPOINT_2026-09-22.md` "Conditions for reopening"
- `evolab@111c4f4:COLLECTIVE_INTELLIGENCE_B0_PROTOCOL.md` §9; amendment 0.1-D
- Decision: D-0006

**New evidence (2026-11-18), contesting the claim above.** EvoLab amendment
0.1-G adds a deterministic condition, `scripted_code`, for development use. It
sits beside B0 and leaves the frozen files untouched. It reached loss 0 at
minimum cost on all nine causal-1.0 development tasks, so the interpretation
above is now observed. B0's frozen four-condition evaluation configuration
still has no deterministic arm, and `scripted_code` has not been run on the
causal-1.1 to 1.5 task sets.
Awaiting Peter: retire S-05 into S-07, or revise it to "B0's frozen evaluation
configuration has no deterministic arm".
- `evolab@ac36da7:CODE_ONLY_CONDITION_AMENDMENT_0_1_G.md`; `collective_runs/SCRIPTED_DEVELOPMENT_RESULTS_20261117.md`
- Decision: D-0010

### S-09 · Model agreement: a reliable label in the Router, the weakest condition in EvoLab — CONTESTED (2026-11-22)
Observed (Router): unanimous agreement among five racing models from several
providers is stored as a gate example. No stored request example was wrong in
timing V1, timing V2 or the majority follow-up. Exception: in jobs V2, three
probe examples contradicted the reference where the specification was silent
or weaker.
Observed (EvoLab): independent vote, which averages four isolated copies of one
model, had the highest mean Brier loss in causal-1.1, 1.2, 1.4 and 1.5 (partial),
and the second highest in 1.3. Its accuracy was 25%, 44%, 22%, 3/9 and 3/7.
Interpretation: two differences could explain this, and nothing yet separates
them. Router racers each see the whole task and come from different providers.
EvoLab voters each see a quarter of the evidence and are the same model. What
would settle it: an agreement condition that varies information partition and
model diversity separately. Any EvoLab version of that needs a protocol outside
B0, because B0 excludes mixed models.
- `Adaptive_Router@dcecd34:README.md` "Timing V1", "Timing V2", "Jobs V2", "Planned jobs V2" follow-up 1
- `evolab@b303534:collective_runs/CAUSAL_V11…V14_DEVELOPMENT_RESULTS_*.md`; `CAUSAL_V15_PARTIAL_RESULTS_20261117.md`
- Decision: D-0012

**CONTESTED (2026-11-22, D-0017).** EvoLab's 1.5 diagnostic audit gives a third
explanation, larger than either above. Its independent comparators were starved
of evidence by how the budget was split. Of 36 independent investigator and
synthesiser episodes on the four completed routed tasks, 17 budgets could not
cover the registry plus one active item. 35 ended with an exact posterior of
0.20 for every candidate. In those runs the vote averaged near-empty evidence;
it did not aggregate a quarter each. EvoLab concludes that the measured
contrast "cannot establish a pure communication benefit".
The interpretation above is therefore incomplete for EvoLab's 1.1–1.5 results.
The Router side stands, and now has more support: in the reading-fixes run,
answers flagged by racer disagreement were right 3 times in 17, against 135 in
143 unflagged (descriptive).
What would settle it: causal-1.6 gives every voter the same complete packet
from one model. Once run, it tests agreement with complete information and no
model diversity.
- `evolab@dd8a47d:collective_runs/CAUSAL_V15_DIAGNOSTIC_REPORT_20261119.md` "Why the independent comparators were so weak"
- `Adaptive_Router@2e46cee:README.md` "Reading fixes on the hard jobs"

**Further Router evidence (2026-12-02, D-0023). S-09 stays CONTESTED.**
Observed (Router, descriptive, reused V6 hard jobs): a race that served the
first answer two models agreed on, with no program, was 144/160 right. That is
+1.25 points over the plain race, not significant, at 1.24 times its time. The
Router's frozen test of "agreement alone gives the accuracy gain" was not met.
It concludes that the written program, not agreement, was the source of the
gain in race alongside V1. Re-deciding flagged answers by majority (flag
fallback V1) got 5 of 9 right, the same 5 the program got, and added time only.
Interpretation: in the Router, agreement now earns its place as a label for
checking code and as a flag on answers. It has not raised accuracy as a way of
combining answers. That narrows the Router side of the contrast above. EvoLab's
independent vote is a comparator for its communication question, not a test of
agreement, and nothing here changes how its 1.1–1.5 results should be read.
Causal-1.6 is still the test that would bear on the EvoLab side.
- `Adaptive_Router@51900b2:FAST_PATH_AGREEMENT_V1_PLAN.md`; `fast_path_agreement_v1_analysis.json`; `FINDINGS_2026-11-25.md` "What did not work"
- `Adaptive_Router@51900b2:FAST_PATH_FLAG_FALLBACK_V1_PLAN.md`; `BUILD_HISTORY.md` "Flag fallback V1"

**EvoLab's 1.6 results (2026-12-06, D-0028). Resolvable: see STATUS.**
Observed (EvoLab, one model, identical complete packets): in the 36-task
exploratory study, single agent, independent vote, independent synthesis and
communicating team had identical Brier loss on all 36 tasks (0.636755) and every
report matched the exact posterior. The 9-task pilot differed only by one
independent-synthesis interpretation error. The 95% exploratory interval for the
primary contrast is ±0.282736; EvoLab says this is not equivalence and not proof
that no advantage exists. In acquisition, where conditions chose their own
evidence, the team made more interpretation errors than the single agent (5 against 3).
Interpretation: the 1.1–1.5 "weakest condition" result for the vote was evidence
starvation. With complete evidence the vote sits at the same ceiling as every
other condition. Neither line has now measured a case where combining model
answers raised accuracy beyond a single strong reader. The Router's measured use
of agreement is as a check and a flag.
- `evolab@2050f87:collective_runs/CAUSAL_V16_EXPLORATORY_36_REPORT_20261204.md`; `collective_runs/CAUSAL_V16_PILOT_REPORT_20261203.md`

**Further EvoLab evidence (2026-12-11, D-0036).** Two further pilots, one model
each, small development samples:
- Distributed information (9 states): two specialists each saw half the evidence
  and an integrator saw only their messages. All 18 messages were faithful and
  all 9 answers exact, the same as one agent with all the evidence, at about 2.64
  times its provider cost ($0.0312 against $0.0118).
- Collaboration review (12 states): two independent proposals, one- and
  two-proposal review, and solo revision all chose the same action in 12/12
  states. Review changed nothing because there was nothing to correct.
Observed: partitioned information did not cost accuracy when it was transmitted
faithfully, and combining or reviewing answers added none. This is the variable
S-09's original interpretation could not separate, now measured in EvoLab on one
model only.
- `evolab@0582758:collective_runs/DISTRIBUTED_INFORMATION_PILOT_20261209_REPORT.md`; `collective_runs/COLLABORATION_REVIEW_PILOT_20261208_REPORT.md`

**Further Router evidence (2026-12-26, D-0044). S-09 stays CONTESTED.** On the
owner's real bank weeks, whether agreement can be trusted depended on who agreed.
Observed: of 25 recorded splits settled by a third racer, all 22 settled across
providers were right. Of 3 settled by one provider's two models, 1 was wrong.
Observed: two providers also agreed on the same wrong figure (V6 week 23). The
Router now needs three agreeing answers, from at least two providers, after a
split. Replayed on the same answers over V7 and V8 (60 weeks), that fixed 6
weeks and spoiled none.
Interpretation: this bears on the model-diversity half of the question S-09 left
open. EvoLab's voters are copies of one model, the case where shared mistakes
are most expected. It also qualifies the earlier reading that agreement is only
a check: with enough independent answers it changed what was served. The best
single racers were right on 58 of the 60 weeks, so it is not shown to beat a
strong reader. The same-provider count is three.
- `Adaptive_Router@21bcb39:BANK_WEEKLY_V4_PLAN.md`; `BANK_WEEKLY_V6_PLAN.md`; `BANK_WEEKLY_V7_PLAN.md`; `BANK_WEEKLY_V8_PLAN.md` "Results"

## 4. Shared open problems

### S-06 · No difficulty measure fixed before model exposure has been validated against model behaviour
EvoLab (observed, descriptive, 8 compute-eligible development tasks): oracle-
assigned easy/moderate/hard bands did not become behavioural difficulty. Every
condition reached 100% accuracy and single-agent mean Brier loss was 0.012532.
Router (standing rule, reconstructed, not an experimental result): TTFT is not
task difficulty, and probe latency's predictive value has not been established.
Neither line claims a measure that predicts model performance.
- `evolab@111c4f4:collective_runs/DEVELOPMENT_RESULTS_20261111.md` "What the development run teaches us" item 1
- `Adaptive_Router@06f1d55:BUILD_HISTORY.md` Standing rule 4; `README.md` "What it does not claim"
- Decision: D-0008
Refined 2026-11-18 (D-0014): in causal-1.4, once a floor was achieved,
oracle-assigned bands still did not reliably order single-agent loss
(relational easy/moderate/hard 0.05/0.80/0.67; coordination trap 0.05/0.80/0.80).
On causal-1.0, a script cleared every band at minimum cost (S-07). Structural
cost does not by itself make a task hard for models or for code.
- `evolab@b303534:collective_runs/CAUSAL_V14_DEVELOPMENT_RESULTS_20261117.md`
Refined 2026-11-22 (D-0020): the only signal either line has validated against
correctness is measured *after* exposure. In the Router, racer disagreement
flagged 14 of 22 wrong answers: 3/17 flagged answers were right, against 135/143
unflagged (one descriptive run, hard jobs). EvoLab logs each investigator's
report but has not scored disagreement as a signal. S-06's pre-exposure problem
is unchanged.
- `Adaptive_Router@2e46cee:README.md` "Reading fixes on the hard jobs"
Refined 2026-12-02 (D-0024): the Router's first prospective reading of the
flag (Phase C V1, 8 unseen shapes, 160 jobs, primary arm P): unflagged answers
were right 154 of 155 times. Only 5 answers were flagged, and 3 of those were
right. On unseen jobs the flag confirms that unflagged answers can be trusted.
It fired too rarely to show that flagged answers are mostly wrong; that rests
on the descriptive hard-jobs runs (3/17 right). The signal is still measured
after exposure, and EvoLab has still not scored disagreement.
- `Adaptive_Router@51900b2:FAST_PATH_PHASE_C_V1_PLAN.md`; `fast_path_phase_c_v1_analysis.json` "uncertainty"

Refined 2026-12-06 (D-0033): in EvoLab's 36-task study the oracle bands again did
not order errors. The eight wrong acquisition reports fell on easy, moderate and
hard tasks alike. All eight sat on the only tasks combining a stale cache with
inverted calibration. That is a post-hoc association across five tasks, not a
validated measure. In fixed-packet reasoning there was no error and no
disagreement for EvoLab to score as a flag.
- `evolab@2050f87:collective_runs/CAUSAL_V16_EXPLORATORY_36_REPORT_20261204.md` "The recurring error pattern"

### S-10 · Neither line has a cost unit that captures what a condition can do
Observed (EvoLab): under equal provider tokens, the single agent spent 75.3% of
its tokens on reviews that could not buy evidence, against 7.6% for the
collective. Equal tokens did not give equal acquisition opportunity.
Observed (Router): the planning router's speed gains cost 6.6 to 17 times the
race's calls and 2.5 to 5 times its tokens. Its learning took 16 times the calls
and 28 times the tokens of the hand-written ceiling.
Neither line compares conditions on a unit the other could use. Any joint
experiment needs one fixed before generation.
- `evolab@b303534:collective_runs/CAUSAL_V14_ACQUISITION_AUDIT_20261117.md` §1
- `Adaptive_Router@dcecd34:README.md` "Planned jobs V2" follow-ups 1, 4, 6
- Decision: D-0013
Refined 2026-11-22 (D-0019): EvoLab's 1.6 design drops token matching. Every
condition gets the same cap (30,000 tokens, at most seven requests), and actual
tokens, calls and dollars must be reported beside scores: "an equal-budget-cap
comparison, not equal realized compute". The Router reports calls, time and
cost for each arm. Its hard-jobs run cost $12.90 against a $6 estimate, mostly
the planning router. Both lines now report realised cost instead of matching on
it. There is still no unit they share.
- `evolab@dd8a47d:CAUSAL_1_6_DEVELOPMENT_DESIGN.md` "Explicit stopping and resource accounting"
- `Adaptive_Router@2e46cee:README.md` "Hard jobs"

### S-11 · Error-catching mechanisms are rarely tested on natural errors — CONTESTED (2026-12-26)
Observed (Router): the rule check and holds were shown to work only against
planted faults (rule probes V9–V32). In the unplanted control runs V33–V35 the
programs were right and the checks were "NOT TESTED".
Observed (EvoLab): independent proposals plus review, and specialists plus
integration, found no errors to correct in 12 and 9 states. Its maintenance
tasks were built from real defects in its own code, with "no bugs planted".
Open problem: neither line has measured how often its checks catch errors that
arise naturally. The Router supplies the errors by planting them; EvoLab has
moved to real defects. Neither method alone shows a check's value in use.
- `Adaptive_Router@a5e0c6b:HANDOFF.md` "The rule-probes line in brief"; `Adaptive_Router@d78b054:FAST_PATH_RULE_PROBES_V19_PLAN.md`
- `evolab@0582758:collective_runs/COLLABORATION_REVIEW_PILOT_20261208_REPORT.md`; `collective_runs/MAINTENANCE_WORKLOAD_AUDIT_20261209_REPORT.md`
- Decision: D-0038

**CONTESTED (2026-12-26, D-0043).** The claim that neither line has measured how
often its checks catch natural errors no longer holds for the Router's answers.
Observed (Router, real bank data, nothing planted, race-only runs V5 to V8): of
120 served answers, 107 were right and 13 wrong. The marks caught 12 of the 13;
one was served wrong and unmarked. 4 right answers were also marked. The runs
cover 60 distinct weeks and the rules changed between them, so this is
descriptive.
It still holds for written programs. The Router's audits were measured on a
planted fault (65 of 66 weeks caught, against 35 under the old rule) and on
slips copied from racers; no program written on the bank weeks has been wrong
in that way. EvoLab has added nothing here.
Suggested wording, for Peter: "Neither line has measured how often its checks
catch errors that arise naturally in written programs."
- `Adaptive_Router@21bcb39:BANK_WEEKLY_V5_PLAN.md` to `BANK_WEEKLY_V8_PLAN.md` "Results"; `AUDIT_ACROSS_PROVIDERS_PLAN.md`; `AUDIT_MATCH_TWO_PLAN.md` "Limits"

### S-12 · A single run hides how much an arm varies between runs
Observed (EvoLab): the one operator run used as the baseline on seed 20260927
was the worst of 21 on training fitness (0.0301, median 0.0602). Against it, 4
of 6 feedback runs looked better. Against the median, 2 of 6 did. With no
feedback, two model runs on one seed had invalid rates of 88.0% and 25.8%.
Observed (Router): the race alone, run twice on the same 30 weeks with the same
settings, served 24 and then 27 right answers (V6, V7).
Each line has found a partial remedy. EvoLab measured its baseline's spread. The
Router replays competing rules on the same kept answers.
Open problem: neither line has a standing rule for how many runs a comparison
needs. Differences of a few answers between separate runs, such as the Router's
V3 and V9 (91 and 92 of 92) or EvoLab's single-run pilots, cannot be credited to
a setting.
- `evolab@4056c99:OPERATOR_SPREAD_RESULTS.md`; `LONG_RUN_V2_RESULTS.md`
- `Adaptive_Router@21bcb39:BANK_WEEKLY_V6_PLAN.md`; `BANK_WEEKLY_V7_PLAN.md` "Results"
- Decision: D-0045

## 5. Candidate joint experiments

None. The heterogeneous-collective question is on HOLD (D-0007, updated by D-0016).

## Change log

- 2026-11-17: S-01 to S-06 created (first review, main branches only).
- 2026-11-18: S-07, S-08, S-09, S-10 added. S-05 marked CONTESTED. S-06 refined.
  Review widened to active work branches.
- 2026-11-22: S-07 and S-09 marked CONTESTED, with new evidence added beneath
  the original text. S-06 and S-10 refined. S-07 gained Router real-data
  evidence. No new entries.
- 2026-12-02: S-09 gained Router agreement evidence (stays CONTESTED). S-06
  refined with the first prospective flag reading. No new entries. EvoLab
  unchanged since 2026-11-21.
- 2026-12-06: EvoLab's 1.6 burst (2–5 December). Evidence added to S-07 and
  S-09 (both now resolvable). S-08 marked CONTESTED. S-02, S-04 and S-06
  refined. No new entries.
- 2026-12-11: S-11 added (shared open problem). Evidence added to S-07 and
  S-09. S-02 refined with the Router's shared-fault result.
- 2026-12-26: S-12 added (shared open problem). S-11 marked CONTESTED. Evidence
  added to S-07 and S-09, which stay CONTESTED.
