---
layout: "default"
title: "Classification of posterior maximisation problems, from linear algebra to Monte Carlo"
---
# Classification of posterior maximisation problems, from linear algebra to Monte Carlo

Prof. Liguori's plan for the next part of the course is to sort inference problems by how hard it is to find and describe the posterior, and to raise the difficulty one level at a time.

## The levels

1. **Gaussian linear model, flat prior.** The gradient of the log posterior is linear, the maximum is a linear system (least squares), the posterior is exactly Gaussian with $\Sigma = -A^{-1}$. "Linear, solved." The only limit is the $\mathcal{O}(n^3)$ cost when the number of parameters is very large. See [[Linear gradient of the log posterior, the maximum as a linear system]].
2. **Gaussian noise, fixed covariance, nonlinear mean.** Still chi-square minimisation, in the correlated form or the beginner form for independent data, but the minimisation is a nonlinear problem and the posterior is not Gaussian. See [[From maximum posterior to chi-square minimisation to least squares fitting]].
3. **General nonlinear posterior.** Parameters in the covariance, non-Gaussian noise, non-flat priors. Maximising is a general optimisation problem.

## The tools, in order

- **Deterministic root finding.** Go back to the numerical recipes and solve $\nabla L = 0$, starting with Newton-Raphson ([[Newton-Raphson method]], [[Newton-Raphson for systems of equations]]). Sometimes good enough.
- **Monte Carlo.** Most of the time not enough, because modern data analysis has "way too many parameters". Deterministic methods fail in many dimensions in the same way as a numerical integral over 1,000 variables, and one relies on Monte Carlo methods ([[Monte Carlo integration and cursed dimensions]], [[Metropolis-Hastings algorithm and detailed balance]]).

Followed through on 2026-10-19. Newton-Raphson in detail ([[Newton-Raphson maximisation of the log posterior]]), then posterior averages as sample means ([[Posterior averages as Monte Carlo sample means]]), the failure of rejection sampling ([[Rejection sampling efficiency and the curse of dimensionality]]) and the idea of a chain ([[From independent draws to a Markov chain, the idea behind MCMC]]).

## Why this matters

The maximum is only part of the answer. In the linear case the Hessian at the maximum gives the whole posterior. In the nonlinear case it gives only the Laplace approximation ([[Laplace quadratic approximation of the posterior]]), and sampling is also how the full shape is mapped.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]]
- [[Hessian of the log posterior and the parameter covariance matrix]]
- [[MCMC convergence diagnostics and Gelman-Rubin statistic]]
- Source lecture note 2026-10-14 - Astro-Statistics and Cosmology, part 2

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 90 to 99
