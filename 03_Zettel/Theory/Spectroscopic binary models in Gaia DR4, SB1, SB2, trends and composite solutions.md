---
layout: "default"
title: "Spectroscopic binary models in Gaia DR4, SB1, SB2, trends and composite solutions"
---
# Spectroscopic binary models in Gaia DR4, SB1, SB2, trends and composite solutions

Gaia DR4 searches for spectroscopic binaries using RVS epoch radial velocities in two separate channels: single-lined (SB1) and double-lined (SB2).

### Single-lined channel (SB1)
Input: stars with $G_\mathrm{RVS} < 14$ and at least 12 cleaned RVs, expanded in DR4 to include hot ($T_\mathrm{eff} > 8125$ K) and cool ($T_\mathrm{eff} < 3875$ K) stars. The core Keplerian model (350 915 published `SB1` solutions in `nss_two_body_orbit`) is

$$RV(t) = \gamma + K\big[\cos(v(t) + \omega) + e\cos\omega\big],$$

fitted from 9 starting points per candidate frequency, with a circular fallback selected via a Lucy-Sweeney F-test. Other single-lined models include:
- **`TrendSB1`** (78 400 in `nss_non_linear_spectro`): polynomial trends up to degree 4 (selected by an F-test at 99.865%) for orbits longer than the baseline.
- **`Pulsation`** (4 355 in `nss_two_body_orbit`): Keplerian model with the period fixed to the CU7 variability period.
- **Composite models** (in `nss_multiple_orbits`): `SB1SB1` (1 028), `SB1TrendSB1` (1 260), plus `PulsationSB1`, `PulsationTrendSB1`, and scan-angle nuisance variants (`StochasticSB1` and `ScanAngleK1,12` are tested internally and not published).

Covariances are rescaled to $\mathrm{gof} = 0$, which can artificially inflate significance when the raw gof was negative. Two useful diagnostic flags: flag 20 marks stars whose $G$-band light curve folds cleanly on the RV period (eclipses, ellipsoidal variations, or pulsations), and flag 29 marks cool-giant templates with $K \le 2\ \mathrm{km\ s}^{-1}$ that may be stellar oscillations. Publication filters (Table 11.14) enforce `bootstrap_probability >= 0.5`, `largest_gap_in_phase <= 0.4`, $\mathrm{gof} \le 10$, $K < 350\ \mathrm{km\ s}^{-1}$, $\sigma_P < P/2$, and

$$\mathrm{significance} \ge 3 + \frac{3}{P} + \max\!\left(\texttt{grvs\_mag} - 9 - \mathrm{floor}\!\left(\frac{\texttt{rv\_n\_good\_obs\_primary}}{50}\right),\, 0\right).$$

### Double-lined channel (SB2)
Input: stars with $G_\mathrm{RVS} < 12$ and at least 10 double-lined transits (`rv_assumed_sb2 = true`), yielding 6 680 `SB2` solutions (plus 240 `SB2SB1` and 58 `SB2TrendSB1` in `nss_multiple_orbits`). The solver minimises $\chi^2$ on $\lvert RV_1 - RV_2\rvert$ over $(f, e, T_0, \omega)$ from 64 starting points, then computes $K_- = \mathrm{cov}(\Phi, RV_+)/\mathrm{var}(\Phi)$, $K_1 = (K_+ + K_-)/2$, and $K_2 = (K_+ - K_-)/2$, swapping components so the primary is the more massive star ($M_2/M_1 = K_1/K_2$). The post-filter gof limit is permissive ($\mathrm{gof} \le 50$) because spectral template mismatch underestimates RV errors. External recovery rates are typically 85% to 95%.

## Source
- DR4 documentation, chapter 11: Table 11.1 counts p. 586, SB1 inputs, models, flags, rescaling, and Table 11.14 filters p. 649, pp. 655 to 664, SB2 inputs, solver, gof threshold, and recovery rate p. 682, pp. 687 to 692, p. 705.

## See Also
- [[07_Non-Single_Stars]]
- [[Periodogram false alarm probability and bootstrap probability for Gaia DR4 spectroscopic binaries]]
- [[Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts]]
- [[Astrometric and spectroscopic mass functions in Gaia DR4 and how the companion mass follows]]
- [[Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair]]
- [[Gaia_DR4_MOC]]
