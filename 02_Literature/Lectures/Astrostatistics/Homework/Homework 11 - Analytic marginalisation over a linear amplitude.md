---
title: "Homework 11 - Analytic marginalisation over a linear amplitude"
type: homework
course: "Astro-Statistics and Cosmology"
lecturer: "Prof. Michele Liguori"
problem: 11
status: solved
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - homework
  - astro-statistics
  - marginalisation
  - nuisance-parameters
  - master-year-2
---

# Homework 11 - Analytic marginalisation over a linear amplitude


> [!abstract] Problem 11 of homework_astrostatistics.pdf
> Consider a likelihood with the average depending on some amplitude $A$, just rescaling the mean
>
> $$L(\Theta, x) = \frac{1}{(2\pi)^{N/2}|C|^{1/2}}\exp\left[-\frac12(x - A\bar x)^T C^{-1}(x - A\bar x)\right] \tag{8}$$
>
> In the above $\bar x$ is the theoretical expectation value, depending on the parameter vector $\Theta$, in which we set the amplitude parameter $A$ to $A = 1$. Marginalize over $A$ assuming a uniform (unnormalized) $p(A) = 1$ prior.

> [!tldr] Answer
> With $F(\Theta) \equiv \bar x^T C^{-1}\bar x$ and $B(\Theta) \equiv \bar x^T C^{-1}x$,
>
> $$\boxed{L_{\rm marg}(\Theta) = \int_{-\infty}^{\infty}L\,dA = \frac{1}{(2\pi)^{(N-1)/2}\,|C|^{1/2}\,F^{1/2}}\exp\left[-\frac12\left(x^TC^{-1}x - \frac{B^2}{F}\right)\right]}$$
>
> The exponent is the $\chi^2$ at the best-fit amplitude $\hat A = B/F$, and the prefactor $F^{-1/2}$ is the width of the amplitude posterior. Both depend on $\Theta$ through $\bar x$, so neither may be dropped.

Here $x$ denotes the data vector (length $N$) and $\bar x = \bar x(\Theta)$ the model at unit amplitude, as in the sheet. I write vectors in plain type to match it.

**No code needed**, the problem is a Gaussian integral.
**Lectures behind it** 2026-10-12 (marginalisation by square completion), 2026-10-07 (amplitudes as nuisance parameters, the signal on a background), 2026-11-25 (hierarchical amplitude / absolute-magnitude marginalisation in SN Ia cosmology), and 2026-11-30 (Laplace evidence approximation, why the Occam factor $F^{-1/2}$ appears and why improper priors fail for Bayes factors).
**Master notes** [[03_Multivariate_Gaussians_Marginalization_Conditioning_and_Linear_Models]], [[11_Model_Selection_Bayesian_Evidence_and_Savage_Dickey_Ratio]].
**Zettels** [[Marginalization and nuisance parameters]], [[Square completion formula for a quadratic form with a linear term]], [[Laplace quadratic approximation of the posterior]], [[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]], [[Laplace approximation of the Bayes factor for nested models]], [[Prior volume dependence of the Bayesian evidence]].

---

## 1. Assumptions


- **(C)** $C$ is symmetric positive definite and does not depend on $A$. It may depend on $\Theta$, which is why $\lvert C\rvert$ is kept.
- **(N)** $\bar x(\Theta) \neq 0$. Then $F = \bar x^TC^{-1}\bar x > 0$ by positive definiteness of $C^{-1}$. If $\bar x = 0$ the likelihood does not depend on $A$ and the integral over an improper flat prior diverges.
- **(U)** $p(A) = 1$ on the whole real line, negative amplitudes included. This prior is improper, a point discussed in section 5.

## 2. Completing the square in $A$


Expand the quadratic form, using $C^{-1}$ symmetric so that $x^TC^{-1}\bar x = \bar x^TC^{-1}x = B$,

$$\chi^2(A) \equiv (x - A\bar x)^TC^{-1}(x - A\bar x) = x^TC^{-1}x - 2AB + A^2F . \tag{2.1}$$

Completing the square in $A$, with $F > 0$ by (N),

$$\chi^2(A) = F\left(A - \frac BF\right)^2 + x^TC^{-1}x - \frac{B^2}{F} . \tag{2.2}$$

*Check.* Expanding $F(A - B/F)^2 = FA^2 - 2AB + B^2/F$ and adding the rest gives (2.1).

So, as a function of $A$, the likelihood is an unnormalised Gaussian with mean and variance

$$\hat A(\Theta) = \frac{B}{F} = \frac{\bar x^TC^{-1}x}{\bar x^TC^{-1}\bar x}, \qquad \sigma_A^2(\Theta) = \frac1F = \frac{1}{\bar x^TC^{-1}\bar x} .$$

This is [[Homework 08 - Template fitting and the generalised least squares amplitudes\|problem 8]] with a single template $\bar x$, as it should be.

## 3. The integral


Using $\int_{-\infty}^{\infty}e^{-F(A - \hat A)^2/2}\,dA = \sqrt{2\pi/F}$ (a shifted 1D Gaussian integral, valid for $F > 0$),

$$\int_{-\infty}^{\infty}L(\Theta, x)\cdot 1\,dA = \frac{1}{(2\pi)^{N/2}|C|^{1/2}}\,e^{-\frac12\left(x^TC^{-1}x - B^2/F\right)}\sqrt{\frac{2\pi}{F}},$$

which is the boxed result. Two equivalent ways of writing the exponent are useful.

- **As the minimum $\chi^2$.** By (2.2), $x^TC^{-1}x - B^2/F = \chi^2(\hat A)$. So

  $$L_{\rm marg}(\Theta) = \underbrace{\frac{e^{-\chi^2_{\min}(\Theta)/2}}{(2\pi)^{N/2}|C|^{1/2}}}_{\text{profile likelihood } L(\Theta, \hat A(\Theta))}\ \times\ \underbrace{\sqrt{2\pi}\,\sigma_A(\Theta)}_{\text{width of the amplitude posterior}} .$$

- **As a projected quadratic form.** $x^TC^{-1}x - B^2/F = x^T\Pi\,x$ with

  $$\Pi \equiv C^{-1} - \frac{C^{-1}\bar x\,\bar x^TC^{-1}}{\bar x^TC^{-1}\bar x}, \qquad \Pi\bar x = 0 .$$

  $\Pi$ removes from the data the component along the template. The marginal likelihood only "sees" the shape of $\bar x$ through what is left, never the overall amplitude.

## 4. Why the prefactor matters


The factor $F^{-1/2} = (\bar x^TC^{-1}\bar x)^{-1/2}$ depends on $\Theta$. Dropping it, which is the same as using the profile likelihood instead of the marginal one, changes the posterior on $\Theta$. It penalises values of $\Theta$ for which the template is strong ($F$ large), because then only a narrow range of $A$ fits the data, so less of the flat prior volume is compatible with them. This is an Occam factor. The Laplace approximation would give the same answer here **exactly**, because the likelihood is exactly Gaussian in $A$.

## 5. Same result as infinite prior variance on $A$


A second derivation, useful as a check and widely used for foreground and template marginalisation in CMB analysis. Give $A$ a Gaussian prior $\mathcal N(0, \alpha)$. Then $x = A\bar x + n$ is a sum of two independent Gaussian vectors, so by [[Homework 04 - Characteristic function of the multivariate Gaussian\|problem 4]] (covariances add),

$$\int L\,\mathcal N(A;\, 0, \alpha)\,dA = \mathcal N\!\left(x;\ 0,\ C + \alpha\,\bar x\bar x^T\right) .$$

The flat prior is the limit $p(A) = 1 = \lim_{\alpha\to\infty}\sqrt{2\pi\alpha}\;\mathcal N(A;\, 0, \alpha)$ pointwise. Two matrix identities give the limit.
- *Sherman-Morrison.* $(C + \alpha\bar x\bar x^T)^{-1} = C^{-1} - \dfrac{\alpha\,C^{-1}\bar x\bar x^TC^{-1}}{1 + \alpha F} \xrightarrow{\alpha\to\infty} \Pi .$
- *Matrix determinant lemma.* $\det(C + \alpha\bar x\bar x^T) = \det C\,(1 + \alpha F)$, so $\sqrt{2\pi\alpha}\,\big[(2\pi)^N\det C\,(1 + \alpha F)\big]^{-1/2} \to (2\pi)^{-(N-1)/2}\lvert C\rvert^{-1/2}F^{-1/2}$.

Together they reproduce the boxed result. In words, **marginalising over a free amplitude is the same as adding infinite noise along the template direction**. (Exchanging the limit with the integral is justified by monotone convergence, since $\sqrt{2\pi\alpha}\,\mathcal N(A; 0, \alpha) = e^{-A^2/2\alpha}$ increases to 1.)

## 6. Caveats


- **Improper prior.** $p(A) = 1$ is not normalisable, so $L_{\rm marg}$ is defined only up to an arbitrary constant. That is harmless for inference on $\Theta$ within one model. It is not harmless for model comparison, since Bayesian evidences would inherit the arbitrary constant.
- **Positive amplitude.** If physics requires $A \ge 0$, the integral runs over $[0, \infty)$ and the Gaussian integral becomes $\sqrt{\pi/2F}\,\operatorname{erfc}\\!\big(-\hat A\sqrt{F/2}\big)$. This reduces to the result above when $\hat A \gg \sigma_A$.
- **Noise depending on $A$.** If $C$ depended on $A$ (Poisson noise, cosmic variance) the integrand would not be Gaussian in $A$ and the result would not be exact.

## 7. Exam traps


- Keep the $\lvert C\rvert^{-1/2}$ and $F^{-1/2}$ factors whenever they can depend on $\Theta$.
- The marginal likelihood is not the likelihood at the best-fit amplitude. They differ by the factor $\sqrt{2\pi}\,\sigma_A(\Theta)$.
- Check $F > 0$ before dividing by it.

## Related


- Previous [[Homework 10 - LASSO and ridge regression as MAP estimates]], next [[Homework 12 - Bayesian spectrum analysis and the periodogram]]