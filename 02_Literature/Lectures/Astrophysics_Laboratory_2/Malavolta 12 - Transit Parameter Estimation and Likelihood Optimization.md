---
layout: "default"
title: "Malavolta 12 - Transit Parameter Estimation and Likelihood Optimization"
---
# Malavolta 12 — Transit Parameter Estimation and Likelihood Optimization


*Astrophysics Laboratory 2, Prof. Luca Malavolta*  
*Index: [[Astrophysics_Laboratory_2_MOC]]*

> **Source check (2026-10-27).** Course material: the notebook analysis02_transit_fit.pdf. On this date the parameter list and the Python function were replaced with the notebook's own: one shared $T_0$ and a free $P$, not separate per-instrument epochs, and a trend in $t - \mathrm{median}(t)$. The likelihood formulas agree with the notebook. The fractional-variance variant $f^2 m^2$ is background.

---

## The Statistical Likelihood Function


The likelihood function $\mathcal{L}(\boldsymbol{\theta} \mid \boldsymbol{D})$ represents the joint probability of observing dataset $\boldsymbol{D} = \\{ y_i, t_i, \sigma_i \\}_{i=1}^N$ given a physical model $m(t_i, \boldsymbol{\theta})$.

Assuming independent, Gaussian-distributed observational errors:

$$\mathcal{L}(\boldsymbol{\theta} \mid \boldsymbol{D}) = \prod_{i=1}^N \frac{1}{\sqrt{2\pi \sigma_i^2}} \exp\left( -\frac{[y_i - m(t_i, \boldsymbol{\theta})]^2}{2 \sigma_i^2} \right)$$

The natural logarithm of the likelihood is:

$$\ln \mathcal{L}(\boldsymbol{\theta}) = -\frac{1}{2} \sum_{i=1}^N \left[ \left( \frac{y_i - m(t_i, \boldsymbol{\theta})}{\sigma_i} \right)^2 + \ln(2\pi \sigma_i^2) \right]$$

Defining the chi-squared statistic:

$$\chi^2(\boldsymbol{\theta}) = \sum_{i=1}^N \left( \frac{y_i - m(t_i, \boldsymbol{\theta})}{\sigma_i} \right)^2$$

Maximizing the log-likelihood is mathematically equivalent to minimizing $\chi^2$ when observational errors $\sigma_i$ are fixed constants:

$$\ln \mathcal{L}(\boldsymbol{\theta}) = -\frac{1}{2} \chi^2(\boldsymbol{\theta}) + \text{constant}$$

---

## Photometric Jitter and Variance Underestimation


Photometric pipelines frequently underestimate true uncertainties due to residual correlated noise (red noise) and instrumental micro-systematics. To prevent over-fitting, a **photometric jitter** parameter $s$ (or fractional variance $\ln f$) is introduced:

$$s_i^2 = \sigma_i^2 + \sigma_{\text{jitter}}^2 \quad \text{or} \quad s_i^2 = \sigma_i^2 + f^2 \, m(t_i, \boldsymbol{\theta})^2$$

The log-likelihood becomes:

$$\ln \mathcal{L}(\boldsymbol{\theta}, \sigma_{\text{jitter}}) = -\frac{1}{2} \sum_{i=1}^N \left[ \frac{[y_i - m(t_i, \boldsymbol{\theta})]^2}{\sigma_i^2 + \sigma_{\text{jitter}}^2} + \ln\left( 2\pi (\sigma_i^2 + \sigma_{\text{jitter}}^2) \right) \right]$$

Here, the second logarithmic penalty term prevents the sampler from arbitrarily inflating $\sigma_{\text{jitter}}$ to infinity.

---

## Joint Likelihood: Combining TASTE and TESS Observations


A core strength of the laboratory project is combining ground-based observations with space-based observations. Because datasets are statistically independent, the joint log-likelihood is additive:

$$\ln \mathcal{L}_{\text{total}}(\boldsymbol{\theta}) = \ln \mathcal{L}_{\text{TASTE}}(\boldsymbol{\theta}_{\text{shared}}, \boldsymbol{\theta}_{\text{TASTE}}) + \ln \mathcal{L}_{\text{TESS}}(\boldsymbol{\theta}_{\text{shared}}, \boldsymbol{\theta}_{\text{TESS}})$$

### Parameter Vector in the Lab Notebook


The notebook (analysis02_transit_fit.pdf) uses a single 14-element vector, with eccentricity fixed at 0 and $\omega$ at 90°:

| Index | Parameter | Shared or per instrument |
|---|---|---|
| 0 | $T_0$, time of inferior conjunction | shared |
| 1 | $P$, period | shared |
| 2 | $r_p = R_p/R_\star$ | shared |
| 3 | $a/R_\star$ | shared |
| 4 | $i$ (degrees) | shared |
| 5, 6 | $u_1, u_2$ for TESS | TESS |
| 7, 8 | $u_1, u_2$ for TASTE (Sloan $r$) | TASTE |
| 9, 10, 11 | quadratic trend coefficients in $(t - \mathrm{median}(t))$ | TASTE |
| 12 | jitter, TESS | TESS |
| 13 | jitter, TASTE | TASTE |

With several TESS sectors, the same TESS limb darkening and jitter are reused for every sector, so no extra parameters are needed.

The notebook's limb-darkening priors are Sloan $r$: $u_1 = 0.58 \pm 0.05$, $u_2 = 0.18 \pm 0.10$; TESS: $u_1 = 0.35 \pm 0.03$, $u_2 = 0.23 \pm 0.08$. They enter the log posterior as additive log-densities.

---

## Building the Log-Likelihood Function in Python


Structure of the notebook's function, with the data arrays as globals as in the notebook:

```python
def log_likelihood(theta):
    params = batman.TransitParams()
    params.t0, params.per, params.rp, params.a, params.inc = theta[0:5]
    params.ecc, params.w = 0., 90.
    params.limb_dark = "quadratic"

    params.u = [theta[5], theta[6]]                      # TESS
    tess_flux = batman.TransitModel(params, tess_bjd_tdb).light_curve(params)

    params.u = [theta[7], theta[8]]                      # TASTE
    median_bjd = np.median(taste_bjd_tdb)
    polynomial_trend = theta[9] + theta[10]*(taste_bjd_tdb - median_bjd) + theta[11]*(taste_bjd_tdb - median_bjd)**2
    taste_flux = batman.TransitModel(params, taste_bjd_tdb).light_curve(params) * polynomial_trend

    tess_var = tess_normalized_ferr**2 + theta[12]**2
    taste_var = differential_allref_error**2 + theta[13]**2
    N = len(tess_var) + len(taste_var)
    chi2_tess = np.sum((tess_normalized_flux - tess_flux)**2 / tess_var)
    chi2_taste = np.sum((differential_allref - taste_flux)**2 / taste_var)
    return -0.5 * (N*np.log(2*np.pi) + chi2_tess + chi2_taste
                   + np.sum(np.log(tess_var)) + np.sum(np.log(taste_var)))
```

The quadratic term and the end of the return line are cut off in the PDF text. They are completed here from the parameter list (index 11 is the "second order coefficient").

---
## Related Notes


- [[Likelihood Function for Photometric Time Series]]
- [[Prior Probability Distributions in Exoplanet Fitting]]
- [[Malavolta 13 - Bayesian Statistics and Markov Chain Monte Carlo Sampling]]
- [[Laboratory Exercise - Joint Transit Modeling and MCMC Analysis]]

## Laboratory Visuals & Optimization Landscapes


![lab2 transit fit p01](../../../assets/images/lab2_transit_fit_p01.png)
*Transit fit notebook, page 1. Model fit and the likelihood function for $N$ observations with Gaussian errors. Source: analysis02_transit_fit.pdf, p. 1.*

![lab2 transit fit p02](../../../assets/images/lab2_transit_fit_p02.png)
*Transit fit notebook, page 2. The log-likelihood written out and the start of the log_likelihood function on the TASTE and TESS data. Source: analysis02_transit_fit.pdf, p. 2.*

## Linked References


- [[Likelihood Function for Photometric Time Series]]
- [[Astrophysics_Laboratory_2_MOC]]
