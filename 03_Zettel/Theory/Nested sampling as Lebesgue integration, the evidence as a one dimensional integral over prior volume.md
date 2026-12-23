---
title: "Nested sampling as Lebesgue integration, the evidence as a one dimensional integral over prior volume"
type: zettel
created: 2026-12-02
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Nested sampling as Lebesgue integration, the evidence as a one dimensional integral over prior volume

> *Slice the likelihood by its values, not the parameter space by a grid. Each level encloses a prior volume $X$, and the evidence becomes the area under $\mathcal L(X)$ on $[0, 1]$, whatever the dimension of $\theta$.*

---

## Prior volume of a contour

The prior is positive and normalised, so $\pi(\theta)\,d\theta$ is a measure on parameter space. For a level $\mathcal L^\ast$ define

$$X(\mathcal L^*) = \int d\theta\,\pi(\theta)\,\mathbb 1\big(\mathcal L(\theta) > \mathcal L^*\big),$$

the prior mass inside the iso-likelihood contour $\mathcal L = \mathcal L^\ast$. The indicator selects the region above the level.

- $X(0) = 1$, every point has $\mathcal L > 0$, so the whole prior.
- $X(\mathcal L_{\max}) = 0$, a single point has measure zero.
- $X$ decreases monotonically as $\mathcal L^\ast$ grows. This needs no plateau, no region of nonzero prior mass where $\mathcal L$ is constant (Liguori removed that case by assumption, 2026-12-02).

## Riemann against Lebesgue

Riemann slices the domain and sums height times width. Lebesgue slices the **codomain**, takes the set where the function exceeds each level, measures it, and sums level times measure. Liguori's picture is the likelihood surface over the parameter plane cut by horizontal planes, the cuts projected down as contours, their insides measured with the prior.

## The identity

Write $\mathcal L(\theta) = \int_0^\infty d\lambda\,\mathbb 1(\mathcal L(\theta) > \lambda)$ and swap the order of integration,

$$\mathcal Z = \int d\theta\,\mathcal L(\theta)\,\pi(\theta) = \int_0^\infty X(\lambda)\,d\lambda = \int_0^1 \mathcal L(X)\,dX,$$

the last step because the area under $X(\lambda)$ is the area under its inverse. The $D$ dimensional integral is now an integral in one variable, exactly.

Discretised with levels $\mathcal L_1^\ast < \dots < \mathcal L_n^\ast$ and volumes $1 = X_0 > X_1 > \dots > X_n$,

$$\mathcal Z \approx \sum_{i=1}^n \mathcal L_i^*\,(X_{i-1} - X_i),$$

a lower sum, since inside each shell $\mathcal L \ge \mathcal L_i^\ast$. A trapezoid rule uses $\frac12(\mathcal L_{i-1}^\ast + \mathcal L_i^\ast)$ instead.

## Where the difficulty went

Each $X_i$ is still an integral over an irregular region of a high dimensional space, and even finding the contour is hard. "Very nice to write." Nested sampling never computes $X_i$. It draws points from the prior so that the $X_i$ can be assigned statistically, see [[Prior volume shrinkage in nested sampling and the maximum of N uniform variables]] and [[Live and dead points in nested sampling, the constrained prior draw and its falling acceptance]].

## Class derivation (2026-12-09)

Liguori derived the identity by change of variables instead of the layer cake argument. With $p(l)\,dl = \pi(\theta)\,d\theta$ for $l = \mathcal L(\theta)$,

$$\mathcal Z = \int d\theta\,\mathcal L\,\pi = \int_0^\infty l\,p(l)\,dl = -\int_{X=1}^{X=0} \mathcal L\,dX = \int_0^1 \mathcal L(X)\,dX ,$$

using $p(X)\,dX = -p(l)\,dl$, with $X = 0 \to X = 1$ and $X = \infty \to X = 0$. "That's why the minus was important." He also read $\mathcal Z$ as the expectation of the likelihood under the prior, $\langle\mathcal L\rangle_\pi$. See 9 Dec note, section 3.

## Context I added (not said in class)

The identity $\int f\,d\mu = \int_0^\infty \mu(f > \lambda)\,d\lambda$ for $f \ge 0$ is the layer cake representation. Skilling (2004, 2006) writes the same $X$ as the prior mass.

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture notes** 2026-12-02 Astro-Statistics and Cosmology, Prof. Liguori (Part 2, sections 13 to 16)
- **Source pages** handwritten notes pp. 175 to 178 (not re-checked page by page)
- [[Nested sampling algorithm and Bayesian evidence computation]]
- [[Why a parameter estimation MCMC chain cannot give the evidence, importance sampling toward the peak]]
- [[Bayesian evidence and model selection]]
- [[Multidimensional Monte Carlo integration]]
