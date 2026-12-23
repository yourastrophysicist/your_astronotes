---
title: "TESS observing strategy, 27-day sectors, ecliptic-pole continuous viewing zones and the bright-star design"
type: zettel
created: 2026-12-21
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - TESS
  - missions
  - survey-design
---

# TESS observing strategy, 27-day sectors, ecliptic-pole continuous viewing zones and the bright-star design

> *TESS trades time per field for sky coverage. Four small cameras watch a 24° by 96° strip for about 27 days, so almost the whole sky is covered in two years, but only stars near the ecliptic poles are watched long enough for long periods.*

---

## Design choice
- Built on the lesson of Kepler. Kepler's 90 cm mirror reached very faint stars in a 100 deg$^2$ field, too faint for RV masses. TESS uses small cameras on bright nearby stars, about the same number of stars, so that RV follow-up and atmospheric spectroscopy are possible.
- Launched April 2018 for two years, extended several times, now to 2028. All data are public.

## Sectors
- Four cameras, 4 CCDs each, $24^\circ \times 96^\circ$ per sector, about 21 arcsec per pixel.
- One sector is observed for about **27 days**, then the spacecraft rotates to keep the solar panels on the Sun. 13 sectors cover one ecliptic hemisphere in a year (13 times 27.4 d is about 356 d), the other hemisphere the next year.
- The sectors overlap toward the ecliptic poles. Coverage is 27 d for most of the sky, 54 d and more where sectors overlap, and nearly the full year in the cap around each pole (the continuous viewing zone, also the JWST one).
- Cadence in the primary mission. 2 min for about 200,000 pre-selected stars, 30 min full-frame images. The orbit is a 13.7 d orbit in 2:1 resonance with the Moon, with data sent down at perigee, so the observation is nearly uninterrupted.

## Consequence for periods
A period needs at least two transits in the window, so in one sector

$$P \lesssim \frac{27\ \text{d}}{2} \approx 13.5\ \text{d}.$$

Longer periods come only from single transits, from revisits a year or more later, or from the polar caps. This is why PLATO, staring for years, dominates the yield beyond about 10 days, see [[PLATO expected yield against Kepler and TESS, noise per hour, long periods and the eta Earth constraint]]. Single transits also leave a poor ephemeris, see [[CHEOPS as a follow-up mission, ephemeris upkeep, TTV discoveries and targets for JWST and Ariel]].

## Census and Padova pipeline (updated 20 Dec 2026, `lecture_EP_21_12_2026.pdf pp. 18 to 21`)
- **December 20, 2026 TESS tally (`p. 18`)**: **8,183** TESS Objects of Interest (TOIs), **4,796** candidates awaiting classification, and **1,031** confirmed TESS discoveries (up from 7,821 TOIs / 712 confirmed in Dec 2025).
- **Benchmark target (`p. 19`)**: **$\pi$ Mensae c** (Huang et al. 2018, ApJL 868, L39): $P = 6.2679\text{ d}$, $a = 0.06839\text{ AU}$, $T_{\rm dur} = 2.953 \pm 0.047\text{ h}$, $R_p = 2.042 \pm 0.050\,R_\oplus$, $M_p = 4.82 \pm 0.85\,M_\oplus$, $\rho_p = 2.97 \pm 0.56\text{ g cm}^{-3}$.
- **Padova PSF extraction (`p. 20`)**: D. Nardiello's `img2lc` pipeline combines FFIs, empirical PSF arrays, and a Gaia input catalogue to subtract neighbor stars before aperture/PSF photometry, enabling crowded-field and cluster searches ($>1500$ clusters, Cantat-Gaudin+2018; Bossini+2019).

![exo 2026-12-21 p18 tess dec2026](../../assets/images/exo_2026-12-21_p18_tess_dec2026.png)
*TESS discovery counts as of 20 December 2026 (lecture_EP_21_12_2026.pdf, p. 18).*

![exo 2026-12-21 p19 pi mensae c](../../assets/images/exo_2026-12-21_p19_pi_mensae_c.png)
*TESS discovery light curve and bulk parameters of $\pi$ Mensae c (Huang et al. 2018; lecture_EP_21_12_2026.pdf, p. 19).*

![exo 2026-12-21 p20 img2lc nardiello](../../assets/images/exo_2026-12-21_p20_img2lc_nardiello.png)
*Padova `img2lc` neighbor-subtraction pipeline for TESS FFIs (D. Nardiello; lecture_EP_21_12_2026.pdf, p. 20).*

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-21 Exoplanetary Astrophysics, Lecture 23 (`16:39 to 25:33`)
- **Prof source**: lecture_EP_21_12_2026.pdf, pp. 13 to 21 and lecture_16_12_2025.pdf, pp. 56 to 61
- [[Survey design trade-offs, aperture, field of view and target brightness]]
- [[The magnitude dichotomy between transit radius and radial velocity mass surveys]]
- [[Kepler mission results, K2 and the abundance of small planets]]
- [[Space transit observatories and CHEOPS-PLATO missions]]
- [[TESS Target Pixel Files and Custom Aperture Masks]]
- **Verify**: the recording calls the cameras "20-centimeter-sized", the usual aperture is about 10.5 cm. The lecture says 365 days of continuous coverage at the poles, the slide says 351 days.
