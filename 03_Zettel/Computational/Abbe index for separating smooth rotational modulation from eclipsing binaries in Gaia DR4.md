---
layout: "default"
title: "Abbe index for separating smooth rotational modulation from eclipsing binaries in Gaia DR4"
---
# Abbe index for separating smooth rotational modulation from eclipsing binaries in Gaia DR4

For a time-ordered magnitude series $\{G_i\}_{i=1}^N$ with mean $\bar{G}$, the Abbe index compares consecutive point-to-point differences to the total variance of the light curve (DPACP-305, Eq. B.2, p. 23):
$$A = \frac{\sum_{i=1}^{N-1} (G_{i+1} - G_i)^2}{2\sum_{i=1}^{N} (G_i - \bar{G})^2}.$$
For uncorrelated white noise, $\mathbb{E}[(G_{i+1}-G_i)^2] = 2\sigma^2$ and $\mathbb{E}[(G_i-\bar{G})^2] \approx \sigma^2$, so $A \approx 1$. When a light curve varies smoothly across consecutive Gaia observations, adjacent points are positively correlated and $A$ drops well below 1.

In `gaiadr4.vari_rotation_modulation`, eclipsing binaries are the dominant astrophysical contaminant because iterative boxplot outlier clipping can remove narrow eclipses and leave a sinusoidal-looking residual (p. 3, p. 23). Evaluating ROC curves and Youden's $J = \mathrm{sensitivity} + \mathrm{specificity} - 1$ against consistent ASAS-SN and ZTF classifications shows that the Abbe index (stored in `gaiadr4.vari_summary`) is by far the strongest single discriminator between rotational variables and eclipsing binaries (pp. 23-24):
- **Abbe index:** $\mathrm{AUC} = 0.94$, Youden threshold **`< 0.74`** for rotational variables.
- **Skewness:** $\mathrm{AUC} = 0.82$ (0.848 in text), threshold `0.48`.
- **Stetson index:** $\mathrm{AUC} = 0.79$, threshold `10.87`.
- **`minchi` (Gold+Silver):** $\mathrm{AUC} = 0.84$ (0.779 in text), threshold **`< 5.37`**.
- **RUWE:** $\mathrm{AUC} = 0.51$ (no discriminating power, because short-period eclipsing binaries rarely produce detectable astrometric photocentre wobble).

![gdr4 p305 eb diagnostics](../../assets/images/gdr4_p305_eb_diagnostics.png)
*Fig. B.2 of DPACP-305, p. 25. Distributions of RUWE, Abbe index, Stetson index, skewness, and minimum $\chi^2$ for rotational variables (blue) vs eclipsing binaries (tan), with Youden $J$ thresholds dashed.*

## Source
- DPACP-305, Appendix B.2, Eqs. B.1-B.2, Table B.1, Fig. B.2, pp. 23-25

## See Also
- [[DPACP-305_Magnetic_Activity]]
- [[Gaia DR4 magnetic variability catalogue, rotation periods, activity cycles and flares]]
- [[Gaia_DR4_MOC]]
