---
title: "Straight line through the origin with errors on both axes, the toy Bayesian hierarchical model"
type: zettel
created: 2026-11-25
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Straight line through the origin with errors on both axes, the toy Bayesian hierarchical model

> *When both coordinates are noisy, the model $y = mx$ holds only for the true values, so the true values become latent variables and are integrated out. With equal Gaussian errors the result measures the perpendicular distance of the point from the line.*

---

## Setup (Heavens, ICIC lectures, used by Liguori)

One data pair $(\hat x, \hat y)$, model $y = mx$, unknown slope $m$. Hat is observed, no hat is true. The product rule $p(a, b) = p(a \mid b)\,p(b)$ applied repeatedly gives

$$\mathcal P(m \mid \hat x, \hat y) \propto \int dx\,dy\ \underbrace{\mathrm{prob}(\hat x, \hat y \mid x, y)}_{\text{error term}}\ \underbrace{\mathrm{prob}(y \mid x, m)}_{\text{theory term}}\ \underbrace{\mathrm{prob}(x)\,\mathrm{prob}(m)}_{\text{priors}},$$

with the theory term the exact model, $\mathrm{prob}(y \mid x, m) = \delta^{(D)}(y - mx)$.

## Analytic marginalisation

Unit Gaussian errors on both axes, flat priors. The delta removes $y$:

$$\mathcal P(m \mid \hat x, \hat y) \propto \int dx\ \exp\left\{-\tfrac12\left[(1+m^2)x^2 - 2x(m\hat y + \hat x) + \hat x^2 + \hat y^2\right]\right\}.$$

Completing the square,

$$\mathcal P(m \mid \hat x, \hat y) \propto \sqrt{\frac{2\pi}{1+m^2}}\exp\left[\frac{(m\hat y + \hat x)^2}{2(1+m^2)} - \frac{\hat x^2 + \hat y^2}{2}\right] \propto \frac{1}{\sqrt{1+m^2}}\exp\left[-\frac{(\hat y - m\hat x)^2}{2(1+m^2)}\right],$$

since $(m\hat y + \hat x)^2 - (1+m^2)(\hat x^2 + \hat y^2) = -(\hat y - m\hat x)^2$.

$(\hat y - m\hat x)^2/(1+m^2)$ is the squared **perpendicular** distance of $(\hat x, \hat y)$ from the line. With errors only on $y$ one would get the vertical residual $(\hat y - m\hat x)^2$ instead.

## Gibbs route

From $\mathcal P(m, x \mid \hat x, \hat y) \propto \exp\left[-\tfrac12(\hat y - mx)^2 - \tfrac12(\hat x - x)^2\right]$,

$$m \mid x \sim \mathcal N\!\left(\frac{\hat y}{x}, \frac{1}{x^2}\right), \qquad x \mid m \sim \mathcal N\!\left(\frac{\hat x + m\hat y}{1+m^2}, \frac{1}{1+m^2}\right).$$

Alternate the two draws ([[Gibbs sampling and conditional state transitions]]) and keep only $m$ to marginalise $x$. Slide 163 labels the second conditional as a distribution of $m$; it is the distribution of $x$.

## Remarks

- **Improper with a flat prior on all of $\mathbb R$.** For $m \to \infty$ the exponent tends to $-\hat x^2/2$, so the posterior falls only like $1/\lvert m\rvert$ and its integral diverges logarithmically. Bound $m$, or take a prior flat in the angle $\arctan m$, which is the natural "uninformative" choice for a slope.
- The peak sits slightly below $\hat y/\hat x$, since the prefactor $(1+m^2)^{-1/2}$ decreases where the exponent is stationary.
- This three-block structure (error, theory, priors) is the template for the SN Ia model ([[Bayesian hierarchical modeling for Type Ia supernovae]]): there the theory delta is the distance modulus relation and there are $4N$ latent variables instead of two.

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture notes** 2026-11-23 (catch-up from slides), 2026-11-25
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 158 to 163
- [[Generalized least squares and correlated measurement errors]]
