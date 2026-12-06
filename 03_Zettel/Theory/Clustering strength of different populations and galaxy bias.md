---
layout: "default"
title: "Clustering strength of different populations and galaxy bias"
---
different tracers of the large-scale structure cluster with the same slope $\gamma \simeq 1.8$ but very different **correlation lengths** $r_0$: galaxies about $5\,h^{-1}$ Mpc, quasars about $10\,h^{-1}$ Mpc, Abell clusters about $25\,h^{-1}$ Mpc. the rarer and more massive the object, the stronger it clusters. **galaxy bias** $b$ is the factor that relates the clustering of a tracer to that of the underlying mass.

## definition

Wikipedia has no article on cosmological galaxy bias (checked: "Bias (cosmology)" returns 404), so the definition is the professor's.

notes §1.4, p. 1.47 to 1.48: bias concerns "how well the different tracers of the large scale structure provide a correct view of it". in the linear case

$$b \equiv \frac{\delta_{gal}}{\delta_{mass}}, \qquad \xi_{gal}(r) = b^2\,\xi_{mass}(r), \qquad \Delta^2_{gal}(k) = b^2\,\Delta^2_{mass}(k), \qquad \sigma^2_{gal} = b^2\,\sigma^2_{mass}$$

the shape of the correlation function is the same, only the amplitude changes. "different tracers of the large-scale structure will have different values of the bias parameter": red optical galaxies typically $b > 1$, IRAS galaxies $b < 1$.

## the observations

| population | $r_0$ ($h^{-1}$ Mpc) | range | source |
|---|---|---|---|
| galaxies | $\simeq 5$ | $0.1 < r < 10$ | notes [1.11] |
| low-$z$ quasars | $\simeq 10$ | | notes p. 1.14 |
| Abell clusters ($\ge 65$ members within $1.5\,h^{-1}$ Mpc) | $\simeq 25$ | $5 < r < 100$ | notes p. 1.14 |
| rich clusters | $\simeq 50$ | | notes p. 1.14 |

the slope stays $\gamma \simeq 1.8$ for clusters: $\xi_c(r) = (r/r_{0c})^{-\gamma}$. $r_0$ grows with cluster richness. inside the galaxy population, brighter and redder galaxies cluster more (SDSS, notes Fig. 5).

## the explanation: hierarchical clustering and biasing

notes §1.1.4, p. 1.14 to 1.15, following Kaiser (1984):

1. **hierarchy.** luminous sources form inside dark-matter halos. galaxies, groups, poor clusters, rich clusters correspond to "increasingly higher and rarer peaks in the density field".
2. **peaks form first.** the highest peaks collapse first, on the free-fall time $t_{ff} \sim (G\rho)^{-1/2}$, shorter for denser regions.
3. **older means more correlated.** structures that started to interact gravitationally earlier have a higher correlation strength than those that separated from the background later.
4. **thresholding.** slide 60 shows the picture: a Gaussian field with long and short waves; objects form only where the field exceeds a threshold $\rho_\ast$. the regions above threshold sit preferentially on the crests of the long waves, so they are more clustered than the field itself. for rare peaks the effect is larger: $b$ grows with peak height.

![obscos_deck_ch1_s60.png](../../assets/images/obscos_deck_ch1_s60.png)
*"Clustering of different structures": more massive systems cluster more strongly because they are higher, rarer peaks of the density field. the sketch shows a fluctuating density field with mean $\langle\rho\rangle$ and a threshold $\rho_\ast$; only the shaded peaks above $\rho_\ast$ form objects, and they cluster on the long-wavelength crests (Rodighiero slides, Chapter 1, slide 60).*

## evolution with redshift

notes §1.1.6, p. 1.19 to 1.22. at high $z$ one measures $w(\theta)$ and converts to $r_0$ with the cosmological [[Limber equation]] [1.12]. the usual parametrisation in comoving units is

$$\boxed{\,\xi(r_c, z) = \left(\frac{r_c}{r_0}\right)^{-\gamma}(1+z)^{\gamma - (3 + \epsilon)}\,} \qquad [1.15]$$

derivation of the three cases (my reconstruction of the notes' statements):
1. **stable clustering, $\epsilon = 0$.** clustering is fixed in proper coordinates. $r_c = (1+z)\,r_{prop}$, so $\xi(r_{prop}) = (r_c/(1+z)r_0)^{-\gamma}$ at fixed proper $\xi$ gives a factor $(1+z)^{\gamma}$; the $(1+z)^{-3}$ comes from the mean density of the background growing as $(1+z)^3$ while the excess number of neighbours is fixed. result $(1+z)^{\gamma-3}$.
2. **comoving clustering, $\epsilon = \gamma - 3$.** exponent zero: the pattern simply expands with the universe, $\xi$ is constant at fixed comoving $r_c$.
3. **linear growth, $\epsilon = \gamma - 1$.** exponent $-2$: $\xi \propto (1+z)^{-2} = D^2(z)$ in Einstein-de Sitter, where $D \propto a$. the most physically motivated case.

observations:
- optical quasars (Ross et al. 2009, notes Fig. 10, slide 34): $r_0$ roughly stable at $z < 1.5$, close to $10\,h^{-1}$ Mpc in the notes, increasing at $z > 1.5$. the full DR5 sample of 30 239 quasars gives $r_0 = 5.45^{+0.35}_{-0.45}\,h^{-1}$ Mpc with $\gamma = 1.90$ over $0.3 < z < 2.2$ (paper abstract).
- many populations (Farrah et al. 2006, notes Fig. 11, slide 35): compare $r_0(z)$ with the lines of constant halo mass. at fixed mass, halo $r_0$ decreases with $z$; equivalently, at fixed $r_0$, the host mass is larger at lower $z$. Farrah et al. find $r_0 = 14.4 \pm 2.0\,h^{-1}$ Mpc for massive infrared-luminous galaxies at $2 < z < 3$, consistent with halos of about $6 \times 10^{13}\,M_\odot$.

![obscos_deck_ch1_s34.png](../../assets/images/obscos_deck_ch1_s34.png)
*Comoving correlation length of optical quasars against redshift from several surveys (SDSS DR5, SDSS photo-z, DEEP2, XMM-COSMOS, CDF-N/S, 2dF): roughly constant around $r_0 \sim 7$ to $10\,h^{-1}$ Mpc at $z < 1.5$, rising beyond. Fig. 10 of the notes, from Ross et al. 2009 (Rodighiero slides, Chapter 1, slide 34).*

![obscos_deck_ch1_s35.png](../../assets/images/obscos_deck_ch1_s35.png)
*$r_0$ against $z$ for B3 and B2 samples, LBGs, $L^\ast$ galaxies, EROs, clusters, SMGs, radio AGN and QSOs. grey lines: halos of fixed mass ($10^{12}$, $10^{13}$, $10^{14}\,M_\odot$); shaded bands: evolution of the B3 and B2 clustering under the stable and linear models of [1.15]. Fig. 11 of the notes, from Farrah et al. 2006 (Rodighiero slides, Chapter 1, slide 35).*

## worked numbers

ratio of amplitudes at fixed $r$, same $\gamma$ (my check): $\xi_c/\xi_g = (r_{0c}/r_{0g})^\gamma = (25/5)^{1.8} \approx 18$. if both trace the same mass, $b_c/b_g = \sqrt{18} \approx 4.3$.

linear growth between $z = 1$ and $z = 0$ in EdS (my check): $\xi$ grows by $(1+1)^2 = 4$; at fixed comoving $r$ and $\gamma = 1.8$, $r_0$ grows by $4^{1/1.8} \approx 2.2$.

## where it goes wrong

- reading a large $r_0$ as "more mass in clusters". $r_0$ measures how the objects are placed relative to each other, which depends on host halo mass and rarity, not on the total mass.
- assuming one bias for all galaxies. it depends on luminosity, colour, type and redshift.
- assuming the high-$z$ $r_0$ of a population evolves into the same population today. the [1.15] models are "qualitative indicators of possible evolution scenarios rather than realistic clustering models" (notes p. 1.22). objects can change class.
- comparing $r_0$ values measured with different $\gamma$: $r_0$ and $\gamma$ are correlated in the fit.

## what the professor stresses

- clusters follow the same slope as galaxies with $r_0 \simeq 25\,h^{-1}$ Mpc, rich clusters up to $50\,h^{-1}$ Mpc, quasars intermediate (notes p. 1.14).
- the hierarchical clustering paradigm and Kaiser's (1984) explanation (notes p. 1.15, slide 21 video).
- the three evolution modes of [1.15] in red boxes (slide 36).
- the linear bias definition and its effect on $\xi$, $\Delta^2$, $\sigma^2$ (notes p. 1.48); ways out: lensing (Section 2) and peculiar velocities (Section 4).

likely oral questions:
1. *why do clusters cluster more than galaxies?* they are higher, rarer peaks; thresholding a Gaussian field enhances the correlation of the peaks (Kaiser 1984).
2. *what is linear bias and what does it do to $\xi$ and $P(k)$?* $b = \delta_g/\delta_m$; both are multiplied by $b^2$, shape unchanged.
3. *how do you get the halo mass of a high-$z$ population?* measure $w(\theta)$, Limber with $dN/dz$ to get $r_0$, compare with the $r_0(z)$ of halos of given mass.
4. *what are $\epsilon = 0$, $\gamma - 3$, $\gamma - 1$?* stable, comoving, linear growth.

## see also

- [[Large-scale structure of the present-day universe]]
- [[Spatial two-point correlation function and Landy-Szalay estimator]]
- [[Limber equation]]
- [[Redshift-space distortions]]
- [[Growth factor D(z)]]
- [[Press-Schechter halo mass function]]
- [[Galaxy clusters and overview of evolution]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 1, §1.1.4 p. 1.14 to 1.15, §1.1.6 p. 1.19 to 1.22 (PDF pages 46 to 47, 51 to 54), eq. [1.15], Figs. 5, 10, 11; §1.4 p. 1.47 to 1.48 (PDF 79 to 80).
- Rodighiero slides, Chapter 1, slides 21, 34 to 36, 60.
- Kaiser N. 1984, ApJ 284, L9 (pre-arXiv).
- Ross N. P. et al. 2009, ApJ 697, 1634, "Clustering of Low-Redshift ($z \le 2.2$) Quasars from the Sloan Digital Sky Survey", [arXiv:0903.3230](https://arxiv.org/abs/0903.3230).
- Farrah D. et al. 2006, ApJ 641, L17, "The spatial clustering of ultraluminous infrared galaxies over $1.5 < z < 3$", [arXiv:astro-ph/0603061](https://arxiv.org/abs/astro-ph/0603061).
- Waddington I. et al. 2007, MNRAS 381, 1437, "Clustering of galaxies at 3.6 microns in the Spitzer Wide-area Infrared Extragalactic legacy survey", [arXiv:0711.0843](https://arxiv.org/abs/0711.0843) (cited in the notes for [1.15]).
- Zehavi I. et al. 2011, ApJ 736, 59, [arXiv:1005.2413](https://arxiv.org/abs/1005.2413).
