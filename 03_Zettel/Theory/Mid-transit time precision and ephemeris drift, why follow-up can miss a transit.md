---
title: "Mid-transit time precision and ephemeris drift, why follow-up can miss a transit"
type: zettel
created: 2026-12-01
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-timing
  - ephemeris
  - photon-noise
---

# Mid-transit time precision and ephemeris drift, why follow-up can miss a transit

> *A transiting planet stays findable only through its ephemeris, a reference mid-transit time and a period. Their errors grow linearly with the number of orbits, so a planet with one or two transits can be lost before JWST or CHEOPS gets to it.*

---

## The ephemeris
The mid-transit times of successive transits give the period $P$. With a reference epoch $T_0$ the $n$-th transit is predicted at

$$T_n = T_0 + nP, \qquad \sigma_{T_n} = \sqrt{\sigma_{T_0}^2 + n^2\sigma_P^2},$$

so after enough orbits the error grows as $n\sigma_P$. Times are given in BJD_TDB, see [[Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB]].

## Photon limit on one mid-time
Holman and Murray 2005 (via Perryman, eq. 6.4; 2026 deck p. 17). With $S$ the photon rate and $t_T$ the duration,

$$\frac{\sigma_{t_c}}{t_T} \sim (S\,t_T)^{-1/2}\left(\frac{R_p}{R_\star}\right)^{-3/2}.$$

Kepler, 0.95 m, Sun-like star at $V = 12$ ($S \approx 7.8\times10^8$ photons h$^{-1}$), $t_T = 13$ h, gives about **20 s** for a Jupiter and **500 s** for an Earth-size planet, from photons alone, before limb darkening or red noise. Best Kepler timings 0.3 s, typical 1 to 2 s.

The 2026 deck (p. 17) still prints the radius-ratio factor with exponent $+1$. Only $-3/2$ reproduces its own 20 s and 500 s (15 s and 530 s, *computed*).

## Why it matters
- **TESS** stares at a sector for about 27 days, so a planet with $P \gtrsim 13$ d may show one transit (no period) or two (a period with a large error).
- Follow-up of the interesting ones, CHEOPS for precise radii, JWST and the future ARIEL for transmission spectra during transit (2026 deck p. 17), happens years later. A wrong prediction wastes the observation.
- **Kepler** watched one field for four years, so many transits beat the error down. That is why its ephemerides are so much better than those from short TESS sectors.
- Scale (*computed*). An Earth on a 1 yr orbit with 500 s per orbit drifts 5,000 s (1.4 h) in ten years, a shift within its 13 h transit. Losing it needs an error near half the duration, about 47 orbits. For a hot Jupiter with a 2 to 3 h transit, and periods from one or two transits, the loss comes much sooner. Piotto's in-class version ("in 10 years you have completely lost your transit") overstates the Earth case.
- Deviations of observed mid-times from $T_0 + nP$ are a signal in their own right, see [[Transit timing variations and resonant multi-planet dynamics]].

---

## Wikipedia definitions

- **Ephemeris**. A table or formula giving the predicted positions or event times of a celestial body. ([Wikipedia](https://en.wikipedia.org/wiki/Ephemeris))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![exo 2026-12-01 p17 transit time photon limit](../../assets/images/exo_2026-12-01_p17_transit_time_photon_limit.png)
*Photon-statistics limit on mid-transit timing and ephemeris impact on CHEOPS, JWST and ARIEL follow-up* (p. 17 of lecture_EP_01_12_2026.pdf, Perryman eq. 6.4 / Holman & Murray 2005).

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-01 Exoplanetary Astrophysics
- **Prof source**: lecture_EP_01_12_2026.pdf, p. 17
- [[TASTE project transit timing variations and differential photometry]]
- [[Time of inferior conjunction against the transit centre, equal only for circular orbits or the apsides along the line of sight]]
- **Verify**: the 8 m scaling on the slide (0.3 s and 10 s) against $S^{-1/2}$, which gives about 2.4 s and 60 s.
