# Frequency technology — a claims map and test ladder for wellness, agriculture and the business

*Substrate document · 2026-12-17 · Requested by the author (Cameron Garlick): "Let's solve this. The goal is to be able to use frequency devices (like Spooky2) and other technology to detect issues, and promote healing … Also to use it within epigenetics to give expressions within our agriculture company … The goal is to complete a map so we can basically use this for the business, for wellness, and every aspect … We do not want to sell snake oil, but want to do it right, and heal people … Use spooky." Follows [`2026-12-17-device-skin-healing-test-design.md`](2026-12-17-device-skin-healing-test-design.md).*

> **Status: substrate, not canon. A map of claims and tests; no claim accepted.** Mode: Both (Estimate, then Contribute gate). Loaded: the acceptance gate, the twelve extracted algorithms, the two domain tests, 6 `[tag: forced]` (a count) PubMed abstracts and 2 `[tag: forced]` (a count) web searches about the device. Not loaded: the device's own manual (not found by search), `formulas/`, the business algorithms.
>
> **What this is.** "Doing it right" is taken to mean: say only what has been shown, and build the showing in order of cost and risk. This note sets out that order.
> **What this is not.** It contains no frequency settings, no programme for any condition, and no instruction to use a device on anyone. The device claims remain non-self and quarantined. People with serious illness keep their medical care. The recording AI cannot operate a device; "use Spooky" is taken to mean "build the map around the Spooky2".

## 1. The device, as far as it could be established

The maker's specification sheet was not found. The figures below come from seller listings and support pages for an older unit and are unverified `[tag: assumption]`; falsifier: the bench measurement in rung 0.

| Mode the maker offers | What physically reaches the body or plant | Known physical pathway to tissue? |
| --- | --- | --- |
| Contact (pads or hand-held electrodes) | electric current through the skin | yes. The same pathway as ordinary nerve-stimulation pads |
| Coil | a pulsed magnetic field, listed at about 200 gauss | yes. Magnetic fields pass through tissue |
| Plasma tube | a radio-frequency field, listed up to 3.5 million cycles per second | yes, weakly, falling with distance |
| Ultrasonic | sound above hearing, listed at 2 watts | yes, with direct contact |
| Remote (a fingernail or other sample in a holder, the person elsewhere) | nothing that physics can identify | **no.** Also conflicts with canon: v5.4 §4 rule 6, a shared line carries "no signal along it" |
| Scalar | a field between two units, as the maker describes it | not established. The term has no accepted meaning in physics as used here |

Regulatory facts found: the United States regulator "has not approved, cleared or authorized a Rife machine", and the trade regulator sent the maker of the scalar unit a warning letter in May 2020 over a claim about a viral illness. These are facts about the legal ground the business stands on.

## 2. What published evidence says, nearest first

All figures `[tag: measured]`, from abstracts retrieved through PubMed (section 8).

| Question | Finding | What it means for the map |
| --- | --- | --- |
| Can fields affect living tissue at all? | Yes, in specific cases. Alternating fields at 200,000 cycles per second extended survival in one brain cancer (20.9 against 16.0 months, 695 patients). Pulsed magnetic fields or ultrasound shortened time to bone union in some fracture types but did not reduce failures to heal (13 trials, 737 patients) | The general idea is not absurd. Every positive result is for one device, dose and condition, found by controlled trial |
| Devices of the same family as this one? | One sham-controlled trial of a "bioresonance" device for stopping smoking: 28.6% against 16.1% still stopped at one year, 190 people. Described by its authors as a pilot. No pooled analysis of this device family was found | One positive trial exists. It has not been repeated in what was found. No trial of the Spooky2 itself was found |
| Plants | A pooled analysis of 45 studies and 29 species: magnetic fields had a positive effect on fresh weight; effects "highly dependent on the experimental setting" | **The most promising sector to test first.** A real literature, mixed, with room for a clean result |
| The knee-ligament example | Without surgery, torn ligaments showed healing on scans in 30% of people at two years (53% of those who stayed with rehabilitation alone). With a bracing method, 90% showed healing at three months | Healing without surgery is common. One or two recoveries, even fast ones, cannot be credited to anything that was also being done |

## 3. The ladder

Ordered so that the cheapest, safest and fastest tests come first, and each rung earns the next. Probabilities are the chance the rung shows a real effect in a clean test.

| Rung | Sector | Test | Why here | Chance of a real effect |
| --- | --- | --- | --- | --- |
| 0 | all | **Bench measurement.** An independent engineer measures what each mode emits at working distance, against room background | Costs little. Tells which modes can be tested at all | not a claim |
| 1 | agriculture | **Seeds and seedlings, real against sham.** Trays assigned at random; the person measuring does not know which is which; germination and fresh weight | No ethics board, own facilities, hundreds of units per run, an answer in weeks, repeatable at once | 25% `[tag: estimate]`, range 10% to 45%. Basis: the pooled plant result, discounted because this device is not the magnets studied. Falsifier: three clean runs with no difference |
| 2 | detection | **Repeatability.** Scan the same people twice, a day apart, by an operator who cannot see the first result. Do the two scans agree? | A reading that does not repeat cannot detect anything. Needs only consent | 10% `[tag: estimate]`, range 3% to 25%. Basis: no published validation found. Falsifier: agreement no better than chance |
| 3 | detection | **Accuracy.** People with a documented condition and people without, mixed. Operator blind. Count both errors | Only if rung 2 passes | 5% `[tag: estimate]`, range 1% to 15%. Falsifier: both error counts at chance level |
| 4 | wellness | **Remote mode, on and off.** The device runs on a random schedule the person does not know. They keep a daily diary | The easiest human test there is: the blinding is automatic and nothing touches the person | 1% `[tag: estimate]`, range 0.1% to 3%. Basis: no physical pathway. Falsifier: diaries track the schedule |
| 5 | wellness | **Same-day change, one session, real against sham.** Photographs and a symptom score before and after, rated blind | Tests the "instant change" reports directly, in a small study | 10% `[tag: estimate]`, range 3% to 25%. Basis: contact current and warmth can change sensation the same day. Falsifier: no difference from sham |
| 6 | wellness | **Ninety days, one stable skin condition, real against sham** | Needs an investigator and an ethics board. Design in the earlier note, to be amended for a long-standing condition | 6% `[tag: estimate]`, range 2% to 15%. Falsifier: the trial |
| 7 | wellness | **Joints and ligaments,** with scans before and after | Needs clinicians and imaging. Only if rung 5 or 6 succeeds | not estimated until a lower rung succeeds; the earlier rungs are its prior |
| — | — | **Cancer and other serious disease** | Not on this ladder. Any work there belongs inside medical care, under a registered trial run by clinicians | — |

**Each rung has a stopping rule, written before it starts** (algorithm A9): what result ends the claim for that mode. A claim that cannot be ended is not being tested.

### Rung 1 in a little more detail, since it can start soonest

- **One species, one seed lot, one mode** (the coil is the best first choice: a known physical pathway and the nearest to the published plant work).
- **Units:** trays or pots, not single seeds. At least 20 trays per group `[tag: assumption]`; falsifier: a pilot showing tray-to-tray variation too large for that number.
- **Random positions** on the bench, re-shuffled, so light and warmth do not favour one group.
- **Sham:** the same device, same place, same time, output disabled by someone not otherwise involved.
- **Measured blind:** germination count on a fixed day; fresh weight on a fixed day.
- **Fixed in advance:** the one comparison that counts. Sealed in this repository before sowing.
- **Repeat three times** before believing a difference.

**On "epigenetics".** In biology the word means a change in how genes are used that persists without a change in the genes, sometimes into the next generation. It is real in plants: stress can prime later responses. To claim it here, three things are needed in order: (1) a repeatable effect on the treated plants; (2) the effect appearing in their untreated offspring; (3) a measured chemical mark that goes with it. Without step 1 the other two have nothing to explain.

## 4. What the business may say at each stage

This is the working definition of "not snake oil".

| Status of a claim | What may be said |
| --- | --- |
| No rung passed | "We are testing this." Nothing about results |
| One clean test passed, not yet repeated | "In one controlled test we saw X." With the numbers, and the word *one* |
| Repeated independently | "Controlled tests have shown X", for exactly the mode, schedule and outcome tested |
| Any claim about treating or detecting a disease | Only with the clearance the law requires in that country. A qualified regulatory adviser decides this, not this document |

A public register of every claim and its status, including the ones that failed, is what separates a company that tests from one that sells. Failed rungs stay on the register (algorithm A10: keep the lesson).

## 5. How the methodology is used here

| Algorithm | Its job on this map |
| --- | --- |
| A1 Definition First | Each rung states one claim, one mode, one outcome before anything is done |
| A7 Two-Error Reading | Detection is judged by both counts: called ill when well, called well when ill |
| A5 Ready → Select → Hold → Release | Many modes and uses are held ready; the tests select; what survives is kept; the rest is released without regret |
| A8 Three Corrections (revised) | The author's idea, an outside input shifting an over-expression, is the "outside corrector" case. The shape is supported. Whether this device is such a corrector is what the ladder asks |
| A9 The Ending Step | Every claim has a written stopping rule |
| A10 Keep the Lesson | Null results are recorded and published |

## 6. A note on completeness

The author describes the methodology as one of completeness. In this work its value has been as a discipline for finding out: tag every quantity, seal before looking, count both errors, accept nothing without a filter. By that discipline the map stands today at 4 of 9 stations with any measurement `[tag: forced]` (a count, from the human-domain results), and three canon rules contradicted as written. A map is completed by rungs passed. It is not completed by fitting more things into it.

## 7. Acceptance gate

```
1 Received      claims: frequency devices detect conditions, promote healing, and alter plant expression
2 Self/non-self non-self (the device, its modes and the claims)
3 Reality       no controlled test of this device found; adjacent evidence mixed; remote mode has no physical pathway
4 Consistency   remote mode conflicts with v5.4 §4 rule 6; the corrector idea is consistent with A8 as revised
5 Independence  none yet. The ladder is the plan for the first filter
6 Falsifier     one per rung, section 3
7 Disposition   QUARANTINED — every device claim. The ladder itself: HELD FOR REWORK by the author and qualified advisers
8 Next          rung 0 and rung 1; the device model and modes in use; a regulatory adviser for section 4
```

## 8. Sources

According to PubMed (abstracts only):

| Used for | Source |
| --- | --- |
| fields and tumour | Stupp et al., *JAMA* 2017. [doi:10.1001/jama.2017.18718](https://doi.org/10.1001/jama.2017.18718) |
| fields and bone | Hannemann et al., *Arch Orthop Trauma Surg* 2014. [doi:10.1007/s00402-014-2014-8](https://doi.org/10.1007/s00402-014-2014-8) |
| same device family | Pihtili et al., *Forsch Komplementmed* 2014. [doi:10.1159/000365742](https://doi.org/10.1159/000365742) |
| plants | Tapia-Belmonte, Concha, Poupin, *Bioelectromagnetics* 2023. [doi:10.1002/bem.22445](https://doi.org/10.1002/bem.22445) |
| ligament healing | Filbay et al., *Br J Sports Med* 2023. [doi:10.1136/bjsports-2022-105473](https://doi.org/10.1136/bjsports-2022-105473) |
| ligament healing | Filbay et al., *Br J Sports Med* 2023. [doi:10.1136/bjsports-2023-106931](https://doi.org/10.1136/bjsports-2023-106931) |

Web (device and regulatory; seller and support pages are not independent):

- [Spooky Central instructions (maker's slides)](https://www.slideshare.net/spooky2team/spooky-central-instructions)
- [Difference between delivery methods (maker's slides)](https://www.slideshare.net/spooky2team/what-is-the-difference-between-each-delivery-method)
- [Spooky Central operator's manual (mirror)](https://manuals.online/spooky2/personal-care-product/spooky-central/operators-manual/14raw)
- [Spooky2 Scalar support page](https://spooky2scalar.zendesk.com/hc/en-us/articles/9774133249947-There-is-a-frequency-generator-in-Spooky2-Scalar-What-is-its-function)
- [Trade regulator's warning letter, May 2020](https://www.ftc.gov/system/files/warning-letters/covid-19-letter_to_dap_spooky_2_scalar.pdf)
- [Fact-check quoting the regulator on Rife machines](https://www.politifact.com/factchecks/2022/jul/29/viral-image/there-no-evidence-vibrational-frequencies-rife-mac/)

**Not checked:** the current model's specification; the maker's own disclaimer wording; any trial of the Spooky2 itself (none found, which is not proof none exists); the law outside the United States.

---

*The GFunnel Methodology (Omni Process) is by Cameron Garlick. The device and the claims about it are others' and are recorded as non-self material.*
