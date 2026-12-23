---
title: "Homework 08 - Template fitting and the generalised least squares amplitudes"
type: homework
course: "Astro-Statistics and Cosmology"
lecturer: "Prof. Michele Liguori"
problem: 8
status: solved
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - homework
  - astro-statistics
  - linear-model
  - least-squares
  - master-year-2
---

# Homework 08 - Template fitting and the generalised least squares amplitudes


> [!abstract] Problem 8 of homework_astrostatistics.pdf
> We consider a data vector $\vec d$ of length $N$. We want to fit the data using a linear combination of $M$ templates $\vec t$ with unknown amplitudes $\vec A$, i.e. we assume that the average of the data is given by
>
> $$\langle\vec d\rangle = \sum_{i=1}^{M} A_i\,\vec t_i \equiv \vec A^{\,t}\cdot T. \tag{4}$$
>
> If we further assume that the data are Gaussian distributed with covariance $C$, the best-fit amplitude parameter vector is found via maximization of the chi-squared statistics
>
> $$\chi^2 = \left(\vec d - \vec A^{\,t} T\right)^t C^{-1}\left(\vec d - \vec A^{\,t} T\right). \tag{5}$$
>
> Perform such maximization to get an estimate of $\vec A$.

> [!tldr] Answer
>
> $$\hat{\boldsymbol A} = F^{-1}\,T C^{-1}\boldsymbol d, \qquad F \equiv T C^{-1} T^T \quad (M \times M),$$
>
> where $T$ is the $M \times N$ matrix whose rows are the templates. It is the unique minimum of $\chi^2$ (the "maximisation" in the sheet is of the likelihood $\propto e^{-\chi^2/2}$). Moreover $\chi^2(\boldsymbol A) = \chi^2_{\min} + (\boldsymbol A - \hat{\boldsymbol A})^T F(\boldsymbol A - \hat{\boldsymbol A})$ **exactly**, so $\hat{\boldsymbol A}$ is unbiased with covariance $F^{-1}$, and $F$ is the Fisher matrix.

**No code needed**, the problem is a derivation.
**Lectures behind it** 2026-10-12 (section 6, the Gaussian linear model), 2026-10-14 part 2 (linear gradient of the log posterior, errors exact in the linear case, maximum posterior becomes $\chi^2$ minimisation), and 2026-11-16 (Cramér-Rao proof via the score inner product and saturation for linear Gaussian models in the exponential family).
**Master notes** [[03_Multivariate_Gaussians_Marginalization_Conditioning_and_Linear_Models]], [[06_Fisher_Information_Matrix_Cramer_Rao_Bound_and_Survey_Forecasting]].
**Zettels** [[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]], [[Linear gradient of the log posterior, the maximum as a linear system]], [[Generalized least squares and correlated measurement errors]], [[From maximum posterior to chi-square minimisation to least squares fitting]], [[Fisher information matrix and Cramer-Rao bound]], [[Statistical estimators, unbiasedness and the search for the best unbiased estimator]], [[Square completion formula for a quadratic form with a linear term]].

---

## 1. Notation and assumptions


Use column vectors throughout. $\boldsymbol d \in \mathbb R^N$, $\boldsymbol A \in \mathbb R^M$, and

$$T = \begin{pmatrix} \boldsymbol t_1^T \\ \vdots \\ \boldsymbol t_M^T \end{pmatrix} \in \mathbb R^{M \times N}, \qquad \langle\boldsymbol d\rangle = \sum_i A_i\boldsymbol t_i = T^T\boldsymbol A .$$

The sheet's row vector $\vec A^{\,t}T$ is the transpose of $T^T\boldsymbol A$, so (5) reads

$$\chi^2(\boldsymbol A) = (\boldsymbol d - T^T\boldsymbol A)^T C^{-1}(\boldsymbol d - T^T\boldsymbol A) . \tag{1.1}$$

Assumptions.
- **(G)** $\boldsymbol d \sim \mathcal N(T^T\boldsymbol A_\star, C)$ for some true $\boldsymbol A_\star$, with $C$ symmetric positive definite and **known**, independent of $\boldsymbol A$.
- **(L)** The templates are linearly independent, $\operatorname{rank} T = M$ (so $M \le N$). This is the condition under which the amplitudes can be told apart by the data.

The likelihood is $\mathcal L(\boldsymbol A) = (2\pi)^{-N/2}(\det C)^{-1/2}e^{-\chi^2(\boldsymbol A)/2}$, so **maximising the likelihood is minimising $\chi^2$**. The sheet says "maximization of the chi-squared", which should read minimisation of $\chi^2$, or maximisation of $\mathcal L$.

## 2. The matrix $F$ is invertible


> [!note] Lemma 1
> Under (G) and (L), $F \equiv T C^{-1} T^T$ is symmetric positive definite, hence invertible.

*Proof.* Symmetry, $F^T = T (C^{-1})^T T^T = F$ since $C^{-1}$ is symmetric. For $\boldsymbol v \in \mathbb R^M$, $\boldsymbol v^T F\boldsymbol v = (T^T\boldsymbol v)^T C^{-1}(T^T\boldsymbol v) \ge 0$, because $C^{-1}$ is positive definite. Equality forces $T^T\boldsymbol v = \boldsymbol 0$, that is $\sum_i v_i\boldsymbol t_i = \boldsymbol 0$, which by (L) forces $\boldsymbol v = \boldsymbol 0$. $\square$

If (L) fails, some combination of templates is invisible in the data, $F$ is singular, and that combination of amplitudes is not determined. That is the algebraic face of a perfect parameter degeneracy.

## 3. The stationary point


Expand (1.1), using that a scalar equals its transpose and $C^{-1}$ is symmetric,

$$\chi^2(\boldsymbol A) = \boldsymbol d^T C^{-1}\boldsymbol d - 2\boldsymbol A^T T C^{-1}\boldsymbol d + \boldsymbol A^T F\boldsymbol A . \tag{3.1}$$

With $\boldsymbol b \equiv T C^{-1}\boldsymbol d \in \mathbb R^M$ and the identities $\partial_{\boldsymbol A}(\boldsymbol A^T\boldsymbol b) = \boldsymbol b$, $\partial_{\boldsymbol A}(\boldsymbol A^T F\boldsymbol A) = (F + F^T)\boldsymbol A = 2F\boldsymbol A$,

$$\frac{\partial\chi^2}{\partial\boldsymbol A} = -2\boldsymbol b + 2F\boldsymbol A = -2\,T C^{-1}(\boldsymbol d - T^T\boldsymbol A) .$$

In components, $\partial\chi^2/\partial A_j = -2\,\boldsymbol t_j^T C^{-1}(\boldsymbol d - T^T\boldsymbol A)$, the residual projected on template $j$ with the metric $C^{-1}$. Setting the gradient to zero gives the **normal equations**

$$F\,\boldsymbol A = T C^{-1}\boldsymbol d \qquad\Longrightarrow\qquad \boxed{\hat{\boldsymbol A} = \left(T C^{-1} T^T\right)^{-1} T C^{-1}\boldsymbol d} \tag{3.2}$$

by Lemma 1.

## 4. It is the global minimum, and the exact quadratic form


> [!note] Proposition 2
> For every $\boldsymbol A$, $\ \chi^2(\boldsymbol A) = \chi^2(\hat{\boldsymbol A}) + (\boldsymbol A - \hat{\boldsymbol A})^T F (\boldsymbol A - \hat{\boldsymbol A})$.

*Proof.* Complete the square in (3.1) using $\boldsymbol b = F\hat{\boldsymbol A}$,

$$\boldsymbol A^T F\boldsymbol A - 2\boldsymbol A^T F\hat{\boldsymbol A} = (\boldsymbol A - \hat{\boldsymbol A})^T F(\boldsymbol A - \hat{\boldsymbol A}) - \hat{\boldsymbol A}^T F\hat{\boldsymbol A},$$

so $\chi^2(\boldsymbol A) = \big[\boldsymbol d^T C^{-1}\boldsymbol d - \hat{\boldsymbol A}^T F\hat{\boldsymbol A}\big] + (\boldsymbol A - \hat{\boldsymbol A})^T F(\boldsymbol A - \hat{\boldsymbol A})$. Evaluating at $\boldsymbol A = \hat{\boldsymbol A}$ identifies the bracket as $\chi^2(\hat{\boldsymbol A})$. $\square$

Since $F$ is positive definite, the second term is $> 0$ for $\boldsymbol A \neq \hat{\boldsymbol A}$. So $\hat{\boldsymbol A}$ is the **unique global minimum**, not just a stationary point. (Equivalently, the Hessian $\partial^2\chi^2/\partial\boldsymbol A\,\partial\boldsymbol A^T = 2F$ is positive definite and $\chi^2$ is a quadratic function.)

There is no Taylor approximation here. A model linear in the parameters with Gaussian noise gives a likelihood that is **exactly** Gaussian in the parameters, which was the point of the 14 October lecture, "errors are exact in the linear case".

## 5. Statistical properties of the estimator


$\hat{\boldsymbol A} = W\boldsymbol d$ with $W = F^{-1}TC^{-1}$, a fixed linear map, so $\hat{\boldsymbol A}$ is Gaussian with

$$E[\hat{\boldsymbol A}] = F^{-1}TC^{-1}\,T^T\boldsymbol A_\star = F^{-1}F\boldsymbol A_\star = \boldsymbol A_\star \quad\text{(unbiased)},$$

$$\operatorname{Cov}(\hat{\boldsymbol A}) = W C W^T = F^{-1}TC^{-1}\,C\,C^{-1}T^T F^{-1} = F^{-1}F F^{-1} = F^{-1} .$$

**Fisher matrix.** $-\partial^2\ln\mathcal L/\partial A_i\partial A_j = \tfrac12\,\partial^2\chi^2/\partial A_i\partial A_j = F_{ij}$, independent of the data. So $F$ is the Fisher matrix and $\operatorname{Cov}(\hat{\boldsymbol A}) = F^{-1}$ **saturates the Cramér-Rao bound**. No unbiased estimator does better. It is also the best linear unbiased estimator (Gauss-Markov), a statement that holds even without the Gaussian assumption.

**Bayesian reading.** With a uniform prior on $\boldsymbol A$, Proposition 2 gives the posterior

$$p(\boldsymbol A \mid \boldsymbol d) = \mathcal N(\boldsymbol A;\ \hat{\boldsymbol A},\ F^{-1})$$

exactly. So $\hat{\boldsymbol A}$ is at once the maximum likelihood estimate, the MAP, the posterior mean and the posterior median, and the error bars are $\sqrt{(F^{-1})_{ii}}$ (marginal) or $1/\sqrt{F_{ii}}$ (others fixed), as in [[Homework 07 - Bivariate Gaussian, marginal and conditional intervals, Cholesky, Metropolis-Hastings and Gibbs\|problem 7]].

## 6. Sanity checks on special cases


- **One template, white noise** ($M = 1$, $C = \sigma^2\mathbb 1$). $F = \boldsymbol t^T\boldsymbol t/\sigma^2$ and $\hat A = \boldsymbol t^T\boldsymbol d/\boldsymbol t^T\boldsymbol t$, the projection of the data on the template, with $\sigma_A = \sigma/\lvert\boldsymbol t\rvert$. For $\boldsymbol t = (1,\dots,1)$ this is the sample mean with error $\sigma/\sqrt N$.
- **Uncorrelated, unequal errors** ($C = \operatorname{diag}\sigma_k^2$). (3.2) becomes weighted least squares with weights $1/\sigma_k^2$ ([[Weighted least squares]]).
- **Square, invertible $T$** ($M = N$). $\hat{\boldsymbol A} = (T^T)^{-1}\boldsymbol d$, the model passes through every point and $\chi^2_{\min} = 0$. There are no degrees of freedom left to test the fit.
- **Goodness of fit.** Under (G), $\chi^2(\hat{\boldsymbol A})$ follows a $\chi^2$ distribution with $N - M$ degrees of freedom, so it should be close to $N - M$ ([[Goodness of fit and chi-squared]]).

## 7. Geometric reading


Define the inner product $\langle\boldsymbol u, \boldsymbol v\rangle_C = \boldsymbol u^T C^{-1}\boldsymbol v$. The normal equations say $\langle\boldsymbol t_j,\ \boldsymbol d - T^T\hat{\boldsymbol A}\rangle_C = 0$ for every $j$: the best-fit residual is **orthogonal to every template**. So $T^T\hat{\boldsymbol A}$ is the orthogonal projection of $\boldsymbol d$ onto the span of the templates, in the geometry where noisy and correlated directions count less. Proposition 2 is Pythagoras in that geometry.

## 8. Exam traps


- Minimise $\chi^2$, maximise the likelihood. The sheet's "maximization of the chi-squared" is a slip.
- The estimate needs $C^{-1}$, not $C$. Correlated noise changes both the estimate and its error, unlike rescaling all errors by a constant.
- $F$ must be invertible, which is linear independence of the templates. Say this before inverting.
- Do not differentiate $\boldsymbol A^T F\boldsymbol A$ to $F\boldsymbol A$. It is $2F\boldsymbol A$ for symmetric $F$.
- The Gaussian posterior is exact here, not a Laplace approximation, because the model is linear in $\boldsymbol A$ and $C$ does not depend on $\boldsymbol A$. If $C$ depended on the amplitudes (for example Poisson noise), none of this would be exact.

## Related


- Previous [[Homework 07 - Bivariate Gaussian, marginal and conditional intervals, Cholesky, Metropolis-Hastings and Gibbs]], next [[Homework 09 - Straight line fit, MAP estimate and parameter covariance]]
- [[General linear least squares]], [[Linear least squares]]