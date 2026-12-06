---
layout: "default"
title: "Protocluster detection techniques"
---
**protoclusters** are the unvirialised high-redshift ($z \gtrsim 2$) progenitors of today's galaxy clusters ($M_{z=0} \gtrsim 10^{14}\,M_\odot$), spread over $10-30$ comoving Mpc and detected via galaxy overdensities, biased tracers, sub-mm starbursts, and IGM tomography rather than X-ray or SZ emission.

## definition

Wikipedia ([Galaxy cluster](https://en.wikipedia.org/wiki/Galaxy_cluster)): a protocluster is a high-redshift overdense region of galaxies and dark matter that has not yet virialised but will gravitationally collapse into a bound galaxy cluster by the present epoch ($z = 0$).

the professor (Protocluster Lecture 1, `O.C. Protocluster - lecture 1.pdf`, slides 1-42; Lecture 2, `O.C. Protocluster -lecture 2.pdf`, slides 1-92; Overzier 2016; Chiang et al. 2013, 2017): in AY 2024/2025 protoclusters replace original Section 7 (primordial universe). Traditional cluster finders (X-ray, SZ, red sequence) fail above $z \sim 2$ for both technical ($(1+z)^{-4}$ surface-brightness dimming) and astrophysical reasons (no hot virialised ICM yet, and the universe at $z = 2.5$ is only $\sim 2.6$ Gyr old, leaving little time to build a red sequence).

![obscos_deck_ch7a_s12.png](../../assets/images/obscos_deck_ch7a_s12.png)
*Summary of why classical cluster searches (X-ray, SZ, red sequence, photo-$z$) struggle at $z \gtrsim 2$, alongside Wang et al. (2016/2018) at $z=2.5$ and Muldrew et al. (2015) showing a $10^{14.8}\,h^{-1}\,M_\odot$ cluster collapsing from $\sim 30\,h^{-1}$ Mpc at $z=2$ to a compact core at $z=0$ (Protocluster Lecture 1, slide 12).*

## relating galaxy overdensity to descendant mass

from a measured galaxy overdensity $\delta_g = (\rho_g - \bar\rho_g)/\bar\rho_g$ in a comoving volume $V$ using tracers of linear bias $b$, the estimated $z = 0$ cluster mass is
$$M_{z=0} = \bar\rho_{m,0}\,V\left(1 + \frac{\delta_g}{b}\right)$$
with $\bar\rho_{m,0} \approx 4.0\times 10^{10}\,M_\odot\,\text{Mpc}^{-3}$ (Planck18, my check), a $(15\,\text{Mpc})^3$ volume with $\delta_m = \delta_g/b \approx 1$ collapses to $M_{z=0} \approx 2.7\times 10^{14}\,M_\odot$ (my check). Simulations (Chiang et al. 2013; Muldrew et al. 2015; Lovell et al. 2018) calibrate $M_{z=0}$ against $\delta_g$ across $z = 2-5$, showing a trade-off: higher $\delta_g$ thresholds give lower contamination (higher purity) at the cost of higher incompleteness.

![obscos_deck_ch7b_s06.png](../../assets/images/obscos_deck_ch7b_s06.png)
*Simulated relation between present-day descendant cluster mass $\log(M_{z=0}/M_\odot)$ and galaxy overdensity $\delta_{\rm gal}$ at $z = 2.1, 3.1, 4.0, 5.0$ (Lovell+18, Chiang+13, Muldrew+15, Wang+21; Protocluster Lecture 2, slide 6).*

## the six observational detection techniques

1. **biased tracers (HzRGs and QSOs):** targeted imaging around high-$z$ radio galaxies and luminous quasars that sit in massive halos. Canonical example: the Spiderweb Galaxy (MRC 1138-262 at $z = 2.16$). High hit rate, but biased toward AGN-hosting environments.
2. **narrow-band Lyman-$\alpha$ emitter (LAE) overdensities:** narrow-band filters ($\Delta\lambda \sim 50-100\,\text{Å}$) tuned to $1216(1+z)\,\text{Å}$ isolate thin redshift slices ($\Delta z \sim 0.05$), beating projection noise. Example: SSA22 at $z = 3.09$ ($\delta \sim 3-6$). Misses dusty and quiescent members.
3. **broadband LBG and photo-$z$ overdensities:** wide-field surveys (COSMOS, VIPERS, VUDS; e.g. PClJ0227-0421 at $z = 3.3$, Lemaux et al. 2014; Hyperion at $z = 2.45$). Less biased, but photo-$z$ errors ($\Delta z \sim 0.1-0.3$) dilute overdensity contrast.
4. **sub-mm / IR dusty starburst overdensities:** Herschel/Planck cold spots followed up with ALMA/SCUBA-2 exploit the negative $K$-correction in the sub-mm. Example: SPT2349-56 at $z = 4.3$ ($\ge 14$ dusty galaxies inside $\sim 130$ kpc).
5. **Lyman-$\alpha$ tomography (IGM absorption):** 3D maps of neutral H absorption against dense background galaxies (CLAMATO, LATIS at $z \sim 2.3-2.5$) trace the dark-matter potential directly without galaxy-bias dependence.
6. **spectroscopic and IFU confirmation:** multi-object spectroscopy (VLT/VIMOS, Keck, JWST/NIRSpec) and IFUs (MUSE, KCWI) confirm physical association ($\Delta v \lesssim 1000$ km/s); JWST now confirms protoclusters out to $z = 7-10$.

## what the professor stresses

- why X-ray, SZ, and red-sequence methods fail at $z > 2$ (Lecture 1, slide 12; Lecture 2, slide 4).
- the reversal (or flattening) of the star-formation-density relation at high $z$: unlike local clusters (quenched red sequence), high-$z$ protoclusters are sites of intense star formation contributing $20\%-50\%$ of cosmic SFRD at $z > 2$ (Lecture 1, slides 7-9; Chiang et al. 2017).
- the purity vs completeness trade-off when selecting by $\delta_{\rm gal}$ and the necessity of large spectroscopic surveys (VIPERS, VUDS) or Ly$\alpha$ tomography (Lecture 2, slides 6, 20-24).

## likely oral questions

- *why can we not find protoclusters at $z = 4$ with X-rays or SZ?* surface-brightness dimming $(1+z)^{-4}$ kills X-ray flux, and more fundamentally the protocluster is not yet virialised so it lacks a shock-heated $10^7-10^8$ K ICM needed for both X-ray bremsstrahlung and thermal SZ.
- *why is narrow-band LAE selection better than broadband photo-$z$ for contrast, and what is its bias?* narrow-band filters slice $\Delta z \sim 0.05$ instead of $\sim 0.2$, minimising foreground/background projection dilution, but LAEs miss dusty star-forming galaxies and quiescent members.

## where it goes wrong

- assuming a $z = 3$ protocluster is $1-2$ Mpc across like Coma; its Lagrangian footprint is $10-30$ comoving Mpc (Muldrew et al. 2015).
- claiming a photo-$z$ overdensity is a confirmed protocluster without spectroscopic redshift confirmation.

## sources

- Protocluster Lecture 1 (`O.C. Protocluster - lecture 1.pdf`, slides 1-42) and Lecture 2 (`O.C. Protocluster -lecture 2.pdf`, slides 1-92)
- Overzier 2016, A&ARv 24, 14, [arXiv:1610.05201](https://arxiv.org/abs/1610.05201)
- Chiang, Overzier & Gebhardt 2013, ApJ 779, 127, [arXiv:1310.2938](https://arxiv.org/abs/1310.2938)
- Chiang et al. 2017, ApJL 844, L23, [arXiv:1705.01634](https://arxiv.org/abs/1705.01634)
- Wikipedia, [Galaxy cluster](https://en.wikipedia.org/wiki/Galaxy_cluster)

## changes 2026-11-29

- enriched from Protocluster Lectures 1 and 2, embedded slides 12 (L1) and 6 (L2), added descendant-mass formula, verified Overzier 2016 and Chiang 2013/2017 arXiv IDs, Wikipedia definition, what the professor stresses, and oral questions.

## see also

- [[Spherical collapse]]
- [[Press-Schechter formalism]]
- [[Cosmic star formation history]]
- [[High-redshift galaxy selection and Lyman break technique]]
- [[Cosmic dawn and high-redshift galaxies with JWST]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Galaxy cluster|500](https://commons.wikimedia.org/wiki/Special:FilePath/BoRG-58.jpg?width=600)
*Lead figure of the Wikipedia article Galaxy cluster* ([Commons file page](https://commons.wikimedia.org/wiki/File:BoRG-58.jpg), NASA, ESA, M. Trenti (University of Cambridge, UK and University of Colorado, Boulder, USA), L. Bradley (STScI), and the, CC BY 3.0, as used on the Wikipedia article [Galaxy cluster](https://en.wikipedia.org/wiki/Galaxy_cluster))

- **Galaxy cluster**. "A galaxy cluster, or a cluster of galaxies, is a structure that consists of anywhere from hundreds to thousands of galaxies that are bound together by gravity, with typical masses ranging from 1014 to 1015 solar masses (M☉). Clusters consist of galaxies, heated gas, and dark matter. They are the biggest known gravitationally bound structures in the universe." ([Wikipedia](https://en.wikipedia.org/wiki/Galaxy_cluster))
- **The realm of the galaxy protoclusters**. "The study of galaxy protoclusters is beginning to fill in unknown details of the important phase of the assembly of clusters and cluster galaxies. This review describes the current status of this field and highlights promising recent findings related to galaxy formation in the densest regions of the early universe." ([arXiv:1610.05201](https://arxiv.org/abs/1610.05201))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Observational_Cosmology_MOC]]
