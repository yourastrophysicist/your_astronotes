---
layout: "default"
title: "Counts-in-cells statistics"
---
**counts in cells** $P_n(V)$ is the probability of finding $n$ galaxies in a randomly placed volume $V$. its second moment is the Poisson term plus the volume-averaged $\xi$; its third moment (skewness) brings in the 3-point function. it measures clustering on large scales where pair counts are noisy, and it was one of the first methods ever used, by Hubble himself.

## definition

there is no Wikipedia article on counts in cells; the definition is the professor's (notes §1.3.1, p. 1.38 to 1.40; slides 68 to 70): "this is defined as the probability of finding $n$ objects in a randomly placed volume $V$". it is "an alternative simple but useful way of measuring the correlations properties of galaxies on large scales which does not suffer from some of the problems of the correlation functions."

## the formula

with $\bar n = n_V V$ the expected number in a cell:

$$\boxed{\,\sigma^2 = \left\langle\left(\frac{dn}{\bar n}\right)^2\right\rangle = \frac{1}{\bar n} + \frac{1}{V^2}\iint_V \xi(r_{12})\,dV_1\,dV_2\,} \qquad [1.46]$$

$$\gamma = \left\langle\left(\frac{dn}{\bar n}\right)^3\right\rangle = \frac{1}{\bar n^2} + \frac{3\sigma^2}{\bar n} + \frac{1}{V^3}\iiint_V \zeta(r_{12}, r_{13}, r_{23})\,dV_1\,dV_2\,dV_3 \qquad [1.46\text{bis}]$$

## the derivation of [1.46]

1. **split the cell.** divide $V$ into sub-cells so small that each holds $n_k = 0$ or 1. then $n = \sum_k n_k$ and $\langle n\rangle = \int n_V dV = n_V V = \bar n$.
2. **square.** $\langle n^2\rangle = \sum_k\langle n_k^2\rangle + \sum_{k \ne l}\langle n_k n_l\rangle$.
3. **diagonal term.** $n_k^2 = n_k$ because $n_k$ is 0 or 1, so $\sum_k\langle n_k^2\rangle = \bar n$.
4. **off-diagonal term.** by the definition [1.1], $\langle n_k n_l\rangle = n_V^2[1 + \xi(r_{kl})]dV_kdV_l$, so the sum is $n_V^2\iint[1 + \xi_{12}]dV_1dV_2 = \bar n^2 + n_V^2\iint\xi_{12}dV_1dV_2$.
5. **normalise.** $\sigma^2 = \langle n^2\rangle/\bar n^2 - 1 = \dfrac{n_V V}{n_V^2V^2} - 1 + 1 + \dfrac{n_V^2}{n_V^2V^2}\iint\xi_{12}\,dV_1dV_2$, which is [1.46].

meaning of the two terms (slide 69): $1/\bar n$ is the Poisson term, a discreteness effect; the integral is the "(positive or negative) contribution to the variance on the scale corresponding to the volume V due to the excess (or defect) of probability measured by the correlation function". "The graininess of the matter distribution increases with the degree of correlation."

the third moment follows the same way, adding a triple sum whose fully connected part is the reduced 3-point function $\zeta$ of [1.4] ([[Higher-order correlation functions]]). a Gaussian distribution is symmetric and has $\gamma = 0$ apart from the discreteness terms; a non-zero $\zeta$ term measures how asymmetric filled parts and voids are.

checks:
- no clustering: $\sigma^2 = 1/\bar n$, the Poisson variance of $n$ divided by $\bar n^2$.
- the integral term is $\sigma^2(R)$ of the continuous field for a top-hat cell, i.e. [1.44] of [[Power spectrum and correlation function as a Fourier pair]]: counts in cells measure the same quantity that normalises $P(k)$ through $\sigma_8$.
- this $1/\bar n$ is the real-space form of the $1/\bar n$ shot noise added to $P(k)$ ([[Galaxy power spectrum and Poisson shot noise]]).

## the full distribution

moments give only a "crude description". the alternative is the whole $P_n(V)$, compared with simulations because analytic forms are hard (notes p. 1.39). Fig. 22 (QDOT survey of IRAS galaxies) compares data, a Poisson model and a CDM simulation for spheres of increasing radius.

![obscos_deck_ch1_s70.png](../../assets/images/obscos_deck_ch1_s70.png)
*Counts-in-cells distributions (number of cells against relative density) for QDOT IRAS galaxies, a CDM simulation and a Poisson distribution, for Gaussian spheres of increasing radius from top (a, "small spheres") to bottom (c, "large spheres"). the Poisson curve is too narrow and peaked; the data are broad and skewed for small cells and become more symmetric for large ones (Rodighiero slides, Chapter 1, slide 70; course notes Fig. 22, p. 1.40).*

## worked numbers

power-law $\xi = (r/r_0)^{-\gamma}$ in a sphere of radius $R$ (my check, using the standard result for the volume average of a power law): $\bar\xi(R) = \dfrac{72}{(3-\gamma)(4-\gamma)(6-\gamma)2^\gamma}\left(\dfrac{r_0}{R}\right)^\gamma$. for $\gamma = 1.8$ the prefactor is $72/(1.2 \times 2.2 \times 4.2 \times 3.48) \approx 1.87$. with $r_0 = 5\,h^{-1}$ Mpc and $R = 8\,h^{-1}$ Mpc: $\bar\xi \approx 1.87 \times 0.625^{1.8} \approx 0.80$, so $\sigma_{8,gal} \approx 0.9$, close to the "$\sigma(R)$ close to unity for $R = 8\,h^{-1}$ Mpc" of the notes.

## where it goes wrong

- forgetting to subtract the $1/\bar n$ term. for sparse samples it dominates and mimics clustering.
- reading the skewness as primordial: gravitational collapse makes $P_n(V)$ skewed on small scales (many empty cells, a few very full ones). symmetry returns only on large scales (notes p. 1.40, to be discussed in Chap. 3.3).
- treating the two moments as complete. for a non-Gaussian field all moments are needed, or the full $P_n(V)$.

## what the professor stresses

- the definition and the derivation of the second moment with sub-cells holding 0 or 1 galaxy (slides 68 and 69, from a textbook page, eqs. 16.7.2 to 16.7.4).
- the two terms: Poissonian and correlation (slide 69).
- skewness and the 3-point function [1.46bis].
- the QDOT comparison: a random distribution "is highly inconsistent with the data", too peaked; data broad with many empty and many crowded cells (notes p. 1.40).
- use: measure $\xi$ and $P(k)$ on very large scales where direct estimates are noisy.

likely oral questions:
1. *derive the variance of counts in cells.* steps 1 to 5; result [1.46].
2. *what does the skewness tell you?* the asymmetry between voids and over-dense regions, through the 3-point function; zero for a Gaussian field.
3. *why does $P_n(V)$ become more symmetric for larger cells?* larger cells probe the linear, still Gaussian regime (and the central limit theorem).

## see also

- [[Large-scale structure of the present-day universe]]
- [[Spatial two-point correlation function and Landy-Szalay estimator]]
- [[Higher-order correlation functions]]
- [[Power spectrum and correlation function as a Fourier pair]]
- [[Galaxy power spectrum and Poisson shot noise]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 1, §1.3.1 p. 1.38 to 1.40 (PDF pages 70 to 72), eqs. [1.46], [1.46bis], Fig. 22.
- Rodighiero slides, Chapter 1, slides 68 to 70.
- Peebles P. J. E. 1980, *The Large-Scale Structure of the Universe*, Princeton (the volume-averaged power-law $\bar\xi$).
