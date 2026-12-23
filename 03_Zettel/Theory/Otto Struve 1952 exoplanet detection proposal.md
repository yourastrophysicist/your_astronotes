---
title: "Otto Struve 1952 exoplanet detection proposal"
type: zettel
created: 2026-09-29
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - radial-velocity
  - transit-photometry
  - historical-astronomy
---

# Otto Struve 1952 Exoplanet Detection Proposal

> *In 1952, Russian-American astronomer Otto Struve published a revolutionary short paper in The Observatory outlining the exact observational pathways to detect extrasolar planets via high-precision radial velocity and photometric transits 43 years before the discovery of 51 Pegasi b.*

---

## Core Physical Intuition

Before 1995, mainstream astronomical consensus held that planetary architectures throughout the galaxy must mirror the Solar System. Under Laplace's nebular hypothesis and early 20th-century planet formation paradigms, giant planets could only condense in distant, freezing regions far beyond the water-ice snow line ($a > 5\text{ AU}$). Detecting such planets by direct imaging was recognized as nearly impossible because of the extreme star-planet flux contrast ($F_p / F_\star \sim 10^{-9}$ in optical) and sub-arcsecond angular separations at interstellar distances.

In his seminal 1952 paper titled *"Proposal for a project of high-precision stellar radial velocity work"* (*The Observatory*, Vol. 72, pp. 199-200), Otto Struve questioned why nature should be constrained to Solar System dimensions:

> *"There would seem to be no compelling reason why the hypothetical bodies of larger mass should not, in some other stellar systems, be found much closer to the parent star than is the case in the solar system."*

Struve hypothesized the existence of Jovian-mass planets in ultra-tight orbits ($a \sim 0.02 - 0.05\text{ AU}$, or $1/50\text{ AU}$), establishing the theoretical prototype of what astronomers now designate as **Hot Jupiters**.

---

## Key Derivations and Equations

Struve calculated that moving a Jupiter-mass planet to $a = 0.05\text{ AU}$ would profoundly amplify its physical observability across two independent observational techniques:

### 1. High-Precision Radial Velocity Reflex Motion

For a star of mass $M_\star$ orbited by a planet of mass $M_p$ at distance $a$ with orbital period $P$, Kepler's Third Law gives:

$$P^2 = \frac{4\pi^2 a^3}{G(M_\star + M_p)}$$

The Keplerian orbital speed of the close-in planet reaches:

$$v_p = \sqrt{\frac{G M_\star}{a}} \approx 29.8\text{ km s}^{-1} \left( \frac{M_\star}{M_\odot} \right)^{1/2} \left( \frac{a}{1\text{ AU}} \right)^{-1/2} \approx 133\text{ km s}^{-1}$$

The parent star executes an orbital reflex around the common barycenter with line-of-sight Doppler semi-amplitude:

$$K = \left( \frac{2\pi G}{P} \right)^{1/3} \frac{M_p \sin i}{(M_\star + M_p)^{2/3}} \frac{1}{\sqrt{1 - e^2}}$$

For a circular orbit ($e = 0$) with $M_\star \approx 1 M_\odot$, $M_p \approx 1 M_{\text{Jup}}$, and $a \approx 0.02 - 0.05\text{ AU}$:

$$K \approx 100 - 200\text{ m s}^{-1}$$

For a super-Jupiter ($M_p \sim 10 M_{\text{Jup}}$), $K$ reaches up to $1 - 2\text{ km s}^{-1}$. Struve pointed out that high-dispersion coudé spectrographs in the 1950s already achieved velocity precisions of $\sim 0.1 - 0.2\text{ km s}^{-1}$, meaning these massive signals were well within reach of contemporary technology.

### 2. Photometric Transit Geometry and Occlusion Depth

Struve also recognized that if the orbital plane is oriented edge-on ($\sin i \approx 1$), the planet periodically eclipses the stellar disk.

The geometric transit probability for randomly oriented orbits scales inversely with orbital radius:

$$\mathcal{P}_{\text{tr}} = \frac{R_\star + R_p}{a} \approx \frac{R_\star}{a}$$

- In the Solar System (Jupiter at $5.2\text{ AU}$): $\mathcal{P}_{\text{tr}} \approx \frac{0.00465\text{ AU}}{5.2\text{ AU}} \approx 0.089\%$.
- For a Hot Jupiter at $0.05\text{ AU}$: $\mathcal{P}_{\text{tr}} \approx \frac{0.00465\text{ AU}}{0.05\text{ AU}} \approx 9.3\%$.

The fractional transit depth is:

$$\delta \equiv \frac{\Delta F}{F} \approx \left( \frac{R_p}{R_\star} \right)^2 \approx \left( \frac{0.1 R_\odot}{1 R_\odot} \right)^2 \approx 0.01 \quad (1\%)$$

A $1\%$ flux dip lasting several hours was comfortably detectable with photoelectric photometers available in the 1950s.

Struve's own numbers, quoted on lecture_EP_24_11_2026.pdf p. 44. Assuming a planet density five times that of the star, "the projected eclipsed area is about 1/50th of that of the star, and the loss of light in stellar magnitudes is about 0.02". So $\delta \approx 2\%$, $\Delta m = -2.5\log_{10}(1-0.02) \approx 0.022$ mag. The 2026-11-24 transcript has "about 0.2 magnitudes", which is a factor ten too large.

---

## Historical Impact and Paradigm Shift

Despite Struve's clear quantitative roadmap, the astronomical community largely ignored his proposal for several decades:
1. **Theoretical Conservatism**: Celestial dynamicists considered orbits at $0.05\text{ AU}$ physically impossible because stellar heating would vaporize protoplanetary volatile cores before gas accretion could occur. The concepts of Type I/II migration and dynamical planet-planet scattering had not yet been formulated.
2. **Observational Priorities**: Major observatories prioritized stellar evolution, binary stars, and extragalactic distance scales over searching for hypothetical planetary companions.

When Michel Mayor and Didier Queloz announced 51 Pegasi b in 1995 ($P = 4.23\text{ d}$, $a = 0.0527\text{ AU}$, $K = 56\text{ m s}^{-1}$), followed by David Charbonneau and Timothy Brown's photometric transit detection of HD 209458 b in 1999 ($\delta \approx 1.5\%$), they validated Otto Struve's exact 1952 physical prediction.

---

## Connections & Zettel Links

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Prof source**: lecture_29_09_2026.pdf, slides 15 to 18
- **Lecture Context**: 2026-09-29 - Exoplanetary Astrophysics
- **Related Zettels**:
  - [[03_Zettel/Theory/51 Pegasi b and the Hot Jupiter Paradigm]]
  - [[03_Zettel/Theory/Keplerian radial velocity and Doppler semi-amplitude]]
  - [[03_Zettel/Theory/Mandel-Agol analytical transit light curve model]]
  - [[03_Zettel/Theory/Exoplanetary Diversity and Solar System Non-Representativeness]]
  - [[03_Zettel/Theory/Barnard star astrometric false alarm and telescope systematics]]
