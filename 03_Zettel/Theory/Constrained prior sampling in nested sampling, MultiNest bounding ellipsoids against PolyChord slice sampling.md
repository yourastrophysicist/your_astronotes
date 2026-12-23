---
title: "Constrained prior sampling in nested sampling, MultiNest bounding ellipsoids against PolyChord slice sampling"
type: zettel
created: 2026-12-14
moc:
  - "[[Computational_Astrophysics_MOC]]"
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - bayesian
  - nested-sampling
---

# Constrained prior sampling in nested sampling, MultiNest bounding ellipsoids against PolyChord slice sampling

> *Naive rejection from the prior fails exponentially as $X_i \to 0$, so practical nested samplers either bound the iso-likelihood region with ellipsoids or balls (`MultiNest`, Buchner) or evolve copies of live points via MCMC, slice sampling (`PolyChord`), or HMC.*

---

## Method 0: Naive sampling from the prior (slides 108 to 109)

Drawing directly from the unconstrained prior $\pi(\Theta)$ and rejecting $\mathcal{L}(\Theta) \le \mathcal{L}_i$ has acceptance probability $P_{\rm acc} = X_i \approx e^{-i/K}$. It becomes exponentially more inefficient as the run progresses and breaks down in $D > 3$.

---

## Method 1: Constrained uniform sampling (slides 110 to 113)

- **Idea**: Transform the prior to a uniform unit hypercube $[0, 1]^D$, bound the current live points in real time, and sample uniformly within the bounding volume (accepting if $\mathcal{L} > \mathcal{L}_i$).
- **Two core issues** (SL111–SL112):
  1. How to ensure bounds always encompass the full iso-likelihood contour (addressed by **bootstrapping** live points to expand/validate bounds).
  2. How to build flexible bounds for curved, ring-like, or multimodal posteriors:
     - **Ellipsoids (`MultiNest`, Feroz et al. 2009)**: K-means / expectation-maximization clustering partitions live points into overlapping bounding ellipsoids.
     - **Balls / Cubes (Buchner 2014, RadFriends / `UltraNest`)**: places equal-radius spheres or hypercubes centered on every live point, calibrated by leave-one-out / bootstrapping.

![comp 2026-12-14 p113 multinest radfriends](../../assets/images/comp_2026-12-14_p113_multinest_radfriends.png)
*Constrained uniform sampling via MultiNest bounding ellipsoids (Feroz et al. 2009) and balls/cubes (Buchner 2014)* (SL113)

---

## Method 2: "Evolving" previous samples (slides 114 to 117)

- **Idea**: Duplicate a current live point and evolve it via a constrained transition kernel staying inside $\mathcal{L}(\Theta) > \mathcal{L}_i$:
  - **Random Walks (MCMC)**: Metropolis steps within the hard likelihood wall.
  - **Slice Sampling (`PolyChord`, Handley et al. 2015)**: 1D slice sampling along random/whitened directions; scales polynomially with dimension $D$.
  - **Random Trajectories (HMC)**: Hamiltonian / reflective trajectories bouncing off the iso-likelihood boundary.
- **Two core issues** (SL117): ensuring evolved points are independent of their starting live point (**thinning** / sufficient chain length) and generating efficient proposals aligned with local degeneracies.

![comp 2026-12-14 p117 evolving samples](../../assets/images/comp_2026-12-14_p117_evolving_samples.png)
*Evolving live points inside the likelihood constraint via MCMC random walks, PolyChord slice sampling, or HMC trajectories* (SL117)

---

## Multimodal benchmarks (slides 118 to 119, 155)

Standard stress tests from Feroz et al. (2013):
- **Gaussian Shells**: two thin, sharply curved rings of high likelihood in 2D/higher-D space.
- **Eggbox**: a periodic grid of many isolated peaks ($250$ height scale) testing mode discovery and weight accuracy without missing modes.

---

## Related
- [[Live and dead points in nested sampling, the constrained prior draw and its falling acceptance]]
- [[Nested sampling algorithm and Bayesian evidence computation]]
- [[Dynamic nested sampling, adaptive live-point allocation and the dynesty weight function]]
- [[10_Nested_Sampling_and_Evidence_Computation]]
- Lecture: 2026-12-14 Comp Astro L13, slides SL107–SL119
