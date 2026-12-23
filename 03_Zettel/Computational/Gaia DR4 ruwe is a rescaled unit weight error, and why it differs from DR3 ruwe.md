---
layout: "default"
title: "Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe"
---
# Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe

The goodness-of-fit statistics in Gaia DR4 were redefined so that well-behaved single stars follow a standard normal distribution in both peak and width. As a result, DR4 `ruwe` is not the same quantity as DR3 `ruwe`, and a DR3 cut such as `ruwe > 1.4` does not automatically have the same meaning in DR4.

Starting from the along-scan chi-square in the final secondary solution (where weights $w_l \in \{0,1\}$ follow a Heaviside step rather than Huber weights, so `astrometric_n_good_obs_al` and $\nu = n_\mathrm{good} - 6$ are exact):

$$\chi^2 = \sum_l \frac{R_l^2\,w_l}{\tilde\sigma_l^2}, \qquad \tilde\sigma_l^2 = \sigma_{\mathrm{IPD},l}^2 + \epsilon_{\mathrm{cal},l}^2, \qquad u = \sqrt{\frac{\chi^2}{\nu}}.$$

Using the Wilson-Hilferty transformation to map the unit weight error $u$ to a Gaussian-like standard score $z$:

$$z = G(u; \nu) = \sqrt{\frac{9\nu}{2}}\left[u^{2/3} - 1 + \frac{2}{9\nu}\right].$$

DR3 stopped after a single empirical scaling $u_S = u / u_0(G, C)$ and published $u_S$ as `ruwe` and $z_S = G(u_S; \nu)$ as `astrometric_gof_al`. That centred the distribution of $z_S$ near zero, but left it too wide compared to $N(0,1)$.

DR4 adds a second rescaling step. First, $u_0(G, C)$ is computed using $C = \hat\nu_\mathrm{eff}$ from the 39th percentile of $z$ ($G > 13$) or 32nd percentile ($G < 13$) to form $u_S$ and $z_S$. Second, $z_S$ is divided by a magnitude-dependent width factor $z_0(G)$ to obtain the rescaled standard score $z_R = z_S / z_0(G)$, published as `astrometric_gof_al`. Finally, inverting the Wilson-Hilferty map gives the rescaled UWE:

$$u_R = G^{-1}(z_R; \nu),$$

which is published as DR4 `ruwe` (median around 1.011 to 1.024 across $G^\ast = 9$ to 21).

![gdr4 doc03 standard score](../../assets/images/gdr4_doc03_standard_score.png)
*Fig. 4.3 of the DR4 documentation, p. 320. For 0.66 million sources with $10 < G < 11$: raw $z$ (blue) peaks near 3.5, DR3-style $z_S$ (red) is centred but too wide, and DR4 rescaled $z_R$ (grey) matches $0.72 \times N(0,1)$ on its negative flank. A cut $z > 3$ rejects 76%, 28%, and 20% of the sample respectively.*

## Source
- DR4 documentation, chapter 4: Table 4.2 mapping p. 318, definitions of $u, z, u_S, z_S, z_R, u_R$ and Fig. 4.3 pp. 319 to 321, Table 4.7 median `ruwe` p. 386.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[Astrometric excess noise in Gaia DR4, a rescaled additive misfit in mas]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]]
- [[Gaia DR4 astrometric binary input list, distance and magnitude limited samples instead of a RUWE cut]]
- [[Gaia_DR4_MOC]]
