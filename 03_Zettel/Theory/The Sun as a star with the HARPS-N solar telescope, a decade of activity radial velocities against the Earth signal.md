---
title: "The Sun as a star with the HARPS-N solar telescope, a decade of activity radial velocities against the Earth signal"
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
  - HARPS-N
  - Sun
---

# The Sun as a star with the HARPS-N solar telescope, a decade of activity radial velocities against the Earth signal

> *Feeding sunlight into a planet-hunting spectrograph shows that even a quiet G2 star varies by metres per second, about fifty times the 9 cm/s reflex of the Earth.*

---

## The experiment
- Since **2015** a small solar telescope at the TNG sends integrated sunlight through a fibre into **HARPS-N**, the same spectrograph and pipeline used at night for planet searches. The Sun is observed as an unresolved star, as an observer on another star would see it.
- One spectrum about every **5 minutes** while the Sun is up. The data stopped temporarily in 2025 and are expected to restart (2026-11-23 lecture).
- This year's deck (lecture_EP_23_11_2026.pdf p. 10 to p. 12) shows one year of solar RVs against the 9 cm/s Earth and the RV, FWHM and other indicators from the end of cycle 24 through solar minimum to the start of cycle 25 (Klein et al. 2024, also Dumusque et al. 2021, Collier Cameron et al. 2019). The Solar Orbiter visible, magnetogram and tachogram images (pp. 6 to 8) show granulation, spots, faculae, the chromospheric network, supergranulation and giant cells.
- The aim is not to find the Solar System planets but to measure what activity does to the very spectra used for exoplanets, with the "planet" signal known exactly.

## What it shows
- Over one year the radial velocities span about $-1$ to $4$ m/s (lecture plot), while the Earth's reflex motion is

  $$K_\oplus = \left(\frac{2\pi G}{P_\oplus}\right)^{1/3}\frac{M_\oplus}{M_\odot^{2/3}} \approx 0.09\ \text{m/s}.$$

- Last year's slide (p. 4 of lecture_EP_25_11_2025.pdf) has several m/s even at solar minimum, a daily m/s variability from supergranulation, and granulation and oscillations not fully averaged out.
- The signal is **correlated noise**, not white noise. It has periodicities from rotation (about 27 d), the evolution of active regions, and the cycle. Averaging $N$ spectra lowers the white part as $N^{-1/2}$ but leaves the correlated part.
- Over many years the mean velocity moves with the cycle, from the end of **cycle 24** through minimum to the rise of **cycle 25**.

## Why it matters
- It is the benchmark for PLATO follow-up. An Earth twin around a G2 star needs the 9 cm/s signal recovered under metre-per-second activity.
- A larger telescope (ELT, 39 m) reduces photon noise only, the stellar part remains.
- The same data were used for blind injection tests, see [[Blind stellar activity challenges, injected planets in real solar spectra and the comparison of mitigation methods]].

---

## Wikipedia definitions

- **HARPS-N**. The high-precision radial velocity spectrograph on the Telescopio Nazionale Galileo at La Palma. ([Wikipedia](https://en.wikipedia.org/wiki/HARPS-N))
- **Solar cycle**. The roughly 11 year change in solar activity seen in the sunspot number. ([Wikipedia](https://en.wikipedia.org/wiki/Solar_cycle))

> Definitions paraphrased from Wikipedia (CC BY-SA).

## Vault Connections

- **Parent MOC**. [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**. 2026-11-23 Exoplanetary Astrophysics (section 4)
- **Prof source**. lecture_EP_25_11_2025.pdf, p. 4 (2025/2026 deck, this year's pending)
- [[Proxima Centauri b and d and the HARPS-N solar telescope benchmark]]
- [[Stellar activity signals and radial velocity jitter mitigation]]
- [[Solar granulation, faculae and supergranulation as noise sources]]
- [[Starspots, the solar activity cycle, and false positives in planet searches]]
- [[Precision radial velocity spectrographs HARPS-N ESPRESSO and the 10 cm per second goal]]
- **Verify**. The one-year range of $-1$ to $4$ m/s is read from the lecture audio, and the reason for the 2025 stop was garbled ("head scuttle").
