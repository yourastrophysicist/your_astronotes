---
title: "Nested sampling uncertainties, KL divergence error scaling and single-run strand bootstrapping"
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

# Nested sampling uncertainties, KL divergence error scaling and single-run strand bootstrapping

> *The log-evidence variance scales as $\mathbb{V}[\ln\hat{\mathcal{Z}}] \sim H(\pi\mid p)/K$ from Poisson fluctuations in reaching the typical set, and both statistical and sampling errors can be simulated from a single run by bootstrapping its $K$ single-point strands.*

---

## Two sources of uncertainty (slides 88 to 91)

Nested sampling errors split into two distinct components (Skilling 2006; Keeton 2011; Higson et al. 2018):
1. **Statistical uncertainties**: the true prior volumes $X_i$ at each contour $\mathcal{L}_i$ are unknown and must be replaced by stochastic/expected shrinkage estimates.
2. **Sampling uncertainties**:
   - Finite number of steps $N$ (counting / Poisson fluctuations) to reach the posterior mass.
   - Discrete point estimates along iso-likelihood contours.
   - Particle path dependencies (correlations between dead points along a trajectory).

![comp 2026-12-14 p091 uncertainties](../../assets/images/comp_2026-12-14_p091_uncertainties.png)
*Statistical uncertainties (unknown prior volumes) versus sampling uncertainties (counting, discrete contours, path dependencies)* (SL91)

---

## KL divergence and Poisson error scaling (slides 92 to 99)

Define the **Kullback–Leibler (KL) divergence** ("information gained") from prior $\pi(\Theta)$ to posterior $p(\Theta)$:

$$H(\pi \mid p) \equiv \int_{\Omega_\Theta} p(\Theta)\ln\frac{p(\Theta)}{\pi(\Theta)}\,d\Theta.$$

Because the typical set sits around $X_H \sim e^{-H}$ and each step advances by $\mathbb{E}[\Delta\ln X] \approx 1/K$, the number of steps $N$ to traverse from prior to posterior is a Poisson-like count with mean and variance:

$$\mathbb{V}[N] = \mathbb{E}[N] \sim \frac{H(\pi\mid p)}{\mathbb{E}[\Delta\ln X]}.$$

Propagating $\sigma[N]$ into $\ln\hat{X}_H$ yields the evidence variance:

$$\mathbb{V}[\ln\hat{\mathcal{Z}}] \sim \mathbb{V}[\ln\hat{X}_H] \sim \big(\sigma[N]\,\mathbb{E}[\Delta\ln X]\big)^2 \sim H(\pi\mid p)\,\mathbb{E}[\Delta\ln X] = \sum_{i=1}^{N+K} \Delta H_i\,\mathbb{E}[\Delta\ln X_i] \approx \frac{H(\pi\mid p)}{K}.$$

> [!warning] Slide typo note (`my check`)
> SL99 prints $\sum_{i=1}^{N+K} \Delta H_i\,\mathbb{E}[\Delta\ln X_i] = 1/K$, omitting the factor $H(\pi\mid p)$. Since $\sum \Delta H_i = H(\pi\mid p)$ and $\mathbb{E}[\Delta\ln X_i] \approx 1/K$, the standard Skilling (2006) result is $\mathbb{V}[\ln\hat{\mathcal{Z}}] \sim H/K$, i.e. $\sigma(\ln\hat{\mathcal{Z}}) \approx \sqrt{H/K}$. (For $H = 15$ nats and $K = 500$, $\sigma \approx 0.173$ nats.)

---

## Single-run strand bootstrapping & posterior KLD stopping (slides 100 to 105, 148 to 153)

Because one nested sampling run with $K$ live points is statistically equivalent to $K$ independent 1-live-point runs ("strands"), $\\{\mathcal{L}_{(i)}^{(\cdot)}\\} = \\{\mathcal{L}_{(i)}^{(1)}\\}, \\{\mathcal{L}_{(i)}^{(2)}\\}, \dots, \\{\mathcal{L}_{(i)}^{(K)}\\}$, we can simulate the sampling distribution $P(\\{\mathcal{L}_{(i)}\\}, \dots)$ without running the full sampler again:
1. Resample $K$ strands with replacement from the single run to form a bootstrap run $\\{\tilde{\mathcal{L}}_{(i)}^{(\cdot)}\\}'$.
2. Recompute bootstrap evidence and posterior weights:

   $$\tilde{\hat{\mathcal{Z}}}' = \sum_{i=1}^{N'} \tilde{\hat{w}}_i', \qquad \tilde{\hat{p}}_i' = \frac{\tilde{\hat{w}}_i'}{\tilde{\hat{z}}'}.$$

3. To decide **"how many samples is enough"** for posterior density accuracy (SL148–SL153), compute the KL divergence between the estimated posterior $\hat{p}$ and bootstrap draws $\tilde{\hat{p}}'$ over the sample points:

   $$H(\hat{p} \mid \tilde{\hat{p}}') \equiv \sum_{i=1}^N \tilde{\hat{p}}_i' \ln\frac{\tilde{\hat{p}}_i'}{\hat{p}_i},$$

   and stop when the fractional (%) variation in $H(\hat{p} \mid \tilde{\hat{p}}')$ falls below a target threshold (e.g., 2% on SL166).

---

## Related
- [[Nested sampling algorithm and Bayesian evidence computation]]
- [[Prior volume shrinkage in nested sampling and the maximum of N uniform variables]]
- [[Dynamic nested sampling, adaptive live-point allocation and the dynesty weight function]]
- [[10_Nested_Sampling_and_Evidence_Computation]]
- Lecture: 2026-12-14 Comp Astro L13, slides SL88–SL105, SL148–SL153
