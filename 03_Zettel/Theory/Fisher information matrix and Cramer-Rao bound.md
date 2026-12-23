---
layout: "default"
title: "Fisher information matrix and Cramer-Rao bound"
---
# Fisher information matrix and Cramer-Rao bound

The Fisher Information Matrix (FIM) quantifies the amount of information an observable random variable conveys regarding an unknown parameter vector. In cosmology, the FIM is the central mathematical engine for experimental design, forecasting error ellipses of future surveys, and establishing theoretical precision limits.

## The Score Function and Fisher Information

Let $y$ be data generated from a probability distribution $p(y \mid \theta)$ conditioned on parameters $\theta = (\theta_1, \dots, \theta_k)^T$. The **score function** $S(\theta)$ is the gradient of the log-likelihood:

$$S(\theta) \equiv \nabla_\theta \ln p(y \mid \theta)$$

The expected value of the score function vanishes identically:

$$\mathbb{E}[S(\theta)] = \int \left( \nabla_\theta \ln p(y \mid \theta) \right) p(y \mid \theta) \, dy = \int \nabla_\theta p(y \mid \theta) \, dy = \nabla_\theta \int p(y \mid \theta) \, dy = \nabla_\theta (1) = 0$$

The **Fisher Information Matrix** $F \in \mathbb{R}^{k \times k}$ is defined as the covariance matrix of the score function:

$$F_{ij} \equiv \mathbb{E}\left[ S_i(\theta) S_j(\theta) \right] = \mathbb{E}\left[ \frac{\partial \ln p(y \mid \theta)}{\partial \theta_i} \frac{\partial \ln p(y \mid \theta)}{\partial \theta_j} \right]$$

Differentiating the identity $\mathbb{E}[S_i] = 0$ reveals the equivalent curvature formulation:

$$F_{ij} = -\mathbb{E}\left[ \frac{\partial^2 \ln p(y \mid \theta)}{\partial \theta_i \partial \theta_j} \right]$$

The Fisher information measures the expected curvature of the log-likelihood surface around the true parameter value: sharp peaks correspond to abundant information and tiny parameter errors.

## The Cramér-Rao Inequality

The Cramér-Rao bound establishes the fundamental physical limit on the precision of any unbiased estimator $\hat{\theta}(y)$ ($\mathbb{E}[\hat{\theta}] = \theta$).

For any unbiased scalar estimator $\hat{\theta}_i$:

$$\text{Var}(\hat{\theta}_i) \ge (F^{-1})_{ii}$$

In matrix form, the difference between the covariance matrix of any unbiased estimator and the inverse Fisher matrix is positive semi-definite:

$$\text{Cov}(\hat{\theta}) - F^{-1} \ge 0$$

An estimator that saturates the bound ($\text{Cov}(\hat{\theta}) = F^{-1}$) is termed **efficient**.

## Proof via the Schwarz Inequality and Saturation (Class 2026-11-16)

For a single parameter $\theta$, define a likelihood-weighted scalar product on the space of functions of the data $\vec x$,

$$(u(\vec x), v(\vec x)) = \int d^n x\, u(\vec x)v(\vec x)\mathcal L(\vec x\mid\theta).$$

Choosing $v(\vec x) = \hat\theta(\vec x) - \langle\hat\theta\rangle$ and the score function $u(\vec x) = \partial_\theta\ln\mathcal L(\vec x\mid\theta)$ gives $\operatorname{var}(\hat\theta) = (v, v)$ and $(u, u) = \langle(\partial_\theta\ln\mathcal L)^2\rangle$. For any function $w(\vec x)$ independent of $\theta$,

$$(u, w) = \int d^n x\, \frac{1}{\mathcal L}\frac{\partial\mathcal L}{\partial\theta} w(\vec x)\mathcal L = \frac{\partial}{\partial\theta}\langle w\rangle.$$

Applying this with $w = 1$ gives $(u, 1) = 0$, and with $w = \hat\theta$ for an unbiased estimator ($\langle\hat\theta\rangle = \theta$) gives $(u, v) = \partial_\theta\langle\hat\theta\rangle = 1$. The Schwarz inequality $(v, v) \ge (u, v)^2/(u, u)$ then yields $\operatorname{var}(\hat\theta) \ge 1/(u, u)$. Differentiating $\int d^n x\,\mathcal L = 1$ twice with respect to $\theta$ gives

$$0 = \frac{\partial^2}{\partial\theta^2}\int d^n x\,\mathcal L = \left\langle\frac{\partial^2\ln\mathcal L}{\partial\theta^2}\right\rangle + \left\langle\left(\frac{\partial\ln\mathcal L}{\partial\theta}\right)^2\right\rangle,$$

proving $F_{\theta\theta} = (u, u) = -\langle\partial_\theta^2\ln\mathcal L\rangle$.

- **Biased estimators** with $\langle\hat\theta\rangle = \theta + b(\theta)$ satisfy $(u, v) = 1 + b'(\theta)$, giving $\operatorname{var}(\hat\theta) \ge (1+b'(\theta))^2 / F_{\theta\theta}$ (see [[Biased estimators, James-Stein shrinkage and the bias-variance trade-off]]).
- **Saturation** occurs when equality holds in the Schwarz inequality, meaning $v \propto u$, or $\partial_\theta\ln\mathcal L(\vec x\mid\theta) = q(\theta)[\hat\theta(\vec x) - \langle\hat\theta\rangle]$. Integrating this differential equation forces the likelihood into the **exponential family**

  $$\mathcal L(\vec x\mid\theta) = \frac{m(\vec x)}{Z(\theta)}\exp\left[-\ell(\theta)\hat\theta(\vec x)\right],$$

  which includes multivariate Gaussian likelihoods whose parameters enter linearly in the mean.
- **Practical forecasting rule** In cosmology, the Fisher matrix accurately forecasts real analysis error bars when the likelihood is multivariate Gaussian, the prior is flat, the signal-to-noise ratio is high (so a non-linear mean is well linearised near the peak), and there are no strong parameter degeneracies. Otherwise full simulated data plus MCMC is required, with the Fisher bound remaining a consistency check because no unbiased pipeline can beat $F^{-1}$.

## Gaussian Likelihoods and the Tegmark Formula

For a multivariate Gaussian dataset $y \sim \mathcal{N}(\mu(\theta), \Sigma(\theta))$ where both the mean vector $\mu$ and covariance matrix $\Sigma$ depend on cosmological parameters, Tegmark et al. (1997) derived the exact Fisher matrix:

$$F_{ij} = \frac{\partial \mu^T}{\partial \theta_i} \Sigma^{-1} \frac{\partial \mu}{\partial \theta_j} + \frac{1}{2} \text{Tr}\left( \Sigma^{-1} \frac{\partial \Sigma}{\partial \theta_i} \Sigma^{-1} \frac{\partial \Sigma}{\partial \theta_j} \right)$$

- **First term (mean variation)**: Dominates in galaxy redshift surveys and Type Ia supernova distance ladders, where parameters shift the expected signal.
- **Second term (covariance variation)**: Dominates in CMB power spectrum analysis and cosmic shear surveys, where cosmological parameters alter the fluctuation spectrum and covariance of the Gaussian random field.

## Machine-checked in Lean (2026-11-21)


- `cramer_rao_biased` in `AstroStatistics/CramerRao.lean` follows the class proof step by step. The measure $\mu = \mathcal L(\vec x\mid\theta)\,d^n x$ turns the scalar product into $(u,v) = \int u\,v\,d\mu$. Schwarz is proved by expanding $0 \le (v - tu, v - tu)$ with $t = (u,v)/(u,u)$.
- `cramer_rao_of_likelihood` in `AstroStatistics/ScoreFacts.lean` also derives $(u,1) = 0$ and $(u,\hat\theta) = 1 + b'$ from $\int \mathcal L\,d^n x = 1$ and $\langle\hat\theta\rangle = \theta + b(\theta)$. Pulling $\partial_\theta$ inside the integral needs an integrable function of $\vec x$ that bounds $\lvert\partial_\theta\mathcal L\rvert$ and $\lvert\hat\theta\,\partial_\theta\mathcal L\rvert$ for every $\theta$ near $\theta_0$ (dominated convergence). The class proof uses this silently.
- Still informal: the curvature form $F = -\langle\partial_\theta^2\ln\mathcal L\rangle$ (it needs a second differentiation under the integral), the matrix version $\mathrm{Cov}(\hat\theta) - F^{-1} \ge 0$, and the exponential-family saturation argument.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[06_Fisher_Information_Matrix_Cramer_Rao_Bound_and_Survey_Forecasting]]
- [[Marginalized versus conditional parameter errors in Fisher forecasting]]
- [[Biased estimators, James-Stein shrinkage and the bias-variance trade-off]]
- [[Multivariate Gaussian Fisher matrix, trace representation and data matrix D]]
- [[Bernstein-von Mises theorem and Bayesian asymptotics]]



## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 184 to 197 and notes_liguori_astrostatistics.pdf, Chapter 6 (pp. 97 to 106)

## Linked References

- [[Bernstein-von Mises theorem and Bayesian asymptotics]]
- [[Exact CMB Wishart likelihood and Gaussian high-multipole limit]]
- [[Generalized least squares and correlated measurement errors]]
- [[Marginalized versus conditional parameter errors in Fisher forecasting]]
- [[Maximum likelihood versus maximum a posteriori estimation]]
- [[Transformation group invariance and Jeffreys prior]]
- [[Astro-Statistics_and_Cosmology_MOC]]


