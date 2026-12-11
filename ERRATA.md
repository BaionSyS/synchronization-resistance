# Errata to the archived Battery 3C paper (v0.2.4)

**Date:** 2026-12-11 (UTC) · **Scope:** corrections to the archived manuscript's
tables and wording. The archived PDF in `paper/` is unchanged; this file records
what supersedes it. Every figure below reproduces from the shipped code and data
(`python3 analysis/reproduce.py`).

## R6 — Zero-SR prompts: two, not three

Two prompts returned SR = 0.0000 across all three replicates — `F4_tides` and
`X3_mandatory_voting` — not three. `C1_card_game` stayed at SR = 2.0000
(`resistant`) across all replicates, and `S3_mars_colony` varied (SR = 0.8197,
1.4354, 0.8218 across rep1/rep2/rep3).

The H4 result stands as zero status flips across the four designated prompts
(F4, C1, X3, S3). Any broader determinism phrasing for the instrument is
superseded by that statement: what was measured is stability of the status
strings across replicates, not a determinism guarantee.

## R7 — F4 slope in the paper's SR table

The archived paper's SR summary table (§6.7) lists `F4_tides` slope α = 0.0000.
The shipped primitive computes α = 0.1507, 0.1504, 0.1507 across rep1/rep2/rep3.

SR = 0.0000 is unchanged either way: baseline agreement (R₀ ≈ 0.835) already
exceeds the τ = 0.70 threshold, so the slope never enters the SR computation
(SR = 0 whenever R₀ ≥ τ).

## R8 — Narrowed H5 conclusion; H1 wording

- **H5:** the supported conclusion is: "On these 16 prompts, the four categories
  did not follow the predicted order. Creative had a higher mean SR than
  controversial." Broader claims about human categorical labels in general are not
  supported by this sample.
- **H1:** ρ = 0.300482 (p = 0.258134, n = 16) sits just inside the pre-registered
  inconclusive interval [0.30, 0.50] — not "exactly on the boundary". The
  comparator is one operator's AI-assisted pre-ranking (operator + Claude
  session, reasoning recorded per rank; paper §4.4, `pre_ranking_source` in
  `data/manifest.json`).
