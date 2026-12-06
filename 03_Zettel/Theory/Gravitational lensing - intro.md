---
layout: "default"
title: "Gravitational lensing - intro"
---
**gravitational lensing** is the bending of light by gravity, predicted by GR and observed routinely. it makes massive foreground objects act as **gravitational lenses** that distort and magnify background sources. central tool of modern cosmology, dark-matter mapping, and galaxy formation.

## definition

Wikipedia ([Gravitational lens](https://en.wikipedia.org/wiki/Gravitational_lens)): a gravitational lens is matter, such as a cluster of galaxies or a point particle, that bends light from a distant source as it travels toward an observer; "The amount of gravitational lensing is described by Albert Einstein's general theory of relativity."

the professor's framing (course notes, Section 2, "Deviations from homogeneity: the gravitational lensing", p. 2.1): the Robertson-Walker metric holds only on scales above about 100 Mpc; lensing comes "from deformations of the space-time metrics due to the inhomogeneities of the gravitational field induced by cosmic structures". it is at once a test of GR, "a unique instrument for studying the gravitational matter (baryons + dark matter) distribution", which bypasses the bias problem of galaxy tracers, and a way to constrain cosmological parameters, in particular $\Lambda$.

the course programme for this chapter: point-like and isothermal lenses, lens potentials, Einstein radius, cross-sections, time lags, caustics, cluster masses, $H_0$, $\Lambda$ from lensing statistics, micro- and weak lensing, mass maps. each has its own note (see the map below).

## the basic physics

light bending by mass $M$ at impact parameter $b$ (Einstein 1915):
$$\Delta\phi = \frac{4GM}{c^2 b}$$

twice the Newtonian-expected value due to gravitational time dilation + spatial curvature contributing equally. see [[Light deflection]] for the course derivation ([2.0]-[2.5]).

for an extended mass distribution at distance $d_L$ from observer + $d_{LS}$ from source, with angular separation $\beta$ (true source position) and $\theta$ (apparent image position), the lens equation:
$$\beta = \theta - \alpha(\theta)$$
with $\alpha(\theta)$ the (reduced) deflection angle due to all the mass. see [[Lens equation and Einstein radius]].

the deflection does not depend on photon energy, so lensing is **achromatic** (notes p. 2.6; Enia Lesson 1, slide 32).

## map of the chapter

| topic | note | notes pages |
|---|---|---|
| deflection angle, Newton vs GR | [[Light deflection]] | 2.1-2.8 |
| lens equation, $\theta_E$, point lens | [[Lens equation and Einstein radius]] | 2.8-2.13 |
| magnification, $\mu(x)$ | [[Lensing magnification and the point-lens amplification]] | 2.13-2.15, 2.33 |
| potential, $\kappa$, $\gamma$ | [[Lensing potential, convergence and shear]] | 2.15-2.20 |
| critical curves, caustics | [[Critical curves and caustics]] | 2.20-2.23 |
| isothermal sphere | [[Singular isothermal sphere lens]] | 2.26-2.28 |
| cluster masses | [[Cluster mass from lensing, X-rays and galaxy dynamics]] | 2.24-2.29 |
| gravitational telescopes | [[Gravitational telescopes and IRAS F10214+4724]] | 2.29-2.31 |
| lensing statistics and $\Lambda$ | [[Strong lensing probability, cross-section and the cosmological constant]] | 2.31-2.36 |
| time delays and $H_0$ | [[Lensing time delays and H0]] | 2.36-2.39 |
| microlensing and MACHOs | [[Microlensing history from Einstein and Eddington to Paczynski 1986 and the dark matter surveys]] | 2.39-2.45 |
| weak lensing, cosmic shear | [[Weak lensing and cosmic shear]] | 2.45-2.47 |

## three lensing regimes

### strong lensing
mass concentration is high enough to produce **multiple images** of the same background source, possibly with **arcs** or **rings** ("Einstein ring" if perfectly aligned).

requires $\Sigma > \Sigma^\ast = \frac{c^2}{4\pi G}\frac{D_S}{D_D D_{DS}}$ (notes [2.11]). numerically $\Sigma^\ast \approx 0.35\ \text{g cm}^{-2}\,(D/1\,\text{Gpc})^{-1} = 3.5\ \text{kg m}^{-2}\,(D/1\,\text{Gpc})^{-1}$ with $D = D_D D_{DS}/D_S$ (my check), so a few kg/m$^2$ at typical galaxy distances. occurs in galaxy clusters + dense individual galaxies.

### weak lensing
mass distribution is **diffuse** + the deflection is small ($\Delta\theta \ll \theta_{\rm source}$). produces small **shape distortions** of background galaxies (~$1\%$ ellipticity changes), not multiple images.

statistical: average shape distortions over many galaxies map the mass distribution.

### micro-lensing
a single compact object (star, planet, dark-matter MACHO) crosses the line of sight to a background star. image splitting of order $10^{-3}$ arcsec cannot be resolved (notes [2.55]); one sees only a brightening, symmetric and achromatic, as the lens transits.

## the deflection in cosmology

a photon travelling through cosmic structure on its way from a source at $d_S$ to the observer is **continuously deflected** by intervening matter. the **convergence** $\kappa$ of light bundles encodes the matter distribution.

the notes make the point with "the Universe at large as a lens" (pp. 2.10-2.11): the mean projected density out to the Hubble radius is of the same order as $\Sigma^\ast$ for $D = c/H_0$ (about 0.1 g cm$^{-2}$, [2.12b]), so lensing by the whole universe is not negligible. the notes connect this to the turnover of the angular size-redshift relation near $z \sim 1$ ([[Angular diameter distance]]).

modern cosmological weak lensing surveys (DES, KiDS, HSC, Euclid) measure $\kappa$ statistics and constrain $\Omega_m, \sigma_8$, dark energy.

## the EHT image of M87 + Sgr A$^\star$

a special case: photon orbits around a black hole. the **photon sphere** at $r = 3GM$ produces a **bright ring** in EHT images (M87 in 2019, Sgr A$^\star$ in 2022). photons can complete one or more orbits before escaping, giving a sharp ring around the BH shadow. this is outside the weak-field approximation ($\lvert\Phi\rvert \ll c^2$) used in the whole course chapter.

see [[Photon sphere]].

## historical milestones

- **1784-1804**: Michell and Laplace consider light slowed by a star's gravity; Cavendish and Soldner compute a Newtonian deflection of about $0.87''$ for the Sun (Enia Lesson 1, slide 5; notes p. 2.3 gives Soldner 1804, Enia 1802).
- **1911**: Einstein, with the equivalence principle only, gets the Newtonian half value; eclipse expeditions of 1912 (Brazil) and 1914 (Crimea) fail (notes footnote 1).
- **1915**: Einstein predicts $\Delta\phi = 4GM/(c^2 b)$.
- **1919**: Eddington's solar eclipse expedition measures $1.60'' \pm 0.31''$ at Príncipe (Enia Lesson 1, slide 7), confirms GR.
- **1924, 1936**: Chwolson and Einstein describe rings (Mandl had asked Einstein about them); Einstein thinks them unobservable.
- **1937**: Zwicky: galaxies as lenses, as a test of GR and as telescopes; lensing probability of order 1% for distant sources.
- **1964**: Refsdal: multiple images, magnifications, time delays, $H_0$ and lensed supernovae.
- **1979**: first lensed quasar, Q0957+561 (twin quasar, Walsh, Carswell and Weymann).
- **1985**: first Einstein cross, Q2237+0305 (Huchra et al.).
- **1986-1987**: discovery of arcs in clusters (Abell 370; Lynds and Petrosian 1986, Soucail et al. 1987).
- **1988**: first Einstein ring.
- **1990**: first systematic weak lensing detection, Abell 1689 (Enia Lesson 1, slide 14).
- **1993**: first microlensing events (MACHO: Alcock et al.; EROS: Aubourg et al.).
- **2000s**: SLACS and other systematic optical surveys; **2010s**: lensed dusty galaxies from Herschel, followed by ALMA.
- **2014-2016**: dark-energy weak-lensing surveys (DES) begin precision cosmology.
- **2019**: EHT image of M87.

## worked example

the Sun deflects starlight by $\hat\alpha = 4GM_\odot/(c^2R_\odot) = 1.75''$. Newton's theory gives half of this ($0.87''$, notes p. 2.3), which is what Eddington's 1919 eclipse tested.

## figures

![obscos_enia_l1_s12.png](../../assets/images/obscos_enia_l1_s12.png)
*Q2237+0305, the first Einstein cross (Huchra et al. 1985): four images of a background quasar around a foreground galaxy (A. Enia, Lesson 1, slide 12; images ESA/Hubble and NASA).*

## what the professor stresses

- lensing as model-independent probe of total mass, bypassing galaxy bias (pp. 2.1, 2.45).
- achromaticity as the signature of gravitational lensing (p. 2.6).
- quasars (1962-63) made lensing observable: distant, point-like, bright (p. 2.5).
- the four arguments that Q0957+561 is one quasar: same spectra, frequency-independent flux ratio, a lens galaxy between the images, matching VLBI knots (p. 2.5).
- the list of cosmological applications (p. 2.24): cluster mass maps, gravitational telescopes, $\Omega_\Lambda$ from lensed fractions, $H_0$ from delays, MACHOs, quasar variability, weak lensing and LSS.

likely oral questions:
- *what is gravitational lensing and why is it useful in cosmology?* GR deflection; measures total mass without bias; gives $H_0$, $\Omega_\Lambda$, $\sigma_8$.
- *strong, weak, micro: what separates them?* $\Sigma$ versus $\Sigma^\ast$, and whether images are resolved.
- *why is lensing achromatic?* the null geodesic does not depend on photon energy ([2.1]-[2.2]).

## where it goes wrong

- lensing conserves surface brightness. it magnifies by enlarging the image.
- the deflection is achromatic. a lens that changes colour is not gravitational (but differential magnification of an extended source can change the integrated colour).
- the course formulae assume the weak field and a thin lens; they do not apply near a black hole.

## see also

- [[Strong vs weak lensing]]
- [[Lensing as a cosmological probe]]
- [[Light deflection]]
- [[Lens equation and Einstein radius]]
- [[Photon sphere]]
- [[Schwarzschild metric]]
- [[Cosmic_inventory_dark_matter]]
- [[Photon trajectories and impact parameter]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes (Franceschini/Rodighiero), Section 2, pp. 2.1-2.6, 2.10-2.11, 2.24, 2.40.
- A. Enia, Lesson 1 (lensing theory), slides 4-19, 32.
- Wikipedia, [Gravitational lens](https://en.wikipedia.org/wiki/Gravitational_lens).
- Narayan R., Bartelmann M., *Lectures on Gravitational Lensing*, [arXiv:astro-ph/9606001](https://arxiv.org/abs/astro-ph/9606001).
- Walsh D., Carswell R. F., Weymann R. J. 1979, Nature 279, 381; Refsdal S. 1964, MNRAS 128, 307.

## changes 2026-11-29

- added course framing, chapter map, figure, sources; replaced the loose "$\Sigma_{\rm crit} \sim 2.5$ kg/m$^2$" with the scaling $3.5\,(D/\text{Gpc})^{-1}$ kg/m$^2$ (my check); added the Príncipe value from the slides.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Gravitational lens|500](https://commons.wikimedia.org/wiki/Special:FilePath/A_Horseshoe_Einstein_Ring_from_Hubble.JPG?width=600)
*Lead figure of the Wikipedia article Gravitational lens* ([Commons file page](https://commons.wikimedia.org/wiki/File:A_Horseshoe_Einstein_Ring_from_Hubble.JPG), Lensshoe_hubble.jpg: ESA/Hubble & NASA derivative work: Bulwersator (talk), Public domain, as used on the Wikipedia article [Gravitational lens](https://en.wikipedia.org/wiki/Gravitational_lens))

- **Gravitational lens**. "A gravitational lens is matter, such as a cluster of galaxies or a point particle, in sufficient quantity and density to bend light noticeably from a distant source as it travels toward an observer. The amount of gravitational lensing is described by Albert Einstein's general theory of relativity." ([Wikipedia](https://en.wikipedia.org/wiki/Gravitational_lens))
- **Strong Lensing by Galaxies**. "Strong lensing is a powerful tool to address three major astrophysical issues: understanding the spatial distribution of mass at kpc and sub-kpc scale, where baryons and dark matter interact to shape galaxies as we see them; determining the overall geometry, content, and kinematics of the universe; studying distant galaxies, black holes, and active nuclei that are too small or too faint to be resolved or detected with current instrumentation." ([arXiv:1003.5567](https://arxiv.org/abs/1003.5567))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Observational_Cosmology_MOC]]
