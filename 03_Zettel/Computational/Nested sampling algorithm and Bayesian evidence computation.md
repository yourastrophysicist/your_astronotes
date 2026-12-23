---
layout: "default"
title: "Nested sampling algorithm and Bayesian evidence computation"
---
John Skilling (2004) invented **Nested Sampling** to solve the difficult problem of computing the Bayesian evidence (marginal likelihood $\mathcal{Z}$), which standard MCMC algorithms cannot calculate efficiently.

## the bayesian evidence and model selection

in Bayes' theorem:

$$P(\boldsymbol{\theta} \mid D, M) = \frac{\mathcal{L}(\boldsymbol{\theta}) \pi(\boldsymbol{\theta})}{\mathcal{Z}}$$

the Bayesian evidence $\mathcal{Z}$ is the normalisation integral over the entire prior volume:

$$\mathcal{Z} = \int_\Omega \mathcal{L}(\boldsymbol{\theta}) \pi(\boldsymbol{\theta}) \, d^D\boldsymbol{\theta}$$

the evidence allows objective model selection via the Bayes Factor $B_{12} = \mathcal{Z}_1 / \mathcal{Z}_2$, penalizing over-parameterized models (Occam's razor).

## transformation to 1d prior mass

Skilling mapped the multidimensional integral over parameter space $\boldsymbol{\theta}$ into a 1-dimensional integral over the **prior mass** $X$:

$$X(\lambda) = \int_{\mathcal{L}(\boldsymbol{\theta}) > \lambda} \pi(\boldsymbol{\theta}) \, d^D\boldsymbol{\theta}$$

where $X \in [0, 1]$ represents the cumulative prior volume enclosed by the iso-likelihood contour $\mathcal{L}(\boldsymbol{\theta}) = \lambda$.
the evidence becomes a simple 1D integral:

$$\mathcal{Z} = \int_0^1 \mathcal{L}(X) \, dX$$

## the nested sampling algorithm

1. **initialize**: sample $N_{\text{live}}$ active points randomly from the prior $\pi(\boldsymbol{\theta})$, with initial prior mass $X_0 = 1$.
2. **iteration $i$**:
   - find the live point with the lowest likelihood: $\mathcal{L}_i = \min \mathcal{L}(\boldsymbol{\theta})$.
   - record this point and add its contribution to the evidence:

     $$\Delta \mathcal{Z}_i = \mathcal{L}_i \Delta X_i, \quad \Delta X_i = \frac{1}{2}(X_{i-1} - X_{i+1})$$

   - discard the worst point.
   - sample a **new** point from the prior subject to the strict constraint $\mathcal{L}(\boldsymbol{\theta}_{\text{new}}) > \mathcal{L}_i$.
3. **prior shrinkage**:
   at each step, the enclosed prior mass shrinks by an exponential factor:

   $$X_i = t_i X_{i-1}, \quad \langle \ln t_i \rangle = -\frac{1}{N_{\text{live}}} \implies X_i \approx \exp\left(-\frac{i}{N_{\text{live}}}\right)$$

4. **termination**:
   terminate when the remaining live points contribute negligibly to $\mathcal{Z}$ ($\Delta \mathcal{Z} < \text{tol}$), then recycle the final $K$ live points with uniform shrinkage.
5. **posteriors "for free"**:
   each point's quadrature contribution $\hat{w}_i = \mathcal{L}_i \Delta X_i$ gives its posterior importance weight $\hat{p}_i = \hat{w}_i / \hat{\mathcal{Z}}$ directly proportional to the typical set.

implemented in state-of-the-art astrophysical packages:
- `MultiNest`: partitions multimodal likelihood surfaces using bounding ellipsoids.
- `PolyChord`: uses slice sampling inside iso-likelihood contours, scaling efficiently to high dimensions ($D > 50$).
- `dynesty`: dynamic nested sampling (Higson et al. 2017; Speagle 2020) varying live points $K_i$ via an allocation weight function $I(G, i)$.

## see also

- [[Computational_Astrophysics_MOC]]
- [[10_Nested_Sampling_and_Evidence_Computation]]
- [[Exoplanet atmospheric retrieval and TauREx framework]]
- [[Affine-Invariant Ensemble MCMC with emcee]]
- [[Nested sampling as Lebesgue integration, the evidence as a one dimensional integral over prior volume]] (Astro-Statistics class version, 2026-12-02)
- [[Live and dead points in nested sampling, the constrained prior draw and its falling acceptance]]
- [[Nested sampling stopping criteria and recycling the final live points, exponential versus uniform shrinkage]]
- [[Nested sampling uncertainties, KL divergence error scaling and single-run strand bootstrapping]]
- [[Constrained prior sampling in nested sampling, MultiNest bounding ellipsoids against PolyChord slice sampling]]
- [[Dynamic nested sampling, adaptive live-point allocation and the dynesty weight function]]
- 2026-12-14 Comp Astro L13



## Vault Connections

- **Prof source**: POD_CA26_Lecture7_Nested_Sampling.pdf (174 slides), POD_CA25_Lecture7_Nested_Sampling.pdf (185 slides) and POD_CA25_Lecture6_Bayesian_methods.pdf

## Linked References

- [[Exoplanet atmospheric retrieval and TauREx framework]]
- [[Computational_Astrophysics_MOC]]


