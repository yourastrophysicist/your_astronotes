---
layout: "default"
title: "rv_renormalised_gof is a Wilson-Hilferty normal score of the radial velocity unit weight error"
---
# rv_renormalised_gof is a Wilson-Hilferty normal score of the radial velocity unit weight error

Gaia DR4 flags RV-variable stars with `rv_renormalised_gof` (in `gaia_source` and `all_source_rvs`). It is built in three steps.

**1. Unit weight error.** For the $n$ = `rv_nb_transits` epoch RVs $V_j$ with errors $\epsilon_j$ (`radial_velocity`, `radial_velocity_error` in `rvs_epoch_parameters_single`) about their median $\bar V$ (`rv_median`):
$$\mathrm{UWE} = \sqrt{\frac{1}{n-1}\sum_j\left(\frac{V_j - \bar V}{\epsilon_j}\right)^2}$$
stored as `rv_uwe`.

**2. Renormalisation.** Even after error inflation, the typical UWE of constant stars depends on template temperature and magnitude. A map of the UWE mode was built from about 6.7 million well-behaved stars: 45 bins of 250 K (2875 to 14125 K) by 13 bins of 0.5 mag (`external_apparent_grvs` 5.5 to 12.0), with the four bins brighter than 7.5 merged. RUWE = UWE / mode.

**3. Normal score.**
$$\texttt{rv\_renormalised\_gof} = \sqrt{4.5\,(n-1)}\left(\mathrm{RUWE}^{2/3} + \frac{2}{9(n-1)} - 1\right)$$

**Why this formula** (my identification and steps). For a constant star with Gaussian errors, $\chi^2 = \nu\,\mathrm{RUWE}^2$ with $\nu = n-1$ follows $\chi^2_\nu$. Wilson and Hilferty (1931) showed that $(\chi^2/\nu)^{1/3}$ is nearly normal with mean $1 - 2/(9\nu)$ and variance $2/(9\nu)$. Standardising,
$$z = \frac{\mathrm{RUWE}^{2/3} - 1 + \frac{2}{9\nu}}{\sqrt{2/(9\nu)}} = \sqrt{4.5\,\nu}\left(\mathrm{RUWE}^{2/3} + \frac{2}{9\nu} - 1\right),$$
which is the published expression. The cube root removes most of the skewness of $\chi^2$, so $z$ is close to N(0, 1) even for small $n$. Real variability inflates $\chi^2$, so $z$ is one-sided large and positive.

**Use.** For constant stars the distribution is centred on 0 with unit width. Validation against constant ground-based stars and known SB1, SB2, Cepheids and RR Lyrae gives `rv_renormalised_gof` > 4 corresponding to a variability probability ≳ 99 %. It exists only for 5.5 ≤ `external_apparent_grvs` ≤ 12 and `rv_template_teff` < 14 500 K. It is overestimated for cool stars (≲ 3625 K), faint hot stars (≳ 11 875 K and fainter than 11) and bright hot stars.

![gdr4 doc05 uwe map](../../assets/images/gdr4_doc05_uwe_map.png)
*Fig. 6.27 of the Gaia DR4 documentation, p. 536. The UWE-mode map used in step 2. Red cells (hot stars, cool edge) have underestimated epoch errors; without the map they would look variable.*

For the astrometric analogue (a unit weight error renormalised against a reference, then compared to its expected distribution), compare [[Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe]].

## Source
- Gaia DR4 documentation, Sect. 6.5.2.3, pp. 533-534, Fig. 6.27 p. 536.

## See Also
- [[05_Spectroscopic_Processing_RVS]]
- [[DPACP-243_Statistical_Parameters_RV_Vbroad_Grvs]]
- [[Gaia DR4 epoch radial velocities in rvs_epoch_parameters_single and how to use them for binaries and planets]]
- [[Single-lined spectroscopic binaries and triples in Gaia DR4 RVS]]
- [[Gaia_DR4_MOC]]
