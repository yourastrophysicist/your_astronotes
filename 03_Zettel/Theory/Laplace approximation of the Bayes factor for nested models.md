---
title: "Laplace approximation of the Bayes factor for nested models"
type: zettel
created: 2026-11-30
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Laplace approximation of the Bayes factor for nested models

> *If both likelihoods are Gaussian around their peaks, the evidence integrals are Gaussian normalisations. The Bayes factor then needs only what parameter estimation already gives, the peak likelihood and the covariance of each model, plus the prior ranges of the extra parameters.*

---

## Setup

Model 1 with $N_1$ parameters, model 2 with $N_2 = N_1 + p$, nested (the first $N_1$ in common). Uniform priors, so ([[Bayes factor with uniform priors, average likelihood ratio times the ratio of prior volumes]])

$$B_{12} = \frac{\int d\vec\theta_1\,\mathcal L_1}{\int d\vec\theta_2\,\mathcal L_2}\;\Delta\theta_2^{N_1+1}\cdots\Delta\theta_2^{N_2}.$$

## Gaussian likelihoods

Expand $\ln\mathcal L_i$ to second order at its maximum (the [[Laplace quadratic approximation of the posterior]] applied to the likelihood),

$$\mathcal L_i \simeq \mathcal L_0^{(i)}\exp\left[-\tfrac12\,\delta_i^T H_i\,\delta_i\right], \qquad \delta_i = \vec\theta_i - \vec\theta_i^{\rm ML}, \qquad H_i = -\nabla\nabla\ln\mathcal L_i\big|_{\rm ML}.$$

Integrating over all of $\mathbb R^{N_i}$ (prior edges assumed far in the tails),

$$\int d\vec\theta_i\,\mathcal L_i = (2\pi)^{N_i/2}(\det H_i)^{-1/2}\,\mathcal L_0^{(i)}.$$

## Result

$$\boxed{B_{12} \simeq (2\pi)^{-p/2}\;\frac{\mathcal L_0^{(1)}}{\mathcal L_0^{(2)}}\;\left[\frac{\det H_2}{\det H_1}\right]^{1/2}\;\Delta\theta_2^{N_1+1}\cdots\Delta\theta_2^{N_2}}$$

- $\mathcal L_0^{(1)}/\mathcal L_0^{(2)} = e^{-\Delta\chi^2/2}$ with $\Delta\chi^2 = \chi^2_{\min,1} - \chi^2_{\min,2} \ge 0$, the frequentist maximum likelihood ratio. It favours the complex model.
- $[\det H_2/\det H_1]^{1/2} = [\det\Sigma_1/\det\Sigma_2]^{1/2}$, a ratio of posterior volume elements, what is left of averaging instead of maximising.
- $\Delta\theta_2^{N_1+1}\cdots$, the prior ranges of the extra parameters, the Ockham penalty.
- Grouped per model, $\mathcal Z_i \simeq \mathcal L_0^{(i)}\,(2\pi)^{N_i/2}\sqrt{\det\Sigma_i}/V_i$, peak height times posterior volume over prior volume.

## One extra parameter, a worked number

If the extra parameter is uncorrelated with the others and has posterior width $\sigma$ and flat prior width $\Delta$,

$$B_{\rm simple,\,complex} \simeq e^{-\Delta\chi^2/2}\,\frac{\Delta}{\sqrt{2\pi}\,\sigma}.$$

$\Delta = 10\sigma$ gives a penalty of $3.99$, so the complex model needs $\Delta\chi^2 > 2.77$. $\Delta = 100\sigma$ gives $39.9$ and $\Delta\chi^2 > 7.37$.

## When it fails

- The evidence integrates into the tails, where a quadratic expansion of $\ln\mathcal L$ is worst. Good for error bars, weaker for evidences, and harder to check.
- A prior boundary that cuts the Gaussian (a mass $\ge 0$) makes the infinite integral too large.
- Multimodal or banana shaped likelihoods.

## Notation trap on the slides

Slide 226 writes the curvature as $\nabla\nabla\chi^2$ and $p = N_1 - N_2$. The sign should be $p = N_2 - N_1$. And if $\chi^2 = -2\ln\mathcal L$ literally, then $H = \frac12\nabla\nabla\chi^2$ and every $2\pi$ becomes $4\pi$. Use $H = -\nabla\nabla\ln\mathcal L$ and the formulas above are exact within the approximation.

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture notes** 2026-11-30 Astro-Statistics and Cosmology, Prof. Liguori (sections 8, 9)
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 226 to 227

![astrostat slide227 laplace bayes factor nested](../../assets/images/astrostat_slide227_laplace_bayes_factor_nested.png)

*Slide 227, Liguori's Bayes factor in the Laplace approximation.*

- [[Bayesian evidence and model selection]]
- [[Hessian of the log posterior and the parameter covariance matrix]]
- [[Normalisation of the multivariate Gaussian by rotation to the eigenbasis of the precision matrix]]
- [[Savage-Dickey density ratio for nested model comparison]]
