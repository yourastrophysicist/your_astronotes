---
layout: "default"
title: "Luminosity distance"
---
the **luminosity distance** $d_L$ is the distance that makes the inverse-square law hold between the **intrinsic (bolometric) luminosity** $L$ of a source and its **observed (bolometric) flux** $S$:
$$S = \frac{L}{4\pi d_L^2}$$
it is the distance of every standard candle, SN Ia above all.

## definition

Wikipedia ([Luminosity distance](https://en.wikipedia.org/wiki/Luminosity_distance)): "Luminosity distance $D_L$ is defined in terms of the relationship between the absolute magnitude $M$ and apparent magnitude $m$ of an astronomical object."

the professor (notes Section 0, p. 0.23, eq. (0.24); Rodighiero slides, Chapter 0, slides 36, 41-43): "the one relating observed flux and intrinsic luminosity",
$$d_L = \left(\frac{L}{4\pi S}\right)^{1/2} \quad (0.24)$$
with $L$ the source luminosity and $S$ the flux.

## the formula

$$\boxed{\, d_L = r_0(1+z) = d_M(1+z) = d_A(1+z)^2 \,} \quad (0.28)$$

flat case:
$$d_L(z) = (1+z)\frac{c}{H_0}\int_0^z \frac{dz'}{\sqrt{\Omega_m(1+z')^3 + \Omega_\Lambda}}$$

## the derivation (notes pp. 0.25-0.26)

![obscos_notes_s0_p025b.png](../../assets/images/obscos_notes_s0_p025b.png)
*Geometry for the luminosity distance: the source Q at the origin emits at $t_e$; the telescope at comoving $r_0$ subtends $d\Omega$, with sides $r_0d\theta$ and $r_0\sin\theta\, d\phi$ (course notes, Section 0, p. 0.25).*

assumptions: put the **source** at the origin and the observer at $r_0$ (the RW metric is homogeneous, so this is allowed); isotropic emission.

1. **collecting area seen from the source.** the telescope area, measured today, is
$$dA = r_0\,d\theta\cdot r_0\sin\theta\,d\phi = r_0^2\,d\Omega$$
(with $a(t_0) = 1$, so proper and comoving agree at reception).
2. **fraction of the energy.** a unit area, $dA = 1$, collects the fraction $d\Omega/4\pi = 1/(4\pi r_0^2)$ of the emitted power. in a static space that would be the flux.
3. **two redshift factors.** each photon arrives with energy lowered by $1+z$, and the arrival rate is lowered by $1+z$ (time dilation of $dt_0 = (1+z)dt_e$, from the redshift derivation). so
$$S = \frac{L}{4\pi d_L^2} = \frac{L}{4\pi r_0^2}\cdot\frac{1}{(1+z)^2}$$
4. **read off** $d_L = r_0(1+z)$, (0.28). with $d_A = r_0/(1+z)$ from (0.27), $d_L = d_A(1+z)^2$.

**checks.** low $z$: $d_L \approx cz/H_0$. the ratio $d_L/d_A = (1+z)^2$ is independent of the cosmology (Etherington reciprocity): at $z \approx 1000$ the two differ by $10^6$ (notes p. 0.30).

slide 42 labels the two factors explicitly: "decrease of the energy of the photons" and "decrease in the arrival rate of the photons".

## Taylor expansion

$$d_L = \frac{c}{H_0}\left[z + \frac{1 - q_0}{2}\,z^2 + \dots\right]$$
the $z^2$ term measures the [[Deceleration parameter]]: for $q_0 < 0$ sources are farther, hence fainter, than in a decelerating model.

## benchmark values

my check, astropy `Planck18` (flat, $H_0 = 67.66$, $\Omega_m = 0.3097$), $\mu = 5\log_{10}(d_L/10\,\text{pc})$:

| $z$ | $d_L$ | $\mu = m - M$ |
|---|---|---|
| 0.1 | 476 Mpc | 38.39 |
| 0.5 | 2.92 Gpc | 42.33 |
| 1.0 | 6.79 Gpc | 44.16 |
| 2.0 | 15.9 Gpc | 46.01 |
| 3.0 | 26.0 Gpc | 47.08 |
| 5.0 | 47.7 Gpc | 48.39 |
| 10.0 | 106 Gpc | 50.13 |

so a SN Ia at $z = 1$ with $M = -19.3$ has $m \approx 24.9$ (before any K-correction).

![obs_dist-69.png](../../assets/images/obs_dist-69.png)
*$D_L/D_H$ against $z$ for $(\Omega_M, \Omega_\Lambda) = (1,0), (0.05,0), (0.2,0.8), (0.3,0.7)$, after Hogg 1999, with $D_L = \sqrt{L/4\pi S} = (1+z)D_M = (1+z)^2D_A$; unlike $D_A$ it keeps increasing (distance lecture slides, slide 69).*

## monochromatic fluxes

(0.24) is bolometric. for a flux density at observed frequency $\nu_0$ the notes write (p. 0.26)
$$S(\nu_0) = \frac{L(\nu_e)(1+z)}{4\pi d_L^2}, \qquad \nu_e = \nu_0(1+z)$$
the extra $(1+z)$ is the compression of the frequency interval, $d\nu_e = (1+z)d\nu_0$. the difference between $L(\nu_e)$ and $L(\nu_0)$ is the [[K-correction]].

## the SN Ia Hubble diagram

$\mu(z)$ for SN Ia: linear at $z \lesssim 0.1$ (gives $H_0$); the curvature at $0.1 \lesssim z \lesssim 1$ measures $\Omega_m$, $\Omega_\Lambda$. at $z \sim 0.5$ SNe are fainter than any decelerating model allows: accelerated expansion (Riess et al. 1998; Perlmutter et al. 1999). see [[Supernova Hubble diagram]].

## relation to other distances

$$d_L = d_A(1+z)^2 = d_M(1+z), \qquad d_L \geq d_M \geq d_A$$

surface brightness: $\sigma \propto S/\theta^2 \propto d_A^2/d_L^2 = (1+z)^{-4}$ (notes p. 0.28). see [[Surface brightness dimming]].

## what the professor stresses

- the two factors of $1+z$: energy and arrival rate (p. 0.26, slide 42).
- (0.28) linking $d_L$, $d_M$, $d_A$; real measurements need the K-correction (p. 0.26).
- the Hubble diagram of SN Ia is "the need for the $\Lambda$ term" (p. 0.28).

## likely oral questions

- *derive $d_L = r_0(1+z)$.* steps 1-4.
- *why two powers of $1+z$ and not one?* energy per photon and photon arrival rate.
- *ratio $d_L/d_A$?* $(1+z)^2$ in any metric theory with photon conservation.

## where it goes wrong

- (0.24) is bolometric. band fluxes need $(1+z)$ for bandwidth and a K-correction.
- using $d_C$ instead of $d_M$ in curved models.
- at $z \gtrsim 0.3$ the Taylor series is not accurate enough for SN cosmology.

## sources

- course notes, Section 0, pp. 0.23, 0.25-0.28, 0.30, eqs. (0.24), (0.28)
- Rodighiero slides, Chapter 0, slides 36, 41-43; distance lecture slides, slide 69
- Wikipedia, [Luminosity distance](https://en.wikipedia.org/wiki/Luminosity_distance)
- Hogg 1999, [arXiv:astro-ph/9905116](https://arxiv.org/abs/astro-ph/9905116)
- Riess et al. 1998, [arXiv:astro-ph/9805201](https://arxiv.org/abs/astro-ph/9805201); Perlmutter et al. 1999, [arXiv:astro-ph/9812133](https://arxiv.org/abs/astro-ph/9812133)

## see also

- [[Radial comoving distance]]
- [[Angular diameter distance]]
- [[Surface brightness dimming]]
- [[Distance modulus]]
- [[Type Ia supernovae as standard candles]]
- [[Supernova Hubble diagram]]
- [[K-correction]]
- [[Deceleration parameter]]
- [[Hubble law]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- table recomputed with one stated cosmology (old values were mixed); added the notes' derivation (source at origin, $dA = r_0^2 d\Omega$), monochromatic form, figures, sources, oral questions.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Luminosity distance**. "Luminosity distance DL is defined in terms of the relationship between the absolute magnitude M and apparent magnitude m of an astronomical object. M = m − 5 log 10 ⁡ D L 10 pc $M=m-5\log _{10}{\frac {D_{L}}{10\,{\text{pc}}}}\!\,$ which gives: D L = 10 ( m − M ) 5 + 1 $D_{L}=10^{ {\frac {(m-M)}{5}}+1}$ where DL is measured in parsecs." ([Wikipedia](https://en.wikipedia.org/wiki/Luminosity_distance))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Angular diameter distance]]
- [[Comoving vs proper coordinates]]
- [[Cosmology calculator - how to use H0 Omega_m Omega_Lambda to get dL dA t_lookback]]
- [[Distance ladder derivations]]
- [[Distance modulus]]
- [[Galaxy number counts N(m)]]
- [[Hubble flow distances]]
- [[K-correction in optical vs sub-mm]]
- [[K-correction]]
- [[Radial comoving distance]]
- [[Redshift distribution of flux-limited samples]]
- [[Specific intensity flux luminosity]]
- [[Supernova Hubble diagram]]
- [[Surface brightness dimming]]
- [[Observational_Cosmology_MOC]]
