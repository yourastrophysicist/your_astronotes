---
layout: "default"
title: "Thermodynamic integration and simulated annealing for the Bayesian evidence"
---
# Thermodynamic integration and simulated annealing for the Bayesian evidence

When the likelihood is not Gaussian and the models are not nested with one extra parameter, the evidence has no analytical shortcut and must be computed numerically. Simulated annealing, also called thermodynamic integration, turns the evidence integral into a one-dimensional integral over an annealing parameter, at the price of many MCMC runs.

## The annealed evidence

Define, for a likelihood $\mathcal{L}(\vec\theta) \equiv p(\vec x \mid \vec\theta)$ and a normalised prior $\pi(\vec\theta)$,

$$E(\lambda) = \int d\vec\theta\, \left[\mathcal{L}(\vec\theta)\right]^{\lambda} \pi(\vec\theta), \qquad 0 \leq \lambda \leq 1.$$

The two ends are known.

$$E(0) = \int d\vec\theta\, \pi(\vec\theta) = 1, \qquad E(1) = \int d\vec\theta\, \mathcal{L}(\vec\theta)\, \pi(\vec\theta) = \text{Bayesian evidence}.$$

## The identity

Integrating the derivative of $\ln E$ between the two ends gives

$$\int_0^1 \frac{d \ln E(\lambda)}{d\lambda}\, d\lambda = \ln E(1) - \ln E(0) = \ln(\text{evidence}).$$

The derivative is computed with $d\mathcal{L}^{\lambda}/d\lambda = \ln\mathcal{L}\ \mathcal{L}^{\lambda}$.

$$\frac{d \ln E}{d\lambda} = \frac{1}{E(\lambda)} \int d\vec\theta\, \ln\mathcal{L}\ \mathcal{L}^{\lambda} \pi = \frac{\int d\vec\theta\, \ln\mathcal{L}\ \mathcal{L}^{\lambda}\pi}{\int d\vec\theta\, \mathcal{L}^{\lambda}\pi} \equiv \langle \ln\mathcal{L} \rangle_{\lambda}$$

This is the expectation of $\ln\mathcal{L}$ under the posterior with annealing parameter $\lambda$, the density proportional to $\mathcal{L}^{\lambda}\pi$. Therefore

$$\boxed{\ln(\text{evidence}) = \int_0^1 \langle \ln\mathcal{L} \rangle_{\lambda}\, d\lambda}$$

## The algorithm

1. Set $\lambda = 0$ and sample points from the prior, for example with Metropolis-Hastings.
2. Increase $\lambda$ slowly from 0 to 1 in steps, following an annealing schedule.
3. At each step run an MCMC at fixed $\lambda$ and extract $\langle \ln\mathcal{L} \rangle_{\lambda}$.
4. Integrate $\langle \ln\mathcal{L} \rangle_{\lambda}$ over $\lambda$ numerically on the grid of steps.

The procedure is expensive because it needs one MCMC run per step of the schedule.

## Why annealing helps the sampling

At small $\lambda$ the target $\mathcal{L}^{\lambda}\pi$ is flat and close to the prior, so the chain moves everywhere. Raising $\lambda$ slowly reintroduces the structure of the likelihood while the chain already sits in the right region. The physical picture is in [[Statistical mechanics analogy for Bayesian inference, evidence as partition function]].

## Class version (Liguori, 2026-12-02)

- Motivation in class. A parameter estimation chain cannot give the evidence ([[Why a parameter estimation MCMC chain cannot give the evidence, importance sampling toward the peak]]), and thermodynamic integration rewrites $\ln\mathcal Z$ as an integral of expectation values, which Monte Carlo can compute.
- Discretised, $\ln\mathcal Z \approx \sum_i \Delta\lambda_i\,\langle\ln\mathcal L\rangle_{\lambda_i}$, with one MCMC on $p_{\lambda_i} \propto \mathcal L^{\lambda_i}\pi$ per rung. He keeps the schedule logarithmically spaced (his reason is garbled in the recording, verify).
- Board picture. Uniform prior, multimodal likelihood. At $\lambda = 0$ the chain covers the prior box up to its edges. Raising $\lambda$, the points cluster on the peaks as the features emerge. The integral over $\lambda$ keeps the contribution of every stage, so the tails are not lost.
- Reference book named in class, Sivia and Skilling, *Data Analysis, A Bayesian Tutorial*.

**My own addition.** $d\langle\ln\mathcal L\rangle_\lambda/d\lambda = \mathrm{Var}_\lambda(\ln\mathcal L) \ge 0$. The integrand increases with $\lambda$ and is steepest near $\lambda = 0$, which is why the rungs are packed there. A non-monotonic set of chain averages signals unconverged chains.

## Exam points

- Know both ends, $E(0) = 1$ needs a normalised prior and $E(1)$ is the evidence.
- Only the likelihood is raised to the power $\lambda$, the prior is not.
- The result is $\ln$ of the evidence, and the integrand is an average of $\ln\mathcal{L}$, which an MCMC gives directly without knowing any normalisation.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Bayesian evidence and model selection]]
- [[Statistical mechanics analogy for Bayesian inference, evidence as partition function]]
- [[Prior volume shrinkage in nested sampling and the maximum of N uniform variables]]
- [[Metropolis-Hastings algorithm and detailed balance]]
- [[Savage-Dickey density ratio for nested model comparison]]
- Source pages handwritten notes (2023 version) pp. 167 to 169
- 2026-12-02 lecture (sections 6 to 9). Taught on 2026-12-02, the derivation matches the one above.
- **Verify**. Written from the handwritten notes only, this part of the course has not been taught yet in 2026/2027. On p. 168 the last box reads $\langle \log\mathcal{L} \rangle_{\lambda} = \log(\text{evidence})$ with the integral over $\lambda$ left out. The box on p. 169 has the full form used above.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, p. 167
