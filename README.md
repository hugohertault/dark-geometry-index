# Dark Geometry

**A unified geometric framework deriving spacetime, the Standard Model spectrum, dark matter, dark energy, and the cosmological constant from a single empirical input: the spatial dimension *d* = 3.**

Author: **Hugo Hertault**
Repository: <https://github.com/hugohertault/dark-geometry-index>

---

## What this is

Dark Geometry (DG) is a theoretical-physics framework built on one foundational relation — the **Hertault axiom** — which identifies the conformal mode of the spacetime metric with the local informational saturation ratio:

```
e^{dσ} = I = S_ent / S_Bek        (spatial convention, d = 3)
e^{Dσ₄} = I                        (spacetime convention, D = 4)
```

From this single relation, and the single empirical input **d = 3**, the framework derives — without further free parameters — the geometry of spacetime, all gauge couplings, the particle mass spectrum, dark energy, dark matter, black-hole thermodynamics, and the cosmological constant.

This repository contains:

1. **`index/`** — a complete, self-contained **formula index** (22-page compiled PDF + LaTeX source). This is the recommended entry point: every key formula, derivation, and prediction in one place.
2. **`articles/`** — the twelve companion articles, each provided as **LaTeX source + compiled PDF**, plus a copy of the formula index source (`DG_index.tex`) for convenience.
3. **`figures/`** — all reference figures of the framework, with an annotated index (`figures/00_INDEX_figures.md`) describing each figure and its key values; the `versions_auteur_originales/` subfolder keeps the original author versions.

---

## Quick start

**Just want to read it?** Open `index/DG_index.pdf`. It is a complete tour of the framework: the axiom derived from A to Z, the identity card of the Dark Boson, all derived constants, the four laws of informational thermodynamics, the particle sector, black-hole physics, the resolution of the information paradox, the six routes to the cosmological constant, and a full bibliography.

**Want the depth?** The `articles/` directory contains the full derivations. See the [guide to the articles](#the-articles) below.

---

## The single idea, in one paragraph

Space has three dimensions. That fact fixes the **Hertault angle** θ_H = arcsin(1/√d) ≈ 35.264°, which acts as a **cosmic beam-splitter** U(θ_H) ∈ SU(2) partitioning holographic information into a surface channel (cos²θ_H = 2/3, dark energy) and a bulk channel (sin²θ_H = 1/3, matter and gravity). Every derived quantity of the framework is a rational function of these two numbers. The conformal mode σ of the metric — the **Dark Boson** — is not a new particle but a *constrained* field (zero propagating degrees of freedom), whose density-dependent equilibrium makes one geometric object behave as gravity, dark energy, or dark matter depending on the local information ratio. That is the whole framework: *one universe, one field, one equation, three vibratory regimes.*

---

## The five books

The backbone of the framework is a five-volume series (the books themselves are published separately; their structure is reflected throughout the index and articles):

| # | Title | Content | Zenodo |
|---|-------|---------|--------|
| **Book 0** | *Dark Geometry* | Synthesis and overview | [10.5281/zenodo.19673186](https://doi.org/10.5281/zenodo.19673186) |
| **Book I** | *Informational Relativity* | Foundations: the axiom as equilibrium, existence via entropic free energy, Casini saturation | [10.5281/zenodo.18132261](https://doi.org/10.5281/zenodo.18132261) |
| **Book II** | *Informational Geometry* | Beam-splitter algebra, mass function, screening, Δn | [10.5281/zenodo.18870211](https://doi.org/10.5281/zenodo.18870211) |
| **Book III** | *Quantum Geometry* | Tensor network, dimensional selection d = 3, cascade, QG convergence | [10.5281/zenodo.18929646](https://doi.org/10.5281/zenodo.18929646) |
| **Book IV** | *The Holographic Fibration* | Spectral theory of 𝓕, Hertault algebra 𝔥_d, arithmetic, spectral uniqueness | [10.5281/zenodo.19546658](https://doi.org/10.5281/zenodo.19546658) |

---

## The articles

Twelve companion articles (in `articles/`), each developing one face of the framework (the folder also contains a copy of the index source `DG_index.tex`):

| File | Article | What it covers |
|------|---------|----------------|
| `Dark_Geometry.tex` | **Dark Geometry** | Programme overview; terminology (Dark Boson, "tachyonic" conventions) |
| `IDG.tex` | **Informational Dark Geometry (IDG)** | The axiom + the **four laws of informational thermodynamics**; BMS Ward correspondence |
| `HDG.tex` | **Holographic Dark Geometry (HDG)** | Holographic face; fibration 𝓗 = M³ ×_σ 𝓕; celestial central charge c = 16 |
| `HF-DG.tex` | **The Holographic Fibration** | Consolidated spectral/algebraic/arithmetic theory; equivalence theorem (Aczél / bootstrap / MERA / C*) |
| `QGU_DG.tex` | **Quantum Gravity Unification (QGU-DG)** | Energy-scale formulation; the five projections of θ_H |
| `MERA_DG.tex` | **The Hertault Network (MERA-DG)** | Pre-geometric tensor-network derivation; Gromov–Hausdorff convergence |
| `mDG.tex` | **Microscopic Dark Geometry (mDG)** | The Standard Model spectrum from the axiom and d = 3 |
| `spDG.tex` | **Sub-Planckian Dark Geometry (spDG)** | The fibre as resonator; Dark Boson as unique normalisable mode; masses as nodes |
| `dg_tensions.tex` | **Resolving the σ₈ and H₀ Tensions** | The Coupling Identity (CI-1…CI-7); monoid identity 11/10 |
| `condensate_dynamics.tex` | **The Dynamics of the Hertault Condensate** | Damped Klein–Gordon EOM; inheritance exponent (d+1)/d |
| `decollapse.tex` | **Parametric Decollapse of Hertault Condensates** | Re-expansion / white-hole projection dynamics |
| `wzDG.tex` | **Equation-of-State Profiles (wzDG)** | w(z) and the vibratory regimes |

---

## Key results at a glance

All derived from **d = 3**, with epistemic tiers: **A** = rigorously proved, **B** = derived with stated approximations, **C** = conjecture.

### Derived constants
| Quantity | Formula | Value | Tier |
|----------|---------|-------|------|
| Holographic exponent | β = cos²θ_H = (d−1)/d | 2/3 | A |
| Trace coupling | α* = sin(2θ_H)/(4π) = √2/(6π) | 0.07503 | A |
| Non-minimal coupling | ξ = β/[4(1+β)] = (d−1)/[4(2d−1)] | 1/10 | A |
| Cosmic fractions | Ω_Λ = cos²θ_H, Ω_m = sin²θ_H | 2/3, 1/3 | A |
| Horizon state count | N = (d/(d−1))·d^((d+1)^(d+1)) = (3/2)·3²⁵⁶ | 2.085×10¹²² | A |

### Particle sector (selected)
| Observable | Prediction | Accuracy |
|------------|-----------|----------|
| Electroweak VEV | v_H = 2√2 M_Pl e^(−4π²−βα*²) = 246.225 GeV | 23 ppm |
| Higgs mass | m_H = v_H(2/π)^(3/2) = 125.07 GeV | 0.03% |
| Proton/electron ratio | m_p/m_e = 6π⁵ = 1836.118 | 19 ppm |
| Koide parameter | Q = (d+1)/(2d) = 2/3 (= β only at d=3) | 10⁻³% |
| Heaviest neutrino | m₃ = 4d⁴π³v_H²/M_Pl = 49.88 meV | 0.7% |
| Neutrino sum | Σm_ν = 58.4 meV (< 72 meV, DESI) | — |
| ν mass-squared ratio | Δm²₂₁/Δm²₃₁ = 1/F₉ = 1/34 | — |

### Cosmological tensions
- **H₀ tension** resolved algebraically by the monoid identity H₀^SH0ES / H₀^Planck = 11/10.
- **σ₈ tension** relieved by ξ = 1/10, giving σ₈ = 0.766.
- The two are locked together by the **Coupling Identity** Δn = 8α*²(1+β)ξ = 2βα*² (seven equivalent forms CI-1…CI-7).

### Gravity & black holes
- Bekenstein–Hawking entropy, Hawking temperature, and the four laws of BH thermodynamics derived from the axiom.
- **Information paradox** resolved structurally: Page curve as a theorem (t_Page = (1−2^(−3/2))t_evap ≈ 0.646 t_evap), unitarity, explicit microscopic recovery via two-frequency correlators — no firewalls, no replica wormholes.

---

## Falsifiable predictions

The framework makes sharp, quantitative predictions that current and near-future experiments can confirm or refute:

- **JUNO** (operational): Δm²₂₁/Δm²₃₁ → 1/34 = 0.02941 to sub-percent by ~2030. The sharpest falsifier.
- **DESI / cosmology**: Σm_ν ≈ 58.4 meV. Tightening bounds below this would stress the normal-hierarchy prediction.
- **LISA**: gravitational-wave echoes from a ~10⁷ M_⊙ parent black hole, amplitude decay (sin²θ_H)^n = (1/3)^n.
- **Ringdown spectroscopy** (LIGO/Virgo/LISA): BH entropy log-correction S = S_BH − (11/6)ln S_BH.

---

## How to compile the index

The index PDF is already provided (`index/DG_index.pdf`). To rebuild it from source:

```bash
cd index
pdflatex DG_index.tex
pdflatex DG_index.tex     # run twice for the table of contents
```

Requires a standard LaTeX distribution (TeX Live / MiKTeX) with the packages:
`amsmath, amssymb, amsthm, mathrsfs, mathtools, geometry, booktabs, array, longtable, needspace, xcolor, tcolorbox, enumitem, hyperref`.

The index uses English-language `babel`. The companion articles in `articles/` may use additional packages and reference figures in `figures/`.

---

## Repository structure

```
dark-geometry/
├── README.md                 ← this file
├── index/
│   ├── DG_index.pdf          ← the complete formula index (22 pp, compiled)
│   └── DG_index.tex          ← LaTeX source of the index
├── articles/                 ← the twelve companion articles (LaTeX)
│   ├── Dark_Geometry.tex
│   ├── IDG.tex
│   ├── HDG.tex
│   ├── HF-DG.tex
│   ├── QGU_DG.tex
│   ├── MERA_DG.tex
│   ├── mDG.tex
│   ├── spDG.tex
│   ├── dg_tensions.tex
│   ├── condensate_dynamics.tex
│   ├── decollapse.tex
│   └── wzDG.tex
└── figures/                  ← figures referenced by the articles
```

---

## How to cite

```bibtex
@misc{hertault_dark_geometry,
  author       = {Hugo Hertault},
  title        = {Dark Geometry: A Unified Framework from d = 3},
  year         = {2026},
  howpublished = {\url{https://github.com/hugohertault/dark-geometry-index}},
  note         = {Five-book series and companion articles}
}
```

When citing individual results, reference the relevant book (Book 0–IV) or article as listed above.

---

## Status and philosophy

Every key parameter admits **at least two, often three, logically independent derivations** that converge on the same value — a deliberate discipline that distinguishes the framework from parameter fitting. Results are honestly graded (Tier A/B/C). The framework is offered to the community in the spirit of open science: it is falsifiable, its predictions are explicit, and it is now in the hands of researchers to test, criticise, and extend.

*One universe, one field, one equation, three vibratory regimes.*
*Everything derived from d = 3 via the Hertault angle.*

---

## License

© 2026 Hugo Hertault. All rights reserved unless a license file is added.
Consider adding a license (e.g. CC-BY-4.0 for the documents, MIT for any code) before public release if you wish to permit reuse.

---

## Archived references (Zenodo)

The five books of the series are permanently archived on Zenodo with the DOIs
listed in the table above. The companion articles in `articles/` cite these
DOIs in their bibliographies.

## Recompiling the articles

The compiled PDFs are provided. To recompile from source, note that a few
articles reference figures under local paths; copy the corresponding files
from `figures/` as follows before running `pdflatex`:

| Article | Expects | Provided as (in `figures/`) |
|---|---|---|
| `Dark_Geometry.tex` | `figs/fig_*.png` | same names (`fig_scale_dep_gravity.png` → `fig_scale_dep_gravity_v2.png`) |
| `decollapse.tex` | `figures/fig1..4_*.png` | `dc_fig1..4_*.png` |
| `condensate_dynamics.tex` | `figures/condensate_regimes.png` | `condensate_regimes.png` |
| `dg_tensions.tex` | `fig1_suppression.png`, `fig2_tensions.png`, `fig3_mass_function.png`, `fig_growth.png`, `fig_alpha_running.png` | `dgt_fig1_suppression_combined.png`, `dgt_fig2_tensions_combined.png`, `dgt_fig3_mass_function.png`, `fig_growth.png`, `fig_alpha_running.png` |
| `wzDG.tex` | `dg_fsigma8.png` | `dg_fsigma8.png` |

## License

This work (texts, compiled PDFs and figures) is released under the
**Creative Commons Attribution 4.0 International** license (CC BY 4.0) —
see [LICENSE](LICENSE). You are free to share and adapt the material for any
purpose, provided appropriate credit is given.
