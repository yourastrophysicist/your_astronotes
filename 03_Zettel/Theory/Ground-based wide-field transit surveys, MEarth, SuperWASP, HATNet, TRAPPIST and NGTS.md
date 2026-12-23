---
title: "Ground-based wide-field transit surveys, MEarth, SuperWASP, HATNet, TRAPPIST and NGTS"
type: zettel
created: 2026-12-15
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-surveys
  - ground-based
---

# Ground-based wide-field transit surveys, MEarth, SuperWASP, HATNet, TRAPPIST and NGTS

> *Because geometric transit probabilities are fractions of a percent, ground-based transit searches monitor tens of thousands of stars simultaneously with arrays of small wide-field telescopes, but remain restricted to short periods by Earth's day-night cycle and atmosphere.*

---

## Survey strategy and naming prefixes

Following `HD 209458 b`'s space transit confirmation with `HST` in 2000 (`Charbonneau et al. 2000`), ground-based networks scaled up sky coverage using multiple robotic small-aperture cameras (`lecture_16_12_2025.pdf pp. 21 to 29`). Most transiting hot Jupiters and benchmark M-dwarf systems carry the discovery survey prefix (`WASP-`, `HAT-P-`, `TRAPPIST-`, `NGTS-`).

| Survey | Architecture | Target strategy | Benchmark discovery |
|---|---|---|---|
| **MEarth** (`pp. 21 to 23`) | Robotic $40\text{ cm}$ telescopes (North & South) | Nearby small M dwarfs for rocky HZ planets | **LHS 1140 b** ($1.4\,R_\oplus$ around $0.2\,R_\odot$ star at $12\text{ pc}$, Dittmann et al. 2017, RV mass) |
| **SuperWASP** (`pp. 24 to 25`) | 8 wide-field $10\text{--}12\text{ cm}$ cameras ($7.8^\circ \times 7.8^\circ$, $13.7''/\text{px}$) | Bright stars $V = 9\text{--}13$ across both hemispheres | Most productive ground hot-Jupiter survey (86 planets on legacy slide, e.g. `WASP-12 b`, `WASP-43 b`, `WASP-47`) |
| **HATNet / HAT-S** (`p. 26`) | 6 automated $11\text{ cm}$ telescopes ($8^\circ \times 8^\circ$, Arizona & Hawaii) | Longitudinal coverage to cut diurnal gaps | Dozens of bright hot Jupiters (`HAT-P-7 b` retrograde RM benchmark) |
| **TRAPPIST** (`pp. 27 to 29`) | Twin $60\text{ cm}$ robotic telescopes (La Silla 2010, Oukaïmden 2016) | Ultra-cool M dwarfs | **TRAPPIST-1** (7 Earth-sized resonant planets, TTV masses, Gillon et al. 2017) |
| **NGTS** (`15_12_2026 pp. 27, 29`) | $12 \times 20\text{ cm}$ $f/2.8$ robotic CCD array at ESO Paranal ($\approx 96\text{ deg}^2$ combined, $520\text{--}890\text{ nm}$, $\sim 13\text{ s}$ cadence, $\approx 0.1\%$ precision in $1\text{ h}$ at $I < 13$) | Bright southern K/M/G stars & TESS single-transit follow-up | `NGTS-4 b` ($3.18\,R_\oplus$, $P=1.34\text{ d}$, $0.13\%$ transit) and `NGTS-38 b` ($4.77\,M_{\rm J}$, $P=180.5\text{ d}$, caught egress after 1 TESS event, Rodel et al. 2026) |

![exo 2026-12-15 p27 ngts](../../assets/images/exo_2026-12-15_p27_ngts.png)
*NGTS robotic array specifications, passband, and benchmark discoveries `NGTS-4 b` and `NGTS-38 b` (lecture_EP_15_12_2026.pdf, p. 27).*

![exo 2025-12-16 p29 trappist1 lightcurves](../../assets/images/exo_2025-12-16_p29_trappist1_lightcurves.png)
*Phase-folded transit light curves of the seven resonant planets around `TRAPPIST-1` discovered with the ground-based `TRAPPIST` survey and followed up from space (lecture_16_12_2025.pdf, p. 29).*

## Fundamental ground-based limits

1. **Diurnal day-night cycle and weather (`53:32 to 54:27`)**. Continuous transits last hours (13 hours for an Earth analogue around a Sun-like star), so single-site ground observatories miss entire events or sample only partial ingress/egress, motivating multi-longitude networks (`HATNet`) and ultimately space telescopes (`CoRoT`, `Kepler`, `TESS`, `PLATO`).
2. **Atmospheric scintillation and red noise**. Correlated transparency drifts limit ground-based broad-field precision to roughly $\sim 1\text{ mmag}$ ($10^3\text{ ppm}$), sufficient for $1\%$ hot Jupiters around Sun-like stars or $\sim 0.1\text{--}1\%$ super-Earths around tiny M dwarfs, see [[Photometric precision for an 84 ppm Earth transit, isolated versus crowded stars]].
3. **False positive vetting**. Ground-based detections remain candidates until high-resolution RV follow-up (or TTV modelling) measures a planetary mass below $13\,M_{\rm J}$, see [[Transit false positive vetting and blending validation]].

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-15 Exoplanetary Astrophysics, Lecture 22
- **Prof source**: lecture_EP_15_12_2026.pdf, pp. 19 to 29 and lecture_16_12_2025.pdf, slides 21 to 29
- [[TRAPPIST-1 and Compact Resonant Planetary Systems]]
- [[Survey design trade-offs, aperture, field of view and target brightness]]
- [[Geometric transit probability R star over a]]
- [[TASTE project transit timing variations and differential photometry]]
