---
layout: "default"
title: "Cosmic look-back time"
---
the **look-back time** to a source at redshift $z$ is the difference between the age of the universe today and at the time of emission: how long ago the light left the source.

## definition

Wikipedia ([Distance measure, light-travel distance](https://en.wikipedia.org/wiki/Distance_measure)) gives the light-travel distance, "also known as lookback time or lookback distance", as
$$d_T(z) = d_H\int_0^z \frac{dz'}{(1+z')E(z')}$$
i.e. $c$ times the look-back time.

the professor (notes Section 0, p. 0.21; Rodighiero slides, Chapter 0, slide 33): "The cosmic look-back time is instead the complementary quantity" of the cosmic time $t(z)$ since the Big Bang:
$$t_{\rm look-back}(z) = \int_0^z \frac{dz}{(1+z)^2\,\dot a(t)}$$

![obscos_notes_s0_p022a.png](../../assets/images/obscos_notes_s0_p022a.png)
*Look-back time against redshift for standard parameters; it saturates, and extrapolating to $z = \infty$ gives the present age, $t_0 = 13.7$ Gyr in the notes (course notes, Section 0, p. 0.22; Rodighiero slides, Chapter 0, slide 34).*

## the formula

with $(1+z)^2\dot a = H_0(1+z)E(z)$ (see [[Time-redshift relation]]):
$$t_{\rm lb}(z) = t_0 - t(z) = \frac{1}{H_0}\int_0^z \frac{dz'}{(1+z')E(z')}, \qquad E(z) = \sqrt{\Omega_r(1+z)^4 + \Omega_m(1+z)^3 + \Omega_K(1+z)^2 + \Omega_\Lambda}$$

the notes' route: $dt$ from (0.15), integrated from 0 to $z$; extended with radiation in (0.22b).

## benchmark values

my check, astropy `Planck18` (flat, $H_0 = 67.66$, $\Omega_m = 0.3097$, with radiation), and the course values ($H_0 = 70$, $\Omega_m = 0.3$, $\Omega_\Lambda = 0.7$):

| $z$ | $t_{\rm lb}$ Planck18 (Gyr) | $t_{\rm lb}$ 70/0.3/0.7 (Gyr) |
|---|---|---|
| 0.1 | 1.35 | 1.30 |
| 0.5 | 5.20 | 5.04 |
| 1.0 | 7.94 | 7.72 |
| 2.0 | 10.51 | 10.24 |
| 3.0 | 11.64 | 11.35 |
| 5.0 | 12.62 | 12.31 |
| 10.0 | 13.32 | 13.00 |
| 1100 | 13.79 (= $t_0$ to within 0.5 Myr) | 13.47 |

a galaxy at $z = 1$ is seen as it was about 8 Gyr ago.

## what this means observationally

- $z = 0.5$: about 5 Gyr ago, shortly after the onset of acceleration ($z_{\rm acc} \approx 0.6$-$0.7$).
- $z = 1$ to $3$: **cosmic noon**, the peak of the cosmic star formation rate.
- $z \approx 6$: end of reionization, under 1 Gyr after the Big Bang.
- $z = 1100$: last scattering, the CMB, 13.8 Gyr ago.

## relation to distance

compared with $d_C/c = \int dz'/H(z')$, the look-back time has an extra $1/(1+z')$. at low $z$, $t_{\rm lb} \approx z/H_0$; at high $z$ it saturates at $t_0$ while $d_C$ keeps growing toward the horizon. in the notes' language, $c\,t_{\rm lb}$ is the sum of the **proper radial increments** $dx = dr/(1+z)$ (p. 0.20).

## why ages vary slowly at high $z$

from the table: $z = 5$ to $z = 10$ adds only $0.7$ Gyr. in the matter era $t \propto (1+z)^{-3/2}$, so the first Gyr covers everything above $z \approx 6$.

## what the professor stresses

- look-back time is the complement of $t(z)$, both from (0.15) (p. 0.21).
- extrapolating the curve to $z = \infty$ gives the age (p. 0.22).

## likely oral questions

- *write the look-back time integral.* above.
- *how long ago did the light of a $z = 1$ galaxy leave?* about 8 Gyr.
- *why does the curve flatten?* $a \propto t^{2/3}$ in the matter era, so most redshift range is packed into early times.

## where it goes wrong

- look-back time is not distance. $c\,t_{\rm lb}$ is neither $d_C$ nor $d_L$.
- beyond $z = 5$ the look-back time changes slowly, from 12.6 to 13.8 Gyr.

## sources

- course notes, Section 0, pp. 0.20-0.22, eqs. (0.15), (0.22b)
- Rodighiero slides, Chapter 0, slides 33-34
- Wikipedia, [Distance measure](https://en.wikipedia.org/wiki/Distance_measure)
- Hogg 1999, [arXiv:astro-ph/9905116](https://arxiv.org/abs/astro-ph/9905116)
- Planck Collaboration 2018 VI, [arXiv:1807.06209](https://arxiv.org/abs/1807.06209)

## see also

- [[Time-redshift relation]]
- [[FLRW metric]]
- [[Friedmann equations]]
- [[Cosmological redshift]]
- [[Comoving vs proper coordinates]]
- [[Cosmic eras]]
- [[Brief thermal history]]
- [[Radial comoving distance]]
- [[Cosmic star formation history]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- benchmark table recomputed with one stated cosmology (old table mixed values); dropped the unsourced epoch list for $z = 10$, $20$ and BBN; added notes definition, figure, sources.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Cosmic time**. "Cosmic time, or cosmological time, is the time coordinate used in the Big Bang models of physical cosmology. This concept of time avoids some issues related to relativity by being defined within a solution to the equations of general relativity widely used in cosmology." ([Wikipedia](https://en.wikipedia.org/wiki/Cosmic_time))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Observational_Cosmology_MOC]]
