---
title: "Nested sampling stopping criteria and recycling the final live points, exponential versus uniform shrinkage"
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

# Nested sampling stopping criteria and recycling the final live points, exponential versus uniform shrinkage

> *Stop iterating once the uniform-slab upper bound $\mathcal{L}_{(K)}\hat{X}_n$ on the remaining interior evidence becomes negligible, then recycle the final $K$ live points using uniform shrinkage inside $\hat{X}_N$.*

---

## Stopping criterion (slides 75 to 79)

At iteration $i$, split the total estimated evidence into the accumulated part from dead points and the remaining interior part inside the current iso-likelihood contour:

$$\hat{\mathcal{Z}} = \hat{\mathcal{Z}}_i + \hat{\mathcal{Z}}_{\rm in} = \sum_{j=1}^i \hat{w}_j + \hat{\mathcal{Z}}_{\rm in}.$$

Because the likelihood over the remaining prior volume $\hat{X}_n$ cannot exceed the current maximum live likelihood $\mathcal{L}_{(K)}$ (assuming a well-sampled interior), $\hat{\mathcal{Z}}_{\rm in}$ is bounded by a uniform slab:

$$\hat{\mathcal{Z}} \lesssim \sum_{j=1}^i \hat{w}_j + \mathcal{L}_{(K)}\,\hat{X}_n.$$

We stop when the fraction of total evidence already accounted for exceeds a chosen threshold $f$ (e.g., $f$ close to $1$, or equivalently $\ln(\hat{\mathcal{Z}}_i + \hat{\mathcal{Z}}_{\rm in}) - \ln\hat{\mathcal{Z}}_i < \text{tol}$):

$$\frac{\hat{\mathcal{Z}}_i}{\hat{\mathcal{Z}}_i + \hat{\mathcal{Z}}_{\rm in}} > f.$$

---

## Recycling the final $K$ live points (slides 80 to 86)

Once the stopping criterion triggers after $N$ dead points, the $K$ remaining live points still occupy the interior volume $\hat{X}_N$ and sit near the posterior peak. Discarding them wastes the highest-likelihood evaluations. Instead, we sort the remaining $K$ live points in ascending likelihood and fold them in as the final $k = 1, \dots, K$ samples with **uniform shrinkage** (since they are uniformly distributed in prior volume across $[0, \hat{X}_N]$, without replacement):

$$\ln \mathbb{E}[X_{N+k}] = \underbrace{\sum_{i=1}^N \ln\left(\frac{K}{K+1}\right)}_{\text{Exponential Shrinkage}} + \underbrace{\sum_{j=1}^k \ln\left(\frac{K - j + 1}{K - j + 2}\right)}_{\text{Uniform Shrinkage}}.$$

**Telescoping check (`my check`):**
Multiplying the uniform-shrinkage factors from $j=1$ to $k$ telescopes cleanly:

$$\prod_{j=1}^k \frac{K - j + 1}{K - j + 2} = \frac{K - k + 1}{K + 1},$$

so the $K$ recycled points divide the remaining prior mass $\hat{X}_N$ into equal slices $\Delta X = \hat{X}_N / (K + 1)$.

![comp 2026-12-14 p085 recycling shrinkage](../../assets/images/comp_2026-12-14_p085_recycling_shrinkage.png)
*Exponential shrinkage during the main nested sampling loop followed by uniform shrinkage when recycling the final $K$ live points* (SL85)

---

## Related
- [[Nested sampling algorithm and Bayesian evidence computation]]
- [[Prior volume shrinkage in nested sampling and the maximum of N uniform variables]]
- [[Dynamic nested sampling, adaptive live-point allocation and the dynesty weight function]]
- [[10_Nested_Sampling_and_Evidence_Computation]]
- Lecture: 2026-12-14 Comp Astro L13, slides SL75–SL86
