---
layout: "default"
title: "Conditioning shifts the mean, marginalising does not"
---
# Conditioning shifts the mean, marginalising does not

Marginalising and conditioning a multivariate Gaussian treat the mean in opposite ways. Integrating out some variables leaves the mean of the others where it was. Fixing some variables at measured values moves the mean of the others, by an amount set by the correlation and by how far the measured values are from their own means. Prof. Liguori's explanation on 2026-10-14.

## The two rules side by side

| | Marginalise over $\boldsymbol{x}_b$ | Condition on $\boldsymbol{x}_a$ |
|---|---|---|
| What it means | not interested in $\boldsymbol{x}_b$, its uncertainty is propagated | $\boldsymbol{x}_a$ known perfectly, measured or fixed by theory |
| Covariance | delete rows and columns of the **covariance** | delete rows and columns of the **precision**, then invert |
| Starting from the precision | invert first, then delete | delete first, then invert |
| Mean of what is left | unchanged, $\boldsymbol\mu_a$ | shifted, $\boldsymbol\mu_{b\mid a} = \boldsymbol\mu_b - V_{bb}^{-1}V_{ba}(\boldsymbol{x}_a - \boldsymbol\mu_a)$ |

## Why the mean does not move when marginalising

Integrating out a Gaussian variable sums over all its values from $-\infty$ to $+\infty$, symmetrically around its mean. Upward and downward fluctuations count equally, so nothing pushes the mean of the remaining variables.

## Why it moves when conditioning

Fixing a variable picks one side. His example. Model the temperatures of a few Italian cities on a given day of the year, from many past years, as a multivariate Gaussian with a mean for each city and a covariance between them. Today the temperature in Naples is measured at 24 degrees, above its long term average of about 20.

- If Naples and Rome are positively correlated, a warm Naples makes a warm Rome more likely. The expected temperature in Rome, before it is measured, moves up. Its distribution is still a Gaussian, just no longer centred where it was.
- If a city is anticorrelated with Rome (negative off-diagonal covariance), a warm day there moves the Rome expectation down.
- The term $-V_{bb}^{-1}V_{ba}(\boldsymbol{x}_a - \boldsymbol\mu_a)$ holds both effects. The cross block carries the sign of the correlation, and $\boldsymbol{x}_a - \boldsymbol\mu_a$ says how unusual the measured value is. In covariance blocks it reads $+C_{ba}C_{aa}^{-1}(\boldsymbol{x}_a - \boldsymbol\mu_a)$, which shows the sign directly.

## Where each is used

- **Marginalising** is the normal operation in parameter inference, where errors have to be propagated.
- **Conditioning** parameters is rare in inference. It is used to ask how much the other error bars would shrink if one parameter were known, and so whether an experiment to measure that parameter is worth doing ([[Marginalized versus conditional parameter errors in Fisher forecasting]]).
- **Conditioning** is common for filling gaps in a network of correlated Gaussian variables ([[Gaussian inpainting of a masked sky map by conditioning]], [[Gaussian process regression as conditioning of a multivariate Gaussian]]).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Conditional of a multivariate Gaussian derived from the blocks of the precision matrix]]
- [[Marginal of a multivariate Gaussian derived from the blocks of the precision matrix]]
- [[Parameter correlation and the degradation of marginalized error bars]]
- [[Marginalization and nuisance parameters]]
- Source lecture note 2026-10-14 - Astro-Statistics and Cosmology - Part 1
- **Verify**. The recording is unclear on the cities (Rome, Naples, Milan, and one more, possibly London) and on the date of the model (15 October). The numbers 24 and 20 degrees are as heard.

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 45 to 48
