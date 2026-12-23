---
layout: "default"
title: "Photometric jitter term as excess noise"
---
catalogue uncertainties on broad-band magnitudes are usually too small. a **jitter term** is a free extra noise parameter, added in quadrature to each measurement's quoted error and fitted along with the physics, so the data themselves decide how much to trust the catalogue.

## key equations

per-band total uncertainty:

$$\sigma_i^2 = \sigma_{m,i}^2 + \sigma_{j,i}^2$$

gaussian likelihood over $N$ bands:

$$\mathcal{L} = \prod_{i=1}^{N} \frac{1}{\sqrt{2\pi\sigma_i^2}} \exp\left[ -\frac{1}{2} \left( \frac{\tilde{m}_i - m_{i,\mathcal{M}}}{\sigma_i} \right)^2 \right]$$

where:
* $\sigma_{m,i}$: catalogue uncertainty of band $i$
* $\sigma_{j,i}$: jitter for band $i$ (one per band, so a single bad band is absorbed without inflating the others)
* $\tilde{m}_i$, $m_{i,\mathcal{M}}$: observed and model magnitudes

## core intuition

the $1/\sqrt{2\pi\sigma_i^2}$ prefactor is what stops the jitter from running away. inflating $\sigma_j$ makes the exponent happier but the normalisation smaller, so the fit only pays for extra noise when the residuals demand it. this is why the prefactor cannot be dropped, as it usually is in a plain $\chi^2$.

prior in LACHESIS: log-uniform, $\log_{10}\sigma_j \sim \mathcal{U}(-3, -0.3)$, i.e. $\sigma_j \in [10^{-3}, 0.5]$ mag. the floor is effectively "off" unless the data ask for more.

## what it reveals

the fitted jitter is itself a measurement of how wrong the catalogue errors are:

* median fitted jitter: 0.028 mag, against a typical quoted error of 0.020 mag
* effective uncertainty $\sqrt{0.020^2 + 0.028^2} \approx 0.034$ mag, about 1.7× the quoted value
* 45% of stars need more than 0.03 mag; the tail reaches ~0.4 mag where photometry is discrepant

effect on calibration (pull-distribution width, should be 1):

| | radius | mass | age |
| :--- | :--- | :--- | :--- |
| without jitter | 1.77 | — | — |
| with jitter | 1.04 | 1.21 | 1.01 |

taking catalogue errors at face value gives radius error bars that are too small by nearly a factor of two. the mass pull stays a bit broad with a median of −0.7, an offset that jitter cannot absorb because it is a bias, not noise.

## astrophysical context

* same idea as the RV jitter term in [[Stellar activity signals and radial velocity jitter mitigation]], and the white-noise term in gaussian-process light curve fits
* complements, but does not replace, hard outlier screening: LACHESIS also anchors on gaia photometry and promotes bands one by one, flagging those left outside $5\sigma$ (with a 0.05 mag error floor)

![2610.01931 figB1 photometric qc](../../assets/images/2610.01931_figB1_photometric_qc.png)
*vines & ware (2026), fig. B.1. (a) the gaia-anchored outlier screening catching an injected bad SDSS z point; (b) the blackbody SED plot for removing bad bands by eye.*

## see also

- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Posterior calibration - coverage, pull and PIT]]
- [[Goodness of fit and chi-squared]]
- [[Bolometric correction and effective temperature]]
- [[Spectral Energy Distribution (SED)]]
- source: 2610.01931-astro.ph
