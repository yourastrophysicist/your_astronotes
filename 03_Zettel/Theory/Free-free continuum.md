---
layout: "default"
title: "Free-free continuum"
---
**free-free emission** (also called thermal bremsstrahlung) is photon emission when a free electron is deflected by the Coulomb field of an ion. distinct from recombination because the electron remains free before and after.

note: the existing vault note [[Bremsstrahlung]] covers the X-ray / hot-plasma case in more depth. this note focuses on the nebular / radio role.

## the process

$$e^- + X^+ \to e^- + X^+ + h\nu$$

an electron passes near an ion, accelerates due to Coulomb force, radiates a photon. the photon takes some of the electron's kinetic energy.

## the spectrum

emissivity per unit frequency from a thermal plasma with electron $T_e$:

$$j_\nu^{\rm ff} = \frac{8}{3}\sqrt{\frac{2\pi}{3 m_e}}\,\frac{e^6}{m_e c^3}\,(k_BT_e)^{-1/2}\,n_e n_i\,Z^2\,e^{-h\nu/k_BT_e}\,g_{\rm ff}(\nu, T)$$

with $g_{\rm ff}$ the **free-free Gaunt factor** (slowly varying with $\nu$ and $T_e$, of order unity).

key features:
- **flat** at $h\nu \ll k_BT_e$ (Rayleigh-Jeans): $j_\nu \propto T_e^{-1/2}\,\nu^0$ approximately.
- **exponential cutoff** at $h\nu \sim k_BT_e$.
- **smooth**, no edges (unlike recombination continuum).

## numerical values

at $T_e = 10^4$ K (HII region), $k_BT_e = 0.86$ eV, so cutoff at $\sim 1$ eV $= 1.2\,\mu$m. above this, free-free falls exponentially.

so:
- in **radio/sub-mm/IR**: free-free continuum is flat and dominant.
- in **optical**: small but non-negligible.
- in **UV**: exponentially suppressed.

## astronomical contexts

### HII regions
free-free + recombination continuum = the smooth thermal nebular continuum. dominant at radio wavelengths ($\sim$ GHz). optically thin emission, $L \propto n_e n_p V$ for ionised volume $V$. used to count HII regions and calibrate SFR via radio fluxes.

### radio surveys
the radio continuum of star-forming galaxies has two components:
- **synchrotron** (non-thermal, $S \propto \nu^{-0.7}$).
- **free-free** (thermal, $S \propto \nu^{-0.1}$).

at high frequencies ($\sim 30$ GHz), free-free dominates. used as a dust-insensitive SFR tracer ([[Radio SFR tracer]]).

### hot plasma in clusters
intracluster medium at $T \sim 10^7$ K. cutoff at $\sim 1$ keV. **dominant X-ray emission mechanism** of clusters. allows X-ray surveys to count hot baryons. see [[Bremsstrahlung]] for the X-ray emphasis.

### supernova remnants and corona
similar physics, $T \sim 10^7$ K plasma.

## the absorption - free-free absorption

inverse process: free-free can also absorb photons. relevant at low frequencies (long radio) where opacity becomes large. produces the spectral turnover in compact HII regions: at $\nu <$ a few GHz, the emission becomes **self-absorbed** and the spectrum turns over from flat to $\nu^2$ (Rayleigh-Jeans).

## comparison

| process | spectrum shape | edges? | dominant |
|---|---|---|---|
| recombination cont. | $e^{-h\nu/k_BT_e}$ above edges | yes (Lyman, Balmer, etc.) | UV |
| **free-free** | $e^{-h\nu/k_BT_e}$, smooth | no | radio, optical, X-ray |
| 2-photon | broad UV bump | no | UV |
| synchrotron | power law $\nu^{-\alpha}$ | no | radio, X-ray |

## oral exam notes (2026-12-17)

in the 2026-12-17 - Astronomical Spectroscopy Oral Exam discussion of Fig. 6.4, Prof. Ciroi emphasised the physical meaning of the optically thick low-frequency branch ($\tau_\nu \gg 1$): because the nebula is opaque (like a stellar photosphere or a flame whose interior cannot be seen), the emergent intensity equals the **Planck blackbody function** $I_\nu = B_\nu(T_e) \propto T_e \nu^2$ in the Rayleigh-Jeans limit, independent of $n_e$, before turning over at $\tau_\nu = 1$ into the optically thin $\nu^{-0.1}$ branch that scales with emission measure.

<!-- spec-figures -->
## Figures

![spec notes fig6-02 the ratio between the exponential term](../../assets/images/spec_notes_fig6-02_the_ratio_between_the_exponential_term.png)
*Figure 6.2 of Ciroi's notes: The ratio between the exponential term and the square root of temperature for $\nu = 10^{15}$ Hz (visible/UV domain).* (notes p. 84)

![spec notes fig6-03 the comparison between the gaunt formula](../../assets/images/spec_notes_fig6-03_the_comparison_between_the_gaunt_formula.png)
*Figure 6.3 of Ciroi's notes: The comparison between the Gaunt formula for radio wavelengths and its approximation in case of $T_e \approx 10^4$ K.* (notes p. 86)

![spec notes fig6-04 the radio thermal continuum for a](../../assets/images/spec_notes_fig6-04_the_radio_thermal_continuum_for_a.png)
*Figure 6.4 of Ciroi's notes: The radio-thermal continuum for a nebula with thickness ℓ= 1 pc. Increasing values of density correspond to increasing values of the radio flux.* (notes p. 87)

![wiki Bremsstrahlung](../../assets/images/wiki_Bremsstrahlung.png)
*lead figure of the Wikipedia article [Bremsstrahlung](https://en.wikipedia.org/wiki/Bremsstrahlung). [Bremsstrahlung.svg](https://commons.wikimedia.org/wiki/File:Bremsstrahlung.svg), Journey234, Public domain, via Wikimedia Commons.*
<!-- /spec-figures -->

## see also

- [[Bremsstrahlung]] - X-ray emphasis
- [[Recombination continuum]]
- [[Balmer continuum]]
- [[Two-photon emission]]
- [[Synchroton]]
- [[Continuum opacity sources]]
- [[H II region spectroscopy]]
- [[Radio SFR tracer]]
- [[X-ray SFR tracer]]



## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 84, 86, 87

## Linked References

- [[Balmer continuum]]
- [[Continuum opacity sources]]
- [[Recombination continuum]]
- [[Synchrotron continuum]]
- [[Two-photon emission]]
- [[Astronomical_Spectroscopy_MOC]]
- 2026-12-17 - Astronomical Spectroscopy Oral Exam


