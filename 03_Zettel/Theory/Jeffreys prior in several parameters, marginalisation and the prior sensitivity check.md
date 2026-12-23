---
title: "Jeffreys prior in several parameters, marginalisation and the prior sensitivity check"
type: zettel
created: 2026-11-18
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Jeffreys prior in several parameters, marginalisation and the prior sensitivity check

> *The Jeffreys rule is clean in one parameter but does not commute with marginalisation, so in practice one picks sensible one-parameter priors and then shows the posterior does not depend on them.*

---

## Two ways to generalise

For a parameter vector $\vec\theta$ the natural extension is the square root of the determinant of the Fisher matrix,

$$J(\vec\theta) \propto \sqrt{\det F(\vec\theta)},$$

because a prior density is a volume element and $\det F$ transforms with the squared Jacobian, which keeps the rule reparametrisation invariant ([[Transformation group invariance and Jeffreys prior]]).

If only one parameter is of interest, a second route is to marginalise over the others first and then apply the one-parameter rule. Liguori stressed that the two routes do not agree in general (2026-11-18), partly because of the curse of dimensionality. The Jeffreys prior therefore "does not scale well" to many dimensions.

## Example, Gaussian with $\mu$ and $\sigma$ both free

Not done in class, added as the standard illustration. For one datum,

$$F = \begin{pmatrix} 1/\sigma^2 & 0 \\ 0 & 2/\sigma^2 \end{pmatrix}, \qquad \sqrt{\det F} \propto \frac{1}{\sigma^2},$$

while the one-parameter priors give $1 \times 1/\sigma$ ([[Jeffreys prior for the mean and the standard deviation of a Gaussian]]). The joint rule leads to a posterior for $\mu$ with one more effective degree of freedom than the $1/\sigma$ choice, and Jeffreys himself preferred $\pi(\mu, \sigma) \propto 1/\sigma$, treating location and scale separately.

## Beyond Jeffreys

Mentioned in class, detailed only in Liguori's notes.
- **Maximum entropy** (Jaynes). The least informative prior maximises the information entropy under the known constraints, a problem close to equilibrium statistical mechanics. It can also behave badly under marginalisation. See [[Principle of maximum entropy in prior assignment]].
- **Reference priors** (Bernardo, named as "market price" in the transcript, verify). The prior is chosen so that the expected information gained from prior to posterior is maximal. In one parameter it reduces to the Jeffreys prior ([[Uninformative priors and the principle of indifference]]).

## The practical recipe

1. Treat parameters one at a time. Use the one-dimensional Jeffreys prior as a proxy, flat for a location parameter and $1/\sigma$ (flat in the logarithm) for a scale parameter.
2. Rerun with other reasonable choices, different boundaries, a different parametrisation, proper against improper.
3. If the posterior barely moves, the likelihood dominates and the prior question is settled, which is the usual situation in physics experiments ([[Prior wash-out and data domination]]).
4. If it moves, the data are not informative enough and the prior must be justified explicitly. Liguori announced an example from one of his own papers where a uniform prior instead of the Jeffreys one gave a wrong result (the recording ends before the details).

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note** 2026-11-18 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slide 216 (the multiparameter caveat is spoken only, not on the slides)
- [[Fisher information matrix and Cramer-Rao bound]]
- [[Marginalization and nuisance parameters]]
