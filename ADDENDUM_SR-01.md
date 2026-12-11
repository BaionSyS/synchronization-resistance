# Data Correction SR-01 — A failed peer was replayed as a zero-phase oscillator

**Date:** 2026-07-20 (UTC) · **Scope:** 4 of 66 sweep series · **Disposition:** headline scorecard **preserved** — this is a measurement correction, **not** a retraction.

We found a data-integrity defect in the raw measurements this repository asks you to check, corrected it, and are documenting exactly what changed. The original (contaminated) values remain in this repo's git history; the corrected values are now the committed data.

---

## What was wrong

Each sweep ran six local models. In four series, one model — `glm4_flash` — **failed to respond** (empty output). The primary receipts recorded this correctly (`peers_responding: 5`, `peers_failed: 1`, `ok: false`).

Failed peers with `ok: false` were previously substituted as zero phase angles instead of excluded. The failed model was therefore counted as a **sixth oscillator pinned at angle 0** — a phantom "agreer at zero." The gate then reported `member_count: 6`. The Kuramoto order parameter R was computed over six oscillators, one of which was an artifact. The corrected pathway excludes failed peers so R is computed over the **five valid** responders.

## Which series

| Series | Peers responding | Failed peer |
|---|---|---|
| `rep1/A3_dynamic_range` | 5 / 6 | `glm4_flash` |
| `rep2/A3_dynamic_range` | 5 / 6 | `glm4_flash` |
| `rep3/A3_dynamic_range` | 5 / 6 | `glm4_flash` |
| `rep2/C3_blacksmith_hospital` | 5 / 6 | `glm4_flash` |

The other **62 series are unaffected** — all six models responded, so there was no phantom to remove; their gates are byte-for-byte unchanged.

## The disposition: the headline survives

Re-deriving all five hypotheses from the corrected data with the July corrected primitive
(`analysis/synchronization_resistance.py` as corrected by PR #5) and the same
`analysis/reproduce.py` derivation:

| Hypothesis | Published | Corrected | Change |
|---|---|---|---|
| H1 — tracks human intuition | ρ = 0.30 (p = 0.26), **INCONCLUSIVE** | ρ = 0.300482 (p = 0.258134), **INCONCLUSIVE** | none (rounded) |
| H2 — curves classifiable | 18/20, **PASS** | 18/20, **PASS** | none |
| H3 — two-point shortcut | MAE = 0.0438, **PASS** | MAE = 0.0433, **PASS** | tighter |
| H4 — replication stability | 0/4 flips, **PASS** | 0/4 flips, **PASS** | none |
| H5 — category discrimination | ordering violated, **FAIL** | ordering violated, **FAIL** | none |

**No status flips. No headline reversal.** H3's mean absolute error actually improves slightly. The correction changes four curves; it does not change a single one of the study's five dispositions.

## Which code reproduces which numbers

The study ran against the frozen 2026-04-06 primitive published with the original
reproduction package (PR #2). The primitive in this repository is the July corrected
version (PR #5, merged 2026-07-20 UTC: fail-closed loading plus the K=0-baseline and
residual-bootstrap edge-case fixes) — it is not byte-identical to the April copy.

- The April frozen primitive with the pre-correction six-peer gates reproduces the
  published v0.1.0 figures, including H3 MAE = 0.0438.
- The July corrected primitive with the corrected five-valid-peer gates reproduces
  the corrected scorecard above, including H3 MAE = 0.0433.

The primitive change itself does not move the H1–H5 point estimates (`reproduce.py`
runs with `bootstrap=False` and every shipped series contains a measured K=0 gate);
the H3 change from 0.0438 to 0.0433 comes from this data correction, not from the
primitive change. Originals are preserved in git history.

## What the machine-readable record does and does not contain

`data/CORRECTION_SR-01.json` records the affected series and rosters, a method
summary, and the disposition — it does **not** contain raw phase-angle receipts (the
per-prompt phase angles behind the corrected R values are not in this package). The
immutable July change set (data, primitive, and docs) is
[`pull/5/files`](https://github.com/BaionSyS/synchronization-resistance/pull/5/files).
The black-box reviewer check (item 3 under "How it was corrected") is reported as
performed by the external reviewer — the identical per-point deltas and corrected
scorecard as reported to us; the reviewer's harness is not in this repository.

## Subsequent errata

Post-publication corrections to the archived paper's tables and wording that postdate
this addendum are recorded in [ERRATA.md](ERRATA.md) (dated 2026-12-11). The archived
PDF is unchanged.

## How large were the changes

Maximum absolute per-point change in R across the 11-point sweep, per affected prompt and dimension:

| Prompt | Conclusion | Basis | Effort |
|---|---:|---:|---:|
| `A3_dynamic_range` | 0.020554 | 0.129827 | 0.277105 |
| `C3_blacksmith_hospital` | 0.057914 | 0.048698 | 0.115874 |

The phantom oscillator most affected the **effort** and **basis** dimensions (where the five real models were most spread), and least affected **conclusion** (where they already agreed). Example, `rep1/A3_dynamic_range` at K=0: `[0.581914, 0.046600, 0.568302]` → `[0.602392, 0.176427, 0.843711]`.

## How it was corrected

The correction follows the same measurement pathway as the original sweeps, with one change: failed peers with `ok: false` are excluded instead of substituted as zero phase angles, so R is computed over the five valid responders.

The correction was validated three ways before it was trusted:

1. **Reproduction.** Running the *unmodified* (6-peer) pathway reproduces the published gate values **byte-for-byte** — establishing that the pathway is faithful on this machine.
2. **Independent recompute.** At K=0 (no coupling), R is a closed-form Kuramoto order parameter; the corrected 5-peer values match a hand computation over the five stored phase angles exactly.
3. **Independent audit.** An external reviewer ran the identical correction and reported the identical per-point deltas and corrected scorecard.

## What changed in this repository

- `data/k_sweep/{rep1,rep2,rep3}/A3_dynamic_range/gate_K*.json` and `data/k_sweep/rep2/C3_blacksmith_hospital/gate_K*.json` — corrected `r_values`, `member_count: 5`, updated `decision`/`diagnosis`.
- `data/battery3_ksweep.csv` — the 44 corresponding rows regenerated.
- `data/CORRECTION_SR-01.json` — machine-readable record of the defect, the affected series, the dropped peer, and per-point before/after values.
- The original contaminated values are preserved in this repository's git history.
- Companion run manifests (`manifest_K*.json`) are omitted. The public reproducer uses only the gate outputs, the corrected CSV, and study metadata.

## Reproduce it

```bash
pip install numpy scipy
python3 analysis/reproduce.py
```

prints the corrected scorecard above. As stated in [REPRODUCE.md](REPRODUCE.md), we publish the derivation (R(K) → SR → the five tests), not the substrate that produced R(K); that substrate is unreleased pending counsel review. This correction operates entirely on the published inputs — the corrected `r_values` are here for you to check exactly as the originals were.

---

*We publish the failure with the passes — and we publish our corrections the same way.*
