---
title: "Transit forward model and its parameters, period, conjunction time, eccentricity, radius ratio, a over Rstar or stellar density, b or inclination"
type: zettel
created: 2026-11-30
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - transit
  - forward-model
  - batman
---

# Transit forward model and its parameters, period, conjunction time, eccentricity, radius ratio, a over Rstar or stellar density, b or inclination

> *A forward model takes physical parameters and returns the light curve one would observe. The fit then changes the parameters until model and data agree.*

---

## 1. Forward modelling

Forward model, parameters $\boldsymbol\theta \to$ model of the observable $m(t;\boldsymbol\theta)$. The comparison with the data $F_i$ is done afterwards, for example through

$$\chi^2(\boldsymbol\theta) = \sum_i \frac{\left[F_i - m(t_i;\boldsymbol\theta)\right]^2}{\sigma_i^2}$$

or the likelihood of an MCMC. The same approach is used for galaxy SEDs and supernova light curves. It is preferred for transits because limb darkening and the exposure time make the direct inversion from the contact times impossible ([[Why transit contact times cannot be read off a real light curve, limb darkening and long exposures]]).

## 2. Parameters of a transit code (slide p. 6)

| Parameter | Meaning | What it changes |
|---|---|---|
| $P$ | orbital period | when the transits repeat |
| $T_c$ | time of inferior conjunction | where the transit sits in time, see [[Time of inferior conjunction against the transit centre, equal only for circular orbits or the apsides along the line of sight]] |
| $e$, $\omega$ | eccentricity and argument of periastron | $e = 0$ is a circle, $\omega$ places the periastron in the orbit |
| $k = R_p/R_\star$ | scaled planetary radius | the depth, $\delta \simeq k^2$ for a uniform star |
| $a/R_\star$ **or** $\rho_\star$ | scaled semi-major axis or stellar density | mainly the duration, little the depth |
| $b$ **or** $i$ | impact parameter or inclination | the chord, the shape, and whether there is a transit |
| $u_1, u_2, \ldots$ | limb darkening coefficients of the chosen law | the curvature of the bottom and of ingress and egress |

Other codes need more, such as the stellar temperature or the day and night side of the planet for occultations.

## 3. Alternative parametrisations

The pairs are linked by Kepler's third law (Seager and Mallén-Ornelas 2003) and the definition of $b$

$$\rho_\star + k^3\rho_p = \frac{3\pi}{GP^2}\left(\frac{a}{R_\star}\right)^3, \qquad b = \frac{a}{R_\star}\cos i\,\frac{1-e^2}{1+e\sin\omega},$$

so a code may ask for $(\rho_\star, b)$ instead of $(a/R_\star, i)$. With Gaia distances a prior on $\rho_\star$ is now often imposed in the fit.

## 4. How $a/R_\star$ and $i$ act

- At fixed $P$, $T_{14} \simeq \frac{P}{\pi}\frac{R_\star}{a}\sqrt{(1+k)^2-b^2}$, so a larger $a/R_\star$ gives a shorter transit. The lecturer phrased it as "a planet further from the star moves slower", which is true at fixed stellar mass, where $P$ grows as $a^{3/2}$ and $T_{14} \propto a^{1/2}$.
- Lowering $i$ raises $b$. For $b > 1 + k$ the model returns a flat line at 1.

## 5. Codes

`batman` (Kreidberg 2015, used in the course, $T_c$ goes into `params.t0`), PyTransit (Parviainen 2015), SPIDERMAN and starry for occultations, JKTEBOP and ellc for eclipsing binaries. See [[Transit Modeling with batman]].

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Prof source**: Light curve modelling.pdf, pp. 6 to 7
- **Source lecture note**: 2026-11-30 Astrophysics Laboratory 2
- [[Mean stellar density determination from transit observables]]
- [[Exoplanet Transit Geometry and Impact Parameter]]
- [[Forward model and inverse retrieval, the transmission and emission equations a retrieval code solves]]
- [[Likelihood Function for Photometric Time Series]]
