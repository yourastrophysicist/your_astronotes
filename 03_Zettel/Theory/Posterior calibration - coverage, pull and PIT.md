---
layout: "default"
title: "Posterior calibration - coverage, pull and PIT"
---
a posterior is **calibrated** if its stated uncertainties are honest: over many stars, the 68% credible interval should contain the true value 68% of the time. accuracy (is the median right?) and calibration (is the error bar right?) are separate questions, and a method can be good at one and bad at the other.

## the three diagnostics

**1. empirical coverage** $C_{68}$, $C_{95}$: the fraction of objects whose reference value falls inside the equal-tailed 68% / 95% credible interval.

* $C_{68} < 0.68$: intervals too narrow, **overconfident**
* $C_{68} > 0.68$: intervals too wide, conservative
* with $N$ objects the binomial noise is $\sqrt{p(1-p)/N}$, about $\pm 0.05$ at $N = 76$ and $\pm 0.07$ at $N = 40$, so small differences are not significant

**2. pull**: the residual in units of the *combined* uncertainty,

$$\mathrm{pull} = \frac{x_\mathrm{fit} - x_\mathrm{ref}}{\sqrt{\sigma_\mathrm{post}^2 + \sigma_\mathrm{ref}^2}}$$

where $\sigma_\mathrm{post}$ is the half-width of the 68% credible interval and $\sigma_\mathrm{ref}$ the reference uncertainty. for a complete error budget the pull distribution is a unit gaussian:

* robust width $= 1$: errors correct; $> 1$ overconfident; $< 1$ conservative
* median $\neq 0$: a location offset (bias), which is a different failure from a wrong width

**3. probability integral transform (PIT)**: evaluate each posterior's CDF at the true value, $u = F_\mathrm{post}(x_\mathrm{true})$. if posteriors are calibrated, $u$ is uniform on $[0,1]$. a U-shaped histogram means overconfident, a hump means conservative, a slope means biased.

## the reference uncertainty trap

if you treat the benchmark value as exact, any scatter in the benchmark itself is blamed on your method. LACHESIS shows 68% coverage of only 0.51 for mass and radius when the asteroseismic values are treated as exact (PIT non-uniform at $p < 10^{-3}$), but the pull widths, which include $\sigma_\mathrm{ref}$, fall to near unity (0.89 mass, 1.08 radius, 1.00 age). the remaining problem is a location offset: mass carries a $-3.4\%$ ($\sim 0.7\sigma$) bias.

## sharpness is not the goal

from the model-averaging comparison (age, no-prior case):

| scheme | $W_{68}$ (Gyr) | $C_{68}$ / $C_{95}$ |
| :--- | :--- | :--- |
| BMA average | 3.47 | 0.76 / 0.97 |
| best-evidence grid | 2.80 | 0.59 / 0.84 |

the selected grid gives a narrower posterior, but it under-covers. that sharpness is overconfidence. the averaged posterior is wider by exactly the grid-to-grid systematic, which is what makes it cover.

"better calibrated" is a statement about the error bar, not about the point estimate. see also [[Frequentist confidence intervals versus Bayesian credible regions]] for why coverage is a frequentist check applied to a bayesian object.

## see also

- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Robust scatter NMAD versus RMSE]]
- [[Bayesian model averaging]]
- [[Photometric jitter term as excess noise]]
- [[Injection-recovery tests and out-of-ensemble misspecification]]
- [[Goodness of fit and chi-squared]]
- source: 2610.01931-astro.ph
