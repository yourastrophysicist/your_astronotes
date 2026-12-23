---
layout: "default"
title: "DPACP-294 Geometry of the LMC"
---
# DPACP-294 Geometry of the LMC

## Metadata
- **Authors:** Gaia Collaboration, A. Recio-Blanco, C. Navarrete, M. Cruz Reyes, R. I. Anderson, L. Lindegren, N. Nardetto, et al.
- **Title:** Gaia Data Release 4: The parallax and 3D geometry of the Large Magellanic Cloud
- **Journal:** A&A, Gaia DR4 special issue (manuscript no. output, dated November 30, 2026)
- **Status:** Proofs / submitted (received/accepted dates left blank on p. 2 of this version).
- **PDF:** DR4-DPACP-294-GeometryLMC.pdf

> **Source check (2026-12-02, pass 2).** Read all main sections pp. 3-17 (Abstract, Sect. 1 Introduction, Sect. 2 Data selection and `NVPU > 42` cut, Sect. 3 Voronoi + SURE-smoothed 3D maps and young/old split, Sect. 4 Inclined-plane fit and kinematic model comparison, Sect. 5 Comparison with DEBs, Cepheids, and LPVs, Sect. 6 3D Cartesian warp, Sect. 7 Discussion and conclusions) and Appendices A-F (pp. 20-24, including Eqs. E.1-E.5 and angular covariance Fig. C.1). All counts, equations, tables, and caveats come directly from the PDF. Steps marked "(my step)" in derivations follow standard algebra/calculus.

## Executive Summary
Using ~6.24 million Large Magellanic Cloud (LMC) stars from Gaia DR4, DPACP-294 builds the **first direct 3D extragalactic map from trigonometric parallaxes alone** (see [[Annual stellar parallax]]) (p. 3, p. 16). The enabling breakthrough is a roughly sevenfold drop in the LMC parallax systematic uncertainty floor from **~7 $\mu$as** in DR3 to **~1 $\mu$as** in DR4 (from 66 months of data, improved calibrations, and the new parallax bias model of Lindegren et al. 2026, LL26) (p. 16). Applying quality cuts plus `visibility_periods_used > 42` stabilises median bias-corrected parallaxes across magnitude bins to ~1 $\mu$as, yielding a global LMC parallax of **$21.5 \pm 1.0\,\mu$as** ($46.7 \pm 2.3$ kpc; kinematic centre **$21.06 \pm 1.01\,\mu$as**; photometric centre **$20.87 \pm 1.00\,\mu$as**) (pp. 6-9, p. 16). The SURE-smoothed ($\sigma_{\rm smooth} = 0.85^\circ$) map directly resolves three 3D regimes: the closer north-eastern warped disc (~43 kpc), a steep cliff-like transition zone, and the more distant off-centred bar (~48 kpc) and western trailing disc, agreeing within $1\sigma$ with detached eclipsing binaries (DEBs), TRGB, RR Lyrae, classical Cepheids (RMS $0.53\,\mu$as), and LPVs (RMS $0.69\,\mu$as) (p. 3, pp. 16-17).

## 1. Context and Companion DR4 Papers (Sect. 1)
The LMC anchors the extragalactic distance ladder via the Pietrzynski et al. (2019) distance of $49.59 \pm 0.09\,({\rm stat}) \pm 0.54\,({\rm syst})$ kpc from 20 late-type DEBs (p. 3). Earlier 3D LMC maps relied on photometric standard candles (Cepheids, RR Lyrae, red clump; sensitive to extinction and population assumptions) or stellar kinematics (sensitive to dynamical equilibrium assumptions). Compared to DR3 (34 months), DR4 (66 months) cuts random parallax uncertainties by ~30% (factor ~1.4) and cuts the LMC systematic floor by ~7x. DPACP-294 complements two sister DR4 papers: Lindegren et al. (2026, LL26, global parallax bias model) and Gaia Collaboration, Jiménez-Arranz et al. (2026, kinematics of LMC/SMC/M31/M33, releasing `gaiadr4.lmc_smc_members`) (p. 4).

## 2. Sample Selection and `visibility_periods_used > 42` Cut (Sect. 2 & Appendices A, C)

### 2.1 Initial and Basic Samples (Sect. 2.1)
Starting from LL26's 13 677 640 LMC candidates within $5.0^\circ$ of $(\alpha_C, \delta_C) = (78.77^\circ, -69.01^\circ)$ (selected via proper-motion linear regression so foreground contamination is $< 1\%$), cross-matching with `gaia_source` gives the **Initial sample** of **13 675 533** stars (p. 4).

- **Parallax bias correction** (Eq. 1, p. 4):
  $$\varpi_{\rm corr} = \varpi - Z$$
  where $Z$ is `tentative_parallax_bias` in `gaia_source` (essential: without $Z$, the median LMC parallax is an unphysical **$-34\,\mu$as**), and $\sigma_\varpi$ is rescaled following LL26 (pp. 4-5).
- **Quality cuts (Eq. 2, p. 4)**:
  `unreliable_g_photometry == False`, `unreliable_astrometry == False`, `ipd_frac_multi_peak < 10`, `phot_g_mean_mag < 20` (systematics rise sharply beyond $G = 20$), `blended = 0`, and $100 \le \mathrm{radial\_velocity} \le 400\,{\rm km\,s}^{-1}$ when RV is measured (removes 785 foreground stars; LMC systemic velocity $\sim 265\,{\rm km\,s}^{-1}$). This yields the **Basic sample** of **7 068 021** stars (p. 4).

### 2.2 Visibility-Period Cut (`NVPU > 42`, Sect. 2.2)
Even after subtracting $Z$, small-scale ($\lesssim 10^\circ$) scan-law systematics produce a microarcsecond chequerboard (waffle) pattern (RMS $\simeq 3\,\mu$as at $G = 19$ on $\sim 1^\circ$ scales in the LMC, vs. $>10\,\mu$as at low $\lvert\beta\rvert < 45^\circ$). Because the LMC lies near the south ecliptic pole ($\beta \simeq -84^\circ$), stars accumulate many distinct visibility periods (groups of observations separated by $\ge 4$ days, `visibility_periods_used`, $N_{\rm VPU}$). Higher $N_{\rm VPU}$ averages over many scan angles and parallax factors, dampening magnitude-dependent parallax bias (pp. 5-6).

Applying **`NVPU > 42`** (Eq. 3, p. 6) removes ~12% of stars, leaving the **VPU sample** of **6 241 697** stars. Across magnitude bins ($G < 20$), median $\varpi_{\rm corr}$ stabilises to ~1 $\mu$as dispersion, skewness drops from 0.026 to 0.015, and the chequerboard pattern weakens visibly (Fig. A.1). Crucially, Appendix C (Fig. C.1, p. 22) shows that the **angular covariance $V(\theta) = \langle \Delta\varpi_i \Delta\varpi_j \rangle$ is unchanged** by the VPU cut, and **`NVPU > 42` is sky-specific**: virtually no stars have $N_{\rm VPU} > 42$ at $\lvert\beta\rvert < 35^\circ$ (p. 6, pp. 21-22).

![gdr4 p294 vpu stability](../../../assets/images/gdr4_p294_vpu_stability.png)
*Fig. 3 of DPACP-294, p. 6. Median $\varpi_{\rm corr}$ vs. `NVPU` in five $G$-magnitude bins (and all sources dashed). Above `NVPU = 42` (vertical dotted line), all $G < 20$ bins converge within ~1 $\mu$as.*

### 2.3 Global Sample Statistics (Table 1, p. 7)

| Sample | $N_{\rm stars}$ | Mean $\varpi_{\rm corr}$ ($\mu$as) | Median $\varpi_{\rm corr}$ ($\mu$as) | StdDev $\varpi_{\rm corr}$ ($\mu$as) | Median $\sigma_\varpi$ ($\mu$as) | Median Rescaled $\sigma_\varpi$ ($\mu$as) | Skewness |
|---|---|---|---|---|---|---|---|
| Initial | 13 675 533 | 19.4 | 21.0 | 404 | 195 | 238 | -0.032 |
| Basic | 7 068 021 | 21.7 | 21.7 | 184 | 125 | 151 | 0.026 |
| **VPU** | **6 241 697** | **21.3** | **21.5** | **163** | **120** | **146** | **0.015** |
| Young | 1 955 135 | 22.5 | 22.1 | 181 | 142 | 173 | 0.053 |
| Old | 4 261 992 | 20.7 | 21.2 | 153 | 115 | 140 | 0.015 |

## 3. Direct 3D Parallax and Distance Maps (Sect. 3 & Appendices B, D, E)

### 3.1 Voronoi Binning and SURE Smoothing (Sect. 3.1-3.2)
- **Voronoi tessellation (Appendix B, Fig. B.2)**: Four radial rings with target star counts `[10 000, 12 000, 15 000, 20 000]` from outer to inner ring so random errors stay well below the systematic floor (Fig. B.1). Single-pass $3\sigma$ clipping (using rescaled $\sigma_\varpi$) removes 26 910 outliers from the VPU sample (p. 7, pp. 21-22).
- **Gaussian smoothing via SURE**: To suppress the $\sim 1^\circ$ chequerboard fluctuations (RMS $\sim 3\,\mu$as), Voronoi bins are smoothed with a $3\sigma$-truncated Gaussian kernel weighted by bin area. Minimising Stein's Unbiased Risk Estimate (SURE) gives optimal **$\sigma_{\rm smooth} = 0.85^\circ$** (applied uniformly to all samples). Propagating both bin covariance and LL26's large-angle covariance term $S_A$ (for $G = 19$, $\beta = -90^\circ$) yields an irreducible **~1 $\mu$as** (~5%) local uncertainty floor everywhere across the LMC (p. 7).

![gdr4 p294 voronoi vs smooth](../../../assets/images/gdr4_p294_voronoi_vs_smooth.png)
*Fig. 6 of DPACP-294, p. 9. Top: Voronoi-binned (left) vs. $\sigma = 0.85^\circ$ smoothed (right) weighted-mean parallax map with $1\sigma$ and $2\sigma$ significance contours relative to the mean. Bottom: local significance map (left) and effective bin count $N_{\rm eff}$ (right, tracing the bar and northern arms).*

### 3.2 Three Parallax Regimes and Morphological Correlations (Sect. 3.3)
A three-component truncated Gaussian mixture fitted to the smoothed parallax distribution (Fig. 7, p. 9) separates three physical regimes (pp. 8-10):
1. **Regime 1 ($\varpi \gtrsim 23.3\,\mu$as; Peak 3: $\mu = 23.32, \sigma = 0.21\,\mu$as)**: Closer north-eastern warped leading disc (~43 kpc), compressed by ram pressure from the Milky Way's hot corona.
2. **Regime 2 ($22.4 \lesssim \varpi \lesssim 23.3\,\mu$as; Peak 2: $\mu = 22.38, \sigma = 0.41\,\mu$as)**: Steep, cliff-like parallax gradient connecting the NE disc to the interior; both the South Eastern Structure (SES) and HI4PI neutral hydrogen gas contours pile up along this cliff.
3. **Regime 3 ($\varpi \lesssim 22.4\,\mu$as; Peak 1: $\mu = 20.00, \sigma = 1.00\,\mu$as)**: More distant off-centred stellar bar (~48 kpc, deviating $>2\sigma$ from the mean) and western trailing disc stretching toward the Magellanic Bridge and SMC.
- **Centres**: Kinematic centre $(\alpha, \delta) = (80.98^\circ, -69.30^\circ)$ has $\varpi = 21.06 \pm 1.01\,\mu$as; de Vaucouleurs & Freeman (1972) photometric centre has $\varpi = 20.87 \pm 1.00\,\mu$as (p. 9).

![gdr4 p294 three regimes](../../../assets/images/gdr4_p294_three_regimes.png)
*Fig. 7 of DPACP-294, p. 9. Smoothed VPU parallax distribution with the three-component truncated Gaussian mixture fit separating the bar/trailing disc (Peak 1), transition cliff (Peak 2), and NE warped leading disc (Peak 3).*

![gdr4 p294 lmc parallax map](../../../assets/images/gdr4_p294_lmc_parallax_map.png)
*Fig. 8 of DPACP-294, p. 10. Smoothed Gaia DR4 parallax map overlaid with stellar density contours, HI4PI neutral hydrogen (green), regime boundaries (solid/dashed blue), bar major axis (cyan), kinematic centre (cross), and photometric centre (star).*

### 3.3 Young vs. Old Populations and Bayesian Distance Map (Sect. 3.4-3.5 & Appendix E)
- **CMD split (Fig. D.1)**: Diagonal $G = -4.32(G_{\rm BP} - G_{\rm RP}) + 22.3$ separates RGB from blue-loop stars; faint red clump and RR Lyrae ($G > 18.5$, $G_{\rm BP}-G_{\rm RP} \ge 0.4$) join the **Old** sample (4 261 992 stars, 297 Voronoi cells), leaving **Young** (1 955 135 stars, 130 cells). The young map is smoother and closer to the kinematic model; the old map shows a stronger bar-to-north-arm contrast (central young $-$ old $= +0.60\,\mu$as; northern spiral arm $= -1.8\,\mu$as, still within uncertainties) (pp. 10-11).
- **Distance map (Sect. 3.5, Fig. 10)**: Recovers ~43 kpc in the NE warp and ~48 kpc in the bar, matching Oden et al. (2026) red-clump distances qualitatively, without the extinction-induced artefact near 30 Dor at $(85.0^\circ, -68.0^\circ)$ (p. 11).

> [!math]- Derivation: Bayesian distance posterior and exact quantile inversion (Appendix E, Eqs. E.1-E.5, p. 22)
> Given $\varpi_{\rm obs} \pm \sigma_\varpi$ with Gaussian likelihood $P(\varpi_{\rm obs} \vert \varpi; \sigma_\varpi) \propto \exp[-(\varpi - \varpi_{\rm obs})^2 / (2\sigma_\varpi^2)]$ (Eq. E.1) and a flat non-negative parallax prior $P(\varpi) = \theta(\varpi)$ (Heaviside step, no astrophysical LMC prior):
>
> **Step 1: Transform $\varpi = r^{-1}$.** Since $\lvert d\varpi/dr\rvert = r^{-2}$ (Jacobian), the distance posterior is (Eq. E.2):
> $$P(r | \varpi_{\rm obs}; \sigma_\varpi) \propto r^{-2} \exp\!\left[-\frac{(r^{-1} - \varpi_{\rm obs})^2}{2\sigma_\varpi^2}\right]\theta(r)$$
> **Step 2: Mode $r_{\rm mode}$ (my step: set $d\ln P/dr = 0$).**
> $$\frac{d}{dr}\left[-2\ln r - \frac{(r^{-1} - \varpi_{\rm obs})^2}{2\sigma_\varpi^2}\right] = -\frac{2}{r} + \frac{r^{-1} - \varpi_{\rm obs}}{\sigma_\varpi^2 r^2} = 0 \implies 2\sigma_\varpi^2 r^2 + \varpi_{\rm obs} r - 1 = 0$$
> Taking the positive root gives Eq. (E.3):
> $$r_{\rm mode} = \frac{\sqrt{\varpi_{\rm obs}^2 + 8\sigma_\varpi^2} - \varpi_{\rm obs}}{4\sigma_\varpi^2}$$
> **Step 3: Exact CDF and quantile $Q$ (Eqs. E.4-E.5).** Changing variables $u = (\varpi - \varpi_{\rm obs})/(\sqrt{2}\sigma_\varpi)$ maps $r' \in (0, r)$ to $\varpi' \in (r^{-1}, \infty)$ (my step), giving:
> $$P(r' < r | \varpi_{\rm obs}; \sigma_\varpi) = \frac{1 - \mathrm{erf}\!\left(\frac{r^{-1} - \varpi_{\rm obs}}{\sqrt{2}\sigma_\varpi}\right)}{1 + \mathrm{erf}\!\left(\frac{\varpi_{\rm obs}}{\sqrt{2}\sigma_\varpi}\right)}$$
> Solving for $r^{-1}$ at quantile $Q$ (median $Q=0.5$, $1\sigma$ limits $Q=0.16, 0.84$) yields Eq. (E.5):
> $$\frac{1}{r} = \varpi_{\rm obs} + \sqrt{2}\sigma_\varpi\,\mathrm{erf}^{-1}\!\left(1 - Q - Q\,\mathrm{erf}\!\left(\frac{\varpi_{\rm obs}}{\sqrt{2}\sigma_\varpi}\right)\right)$$
> As $\sigma_\varpi/\varpi_{\rm obs} \to 0$, $\mathrm{erf}(\varpi_{\rm obs}/(\sqrt{2}\sigma_\varpi)) \to 1$, so at $Q=0.5$ the argument vanishes and $r \to 1/\varpi_{\rm obs}$.

## 4. Inclined-Plane Fit and Kinematic Model Comparison (Sect. 4)
Fitting an inclined plane on the unit sphere centred on Oden et al. (2026)'s dynamical centre $(\alpha_C, \delta_C) = (80.6^\circ, -69.8^\circ)$ (Eqs. 4-5, pp. 11-12):

> [!math]- Derivation: Unit-sphere inclined plane to inclination $i$ and line of nodes $\theta$ (Eqs. 4-5, pp. 11-12)
> For a flat plane in 3D Cartesian coordinates $(X, Y, Z)$ with $Z$ along the line of sight to the centre, a point on the unit sphere $(x_i, y_i, z_i)$ at distance $r_i = 1/\varpi_i$ satisfies $\mathbf{n}\cdot(r_i\mathbf{u}_i) = d_C$ (my step: dividing by $r_i d_C$ gives $\varpi_i = (n_x/d_C) x_i + (n_y/d_C) y_i + (n_z/d_C) z_i$, which is Eq. 4):
> $$a x_i + b y_i + c z_i = \varpi_{ {\rm corr}, i}$$
> Here $c = n_z/d_C$ is the central parallax, and $(a, b) = (n_x/d_C, n_y/d_C)$ are the eastward and northward parallax gradients. Since $\tan i = \sqrt{n_x^2 + n_y^2}/n_z$ and the line of nodes is perpendicular to the steepest-ascent gradient $(a, b)$ (my step), Eq. (5) follows immediately:
> $$i = \arctan\!\left(\frac{\sqrt{a^2 + b^2}}{c}\right), \qquad \theta = \mathrm{atan2}(b, -a)$$

| $R_{\max}$ (deg) | $N_{\rm acc}$ | $a$ ($\mu$as) | $b$ ($\mu$as) | $c$ ($\mu$as) | $i$ (deg) | $\theta$ (deg) | Reduced $\chi^2$ |
|---|---|---|---|---|---|---|---|
| 1 | 34 | $+15.1 \pm 13.1$ | $+10.4 \pm 13.6$ | $+20.98 \pm 0.99$ | $41.1 \pm 20.7$ | $145.3 \pm 41.7$ | 2.1 |
| 2 | 135 | $+18.3 \pm 10.2$ | $+8.0 \pm 10.5$ | $+21.37 \pm 0.98$ | $43.1 \pm 14.8$ | $156.6 \pm 29.6$ | 1.3 |
| 3 | 262 | $+18.5 \pm 8.5$ | $+9.3 \pm 8.6$ | $+21.72 \pm 0.96$ | $43.6 \pm 11.9$ | $153.4 \pm 23.6$ | 1.2 |
| 4 | 364 | $+16.2 \pm 7.6$ | $+8.9 \pm 7.6$ | $+21.95 \pm 0.95$ | $40.0 \pm 11.7$ | $151.2 \pm 23.5$ | 1.2 |
| 5 | 430 | $+13.4 \pm 7.1$ | $+11.8 \pm 7.1$ | $+22.04 \pm 0.94$ | $39.0 \pm 11.1$ | $138.6 \pm 23.1$ | 4.5 |

- **Kinematic model comparison (Sect. 4.2, Fig. 11)**: Gaia Collaboration, Jiménez-Arranz et al. (2026) obtain $i = 28.5^{+5.7}_{-2.8}$ deg and $\theta = 138 \pm 7$ deg (fixing $d_C = 49.5$ kpc). The line-of-nodes $\theta$ agrees within $1\sigma$, while the parallax inclination ($39^\circ$-$44^\circ$) is $\sim 12^\circ$ steeper (still only $\sim 1.4\sigma$ above Oden et al.'s $25^\circ$ at $R_{\max}=5^\circ$). The drift in $c$ with $R_{\max}$ and high $\chi^2_\nu = 4.5$ at $5^\circ$ confirm that a single flat plane cannot describe the warped LMC (pp. 12-13).

## 5. Validation Against External Distance Indicators (Sect. 5)

| Distance Indicator | Sample & Reference | Comparison to Gaia DR4 Map | Key Takeaway |
|---|---|---|---|
| **DEBs** (Sect. 5.1, Fig. 12, Fig. F.1) | 20 late-type DEBs (Pietrzynski et al. 2019; uncorrected for LMC plane) | Smoothed: median $\varpi_{\rm map} - \varpi_{\rm DEB} = +0.95\,\mu$as, wmean $+1.28\,\mu$as, RMS $1.53\,\mu$as ($d = 47.01$ vs. $49.55$ kpc, $-5\%$). Voronoi: median $+0.41\,\mu$as, wmean $+0.58\,\mu$as, RMS $2.29\,\mu$as ($48.49$ kpc, $-2\%$) | Within $1\sigma$ of the $1\,\mu$as systematic floor; bar DEBs agree better than NE-disc DEBs; no trend with DEB age |
| **Classical Cepheids** (Sect. 5.2, Fig. 13) | 3 914 DR4 SOS Cepheids (2 249 FU + 1 665 FO; $W_G = G - 1.9(G_{\rm BP}-G_{\rm RP})$, $\sigma_{\rm IS} = 0.086$ mag) | vs. Young map: Pearson $r = 0.77$, **RMS $0.53\,\mu$as**; vs. All-pop map: $r = 0.78$, RMS $0.88\,\mu$as | Strong spatial correlation; Gaia young map shows slightly larger peak-to-valley amplitude |
| **LPVs** (Sect. 5.3, Fig. 14) | 51 238 ATLAS LMC LPVs (122 751 periods, Hey et al. 2025) | vs. All-pop map: **RMS $0.69\,\mu$as** | Dipole tilt matches kinematic model; applying Gaia parallax map does *not* tighten LPV P-L scatter |
| **TRGB & RR Lyrae** (Sect. 7) | Cruz Reyes et al. (2026): $20.4 \pm 0.4\,\mu$as; Lengen et al. (2026a): $20.7 \pm 0.2\,\mu$as | Within $1\sigma$ of Gaia VPU $21.5 \pm 1.0\,\mu$as and kinematic centre $21.06 \pm 1.01\,\mu$as | Consistent extragalactic zero-point across independent indicators |

![gdr4 p294 deb comparison](../../../assets/images/gdr4_p294_deb_comparison.png)
*Fig. 12 of DPACP-294, p. 14. Comparison of the smoothed Gaia DR4 parallax map against 20 Pietrzynski et al. (2019) DEBs (coloured by age): sky locations, distances (arrows = LMC plane correction), parallax vs. parallax, and residuals (median $+0.95\,\mu$as, RMS $1.53\,\mu$as).*

![gdr4 p294 cepheid comparison](../../../assets/images/gdr4_p294_cepheid_comparison.png)
*Fig. 13 of DPACP-294, p. 15. Relative parallax maps $\varpi - \mathrm{median}(\varpi)$ from 3 914 DR4 Cepheids (left), Gaia young-star parallaxes (middle), and their difference (right, RMS $0.53\,\mu$as, $r = 0.77$).*

## 6. 3D Warped and Corrugated Disc Morphology (Sect. 6)
Projecting the young and old maps into the intrinsic LMC Cartesian frame $(X_{\rm LMC}, Y_{\rm LMC}, Z_{\rm LMC})$ using $(\alpha_C, \delta_C) = (80.6^\circ, -69.8^\circ)$, $\varpi = 21.8\,\mu$as, $i = 28.5^\circ$, $\theta = 138^\circ$ reveals a clear **S-shaped warp and corrugations** (Fig. 15): the bar sits above the plane ($Z_{\rm LMC} > 0$), while outer regions bend downward to $Z_{\rm LMC} < 0$ by up to **3.5 kpc** in old stars and **~2 kpc** in young stars (consistent within uncertainties). Given the LMC's large mass ($1$-$1.5 \times 10^{11}\,M_\odot$, 10-15% of the Milky Way), tidal interactions with both the SMC and the Milky Way naturally produce the off-centred bar, warp, and twist (pp. 15-16).

![gdr4 p294 lmc 3d warp](../../../assets/images/gdr4_p294_lmc_3d_warp.png)
*Fig. 15 of DPACP-294, p. 16. Edge-on (left) and oblique top-down (right, elevation $30^\circ$, azimuth $65^\circ$) 3D views of the young (top) and old (bottom) LMC discs coloured by $Z_{\rm LMC}$, revealing the S-shaped warp and corrugations.*

## 7. Comparison with Gaia DR3
- **Systematic floor**: Dropped ~7x, from **~7 $\mu$as** in DR3 (Lindegren et al. 2021b) to **~1 $\mu$as** in DR4 (p. 16).
- **Random uncertainties**: ~30% smaller (factor ~1.4) from 66 vs. 34 months of observations (p. 4).
- **Scientific leap**: DR3 could not resolve internal LMC parallax structure; DR4 directly resolves the bar, NE warp, and steep transition cliff at $>2\sigma$ from trigonometric parallaxes alone.

## 8. Using It

### ADQL: Reproducing the DPACP-294 VPU quality selection on LMC members (untested)
```sql
SELECT g.source_id, g.ra, g.dec,
       g.parallax, g.tentative_parallax_bias,
       (g.parallax - g.tentative_parallax_bias) AS parallax_corr,
       g.parallax_error, g.phot_g_mean_mag, g.bp_rp,
       g.visibility_periods_used, g.radial_velocity
FROM gaiadr4.gaia_source AS g
JOIN gaiadr4.lmc_smc_members AS m
  ON g.source_id = m.source_id
WHERE g.unreliable_g_photometry = 'false'
  AND g.unreliable_astrometry = 'false'
  AND g.ipd_frac_multi_peak < 10
  AND g.phot_g_mean_mag < 20
  AND g.blended = 0
  AND g.visibility_periods_used > 42
  AND (g.radial_velocity IS NULL
       OR (g.radial_velocity >= 100 AND g.radial_velocity <= 400));
```

### Python: Exact Appendix E Bayesian median distance and $1\sigma$ bounds (untested)
```python
import numpy as np
from scipy.special import erf, erfinv

def bayes_distance_quantiles(plx_mas, sig_mas, qs=(0.16, 0.50, 0.84)):
    """Appendix E (Eq. E.5, p. 22): flat non-negative parallax prior."""
    z0 = plx_mas / (np.sqrt(2.0) * sig_mas)
    e0 = erf(z0)
    out = {}
    for q in qs:
        inv_r = plx_mas + np.sqrt(2.0) * sig_mas * erfinv(1.0 - q - q * e0)
        out[q] = 1.0 / inv_r  # kpc if plx_mas in mas
    return out
```

## 9. Caveats and Known Limitations
- **Angular covariance still dominates**: Even with 6.24M stars, spatially correlated parallax systematics impose an irreducible ~1 $\mu$as (~5%) floor; `NVPU > 42` removes magnitude trends but leaves angular covariance $V(\theta)$ unchanged (p. 7, pp. 21-22).
- **`NVPU > 42` is sky-specific**: Only works near the ecliptic poles ($\lvert\beta\rvert > 35^\circ$) and cannot be used as a global DR4 parallax quality cut (p. 6).
- **2-5% shorter distances vs. DEBs**: Within $1\sigma$ of the 1 $\mu$as systematic floor, but its origin (residual zero-point or bias) remains under investigation for DR5 (p. 16).
- **Single-plane inadequacy**: Both the inclined-plane fit ($\chi^2_\nu = 4.5$ at $5^\circ$) and the 3D maps show that neither a single parallax nor a flat plane represents the warped LMC (p. 3, p. 12).

## 10. Relevance for a Thesis
Although the LMC is extragalactic, DPACP-294 is a textbook protocol for precision Gaia DR4 parallax analysis of any stellar ensemble (such as open clusters, moving groups, or distant star-forming regions hosting young exoplanets):
- Always subtract `tentative_parallax_bias` (omitting it shifts faint high-$\lvert\beta\rvert$ parallaxes by tens of $\mu$as) and rescale $\sigma_\varpi$ per LL26.
- When averaging parallaxes of many stars in a small sky patch, random errors shrink as $1/\sqrt{N}$ until you hit the **angular covariance floor** (~1 $\mu$as near the ecliptic poles, larger at low $\lvert\beta\rvert$; see also [[DPACP-212_Star_Clusters]]).
- Check `visibility_periods_used` when working at faint magnitudes ($G > 18$) or high $\lvert\beta\rvert$ to diagnose scan-law chequerboard systematics, and remember that `unreliable_astrometry == False`, `ipd_frac_multi_peak < 10`, and `blended = 0` are the standard DR4 clean-astrometry cuts.

## Points to Remember
- Gaia DR4 reduces the LMC parallax systematic floor ~7x, from ~7 $\mu$as in DR3 to ~1 $\mu$as, enabling the first direct trigonometric 3D extragalactic map.
- Subtracting `tentative_parallax_bias` is mandatory: without it, the median LMC parallax is $-34\,\mu$as.
- Cutting on `visibility_periods_used > 42` (removing ~12% of the Basic sample to leave 6 241 697 stars) stabilises $\varpi_{\rm corr}$ across $G < 20$ to ~1 $\mu$as, but only works near the ecliptic poles ($\lvert\beta\rvert > 35^\circ$) and does *not* change the angular covariance $V(\theta)$.
- Global VPU median parallax is $21.5 \pm 1.0\,\mu$as ($46.7 \pm 2.3$ kpc); kinematic centre is $21.06 \pm 1.01\,\mu$as; photometric centre is $20.87 \pm 1.00\,\mu$as.
- SURE minimisation selects Gaussian smoothing $\sigma_{\rm smooth} = 0.85^\circ$ to match and suppress the $\sim 1^\circ$ chequerboard pattern.
- Three parallax regimes are resolved: closer NE warped leading disc (~43 kpc, $>23.3\,\mu$as), steep cliff transition ($22.4$-$23.3\,\mu$as, traced by HI gas and SES), and distant bar + western trailing disc (~48 kpc, $< 22.4\,\mu$as, $>2\sigma$ from the mean).
- Inclined-plane fits yield $i \sim 39^\circ$-$44^\circ$ ($\sim 12^\circ$ steeper than the $28.5^\circ$ kinematic model) and $\theta \sim 139^\circ$-$157^\circ$, confirming the LMC is warped rather than flat.
- External checks agree within $1\sigma$: DEBs ($+0.95\,\mu$as smoothed / $+0.41\,\mu$as Voronoi), Cepheids (RMS $0.53\,\mu$as, $r=0.77$), LPVs (RMS $0.69\,\mu$as), TRGB ($20.4 \pm 0.4\,\mu$as), and RR Lyrae ($20.7 \pm 0.2\,\mu$as).
- Both young and old discs show an S-shaped warp and corrugations in the intrinsic LMC frame (up to 3.5 kpc in old, ~2 kpc in young), consistent with SMC + Milky Way tidal perturbations.
- Appendix E gives an exact analytical quantile inversion (Eq. E.5) for converting $(\varpi_{\rm obs}, \sigma_\varpi)$ into non-negative Bayesian distances without an astrophysical prior.

## Questions to Check Yourself
1. By how much did the LMC parallax systematic uncertainty floor improve from Gaia DR3 to DR4, and what is the uncorrected median LMC parallax without `tentative_parallax_bias`?
2. Why does cutting on `visibility_periods_used > 42` stabilise LMC parallaxes across magnitude, and why can it not be applied globally across the sky?
3. Does `NVPU > 42` reduce the angular covariance $V(\theta)$ of Gaia DR4 parallaxes?
4. How was the Gaussian smoothing scale $\sigma_{\rm smooth} = 0.85^\circ$ chosen, and why does the smoothed map still have a ~1 $\mu$as uncertainty floor?
5. What are the three parallax regimes resolved across the LMC, and which morphological/HI features correlate with them?
6. How do the inclined-plane parameters $(i, \theta)$ from Gaia parallaxes compare with the DR4 kinematic model, and why does a single plane fail?
7. How well do the Gaia DR4 LMC parallax maps agree with DEBs, classical Cepheids, and LPVs?
8. Why does the Gaia parallax distance map avoid the distant artefact near 30 Dor seen in the red-clump map?
9. What 3D morphology appears when projecting the young and old populations into the intrinsic LMC Cartesian frame?
10. What prior is used in Appendix E to convert smoothed parallaxes into distances, and what does the median converge to when $\sigma_\varpi/\varpi_{\rm obs} \to 0$?

> [!example]- Answers
> 1. Roughly sevenfold, from ~7 $\mu$as in DR3 to ~1 $\mu$as in DR4; without `tentative_parallax_bias`, the median LMC parallax is an unphysical $-34\,\mu$as (p. 5, p. 16).
> 2. More visibility periods mean more distinct scan directions and parallax factors, averaging out uncalibrated scan-angle/magnitude bias; it cannot be used globally because virtually no stars have `NVPU > 42` at $\lvert\beta\rvert < 35^\circ$ (pp. 5-6).
> 3. No: Appendix C (Fig. C.1) shows $V(\theta)$ is unchanged within uncertainties before and after `NVPU > 42` (p. 7, pp. 21-22).
> 4. By minimising Stein's Unbiased Risk Estimate (SURE) on the VPU sample (matching the $\sim 1^\circ$ chequerboard scale); propagating LL26's large-angle covariance term $S_A$ sets an irreducible ~1 $\mu$as floor everywhere (p. 7).
> 5. (1) Closer NE warped leading disc ($>23.3\,\mu$as, ~43 kpc), (2) steep transition cliff ($22.4$-$23.3\,\mu$as, where SES and HI4PI gas contours pile up), and (3) distant bar + western trailing disc ($< 22.4\,\mu$as, ~48 kpc) toward the Magellanic Bridge/SMC (pp. 8-10).
> 6. $\theta \sim 139^\circ$-$157^\circ$ agrees within $1\sigma$ with $138^\circ \pm 7^\circ$, while $i \sim 39^\circ$-$44^\circ$ is $\sim 12^\circ$ steeper than $28.5^\circ$; the drift of central parallax $c$ with $R_{\max}$ and $\chi^2_\nu = 4.5$ at $5^\circ$ show the disc is warped, not flat (p. 12).
> 7. DEBs: median $+0.95\,\mu$as (RMS $1.53\,\mu$as, $-5\%$ distance) smoothed, $+0.41\,\mu$as (RMS $2.29\,\mu$as, $-2\%$) Voronoi; Cepheids vs. young map: RMS $0.53\,\mu$as ($r=0.77$); LPVs vs. all-pop map: RMS $0.69\,\mu$as (pp. 13-15).
> 8. Trigonometric parallaxes are unaffected by dust extinction near 30 Dor, whereas red-clump photometric distances are sensitive to extinction (p. 11).
> 9. An S-shaped warp (bar above the plane, outer regions bending downward by up to 3.5 kpc in old stars and ~2 kpc in young stars) plus twists and corrugations from SMC/Milky Way tidal interactions (p. 15).
> 10. A flat non-negative parallax prior $P(\varpi) = \theta(\varpi)$ (no astrophysical LMC prior); as $\sigma_\varpi/\varpi_{\rm obs} \to 0$, the median converges to $r = 1/\varpi_{\rm obs}$ (p. 22).

## Linked References
- [[Gaia_DR4_MOC]]
- [[Annual stellar parallax]]
- [[Parallax and standard candles]]
- [[DPACP-212_Star_Clusters]]
- [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry]]
- [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]]
- [[Gaia DR4 parallax angular covariance floor and visibility_periods_used cut]]
