# A blinded, sham-controlled test of the frequency device on skin healing — design

*Substrate document · 2026-12-17 · Requested by the author (Cameron Garlick): "Design skin test". Follows the author's statement in session: "we are able to give frequency protocols, with supplements, etc. and we have seen results … if there is something over expressing, … a frequency or resonance could be used to change the subtle balance or equilibrium."*

> **Status: substrate, not canon. A test design, not a treatment protocol and not a claim.** Mode: Contribute (test design under the acceptance gate). Loaded: `skills/gfunnel-methodology/workflows/accept.md` (the gate), the human-domain and immunity results, this session's notes. Not loaded: `formulas/` (the sample-size arithmetic is done by hand below), the business algorithms.
>
> **What this document is and is not.**
> - It tests one narrow question, on a low-risk outcome, in a way that can fail.
> - The claim that the device heals anything stays quarantined (non-self, untested) until a test like this is run and reported.
> - It is a draft for a qualified clinical investigator and an independent ethics board to correct and approve. It must not be run without both. The recording AI is neither.
> - It says nothing about cancer or any disease, and gives no instruction for using the device on anyone.

## 1. The question, stated so it can fail

**Does the device, used as its makers direct, make a standard small skin wound close faster than an identical-looking device that emits nothing?**

- If yes: the wound area at day 7 will be smaller in the real-device group.
- If no: the two groups will not differ beyond chance.

Prior that the test shows a real effect: 5% `[tag: estimate]`, range 1% to 15%. Basis: no published mechanism for this device; most device claims of this kind have not survived sham control; a few energy-based methods (light, pulsed fields) have shown wound effects in some trials, which keeps the figure above zero. Falsifier: this test.

## 2. Why this design, in the methodology's own terms

| Problem with the observations so far | Tool from the methodology | How the design applies it |
| --- | --- | --- |
| Several things were given together | Definition First (A1) | One thing differs between groups: whether the device emits. Nothing else |
| Only improvements were counted | Two-Error Reading (A7) | Every participant is counted, in both groups, whatever happens |
| Skin heals by itself | A comparison group | The sham group shows how fast healing is without the device |
| Hope changes what people see and report | Blinding | Nobody who uses, applies, measures or analyses knows which device is which |
| Nothing was fixed in advance | The seal | Outcome, measure and analysis are registered before the first participant |

## 3. Stage 0 — before any person is involved

Two cheap checks. Either can stop the project early.

1. **What does the device emit?** An independent engineer measures the output at the distance of the skin: type of field, frequency, strength. Compare with the background already present in an ordinary room.
   - If nothing above background reaches the skin, say so in the record. The prior in section 1 falls further and the makers should be told before anyone is recruited.
2. **Can a sham be made that nobody can tell apart?** A third party disables the output in half the units. Lights, sounds, warmth and weight must be identical. Ten people try to tell real from sham. If they can beat chance, fix the sham before going on.

## 4. Stage 1 — the trial

### Design

Randomised, parallel-group, sham-controlled, with participant, operator, assessor and analyst all blinded.

A side-by-side design on one person (one arm treated, one not) is **not** used, because the makers describe the effect as a field and not a local one. If that were true, both arms would be exposed and a real effect would be hidden.

### Participants

Healthy adult volunteers, with written informed consent.

Excluded, subject to the investigator's judgment: diabetes, conditions or medicines that slow healing or affect immunity, blood-thinning medicines, pregnancy, implanted electronic devices, skin disease at the test site, and anyone under the care of a doctor for a serious illness.

### The wound

One small standard wound on the inner forearm, made by a clinician under sterile conditions. The model (for example a suction blister or a small punch) is the investigator's and ethics board's choice. Standard dressing and care are the same for everyone.

### The two groups

| | Real device | Sham device |
| --- | --- | --- |
| Device | emits as designed | identical, output disabled |
| Schedule | the makers' own recommended schedule, written down before the start | the same |
| Supplements | none | none |
| Wound care | standard | standard |

Supplements are left out so that the device is the only difference. A later test can add them as a second factor.

### Allocation and blinding

- A third party, with no other role, generates the random order by computer and labels the devices with codes.
- The code list is sealed and held away from the study team until the analysis is finished.
- At the end, participants and operators guess which device they had. If guesses beat chance, the blinding failed and the result is reported with that warning.

### Outcomes, fixed in advance

| | Measure | How |
| --- | --- | --- |
| **Primary** | wound area at day 7, as a percentage of area at day 0 | photograph with a ruler in frame, same camera, distance and light; area traced by an assessor who does not know the group |
| Secondary | days to full closure | daily photographs until closed |
| Secondary | pain, 0 to 10, daily | participant diary |
| Safety | infection, any skin reaction, any other adverse event | clinician review at each visit |

### How many people

For a simple two-group comparison at the usual thresholds (5% false-alarm rate, 80% chance of detecting a true effect), people needed per group are about 15.7 divided by the square of the effect size `[tag: forced]` (standard formula).

| Effect to be detectable | Per group | Total |
| --- | --- | --- |
| large (0.8 standard deviations) | 25 `[tag: forced]` (arithmetic) | 50 `[tag: forced]` (arithmetic) |
| medium (0.5) | 63 `[tag: forced]` (arithmetic) | 126 `[tag: forced]` (arithmetic) |

Proposed: 30 per group, 60 in total `[tag: assumption]`, allowing for a few dropouts and sized for a large effect. Reason: the results described ("healing of skin") are large effects if real. Falsifier of this choice: a pilot showing day-7 areas vary much more than assumed. A statistician should confirm the figure.

### Analysis, fixed in advance

- One primary comparison: day-7 area percentage, real against sham, two-sided, 5% threshold.
- Everyone analysed in the group they were assigned to, including those who stopped early.
- No extra comparisons added after seeing the data. Any that are run are labelled exploratory.
- The result is published whatever it is.

### Safety and stopping

- Any sign of infection goes to ordinary medical care at once; the participant stays in the count.
- An independent clinician reviews adverse events. If the real-device group shows clearly more harm, the trial stops.
- Participants can leave at any time without giving a reason.

## 5. What each result would mean

| Result | Meaning | Next |
| --- | --- | --- |
| Real device clearly better, blinding held | First real evidence. Not yet established | An independent group repeats it, with no involvement from the makers. Only after that would a harder outcome be considered |
| No difference | The skin-healing claim is not supported at this schedule | Say so plainly. The earlier observations are best explained by natural healing and by what was given alongside |
| Real device better, but people could tell which was which | Uninterpretable | Fix the sham; repeat |
| Sham better | Possible harm or chance | Report; investigate before any further use |

Agree now, in writing, that a null result will be accepted as a null result. A test whose failure would be explained away is not a test.

## 6. Before the first participant

1. A qualified clinical investigator takes responsibility for the study.
2. An independent ethics board approves it.
3. The protocol is registered publicly (a trial registry or an open pre-registration site) and sealed in this repository, with the date.
4. Insurance and consent forms are in place.
5. Regulatory position checked by someone qualified. In most countries a device offered with health claims is regulated, and offering it as treating disease without clearance can be unlawful.

## 7. What the author needs to supply

| Needed | Why |
| --- | --- |
| What the device physically emits, as the makers describe it | Stage 0 measures against this |
| The exact schedule the makers recommend | It becomes the fixed schedule of the trial |
| What kind of skin healing was seen (cuts, burns, rashes, long-standing sores) | If it was a skin condition and not a wound, the wound model is the wrong test and the outcome must change |
| Country | Determines the ethics and regulatory route |

## 8. Acceptance gate

```
1 Received      a claim (the device speeds skin healing) and a request to test it
2 Self/non-self non-self (Paul's device and claims)
3 Reality       untested. Observations exist; cause not established
4 Consistency   the idea's shape (an outside corrector shifts a balance) matches A8 as revised; the means (this device) has no support
5 Independence  this design is the first filter. Independent replication would be the second
6 Falsifier     section 1; outcomes in section 5
7 Disposition   QUARANTINED. The claim stays out of the methodology until a test of this kind is run and reported
8 Next          Stage 0; the four items in section 7; an investigator and an ethics board
```

---

*The GFunnel Methodology (Omni Process) is by Cameron Garlick. The device and the claims about it are Paul's and are recorded as non-self material.*
