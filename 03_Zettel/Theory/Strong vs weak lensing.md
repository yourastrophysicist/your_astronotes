---
layout: "default"
title: "Strong vs weak lensing"
---
**strong lensing** produces multiple images, arcs, or rings. **weak lensing** produces tiny ($\sim 1\%$) shape distortions of background galaxies. each gives different cosmological information.

## definition

Wikipedia: "Strong gravitational lensing is a gravitational lensing effect that is strong enough to produce multiple images", arcs or rings ([Strong gravitational lensing](https://en.wikipedia.org/wiki/Strong_gravitational_lensing)); "weak gravitational lensing is a technique to map the mass distribution of astronomical objects" ([Weak gravitational lensing](https://en.wikipedia.org/wiki/Weak_gravitational_lensing)).

the professor's framing: "Lenses for which $\Sigma > \Sigma^\ast$ are said to be strong lenses and typically produce multiple images of a source. Weak lenses make the opposite case" (course notes p. 2.10). in terms of convergence, weak lensing is $\kappa < 1$, a one-to-one map that only stretches shapes; a strong extended lens gives an odd number of images, typically 3 or 5, a point lens exactly 2 (p. 2.20). Enia's "zero order definition": strong if multiple images are generated, weak if not (Lesson 2, slide 55).

## where the dividing line comes from

course derivation, [2.9bis]-[2.11]:

1. uniform sheet $\Sigma = $ const, so $M(<\xi) = \pi\xi^2\Sigma$ and $\hat\alpha = 4GM/(c^2\xi) = 4\pi G\Sigma\xi/c^2$.
2. with $\xi = D_D\theta$ and $\alpha = \hat\alpha D_{DS}/D_S$: $\alpha(\theta) = \frac{4\pi G\Sigma}{c^2}D\,\theta$, $D = D_D D_{DS}/D_S$ ([2.10]).
3. $\alpha = \theta$ for every $\theta$ (all rays focused on the observer, $\beta = 0$, the "perfect lens") when $\Sigma = \Sigma^\ast = \frac{c^2}{4\pi G D}$ ([2.11]).
4. a lens denser than this somewhere can fold the map: multiple images. below it everywhere, the map stays one-to-one.

so $\kappa = \Sigma/\Sigma^\ast$ is the single number that decides the regime ([[Lensing potential, convergence and shear]]).

## strong lensing

### the regime
mass concentration high enough that surface mass density exceeds the **critical surface density**:
$$\Sigma_{\rm crit} = \frac{c^2}{4\pi G}\frac{d_S}{d_L\,d_{LS}}$$

at galaxy + cluster scales, $\Sigma_{\rm crit} \sim 2$ kg/m$^2$ (more precisely $3.5\,(D/1\,\text{Gpc})^{-1}$ kg/m$^2$ with $D = d_Ld_{LS}/d_S$, my check). galaxy clusters routinely exceed this in their central regions: $10^{14}\,M_\odot$ within 350 kpc already reaches it (notes p. 2.25).

### the observables
- **multiple images** of a background source.
- **giant arcs** (extended shape distortions of a background galaxy).
- **Einstein rings** (perfect alignment of source-lens-observer; rare).
- **time delays** between multiple images (from differing path lengths). used for $H_0$ measurement.

### what it teaches

- **lens mass profile**: locations + flux ratios of multiple images constrain the mass distribution within the lens.
- **dark matter mapping**: total lens mass = stellar + dark matter; subtract stellar from light distribution to get dark.
- **time-delay $H_0$**: independent of distance ladder. $H_0$ to $\sim 5\%$ precision (TDCOSMO, H0LiCOW).

### canonical examples

- **galaxy-galaxy lensing** (SLACS): foreground elliptical galaxies lensing background galaxies. ~ Einstein-ring shape gives lens mass within Einstein radius.
- **cluster lensing** (Abell 370, Bullet Cluster): multiple arcs + dark matter mapping.
- **lensed quasars** (Q0957, RXJ1131): twin/quad images, time delays measured.

## weak lensing

### the regime
foreground mass is **diffuse**. deflection $\Delta\theta$ is small compared to the source's angular size. so the source isn't multiply imaged, just slightly **sheared** in shape.

### the observables
**shape distortions** ($\sim 1\%$) of background galaxies. statistical: average over **many** galaxies to measure the **shear field** $\gamma(\theta)$ on the sky.

### what it teaches

- **mass-sheet** at each line of sight: integrated mass projected onto the sky.
- **two-point correlation** of $\gamma$: encodes the matter power spectrum.
- **dark-matter distribution** in clusters and large-scale structure.
- **cosmological parameters** $\Omega_m$, $\sigma_8$ from weak lensing tomography (DES, KiDS, HSC).

### key surveys

- **DES** (Dark Energy Survey): $\sim 5000$ deg$^2$, $z = 0$ to $1.5$, $\sim 100$ million galaxies.
- **KiDS** (Kilo-Degree Survey): $\sim 1500$ deg$^2$, similar scope.
- **HSC** (Hyper Suprime-Cam Survey): $\sim 1000$ deg$^2$ at $z$ to $\sim 1.5$.
- **Euclid** (launched July 2023): weak lensing over about half the sky (notes p. 2.47), not literally all-sky.
- **LSST** (Vera Rubin, soon): tens of billions of galaxies.

## comparison

| feature | strong | weak |
|---|---|---|
| mass needed | high concentration | diffuse |
| observables | multiple images, arcs, rings | shape distortions |
| number of sources | tens per lens | millions in survey |
| info per measurement | local mass profile | statistical |
| science | dark matter in lenses, $H_0$ | cosmological parameters, $\sigma_8$, $\Omega_m$ |

both are essential complementary probes.

## figures

![obscos_enia_l2_s56.png](../../assets/images/obscos_enia_l2_s56.png)
*Weak lensing in a cartoon: light from background galaxies crossing foreground mass; unlensed versus lensed galaxy shapes, with and without intrinsic shape noise, show the small coherent alignment that survives only in averages (A. Enia, Lesson 2, slide 56, figure from Wikipedia).*

## what the professor stresses

- the dividing line is $\Sigma^\ast$, derived from the uniform "perfect lens" ([2.11], p. 2.10).
- weak: one-to-one map, stretching and modest amplification, same number of images (p. 2.20).
- strong: odd number of images for extended lenses, two for a point lens (p. 2.20).
- cluster lensing combines both: strong in the core, weak outside (p. 2.26).

likely oral questions:
- *define strong and weak lensing quantitatively.* $\kappa = \Sigma/\Sigma^\ast$ above or below 1 (somewhere in the lens).
- *derive $\Sigma^\ast$.* uniform sheet, $\alpha = \theta$ for all $\theta$.
- *what does each regime measure?* strong: mass inside $\theta_E$, $H_0$ from delays; weak: mass maps and $P_\kappa$, $\sigma_8$, $\Omega_m$.

## where it goes wrong

- $\kappa > 1$ is sufficient for multiple images but strong lensing is a property of the source position too: a source outside the caustics gets one image even behind a strong lens.
- $\Sigma^\ast$ depends on the source redshift through $D$; the same cluster is "stronger" for more distant sources.

## sources

- course notes, Section 2, pp. 2.9-2.11 ([2.9bis]-[2.12b]), 2.19-2.20, 2.25-2.26, 2.45-2.47.
- A. Enia, Lesson 1, slide 44; Lesson 2, slides 55-56.
- Wikipedia, [Strong gravitational lensing](https://en.wikipedia.org/wiki/Strong_gravitational_lensing); [Weak gravitational lensing](https://en.wikipedia.org/wiki/Weak_gravitational_lensing).
- Bartelmann M., Schneider P. 2001, [arXiv:astro-ph/9912508](https://arxiv.org/abs/astro-ph/9912508).

## see also

- [[Gravitational lensing - intro]]
- [[Weak lensing and cosmic shear]]
- [[Critical curves and caustics]]
- [[Lensing potential, convergence and shear]]
- [[Lensing as a cosmological probe]]
- [[Light deflection]]
- [[Cosmic_inventory_dark_matter]]
- 03_Zettel/Theory/Cosmological distances
- [[ΛCDM current parameters]]
- [[Hubble law]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- added definition, $\Sigma^\ast$ derivation, figure, exam section; Euclid "launching 2023, all-sky" corrected to launched July 2023, about half the sky; the plain-text intro reference made a working link.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Weak gravitational lensing|500](https://commons.wikimedia.org/wiki/Special:FilePath/A_Horseshoe_Einstein_Ring_from_Hubble.JPG?width=600)
*Lead figure of the Wikipedia article Weak gravitational lensing* ([Commons file page](https://commons.wikimedia.org/wiki/File:A_Horseshoe_Einstein_Ring_from_Hubble.JPG), Lensshoe_hubble.jpg: ESA/Hubble & NASA derivative work: Bulwersator (talk), Public domain, as used on the Wikipedia article [Weak gravitational lensing](https://en.wikipedia.org/wiki/Weak_gravitational_lensing))

- **Weak gravitational lensing**. "In astronomy, weak gravitational lensing is a technique to map the mass distribution of astronomical objects. As predicted by general relativity, the presence of any mass bends the path of light passing near it, producing gravitational lensing. This effect rarely produces the giant arcs and multiple images associated with strong gravitational lensing." ([Wikipedia](https://en.wikipedia.org/wiki/Weak_gravitational_lensing))
- **Weak Gravitational Lensing**. "We review theory and applications of weak gravitational lensing. After summarising Friedmann-Lemaitre cosmological models, we present the formalism of gravitational lensing and light propagation in arbitrary space-times. We discuss how weak-lensing effects can be measured." ([arXiv:astro-ph/9912508](https://arxiv.org/abs/astro-ph/9912508))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Gravitational lensing - intro]]
- [[Lensing as a cosmological probe]]
- [[Observational_Cosmology_MOC]]

