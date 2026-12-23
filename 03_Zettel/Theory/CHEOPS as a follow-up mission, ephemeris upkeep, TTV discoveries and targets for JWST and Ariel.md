---
title: "CHEOPS as a follow-up mission, ephemeris upkeep, TTV discoveries and targets for JWST and Ariel"
type: zettel
created: 2026-12-21
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - CHEOPS
  - missions
  - ttv
  - follow-up
---

# CHEOPS as a follow-up mission, ephemeris upkeep, TTV discoveries and targets for JWST and Ariel

> *CHEOPS was built to re-observe known planets one star at a time. That gives better radii, keeps transit times predictable for the big atmosphere telescopes, and through timing variations it also finds new planets.*

---

## What it is
- First ESA small (S-class) mission, launched December 2019 on a Soyuz from Kourou (extended to **Sept. 2029**, indicative to **2032**, `lecture_EP_21_12_2026.pdf p. 13`). A 33 cm telescope (60 kg, spacecraft 1.3 m / 250 kg) designed optically in Padova, strongly defocused, see [[PSF set by the instrument, the spherical aberration of HST and the defocused triangular PSF of CHEOPS]].
- It observes one star at a time. Targets come from TESS candidates, ground transit surveys such as NGTS, and RV planets whose transit is not yet known.

## Three jobs
1. **Better radii.** The larger aperture gives a higher signal to noise than TESS, so a better $R_p/R_\star$ and, with an RV mass, a better density of Neptunes and super-Earths.
2. **Ephemeris upkeep.** The predicted transit time drifts as

   $$\sigma_{T_n} = \sqrt{\sigma_{T_0}^2 + n^2\sigma_P^2}.$$

   A planet found by TESS in 2018 and wanted around 2030 by the ELT or in the early 2030s by Ariel may be lost after more than a decade, and expensive time would be spent on a star with no planet in front of it. CHEOPS re-measures $T_0$ and $P$ so the transit is where it is expected. This is a timing error, not a TTV. See [[Mid-transit time precision and ephemeris drift, why follow-up can miss a transit]].
3. **Target selection.** It sorts the best targets for JWST, Ariel and the ELT, see [[Atmosphere facilities JWST, LBT, ELT and Ariel and the target chain from TESS and PLATO]].

## How a follow-up mission discovers planets
Each repeated transit gives one mid-transit time. Many transits of the same planet give an $O-C$ diagram, and deviations reveal and weigh other planets in the system, transiting or not, see [[Transit timing variations and resonant multi-planet dynamics]]. Piotto recalls that the Padova proposal to use CHEOPS for TTVs was turned down by Didier Queloz, that the ESA director who approved the mission named TTVs as his reason, and that by **December 2026** CHEOPS has **99 refereed published papers** and **9 submitted under review** (`lecture_EP_21_12_2026.pdf p. 48`), most on TTVs.

## Benchmark: $\nu^2$ Lupi d (`p. 47`, Ehrenreich et al. 2023)
Discovered in RV; CHEOPS recorded a partial transit in 2020 and then the entire $9.06\text{ h}$ transit of a $P = 107.136\text{ d}$ sub-Neptune ($a = 0.4243 \pm 0.0092\text{ AU}$, $R_p = 2.507 \pm 0.042\,R_\oplus$, $M_p = 8.66\,M_\oplus$, $\rho_p = 3.03\text{ g cm}^{-3}$).

![exo 2026-12-21 p47 nu2 lupi d](../../assets/images/exo_2026-12-21_p47_nu2_lupi_d.png)
*CHEOPS long-period transit follow-up of $\nu^2$ Lupi d (Ehrenreich et al. 2023; lecture_EP_21_12_2026.pdf, p. 47).*

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-21 Exoplanetary Astrophysics, Lecture 23 (`28:30 to 36:30`), and the TTV story in 2026-12-15
- **Prof source**: lecture_EP_21_12_2026.pdf, pp. 22 to 48 and lecture_22_12_2025.pdf, pp. 7 to 11 and 30 to 31
- [[CHEOPS low Earth orbit, South Atlantic Anomaly gaps and interrupted transit light curves]]
- [[Space transit observatories and CHEOPS-PLATO missions]]
- [[Survey design trade-offs, aperture, field of view and target brightness]]
- **Verify**: the recording gives the aperture as 30 and 35 cm, the slide 33 cm. The name of the ESA director and of a second person next to Queloz are garbled. The 2032 date for Ariel is as spoken.
