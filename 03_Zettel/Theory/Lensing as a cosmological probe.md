---
layout: "default"
title: "Lensing as a cosmological probe"
---
gravitational lensing is a key cosmological probe of **dark matter**, **dark energy**, and **$H_0$**. independent of (and complementary to) CMB and galaxy clustering. depending on regime + observable, it constrains different physics.

## definition

Wikipedia ([Weak gravitational lensing](https://en.wikipedia.org/wiki/Weak_gravitational_lensing)): "weak gravitational lensing is a technique to map the mass distribution of astronomical objects"; ([Gravitational lens](https://en.wikipedia.org/wiki/Gravitational_lens)): the amount of lensing "is described by Albert Einstein's general theory of relativity", so it responds to all mass.

the professor's framing (course notes, Section 2.5, p. 2.24): "the gravitational effects on light propagation offer us an ideal tool to measure the total gravitating mass content in cosmological objects and structures". the course list of applications, each with its own note:

1. mapping the total (baryonic + dark) mass of galaxy clusters: [[Cluster mass from lensing, X-rays and galaxy dynamics]]
2. strongly lensed high-$z$ sources and gravitational telescopes: [[Gravitational telescopes and IRAS F10214+4724]]
3. the fraction of strongly lensed objects versus cosmology ($\Omega_\Lambda$): [[Strong lensing probability, cross-section and the cosmological constant]]
4. time delays and $H_0$: [[Lensing time delays and H0]]
5. microlensing and massive dark objects in the Milky Way halo: [[Microlensing history from Einstein and Eddington to Paczynski 1986 and the dark matter surveys]]
6. variability of high-redshift quasars (Hawkins 1993 microlensing hypothesis, judged "not completely convincing", p. 2.45)
7. weak lensing and the large scale structure: [[Weak lensing and cosmic shear]]

the unifying argument: lensing sees total mass, "not mediated by any assumptions", so it is "completely unaffected by the uncertainties inherent in the bias parameter b" (p. 2.45), unlike galaxy counts or X-ray gas.

## what lensing measures

### dark matter
since lensing depends on **total mass** (not just luminous matter), it directly measures **dark matter** distribution. classic example: the **Bullet Cluster** (1E 0657-558). collision of two clusters separated baryonic gas (X-ray emitting) from the dark matter halos (lensing-detected). gas at the centre, dark matter offset to either side. **direct evidence** for collisionless dark matter.

### large-scale structure
weak-lensing surveys map the **dark matter distribution** on cosmological scales. constraints on:
- $\Omega_m$ (matter density).
- $\sigma_8$ (clustering amplitude on $8\,h^{-1}$ Mpc scales).
- $S_8 \equiv \sigma_8\sqrt{\Omega_m/0.3}$, the lensing-tightest combination.

current values from DES + KiDS: $S_8 \approx 0.78$ to $0.80$, slightly **lower** than Planck $\Lambda$CDM $S_8 \approx 0.83$. modest tension (the "$S_8$ tension"), an unresolved issue in cosmology.

### dark energy + dark matter ratios
weak-lensing tomography slices the universe into redshift bins. lensing strength at each redshift depends on $\Omega_m, \Omega_\Lambda, w$. fitting all bins constrains the dark-energy equation of state.

### $H_0$ via time delays

multiply-lensed quasars produce **time delays** between images, since photons take different paths through the lens. delays scale as:
$$c\,\Delta t = (1+z_D)\,\frac{D_DD_S}{D_{DS}}\left[\tfrac12(\theta-\beta)^2 - \psi(\theta)\right]$$

(course notes [2.52]-[2.53]). every distance is proportional to $c/H_0$, so $\Delta t \propto 1/H_0$. measuring $\Delta t$ + lens model gives $H_0$.

modern: **H0LiCOW XIII** (Wong et al. 2020), six lensed quasars, $H_0 = 73.3^{+1.7}_{-1.8}$ km/s/Mpc (2.4%), consistent with the local SH0ES value and $3.1\sigma$ from Planck; the course slide shows the earlier 4-lens result $72.5^{+2.1}_{-2.3}$ (Enia Lesson 2, slide 42). the follow-up TDCOSMO collaboration relaxed the assumptions on the lens mass profile and obtained larger uncertainties. see [[Lensing time delays and H0]].

### CMB lensing
the CMB itself is gravitationally lensed by the intervening LSS! observable as **B-mode polarisation** converted from E-modes, a smoothing of the acoustic peaks, and a non-Gaussian four-point signal from which the lensing potential is reconstructed (lensing is achromatic, so it does not create spectral distortions). Planck + ACT + SPT measure this. constrains $\sigma_8$ + $\sum m_\nu$.

## strong-lens cosmology: the time-delay $H_0$

procedure:
1. measure time delay $\Delta t$ between multiple images.
2. construct a detailed lens model from image positions + galaxy mass profile.
3. compute $H_0$.

precision: per-system $\sim 10\%$, ensemble $\sim 2\%$ to $3\%$. competitive with CMB-anchored values.

## weak-lens cosmology

procedure:
1. observe $\sim 10^9$ galaxies in deep imaging.
2. measure each galaxy's ellipticity (sheared by intervening LSS).
3. compute shear power spectrum $C_\ell^{\gamma\gamma}$ as a function of angular scale.
4. fit cosmological model to recover $\Omega_m, \sigma_8, w$.

major surveys: DES, KiDS, HSC. soon: Euclid, LSST, Roman.

the course's example is the CFHT Legacy Survey (about 450,000 galaxies, $\Lambda = 0$ assumed), whose contours in the $\Omega_m$-$\sigma_8$ plane "suggest a Universe of low density", with the redshifts of the faint galaxies as the largest uncertainty (notes Fig. 21, p. 2.46).

## strong-lens cosmology: $\Omega_\Lambda$ from lens counts

the fraction of strongly lensed sources rises with $\Omega_\Lambda$ (more volume to a given $z_s$): from $\Omega_\Lambda = 0.1$ to 0.9 the probability grows by almost a factor 10 (notes p. 2.35). CLASS, 13 lenses in 8958 radio sources (rate 1:690 ± 190), gives $\Omega_\Lambda = 0.69^{+0.31}_{-0.24}$ for flat models ([2.50]). see [[Strong lensing probability, cross-section and the cosmological constant]].

## figures

![obscos_notes_s2_p131b.png](../../assets/images/obscos_notes_s2_p131b.png)
*Constraints in the $\Omega_m$-$\sigma_8$ plane from the CFHT Legacy Survey weak lensing data (6.5 deg$^2$, 450,000 galaxies, $\Lambda = 0$ assumed): the elongated contour is the $\sigma_8$-$\Omega_m$ degeneracy (course notes, Section 2, Fig. 21, p. 2.46).*

## what the professor stresses

- lensing as the bias-free, model-independent route to total mass (pp. 2.1, 2.24-2.25, 2.45).
- the seven applications listed above (p. 2.24) are the exam map of the chapter.
- $H_0$ from delays is "completely independent from all classical distance indicators" (p. 2.37).
- the increased lensing probability for $\Lambda$ models as "an important signature of vacuum energy" (p. 2.35).

likely oral questions:
- *list the cosmological applications of lensing.* the seven points above.
- *how does lensing give $H_0$, $\Omega_\Lambda$, $\sigma_8$?* delays $\propto 1/H_0$; lensed fraction rises with $\Lambda$; shear power $\propto \Omega_m^2 P_\delta$.
- *why is lensing immune to bias?* it responds to total mass, not to how luminous tracers follow it.

## the science cases

- **dark-matter mapping**: lensing reveals where dark matter is, how it's distributed, whether it's clumpy or smooth.
- **dark-energy constraints**: lensing tomography sensitive to $w(z)$.
- **modified gravity**: lensing is sensitive to the deflection of null geodesics; comparison with growth-of-structure tests $\sim$ scalar / tensor modifications.
- **galaxy formation**: lensing of high-$z$ galaxies by foreground clusters magnifies and reveals otherwise-invisible early galaxies (Hubble Frontier Fields, JWST).

## sources

- course notes, Section 2, pp. 2.1, 2.24-2.47 (Section 2.5), eqs. [2.50], [2.52]-[2.54]; Fig. 21.
- A. Enia, Lesson 2 (lensing applied), slides 3-59.
- Wikipedia, [Weak gravitational lensing](https://en.wikipedia.org/wiki/Weak_gravitational_lensing); [Gravitational lens](https://en.wikipedia.org/wiki/Gravitational_lens).
- Wong K. C. et al. 2020, H0LiCOW XIII, [arXiv:1907.04869](https://arxiv.org/abs/1907.04869).
- Clowe D. et al. 2006, ApJ 648, L109, [arXiv:astro-ph/0608407](https://arxiv.org/abs/astro-ph/0608407).
- Browne I. W. A. et al. 2003, MNRAS 341, 13, [arXiv:astro-ph/0211069](https://arxiv.org/abs/astro-ph/0211069).
- Bartelmann M., Schneider P. 2001, [arXiv:astro-ph/9912508](https://arxiv.org/abs/astro-ph/9912508).

## changes 2026-11-29

- "TDCOSMO, 6+ lenses, $73 \pm 2$" (no source given) replaced by the verified H0LiCOW XIII result (6 lenses, $73.3^{+1.7}_{-1.8}$) and the course slide value.
- CMB lensing: removed "spectral distortions" (lensing is achromatic); listed the real observables.
- the schematic $\Delta t \propto d_L^{-1}$ formula replaced by the course's time-delay expression.

## see also

- [[Gravitational lensing - intro]]
- [[Bullet Cluster and dark matter mapping]]
- [[Strong vs weak lensing]]
- [[Light deflection]]
- [[Cosmic_inventory_dark_matter]]
- [[Cosmic_inventory_dark_energy]]
- [[ΛCDM current parameters]]
- [[CMB power spectrum]]
- [[Hubble law]]
- [[Observational_Cosmology_MOC]]

---

## lecture slides and reference figures (Prof. Alessandro Pizzella)

![gal_dm-51.png](../../assets/images/gal_dm-51.png)

![gal_dm-52.png](../../assets/images/gal_dm-52.png)

![gal_dm-53.png](../../assets/images/gal_dm-53.png)

![gal_dm-54.png](../../assets/images/gal_dm-54.png)

![gal_dm-55.png](../../assets/images/gal_dm-55.png)

![gal_dm-56.png](../../assets/images/gal_dm-56.png)

![gal_dm-57.png](../../assets/images/gal_dm-57.png)

![gal_dm-58.png](../../assets/images/gal_dm-58.png)


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Gravitational lens|500](https://commons.wikimedia.org/wiki/Special:FilePath/A_Horseshoe_Einstein_Ring_from_Hubble.JPG?width=600)
*Lead figure of the Wikipedia article Gravitational lens* ([Commons file page](https://commons.wikimedia.org/wiki/File:A_Horseshoe_Einstein_Ring_from_Hubble.JPG), Lensshoe_hubble.jpg: ESA/Hubble & NASA derivative work: Bulwersator (talk), Public domain, as used on the Wikipedia article [Gravitational lens](https://en.wikipedia.org/wiki/Gravitational_lens))

- **Gravitational lens**. "A gravitational lens is matter, such as a cluster of galaxies or a point particle, in sufficient quantity and density to bend light noticeably from a distant source as it travels toward an observer. The amount of gravitational lensing is described by Albert Einstein's general theory of relativity." ([Wikipedia](https://en.wikipedia.org/wiki/Gravitational_lens))
- **Strong Lensing by Galaxies**. "Strong lensing is a powerful tool to address three major astrophysical issues: understanding the spatial distribution of mass at kpc and sub-kpc scale, where baryons and dark matter interact to shape galaxies as we see them; determining the overall geometry, content, and kinematics of the universe; studying distant galaxies, black holes, and active nuclei that are too small or too faint to be resolved or detected with current instrumentation." ([arXiv:1003.5567](https://arxiv.org/abs/1003.5567))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Gravitational lensing - intro]]
- [[Light deflection]]
- [[Strong vs weak lensing]]
- [[Astrophysics_of_Galaxies_MOC]]
- [[Observational_Cosmology_MOC]]

