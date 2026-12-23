---
layout: "default"
title: "Malavolta 13 - Bayesian Statistics and Markov Chain Monte Carlo Sampling"
---
# Malavolta 13 — Bayesian Statistics and Markov Chain Monte Carlo Sampling


*Astrophysics Laboratory 2, Prof. Luca Malavolta*  
*Index: [[Astrophysics_Laboratory_2_MOC]]*

> **Source check (2026-10-27).** Course material: Lesson 10 - MCMC.pdf (terminology, frequentist versus Bayesian, the likelihood, MCMC and autocorrelated samples, corner and pyGTC, emcee, dynesty) and the notebook analysis02_transit_fit.pdf. On this date the prior, sampler and chain-extraction code were replaced with the notebook's settings (50 walkers, 20000 steps, a PyDE starting point, a Pool, discard 2500, thin 100, the 15.865/50/84.135 percentiles) and its limb-darkening priors. The stretch-move formula and the $50\,\tau$ rule are from the emcee paper and docs, not the course.

---

## Frequentist vs Bayesian Inference


In observational astrophysics, physical parameters are inferred from noisy, incomplete data:

- **Frequentist Approach**:
	- Parameters $\boldsymbol{\theta}$ are fixed constants of nature.
	- Data $\boldsymbol{D}$ are random variables drawn from repeated hypothetical experiments.
	- Solves for maximum likelihood estimator $\hat{\boldsymbol{\theta}}$ via $\chi^2$ minimization.
	- Limitations: assumes asymptotic Gaussianity; fails to incorporate external physical priors; cannot properly explore non-linear parameter degeneracies (e.g., $a/R_\star$ vs $\cos i$).

- **Bayesian Approach**:
	- The observed data $\boldsymbol{D}$ are fixed observations.
	- Parameters $\boldsymbol{\theta}$ are random variables described by probability density functions.
	- Directly yields the **posterior probability distribution** $p(\boldsymbol{\theta} \mid \boldsymbol{D})$:

  $$p(\boldsymbol{\theta} \mid \boldsymbol{D}) = \frac{\mathcal{L}(\boldsymbol{D} \mid \boldsymbol{\theta}) \, \pi(\boldsymbol{\theta})}{\mathcal{Z}}$$

  where:
- $\mathcal{L}(\boldsymbol{D} \mid \boldsymbol{\theta})$ is the likelihood function.
- $\pi(\boldsymbol{\theta})$ is the prior probability distribution.
- $\mathcal{Z} = \int \mathcal{L}(\boldsymbol{D} \mid \boldsymbol{\theta}) \, \pi(\boldsymbol{\theta}) \, d\boldsymbol{\theta}$ is the marginal likelihood (Bayesian evidence), acting as a normalization constant.

In log-space:

$$\ln p(\boldsymbol{\theta} \mid \boldsymbol{D}) = \ln \mathcal{L}(\boldsymbol{D} \mid \boldsymbol{\theta}) + \ln \pi(\boldsymbol{\theta}) + \text{const}$$

---

## Formulation of Prior Probability Distributions


Priors encapsulate physical constraints and information from external observations (e.g., stellar spectroscopy, Gaia astrometry):

1. **Uniform Prior (Bounded Flat)**:

   $$\pi(\theta) = \frac{1}{\theta_{\text{max}} - \theta_{\text{min}}} \quad \text{for } \theta \in [\theta_{\text{min}}, \theta_{\text{max}}]$$

   Applied when no preference exists within a physical domain (e.g., $r_p \in [0, 0.2]$, $i \in [70^\circ, 90^\circ]$).

2. **Gaussian Informative Prior**:

   $$\ln \pi(\theta) = -\frac{1}{2} \left( \frac{\theta - \mu}{\sigma} \right)^2$$

   Applied when high-resolution spectroscopy or synthetic stellar models provide prior estimates (e.g., limb darkening coefficients $u_1, u_2$ from `ldtk`).

```python
# Index order as in the lab notebook (see Malavolta 12): 5,6 = TESS LD, 7,8 = TASTE (Sloan r) LD
def log_prior(theta):
    if np.any(theta < boundaries[0]) or np.any(theta > boundaries[1]):
        return -np.inf
    # Gaussian priors on limb darkening, values from the notebook
    return -0.5 * (((theta[5] - 0.35) / 0.03)**2 + ((theta[6] - 0.23) / 0.08)**2
                   + ((theta[7] - 0.58) / 0.05)**2 + ((theta[8] - 0.18) / 0.10)**2)
```

---

## The Affine-Invariant Ensemble Sampler (`emcee`)


Standard Metropolis-Hastings algorithms struggle when parameters are highly correlated, requiring fine-tuning of proposal covariances. The Goodman & Weare (2010) affine-invariant ensemble sampler (`emcee`; Foreman-Mackey et al. 2013) resolves this:
- Deploys an ensemble of $K$ "walkers" ($K \ge 2 \times N_{\text{parameters}}$).
- **Stretch Move**: walker $k$ updates its position along the vector pointing toward another randomly chosen walker $j$:

  $$\boldsymbol{\theta}_k' = \boldsymbol{\theta}_j + Z \, (\boldsymbol{\theta}_k - \boldsymbol{\theta}_j)$$

  where $Z$ is drawn from $g(z) \propto 1/\sqrt{z}$ on $[1/a, a]$, with $a = 2$ by default.
- Invariant under affine coordinate transformations: performs equally well on isotropic and highly elongated, degenerate parameter spaces.

```python
import emcee

from multiprocessing import Pool
from pyde.de import DiffEvol

nwalkers, nsteps, ndim = 50, 20000, len(theta)     # values used in the lab notebook

# Starting point from differential evolution (Storn and Price 1997, PyDE); boundaries are compulsory
de = DiffEvol(log_probability, boundaries.T, nwalkers, maximize=True)
de.optimize(10000)
starting_point = de.population

with Pool() as pool:
    sampler = emcee.EnsembleSampler(nwalkers, ndim, log_probability, pool=pool)
    sampler.run_mcmc(starting_point, nsteps, progress=True)
```

---

## Convergence Diagnostics


A Markov chain must reach its stationary equilibrium distribution before samples can be treated as representative of the posterior:

### 1. Integrated Autocorrelation Time $\tau$


Estimates the number of steps required for the chain to produce an independent sample:

$$\tau = 1 + 2 \sum_{t=1}^\infty \rho(t)$$

- **Convergence Criterion**: total steps $N_{\text{steps}} > 50 \, \tau$.
- **Burn-In Discard**: initial non-equilibrium steps (a few $\tau$) are stripped before computing posteriors.

```python
# Lab notebook: fixed burn-in and thinning after inspecting the trace plots
flat_samples = sampler.get_chain(discard=2500, thin=100, flat=True)
mcmc = np.percentile(flat_samples[:, i], [15.865, 50, 84.135])   # median and 1-sigma interval
# The emcee docs instead base discard and thin on sampler.get_autocorr_time()

```

---

## Posterior Parameter Extraction and Corner Plots


The flattened, post-burn-in Markov chains represent the multidimensional posterior probability density:
- **Best-Fit Parameter**: 50th percentile (median).
- **Uncertainties**: 16th and 84th percentiles ($1\sigma$ credible interval):

  $$\theta = \theta_{50}\,{}_{-(\theta_{50} - \theta_{16})}^{+(\theta_{84} - \theta_{50})}$$

Corner plots (`corner.py` or `pygtc`) project the joint posterior distribution into 1D histograms and 2D correlation contours:
```python
import corner

labels = [r"$R_p/R_\star$", r"$a/R_\star$", r"$i$ [deg]"]
fig = corner.corner(flat_samples[:, :3], labels=labels, quantiles=[0.16, 0.5, 0.84], show_titles=True)
```

---

## Related Notes


- [[Bayesian Inference and Bayes Theorem in Astronomy]]
- [[Metropolis-Hastings Algorithm]]
- [[Goodman-Weare Affine Invariant Ensemble Sampler]]
- [[Affine-Invariant Ensemble MCMC with emcee]]
- [[MCMC Convergence Diagnostics and Autocorrelation Analysis]]
- [[Marginalized Posterior Distributions and Corner Plots]]

## Laboratory Visuals & MCMC Posterior Exploration


![lab2 mcmc p02](../../../assets/images/lab2_mcmc_p02.png)
*Some terminology. $N$ observations $y$ with errors $\sigma$, a model $m(t, \boldsymbol\theta)$ with $M$ parameters, and the definition of $\chi^2$. Source: Lesson 10 - MCMC.pdf, p. 2.*

![lab2 mcmc p05](../../../assets/images/lab2_mcmc_p05.png)
*Bayesian formalism. Prior, likelihood, evidence and posterior, and Bayes' theorem $P(\boldsymbol\theta \mid D) \propto P(D \mid \boldsymbol\theta) P(\boldsymbol\theta)$ when $P(D)$ is constant. Source: Lesson 10 - MCMC.pdf, p. 5.*

![lab2 mcmc p08](../../../assets/images/lab2_mcmc_p08.png)
*Computation of the likelihood (2). With uncorrelated white noise the likelihood is the product of the Gaussian likelihoods of each point. Source: Lesson 10 - MCMC.pdf, p. 8.*

## Linked References


- [[Bayesian Inference and Bayes Theorem in Astronomy]]
- [[Goodman-Weare Affine Invariant Ensemble Sampler]]
- [[Metropolis-Hastings Algorithm]]
- [[Prior Probability Distributions in Exoplanet Fitting]]
- [[Astrophysics_Laboratory_2_MOC]]
