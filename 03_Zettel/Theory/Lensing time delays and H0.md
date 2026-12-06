---
layout: "default"
title: "Lensing time delays and H0"
---
light from the different images of a lensed source travels different paths through different potentials, so a variation of the source shows up in each image at a different time. the delay scales as $1/H_0$, because every length in the source-lens-observer system scales as $c/H_0$. measuring the delay and modelling the lens gives $H_0$ without any distance ladder (Refsdal 1964).

## definition

Wikipedia ([Shapiro time delay](https://en.wikipedia.org/wiki/Shapiro_time_delay)): "The Shapiro time delay effect, or gravitational time delay effect, is one of the four classic Solar System" tests of general relativity. Wikipedia ([Twin Quasar](https://en.wikipedia.org/wiki/Twin_Quasar)): the Twin Quasar QSO 0957+561, "discovered in 1979, was the first identified gravitationally lensed quasar", with "a 417 ± 3-day time lag between the two images".

the professor's framing (course notes, Section 2.5.4, pp. 2.36-2.38): two independent effects, a **geometric** delay from the path-length difference and a **potential** (Shapiro) delay from the slower coordinate speed of light in the potential well, the same term that doubles the Newtonian deflection.

## the formula

$$c\,\Delta t_g = (1+z_D)\,\frac{D_D D_S}{D_{DS}}\,\frac{\alpha^2}{2} = (1+z_D)\,D'\,\frac{\alpha^2}{2} \qquad [2.52]$$

$$c\,\Delta t_p = -\int (1+z_D)\,\frac{2\Phi}{c^2}\,dl \qquad [2.53]$$

$$\Delta t = \Delta t_g + \Delta t_p, \qquad \Delta t \propto H_0^{-1}$$

compact form (Fermat potential; standard, e.g. Narayan and Bartelmann; Enia Lesson 2, slide 40): the arrival time of an image at $\theta$ is
$$t(\theta) = \frac{(1+z_D)}{c}\frac{D_D D_S}{D_{DS}}\left[\tfrac12(\theta-\beta)^2 - \psi(\theta)\right]$$
and images form at its stationary points (Fermat's principle). the prefactor $D_{\Delta t} = (1+z_D)D_DD_S/D_{DS}$ is the **time-delay distance**.

## the derivation

1. **geometric path** (notes footnote 6). lens to observer: $\Delta p_1 = \sqrt{D_D^2 + \alpha^2D_D^2} - D_D \approx D_D\alpha^2/2$. source to lens: $\Delta p_2 = D_{DS}\alpha_2^2/2$ with $\alpha_2 = \alpha D_D/D_{DS}$.
2. **sum**: $\Delta p = \frac{\alpha^2}{2}\left(D_D + \frac{D_D^2}{D_{DS}}\right) = \frac{\alpha^2}{2}\frac{D_DD_S}{D_{DS}}$ (with $D_D + D_{DS} = D_S$ in the sketch).
3. **cosmological stretch**: the delay accumulates at the lens and is stretched by $(1+z_D)$ on its way to us, giving [2.52].
4. **potential delay**: in the weak-field metric [2.1] the coordinate speed is $c' = c(1 - 2\lvert\Phi\rvert/c^2)$ (refractive index $n = 1 + 2\lvert\Phi\rvert/c^2$), so the extra time is $-\int 2\Phi\,dl/c^3$, again times $(1+z_D)$: [2.53]. the two terms add and are of the same order (p. 2.37).
5. **$H_0$ scaling**: at fixed redshifts and fixed observed angles, every $D \propto c/H_0$, so $\Delta t_g \propto 1/H_0$. with a lens model fixing $\Delta t_p$ in the same units, $H_0 \propto 1/\Delta t$.

checks:
- the delay is second order in the angles; that is why it is small (months to years) although the distances are Gpc.
- order of magnitude (my check): $D' \sim c/H_0 \approx 4200$ Mpc, $\alpha = 2''$, $z_D = 1$ gives $c\Delta t_g \approx 2 \times 1.3\times10^{26}\,\text{m} \times 4.7\times10^{-11} \approx 1.2\times10^{16}$ m, i.e. $\Delta t \approx 1.3$ yr, matching the notes' "about 1-2 years" (p. 2.37).

## worked numbers

- QSO 0957+561 (Walsh, Carswell and Weymann 1979): two images 6 arcsec apart, lens galaxy G1 in a cluster at $z_d = 0.36$ (notes Fig. 17, p. 2.38). evidence that it is one quasar: identical spectra, frequency-independent flux ratio, a foreground galaxy between the images, VLBI knots corresponding in both radio images (p. 2.5).
- measured delay $424.9 \pm 1.2$ days (notes Fig. 18); Wikipedia quotes $417 \pm 3$ days (Kundić et al. 1997). the two values come from different campaigns.
- Grogin and Narayan (1996), notes [2.54]:
$$H_0 = (79 \pm 7)\,\text{km s}^{-1}\text{Mpc}^{-1}\left(\frac{\sigma_v}{300\ \text{km/s}}\right)^2\left(\frac{\Delta t}{1\ \text{yr}}\right)^{-1}$$
the $\sigma_v^2$ dependence is the lens-model (mass normalisation) uncertainty. with $\Delta t = 1.16$ yr and an illustrative $\sigma_v = 300$ km/s this gives about 68 (my check).
- modern time-delay cosmography: H0LiCOW, 4 quads, blind analysis, $H_0 = 72.5^{+2.1}_{-2.3}$ km/s/Mpc, 3% in flat $\Lambda$CDM (Enia Lesson 2, slide 42); H0LiCOW XIII with six lenses, $H_0 = 73.3^{+1.7}_{-1.8}$, 2.4%, $3.1\sigma$ from Planck (Wong et al. 2020).
- SN Refsdal (Enia Lesson 2, slide 44): a supernova in a $z = 1.49$ galaxy multiply imaged by a cluster, seen to explode several times, as Refsdal proposed in 1964.

## figures

![obscos_notes_s2_p124.png](../../assets/images/obscos_notes_s2_p124.png)
*Light curves of the two images of QSO 0957+561: the same features (red arrows) appear in one image about 425 days after the other; variations are about 0.1 mag (course notes, Section 2, Fig. 18, p. 2.39).*

![obscos_enia_l2_s42.png](../../assets/images/obscos_enia_l2_s42.png)
*H0LiCOW: $H_0$ posteriors of the four lenses B1608, RXJ1131, HE0435 and J1206 and their combination, $72.5^{+2.1}_{-2.3}$ km/s/Mpc in flat $\Lambda$CDM, compared with Planck 2018 ($67.4 \pm 0.5$), DES+BAO+BBN ($67.2^{+1.2}_{-1.0}$) and the local SH0ES-type values (73.2-73.5) (A. Enia, Lesson 2, slide 42).*

## what the professor stresses

- two delays, geometric and Shapiro, of the same order; the Shapiro part is the more model dependent (p. 2.37).
- "all the physical sizes of the source-lens-observer system scale with the inverse of $H_0$" (scheme on p. 2.37).
- the recipe (p. 2.37): a bona fide multiple system with bright images and measured redshifts; a characterised lens galaxy with redshift and velocity dispersion; a source variable on short timescales; precise light curves for every image.
- the result is independent of "all classical distance indicators".
- Enia's analogy (slide 39): flying Madrid-Oslo-Malta-Palermo takes longer than Madrid-Palermo.

likely oral questions:
- *why does the delay measure $H_0$?* $\Delta t \propto D_{\Delta t}/c \propto 1/H_0$ at fixed redshifts and angles.
- *what are the two contributions?* geometric path difference and Shapiro delay.
- *what limits the precision?* the lens mass profile (mass-sheet degeneracy, line-of-sight structures), the delay measurement, microlensing of the images.

## where it goes wrong

- forgetting the $(1+z_D)$ factor.
- thinking the delay fixes $H_0$ by itself. a steeper or shallower lens profile changes the predicted delay at fixed image positions; the mass-sheet degeneracy rescales $H_0$. this is why [2.54] carries $\sigma_v^2$.
- claiming the measurement is free of cosmology. it measures $D_{\Delta t}$, which depends weakly on $\Omega_m$ and $\Omega_\Lambda$ as well.

## see also

- [[Gravitational lensing - intro]]
- [[Lensing potential, convergence and shear]]
- [[Light deflection]]
- [[Lensing as a cosmological probe]]
- [[Hubble constant and deceleration parameter]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 2, pp. 2.5, 2.36-2.39, eqs. [2.52]-[2.54], Figs. 17, 18.
- A. Enia, Lesson 1, slides 10-11; Lesson 2, slides 37-44.
- Wikipedia, [Shapiro time delay](https://en.wikipedia.org/wiki/Shapiro_time_delay); [Twin Quasar](https://en.wikipedia.org/wiki/Twin_Quasar).
- Refsdal S. 1964, MNRAS 128, 307 (pre-arXiv).
- Walsh D., Carswell R. F., Weymann R. J. 1979, Nature 279, 381 (pre-arXiv).
- Wong K. C. et al. 2020, *H0LiCOW XIII. A 2.4% measurement of $H_0$ from lensed quasars*, [arXiv:1907.04869](https://arxiv.org/abs/1907.04869).
- Grogin N. A., Narayan R. 1996 (as cited in the notes; not checked).
