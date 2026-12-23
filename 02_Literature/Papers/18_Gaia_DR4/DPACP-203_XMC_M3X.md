---
layout: "default"
title: "DPACP-203_XMC_M3X"
---
# DPACP-203_XMC_M3X

- **Paper Title:** Gaia Data Release 4: From the Magellanic Clouds to M31 and M33
- **Authors:** Gaia Collaboration, O. Jimenez-Arranz, M. Fouesneau, P.J. McMillan, L. Chemin, C. Navarrete, M. Scholch, D. Hatzidimitriou, et al.
- **Publication:** Astronomy & Astrophysics, Gaia DR4 special issue (dated November 16, 2026; status: proofs)
- **PDF:** DR4-DPACP-203_XMC_M3X.pdf
- **Reference index:** [[Gaia_DR4_MOC]]
- **Documentation summary:** chapter 24.14 in [[14_Gaia_ESA_Archive_and_Performance_Verification]]

> **Source check (2026-12-03, pass 2).** Read in full: Sects. 1 to 8 (pp. 1-19) including Tables 1 to 5 and all 14 main-text figure captions; Appendix A queries (p. 26), Appendix B classifier figures, Appendix C.1 projection equations (p. 27), Appendices D, E and F (p. 31). Appendix C.2 (full in-plane transformation) was only skimmed. All numbers are from the PDF.

## Executive summary
A Performance Verification paper that uses four calibrated Local Group benchmarks, the LMC, SMC, M31 and M33 (about 50 to 840 kpc), to test what DR4 astrometry, RVS velocities, crowded-field SIF data and XP/RVS parameters can and cannot do. Neural-network classifiers remove Milky Way foreground and give clean samples published as `gaiadr4.lmc_smc_members` and `gaiadr4.m31_m33_members`. Against DR3: the scanning-law sawtooth in parallax and proper motion is strongly suppressed; LMC line-of-sight velocities grow from about 31 k to about 210 k; in-plane velocity errors drop from about 70 to about 25 km s$^{-1}$; the LMC disc shows a warp; the SMC shows radial expansion at about 14 km s$^{-1}$ kpc$^{-1}$; and disc rotation is detected in M31 and M33 after a local quasar-based proper-motion zero-point correction (p. 6, p. 9, p. 14). The limits: standard GSP-Phot fails on these stars, XP-based abundances are noise-dominated, GSP-Spec metallicities need a dedicated calibration, and M31 systemic motions depend on the stellar population chosen. See [[Local Group galaxy kinematics in Gaia DR4, from Magellanic Clouds to M31 and M33]].

## 1. Introduction (Sect. 1)
- The Local Group is the only system where individual stars can be resolved from dwarf satellites to Milky Way-mass galaxies. Two regimes: the interacting LMC-SMC pair, and the M31-M33 system (p. 1).
- LMC: barred, asymmetric dwarf spiral with a warped disc, tilted off-centre bar, one-armed spiral. SMC: lower-mass dwarf irregular with large line-of-sight depth. Both are out of equilibrium. M31: SA(s)b with a ring at about 10 kpc and streams. M33: late-type spiral, possibly perturbed by a past M31 interaction.
- DR3 limits that DR4 targets: XP coverage only to $G \lesssim 17.65$, a scan-law sawtooth in the parallax zero point, severe confusion in crowded fields (p. 2).
- Why DR4 is better: longer baseline (smaller random proper-motion errors), denser quasar anchoring of Gaia-CRF4 (lower systematic floor), RVS and XP to fainter magnitudes.
- Logic of the paper: each galaxy is well characterised, so a failure "signals a survey limitation rather than an astrophysical uncertainty".

## 2. Sample selection (Sect. 2)
### 2.1 Spatial selection
Only `gaia_source` is used, not the `all_source_*` tables, to keep homogeneous, AGIS-dominated astrometry for kinematics (p. 2).

**Table 1** (centres and distances) and the base samples:
| Galaxy | $\alpha_0$ (deg) | $\delta_0$ (deg) | Distance (kpc) | Cone | Base sample |
|---|---|---|---|---|---|
| LMC | 81.28 | -69.78 | 49.6 | 15 deg, $G < 20.5$ | 20 005 601 |
| SMC | 12.75 | -73.12 | 62.8 | 10 deg, $G < 20.5$ | 4 231 915 |
| M31 | 10.68 | 41.27 | 785 | 2.5 deg | 275 579 (elliptical cut: 114 657) |
| M33 | 23.46 | 30.66 | 840 | 1.5 deg | 67 105 (elliptical cut: 32 595) |

(p. 2, p. 3) The paper also derives a new LMC kinematic centre, $(80.98^{+0.33}_{-0.07}, -69.30^{+0.04}_{-0.14})^\circ$ (Sect. 4.2). Elliptical cuts: axis ratio $q = 1/2$, position angle 53 deg for M31; $q = 0.5/0.7$, 65 deg for M33.

### 2.2 Removing Milky Way foreground
**LMC/SMC classifier (2.2.1).** Same method as the DR3 work of Jimenez-Arranz et al. (2023a,b):
- scikit-learn multi-layer perceptron trained on Gaia Object Generator (GOG) simulations from `gaiadr4.gaia_source_simulation`, which include the Clouds (p. 2).
- 11 inputs: positions, parallax and error, proper motions and errors, $G$, $G_\mathrm{BP}$, $G_\mathrm{RP}$. Three hidden layers of 6, 3 and 2 neurons, one output score $S \in [0,1]$ (p. 3). See [[Feed-forward neural networks, hidden layers, the two-layer network function and universal approximation]].
- Threshold $S_\mathrm{cut} = 0.01$, the DR3 "complete" threshold, here called "clean". Stricter cuts would remove stars in the tails of the proper-motion distribution and bias the kinematics.
- Result: **14 013 185** LMC and **2 356 728** SMC sources. SHAP analysis: proper motions dominate both classifiers.

**M31/M33 classifier (2.2.2).** GOG has no M31 or M33, so the training set is built without labels:
- UMAP 2D embedding of the same features for each galaxy; a polygon in the embedding defines the positive class (clearer for M33 than M31). Negatives are random Milky Way foreground stars from each footprint (p. 3).
- MLP with two hidden layers (64, 32 neurons), applied to the elliptical-cut subsamples, $S_\mathrm{cut} = 0.01$.
- Result: **52 190** M31 and **28 236** M33 sources. SHAP: $G_\mathrm{RP}$ dominates for M31, sky position for M33.
- The score $S$ is published in both member tables (footnote 2, p. 3).

### 2.3 Validation
**Table 2** (clean samples; parallax after bias correction in mas, proper motions in mas yr$^{-1}$, $V_\mathrm{los}$ in km s$^{-1}$; median and MAD) (p. 4):
| | $N$ | $N_{V_\mathrm{los}}$ | $\tilde\varpi$ | MAD | $\tilde\mu_{\alpha\ast}$ | MAD | $\tilde\mu_\delta$ | MAD | $\tilde V_\mathrm{los}$ | MAD |
|---|---|---|---|---|---|---|---|---|---|---|
| LMC | 14 013 185 | 209 766 | 0.021 | 0.120 | 1.802 | 0.206 | 0.334 | 0.313 | 264.1 | 22.2 |
| SMC | 2 356 728 | 31 659 | 0.020 | 0.113 | 0.700 | 0.165 | -1.234 | 0.109 | 147.8 | 20.1 |
| M31 | 52 190 | 33 | 0.085 | 0.778 | 0.006 | 0.649 | -0.132 | 0.729 | -235.3 | 65.7 |
| M33 | 28 236 | 22 | 0.016 | 0.536 | 0.049 | 0.337 | 0.003 | 0.323 | -128.5 | 48.8 |

| Check | LMC | SMC | M31 | M33 |
|---|---|---|---|---|
| ROC AUC (simulated test set) | 0.9997 (SMC identical) | | 0.9994 | 0.9998 |
| Precision-recall AUC | 0.9997 | | 0.9993 | 0.9998 |
| RR Lyrae recovered / validation sample | 30 866 / 32 445 (95.1%) | 3 961 / 4 170 (95.0%) | not feasible | not feasible |
| MW contamination from $V_\mathrm{los}$ | about 2% (lower limit), cut $V_\mathrm{los} < 125$ | about 2%, cut $< 75$ | about 15% (upper limit), cut $> -150$ | about 18%, cut $> -85$ |

(Table 3 and Sects. 2.3.1-2.3.2, p. 4.) The RR Lyrae validation starts from the 221 013 DR4 RR Lyrae with the same cones plus distance cuts of 40 (55) kpc ([[DPACP-274_RR_Lyrae]]). Contamination estimates use only the bright ($G \lesssim 17$) stars with $V_\mathrm{los}$, hence lower limits for the Clouds and upper limits for M31/M33. The removed "MW" samples show overdensities in the most crowded regions of each galaxy, from source confusion and blending.

> [!math]- Why 2% is a lower limit and 15% an upper limit (my step)
> Contamination is measured only on the subset with $V_\mathrm{los}$, which is limited to $G \lesssim 17$. The paper calls the Cloud value a lower limit for that reason, and the M31/M33 values upper limits because the velocity subset is tiny, bright and "may preferentially include brighter MW contaminants" (p. 4). (My step) The general point: a contamination rate measured on one magnitude range transfers to the full sample only if the member-to-foreground ratio does not change with magnitude, which it does in all four fields.

## 3. Gaia observable space (Sect. 3)
DR3 comparison samples: the DR3 complete samples for the Clouds (same $S_\mathrm{cut}$), and the same M31/M33 method applied to DR3, giving 48 361 and 19 863 sources (p. 4). Maps use orthographic coordinates $(x, y)$ (Appendix C.1).

> [!math]- Orthographic projection (Eq. C.1) and why it is used
> For a source at $(\alpha,\delta)$ and a centre $(\alpha_0,\delta_0)$ (p. 27):
> $$x = \cos\delta\,\sin(\alpha-\alpha_0),\qquad y = \sin\delta\cos\delta_0 - \cos\delta\sin\delta_0\cos(\alpha-\alpha_0).$$
> Proper motions transform with a rotation matrix $M$: $\boldsymbol\mu_{xy} = M^{T}\boldsymbol\mu_{\alpha\ast \delta}$ and $C_{\mu_{xy}} = M\,C_{\mu_{\alpha\ast \delta}}\,M^{T}$.
> (My step) $(x,y)$ are the first two components of the unit vector toward the star in a frame whose third axis points to the centre, so the projection is what a viewer at infinite distance sees: relative directions are kept and the field is locally Cartesian. The radial distance from the centre is $\sin\theta$ for angular separation $\theta$, against $\tan\theta$ for the gnomonic projection used for the quasar maps in Sect. 4.3 (footnote 5, p. 11); the two agree to first order for small $\theta$.

Findings (pp. 6-7):
- **Density:** better inner regions, especially the LMC bar. LMC clean sample from about 12.1 M (DR3) to about 14.0 M; SMC from about 2.2 M to about 2.4 M. The classifier does not recover LMC-SMC bridge stars reliably.
- **Parallax:** DR4 uses the per-source `tentative_parallax_bias` of `gaia_source`; DR3 a uniform -0.02 mas. The DR3 sawtooth is substantially reduced. Structures that coincide with overdensities (LMC bar, spiral features, inner SMC) remain and likely reflect residual biases. Expected mean parallaxes: 0.020 mas (LMC), 0.016 mas (SMC). See [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]].
- **Line-of-sight velocities:** about 31 k to about 210 k (LMC), about 4 k to about 32 k (SMC). Proper-motion sawtooth strongly suppressed; the LMC red-blue rotation pattern is clean.
- **M31/M33:** DR4 recovers the M31 bulge (stars classified as MW in DR3 are members now) and reduces outer contamination. Parallax maps show no trends, as expected at these distances.
- **Proper-motion distributions (Fig. 3):** background quasars appear around $(0,0)$ mas yr$^{-1}$ in the Cloud fields; M31 and M33 concentrate much more tightly around their systemic motions.

![gdr4 p203 dr3 dr4 clouds](../../../assets/images/gdr4_p203_dr3_dr4_clouds.png)
*Fig. 1 of DPACP-203, p. 5. DR3 vs DR4 density, bias-corrected parallax, proper motion, and $V_{\mathrm{los}}$ maps for the LMC (left) and SMC (right), showing suppression of the scanning-law sawtooth and 7x larger RV coverage.*

## 4. Internal kinematics (Sect. 4)
### 4.1 Method
A flat rotating disc, identical to the EDR3 PV model (p. 7):
- Centre $(\alpha_0,\delta_0)$, distance $D_0$, bulk proper motion $(\mu_{\alpha\ast,0},\mu_{\delta,0})$, bulk line-of-sight motion written as $\mu_{z,0} = V_{\mathrm{los},0}/D_0$ to share the proper-motion scale.
- Inclination $i$ ($0^\circ$ = face-on) and orientation $\Omega$, the position angle of the major axis from north through east; the rotation angle in the transformation is $\theta = \Omega - 90^\circ$.
- No net radial or vertical flow; rotation curve (Eq. 1):
$$v_\phi(R) = v_0\left[1 + \left(\frac{r_0}{R}\right)^{\alpha_\mathrm{RC}}\right]^{-1/\alpha_\mathrm{RC}}.$$

> [!math]- Limits of the rotation curve, Eq. 1 (my step)
> For $R \gg r_0$: $(r_0/R)^{\alpha} \to 0$, so $v_\phi \to v_0$, a flat outer curve. For $R \ll r_0$: $1 + (r_0/R)^\alpha \approx (r_0/R)^\alpha$, so $v_\phi \approx v_0\,[(r_0/R)^{\alpha}]^{-1/\alpha} = v_0 R/r_0$, solid-body rotation. $r_0$ is the turnover radius and $\alpha_\mathrm{RC}$ sets how sharp the turnover is: large $\alpha$ gives a sharp corner, small $\alpha$ a gradual bend. That is why the LMC slope dropping from about 5-6 (DR3) to 3.9 (DR4) means a softer turnover.

- LMC: all parameters free except $D_0 = 49.5$ kpc. M31/M33: only $\mu_{\alpha\ast,0}$, $\mu_{\delta,0}$, $i$, $\Omega$, $v_0$ free (footnote 4: leaving $D_0$ free for the LMC gives a kinematic distance close to 49.5 kpc but sensitive to $W_\mathrm{los}$).
- Data binned on sky; median per bin; errors by bootstrapping, giving a covariance $C_{\mu_{xy},i}$ per proper-motion bin and $\sigma_{V_\mathrm{los}}$ per velocity bin. Systematic floors of 0.01 mas yr$^{-1}$ and 2.5 km s$^{-1}$ added in quadrature ("approximately the same velocity scale at the distance of the LMC") (p. 8).

> [!math]- Fit statistic, Eq. 2, and the 0.01 mas/yr = 2.5 km/s equivalence
> $$\tilde\chi^2 = \sum_{i=1}^{N_\mu}(\Delta\boldsymbol\mu_i)^{T}\,C_{\mu_{xy},i}^{-1}\,(\Delta\boldsymbol\mu_i) + W_\mathrm{los}\sum_{j=1}^{N_\mathrm{los}}\frac{\Delta V_{\mathrm{los},j}^2}{\sigma_{V_\mathrm{los},j}^2},$$
> with $\Delta\boldsymbol\mu_i = (\mu_{x,i}-\mu_{x,m,i},\ \mu_{y,i}-\mu_{y,m,i})$ and $\Delta V_\mathrm{los} = V_\mathrm{los} - V_{\mathrm{los},m}$ (p. 8). The PDF prints $C_{\mu_{xy},i}$ without the inverse; a chi-square needs the inverse covariance, so I write it (my step). $W_\mathrm{los} = 10$ gives the much smaller velocity sample comparable weight; it was varied from 1 to 100 for the systematics.
>
> Scale check (my step): $v_t = 4.74\,\mu\,D$ with $\mu$ in mas yr$^{-1}$, $D$ in kpc, $v_t$ in km s$^{-1}$. At $D = 49.5$ kpc, $0.01$ mas yr$^{-1}$ gives $4.74 \times 0.01 \times 49.5 \approx 2.3$ km s$^{-1}$, which is why 0.01 mas yr$^{-1}$ and 2.5 km s$^{-1}$ are "approximately the same velocity scale" (Appendix F footnote 10 gives the 4.74 factor, p. 31).

**Table 5** (bins) (p. 8):
| Sample | Bins | Range | $N_\mathrm{min}$ per bin |
|---|---|---|---|
| LMC $(\mu_x,\mu_y)$ | 200 x 200 | $\lvert x\rvert,\lvert y\rvert < 8^\circ$ | 100 |
| LMC $V_\mathrm{los}$ | 60 x 60 | $\lvert x\rvert,\lvert y\rvert < 8^\circ$ | 20 |
| M31 | 40 x 40 | $\lvert x\rvert,\lvert y\rvert < 2^\circ$ | 25 |
| M33 | 40 x 40 | $\lvert x\rvert,\lvert y\rvert < 1^\circ$ | 10 |

- Warp test: after the global fit, 0.5 kpc radial rings with centre, bulk motion, $r_0$, $\alpha_\mathrm{RC}$ fixed; $i$, $\Omega$, $v_0$ free per ring.
- Systematics: LMC by varying $W_\mathrm{los}$ (1-100) and excluding the central 1-3 deg; M31/M33 by changing $N_\mathrm{min}$, $r_0$ over an order of magnitude, $\alpha_\mathrm{RC}$ and the proper-motion floor by factors of 2.
- In-plane velocities: rotate the orthographic frame by $\theta$ about $z$ (to the line of nodes), then by $i$ about $x'$. Individual distances are unusable, so every star is projected onto the disc plane ($z' = 0$) with an effective distance $D_{z'=0}$. Without measured $V_\mathrm{los}$, it is predicted from the disc model; including $V_\mathrm{los}$ adds the out-of-plane $v_{z'}$ (pp. 8-9).

### 4.2 LMC
**Table 4** (best-fit parameters; LMC errors systematic; M31/M33 first statistical, second systematic; brackets = fixed) (p. 8):
| | LMC | M31 | M33 |
|---|---|---|---|
| $\alpha_0$ (deg) | $80.98^{+0.33}_{-0.07}$ | [10.68] | [23.46] |
| $\delta_0$ (deg) | $-69.30^{+0.04}_{-0.14}$ | [41.27] | [30.66] |
| $\mu_{\alpha\ast,0}$ (mas yr$^{-1}$) | $1.843^{+0.006}_{-0.002}$ | $0.019^{+0.002\,+0.001}_{-0.007\,-0.002}$ | $0.067^{+0.004\,+0.001}_{-0.004\,-0.000}$ |
| $\mu_{\delta,0}$ (mas yr$^{-1}$) | $0.347^{+0.015}_{-0.004}$ | $-0.068^{+0.002\,+0.005}_{-0.017\,-0.004}$ | $0.009^{+0.003\,+0.001}_{-0.006\,-0.001}$ |
| $V_{\mathrm{los},0}$ (km s$^{-1}$) | $266^{+1}_{-0}$ | [-300] | [-180] |
| $i$ (deg) | $28.5^{+5.7}_{-2.8}$ | $80.0^{+5.2\,+0.2}_{-3.2\,-0.9}$ | $56.7^{+14.2\,+0.8}_{-8.1\,-3.0}$ |
| $\Omega$ (deg) | $318^{+7}_{-7}$ | $37^{+2\,+0}_{-2\,-1}$ | $211^{+14\,+0}_{-8\,-6}$ |
| $v_0$ (km s$^{-1}$) | $76^{+7}_{-3}$ | $221^{+210\,+12}_{-21\,-11}$ | $108^{+21\,+0}_{-27\,-3}$ |
| $r_0$ (kpc) | $2.7^{+0.4}_{-0.1}$ | [6.85] | [1.47] |
| $\alpha_\mathrm{RC}$ | $3.9^{+2.4}_{-1.0}$ | [2] | [2] |

The LMC and M33 rotate clockwise on the sky, M31 anti-clockwise. The M33 $\Omega$ is $211^{+14}_{-8}$ in Table 4 but $211^{+16}_{-15}$ in the text of Sect. 4.3 (p. 12); check which is final.

LMC results (p. 9):
- Centre agrees with the DR3 "centre free" value $(81.07^\circ, -69.41^\circ)$ and is about 0.4 deg from the van der Marel (2001) photometric centre.
- Geometry: $i$ from 34.08 deg (DR3) to $28.5$ deg; $\Omega$ from 309.92 deg to 318 deg. **Almost entirely due to adding $V_\mathrm{los}$**: a DR4 proper-motion-only fit gives $i = 34.2^\circ$, $\Omega = 311.0^\circ$, close to DR3. DR4 agrees better with the vertical-kinematics result $i = 24^\circ \pm 3^\circ$, $\Omega = 327^\circ \pm 3^\circ$ (Jimenez-Arranz et al. 2025).
- Velocity maps (Fig. 4; 12 116 762 versus 14 013 185 stars without $V_\mathrm{los}$, 30 749 versus 209 766 with): bar-driven $v_R$ quadrupole; inward motion and faster rotation where the spiral arm joins the bar; bimodal $v_{z'}$ consistent with the warp.
- Profiles (Fig. 5): $v_R$ inward at small radius, outward at large radius; its minimum ($R' \sim 2$ kpc DR4, 2.5 kpc DR3) marks the bar ($R'_\mathrm{bar} < 2.3$ kpc). Beyond about 6 kpc the DR4 rotation curve is about 20 km s$^{-1}$ lower than DR3, mostly because of the new disc parameters (applying DR4 parameters to DR3 data reduces the difference). The outer drop may reflect the axisymmetric model of a lopsided, warped disc.
- **In-plane velocity uncertainty: about 70 km s$^{-1}$ (DR3) to about 25 km s$^{-1}$ (DR4)** (Fig. 6). EDR3 had central dispersions above 100 km s$^{-1}$, an artefact of crowding; DR4 should reduce that inflation. The known underestimate of proper-motion errors in crowded fields (Fabricius et al. 2021) is not addressed.

![gdr4 p203 lmc vel uncert](../../../assets/images/gdr4_p203_lmc_vel_uncert.png)
*Fig. 6 of DPACP-203, p. 11. Median in-plane velocity uncertainties $\sigma_{v_R}$ (top) and $\sigma_{v_\phi}$ (bottom), DR3 left and DR4 right. Look at the DR3 scanning-law stripes and rings at 50-100 km s$^{-1}$, gone in DR4 at about 25 km s$^{-1}$.*

- Warp (Fig. 7): $i$ poorly constrained at the centre, minimum about 15 deg at $R' \sim 1$ kpc, rising to about 33 deg outside, crossing the global value at about 4 kpc. $\Omega$ rises from about 300 deg at the centre to about 320 deg at the bar edge, then stays near the global 318 deg (p. 10).

![gdr4 p203 lmc warp rings](../../../assets/images/gdr4_p203_lmc_warp_rings.png)
*Fig. 7 of DPACP-203, p. 11. Ring-by-ring fits of $i$, $\Omega$ and $v_\phi$ against LMC radius; dashed = global fit, grey = bar region. The $i$ dip near 1 kpc and the steady rise outward is the warp; uncertainties shrink with radius.*

### 4.3 M31 and M33
- Proper motions sit at Gaia's precision limit, so no star-by-star velocity maps. Spatial zero-point variations can mimic or cancel rotation, so they must be mapped first (p. 11).
- Zero-point map: Gaia-CRF4 quasars (`gaiadr4.gaia_crf4` joined on `source_id` to `gaiadr4.gaia_source`), gnomonic projection around each galaxy, a 501 x 501 grid of circular bins of radius about 2.5 arcmin over $\pm 5^\circ$; the median quasar proper motion per bin is the local zero point. **Fluctuation amplitude reduced by a factor of about 3 from DR3 to DR4**, thanks to more CRF4 quasars in the region and the longer baseline (p. 12). Same gain for M33 (Fig. E.1). See [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]].

![gdr4 p203 m31 qso zeropoint](../../../assets/images/gdr4_p203_m31_qso_zeropoint.png)
*Fig. 8 of DPACP-203, p. 13. CRF4 quasar counts and median $\mu_{\alpha\ast}$, $\mu_\delta$ over $\pm3^\circ$ around M31, DR3 (top) and DR4 (bottom), colour scale $\pm 0.05$ mas yr$^{-1}$. Compare the patchy DR3 maps with the flatter DR4 ones: this residual is what is subtracted before fitting M31's motion.*

- Fixed: centres from NED, $V_{\mathrm{los},0} = -300$ and $-180$ km s$^{-1}$ from H$\alpha$/HI, $r_0 = 6.85$ and 1.47 kpc (0.5 deg and 0.1 deg on sky), $\alpha_\mathrm{RC} = 2$. Statistical errors from 5000 bootstrap resamples (15.9 and 84.1 percentiles).
- **M31:** $(\mu_{\alpha\ast,0},\mu_{\delta,0}) = (19, -68)\ \mu$as yr$^{-1}$, $i = 80.0^\circ$ (larger than the HI kinematic 74 deg), $\Omega = 37^\circ$, $v_0 = 221$ km s$^{-1}$ with a large upper error because $v_0$ correlates with $i$ near edge-on.
- **M33:** $(67, 9)\ \mu$as yr$^{-1}$, $i = 56.7^\circ$, $\Omega = 211^\circ$, $v_0 = 108$ km s$^{-1}$, compatible with optical $i = 52^\circ$, $\Omega = 202^\circ$ (Kam et al. 2015).

| | DR3 (Rusterucci et al. 2024a), $\mu$as yr$^{-1}$ | DR4 (this paper) |
|---|---|---|
| M31 $\mu_{\alpha\ast,0}$ | $47 \pm 12_\mathrm{stat} \pm 51_\mathrm{sys}$ | 19 |
| M31 $\mu_{\delta,0}$ | $-29 \pm 9_\mathrm{stat} \pm 36_\mathrm{sys}$ | -68 |
| M33 $\mu_{\alpha\ast,0}$ | $67 \pm 13_\mathrm{stat} \pm 55_\mathrm{sys}$ | 67 |
| M33 $\mu_{\delta,0}$ | $-11 \pm 10_\mathrm{stat} \pm 35_\mathrm{sys}$ | 9 |

Consistent within the DR3 systematics; the M31 declination component differs from Wu et al. (2025).

**Population dependence** (p. 12):
| Sample | M31 $(\mu_{\alpha\ast,0},\mu_{\delta,0})$ ($\mu$as yr$^{-1}$) | M33 |
|---|---|---|
| blue | $(34^{+7}_{-18}, -25^{+1}_{-41})$ | $(64^{+18}_{-2}, 12^{+8}_{-12})$ |
| red | $(34^{+8}_{-17}, -56^{+21}_{-10})$ | $(71^{+11}_{-9}, 6^{+14}_{-5})$ |
| full (fiducial) | $(19, -68)$ | $(67, 9)$ |

Since red and blue are subsets of the full sample, agreement should be better than $1\sigma$; it is not. The quoted systematics do not include this sample-selection dependence.

- Rotation curves (Fig. 9) are scattered; the model is compared with HI (M31, Chemin et al. 2009) and H$\alpha$ (M33, Kam et al. 2015). Where the model lags the gas, asymmetric drift may be at work. Line-integral convolution maps (Fig. 10) show the modelled ordered rotation; measured arrows are more irregular (p. 13).

![gdr4 p203 m31 m33 rotcurves](../../../assets/images/gdr4_p203_m31_m33_rotcurves.png)
*Fig. 9 of DPACP-203, p. 14. M31 (top) and M33 (bottom): gas rotation curve (black), model with fixed shape (blue line), bootstrapped binned medians (crosses). Note the scatter of the binned points, which is why only a global $v_0$ is fitted. (The x-axis label "LMC galactocentric radial distance" is as printed in the PDF.)*

### 4.4 SMC
- No flat-disc model. Subtract the bulk motion and the perspective contraction from the recession velocity, with $D = 62.8$ kpc, $V_\mathrm{los} = 145.6$ km s$^{-1}$, centre $(12.75^\circ, -73.12^\circ)$ (p. 13).
- RGB stars only (young stars are clumpy); bulk motion from the RGB median, $(0.663, -1.243)$ mas yr$^{-1}$, slightly different from the full-sample $(0.700, -1.234)$.
- **Coherent radial expansion, amplitude rising at about 50 $\mu$as yr$^{-1}$ per degree, about 14 km s$^{-1}$ kpc$^{-1}$** (p. 14). Interpreted as stellar feedback from one star-formation episode (the HI shells) plus LMC tides. A possible rotation signature is left open.

> [!math]- Converting 50 µas/yr per degree to km/s per kpc (my step)
> A gradient $d\mu/d\theta = 50\ \mu\mathrm{as\,yr^{-1}\,deg^{-1}}$. In velocity, $dv/d\theta = 4.74 \times 0.050 \times 62.8 \approx 14.9$ km s$^{-1}$ per degree. One degree at 62.8 kpc is $62.8 \times \pi/180 \approx 1.10$ kpc. So $dv/dR \approx 14.9/1.10 \approx 13.5$ km s$^{-1}$ kpc$^{-1}$, the paper's "about 14". Note the distance cancels: $dv/dR = 4.74\,(d\mu/d\theta)\,(180/\pi)$ with $d\mu/d\theta$ in mas yr$^{-1}$ deg$^{-1}$.
>
> Perspective contraction: a galaxy receding at $V_\mathrm{los}$ shrinks on the sky, giving an apparent inward proper motion $\boldsymbol\mu \approx -(V_\mathrm{los}/4.74D)\,\boldsymbol\rho$ at angular offset $\boldsymbol\rho$ (radians). This mimics contraction and must be removed before reading expansion.

![gdr4 p203 smc expansion](../../../assets/images/gdr4_p203_smc_expansion.png)
*Fig. 11 of DPACP-203, p. 15. Residual proper motions of SMC RGB stars after removing bulk motion and perspective contraction, DR3 (left) and DR4 (right), arrows for 0.1 deg bins with more than 300 stars. The DR4 field is a clean radial outflow; the DR3 one is noisier.*

## 5. Crowded fields (Sect. 5)
- Gaia's astrometric crowding limit is about $1.05\times10^6$ objects deg$^{-2}$, one source per 12 arcsec$^2$ (p. 14). See [[Crowding limitation]].
- Service Interface Function (SIF) images: full 2D Sky Mapper images of selected fields, processed by a dedicated pipeline. The FPR added about half a million sources in $\omega$ Cen. DR4 releases nine fields: $\omega$ Cen, Baade's Window, LMC, SMC, Sagittarius I, 47 Tuc, M22, NGC 4372, M4. See [[Gaia DR4 crowded-field catalogue from SIF Sky Mapper images in nine dense regions]] and [[DPACP-204_Crowded_Field_Image_Analysis]].
- In one LMC bar SIF footprint (about 1.4 x 0.2 deg, `image_id = 1795009345098070427`): **`crowded_field_source` adds 50 103 sources to the 40 175 from `gaia_source`**. Their proper-motion uncertainties are systematically larger and more broadly distributed (Fig. 13) (p. 16).

![gdr4 p203 lmc sif recovery](../../../assets/images/gdr4_p203_lmc_sif_recovery.png)
*Fig. 12 of DPACP-203, p. 16. LMC Gaia DR4 flux reconstruction (left) and zoom on a $1.4^\circ \times 0.2^\circ$ LMC bar SIF footprint (right) showing 40 175 nominal sources (top), +50 103 SIF-CF sources (middle), and the raw SIF image (bottom).*

## 6. Limitations and lessons (Sect. 6)
### 6.1.1 GSP-Phot from XP
Standard GSP-Phot converges to foreground Milky Way dwarf solutions with too-small distances for most members. All members were reprocessed with distance priors at 49.6, 62.8, 785 and 840 kpc, no magnitude limit; results are in the two member tables, while the standard outputs stay in `gaiadr4.ap_xp` (p. 16). See [[GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones]].

### 6.1.2 Abundances from XP
XGBoost trained on APOGEE DR17 red giants ($T_\mathrm{eff} < 5400$ K, $\log g < 4.1$), separate models for [M/H], [$\alpha$/Fe], [Mg/Fe], [Ca/Fe]. Individual predictions look plausible, but the ensemble average over shuffled trainings is essentially constant across the LMC. Alternative XP fitting does not help. The conclusion is limited to these faint stars (pp. 16-17).

### 6.1.3 GSP-Spec
| Comparison with APOGEE DR17 (LMC) | Median offset | MAD |
|---|---|---|
| calibrated GSP-Spec [M/H], General Sample | about 0.15 dex | 0.26 dex |
| uncalibrated [M/H], all populations | -0.02 dex | 0.3 dex |
| uncalibrated, blue-loop stars | 0.0 dex | scatter > 0.4 dex |
| uncalibrated, AGB stars | about -0.3 dex | scatter > 0.4 dex |
| Milky Way stars (by $V_\mathrm{los}$) | 0.02 dex | 0.1 dex |

More than about 35 000 stars in common, about 3000 with $V_\mathrm{los}$ of 180-350 km s$^{-1}$. Mean S/N about 18 for blue-loop stars, about 7 for AGB stars. The calibration is tuned for high-S/N Milky Way stars, so the paper does not use GSP-Spec metallicities for the Clouds. $T_\mathrm{eff}$ and $\log g$ are reliable for thousands of stars, almost 1000 in the Medium and High Quality samples (p. 17). See [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]].

### 6.2 Populations in the CMD
CMD polygons in ($G_\mathrm{BP}-G_\mathrm{RP}$, $G$) (p. 17):
| Galaxy | Blue polygon | Red polygon |
|---|---|---|
| M31 | [-1,20.5], [0.6,20.5], [0.6,16], [-1,16] | [1.3,20.5], [2.25,18], [2.9,19], [2.45,20.5] |
| M33 | [-1,20.5], [0.5,20.5], [0.5,16], [-1,16] | [1.1,20.5], [2.05,18], [2.9,19], [2.45,20.5] |

M31: the blue disc is more extended; red stars outline the bulge. M33: multi-armed spiral, much clearer in blue (clumps of star formation); red shows no $m = 2$ pattern, unlike WISE and HST, because optical Gaia is more affected by extinction and shallower.

![gdr4 p203 m31 m33 cmd morph](../../../assets/images/gdr4_p203_m31_m33_cmd_morph.png)
*Fig. 14 of DPACP-203, p. 18. CMD selections (left) and sky maps of blue (middle) and red (right) stars for M31 (top) and M33 (bottom). Look at the M31 bulge in red and the clumpy M33 spiral in blue.*

## 7. Legacy tables (Sect. 7)
| Table | Content |
|---|---|
| `gaiadr4.lmc_smc_members` | LMC and SMC membership (score $S$), in-plane coordinates and velocities from each galaxy's geometry, dedicated GSP-Phot parameters |
| `gaiadr4.m31_m33_members` | M31 and M33 membership, astrometry, dedicated GSP-Phot parameters |

Neither duplicates `gaia_source` astrometry/photometry or the standard `ap_xp` outputs (p. 17). Row counts from documentation Table 18.19: 24 019 393 and 147 252 (doc p. 1373). Both are PV convenience tables (peer reviewed, not DPAC-validated).

## 8. Conclusions (Sect. 8)
Clean samples in the archive; scanning-law sawtooth suppressed; tighter LMC profiles; LMC warp ($i$ from about 15 deg to about 33 deg, $\Omega$ from about 300 deg to about 320 deg) and refined centre; M31/M33 zero-point fluctuations down by about 3; M31 and M33 systemic motions with stat and sys errors (sample-selection dependence not included); detected rotation in both; SMC radial expansion; SIF adds completeness at lower precision; XP abundances too noisy; GSP-Spec needs dedicated calibration; colour-dependent morphology and kinematics (pp. 18-19).

## Appendix F: RV-selected LMC sample
About 23 000 stars with accurate RVs (p. 31):
1. `rv_median_robust` (transit outliers excluded) with at least six contributing transits;
2. $G_\mathrm{RVS} < 13.8$;
3. RV template $T_\mathrm{eff} > 3500$ K, against template mismatch for faint M stars;
4. median RV in 180-350 km s$^{-1}$ to remove foreground.

## Using it
All untested; tables and columns as printed in the paper.

```sql
-- untested: LMC base sample, Appendix A (p. 26)
SELECT * FROM gaiadr4.gaia_source AS g
WHERE DISTANCE(g.ra, g.dec, 81.28, -69.78) <= 15
  AND g.parallax IS NOT NULL
  AND g.phot_g_mean_mag IS NOT NULL
  AND g.phot_bp_mean_mag IS NOT NULL
  AND g.phot_rp_mean_mag IS NOT NULL
  AND g.phot_g_mean_mag < 20.5
```

```sql
-- untested: member catalogues (Appendix A); replace * by the columns you need
SELECT * FROM gaiadr4.lmc_smc_members
SELECT * FROM gaiadr4.m31_m33_members
```

```sql
-- untested: CRF4 quasars around M31 for a local proper-motion zero point (Sect. 4.3)
SELECT g.source_id, g.ra, g.dec, g.pmra, g.pmdec, g.pmra_error, g.pmdec_error
FROM gaiadr4.gaia_crf4 AS q
JOIN gaiadr4.gaia_source AS g ON q.source_id = g.source_id
WHERE DISTANCE(g.ra, g.dec, 10.68, 41.27) <= 5
```

```python
# untested: orthographic coordinates (Eq. C.1) and a zero-point correction
import numpy as np
def ortho(ra, dec, ra0, dec0):
    a, d, a0, d0 = map(np.radians, (ra, dec, ra0, dec0))
    x = np.cos(d) * np.sin(a - a0)
    y = np.sin(d) * np.cos(d0) - np.cos(d) * np.sin(d0) * np.cos(a - a0)
    return np.degrees(x), np.degrees(y)
# subtract the median quasar pmra, pmdec in each bin from the member proper motions
```

## Caveats
- Standard GSP-Phot parameters in `ap_xp` are wrong for these galaxies (foreground-dwarf solutions); use the member-table parameters.
- XP-based [M/H] and [$\alpha$/Fe] are noise-dominated for LMC members.
- Calibrated GSP-Spec [M/H] is offset by about 0.15 dex (MAD 0.26) for LMC stars.
- Parallax structures that follow overdensities (LMC bar, spirals, inner SMC) remain and likely reflect residual biases.
- M31 systemic proper motion depends on blue versus red selection beyond the quoted errors; the systematics omit this.
- The classifier does not recover LMC-SMC bridge stars.
- Contamination: lower limit about 2% for the Clouds, upper limit about 15% (M31) and 18% (M33).
- SIF crowded-field sources have larger, broader proper-motion uncertainties; the underestimate of proper-motion errors in crowded fields is not addressed.
- The axisymmetric LMC model may cause the outer rotation-curve drop.
- M33 $\Omega$ error differs between Table 4 and Sect. 4.3 (check p. 12).

## Thesis angle
- The zero-point mapping with CRF4 quasars (501 x 501 bins, median per bin) is a transferable recipe for any small-signal astrometric measurement, including checking whether a host-star field has a local proper-motion offset before trusting a tiny acceleration or orbit signal. The factor-3 drop in fluctuations from DR3 to DR4 sets the scale of what remains.
- The paper is a reminder that `gaia_source` astrometry is not homogeneous in crowded fields and that `crowded_field_source` precision is worse: avoid SIF-origin hosts for astrometric planet searches.
- `tentative_parallax_bias` is used per source here; for nearby planet hosts the same column applies.
- The dedicated GSP-Phot reprocessing shows that wrong distance priors give wrong parameters; for planet hosts with good parallaxes this is less of a concern, but for distant or faint hosts check the prior.
- Open item: the colour dependence of M31 systemic motions (sample selection versus colour-dependent astrometric effects) is unresolved; a colour-dependent systematic would matter for faint red M-dwarf hosts too.

## Points to remember
- Four benchmarks: LMC 49.6 kpc, SMC 62.8 kpc, M31 785 kpc, M33 840 kpc.
- MLP classifiers, $S_\mathrm{cut} = 0.01$; GOG training for the Clouds, UMAP-defined training for M31/M33.
- Clean samples: 14 013 185 (LMC), 2 356 728 (SMC), 52 190 (M31), 28 236 (M33).
- RR Lyrae completeness about 95%; MW contamination about 2% (Clouds, lower limit), 15% and 18% (M31, M33, upper limits).
- LMC $V_\mathrm{los}$ sample about 31 k to about 210 k; in-plane errors about 70 to about 25 km s$^{-1}$.
- LMC: $i = 28.5^\circ$, $\Omega = 318^\circ$ thanks to $V_\mathrm{los}$; proper motions alone give $34.2^\circ$, $311.0^\circ$.
- LMC warp: $i$ about 15 deg at 1 kpc to about 33 deg outside.
- M31 $(19,-68)$, M33 $(67,9)$ $\mu$as yr$^{-1}$; rotation detected in both.
- Quasar zero-point fluctuations around M31 reduced by about 3 relative to DR3.
- SMC radial expansion about 50 $\mu$as yr$^{-1}$ deg$^{-1}$, about 14 km s$^{-1}$ kpc$^{-1}$.
- One LMC bar SIF field: +50 103 sources on top of 40 175.
- Tables `lmc_smc_members` and `m31_m33_members` carry $S$ and dedicated GSP-Phot.

## Questions to check yourself
1. Why GOG training for the Clouds but UMAP for M31/M33?
2. What does $S_\mathrm{cut} = 0.01$ trade, and why not a stricter cut?
3. How was completeness measured for the Clouds, and why not for M31/M33?
4. What changed the LMC inclination and orientation from DR3 to DR4?
5. Write the rotation curve of Eq. 1 and give its small- and large-$R$ limits.
6. Why must the proper-motion zero point be mapped before fitting M31 rotation, and how was it done?
7. How do the M31 blue and red systemic motions compare with the full sample, and why is that worrying?
8. Convert the SMC expansion gradient to km s$^{-1}$ kpc$^{-1}$.
9. Why does standard GSP-Phot fail here, and where are the corrected parameters?
10. What does SIF processing add in the LMC bar, at what cost?
11. Why does the paper not use calibrated GSP-Spec metallicities for the Clouds?

> [!example]- Answers
> 1. GOG simulations include the Clouds but not M31/M33, so M31/M33 positives had to come from an unsupervised UMAP embedding (p. 3).
> 2. Completeness against purity; stricter cuts remove stars in the proper-motion tails and bias spatial distribution and kinematics (p. 3).
> 3. Recovery of DR4 RR Lyrae with distances (about 95%); too few RR Lyrae and Cepheids are detected at M31/M33 distances (p. 4).
> 4. Adding line-of-sight velocities; proper motions alone give the DR3-like $34.2^\circ$, $311.0^\circ$ (p. 9).
> 5. $v_\phi = v_0[1+(r_0/R)^{\alpha}]^{-1/\alpha}$; $v_\phi \approx v_0R/r_0$ for $R \ll r_0$, $\to v_0$ for $R \gg r_0$ (p. 7).
> 6. Local zero-point variations can mimic or cancel rotation; median CRF4 quasar proper motions in 501 x 501 bins of radius about 2.5 arcmin over $\pm5^\circ$ (pp. 11-12).
> 7. Blue $(34,-25)$, red $(34,-56)$, full $(19,-68)$ $\mu$as yr$^{-1}$; subsets of one sample should agree within $1\sigma$, so sample selection or colour-dependent systematics matter (p. 12).
> 8. $4.74 \times 0.050 \times (180/\pi) \approx 13.6$, about 14 km s$^{-1}$ kpc$^{-1}$ (p. 14).
> 9. It converges to foreground dwarf solutions with small distances; dedicated distance-prior runs are in `lmc_smc_members` and `m31_m33_members` (p. 16).
> 10. 50 103 extra sources beyond 40 175, with larger and broader proper-motion uncertainties (pp. 14-16).
> 11. Offset about 0.15 dex and MAD 0.26 dex against APOGEE for the low-S/N LMC stars; the calibration is tuned for high-S/N Milky Way stars (p. 17).

## Linked References
- [[Local Group galaxy kinematics in Gaia DR4, from Magellanic Clouds to M31 and M33]]
- [[DPACP-294_Geometry_of_the_LMC]]
- [[DPACP-204_Crowded_Field_Image_Analysis]]
- [[DPACP-309_Global_Patterns_in_the_Quasar_Proper_Motions]]
- [[DPACP-297_Content_and_Properties]]
- [[14_Gaia_ESA_Archive_and_Performance_Verification]]
- [[Gaia_DR4_MOC]]
