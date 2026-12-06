---
layout: "default"
title: "1Vmax estimator"
---
# 1/Vmax estimator

up: [[Pablo_02_Statistical_properties_of_galaxies]] · [[Luminosity function definition]]

## the problem

a flux-limited sample (apparent magnitude $m < m_{\text{lim}}$) does not see all galaxies in your survey volume. faint galaxies are only visible nearby. bright galaxies are visible far. so a naive histogram of absolute magnitudes is biased toward bright objects (this is [[Malmquist bias]]).

we want $\phi(L)$, the *intrinsic* density of galaxies per unit luminosity per unit volume. how do we estimate it?

## schmidt 1968 answer

for each galaxy in the sample, compute $V_{\max}$, the **maximum comoving volume** in which this particular galaxy could have been detected (still satisfying $m < m_{\text{lim}}$). a faint galaxy has small $V_{\max}$. a bright galaxy has $V_{\max}$ equal to the full survey volume.

then estimate the LF by

$$\hat{\phi}(L)\, dL = \sum_{i: L_i \in [L, L+dL]} \frac{1}{V_{\max,i}}$$

i.e., **weight each galaxy by the inverse of the volume in which it could have been seen**. faint galaxies get weighted up. bright galaxies get weighted down.

## why it works

the expected number of galaxies of luminosity $L$ in your sample is $\phi(L)\, dL\, V_{\max}(L)$. so the unbiased estimator of $\phi(L)\, dL$ is the *count* divided by $V_{\max}(L)$, which is what 1/Vmax does on a galaxy-by-galaxy basis. it generalizes naturally to inhomogeneous samples (different magnitude limits in different sub-areas, different cosmologies for different surveys).

## the V_max integral, for completeness

$$V_{\max}(L) = \Omega_{\text{survey}} \int_{z_{\min}}^{z_{\max}(L)} \frac{dV}{dz\, d\Omega}\, dz$$

where $z_{\max}(L)$ solves $L = 4 \pi d_L(z_{\max})^2 \cdot S_{\text{lim}} \cdot 10^{0.4\, K(z_{\max})}$. so $V_{\max}$ folds in cosmology, [[K-correction]], and the survey footprint.

## variants and limitations

- **bivariate $V_{\max}$**: when you have two flux limits (e.g. K-band and 24 μm) you intersect the two volumes.
- **photo-z $V_{\max}$**: marginalize over $p(z)$ rather than using a point estimate, otherwise outliers (see [[Photo-z biases and catastrophic outliers]]) bias the LF.
- **Sandage-Tammann-Yahil 1979 max-likelihood**: an alternative that does not bin in $L$ and is less sensitive to large-scale structure (which can bias 1/Vmax in pencil-beam surveys).
- **STY likelihood for the Schechter parameters**: fit $\phi^\ast$, $L^\ast$, $\alpha$ directly without binning.

## what i remember

it is the simplest unbiased LF estimator. it costs essentially nothing per galaxy (one $V_{\max}$ integral), and it generalizes to mass functions, color-LFs, and SFR functions trivially. its main weakness: in pencil-beam surveys it amplifies large-scale structure (a void at low $z$ down-weights faint galaxies, biasing $\alpha$).

## worked example

a galaxy of $M = -20$ in a survey to $m = 17.77$ can be seen out to $\mu = 37.77$, $d_{\max} = 10^{(37.77+5)/5}\ \text{pc} = 358$ Mpc. over 7500 deg$^2$, $V_{\max} = \frac{7500}{41253}\cdot\frac{4\pi}{3}(358)^3 = 3.5 \times 10^7$ Mpc$^3$, and that galaxy counts as $2.9 \times 10^{-8}$ Mpc$^{-3}$.

## connections

- bias it corrects: [[Malmquist bias]]
- the LF it estimates: [[Schechter function]]
- when photo-z complicate it: [[Photo-z biases and catastrophic outliers]]
- mass version: [[Stellar mass function]]

## key references

- Schmidt 1968, ApJ 151, 393 (the original)
- Felten 1976
- Sandage, Tammann, Yahil 1979 (max-likelihood alternative)



<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Luminosity function (astronomy)**. "In astronomy, a luminosity function gives the number of stars or galaxies per luminosity interval. Luminosity functions are used to study the properties of large groups or classes of objects, such as the stars in clusters or the galaxies in the Local Group. Note that the term "function" is slightly misleading, and the luminosity function might better be described as a luminosity distribution." ([Wikipedia](https://en.wikipedia.org/wiki/Luminosity_function_%28astronomy%29))
- **Shedding Light on the Galaxy Luminosity Function**. "From as early as the 1930s, astronomers have tried to quantify the statistical nature of the evolution and large-scale structure of galaxies by studying their luminosity distribution as a function of redshift - known as the galaxy luminosity function (LF)." ([arXiv:1106.2039](https://arxiv.org/abs/1106.2039))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->

## Linked References

- [[Malmquist bias]]
- [[Photo-z biases and catastrophic outliers]]
- [[Redshift distribution of flux-limited samples]]
- [[Schechter K-band luminosity function]]
- [[Observational_Cosmology_MOC]]


