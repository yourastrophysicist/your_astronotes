---
title: "Tidal orbital decay, the constant phase lag model and the modified stellar quality factor Q prime"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - tides
  - orbital-decay
  - stellar-interiors
  - wasp-12
---

# Tidal orbital decay, the constant phase lag model and the modified stellar quality factor Q prime

> *The planet raises a bulge on a star that spins slower than the orbit. The bulge lags behind the planet, pulls it back and takes angular momentum from the orbit, so the orbit shrinks.*

---

## Mechanism
If the star rotates slower than the planet orbits, friction makes the tidal bulge lag behind the line that joins the two centres. The torque transfers orbital angular momentum to the stellar spin, and orbital energy becomes heat inside the star. The spin of the star is too small a reservoir to reach a stable equilibrium when it holds less than a third of the orbital angular momentum (Hut 1980), so the planet keeps falling.

## Constant phase lag model
Goldreich and Soter (1966), written for the period,
$$\frac{\mathrm{d}P}{\mathrm{d}t} = -\frac{27\pi}{2Q'_\star}\frac{M_p}{M_\star}\left(\frac{R_\star}{a}\right)^5, \qquad Q'_\star = \frac{3Q_\star}{2k_2}.$$
$Q_\star$ is the energy stored in the tide over the energy lost per cycle, and $k_2$ is the Love number of the star. A **small** $Q'_\star$ means strong dissipation and fast decay. With Kepler's third law, $\dot P/P = \tfrac32\,\dot a/a$, the same equation reads
$$\frac{\dot a}{a} = -\frac92\frac{n}{Q'_\star}\frac{M_p}{M_\star}\left(\frac{R_\star}{a}\right)^5, \qquad n = \frac{2\pi}{P}.$$

## Timescales
$\tau = P/\lvert\dot P\rvert = 3.27^{+0.45}_{-0.35}$ Myr is the present value divided by the present rate. The decay speeds up as $a$ falls, because $\dot a \propto a^{-11/2}$. Integrating at constant $Q'_\star$ gives a remaining time
$$t_{\rm left} = \frac{2}{13}\frac{a}{\lvert\dot a\rvert} = \frac{3}{13}\,\tau \simeq 0.75\ \mathrm{Myr}$$
(*computed*, not in the report). For comparison the star is $3.05\pm0.32$ Gyr old.

## WASP-12
Our rate, $M_p/M_\star = 9.8\times10^{-4}$ and $a/R_\star = 2.962$ give $Q'_\star = 1.99^{+0.31}_{-0.25}\times10^5$.

| Source | $\mathrm{d}P/\mathrm{d}t$ [ms/yr] | $Q'_\star$ [$10^5$] |
| :--- | :---: | :---: |
| Patra 2017 | $-29\pm3$ | about 2 |
| Yee 2020 | $-29\pm2$ | $1.75^{+0.13}_{-0.11}$ |
| Turner 2021 | $-32.53\pm1.62$ (27.3 after the unit correction) | $1.39\pm0.15$ |
| Wong 2022 | $-29.81\pm0.94$ | $1.50\pm0.11$ |
| Leonardi 2024 | $-30.72\pm2.67$ | $2.13\pm0.18$ |
| our report | $-28.8\pm3.5$ | $1.99^{+0.31}_{-0.25}$ |

The fifth power of $a/R_\star$ matters. Moving from our 2.962 to 3.039 (Collins) lowers $Q'_\star$ by 12% at the same decay rate (*computed*).

## The open problem
Population studies of hot Jupiters give $10^{5.5}$ to $10^{6.5}$ and theory gives $10^7$ to $10^{10}$. Weinberg et al. (2017) reach about $2\times10^5$ if WASP-12 is a subgiant, where internal gravity waves break near the centre. The spectroscopic parameters of Leonardi et al. put it on the main sequence near the turn-off. WASP-18, with a similar star and a heavier planet, shows no decay and needs $Q'_\star > 3.9\times10^6$.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 7
- **Paper**: [[Patra_2017_Apparently_Decaying_Orbit_WASP-12b]]
- **Paper**: [[Yee_2020_Orbit_of_WASP-12b_is_Decaying]]
- **Paper**: [[Leonardi_2024_TASTE_V_WASP-12b_Orbital_Decay]]
- [[Linear against quadratic ephemeris, the O-C diagram and the Delta BIC of a decaying orbit]]
- [[Orbital decay against apsidal precession and the Roemer effect, what occultations and radial velocities tell apart]]
- [[Roche lobe filling of a hot Jupiter, the Eggleton formula and WASP-12 b]]
- [[Ellipsoidal tidal distortion and relativistic beaming in short-period compact binaries]]
