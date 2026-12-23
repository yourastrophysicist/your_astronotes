---
title: "Statistical validation versus radial velocity confirmation of transiting exoplanets"
type: zettel
created: 2026-12-14
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - validation
  - confirmation
  - false-positives
---

# Statistical validation versus radial velocity confirmation of transiting exoplanets

> *Bayesian validation shows that a transit is over 99% unlikely to be a false positive, whereas dynamical confirmation requires measuring the companion mass via radial velocities or TTVs.*

---

## Why faint transit surveys forced validation

Early space transit missions revealed severe false-positive contamination. In the CoRoT Initial Run across 12,000 stars (`lecture_09_12_2025.pdf p. 21`), only **2 out of 26** transit candidates were confirmed planets ($\sim 10\%$), against 9 grazing EBs, 8 background EBs, 3 unsuitable host stars, and 4 unclear cases.

Kepler then monitored $\sim 200{,}000$ mostly faint stars and yielded thousands of KOIs too faint for high-resolution RV follow-up. Two statistical validation routes replaced one-by-one RV confirmation for population studies (`p. 22`).

1. **Multiplicity and TTVs**. Systems with multiple transiting planets have dramatically lower false-positive probabilities (Lissauer et al. 2012, 2014, validating $>800$ Kepler planets at 99% confidence), and observed TTVs directly prove gravitational multi-body interaction.
2. **Bayesian False Positive Probability (FPP)**. Codes including `BLENDER` (Torres et al.), `PASTIS` (Díaz et al. 2014), and `VESPA` (Morton 2012, 2015b), plus `Mantovan, Montalto, Piotto et al. (2022)` tailored for TESS, model the light curve against simulated Galactic populations of EBs, BEBs, and hierarchical triples to compute

$$\mathrm{FPP} = 1 - P(\mathrm{Planet}\mid D) = \frac{\sum_i \pi_i \mathcal{L}_i}{\sum_i \pi_i \mathcal{L}_i + \pi_{\rm pl}\mathcal{L}_{\rm pl}}.$$

Candidates passing $\mathrm{FPP} < 10^{-2}$ (or $< 10^{-3}$ in stricter protocols) are **statistically validated**.

## Survey rates and the confirmation distinction

- **Kepler KOIs (Morton et al. 2016, `p. 23`)**. Out of 7,056 KOIs analysed with `VESPA`, 1,935 had $\mathrm{FPP} < 1\%$ (1,284 not previously confirmed/validated), 3,168 were classified as false positives, and 428 additional KOIs were likely false positives (some potentially due to unmodelled TTVs).
- **TESS hot Jupiters (Beleznay & Kunimoto 2022, `p. 23`)**. Estimated false-positive rates for hot Jupiters vary strongly with host spectral type, at $14 \pm 7\%$ (A stars), $16 \pm 6\%$ (F stars), and $0\%$ (G stars).
- **Validated is not confirmed**. As Prof. Piotto emphasized in class (matching the same standard in [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]]), archives often merge validated and confirmed planets under a single "confirmed" label even when mass is unmeasured. **Statistical validation is powerful for demographic occurrence rates, but an individual candidate is only truly confirmed once RVs or TTVs measure its dynamical mass below $13\,M_{\rm J}$.** Because TESS targets bright nearby stars, a growing fraction of its candidates can receive true RV mass confirmation unlike Kepler.

---

## Figures

![exo 2025-12-09 p23 kepler fp](../../assets/images/exo_2025-12-09_p23_kepler_fp.png)
*Morton et al. (2016) disposition breakdown of 7,056 Kepler KOIs and Beleznay & Kunimoto (2022) TESS hot-Jupiter FP rates, highlighting the archive confusion between validated and confirmed planets* (lecture_09_12_2025.pdf, p. 23).

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-14 Exoplanetary Astrophysics, Lecture 21
- **Prof source**: lecture_09_12_2025.pdf, pp. 21 to 24
- [[Transit false positive vetting and blending validation]]
- [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]]
- [[Kepler mission results, K2 and the abundance of small planets]]
