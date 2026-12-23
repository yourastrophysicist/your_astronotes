---
layout: "default"
title: "Planetary transit detection in sparse Gaia photometry and the vari_planetary_transit table"
---
# Planetary transit detection in sparse Gaia photometry and the vari_planetary_transit table

Although Gaia was not designed as a transit survey, its 66-month all-sky multi-band photometry detects periodic transits in `vari_planetary_transit` (1007 rows in DR4, combining known transiting planets, TESS Objects of Interest, and new candidates; Binnenfeld et al. 2026).

Because Gaia light curves are sparse and irregularly sampled, the CU7 planetary-transit module (section 15.12) runs **SparseBLS** (Box-fitting Least Squares adapted for sparse series, Panahi & Zucker 2021) jointly on normalised $G$, $G_\mathrm{BP}$, and $G_\mathrm{RP}$ light curves of sources pre-selected by the supervised variability classifier. Periods from $0.5$ to $100$ days are searched with frequency step $\Delta f = 10^{-5}\ \mathrm{d}^{-1}$. Candidates are ranked by Signal Detection Efficiency ($\mathrm{SDE}$) and Transit Signal-to-Noise Ratio:

$$\mathrm{TSNR} = \frac{d}{\sigma_{\mathrm{oot}}}\sqrt{N_{\mathrm{it}}},$$

where $d$ is transit depth, $\sigma_{\mathrm{oot}}$ is the out-of-transit scatter, and $N_{\mathrm{it}}$ (`num_in_transit`) is the total number of in-transit measurements across bands. Automated cuts require $\mathrm{SDE} > 6$, $\mathrm{TSNR} > 7.5$, and $d < 40\ \mathrm{mmag}$ (to reject deep eclipsing binaries), followed by visual inspection.

The table publishes a purely Gaia-derived box model (no ingress/egress and no external ephemerides): `transit_reference_time` ($T_0$, BJD in TCB $- 2\,455\,197.5$ d), `transit_period` ($P$, d), `transit_depth` (mmag), `transit_duration` ($w$, d), and `num_in_transit`. An epoch $t$ falls in transit when $\lvert\mathrm{mod}(t - T_0 + P/2, P) - P/2\rvert < w/2$. Expect a non-negligible false-positive rate (mainly eclipsing binaries, stellar variability, and sampling aliases); inclusion in `vari_planetary_transit` does not confirm a planet.

## Source
- Gaia DR4 documentation, release 1.0: section 15.12 (doc p. 1017 to doc p. 1019), Table 18.19 (doc p. 1373), and datamodel 25.19.12 (doc p. 2653 to doc p. 2654).

## See Also
- [[10_Variability_Processing]]
- [[15_Datamodel_Key_Tables]]
- [[Transit false positive vetting and blending validation]]
- [[Gaia DR4 Performance Verification tables, peer-reviewed convenience catalogues including gaia_exoplanet_candidates]]
- [[Gaia_DR4_MOC]]
