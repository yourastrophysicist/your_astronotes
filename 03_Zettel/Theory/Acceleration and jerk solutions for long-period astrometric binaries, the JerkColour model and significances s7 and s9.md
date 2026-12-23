---
layout: "default"
title: "Acceleration and jerk solutions for long-period astrometric binaries, the JerkColour model and significances s7 and s9"
---
# Acceleration and jerk solutions for long-period astrometric binaries, the JerkColour model and significances s7 and s9

When an astrometric binary has an orbital period much longer than the 5.5-year DR4 observing baseline, Gaia only sees an open curved arc of the photocentre trajectory. Fitting a full Keplerian orbit is degenerate, so NSS instead fits a polynomial acceleration and jerk model (`JerkColour`, stored in `nss_acceleration_astro` and `nss_acceleration_astro_supp`, totalling 3 365 820 solutions).

The along-scan model adds quadratic (acceleration $g_{\alpha\ast}, g_\delta$ in mas yr$^{-2}$), cubic (jerk $\dot g_{\alpha\ast}, \dot g_\delta$ in mas yr$^{-3}$), and chromatic pseudocolour terms to the five standard astrometric parameters:

$$w(t) = \ldots + \frac{g_{\alpha*}\sin\psi + g_\delta\cos\psi}{2}(\Delta t^2 - T_A^2) + \frac{\dot g_{\alpha*}\sin\psi + \dot g_\delta\cos\psi}{6}(\Delta t^2 - T_B^2)\Delta t + (\hat\nu_\mathrm{eff} - \nu_\mathrm{eff})C_w,$$

with $T_A = 1.5$ and $T_B = 2.0$ Julian years chosen to decorrelate acceleration and jerk from the mean position and proper motion at J2017.5. Unlike the binned orbital fits, `JerkColour` is computed directly by AGIS on unbinned CCD data with the pseudocolour fitted simultaneously. The published columns are `acceleration_ra`, `acceleration_dec`, `derivative_acceleration_ra`, `derivative_acceleration_dec`, and `pseudocolour`.

Because acceleration and jerk are each two-dimensional vectors with correlated Right Ascension and Declination components, their detection significances $s_7$ (for $g$) and $s_9$ (for $\dot g$) are defined as the covariance-weighted 2D norms:

$$s_7 = \sqrt{\frac{g_{\alpha*}^2\sigma_{g\delta}^2 + g_\delta^2\sigma_{g\alpha*}^2 - 2g_{\alpha*}g_\delta\,\mathrm{cov}(g_{\alpha*},g_\delta)}{\sigma_{g\alpha*}^2\sigma_{g\delta}^2 - \mathrm{cov}^2(g_{\alpha*},g_\delta)}},$$

with $s_9$ taking the identical form for $(\dot g_{\alpha\ast}, \dot g_\delta)$. The overall solution significance is $\max(s_7, s_9)$.

To be accepted as a valid `JerkColour` solution in DR4, a source must pass `gof < 25`, $\varpi/\sigma_\varpi > 20$, $\max(s_7, s_9) > 5$, and $\mathrm{DoF} \ge 20$, in addition to the common NSS scan-angle and multi-peak cuts. Acceleration solutions are not combined with spectroscopic orbits in the DR4 combiner, though they provide a major discovery channel for long-period brown dwarfs, giant planets, and compact companions.

## Source
- DR4 documentation, chapter 11: Table 11.1 counts p. 586, JerkColour model, $s_7$ and $s_9$, and validity cuts pp. 594 to 595, excluded from combiner p. 739.

## See Also
- [[07_Non-Single_Stars]]
- [[Gaia DR4 acceleration solutions, a 10-parameter model with orthogonalised acceleration and jerk terms]]
- [[Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair]]
- [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]]
- [[Gaia_DR4_MOC]]
