---
title: "Blind stellar activity challenges, injected planets in real solar spectra and the comparison of mitigation methods"
type: zettel
created: 2026-11-23
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - radial-velocity
  - stellar-activity
  - false-positives
---

# Blind stellar activity challenges, injected planets in real solar spectra and the comparison of mitigation methods

> *When many teams search the same activity-dominated data for planets they did not inject, they find fake planets, miss small ones, and disagree, which shows where the field stands on Earth-mass detection.*

---

## Injection into the Sun as a star
- Baseline, about ten years of real HARPS-N solar spectra taken every 5 minutes, see [[The Sun as a star with the HARPS-N solar telescope, a decade of activity radial velocities against the Earth signal]].
- Planetary systems of several masses and periods were injected as Keplerian Doppler shifts into the real spectra. Many groups, blind to the injections, removed the activity with their own tools and searched for planets.
- This year's deck names it, the RV data challenge of the **PLATO Stellar Variability Mitigation Working Group** (Cretignier et al. 2026, lecture_EP_23_11_2026.pdf p. 13). Three multiplanet systems injected into HARPS-N Sun-as-a-star spectra with realistic sampling, effective S/N about 450, 15 min exposures, 1000 observations.
- Outcome as given in the 2026-11-23 lecture.
  - Many groups reported **planets that were not there**.
  - Around a G2 star, recovery worked down to about **10 Earth masses**. For K stars about **5 Earth masses** at 10% precision is expected.
  - 1 Earth mass was not reached. The residual scatter is stellar, so more photons or a larger telescope do not remove it.
- For scale, the semi-amplitude at $P = 1$ yr around the Sun is $K \approx 0.09\,(M_p/M_\oplus)$ m/s, so 10 $M_\oplus$ is about 0.9 m/s at 1 yr and larger at shorter periods ($K\propto P^{-1/3}$).

## Comparison of many methods
- A second exercise compared many independent activity-removal methods (Gaussian processes, GLOM, FDPCA, SCALPELS, FIESTA, line-by-line with PCA and others, table adapted from Zhao et al. 2022 on p. 8 of lecture_EP_25_11_2025.pdf) on the same stars, using the final rms after removal as the metric. This is the **EXPRES Stellar Signals Project**, ESSP II (Zhao et al. 2022, AJ 163, 171), confirmed by lecture_EP_23_11_2026.pdf p. 17. No method yet brings the RV rms consistently below 1 m/s, and the RVs from different methods disagree.
- Results differ between stars and between methods. **No single method is best for all stars**, because each star has its own mix of activity.

## Lessons
- Have several groups reduce the same data and compare. A planet found by one tool and not by another must be understood before it is claimed.
- Instrumental noise is no longer the limit at the 10 cm/s level, stellar noise is.
- Two strategies coexist, avoidance (quiet, old, late G and K dwarfs) and mitigation (activity indicators, line shapes, photometry), see [[Stellar activity signals and radial velocity jitter mitigation]].

---

## Vault Connections

- **Parent MOC**. [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**. 2026-11-23 Exoplanetary Astrophysics (section 5)
- **Prof source**. lecture_EP_25_11_2025.pdf, pp. 6 to 8 (2025/2026 deck, this year's pending)
- [[HD 166435, an activity signal that mimics a planet, and the checks with Ca II, photometry, colour and bisectors]]
- [[Gaussian Process Regression in Light Curve Detrending]]
- **Settled 2026-11-30** by this year's deck. First challenge Cretignier et al. 2026 (PLATO SVWG), second Zhao et al. 2022 (ESSP II). The 10 and 5 Earth mass limits are on p. 13, for better than 10% on $K$ for habitable-zone signals.
