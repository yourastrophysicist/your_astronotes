---
layout: "default"
title: "Transformation group invariance and Jeffreys prior"
---
# Transformation group invariance and Jeffreys prior

Assigning prior probability distributions $p(\theta)$ when prior knowledge is minimal represents a foundational question in Bayesian statistics. Sir Harold Jeffreys (1939) and Edwin T. Jaynes (1968) demonstrated that objective priors must be derived from the transformation symmetries of the physical model.

## Invariance Under Group Transformations

Let an experiment be described by a model invariant under a continuous Lie group of transformations:

$$\theta' = g(\theta)$$

If a change of variables leaves the underlying physical problem identical, the prior must assign identical probability measures to corresponding regions:

$$p(\theta) \, d\theta = p(\theta') \, d\theta'$$

### 1. Location Parameters (Translation Invariance)
If the model satisfies $p(y \mid \theta) = f(y - \theta)$, shifting the origin by a constant $c$ leaves the physics unchanged: $y' = y + c \implies \theta' = \theta + c$.

$$p(\theta) \, d\theta = p(\theta + c) \, d(\theta + c) = p(\theta + c) \, d\theta \implies p(\theta) = \text{constant}$$

The uninformative prior for a location parameter (such as systemic velocity or mean coordinate) is the uniform Lebesgue prior:

$$p(\mu) \propto 1$$

### 2. Scale Parameters (Scale Invariance)
If the model satisfies $p(y \mid \sigma) = \frac{1}{\sigma} f(y / \sigma)$, scaling the coordinate units by $\lambda > 0$ yields $y' = \lambda y \implies \sigma' = \lambda \sigma$.

$$p(\sigma) \, d\sigma = p(\lambda \sigma) \, d(\lambda \sigma) = \lambda p(\lambda \sigma) \, d\sigma \implies p(\sigma) \propto \frac{1}{\sigma}$$

Equivalently, this assigns a uniform prior on the logarithmic scale: $p(\ln \sigma) = \text{constant}$. This is the standard prior for scale parameters (such as noise variance, dispersion, or Hubble constant).

## Jeffreys' General Rule

Jeffreys proposed defining uninformative priors proportional to the square root of the determinant of the Fisher Information Matrix:

$$p_J(\theta) \propto \sqrt{\det F(\theta)}$$

### Proof of Coordinate Transformation Invariance
Consider a smooth reparametrization $\phi = g(\theta)$ with Jacobian matrix $J_{ij} = \frac{\partial \theta_i}{\partial \phi_j}$.

By the chain rule, the score function transforms as:

$$\frac{\partial \ln p(y \mid \phi)}{\partial \phi_i} = \sum_k \frac{\partial \ln p(y \mid \theta)}{\partial \theta_k} \frac{\partial \theta_k}{\partial \phi_i} = \sum_k J_{ki} S_k(\theta)$$

The Fisher matrix in the new coordinates $\tilde{F}(\phi)$ satisfies:

$$\tilde{F}(\phi) = J^T F(\theta) J$$

Taking the determinant:

$$\det \tilde{F}(\phi) = \det(J^T) \det F(\theta) \det(J) = (\det J)^2 \det F(\theta)$$

$$\sqrt{\det \tilde{F}(\phi)} = \lvert \det J\rvert \sqrt{\det F(\theta)}$$

Applying the transformation law of probability densities:

$$p_\Phi(\phi) = p_\Theta(\theta) \lvert \det J\rvert = \sqrt{\det F(\theta)} \lvert \det J\rvert = \sqrt{\det \tilde{F}(\phi)}$$

Jeffreys' prior is uniquely invariant under smooth, non-singular reparametrizations of the parameter space.

## Class version in one parameter (2026-11-18)

Liguori states the criterion as a rule. Set the prior on $\theta$ with some rule, change variable $\theta \to \phi$ and transform the density, and require the result to equal what the same rule gives when applied directly to $\phi$. "Invariant" refers to the probability content of corresponding intervals, not to the formula, since $1/\theta$ becomes $1$ in $\ln\theta$.

With $J(\theta) = \sqrt{F(\theta)}$ and $F(\theta) = \langle -d^2\ln\mathcal L/d\theta^2\rangle$ (slide 217),

$$F(\phi) = -\left\langle\frac{d^2\ln\mathcal L}{d\theta^2}\right\rangle\left(\frac{d\theta}{d\phi}\right)^2 - \left\langle\frac{d\ln\mathcal L}{d\theta}\right\rangle\frac{d^2\theta}{d\phi^2} = F(\theta)\left(\frac{d\theta}{d\phi}\right)^2.$$

The derivatives of $\theta(\phi)$ leave the average because they do not depend on the data, and the second term vanishes because the mean score is zero (normalisation of $\mathcal L$, as in the Cramér-Rao proof). So $J(\phi)\,d\phi = J(\theta)\,d\theta$.

**Cosmological example from class.** The optical depth to reionization can be sampled as $\tau$ or through the exponential factor it enters (most likely $e^{-\tau}$ or $e^{-2\tau}$, the recording is unclear). Uniform in one is uniform in the logarithm of the other, so the two "uninformative" choices are not equivalent.

Worked Gaussian cases in [[Jeffreys prior for the mean and the standard deviation of a Gaussian]], and the multiparameter caveat in [[Jeffreys prior in several parameters, marginalisation and the prior sensitivity check]].

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[10_Prior_Assignment_Transformation_Invariance_and_Maximum_Entropy]]
- [[Fisher information matrix and Cramer-Rao bound]]
- [[Principle of maximum entropy in prior assignment]]



## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 216 to 219

## Linked References

- [[Principle of maximum entropy in prior assignment]]
- [[Astro-Statistics_and_Cosmology_MOC]]
- 2026-11-18 lecture - the chapter taught in class, slides 214 to 219
- [[Gaussian mean with unknown noise, marginalising sigma and the Bessel corrected error]] - first appearance in class (2026-10-19), $\mu$ as location and $\sigma$ as scale parameter, "is my ruler wrong by millimetres or kilometres?"


