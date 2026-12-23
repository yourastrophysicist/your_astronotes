---
title: "Alpha Centauri Bb, a half metre per second planet that turned out to be a ghost of the time sampling"
type: zettel
created: 2026-11-24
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

# Alpha Centauri Bb, a half metre per second planet that turned out to be a ghost of the time sampling

> *An Earth-mass planet around our nearest Sun-like neighbour, with a false alarm probability of 0.02%, vanished when the same data were re-analysed with a different activity correction and a careful look at the observing times.*

---

## The claim (Dumusque et al. 2012, Nature)
- Star. Alpha Cen B, a K dwarf, one of the two main components of the Alpha Centauri system (Proxima is the third).
- After removing the stellar activity, a residual radial velocity signal was fitted with a Keplerian orbit, $P = 3.236$ d, $M\sin i = 1.13\,M_\oplus$, semi-amplitude $K \approx 0.5$ m/s.
- False alarm probability quoted as 0.02%.

## The refutation (Rajpaul, Aigrain and Roberts 2016, MNRAS 456, L6)
- The data were reduced again, the radial velocities recomputed and the activity removed again.
- The 3.24 d peak comes from the **window function**, the pattern of observing times. Removing the activity signals suppressed other peaks of the window function by coincidence and left a spurious but apparently significant "ghost" that was there from the start.
- Synthetic data with the same time sampling and no real periodicity near 3.24 d, fitted with the original model, gave the same 3$\sigma$ "detection" of a half-metre-per-second signal.

## Why it matters
- At about 0.5 m/s the result depends on the activity model, and even after the correction a signal can be false. It is the cleanest example of the problem of reaching Earth-mass planets with radial velocities (24 Nov 2026 lecture).
- A small false alarm probability is only as good as the noise model and the sampling behind it. Check every candidate against the window function and against several independent activity corrections, as in the blind challenges.

## In class, 24 Nov 2026 (24 Nov lecture)
- This year's deck (lecture_EP_24_11_2026.pdf p. 4 and p. 5) gives $P = 3.24$ d, $K = 0.5$ m/s, $M\sin i = 1.13\,M_\oplus$, FAP 0.02%, and adds that the **NASA Exoplanet Archive now labels it a false positive**, a warning for any RV signal below 0.5 m/s that survives activity correction.
- Presented as the summary of the stellar jitter lecture of the day before. Piotto quoted $M\sin i = 1.13\,M_\oplus$, $K$ of about 50 cm/s and a false positive probability of 0.02%, then the 2016 re-analysis that turned it into a false positive. Research on Alpha Centauri continues.

---

## Wikipedia definitions

- **Alpha Centauri**. The closest star system to the Sun, a triple system of Alpha Cen A, Alpha Cen B and Proxima Centauri. ([Wikipedia](https://en.wikipedia.org/wiki/Alpha_Centauri))
- **Spectral window**. The power spectrum of the sampling times of a time series, whose peaks can appear as false periodicities. ([Wikipedia](https://en.wikipedia.org/wiki/Spectral_leakage))

> Definitions paraphrased from Wikipedia (CC BY-SA).

## Vault Connections

- **Parent MOC**. [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**. 2026-11-24 Exoplanetary Astrophysics (section 1)
- **Prof source**. lecture_EP_25_11_2025.pdf, pp. 23 to 24 (2025/2026 deck, this year's pending)
- [[Stellar activity signals and radial velocity jitter mitigation]]
- [[Blind stellar activity challenges, injected planets in real solar spectra and the comparison of mitigation methods]]
- [[HD 166435, an activity signal that mimics a planet, and the checks with Ca II, photometry, colour and bisectors]]
- [[Proxima Centauri b and d and the HARPS-N solar telescope benchmark]]
- **Note**. The transcript has "the Muck et al." for Dumusque et al. The period, the window-function explanation and the authors of the 2016 paper come from the slide, not the audio.
