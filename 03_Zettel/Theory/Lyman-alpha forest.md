---
layout: "default"
title: "Lyman-alpha forest"
---
the **Lyman-$\alpha$ forest** is the dense series of narrow H I Ly$\alpha$ ($1215.67\,\text{Å}$) absorption lines seen blueward of a high-redshift quasar's Ly$\alpha$ emission, tracing residual neutral hydrogen ($x_{\rm HI} \sim 10^{-5}$) in filaments of the post-reionisation intergalactic medium.

## definition

Wikipedia ([Lyman-alpha forest](https://en.wikipedia.org/wiki/Lyman-alpha_forest)): in astronomical spectroscopy, the Lyman-alpha forest is a sum of absorption lines arising from the Lyman-alpha transition of neutral hydrogen in the spectra of distant galaxies and quasars.

the professor (course notes, Section 9, Section 9.3, pp. 9.17-9.30): each intervening neutral hydrogen cloud at $z_{\rm abs} < z_{\rm QSO}$ absorbs continuum photons at observed wavelength $\lambda_{\rm obs} = 1215.67(1 + z_{\rm abs})\,\text{Å}$, turning a single quasar sightline into a 1D core sample of cosmic structure from $z \sim 2$ to $z \sim 5$.

## column-density classes and distribution (notes Section 9.3.2, pp. 9.21-9.25)

absorbers follow an approximate power-law column-density distribution $f(N_{\rm HI}) \propto N_{\rm HI}^{-\beta}$ ($\beta \approx 1.5$) across ten orders of magnitude, split into three physical regimes:

| class | $N_{\rm HI}$ (cm$^{-2}$) | optical depth & profile | physical environment |
|---|---|---|---|
| **Ly$\alpha$ forest** | $10^{12} - 10^{17}$ | optically thin to continuum; narrow Voigt/Doppler cores ($b \sim 20-30$ km/s $\implies T \sim 10^4$ K) | diffuse photoionised IGM filaments |
| **Lyman-limit systems (LLS)** | $10^{17} - 2\times 10^{20}$ | optically thick to ionising continuum ($\lambda < 912\,\text{Å}$, $\tau_{\rm LL} > 1$) | self-shielded circumgalactic gas, cold streams |
| **Damped Ly$\alpha$ systems (DLAs)** | $> 2\times 10^{20}$ | strong Lorentzian radiation-damping wings | neutral gas disks of proto-galaxies (dominates cosmic H I mass) |

## cosmological probes and the proximity effect

- **small-scale matter power spectrum:** Ly$\alpha$ flux fluctuations probe $P(k)$ on small scales ($k \sim 1-10$ Mpc$^{-1}$) at $z \sim 2-5$, setting tight upper limits on neutrino mass $\sum m_\nu$ and warm dark matter free-streaming.
- **high-$z$ BAO:** BOSS, eBOSS, and DESI detect the baryon acoustic oscillation peak at $z \approx 2.3-2.4$ in the 3D auto-correlation of the Ly$\alpha$ forest and cross-correlation with quasars.
- **UV background (UVB) and proximity effect** (notes pp. 9.26-9.30): close to the quasar ($z_{\rm abs} \approx z_{\rm QSO}$), the quasar's own ionising radiation exceeds the cosmic UV background, suppressing the number density of Ly$\alpha$ lines (the proximity effect) and allowing direct measurement of the UVB intensity $J_{\rm HI}$.
- **metal-line forest (C IV, Mg II, O VI):** tracks chemical enrichment of the IGM/CGM by galactic outflows.

## what the professor stresses

- the three $N_{\rm HI}$ regimes (forest, LLS, DLA) and why DLAs dominate the neutral H I mass budget despite being rare (notes pp. 9.18-9.25).
- thermal broadening ($b = \sqrt{2 k_B T / m_p} \sim 20-30$ km/s $\implies T \sim 10^4$ K photoionisation equilibrium, notes p. 9.20).
- the proximity effect as a direct probe of the cosmic UV background (notes p. 9.30).

## likely oral questions

- *why do all Ly$\alpha$ forest lines appear blueward of the quasar's Ly$\alpha$ emission line?* every intervening cloud has $z_{\rm abs} < z_{\rm QSO}$, so its absorption wavelength $1216(1+z_{\rm abs})\,\text{Å}$ is strictly shorter (bluer) than $1216(1+z_{\rm QSO})\,\text{Å}$.
- *what distinguishes a Lyman-limit system from a Damped Ly$\alpha$ system?* LLS ($10^{17}-2\times 10^{20}$ cm$^{-2}$) produce a sharp continuum break at $912(1+z)\,\text{Å}$ because $\sigma_{912} \approx 6.3\times 10^{-18}$ cm$^2$; DLAs ($> 2\times 10^{20}$ cm$^{-2}$) develop broad Lorentzian damping wings in the Ly$\alpha$ line profile itself.

## where it goes wrong

- assuming Ly$\alpha$ forest clouds are neutral: they are $> 99.99\%$ ionised ($x_{\rm HI} \sim 10^{-5}$), and only appear as absorption lines because of the huge Ly$\alpha$ cross-section.

## sources

- course notes, Section 9, Section 9.3, pp. 9.17-9.30
- Wikipedia, [Lyman-alpha forest](https://en.wikipedia.org/wiki/Lyman-alpha_forest)
- Rauch 1998, ARA&A 36, 267, [arXiv:astro-ph/9806286](https://arxiv.org/abs/astro-ph/9806286)
- DESI Collaboration 2024 IV (Ly$\alpha$ BAO), [arXiv:2404.03001](https://arxiv.org/abs/2404.03001)

## changes 2026-11-29

- enriched from Section 9 course notes (Section 9.3, pp. 9.17-9.30), added column-density table, proximity effect and UVB measurement, Wikipedia definition, verified Rauch 1998 and DESI 2024 arXiv IDs, what the professor stresses, and oral questions.

## see also

- [[Reionization]]
- [[Missing baryons]]
- [[Intergalactic medium]]
- [[Matter power spectrum and BAO]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Lyman-alpha forest|500](https://commons.wikimedia.org/wiki/Special:FilePath/Lymanalpha.gif?width=600)
*Lead figure of the Wikipedia article Lyman-alpha forest* ([Commons file page](https://commons.wikimedia.org/wiki/File:Lymanalpha.gif), J. Shalf, Y. Zhang (UIUC) et al., GCCC, Public domain, as used on the Wikipedia article [Lyman-alpha forest](https://en.wikipedia.org/wiki/Lyman-alpha_forest))

- **Lyman-alpha forest**. "In astronomical spectroscopy, the Lyman-alpha forest is a series of absorption lines in the spectra of distant galaxies and quasars arising from the Lyman-alpha electron transition of the neutral hydrogen atom. As the light encounters a neutral hydrogen atom, it is absorbed at a fixed frequency in the rest frame of the neutral hydrogen." ([Wikipedia](https://en.wikipedia.org/wiki/Lyman-alpha_forest))
- **The Lyman Alpha Forest in the Spectra of QSOs**. "Observations of redshifted Lyman alpha forest absorption in the spectra of quasistellar objects (QSOs) provide a highly sensitive probe of the distribution of gaseous matter in the universe." ([arXiv:astro-ph/9806286](https://arxiv.org/abs/astro-ph/9806286))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Observational_Cosmology_MOC]]
