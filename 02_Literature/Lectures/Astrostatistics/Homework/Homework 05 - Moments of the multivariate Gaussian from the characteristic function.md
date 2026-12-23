---
title: "Homework 05 - Moments of the multivariate Gaussian from the characteristic function"
type: homework
course: "Astro-Statistics and Cosmology"
lecturer: "Prof. Michele Liguori"
problem: 5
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

# Homework 05 - Moments of the multivariate Gaussian from the characteristic function


> [!abstract] Problem 5 of homework_astrostatistics.pdf
> The characteristic function is useful because it can be used to generate moments of the distribution via differentiation,
>
> $$E\left[x_\alpha^{n_\alpha}\cdots x_\beta^{n_\beta}\right] = \left[\frac{\partial^{n_\alpha + \dots + n_\beta}\phi(\boldsymbol k)}{\partial(-ik_\alpha)^{n_\alpha}\cdots\partial(-ik_\beta)^{n_\beta}}\right]_{\boldsymbol k = 0}. \tag{3}$$
>
> Apply this to a multivariate Gaussian, $\mathcal N(\boldsymbol\mu, \Sigma)$, to find its mean and covariance.

> [!tldr] Answer
> $E[x_\alpha] = \mu_\alpha$ and $\operatorname{Cov}(x_\alpha, x_\beta) = \Sigma_{\alpha\beta}$. So the two symbols in the Gaussian density really are its mean and its covariance. Since $\ln\phi$ is a quadratic polynomial, every cumulant beyond the second vanishes.

Convention of [[Homework 04 - Characteristic function of the multivariate Gaussian\|problem 4]], $\phi(\boldsymbol k) = E[e^{-i\boldsymbol k\cdot\boldsymbol x}] = \exp(-i\boldsymbol\mu^T\boldsymbol k - \tfrac12\boldsymbol k^T\Sigma\boldsymbol k)$, which is why the derivatives are taken with respect to $-ik$. (The sheet has a stray "]" inside the expectation in (3) and writes the order as $n_\alpha\dots n_\beta$, both typos. The order is the sum of the exponents.)

**No code needed**, the problem is a derivation.
**Lectures behind it** 2026-10-12 (mean vector and covariance matrix of the multivariate normal, section 12 announcement) and 2026-11-18 (section 8 uses the fourth central moment $E[x^4] = 3\sigma^4$ of section 5 to derive the Fisher information $F(\sigma) = 2/\sigma^2$ and Jeffreys prior $1/\sigma$).
**Master notes** [[03_Multivariate_Gaussians_Marginalization_Conditioning_and_Linear_Models]], [[10_Prior_Assignment_Transformation_Invariance_and_Maximum_Entropy]].
**Zettels** [[Multivariate Gaussian density, mean vector and covariance matrix]], [[Covariance of a multivariate Gaussian from the derivative of the log determinant]] (another route to the same covariance), [[Jeffreys prior for the mean and the standard deviation of a Gaussian]].

---

## 1. Why formula (3) holds


Write $\partial_\alpha \equiv \partial/\partial k_\alpha$. Since $\partial/\partial(-ik_\alpha) = \frac{1}{-i}\partial_\alpha = i\,\partial_\alpha$,

$$i\,\partial_\alpha\, e^{-i\boldsymbol k\cdot\boldsymbol x} = i\,(-ix_\alpha)\,e^{-i\boldsymbol k\cdot\boldsymbol x} = x_\alpha\, e^{-i\boldsymbol k\cdot\boldsymbol x} .$$

Each derivative brings down one factor of a coordinate. Applying $m$ of them to (1) of problem 4,

$$\frac{\partial^{m}\phi}{\partial(-ik_{\alpha_1})\cdots\partial(-ik_{\alpha_m})}(\boldsymbol k) = \int d^n x\; x_{\alpha_1}\cdots x_{\alpha_m}\, e^{-i\boldsymbol k\cdot\boldsymbol x}\, p(\boldsymbol x), \tag{4}$$

and at $\boldsymbol k = \boldsymbol 0$ the exponential is 1, which leaves $E[x_{\alpha_1}\cdots x_{\alpha_m}]$.

*Justification of differentiating under the integral.* The $\boldsymbol k$ derivative of the integrand of order $m$ is bounded in modulus by $\lvert x_{\alpha_1}\cdots x_{\alpha_m}\rvert\,p(\boldsymbol x)$, independent of $\boldsymbol k$. If this is integrable, which is the statement that the $m$-th absolute moment exists, dominated convergence allows the exchange. For a Gaussian every absolute moment is finite, because $\lvert\boldsymbol x\rvert^m e^{-\frac12(\boldsymbol x-\boldsymbol\mu)^T\Sigma^{-1}(\boldsymbol x-\boldsymbol\mu)}$ is integrable for every $m$.

## 2. The mean


In components,

$$\ln\phi(\boldsymbol k) = -i\sum_\gamma \mu_\gamma k_\gamma - \tfrac12\sum_{\gamma\delta}\Sigma_{\gamma\delta}k_\gamma k_\delta .$$

Because $\Sigma$ is symmetric, $\partial_\alpha\big(\tfrac12\sum_{\gamma\delta}\Sigma_{\gamma\delta}k_\gamma k_\delta\big) = \tfrac12\sum_\delta\Sigma_{\alpha\delta}k_\delta + \tfrac12\sum_\gamma\Sigma_{\gamma\alpha}k_\gamma = (\Sigma\boldsymbol k)_\alpha$. Hence

$$\partial_\alpha\phi = \big[-i\mu_\alpha - (\Sigma\boldsymbol k)_\alpha\big]\phi, \qquad i\,\partial_\alpha\phi = \underbrace{\big[\mu_\alpha - i(\Sigma\boldsymbol k)_\alpha\big]}_{\equiv\, m_\alpha(\boldsymbol k)}\phi . \tag{5}$$

At $\boldsymbol k = \boldsymbol 0$, $m_\alpha(\boldsymbol 0) = \mu_\alpha$ and $\phi(\boldsymbol 0) = 1$, so

$$\boxed{E[x_\alpha] = \mu_\alpha} .$$

## 3. The second moment and the covariance


Apply $i\,\partial_\beta$ to (5), with the product rule. Note $i\,\partial_\beta m_\alpha = i\cdot(-i\Sigma_{\alpha\beta}) = \Sigma_{\alpha\beta}$ and $i\,\partial_\beta\phi = m_\beta\phi$ by (5) again,

$$\frac{\partial^2\phi}{\partial(-ik_\beta)\,\partial(-ik_\alpha)} = (i\,\partial_\beta m_\alpha)\,\phi + m_\alpha\,(i\,\partial_\beta\phi) = \big[\Sigma_{\alpha\beta} + m_\alpha(\boldsymbol k)\,m_\beta(\boldsymbol k)\big]\phi(\boldsymbol k) .$$

At $\boldsymbol k = \boldsymbol 0$,

$$E[x_\alpha x_\beta] = \Sigma_{\alpha\beta} + \mu_\alpha\mu_\beta, \qquad \boxed{\operatorname{Cov}(x_\alpha, x_\beta) \equiv E[x_\alpha x_\beta] - E[x_\alpha]E[x_\beta] = \Sigma_{\alpha\beta}} .$$

In particular $\operatorname{Var}(x_\alpha) = \Sigma_{\alpha\alpha}$. This is the content of the problem. The parameters $\boldsymbol\mu$ and $\Sigma$ that appear in the density are, by calculation, the mean vector and the covariance matrix.

## 4. The shorter route, cumulants


The same derivatives applied to $K(\boldsymbol k) \equiv \ln\phi(\boldsymbol k)$ generate the **cumulants** $\kappa$. The first cumulant is the mean and the second is the covariance, for any distribution, because

$$i\,\partial_\alpha K = \frac{i\,\partial_\alpha\phi}{\phi}, \qquad (i\,\partial_\beta)(i\,\partial_\alpha) K = \frac{(i\partial_\beta)(i\partial_\alpha)\phi}{\phi} - \frac{(i\partial_\alpha\phi)(i\partial_\beta\phi)}{\phi^2} \xrightarrow{\boldsymbol k = 0} E[x_\alpha x_\beta] - E[x_\alpha]E[x_\beta] .$$

For the Gaussian $K = -i\boldsymbol\mu^T\boldsymbol k - \tfrac12\boldsymbol k^T\Sigma\boldsymbol k$, so $\kappa_\alpha = \mu_\alpha$ and $\kappa_{\alpha\beta} = \Sigma_{\alpha\beta}$ in one line each, and **every cumulant of order three or higher is zero**, since $K$ is a polynomial of degree two. Skewness and excess kurtosis vanish. This is the cleanest statement of "a Gaussian is fully described by its mean and covariance".

## 5. Extension, the fourth moment (Isserlis or Wick theorem)


Not asked, but it is the same machine, and it is used every time a power spectrum error bar is computed in cosmology. Take $\boldsymbol\mu = \boldsymbol 0$ and expand

$$\phi = e^{-\frac12\boldsymbol k^T\Sigma\boldsymbol k} = 1 - \tfrac12\boldsymbol k^T\Sigma\boldsymbol k + \tfrac18(\boldsymbol k^T\Sigma\boldsymbol k)^2 + \mathcal O(k^6) .$$

Four derivatives with respect to $-ik$ carry a factor $i^4 = 1$, and at $\boldsymbol k = \boldsymbol 0$ only the quartic term survives. Write $(\boldsymbol k^T\Sigma\boldsymbol k)^2 = \sum_{ijlm}\Sigma_{ij}\Sigma_{lm}k_ik_jk_lk_m$. Its derivative $\partial_a\partial_b\partial_c\partial_d$ is a sum over the $4! = 24$ ways of assigning $(a,b,c,d)$ to the slots $(i,j,l,m)$. Each of the three pairings $\\{ab\vert cd\\}$, $\\{ac\vert bd\\}$, $\\{ad\vert bc\\}$ appears $2 \times 2 \times 2 = 8$ times (order inside the first pair, inside the second, and which pair goes first). Hence

$$E[x_ax_bx_cx_d] = \tfrac18\cdot 8\,(\Sigma_{ab}\Sigma_{cd} + \Sigma_{ac}\Sigma_{bd} + \Sigma_{ad}\Sigma_{bc}) = \Sigma_{ab}\Sigma_{cd} + \Sigma_{ac}\Sigma_{bd} + \Sigma_{ad}\Sigma_{bc} .$$

For one variable, $E[x^4] = 3\sigma^4$. Odd moments of a zero mean Gaussian vanish because $\phi$ is even in $\boldsymbol k$.

## 6. Exam traps


- With the sheet's convention the derivative is with respect to $-ik$. With the $e^{+ikx}$ convention it is with respect to $+ik$. Mixing them gives $-\boldsymbol\mu$ for the mean.
- $E[x_\alpha x_\beta]$ is the second moment, not the covariance. Subtract $\mu_\alpha\mu_\beta$.
- Use the symmetry of $\Sigma$ when differentiating the quadratic form, otherwise $\tfrac12(\Sigma + \Sigma^T)$ appears.
- Differentiating under the integral needs the moment to exist. True for the Gaussian, false for example for the Cauchy distribution, whose $\phi = e^{-\lvert k\rvert}$ is not differentiable at $0$.

## Related


- Previous [[Homework 04 - Characteristic function of the multivariate Gaussian]], next [[Homework 06 - The characteristic function of a Gaussian is a Gaussian]]