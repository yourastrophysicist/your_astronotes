---
title: "TASTE project transit timing variations and differential photometry"
type: zettel
created: 2026-09-29
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-timing-variations
  - photometry
  - asiago-observatory
---

# TASTE Project Transit Timing Variations and Differential Photometry

> *The TASTE project (The Asiago Search for Transit timing variations of Exoplanets) is a long-term observational campaign using the Copernico 1.82m and Schmidt telescopes at Asiago to achieve sub-millimagnitude ground-based transit photometry for detecting unseen non-transiting companions via Transit Timing Variations (TTVs).*

---

## Core Physical Intuition

When an exoplanet orbits an isolated single star on an unperturbed Keplerian orbit, its transits occur with strictly constant periodicity:

$$T_{\text{tra}}(N) = T_0 + N \cdot P_{\text{orb}}$$

where $T_0$ is the reference transit epoch and $N \in \mathbb{Z}$ is the transit cycle number.

However, if additional unseen planets or planetary-mass moons reside within the system, mutual gravitational three-body interactions (especially near mean-motion resonances, MMR) continuously exchange orbital energy and angular momentum. This induces periodic gravitational accelerations and decelerations of the transiting planet along its orbit, causing the observed transit center times to deviate from the strictly linear ephemeris:

$$\Delta T(N) \equiv T_{\text{tra}}(N) - (T_0 + N P_{\text{orb}}) \neq 0$$

This deviation is known as a **Transit Timing Variation (TTV)**.

In 2010, the Department of Physics and Astronomy at the University of Padova established **TASTE** (led by Prof. Giampaolo Piotto, Prof. Luca Malavolta, Prof. Valerio Nascimbeni, and collaborators). TASTE utilizes the Copernico 1.82m telescope at Cima Ekar (Asiago, Italy) and the Schmidt 67/92 telescope to gather high-precision time-series photometry of known transiting planetary systems, measuring transit timing centers with accuracies down to tens of seconds.

---

## High-Precision Ground-Based Differential Photometry

Achieving sub-millimagnitude photometric precision from ground-based optical telescopes requires overcoming severe atmospheric perturbations:
1. **Atmospheric Extinction and Airmass Gradient**: Flux decreases as zenith distance increases according to Bouguer's Law:

   $$m_{\text{obs}}(t) = m_0 + k_\lambda X(t)$$

   where $X(t) \approx \sec z(t)$ is the airmass and $k_\lambda$ is the atmospheric extinction coefficient.
2. **Seeing Variations and Scintillation**: Turbulent eddies continuously distort the telescope Point Spread Function (PSF), shifting stellar profiles and causing focal plane wander.

### Ensemble Weighted Differential Photometry

To remove common-mode atmospheric transmission fluctuations and thin cirrus clouds, TASTE computes the target star flux $F_{\text{target}}(t)$ relative to an optimal weighted ensemble of $K$ non-variable comparison stars recorded simultaneously on the same CCD field of view:

$$f_{\text{norm}}(t) = \frac{F_{\text{target}}(t)}{\sum_{j=1}^K w_j F_{\text{comp}, j}(t)}$$

The optimal weights $w_j$ are derived to minimize the out-of-transit scatter (root-mean-square, RMS) of the resulting relative light curve:

$$w_j \propto \frac{1}{\sigma_j^2}$$

subject to the normalization constraint $\sum_{j=1}^K w_j = 1$.

### Defocusing Technique

To reach ultra-high signal-to-noise ratios without saturating the CCD detector wells, TASTE frequently employs the **telescope defocusing technique**:
- By purposefully shifting the focal plane away from sharp focus, the stellar PSF spreads into an extended donut/doughnut shape across hundreds of pixels.
- This allows much longer exposure times per frame without exceeding the CCD linear full well limit ($N_{e^-} \lesssim 100,000\ e^-$), dramatically mitigating atmospheric scintillation noise:

  $$\sigma_{\text{scint}} \propto D^{-2/3} X^{7/4} t_{\text{exp}}^{-1/2} e^{-h/h_0}$$

- Spreading the flux over many pixels also averages out local pixel flat-field errors and inter-pixel sensitivity variations.

---

## Dynamical Mass Inversion via TTVs

Near a first-order mean-motion resonance where the period ratio of the transiting planet $P$ and perturbing planet $P'$ satisfies $P' / P \approx (j + 1) / j$, the perturbation amplitude is resonantly magnified.

The peak-to-peak TTV amplitude scales directly with the mass of the unseen perturbing body $M_{\text{pert}}$:

$$V \approx P \left( \frac{M_{\text{pert}}}{M_\star} \right) f(e, e', \varpi, \varpi') \frac{1}{|j P' - (j+1)P|}$$

By measuring TTV signals over multiple orbital cycles, astronomers can:
1. **Detect Non-Transiting Planets**: Reveal the presence of non-transiting terrestrial planets or ice giants that do not cross the stellar disk from Earth's vantage point.
2. **Break Mass-Radius Degeneracies**: In multi-transiting systems, TTV modeling yields dynamical planet masses directly without requiring ultra-precise radial velocity measurements on faint stars.

---

## Connections & Zettel Links

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]], [[Exoplanetary_Astrophysics_MOC]]
- **Prof source**: introduction_lecture_28_09_2026.pdf and lecture_laboratory_07_10_2025.pdf
- **Lecture Context**: 2026-09-29 - Astrophysics Laboratory 2
- **Master Syllabus Reference**: [[02_Literature/Lectures/Astrophysics_Laboratory_2/Malavolta 07 - Differential Photometry and Atmospheric Detrending]]
- **Related Zettels**:
  - Aperture Photometry and Optimal Aperture Selection
  - Differential Photometry and Comparison Star Selection
  - [[03_Zettel/Theory/Mandel-Agol analytical transit light curve model]]
  - [[03_Zettel/Theory/Janesick photon transfer method for gain and readout noise]]
