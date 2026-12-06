---
layout: "default"
title: "AGN taxonomy unified model and feedback"
---
**Active Galactic Nuclei (AGN)** are compact galactic centres powered by mass accretion onto supermassive black holes ($M_{\rm BH} \sim 10^6 - 10^{10}\,M_\odot$) with radiative efficiency $\eta \approx 0.1$ ($L_{\rm bol} = \eta \dot M c^2$), whose orientation-dependent taxonomy and energetic feedback regulate massive galaxy evolution.

## definition

Wikipedia ([Active galactic nucleus](https://en.wikipedia.org/wiki/Active_galactic_nucleus)): an active galactic nucleus is a compact region at the center of a galaxy that emits a significant amount of energy across the electromagnetic spectrum, powered by accretion onto a supermassive black hole.

the professor (Pablo Perez-Gonzalez, Lecture 2 `lecture2_AGN.pdf`, slides 1-75): AGN emit from radio to gamma rays (synchrotron, accretion disk big blue bump, dusty torus mid-IR re-emission, coronal X-rays) and are classified by optical line widths (Type 1 vs Type 2), radio loudness, and spectroscopic line ratios ([[BPT emission line diagnostic diagram]]).

## Eddington limit and Salpeter timescale

balancing radiation pressure on free electrons against gravity gives the **Eddington luminosity**:
$$L_{\rm Edd} = \frac{4\pi G M_{\rm BH} m_p c}{\sigma_T} \approx 1.26\times 10^{38}\left(\frac{M_{\rm BH}}{M_\odot}\right)\text{ erg s}^{-1}$$
growing at the Eddington limit yields exponential mass growth $M_{\rm BH}(t) = M_0 \exp(t/\tau_S)$ with the Salpeter e-folding time $\tau_S = \frac{\eta \sigma_T c}{4\pi G m_p(1-\eta)} \approx 45$ Myr for $\eta = 0.1$ (my check).

## unified model and AGN feedback

in the **unified model** (Antonucci 1993; Urry & Padovani 1995), viewing angle relative to an obscuring dusty molecular torus separates:
- **Type 1 AGN (Seyfert 1, QSOs):** viewed face-on; direct sightline to the accretion disk and Broad-Line Region (BLR, FWHM $> 2000$ km/s) plus Narrow-Line Region (NLR, FWHM $\sim 500$ km/s).
- **Type 2 AGN (Seyfert 2):** viewed edge-on through the torus; continuum and BLR are obscured, leaving narrow forbidden lines (broad lines visible only in polarised scattered light or near-IR).

because $E_{\rm BH} = \eta M_{\rm BH} c^2$ exceeds the host bulge binding energy $M_{\rm bulge}\sigma^2$ by $> 10\times$, **AGN feedback** enforces the tight $M_{\rm BH} \approx 10^{-3} M_{\rm bulge}$ (Magorrian) and $M_{\rm BH} \propto \sigma^{4-5}$ relations in two modes:
1. **quasar (radiative) mode:** high-Eddington winds expel cold gas during mergers at $z \sim 2$, quenching star formation.
2. **radio (kinetic/maintenance) mode:** low-Eddington relativistic jets inflate X-ray cavities in hot cluster halos, preventing cooling flows and keeping massive ellipticals passive.

![obscos_lec2_p05.png](../../assets/images/obscos_lec2_p05.png)
*Observational characteristics and typical optical/UV spectra of AGN across subclasses (Perez-Gonzalez slides, Lecture 2, slide 5).*

![obscos_lec2_p18.png](../../assets/images/obscos_lec2_p18.png)
*Multi-wavelength emission of AGN from radio and mid-IR to X-rays and gamma rays (Perez-Gonzalez slides, Lecture 2, slide 18).*

![obscos_lec2_p32.png](../../assets/images/obscos_lec2_p32.png)
*AGN taxonomic classification across optical, radio, and X-ray criteria (Perez-Gonzalez slides, Lecture 2, slide 32).*

![obscos_lec2_p50.png](../../assets/images/obscos_lec2_p50.png)
*Physical structure of an AGN: central black hole, accretion disk, obscuring torus, and magnetic fields launching jets (Perez-Gonzalez slides, Lecture 2, slide 50).*

## what the professor stresses

- multi-wavelength identification of AGN (X-ray hardness, mid-IR torus colours, radio excess, optical BPT) because dust obscuration hides Type 2 AGN in the optical (Lecture 2, slides 5, 18, 32).
- why AGN feedback is needed at the bright end of the galaxy stellar mass function ($M_h > 10^{12}\,M_\odot$) to produce the Schechter exponential cutoff.

## likely oral questions

- *how do we prove Seyfert 2 galaxies contain a hidden Broad-Line Region?* spectropolarimetry (Antonucci & Miller 1985) detects broad permitted lines scattered into our line of sight by polar electrons above the torus, and hard X-rays / mid-IR penetrate the obscuring dust.
- *what is the difference between quasar-mode and radio-mode feedback?* quasar mode is radiative wind-driven blowout at high Eddington ratio ($L/L_{\rm Edd} \gtrsim 0.1$) that rapidly quenches starbursts; radio mode is mechanical jet heating at low Eddington ratio ($L/L_{\rm Edd} \ll 0.01$) that prevents hot halo gas from cooling.

## where it goes wrong

- assuming the unified model explains everything by orientation alone: radio-loud vs radio-quiet and radiative vs kinetic modes depend on accretion rate and black-hole spin, not only viewing angle.

## sources

- Pablo Perez-Gonzalez slides, Lecture 2 (`lecture2_AGN.pdf`), slides 1-75
- Wikipedia, [Active galactic nucleus](https://en.wikipedia.org/wiki/Active_galactic_nucleus)
- Antonucci 1993, ARA&A 31, 473; Urry & Padovani 1995, PASP 107, 803, [arXiv:astro-ph/9506063](https://arxiv.org/abs/astro-ph/9506063)
- Fabian 2012, ARA&A 50, 455, [arXiv:1204.4114](https://arxiv.org/abs/1204.4114)

## changes 2026-11-29

- fixed four mis-captioned Lecture 2 slides (`obscos_lec2_p05/18/32/50`) to match their real slide content, added Wikipedia definition, verified Urry & Padovani 1995 and Fabian 2012 arXiv IDs, what the professor stresses, and oral questions.

## see also

- [[Observational_Cosmology_MOC]]
- [[Pablo_04_Nuclear_activity_in_galaxies]]
- [[BPT emission line diagnostic diagram]]
- [[AGN and supermassive black holes]]
- [[Stellar-to-halo mass ratio]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Active galactic nucleus**. "An active galactic nucleus (AGN) is a compact region at the center of a galaxy that emits a significant amount of energy across the electromagnetic spectrum, with characteristics indicating that this luminosity is not produced by the stars. Such excess, non-stellar emissions have been observed in the radio, microwave, infrared, optical, ultra-violet, X-ray, and gamma ray wavebands." ([Wikipedia](https://en.wikipedia.org/wiki/Active_galactic_nucleus))
- **Revisiting the Unified Model of Active Galactic Nuclei**. "This review describes recent developments related to the unified model of active galactic nuclei (AGN). It focuses on new ideas about the origin and properties of the central obscurer (torus), and the connection with its surrounding. The review does not address radio unification. AGN tori must be clumpy but the uncertainties about their properties are still large." ([arXiv:1505.00811](https://arxiv.org/abs/1505.00811))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[BPT emission line diagnostic diagram]]
- [[Cosmic dawn and high-redshift galaxies with JWST]]
- [[Observational_Cosmology_MOC]]
