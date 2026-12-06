---
layout: "default"
title: "Spectroscopic Te diagnostics"
---
a **temperature diagnostic** in nebular spectroscopy is a line ratio sensitive to electron temperature $T_e$. all rely on comparing emission from levels with **different excitation energies**, where the Boltzmann factor doesn't cancel.

## the canonical diagnostics

### $[OIII]\,\lambda 4363/(\lambda 4959 + \lambda 5007)$

the workhorse. $\lambda 4363$ from $^1S_0 \to ^1D_2$ ($\sim 5.4$ eV upper); $\lambda 4959, 5007$ from $^1D_2 \to ^3P_{1, 2}$ ($\sim 2.5$ eV upper). ratio $\propto e^{-2.9/k_BT_e}$ in the low-density limit.

practical: at $T_e = 8000$ K, ratio $\sim 0.005$; at $T_e = 12\,000$ K, $\sim 0.025$; at $T_e = 20\,000$ K, $\sim 0.06$.

caveat: $\lambda 4363$ has high $n_c \sim 3 \times 10^7$ cm$^{-3}$. at $n_e > 10^5$, density correction needed.

see [[OIII forbidden lines]] for full discussion.

### $[NII]\,\lambda 5755/(\lambda 6548 + \lambda 6584)$

similar physics for N$^+$. $\lambda 5755$ from a higher upper level. comparable temperature sensitivity, slightly different ionisation regime than $[OIII]$ (since N$^+$ exists at lower ionisation).

### $[OII]\,\lambda 7320, 7330/(\lambda 3726, 3729)$

O$^+$ analogue. accessible to red-sensitive spectrographs.

### $[SIII]\,\lambda 6312/(\lambda 9069 + 9532)$

S$^{2+}$ diagnostic. extends to NIR.

### $[NeIII]\,\lambda 3343/\lambda 3869$

higher-ionisation regime, used in PNe and AGN.

## practical procedure

1. measure both line fluxes (correct for dust via Balmer decrement).
2. compute ratio.
3. apply density correction (small for typical HII region $n_e$).
4. read $T_e$ off a tabulated curve or use PyNeb.

precision: $\pm 500$ to $\pm 1000$ K typically, limited by line-flux measurement uncertainties.

## why this matters

once $T_e$ is known:
- abundances follow from line emissivities.
- ionisation balance can be predicted.
- physical conditions in the nebula are pinned down.

direct $T_e$ method: pioneered by Aller, Peimbert, Stasińska. used today for hundreds of HII regions in galaxies and most well-observed PNe.

## the metallicity connection

$T_e$ is **anti-correlated with metallicity** (since metal-line cooling is the dominant cooling mechanism, see [[Equilibrium temperature]]):
- $\log(O/H) \sim 8.0$ (1/3 solar): $T_e \sim 12\,000$ K.
- $\log(O/H) \sim 8.7$ (solar): $T_e \sim 8500$ K.
- $\log(O/H) \sim 7.5$ (very metal-poor): $T_e \sim 18\,000$ K.

so direct $T_e$ measurement gives metallicity. modern abundance work uses this extensively.

<!-- spec-figures -->
## Figures

![spec_notes_fig5-07_the_temperature_can_be_estimated_from.png](../../assets/images/spec_notes_fig5-07_the_temperature_can_be_estimated_from.png)
*Figure 5.7 of Ciroi's notes: The temperature can be estimated from the [O III] lines ratio. This curve was calculated with the IRAF task TEMDEN by assuming $N_e = 10^3$ cm$^{-3}$.* (notes p. 73)
<!-- /spec-figures -->

## see also

- [[Forbidden line diagnostics]]
- [[OIII forbidden lines]]
- [[SII forbidden lines]]
- [[Spectroscopic ne diagnostics]]
- [[Two-level atom]]
- [[Critical density]]
- [[Cooling rate in HII regions]]
- [[Equilibrium temperature]]
- [[Metallicity and chemical evolution]]

## Vault Connections

- **Prof source**: intro_spec.pdf and notes_28Jul2021.pdf


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Plasma diagnostics**. "Plasma diagnostics are a pool of methods, instruments, and experimental techniques used to measure properties of a plasma, such as plasma components' density, distribution function over energy (temperature), their spatial profiles and dynamics, which enable to derive plasma parameters." ([Wikipedia](https://en.wikipedia.org/wiki/Plasma_diagnostics))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Collisional excitation rate]]
- [[Critical density]]
- [[Equilibrium temperature]]
- [[Forbidden line diagnostics]]
- [[Forbidden lines]]
- [[Ionisation parameter and ionisation state]]
- [[OIII forbidden lines]]
- [[Spectroscopic ne diagnostics]]
- [[Two-level atom]]
- [[Astronomical_Spectroscopy_MOC]]

