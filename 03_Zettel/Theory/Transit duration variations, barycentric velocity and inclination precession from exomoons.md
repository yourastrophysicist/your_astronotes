---
title: "Transit duration variations, barycentric velocity and inclination precession from exomoons"
type: zettel
created: 2026-12-15
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - tdv
  - exomoons
  - transit-photometry
---

# Transit duration variations, barycentric velocity and inclination precession from exomoons

> *An exomoon alters the duration of its host planet's transits through both a barycentric velocity oscillation along the orbit and a slow reorientation of the orbital plane, offering a dynamical route to detect moons even far from planet-planet resonances.*

---

## Two physical TDV channels (Kipping 2009)

While [[Transit timing variations and resonant multi-planet dynamics\|Transit Timing Variations (TTVs)]] track shifts in mid-transit time $t_c$, **Transit Duration Variations (TDVs)** measure epoch-to-epoch changes in how long the planet takes to cross the stellar disk (`lecture_16_12_2025.pdf pp. 8 to 9`):

$$\mathrm{TDV}(N) = T_{\rm dur}(N) - \langle T_{\rm dur} \rangle.$$

1. **Barycentric velocity variation ($\mathrm{TDV\text{-}V}$, `p. 8`)**. A planet and its moon orbit their common planet-moon barycentre (as Earth does around the Earth-Moon barycentre, mass ratio $1/81.3$). During transit, the planet's sky-projected tangential velocity relative to the star combines the barycentric orbital speed with the planet's own wobble around the planet-moon barycentre. Because maximum radial displacement occurs at quadrature while maximum tangential velocity offset occurs at conjunction, $\mathrm{TDV\text{-}V}$ is **$\pi/2$ ($90^\circ$) out of phase** with the barycentric TTV signal. The amplitude scales with the moon's mass without requiring an external mean-motion resonance, reaching tens of seconds for Earth-mass moons.
2. **Orbital-plane reorientation ($\mathrm{TDV\text{-}TIP}$, `p. 9`)**. Gravitational torques from an inclined exomoon (or an outer inclined planet) cause nodal precession and inclination nutation $\Delta i(t)$. Because the impact parameter $b = (a\cos i)/R_\star$ sets the transit chord length across the stellar disk,

   $$T_{\rm dur}(t) \propto \sqrt{1 - b(t)^2},$$

   even a tiny tilt in $i$ shifts the transit chord and produces large, long-timescale duration changes.

![exo 2025-12-16 p09 tdv](../../assets/images/exo_2025-12-16_p09_tdv.png)
*Orbital-plane reorientation changing inclination $i$, impact parameter $b$, and the resulting transit chord across the stellar disk (lecture_16_12_2025.pdf, p. 9).*

## Observational limits and direct moon transits

- **Systematics against TTVs (`27:58 to 30:48`, `p. 8`)**. Measuring transit duration accurately to tens of seconds is significantly harder than measuring mid-transit times because **stellar limb darkening**, grazing geometry, and starspot crossings directly bias ingress/egress shape and $b$, see [[Why transit contact times cannot be read off a real light curve, limb darkening and long exposures]].
- **Direct photometric dips (`p. 10`)**. A large moon also imprints its own shallow auxiliary dip and mutual planet-moon eclipses during transit. Phase-folding multiple transits exploits the **Orbital Sampling Effect (OSE)** modelled by `Pandora` (`Hippke & Heller 2022`), though no exomoon candidate (`HEK`, `Kepler-1625 b-i`, `Kepler-1708 b-i`, or 2026 claims) has been firmly confirmed yet.

![exo 2025-12-16 p10 exomoon pandora](../../assets/images/exo_2025-12-16_p10_exomoon_pandora.png)
*Simulated transit light curve of a Neptune-sized exomoon (red) orbiting a Jupiter-sized planet (blue) around a Sun-like star using `Pandora` (Hippke & Heller 2022) (lecture_16_12_2025.pdf, p. 10).*

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-15 Exoplanetary Astrophysics, Lecture 22
- **Prof source**: lecture_16_12_2025.pdf, slides 8 to 12
- [[Exomoons and transiting dwarf planets as open detection problems]]
- [[Transit timing variations and resonant multi-planet dynamics]]
- [[18_Space_Transit_Surveys_TTVs_and_Resonances]]
- [[Why transit contact times cannot be read off a real light curve, limb darkening and long exposures]]
