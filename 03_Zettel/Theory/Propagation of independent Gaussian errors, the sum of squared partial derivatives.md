---
title: "Propagation of independent Gaussian errors, the sum of squared partial derivatives"
type: zettel
created: 2026-10-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - statistics
  - error-propagation
---

# Propagation of independent Gaussian errors, the sum of squared partial derivatives

> *For independent variables with Gaussian white noise, the variance of a derived quantity is the sum of each squared partial derivative times the squared error of that variable.*

---

## The rule
A derived quantity $f(x_1, \dots, x_n)$ is computed from measurements $x_i \pm \sigma_i$.

$$\sigma_f^2 = \sum_{i=1}^{n}\left(\frac{\partial f}{\partial x_i}\right)^2\sigma_i^2$$

Take the first partial derivative with respect to each variable, square it, multiply by the squared error of that variable, and sum.

## The assumptions (the exam question)
- The variables are **independent**. The value of $x_1$ does not influence $x_2$. Otherwise covariance terms $2\,\partial_i f\,\partial_j f\,\sigma_{ij}$ appear.
- The noise is **Gaussian white noise**. Repeated measurements of one variable follow a Gaussian, and one measurement does not influence the next.
- The rule is first order. It is exact for linear functions and an approximation when $f$ curves strongly over $\pm\sigma_i$.

## Three cases
| $f$ | $\sigma_f$ |
| :--- | :--- |
| $x_1 + x_2$ or $x_1 - x_2$ | $\sqrt{\sigma_1^2 + \sigma_2^2}$ |
| $\frac{1}{n}\sum_i x_i$ | $\frac{1}{n}\sqrt{\sum_i \sigma_i^2}$, and $\sigma/\sqrt{n}$ when all $\sigma_i = \sigma$ |
| $a/b$ or $ab$ | relative errors in quadrature, see [[Relative errors of a product or a ratio add in quadrature]] |

## A check on code
For a sum or a difference the error can only grow, since the derivative is squared and the minus sign disappears. A smaller error after subtracting two frames means a bug.

## Where the lab uses it
Master bias from 30 frames, bias subtraction, division by the flat, aperture sums, differential photometry. See [[Calibration flow of a raw CCD frame, dark and bias subtraction, normalised flat and the error of the master frames]].

---

## Wikipedia definitions

- **Propagation of uncertainty**. The effect of the uncertainties of variables on the uncertainty of a function of them. ([Wikipedia](https://en.wikipedia.org/wiki/Propagation_of_uncertainty))
- **White noise**. A random signal whose values at different times are uncorrelated. ([Wikipedia](https://en.wikipedia.org/wiki/White_noise))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-21 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture_13_10_2026.pdf, slide 17 and lecture01_bias_analysis.pdf, pp. 14 to 17
- [[Relative errors of a product or a ratio add in quadrature]]
- [[Master bias as the median of the bias stack, and its error RON over root N]]
- [[Sum of independent multivariate Gaussian vectors, convolution and addition of covariances]]
- [[Science Frame Calibration and Variance Propagation]]
- **Verify**: the covariance term and the first order remark are standard additions, not said in class.
