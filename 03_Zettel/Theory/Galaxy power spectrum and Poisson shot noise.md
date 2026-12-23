---
layout: "default"
title: "Galaxy power spectrum and Poisson shot noise"
---
# Galaxy power spectrum and Poisson shot noise

The three-dimensional galaxy power spectrum $P_g(k)$ is the Fourier-space dual of the spatial two-point correlation function $\xi(r)$. Because galaxies are discrete point particles rather than a continuous fluid, the observed galaxy power spectrum contains an unavoidable Poisson shot noise contribution.

## The Continuous Density Contrast Field

For a continuous field $\delta(x)$, the Fourier transform is:

$$\delta(k) = \int \delta(x) e^{-i k \cdot x} \, d^3x$$

By statistical homogeneity and isotropy:

$$\mathbb{E}[\delta(k)\delta^*(k')] = (2\pi)^3 P(k) \delta_D(k - k')$$

By the Wiener-Khinchin theorem, $P(k)$ is the Fourier transform of $\xi(r)$:

$$P(k) = \int \xi(r) e^{-i k \cdot r} \, d^3r = 4\pi \int_0^\infty r^2 \xi(r) \frac{\sin(kr)}{kr} \, dr$$

## Point Process Formalism and Discrete Sampling

Galaxies represent a discrete realization sampled from the continuous underlying matter field. The microscopic galaxy number density is a sum of Dirac delta functions:

$$n_g(x) = \sum_{i=1}^N \delta_D(x - x_i)$$

The discrete density contrast is:

$$\delta_g(x) = \frac{n_g(x) - \bar{n}}{\bar{n}} = \frac{1}{\bar{n}}\sum_{i=1}^N \delta_D(x - x_i) - 1$$

Taking the Fourier transform:

$$\delta_g(k) = \frac{1}{\bar{n}}\sum_{i=1}^N e^{-i k \cdot x_i} - (2\pi)^3 \delta_D(k)$$

## Exact Derivation of Poisson Shot Noise

Evaluating the expectation value $\mathbb{E}[\lvert \delta_g(k)\rvert^2]$:

$$\mathbb{E}\left[ \lvert \delta_g(k)\rvert^2 \right] = \frac{1}{\bar{n}^2} \sum_{i=1}^N \sum_{j=1}^N \mathbb{E}\left[ e^{-i k \cdot (x_i - x_j)} \right]$$

Splitting the double sum into diagonal ($i = j$) and off-diagonal ($i \ne j$) terms:

$$\sum_{i, j} e^{-i k \cdot (x_i - x_j)} = \sum_{i=j} 1 + \sum_{i \ne j} e^{-i k \cdot (x_i - x_j)} = N + \sum_{i \ne j} e^{-i k \cdot (x_i - x_j)}$$

Taking the expectation value:
- The diagonal terms contribute: $\frac{N}{\bar{n}^2} = \frac{\bar{n} V}{\bar{n}^2} = \frac{V}{\bar{n}}$.
- The off-diagonal terms correlate through the true underlying galaxy power spectrum: $V P_{\rm true}(k)$.

Equating the total power:

$$V P_{\rm obs}(k) = V P_{\rm true}(k) + \frac{V}{\bar{n}}$$

$$P_{\rm obs}(k) = b_g^2 P_{\rm matter}(k) + \frac{1}{\bar{n}}$$

where $b_g$ is the linear galaxy bias factor.

## Physical Implications
1. **The $1/\bar{n}$ floor**: At small scales (large $k$), the cosmological power spectrum decays ($P(k) \propto k^{-3}$), while Poisson shot noise remains constant. The shot noise floor sets the maximum wavenumber $k_{\rm max}$ where cosmological information can be extracted.
2. **Survey design**: When designing redshift surveys (DESI, Euclid), observing deeper to increase number density $\bar{n}$ directly drives down shot noise until $\bar{n} P(k) \sim 1$ (the optimal FKP threshold).

## in the Observational Cosmology course

- the real-space twin of the $1/\bar n$ floor is the Poisson term of the counts-in-cells variance, $\sigma^2 = 1/\bar n + V^{-2}\iint\xi\,dV_1dV_2$ (notes [1.46], p. 1.39): "a discreteness effect" ([[Counts-in-cells statistics]]).
- the factor $b_g^2$ is the linear bias of notes §1.4 (p. 1.48): $\xi_{gal} = b^2\xi_{mass}$, $\Delta^2_{gal} = b^2\Delta^2_{mass}$, $\sigma^2_{gal} = b^2\sigma^2_{mass}$ ([[Clustering strength of different populations and galaxy bias]]).
- the measurement recipe in the notes (p. 1.30): density field from a flux-limited redshift survey, smoothing of the discreteness with a Gaussian kernel, FFT, binning in $k$. the relation to $\xi$ is derived in [[Power spectrum and correlation function as a Fourier pair]].
- see also [[Large-scale structure of the present-day universe]] and [[Observational_Cosmology_MOC]].

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[08_Galaxy_Clustering_Point_Processes_and_Shot_Noise]]
- [[Spatial two-point correlation function and Landy-Szalay estimator]]
- [[Feldman-Kaiser-Peacock optimal weighting for galaxy surveys]]



## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 207 to 210

## changes 2026-11-29

- added the section "in the Observational Cosmology course" (links to counts in cells, bias and the course's measurement recipe). nothing else changed.

## Linked References

- [[Feldman-Kaiser-Peacock optimal weighting for galaxy surveys]]
- [[Spatial two-point correlation function and Landy-Szalay estimator]]
- [[Astro-Statistics_and_Cosmology_MOC]]
