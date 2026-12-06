---
layout: "default"
title: "Distance modulus"
---
the distance modulus is a logarithmic measure of distance, expressed as a magnitude difference. answer to `obs2.pdf` part 1.

Source 2026: [[2026_Radiative_mechanisms_photometry]] (Deck 3 slides 69-72) (derivation of $M(\lambda)$ and $\mathrm{DM}_\lambda$, retaining $\lambda$ because interstellar absorption is wavelength-dependent) and slides 37, 39; [[2026_Magnitude_flux_problems]] (Questions 2 and 4).

## the derivation

inverse-square law: $F \propto 1/d^2$. take two observers of the same source at distances $d_1$ and $d_2$:
$$\frac{F_1}{F_2} = \left(\frac{d_2}{d_1}\right)^2$$

apply Pogson:
$$m_1 - m_2 = -2.5 \log_{10}(F_1/F_2) = +2.5 \log_{10}(d_1^2/d_2^2) = 5 \log_{10}(d_1/d_2)$$

now define **absolute magnitude** $M$: the magnitude the source would have if placed at $d_{\rm ref} = 10$ pc. setting $d_2 = 10$ pc, $m_2 = M$, $d_1 = d$, $m_1 = m$:

$$\boxed{\, \mu \equiv m - M = 5\log_{10}(d/10\,\text{pc}) = 5\log_{10}(d_{\rm pc}) - 5 \,}$$

equivalently:
$$d = 10^{(\mu + 5)/5}\,\text{pc} = 10^{1 + \mu/5}\,\text{pc}$$

## benchmark values

| object | $d$ | $\mu$ |
|---|---|---|
| Sun | 1 AU | $-31.57$ |
| Alpha Centauri | $1.3$ pc | $-4.4$ |
| Hyades cluster | $46$ pc | $3.3$ |
| Pleiades | $135$ pc | $5.6$ |
| Galactic centre | $8.2$ kpc | $14.6$ |
| LMC | $50$ kpc | $18.5$ |
| M31 | $760$ kpc | $24.4$ |
| Virgo cluster | $16.5$ Mpc | $31.1$ |
| $z = 1$ (in $\Lambda$CDM) | $\sim 6.6$ Gpc ($d_L$) | $\sim 44$ |

a useful rule of thumb: each $\Delta\mu = 5$ corresponds to factor 10 in distance, $\Delta\mu = 1$ to factor $10^{0.2} \approx 1.585$.

## with extinction

dust dims by $A_\lambda$ magnitudes in band $\lambda$. observed magnitude is fainter (larger magnitude) by $A_\lambda$ than what the inverse-square law alone predicts:
$$m_{\rm obs} = m_0 + A_\lambda$$

so the **dust-corrected** distance modulus is:
$$\mu = m_{\rm obs} - M - A_\lambda$$

this is **smaller** than $m_{\rm obs} - M$, hence the inferred distance is **smaller** than the dust-naive estimate. forgetting to correct for $A_\lambda$ overestimates distance.

quick numerical example: $m_V = 15$, $M_V = 5$, $A_V = 1$.
- naive: $\mu = m - M = 10$, $d = 10^{15/5} = 1000$ pc.
- with dust: $\mu = m - M - A_V = 9$, $d = 10^{14/5} \approx 631$ pc.

## the cosmological generalisation

at cosmological distances, photons are redshifted (energy loss) and the arrival rate is dilated, so the simple $\mu = 5\log d - 5$ becomes
$$\mu = 5 \log_{10}(d_L/10\,\text{pc})$$
with $d_L$ the **luminosity distance**. for flat $\Lambda$CDM:
$$d_L(z) = (1+z)\,\frac{c}{H_0}\int_0^z \frac{dz'}{\sqrt{\Omega_m(1+z')^3 + \Omega_\Lambda}}$$

at low $z$, $d_L \approx cz/H_0$, recovering the Hubble flow. see [[Luminosity distance]] and [[Distance ladder derivations]].

at high $z$, an additional **K-correction** is needed because the observed band samples a different rest-frame wavelength than the calibrated $M$. see [[K-correction]].

## where it goes wrong

- forgetting the extinction term. it makes the star look farther than it is.
- the formula wants parsecs. for Mpc the constant is $+25$ instead of $-5$.
- an error of $0.10$ mag in the modulus gives a first-order fractional distance error $\sigma_{D_L}/D_L = 0.2\ln(10)\,\sigma_m \approx 4.61\%$. transforming $m \pm 0.10$ mag exactly ($10^{\pm 0.02}$) gives an asymmetric interval: $+4.71\%$ and $-4.50\%$ ([[2026_Magnitude_flux_problems]] Question 4).
- at cosmological distances the distance is $d_L$ and a K-correction is needed.

## see also

- [[Pogson magnitudes and flux relation]]
- [[Magnitudes and photometric systems]]
- [[Distance ladder derivations]]
- [[Luminosity distance]]
- [[Atmospheric extinction]]
- [[Interstellar absorption]]
- [[K-correction]]
- [[Hubble law]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_rad-077.png](../../assets/images/obs_rad-077.png)
*Distance modulus formula: mu = m - M = 5 log10(d / pc) - 5.*

![obs_rad-078.png](../../assets/images/obs_rad-078.png)
*Distance modulus in terms of 10 pc: mu = 5 log10(d / 10 pc).*

![obs_rad-079.png](../../assets/images/obs_rad-079.png)
*Extinction-corrected distance modulus: m - M = 5 log10(d / pc) - 5 + A_lambda.*

![obs_rad-080.png](../../assets/images/obs_rad-080.png)
*Obs2 exam question: How distance modulus connects apparent brightness to physical distance.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Distance modulus**. "The distance modulus is a way of expressing distances that is often used in astronomy. It describes distances on a logarithmic scale based on the astronomical magnitude system." ([Wikipedia](https://en.wikipedia.org/wiki/Distance_modulus))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[AU calibration parallax and parsec]]
- [[Atmospheric extinction]]
- [[Color-magnitude diagrams of clusters]]
- [[Distance ladder derivations]]
- [[Interstellar reddening and the reddening vector]]
- [[K-correction]]
- [[Luminosity distance]]
- [[Moving cluster method]]
- [[Pogson magnitudes and flux relation]]
- [[Specific intensity flux luminosity]]
- [[Spectroscopic parallax and main-sequence fitting]]
- [[Supernova Hubble diagram]]
- [[Useful constants and conversions]]
- [[Observational_Astrophysics_MOC]]

