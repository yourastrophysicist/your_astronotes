---
title: "Jeffreys prior for the mean and the standard deviation of a Gaussian"
type: zettel
created: 2026-11-18
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Jeffreys prior for the mean and the standard deviation of a Gaussian

> *Applied to a single Gaussian datum, the rule $J(\theta) = \sqrt{F(\theta)}$ returns exactly the two priors that symmetry suggests, flat for the mean and $1/\sigma$ for the standard deviation.*

---

## Setup

One datum $x$ with

$$\mathcal L(x \mid \mu, \sigma) = \frac{1}{\sqrt{2\pi}\,\sigma}\exp\left[-\frac{(x - \mu)^2}{2\sigma^2}\right], \qquad \ln\mathcal L = -\tfrac{1}{2}\ln 2\pi - \ln\sigma - \frac{(x - \mu)^2}{2\sigma^2}.$$

Each case is a one-parameter problem. The other parameter is known (conditioning), not marginalised.

## Mean, $\sigma$ known (slide 218)

$$\frac{d\ln\mathcal L}{d\mu} = \frac{x - \mu}{\sigma^2}, \qquad \frac{d^2\ln\mathcal L}{d\mu^2} = -\frac{1}{\sigma^2}, \qquad F(\mu) = \frac{1}{\sigma^2}.$$

The Fisher information does not depend on $\mu$, so $J(\mu) = \text{const}$. This is the improper uniform prior of a location parameter, since $\mathcal L$ depends on $\mu$ only through $x - \mu$.

## Standard deviation, $\mu$ known (slide 219)

The score is

$$\frac{d\ln\mathcal L}{d\sigma} = -\frac{1}{\sigma} + \frac{(x - \mu)^2}{\sigma^3} = \frac{(x - \mu)^2 - \sigma^2}{\sigma^3}.$$

**Curvature route (slide).**

$$\frac{d^2\ln\mathcal L}{d\sigma^2} = \frac{1}{\sigma^2} - \frac{3(x - \mu)^2}{\sigma^4}, \qquad F(\sigma) = -\frac{1}{\sigma^2} + \frac{3\sigma^2}{\sigma^4} = \frac{2}{\sigma^2}.$$

**Score-squared route (class, 2026-11-18).** Using $F = \langle(\partial_\sigma\ln\mathcal L)^2\rangle$, $\langle(x - \mu)^2\rangle = \sigma^2$ and the Gaussian fourth central moment $\langle(x - \mu)^4\rangle = 3\sigma^4$,

$$F(\sigma) = \frac{1}{\sigma^6}\left[3\sigma^4 - 2\sigma^2\cdot\sigma^2 + \sigma^4\right] = \frac{2}{\sigma^2}.$$

Hence

$$J(\sigma) = \sqrt{F(\sigma)} \propto \frac{1}{\sigma},$$

the scale-invariant prior, flat in $\ln\sigma$. In $\rho = \ln\sigma$ the Fisher information is $F(\rho) = F(\sigma)\sigma^2 = 2$, a constant, so the Jeffreys prior is flat there.

## Remarks

- Every even moment of a Gaussian is fixed by the variance ($\langle(x-\mu)^4\rangle = 3\sigma^4$), so higher-order correlation functions of a Gaussian field carry no information beyond the two-point function. Liguori recalled this while doing the integral.
- With $N$ independent data both Fisher informations scale by $N$, which leaves the priors unchanged up to a constant.
- Both priors are improper. They are fine for parameter estimation but make the evidence undefined ([[Bayesian evidence and model selection]]).
- With both parameters free the joint rule $\sqrt{\det F}$ gives $1/\sigma^2$, not $1/\sigma$. See [[Jeffreys prior in several parameters, marginalisation and the prior sensitivity check]].

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note** 2026-11-18 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 218 to 219
- [[Transformation group invariance and Jeffreys prior]]
- [[Fisher information matrix and Cramer-Rao bound]]
- [[Gaussian mean with unknown noise, marginalising sigma and the Bessel corrected error]]
