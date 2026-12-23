---
layout: "default"
title: "Uncorrelated versus independent random variables and the x squared counterexample"
---
# Uncorrelated versus independent random variables and the x squared counterexample

Two random variables are uncorrelated when their covariance is zero and independent when their joint density factorises. Independence implies zero covariance. The opposite holds only with an extra assumption, the most important being that the two variables are jointly Gaussian.

## Definitions

$$\text{uncorrelated} \iff \mathrm{cov}(x, y) = \langle (x - \langle x \rangle)(y - \langle y \rangle) \rangle = \langle xy \rangle - \langle x \rangle\langle y \rangle = 0,$$

$$\text{independent} \iff p(x, y) = p(x)\, p(y).$$

## Independent implies uncorrelated

If the density factorises, $\langle xy \rangle = \int x\, p(x)\, dx \int y\, p(y)\, dy = \langle x \rangle \langle y \rangle$, so the covariance vanishes. Uncorrelation is a necessary condition for independence. It is not sufficient.

## Counterexample

Take $x \sim \mathcal{N}(0, \sigma_x^2)$ and $y = x^2$. Then

$$\mathrm{cov}(x, y) = \langle x \cdot x^2 \rangle - \langle x \rangle \langle x^2 \rangle = \langle x^3 \rangle - 0 = 0,$$

because every odd moment of a zero mean Gaussian vanishes by symmetry. The variables are uncorrelated. They are as dependent as two variables can be, since $y$ is a deterministic function of $x$. Prof. Liguori's words, knowing $x$ gives the exact value of $y$, not even a statistical prediction.

Here $y$ is not Gaussian. $y/\sigma_x^2$ follows a chi-square distribution with one degree of freedom. The pair $(x, y)$ is therefore not jointly Gaussian.

## Why the covariance misses it

The covariance measures only the linear part of a dependence. The best straight line through the parabola $y = x^2$, weighted by a symmetric distribution of $x$, is horizontal. Any dependence that is even in $x - \langle x \rangle$ is invisible to it.

## When uncorrelated does imply independent

If $x$ and $y$ are **jointly Gaussian** and $\mathrm{cov}(x, y) = 0$, the covariance matrix is diagonal, its inverse is diagonal, the exponent is a sum and the density is a product,

$$\mathcal{N}(x, y \mid \boldsymbol\mu, C) = \mathcal{N}(x \mid \mu_x, \sigma_x^2)\, \mathcal{N}(y \mid \mu_y, \sigma_y^2).$$

The whole dependence structure of a multivariate Gaussian is contained in its covariance matrix, so removing the covariance removes the dependence.

## Jointly Gaussian is more than individually Gaussian

- Two variables that are each Gaussian are not necessarily jointly Gaussian. Gaussian marginals are necessary and not sufficient.
- A set of variables is jointly Gaussian when every linear combination of them is a one dimensional Gaussian, or equivalently when they follow the multivariate normal density ([[Multivariate Gaussian density, mean vector and covariance matrix]]).
- Standard example, not from the lecture. Take $x \sim \mathcal{N}(0, 1)$ and $y = s\,x$ with $s = \pm 1$ a random sign independent of $x$. Both are standard Gaussians and they are uncorrelated, but $x + y$ is exactly zero half of the time, so the pair is not jointly Gaussian, and $\lvert y\rvert = \lvert x\rvert$ shows they are dependent.

## Chain of implications

| Statement | Implies |
|---|---|
| independent | uncorrelated (always) |
| uncorrelated | independent (only if jointly Gaussian) |
| jointly Gaussian | each marginal Gaussian |
| each marginal Gaussian | nothing about the joint |

## Where it matters

- A diagonal covariance matrix of the data justifies a factorised likelihood only under the Gaussian assumption ([[Factorised likelihood for independent measurements]]).
- The rotation to the eigenbasis of the covariance gives uncorrelated combinations. For a Gaussian they are also independent, which is why the normalisation integral factorises ([[Normalisation of the multivariate Gaussian by rotation to the eigenbasis of the precision matrix]]).
- For a non-Gaussian field, zero two point correlation between modes does not make them independent. The information is in the higher order correlations, the subject of primordial non-Gaussianity searches.
- In the proof that covariances add for a sum of independent vectors, only the weaker property (uncorrelated) is used ([[Sum of independent multivariate Gaussian vectors, convolution and addition of covariances]]).

## Wikipedia definitions

- **Uncorrelatedness**. Two random variables are uncorrelated if their covariance is zero. Independent variables with finite second moments are uncorrelated, and the converse does not hold in general. ([Wikipedia](https://en.wikipedia.org/wiki/Uncorrelatedness_(probability_theory)))
- **Independence**. Two random variables are independent if the realisation of one does not affect the probability distribution of the other, so that their joint distribution is the product of the marginals. ([Wikipedia](https://en.wikipedia.org/wiki/Independence_(probability_theory)))
- **Chi-squared distribution**. The distribution of a sum of the squares of $k$ independent standard normal variables. ([Wikipedia](https://en.wikipedia.org/wiki/Chi-squared_distribution))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Parameter correlation and the degradation of marginalized error bars]]
- [[Multivariate Gaussian conditioning and marginalization]]
- [[Goodness of fit and chi-squared]]
- Source lecture note 2026-10-12 - Astro-Statistics and Cosmology
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 37 to 38 and notes_liguori_astrostatistics.pdf, Chapter 3
