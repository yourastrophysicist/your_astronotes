---
title: "Solar System planets seen in transit from outside, depth, probability, duration and time in transit"
type: zettel
created: 2026-11-30
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-photometry
  - solar-system
---

# Solar System planets seen in transit from outside, depth, probability, duration and time in transit

> *Seen from another star, Jupiter dims the Sun by 1% for 29 hours and the Earth by 84 ppm for 13 hours, each with a probability below half a percent, which is the whole difficulty of finding Earth twins.*

---

## The four numbers per planet
For a planet of radius $R_p$ on a circular orbit of radius $a$ and period $P$ around the Sun,

$$\delta = \left(\frac{R_p}{R_\odot}\right)^2,\qquad p_{\rm tra} = \frac{R_\odot}{a},\qquad T \simeq \frac{P}{\pi}\frac{R_\odot}{a}\ (b=0),\qquad \frac{T}{P} \simeq \frac{R_\odot}{\pi a}.$$

Since $P \propto a^{3/2}$, $T \propto a^{1/2}$ and $p_{\rm tra}, T/P \propto a^{-1}$.

| planet | $\Delta I/I$ | Prob. | $N$ | $\tau$ (hrs) | $f_{\rm orbit}$ |
|---|---|---|---|---|---|
| Mercury | $1.2 \times 10^{-5}$ | 0.012 | 83 | 8 | 0.0038 |
| Venus | $7.5 \times 10^{-5}$ | 0.0065 | 154 | 11 | 0.002 |
| Earth | $8.3 \times 10^{-5}$ | 0.0047 | 212 | 13 | 0.0015 |
| Mars | $2.3 \times 10^{-5}$ | 0.0031 | 322 | 16 | $9.6 \times 10^{-4}$ |
| Jupiter | 0.01 | 0.0009 | 1100 | 29 | $2.8 \times 10^{-4}$ |
| Saturn | 0.007 | 0.00049 | 2027 | 40 | $1.5 \times 10^{-4}$ |
| Uranus | 0.0012 | 0.000245 | 4080 | 57 | $7.7 \times 10^{-5}$ |
| Neptune | 0.0013 | 0.000156 | 6400 | 71 | $4.9 \times 10^{-4}$ (slip for $4.9 \times 10^{-5}$) |
| **51 Peg b** | **0.01** | **0.094** | **11** | **3** | **0.03** |
| Moon | $6.2 \times 10^{-6}$ | | | | |
| Ganymede | $1.3 \times 10^{-5}$ | | | | |

Values from `The Solar System from Afar` (30 Nov 2026 deck p. 17; 1 Dec 2026 deck p. 8), where $\tau$ denotes transit duration. The table gives **Uranus 57 h** and **Neptune 71 h**, settling the "57 hours for Neptune" text on 30 Nov p. 16 / 1 Dec p. 2 as a leftover slide slip for Uranus. Note also that Neptune's $f_{\rm orbit}$ is printed on the slide as $4.9 \times 10^{-4}$ instead of $4.9 \times 10^{-5}$ ($71\ \text{h}/(164.8\ \text{yr}\times 8766\ \text{h/yr}) = 4.9 \times 10^{-5}$, *computed*).

## What the numbers mean
- **Depth.** 84 ppm is below what the ground can do (scintillation, atmosphere), so Earth twins need space photometry, see [[Photometric precision for an 84 ppm Earth transit, isolated versus crowded stars]].
- **Duration.** 13 h is long and easy to sample densely from space, "a number to keep in mind".
- **Probability.** About 200 Sun-like stars with an Earth for one transiting Earth, see [[Transit survey yield, N about one over eta times the transit probability, and why surveys watch hundreds of thousands of stars]].
- **Time in transit.** The Earth spends 13 h out of 365 d in transit, 0.15% of the time, once a year. A survey must stare for years to see more than one.
- **Inclination.** For the Earth $a/R_\odot = 215$, so the transit vanishes once $\cos i > 1/215$, at $i < 89.73°$ (*computed*). Tilting the orbit by a fraction of a degree cuts the 13 h to a few hours or removes the transit, the point of Piotto's duration against inclination plot.

---

## Wikipedia definitions

- **Transit of Earth from Mars**. The only way we have seen an Earth transit, from another planet, a model for how small the signal is. ([Wikipedia](https://en.wikipedia.org/wiki/Transit_of_Earth_from_Mars))
- **Astronomical transit**. The passage of a smaller body across a larger one. ([Wikipedia](https://en.wikipedia.org/wiki/Astronomical_transit))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![exo 2026-11-30 p17 solar system from afar](../../assets/images/exo_2026-11-30_p17_solar_system_from_afar.png)
*The Solar System from Afar table with transit duration $\tau$ highlighted* (p. 17 of lecture_EP_30_11_2026.pdf).

![exo 2026-11-30 p16 transit duration solar system](../../assets/images/exo_2026-11-30_p16_transit_duration_solar_system.png)
*Transit duration against semi-major axis and orbital inclination for the Solar System* (p. 16 of lecture_EP_30_11_2026.pdf, Seager & Mallén-Ornelas 2003).

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-30 Exoplanetary Astrophysics
- **Prof source**: lecture_EP_30_11_2026.pdf, pp. 16 to 17 and lecture_EP_01_12_2026.pdf, p. 8
- [[Geometric transit probability R star over a]]
- [[Transit contact times T14 and T23 and the circular-orbit duration relation]]
- [[Exoplanet detection methods compared, mass and semi-major axis coverage and biases]]
