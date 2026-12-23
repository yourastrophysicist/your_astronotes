---
layout: "default"
title: "Uninformative priors and the principle of indifference"
---
# Uninformative priors and the principle of indifference

An uninformative (flat, diffuse or objective) prior expresses vague or general information about a parameter. The aim is to let the data speak while avoiding personal opinion, which answers the historical objection that Bayesian inference is subjective. The difficulty is that "uninformative" is not the same as "uniform".

## Principle of indifference

If nothing distinguishes a set of $N$ possibilities, assign each the same probability $1/N$. Jaynes' example is three cups with an object under one of them, with $p(A) = p(B) = p(C) = 1/3$ as the only choice consistent with symmetry. For a parameter with a bounded range, such as the coin bias $h \in [0, 1]$, this gives the uniform prior.

## Why uniform can fail

Uniformity depends on the parametrisation. If $A$ is uniform, $\ln A$ is not, since

$$p(\ln A) = p(A)\left|\frac{dA}{d\ln A}\right| = A\, p(A).$$

A prior that looks agnostic in one variable can be strongly informative in another. Laplace's indifference is therefore ambiguous unless the correct variable is identified by a symmetry argument.

## Ways to fix the ambiguity

1. **Transformation group invariance.** Require that the prior is unchanged by the symmetries of the problem. Location parameters give $p(\mu) \propto 1$ and scale parameters give $p(\sigma) \propto 1/\sigma$ (uniform in $\ln\sigma$). See [[Transformation group invariance and Jeffreys prior]].
2. **Jeffreys prior.** $p_J(\theta) \propto \sqrt{\det F(\theta)}$, invariant under reparametrisation. For a Bernoulli parameter $p$,

   $$p_J(p) \propto p^{-1/2}(1-p)^{-1/2},$$

   the Beta$(1/2, 1/2)$ distribution, which differs from the uniform prior.
3. **Haldane prior.** $p^{-1}(1-p)^{-1}$, that is Beta$(0,0)$. It is improper and concentrates weight near $0$ and $1$.
4. **Maximum entropy.** Maximise the Shannon entropy subject to known constraints. With no constraint on a discrete space the result is the uniform distribution, and with known mean and variance on the real line it is the Gaussian. See [[Principle of maximum entropy in prior assignment]].
5. **Reference priors (Bernardo).** Maximise the expected Kullback-Leibler divergence between posterior and prior,

   $$\mathrm{KL} = \int p(t) \int p(x \mid t) \ln\frac{p(x \mid t)}{p(x)}\, dx\, dt,$$

   so that the prior contributes as little as possible relative to the data. For a single parameter the reference prior coincides with the Jeffreys prior.

## Improper priors

A prior that does not integrate to one, for example a uniform prior on an infinite interval, $\mathrm{Beta}(0,0)$, or uniform in $\ln x$, is called improper. It can still give a proper posterior once the likelihood is included, but the evidence is then defined only up to an arbitrary constant, which is a problem for model comparison ([[Bayesian evidence and model selection]]).

## Practical position

- For the coin toss the uniform prior is a reasonable choice, and the choice matters little once there is enough data ([[Prior wash-out and data domination]]).
- Always check whether a result depends on the prior. If it does, either the data are insufficient or the prior needs explicit justification.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Coin toss binomial posterior and MAP estimate]]
- [[Prior Probability Distributions in Exoplanet Fitting]]
- [[Maximum likelihood versus maximum a posteriori estimation]]
- 2026-09-30 - Astro-Statistics and Cosmology

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 214 to 215
