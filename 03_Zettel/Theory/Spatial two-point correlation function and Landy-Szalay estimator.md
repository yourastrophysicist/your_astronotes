---
layout: "default"
title: "Spatial two-point correlation function and Landy-Szalay estimator"
---
# Spatial two-point correlation function and Landy-Szalay estimator

The spatial two-point correlation function $\xi(r)$ quantifies the excess clustering probability of galaxies over a random, homogeneous Poisson distribution. Measuring $\xi(r)$ in galaxy redshift surveys requires edge-correction estimators that minimize estimator variance and boundary biases. For galaxies it is a power law, $\xi(r) = (r/r_0)^{-\gamma}$ with $r_0 \simeq 5\,h^{-1}$ Mpc and $\gamma \simeq 1.8$.

## definition

Wikipedia: "In astronomy, a correlation function describes the distribution of objects (often stars or galaxies) in the universe." ([Correlation function (astronomy)](https://en.wikipedia.org/wiki/Correlation_function_(astronomy))).

the professor's framing (notes [1.1], p. 1.5; slide 8), following Coles & Lucchin: $\xi$ is defined through the joint probability of one galaxy in $dV_1$ and a second at distance $r_{12}$ in $dV_2$,

$$\delta^2 P = n_V^2\,[1 + \xi(r_{12})]\,dV_1\,dV_2 \qquad [1.1]$$

$r_{12}$ is a scalar because of isotropy. $\xi = 0$ random, $\xi > 0$ "sources stay together", $\xi < 0$ "sources avoid other sources": it "quantifies the excess or defect of probability to have closeby objects". the correlation functions were introduced by Totsuji & Kihara (1969) and exploited systematically by Peebles and collaborators (notes p. 1.4).

## Definition of the Two-Point Correlation Function

Let $dV_1$ and $dV_2$ be two infinitesimal volume elements separated by distance $r$. The joint probability $dP$ of finding a galaxy in both volumes is:

$$dP = \bar{n}^2 \left[ 1 + \xi(r) \right] dV_1 dV_2$$

where $\bar{n}$ is the mean spatial number density.
- $\xi(r) > 0$: Clustering (excess galaxies relative to random).
- $\xi(r) = 0$: Pure Poisson random distribution.
- $\xi(r) < 0$: Anti-clustering / exclusion.

In terms of the continuous density contrast $\delta(x) \equiv \frac{\rho(x) - \bar{\rho}}{\bar{\rho}}$:

$$\xi(r) = \mathbb{E}[\delta(x)\delta(x+r)]$$

the notes prove this equivalence in [1.29] and [1.30]: the covariance function $\langle\Delta(\vec x)\Delta(\vec x + \vec r)\rangle$ of the continuous field and $\xi(r)$ of the point sample "are essentially the same thing" (see [[Power spectrum and correlation function as a Fourier pair]]).

## the integral constraint

the mean number of neighbours within $r$ of a galaxy (notes [1.2], slide 9):

$$\langle N(r)\rangle = \frac{4\pi}{3}n_V r^3 + 4\pi n_V\int_0^r \xi(r_{12})\,r_{12}^2\,dr_{12} \qquad [1.2]$$

the second term is the excess over random. if $n_V$ is the true mean density, averaged over a large enough volume, this excess must vanish as $r \to \infty$:

$$\lim_{r\to\infty}\int_0^r \xi(r')\,r'^2\,dr' = 0$$

so "if $\xi(r)$ assumes positive values on a given range of scales, it should get negative values on other scales to bring the integral to zero on average" (slide 9). in a finite survey the same constraint holds over the survey volume, which drags the measured $\xi$ low at large $r$.

## Estimators and Pair Counting

To measure $\xi(r)$ in a survey with complex geometric boundaries, masks, and radial selection functions, we generate a synthetic random catalog containing $N_R \gg N_D$ points with the exact same spatial footprint and selection function.

Define the normalized pair counts in distance bin $[r, r+\Delta r]$:
- $DD(r)$: Data-Data pairs, normalized by $N_D(N_D-1)/2$.
- $DR(r)$: Data-Random pairs, normalized by $N_D N_R$.
- $RR(r)$: Random-Random pairs, normalized by $N_R(N_R-1)/2$.

the notes use the same estimators as for $w(\theta)$, [1.5] and [1.5b], with 3D separations (p. 1.9). see [[Angular two-point correlation function]].

### Classical Estimators
1. **Peebles-Hauser (1974)**:

   $$\hat{\xi}_{\rm PH}(r) = \frac{DD(r)}{RR(r)} - 1$$

   Suffers from severe variance because survey boundary edge effects introduce first-order errors in the mean density estimation ($\text{Var} \propto 1/\bar{n}$).

2. **Davis-Peebles (1983)**:

   $$\hat{\xi}_{\rm DP}(r) = \frac{DD(r)}{DR(r)} - 1$$

## The Landy-Szalay Estimator (1993)

Landy and Szalay proved that the optimal minimum-variance estimator is:

$$\hat{\xi}_{\rm LS}(r) = \frac{DD(r) - 2DR(r) + RR(r)}{RR(r)}$$

### Mathematical Superiority
By Taylor-expanding the fluctuation in the observed galaxy number density:

$$\text{Var}\left(\hat{\xi}_{\rm LS}\right) = \frac{1 + \xi(r)}{RR(r)} \approx \frac{1}{RR(r)}$$

whereas for Peebles-Hauser:

$$\text{Var}\left(\hat{\xi}_{\rm PH}\right) \approx \frac{1 + \xi(r)}{RR(r)} + \frac{4}{N_D}$$

The $-2DR$ cross-term cancels first-order density estimation fluctuations $\mathcal{O}(1/\sqrt{N_D})$, leaving only second-order residual variance. The Landy-Szalay estimator is the uncontested standard across all modern cosmological galaxy surveys (SDSS, BOSS, DESI).

## the power law and the correlation length

from the APM slope via the [[Limber equation]], then confirmed directly in redshift surveys (notes [1.9], [1.11], p. 1.12; slide 17):

$$\boxed{\,\xi(r) = \left(\frac{r}{r_{0g}}\right)^{-\gamma}, \qquad \gamma \simeq 1.8, \qquad r_{0g} \simeq 5\,h^{-1}\,\text{Mpc} \quad (0.1 < r < 10\,h^{-1}\,\text{Mpc})\,} \qquad [1.11]$$

meaning of $r_0$: $\xi(r_0) = 1$, a factor 2 excess probability of a neighbour over random. it "roughly makes a transition from the linear to the non-linear regime". "The length $r_{0g}$ is a measure of the correlation strength" (slide 17).

on larger scales $\xi$ falls faster. from the double power law of $w(\theta)$ the notes infer (notes [1.14], p. 1.19; slide 32):

$$\xi(r) \propto \begin{cases} r^{-1.8} & \text{small } r \\ r^{-4} & \text{large } r \end{cases} \qquad [1.14]$$

the $r^{-4}$ tail is what fixes the large-scale spectral index $n \simeq 1$ ([[Mass fluctuation spectrum and the Harrison-Zeldovich spectrum]]).

![obscos deck ch1 s19](../../assets/images/obscos_deck_ch1_s19.png)
*Galaxy $\xi(r)$ at the present epoch over $0.1$ to $100\,h^{-1}$ Mpc: model galaxies (red), 2dFGRS data (blue), and the dark matter (dashed green), with $\xi = 1$ reached at $r_0 \sim 6\,h^{-1}$ Mpc. the slide's caption notes that the galaxy $\xi$ is close to a power law below $20\,h^{-1}$ Mpc while the dark matter one is not (Rodighiero slides, Chapter 1, slide 19).*

### dependence on luminosity and colour

SDSS projected correlation functions (notes Fig. 5, p. 1.13; slide 18, Wang et al. 2007): brighter galaxies cluster more strongly, and red galaxies cluster more strongly than blue ones at the same luminosity, because red galaxies live preferentially in clusters. the completed SDSS analysis is Zehavi et al. (2011). this is a first sign of bias ([[Clustering strength of different populations and galaxy bias]]).

## worked numbers

neighbour excess at $r = r_0$ (my check). with the power law in [1.2],

$$\langle N(r)\rangle = \frac{4\pi}{3}n_V r^3\left[1 + \frac{3}{3-\gamma}\left(\frac{r_0}{r}\right)^\gamma\right]$$

at $r = r_0$ and $\gamma = 1.8$ the bracket is $1 + 3/1.2 = 3.5$: a galaxy has 2.5 times more neighbours within $r_0$ than a random point. the factor 2 in the definition of $r_0$ refers to the local density at $r_0$, not to the integrated count.

## where it goes wrong

- confusing $\xi(r_0) = 1$ (local excess 2) with the integrated excess within $r_0$ (2.5 for $\gamma = 1.8$).
- quoting $r_0$ without $h$: $5\,h^{-1}$ Mpc is about 7 Mpc for $h = 0.7$ (my check).
- extrapolating the power law: it integrates to infinity at large $r$ when $\gamma < 3$, which violates the integral constraint. the real $\xi$ steepens to $r^{-4}$ and goes negative.
- measuring $\xi(s)$ in redshift space and calling it $\xi(r)$: on small scales fingers of God lower it, on large scales the Kaiser effect raises it. use $w_p(r_p)$ ([[Redshift-space distortions]]).

## what the professor stresses

- the definition [1.1] with the three sign cases and "quantifies the excess or defect of probability" (slide 8).
- the integral constraint, "!! lim ⇒ +inf = 0 !!" (slide 9).
- $\gamma \sim 1.8$ from Limber, $r_0 \simeq 5\,h^{-1}$ Mpc, and $r_0$ as the measure of clustering strength (slides 16, 17, 19).
- luminosity and colour dependence (slide 18).

likely oral questions:
1. *define $\xi(r)$ and $r_0$.* [1.1]; $\xi(r_0) = 1$, about $5\,h^{-1}$ Mpc for normal galaxies.
2. *why must $\xi$ become negative somewhere?* [1.2] with $n_V$ the true mean: the integrated excess vanishes on large scales.
3. *what is the difference between DD/RR and Landy-Szalay?* LS cancels the first-order error from the mean density and edges, so it has lower variance.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Observational_Cosmology_MOC]]
- [[Large-scale structure of the present-day universe]]
- [[Angular two-point correlation function]]
- [[Limber equation]]
- [[Redshift-space distortions]]
- [[Higher-order correlation functions]]
- [[08_Galaxy_Clustering_Point_Processes_and_Shot_Noise]]
- [[Galaxy power spectrum and Poisson shot noise]]
- [[Feldman-Kaiser-Peacock optimal weighting for galaxy surveys]]

## sources

- course notes (Franceschini/Rodighiero), Section 1, p. 1.4 to 1.6, 1.12 to 1.13, 1.19 (PDF pages 36 to 38, 44 to 45, 51), eqs. [1.1], [1.2], [1.9], [1.11], [1.14].
- Rodighiero slides, Chapter 1, slides 8, 9, 16 to 19, 32.
- Wikipedia, [Correlation function (astronomy)](https://en.wikipedia.org/wiki/Correlation_function_(astronomy)).
- Landy S. D. & Szalay A. S. 1993, ApJ 412, 64 (not on arXiv).
- Zehavi I. et al. 2011, ApJ 736, 59, "Galaxy Clustering in the Completed SDSS Redshift Survey: The Dependence on Color and Luminosity", [arXiv:1005.2413](https://arxiv.org/abs/1005.2413).
- Hawkins E. et al. 2003, MNRAS 346, 78, "The 2dF Galaxy Redshift Survey: correlation functions, peculiar velocities and the matter density of the Universe", [arXiv:astro-ph/0212375](https://arxiv.org/abs/astro-ph/0212375).

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 198 to 206

## changes 2026-11-29

- added the Observational Cosmology material (definition [1.1], integral constraint [1.2], power law [1.11] and [1.14], luminosity and colour dependence, figure, exam questions, sources). original Astro-Statistics text kept unchanged.

## Linked References

- [[Feldman-Kaiser-Peacock optimal weighting for galaxy surveys]]
- [[Galaxy power spectrum and Poisson shot noise]]
- [[Astro-Statistics_and_Cosmology_MOC]]
