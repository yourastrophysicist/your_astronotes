---
title: "Homework 06 - The characteristic function of a Gaussian is a Gaussian"
type: homework
course: "Astro-Statistics and Cosmology"
lecturer: "Prof. Michele Liguori"
problem: 6
status: solved
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - homework
  - astro-statistics
  - multivariate-gaussian
  - characteristic-function
  - master-year-2
---

# Homework 06 - The characteristic function of a Gaussian is a Gaussian


> [!abstract] Problem 6 of homework_astrostatistics.pdf
> Show that the characteristic function of a multivariate Gaussian $\mathcal N(\boldsymbol\mu, \Sigma)$ is another (unnormalized) multivariate Gaussian.

> [!tldr] Answer
> $\phi(\boldsymbol k) = \dfrac{(2\pi)^{n/2}}{\sqrt{\det\Sigma}}\;\mathcal N\big(\boldsymbol k;\ -i\Sigma^{-1}\boldsymbol\mu,\ \Sigma^{-1}\big)\, e^{-\frac12\boldsymbol\mu^T\Sigma^{-1}\boldsymbol\mu}$, a Gaussian in $\boldsymbol k$ whose covariance is the **precision** $\Sigma^{-1}$ of $\boldsymbol x$. For $\boldsymbol\mu = \boldsymbol 0$ it is a real Gaussian density times the constant $(2\pi)^{n/2}/\sqrt{\det\Sigma}$. The mean only contributes a phase.

Convention of [[Homework 04 - Characteristic function of the multivariate Gaussian\|problem 4]], $\phi(\boldsymbol k) = E[e^{-i\boldsymbol k\cdot\boldsymbol x}] = \exp(-i\boldsymbol\mu^T\boldsymbol k - \tfrac12\boldsymbol k^T\Sigma\boldsymbol k)$, proved there.

**No code needed**, the problem is a derivation.
**Lectures behind it** 2026-10-12 (normalisation, square completion), 2026-10-14 part 1 (Gaussian random field in real and Fourier space), and 2026-11-04 (Fourier transform of a stationary isotropic field and Wiener-Khinchin theorem).
**Master notes** [[03_Multivariate_Gaussians_Marginalization_Conditioning_and_Linear_Models]], [[07_CMB_Power_Spectrum_Likelihood_Analysis_and_Cosmic_Variance]].
**Zettels** [[Multivariate Gaussian density, mean vector and covariance matrix]], [[Square completion formula for a quadratic form with a linear term]], [[Cosmological fluctuations as a Gaussian random field, data as signal plus noise]].

---

## 1. What "is a Gaussian" has to mean


A (normalised) multivariate Gaussian density in $\boldsymbol k \in \mathbb R^n$ with centre $\boldsymbol m$ and covariance $M$ (symmetric positive definite) is

$$\mathcal N(\boldsymbol k;\ \boldsymbol m,\ M) = \frac{1}{(2\pi)^{n/2}\sqrt{\det M}}\exp\left[-\tfrac12(\boldsymbol k - \boldsymbol m)^T M^{-1}(\boldsymbol k - \boldsymbol m)\right] .$$

"Unnormalised Gaussian" means a constant times this. So the task is to put $\phi$ in this form and identify $\boldsymbol m$, $M$ and the constant. When $\boldsymbol\mu \neq \boldsymbol 0$ the centre $\boldsymbol m$ will turn out to be imaginary, and the formula is then read as an algebraic expression in $\boldsymbol k$, no longer a probability density.

## 2. Zero mean, the clean statement


For $\boldsymbol\mu = \boldsymbol 0$,

$$\phi(\boldsymbol k) = \exp\left(-\tfrac12\boldsymbol k^T\Sigma\boldsymbol k\right) = \exp\left[-\tfrac12\boldsymbol k^T(\Sigma^{-1})^{-1}\boldsymbol k\right] .$$

Matching with section 1, this is a Gaussian with $\boldsymbol m = \boldsymbol 0$ and $M = \Sigma^{-1}$, which is symmetric and positive definite because $\Sigma$ is. The normalisation constant follows from the Gaussian integral proved in class, applied with covariance $\Sigma^{-1}$,

$$\int d^n k\, e^{-\frac12\boldsymbol k^T\Sigma\boldsymbol k} = (2\pi)^{n/2}\sqrt{\det\Sigma^{-1}} = \frac{(2\pi)^{n/2}}{\sqrt{\det\Sigma}},$$

so

$$\boxed{\phi(\boldsymbol k) = \frac{(2\pi)^{n/2}}{\sqrt{\det\Sigma}}\;\mathcal N(\boldsymbol k;\ \boldsymbol 0,\ \Sigma^{-1})} .$$

It is unnormalised because the prefactor is not 1 in general. What is fixed instead is the **peak value**, $\phi(\boldsymbol 0) = E[1] = 1$, which is total probability.

## 3. Non-zero mean


**(a) Modulus and phase.** $\phi(\boldsymbol k) = e^{-i\boldsymbol\mu^T\boldsymbol k}\, e^{-\frac12\boldsymbol k^T\Sigma\boldsymbol k}$. The mean is a pure phase (translation theorem), and the modulus $\lvert\phi(\boldsymbol k)\rvert = e^{-\frac12\boldsymbol k^T\Sigma\boldsymbol k}$ is the real Gaussian of section 2 for every $\boldsymbol\mu$.

**(b) A single Gaussian with a complex centre.** Look for $\boldsymbol k_0 \in \mathbb C^n$ and a constant $c$ with

$$-\tfrac12\boldsymbol k^T\Sigma\boldsymbol k - i\boldsymbol\mu^T\boldsymbol k = -\tfrac12(\boldsymbol k - \boldsymbol k_0)^T\Sigma(\boldsymbol k - \boldsymbol k_0) + c \qquad \text{for all } \boldsymbol k .$$

The right side is $-\tfrac12\boldsymbol k^T\Sigma\boldsymbol k + \boldsymbol k_0^T\Sigma\boldsymbol k - \tfrac12\boldsymbol k_0^T\Sigma\boldsymbol k_0 + c$ (using $\Sigma$ symmetric). Matching the linear terms for all $\boldsymbol k$ gives $\Sigma\boldsymbol k_0 = -i\boldsymbol\mu$, so $\boldsymbol k_0 = -i\Sigma^{-1}\boldsymbol\mu$. Matching the constants gives $c = \tfrac12\boldsymbol k_0^T\Sigma\boldsymbol k_0 = \tfrac12(-i)^2\boldsymbol\mu^T\Sigma^{-1}\boldsymbol\mu = -\tfrac12\boldsymbol\mu^T\Sigma^{-1}\boldsymbol\mu$. Hence

$$\phi(\boldsymbol k) = e^{-\frac12\boldsymbol\mu^T\Sigma^{-1}\boldsymbol\mu}\,\exp\left[-\tfrac12(\boldsymbol k + i\Sigma^{-1}\boldsymbol\mu)^T\,\Sigma\,(\boldsymbol k + i\Sigma^{-1}\boldsymbol\mu)\right],$$

the Gaussian form of section 1 with covariance $M = \Sigma^{-1}$, centre $\boldsymbol m = -i\Sigma^{-1}\boldsymbol\mu$, and constant $e^{-\frac12\boldsymbol\mu^T\Sigma^{-1}\boldsymbol\mu}\,(2\pi)^{n/2}/\sqrt{\det\Sigma}$.

*Check.* At $\boldsymbol k = \boldsymbol 0$ the exponent is $-\tfrac12\boldsymbol\mu^T\Sigma^{-1}\boldsymbol\mu - \tfrac12(i)^2\boldsymbol\mu^T\Sigma^{-1}\boldsymbol\mu = 0$, so $\phi(\boldsymbol 0) = 1$, as it must.

Form (a) is the one to give at the board, form (b) is the literal answer to "another Gaussian". With the $e^{+ikx}$ convention the centre would be $+i\Sigma^{-1}\boldsymbol\mu$.

## 4. Physical reading


- **Widths invert.** Covariance $\Sigma$ in $\boldsymbol x$ becomes covariance $\Sigma^{-1}$ in $\boldsymbol k$. Along an eigenvector of $\Sigma$ with eigenvalue $\lambda$ the width is $\sqrt\lambda$ in $\boldsymbol x$ and $1/\sqrt\lambda$ in $\boldsymbol k$, so the product of widths is 1 in every direction. It is the uncertainty relation $\Delta x\,\Delta k \ge \tfrac12$ of quantum mechanics, saturated by the Gaussian (there $\Delta$ refers to $\lvert\psi\rvert^2$, hence the $\tfrac12$).
- **Closure.** Because $\ln\phi$ stays a quadratic polynomial under products and under $\boldsymbol k \to A^T\boldsymbol k$, sums and linear maps of Gaussians stay Gaussian ([[Homework 04 - Characteristic function of the multivariate Gaussian\|problem 4, section 4]]).
- **Cosmology.** A Gaussian random field in real space is Gaussian in Fourier space. That is why the CMB $a_{\ell m}$ and the galaxy $\delta_{\boldsymbol k}$ are Gaussian at linear order.

## 5. Exam traps


- "Another Gaussian" does not mean a probability density in $\boldsymbol k$. In general $\phi$ is complex and $\int d^nk\,\phi \neq 1$.
- The covariance of the $\boldsymbol k$ Gaussian is $\Sigma^{-1}$. The matrix that appears in the exponent of $\phi$ is $\Sigma$, which is the **inverse** of that covariance.
- The sign of the imaginary centre depends on the convention for $\phi$.

## Related


- Previous [[Homework 05 - Moments of the multivariate Gaussian from the characteristic function]], next [[Homework 07 - Bivariate Gaussian, marginal and conditional intervals, Cholesky, Metropolis-Hastings and Gibbs]]