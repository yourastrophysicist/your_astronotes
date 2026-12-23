---
title: "Dynamic nested sampling, adaptive live-point allocation and the dynesty weight function"
type: zettel
created: 2026-12-14
moc:
  - "[[Computational_Astrophysics_MOC]]"
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - bayesian
  - nested-sampling
  - dynesty
---

# Dynamic nested sampling, adaptive live-point allocation and the dynesty weight function

> *Instead of fixing $K$ constant, Dynamic Nested Sampling iteratively adds strands inside targeted likelihood bounds $[\mathcal{L}_{\min}, \mathcal{L}_{\max}]$ using a weight function $I(G, i)$ to tune resolution between evidence ($G=0$) and posterior ($G=1$).*

---

## Why static $K$ is suboptimal (slides 127 to 131)

In static nested sampling with constant $K$, the logarithmic prior-volume step is $\Delta\ln X_i \approx 1/K$ everywhere from $\ln X = 0$ to termination. Yet the posterior mass $\mathcal{L}(X)X$ is concentrated in a narrow interval around $\ln X \approx -H$: static sampling spends many iterations crossing the empty prior outer shell and cannot focus extra points on the typical set without inflating $K$ everywhere.

---

## Variable live points $K_i$ and shrinkage rules (slides 132 to 138)

Dynamic Nested Sampling (Higson et al. 2017, arXiv:1704.03459) starts with a baseline run and iteratively adds new strands inside specific likelihood intervals $[\mathcal{L}_{\min}^{(m)}, \mathcal{L}_{\max}^{(m)}]$, changing the active live-point count $K_i$ over prior volume ($\Delta\ln X_i \approx 1/K_i$):
- **Constant or increasing $K$** ($K_{i+1} \ge K_i$): prior shrinkage follows $T_{i+1} \sim \mathrm{Beta}(K_{i+1}, 1)$, giving $\ln(K_i / (K_i + 1))$.
- **Decreasing $K$** ($K_{i+j} < K_i$): when leaving a high-$K$ region, the dropped live points shrink uniformly via order statistics $U_{(K_i)}, \dots, U_{(K_i - j + 1)}$ with terms $\ln\\!\big((K - j + 1)/(K - j + 2)\big)$ (note SL136 accidentally leaves the label `"Constant/Increasing"` on this decreasing branch; SL138 writes the full sum).

---

## The Higson et al. (2017) allocation weight function (slides 141 to 143)

To decide where to add new strands at runtime, `dynesty` balances **posterior importance** $I_P(i)$ against **evidence importance** $I_Z(i)$ with a tuning knob $G \in [0, 1]$:

$$I(G, i) = G\frac{I_P(i)}{\sum_j I_P(j)} + (1 - G)\frac{I_Z(i)}{\sum_j I_Z(j)}, \qquad I_P(i) \sim \hat{p}_i, \qquad I_Z(i) \sim \frac{\mathbb{E}[Z_{>i}]}{K_i}.$$

- **$G = 0$ (100% evidence)**: allocates dense live points from $\ln X = 0$ down across the region contributing to remaining evidence $Z_{>i}$ so $\sigma(\ln\hat{\mathcal{Z}})$ is minimized.
- **$G = 1$ (100% posterior)**: allocates live points strictly under the posterior mass peak $\hat{p}_i$, maximizing effective posterior sample size.
- **$G = 0.25$**: hybrid trade-off resolving both evidence and posterior.

![comp 2026-12-14 p142 dynamic allocation](../../assets/images/comp_2026-12-14_p142_dynamic_allocation.png)
*Number of live points across $\log X$ for static vs dynamic nested sampling ($G=0, 0.25, 1$) relative to posterior mass (Higson et al. 2017)* (SL142)

---

## `dynesty` & astrophysical benchmarks (slides 157 to 173)

- **`dynesty`** (Speagle 2020): pure Python, modular, open source, parallelizable, flexible bounding/sampling methods, automated evidence + bootstrap KLD posterior stopping criteria (`dynesty.readthedocs.io`).
- With $G = 1$ and a 2% fractional KLD error stopping criterion, `dynesty` matched `emcee` posteriors while being **~3–6× more efficient** at generating good samples *before thinning* (SL166).
- **Astrophysical applications on the slides**: galaxy SED modeling ($D = 15$, SL167–SL169), supernova `LSQ12dlf` light curves ($D = 12$, SL170–SL171), and exoplanetary atmospheric retrievals ($D = 20$, typically $D \in [3, 20]$ with `MultiNest` / `PyMultiNest`, SL172–SL173).

---

## Related
- [[Nested sampling algorithm and Bayesian evidence computation]]
- [[Nested sampling stopping criteria and recycling the final live points, exponential versus uniform shrinkage]]
- [[Nested sampling uncertainties, KL divergence error scaling and single-run strand bootstrapping]]
- [[Speagle_2020_dynesty_Nested_Sampling\|Speagle (2020), dynesty]]
- [[10_Nested_Sampling_and_Evidence_Computation]]
- Lecture: 2026-12-14 Comp Astro L13, slides SL126–SL173
