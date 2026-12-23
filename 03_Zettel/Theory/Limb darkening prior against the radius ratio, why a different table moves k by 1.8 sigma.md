---
title: "Limb darkening prior against the radius ratio, why a different table moves k by 1.8 sigma"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - limb-darkening
  - priors
  - degeneracy
  - wasp-12
---

# Limb darkening prior against the radius ratio, why a different table moves k by 1.8 sigma

> *The light curve measures the depth. Turning it into a radius ratio needs the brightness of the star where the planet crosses, and that comes partly from the prior.*

---

## Hand estimate
A small planet at projected distance $b$ hides a fraction of the light equal to $k^2$ times the local intensity over the disc average. For the quadratic law

$$\delta \simeq k^2\,\Lambda, \qquad \Lambda = \frac{1-u_1(1-\mu_b)-u_2(1-\mu_b)^2}{1-u_1/3-u_2/6}, \qquad \mu_b = \sqrt{1-b^2}.$$

The data fix $\delta$, so $k \propto \Lambda^{-1/2}$. At our $b = 0.432$, $\mu_b = 0.902$.

| TESS coefficients | $(u_1,u_2)$ | $\Lambda$ |
| :--- | :---: | :---: |
| our posterior, LDTk prior of width 0.10 | (0.287, 0.100) | 1.0937 |
| Wong et al. 2022 | (0.22, 0.30) | 1.1128 |

$$k \to 0.11826\sqrt{1.0937/1.1128} = 0.1172$$

The full refit with narrow literature priors gives $0.11724\pm0.00047$. The estimate and the fit agree, so the shift is understood (*computed*).

## What it means
- The shift is 1.8 times the adopted error on $k$, and the maximum posterior is the same (93206.8 against 93207.0). The light curves do not prefer either solution.
- Stronger limb darkening goes with a smaller planet.
- It brings $k$ from $3.1\sigma$ to $1.9\sigma$ from Wong et al. and roughly halves the difference. The other half has no identified origin.

## Where the coefficients come from
- `LDTk` with PHOENIX atmospheres and the stellar parameters of Collins et al. gives (0.365, 0.166) in the TESS band and (0.465, 0.168) in SDSS $r$.
- The median of the Monte Carlo samples of the same code in $r$ is (0.27, 0.53). Two estimates from one tool disagree by more than their formal errors, which is why the prior width is 0.10.
- The Asiago filter is $R$ (Cousins), and we used $r$. Leonardi et al. (2024) have separate $R_C$ priors, (0.412, 0.148) with the same width of 0.10.

## How this differs from the Kipping scheme
Sampling $(u_1,u_2)$ with Gaussian priors of width 0.10 is not the uninformative Kipping (2013) scheme. Leonardi et al. use the $(q_1,q_2)$ form. Ours is a direct informative prior, and the result depends on it.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, sections 5 and 6
- **Paper**: [[Wong_2022_TESS_Revisits_WASP-12]]
- **Paper**: [[Leonardi_2024_TASTE_V_WASP-12b_Orbital_Decay]]
- **Paper**: [[Collins_2017_Transit_Timing_WASP-12b_Qatar-1b]]
- [[Stellar Limb Darkening Laws]]
- [[Limb Darkening Computation with ldtk]]
- [[Limb darkening depends on wavelength, strong in the blue and weak in the infrared, so TASTE and TESS transits of the same planet differ]]
- [[Prior Probability Distributions in Exoplanet Fitting]]
- [[Kipping_2013_Efficient_Limb_Darkening_Sampling]]
- [[Literature comparison in units of sigma, and what a 3 sigma difference means]]
