---
title: "The magnitude dichotomy between transit radius and radial velocity mass surveys"
type: zettel
created: 2026-12-15
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - survey-design
  - radial-velocity
  - transits
  - bulk-density
---

# The magnitude dichotomy between transit radius and radial velocity mass surveys

> *Photometric transit surveys discover most radii around faint stars ($V \sim 14\text{--}16$), whereas high-resolution radial velocity spectroscopy requires bright stars ($V \lesssim 11$) to measure mass, leaving only a small overlap with both radius and mass.*

---

## Why radius and mass samples sit at different magnitudes

Determining an exoplanet's bulk density $\bar{\rho}_p = 3M_p / (4\pi R_p^3)$ and separating rocky worlds from mini-gas planets requires **both** a transit radius $R_p$ and a dynamical mass $M_p$ (`lecture_16_12_2025.pdf pp. 34 to 37`, `53`). However, plotting known planets against host-star optical $V$ magnitude reveals a bimodal split (`p. 35`, refreshed in Dec 2026 in class):

- **Transit radius histogram (purple)**. Peaks sharply at faint magnitudes ($V \sim 14\text{--}16$) because `Kepler` stared at $\sim 145{,}000\text{--}200{,}000$ mostly distant, faint stars in a $100\text{ deg}^2$ field to maximize transit yield (`p. 30`).
- **Radial velocity mass / $M\sin i$ histogram (orange)**. Peaks at bright magnitudes ($V \sim 6\text{--}11$) because Doppler spectrographs at $R \sim 10^5$ disperse starlight across thousands of spectral elements, starving faint targets of photons (see [[Photon-limited radial velocity precision, pixels, number of lines, signal to noise and resolution]]).
- **Joint $R_p$ and $M_p$ overlap (blue) and small planets ($R_p < 2\,R_\oplus$, red)**. The intersection drops precipitously. In the **14 Dec 2026** NASA Exoplanet Archive snapshot (`lecture_EP_15_12_2026.pdf p. 38`, **6,151 of 6,477** confirmed planets with host $V$ magnitude), only **142 small planets** ($R_p < 2\,R_\oplus$ and $M_p < 5\,M_\oplus$) have both measurements (up from 58 in Oct 2020), and virtually zero Earth-sized planets sit in the habitable zone of Sun-like G dwarfs (`lecture_EP_21_12_2026.pdf p. 50`).

![exo 2026-12-15 p38 mag histogram dec2026](../../assets/images/exo_2026-12-15_p38_mag_histogram_dec2026.png)
*Refreshed 14 Dec 2026 host-star apparent $V$ magnitude distribution across 6,151 confirmed exoplanets, showing only 142 small planets ($R_p < 2\,R_\oplus$, $M_p < 5\,M_\oplus$) with both radius and mass (lecture_EP_15_12_2026.pdf, p. 38).*

## Consequences for transit mission design

1. **TTVs as the faint-star bridge (`19:15 to 24:10`, `43:41 to 45:04`)**. For compact resonant Kepler systems too faint for RVs, modelling $O-C$ [[Transit timing variations and resonant multi-planet dynamics\|Transit Timing Variations]] with N-body codes such as `TRADES` provides the only dynamical masses.
2. **Shifting from faint statistics to bright-star characterization (`p. 53`)**. Because atmospheric spectroscopy (`JWST`, `ELT`, `Ariel`) and `HARPS-N`/`ESPRESSO` RVs demand bright hosts ($V \lesssim 11$), `TESS` ($V \sim 8\text{--}11$, all-sky), `CHEOPS` (targeted follow-up), and `PLATO` (bright solar-type stars $8 \le m_V \le 11\text{--}13$ with obligatory ground-based RV follow-up) were specifically architected to close this magnitude dichotomy.

![exo 2025-12-16 p36 superearth diversity](../../assets/images/exo_2025-12-16_p36_superearth_diversity.png)
*Small-planet mass-radius plane (`H. Rauer 2014`) showing why accurate joint mass and radius measurements are required to break composition degeneracies (lecture_16_12_2025.pdf, p. 36).*

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-15 Exoplanetary Astrophysics, Lecture 22
- **Prof source**: lecture_EP_15_12_2026.pdf, pp. 36 to 40 and lecture_16_12_2025.pdf, slides 35 to 37 and 53
- [[Survey design trade-offs, aperture, field of view and target brightness]]
- [[Combining radial velocity and transits, true mass, radius and bulk density]]
- [[Exoplanet mass-radius and mass-density diagrams and planetary diversity]]
- [[Kepler mission results, K2 and the abundance of small planets]]
- [[Space transit observatories and CHEOPS-PLATO missions]]
