---
layout: "default"
title: "RVS slitless spectrum deblending by SVD, noise amplification, and DR4 per-transit flags"
---
# RVS slitless spectrum deblending by SVD, noise amplification, and DR4 per-transit flags

Because Gaia's Radial Velocity Spectrometer (RVS) is a slitless spectrograph combining both fields of view onto one focal plane, roughly **40%** of its 1D collapsed CCD spectra overlap with neighbouring stars (DPACP-154, p. 1, p. 2). To make linear separation tractable, ESA modified the on-board VPU software before launch to truncate overlapping 1D windows symmetrically in across-scan (AC) width rather than awarding all 10 AC pixels to the brighter star (p. 1). The resulting deblending algorithm introduced in Gaia DR3 runs **unchanged in Gaia DR4** (p. 1, p. 2).

### SVD inversion and noise amplification
For each overlapping cluster of 1D windows (at $G_{\mathrm{RVS}}^{\mathrm{ext}} \gtrsim 6.4$), the pipeline builds the mixing matrix $\mathbf{M}$ from the calibrated AC LSF and AC peak positions, then recovers true fluxes $\mathbf{I}$ from observed blended fluxes $\mathbf{S} = \mathbf{M}\mathbf{I}$ via Singular Value Decomposition ($\mathbf{M} = \mathbf{U}\mathbf{W}\mathbf{V}^T$):
$$\mathbf{I} = \mathbf{V}\mathbf{W}^{-1}\mathbf{U}^T \mathbf{S}, \qquad \mathbf{C}_I = (\mathbf{V}\mathbf{W}^{-1}\mathbf{U}^T)\,\mathbf{C}_S\,(\mathbf{V}\mathbf{W}^{-1}\mathbf{U}^T)^T$$
(Eqs. 4-5, p. 2, p. 3). Samples with reciprocal condition number $\mathrm{RCN} < 0.5$ are masked, and spectra with $> 300$ masked samples (or missing a deleted neighbour window in telemetry) are discarded (p. 3).

Because $\mathbf{C}_I$ scales with $1/w_j^2$, matrix inversion amplifies cross-talk noise by at least **$\sqrt{2}$ (~40%)** even for well-conditioned blends, growing steeper as AC separation shrinks. Against RV-constant APOGEE stars, deblending introduces **zero systematic radial-velocity offset**: it degrades individual epoch $V_R$ precision by a nearly constant multiplicative factor, yet **improves combined $V_R$ precision** across all magnitudes because recovering ~22% (DR3) to **~24% (DR4)** extra transits per star adds more signal than noise (p. 3, p. 4, p. 8).

![gdr4 p154 combined vr precision](../../assets/images/gdr4_p154_combined_vr_precision.png)
*Fig. 8 of DPACP-154, p. 8. External combined $V_R$ precision with deblending on (black/green) vs off (red/blue), confirming a net precision gain across all magnitudes.*

### Throughput limits and Gaia DR4 archive flags
All-sky, 53% of blended DR3 spectra failed deblending primarily due to ill-conditioned matrices (close AC peaks). Above the RVS crowding limit (36 000 sources deg$^{-2}$), however, 41% of lost transits are contaminated by unwindowed neighbours within 3 mag, and **92%** of failed truncated blends fail because a neighbour's window was deleted from telemetry rather than from SVD conditioning (p. 6, p. 7).

Two practical DR4 rules:
- **Per-transit flags:** Unlike DR3 (which only published source-level counts), DR4 provides **per-transit deblending flags**, letting users weight or exclude noisier deblended epochs when fitting spectroscopic orbits to `rvs_epoch_parameters_single` (p. 6, p. 8).
- **Bright 2D windows ($G_{\mathrm{RVS}}^{\mathrm{ext}} \lesssim 6.4$):** 2D RVS windows are never truncated and **never deblended**, but DR4 flags overlapping 2D windows so contaminated bright stars can be identified (p. 2, p. 8).

## Source
- DPACP-154: symmetric truncation, SVD equations, APOGEE precision validation, crowded-field bottlenecks, and DR4 flags pp. 1 to 8.

## See Also
- [[DPACP-154_Deblending_RVS_Spectra]]
- [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]
- [[Gaia DR4 epoch radial velocities in rvs_epoch_parameters_single and how to use them for binaries and planets]]
- [[Gaia DR4 RVS radial velocity tables, gaia_source, all_source_rvs and the invalid majority]]
- [[Gaia_DR4_MOC]]
