# Stored-scan checks — sealed expectations

*Substrate document · 2026-12-17 · Requested by the author (Cameron Garlick): "Run checks first."*

> **Status: substrate, not canon. Expectations sealed before any result is seen; no claim accepted.** Mode: Estimate. Loaded: the device repository reading of this date, a simulation of generated numbers (200 `[tag: forced]` (a count) simulated sessions). Not loaded: the stored scan sessions themselves, which are on the device computer and were not reachable from this session; the canon versions; `formulas/`.
>
> **What this is.** The checks, what generated numbers would produce on each, and the reading fixed in advance. The checks run on the device computer and report pooled figures only.
> **What this is not.** A result. Nothing here has been measured on the stored sessions.

## 1. Why these cannot be run from here

The stored sessions hold client scan records. They were correctly left out of the device repository, and no folder on the device computer is shared with this session. The checks therefore run there.

## 2. What generated numbers predict

A simulation drew each "regular" value from a bell shape centred on 5 and each "frequency" value within 2 of it, across 117 `[tag: measured]` regions of unequal length. The exact shape is an `[tag: assumption]`; falsifier: the pooled histogram from the stored sessions differs, in which case the device side re-runs the simulation step with the real histogram (check C0).

| Check | Quantity | If numbers are generated |
| --- | --- | --- |
| C1 | Correlation of "regular" values between two sessions, line by line | 0.00 `[tag: estimate]`, range −0.05 to 0.05; falsifier: C1 result |
| C2 | Same-person pairs minus different-person pairs, mean correlation | under 0.10 `[tag: estimate]`, range 0 to 0.10; falsifier: C2 result |
| C3 | Share of readings identical between two sessions | equal to the share after shuffling one session's lines within each region, within 0.03 `[tag: estimate]`, range 0.01–0.05; falsifier: C3 result |
| C4 | Rank correlation between a region's reading count and its place in the "biggest deviation first" list | 0.7 `[tag: estimate]`, range 0.5–0.85; falsifier: C4 result |
| C5 | Spread of the portal's zone Balance score across all sessions and zones | standard deviation under 3 points `[tag: estimate]`, range 0.5–3; falsifier: C5 result |

Forecast that all five come out as the table says: 80% `[tag: estimate]`, range 55–95%; falsifier: the results.

## 3. Readings fixed in advance

| Outcome | Reading |
| --- | --- |
| C1–C3 at the generated-number values | The numbers do not track the person. Retire the body-scan display, the Balance score and the scan-ranked program builder |
| C2 clearly above 0.10 | The numbers track something stored per person. Next: scan one person under two profile names to separate body from name or date |
| C4 near 0.7 | The ranking reflects list length, whatever C1–C3 show. The sort must change before any ranking is shown |
| C5 under 3 points | The score cannot tell people or zones apart. Remove it |

## 4. Request for the Claude on the device computer

> Run five read-only checks on the stored `.tht` sessions. Do not copy, print or upload any name, session identifier or client detail; report pooled figures only. Do not run any device or scan.
>
> C0. Pooled histogram of "regular" values 1–9, and of (frequency minus regular).
> C1. For every pair of sessions, the correlation of "regular" values across matching region lines. Report the count of pairs, the mean, the standard deviation and the largest value.
> C2. If sessions can be grouped by person from the folder structure, report C1 separately for same-person pairs and different-person pairs, with the count of people having two or more sessions. If they cannot be grouped, say so.
> C3. For each pair, the share of matching lines with identical "regular" values; then the same after shuffling one session's lines within each region. Report both means.
> C4. For each session, sort regions as `QuantumScan.Core.psm1` does, and compute the rank correlation between a region's reading count and its position. Report the mean across sessions.
> C5. For each session, compute the four zone scores exactly as `portal.template.html` line 178 does. Report the mean, standard deviation, minimum and maximum across all sessions and zones.
> Also report the number of sessions used.

## 5. Acceptance gate

The checks and expectations are draft instruments, **held for rework** until the author commits them; an AI does not mark them accepted. The claim that scan numbers reflect the body remains **quarantined**.
