---
layout: "default"
title: "Basic Angle variations in Gaia, BAM vs ODAS vs AVU-BAM, and the LIR thermal origin"
---
# Basic Angle variations in Gaia, BAM vs ODAS vs AVU-BAM, and the LIR thermal origin

Gaia measures absolute parallaxes by combining two telescopes separated by the nominal Basic Angle ($\Gamma = 106.5^\circ$), so any spin-synchronous variation at the 6-hour heliotropic spin period directly biases parallaxes (p. 1). Beyond the basic BAM interferometer setup, Gaia DR4 releases raw Level 0 interferograms (`gaiadr4.bam_observation`) for the first time and pairs two dedicated studies: the operational DPAC analysis (DPACP-290) and the independent Torino verification pipeline (AVU/BAM).

### Three complementary views: DPAC BAM, ODAS, and AVU/BAM
1. **DPAC BAM (DPACP-290):** Reads $1000\ \mathrm{AL} \times 80\ \mathrm{AC}$ interferograms every 23.5 s, cleans cosmic rays with a $\pm 3$-frame temporal median ($4.5\sigma$), and extracts fringe phase via either 11-parameter forward modelling (FM, used in First Look) or model-free column cross-correlation (CC, selected for AGIS to avoid Gaussian envelope bias) (p. 3 to p. 6). Cleaned single-frame precision reaches **1.59 / 1.18 $\mu\mathrm{as}$** (FM) and **1.69 / 1.41 $\mu\mathrm{as}$** (CC) for FoV1 / FoV2, near the Cramer-Rao lower bound (~0.62 $\mu\mathrm{as}$ combined over 5 min), though FM and CC differ systematically by up to 6 $\mu\mathrm{as}$ (p. 7).
2. **ODAS (One-Day Astrometric Solution):** Measures the true astrometric Basic Angle directly from stars. Comparing BAM and ODAS over 10.5 years reveals that BAM excels on sub-minute timescales and sudden jumps ($< 0.2$ mas typical, triggered by decontaminations, micrometeoroids, or mirror micro-clanks), whereas ODAS is more reliable over weeks to years: BAM shows a ~24 mas annual oscillation and a 5-year sagging trend vs ~14 mas and no sag in ODAS, caused by thermal drifts in BAM's own optical benches (p. 8, p. 9).
3. **AVU/BAM (double-blind verification):** Never fed into AGIS, AVU/BAM cuts cosmic-ray spikes along AC profiles, bins to 1D, cross-correlates against a 1-revolution median template, and fits 4-harmonic DFTs in sliding 10-rev windows over all 66 DR4 months (p. 4, p. 5). It independently confirms that only the fundamental (~6 h) and first three harmonics rise above noise, tracks the 62.97-day precession modulation and the Rev 8346 reverse-precession step, achieves ~14 $\mu\mathrm{as}$ per-frame (~2 $\mu\mathrm{as}$ per 15 min) a-posteriori RMS, and isolates the Rev 2330 to 3020 noisy harmonic "cloud" to a 52-AC-pixel mis-centring of FOV2's readout window (p. 6 to p. 9).

![gdr4 p290 ba longterm](../../assets/images/gdr4_p290_ba_longterm.png)
*Fig. 11 of DPACP-290, p. 9. Full-mission Basic Angle from BAM (green) vs ODAS (purple), showing refocus jumps (top) and BAM's larger seasonal swing and 5-year sag (bottom).*

### Physical origin: Launcher-Interface Ring (LIR) thermoelasticity
The 6-hour heliotropic BAV grew from **2 to 3 mas** peak-to-valley over the mission (150 to 250x above pre-launch spec, dominated by FoV1) and tracks the annual $1/r_\odot^2$ solar irradiance (p. 11, p. 7). During the Feb to Mar 2025 End Of Operations campaign at six fixed Sun Aspect Angles ($0^\circ$ to $45^\circ$), PCA and random-forest regressions on three LIR thermistors (`NEI00054`, `NEI00230`, `NEI00321`) achieved $R^2 = 0.995$ (FoV1) and $0.997$ (FoV2), showing that differential thermal gradients across the LIR (PC2) deform the payload past its triple bipod struts (p. 13 to p. 15). Because BAM only samples one focal-plane corner and can alias jumps near half a fringe period (~160 mas), AGIS must still self-calibrate residual BAV from stars (p. 9, p. 16).

## Source
- DPACP-290: `gaiadr4.bam_observation`, FM vs CC precision, BAM vs ODAS, and EOO LIR thermal analysis pp. 2 to 16.
- AVU-BAM: 66-month independent DFT harmonics, solar irradiance correlation, Rev 2330 to 3020 anomaly, and event tables pp. 3 to 13.

## See Also
- [[DPACP-290_Monitoring_the_Basic_Angle]]
- [[AVU-BAM_Basic_Angle_Monitoring_66_months]]
- [[Gaia basic angle, the BAM interferometer and the six-hour basic-angle variation]]
- [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]
- [[03_Astrometric_Processing_AGIS]]
- [[Gaia_DR4_MOC]]
