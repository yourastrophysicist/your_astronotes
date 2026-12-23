---
layout: "default"
title: "MCMC Convergence Diagnostics and Autocorrelation Analysis"
---
# MCMC Convergence Diagnostics and Autocorrelation Analysis

Before extracting parameter estimates from an MCMC chain, convergence to the target stationary posterior distribution must be mathematically established.

## 1. Integrated Autocorrelation Time $\tau$
The autocorrelation time measures the number of steps required for a chain to draw an independent sample:

$$\tau_f = 1 + 2 \sum_{t=1}^\infty \rho_f(t)$$

where $\rho_f(t)$ is the normalized autocorrelation function at lag $t$.

### Convergence Criterion
- A chain is considered converged when the number of steps $N$ satisfies:

  $$N > 50 \, \tau$$

- The estimated $\tau$ must remain stable, changing by less than $1\%$ between consecutive iterations.

## 2. Burn-In Period
Walkers are typically initialized in a small cluster around an initial guess. The initial trajectory toward the high-probability posterior region is non-stationary.
- **Rule**: discard the first $N_{\text{burn}} \approx 2 - 3 \times \tau$ steps before calculating posterior statistics.

## 3. Gelman-Rubin Statistic $\hat{R}$
Compares between-chain variance to within-chain variance across independent walker trajectories:

$$\hat{R} = \sqrt{\frac{\text{Var}^+(\theta)}{W}} < 1.05$$

Values close to 1.0 indicate proper mixing across the parameter space.

## In our WASP-12 b report

The 14-parameter joint TASTE+TESS fit uses `emcee` with 32 walkers for 100,000 steps; the longest integrated autocorrelation time is $\tau_{\mathrm{int}} = 375$ steps, giving a total chain length of $267\,\tau_{\mathrm{int}}$ ($> 50\,\tau_{\mathrm{int}}$), a discarded burn-in of 1126 steps, thinning by 65 ($48,672$ kept samples), and mean acceptance fraction $0.35$. See WASP-12 b Report Companion, every section and every choice explained.

## Related Notes
- [[Affine-Invariant Ensemble MCMC with emcee]]
- [[Marginalized Posterior Distributions and Corner Plots]]



## Vault Connections

- **Prof source**: Lesson 10 - MCMC.pdf

## Linked References

- [[Laboratory Exercise - Joint Transit Modeling and MCMC Analysis]]
- [[Affine-Invariant Ensemble MCMC with emcee]]
- [[Marginalized Posterior Distributions and Corner Plots]]
- [[Astrophysics_Laboratory_2_MOC]]
- [[Computational_Astrophysics_MOC]]


