---
title: "SPHERE at the VLT, extreme adaptive optics and the young giants and disks it imaged"
type: zettel
created: 2026-11-11
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - direct-imaging
---

# SPHERE at the VLT, extreme adaptive optics and the young giants and disks it imaged
> *SPHERE is the planet imager of the VLT. Extreme adaptive optics, coronagraphs and differential imaging let it see young, self-luminous giants and the disks they form in.*

---

> Not in the recording (the first hour of 9 Nov was not recorded), so this comes only from the slides of lecture_EP_09_11_2026.pdf.

## The instrument
- Spectro-Polarimetric High-contrast Exoplanet REsearch, at the Nasmyth focus of **UT3** (8.2 m) of the VLT, Paranal. First light 2014, community use since 2015 (p. 4).
- How it isolates a faint planet: **SAXO** extreme adaptive optics removes the atmospheric blur, **coronagraphs** suppress the starlight, **differential imaging** removes the leftover speckles. See [[Coronagraphy and angular differential imaging]].
- Coverage 0.5 to 2.32 $\mu$m, diffraction-limited resolution 0.02" to 0.08" depending on wavelength, spectral resolution 30 to 350 (p. 5).

| Channel | Wavelength | What it does |
| :-- | :-- | :-- |
| IRDIS | 0.95 to 2.32 $\mu$m | dual-band imaging, polarimetry, long-slit spectra ($R \approx 50$ / 350) |
| IFS | 0.95 to 1.35 / 1.65 $\mu$m | integral field, 38 monochromatic images, $R \approx 50$ / 30, 1.73" field |
| ZIMPOL | 0.50 to 0.90 $\mu$m | visible imaging and polarimetry, < 30 mas, 3.5" field |

- Dichroics let IFS and IRDIS observe in parallel (IFS $Y$-$J$ with IRDIS $H$, or IFS $Y$-$H$ with IRDIS $K$). ZIMPOL works alone.
- **SAXO+** is a second adaptive optics stage with infrared wavefront sensing, for closer separations and fainter, redder stars, planned first light spring 2028.
- Best for **young, self-luminous giant planets and circumstellar disks**. Spectra constrain the atmospheres, polarimetry mostly maps light scattered by dust.

## What it found (p. 6)
- **2017, HIP 65426 b**, the first SPHERE planet (Chauvin et al. 2017, p. 7). A super-Jupiter of about 9 $M_J$ and 1.5 $R_J$ at about 92 au projected separation from an A2V star of 1.96 $M_\odot$ and 14 Myr. Its near-infrared spectrum shows a dusty atmosphere (fit BT-SETTL, $T_{\rm eff} \approx 1650$ K). The slide table gives a distance of 11.1 pc. Chauvin et al. give 111.4 pc, so that is a decimal slip (my check).
- **HR 8799 with SPHERE** (p. 8). IFS ($Y$-$H$) sees the inner d and e, IRDIS ($K1$-$K2$) the outer three. The table: e 7.4 $M_J$ at 16.25 au (about 45 yr), d 9.1 $M_J$ at 26.67 au (about 100 yr), c 7.8 $M_J$ at 41.39 au (about 190 yr), b 5.7 $M_J$ at 71.6 au (about 460 yr), dust disk 6 to 1000 au. See [[HR 8799, four directly imaged giants and orbits solved from multi-epoch images]].
- **HR 4796 A** (p. 9). A binary in Centaurus at 72 pc, 7.7" apart (about 560 au projected). HR 4796 A has a debris disk seen as an inclined, bright ring in scattered light.
- **2018, PDS 70 b**, a planet inside its natal disk (p. 10). Star K7, 5.4 Myr, 113 pc. Planet b (Keppler et al. 2018): 5 to 9 $M_J$, 22 au, $P = 123.6$ yr. Planet c (Mesa et al. 2019 on the slide): 4.4 $M_J$, 30.2 au, $P = 191.6$ yr, with a circumplanetary disk where moons could form. The discovery of c is usually credited to Haffert et al. 2019 with MUSE H$\alpha$ (my check). The key link between planet formation and disk evolution.
- **TYC 8998-760-1** (p. 11, Bohn et al. 2020). A 17 Myr solar analogue (1.00 $M_\odot$, 0.95 $R_\odot$) in Musca, 310 light years away, with two imaged planets: b, $14 \pm 3\,M_J$ at 162 au, and c, $6 \pm 1\,M_J$ at 320 au.
- **2024, disk surveys** of 86 stars (GTO and DESTINYS): rings, spirals, cavities and shadows. **2025 to 2026, SHINE** analysis of 400 stars on the demographics of wide giants. See [[Wide-orbit giant planet frequency from direct imaging falls with stellar age and cluster richness]].

## Planets in disks (p. 13)
- Gaps and other features in disks are seen in several cases, and are probably linked to planets, but direct detections of the planets are still few.
- Explanations: moderately low planet masses, extinction, fainter or colder planets.
- A multi-wavelength approach helps (SHARK-VIS, SHARK-NIR and LMIRCam at the LBT, Andrews et al. 2018 for the disk gallery). See [[SHARK at the LBT, visible and near-infrared high-contrast imaging from Padova]].

## Figures from the slides

![exo 2026-11-09 p03 sphere overview](../../assets/images/exo_2026-11-09_p03_sphere_overview.png)
*SPHERE on UT3, the instrument and examples of its images* (p. 3 of lecture_EP_09_11_2026.pdf)

![exo 2026-11-09 p05 sphere instrument](../../assets/images/exo_2026-11-09_p05_sphere_instrument.png)
*The complete instrument, common adaptive optics feeding IRDIS, IFS and ZIMPOL* (p. 5 of lecture_EP_09_11_2026.pdf)

![exo 2026-11-09 p06 sphere results](../../assets/images/exo_2026-11-09_p06_sphere_results.png)
*Main SPHERE results, 2017 to 2026* (p. 6 of lecture_EP_09_11_2026.pdf)

![exo 2026-11-09 p07 hip65426b](../../assets/images/exo_2026-11-09_p07_hip65426b.png)
*HIP 65426 b, the first SPHERE planet, image and spectrum (Chauvin et al. 2017)* (p. 7 of lecture_EP_09_11_2026.pdf)

![exo 2026-11-09 p08 hr8799 sphere](../../assets/images/exo_2026-11-09_p08_hr8799_sphere.png)
*HR 8799 with SPHERE IFS and IRDIS, and its orbital table* (p. 8 of lecture_EP_09_11_2026.pdf)

![exo 2026-11-09 p10 pds70](../../assets/images/exo_2026-11-09_p10_pds70.png)
*PDS 70 b and c inside the disk cavity* (p. 10 of lecture_EP_09_11_2026.pdf)

![exo 2026-11-09 p11 tyc8998](../../assets/images/exo_2026-11-09_p11_tyc8998.png)
*TYC 8998-760-1, two imaged planets around a young Sun (Bohn et al. 2020)* (p. 11 of lecture_EP_09_11_2026.pdf)

![exo 2026-11-09 p13 disk planets](../../assets/images/exo_2026-11-09_p13_disk_planets.png)
*Planets in circumstellar disks, gaps and features* (p. 13 of lecture_EP_09_11_2026.pdf)

---

## Wikipedia definitions

- **SPHERE**. An adaptive optics, coronagraphic and polarimetric instrument on the VLT, built to find and characterise young giant exoplanets and disks by direct imaging. ([Wikipedia](https://en.wikipedia.org/wiki/Spectro-Polarimetric_High-Contrast_Exoplanet_Research))
- **PDS 70**. A young T Tauri star in Centaurus with a transition disk and two accreting giant planets inside its gap, the first protoplanets imaged directly. ([Wikipedia](https://en.wikipedia.org/wiki/PDS_70))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-09 Exoplanetary Astrophysics, Prof. Piotto (first hour, from the slides only)
- [[Coronagraphy and angular differential imaging]]
- [[HR 8799, four directly imaged giants and orbits solved from multi-epoch images]]
- [[Direct imaging limits, angular resolution, contrast and the old and young planet regimes]]
- [[Direct imaging instruments now and in the ELT era, from SCExAO and JWST to PCS]]
