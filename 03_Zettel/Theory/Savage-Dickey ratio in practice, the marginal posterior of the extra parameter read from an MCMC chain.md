---
title: "Savage-Dickey ratio in practice, the marginal posterior of the extra parameter read from an MCMC chain"
type: zettel
created: 2026-11-30
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Savage-Dickey ratio in practice, the marginal posterior of the extra parameter read from an MCMC chain

> *For nested models with one extra parameter and a separable prior, the Bayes factor is already inside the chain of the complex model. Histogram the extra parameter, read the height at the null value, divide by the prior there. No evidence integral.*

---

## Recipe

From [[Savage-Dickey density ratio for nested model comparison]],

$$B_{12} = \frac{p(\psi_* \mid D)}{\pi_2(\psi_*)}, \qquad p(\psi_* \mid D) = \int d\phi\,p(\phi, \psi_* \mid D).$$

1. Run the usual MCMC (or Hamiltonian Monte Carlo) on the **complex** model, the one with $\psi$ free.
2. Keep only the $\psi$ column of the chain. That is the marginalisation over the common parameters $\phi$, done for free.
3. Estimate the one dimensional density of $\psi$ at $\psi_\ast$ (histogram, kernel estimate, or a fitted Gaussian).
4. Divide by the prior density $\pi_2(\psi_\ast)$. For a flat prior of width $\Delta$, multiply by $\Delta$.

Liguori's point (30 Nov). Any run gives the Savage-Dickey ratio of "the model you ran minus one parameter", for whichever single parameter you consider dropping. Examples, $\Omega_k$ at $0$ (flat against curved), $\sum m_\nu$ at $0$ (massless against massive neutrinos).

## Gaussian marginal, flat prior

Marginal $\mathcal N(\hat\psi, \sigma^2)$, $\psi_\ast$ at $n = \lvert\psi_\ast - \hat\psi\rvert/\sigma$, flat prior of width $\Delta$,

$$B_{12} = \frac{\Delta}{\sqrt{2\pi}\,\sigma}\,e^{-n^2/2}.$$

So the test is how far into the tail of the marginal the null value sits, weighed against how much the data shrank the prior. The complex model wins only if

$$n^2 > 2\ln\frac{\Delta}{\sqrt{2\pi}\,\sigma}.$$

| prior width | penalty $\Delta/(\sqrt{2\pi}\sigma)$ | complex model needs |
| :--- | :--- | :--- |
| $\Delta = 10\sigma$ | 3.99 | $n > 1.66$ |
| $\Delta = 100\sigma$ | 39.9 | $n > 2.71$ |

These match the [[Laplace approximation of the Bayes factor for nested models]] thresholds, since for a Gaussian $\Delta\chi^2 = n^2$. A $2\sigma$ offset with $\Delta = 100\sigma$ still gives $B_{12} = 5.4$ for the simple model ([[Lindley paradox in statistical hypothesis testing]]).

## Where it goes wrong in practice

- **Few samples near $\psi_\ast$.** If the null value is several sigma out, the histogram there is built from a handful of points and the estimate is noisy. A Gaussian fit or a long chain helps. Same tail problem as in [[Why the Bayesian evidence is harder than parameter estimation, the tails and the prior normalisation]].
- **Null value on the prior edge.** $\sum m_\nu = 0$ is the lower edge of a positive prior. A histogram bin or a symmetric kernel at the edge underestimates the density, so use a boundary corrected estimate.
- **Bin width.** The density estimate depends on it. Check that $B_{12}$ is stable when the bin changes.
- **Prior width is the answer.** The result scales as $\Delta$. Report the prior with the Bayes factor.
- The conditions still hold. Nested, one extra parameter, $\pi_2(\phi \mid \psi_\ast) = \pi_1(\phi)$. With several extra parameters the same idea works with the joint marginal at the null point, but the density estimate in several dimensions is harder. Beyond the class, my addition.

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture notes** 2026-11-30 Astro-Statistics and Cosmology, Prof. Liguori (Part 2, sections 15 and 16)
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slide 231
- [[Savage-Dickey density ratio for nested model comparison]]
- [[Bayesian evidence and model selection]]
- [[Trace plots, burn-in, poor mixing and multiple chains]]
