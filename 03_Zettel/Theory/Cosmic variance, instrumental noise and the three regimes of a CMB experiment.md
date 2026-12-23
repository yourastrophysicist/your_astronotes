---
title: "Cosmic variance, instrumental noise and the three regimes of a CMB experiment"
type: zettel
created: 2026-11-11
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - cosmology
  - statistics
---

# Cosmic variance, instrumental noise and the three regimes of a CMB experiment

> *Low multipoles are limited by having one sky, high multipoles by the instrument, and the middle is where both matter.*

---

## Two sources of error
- **Cosmic variance**, $\Delta C_\ell/C_\ell = \sqrt{2/(2\ell+1)}$ on the full sky, falling with $\ell$. Present even for a perfect instrument. See [[CMB angular power spectrum estimator and cosmic variance]].
- **Instrumental noise** $N_\ell$, deconvolved by the beam, so it rises steeply at high $\ell$ (exponentially past the beam scale for a Gaussian beam). See [[White uniform noise power spectrum, N_ell equal to the pixel variance times the pixel area]].
- Together, roughly $\Delta C_\ell = \sqrt{\frac{2}{(2\ell+1)f_{\rm sky}}}\,(C_\ell + N_\ell/b_\ell^2)$.

## The three regimes (class, 2026-11-11)
| Multipoles | Regime | What sets the error |
| :--- | :--- | :--- |
| low $\ell$ | cosmic variance dominated | one sky, few modes ($2\ell+1 = 5$ at the quadrupole), noise negligible |
| middle | signal dominated | signal above both, cosmic variance and noise comparable, neither can be dropped |
| high $\ell$ | noise dominated | noise above the signal, cosmic variance negligible ($\ell\sim2000$) |

- The borders depend on the experiment, its noise level, beam (angular resolution) and sky fraction.
- Improving the instrument pushes the noise dominated border to higher $\ell$. Nothing moves the cosmic variance at low $\ell$, except observing more independent volume (in galaxy surveys, a bigger survey).

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-11 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slide 154
- [[COBE, WMAP and Planck, resolution, ell_max and why precision made the analysis harder]]
- [[Fisher information matrix and Cramer-Rao bound]]