# Mitochondria — Top-Down Breakdown

> **Status: derivation / work-in-progress. Not canon.** Scope: the mitochondrion of animal cells, with its genome and its inheritance. Reduced forms in other eukaryotes are listed as lifecycle outcomes (K5), not broken down.

**Canon anchor:** v5.1 Appendix A Stage 13 (Chemiosmosis), Stage 18 (Endosymbiosis / Mitochondrial Acquisition), Stages 21–22 (electron transport, ATP synthesis), Stage 61 (the mitochondrion as a throughput model); Domain 9 (Biological); Layer I.E, *The Practical Implication*; v5.2 Run 2 J and K ("engineer gradient establishment and collapse (the mitochondrion)"; "Down: one ATP/proton-gradient cycle").

**Audit records already in the repository (not re-graded here):** [`STAGE-018`](../../../audit/stages/STAGE-018.md) (origin), [`STAGE-021`](../../../audit/stages/STAGE-021.md) (which complexes pump protons), [`STAGE-022`](../../../audit/stages/STAGE-022.md) (ATP synthase ratios), [`STAGE-024`](../../../audit/stages/STAGE-024.md) (ion gradients).

**Opened by:** [`substrate/2026-12-01-nested-containers.md`](../../../substrate/2026-12-01-nested-containers.md), which reads this organelle through the container frame. That reading is kept out of the measured and derived tiers below.

**Completeness: held open.** Gaps are in [`gaps.md`](gaps.md).

---

## Measured anchors

All values retrieved 2026-12-01. Grades follow [`audit/SCHEMA.md`](../../../audit/SCHEMA.md) §1.1. A grade of `measured-single` here means one source was retrieved, not that the result stands alone in the literature.

| # | Quantity | Value | Grade | Source |
| --- | --- | --- | --- | --- |
| T1 | Human mitochondrial genome length; genes located | 16,569 base pairs; 2 rRNA, 22 tRNA, 13 protein-coding | measured-single | Anderson et al. 1981, *Nature* 290:457, [doi:10.1038/290457a0](https://doi.org/10.1038/290457a0) |
| T2 | Gene content across animal mitochondrial genomes | "with few exceptions" the same 37 genes | derived (survey) | Boore 1999, *Nucleic Acids Res.* 27:1767, [doi:10.1093/nar/27.8.1767](https://doi.org/10.1093/nar/27.8.1767) |
| T3 | mtDNA sequence evolution against single-copy nuclear DNA (primates) | 0.02 substitutions per base pair per million years; about 10× faster (5–10× on later sequencing) | measured-reproduced | Brown, George & Wilson 1979, *PNAS* 76:1967, [doi:10.1073/pnas.76.4.1967](https://doi.org/10.1073/pnas.76.4.1967); Brown et al. 1982, *J. Mol. Evol.* 18:225, [doi:10.1007/BF01734101](https://doi.org/10.1007/BF01734101) |
| T4 | Human genes encoding the mitochondrial proteome | 1,136; 13 in mtDNA; 99% nuclear | derived (curated inventory) | Rath et al. 2021, *Nucleic Acids Res.* 49:D1541, [doi:10.1093/nar/gkaa1011](https://doi.org/10.1093/nar/gkaa1011) |
| T5 | Loss of the nuclear gene *Tfam* (mouse) | severe mtDNA depletion; oxidative phosphorylation abolished; death before embryonic day 10.5 | measured-single | Larsson et al. 1998, *Nat. Genet.* 18:231, [doi:10.1038/ng0398-231](https://doi.org/10.1038/ng0398-231) |
| T6 | Sperm mitochondria in the fertilized egg (cow, primate) | ubiquitin-tagged, then destroyed; "nearly one hundred" enter | measured-single | Sutovsky et al. 1999, *Nature* 402:371, [doi:10.1038/46466](https://doi.org/10.1038/46466) |
| T7 | Paternal transmission of mtDNA in humans | none in 11,035 trios; 7 look-alike cases were nuclear copies of mtDNA | measured-single | Wei et al. 2020, *Nat. Commun.* 11:1740, [doi:10.1038/s41467-020-15336-3](https://doi.org/10.1038/s41467-020-15336-3) |
| T8 | mtDNA copies in mouse primordial germ cells | marked reduction per cell; ~200 per cell estimated as what the observed drift requires; disputed whether reduction alone explains the bottleneck | measured-single, contested | Cree et al. 2008, *Nat. Genet.* 40:249, [doi:10.1038/ng.2007.63](https://doi.org/10.1038/ng.2007.63); [PMC3717270](https://pmc.ncbi.nlm.nih.gov/articles/PMC3717270); [PMC2777314](https://pmc.ncbi.nlm.nih.gov/articles/PMC2777314) |
| T9 | Random mtDNA mutations through the mouse female germ line | amino-acid-changing mutations rapidly and strongly eliminated | measured-single | Stewart et al. 2008, *PLoS Biol.* 6:e10, [doi:10.1371/journal.pbio.0060010](https://doi.org/10.1371/journal.pbio.0060010) |
| T10 | Human mtDNA over one generation (1,526 mother–offspring pairs) | 45.1% of individuals carry mixed mtDNA; selection for and against variants; new variants track nuclear ancestry | measured-single | Wei et al. 2019, *Science* 364:eaau6520, [doi:10.1126/science.aau6520](https://doi.org/10.1126/science.aau6520) |
| T11 | Phenotypic threshold of mutant mtDNA | function holds until a mutation- and tissue-dependent fraction is passed | derived (review) | Rossignol et al. 2003, *Biochem. J.* 370:751, [doi:10.1042/BJ20021594](https://doi.org/10.1042/BJ20021594) |
| T12 | Mitochondria that lose membrane potential | Parkin recruited selectively; engulfed and eliminated | measured-single | Narendra et al. 2008, *J. Cell Biol.* 183:795, [doi:10.1083/jcb.200809125](https://doi.org/10.1083/jcb.200809125) |
| T13 | Trigger of the apoptotic program in cell-free extract | requires cytochrome c; apoptotic cells release it to the cytosol | measured-single | Liu et al. 1996, *Cell* 86:147, [doi:10.1016/S0092-8674(00)80085-9](https://doi.org/10.1016/S0092-8674(00)80085-9) |
| T14 | Mitochondrial membrane potential, intact cultured neurons | −139 mV at rest; −108 to −158 mV under load | measured-single | "Quantitative measurement of mitochondrial membrane potential in cultured cells", *J. Physiol.* 2012, [PMC3448152](https://pmc.ncbi.nlm.nih.gov/articles/PMC3448152) |
| T15 | A eukaryote with no mitochondrial organelle | *Monocercomonoides* sp.; secondary loss; iron–sulfur assembly by an acquired bacterial system | measured-single | Karnkowska et al. 2016, *Curr. Biol.* 26:1274, [doi:10.1016/j.cub.2016.03.053](https://doi.org/10.1016/j.cub.2016.03.053) |
| T16 | An animal with no mitochondrial genome | *Henneguya salminicola*; aerobic respiration lost; a related organelle retained | measured-single | Yahalomi et al. 2020, *PNAS* 117:5358, [doi:10.1073/pnas.1909907117](https://doi.org/10.1073/pnas.1909907117) |
| T17 | A second bacterium-to-organelle transition | UCYN-A in *Braarudosphaera bigelowii*; imports host proteins; divides with the host | measured-single | Coale et al. 2024, *Science* 384:217, [doi:10.1126/science.adk1075](https://doi.org/10.1126/science.adk1075) |
| T18 | Human germline de novo mutations (nuclear; for comparison) | 70.3 per child; +1.51 per year of father's age; +0.37 per year of mother's | measured-single | Jónsson et al. 2017, *Nature* 549:519, [doi:10.1038/nature24018](https://doi.org/10.1038/nature24018) |

(T19 in the substrate document is a physics row and is not an anchor of this area.)

---

## How this is broken down

By the rule derived in [`../membrane/README.md`](../membrane/README.md) (gap MF-03): L0 is the whole as one loop; L1 splits by role in that loop, plus the substrate (A), the loop run on itself (B) and the lifecycle (K). Runs go top-down.

One thing differs from the membrane. This structure carries its **own record** (H) and has its **own line of descent** (K), so the [information function area](../information/README.md) crosses it at two places. Links are given where they cross.

---

## L0 — The mitochondrion as one process

| Role | At the scale of the whole organelle |
| --- | --- |
| **Precondition** | Two membranes enclose a matrix; the inner one is sealed to protons. The organelle sits inside a cell that supplies 99% of its proteins (T4). |
| **DETECT** | Substrate and oxygen supply; the cell's ATP demand (as ADP returning); its own membrane potential (T14); the state of its genome copies (T10, T11). |
| **PROCESS** | Electrons pass down the respiratory chain and protons are pumped out (STAGE-021); the gradient is spent through ATP synthase (STAGE-022). |
| **RESPOND** | ATP out; heat; signals to the cell; and, past a limit, release of cytochrome c (T13) or its own removal (T12) → the next state of the organelle and of the cell. |
| **Across generations** | Passed down the maternal line only (T6, T7), through a narrowing (T8) and a filter (T9, T10). |

---

## L1 → L2

Legend: ☐ queued · *source pending* = no measured source attached yet · anchors in brackets.

### A. Boundary and compartments — *the substrate the loop runs on*

- ☐ A1 Outer membrane, inner membrane, intermembrane space, matrix — *source pending*
- ☐ A2 Folding of the inner membrane (cristae) — *source pending*
- ☐ A3 The inner membrane as a proton-tight capacitor [T14]

### B. Self-maintenance — *the organelle running the loop on itself*

- ☐ B1 Protein import from the cytosol [T4] — mechanism *source pending*
- ☐ B2 Fusion and fission of the network — *source pending*
- ☐ B3 Removal of failing units: loss of potential → Parkin → engulfment [T12]
- ☐ B4 Genome upkeep by nuclear-encoded machinery [T5]

### C. Energy conversion — *PROCESS*

- ☐ C1 Electron transport and proton pumping (audit STAGE-021)
- ☐ C2 The gradient as the intermediate store [T14; STAGE-024 last row]
- ☐ C3 ATP synthesis from the gradient (audit STAGE-022)
- ☐ C4 Uncoupling: gradient spent as heat — *source pending*

### D. Exchange with the cell

- ☐ D1 ADP in, ATP out — *source pending*
- ☐ D2 Substrate and ion carriers; calcium uptake — *source pending*

### E. Signals to the nucleus

- ☐ E1 Stress and energy-state signalling that changes nuclear gene expression — *source pending* ([`gaps.md`](gaps.md) TG-03)

### F. Cell-fate gating — *RESPOND, past a limit*

- ☐ F1 Cytochrome c release starts the death program [T13] (→ [information C6](../information/README.md); [membrane B1c](../membrane/README.md))

### G. Building blocks

- ☐ G1 Iron–sulfur cluster assembly [T15 shows it can be replaced] — pathway *source pending*
- ☐ G2 Part of heme synthesis — *source pending*

### H. The organelle's own record

- ☐ H1 A 37-gene genome, the same set across nearly all animals [T1, T2]
- ☐ H2 Fast-changing sequence [T3]
- ☐ H3 Many copies per cell, often mixed [T10]
- ☐ H4 Threshold tolerance of failing copies [T11]

### K. Lifecycle and inheritance

- ☐ K1 Origin by merger (audit STAGE-018; → [information F6](../information/README.md))
- ☐ K2 One-parent inheritance: paternal units destroyed [T6, T7]
- ☐ K3 Narrowing between generations [T8]
- ☐ K4 Filtering between generations, under nuclear control [T9, T10]
- ☐ K5 Outcomes in other lineages: reduced forms, genome loss, complete loss [T15, T16]; the same path taken by another bacterium [T17]
- ☐ K6 Decline within a lifetime — *source pending*

---

## Correspondence check — the mitochondrion vs. the container frame

The frame is [`substrate/2026-10-31-container-superposition.md`](../../../substrate/2026-10-31-container-superposition.md) §1. **Derivation; each row is a candidate, not a result.** The Forcing-Test read of each is in [`substrate/2026-12-01-nested-containers.md`](../../../substrate/2026-12-01-nested-containers.md) §3.

| Frame statement | Mitochondrial counterpart | Fit |
| --- | --- | --- |
| *Nothing is stable uncontained* | No mtDNA without the nuclear gene *Tfam* (T5); 99% of proteins supplied from outside (T4) | **Fits** |
| *It's not a stable fold* | Sequence changes about 10× faster than nuclear (T3) | **Fits** |
| *Stability is a property of the container* | Gene set held across animals (T2) by filtering from outside (T9, T10) | **Fits** |
| *The contained is a superposition of admitted outcomes* | Mixed copies in 45.1% of people (T10) | **Fits as an operation; fails as quantum superposition** (frequencies add) → TG-01 |
| *The container fixes which outcomes are admitted* | Selection tracks nuclear ancestry (T10); paternal units destroyed (T6) | **Fits** |
| *Every container has an open edge; it is the next scale's coupling* | Cytochrome c release gates the cell's death (T13) | **Fits** |
| *Self-containers are stable alone* | Not one: a former self-container, now contained (STAGE-018). Loss is survivable for the host in some lineages (T15, T16) | **Counter-instance to "indispensable"**, not to the frame → TG-05 |
| *Nesting runs strongest-coupling inward* | Order plausible; no magnitudes | Open → TG-04 |

## Patterns from this area

Added to [`../patterns.md`](../patterns.md) as P-09 to P-11, with second-instance candidates for P-06 and P-08.

```
Source: GFunnel Methodology (Omni Process) v5.1/v5.2, Cameron Garlick / GFunnel,
https://github.com/GFunnel-Tech/methodology, CC BY 4.0. Adapted; not endorsed by the author.
```
