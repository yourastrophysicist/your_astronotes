---
layout: "default"
title: "Spectroscopic ne diagnostics"
---
a **density diagnostic** in nebular spectroscopy is a line ratio sensitive to electron density $n_e$. relies on comparing emission from **multiplet sublevels with similar excitation energy but different $A$ values**, hence different critical densities.

## the canonical diagnostics

### $[SII]\,\lambda 6716/\lambda 6731$

the workhorse for $n_e \sim 10^2$ to $10^4$ cm$^{-3}$. doublet of S$^+$ from $^2D_{5/2,3/2} \to ^4S_{3/2}$ with similar excitation but $n_c$ values $\sim 10^3$ and $\sim 10^4$.

| $n_e$ (cm$^{-3}$) | $\lambda 6716/\lambda 6731$ |
|---|---|
| $10$ | $\sim 1.50$ |
| $100$ | $\sim 1.45$ |
| $10^3$ | $\sim 1.05$ |
| $10^4$ | $\sim 0.55$ |
| $10^5$ | $\sim 0.45$ |

see [[SII forbidden lines]].

### $[OII]\,\lambda 3729/\lambda 3726$

similar physics for O$^+$. UV doublet, requires UV-capable spectrograph. comparable sensitivity.

### $[NII]\,\lambda 121/\lambda 205\,\mu$m

far-IR fine-structure lines. very low $n_c$, sensitive to densities $< 100$ cm$^{-3}$. used in IR observations (Herschel, ALMA) of dust-obscured systems.

### $[ClIII]\,\lambda 5517/\lambda 5538$

higher density regime, $n_e \sim 10^3$ to $10^5$. used in some PNe.

### $[ArIV]\,\lambda 4711/\lambda 4740$

higher density still, $n_e \sim 10^3$ to $10^6$.

### $[NeIV]\,\lambda 2422/\lambda 2425$

UV doublet, $n_e \sim 10^4$ to $10^6$. used in AGN narrow-line region.

## the high-density regime: AGN BLR

at $n_e > 10^9$ cm$^{-3}$ (AGN broad-line region), forbidden lines are completely suppressed. only **permitted lines** survive, and density is inferred indirectly from continuum + line variability (reverberation mapping).

## the low-density regime: diffuse ISM

$n_e < 1$ cm$^{-3}$. forbidden-line ratios approach the statistical-weight ratio (low-density limit) and saturate. need very low-$n_c$ FIR fine-structure lines to distinguish $n_e \sim 0.01$ from $n_e \sim 1$ cm$^{-3}$.

## practical procedure

1. measure both line fluxes (correct for dust).
2. compute ratio.
3. read $n_e$ off the appropriate diagnostic curve. PyNeb does this for any tabulated diagnostic.

precision: limited by line-flux measurement and instrumental resolution. typical $\pm 0.3$ dex in $n_e$.

<!-- spec-figures -->
## Figures

![spec_notes_fig5-10_more_precise_calculations_made_with_the.png](../../assets/images/spec_notes_fig5-10_more_precise_calculations_made_with_the.png)
*Figure 5.10 of Ciroi's notes: More precise calculations made with the IRAF task TEMDEN show slightly different limits of the [S II] emission line ratio. This curve is useful for estimating electron density when $10^2 < N_e < 10^4$ cm$^{-3}$.* (notes p. 77)
<!-- /spec-figures -->

## see also

- [[Forbidden line diagnostics]]
- [[Spectroscopic Te diagnostics]]
- [[SII forbidden lines]]
- [[Critical density]]
- [[Two-level atom]]
- [[Equivalent vs nonequivalent electrons]]
- [[Ionisation parameter U]]
- [[H II region spectroscopy]]
- [[Planetary nebula spectroscopy]]

## Vault Connections

- **Prof source**: intro_spec.pdf and notes_28Jul2021.pdf


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Plasma diagnostics**. "Plasma diagnostics are a pool of methods, instruments, and experimental techniques used to measure properties of a plasma, such as plasma components' density, distribution function over energy (temperature), their spatial profiles and dynamics, which enable to derive plasma parameters." ([Wikipedia](https://en.wikipedia.org/wiki/Plasma_diagnostics))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Critical density]]
- [[Forbidden line diagnostics]]
- [[Forbidden lines]]
- [[Ionisation parameter and ionisation state]]
- [[SII forbidden lines]]
- [[Spectroscopic Te diagnostics]]
- [[Two-level atom]]
- [[Astronomical_Spectroscopy_MOC]]

