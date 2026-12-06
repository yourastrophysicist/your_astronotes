---
layout: "default"
title: "Balmer decrement"
---
# Balmer decrement

up: [[Pablo_03_Star_formation_in_galaxies]] · [[H-alpha SFR tracer]]

Source 2026: [[2026_Radiative_mechanisms_photometry]] (Deck 3 slides 98-99) (Balmer cascade, $\mathrm{H}\alpha/\mathrm{H}\beta \simeq 5 \implies E(B-V) \simeq 0.5$, Tsujita+25 and Calzetti+2000 $E(B-V)_{\rm star}/E(B-V)_{\rm neb} = 0.44 \pm 0.03$; note slide 98 has a `3.86` typo for the intrinsic ratio while slide 121 gives the correct Case B `2.86`) and slide 121 (step (i) of the direct $T_e$ method).

## the idea

hydrogen recombination in HII regions produces Balmer lines in a *predictable* ratio, because the atomic transition probabilities are fixed. so any deviation from that predicted ratio is due to wavelength-dependent attenuation by dust between the nebula and us.

for case B recombination at $T = 10^4$ K, $n_e = 10^2$ to $10^4\,\text{cm}^{-3}$:

$$\left[\frac{F(\text{H}\alpha)}{F(\text{H}\beta)}\right]_{\text{intrinsic}} = 2.86$$

any observed ratio above 2.86 means dust is suppressing Hβ more than Hα (because Hβ at 4861 Å is bluer than Hα at 6563 Å and dust extinction rises toward the blue).

## the correction

define $E(B-V)_{\text{gas}}$ from the observed ratio $R_{\text{obs}} \equiv F(\text{H}\alpha)/F(\text{H}\beta)_{\text{obs}}$ using an assumed extinction curve $k(\lambda)$:

$$E(B-V)_{\text{gas}} = \frac{2.5}{k(\text{H}\beta) - k(\text{H}\alpha)} \log_{10}\!\left(\frac{R_{\text{obs}}}{2.86}\right)$$

for the Calzetti 2000 curve, $k(\text{H}\alpha) = 3.33$, $k(\text{H}\beta) = 4.60$, so:

$$E(B-V)_{\text{gas}} = \frac{2.5}{1.27} \log_{10}\!\left(\frac{R_{\text{obs}}}{2.86}\right)$$

and $A_{\text{H}\alpha} = k(\text{H}\alpha) \cdot E(B-V)_{\text{gas}} = 3.33 \, E(B-V)_{\text{gas}}$.

## a worked example

MW $E(B-V)_{\text{gas}} = 0.4$ → $R_{\text{obs}} \simeq 4.0$. correction factor on Hα luminosity: $\times 10^{0.4 \cdot 3.33 \cdot 0.4} = 10^{0.53} \simeq 3.4$. so ignoring the decrement underestimates SFR by a factor $\sim 3$.

for a LIRG with $A_V \sim 3$ in the diffuse ISM and possibly $A_V \sim 6$ in the HII regions (Charlot-Fall 2-component model), the Balmer-decrement correction on Hα can be $\times 10$ to $\times 100$.

## gas vs stars

the **gas** $E(B-V)_{\text{gas}}$ measured from Balmer decrement is generally *larger* than the **stellar** $E(B-V)_{\text{star}}$ measured from continuum slope, because HII regions live deeper in birth clouds (see Charlot & Fall 2000 in [[Dust attenuation and extinction curves]]). typical ratio, from Calzetti 2000:

$$E(B-V)_{\text{star}} \simeq 0.44\, E(B-V)_{\text{gas}}$$

## failure modes

- if $R_{\text{obs}} < 2.86$, you have a measurement problem (noise, stellar absorption under Hβ is often the culprit)
- electron-density or temperature deviations push the intrinsic ratio slightly off 2.86 (to 2.75 at $T = 2 \times 10^4$ K)
- Hγ/Hβ can be used as a sanity check: intrinsic value 0.466 (case B, $T = 10^4$ K)

## where it goes wrong

- the intrinsic ratio $2.86$ assumes case B recombination at $10^4$ K. in the narrow-line region of an AGN the usual value is $3.1$.
- H$\beta$ sits on top of a stellar absorption line. if I do not correct for it, the decrement and the dust come out too large.
- the dust in front of the gas is not the dust in front of the stars. the stellar reddening is about 0.44 times the nebular one.

## connections

- primary use: [[H-alpha SFR tracer]]
- extinction curves: [[Dust attenuation and extinction curves]]
- alternative correction: [[UV slope and IRX-beta relation]]

## key references

- Osterbrock & Ferland 2006, AGN2 Chapter 4
- Calzetti 2001 PASP (application to starburst galaxies)
- Groves, Brinchmann, Walcher 2012 (stellar absorption correction)

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_rad-093.png](../../assets/images/obs_rad-093.png)
*Balmer decrement definition: ratio of H-alpha (6563 A) to H-beta (4861 A) flux.*

![obs_rad-094.png](../../assets/images/obs_rad-094.png)
*Case B recombination theory: intrinsic ratio (H-alpha / H-beta)_0 = 2.86 (for T = 10000 K).*

![obs_rad-095.png](../../assets/images/obs_rad-095.png)
*Obs2 / Obs5 exam question: Calculating color excess E(B - V) from Balmer decrement.*

![obs_rad-096.png](../../assets/images/obs_rad-096.png)
*Formula: E(B - V) = [2.5 / (k(H-beta) - k(H-alpha))] * log10 [ (F_Ha / F_Hb)_obs / 2.86 ].*

## Vault Connections

- **Prof source**: intro_spec.pdf and notes_28Jul2021.pdf


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Balmer series**. "The Balmer series, or Balmer lines in atomic physics, is one of a set of six named series describing the spectral line emissions of the hydrogen atom. The Balmer series is calculated using the Balmer formula, an empirical equation discovered by Johann Balmer in 1885." ([Wikipedia](https://en.wikipedia.org/wiki/Balmer_series))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[BPT diagram]]
- [[Case A vs Case B recombination]]
- [[Dust attenuation and extinction curves]]
- [[Dust extinction in nebulae]]
- [[Forbidden line diagnostics]]
- [[Hydrogen spectral series]]
- [[OII SFR tracer]]
- [[Optically thin recombination lines]]
- [[Recombination line emissivity]]
- [[Rydberg-Ritz formula]]
- [[Astronomical_Spectroscopy_MOC]]
- [[Observational_Astrophysics_MOC]]
- [[Observational_Cosmology_MOC]]

