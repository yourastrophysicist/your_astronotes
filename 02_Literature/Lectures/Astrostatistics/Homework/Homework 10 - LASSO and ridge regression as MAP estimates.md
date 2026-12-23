---
title: "Homework 10 - LASSO and ridge regression as MAP estimates"
type: homework
course: "Astro-Statistics and Cosmology"
lecturer: "Prof. Michele Liguori"
problem: 10
status: solved
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - homework
  - astro-statistics
  - linear-model
  - priors
  - regularisation
  - master-year-2
---

# Homework 10 - LASSO and ridge regression as MAP estimates


> [!abstract] Problem 10 of homework_astrostatistics.pdf
> Consider a dataset $(d_1, \dots, d_n)$, where the measurement $d_i$ is taken at time/position $\vec x_i$. The average of $d_i$ is assumed to be $\langle d_i\rangle = \beta_0 + \sum_{j=1}^p \beta_j x_{ij}$. Noise is Gaussian and uncorrelated, therefore $d_i = \beta_0 + \sum_{j=1}^p \beta_j x_{ij} + \epsilon_i$, where $\epsilon_i \sim \mathcal N(0, \sigma^2)$. Assuming uniform priors on the parameters $\beta_i$ ($i = 0, \dots, p$), it is well known and easy to see that the MAP estimate of $\vec\beta = (\beta_0, \dots, \beta_p)$ is found via least square fitting, i.e., by minimizing the function $\text{RSS} \equiv \sum_{i=1}^n (d_i - \beta_0 - \sum_{j=1}^p \beta_j x_{ij})^2$. We want to see how this result is modified by different, specific choices of prior.
> (a) Assume the following prior for $\vec\beta$: all $\beta_i$ are i.i.d., according to a double exponential (Laplace) distribution, $p(\beta_i) = \frac{1}{2b}\exp\left(-\frac{\lvert\beta_i\rvert}{b}\right)$, where $b$ is some fixed scale parameter. Show in this case that MAP estimation leads to the following solution ("LASSO regression"):
>
> $$\hat{\vec\beta} = \underset{\vec\beta}{\operatorname{argmin}}\left(\text{RSS} + \frac{2\sigma^2}{b}\sum_{j=1}^p|\beta_j|\right). \tag{6}$$
>
> (b) Assume the following prior for $\vec\beta$: all $\beta_i$ are i.i.d., according to a Gaussian distribution with mean 0 and variance $c$. Show in this case that MAP estimation leads instead to the following solution ("ridge regression"):
>
> $$\hat{\vec\beta} = \underset{\vec\beta}{\operatorname{argmin}}\left(\text{RSS} + \frac{\sigma^2}{c}\sum_{j=1}^p\beta_j^2\right). \tag{7}$$

> [!tldr] Answer
> MAP minimises $-\ln(\text{likelihood}) - \ln(\text{prior})$. The likelihood term is $\text{RSS}/2\sigma^2$. A Laplace prior adds $\sum\lvert\beta_j\rvert/b$, a Gaussian prior adds $\sum\beta_j^2/2c$. Multiplying by $2\sigma^2 > 0$ does not move the minimum and gives (6) and (7). The penalty is the log prior, and its strength is the ratio of noise variance to prior scale.

> [!warning] the intercept
> The sheet puts the prior on all $\beta_i$, $i = 0, \dots, p$, but the penalties in (6) and (7) start at $j = 1$. The formulae as written correspond to a **flat prior on $\beta_0$** and the Laplace or Gaussian prior on $\beta_1, \dots, \beta_p$, which is also the standard practice, since shrinking the overall level toward zero has no physical motivation. If $\beta_0$ had the same prior, the sum would simply start at $j = 0$. Everything below holds either way.

**No code needed**, the problem is a derivation.
**Lectures behind it** 2026-10-14 part 2 (maximum posterior becomes $\chi^2$ minimisation, then least squares), 2026-11-16 (section 3 & part 1 transcript 53:08 to 55:02, biased estimators, James-Stein shrinkage, and Ridge/LASSO regularisation explicitly linked to this homework), and 2026-11-18 (non-invariance of priors and MAP estimates under reparametrisation).
**Master notes** [[03_Multivariate_Gaussians_Marginalization_Conditioning_and_Linear_Models]], [[06_Fisher_Information_Matrix_Cramer_Rao_Bound_and_Survey_Forecasting]], [[10_Prior_Assignment_Transformation_Invariance_and_Maximum_Entropy]].
**Zettels** [[From maximum posterior to chi-square minimisation to least squares fitting]], [[Supervised regression basis models and regularization]], [[Maximum likelihood with Gaussian noise gives least squares and the Moore-Penrose pseudo-inverse]], [[Linear least squares]], [[Biased estimators, James-Stein shrinkage and the bias-variance trade-off]].

---

## 1. Setting and the general principle


Collect the inputs in the design matrix $X \in \mathbb R^{n \times (p+1)}$ with rows $(1, x_{i1}, \dots, x_{ip})$, so the model is $\boldsymbol d = X\boldsymbol\beta + \boldsymbol\epsilon$ and $\text{RSS}(\boldsymbol\beta) = \lVert\boldsymbol d - X\boldsymbol\beta\rVert^2$. Assume $\sigma^2$ known.

**Likelihood.** By independence of the $\epsilon_i$,

$$\mathcal L(\boldsymbol\beta) = \prod_{i=1}^n \frac{1}{\sqrt{2\pi\sigma^2}}\exp\left[-\frac{(d_i - (X\boldsymbol\beta)_i)^2}{2\sigma^2}\right] = (2\pi\sigma^2)^{-n/2}\exp\left[-\frac{\text{RSS}(\boldsymbol\beta)}{2\sigma^2}\right] .$$

> [!note] Lemma (MAP as penalised least squares)
> Let $\pi(\boldsymbol\beta) > 0$ be the prior. Then
>
> $$\hat{\boldsymbol\beta}_{\rm MAP} = \underset{\boldsymbol\beta}{\operatorname{argmax}}\ \mathcal L(\boldsymbol\beta)\pi(\boldsymbol\beta) = \underset{\boldsymbol\beta}{\operatorname{argmin}}\left[\text{RSS}(\boldsymbol\beta) - 2\sigma^2\ln\pi(\boldsymbol\beta)\right] .$$

*Proof.* The evidence $p(\boldsymbol d)$ does not depend on $\boldsymbol\beta$, so the posterior and $\mathcal L\pi$ have the same maximisers. Since $\ln$ is strictly increasing, maximising $\mathcal L\pi$ is the same as maximising $\ln\mathcal L + \ln\pi = -\text{RSS}/2\sigma^2 - \tfrac n2\ln(2\pi\sigma^2) + \ln\pi$. Dropping the constant and multiplying by $-2\sigma^2 < 0$ turns the maximisation into a minimisation with the same solution set. $\square$

So **the penalty is $-2\sigma^2$ times the log prior**. A flat prior gives zero penalty and the ordinary least squares answer, which is the "well known" statement of the sheet.

## 2. (a) Laplace prior gives LASSO


With i.i.d. Laplace priors on $\beta_1, \dots, \beta_p$ (and flat on $\beta_0$),

$$\ln\pi(\boldsymbol\beta) = \sum_{j=1}^p\left[-\ln(2b) - \frac{|\beta_j|}{b}\right] = -\frac1b\sum_{j=1}^p|\beta_j| + \text{const}.$$

By the Lemma,

$$\hat{\boldsymbol\beta} = \underset{\boldsymbol\beta}{\operatorname{argmin}}\left[\text{RSS} + 2\sigma^2\cdot\frac1b\sum_{j=1}^p|\beta_j|\right] = \underset{\boldsymbol\beta}{\operatorname{argmin}}\left(\text{RSS} + \frac{2\sigma^2}{b}\sum_{j=1}^p|\beta_j|\right),$$

which is (6), with penalty strength $\lambda_{\rm L} = 2\sigma^2/b$. $\square$

## 3. (b) Gaussian prior gives ridge


With i.i.d. $\mathcal N(0, c)$ priors on $\beta_1, \dots, \beta_p$,

$$\ln\pi(\boldsymbol\beta) = \sum_{j=1}^p\left[-\tfrac12\ln(2\pi c) - \frac{\beta_j^2}{2c}\right] = -\frac{1}{2c}\sum_{j=1}^p\beta_j^2 + \text{const}.$$

By the Lemma,

$$\hat{\boldsymbol\beta} = \underset{\boldsymbol\beta}{\operatorname{argmin}}\left[\text{RSS} + 2\sigma^2\cdot\frac{1}{2c}\sum_{j=1}^p\beta_j^2\right] = \underset{\boldsymbol\beta}{\operatorname{argmin}}\left(\text{RSS} + \frac{\sigma^2}{c}\sum_{j=1}^p\beta_j^2\right),$$

which is (7), with penalty strength $\lambda_{\rm R} = \sigma^2/c$. $\square$

## 4. Do these minimisers exist, and are they unique?


The problem says "argmin", so it is worth one paragraph.

- **Ridge.** Let $D = \operatorname{diag}(0, 1, \dots, 1)$. The objective is $\lVert\boldsymbol d - X\boldsymbol\beta\rVert^2 + \lambda_{\rm R}\boldsymbol\beta^T D\boldsymbol\beta$, a quadratic with Hessian $2(X^TX + \lambda_{\rm R}D)$. This is positive definite as soon as the column of ones is not zero, which is always true, because $\boldsymbol v^T(X^TX + \lambda_{\rm R}D)\boldsymbol v = 0$ forces $v_1 = \dots = v_p = 0$ and then $X\boldsymbol v = v_0\boldsymbol 1 = \boldsymbol 0$ forces $v_0 = 0$. Hence the minimiser exists, is unique, and solves a linear system,

  $$\hat{\boldsymbol\beta}_{\rm ridge} = (X^TX + \lambda_{\rm R}D)^{-1}X^T\boldsymbol d .$$

  Unlike ordinary least squares, this works **even when $X^TX$ is singular** (more parameters than data, or collinear inputs). The prior removes the degeneracy. The posterior is exactly Gaussian here (Gaussian likelihood, Gaussian prior, linear model), so the ridge estimate is also the posterior mean.
- **LASSO.** The objective is continuous and convex (sum of a convex quadratic and a norm). It tends to $+\infty$ as $\lvert\boldsymbol\beta\rvert \to \infty$ when $X$ has full column rank, so a minimiser exists. If $X$ has full column rank the RSS is strictly convex and the minimiser is unique. In general there is no closed form, because $\lvert\beta_j\rvert$ is not differentiable at 0, which is exactly what produces sparsity (next section).

## 5. What the two priors do, in the simplest case


Take orthonormal centred inputs, $X^TX = \mathbb 1$ on the penalised block and no intercept to fit, and let $z_j = (X^T\boldsymbol d)_j$ be the ordinary least squares estimate. Then $\text{RSS} = \lVert\boldsymbol d\rVert^2 - 2\boldsymbol\beta^T\boldsymbol z + \boldsymbol\beta^T\boldsymbol\beta$ decouples coordinate by coordinate, and each $\beta_j$ minimises one function of one variable.

- **Ridge.** $\beta_j^2 - 2\beta_jz_j + \lambda_{\rm R}\beta_j^2$ is minimised at

  $$\hat\beta_j = \frac{z_j}{1 + \lambda_{\rm R}} .$$

  Every coefficient is shrunk by the same factor, none becomes exactly zero.
- **LASSO.** $g(\beta) = \beta^2 - 2\beta z + \lambda_{\rm L}\lvert\beta\rvert$. For $\beta > 0$, $g' = 2\beta - 2z + \lambda_{\rm L}$ vanishes at $\beta = z - \lambda_{\rm L}/2$, admissible only if $z > \lambda_{\rm L}/2$. Symmetrically for $\beta < 0$. Otherwise the minimum is at the kink $\beta = 0$. So

  $$\hat\beta_j = \operatorname{sign}(z_j)\,\max\left(|z_j| - \frac{\lambda_{\rm L}}{2},\ 0\right) = \operatorname{sign}(z_j)\,\max\left(|z_j| - \frac{\sigma^2}{b},\ 0\right),$$

  **soft thresholding**. Coefficients smaller than $\sigma^2/b$ are set **exactly** to zero, the others are moved toward zero by that amount.

**Why the Laplace prior selects variables.** The Laplace density has a cusp at zero, so its log has a corner there. A corner can hold the minimum fixed at $0$ for a whole range of data, a smooth Gaussian log prior cannot. Geometrically, the constraint region $\sum\lvert\beta_j\rvert \le t$ is a diamond with corners on the axes, and the RSS ellipses typically touch it at a corner.

## 6. Bayesian remarks worth making at the oral


- **The penalty strength is physics.** $\lambda_{\rm R} = \sigma^2/c$ compares noise variance to prior variance. Wide priors ($c \to \infty$, $b \to \infty$) recover ordinary least squares. Very noisy data ($\sigma^2$ large) make the prior dominate, so the estimate shrinks toward zero.
- **MAP is not the whole posterior.** For ridge the posterior is Gaussian and its mode, mean and median coincide. For LASSO they do not. The posterior mean under a Laplace prior is never exactly zero, so the sparsity of LASSO is a property of the mode, not of the Bayesian posterior.
- **MAP depends on the parametrisation.** A prior density changes under a change of variables by a Jacobian, so the maximiser of the posterior density is not invariant. Posterior means and credible intervals are better summaries when they are affordable.

## 7. Exam traps


- The factor $2\sigma^2$ comes from multiplying $\text{RSS}/2\sigma^2 + \text{penalty}$ through by $2\sigma^2$. Getting it wrong gives $\sigma^2/b$ in (6) or $\sigma^2/2c$ in (7).
- Normalisation constants of the prior, $\ln 2b$ and $\ln\sqrt{2\pi c}$, do not depend on $\boldsymbol\beta$ and drop out.
- $\sigma^2$ is assumed known. If it were a free parameter it would have to be estimated or marginalised, and the problem would no longer reduce to (6) and (7) with fixed coefficients.
- Notice the $j = 1$ versus $i = 0$ mismatch in the sheet and say which prior it implies for $\beta_0$.

## Related


- Previous [[Homework 09 - Straight line fit, MAP estimate and parameter covariance]], next [[Homework 11 - Analytic marginalisation over a linear amplitude]]
- [[10_Prior_Assignment_Transformation_Invariance_and_Maximum_Entropy\|Prior assignment lecture notes]]