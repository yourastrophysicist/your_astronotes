---
title: "Background eclipsing binary dilution, pixel scale and the magnitude contrast equation"
type: zettel
created: 2026-12-14
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - false-positives
  - photometry
  - plato
---

# Background eclipsing binary dilution, pixel scale and the magnitude contrast equation

> *Wide-field transit pixels enclose faint background eclipsing binaries whose deep stellar eclipses are diluted by the bright target star down to planetary depths, leaving radial velocities flat.*

---

## Why wide-field pixels create blends

Because geometric transit probability scales as $R_\star/a$, surveys must monitor hundreds of thousands of stars simultaneously using wide-field cameras with large sky pixels (`lecture_09_12_2025.pdf p. 13`). Typical pixel scales are **2.32 arcsec** (CoRoT), **4 arcsec** (Kepler and K2), **21 arcsec** (TESS), and **15 arcsec** (PLATO), and photometric apertures span several pixels across.

Inside an aperture of $15\text{--}21$ arcsec, faint background (or foreground) stars frequently fall on top of the bright target. If a faint background pair is an eclipsing binary (EB) with a 50% (or $1\text{ mag}$) eclipse, its flux drop is diluted by the bright unblended target flux and appears as a shallow transit-like dip. Unlike an actual binary around the target, high-resolution RVs of the bright primary show no velocity wobble, wasting valuable spectrograph time unless blends are filtered out first.

## Magnitude contrast and dilution equation

Let the target star have flux $F_1$ and a fainter background eclipsing binary (magnitude difference $\Delta m = m_2 - m_1 > 0$) have flux $F_2 = F_1\,10^{-0.4\Delta m}$. If an eclipse in the background binary causes an apparent fractional dip $\delta$ in the combined light, in the bright-target limit ($\delta \approx \Delta F_2 / F_1$) the intrinsic magnitude drop $\delta_c$ of the binary is (`lecture_09_12_2025.pdf p. 15`, correcting the printed typo `10^-04` to `10^{-0.4}`)

$$\delta_c = -2.5\log_{10}\!\left(10^{-0.4\Delta m} - \delta\right) - \Delta m.$$

For an extreme $\delta_c = 1.00\text{ mag}$ background eclipse ($\sim 60.2\%$ flux loss), the limiting contaminant brightness for PLATO ($15''$ pixel) spans nearly ten magnitudes below the target.

| Planetary analogue mimicked | Apparent depth $\delta$ | Contrast $\Delta m$ | Contaminant $m_{\rm lim}$ ($V=8$) | Contaminant $m_{\rm lim}$ ($V=11$) | Contaminant $m_{\rm lim}$ ($V=13$) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Gas giant | $0.01$ | $4.45$ | $12.45$ | $15.45$ | $17.45$ |
| Neptunian | $0.001$ | $6.95$ | $14.95$ | $17.95$ | $19.95$ |
| Earth | $80\text{ ppm}$ | $9.69$ | $17.69$ | $20.69$ | $22.69$ |

Exact flux-conservation form without the $F_1 \gg F_2$ approximation (*computed*) gives $\delta_{\rm exact} = \Delta F_2 / (F_1 + F_2) = (1 - 10^{-0.4\delta_c}) / (1 + 10^{0.4\Delta m})$.

## How surveys mitigate BEBs

1. **Catalogue contaminant flagging**. The PLATO Input Catalogue (PIC) embeds known nearby stars from Gaia DR3 inside each target aperture (`p. 14`).
2. **High-resolution imaging**. Adaptive optics or speckle imaging resolves faint companions within arcseconds before RV scheduling.
3. **Centroid shifts and on-transit imaging**. Measuring the photocentre shift during transit versus out of transit, or taking high-resolution on-transit and off-transit images when a nearby star is resolved, identifies which star is actually eclipsing.

---

## Figures

![exo 2025-12-09 p14 beb](../../assets/images/exo_2025-12-09_p14_beb.png)
*Blended background eclipsing binary schematic (50% eclipse diluted to 17%) and Gaia DR3 contaminant tracking in the PLATO Input Catalogue* (lecture_09_12_2025.pdf, p. 14).

![exo 2025-12-09 p15 beb dilution table](../../assets/images/exo_2025-12-09_p15_beb_dilution_table.png)
*Magnitude-contrast dilution formula and PLATO limiting contaminant magnitudes for $\delta_c = 1\text{ mag}$ eclipses* (lecture_09_12_2025.pdf, p. 15).

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-14 Exoplanetary Astrophysics, Lecture 21
- **Prof source**: lecture_09_12_2025.pdf, pp. 13 to 15
- [[Transit false positive vetting and blending validation]]
- [[Survey design trade-offs, aperture, field of view and target brightness]]
- [[PLATO mission strategy, input catalogue and ground-based follow-up]]
