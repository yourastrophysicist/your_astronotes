---
title: "Instrumental profile stability in radial velocity spectrographs"
type: zettel
created: 2026-11-17
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - radial-velocity
  - instrumentation
---

# Instrumental profile stability in radial velocity spectrographs

> *Finding a line centre to one part in thirty thousand of a pixel requires an instrumental profile that stays constant in time, because any drift in its shape mimics a Doppler shift across all lines.*

---

## Physical origin of the problem
- An intrinsically narrow stellar absorption feature (approximated conceptually as a Dirac delta function before broadening) is already broadened at the star by rotation, thermal motion and turbulence.
- Before reaching the detector, the light traverses telescope mirrors, lenses, optical fibres, and dispersing elements. Each optical and mechanical stage convolves the spectrum with the spectrograph's instrumental profile (IP, line spread function).
- What is recorded on the focal plane is therefore the stellar line profile convolved with the instrumental profile, not a pure narrow line.

## Why shape stability matters as much as position stability
- Measuring a Doppler shift via the relation $\Delta\lambda/\lambda = v/c$ requires determining the exact centre of thousands or tens of thousands of lines.
- In a real spectrograph, the IP is typically modelled as a Gaussian with a width of $2$ detector pixels (p. 25), or a more general asymmetric analytical or numerical function $P(\lambda)$. Fitting a known $P(\lambda)$ recovers the line centroid accurately even when the line is broad or asymmetric.
- If temperature or pressure variations alter the instrumental profile from $P_1(\lambda)$ to $P_2(\lambda)$ between exposures, fitting the assumed shape $P_1$ to data shaped by $P_2$ introduces a systematic centroid offset that appears directly as a spurious velocity shift (p. 26).
- Because the $10\text{ cm s}^{-1}$ target of an Earth analogue corresponds to roughly $1/30\,000$ of a pixel at $R = 50\,000$, even tiny uncalibrated profile asymmetries compound with other noise sources and destroy the measurement.

## Design consequences
- Stabilizing the spectrograph in a vacuum chamber under tight thermal control, mechanically isolated on a separate basement floor and fed solely by an optical fibre from the telescope, serves three distinct purposes at once.
  1. Keeping the wavelength-to-pixel mapping fixed on the CCD.
  2. Keeping the calibration source stable.
  3. Keeping the instrumental line profile constant across exposures and over years.
- Simultaneous reference calibration displaced onto another part of the CCD (such as a ThAr fibre) does not traverse the exact same optical path and pixel area as the stellar beam, so it cannot completely model the stellar instrumental profile.

---

## Wikipedia definitions
- **Point spread function**. The response of an imaging or optical system to a point source, whose one-dimensional analogue along dispersion in spectroscopy is the line spread function. ([Wikipedia](https://en.wikipedia.org/wiki/Point_spread_function))
- **Doppler spectroscopy**. An indirect method for finding exoplanets from radial velocity shifts in the host star's spectrum. ([Wikipedia](https://en.wikipedia.org/wiki/Doppler_spectroscopy))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Figures

![exo 2025-11-24 p25 ip real spectrograph](../../assets/images/exo_2025-11-24_p25_ip_real_spectrograph.png)
*A monochromatic line broadened by a real spectrograph into an instrumental profile, typically modelled as a Gaussian two pixels wide* (p. 25 of lecture_EP_24_11_2025.pdf).

![exo 2025-11-24 p26 ip changes](../../assets/images/exo_2025-11-24_p26_ip_changes.png)
*Stability of the instrumental profile: a fixed symmetric or asymmetric IP is calibrated out, whereas temporal changes in IP shape shift the centroid and mimic a velocity shift* (p. 26 of lecture_EP_24_11_2025.pdf).

---

## Vault Connections
- **Parent MOC**. [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**. 2026-11-17 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**. lecture_EP_24_11_2025.pdf, slides 24 to 26 (2025/2026 reference deck), the same slides are pp. 25 to 27 of lecture_EP_17_11_2026.pdf
- [[Photon-limited radial velocity precision, pixels, number of lines, signal to noise and resolution]]
- [[Precision radial velocity spectrographs HARPS-N ESPRESSO and the 10 cm per second goal]]
- [[High-precision spectrographs and laser frequency combs]]
