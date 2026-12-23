---
layout: "default"
title: "02_Exoplanet_Discovery_and_Taxonomy"
---
# Lesson 02 – Exoplanet Discovery and Taxonomy


*Exoplanetary Astrophysics, Prof. Giampaolo Piotto (Lecture 07/10/2025)*  
*Index: [[Exoplanetary_Astrophysics_MOC]]*

> **Source check (2026-10-27).** Slides: lecture_EP_07_10_2025.pdf (exoplanet.eu counts on 28/09/2025: 6091 planets, 4562 systems, 1007 multiple systems; TRAPPIST-1; Kepler-90; the radius and mass classes; the IAU naming rules; NameExoWorlds; the detection methods). The 51 Peg b numbers, the TRAPPIST-1 stellar parameters and the "physical nature" columns are background from the literature, not from the slides. The ASCII diagrams were removed because they were drawn by us, not taken from the course.

---

## The Exoplanet Census and Milestone Discoveries


The exoplanet catalog has evolved from isolated anomalies into a statistical population:
- Over **6,000 confirmed exoplanets** across more than **4,500 planetary systems**, including over **1,000 multi-planet systems** (catalogs: [exoplanet.eu](https://exoplanet.eu), [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu)).

### Foundational Milestones


1. **Pulsar Planets (1992)**: Aleksander Wolszczan and Dale Frail found two planets around the millisecond pulsar **PSR B1257+12** by pulse arrival timing. A third, much lighter one followed in 1994. The current masses are $0.02$, $4.3$ and $3.9\,M_\oplus$ (Konacki and Wolszczan 2003). The slides name them by their NameExoWorlds names: Draugr, Poltergeist and Phobetor. A second-generation origin in a disk after the supernova is the usual explanation, not something the lecture shows.
2. **51 Pegasi b (1995)**: Michel Mayor and Didier Queloz used the ELODIE echelle spectrograph at Observatoire de Haute-Provence to detect a periodic radial velocity variation ($K = 59\text{ m s}^{-1}$) of the solar-type star 51 Pegasi:

   $$P = 4.2308\text{ days}, \quad a = 0.0527\text{ AU}, \quad M_p \sin i \approx 0.47 M_{\text{Jup}}$$

   This revealed the first "Hot Jupiter", proving that gas giants can exist at hundredths of an AU from their host stars, directly challenging classical in situ accretion theories and necessitating orbital migration.

### Benchmark Systems


- **Kepler-90**: An 8-planet system (Kepler-90b to Kepler-90i; Cabrera et al. 2014, ApJ 781, 18; Shallue and Vanderburg 2018, AJ 155, 94, spelled "Vandenburg" on the slide). Structurally analogous to the Solar System (inner small rocky planets, outer gas giants), but compressed within $1.01\text{ AU}$ of a G0V star.
- **TRAPPIST-1**: 7 temperate Earth-sized planets transiting an ultra-cool M8V dwarf star ($M_\star \approx 0.09 M_\odot, R_\star \approx 0.12 R_\odot, T_{\text{eff}} \approx 2560\text{ K}$; Gillon et al. 2016, 2017). Tightly packed in a Laplace-like resonant chain with orbital periods from $1.51$ to $18.77\text{ days}$.

---

## Astronomical Nomenclature Rules for Exoplanets


Exoplanetary nomenclature follows strict rules formulated by the International Astronomical Union (IAU Commission 53 / Division F):

The hierarchy is star or stellar system, then uppercase letters for stellar components, then lowercase letters for planets, all in order of discovery (slide p. 10). Examples: 51 Peg b (formally 51 Peg A b), Alpha Centauri B b, and the circumbinary Kepler-16 (AB) b.

### The Four Cardinal Rules


1. **Discovery Order**: Planet letters are assigned strictly in order of discovery, starting with **b** (the host star is implicitly **a** or uppercase **A**). Subsequent planets detected around the same star receive suffixes **c, d, e, f...**, regardless of their radial distance from the star.
2. **Implicit Primary Designation**: If no uppercase letter precedes the lowercase suffix, it is assumed to orbit the primary component **A** (e.g., $51\text{ Peg b} \equiv 51\text{ Peg A b}$).
3. **Circumbinary Nomenclature**: When a planet orbits both components of a close binary star system, parentheses enclose the stellar designations followed by the planet suffix: e.g., **Kepler-16 (AB) b**, **CT Men (AB) b**.
4. **Survey Identifiers**:
   - *Kepler*: Unconfirmed transit candidates receive Kepler Object of Interest numbers with a decimal indicating candidate order: `KOI-70.01`. Upon confirmation, the system receives a formal satellite catalog name: `Kepler-20 b`.
   - *TESS*: Targets are cataloged as TESS Objects of Interest: `TOI-561.01`, transitioning to `TOI-561 b`.
   - *Coordinates*: In vast surveys without HD/HIP numbers, names derive from epoch J2000 coordinates (e.g., `2MASS J03195563-4304112 b`).

---

## Empirical Classification and Taxonomic Schemes


Because exoplanetary surveys observe different physical quantities (transits yield $R_p$; radial velocity yields $M_p \sin i$), exoplanet taxonomy relies on two parallel operational frameworks:

### 1. Photometric / Radius-Based Classification (Transit Surveys)


Standardized by Kepler and TESS demographics:

| Class | Radius Regime ($R_\oplus$) | Typical Physical Nature |
|---|---|---|
| **Earths** | $0.8 \le R_p < 1.25 R_\oplus$ | Terrestrial silicate/iron mantles |
| **Super-Earths** | $1.2 \le R_p < 2.0 R_\oplus$ (slide value) | Massive rocky cores, volatile-depleted |
| **Sub-Neptunes (Small Neptunes)** | $2.0 \le R_p < 4.0 R_\oplus$ | Volatile-rich ($H_2O$ / supercritical $H_2/He$ envelopes) |
| **Sub-Saturns (Large Neptunes)** | $4.0 \le R_p < 6.0 R_\oplus$ | Substantial gaseous envelopes |
| **Jupiters** | $6.0 \le R_p < 22.0 R_\oplus$ | Gas giants dominated by $H_2/He$ |

### 2. Spectroscopic / Mass-Based Classification (Stevens & Gaudi 2013)


Applied to radial velocity and astrometric surveys:

| Class | Mass Range ($M_\oplus$ / $M_{\text{Jup}}$) | Governing Physical Regime |
|---|---|---|
| **Sub-Earths** | $10^{-8} M_\oplus \le M_p < 0.1 M_\oplus$ | Rigid body forces compete with gravity |
| **Earths** | $0.1 M_\oplus \le M_p < 2.0 M_\oplus$ | Hydrostatic terrestrial regime |
| **Super-Earths** | $2.0 M_\oplus \le M_p < 10.0 M_\oplus$ | High core pressure; volatile retention threshold |
| **Neptunes** | $10.0 M_\oplus \le M_p < 100 M_\oplus$ | Intermediate envelope accretion |
| **Jupiters** | $100 M_\oplus \le M_p < 10^3 M_\oplus$ | Runaway gas accretion regime ($\approx 0.3 - 3.1 M_J$) |
| **Super-Jupiters** | $10^3 M_\oplus \le M_p < 13.0 M_{\text{Jup}}$ | Below the deuterium burning limit |
| **Brown Dwarfs** | $13.0 M_{\text{Jup}} \le M_p < 0.07 M_\odot$ | **Deuterium burning** threshold at $13 M_J$; no stable $H$ fusion |
| **Stellar Companions** | $0.07$ to $1\,M_\odot$ | Stable core **hydrogen fusion** (Main Sequence) |

The slide (p. 7) stresses that these boundaries, from Stevens and Gaudi (2013), are not universally accepted. The third column is background, not from the slide.

---

## Cross-Links & Vault Navigation


- Master Map of Content: [[Exoplanetary_Astrophysics_MOC]]
- Previous Lecture: [[01_Global_Architecture_of_the_Solar_System]]
- Next Lecture: [[03_Demographics_and_Survey_Completeness]]
- Related Notes: Exoplanet detection techniques | Mass-radius diagram and interior models

## Lecture Visuals & Detection Landscape


![exo detection p05](../../../assets/images/exo_detection_p05.png)
*IAU Resolution 6A (Prague, 16 August 2006). Pluto is a dwarf planet and the prototype of the trans-Neptunian objects. Source: lecture_exoplanets_06_10_2025.pdf, p. 5.*

## Linked References


- [[Exoplanetary_Astrophysics_MOC]]
