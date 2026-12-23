---
title: "Homework 09 - Straight line fit, MAP estimate and parameter covariance"
type: homework
course: "Astro-Statistics and Cosmology"
lecturer: "Prof. Michele Liguori"
problem: 9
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

# Homework 09 - Straight line fit, MAP estimate and parameter covariance


> [!abstract] Problem 9 of homework_astrostatistics.pdf
> Consider a dataset $\vec d = (d_1, \dots, d_N)$, where the measurement $d_i$ is taken at time/position $x_i$. The average of $\vec d$ is assumed to be $\langle\vec d\rangle = \omega\vec x + b$ (i.e., you are going to fit the data with a straight line). Noise is Gaussian and uncorrelated. Find the MAP estimate of parameters $\omega, b$ and the parameter covariance matrix, assuming a uniform prior (note: you can take the result of the previous exercise as a starting point; of course the result yields the usual linear regression formulae).

> [!tldr] Answer, equal errors $\sigma$
>
> $$\hat\omega = \frac{\sum_i (x_i - \bar x)(d_i - \bar d)}{\sum_i (x_i - \bar x)^2}, \qquad \hat b = \bar d - \hat\omega\,\bar x,$$
>
> $$\operatorname{Cov}\begin{pmatrix}\omega\\ b\end{pmatrix} = \frac{\sigma^2}{\sum_i (x_i - \bar x)^2}\begin{pmatrix} 1 & -\bar x \\ -\bar x & \overline{x^2} \end{pmatrix},$$
>
> with $\bar x = \frac1N\sum x_i$, $\overline{x^2} = \frac1N\sum x_i^2$, $\bar d = \frac1N\sum d_i$. The posterior is exactly Gaussian with this mean and covariance. The slope and the intercept are anticorrelated whenever $\bar x > 0$, and uncorrelated if the $x_i$ are centred.

**No code needed**, the problem is a derivation.
**Lectures behind it** 2026-10-14 part 2 (maximum posterior becomes $\chi^2$ minimisation, then least squares), 2026-10-19 (part 1, marginalising unknown $\sigma$ and Bessel correction), 2026-11-18 (scale prior $1/\sigma$ for unknown $\sigma$), and 2026-11-23 (errors on both axes as the Bayesian hierarchical generalisation).
**Master notes** [[03_Multivariate_Gaussians_Marginalization_Conditioning_and_Linear_Models]], [[09_Bayesian_Hierarchical_Models_for_Type_Ia_Supernovae]].
**Zettels** [[Linear least squares]], [[Weighted least squares]], [[From maximum posterior to chi-square minimisation to least squares fitting]], [[Parameter correlation and the degradation of marginalized error bars]], [[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]], [[Straight line through the origin with errors on both axes, the toy Bayesian hierarchical model]].

---

## 1. The problem is problem 8 with two templates


Assumptions.
- **(G)** $d_i = \omega x_i + b + n_i$, with $n_i \sim \mathcal N(0, \sigma_i^2)$ independent, $\sigma_i$ known. I keep unequal $\sigma_i$ as long as it costs nothing and set $\sigma_i = \sigma$ at the end.
- **(U)** Uniform prior on $(\omega, b)$, over a range wide enough to contain the region where the likelihood is non-negligible.
- **(D)** At least two distinct $x_i$. Needed, a line through one abscissa has an undetermined slope.

By Bayes theorem and (U), $p(\omega, b \mid \boldsymbol d) \propto \mathcal L(\omega, b)$ on the prior range, so **MAP = maximum likelihood = minimum $\chi^2$**.

In the language of [[Homework 08 - Template fitting and the generalised least squares amplitudes\|problem 8]], $\boldsymbol A = (\omega, b)^T$, the templates are $\boldsymbol t_1 = \boldsymbol x$ and $\boldsymbol t_2 = \boldsymbol 1 = (1, \dots, 1)$, and $C = \operatorname{diag}(\sigma_1^2, \dots, \sigma_N^2)$. Then

$$\hat{\boldsymbol A} = F^{-1}TC^{-1}\boldsymbol d, \qquad \operatorname{Cov} = F^{-1}, \qquad F = TC^{-1}T^T,$$

and the posterior is exactly $\mathcal N(\hat{\boldsymbol A}, F^{-1})$ (problem 8, Proposition 2).

## 2. The weighted sums


Define, with weights $w_i = 1/\sigma_i^2$,

$$S = \sum_i w_i, \quad S_x = \sum_i w_i x_i, \quad S_{xx} = \sum_i w_i x_i^2, \quad S_d = \sum_i w_i d_i, \quad S_{xd} = \sum_i w_i x_i d_i .$$

Then

$$F = \begin{pmatrix} \boldsymbol x^T C^{-1}\boldsymbol x & \boldsymbol x^T C^{-1}\boldsymbol 1 \\ \boldsymbol 1^T C^{-1}\boldsymbol x & \boldsymbol 1^T C^{-1}\boldsymbol 1 \end{pmatrix} = \begin{pmatrix} S_{xx} & S_x \\ S_x & S \end{pmatrix}, \qquad TC^{-1}\boldsymbol d = \begin{pmatrix} S_{xd} \\ S_d \end{pmatrix} .$$

**$F$ is invertible.** $\Delta \equiv \det F = S\,S_{xx} - S_x^2$. Introduce the weighted mean $\bar x_w = S_x/S$. Then

$$\Delta = S\sum_i w_i(x_i - \bar x_w)^2,$$

since $\sum_i w_i(x_i - \bar x_w)^2 = S_{xx} - 2\bar x_w S_x + \bar x_w^2 S = S_{xx} - S_x^2/S$. This is a sum of non-negative terms, zero only if every $x_i = \bar x_w$. By (D), $\Delta > 0$. (This is also Lemma 1 of problem 8, since $\boldsymbol x$ and $\boldsymbol 1$ are linearly independent exactly when the $x_i$ are not all equal.)

## 3. The MAP estimate


With $F^{-1} = \frac{1}{\Delta}\begin{pmatrix} S & -S_x \\\\ -S_x & S_{xx}\end{pmatrix}$,

$$\boxed{\hat\omega = \frac{S\,S_{xd} - S_x S_d}{\Delta}, \qquad \hat b = \frac{S_{xx}S_d - S_x S_{xd}}{\Delta}} \tag{3.1}$$

*Direct check without matrices.* $\chi^2 = \sum_i w_i(d_i - \omega x_i - b)^2$. Setting both partial derivatives to zero,

$$\frac{\partial\chi^2}{\partial b} = -2\sum_i w_i(d_i - \omega x_i - b) = 0 \;\Rightarrow\; S_d = \omega S_x + b S, \qquad \frac{\partial\chi^2}{\partial\omega} = -2\sum_i w_i x_i(d_i - \omega x_i - b) = 0 \;\Rightarrow\; S_{xd} = \omega S_{xx} + b S_x,$$

a $2\times2$ linear system whose solution by Cramer's rule is (3.1).

## 4. The parameter covariance


$$\boxed{\operatorname{Cov}\begin{pmatrix}\omega\\ b\end{pmatrix} = F^{-1} = \frac{1}{\Delta}\begin{pmatrix} S & -S_x \\ -S_x & S_{xx}\end{pmatrix}}, \qquad \sigma_\omega^2 = \frac{S}{\Delta}, \quad \sigma_b^2 = \frac{S_{xx}}{\Delta}, \quad \operatorname{cov}(\omega, b) = -\frac{S_x}{\Delta} . \tag{4.1}$$

This is simultaneously the covariance of the Gaussian posterior and the sampling covariance of the estimator (problem 8, section 5).

## 5. Equal errors, the usual regression formulae


Set $\sigma_i = \sigma$, so $w_i = 1/\sigma^2$, and write $S_{xx}^{(c)} \equiv \sum_i(x_i - \bar x)^2$ for the centred sum of squares. Then $S = N/\sigma^2$, $S_x = N\bar x/\sigma^2$, $S_{xx} = N\overline{x^2}/\sigma^2$, and

$$\Delta = \frac{N\,S_{xx}^{(c)}}{\sigma^4} .$$

**Slope.** $S\,S_{xd} - S_xS_d = \frac{N}{\sigma^4}\big(\sum x_id_i - N\bar x\bar d\big) = \frac{N}{\sigma^4}\sum_i(x_i - \bar x)(d_i - \bar d)$, so

$$\hat\omega = \frac{\sum_i(x_i - \bar x)(d_i - \bar d)}{\sum_i(x_i - \bar x)^2} .$$

**Intercept.** The first normal equation of section 3 divided by $S$ reads $\bar d = \hat\omega\bar x + \hat b$, so

$$\hat b = \bar d - \hat\omega\bar x .$$

The best-fit line passes through the centroid $(\bar x, \bar d)$.

**Covariance.** From (4.1),

$$\sigma_\omega^2 = \frac{\sigma^2}{S_{xx}^{(c)}}, \qquad \sigma_b^2 = \frac{\sigma^2\,\overline{x^2}}{S_{xx}^{(c)}} = \frac{\sigma^2}{N}\left(1 + \frac{N\bar x^2}{S_{xx}^{(c)}}\right), \qquad \operatorname{cov}(\omega, b) = -\frac{\sigma^2\,\bar x}{S_{xx}^{(c)}} .$$

(The middle equality uses $N\overline{x^2} = S_{xx}^{(c)} + N\bar x^2$.) These are the textbook linear regression formulae, as the sheet anticipated.

## 6. Reading the result


- **Lever arm.** $\sigma_\omega = \sigma/\sqrt{\sum(x_i - \bar x)^2}$. Points far from the centre constrain the slope most. Spreading the abscissas is worth as much as reducing the noise.
- **Intercept error.** $\sigma_b^2 = \sigma^2/N$ (the error on a mean) plus a term from extrapolating the uncertain slope from $\bar x$ back to $x = 0$.
- **Correlation.** $\rho_{\omega b} = -\bar x/\sqrt{\overline{x^2}}$. If all data sit at positive $x$, a steeper line must cross zero lower, hence the anticorrelation. Shifting the origin to $\bar x$, that is fitting $d = \omega(x - \bar x) + b'$, makes $F$ diagonal and the two parameters independent, with $\hat b' = \bar d$ and $\sigma_{b'} = \sigma/\sqrt N$. This is the simplest example of reparametrising to remove a degeneracy.
- **Unknown $\sigma$.** If $\sigma$ is not known, $\hat\omega, \hat b$ are unchanged (they do not depend on a common $\sigma$), and $\sigma^2$ is estimated by $\chi^2_{\min}\sigma^2/(N-2)$, the residual variance with $N - 2$ degrees of freedom. Marginalising $\sigma$ properly turns the Gaussian posterior into a Student t, as for the mean with unknown noise ([[Gaussian mean with unknown noise, marginalising sigma and the Bessel corrected error]]).

## 7. Exam traps


- With a uniform prior, MAP = maximum likelihood. Say that the prior range must contain the likelihood peak, otherwise the MAP sits on the boundary.
- The posterior is exactly Gaussian, because the model is linear in $(\omega, b)$. No Laplace approximation is involved.
- Do not forget the off-diagonal term. Quoting $\sigma_\omega$ and $\sigma_b$ without $\operatorname{cov}(\omega, b)$ throws away the information that they move together.
- $\Delta > 0$ requires two distinct $x_i$. Mention it.

## Related


- Previous [[Homework 08 - Template fitting and the generalised least squares amplitudes]], next [[Homework 10 - LASSO and ridge regression as MAP estimates]]