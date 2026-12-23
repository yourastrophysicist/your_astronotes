---
layout: "default"
title: "Astrometric excess noise in Gaia DR4, a rescaled additive misfit in mas"
---
# Astrometric excess noise in Gaia DR4, a rescaled additive misfit in mas

Astrometric excess noise measures the extra per-observation scatter (in mas) that must be added in quadrature to the formal observation errors to make a single-star AGIS fit statistically acceptable. Physically, it absorbs unmodelled astrometric motion such as orbital wobble from an unresolved binary or exoplanet, as well as residual instrument errors.

In AGIS, the raw source excess noise $\epsilon$ is defined as the smallest non-negative value such that the minimised weighted sum of squared residuals satisfies

$$Q = \sum_l \frac{R_l^2\, w_l}{\tilde\sigma_l^2 + \epsilon^2} \le \nu, \qquad \tilde\sigma_l^2 = \sigma_{\mathrm{IPD},l}^2 + \epsilon_{\mathrm{cal},l}^2,$$

where $R_l$ is the along-scan residual, $w_l \in \{0, 1\}$ is the observation weight in the final secondary solution, $\nu = n_\mathrm{good} - 6$ is the number of degrees of freedom, and $\tilde\sigma_l$ combines the IPD centroid error with the calibration excess noise.

In DR2 and DR3, this raw $\epsilon$ was published directly as `astrometric_excess_noise`. Because residual calibration errors make the typical unit weight error $u = \sqrt{\chi^2/\nu}$ differ from unity as a function of magnitude and colour, DR4 changes what is published. The raw value $\epsilon$ is kept only in the epoch table under `agis_source_excess_noise`. The catalogue column `astrometric_excess_noise` now reports a rescaled excess noise $\epsilon_R$:

$$\epsilon_R = \epsilon\sqrt{\frac{u^2 - u_0(G, C)^2}{u^2 - 1}},$$

set to zero whenever $u \le 1$ or $u \le u_0(G, C)$, where $u_0(G, C)$ is the empirical baseline UWE for magnitude $G$ and colour $C = \hat\nu_\mathrm{eff}$.

Two practical changes follow for DR4 users:
- `astrometric_excess_noise_sig` has been removed. To judge significance, use $\max(0, z_R)$, where $z_R$ is `astrometric_gof_al`.
- When refitting `epoch_astrometry` yourself, use $(\texttt{centroid\_pos\_error\_al})^2 + (\texttt{agis\_source\_excess\_noise})^2$ to reproduce the AGIS single-star solution, and drop the excess noise term when fitting an orbital model so you do not suppress the real orbital signal.

## Source
- DR4 documentation, chapter 4: Table 4.2 mapping p. 318, definitions of $\chi^2$, $u$, $\epsilon$, $\epsilon_R$, and Eq. 4.25 p. 319, p. 322.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe]]
- [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[Gaia_DR4_MOC]]
