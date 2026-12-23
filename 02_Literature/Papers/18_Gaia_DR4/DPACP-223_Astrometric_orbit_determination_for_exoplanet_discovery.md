---
layout: "default"
title: "DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery"
---
# DPACP-223 Astrometric Orbit Determination for Exoplanet Discovery

## Metadata
- **Authors**: J. Sahlmann, J.-B. Delisle, B. Holl, D. Ségransan, A. Sozzetti, M. Pinamonti, D. Barbato, A. Barbieri, C. Cantero, M. Chritin, P. Giacobbe, M. G. Lattanzi, E. Licata, F. Arenou, A. Barbier, P. Gavras, G. Gracia-Abril, N. Leclerc, D. Mohamed, A. Polidoro, J. Portell, W. Roux, G. Sadowski, and D. Teyssier (25 authors).
- **Journal / ID**: Astronomy & Astrophysics, Gaia DR4 special issue, manuscript `output` (DPACP-223), dated 18 November 2026.
- **Status**: Accepted (received 24 September 2026; accepted 7 November 2026).
- **PDF**: DR4-DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery.pdf

> **Source check (2026-12-02, pass 2).** Read pages 1-19 (entire main text Sects. 1-7 and Appendix A: Figs. A.1-A.11, Tables A.1-A.2). All equations, counts, filter thresholds, model definitions, and table/column names come directly from the PDF.

## Executive Summary
DPACP-223 documents the Gaia DR4 astrometric "exoplanet pipeline" (`OrbitalAlternative*` solutions), which processed 66 months of Gaia `epoch_astrometry` for **5 798 902** nearby sources (mostly within 200 pc, $\varpi + \sigma_\varpi > 5$ mas, plus ~20 000 DR3/known-host targets at any distance) (pp. 1-2). Using an analytical linear-periodogram plus local maximum-likelihood method (`kepmodel` adapted to Java) and Bayesian Information Criterion (BIC) model selection across **21 competing models** (incorporating acceleration, jerk, two-Keplerian orbits, and odd scan-angle harmonics, always with a non-linear jitter term $\sigma_{\rm jit}$), the pipeline produced **150 830 published orbital solutions** for **150 059 unique sources** across four archive tables (`nss_two_body_orbit`, `nss_multiple_orbits`, and their `_supp` counterparts) (pp. 4-8). It is the **only** Gaia DR4 astrometric pipeline that fits unresolved triple systems (single-Keplerian plus acceleration/jerk, or two-Keplerian orbits). Roughly 1% of its single-Keplerian solutions (**1 293 sources**) have small astrometric mass functions $f_{m,1} < 10^{-6}\,M_\odot$ compatible with giant exoplanets, and their effective detection threshold sits near $\Delta\chi^2 > 100$ (**74%** of solutions), stricter than pre-release simulation assumptions ($\Delta\chi^2 > 50$) (pp. 9-12).

## 1. Introduction and Comparison with DR3 and Other DR4 Pipelines
Gaia DR3 (34 months of data, Holl et al. 2023b) published the first astrometric orbits of known exoplanet hosts and Gaia's first astrometric planet discoveries (e.g. Gaia-4 b, Stefánsson et al. 2025), but also suffered from four false-positive orbits caused by a software conversion bug (including HIP 66074 / Gaia-3 b) (p. 1, p. 11). In Gaia DR4 (66 months), astrometric binary/exoplanet processing is split across four distinct pipelines (p. 2):

| DR4 Astrometric Pipeline | Reference | Target scope | Algorithm & models | Noise model |
| :-- | :-- | :-- | :-- | :-- |
| **Exoplanet pipeline** (`OrbitalAlternative*`) | DPACP-223 (this paper) | 5 798 902 stars ($\varpi + \sigma_\varpi > 5$ mas + ~20k DR3/known hosts) | Analytical `kepmodel` periodogram + local MLE; 21 models incl. acceleration, jerk, **two-Keplerian**, scan-angle harmonics | Non-linear jitter $\sigma_{\rm jit}$ (no TUWE) |
| **Unresolved binary pipeline** (`Orbital`, `OrbitalPoorlyConstrained`) | [[DPACP-216_Astrometric_Binaries\|DPACP-216]] | ~118 million stars (to 500 pc or $G < 16.5$ mag) | Speed-optimised grid search; single-Keplerian and acceleration models only | TUWE |
| **Resolved binary pipeline** | Dsilva et al. (2026) | Spatially resolved pairs | Relative motion of resolved components | Resolved-pair model |
| **Constrained exoplanet pipeline** (`*ExtRvConstrained`) | Pinamonti et al. (2026) | Several hundred known RV planet hosts | Uses literature RV priors to constrain DR4 epoch astrometry | RV-prior constrained |

Compared with its DR3 predecessor (Holl et al. 2023b), the DR4 exoplanet pipeline adds acceleration/jerk terms, two-Keplerian models, explicit odd scan-angle harmonic models ($w_{H3}, w_{H5}$), BIC model selection, and public release of the underlying `epoch_astrometry` time series (pp. 2-4, p. 11; see [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]]).

## 2. Pipeline Inputs and Pre-Processing
### 2.1 Input target sample
Processing all 2.8 billion Gaia sources was computationally prohibitive and unnecessary for exoplanet astrometry (p. 2). The input list of **5 798 902 unique sources** combines:
- A volume-limited sample within $\sim 200$ pc defined by $\varpi + \sigma_\varpi > 5$ mas from the DR4 core astrometric solution (see [[Gaia DR4 astrometric binary input list, distance and magnitude limited samples instead of a RUWE cut]]).
- ~20 000 sources from the Gaia DR3 exoplanet list (Holl et al. 2023b, Sect. 5.2.1), including known exoplanet hosts at any distance. (Young direct-imaging targets were already contained in the 200 pc sample.)

### 2.2 Input data, filtering, outlier rejection, and FoV combination
All DR4 astrometric NSS pipelines share the same pre-processing of 1D along-scan `centroid_pos_al` measurements from `epoch_astrometry` (reconstructable for any published solution via the `al_ccd_used` boolean field in `nss_epoch_flags` via DataLink) (pp. 2-3):
1. **Along-scan only**: `epoch_astrometry` provides 1D along-scan (AL) centroids only (no across-scan data).
2. **Drop SkyMapper (SM)**: Discard the first of the 10 CCD measurements per field-of-view (FoV) passage (`transit_id`), keeping only AF1-AF9.
3. **Early-mission cut (accidental)**: Data before **29 November 2014** (~127 days since 25 July 2014, ~6% of timespan) were discarded because of slightly elevated early noise during testing. The cut was accidentally left active in operations; **DPACP-223 explicitly recommends community users NOT discard these 127 days** when refitting `epoch_astrometry` (p. 2).
4. **CCD processing flags**: Keep only `ccd_proc_flags` $= 0$ or $8192$ (filtering out saturated/compromised centroids; modified for bright stars in the supplementary run).
5. **Per-transit outlier rejection**: For each `transit_id` with $\ge 5$ valid AF measurements, compute the median and $\sigma_{\rm MAD}$, reject measurements deviating by $> 3\sigma_{\rm MAD}$, and drop the entire `transit_id` if $< 5$ valid AF CCDs remain.
6. **Perspective acceleration correction (Sect. 2.2.2)**: Applied to sources with $\varpi > 5$ mas when an RV estimate is available, *before* combining CCDs. Recorded via `rv_used` (`0, 1, 3`) and `rv_used_in_astrometry` in the archive table (p. 3, p. 19).
7. **FoV weighted-mean combination**: The surviving AF1-AF9 centroids per `transit_id` are combined into a single weighted-mean abscissa and formal error $\sigma_l$. This gives two major advantages: (i) a ~9x reduction in data volume/runtime, and (ii) better statistical behaviour, because averaging masks intra-transit AF correlations (so $\sigma_{\rm jit}$ captures transit-to-transit unmodelled noise) and makes the time series less "clumpy", improving the accuracy of the analytical Baluev (2008) false-alarm probability (FAP) (p. 3).

### 2.2.3 Original run versus supplementary run (`*_supp`)
In the original operational run (completed 19 November 2025, ~32 hours at CNES DPCC Toulouse), a configuration bug allowed bright-star gate-4 `ccd_proc_flags` values (**9024** and **9040** for AF1; **832** for AF2-AF9) on **gate 0** instead of **gate 4** (p. 3, p. 6; see [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]). This accidentally discarded essentially all observations of ~3 400 very bright stars with $G < 5.7$ mag while letting some $G \simeq 11-12$ mag observations through. A **supplementary run** (completed 4 April 2026) fixed the gate-4 flag filter and recovered ~700 orbits for $G < 5.7$ mag stars plus additional $G \simeq 10-13$ mag solutions (Fig. 2), published in `nss_two_body_orbit_supp` and `nss_multiple_orbits_supp` whenever the original table did not already contain a solution of the same `solution_type` for that `source_id` (pp. 7-8).

![gdr4 p223 mag orig supp](../../../assets/images/gdr4_p223_mag_orig_supp.png)
*Fig. 2 of DPACP-223, p. 8. Gaia $G$ magnitude distribution of published exoplanet-pipeline solutions from the original run (black) and supplementary run (blue), showing the recovery of very bright stars ($G < 5.7$ mag) and additional $G \simeq 10-13$ mag solutions.*

## 3. Pipeline Architecture: Models, Algorithms, and Metrics
### 3.1 Astrometric signal components (Eqs. 1-14)
All 21 evaluated models are additive combinations of five linear/non-linear along-scan components $w$ (in mas, relative to reference $(\alpha_0, \delta_0)$ at $T_{\rm ep} = {\rm J2017.5}$, with scan angle $\psi = 0^\circ$ north, $90^\circ$ east) (pp. 3-4):
- **Single-source model** (Eq. 1):
  $$w_{\rm ss} = (\Delta\alpha^\star + \mu_{\alpha^\star} t)\sin\psi + (\Delta\delta + \mu_\delta t)\cos\psi + \varpi f_\varpi$$
- **Acceleration ($w_{A2}$) and jerk ($w_{A3}$) terms** (Eqs. 2-3, orthogonalised with $T_A = 1.5$ Julian yr, $T_B = 2.0$ Julian yr):
  $$w_{A2} = \frac{1}{2}\left[(t - T_{\rm ep})^2 - T_A^2\right](\dot{\mu}_{\alpha^\star}\sin\psi + \dot{\mu}_\delta\cos\psi), \qquad w_{A3} = \frac{1}{6}\left[(t - T_{\rm ep})^2 - T_B^2\right](t - T_{\rm ep})(\ddot{\mu}_{\alpha^\star}\sin\psi + \ddot{\mu}_\delta\cos\psi)$$
- **Keplerian orbit ($w_{K,j}$, $j \in \{1, 2\}$)** (Eqs. 4-12; see [[Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements]]):
  $$w_{K,j} = (B_j X_j + G_j Y_j)\sin\psi + (A_j X_j + F_j Y_j)\cos\psi$$
  with elliptical rectangular coordinates $X_j = \cos E_j - e_j$, $Y_j = \sqrt{1 - e_j^2}\sin E_j$, and Kepler's equation $E_j - e_j \sin E_j = \frac{2\pi}{P_j}(t - T_{0,j})$. During fitting, the three non-linear parameters per Keplerian are frequency $\nu_j = 1/P_j$, eccentricity $e_j$, and mean anomaly at reference epoch $M_{ {\rm ep},j} = 2\pi \nu_j (t_{\rm ep} - T_{0,j})$ for stability at long periods (p. 4).
- **Odd scan-angle harmonics ($w_{H,m}$)** (Eq. 13):
  $$w_{H,m} = \sum_{k=3,\,k\text{ odd}}^{m} (\alpha_k \cos k\psi + \beta_k \sin k\psi)$$
  with $m = 3$ ($w_{H3}$, 2 parameters) or $m = 5$ ($w_{H5}$, 4 parameters), capturing the predictable periodic scan-angle signature of marginally resolved binaries (Holl et al. 2023a) (p. 4).

### 3.2 Complete 21-model set (Table 1 & Table A.1)
Every model includes the non-linear jitter parameter $\sigma_{\rm jit}$ (so `SingleStar` has $5 + 1 = 6$ parameters, `OrbitalAlternative` has $5 + 7 + 1 = 13$, and `OrbitalAlternativeMultiple` has $5 + 14 + 1 = 20$). Only the four `H0` Keplerian models (bolded below) can be exported to the archive (p. 5, p. 15):

| Model family | `H0` (no scan-angle) | `H3` ($+w_{H3}$) | `H5` ($+w_{H3}, w_{H5}$) | Exportable (`H0`)? |
| :-- | :-- | :-- | :-- | :-- |
| SingleStar (`K0A0*`) | `K0A0H0` ($N_p=6$) | `K0A0H3` (8) | `K0A0H5` (10) | No |
| Acceleration (`K0A2*`) | `K0A2H0` (8) | `K0A2H3` (10) | `K0A2H5` (12) | No |
| Jerk (`K0A3*`) | `K0A3H0` (10) | `K0A3H3` (12) | `K0A3H5` (14) | No |
| **OrbitalAlternative (`K1A0*`)** | **`K1A0H0` (13)** | `K1A0H3` (15) | `K1A0H5` (17) | **Yes** (`nss_two_body_orbit`) |
| **OrbitalAlternativeAcceleration (`K1A2*`)** | **`K1A2H0` (15)** | `K1A2H3` (17) | `K1A2H5` (19) | **Yes** (`nss_multiple_orbits`) |
| **OrbitalAlternativeJerk (`K1A3*`)** | **`K1A3H0` (17)** | `K1A3H3` (19) | `K1A3H5` (21) | **Yes** (`nss_multiple_orbits`) |
| **OrbitalAlternativeMultiple (`K2A0*`)** | **`K2A0H0` (20)** | `K2A0H3` (22) | `K2A0H5` (24) | **Yes** (`nss_multiple_orbits`) |

### 3.3-3.5 Algorithms, jitter, likelihood, BIC, and conditional execution
The pipeline runs a Java port of `kepmodel` (Delisle & Ségransan 2022) (pp. 4-6):
1. **Linear periodogram (`Pg1Circ`)**: Fits `K0A0H0` (including $\sigma_{\rm jit}$), then holds $\sigma_{\rm jit}$ fixed and scans **50 000 equidistant frequencies** from $P = 1$ to $50\,000$ d assuming circular orbits, computing normalised $\hat{\chi}^2$ power and analytical Baluev (2008) FAP.
2. **Conditional branching (Fig. A.1)**:
   - `filter1`: Acceleration, jerk, and single-Keplerian branches execute only if ${\rm FAP}_{ {\rm Pg}1} < 0.5$.
   - `filter2`: Two-Keplerian branches (`Pg2Circ`, holding K1 non-linear parameters fixed and dropping acceleration terms) execute only if ${\rm FAP}_{ {\rm Pg}2} < 0.01$ AND $(P_{ {\rm Pg}1} - P_{ {\rm Pg}2})/\max(P_{ {\rm Pg}1}, P_{ {\rm Pg}2}) \ge 0.2$ (preventing two-Keplerian fits with nearly identical periods) (p. 15).
   - **Visibility-period requirement**: A model with $N_{\rm param}$ free parameters is fitted only if the source has at least $N_{\rm vis} \ge N_{\rm param} + 2$ visibility periods (groups of observations separated by $\ge 4$ days) (p. 6).
3. **Analytical initialisation & local MLE**: Starting Keplerian elements come from Fourier decomposition of the fundamental frequency and its first harmonic, refined by local maximum-likelihood optimisation with analytical partial derivatives.

> [!math]- Derivation: Log-likelihood with jitter, BIC model comparison, and $\Delta\chi^2 \simeq 14\,({\rm S/N})^2$
> **1. Variance, $\chi^2$, $\hat{\chi}^2$, log-likelihood, and BIC (Eqs. 15-20, p. 5):**
> Each FoV-combined measurement $l \in \{1, \dots, n\}$ has formal error $\sigma_l$ and total variance $\sigma_{l,{\rm total}}^2 = \sigma_l^2 + \sigma_{\rm jit}^2$. The raw and jitter-inflated chi-squared statistics are
> $$\chi^2 = \sum_{l=1}^n \frac{(O_l - C_l)^2}{\sigma_l^2}, \qquad \hat{\chi}^2 = \sum_{l=1}^n \frac{(O_l - C_l)^2}{\sigma_l^2 + \sigma_{\rm jit}^2}.$$
> Assuming independent Gaussian errors with variance $\sigma_{l,{\rm total}}^2$, the joint likelihood is $\mathcal{L} = \prod_{l=1}^n (2\pi \sigma_{l,{\rm total}}^2)^{-1/2} \exp\!\left[-\frac{(O_l - C_l)^2}{2\sigma_{l,{\rm total}}^2}\right]$ (my step). Taking the natural logarithm yields Eqs. 18-19:
> $$\ln \mathcal{L} = -\frac{1}{2}\hat{\chi}^2 - \sum_{l=1}^n \ln\sqrt{2\pi(\sigma_l^2 + \sigma_{\rm jit}^2)}.$$
> Note why the second term ($\ln\mathcal{L}_0$) is essential: without it, $\hat{\chi}^2$ could be driven to zero simply by sending $\sigma_{\rm jit} \to \infty$ (my step). Model comparison uses the Schwarz (1978) BIC (Eq. 20; see [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]):
> $${\rm BIC} = -2\ln\mathcal{L} + k\ln n = \hat{\chi}^2 + \sum_{l=1}^n \ln\left[2\pi(\sigma_l^2 + \sigma_{\rm jit}^2)\right] + k\ln n.$$
>
> **2. Theoretical scaling $\Delta\chi^2 \simeq 14\,({\rm S/N})^2$ (Sect. 5.3, Fig. 7, p. 10):**
> For a circular face-on orbit of angular semi-major axis $a_0$ sampled uniformly along random scan angles $\psi$, the 1D projected signal has mean-square value $\langle (a_0 \cos\phi)^2 \rangle = a_0^2/2$ (my step; for isotropic inclinations averaged over $\cos i$, the mean-square 1D signal is $\sim a_0^2/3$ to $a_0^2/2$). Over $n$ FoV transits with typical error $\bar{\sigma}_l$ (where a 5.5 yr Gaia DR4 time series has $n \sim 40-70$ transits, reduced slightly by absorption into the 5 single-star parameters), $\Delta\chi^2 = \chi^2_{\rm single} - \chi^2_{\rm binary} \approx n_{\rm eff}\,\langle w_K^2 \rangle / \bar{\sigma}_l^2 \approx c\,(a_0/\bar{\sigma}_l)^2 = c\,({\rm S/N})^2$ (my step). Perryman et al. (2014) found $c \approx 14$ empirically for Gaia sampling, which Fig. 7 confirms as the lower-to-central locus of DR4 small-$f_m$ detections (with DR4 sitting slightly above $14\,({\rm S/N})^2$ on average).

## 4. Model Selection, Sequential Filtering, and Archive Tables
### 4.1 Model selection (BIC)
All competing models are ranked by BIC (lower is better). A two-Keplerian model (`K2A0*`) is accepted only if its BIC beats the best single-Keplerian/non-Keplerian model by **at least 20** (extra penalty against false triple detections) (p. 6). If the winning model is non-Keplerian (`K0*`), the source is suppressed, leaving **1 959 283** raw Keplerian solutions (1 385 553 single-Keplerian candidates in Fig. 1).

### 4.2 Sequential post-processing filters
Five offline sequential filters reduce the raw solutions by an order of magnitude (Fig. 1, pp. 6-7):
1. $\varpi / \sigma_\varpi > 2$ (single-Keplerian: 1 385 553 $\to$ 869 099).
2. $a_{0,1} / \sigma_{a_{0,1}} > 0.5$ (869 099 $\to$ 574 853).
3. $\Delta\nu_{1,{\rm best}} = \lvert1/P_1 - 1/P_{K1A^\ast H3,{\rm best}}\rvert < 0.0015\,{\rm d}^{-1}$ ($\sim 3$ cycles of frequency drift over DR4; eliminates scan-angle vertical period bands at $P \lesssim 600$ d; 574 853 $\to$ 242 119).
4. $f_{m,1} = 365.25^2\,a_{0,1}^3 / (P_1^2 \varpi^3) < 0.5\,M_\odot$ (Eq. 21; removes high-mass-function spurious short-period edge-on peaks; 242 119 $\to$ 136 569).
5. $\Delta{\rm BIC}_{K0} = {\rm BIC}_{K0A^\ast H^\ast} - {\rm BIC}_1 > 0$ (ensures the Keplerian beats every non-Keplerian model including scan-angle harmonics; 136 569 $\to$ **132 616** published `OrbitalAlternative` in original run).

For two-Keplerian solutions, equivalent cuts are also imposed on the second companion ($a_{0,2}/\sigma_{a_{0,2}} > 0.5$, $\Delta\nu_{2,{\rm best}} < 0.0015\,{\rm d}^{-1}$, $f_{m,2} < 0.5\,M_\odot$, and $\Delta{\rm BIC}_{K1} = {\rm BIC}_{K1A^\ast H^\ast} - {\rm BIC}_2 > 0$).

![gdr4 p223 filtering steps](../../../assets/images/gdr4_p223_filtering_steps.png)
*Fig. 1 of DPACP-223, p. 7. Effect of the five sequential filters on single-Keplerian solutions from the original run (left: $a_0$ vs. $P$; right: $\cos i$). Notice how Filter 3 ($\Delta\nu_{1,{\rm best}}$) strips the vertical scan-angle bands and Filter 4 ($f_{m,1} < 0.5\,M_\odot$) flattens the spurious edge-on peak at $\cos i = 0$.*

### 4.3 Unintended side-effect of the $\Delta\nu_{1,{\rm best}}$ filter
Because Filter 3 required `K1A3H3` ($N_{\rm param} = 19$) to have been evaluated, it implicitly demanded **$N_{\rm vis} \ge 21$ visibility periods** (p. 7). This accidentally dropped **300 potentially valid solutions** in the original run (listed in Table A.3), including bright known exoplanet/binary hosts **HD 59380**, **HD 169830**, and **HD 9770**.

### 4.4 Archive tables and key columns (Table 2 & Table A.2)
Across four tables, the pipeline published **150 830 solutions** for **150 059 unique sources** (771 sources have two solutions with different `solution_type` from the original and supplementary runs). Note that `nss_multiple_orbits` and `nss_multiple_orbits_supp` contain **only** exoplanet-pipeline solutions (pp. 7-8):

| Archive table | `solution_type` | $N$ |
| :-- | :-- | --: |
| `gaiadr4.nss_two_body_orbit` | `OrbitalAlternative` | 132 616 |
| `gaiadr4.nss_multiple_orbits` | `OrbitalAlternativeAcceleration` | 8 680 |
| `gaiadr4.nss_multiple_orbits` | `OrbitalAlternativeJerk` | 4 073 |
| `gaiadr4.nss_multiple_orbits` | `OrbitalAlternativeMultiple` | 1 065 |
| `gaiadr4.nss_two_body_orbit_supp` | `OrbitalAlternative` | 3 243 |
| `gaiadr4.nss_multiple_orbits_supp` | `OrbitalAlternativeAcceleration` | 732 |
| `gaiadr4.nss_multiple_orbits_supp` | `OrbitalAlternativeJerk` | 384 |
| `gaiadr4.nss_multiple_orbits_supp` | `OrbitalAlternativeMultiple` | 37 |

Key archive fields for `OrbitalAlternative` (Table A.2, p. 19): `solution_id`, `source_id`, `solution_type`, `bit_index` (`262143`), `significance` ($a_1/\sigma_{a_1}$), `bic`, `flags` (`0` or `1099511627776` = bit 40, indicating infinite variances replaced by fixed large values in `correlations`), `astrometric_n_obs_al`, `astrometric_n_good_obs_al`, 5 astrometric parameters (`ra`, `dec`, `parallax`, `pmra`, `pmdec` + errors), Campbell elements (`period`, `t_periastron` ref. J2017.5, `eccentricity`, `inclination`, `arg_periastron`, `pos_ascending_node`, `semi_major_axis` + errors), Thiele-Innes constants (`a_thiele_innes`, `b_thiele_innes`, `f_thiele_innes`, `g_thiele_innes` + errors), `astrometric_jitter` ($\sigma_{\rm jit}$), `rv_used` (`0, 1, 3`), and `rv_used_in_astrometry`. Both Thiele-Innes and Campbell elements are provided; users must mask the unused block of `correlations` using `bit_index` (p. 7).

## 5. Results and Validation
### 5.1 Ensemble validation (Sects. 5.1.1-5.1.5)
- **Inclination ($\cos i$) test (Fig. 4, Fig. A.3)**: Isotropic orbits should be uniform in $\cos i$, modified by 1D edge-on sensitivity loss ($\cos i \approx 0$) and low-S/N face-on noise bias ($\cos i \approx \pm 1$). Splitting `OrbitalAlternative` at $P = 10$ d shows that $P > 10$ d ($N = 123\,166$) and especially $P > 100$ d, ${\rm significance} > 10$ closely follow the empirical sensitivity curve, whereas $P < 10$ d ($N = 12\,693$) peaks sharply at $\cos i \approx 0$, diagnosing heavy spurious-orbit contamination due to period-agnostic filtering. Unfiltered `OrbitalAlternativeAcceleration` and `OrbitalAlternativeJerk` also show edge-on contamination (mitigated by `significance > 10`), whereas `OrbitalAlternativeMultiple` is nearly uniform thanks to its $\Delta{\rm BIC} \ge 20$ penalty (pp. 8-9, p. 15).
- **Cross-pipeline matches**: ~84 000 `OrbitalAlternative` sources in `nss_two_body_orbit` (~360 in `_supp`) also have `Orbital` or `OrbitalPoorlyConstrained` solutions from DPACP-216; **12 405** match `SB1` solutions (10 531 at `significance > 10` show tight period agreement in Fig. A.4, with short-SB1 outliers indicating triples); **60** of 1 065 `OrbitalAlternativeMultiple` match double-SB1 (`SB1SB1`) periods in both orbits (Fig. A.5); **36** single-Keplerian orbits match NASA Exoplanet Archive periods within $1\sigma_{P_1}$ (p. 9).

![gdr4 p223 cosi dist](../../../assets/images/gdr4_p223_cosi_dist.png)
*Fig. 4 of DPACP-223, p. 9. Normalised $\cos i$ distributions for `OrbitalAlternative` solutions split by period and significance. The edge-on peak for $P < 10$ d ($N = 12\,693$) reveals spurious contamination; $P > 100$ d, ${\rm significance} > 10$ tracks the empirical sensitivity curve (dashed black).*

### 5.2 Small mass-function systems ($f_{m,1} < 10^{-6}\,M_\odot$)
All 135 859 `OrbitalAlternative` solutions span $G \simeq 2.2-20.8$ mag and $a_{0,1} = 0.025-600$ mas, with **8 287** having $a_{0,1} < 0.1$ mas (Fig. 5). Post-fit residual dispersion (RSE) tracks formal per-transit uncertainties across $G = 6-20$ mag, rises above formal errors for $G < 6$ mag (unmodelled bright-star systematics), and formal errors drop artificially for $G < 3$ mag where the core calibration model is unavailable (p. 9).

Applying $f_{m,1} < 10^{-6}\,M_\odot$ (corresponding to dark companions $< 16.7, 10.5, 6.7\,M_{\rm J}$ around $2, 1, 0.5\,M_\odot$ primaries) selects **1 293 `OrbitalAlternative` solutions** (Fig. 6), predominantly with $a_{0,1} < 2$ mas, uniform sky distribution (Fig. A.8), and healthy $\cos i$ (Fig. A.7).

![gdr4 p223 a0 vs G small fm](../../../assets/images/gdr4_p223_a0_vs_G_small_fm.png)
*Fig. 6 of DPACP-223, p. 10. Semi-major axis $a_{0,1}$ versus $G$ magnitude for the 1 293 small mass-function ($f_{m,1} < 10^{-6}\,M_\odot$) `OrbitalAlternative` solutions, compared to median formal uncertainty (grey) and post-fit residual RSE (dashed blue).*

### 5.3-5.4 Comparison with pre-launch thresholds and DR3 false positives
Evaluating $\Delta\chi^2 = \chi^2_{\rm single} - \chi^2_{\rm binary}$ (without jitter) and ${\rm S/N} = a_0/\bar{\sigma}_l$ on the 1 293 small-$f_m$ solutions (Figs. 7-8, pp. 10-11; see [[Gaia DR4 astrometric exoplanet detection limits in period and mass]]):
- Virtually all solutions have ${\rm S/N} > 1$ and $\Delta\chi^2 > 30$, with **74% having $\Delta\chi^2 > 100$** and only **5%** in $\Delta\chi^2 = 30-50$ (vs. ~50% in Perryman et al. 2014).
- Against Lammers & Winn (2026) ($\Delta\chi^2 > 50 \Leftrightarrow \Delta{\rm BIC} \simeq 19$, ${\rm S/N} \simeq 1.5$), **82%** sit in the upper-right quadrant ($\Delta{\rm BIC} > 19, {\rm S/N} > 1.5$), while ~17% have $\Delta{\rm BIC} < 19$ because of the loose $\Delta{\rm BIC}_{K0} > 0$ cut (Fig. 8).
- **DR3 false positives resolved (Sect. 5.4)**: All four DR3 exoplanet-pipeline false positives (including HIP 66074 / Gaia-3 b, caused by a DR3 conversion bug) show **zero** periodic signal in DR4 `epoch_astrometry`, settling the discrepancy with RV follow-up (p. 11).

![gdr4 p223 dchi2 vs snr](../../../assets/images/gdr4_p223_dchi2_vs_snr.png)
*Fig. 7 of DPACP-223, p. 10. $\Delta\chi^2$ versus astrometric ${\rm S/N} = a_0/\bar{\sigma}_l$ for small-$f_m$ solutions with theoretical $\Delta\chi^2 = 14\,({\rm S/N})^2$ (dashed black). 74% of solutions have $\Delta\chi^2 > 100$.*

![gdr4 p223 dbic vs snr](../../../assets/images/gdr4_p223_dbic_vs_snr.png)
*Fig. 8 of DPACP-223, p. 11. $\Delta{\rm BIC}$ versus astrometric ${\rm S/N}$ for small-$f_m$ solutions, showing 82% above Lammers & Winn (2026) thresholds ($\Delta{\rm BIC} = 19$, ${\rm S/N} = 1.5$) and ~17% below $\Delta{\rm BIC} = 19$.*

## 6. Discussion: Yields, Very Bright Stars, and Community Science
- **Three planet-count ensembles (Sect. 6.3)**: Pre-launch predictions like Lammers & Winn (2026) ($7\,500 \pm 2\,100$ giant planets $< 13\,M_{\rm J}$ at $\Delta\chi^2 > 50$) should be compared to ensemble (c) (final confirmed DR4 planets after community re-analysis and follow-up), NOT ensemble (a) (DPAC-published DR4 candidates). The exoplanet pipeline's contribution to (a) is much smaller than 7 500 because: (1) its effective threshold is $\Delta\chi^2 > 100$, (2) ~20% of mock planets lie beyond its 200 pc horizon, and (3) scan-angle filters inevitably remove genuine orbits too (p. 12).
- **Very bright stars ($G < 5.7$ mag, Sect. 6.4)**: The supplementary run yielded **~700** orbits for $G < 5.7$ mag (~9 with planetary $f_m$), led by **$\beta$ Pic c** ($G \simeq 3.8$ mag, `4792774797545800832`, $P_1 = 1313 \pm 54$ d, $a_{0,1} = 0.77 \pm 0.14$ mas vs. literature $1202^{+26}_{-11}$ d and $0.63 \pm 0.06$ mas; Fig. A.10), alongside showcase orbits for **Gaia-4 b** (Fig. A.9, $P = 581$ d) and **PDS 70** (Fig. A.11, $P = 852$ d) (p. 12, pp. 17-18).
- **Community re-analysis (Sects. 6.1-6.2)**: With public `epoch_astrometry`, users can run `kepmodel` or `pystrometry` (Nougaret et al. 2025 showed 1.8 billion periodograms take < 2 weeks on 4 Python nodes) to push beyond 200 pc, restore the 127 early days and 300 dropped Table A.3 stars, and build custom injection-recovery selection functions (pp. 11-12).

![gdr4 p223 betapic orbit](../../../assets/images/gdr4_p223_betapic_orbit.png)
*Fig. A.10 of DPACP-223, p. 17. Gaia DR4 `OrbitalAlternative` astrometric orbit of the very bright star $\beta$ Pic ($G \simeq 3.8$ mag, $P = 1313 \pm 54$ d, $a_{0,1} = 0.77 \pm 0.14$ mas), recovering the directly imaged/RV giant planet $\beta$ Pic c from the supplementary run.*

## Using it
*(Both snippets below are **untested** and use only table and column names explicitly printed in DPACP-223.)*

### ADQL: Select clean small-$f_m$ `OrbitalAlternative` candidates (merging main + `_supp`)
```sql
-- Untested ADQL query using Table A.2 columns (p. 19) and Eq. 21 (p. 6)
SELECT
    source_id, solution_type, period, semi_major_axis, parallax,
    eccentricity, inclination, significance, bic, astrometric_jitter, flags,
    (365.25 * 365.25 * POWER(semi_major_axis, 3))
      / (POWER(period, 2) * POWER(parallax, 3)) AS fm_msun
FROM (
    SELECT * FROM gaiadr4.nss_two_body_orbit WHERE solution_type = 'OrbitalAlternative'
    UNION ALL
    SELECT * FROM gaiadr4.nss_two_body_orbit_supp WHERE solution_type = 'OrbitalAlternative'
) AS t
WHERE period > 10.0
  AND parallax > 0
  AND (365.25 * 365.25 * POWER(semi_major_axis, 3))
      / (POWER(period, 2) * POWER(parallax, 3)) < 1e-6
ORDER BY significance DESC
```

### Python: Compute $\ln\mathcal{L}$ and BIC with jitter $\sigma_{\rm jit}$ (Eqs. 15-20)
```python
# Untested Python helper implementing DPACP-223 Eqs. 15-20 (p. 5)
import numpy as np

def loglike_and_bic(residuals_mas, sigma_al_mas, sigma_jit_mas, n_param):
    var_tot = sigma_al_mas**2 + sigma_jit_mas**2
    chi2_hat = np.sum(residuals_mas**2 / var_tot)
    ln_l0 = 0.5 * np.sum(np.log(2.0 * np.pi * var_tot))
    ln_l = -0.5 * chi2_hat - ln_l0
    bic = -2.0 * ln_l + n_param * np.log(residuals_mas.size)
    return ln_l, bic
```

## Caveats and Known Limitations
- **300 dropped valid solutions (Sect. 4.3)**: Requiring `K1A3H3` for $\Delta\nu_{1,{\rm best}}$ implicitly enforced $N_{\rm vis} \ge 21$, discarding 300 potentially valid orbits (Table A.3, incl. HD 59380, HD 169830, HD 9770) (p. 7).
- **127 discarded early days**: Data before 29 November 2014 (~6% of baseline) were unnecessarily excluded in operations; community re-fits should restore them (p. 2).
- **Short-period spurious contamination**: Period-agnostic filters leave heavy spurious contamination at $P < 10$ d ($N = 12\,693$, sharp $\cos i \approx 0$ peak) and edge-on contamination in unfiltered `OrbitalAlternativeAcceleration`/`Jerk` samples (p. 8).
- **200 pc horizon and high effective threshold ($\Delta\chi^2 > 100$)**: Stops at $\varpi + \sigma_\varpi > 5$ mas (missing ~20% of mock DR4 planets) and selects predominantly $\Delta\chi^2 > 100$ (74%), with an uncharacterised selection function across empirical filters (pp. 10-12).
- **Bright-star systematics ($G < 6$ mag) and `flags` bit 40**: Post-fit RSE exceeds formal errors for $G < 6$ mag (and formal errors drop artificially for $G < 3$ mag); poorly constrained parameters with infinite variance have fixed large placeholders flagged by `flags = 1099511627776` (bit 40) (p. 7, p. 9, p. 19).
- **771 duplicate sources across main and `_supp`**: Merging main and `_supp` tables requires deduplicating the 771 sources that received different `solution_type` values in the two runs (preferring `_supp`, as done in [[DPACP-248_Brown_Dwarfs_and_Giant_Planets\|DPACP-248]]) (p. 8).

## Relevance for a Thesis
DPACP-223 is the technical manual for building a custom Gaia DR4 astrometric exoplanet pipeline. A thesis project can use `kepmodel` or `pystrometry` on public `epoch_astrometry` (see [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]) to:
1. Restore the 127 early-mission days and re-fit the 300 dropped Table A.3 stars.
2. Push below $\Delta\chi^2 = 100$ down to $\Delta\chi^2 \sim 50$ and beyond 200 pc with a forward-modelled injection-recovery selection function for giant-planet demographics.
3. Combine `nss_multiple_orbits` with RVs to search for genuine two-planet or circumbinary systems.

## Points to Remember
- The DR4 exoplanet pipeline processed **5 798 902** nearby sources ($\varpi + \sigma_\varpi > 5$ mas + ~20k DR3/known hosts) over 66 months of `epoch_astrometry` (p. 2).
- Pre-processing drops SkyMapper, drops data before 29 Nov 2014 (accidental; do not repeat), applies $3\sigma_{\rm MAD}$ clipping requiring $\ge 5$ AF CCDs, corrects perspective acceleration for $\varpi > 5$ mas, and averages AF1-AF9 per `transit_id` (pp. 2-3).
- A gate-0 vs. gate-4 flag bug dropped ~3 400 stars with $G < 5.7$ mag in the original run; the supplementary run (`*_supp`) recovered ~700 very bright star orbits including $\beta$ Pic c (pp. 3, 8, 12).
- The pipeline evaluates **21 additive models** (with $\sigma_{\rm jit}$, no TUWE) via Java `kepmodel` (50 000 frequencies, $P \in [1, 50\,000]$ d) and selects the best by BIC, requiring $\Delta{\rm BIC} \ge 20$ for two-Keplerian models (pp. 4-6).
- Five sequential filters ($\varpi/\sigma_\varpi > 2$, $a_{0,1}/\sigma_{a_{0,1}} > 0.5$, $\Delta\nu_{1,{\rm best}} < 0.0015\,{\rm d}^{-1}$, $f_{m,1} < 0.5\,M_\odot$, $\Delta{\rm BIC}_{K0} > 0$) cut 1.96M raw Keplerians to **150 830** published solutions for **150 059** unique sources (pp. 6-8).
- It is the **only** DR4 astrometric pipeline publishing unresolved triple models (`OrbitalAlternativeAcceleration`, `Jerk`, `Multiple`) in `nss_multiple_orbits*` (p. 7).
- Filter 3 ($\Delta\nu_{1,{\rm best}}$) accidentally required $N_{\rm vis} \ge 21$, dropping 300 potentially valid orbits (Table A.3) (p. 7).
- `cos i` validation proves heavy spurious contamination at $P < 10$ d ($N = 12\,693$) while $P > 100$ d, ${\rm significance} > 10$ tracks the empirical sensitivity model cleanly (pp. 8-9).
- **1 293** `OrbitalAlternative` solutions have $f_{m,1} < 10^{-6}\,M_\odot$; **74%** have $\Delta\chi^2 > 100$ and only 5% sit in $\Delta\chi^2 = 30-50$ (pp. 9-10).
- All four DR3 exoplanet-pipeline false positives (including HIP 66074) show zero periodic signal in DR4 `epoch_astrometry` (p. 11).

## Questions to Check Yourself
1. Why did the exoplanet pipeline average the AF1-AF9 CCD measurements of each FoV transit into one weighted mean before running the periodogram?
2. How does the exoplanet pipeline differ from the unresolved binary pipeline (DPACP-216) in target list, noise model ($\sigma_{\rm jit}$ vs. TUWE), and supported orbital models?
3. What caused the original run to miss ~3 400 very bright stars ($G < 5.7$ mag), and how do the `*_supp` tables fix it?
4. Why is the $\ln\mathcal{L}_0$ normalisation term in Eq. 18-19 essential when fitting a free jitter parameter $\sigma_{\rm jit}$?
5. What is the physical reason for adding odd scan-angle harmonics ($w_{H3}, w_{H5}$) to the 21-model set, and how does Filter 3 ($\Delta\nu_{1,{\rm best}} < 0.0015\,{\rm d}^{-1}$) eliminate spurious orbits?
6. What accidental side-effect of Filter 3 caused 300 potentially valid orbits to be discarded?
7. Why does the $\cos i$ distribution for $P < 10$ d peak sharply at $\cos i \approx 0$, and what does that imply for using the catalogue?
8. What happened to the four Gaia DR3 exoplanet-pipeline false positives (including HIP 66074) in Gaia DR4?
9. Why did the pipeline yield far fewer exoplanet candidates than the $7\,500 \pm 2\,100$ predicted by Lammers & Winn (2026)?
10. What does `flags = 1099511627776` (bit 40) mean in `nss_two_body_orbit`, and why must users consult `bit_index` before using `correlations`?

> [!example]- Answers
> 1. Averaging reduces data volume by ~9x for speed, masks intra-transit AF correlations so $\sigma_{\rm jit}$ captures transit-to-transit unmodelled noise, and makes the sampling less clumpy so the analytical Baluev (2008) FAP is more accurate (p. 3).
> 2. DPACP-223 targets 5.8M nearby stars ($\lesssim 200$ pc), uses a non-linear jitter term $\sigma_{\rm jit}$ (no TUWE), and fits 21 models including two-Keplerian and acceleration/jerk+Keplerian triples; DPACP-216 targets ~118M stars (to 500 pc or $G < 16.5$), uses TUWE, and fits only single-Keplerian or pure acceleration models (p. 2, p. 5).
> 3. Bright-star gate-4 `ccd_proc_flags` (9024, 9040 for AF1; 832 for AF2-AF9) were erroneously allowed on gate 0 instead of gate 4, filtering out $G < 5.7$ stars. The supplementary run corrected the gate filter and published ~700 very bright star orbits (including $\beta$ Pic c) in `*_supp` tables (p. 3, p. 12).
> 4. Without $-\sum \ln\sqrt{2\pi(\sigma_l^2 + \sigma_{\rm jit}^2)}$, minimising $\hat{\chi}^2$ alone would send $\sigma_{\rm jit} \to \infty$ (p. 5).
> 5. Marginally resolved binaries induce predictable odd-harmonic scan-angle signals ($w_{H3}, w_{H5}$) that alias into $P \lesssim 100$ d periods. Requiring $\lvert1/P_1 - 1/P_{K1A^\ast H3,{\rm best}}\rvert < 0.0015\,{\rm d}^{-1}$ removes orbits whose period shifts significantly once $w_{H3}$ is included (p. 4, p. 6).
> 6. Evaluating `K1A3H3` ($N_{\rm param} = 19$) required $N_{\rm vis} \ge N_{\rm param} + 2 = 21$ visibility periods, discarding 300 potentially valid orbits with fewer visibility periods (Table A.3) (p. 7).
> 7. Spurious short-period fits collapse toward 1D edge-on ($\cos i \approx 0$) solutions; because the pipeline filters were period-agnostic, the $P < 10$ d subsample is heavily contaminated and should be treated with extreme caution (pp. 8-9).
> 8. All four show zero significant periodicity in DR4 `epoch_astrometry`, confirming they were artefacts of a DR3 software conversion bug (p. 11).
> 9. Because the pipeline's effective threshold is $\Delta\chi^2 > 100$ (74% of small-$f_m$ orbits) rather than $\Delta\chi^2 > 50$, ~20% of mock planets lie beyond its 200 pc horizon, and scan-angle filtering inevitably removes genuine orbits too (pp. 10-12).
> 10. Bit 40 indicates that infinite variances for poorly constrained parameters were replaced by fixed large values; `bit_index` (`262143`) tells users which entries of `correlations` correspond to Thiele-Innes vs. Campbell elements so the non-applicable block can be masked (p. 7, p. 19).

## Linked References
- [[Gaia_DR4_MOC]]
- [[07_Non-Single_Stars]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]
- [[DPACP-216_Astrometric_Binaries]]
- [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]]
- [[Gaia DR4 astrometric binary input list, distance and magnitude limited samples instead of a RUWE cut]]
- [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]
- [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]
- [[Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements]]
- [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]
- [[Gaia DR4 astrometric exoplanet detection limits in period and mass]]
- [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]
- 2026-12-07 Exoplanets L20 (Prof. Piotto)
