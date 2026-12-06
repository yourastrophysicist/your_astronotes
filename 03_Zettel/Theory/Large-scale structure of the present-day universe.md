---
layout: "default"
title: "Large-scale structure of the present-day universe"
---
the **large-scale structure** (LSS) is the pattern of walls, filaments, clusters and voids traced by galaxies on scales from a few to a few hundred Mpc. it is strongly inhomogeneous on small scales and fades into statistical homogeneity on the largest ones. this note is the entry point to Section 1 of the course.

## definition

Wikipedia: "The large-scale structure of the universe is the term in cosmology for the character of matter distribution at the scale of the" entire observable universe ([Observable universe, Large-scale structure](https://en.wikipedia.org/wiki/Observable_universe#Large-scale_structure)). the same section says that beyond roughly 30 to 200 Mpc no further structure appears, and calls this the "End of Greatness".

the professor's framing (notes, Section 1, p. 1.1 to 1.2): we accept the Cosmological Principle and at the same time study a highly inhomogeneous universe. the two are reconciled because "the inhomogeneity in the matter distribution appears to be very strong on small cosmological scales, but degrade quickly on larger scales, such that by averaging the cosmic field on scales larger than a few hundred Mpc we obtain an essentially homogeneous Universe." quantifying this is **statistical cosmology** (p. 1.3).

## what the surveys show

the course builds the picture with three samples of increasing depth (notes p. 1.2, slides 2 and 3):

| sample | depth | what we see |
|---|---|---|
| CfA redshift survey, strip $8.5° < \delta < 44.5°$ | $cz < 15\,000$ km/s, about 210 Mpc | filaments, walls, voids, fingers of God (Virgo near the centre) |
| Las Campanas redshift survey | $cz < 60\,000$ km/s, about 800 Mpc | same clusters and voids on small scales, homogeneous on the largest |
| 31 000 brightest radio galaxies at 6 cm (Gregory & Condon 1991) | $z \sim 1$, thousands of Mpc | a completely random-looking distribution |

the conversion used in the notes is the Hubble law with $c/H_0 \approx 4200$ Mpc: $15\,000$ km/s gives $z = 0.05$ and $d \approx 4200 \times 0.05 = 210$ Mpc.

![obscos_deck_ch1_s02.png](../../assets/images/obscos_deck_ch1_s02.png)
*CfA redshift survey slice out to $v < 15\,000$ km/s ($d < 210$ Mpc): "from a highly dishomogeneous and structured Universe on small scales" (Rodighiero slides, Chapter 1, slide 2).*

![obscos_deck_ch1_s03.png](../../assets/images/obscos_deck_ch1_s03.png)
*Left: Las Campanas redshift survey wedges (11 263 galaxies north, 12 434 south) out to $v < 60\,000$ km/s ($d < 800$ Mpc). Right: the 31 000 brightest radio galaxies at 6 cm in the northern sky, $z \sim 1$ (Gregory & Condon 1991), "toward homogeneity to larger scales" (Rodighiero slides, Chapter 1, slide 3; course notes Fig. 3, p. 1.5).*

slides 4 to 7 show the Millennium Simulation and the cosmic web: galaxies sit on nodes and filaments of a dark-matter network with voids in between. the later 2dFGRS and SDSS samples are the ones used for the modern $\xi(r)$, $\xi(r_p,\pi)$ and $P(k)$ measurements (see [[Redshift-space distortions]], [[Power spectrum and correlation function as a Fourier pair]]).

a caveat the notes put up front (p. 1.2): galaxies and radio sources are only tracers. they are a small fraction of the mass, so their clustering differs from that of the matter by a **bias** ([[Clustering strength of different populations and galaxy bias]]).

## the toolkit of Section 1

| tool | what it measures | note |
|---|---|---|
| angular $w(\theta)$ | excess pairs on the sky | [[Angular two-point correlation function]] |
| spatial $\xi(r)$ | excess pairs in 3D, $(r/r_0)^{-\gamma}$ | [[Spatial two-point correlation function and Landy-Szalay estimator]] |
| Limber equation | $w(\theta)$ to $\xi(r)$ | [[Limber equation]] |
| $\xi(r_p,\pi)$ | peculiar velocities | [[Redshift-space distortions]] |
| $r_0$ vs population | halo mass, bias | [[Clustering strength of different populations and galaxy bias]] |
| 3-point and higher | non-Gaussianity | [[Higher-order correlation functions]] |
| $P(k)$, $\sigma_8$ | power per scale | [[Power spectrum and correlation function as a Fourier pair]] |
| $P(k) \propto k^n$, $n=1$ | initial conditions | [[Mass fluctuation spectrum and the Harrison-Zeldovich spectrum]] |
| $P_n(V)$ | variance, skewness | [[Counts-in-cells statistics]] |
| genus | connectivity | [[Topology of large-scale structure and the genus statistic]] |

## fractal analyses and the homogeneity scale

Wikipedia: "In physical cosmology, fractal cosmology is a set of minority cosmological theories which state that the distribution of" matter is fractal on all scales ([Fractal cosmology](https://en.wikipedia.org/wiki/Fractal_cosmology)). the same page reports the SDSS result that "things do indeed smooth out above 100 Megaparsecs" and the WiggleZ result of Scrimgeour et al. (2012), homogeneity "beyond a scale around 70 Mpc/h".

the professor treats it as "today of mostly historical interest" (notes §1.3.2, p. 1.41). the derivation:

1. **mass around a galaxy.** the mean mass within $r$ of a galaxy is $\bar\rho\,[\tfrac{4}{3}\pi r^3 + 4\pi\int_0^r \xi r'^2 dr']$ (from [1.2]). where $\xi \gg 1$ the second term dominates.
2. **insert the power law.** with $\xi = (r/r_0)^{-\gamma}$, $\int_0^r r'^{2-\gamma}dr' \propto r^{3-\gamma}$, so
$$M(<r) \propto r^{3-\gamma} \equiv r^D, \qquad D = 3 - \gamma \simeq 1.2 \qquad [1.47]$$
3. **read the dimension.** filaments give $D = 1$, sheets $D = 2$, a uniformly filled volume $D = 3$.
4. **large scales.** for $r \gg r_0$, $\xi \to 0$ and $M \propto r^3$: $D \to 3$.

check: a pure fractal with fixed $D < 3$ has a mean density $\propto r^{D-3}$ that falls with sample depth, and a correlation length that grows with sample size. the observed scaling of $w(\theta)$ with depth ([1.7]) and the fixed $r_0$ rule this out. the notes: a constant $D \simeq 1.2$ on all scales "would be a tragedy for cosmology", but $D$ in fact increases with scale towards 3.

## the three general problems (notes §1.4, p. 1.47 to 1.49)

- **bias**: galaxies are not mass. linear bias $b = \delta_{gal}/\delta_{mass}$ multiplies $\xi$, $\Delta^2$ and $\sigma^2$ by $b^2$.
- **redshift-space distortions**: distances come from redshifts, polluted by peculiar velocities. a nuisance, but also a measurement of the velocities.
- **cosmic variance**: a finite volume may not be a fair sample. rare objects (rich clusters, bright quasars), the power spectrum on the largest scales, and the CMB at large angles all suffer from it.

other statistics mentioned only briefly: friends-of-friends percolation (the percolation parameter $B_C = b/L$ is lower for filamentary distributions) and void statistics.

## where it goes wrong

- saying the universe "is homogeneous". it is statistically homogeneous: its statistics do not depend on position. a single slice is far from uniform.
- forgetting that a survey sees galaxies, not mass. every LSS number carries a bias.
- reading the CfA fingers of God as real elongated structures. they are a redshift-space artefact of virial motions in clusters.
- quoting a homogeneity scale without the method: "a few hundred Mpc" (course notes, by eye), about 100 Mpc (SDSS) and about $70\,h^{-1}$ Mpc (WiggleZ) come from different criteria.

## what the professor stresses

- the deck opens with the depth sequence CfA, Las Campanas, radio sources: structure on small scales, homogeneity on large ones (slides 2 and 3).
- "How to quantitatively quantify the cosmological LSS? ⇒ Correlation Functions" (slide 8).
- the final summary (notes p. 1.49): Cosmological Principle on large scales, scale invariance of $P(k)$ and $\xi$, no deviation from Gaussianity on large scales from topology, filaments and meatballs turning on at smaller scales through non-linear collapse.
- the three caveats: bias, redshift-space distortions, cosmic variance.

likely oral questions:
1. *how can the Cosmological Principle hold if we see walls and voids?* it holds statistically, averaged over a few hundred Mpc; the depth sequence CfA, Las Campanas, radio sources shows the transition.
2. *what is the fractal dimension of the galaxy distribution?* $D = 3 - \gamma \simeq 1.2$ where $\xi \gg 1$, tending to 3 on large scales. a pure fractal would make density fall with depth.
3. *what are the main systematic problems of LSS statistics?* bias, redshift-space distortions, cosmic variance.

## see also

- [[Cosmological principle]]
- [[Spatial two-point correlation function and Landy-Szalay estimator]]
- [[Matter power spectrum and BAO]]
- [[N-body simulations]]
- [[Surveys to remember]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes (Franceschini/Rodighiero), Section 1, p. 1.1 to 1.5 (PDF pages 33 to 37), §1.3.2 p. 1.41 (PDF 73), §1.4 p. 1.47 to 1.49 (PDF 79 to 81).
- Rodighiero slides, Chapter 1, slides 1 to 8.
- Wikipedia, [Observable universe, Large-scale structure](https://en.wikipedia.org/wiki/Observable_universe#Large-scale_structure); [Fractal cosmology](https://en.wikipedia.org/wiki/Fractal_cosmology).
- Scrimgeour M. et al. 2012, MNRAS 425, 116, "The WiggleZ Dark Energy Survey: the transition to large-scale cosmic homogeneity", [arXiv:1205.6812](https://arxiv.org/abs/1205.6812).
- Gregory & Condon 1991, radio-source map as cited in the notes (Fig. 3); full reference not given there.
