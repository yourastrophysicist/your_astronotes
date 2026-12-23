---
layout: "default"
title: "Periodicity index Q diverges near the photometric noise floor, so cut on the variance ratio R"
---
# Periodicity index Q diverges near the photometric noise floor, so cut on the variance ratio R

The Cody et al. (2014) periodicity index used in the Gaia DR4 YSO table `vari_yso` is a ratio of noise-subtracted variances:
$$Q = \frac{\sigma_r^2 - \langle\sigma^2\rangle}{\sigma_m^2 - \langle\sigma^2\rangle}$$
with $\sigma_r^2$ the residual variance after removing the phase-folded waveform, $\sigma_m^2$ the raw light-curve variance and $\langle\sigma^2\rangle$ the mean squared photometric error.

If the light curve is the sum of an uncorrelated waveform $s$, a non-repeating signal $n$ and noise, $Q = \mathrm{Var}(n)/[\mathrm{Var}(s) + \mathrm{Var}(n)]$, a fraction in [0, 1]. Two estimation failures break this:
- the Savitzky-Golay waveform follows the noise, so $\sigma_r^2 < \langle\sigma^2\rangle$ and the numerator turns negative;
- the source is barely variable, so $\sigma_m^2 \to \langle\sigma^2\rangle$ and Q diverges.

In DR4, 4,390 sources have Q < 0 and 1,655 have Q > 1. All Q < 0 cases are of the first kind with a small denominator. The problem is wider than the out-of-range values: Q near 0 or near 1 can also be noise.

The diagnostic is the variance-to-noise ratio
$$R = \frac{\sigma_m^2}{\langle\sigma^2\rangle} \approx (\texttt{std\_dev\_over\_rms\_err\_mag\_g\_fov})^2,$$
available in `vari_summary` (it uses the mean squared error, about 6% different from the squared mean error). Audard et al. adopt R < 2 as marginal:
- 34,896 sources (19.1% of those with Q) are marginal;
- the marginal fraction is near zero for G < 16 and reaches 40.5% at 19 < G < 20, so it is a photon-noise effect;
- the symmetric classes P and S are the most affected (about 34%), because symmetric noise mimics |M| <= 0.25;
- the sign of Q is not a reliability boundary (59.1% marginal just below 0, 41.8% just above).

Keeping R >= 2 retains 147,737 sources. The lesson is general: any variance-ratio statistic measured against the noise floor needs a signal-to-noise cut on its denominator.

![gdr4 p250 marginal fraction](../../assets/images/gdr4_p250_marginal_fraction.png)
*Fig. 9 of DPACP-250, p. 11. Marginal fraction (R < 2) versus G (top) and $\log_{10} R$ per morphological class (bottom).*

## Source
- DPACP-250, p. 10-11 (Sect. 5.1, Eq. 4)
- DPACP-250, p. 3 (Eq. 2)

## See Also
- [[DPACP-250_Variable_YSOs]]
- [[YSO variability in Gaia DR4, Q-M morphology, colour-magnitude slopes and PMS oscillators]]
- [[Photometric jitter term as excess noise]]
- [[Gaia_DR4_MOC]]
