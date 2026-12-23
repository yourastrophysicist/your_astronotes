---
title: "Orbital decay against apsidal precession and the Roemer effect, what occultations and radial velocities tell apart"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-timing
  - apsidal-precession
  - orbital-decay
  - wasp-12
---

# Orbital decay against apsidal precession and the Roemer effect, what occultations and radial velocities tell apart

> *Three effects make transits arrive early. Occultations separate decay from precession, and radial velocities remove the acceleration of the whole system.*

---

## The three candidates
**Orbital decay.** The orbit shrinks. Transits and occultations both arrive early, by the same amount.

**Apsidal precession.** A slightly eccentric orbit rotates in its plane,

$$t_{\rm tra} = t_0 + P_sE - \frac{eP_a}{\pi}\cos\omega, \qquad t_{\rm occ} = t_0 + \frac{P_a}{2} + P_sE + \frac{eP_a}{\pi}\cos\omega, \qquad P_s = P_a\left(1 - \frac{1}{2\pi}\frac{\mathrm{d}\omega}{\mathrm{d}E}\right).$$

The signs are opposite, so transits and occultations deviate in opposite directions. The deviation is a sinusoid, and a short piece of a sinusoid looks like a parabola. That is why precession survived until 2020.

**Roemer effect.** A distant companion accelerates the system along the line of sight, and the changing light-travel time imitates a changing period,

$$\dot P = \frac{\dot v_r}{c}P .$$

## The numbers for WASP-12
- Precession needs only $e \simeq 0.003$, which moves transits by up to $eP/\pi \simeq 1.6$ min (*computed*). Radial velocities cannot exclude such a small $e$. Tides should circularise the orbit in about 0.5 Myr, so something would have to maintain it.
- Patra et al. (2017) preferred decay by $\Delta\chi^2 = 5.5$ and did not claim it. Yee et al. (2020) added four Spitzer occultations and reached $\Delta\chi^2 = 12.1$, $\Delta\mathrm{BIC} = 22.3$.
- To explain $-29$ ms/yr the Roemer effect needs $\dot v_r = 0.25$ m/s per day. The $2\sigma$ limit from radial velocities is 0.005, fifty times smaller.
- The apparent $e = 0.03$ in the radial velocities has $\omega = -90^\circ$, the signature of the tidal bulge on the star and not of an eccentric orbit (Arras et al. 2012).

## What our own data can say
Our report uses transits only. They reject a constant period, and they cannot tell decay from precession. That step comes from Yee et al. and has to be cited, not claimed.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, sections 1 and 7
- **Paper**: [[Patra_2017_Apparently_Decaying_Orbit_WASP-12b]]
- **Paper**: [[Yee_2020_Orbit_of_WASP-12b_is_Decaying]]
- [[Linear against quadratic ephemeris, the O-C diagram and the Delta BIC of a decaying orbit]]
- [[Tidal orbital decay, the constant phase lag model and the modified stellar quality factor Q prime]]
- [[Phase curves, occultations and grazing transits]]
- [[Light travel time across the Earth orbit, the Roemer delay, up to 8 minutes, set by the ecliptic latitude of the target]]
