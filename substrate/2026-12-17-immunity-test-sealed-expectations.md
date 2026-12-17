# Immunity test of the four Layer I.D candidates — expectations sealed before retrieval

*Substrate document · 2026-12-17 · Requested by the author (Cameron Garlick): "Run immunity test". Follows [`2026-12-17-what-the-comparison-can-fill.md`](2026-12-17-what-the-comparison-can-fill.md). The results are in a separate note committed after this one.*

> **Status: substrate, not canon. A sealed sheet.** Mode: Both (Estimate, then Contribute gate). This file is committed before any source is retrieved. It is not edited afterwards.
>
> **Limit of the seal, stated plainly.** The recording AI already knows the general immunology record from training. The seal therefore protects against adjusting the mapping and the scoring rules after seeing the exact figures. It is not a blind prediction. Every figure below is recalled, not retrieved.

## 1. The mapping (fixed now)

| Frame term | Immune reading | Tag |
| --- | --- | --- |
| Yang (guards the edge, rejects) | attack: effector cells and molecules acting on a target | `[tag: assumption]` falsifier: none of the four tests can be scored with it |
| Yin (shelters the inside, admits) | tolerance: leaving a target alone | `[tag: assumption]` same falsifier |
| Yang overstep | attacking what should be tolerated: autoimmunity, immune-related adverse events | `[tag: assumption]` same falsifier |
| Yin overstep | tolerating what should be attacked: infection taking hold, tumour escape | `[tag: assumption]` same falsifier |
| Neutral | the decision threshold at which an existing cell acts: checkpoint and costimulation signals | `[tag: assumption]` same falsifier |

## 2. The classification rule for interventions (fixed now)

- **Pole move.** Directly changes the amount of effector cells or effector molecules: cells infused, cells depleted, a cytokine supplied or neutralised.
  - *Add the weak pole* (what canon step 7 prescribes).
  - *Remove the strong pole* (named by neither canon step 7 nor Paul's rule).
- **Neutral move** (what Paul's rule prescribes). Changes the signal threshold at which existing cells decide, without first changing how many there are: checkpoint blockade, costimulation blockade.

**Known weak point.** A checkpoint such as PD-1 could also be read as part of the Yin pole (a brake) and not as the neutral. Under that reading, blocking it is "remove Yin", a pole move. The results note scores under the rule above and reports what changes under the other reading.

## 3. Sealed expectations

| # | Candidate | What it predicts in immunity | Recalled figures | Forecast |
| --- | --- | --- | --- | --- |
| E1 | 2.1 move the neutral, against canon step 7 add the weak pole | In both directions of imbalance, a neutral move has measured benefit. Canon step 7 predicts adding the weak pole has measured benefit | Checkpoint blockade in melanoma: response about 40% to 58% `[tag: estimate]` range 30% to 65%, falsifier: trial reports outside it. Costimulation blockade in rheumatoid arthritis beats placebo. Adding regulatory cells or low-dose IL-2 in autoimmunity: weak or mixed trials. Adding engineered attack cells in blood cancers: response above 70% `[tag: estimate]` range 50% to 95%, same falsifier | Outcome "all three moves have measured cases; neither rule is the general one": 70% `[tag: estimate]`, range 50% to 85%. Falsified if retrieval shows one kind of move with no measured benefit in either direction |
| E2 | 2.2 the balance moves toward the pole whose limit was relaxed | Relaxing the limit on attack raises autoimmune events, more so when two limits are relaxed. Relaxing the limit on tolerance (immune suppression) raises infection and cancer | Severe immune-related events: combination about 55% to 59%, single agent about 16% to 28% `[tag: estimate]` range ±10 points, falsifier: trial reports outside it. Serious infection under anti-TNF about 2 times `[tag: estimate]` range 1.2 to 3. Cancer after transplant about 2 times `[tag: estimate]` range 1.5 to 4 | Holds: 85% `[tag: estimate]`, range 70% to 95%. Falsified by any of the three ratios at or below 1 |
| E3 | 2.3 the axis is two error rates | Within one intervention the two error rates move in opposite directions. Patients who show the attack-side error under checkpoint blockade respond better | Association of immune-related events with response: odds or hazard favouring response `[tag: assumption]`, falsifier: pooled analyses show none | Trade-off holds: 80% `[tag: estimate]`, range 60% to 92%. Separately, at least one condition shows both error rates high at once (immune deficiency with autoimmunity, recalled at about 20% to 30% of patients `[tag: estimate]` range 10% to 40%), which would mean the axis is two numbers and not one line: 60% `[tag: estimate]`, range 40% to 80% |
| E4 | 2.4 Three States as ranges of damping | After a sudden challenge the response lags, oversteps once, and settles. In its literal borrowed form (a second-order system answering a lasting change) the overstep can be at most 100% of the settled change `[tag: forced]` (mathematics) | T cells after acute infection: peak, then loss of about 90% to 95% of the peak `[tag: estimate]` range 80% to 97%, falsifier: primary kinetics papers outside it. That is a peak 10 to 20 times the settled level | Order lag → overstep → settle holds: 90% `[tag: estimate]`, range 75% to 97%. Literal second-order form fails on size of overstep: 75% `[tag: estimate]`, range 55% to 90%. Falsified if measured contraction is under 50% |

## 4. Scoring rules (fixed now)

1. Each expectation is scored **holds**, **holds in part**, or **does not hold** from retrieved primary or pooled sources only.
2. A figure recalled here and not retrieved is reported as not checked. It does not count for or against.
3. A candidate that holds here is still not accepted. Immunity would be its second domain; the gate asks for three independent kinds of filter.
4. No health advice follows from any result. The trials cited are used as measurements of a balance system and for nothing else.

## 5. The same data weighed against the whole methodology (added before sealing, at the author's instruction)

The author, while this sheet was being written: "You can weigh it against the whole methodology because doing only one sector doesn't fully encompass the methodology, how it fits, and what can be used." The four candidates above test one layer. The rows below put the same immune record against every part of the Omni Process, from the origin capture (superposition → collapse → stability → untie, v5.4) down to the operating layers. DETECT → PROCESS → RESPOND is one row among them, Layer 0, the first step.

Each row is marked **scorable** (a retrieved measurement can hold or fail it), **label fit only** (the words can be laid over immunity but nothing measured could contradict them), or **no immune counterpart** (laying it over immunity would be forcing).

| # | Part of the methodology | What it would have to mean in immunity | Kind | Recalled figures | Forecast |
| --- | --- | --- | --- | --- | --- |
| W1 | v5.4 capture: superposition → collapse → stability → untie | A wide repertoire held ready before any input; selection of a few clones by the input; a stable memory; an ending that releases most of what was built. Four separately measured stages | scorable as a correspondence of form, not as physics | cells specific for one target before exposure: about 1 in 100,000 to 1 in 1,000,000 `[tag: estimate]` range 1 in 10,000 to 1 in 10,000,000, falsifier: tetramer counts outside it | all four stages separately measured: 80% `[tag: estimate]`, range 60% to 92%. Falsified if any stage has no separate measurement |
| W2 | Variable Principle (hold variables open) | The repertoire is generated before and without knowledge of the input | scorable | none | holds: 90% `[tag: estimate]`, range 75% to 97%. Falsified if repertoire generation is shown to be instructed by the target |
| W3 | Layer 0 base code, with audit findings F-064 and F-066 | Recognition, activation and effector action are separately perturbable steps (F-064 predicts a fit, this being signal transduction). Ending the response is an active mechanism outside the three steps (F-066) | scorable | none | three-step fit: 85% `[tag: estimate]`, range 70% to 95%. Ending is a separate active mechanism, shown by lethal overgrowth when a brake gene is removed: 80% `[tag: estimate]`, range 60% to 92%. Falsified if removing the brake changes nothing |
| W4 | Layer I Three Kingdoms, step 7 "correct upward … from the top down" | First = effector cells; Second = organising signals; Third = the definition of self. Correction must start at the definition of self | mapping is label fit; the correction rule is scorable | none | rule holds as the only route: 30% `[tag: estimate]`, range 15% to 50%. Falsified by a durable correction made by removing effector cells alone |
| W5 | Layer I.E Energy Continuation ("collapse is the gradient that powers the next expansion") | The contraction would have to power memory or the next response | label fit only | none | not scored |
| W6 | Layer I.F Multi-Level Observation | Memory kept at several levels (circulating antibody, memory cells) lasts; memory at one level does not | weakly scorable | antibody half-lives from about a decade to effectively lifelong, by target `[tag: estimate]` range 5 years to over 200 years, falsifier: longitudinal serology outside it | consistent but not discriminating: 70% `[tag: estimate]`, range 50% to 85% |
| W7 | Layer I.G Slime Mold Integration ("Nothing is lost"), with F-067 | Material: most cells built are destroyed. Information: what was learned is kept | scorable | developing T cells destroyed in selection: about 95% `[tag: estimate]` range 90% to 99%; effector cells destroyed after the peak: 90% to 95% `[tag: estimate]` range 80% to 97%; falsifier for both: primary counts outside the ranges | split confirmed, fails for material and holds for information: 85% `[tag: estimate]`, range 70% to 95% |
| W8 | Layer II Principle IV Polarity (do not eliminate a pole) | Removing one pole outright has a measured cost on the other side | scorable, same data as E2 | as E2 | holds: 80% `[tag: estimate]`, range 60% to 92%. A counter-case (durable benefit after removing a whole cell class) expected: 60% `[tag: estimate]`, range 40% to 80% |
| W9 | Layer II Principle V Rhythm (honour natural cycles) | Timing an intervention to the daily cycle changes the measured response | scorable | none | a measured time-of-day effect exists: 70% `[tag: estimate]`, range 50% to 85%. Falsified if randomised timing trials show none |
| W10 | Layer III+ Integration Density (prior paths improve the next; the phi ratio test) | A second exposure gives a faster, larger response. Some immune ratio sits near 1.618 | first part scorable; phi part has no stated immune quantity | none | prior exposure helps as a rule: 90% `[tag: estimate]`, range 75% to 97%. A measured counter-case where prior exposure hurts (imprinting) exists: 80% `[tag: estimate]`, range 60% to 92%. Phi: not scored |
| W11 | Layer III Process Density (an emergence threshold) | Activation is switch-like in dose or cell number | scorable in principle | none | not retrieved in this run; reported as not checked |
| W12 | Layer I.D mention of an optimal mutation rate, with F-068 | Antibody improvement uses a raised mutation rate together with heavy discard of the cells that got worse | scorable | none | optimum over discard confirmed, which sharpens the collision with "nothing is discarded": 80% `[tag: estimate]`, range 60% to 92% |
| W13 | Layer ◇ Falsifiability and the v5.3 Container (Forcing Test) | These are the method being used here, not claims about immunity | method | none | applied to every row in the results note |
| W14 | Layer I.B four pillars; Layer IV Co-Creator Identity; Layer V BEAS; Layer VI Shepherd's Way; Layer VII ACE; Principles I, III, VI, VII; the non-biological process domains | These are about people, organisations and purpose | no immune counterpart | none | not scored. Laying them over immunity would be a label fit and would count for nothing |

Rule 5, added: a row marked "label fit only" or "no immune counterpart" is reported as such in the results. It is not counted as agreement.
