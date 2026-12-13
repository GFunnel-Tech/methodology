# Author Clarification — the base code is the first step; the whole is the Omni Process; superposition and stability is the best capture, not a full one

*Substrate document · 2026-12-13 · Recorded in session with the author (Cameron Garlick) while building hymn-form songs (`operations/songs/`). Loads the 2026-12-09 substrate note, v5.1 Layer 0 and Layer I, v5.4 §2–3, and the repository's AI-facing documents.*

> **Status: substrate, not canon.** Records author statements, shows where canon carries them, and fixes where the AI-facing documents let an AI miss them. Nothing here edits a released version. No variable is narrowed.

## The statements, as given (same session, in order)

1. *"Detect process respond is not the methodology."*
2. *"That is simply the first step."*
3. *"Look at the Omni process it is the entire process. The process of quantum superposition and stability is the best capture, but it doesn't fully capture it."*
4. *"Please help update this because AI gets this wrong every time."*

## §1 · What the repository already had, and why it did not hold

The 2026-12-09 note fixed the *definitions* (glossary, one-line descriptions). An AI still reduced the methodology to its base code in this session, three ways in a row (as the chorus, as the "headline secret", and then as a ladder of layers instead of one process). The reasons are in where the guard sat:

| Where an AI reads | State before this note | Result |
| --- | --- | --- |
| `SessionStart` hook text | Mode and tag rule only | The first thing in context says nothing about the whole vs the code |
| `CLAUDE.md` top box | Three lines, none about it | The runbook an AI reads first is silent |
| `tools/check_output.py` (Stop lint) | Checks tags and mode only | An answer that equates the methodology with the base code passes |
| `AGENTS.md` | Right sentence, one line, inside a long paragraph | Skimmed |
| Statements 2 and 3 | Nowhere | The base code was not placed as a *step*; no capture was named |

## §2 · What canon carries

| Statement | Canon | Reading |
| --- | --- | --- |
| Base code = first step | v5.1 Layer 0: "Layer 0 is the codon. Every layer that follows is a protein." The Master Meta-Algorithm has 12 steps; v5.3 adds the Container above the layers | Layer 0 is the first step of the process, not its extent |
| The whole = origin → all things → thought → self | v5.1 opening; Layer I Part V; 2026-12-09 note §1 | Already held |
| Superposition + stability as best capture | v5.4 §2 (the loop: knot "stable for a moment" until the summed interactions untie it) and §3 (closure: "a knot persists until the superposition reaches the specific configuration that unties it"); v5.2 run notes ("collapse of the superposition, rebuilt") | Held as a *derivation*. v5.4 states zero novel predictions and carries four cautions (Bell, environmental decay rates, point-like quarks, the measurement problem). It is not physics |
| "Doesn't fully capture it" | v5.4 Gap 1 ("first boundary proven-open"); v5.2 new variable "what carries the integration across the collapse?"; v5.1 Part IX (identity continuation held open) | The remainder is named and `held-open`; no claim that the capture is complete |

## §3 · Classification

| Item | Tag | Reason |
| --- | --- | --- |
| The base code is the first step of the Omni Process, not the Omni Process | `forced` as a naming/placement decision | Stipulated by the author about their own term; canon already says Layer 0 is a codon |
| Superposition-and-stability is the best single capture | `estimate` | A characterisation, derived from v5.4 §2–3, which is itself a derivation. Falsifier: a capture that covers the origin-to-self span better, or a case the cycle cannot express |
| The capture is incomplete | `held-open` | Canon names the open items above; nothing here closes them |

## §4 · What changed in the repository

Non-canon only: `CLAUDE.md` (top box), `AGENTS.md` (a short section and a prohibition), both `SKILL.md` files (a prohibition), `llms.txt`, `framework/README.md`, `docs/glossary.md`, `tools/check_output.py` (SessionStart text and a Stop-lint check), `CHANGELOG.md`, `substrate/README.md`, `operations/songs/README.md`. No released version, audit record, base code, container, or variable changed.

## §5 · The guard, in one paragraph (the text an AI is now given)

> **The base code is not the methodology.** `DETECT → PROCESS → RESPOND` is Layer 0, the first step. The Omni Process is the whole: the process connecting the origin of creation, through all things, to thought and to self. The best single capture of the whole is the superposition → collapse → stability → untie loop (v5.4 §2–3), and it does not fully capture it. Never summarise, title, compress, or teach the methodology as the three operations. If you use the capture, label it a derivation, carry v5.4's four cautions, and name what it leaves open.
