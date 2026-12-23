---
layout: "default"
title: "Bayesian evidence and model selection"
---
# Bayesian evidence and model selection

In Bayesian inference, model selection addresses which physical framework $M_i$ best describes the data $D$, operating at a higher categorical level than parameter estimation within a fixed model. The fundamental quantity governing model comparison is the **Bayesian evidence** (also called marginal likelihood).

## The Evidence Integral

For a model $M$ parameterized by $\theta \in \mathbb{R}^k$, the evidence $p(D \mid M)$ is the normalization constant of Bayes' theorem, computed by integrating the likelihood over the entire prior space:

$$p(D \mid M) = \int_{\Omega_\theta} p(D \mid \theta, M) p(\theta \mid M) \, d\theta$$

Given two competing models $M_1$ and $M_2$, the posterior odds ratio is:

$$\frac{p(M_1 \mid D)}{p(M_2 \mid D)} = \frac{p(D \mid M_1)}{p(D \mid M_2)} \frac{p(M_1)}{p(M_2)} = B_{12} \frac{p(M_1)}{p(M_2)}$$

where $B_{12} \equiv p(D \mid M_1)/p(D \mid M_2)$ is the **Bayes factor**.

## The Jeffreys Scale for Evaluating Evidence

Harold Jeffreys established a standard scale for interpreting the strength of evidence provided by $\ln B_{12}$:

| $\ln B_{12}$ | Odds Ratio $B_{12}$ | Strength of Evidence |
| :--- | :--- | :--- |
| $< 1.0$ | $< 3:1$ | Inconclusive / Barely worth mentioning |
| $1.0 - 2.5$ | $3:1 - 12:1$ | Substantial / Positive |
| $2.5 - 5.0$ | $12:1 - 150:1$ | Strong |
| $> 5.0$ | $> 150:1$ | Decisive |

## The Automatic Occam's Razor via Laplace Approximation

Under the Laplace approximation, expanding the log-likelihood around the best-fit parameter $\hat{\theta}$:

$$p(D \mid \theta, M) \approx p(D \mid \hat{\theta}, M) \exp\left[ -\frac{1}{2} (\theta - \hat{\theta})^T F (\theta - \hat{\theta}) \right]$$

where $F = -\nabla^2 \ln p(D \mid \hat{\theta})$ is the observed Fisher information matrix.

Assuming a uniform prior over a prior volume $\Delta \theta$:

$$p(\theta \mid M) = \frac{1}{\Delta \theta}$$

Evaluating the Gaussian integral yields:

$$p(D \mid M) \approx p(D \mid \hat{\theta}, M) \cdot \frac{(2\pi)^{k/2} (\det F)^{-1/2}}{\Delta \theta} = L_{\rm max} \cdot \Omega_{\rm Occam}$$

The factor $\Omega_{\rm Occam} = \frac{\delta \theta_{\rm posterior}}{\Delta \theta_{\rm prior}} \ll 1$ represents the **Occam factor**.
- A complex model with many free parameters has a vast prior volume $\Delta \theta$.
- Unless the peak likelihood $L_{\rm max}$ improves sufficiently to overcome the volume penalty $(\delta \theta / \Delta \theta)^k$, Bayesian evidence decisively favors the simpler model.

## Cosmological Applications
- Testing flat $\Lambda\text{CDM}$ ($k=0$) versus dynamical dark energy ($w_0, w_a$).
- Testing the number of relativistic neutrino species $N_{\rm eff} = 3.046$ against sterile neutrino hypotheses.
- Determining whether exoplanetary transit data requires circular versus eccentric Keplerian orbits.

## Course version (Liguori, 2026-11-30)
- The evidence is the denominator that parameter estimation always dropped (and MCMC never needed). Model selection is exactly that number, so it cannot be skipped.
- Non-committal prior over models, $P(M_1) = P(M_2)$, turns the posterior odds into $B_{12}$. One recipe for every question (Gaussianity test, polynomial degree, GR against modified gravity), against the frequentist catalogue of tests.
- Uniform priors split $B_{12}$ into an average likelihood ratio and a prior volume ratio, the Ockham factor for nested models ([[Bayes factor with uniform priors, average likelihood ratio times the ratio of prior volumes]]).
- Why it is hard: tails and proper priors ([[Why the Bayesian evidence is harder than parameter estimation, the tails and the prior normalisation]]).
- Analytic routes. Laplace for Gaussian likelihoods, $B_{12} \simeq (2\pi)^{-p/2}(\mathcal L_0^{(1)}/\mathcal L_0^{(2)})[\det H_2/\det H_1]^{1/2}\prod\Delta\theta_{\rm extra}$ ([[Laplace approximation of the Bayes factor for nested models]]), then Savage-Dickey, exact for one extra parameter.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- 2026-11-30 lecture
- [[11_Model_Selection_Bayesian_Evidence_and_Savage_Dickey_Ratio]]
- [[Savage-Dickey density ratio for nested model comparison]]
- [[Lindley paradox in statistical hypothesis testing]]



## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 220 to 227, model_selection_notes.pdf, pp. 1 to 5, and astrostat_handwritten_notes_2023.pdf, pp. 158 to 162

## Linked References

- [[Lindley paradox in statistical hypothesis testing]]
- [[Savage-Dickey density ratio for nested model comparison]]
- [[Astro-Statistics_and_Cosmology_MOC]]


