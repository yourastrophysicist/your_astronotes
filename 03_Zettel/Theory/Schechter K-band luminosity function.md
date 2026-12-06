---
layout: "default"
title: "Schechter K-band luminosity function"
---
# schechter k-band luminosity function

up: [[Pablo_02_Statistical_properties_of_galaxies]] · [[Schechter function]]

## the canonical local k-band lf

Smith, Loveday & Cross 2009 measured the K-band LF using UKIDSS LAS combined with SDSS spectroscopic redshifts. they fit a single Schechter:

| parameter | value | unit |
|---|---|---|
| $M^\ast_K$ | $-23.19 \pm 0.04$ | Vega |
| $\alpha$ | $-0.81 \pm 0.04$ | (slope) |
| $\phi^\ast$ | $0.0166 \pm 0.0008$ | $h^3\, \text{Mpc}^{-3}$ |

these are the numbers pablo wants in the back pocket. they are the *low-$z$ anchor* against which higher-$z$ K-band LFs (Cirasuolo 2010, Mortlock 2017) get compared.

## why k-band

K is $2.2$ μm, near the peak of the stellar SED for evolved populations. it is

- relatively immune to dust attenuation (extinction $A_K \approx 0.1\, A_V$)
- dominated by old stars, so it tracks **stellar mass** with $M_\ast/L_K$ varying by only a factor of $\sim 2$ across galaxy types (vs a factor of $\sim 10$ in B-band)

so the K-band LF is the best optical/NIR proxy for the underlying [[Stellar mass function]].

## what these numbers mean

with $M^\ast_K = -23.19$, the $L^\ast$ galaxy has $L^\ast_K \approx 4.5 \times 10^{10}\, L_\odot$, and assuming $M_\ast/L_K \approx 0.7$, $M^\ast_\ast \approx 3 \times 10^{10}\, M_\odot$. so the K-band $L^\ast$ corresponds to roughly the milky way's stellar mass.

with $\phi^\ast = 0.0166\, h^3\, \text{Mpc}^{-3}$, the number density of $L^\ast$ galaxies (within a factor of 2 of $L^\ast$) is $\sim 10^{-2}\, h^3\,\text{Mpc}^{-3}$. take $h = 0.7$ and you get $\sim 5 \times 10^{-3}\, \text{Mpc}^{-3}$, which is the standard "one $L^\ast$ galaxy per (5 Mpc)$^3$" estimate.

## the k-band lf is shallow

$\alpha = -0.81$ is *flatter* than the typical optical LF ($\alpha \sim -1.2$). that is because K-band is biased toward older, more massive populations, so the dwarf-galaxy contribution to $\alpha$ is suppressed. the *intrinsic* faint-end slope at fixed stellar mass is steeper.

## where it goes wrong

- the K band follows stellar mass best, but the faint end is still incomplete for low surface brightness galaxies.

## connections

- the form: [[Schechter function]], [[Schechter function in magnitudes]]
- estimator that produced these: [[1Vmax estimator]]
- mass version: [[Stellar mass function]]
- band comparison: [[Galaxy counts at different wavelengths]] (K-band counts at the Durham compilation counts.html)

## key references

- Smith, Loveday & Cross 2009, MNRAS 397, 868
- Cole et al. 2001 (earlier 2MASS K-band LF)
- Cirasuolo et al. 2010 (K-band LF to $z \sim 4$)



<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Luminosity function (astronomy)**. "In astronomy, a luminosity function gives the number of stars or galaxies per luminosity interval. Luminosity functions are used to study the properties of large groups or classes of objects, such as the stars in clusters or the galaxies in the Local Group. Note that the term "function" is slightly misleading, and the luminosity function might better be described as a luminosity distribution." ([Wikipedia](https://en.wikipedia.org/wiki/Luminosity_function_%28astronomy%29))
- **Shedding Light on the Galaxy Luminosity Function**. "From as early as the 1930s, astronomers have tried to quantify the statistical nature of the evolution and large-scale structure of galaxies by studying their luminosity distribution as a function of redshift - known as the galaxy luminosity function (LF)." ([arXiv:1106.2039](https://arxiv.org/abs/1106.2039))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->

## Linked References

- [[Galaxy counts at different wavelengths]]
- [[Observational_Cosmology_MOC]]


