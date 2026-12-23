# All-Prime Mumford–Tate and Grothendieck's Period Conjecture Hold for Siegel and Hilbert–Asai Motives; Kurokawa's Degree Equals 11 with Sharp *L*-Value Thresholds

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** v2  
**Permanent record:** https://mathpreprints.org/XVZXE.STODY  
**Preprint (Zenodo, v2):** https://doi.org/10.5281/zenodo.25552950  
**Preprint (Zenodo, all versions):** https://doi.org/10.5281/zenodo.25165241  
**Preprint (Hexagon):** https://hexagonmath.org/2612.01795  

## Paper (`v2`)

- **Standalone paper (`v2`, 40 pages, 3 figures, 1 summary table):**
  - Proves the all-prime Mumford–Tate conjecture and Grothendieck's period conjecture for genuine genus-2 Siegel spin motives (with odd-prime monodromy independent of 2-adic preprints; transcendence degree `11` for Kurokawa's $\Upsilon_{20}$), for non-CM Shimura-transfer Hilbert motives (Theorem 4), and for non-CM real-quadratic Asai motives without conjugate twists.
  - Proves algebraic independence of $\pi$, both spin periods, and the Petersson squared norm (or any critical standard $L$-value) for genuine full-level scalar even-weight Siegel eigenforms (real algebraic normalization), with sharp effectiveness threshold $3m > 2\kappa - 3$ and exact Wan volume degrees $(80, 86, 92)$ for $\Upsilon_{20}$ at $m = 14, 16, 18$ (and exact Wan degree $2\kappa - 2$ for all 16 spin period matrix entries).
  - Proves that for rational non-CM degree-$d$ Hilbert forms without conjugate twists ($\kappa \ge 4$), $\pi$ with signed periods (or any $\mathbb{F}_2$-affine basis of nonzero critical $L$-values) has transcendence degree $d + 2$, only $m = \kappa - 1$ is effective, and 2-adic Asai Mumford–Tate holds.
  - Establishes higher-rank Siegel period disjointness and the varying mixed Nori period inequality (Theorem 5).

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_siegel-hilbert-periods/tree/v2.03/lean (checked with `lake comparator` using `nanoda` 0.4.32; registered on Palomar at https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000018&version=1 ). The one checked statement (the critical-value ineffectiveness, top Wan degree 1 + d*kappa - d, transcendence degree d + 2, and binary affine-basis algebraic independence deductions in part 3 of Theorem 4 and Theorem 6.7) is proved from signed Shimura comparison with one sign shift, nonzero top critical values, critical ratios, and Wan volume estimates in SignedShimuraInput, together with Yoshida factorization and the full-family transcendence-degree lower bound d + 2 for the transcendence-degree and affine-basis clauses, passed as theorem inputs (not formalized in Lean, and not custom Lean axioms). Theorems 1–3, parts 1 and 2 of Theorem 4, Theorem 5, the remaining numbered propositions and lemmas, and all geometric Kuga–Sato, Shimura-curve, PEL automorphic, and period-ring realizations including SignedShimuraInput are not formalized as stated.

## What is in this repository

- `paper/goel_siegel_hilbert_periods_v2.pdf` — frozen PDF of `v2`.
- `tex/goel_siegel_hilbert_periods_v2.tex` — single-file LaTeX source of `v2` (with all 3 TikZ figures inlined).
- `lean/` — pure-Mathlib Lean 4 formalization (`Apache-2.0`, see `lean/LICENSE`).
- `lean_tauceti/` — TauCeti companion Lean 4 formalization (`Apache-2.0`, see `lean_tauceti/LICENSE`).

## Rights & Licenses

- `lean/` and `lean_tauceti/`: Licensed under the Apache License 2.0 (see `lean/LICENSE` and `lean_tauceti/LICENSE`).
- `paper/` and `tex/`: All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](timestamps/v2/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-23 05:27:43 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981282** (`2026-12-23 07:00:14 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
