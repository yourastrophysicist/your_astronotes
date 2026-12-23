---
title: "Maximum likelihood with Gaussian noise gives least squares and the Moore-Penrose pseudo-inverse"
type: zettel
created: 2026-10-13
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - machine-learning
  - maximum-likelihood
  - least-squares
---

# Maximum likelihood with Gaussian noise gives least squares and the Moore-Penrose pseudo-inverse

> *If the data are a linear model plus Gaussian noise, maximising the likelihood is the same as minimising the sum of squared residuals, and the best weights are the pseudo-inverse of the design matrix applied to the targets.*

## Assumption

Each target is the model plus zero mean Gaussian noise of precision $\beta = 1/\sigma^2$.

$$t = y(\mathbf{x}, \mathbf{w}) + \epsilon, \qquad p(t \mid \mathbf{x}, \mathbf{w}, \beta) = \mathcal{N}\!\left(t \mid y(\mathbf{x}, \mathbf{w}),\ \beta^{-1}\right)$$

The expected target is the model, $\mathbb{E}[t \mid \mathbf{x}] = y(\mathbf{x}, \mathbf{w})$.

## Likelihood

For $N$ independent points with $y = \mathbf{w}^T\boldsymbol{\phi}(\mathbf{x})$,

$$p(\mathbf{t} \mid X, \mathbf{w}, \beta) = \prod_{n=1}^{N} \mathcal{N}\!\left(t_n \mid \mathbf{w}^T \boldsymbol{\phi}(\mathbf{x}_n),\ \beta^{-1}\right)$$

The logarithm is monotonic, so it has the same maximum, and it turns the product into a sum.

$$\ln p(\mathbf{t} \mid \mathbf{w}, \beta) = \frac{N}{2}\ln\beta - \frac{N}{2}\ln(2\pi) - \beta\, E_D(\mathbf{w}), \qquad E_D(\mathbf{w}) = \frac{1}{2}\sum_{n=1}^{N}\left\{t_n - \mathbf{w}^T \boldsymbol{\phi}(\mathbf{x}_n)\right\}^2$$

Only the last term depends on $\mathbf{w}$, and it enters with a minus sign. **Maximum likelihood is least squares.**

## Solution for the weights

$$\nabla_{\mathbf{w}} \ln p = \beta\sum_{n=1}^{N}\left\{t_n - \mathbf{w}^T \boldsymbol{\phi}(\mathbf{x}_n)\right\}\boldsymbol{\phi}(\mathbf{x}_n)^T = 0$$

Define the **design matrix** $\boldsymbol{\Phi}$, of size $N \times M$, with $\Phi_{nj} = \phi_j(\mathbf{x}_n)$. Then $\sum_n \boldsymbol{\phi}_n t_n = \boldsymbol{\Phi}^T\mathbf{t}$ and $\sum_n \boldsymbol{\phi}_n\boldsymbol{\phi}_n^T = \boldsymbol{\Phi}^T\boldsymbol{\Phi}$, which gives the normal equations $\boldsymbol{\Phi}^T\boldsymbol{\Phi}\,\mathbf{w} = \boldsymbol{\Phi}^T\mathbf{t}$ and

$$\mathbf{w}_{\rm ML} = \left(\boldsymbol{\Phi}^T \boldsymbol{\Phi}\right)^{-1} \boldsymbol{\Phi}^T\, \mathbf{t} = \boldsymbol{\Phi}^\dagger\, \mathbf{t}$$

$\boldsymbol{\Phi}^\dagger = (\boldsymbol{\Phi}^T\boldsymbol{\Phi})^{-1}\boldsymbol{\Phi}^T$ is the **Moore-Penrose pseudo-inverse**, the generalisation of the inverse to a matrix that is not square. If $\boldsymbol{\Phi}$ is square and invertible it reduces to $\boldsymbol{\Phi}^{-1}$.

## Bias and noise

Maximising with respect to $w_0$ alone,

$$w_0 = \bar{t} - \sum_{j=1}^{M-1} w_j\, \bar{\phi}_j, \qquad \bar{t} = \frac{1}{N}\sum_n t_n, \qquad \bar{\phi}_j = \frac{1}{N}\sum_n \phi_j(\mathbf{x}_n)$$

The bias compensates the difference between the mean of the targets and the weighted mean of the basis functions. For a straight line it is the intercept.

Maximising with respect to $\beta$,

$$\frac{1}{\beta_{\rm ML}} = \frac{1}{N}\sum_{n=1}^{N}\left\{t_n - \mathbf{w}_{\rm ML}^T \boldsymbol{\phi}(\mathbf{x}_n)\right\}^2$$

The estimated noise variance is the mean squared residual around the fitted model.

## Worked case

One basis function $\phi(x) = x$ and no bias, the line through the origin of the board example.

$$w_{\rm ML} = \frac{\sum_n x_n t_n}{\sum_n x_n^2}$$

## What to keep

- The squared error is a consequence of the Gaussian noise assumption and not a free choice. Another noise model gives another loss function.
- With errors $\sigma_n$ that differ from point to point the same steps give the chi square, $\chi^2 = \sum_n (t_n - y_n)^2/\sigma_n^2$ (my addition, [[Inverse variance weighted mean for measurements with different errors]]).
- It is the flat prior limit of the Bayesian result ([[Flat priors and the equivalence with maximum likelihood]]). The covariance of the weights is $\beta^{-1}(\boldsymbol{\Phi}^T\boldsymbol{\Phi})^{-1}$ ([[Hessian of the log posterior and the parameter covariance matrix]]).
- The closed form exists because the model is linear in $\mathbf{w}$. Otherwise the minimum is found by iteration ([[Gradient descent, stochastic gradient descent and the learning rate as a hyperparameter]]).
- $\beta_{\rm ML}$ divides by $N$ and is biased low. The unbiased estimate divides by $N - M$ (my addition).

---

## Wikipedia definitions

- **Maximum likelihood estimation**. Estimating the parameters of a model by maximising the probability of the observed data. ([Wikipedia](https://en.wikipedia.org/wiki/Maximum_likelihood_estimation))
- **Least squares**. Fitting a model by minimising the sum of the squares of the residuals. ([Wikipedia](https://en.wikipedia.org/wiki/Least_squares))
- **Moore-Penrose inverse**. The most widely known generalisation of the inverse matrix, defined for any matrix. ([Wikipedia](https://en.wikipedia.org/wiki/Moore%E2%80%93Penrose_inverse))
- **Design matrix**. The matrix of the values of the explanatory variables, with one row per observation. ([Wikipedia](https://en.wikipedia.org/wiki/Design_matrix))
- **Precision**. The reciprocal of the variance. ([Wikipedia](https://en.wikipedia.org/wiki/Precision_(statistics)))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-13 Computational Astrophysics, Lecture 04
- **Prof source**: POD_CA26_Lecture2_Machine_Learning.pdf, slides 25 to 30
- [[Linear basis function models, linear in the weights and not in the input]]
- [[Supervised regression basis models and regularization]]
- [[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]]
- [[Factorised likelihood for independent measurements]]
- [[Singular value decomposition SVD]]
- **Verify**. In class the design matrix was called "n by n". It is $N \times M$. The equations follow Bishop, *Pattern Recognition and Machine Learning*, section 3.1, to be compared with the slides.
