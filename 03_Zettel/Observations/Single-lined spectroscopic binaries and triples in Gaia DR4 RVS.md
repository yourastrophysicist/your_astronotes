---
layout: "default"
title: "Single-lined spectroscopic binaries and triples in Gaia DR4 RVS"
---
# Single-lined spectroscopic binaries and triples in Gaia DR4 RVS

In Gaia DR4, the CU4 NSS single-lined spectroscopic pipeline (NSS-SB1, DPACP-270) processed ~40 million bright stars ($G_{\rm RVS} \le 14$ mag, $T_{\rm eff} \le 14\,500$ K, $\ge 12$ valid epoch RVs in `rvs_epoch_parameters_single`) with no prior RV variability cut. Compared to DR3's pure-sine periodogram, DR4 introduces a first-harmonic Keplerian periodogram ($f$ and $2f$) sensitive to moderate eccentricities, an empirical incomplete-Beta false-alarm probability calibrated on RVS standard stars (5% FAP threshold), and jackknife resampling (`bootstrap_probability`) that measures how often the best period survives dropping one epoch at a time.

Beyond `SB1` and `TrendSB1` (now stable up to polynomial degree 4 via Jacobi preconditioning and Cholesky decomposition), DR4 adds eight new models by searching the residuals of the primary fit: `Pulsation`, `SB1SB1` (spectroscopic triples), `SB1TrendSB1`, `PulsationSB1`, `PulsationTrendSB1`, and scan-angle-corrected variants (`*ScanAngleK1,12`). Published yields include **350 915** uncombined `SB1`, **77 586** `TrendSB1`, **1 028** `SB1SB1` triples (with 86.8% inner and 96.5% outer period agreement against `nss_two_body_orbit`), **256** `PulsationSB1`, and an eightfold jump in combined `AstroSpectroSB1` orbits to **263 193** (232 881 from `SB1`, 19 555 from `TrendSB1`, plus scan-angle/stochastic combinations).

Three caveats matter directly when using DR4 `SB1` orbits for low-mass companions or exoplanets:
1. **Outdated CU6 snapshot**: CU6 invalidated additional epoch RVs after NSS-SB1 ran, so published `SB1` orbits may differ slightly from refits of the published `rvs_epoch_parameters_single` time series.
2. **Short-period low-$K$ overfitting and `astrometric_motion_corrected` artefacts**: Spurious low-amplitude orbits survive at low `rv_n_good_obs_primary` and short periods, and the `astrometric_motion_corrected = True` wavelength correction in `all_source_rvs` can inject low-$K$ outliers.
3. **Photometric/oscillation flags**: Flag 28 flags `SB1` periods that also order Gaia $G$ photometry (intrinsic variables or eclipsing/ellipsoidal binaries), while Flag 29 flags cool giants with $K \le 2\,{\rm km\,s}^{-1}$ as likely stellar oscillations.

![gdr4 p270 sb1sb1 recovery](../../assets/images/gdr4_p270_sb1sb1_recovery.png)
*Fig. 23 of DPACP-270, p. 13. Period agreement between `SB1SB1` triples and `nss_two_body_orbit` (761 systems).*

## Source
- DPACP-270, pp. 1-6, 9-13, 16-17 (Tables B.1, B.2, C.1)
- DPACP-292, pp. 31-32

## See Also
- [[Gaia_DR4_MOC]]
- [[07_Non-Single_Stars]]
- [[DPACP-270_Single-Lined_Spectroscopic_Binaries_and_Multiple_Systems]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]
