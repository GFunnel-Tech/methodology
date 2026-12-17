# Device lab — what the files show, and the plant screening protocol built on them

*Substrate document · 2026-12-17 · Requested by the author (Cameron Garlick): "Can we just pull all of the files the repo. This way both the Spooky2 and the AO Scan software as well as our new Quantum Scan are all on there?" and "the idea and goal is to find the right processes."*

> **Status: substrate, not canon. A reading of files and a draft protocol; no claim accepted.** Mode: Both (Estimate, then Contribute gate). Loaded: the private repository `GFunnel-Tech/device-lab` at commit `840d177` (33 `[tag: measured]` files, read in full except two third-party graphics libraries and two images), the claims map of the same date, the acceptance gate. Not loaded: `formulas/`, the canon versions, any device, any client record (none is in the repository).
>
> **What this is.** A record of what the device files establish, a correction to the claims map, and the first-rung plant protocol written against the hardware actually on site.
> **What this is not.** No device was run. No frequency is offered as treating anything. Every device claim stays non-self and quarantined. The findings about the scan software are a reading of notes written on the device computer; the vendor's packed program was not examined, so nothing here is proof about the vendor.

## 1. What the repository holds

| Folder | Contents | Count |
| --- | --- | --- |
| `notes/` | Device facts, hardware log, sensor parts list, list of files left out | 4 `[tag: measured]` |
| `spooky2/` | Three settings files, a screen inventory, a bridge scope, two USB trace scripts | 7 `[tag: measured]` |
| `quantum-scan/` | The rebuilt viewer, report, portal, program builder, CRM sender, and the Signal Lab microphone page | 21 `[tag: measured]` |
| `ao-scan/` | One Windows repair script | 1 `[tag: measured]` |

Left out by the device side, correctly: installers, drivers, the vendor's frequency databases and manuals, client and scan records, licence files, webhook settings, voice recordings. A search of the pushed files for passwords, tokens, licence keys and personal email addresses found none `[tag: measured]`.

## 2. What the files establish

### 2.1 Spooky2 output

- **Generator.** A two-channel unit on two serial ports; the model (GeneratorX) is inferred from its USB chip and the label has not been read `[tag: assumption]`; falsifier: the label says otherwise.
- **Every mode is an accessory on the same electrical generator.** Preset amplitude is at most 20 V peak to peak `[tag: measured]` (read from presets, not from an instrument).
- **No output has been measured.** The files give no magnetic field strength for the coil, no ultrasound power, no plasma tube voltage, no laser wavelength or power, and no maximum current.
- **Remote and scalar modes.** The files name no conventional physical quantity that reaches the subject. What the accessory receives is an ordinary electrical signal.
- **Which accessories are on site is not confirmed.**

### 2.2 Control and logging

- The serial command format is undocumented and no traffic has been captured. The trace scripts exist but have not produced a capture.
- **No documented way to run with the output off** while screen and timing stay the same. Setting amplitude to zero shows on the operator's screen and darkens the remote accessory's lights.
- The program log is switched off (`Write_Program_Log=0`). Whether its entries carry a timestamp is unknown.
- The device-side recommendation, which this note adopts: a sealed, unlabelled box in the cable that either passes the signal or diverts it to a matched dummy load, with the key held by someone outside the test.

### 2.3 The original scan software

- The launcher and the voice module were read as decompiled source. **The program that produces the body scan was not examined**; it is stored packed. The device-side note withdraws an earlier statement that a random-number origin had been proven.
- What was found: the serial code handles only licence data; the launcher closes the serial port before starting the body-scan program and passes it no measured values; the helper library imports random-number, clock, file and network functions and no audio, serial, USB or sensor functions.
- Stored results are pairs of whole numbers from 1 to 9. Pooled, both centre on 5 in a near-symmetric bell shape, and the second is almost always within 2 of the first.
- **Reading.** That pattern fits generated numbers better than a sensor. Probability that the body-scan numbers carry no information about the person scanned: 85% `[tag: estimate]`, range 60–97%; falsifier: the repeat-scan check in section 5 shows the same person's scans agree with each other more than different people's scans do.
- The voice module is different: it records the microphone and computes a real frequency spectrum. What that spectrum means for health is a separate question the files do not answer.

### 2.4 The rebuild (Quantum Scan)

- The viewer, report and portal display the original software's stored numbers. They add no measurement. The portal's "Balance score" out of 100 is computed from those numbers (`portal.template.html:178`).
- The program builder ranks body regions by those numbers and looks each up in `frequency-map.csv`. The table has 117 `[tag: measured]` regions and 0 `[tag: measured]` frequencies filled in, so the builder currently outputs nothing.
- The sender posts the ranked regions, tied to a contact's email or phone, to a CRM webhook.
- **Signal Lab is honest work.** It emits a known sweep, records the microphone, computes response over stimulus, tags outputs as measured or derived, and labels the health meaning as unresolved. It has built-in numerical self-tests.
- The bone-conduction pad, in one uncontrolled recording test, behaved as a weak air microphone and not as a contact sensor. A parts list for a real contact sensor with a reference channel is written.

### 2.5 Real sensor inputs available

| Input | Quantity | Passive? |
| --- | --- | --- |
| Spooky Pulse clip | Heart rate, heart rate variability | Yes |
| Generator current and phase reading | Current drawn by the load; phase between voltage and current | No — exists only while a signal is being sent into the load |
| Microphone | Sound | Yes |

No skin conductance or temperature input exists on either system. With no pulse sensor connected the software shows an emulated graph, so a moving display is not evidence of a reading.

## 3. Consequences

1. **The scan-to-frequency chain rests on numbers of unshown origin.** Scan region → deviation from 5 → frequency program → generator: if the first link is generated numbers, every later link is noise delivered with a number attached. The check in section 5 settles the first link at no cost.
2. **Until that check is done, two things should pause:** sending scan-ranked regions to client records, and filling `frequency-map.csv`. A balance score shown to a person, even with the disclaimer, will be read as a statement about their body.
3. **The detection work worth building is Signal Lab plus a contact sensor**, because it is the only path here that measures something and can be tested for repeatability.
4. **Correction to the claims map of this date.** Its coil, plasma and ultrasound strengths came from seller pages. Apart from the 3.5 MHz plasma limit, none appears in the local files. They stay `[tag: assumption]` until rung 0 measures them.

## 4. Plant screening protocol (rung 1), written for this hardware

Draft. It becomes fixed when the author commits it, unchanged, before the first tray is sown.

### 4.1 The single question

Does the coil accessory, driven at one fixed setting, change early seedling growth compared with an identical coil receiving no signal?

Prior that a real difference exists and is found: 20% `[tag: estimate]`, range 5–40%; falsifier: the result of this protocol. This is lower than the 25% in the claims map because the coil's field strength is unknown and may be far below the fields used in published plant studies.

### 4.2 Stage 0 — bench, before any seed

| Step | Measure | Pass condition |
| --- | --- | --- |
| 0.1 | Confirm a coil accessory is on site; read the generator label | Both present |
| 0.2 | Oscilloscope on the output into the coil at the chosen setting | Waveform and voltage recorded |
| 0.3 | Magnetic field meter at the tray position | A number, recorded. If it is below the local background field (about 50 microtesla `[tag: assumption]`, range 25–65; falsifier: the meter reading with the coil off), write that down: the prior in 4.1 halves |
| 0.4 | Switch box: signal to coil in one position, to a matched dummy load in the other | Meter reads background at the tray in the sham position |
| 0.5 | Thermometer under each tray, coil running 24 hours | Difference between stations under 0.5 °C `[tag: assumption]`, range 0.3–1.0; falsifier: a pilot showing germination insensitive to a larger gap. A warm coil is a heater, and heat alone speeds germination |
| 0.6 | Turn on the program log; make one logged run into the dummy load | Log shows start and stop times, or an independent logging meter is added |

### 4.3 Design

- **Two identical stations**, each with its own coil under the tray position, in the same room, at least 1 m apart `[tag: assumption]`, range 0.5–2 m; falsifier: step 0.4 shows field from the live coil at the other station.
- **One generator, one sealed box.** The box routes the signal to coil A or coil B; the other coil receives nothing. The box has no markings that reveal its state.
- **Random assignment per run.** A person who never sees the plants sets the box from a pre-generated random list and keeps the list sealed. Each run is one pair: one live tray, one sham tray.
- **The unit is the tray, not the seed.** Seeds in one tray share water, light and position.
- **Runs:** 20 `[tag: assumption]` pairs, range 16–30; falsifier: a pilot of 6 pairs giving a different spread. With 20 pairs the smallest reliably detectable effect is about 0.66 standard deviations of the pair difference `[tag: estimate]`, range 0.6–0.75; falsifier: a standard power calculation for a paired test at 80% power and 5% two-sided error.
- **Material:** one seed lot of one fast species (radish or cress), 50 `[tag: assumption]` seeds per tray, range 30–100; falsifier: a pilot showing tray means too noisy. Same substrate weight, same water volume by syringe, same light.
- **Setting:** one waveform, one frequency, one amplitude, one daily duration, chosen by the author and written into the sealed sheet before run 1. Published plant work mostly used static fields or 50–60 Hz at millitesla strength (recalled, not re-checked this session); a setting near that range has the best prior.

### 4.4 Outcomes

- **Primary (one only):** mean shoot length per tray at day 7, measured from photographs by a person who does not know the assignment.
- **Secondary:** germination count at 48 hours; fresh weight at day 7.
- **Recorded every run:** temperature at both trays, box log, generator log, any deviation.

### 4.5 Analysis, fixed now

- Paired comparison of live minus sham tray means across all runs, two-sided, threshold 5%.
- No run is dropped after unblinding. Exclusion rules (spilled tray, temperature gap over the limit in 0.5) are applied before the key is opened.
- The key is opened once, after the last measurement is entered.

### 4.6 What each result means

| Result | Reading | Next |
| --- | --- | --- |
| No difference | At this setting and field strength the coil does nothing detectable to seedlings. Not a verdict on other modes | Stop this setting. One further setting may be tried under a new sealed sheet; more than that becomes a search that will find a false positive |
| Difference, temperature gap present | Unresolved: heat explains it | Fix the heating, repeat |
| Difference, clean | A candidate effect | Replicate with a different person running it; then three dose levels (zero, half, full amplitude) — a real effect should scale; then a different frequency at the same field to test whether frequency matters at all |
| Difference that does not replicate | Chance | Stop |

Only after a replicated, dose-dependent result does any question about gene expression in plants become worth its cost.

### 4.7 What the business may say during rung 1

"We are running a blinded trial of whether this device affects seedling growth." Nothing more.

## 5. A zero-cost check on the scan numbers

The stored scan files already answer whether the numbers track the person. It needs no device and no licence, and no identifying detail leaves the device computer.

**Sealed expectation, written before the check is run.** If the numbers are generated, agreement between two scans of the same person equals agreement between scans of different people. Forecast: the same-person correlation exceeds the different-person correlation by less than 0.10 `[tag: estimate]`, probability 88%, range 65–97%; falsifier: the check itself.

**Request for the Claude on the device computer:**

> Read the stored `.tht` scan sessions. Do not copy, print or upload any name, session identifier or client detail. Group sessions by person using the folder structure. For every pair of sessions, compute the correlation of the "regular" values across all matching region lines. Report only: the number of people with two or more sessions; the number of same-person pairs and different-person pairs; the mean and spread of correlation for each group; and the same two figures for the "frequency" value. Also report, for the same person scanned twice on the same day if any exist, the share of readings that are identical. Do not run any device or scan.

| Outcome | Reading |
| --- | --- |
| Same-person and different-person agreement both near zero | The numbers do not track the person. Retire the body-scan display, the balance score and the scan-ranked frequency builder |
| Same-person clearly higher | The numbers track something stored per person. Next question: is it the body, or a seed taken from the name or date? Re-scan one person under two profile names |

## 6. What could not be established from the files

Measured output for any mode; coil field strength; which accessories are on site; the serial protocol; whether the program log is timestamped; the contents of the packed body-scan program; what output hardware the original scan software drove (the hardware log's best reading is audio through a headset, unconfirmed).

## 7. Acceptance gate

| Item | Kind | Disposition |
| --- | --- | --- |
| Device effect on plants, people or cells | Imported claim | **Quarantined.** No support added by this note |
| Body-scan numbers reflect the body | Imported claim | **Quarantined; evidence in the files leans against.** Section 5 is the test |
| Vendor generated the numbers deliberately | Imported claim | **Not established.** The packed program was not read |
| Plant protocol, repeat-scan check | Draft instruments | **Held for rework** pending the author's commit; an AI does not mark them accepted |
| Signal Lab transfer-function measurement | The author's own instrument | A real measurement of sound; its health meaning is unresolved and no health meaning is estimated here because no prior, no structure, no analogue and no trend exists for mapping a voice or tissue spectrum to wellbeing in these files |

Nothing in this note changes any version text.
