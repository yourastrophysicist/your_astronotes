---
layout: "default"
title: "Periodogram false alarm probability and bootstrap probability for Gaia DR4 spectroscopic binaries"
---
# Periodogram false alarm probability and bootstrap probability for Gaia DR4 spectroscopic binaries

In the Gaia DR4 single-lined spectroscopic binary (SB1) channel, stars with at least 12 cleaned RVS radial velocities ($G_\mathrm{RVS} < 14$) are searched for periodic signals using a periodogram evaluated on a frequency grid from $1/(1.5\,\Delta T)$ to $4\ \mathrm{d}^{-1}$ with step $1/(100\,\Delta T)$. Extending the low-frequency bound below $1/\Delta T$ allows long-period trends to show up as low-frequency peaks.

To decide whether a periodogram peak $\Theta$ is statistically significant against white noise sampled at the irregular Gaia RVS observing epochs, DR4 fits an empirical cumulative distribution function (ECDF) to simulated maximum white-noise periodograms:

$$\mathrm{ECDF} = I^c_x(a/2, b/2), \qquad x = \frac{a\Theta}{a\Theta + b},$$

where $I_x$ is the regularised incomplete beta function and the fitted empirical parameters are

$$a = 4.2557803840, \qquad b = 1.0221381344\,N - 5.1081082594,$$
$$c = \exp\!\left(10.3067558848 - \frac{30.8890662135}{N} + 0.9835185721\,\frac{\Delta T}{2000}\right),$$

with $N$ the number of epochs and $\Delta T$ the time span in days. This calibrated FAP improves on the DR3 formulation in 78% of cases. Peaks passing a 5% FAP threshold are retained (up to 100 peaks per star), and diagnostics are published in `conf_spectro_period`, `n_significant_periods`, and `highest_peaks_ratio`.

Because sparse or clumped sampling can still produce a single outlier-driven peak that passes the white-noise FAP, DR4 also computes a **bootstrap probability** (`bootstrap_probability`) using a leave-one-out jackknife procedure. For an SB1 solution to survive publication filtering (Table 11.14), it must satisfy `bootstrap_probability >= 0.5`, alongside `largest_gap_in_phase <= 0.4`, $\sigma_P < P/2$, $\mathrm{gof} \le 10$, efficiency in $[0.1, 1]$, $K < 350\ \mathrm{km\ s}^{-1}$, and the magnitude- and period-dependent significance cut.

## Source
- DR4 documentation, chapter 11: SB1 input count p. 649, periodogram grid, ECDF FAP calibration, and jackknife `bootstrap_probability` pp. 653 to 654, Table 11.14 SB1 publication filters p. 664.

## See Also
- [[07_Non-Single_Stars]]
- [[Spectroscopic binary models in Gaia DR4, SB1, SB2, trends and composite solutions]]
- [[Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts]]
- [[Gaia_DR4_MOC]]
