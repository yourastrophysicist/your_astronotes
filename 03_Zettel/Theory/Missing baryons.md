---
layout: "default"
title: "Missing baryons"
---
the **missing baryons problem** refers to the historical discrepancy at $z = 0$ where directly observed stars, galactic gas, cluster ICM, and cool photoionised IGM accounted for only $\sim 40\%-50\%$ of the cosmological baryon density $\Omega_b h^2 = 0.0224$ fixed by BBN and the CMB, with the remaining half residing in the diffuse Warm-Hot Intergalactic Medium (WHIM).

## definition

Wikipedia ([Missing baryon problem](https://en.wikipedia.org/wiki/Missing_baryon_problem)): the missing baryon problem is an observed discrepancy between the amount of baryonic matter detected shortly after the Big Bang and that directly observed in the late universe, resolved by the detection of diffuse warm-hot gas in intergalactic filaments.

the professor (course notes, Section 9, Section 9.4, pp. 9.31-9.32): while the high-$z$ Ly$\alpha$ forest accounts for nearly all baryons at $z \sim 2-3$, gravitational structure formation shock-heats about half of the diffuse gas into $10^5-10^7$ K filaments by $z = 0$.

## the $z = 0$ baryon census

| reservoir | fraction of $\Omega_b$ | primary observable |
|---|---|---|
| stars and stellar remnants | $\sim 7\%$ | galaxy stellar mass function |
| cold ISM in galaxies (H I + H$_2$) | $\sim 2\%$ | 21 cm + CO surveys |
| hot intracluster medium (ICM, $T > 10^7$ K) | $\sim 4\%$ | X-ray bremsstrahlung, thermal SZ |
| cool photoionised IGM ($T \sim 10^4$ K) | $\sim 28\%-30\%$ | UV Ly$\alpha$ forest |
| **WHIM ($T \sim 10^5-10^7$ K) + CGM** | **$\sim 50\%-55\%$** | **X-ray O VII/O VIII, kSZ/tSZ, FRB dispersion** |

## how the WHIM was detected

predicted by hydrodynamic simulations (Cen & Ostriker 1999; Dave et al. 2001), the WHIM is too hot for H I Ly$\alpha$ absorption and too low-density for X-ray emission, so detection required four indirect probes:
1. **soft X-ray absorption lines (O VII, O VIII, Ne IX):** detected in deep XMM-Newton and Chandra spectra of bright background blazars (e.g. Nicastro et al. 2018).
2. **thermal and kinetic Sunyaev-Zel'dovich stacking:** stacking Planck/ACT CMB maps along pairs of massive galaxies and cosmic filaments detects the hot ionised electrons directly.
3. **UV circumgalactic absorption (O VI):** HST/COS surveys (COS-Halos) map warm-hot gas ($10^5-10^6$ K) expelled into $0.1-1$ Mpc galaxy halos by stellar and AGN feedback.
4. **Fast Radio Burst (FRB) dispersion measures (Macquart et al. 2020):** radio pulse arrival time scales as $\Delta t \propto \nu^{-2}\mathrm{DM}$ with $\mathrm{DM} = \int n_e\,dl/(1+z)$, counting *every* free electron along the line of sight regardless of temperature or density; localised FRBs recover $\Omega_b = 0.051^{+0.021}_{-0.025}$ ($h = 0.7$), closing the baryon budget in agreement with BBN and Planck.

## what the professor stresses

- why the missing baryons are *not* dark matter: $\Omega_b \approx 0.049$ is only $\sim 16\%$ of $\Omega_m \approx 0.315$; the problem was strictly accounting for the known baryonic $5\%$ at $z = 0$ vs $z \sim 3$ (notes pp. 9.31-9.32).
- why the WHIM is invisible to both optical Ly$\alpha$ (H is completely ionised) and standard X-ray imaging (emission scales as $n_e^2$, too faint in filaments).

## likely oral questions

- *why are FRB dispersion measures such a clean solution to the missing baryons problem?* unlike X-ray emission ($\propto n_e^2$) or Ly$\alpha$ absorption (needs tiny neutral H I fraction), plasma dispersion $\mathrm{DM} = \int n_e\,dl/(1+z)$ is linear in free-electron density $n_e$ and completely insensitive to gas temperature or metallicity.
- *where were the baryons at $z = 3$ vs $z = 0$?* at $z = 3$ almost all baryons sat in the cool $10^4$ K Ly$\alpha$ forest; by $z = 0$ gravitational infall onto cosmic-web filaments shock-heated half of them into the $10^5-10^7$ K WHIM.

## where it goes wrong

- confusing the missing baryons problem (finding the remaining $\sim 50\%$ of $\Omega_b = 0.05$) with the dark matter problem ($\Omega_c = 0.265$).

## sources

- course notes, Section 9, Section 9.4, pp. 9.31-9.32
- Wikipedia, [Missing baryon problem](https://en.wikipedia.org/wiki/Missing_baryon_problem)
- Cen & Ostriker 1999, ApJ 514, 1, [arXiv:astro-ph/9806281](https://arxiv.org/abs/astro-ph/9806281)
- Macquart et al. 2020, Nature 581, 391, [arXiv:2005.13161](https://arxiv.org/abs/2005.13161)

## changes 2026-11-29

- enriched from Section 9 course notes, added baryon budget table, FRB Macquart relation, Wikipedia definition, verified Cen & Ostriker 1999 and Macquart 2020 arXiv IDs, what the professor stresses, and oral questions.

## see also

- [[Reionization]]
- [[Lyman-alpha forest]]
- [[Intergalactic medium]]
- [[Cosmic_inventory_baryons]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Missing baryon problem**. "In cosmology, the missing baryon problem is an observed discrepancy between the amount of baryonic matter detected from shortly after the Big Bang and from more recent epochs." ([Wikipedia](https://en.wikipedia.org/wiki/Missing_baryon_problem))
- **The Physics of the Intergalactic Medium**. "Intergalactic space is filled with a pervasive medium of ionized gas, the Intergalactic Medium (IGM). A residual neutral fraction is detected in the spectra of Quasi-Stellar Objects at both low and high redshifts, revealing a highly fluctuating medium with temperatures characteristic of photoionized gas." ([arXiv:0711.3358](https://arxiv.org/abs/0711.3358))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Intergalactic medium]]
- [[Observational_Cosmology_MOC]]
