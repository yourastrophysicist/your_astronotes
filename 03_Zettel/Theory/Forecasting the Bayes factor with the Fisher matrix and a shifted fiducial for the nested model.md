---
title: "Forecasting the Bayes factor with the Fisher matrix and a shifted fiducial for the nested model"
type: zettel
created: 2026-12-09
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Forecasting the Bayes factor with the Fisher matrix and a shifted fiducial for the nested model

> *Before the data exist, ask whether a future survey will be able to tell two models apart. Approximate the future likelihood as a Gaussian with covariance $F^{-1}$, get the evidence with the Laplace approximation, and remember that the nested model must be evaluated at its own best fit, shifted by conditioning.*

---

## The question

Fisher forecasts usually answer "how well will we measure the parameters of one model". Model selection forecasting answers "how strongly will future data prefer one model over another", for example general relativity plus dark energy against a modified gravity model with an extra parameter. Liguori's example (2026-12-09) is a paper on the growth index $\gamma$ : Heavens, Kitching and Verde 2007, "On model selection forecasting, Dark Energy and modified gravity", MNRAS 380, 1029, arXiv astro-ph/0703191 (Liguori said "2018").

## The recipe

1. **Prior.** Your choice, uniform and separable over ranges set by theory and current measurements. It factors out of the evidence as a ratio of prior volumes ([[Bayes factor with uniform priors, average likelihood ratio times the ratio of prior volumes]]).
2. **Likelihood.** The data are not there, so take a Gaussian centred on a fiducial model. Its covariance is the inverse Fisher matrix, the best covariance the experiment can give ([[Fisher information matrix and Cramer-Rao bound]]).
3. **Fisher matrix.** Predicted power spectra from a Boltzmann code (CAMB, CLASS) plus the survey's noise model, derivatives by finite differences ([[Multivariate Gaussian Fisher matrix, trace representation and data matrix D]]).
4. **Evidence.** Laplace approximation, peak likelihood times $\sqrt{\det(2\pi F^{-1})}$ over the prior volume, for each model ([[Laplace approximation of the Bayes factor for nested models]]).
5. **Shifted fiducial.** The simpler model is the big one with the extra parameter $\psi$ fixed (e.g. $\gamma = 0.55$). Fitting the same data with $\psi$ fixed moves the best fit of the other parameters $\theta$. For a Gaussian this is the conditional mean,

   $$\delta\theta_\alpha = -\big(F'^{-1}\big)_{\alpha\beta}\,G_{\beta\zeta}\,\delta\psi_\zeta ,$$

   with $F'$ the Fisher block of the kept parameters, $G$ the off-diagonal block and $\delta\psi$ the true offset of the extra parameter from its nested value ([[Conditioning shifts the mean, marginalising does not]]).
6. **Result.** An expected $\ln B$ as a function of how far the truth is from the nested value. In the paper (Eq. 14), with $B = \mathcal Z_{\rm simple}/\mathcal Z_{\rm complex}$ and $p$ extra parameters,

   $$\langle B\rangle = (2\pi)^{-p/2}\frac{\sqrt{\det F}}{\sqrt{\det F'}}\exp\!\Big(-\tfrac12\,\delta\theta_\alpha F_{\alpha\beta}\,\delta\theta_\beta\Big)\prod_{q=1}^{p}\Delta\theta_{n'+q},$$

   where $\delta\theta$ is the shift above for the kept parameters and $\delta\psi$ for the fixed ones. Determinant ratio times prior widths is the Occam factor, the exponential is the penalty for the wrong model. A case of the Savage-Dickey ratio.

## Conditioning against marginalising

- **Marginalise** a parameter, delete its row and column from the **covariance**, the mean stays.
- **Condition** (fix) a parameter, delete its row and column from the **precision** (the Fisher matrix) and then invert, and the mean shifts as above ([[Marginalized versus conditional parameter errors in Fisher forecasting]]).

The forecast needs conditioning, because the simple model fixes the extra parameter, it does not integrate over it.

## Reading the plot

$\ln B$ against $\Delta\gamma = \gamma - 0.55$. Near zero the Bayes factor favours GR, the Occam penalty wins because the data cannot distinguish $\gamma = 0.58$ from 0.55. As $\Delta\gamma$ grows it crosses zero and rises fast. Liguori's reading of the best data combination is that $\Delta\gamma \approx 0.2$ would be detected with very convincing evidence. The paper is more optimistic: with Planck, "strong" evidence from $\delta\gamma = 0.048$ (space weak lensing survey), 0.137 (Pan-STARRS), 0.179 (DES). For DGP ($\gamma \approx 0.68$, $\delta\gamma \approx 0.13$) it gets $\lvert\ln B\rvert = 52.2$ for the space survey with Planck, decisive, but only 2.04 for Pan-STARRS and 0.56 for DES with Planck. A new modified gravity model only needs its predicted $\gamma$ to be placed on the plot.

## Caveats (mine)

- It is the Bayes factor at the expected data, not the average over realisations. Liguori called it "the average Bayes factor". Close only in the Gaussian, Laplace regime.
- The answer depends on the prior ranges through the volume ratio, so the prior choice must be stated.
- The verbal scale is a convention. The paper uses $\ln B$: 1 to 2.5 substantial, 2.5 to 5 strong, above 5 decisive. Liguori read it as $\log_{10}$ in class. The authors themselves find these labels "too aggressive" ([[Bayesian evidence and model selection]]).
- The paper takes $\langle B\rangle$ as the ratio of expected evidences, which is the first caveat above, stated by the authors.

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture notes** 2026-12-09 Astro-Statistics and Cosmology, Prof. Liguori (Part 2, sections 10 to 17)
- [[Growth factor D(z)]]
- [[Prior volume dependence of the Bayesian evidence]]