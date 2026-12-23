---
layout: "default"
title: "Gaia DR4 astrometric orbital solutions, significance a0 over sigma a0 and Orbital versus OrbitalPoorlyConstrained"
---
# Gaia DR4 astrometric orbital solutions, significance a0 over sigma a0 and Orbital versus OrbitalPoorlyConstrained

In the main Gaia DR4 NSS astrometric pipeline, full Keplerian orbits fit 12 parameters to binned along-scan transits (requiring more than 13 transits and at least 13 visibility periods, with no chromaticity term): five standard astrometric parameters plus seven orbital parameters $(P, T_P, e, a_0, i, \Omega, \omega)$. The along-scan observation equation is

$$w(t) = \Delta\alpha^*_0\sin\psi + \Delta\delta_0\cos\psi + \varpi f_w + \mu_{\alpha*}\Delta t\sin\psi + \mu_\delta\Delta t\cos\psi + \frac{a_0(1-e^2)}{1+e\cos\nu}\Big\{\sin\psi\big[\cos(\nu+\omega)\sin\Omega + \sin(\nu+\omega)\cos\Omega\cos i\big] + \cos\psi\big[\cos(\nu+\omega)\cos\Omega - \sin(\nu+\omega)\sin\Omega\cos i\big]\Big\}.$$

During fitting, an astrometric jitter is added in quadrature to `centroid_pos_error_al` and iterated until the goodness of fit is null; at most one outlier transit is rejected. Degenerate cases are refitted: circular orbits ($e = \omega = 0$) when $e < \sigma_e$ and either $e < 0.0005$ or ($e < 0.2$ and $\sigma_\omega > 2\pi$); face-on orbits ($i = 0$ or $\pi$, $\Omega = 0$) when $1 - \lvert\cos i\rvert < 0.02$ and $\sigma_\Omega > \pi$.

The solution **significance** is defined simply as $a_0 / \sigma_{a_0}$, which splits published orbits in `nss_two_body_orbit` (and `_supp`) into two classes:
- **`Orbital`** (3 421 010 solutions): $a_0 / \sigma_{a_0} > 5$. Uncombined publication cuts: $\varpi/\sigma_\varpi > \max(7, 700/P^{2/3})$, $\mathrm{DoF} \ge 25$, visibility periods $\ge 25$, $\sigma_e \le 0.5$ (or $e \le 0.2$ if $\sigma_e$ is NaN), $\sigma_i \le \pi/2.5$, plus common validity cuts ($P > 10$ d, $\mathrm{gof} < 25$, and stricter IPD/scan-angle cuts for $P < 1$ yr).
- **`OrbitalPoorlyConstrained`** (551 418 solutions): $a_0 / \sigma_{a_0} \le 5$ (but $\ge 1$). Retained mainly to feed the spectroscopic combiner, and partly published as "bonus" solutions under stricter cuts: $\varpi/\sigma_\varpi > \max(15, 1500/P^{2/3})$, $P \ge 365.25$ d, $\mathrm{gof} < 6$, $e \le 0.95$, $\sigma_i \le \pi$, and $a_0 / (\sigma_\varpi\sqrt{\mathrm{DoF}}) > 2$. The documentation warns that a significant portion of these bonus solutions may be noise only.

![gdr4 doc07 orbital quality cuts](../../assets/images/gdr4_doc07_orbital_quality_cuts.png)
*Fig. 11.3 of the DR4 documentation, p. 605. `Orbital` solutions showing how the $\varpi/\sigma_\varpi > \max(7, 700/P^{2/3})$ cut truncates short periods to suppress spurious orbits, the reduced 1-year gap, and the precision drop beyond about 2000 days.*

![gdr4 doc07 ecc period](../../assets/images/gdr4_doc07_ecc_period.png)
*Fig. 11.4 of the DR4 documentation, p. 606. Eccentricity versus period coloured by astrometric mass function (left) and period histogram (right), showing tidal circularisation at short periods, a peak near 1000 to 2000 days, and a comb-like imprint from short-period scan-angle filters below 200 days.*

## Source
- DR4 documentation, chapter 11: Table 11.1 counts p. 586, orbital model, significance, circular/face-on refits, and publication cuts pp. 595 to 597, validation plots and caveats pp. 604 to 606.

## See Also
- [[07_Non-Single_Stars]]
- [[Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements]]
- [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]]
- [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]]
- [[Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair]]
- [[Gaia_DR4_MOC]]
