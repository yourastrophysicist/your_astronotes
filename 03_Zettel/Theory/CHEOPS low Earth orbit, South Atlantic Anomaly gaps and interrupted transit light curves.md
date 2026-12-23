---
title: "CHEOPS low Earth orbit, South Atlantic Anomaly gaps and interrupted transit light curves"
type: zettel
created: 2026-12-21
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - CHEOPS
  - orbits
  - photometry
---

# CHEOPS low Earth orbit, South Atlantic Anomaly gaps and interrupted transit light curves

> *A low orbit makes a small mission cheap, but it chops every light curve into pieces of about an hour, and a gap on ingress or egress is exactly where the fit needs data.*

---

## The orbit
- Low Earth orbit at roughly the altitude of HST, flying along the day-night terminator (dawn-dusk Sun-synchronous). The solar panels face the Sun and the telescope looks away from it.
- Period of about 90 to 100 minutes, so a target is lost and found again every orbit.

## The gaps
- In the lecture, about **60 minutes on and 30 minutes off** per orbit, the 30 minutes being the passage through the **South Atlantic Anomaly**, where the inner radiation belt dips closest to the surface. The instruments are switched off there, as on HST, because of the particle flux. See [[Cosmic rays and bad pixels]].
- A transit lasting a few hours is therefore sampled in segments. Ingress and egress constrain $b$, $a/R_\star$ and the limb darkening, so a gap there degrades the fit.
- The fix is to observe several transits and fold them in phase, so the gaps fall at different phases and the folded curve is complete.

## Contrast with TESS
TESS uses a large 13.7 d orbit in 2:1 resonance with the Moon. It downloads data near perigee and otherwise observes continuously, so its light curves are almost free of orbital gaps. See [[TESS observing strategy, 27-day sectors, ecliptic-pole continuous viewing zones and the bright-star design]].

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-21 Exoplanetary Astrophysics, Lecture 23 (`48:09 to 53:07`)
- Jessica's live-note link: [South Atlantic Anomaly on Wikipedia](https://en.wikipedia.org/wiki/South_Atlantic_Anomaly)
- [[CHEOPS as a follow-up mission, ephemeris upkeep, TTV discoveries and targets for JWST and Ariel]]
- [[Transit contact times T14 and T23 and the circular-orbit duration relation]]
- [[Stellar limb darkening, intensity profile and polynomial laws]]
- **Verify**: the recording says 600 and something km, the published CHEOPS orbit is near 700 km. Gaps in CHEOPS data come also from Earth occultation and stray light, not only from the SAA. Check the fraction lost per orbit.
