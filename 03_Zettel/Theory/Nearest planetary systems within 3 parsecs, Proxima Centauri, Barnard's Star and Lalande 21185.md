---
title: "Nearest planetary systems within 3 parsecs, Proxima Centauri, Barnard's Star and Lalande 21185"
type: zettel
created: 2026-12-13
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Gaia_DR4_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - nearby-stars
  - gaia-dr4
  - interstellar
---

# Nearest planetary systems within 3 parsecs, Proxima Centauri, Barnard's Star and Lalande 21185

> *All three closest stellar systems within 3 parsecs (< 10 light-years) host confirmed exoplanets—eight planets in total, all orbiting M dwarfs—proving that exoplanets outnumber stars and anchoring the target list for nearby astrometry and future interstellar probes.*

---

## The three closest planetary systems ($d < 3$ pc)

- Across the three nearest stellar systems to the Sun (slides 19–31 of `lecture_EP_07_12_2026.pdf`), **every system hosts confirmed planets** (8 total, all around red dwarfs, reflecting M-dwarf stellar abundance).

| System | Distance | Host star(s) | Confirmed planets | Key orbital / physical parameters | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Alpha Centauri** | $4.24\text{--}4.37$ ly ($\sim 1.3$ pc) | $\alpha$ Cen A (G2, $5776$ K, $1.1\,M_\odot$), $\alpha$ Cen B (K1, $5244$ K, $0.94\,M_\odot$), **Proxima** (M, $2900$ K, $0.12\,M_\odot$) | **2** (**Proxima b, d**) | **b**: $1.055\,M_\oplus$, $11.2$ d, $0.04848$ AU (HZ)<br>**d**: $0.26\,M_\oplus$, $5.1$ d, $0.02881$ AU | $\alpha$ Cen A & B have 0 confirmed planets; **Proxima c** remains unconfirmed in DR4 (`RvConstrained` $M_c \sim 6\,M_\oplus$, `RvCombined` $M_c \sim 10\,M_\oplus$) |
| **Barnard's Star** | $5.96$ ly ($1.83$ pc) | M dwarf ($3195$ K, $0.16\,M_\odot$, $0.18\,R_\odot$) | **4** (**d, b, c, e**) | **d** (2025): $2.3$ d, $0.0188$ AU, $0.263\,M_\oplus$<br>**b** (2024): $3.2$ d, $0.0229$ AU, $0.299\,M_\oplus$<br>**c** (2025): $4.1$ d, $0.0274$ AU, $0.335\,M_\oplus$<br>**e** (2025): $6.7$ d, $0.0381$ AU, $0.193\,M_\oplus$ | Highest proper motion in the sky ($\sim 10.4''\text{ yr}^{-1}$); all 4 sub-Earth terrestrial planets lie inside the HZ |
| **Lalande 21185 (GJ 411)** | $8.31$ ly ($2.55$ pc) | M dwarf ($3601$ K, $0.44\,M_\odot$ [or $0.3899\,M_\odot$ on p. 31], $0.36\,R_\odot$) | **2** (**GJ 411 b, HD 95735 c**) | **GJ 411 b** (2019, Super-Earth): $12.9$ d, $0.07879$ AU, $e = 0.063$, $2.69\,M_\oplus$<br>**HD 95735 c** (2021, Neptune-like): $8.1$ yr, $2.94$ AU, $e = 0.132$, $13.6\,M_\oplus$ | Third-closest stellar system with planets (after $\alpha$ Cen and Barnard's Star) |

- **Slide graphic check (pp. 22 & 27)**: The NASA Eyes on Exoplanets star-comparison cards print $L/L_\odot$ (`0.0015` for Proxima Centauri, `0.0036` for Barnard's Star) under "Earth equivalent orbital radius", whereas the equilibrium-flux distance scales as $\sqrt{L/L_\odot}$ ($\approx 0.039$ AU and $0.060$ AU, respectively).

---

## Gaia DR4 candidates within 20 pc

- Because the astrometric reflex signature scales as $\alpha \propto 1/d$, nearby stars are the premier hunting ground for low-mass astrometric companions.
- **Slide 15 of `lecture_EP_07_12_2026.pdf`** reports **37 new main-sequence Gaia DR4 candidates within 20 pc** (including the recovery of **$\beta$ Pictoris c** at $d = 19.4$ pc in `*_supp`).
- The two closest lower-mass Neptune-like candidates highlighted in DR4 (both still carrying large formal mass uncertainties requiring RV follow-up) are:
  - **GJ 65 A b** (nearest M-dwarf binary system): $d = 2.70$ pc ($2.67$ pc in `DPACP-292`), $P = 1312 \pm 100$ d, $e = 0.33 \pm 0.12$, $M_p = 0.09 \pm 0.11\,M_{\rm J}$.
  - **LP 368-128**: $d = 6.36$ pc, $P = 1985 \pm 659$ d, $e = 0.62 \pm 0.22$, $M_p = 0.12 \pm 0.32\,M_{\rm J}$.
- Just outside the 3 pc interstellar-probe cut sits **$\epsilon$ Eridani b** ($d = 3.20$ pc, K2 V, $a \approx 3.5$ au), whose joint Gaia DR4 + RV 3D orbit (Sozzetti et al. 2026) yields $a_0 = 1.62 \pm 0.12$ mas, $P = 2,645 \pm 17$ d, and $i = 32^\circ \pm 3^\circ$.

![exo 2026-12-07 p15 nearest exoplanets 20pc](../../assets/images/exo_2026-12-07_p15_nearest_exoplanets_20pc.png)
*Gaia DR4 nearest exoplanet candidates within 20 pc (37 new main-sequence candidates), highlighting GJ 65 A b ($2.70$ pc), LP 368-128 ($6.36$ pc), $\beta$ Pic c, and unconfirmed Proxima c (p. 15 of lecture_EP_07_12_2026.pdf, ESA/Gaia/DPAC).*

---

## Vault Connections
- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]] | [[Gaia_DR4_MOC]]
- **Source lecture note**: 2026-12-07 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_EP_07_12_2026.pdf, slides 15 and 18 to 31
- [[Proxima Centauri b and d and the HARPS-N solar telescope benchmark]]
- [[Barnard star astrometric false alarm and telescope systematics]]
- [[Breakthrough Starshot, a laser-pushed light sail to Proxima Centauri]]
- [[Solar System scale model and distances to the nearest stars]]
- [[High-accuracy nearby-star astrometry and light-travel-time false positives in Gaia DR4]]
- [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]]
