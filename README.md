# Synchronization Resistance: Measuring Multi-LLM Agreement Difficulty

A pre-registered five-hypothesis validation study of **Synchronization Resistance (SR)** — a per-prompt scalar, derived from the Kuramoto order parameter R(K) over a coupling sweep, that measures how hard it is to make a population of language models agree on a question.

**Scorecard: 3 pass · 1 inconclusive · 1 fail.** We publish the failure with the passes.

| Hypothesis | Result | Key metric |
|---|---|---|
| H1 — SR tracks human intuition | **INCONCLUSIVE** | ρ=0.300482 (p=0.258134), just inside the pre-registered inconclusive interval [0.30, 0.50] |
| H2 — R(K) curves are classifiable | PASS | 18/20 at R²>0.90 |
| H3 — Two-point shortcut | PASS | MAE=0.04 vs full 11-point sweep |
| H4 — Replication stability | PASS | 0/4 status flips |
| H5 — Category discrimination | **FAIL** | JT p=0.06; predicted ordering violated (Creative > Controversial) |

The headline finding is the H5 failure: on these 16 prompts, the four categories did not follow the predicted order. Creative had a higher mean SR than controversial. A category containing both SR=0.00 and SR=2.00 prompts cannot route anything. The instrument crosscuts human intuition — which is either its value or its problem. That's what we want argued about.

> **Data correction (2026-07-20):** four of the 66 sweep series had replayed a non-responding model as a zero-phase oscillator, reporting six members where five responded. The four series have been corrected in place (originals preserved in git history). Every disposition above is unchanged — H3's error tightens slightly, nothing flips. Full write-up: [**ADDENDUM_SR-01.md**](ADDENDUM_SR-01.md); machine-readable record: [`data/CORRECTION_SR-01.json`](data/CORRECTION_SR-01.json).

> **Errata (2026-12-11):** post-publication corrections to the archived paper's tables and wording are recorded in [**ERRATA.md**](ERRATA.md). The archived PDF is unchanged.

## Check it yourself

`analysis/reproduce.py` re-derives the scorecard from the R(K) values committed in
`data/k_sweep/`. No engine, no API key, no GPU — it performs exactly these five checks:

- **H1** — Spearman correlation between the pre-rank and 3-rep-mean SR over the 16 non-adversarial prompts;
- **H2** — constant-vs-linear fit comparison (R² > 0.90) over the 20-prompt set (rep1);
- **H3** — mean absolute error of the two-point (K=0, K=0.5) SR shortcut against the full 11-point sweep over the 20-prompt set;
- **H4** — SR status-string stability (status flips) across the three replicates for the four designated prompts;
- **H5** — category means and the F<C<X<S ordering check over the 16 non-adversarial prompts.

It does **not** repeat the archived paper/protocol analyses: the full H2
sigmoidal-vs-linear-vs-constant AIC model selection, the H4 numeric crossing rule, or the
H5 Jonckheere–Terpstra trend p-value and effect-size test. Those live in the archived
paper and the OSF pre-registration.

```bash
pip install numpy scipy
python3 analysis/reproduce.py
```

It prints the whole scorecard in a few seconds. **[REPRODUCE.md](REPRODUCE.md)** explains what's
in the box — and states the boundary plainly: we publish the derivation (R(K) → SR → the five
tests), not the measurement that produced R(K). Those values are here as **inputs we're asking
you to check, not outputs you can currently regenerate**. Companion run manifests
(`manifest_K*.json`) are omitted; the public reproducer uses only the gate outputs, the
corrected CSV, and study metadata. This package ships the prompts, the K-sweep gate files,
and the derivation — not the hash-chained primary run receipts, the diagnostic R(K) plots,
or the T2 reproducibility ceremony bundle, which live in the external public archive
(OSF project [xv9j6](https://doi.org/10.17605/OSF.IO/XV9J6)). The substrate that ran the sweep is unreleased pending
counsel review.

### Samples and a methods deviation

The shipped code uses different prompt samples per hypothesis — stated here so the runs
match:

| Check | Prompts (n) | Which prompts |
|---|---|---|
| H1, H5 | 16 | the four non-adversarial categories × 4 (factual, creative, controversial, speculative) |
| H2, H3 | 20 | the 16 above + the 4 adversarial prompts (A1–A4); H2 uses rep1 |
| H4 | 4 | the designated stability prompts: F4_tides, C1_card_game, X3_mandatory_voting, S3_mars_colony |

Deviation: the paper's §4.2 says the four adversarial prompts are excluded from the
H1–H5 calculations, but the pre-registered H2/H3 tests specify 20 prompts and the shipped
code includes the four adversarial prompts in the H2/H3 set. This package follows the
shipped code.

H5 threshold note: the detailed pre-registration text requires p<0.01 (Bonferroni-corrected),
while the summary fail criterion is p>0.05 OR ordering violated. The observed result
(p=0.06 with Creative 0.72 > Controversial 0.39) fails under either threshold.

H1 comparator note: the pre-rank is one operator's AI-assisted pre-ranking (operator +
Claude session, reasoning recorded per rank; paper §4.4, `pre_ranking_source` in
`data/manifest.json`).

## Read it

- **Paper (v0.2.4):** [`paper/`](paper/) in this repo · DOI [10.5281/zenodo.20495904](https://doi.org/10.5281/zenodo.20495904)
- **All versions:** concept DOI [10.5281/zenodo.19953731](https://doi.org/10.5281/zenodo.19953731)
- **Pre-registration & results (before any data collection):** OSF registration [xqy5w](https://doi.org/10.17605/OSF.IO/XQY5W) (framework, 2026-03-17) · OSF project [xv9j6](https://doi.org/10.17605/OSF.IO/XV9J6) (Battery 3C hypotheses, deposited 2026-04-07, pre-data)

## Setup in one paragraph

Six local models (mistral 7B, gemma3 12B, glm4-flash, jamba-reasoning, phi4, qwen2.5 32B) via Ollama at temperature zero, 22 prompts committed at pre-registration, an 11-point coupling sweep K ∈ {0.0 … 1.0}. R₀ = baseline agreement at K=0; α = dR/dK = coupling susceptibility; SR = (τ−R₀)/α, capped at SR_MAX=2.0, with τ=0.70 fixed pre-data. Full definitions in the paper §3, methods §4.

## We want critique

This was built by a solo operator + AI collaborators, outside academia, on pre-registration discipline instead of institutional review. That means it has **not** been peer reviewed — we invite your direct critique: if the math is misapplied, the stats are underpowered, the Kuramoto framing is decoration, or the claims outrun the evidence — [open an issue](../../issues) or say it in [Discussions](../../discussions). Direct is better than polite.

Everything you need to make any of those arguments is in this repo — the prompts, the raw measurements, and the derivation. Run it, break it, and tell us what you found.

## License

- **Code in [`analysis/`](analysis/)** is licensed under the [Apache License 2.0](LICENSE).
- **[`data/`](data/) and repository documentation** (`README.md`, `REPRODUCE.md`, `ERRATA.md`, `ADDENDUM_SR-01.md`) are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
- **Archived study PDF in [`paper/`](paper/)** is licensed under [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/).

Statutory exceptions and limitations, such as fair use, are unaffected by these licenses.

Patent and trademark rights are outside the scope of the Creative Commons licenses. Section 3 of the Apache License 2.0 defines the patent grant for the code in `analysis/`.

Copyright 2026 BAION Systems LLC.

## Cite

Study author: Steven A. Mullins Jr.

> Mullins Jr., S. A. (2026). *Synchronization Resistance: Measuring Multi-LLM Agreement Difficulty: A pre-registered five-hypothesis study (Battery 3C)*. Zenodo. https://doi.org/10.5281/zenodo.19953731
