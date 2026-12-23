---
layout: "default"
title: "Gaia DR4 asteroid astrometric error model, random and systematic covariance per transit"
---
# Gaia DR4 asteroid astrometric error model, random and systematic covariance per transit

During a single focal-plane transit, an asteroid crosses up to nine Astrometric Field CCDs (AF1 to AF9) over a few tens of seconds, producing up to nine astrometric observations in `sso_observation`. Treating those nine positions as statistically independent would underestimate orbit uncertainties, because calibration and attitude errors are shared across the entire transit.

Gaia DR4 therefore splits the covariance matrix $W$ of the 9 CCD positions in a transit into a block-diagonal random part (uncorrelated between CCDs) and a constant systematic part (fully correlated across all CCDs in the same transit):

$$W = \mathrm{diag}(W_1,\dots,W_9) + \begin{pmatrix} W_s & \cdots & W_s\\ \vdots & & \vdots\\ W_s & \cdots & W_s\end{pmatrix}$$

Here "systematic" means common within one transit; separate transits are assumed uncorrelated. In `sso_observation`, each observation carries both components in equatorial coordinates: `ra_error_random`, `dec_error_random`, `ra_dec_correlation_random` for $W_k$, and `ra_error_systematic`, `dec_error_systematic`, `ra_dec_correlation_systematic` for $W_s$.

Three physical error terms add in quadrature to build the total uncertainty:

$$\sigma_\mathrm{combined} = \sqrt{\sigma^2_\mathrm{centroid} + \sigma^2_\mathrm{excessNoise} + \sigma^2_\mathrm{attitude}}$$

1. **Centroid error** ($\sigma_\mathrm{centroid}$): the dominant random along-scan (AL) term for $G \gtrsim 16$. Across scan (AC) for $G > 13$, the window is binned to 1D so the AC position is the window centre with a rectangular-distribution uncertainty.
2. **Excess noise** ($\sigma_\mathrm{excessNoise}$): an empirical term added because bright asteroids showed larger residuals than predicted by formal errors alone, likely due to unresolved angular size or photocentre offsets.
3. **Attitude error** ($\sigma_\mathrm{attitude}$, Table 12.4, reused from AGIS 3.2): systematic $0.051\ \mathrm{mas}$ AL and $2.3\ \mathrm{mas}$ AC; random $0.20\ \mathrm{mas}$ AL and $1.37\ \mathrm{mas}$ AC.

Even with this model, validation against JPL orbits shows that normalised differences are wider than $\mathcal{N}(0,1)$, indicating formal uncertainties remain somewhat underestimated, by up to about a factor of two at the bright end.

## Source
- doc p. 782 to p. 785 (transit covariance matrix, combined error equation and Table 12.4 attitude terms)
- doc p. 878 (validation of formal errors against JPL)

## See Also
- [[08_Solar_System_Objects]]
- [[Gaia SSO astrometry is one-dimensional, the along-scan and across-scan error ellipse and correlated RA-Dec errors]]
- [[Gaia-only asteroid orbits, weighted least squares with full RA-Dec covariance in TCB and their agreement with JPL]]
- [[Generalized least squares and correlated measurement errors]]
- [[Gaia_DR4_MOC]]
