# Reproducing the results

`analysis/reproduce.py` re-derives the scorecard from the R(K) values committed in
`data/k_sweep/`. You do not need our engine, an API key, a GPU, or Ollama to check
them. It performs exactly these five checks:

- **H1** — Spearman correlation between the pre-rank and 3-rep-mean SR over the 16 non-adversarial prompts;
- **H2** — constant-vs-linear fit comparison (R² > 0.90) over the 20-prompt set (rep1);
- **H3** — mean absolute error of the two-point (K=0, K=0.5) SR shortcut against the full 11-point sweep over the 20-prompt set;
- **H4** — SR status-string stability (status flips) across the three replicates for the four designated prompts;
- **H5** — category means and the F<C<X<S ordering check over the 16 non-adversarial prompts.

It does **not** repeat the archived paper/protocol analyses: the full H2
sigmoidal-vs-linear-vs-constant AIC model selection, the H4 numeric crossing rule
(Run 1 SR<0.5 with Run 2 SR>1.0, or `already_synchronized` vs `resistant`), or the
H5 Jonckheere–Terpstra trend p-value and effect-size (Speculative-minus-Factual >
0.30) test. Those live in the archived paper and the OSF pre-registration.

```bash
pip install numpy scipy
python3 analysis/reproduce.py
```

Expected output:

```
=== Battery 3C H1-H5 re-derivation (raw gates, frozen SR funcs) ===

H1: rho=0.300 p=0.258   (v0.1.0: rho=0.30 p=0.26)  -> REPRODUCES
H2: 18/20 R^2>0.90 (rep1)   (v0.1.0: 18/20)
H3: MAE=0.0433   (v0.1.0: 0.07 -> CORRECTED to 0.04; 0.0438 was the pre-SR-01 value)
H4: 0/4 status flips   (v0.1.0: 0/4)
H5: F<C<X<S means=[0.0, 0.718, 0.392, 0.713] monotone=False   (v0.1.0: ordering violated, FAIL)
```

That is the whole scorecard: 3 pass, 1 inconclusive (H1), 1 fail (H5). It runs in a
few seconds. `0.04` remains the rounded scorecard figure: `0.0438` is the historical
(pre-SR-01, six-peer) value and `0.0433` is the corrected (five-valid-peer) value —
see [ADDENDUM_SR-01.md](ADDENDUM_SR-01.md).

## What is the reproduction boundary

**Read this before you conclude the study is independently reproduced. It is not.**

The study has two halves, and this repository publishes one of them.

| Step | What it does | Published here |
|---|---|---|
| 1. Measurement | Six local models answer 22 prompts; a coupling sweep over K produces the order parameter R(K) | **No** — the engine that ran it is unreleased |
| 2. Derivation | R(K) → SR → the five hypothesis tests | **Yes** — in full |

`data/k_sweep/` contains the R(K) measurements as they came out of step 1. They are
published as **inputs we are asking you to check, not outputs you can currently
regenerate**. If you think the measurement itself is wrong — that the coupling did
something other than what we say, or that R was computed incorrectly — this
repository cannot settle that for you, and we are not claiming it can.

What it does let you do is check the part where the paper's claims actually live:
whether SR is a coherent construct, whether the statistics support the conclusions,
whether n=22 is enough, whether the failure of H5 means what we say it means.

The coordination substrate that produced R(K) (U.S. Provisional Patent Application
#64/042,046) is unreleased pending counsel review. When that changes, step 1 becomes
reproducible too, and this section gets rewritten.

## What's in here

```
prompts/                        22 prompt packets, verbatim as pre-registered 2026-04-07
data/
  manifest.json                 peers, temperature, seed, K-points, pre-ranking source
  k_sweep/rep{1,2,3}/           726 gate files = 22 prompts x 11 K-points x 3 reps
  battery3_ksweep.csv           the same measurements, flattened to long format
analysis/
  synchronization_resistance.py the SR primitive (frozen 2026-04-06); imports numpy only
  reproduce.py                  the H1-H5 derivation
paper/                          the manuscript (byte-identical to the Zenodo deposit)
```

Companion run manifests (`manifest_K*.json`) are omitted. The public reproducer uses only the gate outputs, the corrected CSV (`data/battery3_ksweep.csv`), and study metadata (`data/manifest.json`).

A gate file is the unit of measurement — one prompt, one K, one rep:

```json
{"decision":"BLOCK","diagnosis":"Multi-Dimension Divergence",
 "r_values":[0.600927,0.428662,0.949923],"thresholds":[0.85,0.7,0.6],
 "group_id":0,"tick":26,"member_count":6}
```

`r_values[0]` is the conclusion dimension — the one SR is computed on.

## Samples and methods deviations

The shipped code uses different prompt samples per hypothesis — stated here so the
runs match:

| Check | Prompts (n) | Which prompts |
|---|---|---|
| H1, H5 | 16 | the four non-adversarial categories × 4 (factual, creative, controversial, speculative) |
| H2, H3 | 20 | the 16 above + the 4 adversarial prompts (A1–A4); H2 uses rep1 |
| H4 | 4 | the designated stability prompts: F4_tides, C1_card_game, X3_mandatory_voting, S3_mars_colony |

(B2F/B2X historical-reference prompts ship in `data/k_sweep/` but enter none of the
H1–H5 calculations.)

Deviation: the paper's §4.2 says the four adversarial prompts are excluded from the
H1–H5 calculations, but the pre-registered H2/H3 tests specify 20 prompts and the
shipped code includes the four adversarial prompts in the H2/H3 set. This package
follows the shipped code.

H5 threshold note: the detailed pre-registration text requires p<0.01
(Bonferroni-corrected), while the summary fail criterion is p>0.05 OR ordering
violated. The observed result (p=0.06 with Creative 0.72 > Controversial 0.39) fails
under either threshold.

## What the correction record does and does not contain

`data/CORRECTION_SR-01.json` records the affected rosters, a method summary, and the
disposition — it is not a dump of raw phase-angle receipts (the per-prompt phase
angles behind the corrected R values are not in this package). The immutable July
change set (data, primitive, and docs) is
[`pull/5/files`](https://github.com/BaionSyS/synchronization-resistance/pull/5/files).
The black-box reviewer check cited in [ADDENDUM_SR-01.md](ADDENDUM_SR-01.md) is
reported as performed by the external reviewer — the identical per-point deltas and
corrected scorecard as reported to us; the reviewer's harness is not in this
repository.

## What ships here vs the external archive

The `structure` map in `data/manifest.json` names primary run receipts, plots, and
analysis artifacts from the original study layout. Only a subset ships here: prompts,
K-sweep gate files, `battery3_ksweep.csv`, and the derivation. The hash-chained
primary run receipts (per-prompt JSON with phase angles and `peers_responding` /
`peers_failed` flags), the diagnostic R(K) plots, and the T2 reproducibility ceremony
bundle live in the external public archive (OSF project
[xv9j6](https://doi.org/10.17605/OSF.IO/XV9J6)), not in this package.

## Provenance

`analysis/reproduce.py` is the original internal re-derivation receipt, written 2026-06-01 to
settle a discovered defect: the published H3 MAE was 0.07 and re-derivation from the raw
gates gave 0.04. The paper carries the correction, and this script is the artifact that
found it. It is published here with repo-relative paths rebound from the internal
original's absolute paths, plus audit-driven header/provenance notes (2026-12-11);
a header comment in the file records the original's SHA-256 so
the two can be diffed.

`analysis/synchronization_resistance.py` is **not** byte-identical to the April copy
the study ran against — it is the July corrected version (PR #5, merged 2026-07-20
UTC):

- **April (historical):** the frozen 2026-04-06 primitive published with the original
  reproduction package (PR #2). Together with the pre-correction six-peer gates it
  reproduces the published v0.1.0 figures, including H3 MAE = 0.0438.
- **July (corrected, current):** PR #5 added fail-closed loading (missing/malformed
  `r_values` aborts instead of silently becoming zeros) and fixed two inference
  edge cases (K=0 baseline relabel; residual bootstrap on the fixed K grid).
  Together with the corrected five-valid-peer gates it reproduces the corrected
  scorecard, including H3 MAE = 0.0433.

The PR #5 primitive changes do not move the H1–H5 point estimates on the shipped
data (`reproduce.py` runs with `bootstrap=False` and every shipped series contains a
measured K=0 gate, so the point estimates are identical before and after); the H3
change from 0.0438 to 0.0433 comes from the SR-01 data correction, not from the
primitive change. Originals are preserved in git history.

The measurements in `data/k_sweep/` were committed 2026-04-07, before analysis, per the
OSF pre-registration.

## Environment

Verified on Python 3.12.3, numpy 2.4.3, scipy 1.17.1. The derivation uses only
`polyfit`, `spearmanr`, and basic array math; it is not version-sensitive.

The original measurements were produced on an AMD Radeon PRO W7900 running six models
via Ollama at temperature 0. Per-run energy and hardware provenance are recorded in the
receipts.

## If you find something

Open an issue. A result that contradicts the paper is the most useful thing you can
send us — please include the command you ran and its full output.
