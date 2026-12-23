---
layout: "default"
title: "DPACP-212 Star Clusters"
---
# DPACP-212 Star Clusters

## Metadata
- **Authors:** Gaia Collaboration, A. Castro-Ginard, S. Moreira, E. Poggio, D. Almeida, M. Weiler, I. N. Kallimanis, E. Pancino, C. Soubiran, R. Blomme, M. A. Barstow, et al.
- **Title:** Gaia Data Release 4: Star clusters. Detection, dynamics, and stellar variability
- **Journal:** A&A, Gaia DR4 special issue (manuscript no. output, dated November 11, 2026)
- **Status:** Proofs / submitted (received/accepted dates left blank on p. 2 of this version).
- **PDF:** DR4-DPACP-212-star-clusters.pdf

> **Source check (2026-12-02, pass 2).** Read all main sections pp. 2-21 (Abstract, Sect. 1 Introduction, Sect. 2 Anti-centre search, Sect. 3 pyUPMASK + LOWESS membership, Sect. 4 Mean cluster astrometry and RVs, Sect. 5 Internal kinematics, Sect. 6 Galactic ridges and metallicity gradient, Sect. 7 Bayesian isochrones and white dwarfs, Sect. 8 RV cleaning and H$\alpha$ epoch-spectra variability, Sect. 9 Globular clusters, Sect. 10 Summary) and Appendices A-B (pp. 25-29, Tables A.1-A.9 and Eq. B.1). All counts, equations, table columns, and caveats come directly from the PDF.

## Executive Summary
DPACP-212 uses [[Open clusters]] (OCs) and [[Globular Clusters]] (GCs) as a benchmark across nearly every Gaia DR4 product: 66-month astrometry, deeper RVS radial velocities, GSP-Spec chemistry, multi-band XP photometry, epoch BP/RP spectra, variability/NSS tables, and crowded-field 2D SkyMapper imaging. In the Galactic anti-centre, DR4 astrometry (with member proper motions and parallaxes 3 and 2.5 times more concentrated than in DR3) recovers **50** OCs missed by the DR3 census of Hunt & Reffert (2024): **39** literature re-detections and **11** new clusters (`GaiaDR4_OC_1` to `GaiaDR4_OC_11`) (p. 2, p. 5). A two-phase `pyUPMASK` pipeline with LOWESS photometric cleaning delivers homogeneous memberships for **3 336** known OCs, **131** GCs, and the 50 new OCs (released in the archive under performance verification) (p. 9, p. 20). Velocity-field reconstruction confirms unambiguous rotation in `NGC_7654` and expansion in `NGC_6811`; 6D OC kinematics reveal sign-alternating $V_R$ ridges in $V_\phi$-$R$ for the first time with clusters; GSP-Spec gives a low-scatter radial metallicity gradient across **2 199** clusters; RP epoch spectra reveal **89** H$\alpha$-variable stars; and in GCs, RV membership more than doubles while confirmed variable stars jump from ~3 000 to nearly **70 000** (p. 2, pp. 18-20).

## 1. Anti-Centre Search and Completeness (Sect. 2)
The Galactic anti-centre ($\ell \in (140^\circ, 240^\circ)$, $b \in (-10^\circ, 10^\circ)$) is chosen because lower dust extinction and lower field density let DR4's astrometric precision gains translate directly into new detections, whereas the Galactic centre remains extinction- and crowding-limited (p. 4).

- **Input selection**: `gaia_source` stars with valid $G$, $G_{\rm BP}$, $G_{\rm RP}$, positive parallax, and $G \le 20$ mag (2 mag deeper than the $G \le 18$ DR3 search of Castro-Ginard et al. 2022), with no extra astrometric quality filter to avoid dropping unresolved binaries. Total: **50 377 752** sources (p. 4).
- **Pipeline (`OCfinder`)**: Tiles the sky in overlapping $L \times L$ cells ($L \in [10, 15]$ deg, offset by $L/3$ and $2L/3$) and runs DBSCAN in standardised 5D space $(\ell, b, \varpi, \mu_{\alpha^\ast}, \mu_\delta)$ across $\mathrm{minPts} \in [8, 16]$, setting $\varepsilon$ automatically per cell by comparing the $k$th-nearest-neighbour distance distribution ($k = \mathrm{minPts}-1$) to a field-only simulation. Yield: **1 616** candidates (p. 4).
- **Validation and cross-match**: Matching within $0.5^\circ$ and $2\sigma$ in $(\varpi, \mu_{\alpha^\ast}, \mu_\delta)$, or $\ge 50\%$ symmetric member overlap, identifies **826** known Hunt & Reffert (2024) clusters (54% of all 1 517 HR24 objects in the footprint; rising to 60% of 989 quality-filtered HR24 objects and 71% of 813 objects with reliable DR4 memberships) (p. 4).
- **50 new OCs relative to HR24**: Visual inspection of the remaining 790 candidates via a multi-author web app (no DR4 neural network classifier exists yet) validates **50** real OCs. Cross-matching with the Unified Cluster Catalogue (UCC, >18 000 entries) matches **39** literature re-detections (27 CWNU clusters from He et al. 2023; 8 reported in multiple studies including `Ruprecht_4`), leaving **11** brand-new OCs (`GaiaDR4_OC_1` through `GaiaDR4_OC_11`) (p. 5).
- **Astrometric concentration gain**: Across the 50 OCs, DR4 member proper-motion dispersion shrinks by an average factor of **3** (range 1 to 5.3) and parallax dispersion by **2.5** (range 1.1 to 5) relative to the exact same `source_id`s in DR3 (p. 5).
- **Indicative distances and ages (48 reliable fits)**: Heliocentric distances span $1.9$-$10.7$ kpc (mean 4.3 kpc), ages span $\log t \in [7, 9.6]$ (mean $\approx 8.7$), 31/48 (65%) have $\log t \ge 8.5$, and mean age nearly doubles from the near half to the far half (385 vs. 762 Myr), consistent with the outer-disc old-cluster excess of Hunt et al. (2025). Only 7 exceed $\log t = 9$, showing the $>1$ Gyr detectability drop still persists (p. 5).

![gdr4 p212 anticentre oc](../../../assets/images/gdr4_p212_anticentre_oc.png)
*Fig. 1 of DPACP-212, p. 6. Re-detected `CWNU_3282` (top) and newly discovered `GaiaDR4_OC_1` (bottom) in sky position, proper motion, parallax vs. $G$, and CMD. Blue points (DR4) are far more concentrated in proper motion and parallax than the exact same stars in DR3 (orange) over the field (grey).*

## 2. Two-Phase `pyUPMASK` Membership and Photometric Cleaning (Sect. 3)
Memberships are redetermined homogeneously for quality-filtered HR24 OCs, 131 Vasiliev & Baumgardt (2021) GCs, and the 50 anti-centre OCs, yielding **3 336** clusters with final membership lists (p. 5, p. 9).

### 2.1 `phase_0` (`pyUPMASK` Setup, Sect. 3.1)
- Local search box: $2 r_{\rm tot}$ (or $5\sigma$ spatial window) and $5\sigma$ (expanded to $10\sigma$ when too tight) in $(\mu_{\alpha^\ast}, \mu_\delta, \varpi)$; magnitude limit $G \le 20$ for OCs (no limit for GCs).
- **25 independent realisations**, resampling $(\mu_{\alpha^\ast}, \mu_\delta, \varpi)$ from Gaussian errors. In each iteration, a scikit-learn `GaussianMixture` (GMM) partitions the astrometric space into $N_{\rm components} = N_{\rm input} // N_{\rm membs}$ groups (Eq. 1, p. 6), with $N_{\rm membs} = 15$ for OCs and $10$ or $7$ for dense GCs. Each group undergoes an orthographic sky-concentration spatial veto until convergence. The survival fraction across 25 runs is `probs_final_0` (p. 6).

### 2.2 `phase_1` (BIC Substructure Cleaning, Sect. 3.2)
To remove residual field contamination or overlapping neighbouring clusters without manual $N_{\rm membs}$ tuning, GMMs with varying component counts are fitted to the surviving `phase_0` stars and selected via BIC. If $>1$ component is preferred, each component centroid is compared to the catalogued cluster parameters across $(x, y, \mu_{\alpha^\ast}, \mu_\delta, \varpi)$ (Eqs. 2-3, p. 7):
$$Z_x = \frac{x_{\rm centroid} - x_{\rm catalogued}}{s_x}, \qquad D = \left(\sum_x Z_x^2\right)^{1/2}$$
Components with $D > 2$ are removed (applied to component centroids, not individual stars) and cleaning resumes, yielding `probs_final_1`.

### 2.3 LOWESS Photometric Cleaning and Recommended Cuts (Sect. 3.3-3.5)
A model-independent LOWESS regression is fitted to the $(G - G_{\rm RP})$ vs. $(G_{\rm BP} - G_{\rm RP})$ colour-colour diagram (CCD) in overlapping 0.25 mag windows (step 0.1 mag, $\ge 5$ stars/window). Stars more than $5\sigma$ (combining intrinsic width + photometric errors) or $>0.5$ mag from the local curve are iteratively flagged in `is_removed_lowess` (not deleted). Because it uses the CCD rather than an isochrone, it preserves blue stragglers and white dwarfs (p. 7).

- **General recommended selection** (Eq. 4, p. 7; keeps valid astrometric members with `NaN` photometry):
  `probs_final_1 > 0.5 AND is_removed_lowess != True`
- **Strict complete-photometry selection** (Eq. 5, p. 7):
  `probs_final_1 > 0.5 AND is_removed_lowess = False`
- **Jaccard similarity diagnostic** (Eq. 6, p. 8, stored in Table A.2): $J = \lvert M_0 \cap M_1\rvert / \lvert M_0 \cup M_1\rvert$ for $p > 0.5$. High $J \gtrsim 0.8$ means `phase_0` and `phase_1` agree; low $J$ warns that `phase_0` contained a neighbouring cluster or strong contamination.
- **Caveats (Sect. 3.5)**: In very crowded clusters (e.g. `IC_1311`, Fig. 4), blending broadens the CCD beyond formal photometric errors, so `is_removed_lowess` can reject genuine astrometric members. Also, the spatial veto loses reliability for sparse clusters with $< 30$ candidate members (p. 8).

## 3. Mean Cluster Parallax, Proper Motions, and Radial Velocities (Sect. 4 & Appendix A)
Mean parameters are released for the HR24 cluster census in Table A.2, tagged by `membership_source = 'pyupmask_dr4'` (redetermined here) or `'hunt_xmatched_dr4'` (original HR23 members cross-matched to DR4) (p. 10).

- **Joint astrometry $(\varpi, \mu_{\alpha^\ast}, \mu_\delta)$**: Maximum-likelihood 3D Gaussian population mean using full per-star astrometric covariance matrices, after subtracting `tentative_parallax_bias` (retaining a median 95% of members, minimum 81%) and applying $5\sigma$ MAD clipping. Reported standard deviations are observed member spreads, *not* deconvolved intrinsic velocity dispersions (p. 10).
- **Parallax systematic error floor**: Tabulated parallax errors are formal random errors only. Spatially correlated parallax systematics act as a common cluster offset that does not average down with $N$ (see also [[DPACP-294_Geometry_of_the_LMC]]). Comparing against Lindegren et al. (2026) full covariance propagation shows the formal random error underestimates the true cluster parallax uncertainty by **1.6x** at $\lvert\beta\rvert > 45^\circ$ and **2.2x** at $\lvert\beta\rvert < 45^\circ$ (p. 10).
- **Cluster RV**: Computed separately from stars with `radial_velocity_origin = 'all_source_rvs'`, after $3\sigma$ MAD clipping, via a 5-fold cross-validated kernel density estimate (KDE). Uncertainty is the standard deviation of the KDE peak across **1 000** bootstrap realisations with Gaussian RV resampling (p. 10).

## 4. Open Cluster Internal Kinematics (Sect. 5)
Using members with `probs_final_1 > 0.5`, $G < 19$ mag, $5\sigma$ PM and $3\sigma$ RV MAD clipping, the pipeline applies a perspective correction (van Leeuwen 2009), removes bulk cluster motion, projects onto the orthographic tangent plane, and reconstructs the smooth 2D velocity field with a **Gaussian Process regressor** (radial basis function kernel, length scale optimised via log-marginal likelihood with 100 restarts). The field is decomposed into angular ($V_\theta$) and radial ($V_\rho$) components smoothed with LOWESS ($f = 0.5$, linear local fit) (pp. 10-11).

- **`NGC_7654` (Fig. 5)**: Unambiguous face-on rotation ($V_\theta > 0$) and weak contraction ($V_\rho < 0$) in DR4, whereas DR3 showed only a distorted hint.
- **`NGC_6811` (Fig. 6)**: Clear radial expansion ($V_\rho > 0$) with flat $V_\theta \approx 0$ in DR4, completely absent when run with HR24 DR3 memberships. Both the DR4 astrometry *and* the new DR4 memberships are required (pp. 11-12).

![gdr4 p212 ngc7654 rotation](../../../assets/images/gdr4_p212_ngc7654_rotation.png)
*Fig. 5 of DPACP-212, p. 12. `NGC_7654` with DR3 (top) and DR4 (bottom): reconstructed velocity field, angular velocity $V_\theta$, and radial velocity $V_\rho$ vs. radius. The DR4 rotation curve is tight and clearly non-zero.*

## 5. Population Kinematics and Radial Metallicity Gradient (Sect. 6 & Appendix B)

### 5.1 Kinematic Ridges and Streaming Motions (Sect. 6.1)
Selecting OCs (plus HR24 moving groups) with $\ge 5$ members having 6D phase-space information yields **4 119** clusters (note: Sect. 10, p. 20 quotes **3 650** OCs; check which subsample applies). Smoothing $V_R$ in $(R, V_\phi)$ with a bivariate Epanechnikov kernel ($h_R = 300$ pc, $h_{V_\phi} = 3\,{\rm km\,s}^{-1}$, Eq. B.1, p. 29):
$$V_R(R, V_\phi) = \frac{\sum_{i=1}^N V_{R,i} K\!\left(\frac{R - R_i}{h_R}\right) K\!\left(\frac{V_\phi - V_{\phi,i}}{h_{V_\phi}}\right)}{\sum_{i=1}^N K\!\left(\frac{R - R_i}{h_R}\right) K\!\left(\frac{V_\phi - V_{\phi,i}}{h_{V_\phi}}\right)}$$
reveals for the **first time in OCs** a clear sign-alternating $V_R$ ridge pattern aligning with field-star diagonal ridges of Ramos et al. (2018): Hyades and Arcturus show positive $V_R$, Sirius shows negative $V_R$, and $V_R$ oscillates systematically with both $R$ and angular momentum $L_Z = R V_\phi$ (Figs. 7-8, pp. 11, 13).

![gdr4 p212 vphi r ridges](../../../assets/images/gdr4_p212_vphi_r_ridges.png)
*Fig. 7 of DPACP-212, p. 13. Bivariate-smoothed mean Galactocentric radial velocity $V_R$ of OCs in the $V_\phi$ vs. $R$ plane overlaid with field-star diagonal ridges (black lines), showing the alternating $V_R$ sign across ridges.*

### 5.2 Radial Metallicity Gradient (Sect. 6.2)
Using calibrated GSP-Spec metallicities (`mh_gspspec_calib` in `ap_rvs`, see [[DPACP-265_GSP-Spec]] and [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]]) with the high-quality GSP-Spec criteria and iterative $3\sigma$ clipping per cluster gives median `[M/H]` for **2 199** clusters (Table A.3) (p. 13). The radial gradient shows markedly lower intrinsic scatter than DR3 studies and exhibits two regimes (steeper in the inner disc, shallower in the outer disc, breaking near the solar circle); quantitative modelling is left to future work.

![gdr4 p212 metallicity gradient](../../../assets/images/gdr4_p212_metallicity_gradient.png)
*Fig. 9 of DPACP-212, p. 13. GSP-Spec `[M/H]` of 2 199 OCs vs. Galactocentric radius with Gaussian-smoothed running median and 16th-84th percentiles in 0.25 kpc bins.*

## 6. Bayesian Isochrone Ages and Cluster White Dwarfs (Sect. 7)
Using the approximate Bayesian surrogate-likelihood method of Kallimanis et al. (2026), fundamental parameters ($\log t$, $A_V$, $\mu_0$, `[M/H]`) are fitted simultaneously to Gaia $(G, G_{\rm BP}, G_{\rm RP})$ and synthetic SDSS $(i, g-z)$ from DR4 XP spectra against **PARSEC 1.2S** isochrones with the Fitzpatrick et al. (2019) $A_0$ extinction law (see [[Isochrones and isochrone fitting]] and [[Monochromatic extinction A0 versus band extinctions AV and AG in Gaia DR4]]) (p. 14).

- **Priors**: WD-hosting OCs use Gaia parallax distance priors + GSP-Spec `[M/H]` priors; the 50 anti-centre OCs (Table A.7) use parallax priors, a broad sub-solar `[M/H] < 0` prior, and Wang et al. (2025) $A_V$ priors.
- **Cluster white dwarf census (Sect. 7.2)**: Selecting from the WD HRD region with `probs_final_1 > 0.5` yields **53 WDs in 22 OCs** with `is_removed_lowess = False` (or **71 WDs in 28 OCs** without the LOWESS cut), recovering all 11 WDs in Praesepe (`NGC_2632`) and 7/10 core WDs in the Hyades (`Melotte_25`) (p. 14).
- **Independent WD cooling ages**: For WDs with $M > 0.45\,M_\odot$ (single-star evolution, present in **8** of the 28 OCs), `wdwarfdate` combines Montreal cooling tracks + Cummings et al. (2018) IFMR with DR3 XP $(T_{\rm eff}, \log g)$ (Tables A.5-A.6). Isochrone and WD cooling ages agree within $3\sigma$ for most clusters; the only two tensions (`RSG_5`, `Theia_517`) each rely on a single WD, and the internal spread among Praesepe's WDs shows single-WD formal errors underestimate the true log-age uncertainty (pp. 14-15).

![gdr4 p212 wd isochrones](../../../assets/images/gdr4_p212_wd_isochrones.png)
*Fig. 11 of DPACP-212, p. 15. Bayesian multi-band isochrone fits for Praesepe (`NGC 2632`, $\log t = 8.84 \pm 0.02$) and the Hyades (`Melotte 25`, $\log t = 8.92^{+0.07}_{-0.09}$), with cluster WDs marked as stars.*

## 7. Stellar Variability in Open Clusters (Sect. 8)

### 7.1 Cleaning Cluster RVs Using Variability and NSS Tables (Sect. 8.1)
Before computing cluster RVs, stars appearing in **15** DR4 RV-relevant variability/binarity tables (and their `_supp` tables) are excluded: `nss_acceleration_astro(_supp)`, `nss_masses(_supp)`, `nss_multiple_orbits(_supp)`, `nss_non_linear_spectro`, `nss_two_body_orbit(_supp)` (SB types), `rvs_two_body_orbit`, `vari_cepheid`, `vari_eclipsing_binary` (positive `frequency_rv_consistency_flag`), `vari_long_period_variable` (with `frequency_rv_consistency_flag`), `vari_rotation_modulation` (with `rv_period`), and `vari_rrlyrae` (p. 15, p. 29, Tables A.8-A.9).
- Tested on **180** clusters ($\ge 50$ high-confidence members, $\ge 50\%$ with RVs). Most individual criteria exclude $\le 10\%$ of members per cluster (`nss_masses` can exclude more; `nss_two_body_orbit` and `rvs_two_body_orbit` give very similar exclusion histograms).
- Checking $\lvert z\rvert = \lvert{\rm RV}_i - {\rm RV}_{\rm cl}\rvert / \sqrt{\sigma_{ {\rm RV},i}^2 + \sigma_{ {\rm RV,cl}}^2} > 3$ shows the inconsistent-RV fraction peaks near 10% and drops modestly after cleaning (Figs. 12-14, p. 16).

### 7.2 H$\alpha$ Variability from RP Epoch Spectra (Sect. 8.2)
Each DR4 RP epoch spectrum has 60 flux samples (~3 across H$\alpha$) whose response and LSF vary by field of view, CCD row, and gate. After aligning to reference (fov 1, row 4, no gate), H$\alpha$ sits at pseudo-wavelength $\mathrm{pwl} = 15.74 \pm 0.05$ (vs. $15.89$ in mean spectra) (pp. 16-17).
- **Curvature proxy $\varrho$**: Fit a quadratic polynomial to the 4-5 points around $\mathrm{pwl} = 15.74$ and take $\varrho = c_2 / c_0$ (positive = concave/absorption, negative = convex/emission). Compute the Stetson (1996) variability index for stars with $\ge 40$ epochs (using the scatter of the first 20 epochs as uncertainty), select $\lvert\text{Stetson}\rvert > 0.3$, reject $10\times$ MAD outliers, verify correlation with $G/G_{\rm BP}/G_{\rm RP}$ light curves, and run a null test shifted by $+3$ pwl units.
- **Yield**: **89** H$\alpha$-variable cluster members (flagged in Table A.1), highlighted by `Gaia DR4 188427538197690496` (`HD 277593`, in 10-31 Myr OC `CWNU_1145` at $d \approx 1$ kpc), which brightened, reddened, and transitioned from weak H$\alpha$ absorption to clear H$\alpha$ emission around June 2015, consistent with a Be-star disc decretion outburst (Figs. 15-16, pp. 17-18).

![gdr4 p212 halpha var](../../../assets/images/gdr4_p212_halpha_var.png)
*Fig. 15 of DPACP-212, p. 18. $G$ light curve, $G_{\rm BP}-G_{\rm RP}$ colour, and H$\alpha$ curvature proxy $\varrho$ for `HD 277593` (`188427538197690496`) in `CWNU_1145`, showing a Be-star disc-decretion brightening, reddening, and transition to negative $\varrho$ (emission).*

## 8. Globular Clusters (Sect. 9)
Running `pyUPMASK` on 131 Vasiliev & Baumgardt (2021) GCs (~2M stars, ~400 000 members with $p > 0.7$) showcases four dramatic DR4 leaps (pp. 17-20):

| Metric / Product | Gaia DR3 | Gaia DR4 | Notes |
|---|---|---|---|
| `NGC_3201` RV depth & count (Fig. 17) | $G \lesssim 15$ mag; **6 069** members | $G \lesssim 17$ mag; **16 812** members | Almost 2 mag deeper, >2.7x members, smaller RV errors |
| GC mean RV vs. literature (Fig. 18) | N/A | $+0.16 \pm 1.63\,{\rm km\,s}^{-1}$ (Baumgardt & Hilker); $+1.13 \pm 3.80$ (Harris) | Star-by-star median diff $0.12\,{\rm km\,s}^{-1}$ |
| Confirmed GC variables (`ipd_frac_multi_peak <= 10`, `phot_variable_flag = VARIABLE`) | **~3 000** (91 in `M_4`) | **~70 000** (>1 000 in `M_4`, Fig. 19) | Includes ~3 000 LPVs, ~1 700 RR Lyrae; no RUWE cut applied |
| $\omega$ Cen source count (1 deg$^2$ / inner $15'$, Fig. 20) | 401 659 / 196 456 | **921 767** / **694 928** | Crowded-field 2D SkyMapper pipeline (5 GCs: $\omega$ Cen, 47 Tuc, M 4, M 22, NGC 4372) + SEAPipe + NSS |

![gdr4 p212 ngc3201 rv](../../../assets/images/gdr4_p212_ngc3201_rv.png)
*Fig. 17 of DPACP-212, p. 19. `NGC_3201` members ($p > 0.7$) in DR3 (grey) vs. DR4 (orange): tighter proper motions (left), more self-consistent bright-star parallaxes (middle), and RVs reaching ~2 mag fainter with smaller errors (right).*

![gdr4 p212 omegacen core](../../../assets/images/gdr4_p212_omegacen_core.png)
*Fig. 20 of DPACP-212, p. 20. Sky density in the inner $15'$ of $\omega$ Cen in DR3 (196 456 sources) vs. DR4 (694 928 sources), recovering the main sequence ($G \gtrsim 17.5$) in the crowded core.*

## 9. Comparison with Gaia DR3
- **Astrometry**: 3x tighter proper motions and 2.5x tighter parallaxes in anti-centre OCs; enables $G \le 20$ blind search (2 mag deeper than DR3) and unambiguous internal rotation/expansion detections.
- **Spectroscopy**: RVs reach ~2 mag fainter in GCs (>2x members); GSP-Spec yields a low-scatter radial metallicity gradient across 2 199 OCs; first 6D OC detection of $V_\phi$-$R$ radial-velocity ridges.
- **Time domain and crowding**: New RP epoch spectra detect 89 H$\alpha$-variable OC members; GC variables grow >20x (~3 000 to ~70 000); 2D SkyMapper crowded-field imaging doubles source counts in $\omega$ Cen.

## 10. Using It

### ADQL: High-quality GSP-Spec cluster metallicities and GC variable selection (untested)
```sql
-- Selecting DR4 variable stars in a GC following Sect. 9 (no RUWE cut)
SELECT g.source_id, g.ra, g.dec, g.phot_g_mean_mag,
       g.phot_variable_flag, g.phot_variable_best_class
FROM gaiadr4.gaia_source AS g
WHERE g.ipd_frac_multi_peak <= 10
  AND g.phot_variable_flag = 'VARIABLE'
  AND g.source_id IN ( /* join with DPACP-212 Table A.1 where probs_final_1 > 0.7 */ );
```

### Python: Applying DPACP-212 recommended membership & parallax error inflation (untested)
```python
# Recommended membership cuts (Eqs. 4-5, p. 7)
clean_astrom = df[(df["probs_final_1"] > 0.5) & (df["is_removed_lowess"] != True)]
clean_phot   = df[(df["probs_final_1"] > 0.5) & (df["is_removed_lowess"] == False)]

# Inflate formal random cluster parallax error by Lindegren et al. (2026) factor (Sect. 4, p. 10)
factor = np.where(np.abs(ecl_lat_deg) > 45.0, 1.6, 2.2)
sigma_plx_total = df["sigma_plx_formal"] * factor
```

## 11. Caveats and Known Limitations
- **LOWESS crowding bias**: In dense/crowded clusters (e.g. `IC_1311`), blending widens the CCD and causes `is_removed_lowess` to flag genuine astrometric members (pp. 8-9).
- **Sparse clusters**: The `pyUPMASK` spatial veto becomes uncertain below ~30 candidate members (p. 8).
- **Underestimated cluster parallax errors**: Table A.2 lists formal random errors only, underestimating total parallax uncertainty by 1.6x ($\lvert\beta\rvert > 45^\circ$) to 2.2x ($\lvert\beta\rvert < 45^\circ$) (p. 10).
- **Observed vs. intrinsic dispersions**: Table A.2 standard deviations include measurement errors and overestimate intrinsic cluster velocity dispersions (p. 10).
- **RUWE not calibrated for DR4 binarity**: Sect. 9 avoids cutting on RUWE because DR2/DR3 binary RUWE thresholds do not transfer directly to DR4's 66-month baseline (see [[RUWE in Gaia DR4, renormalised for six parameters, null for NSS solutions, with astrometric_gof_al as the better fit statistic]]) (p. 18).
- **Old-cluster detectability drop**: Detectability above $\log t = 9$ still drops in the anti-centre; the 48-cluster age/distance trends are indicative only (p. 5, p. 20).
- **Sample-size count mismatch**: Check: Sect. 6.1 (p. 11) and Abstract (p. 2) state **4 119** OCs with $\ge 5$ 6D members for the $V_\phi$-$R$ ridge analysis, whereas Sect. 10 (p. 20) quotes **3 650** OCs.

## 12. Relevance for a Thesis
For an exoplanet and astrometry thesis, DPACP-212 provides three direct tools:
1. **Precision host-star ages**: Cross-matching DR4 exoplanet candidates (`nss_two_body_orbit`, `nss_masses`) against DPACP-212's Table A.1 (`probs_final_1 > 0.5`) assigns cluster isochrone ages and GSP-Spec metallicities that are far tighter than single-star FLAME ages (critical for mass-age-luminosity direct-imaging forecasts and testing [[Wide-orbit giant planet frequency from direct imaging falls with stellar age and cluster richness]]).
2. **Cluster parallax error budgets**: When using a cluster parallax as a distance prior for a planet host, inflate the formal Table A.2 error by 1.6x ($\lvert\beta\rvert > 45^\circ$) or 2.2x ($\lvert\beta\rvert < 45^\circ$) for angular covariance.
3. **RV-cleaning template**: Sect. 8.1's 15-table NSS + `vari_*` exclusion list is a ready-made blueprint for removing binary/variable contaminants from any DR4 RV sample.

## Points to Remember
- Anti-centre `OCfinder` search down to $G \le 20$ finds 50 OCs missed by HR24 (39 UCC re-detections + 11 new `GaiaDR4_OC_1..11`).
- DR4 member proper motions and parallaxes are on average 3x and 2.5x more concentrated than DR3 for the same stars.
- Two-phase `pyUPMASK` (`probs_final_0`, `probs_final_1`) + model-free CCD LOWESS (`is_removed_lowess`) produces homogeneous memberships for 3 336 OCs, 131 GCs, and 50 new OCs.
- Recommended default cut: `probs_final_1 > 0.5` and `is_removed_lowess != True` (skip LOWESS in crowded clusters when completeness matters).
- Cluster parallax formal random errors underestimate total uncertainty by 1.6x at $\lvert\beta\rvert > 45^\circ$ and 2.2x at $\lvert\beta\rvert < 45^\circ$ due to spatial covariance.
- Gaussian Process velocity-field reconstruction turns DR3 hints into clear rotation (`NGC_7654`) and expansion (`NGC_6811`) only when combining DR4 astrometry *and* DR4 memberships.
- OCs reveal sign-alternating $V_R$ ridges in $V_\phi$-$R$ matching field-star ridges (Hyades, Sirius, Arcturus) for the first time.
- GSP-Spec `mh_gspspec_calib` gives a low-scatter two-regime radial metallicity gradient across 2 199 clusters.
- Bayesian multi-band (Gaia + synthetic SDSS XP) PARSEC 1.2S isochrone ages agree within $3\sigma$ with independent WD cooling ages for most WD-hosting OCs.
- RP epoch spectra reveal 89 H$\alpha$-variable OC members via quadratic curvature $\varrho$ and Stetson index $>0.3$, including a Be-star disc decretion outburst in `CWNU_1145`.
- In GCs, RVs reach ~2 mag fainter (>2x members in `NGC_3201`), confirmed variables grow from ~3 000 to ~70 000, and 2D SkyMapper imaging more than doubles $\omega$ Cen source counts (401 659 to 921 767 in 1 deg$^2$).

## Questions to Check Yourself
1. Why was the Galactic anti-centre chosen for the DR4 blind cluster search, and by how much did astrometric concentration improve over DR3?
2. What is the difference between `phase_0` (`probs_final_0`) and `phase_1` (`probs_final_1`) in the modified `pyUPMASK` pipeline, and what does a low Jaccard similarity $J$ tell you?
3. Why does the photometric cleaning use a LOWESS fit to the CCD rather than an isochrone, and when can it fail?
4. Why are Table A.2 cluster parallax uncertainties underestimated, and by what factors?
5. What two ingredients together make the rotation in `NGC_7654` and expansion in `NGC_6811` unambiguous in DR4?
6. Which DR4 table and column give the cluster metallicities for the 2 199-cluster radial gradient?
7. How do white dwarf cooling ages independently test the Bayesian isochrone ages, and why are `RSG_5` and `Theia_517` not considered real discrepancies?
8. How does Sect. 8.2 measure H$\alpha$ variability from 60-sample low-resolution RP epoch spectra?
9. Why did the GC variable-star analysis avoid cutting on RUWE?
10. What drove the >2x increase in $\omega$ Cen source counts (and 3.5x in the inner $15'$) between DR3 and DR4?

> [!example]- Answers
> 1. Lower extinction and background density let astrometric precision gains drive detectability directly (unlike the extinction/crowding-limited Galactic centre); member PMs and parallaxes are on average 3x and 2.5x more concentrated than in DR3 (pp. 4-5).
> 2. `phase_0` runs standard iterative GMM + spatial veto; `phase_1` fits multi-component GMMs via BIC to `phase_0` survivors and removes components whose centroid offset $D > 2$ from the cluster. Low $J$ means `phase_1` removed substantial contamination or a neighbouring cluster, so `phase_0` should be used with caution (pp. 6-8).
> 3. A CCD LOWESS fit is model-free and preserves blue stragglers and WDs; however, in crowded clusters (e.g. `IC_1311`) blending widens the CCD beyond formal errors and causes genuine astrometric members to be flagged (pp. 7-8).
> 4. Table A.2 reports formal random errors only, ignoring spatially correlated parallax systematics that do not average down with $N$; total error is underestimated by 1.6x at $\lvert\beta\rvert > 45^\circ$ and 2.2x at $\lvert\beta\rvert < 45^\circ$ (p. 10).
> 5. Both the improved DR4 proper motions *and* the newly derived DR4 memberships; using HR24 DR3 memberships weakens `NGC_7654` rotation and erases `NGC_6811` expansion (p. 11).
> 6. `mh_gspspec_calib` in `ap_rvs` using the high-quality GSP-Spec criteria and $3\sigma$ iterative clipping (p. 13).
> 7. Total age = cooling time (Montreal tracks) + progenitor lifetime (from WD mass via Cummings 2018 IFMR) using `wdwarfdate` on $M > 0.45\,M_\odot$ WDs. Both discrepant clusters rest on a single WD, and Praesepe's internal WD age spread shows single-WD formal errors are underestimated (pp. 14-15).
> 8. Aligns RP epochs to fov 1 / row 4 / no gate, fits a quadratic to 4-5 points around H$\alpha$ ($\mathrm{pwl} = 15.74$), tracks curvature-to-continuum ratio $\varrho = c_2/c_0$ via Stetson index ($\lvert\text{Stetson}\rvert > 0.3$, $\ge 40$ epochs), and verifies correlation with $G/G_{\rm BP}/G_{\rm RP}$ light curves plus a $+3$ pwl null test (pp. 16-17).
> 9. Because DR2/DR3 binary RUWE thresholds depend on the mission baseline and have not yet been calibrated for DR4, and cutting on RUWE would penalise binary variables (p. 18).
> 10. Integration of the dedicated crowded-field 2D SkyMapper imaging pipeline (for 5 GCs including $\omega$ Cen), alongside SEAPipe and NSS solutions, recovering main-sequence stars fainter than $G \sim 17.5$ in the core (pp. 19-20).

## Linked References
- [[Gaia_DR4_MOC]]
- [[Open clusters]]
- [[Globular Clusters]]
- [[Isochrones and isochrone fitting]]
- [[Cluster binary fraction methods]]
- [[DPACP-265_GSP-Spec]]
- [[DPACP-294_Geometry_of_the_LMC]]
- [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]]
- [[Monochromatic extinction A0 versus band extinctions AV and AG in Gaia DR4]]
- [[RUWE in Gaia DR4, renormalised for six parameters, null for NSS solutions, with astrometric_gof_al as the better fit statistic]]
- [[Wide-orbit giant planet frequency from direct imaging falls with stellar age and cluster richness]]
- [[Two-phase pyUPMASK cluster membership and LOWESS CCD cleaning in Gaia DR4]]
- [[Gaia DR4 parallax angular covariance floor and visibility_periods_used cut]]
