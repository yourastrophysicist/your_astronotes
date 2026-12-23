---
layout: "default"
title: "DPACP-154 Deblending RVS Spectra"
---
# DPACP-154 Deblending RVS Spectra

## Metadata
- **Authors:** G. M. Seabroke, P. Sartoretti, C. Allende Prieto, M. Cropper, K. Benson, H. E. Huckle, M. Smith, C. Dolding, S. Baker, Y. Frémat, E. Gosset, A. Guerrier, P. Panuzzo, D. Katz, F. Thévenin, R. Blomme, Y. Damerdji, R. Haigron, O. Marchal, L. Chemin, M. David, K. Weingrill, A. Lobel, G. Plum, N. Samaras, O. Snaith, C. Soubiran, O. Vanel, T. Zwitter, N. Brouillet, E. Caffau, F. Crifo, C. Fabre, F. Fragkoudi, A. Jean-Antoine Piccolo, C. Panem, Y. Lasne, N. Leclerc, A. Mastrobuono-Battisti, F. Royer, Y. Viala, J. Zorec, and M. Taylor
- **Publication:** Astronomy & Astrophysics, Gaia DR4 special issue (dated September 7, 2026; status: proofs, received/accepted blank)
- **PDF:** DR4-DPACP-154-deblending_RVS_spectra.pdf
- **Reference index:** [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read the entire paper, pp. 1 to 16 of DR4-DPACP-154-deblending_RVS_spectra.pdf: abstract and Sect. 1 (pp. 1-2), Sect. 2.1 algorithm and mixing matrix (p. 2), Sect. 2.2-2.3 filtering and noise propagation (pp. 2-3), Sect. 2.4 validation on epoch $V_R$, combined $V_R$, DR3 catalogue impact, and crowded-field throughput (pp. 3-9), Sect. 2.5 applicability to DR4 and DR5 (pp. 7-9), Sect. 3 conclusions (p. 9), and Appendix A DR3 mean RVS spectra processing and selection (pp. 12-16). Note: the deblending algorithm is identical in DR3 and DR4, and quantitative validation statistics come from DR3 (DR4 differences and per-transit flags are detailed in Sect. 2.5). Derivation steps marked "(my step)" and thesis remarks are my own context.

## Executive Summary
Gaia's Radial Velocity Spectrometer (RVS) is a slitless spectrograph combining both fields of view onto one focal plane, so about 40% of its 1D collapsed CCD spectra overlap with neighbours (p. 1, p. 2). Gaia DR2 discarded overlaps (still leaking spurious RVs). Gaia DR3 introduced a linear SVD deblending algorithm that runs **unchanged in Gaia DR4** (p. 1, p. 2). Deblending introduces zero systematic radial-velocity offset. Although pseudoinversion amplifies cross-talk flux noise by $\ge \sqrt{2}$ ($\sim 40\%$) and degrades individual epoch $V_R$ precision, recovering $\sim 22\%$-24% extra transits per source improves combined $V_R$ precision across the entire magnitude range and unlocked 503 345 extra DR3 radial velocities (1.5%) plus 96% of DR3 mean RVS spectra. In DR4, **per-transit deblending flags** and **2D overlap flags** are published for the first time.

## 1. Introduction: Slitless Overlaps and On-Board Symmetric Truncation
Three hardware constraints make RVS crowding harder than standard spectroscopy (p. 1):
1. **Slitless + dual FoV:** both fields of view project onto the same 12 RVS CCDs (see [[05_Spectroscopic_Processing_RVS]]).
2. **Windowing + AC collapse:** Gaia does not do full-frame readout. Most RVS spectra are collapsed on-board across-scan (AC, 10 pixels) into 1D along-scan (AL) windows to save telemetry.
3. **On-board truncation:** because a CCD pixel can nominally be read out only once, overlapping 1D windows must be truncated by the Video Processing Units (VPUs).

An early VPU design gave the full 10 AC pixels to the brighter star and left the fainter star with 1-2 AC pixels, yielding near-null mixing matrix elements and numerical instability. Following Allende Prieto (2008), ESA updated the VPU software pre-launch so both overlapping 1D windows are truncated to **similar AC widths**, stabilising the SVD inversion (p. 1).

## 2. The RVS Deblending Algorithm, Filtering, and Noise

### 2.1 Linear mixing model and SVD pseudoinversion
The brightest sources ($G_\mathrm{RVS}^\mathrm{ext} \lesssim 6.4$) keep 2D windows that are **never truncated and never deblended** (an algorithmic limitation, not a data limitation; in DR4 overlapping 2D windows are flagged) (p. 2, p. 8). For 1D collapsed windows, the AC profile is lost on-board and must be reconstructed at each AL sample from the calibrated **AC LSF** (measured out to $\pm(5+2.5) = \pm 7.5$ AC samples from 2D windows and extrapolated linearly to zero at $\pm 20$ AC samples, Fig. 1) and the calibrated AC peak positions.

![gdr4 p154 ac lsf](../../../assets/images/gdr4_p154_ac_lsf.png)
*Fig. 1 of DPACP-154, p. 2. Modelled AC LSF at maximum (red) and minimum (blue dashed) FWHM. Vertical dashed lines mark the nominal 10-pixel AC window. Integrating this profile over each truncated window gives the mixing-matrix entries $M_{WN}$.*

Window geometry changes only at **macrosample boundaries** (105 or 108 AL samples). Overlapping macrosamples are grouped into a "cluster", solved via SVD, and the recovered spectrum is truncated back to the nominal 10-pixel AC width (with AC LSF wing losses accounted for when computing $G_\mathrm{RVS}$) (p. 2).

> [!math]- Derivation: SVD Deblending and $1/w_j^2$ Cross-Talk Noise Amplification (Eqs. 1-5)
> 1. **Forward linear mixing model (Eqs. 1-2, p. 2):** at a single AL sample, the observed flux $S_W$ in window $W$ is the sum of each overlapping source's true integrated flux $I_N$ times the fraction $M_{WN}$ of its AC LSF falling inside window $W$:
> $$S_W = \sum_N I_N M_{WN} \iff \mathbf{S} = \mathbf{M}\mathbf{I}$$
>
> 2. **SVD pseudoinverse (Eqs. 3-4, p. 2):** decomposing $\mathbf{M} = \mathbf{U}\mathbf{W}\mathbf{V}^T$ (with orthogonal $\mathbf{U}, \mathbf{V}$ and diagonal singular values $w_j$ in $\mathbf{W}$) gives the least-squares recovery:
> $$\mathbf{I} = \mathbf{M}^+\mathbf{S} = \mathbf{V}\mathbf{W}^{-1}\mathbf{U}^T\mathbf{S}$$
>
> 3. **Covariance propagation (Eq. 5, p. 3):** assuming independent window measurements with diagonal covariance $\mathbf{C}_S = \mathrm{diag}(\sigma_{S_1}^2, \dots)$, linear error propagation gives:
> $$\mathbf{C}_I = (\mathbf{V}\mathbf{W}^{-1}\mathbf{U}^T)\,\mathbf{C}_S\,(\mathbf{V}\mathbf{W}^{-1}\mathbf{U}^T)^T$$
>
> 4. **Why noise jumps by $\ge \sqrt{2}$ and scales as $1/w_j^2$ (my step, 2x2 symmetric toy case):** consider two equal-noise windows ($\mathbf{C}_S = \sigma^2 \mathbf{I}$) with symmetric mixing matrix $\mathbf{M} = \begin{pmatrix} 1-f & f \\ f & 1-f \end{pmatrix}$ where $0 < f < 1/2$ is the fractional cross-talk. Its singular values are $w_1 = 1$ and $w_2 = 1 - 2f$. Then:
> $$\mathrm{Var}(I_1) = \frac{\sigma^2}{2}\left(\frac{1}{w_1^2} + \frac{1}{w_2^2}\right) = \frac{\sigma^2}{2}\left(1 + \frac{1}{(1-2f)^2}\right)$$
> As the AC peaks approach each other ($f \to 1/2$), $w_2 \to 0$ and the variance diverges as $1/w_2^2$. Even for a well-conditioned blend ($w_2 \approx 0.5$-0.6, corresponding to $\mathrm{RCN} = w_\mathrm{min}/w_\mathrm{max} \approx 0.5$), $\sigma_I \approx \sqrt{2}\,\sigma_S$ ($\sim 40\%$ noise inflation) as seen in Fig. 3 (p. 5).

![gdr4 p154 well conditioned blend](../../../assets/images/gdr4_p154_well_conditioned_blend.png)
*Fig. 3 of DPACP-154, p. 5. Diagnostic plot of a well-conditioned blend ($G_\mathrm{RVS} = 9.5$ black, $13.3$ red) across macrosamples 7-12 ($\mathrm{RCN} \approx 0.55$). Bottom panels show flux (left) and flux uncertainty (right) before and after deblending: fluxes are cleanly separated while uncertainties rise by $\sim 40\%$.*

### 2.2 Filtering and failure conditions
- **Reciprocal Condition Number (RCN) mask:** AL samples with **$\mathrm{RCN} < 0.5$** (close AC peaks) are masked as ill-conditioned. If **$> 300$ samples** in a CCD spectrum are masked, the entire CCD spectrum is discarded (p. 3). Both limits are identical in DR3 and DR4; lowering RCN is under study for DR5.
- **Incomplete clusters:** in dense Galactic-plane scans, on-board resource limits delete entire spectra from telemetry. If any overlapping window in a cluster was not transmitted, $\mathbf{M}$ cannot be constructed, so the entire cluster is left undeblended and discarded (p. 3).

## 2.4 Validation on Epoch and Combined $V_R$, and Throughput Bottlenecks

### 2.4.1 Epoch $V_R$ validation (against APOGEE constant stars)
Validated on RV-constant APOGEE stars ($\sigma_\mathrm{RV} < 1\ \mathrm{km\,s^{-1}}$), focusing on $12 < G_\mathrm{RVS}^\mathrm{ext} < 13$: **401 353 transits** (340 737 wholly unblended, 58 909 wholly deblended, excluding $\sim 1\%$ mixed transits; median magnitudes matched to $12.507$ vs $12.524$ mag) (p. 3):
- **Zero systematic offset:** deblended epoch $V_R$ accuracy matches unblended accuracy across magnitude, heliotropic spin phase, and time (OBMT).
- **Precision penalty vs magnitude, spin phase, and OBMT (Figs. 4-6, pp. 6-7):** deblended epoch $V_R$ precision is worse by a **nearly constant multiplicative ratio** across magnitude ($G_\mathrm{RVS}^\mathrm{ext} \ge 6.4$, where 1D windows start), spin phase (where straylight degrades both curves by $\sim 3\times$ near phase $0.4$), and OBMT (ignoring decontamination intervals where too few deblended transits exist; isolated positive OBMT excursions remain unexplained).
- **Dependence on contaminant $\Delta\mathrm{mag}$ (Fig. 7, p. 7):** precision improves as the contaminant gets fainter ($\Delta\mathrm{mag} = G_\mathrm{RVS,cont} - G_\mathrm{RVS,target}$ increases), approaching unblended precision near $\Delta\mathrm{mag} = 3$. Because contaminants must be acquired on-board ($G_\mathrm{RVS} \lesssim 16.2$), the plot is restricted to $\Delta\mathrm{mag} \le 3$ to avoid bright-target selection bias.

![gdr4 p154 epoch vr precision](../../../assets/images/gdr4_p154_epoch_vr_precision.png)
*Fig. 4 of DPACP-154, p. 6. External epoch $V_R$ precision vs $G_\mathrm{RVS}^\mathrm{ext}$ for deblended (orange) vs unblended (blue) spectra (top) and their nearly constant ratio (bottom); deblending begins at $G_\mathrm{RVS}^\mathrm{ext} \approx 6.4$ where 1D windows begin.*

![gdr4 p154 precision vs dmag](../../../assets/images/gdr4_p154_precision_vs_dmag.png)
*Fig. 7 of DPACP-154, p. 7. External epoch $V_R$ precision ($12 < G_\mathrm{RVS}^\mathrm{ext} < 13$) vs contaminant-minus-target $\Delta\mathrm{mag}$ (orange) compared to the unblended median (blue). Precision steadily approaches the unblended floor as $\Delta\mathrm{mag} \to 3$.*

### 2.4.2-2.4.3 Combined $V_R$ and DR3 catalogue impact
Even though individual deblended epochs are noisier, adding them back into the multi-transit combination **improves combined $V_R$ precision across all magnitudes** (Fig. 8, p. 8) because extra epochs add more total signal than noise (pp. 4-6):
- **Mean deblended transit fraction:** **22%** per source in DR3, and **$\sim 24\%$** in DR4 ($G_\mathrm{RVS}^\mathrm{ext} \le 14$), stable across mission duration because local density and scan-angle geometry set the overlap rate (p. 8).
- **DR3 totals:** unlocked **503 345 extra combined RVs** ($1.5\%$ of 33 812 183); $\sim 55\%$ of sources have $< 1/3$ of transits deblended, while $\sim 1\%$ (452 101 sources) have **100%** of transits deblended (Galactic plane and Magellanic Clouds, Fig. 10). Among the 999 645 DR3 mean RVS spectra (Appendix A, p. 12), **96%** include at least one deblended CCD spectrum and **2 775** are 100% deblended.

![gdr4 p154 combined vr precision](../../../assets/images/gdr4_p154_combined_vr_precision.png)
*Fig. 8 of DPACP-154, p. 8. External combined $V_R$ precision vs `grvs_mag` with deblending on (black/green) vs off (red/blue), showing a net precision gain across all magnitudes.*

![gdr4 p154 sky deblended fraction](../../../assets/images/gdr4_p154_sky_deblended_fraction.png)
*Fig. 10 of DPACP-154, p. 9. All-sky Hammer projections of `rv_nb_deblended_transits / rv_nb_transits` (top left), `rv_nb_transits` (bottom left), sources with ratio $= 1$ (top right), and sources with ratio $= 0$ (bottom right, showing the Large Sagittarius Star Cloud dropout).*

### 2.4.4 Throughput bottlenecks: all-sky vs crowded fields
Why does the Large Sagittarius Star Cloud show a spike of sources with **zero** deblended transits (Fig. 10, bottom right)? Because the bottleneck flips between sparse and dense fields (pp. 6-8):

| Regime | Failure / loss mechanism | Share of lost/failed transits | Recoverable by lowering RCN in DR5? |
|---|---|---|---|
| **All-sky (DR3: 2.8B CCD spectra, ~40% blended)** | ~600 million blends failed (53% of blends), dominated by ill-conditioned matrices (close AC peaks, $\mathrm{RCN} < 0.5$) | 53% of all blends | **Yes** (trades more spectra for higher cross-talk noise) |
| **Crowded fields ($> 36\,000\ \mathrm{sources\,deg^{-2}}$, 72 AC-sample limit)** | 1. Unwindowed neighbour within 3 mag contaminates spectrum (no window allocated, cannot form $\mathbf{M}$) | **41%** of lost transits | **No** (never acquired on-board) |
| **Crowded fields (truncated blends reaching solver: 31% of losses)** | 2. Neighbour window allocated on-board but deleted from telemetry | **92%** of the 31% ($\approx 28.5\%$ total) | **No** (telemetry ceiling) |
| **Crowded fields (truncated blends reaching solver: 31% of losses)** | 3. All windows transmitted, SVD ill-conditioned ($\mathrm{RCN} < 0.5$) | **8%** of the 31% ($\approx 2.5\%$ total) | **Yes** (small fraction of total losses) |

## 2.5 What Carries Over to Gaia DR4 (and DR5)
- **Strictly invariant (mathematical):** linear model $\mathbf{S} = \mathbf{M}\mathbf{I}$, SVD pseudoinverse, $\ge \sqrt{2}$ flux noise amplification, $1/w_j^2$ variance scaling as AC peaks converge, zero systematic $V_R$ offset, degraded epoch $V_R$ precision, and improved combined $V_R$ precision (p. 7).
- **Release-dependent / new in DR4:**
  - Filtering thresholds ($\mathrm{RCN} < 0.5$, $>300$ masked samples) are **unchanged in DR4** (lowering RCN is under study for DR5).
  - Deblended transit fraction stays stable (**$\sim 24\%$** in DR4 at $G_\mathrm{RVS}^\mathrm{ext} \le 14$, vs $22\%$ in DR3).
  - **Per-transit deblending flags** are published in DR4 (DR3 only had per-source counts `rv_nb_deblended_transits` in `gaia_source` and `deblended_ccds` / `combined_ccds` in `rvs_mean_spectrum`).
  - **2D overlap flags** are added in DR4 so users can identify bright ($G_\mathrm{RVS}^\mathrm{ext} \lesssim 6.4$) 2D windows that overlapped another 2D or bright 1D window without being deblended (p. 8).

*(Note from Appendix A.1, p. 12: in DR3 mean RVS spectra, flux errors were computed empirically from epoch-to-epoch scatter $\sigma/\sqrt{N}$ rather than formal error propagation, so inflated deblending errors were not formally propagated into mean-spectrum errors.)*

## Using it
All snippets below are **untested** and use only column/table names printed in DPACP-154 (pp. 5-8) and [[DPACP-240_Epoch_Spectra_and_Radial_Velocities]] (p. 6).

```sql
-- Untested ADQL: check per-source deblending fraction in gaia_source (or all_source_rvs)
SELECT source_id, radial_velocity, radial_velocity_error,
       rv_nb_transits, rv_nb_deblended_transits,
       1.0 * rv_nb_deblended_transits / rv_nb_transits AS deblended_frac
FROM gaiadr4.gaia_source
WHERE radial_velocity IS NOT NULL
  AND rv_nb_transits >= 10
  AND 1.0 * rv_nb_deblended_transits / rv_nb_transits > 0.5
```
For individual epochs downloaded via DataLink (`rvs_epoch_parameters_single` / `rvs_epoch_spectrum`), inspect `deblended_ccds` and `ccd_status` (see [[DPACP-240_Epoch_Spectra_and_Radial_Velocities]] and [[DPACP-241_RVS_Products]]) to weight or exclude deblended transits and flagged 2D-window overlaps.

## Caveats and Known Limitations
- **Validation is DR3-based:** quantitative throughput and precision plots come from DR3; only the algorithm, $\sqrt{2}$ and $1/w_j^2$ noise scalings, and zero-offset property carry over unchanged into DR4 (p. 2, p. 7).
- **2D bright-star windows ($G_\mathrm{RVS}^\mathrm{ext} \lesssim 6.4$) are never deblended:** check DR4's new 2D overlap flag for bright stars in dense fields or visual binaries (p. 2, p. 8).
- **Crowded-field telemetry ceiling:** ~70% of lost transits in fields $> 36\,000\ \mathrm{sources\,deg^{-2}}$ are unrecoverable (unwindowed neighbours or deleted telemetry windows) (pp. 6-8).
- **Sky-distribution confounding in epoch validation:** deblended transits preferentially sample dense Galactic-plane regions with higher unresolved background (p. 4).

## Relevance for a thesis
When vetting Gaia DR4 astrometric exoplanet hosts or fitting joint astrometric + RV orbits with `rvs_epoch_parameters_single`:
- **Systemic RVs:** keep deblended transits, since they carry zero velocity bias and improve combined $V_R$ precision.
- **Epoch-level RV variability or orbit fits:** use DR4's per-transit deblending flags (`deblended_ccds`) and verify that inflated epoch uncertainties are accounted for ($\ge 40\%$ higher flux noise, 20-30% worse epoch $V_R$ precision; see [[DPACP-240_Epoch_Spectra_and_Radial_Velocities]]), especially for hosts near the Galactic plane where `deblended_frac` approaches 1.
- **Bright planet hosts ($G_\mathrm{RVS}^\mathrm{ext} \lesssim 6.4$):** check DR4's 2D-window overlap flag, as overlapping bright spectra are never deblended and could inject spurious RV scatter mimicking a companion.

## Points to remember
- About 40% of Gaia RVS 1D CCD spectra overlap with neighbours due to slitless spectroscopy and dual FoVs.
- Pre-launch VPU software was changed to truncate overlapping 1D windows symmetrically in AC (Allende Prieto 2008), preventing near-null mixing matrix elements.
- Deblending solves $\mathbf{S} = \mathbf{M}\mathbf{I}$ per macrosample cluster (105 or 108 AL samples) via SVD pseudoinversion using the calibrated AC LSF (measured to $\pm 7.5$, extrapolated to $\pm 20$ AC samples).
- Samples with $\mathrm{RCN} < 0.5$ are masked; spectra with $>300$ masked samples or missing telemetry windows are discarded (same limits in DR3 and DR4).
- Cross-talk noise increases deblended flux standard deviation by $\ge \sqrt{2}$ ($\sim 40\%$), diverging as $1/w_j$ when AC peaks approach each other.
- Deblending introduces **zero systematic RV offset**, degrades individual epoch $V_R$ precision by a roughly constant factor (approaching unblended precision as contaminant $\Delta\mathrm{mag} \to 3$), and **improves combined $V_R$ precision** across all magnitudes.
- Deblended transits average 22% per source in DR3 and $\sim 24\%$ in DR4 ($G_\mathrm{RVS}^\mathrm{ext} \le 14$), unlocking 503 345 extra DR3 RVs (1.5%) and 96% of DR3 mean spectra.
- Bottleneck flips with density: ill-conditioning dominates all-sky (53% of blends fail), whereas unwindowed contamination (41%) and deleted telemetry windows (92% of the 31% truncated losses) dominate above $36\,000\ \mathrm{sources\,deg^{-2}}$.
- Bright 2D windows ($G_\mathrm{RVS}^\mathrm{ext} \lesssim 6.4$) are never deblended; DR4 adds both per-transit deblending flags and 2D-overlap flags.

## Questions to check yourself
1. Why did ESA modify the on-board VPU RVS window truncation algorithm pre-launch to split overlapping AC widths symmetrically instead of prioritising the brighter star?
2. Write the SVD deblending equation and its propagated covariance matrix, and explain why flux noise scales as $1/w_j$.
3. Why does RVS deblending degrade individual epoch $V_R$ precision yet improve combined $V_R$ precision?
4. What limits deblending throughput across the sky at large versus inside the densest Galactic-plane fields (e.g. Large Sagittarius Star Cloud)?
5. Why are stars brighter than $G_\mathrm{RVS}^\mathrm{ext} \approx 6.4$ never deblended, and what new flags does Gaia DR4 add to handle them and individual deblended epochs?
6. How does deblended epoch $V_R$ precision behave as a function of contaminant $\Delta\mathrm{mag}$, and why is Fig. 7 capped at $\Delta\mathrm{mag} = 3$?
7. What are the two pipeline filtering thresholds for SVD deblending in DR3 and DR4, and what happens if a neighbour's window was deleted from telemetry?
8. Why does the ratio of deblended to unblended epoch $V_R$ precision remain roughly constant across heliotropic spin phase even though both curves vary by a factor of 3?

> [!example]- Answers
> 1. Giving the brighter star all 10 AC pixels left the fainter star with 1-2 AC pixels and near-null mixing matrix elements, making the inversion numerically unstable. Symmetric AC truncation keeps the matrix well-conditioned (p. 1).
> 2. $\mathbf{I} = \mathbf{V}\mathbf{W}^{-1}\mathbf{U}^T\mathbf{S}$ and $\mathbf{C}_I = (\mathbf{V}\mathbf{W}^{-1}\mathbf{U}^T)\mathbf{C}_S(\mathbf{V}\mathbf{W}^{-1}\mathbf{U}^T)^T$. Because $\mathbf{W}^{-1}$ contains $1/w_j$, the variance scales as $1/w_j^2$ (standard deviation as $1/w_j$), blowing up as AC peaks approach each other (pp. 2-3).
> 3. Deblending adds zero velocity bias; although each recovered epoch is noisier ($\ge \sqrt{2}$ in flux), recovering $\sim 22\%$-24% more transits adds more total signal than noise to the combined velocity (p. 4, p. 8).
> 4. All-sky, ill-conditioned matrices ($\mathrm{RCN} < 0.5$, close AC peaks) dominate (53% of blends fail). Above $36\,000\ \mathrm{sources\,deg^{-2}}$, unwindowed contaminants within 3 mag (41%) and deleted telemetry windows (92% of the 31% truncated losses) dominate, leaving only 8% of truncated losses to SVD ill-conditioning (pp. 6-7).
> 5. Brighter stars keep 2D windows that are never truncated on-board, and the deblending pipeline operates only on truncated 1D windows. DR4 adds per-transit deblending flags and flags overlapping 2D windows (p. 2, p. 8).
> 6. Precision steadily improves toward the unblended floor as $\Delta\mathrm{mag} \to 3$. Because contaminants must be acquired on-board ($G_\mathrm{RVS} \lesssim 16.2$), targets near $G_\mathrm{RVS}^\mathrm{ext} = 13$ drop out beyond $\Delta\mathrm{mag} \approx 3.2$, which would bias larger $\Delta\mathrm{mag}$ bins toward brighter targets (p. 4).
> 7. AL samples with $\mathrm{RCN} < 0.5$ are masked, and spectra with $>300$ masked samples are discarded. If any overlapping window in a cluster is missing from telemetry, $\mathbf{M}$ cannot be built and the whole cluster is discarded (p. 3).
> 8. Both samples are degraded in the same proportion by the heliotropic solar straylight pattern, while deblending multiplies the noise by a roughly fixed cross-talk factor on top of it (p. 3).

## Linked References
- [[RVS slitless spectrum deblending by SVD, noise amplification, and DR4 per-transit flags]]
- [[05_Spectroscopic_Processing_RVS]]
- [[DPACP-240_Epoch_Spectra_and_Radial_Velocities]]
- [[DPACP-241_RVS_Products]]
- [[DPACP-297_Content_and_Properties]]
- [[DPACP-215_Catalogue_Validation]]
- [[Gaia_DR4_MOC]]
