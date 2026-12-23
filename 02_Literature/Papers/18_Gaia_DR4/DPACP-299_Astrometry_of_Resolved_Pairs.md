---
layout: "default"
title: "DPACP-299_Astrometry_of_Resolved_Pairs"
---
# DPACP-299 Astrometry of Resolved Pairs

## Metadata
- **Authors**: K. Dsilva, A. Jorissen, G. Sadowski, C. Siopis, J. Sahlmann, J. Portell i Mora, F. Arenou, C. Babusiaux, P. Gavras, U. Bastian, N. Leclerc, B. Holl, and P. Panuzzo (13 authors).
- **Journal / ID**: Astronomy & Astrophysics, Gaia DR4 special issue, manuscript `output` (DPACP-299), dated 1 December 2026.
- **Status**: Proofs / submitted.
- **PDF**: DR4-DPACP-299-Astrometry_of_resolved_pairs.pdf

> **Source check (2026-12-02, pass 2).** Read pages 1-24 in full: abstract, Sect. 1 (Introduction), Sect. 2 (Astrometric models and 2.1 Solution types), Sect. 3 (Input list), Sect. 4 (Pipeline, BIC, model selection, post-processing), Sect. 5 (Statistical properties: parallaxes, separations, efficiency), Sect. 6 (Artifacts 6.1-6.7), Sect. 7 (Validation against speckle and 480 `resolved_pair_orbit` solutions), Sect. 8 (Higher multiplicity: `nss_multiplicity`, Table 3 cross-matches, Table 4 SOAR speckle triples, HD 145483 AB quadruplet), Sect. 9 (Conclusions), and Appendices A, B, and C.1. All counts, equations, solution codes, column names, and caveats come directly from the PDF. Derivations fill algebraic steps where marked "(my step)".

## Executive Summary
DPACP-299 introduces Gaia DR4's first dedicated simultaneous astrometric processing of spatially resolved stellar pairs with angular separations $120\,\mathrm{mas} \lesssim \rho < 4''$ (p. 1, p. 20). In Gaia DR3, resolved components were fitted independently as single stars, ignoring shared transits and forcing users to infer physical association a posteriori. In DR4, starting from **170 697 312** candidate pairs ($\varpi > 0.1$ mas, $\rho < 4''$, $G_2 \le 20$), the pipeline fits both stars jointly with six nested kinematic models up to 17 parameters, selected by BIC plus astrophysical plausibility checks (pp. 2-5).

The resulting `nss_resolved_pair` and `nss_resolved_pair_supp` tables publish **22 829 105 physical pairs** alongside **10 487 303 optical pairs** in `optical_pair` (abstract quotes ~9.9 million optical pairs after cuts) (p. 1, p. 20, Table 3). Pairs whose acceleration vectors fail to point toward each other (the centre of mass) are re-categorised as `DiverseAcceleration` (`DA`, 471 765) or `DiverseJerk` (`DJ`, 473 758), flagging **945 523 candidate hierarchical triples** (**4.1%** of physical pairs), of which **135 967** (**14.4%**) already cross-match to unresolved orbits in `nss_two_body_orbit` (pp. 18-20). See [[07_Non-Single_Stars]] Sect. 11.4 and [[Resolved pairs in Gaia DR4, common-parallax fits and the nss_resolved_pair table]] for the documentation counterpart.

## 1. Introduction: Why Joint Two-Star Astrometry Is New in DR4
Roughly half of solar-type stars have at least one companion, and multiplicity rises with primary mass until triples are the norm for massive stars (pp. 1-2). In Gaia DR3, NSS modelling was limited to unresolved single-source photocentres; resolved pairs were treated as independent single stars, leaving inter-component covariances unmodelled and physical association untested. In DR4, both components keep their own epoch observations (even when originating from multiple peaks in the same transit), but are fitted simultaneously with a common parallax (when physical), making physical association a direct outcome of the fit. As in the unresolved binary pipeline ([[DPACP-216_Astrometric_Binaries\|DPACP-216]]), chromaticity is not modelled in DR4 resolved-pair processing and is deferred to DR5 (p. 2).

## 2. Astrometric Models and Solution Types

### 2.1 Fundamental 17-Parameter Model and Epoch Conventions
All models are nested subsets of one 17-parameter along-scan (AL) model evaluated at reference epoch $t_0 = \mathrm{J2017.5}$ (p. 2, Eqs. 1-6):
$$w_i = a_i\sin\theta_i + d_i\cos\theta_i, \qquad i \in \{1, 2\}$$
$$a_i = \varpi f_{a,i} + a_{0,i} + \mu_{\alpha^\star,i}\Delta t + \frac{1}{2}\dot{\mu}_{\alpha^\star,i}\left(\Delta t^2 - T_A^2\right) + \frac{1}{6}\ddot{\mu}_{\alpha^\star,i}\left(\Delta t^2 - T_B^2\right)\Delta t$$
with an analogous equation for $d_i$, where $\varpi$ is the common parallax, $(f_{a,i}, f_{d,i})$ are the parallax factors, $(a_{0,i}, d_{0,i})$ are offsets from the AGIS reference positions $(\alpha^{\rm ref}_{\star,i}, \delta^{\rm ref}_i)$, and $T_A, T_B$ are the decorrelation constants ($T_A = 1.5$ yr, $T_B = 2.0$ yr, vanishing at J2016.0/J2019.0 and J2015.5/J2017.5/J2019.5 respectively). The secondary is reparametrised differentially relative to the primary (`ra_diff`, `dec_diff`, differential proper motions, accelerations, and jerks).

> [!math]- Derivation: exact $\Delta t = 0$ positions in `nss_resolved_pair` vs decoupled midpoints in `nss_acceleration_astro`
> Setting $\Delta t = 0$ in Eq. 2 (ignoring parallax) leaves the $-T_A^2$ term non-zero (p. 2, Eq. 3):
> $$a_{i,\Delta t=0} = a_{0,i} - \frac{1}{2}\dot{\mu}_{\alpha^\star,i} T_A^2, \qquad d_{i,\Delta t=0} = d_{0,i} - \frac{1}{2}\dot{\mu}_{\delta,i} T_A^2.$$
> In `nss_acceleration_astro`, the published position uses $(a_{0,i}, d_{0,i})$ directly, which equals the midpoint of the fitted positions at $\Delta t = \pm T_A$ (J2016.0 and J2019.0) where $\Delta t^2 - T_A^2 = 0$, decoupling position from acceleration (p. 3). Likewise, $(\mu_{\alpha^\star,i}, \mu_{\delta,i})$ equals the mean annual motion between $\Delta t = \pm T_B$ (J2015.5 and J2019.5), decoupling proper motion from jerk.
>
> By contrast, `nss_resolved_pair` evaluates `ra_primary` and `dec_primary` at exact $\Delta t = 0$ (J2017.5) by including the $-\frac{1}{2}\dot{\mu} T_A^2$ term (Eqs. 4-6, p. 2):
> $$\texttt{ra\_primary} = \alpha^{\rm ref}_1 + a_{1,\Delta t=0}/\cos(\texttt{dec\_primary}), \qquad \texttt{dec\_primary} = \delta^{\rm ref}_1 + d_{1,\Delta t=0}$$
> $$\rho_a(\Delta t = 0) = (\alpha^{\rm ref}_{\star,2} - \alpha^{\rm ref}_{\star,1}) + a_{0,2} - a_{0,1} - \frac{1}{2}(\dot{\mu}_{\alpha^\star,2} - \dot{\mu}_{\alpha^\star,1})T_A^2.$$
> Note carefully: `ra_primary_offset` and `dec_primary_offset` store $a_{0,1}, d_{0,1}$ (WITHOUT the $T_A^2$ shift), and the published proper motions store $(\mu_{\alpha^\star,i}, \mu_{\delta,i})$ (NOT corrected by $T_B^2$). This yields exact instantaneous separations $\rho(\Delta t = 0)$ for double-star astrometry at the cost of strong correlations between $(a_{0,i}, d_{0,i})$ and $(\dot{\mu}_{\alpha^\star,i}, \dot{\mu}_{\delta,i})$ (pp. 2-3).

### 2.2 Six Nested Solution Types plus `DA` and `DJ` (Sect. 2.1, Table 3)

| Code | `solution_type` | Params | Physical meaning | Published count (Table 3, p. 20) |
|---|---|---:|---|---:|
| `FX` | `ResolvedPairFixed` | 7 | Common $\varpi$, common PM (fixed relative position) | 20 032 214 |
| `LN` | `ResolvedPairLinear` | 9 | Common $\varpi$, different PMs (linear relative motion) | 1 844 267 |
| `OP` | `OpticalPair` | 10 | Independent $\varpi$ ($\ge 3\sigma$ apart) and PMs (unrelated) | 10 487 303 (`optical_pair`; ~9.9M in abstract) |
| `AC` | `ResolvedPairAcceleration` | 13 | Common $\varpi$, different PMs, mutual constant acceleration | 4 932 |
| `OA` | `OpticalPairAcceleration` | 14 | Independent $\varpi$, one/both accelerating (unrelated) | (optical table) |
| `JK` | `ResolvedPairJerk` | 17 | Common $\varpi$, different PMs, mutual acceleration + jerk | 2 169 |
| `DA` | `DiverseAcceleration` | 13 | Re-categorised `AC`: acceleration vectors do NOT point to CoM (triple candidate) | 471 765 |
| `DJ` | `DiverseJerk` | 17 | Re-categorised `JK`: acceleration/jerk vectors do NOT point to CoM (triple candidate) | 473 758 |
| **Total physical** | `nss_resolved_pair` (+ `_supp`) | - | `FX` + `LN` + `AC` + `JK` + `DA` + `DJ` | **22 829 105** |

## 3. Input List (Sect. 3)
Starting from **1 220 538 959** astrometric sources with $\varpi > 0.1$ mas (no parallax-SNR cut, because improving parallax is a primary goal), all pairs with angular separation $\rho < 4''$ (via the haversine law, Eq. 7, p. 3) and secondary $G_2 \le 20$ were collected, with the brighter star designated primary. No cap was placed on how many pairs a single `source_id` may belong to, nor were crowded regions excluded. This yielded **170 697 312 unique pairs**, all recorded in `nss_multiplicity` (p. 3). Pairs with $\rho < 500$ mas have a high fraction of multi-peak transits (`ipd_frac_multi_peak` sum across both components reaching 200%), and bright close pairs are depleted by instrumental windowing (Fig. 1, p. 4). After post-processing, **22 829 105** physical pairs remain.

## 4. Astrometric Processing Pipeline (Sect. 4 and Appendix C)

### 4.1 Transit Processing and Blending (Sect. 4.1)
Peak-to-`source_id` association is done upstream (mismatches still occur). Because Gaia astrometry is 1D along-scan, the fainter secondary often has far fewer usable transits than the primary, especially at **$\rho = 500\text{-}700$ mas** where peaks frequently blend (p. 4).

### 4.2 BIC Formalism and Model Selection (Sects. 4.2-4.3)
Fits use the AGIS secondary-source solver on perspective-corrected, CCD-binned transits with `tuwe` (no chromaticity, no parallax bias correction). Outliers are flagged by Huber downweighting and then dropped (weight 0 or 1) for the final update so degrees of freedom are exact. No solution is computed if either component has fewer usable transits than model parameters (p. 5).

Minimising the jitter-augmented $\hat{\chi}^2$ gives $\ln L = -\frac{1}{2}\hat{\chi}^2 - \ln L_0$ with $\ln L_0 = \sum_{i,l}\ln\sqrt{2\pi\epsilon_{ {\rm total},i,l}^2}$, and $\mathrm{BIC} = -2\ln L + k\ln n$ (Eqs. 8-10, p. 4; see [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]). Two caveats on BIC assumptions: (1) CCD-binning removes per-CCD correlation, though the original run had a defective filter fixed in `_supp`; (2) binning cuts $n$ by 8-9x, so $n \gg k$ does not always hold (p. 4).

**Eligibility filters and decision tree (Sect. 4.3, p. 5)**:
1. Acceleration/jerk models require acceleration or jerk vector significance $\ge 3\sigma$ (accounting for 2D covariance) AND parallax significance $\varpi/\sigma_\varpi \ge 20$.
2. Optical models (`OP`, `OA`) require $\lvert\varpi_1 - \varpi_2\rvert / \sqrt{\sigma_{\varpi,1}^2 + \sigma_{\varpi,2}^2} \ge 3$ (Eq. C.1, p. 24).
3. Among eligible models, all with $\Delta\mathrm{BIC} \equiv \mathrm{BIC} - \mathrm{BIC}_{\min} \le 10$ (Jeffreys' decisive scale) are shortlisted, and the **simplest model** (fewest parameters) is selected.
4. **Centre-of-mass geometry test**: Genuine `AC`/`JK` pairs must have acceleration vectors pointing toward each other (within broad tolerances for eccentric orbits). Pairs failing this test are re-categorised as `DA` or `DJ` (higher-multiplicity candidates).

### 4.3 Post-Processing and Orbital-Velocity Cut (Sect. 4.4 and Appendix C.1)
Post-processing removes unphysical offsets, out-of-range separations, physical accelerations $\lvert\dot{\mu}\rvert/\varpi > 10\,\mathrm{au\,yr^{-2}}$ for `DA`/`DJ`, and `LN` pairs whose relative proper motion implies $M_1 + M_2 > 100\,M_\odot$ (p. 5, p. 12, p. 24).

> [!math]- Derivation: orbital-velocity upper bound for `LN` pairs (Appendix C.1, Eqs. C.2-C.5)
> For distant pairs, the `OP` parallax-difference test $\lvert\varpi_1-\varpi_2\rvert/\sqrt{\sigma_1^2+\sigma_2^2} \ge 3$ loses power, so unrelated optical pairs fall into the simpler 9-parameter `LN` bucket. For a bound binary with semi-major axis $a$ (au) and period $P$ (yr), circular orbital speed in $\mathrm{au\,yr^{-1}}$ is:
> $$v_{\rm orb} = \frac{2\pi a}{P} = 2\pi\left(\frac{M_1 + M_2}{a}\right)^{1/2}.$$
> Without radial velocities, the tangential relative velocity gives a lower bound $v_{\rm orb} \ge \Delta\mu / \varpi$ (in $\mathrm{au\,yr^{-1}}$, where $\Delta\mu = \sqrt{(\mu_{\alpha^\star,1}-\mu_{\alpha^\star,2})^2 + (\mu_{\delta,1}-\mu_{\delta,2})^2}$ in $\mathrm{mas\,yr^{-1}}$ and $\varpi$ in mas). Approximating $a \sim \rho/\varpi$ (with $\rho$ in mas) and substituting into $v_{\rm orb} \ge \Delta\mu/\varpi$ (my step):
> $$\frac{\Delta\mu}{\varpi} \le 2\pi\left(\frac{M_1 + M_2}{\rho/\varpi}\right)^{1/2} \implies \Delta\mu \le 2\pi (M_1 + M_2)^{1/2}\,\frac{\varpi^{3/2}}{\rho^{1/2}}$$
> (Eq. C.5, p. 24). Writing the bound on $\Delta\mu$ rather than dividing by $\varpi$ avoids division bias when $\varpi/\sigma_\varpi < 3$. Setting $M_1 + M_2 = 100\,M_\odot$ rejects distant chance alignments polluting `LN`.

![gdr4 p299 sky density](../../../assets/images/gdr4_p299_sky_density.png)
*Fig. 2 of DPACP-299, p. 5. Combined HEALPix sky density of post-processed resolved pairs in Galactic coordinates (Mollweide projection, log scale), tracing the Galactic disc, bulge, and Magellanic Clouds. `FX` dominates in the bulge and Magellanic Clouds, whereas `DA`/`DJ` concentrate nearby due to $\varpi/\sigma_\varpi \ge 20$.*

## 5. Statistical Properties of the Solutions (Sect. 5 and Appendix B)

### 5.1 Parallaxes, Pulls, and the AGIS Error-Scale Mismatch (Sect. 5.1)
Comparing joint pair parallaxes $\varpi_{\rm pair}$ against single-star AGIS parallaxes $\varpi_1, \varpi_2$ (pp. 6-8, Table 1, p. 24, Tables B.1-B.2):

| Type | Median $\varpi_{\rm pair}-\varpi_1$ (mas) | Median $\varpi_{\rm pair}-\varpi_2$ (mas) | Median $\sigma_{\varpi,{\rm pair}}/\sigma_{\varpi,1}$ (p16-p84) | Median $\sigma_{\varpi,{\rm pair}}/\sigma_{\varpi,2}$ (p16-p84) |
|---|---:|---:|---:|---:|
| `FX` | $+0.003$ | $-0.090$ | **1.25** (0.96-1.94) | **0.72** (0.32-1.25) |
| `LN` | $+0.003$ | $+0.008$ | **1.41** (1.01-2.60) | **0.85** (0.40-1.49) |
| `AC` | $-0.001$ | $\approx 0.000$ | **1.53** (1.02-3.05) | **1.08** (0.50-1.75) |
| `JK` | $\approx 0.000$ | $+0.003$ | **1.61** (1.00-2.96) | **0.69** (0.24-1.33) |
| `DA` | $-0.001$ | $+0.056$ | **1.34** (1.03-2.12) | **0.16** (0.05-0.66) |
| `DJ` | $-0.001$ | $+0.070$ | **1.61** (1.12-2.80) | **0.23** (0.06-0.74) |

Key findings and user guidance (pp. 6-8):
- **Zero bias vs primary**: Median $\lvert\varpi_{\rm pair} - \varpi_1\rvert \le 0.003$ mas across all types. Against the secondary, `FX` drifts negatively with contrast ($-0.046$ mas/mag, reaching $-0.354$ mas at $\Delta G = 9.0\text{-}9.5$) and separation ($-0.072$ mas/arcsec); `DA`/`DJ` show a positive arch peaking at $\Delta G \simeq 4.3\text{-}4.8$ ($+0.10$ and $+0.15$ mas) from residual blend/photocentre migration (Fig. 5).
- **Inflated uncertainties vs primary**: Because astrometric jitter is re-derived in the joint fit, $\sigma_{\varpi,{\rm pair}}$ is **1.25x (`FX`) to 1.61x (`JK`/`DJ`)** larger than the primary's AGIS uncertainty, so `nss_resolved_pair` uncertainties should be treated as conservative upper bounds. Against the secondary, the ratio drops below 1 (down to 0.16-0.23 for `DA`/`DJ`) because the secondary's AGIS solution loses transits to window truncation.
- **Pull distributions (Fig. 4)**: For `FX` vs primary, core width (half p16-p84) is **0.74** but full $\sigma = 1.27$ (heavy tails). Secondary-vs-primary pulls are broad (core width **1.34**, **8.8%** with $\lvert z\rvert > 3$), and `AC`/`JK` pulls have heavy tails (core widths 1.7-4.3) because acceleration partly absorbs parallax-like signal.
- **Error-scale mismatch consequence**: The $\varpi/\sigma_\varpi \ge 20$ eligibility cut was calibrated on AGIS errors; evaluated on the 1.25-1.61x larger pair errors, it demotes genuine accelerating pairs into `FX` or `LN`.

![gdr4 p299 parallax pulls](../../../assets/images/gdr4_p299_parallax_pulls.png)
*Fig. 4 of DPACP-299, p. 8. Normalised parallax differences (pulls) vs $\mathcal{N}(0,1)$ (dashed) for all six physical types: pair vs primary (top), pair vs secondary (middle), and secondary vs primary single-star AGIS (bottom). Note the narrow core for `FX` vs primary (0.74) and heavy tails for `AC`/`JK`.*

![gdr4 p299 parallax vs dg](../../../assets/images/gdr4_p299_parallax_vs_dg.png)
*Fig. 5 of DPACP-299, p. 9. Parallax differences $\varpi_{\rm pair}-\varpi_1$ (top) and $\varpi_{\rm pair}-\varpi_2$ (bottom) vs magnitude contrast $\Delta G = G_2 - G_1$. The joint parallax tracks the primary to $< 0.02$ mas across all contrasts, while the secondary fans out at large $\Delta G$ and shows a positive arch at $\Delta G \simeq 4\text{-}5$ for `DA`/`DJ`.*

### 5.2 Physical Separation Distributions (Sect. 5.2, Table 2)
Mapping angular separations onto physical scales (au) cleanly orders the solution types by orbital curvature (pp. 8-9, Table 2):

| Solution | Peak (au) | $< 50$ au | $50\text{-}500$ au | $> 500$ au | Notes |
|---|---:|---:|---:|---:|---|
| `JK` | 7.5 | 237 | 1 009 | 923 | Tightest, highest curvature |
| `AC` | 22.5 | 2 608 | 1 257 | 1 067 | 53% below 50 au, only 22% $> 500$ au |
| `LN` | 177.5 | 21 006 | 781 077 | 1 042 184 | 57% beyond 500 au |
| `DA` | 217.5 | 2 615 | 66 699 | 402 451 | **85%** beyond 500 au (wide + curved = triple) |
| `DJ` | 247.5 | 2 738 | 101 542 | 369 478 | **78%** beyond 500 au (wide + curved = triple) |
| `FX` | 397.5 | 848 917 | 1 347 973 | 17 835 324 | **89%** beyond 500 au |

Within 200 pc ($\varpi \ge 5$ mas, `varpi_significance > 20`, 50-50 000 au), `nss_resolved_pair` contains **92 166** physical pairs, compared with 55 128 in El-Badry & Rix (2023) (which added extra photometric cuts) (p. 9).

![gdr4 p299 phys sep dist](../../../assets/images/gdr4_p299_phys_sep_dist.png)
*Fig. 6 of DPACP-299, p. 9. Physical separation distributions ($< 500$ au) for bound solution types, showing the progression of peaks from `JK` (7.5 au) and `AC` (22.5 au) to `LN` (177.5 au) and `FX` (397.5 au).*

### 5.3 Efficiency and Equal-Mass Bias (Sect. 5.3)
Requiring $\lvert\dot{\mu}_i\rvert/\sigma_{\dot{\mu}_i} \ge 3$ for BOTH components biases `AC`/`JK` toward equal-mass pairs (where accelerations are mirrored and strongly correlated, giving low Eichhorn efficiency). No efficiency cut was applied to `AC`/`JK`/`DA`/`DJ` in post-processing; instead astrophysical cuts remove the bulk of spurious low-efficiency `DA`/`DJ` solutions, though users should inspect remaining low-efficiency cases individually (pp. 9-10, Fig. 7).

## 6. Artifacts of the Processing (Sect. 6)
1. **Chance alignments as `LN` (Sect. 6.1)**: Distant optical pairs fail the $3\sigma$ parallax-difference test and fall into `LN`; the $M_1 + M_2 \le 100\,M_\odot$ cut removes most of them, though it can occasionally reject genuine `LN` triples whose unresolved inner binary boosts $\Delta\mu$ (p. 10).
2. **`FX` misclassification from $\varpi/\sigma_\varpi \ge 20$ (Sect. 6.2)**: Inflated pair $\sigma_\varpi$ pushes genuine accelerating pairs below $\varpi/\sigma_\varpi = 20$, demoting them to `FX`. Cross-matching reveals **37 545** `Orbital`/`OrbitalPoorlyConstrained` solutions hiding inside `FX` (Fig. 8, pp. 10-11).
3. **`AC`/`JK` misclassified as `LN` (Sect. 6.3)**: All retained `JK` pairs have $\Delta\mathrm{BIC}(\mathrm{LN}-\mathrm{JK}) > 10$ (median $\sim 3.0\times 10^3$ below 50 au), yet 68-74% of retained `LN` pairs also have $\Delta\mathrm{BIC}(\mathrm{JK}-\mathrm{LN}) > 10$ (and 17-22% negative). Requiring $\varpi/\sigma_\varpi > 10$ plus large $\Delta\mathrm{BIC}$ (`delta_bic_not_retained`) recovers genuine edge-case jerk systems in `LN` with $10 < \varpi/\sigma_\varpi < 20$ (Figs. 9-10, pp. 11-12).
4. **Spurious `AC`/`JK`/`DJ` from outlier rejection (Sect. 6.4)**: When a component has $< 20$ transits, a few edge points can flip a linear pair into a spurious `DJ` solution (illustrated by triplets AB/AC in Figs. 11-13). Compounding this, a data-transfer bug omitted **outlier epoch flags for `DA` and `DJ`** in the epoch files (`NSSMissingEpochFlags`) (pp. 12-14).
5. **Large physical accelerations (Sect. 6.5)**: A small tail approaches the $10\,\mathrm{au\,yr^{-2}}$ cap; most are misclassified `AC`/`JK`, though a few are genuinely massive systems (p. 12).
6. **Missing 273 bright pairs (Sect. 6.6)**: A defective CCD-binning filter excluded **273 bright pairs** ($G_1 < 7$, listed in App. F); their orbits, when available, are in `gaiadr4.resolved_pair_orbit` (p. 13).
7. **Correlated positions, proper motions, and accelerations (Sect. 6.7)**: Fig. 14 confirms strong correlation between offsets and accelerations (Eq. 3) and between proper motions and jerks, but shows that the true $\Delta t = 0$ positional offsets are tiny (except $\sim 0.1\%$ of `DA`/`DJ`), so published positions are reliable (pp. 13, 15).

## 7. Validation (Sect. 7)

### 7.1 Ground-Based Speckle Positions (Sect. 7.1)
Comparing $(\rho, \theta)$ against SOAR speckle data (Tokovinin 2024) on **HD 158614** (`WDS 17304-0104`, $P = 46.5$ yr, Fig. 15, p. 16) confirms the exact $\Delta t = 0$ position convention.

### 7.2 Validation Against 480 Keplerian `resolved_pair_orbit` Solutions (Sect. 7.2)
Under the assumption that observed accelerations come solely from the resolved pair's mutual gravity, the fractional mass $\kappa = M_2/(M_1 + M_2)$ is estimated from accelerations (`fractional_mass_from_acceleration`) or jerks (`fractional_mass_from_derivative_acceleration`) (p. 14, Eqs. 11-12):

> [!math]- Derivation: fractional mass $\kappa_{\dot{\mu}}$ and $\kappa_{\ddot{\mu}}$ from component accelerations
> By Newton's third law around the centre of mass, $M_1 \dot{\boldsymbol{\mu}}_1 + M_2 \dot{\boldsymbol{\mu}}_2 = \mathbf{0}$, so $\dot{\boldsymbol{\mu}}_1 = -\frac{M_2}{M_1}\dot{\boldsymbol{\mu}}_2$ (my step). The relative acceleration of component 2 with respect to 1 is $\partial^2\boldsymbol{\rho}/\partial t^2 = \dot{\boldsymbol{\mu}}_2 - \dot{\boldsymbol{\mu}}_1 = -\frac{M_1+M_2}{M_2}\dot{\boldsymbol{\mu}}_1$. Taking magnitudes gives (Eq. 11, p. 14):
> $$\kappa_{\dot{\mu}} = \frac{M_2}{M_1 + M_2} = \left(\frac{\dot{\mu}_{\alpha^\star,1}^2 + \dot{\mu}_{\delta,1}^2}{(\dot{\mu}_{\alpha^\star,2} - \dot{\mu}_{\alpha^\star,1})^2 + (\dot{\mu}_{\delta,2} - \dot{\mu}_{\delta,1})^2}\right)^{1/2}$$
> and identically for jerks $\kappa_{\ddot{\mu}}$ using $\ddot{\mu}$ (Eq. 12). Note that for `DA`/`DJ` pairs (where curvature comes from an unresolved third star on one component), one acceleration is near zero, driving $\kappa$ artificially to $0$, $1$, or $> 1$.

Validation results (pp. 15-18):
- **$\kappa_{\dot{\mu}}$ vs $\kappa_{\ddot{\mu}}$ (Fig. 17)**: $\kappa_{\dot{\mu}}$ agrees well with `resolved_pair_orbit` $q/(1+q)$ (confirming the equal-mass selection bias around $\kappa \simeq 0.5$), whereas $\kappa_{\ddot{\mu}}$ is noisy and indicative only.
- **Total masses of 4 932 `AC` pairs (Fig. 16)**: The bulk clusters at $\log(M_1+M_2) \simeq 0\text{-}0.5$ around $\kappa_{\dot{\mu}} \simeq 0.5$, but 255 pairs have $10 < (M_1+M_2)/M_\odot < 100$ and **1 833 (37%) exceed $100\,M_\odot$**, dominated by `DA`-like triples misclassified as `AC` (treat high inferred masses as upper limits).
- **Parallax offset (Sect. 7.2.1, Fig. 18)**: Across 456 overlapping `resolved_pair_orbit` pairs, $\varpi_{\rm orbital} - \varpi_{\rm pair}$ has median **$+0.06$ mas** ($z$ median $+0.88$, MAD width $1.05$, all $\lvert\Delta\varpi\rvert < 1$ mas), consistent with `resolved_pair_orbit` applying `tentative_parallax_bias` while `nss_resolved_pair` does not.
- **Solution type vs orbital period (Sect. 7.2.2, Fig. 19)**: `AC` peaks at $\log P(\mathrm{yr}) \simeq 1.8$ ($P \sim 60$ yr), `JK` peaks at $\log P \simeq 1.4$ ($P \sim 25$ yr), and `DJ` extends down to $\log P \simeq 0.85$ ($P \sim 7$ yr).

![gdr4 p299 ac mass kappa](../../../assets/images/gdr4_p299_ac_mass_kappa.png)
*Fig. 16 of DPACP-299, p. 16. Total mass $\log(M_1+M_2)$ vs fractional mass $\kappa_{\dot{\mu}}$ for the 4 932 post-processed `AC` pairs. Ordinary binaries cluster around $\log(M_1+M_2) \simeq 0\text{-}0.5$ and $\kappa_{\dot{\mu}} \simeq 0.5$; the 1 833 pairs above $100\,M_\odot$ are mostly misclassified `DA`-like hierarchical triples.*

![gdr4 p299 resolved orbits](../../../assets/images/gdr4_p299_resolved_orbits.png)
*Fig. 19 of DPACP-299, p. 18. Distribution of the 480 Keplerian `resolved_pair_orbit` solutions by resolved-pair solution type vs $\log P$ (left) and eccentricity vs $\log P$ (right), confirming that `JK` captures shorter periods than `AC` and `DJ` reaches down to $\sim 7$ yr.*

## 8. Higher Multiplicity (Sect. 8)

### 8.1 Using `nss_multiplicity` (Sect. 8.1)
`nss_multiplicity` stores `number_of_pairs` and `related_sources` for every `source_id` in the 170.7M-pair input list (including both AB and BA rows) (p. 17):
- **Resolved triplets**: Three entries with `number_of_pairs = 2` identify triplets AB, BC, AC (e.g., coherent triplet **HD 20121**). Because sub-pairs are fitted independently, users **must** verify parameter consistency for shared stars.
- **Post-processing rejects**: When `number_of_pairs = 1`, any `source_id` present in `nss_multiplicity` but absent from both `nss_resolved_pair` and `optical_pair` was rejected at post-processing.

### 8.2 Hierarchical Triples via `DA`/`DJ` Cross-Match and SOAR Speckle (Sect. 8.2)
Summing `DA` (471 765) + `DJ` (473 758) gives **945 523 candidate hierarchical triples** (**4.1%** of the 22 829 105 physical pairs). Cross-matching against unresolved NSS tables (`nss_two_body_orbit`, `nss_multiple_orbits`, `nss_acceleration_astro`, `nss_non_linear_spectro`) confirms **135 967** unresolved inner binaries (**14.4%** of `DA`+`DJ`) (pp. 18-20, Table 3):

| Unresolved `solution_type` | `OP` | `FX` (pri+sec) | `LN` (pri+sec) | `AC` (pri+sec) | `JK` (pri+sec) | `DA` (pri+sec) | `DJ` (pri+sec) |
|---|---:|---:|---:|---:|---:|---:|---:|
| `Orbital` | 120 199 | 34 709 + 762 | 11 580 + 1 334 | 32 + 9 | 118 + 25 | 16 322 + 1 424 | **74 079 + 6 211** |
| `OrbitalPoorlyConstrained` | 17 061 | 2 025 + 49 | 748 + 102 | 12 + 2 | 53 + 14 | 7 062 + 260 | **34 108 + 1 456** |
| `AstroSpectroSB1` | 5 185 | 2 019 + 7 | 1 132 + 43 | 2 + 0 | 11 + 0 | 728 + 17 | 4 204 + 72 |
| `OrbitalAlternative` | 5 363 | 441 + 18 | 2 161 + 501 | 15 + 7 | 21 + 5 | 421 + 97 | 2 626 + 513 |
| `SB1` | 10 602 | 4 118 + 52 | 4 689 + 549 | 36 + 5 | 16 + 4 | 2 369 + 139 | 4 229 + 227 |
| `OrbitalAlternativeAcceleration` | 365 | 21 + 2 | 239 + 52 | 70 + 40 | 7 + 5 | 70 + 15 | 212 + 40 |
| `OrbitalAlternativeJerk` | 175 | 5 + 0 | 72 + 31 | 20 + 12 | 17 + 1 | 61 + 7 | 180 + 26 |

`DJ` dominates inner-orbit periods beyond $P \sim 10^3$ d while `DA` matches `DJ` at shorter periods (Fig. 20, p. 18). Ground-based **SOAR/HRCam** speckle imaging (Tokovinin et al. 2026) directly resolves the unseen inner binary in **11 `DA`/`DJ` triples** (Table 4, p. 21), including `WDS 16270-6944` (`DA`, Fig. 21), `WDS 19252+0227` (`DJ`, $P = 1010.4 \pm 1.2$ d, $a_0 = 7.29 \pm 0.026$ mas, Fig. 22), and `WDS 19475-2150` (`DJ`, `OrbitalAlternative` $P = 2082 \pm 332$ d, $a_0 = 6.05 \pm 1.2$ mas, Fig. 23).

### 8.3 Prototypical Quadruplet: HD 145483 AB (Sect. 8.3)
The bright B9V + F3V `DJ` pair **HD 145483 AB** (`6042159790157494912` + `6042159790157494784`, `WDS J16123-2825`) is a 2+2 quadruple in which **both** resolved components independently have unresolved astrometric orbits in `nss_two_body_orbit` (Fig. 24, pp. 20, 22).

![gdr4 p299 quadruplet hd145483](../../../assets/images/gdr4_p299_quadruplet_hd145483.png)
*Fig. 24 of DPACP-299, p. 22. On-sky motion (parallax subtracted) of the `DJ` pair HD 145483 AB, with zoomed insets showing the curved residual orbital motion of BOTH resolved components (each an unresolved astrometric binary in `nss_two_body_orbit`).*

## Using it
All snippets below are **untested** and use only table and column names printed in DPACP-299.

```sql
-- Untested ADQL: check whether exoplanet-pipeline hosts belong to a physical
-- resolved pair (main + _supp) and inspect DA/DJ triple status
SELECT
    rp.source_id_primary,
    rp.source_id_secondary,
    rp.solution_type AS rp_type,
    rp.parallax,
    rp.parallax_error,
    rp.ra_primary,
    rp.dec_primary,
    rp.ra_diff,
    rp.dec_diff,
    rp.fractional_mass_from_acceleration,
    tbo.solution_type AS inner_type,
    tbo.period,
    tbo.semi_major_axis
FROM (
    SELECT * FROM gaiadr4.nss_resolved_pair_supp
    UNION ALL
    SELECT * FROM gaiadr4.nss_resolved_pair
    WHERE source_id_primary NOT IN (SELECT source_id_primary FROM gaiadr4.nss_resolved_pair_supp)
) AS rp
JOIN gaiadr4.nss_two_body_orbit AS tbo
  ON rp.source_id_primary = tbo.source_id
  OR rp.source_id_secondary = tbo.source_id
WHERE tbo.solution_type = 'OrbitalAlternative'
```

```sql
-- Untested ADQL: find resolved triplets (number_of_pairs = 2) in nss_multiplicity
SELECT source_id, number_of_pairs, related_sources
FROM gaiadr4.nss_multiplicity
WHERE number_of_pairs = 2
```

## Caveats and Known Limitations
- **No chromaticity or parallax-bias correction**: Neither chromaticity nor `tentative_parallax_bias` is applied in `nss_resolved_pair`, producing a $\sim 0.06$ mas median offset vs bias-corrected `resolved_pair_orbit` parallaxes (p. 2, p. 16).
- **AGIS error-scale mismatch**: Joint-fit $\sigma_\varpi$ is 1.25-1.61x larger than primary AGIS $\sigma_\varpi$ (treat as an upper bound), causing the AGIS-calibrated $\varpi/\sigma_\varpi \ge 20$ cut to demote genuine accelerating pairs into `FX` (37 545 with `Orbital` matches) or `LN` (p. 7, pp. 10-12).
- **Independent processing of overlapping pairs**: If `number_of_pairs > 1` in `nss_multiplicity` (e.g. AB, BC, AC), each pair is solved independently with no guaranteed astrometric consistency for the shared star (p. 1, p. 17).
- **Missing epoch outlier flags for `DA`/`DJ`**: A data-transfer bug dropped outlier flags for `DA` and `DJ` in the epoch data files (`NSSMissingEpochFlags`), complicating vetting of $< 20$-transit spurious jerks (p. 12).
- **Missing 273 bright pairs ($G_1 < 7$)**: Excluded by a defective CCD-binning filter (listed in App. F); check `nss_resolved_pair_supp` and `resolved_pair_orbit` (p. 13).
- **Strong position-acceleration and PM-jerk correlations**: `ra_primary`/`dec_primary` include $-\frac{1}{2}\dot{\mu}T_A^2$ (exact $\Delta t = 0$), while `ra_primary_offset`/`dec_primary_offset` do not, and published proper motions are NOT corrected by $T_B^2$ (pp. 2-3, p. 13).
- **Contaminated `AC` high-mass tail and noisy $\kappa_{\ddot{\mu}}$**: 37% of `AC` pairs (1 833) have inferred $M_1 + M_2 > 100\,M_\odot$ (misclassified `DA`-like triples); $\kappa_{\ddot{\mu}}$ is unreliable (pp. 15-16).

## Thesis Angle
For an exoplanet and astrometry thesis, `nss_resolved_pair` and `nss_multiplicity` provide three concrete tools: (1) cross-matching `gaia_exoplanet_candidates` and `OrbitalAlternative` hosts against `nss_resolved_pair` identifies S-type planet hosts in physical wide binaries (Table 3 already shows 2 626 + 513 `OrbitalAlternative` matches in `DJ`, plus 212 + 40 `OrbitalAlternativeAcceleration` and 180 + 26 `OrbitalAlternativeJerk` whose outer trend is explained by the resolved companion); (2) using `DA`/`DJ` flags plus `nss_two_body_orbit` reveals hierarchical triples and hidden low-mass/substellar companions inside visual binaries; and (3) checking `nss_multiplicity` flags nearby optical or physical blends within $4''$ that could bias host photometry and HRD planet probabilities.

## Points to remember
- `nss_resolved_pair` (+ `_supp`) is brand new in DR4: 22 829 105 physical pairs ($120\,\mathrm{mas} \lesssim \rho < 4''$) and ~9.9M-10.5M optical pairs from 170.7M input pairs.
- Six nested models (`FX` 7p, `LN` 9p, `OP` 10p, `AC` 13p, `OA` 14p, `JK` 17p) are chosen via BIC with $\Delta\mathrm{BIC} \le 10$ "simplest is best", plus $\varpi/\sigma_\varpi \ge 20$ and $\ge 3\sigma$ acceleration/jerk cuts.
- `AC`/`JK` pairs whose acceleration vectors do not point toward each other (the CoM) are re-labelled `DA` (471 765) and `DJ` (473 758), flagging 945 523 candidate hierarchical triples (4.1% of physical pairs; 14.4% match unresolved orbits).
- `nss_resolved_pair` publishes exact $\Delta t = 0$ (J2017.5) positions including $-\frac{1}{2}\dot{\mu}T_A^2$, unlike `nss_acceleration_astro` which publishes decoupled J2016.0/J2019.0 midpoints.
- Pair parallaxes have negligible bias vs primaries ($\le 0.003$ mas), but uncertainties are 1.25x (`FX`) to 1.61x (`JK`/`DJ`) larger than AGIS primary uncertainties because jitter is re-derived jointly.
- The AGIS-calibrated $\varpi/\sigma_\varpi \ge 20$ cut demotes genuine accelerating pairs into `FX` (37 545 with `Orbital` matches) and `LN`.
- Distant optical pairs that fail the $3\sigma$ parallax-difference test leak into `LN` and are removed by the orbital-velocity bound $\Delta\mu \le 2\pi(M_1+M_2)^{1/2}\varpi^{3/2}\rho^{-1/2}$ at $M_1+M_2 = 100\,M_\odot$.
- Physical separations peak in curvature order: `JK` (7.5 au), `AC` (22.5 au), `LN` (177.5 au), `DA` (217.5 au, 85% $> 500$ au), `DJ` (247.5 au, 78% $> 500$ au), `FX` (397.5 au).
- $\kappa_{\dot{\mu}}$ (`fractional_mass_from_acceleration`) is validated against 480 Keplerian `resolved_pair_orbit` solutions, while $\kappa_{\ddot{\mu}}$ is noisy and 37% of `AC` pairs have unphysical $> 100\,M_\odot$ masses.
- Always check `nss_multiplicity` for `number_of_pairs > 1` (shared stars are fitted independently) and remember the 273 missing bright pairs ($G_1 < 7$) and missing `DA`/`DJ` epoch outlier flags.

## Questions to check yourself
1. How does the `nss_resolved_pair` pipeline distinguish a genuine accelerating visual binary (`AC`/`JK`) from a hierarchical triple (`DA`/`DJ`)?
2. Why are the published parallax uncertainties in `nss_resolved_pair` 1.25 to 1.61 times larger than the primary's single-star AGIS parallax uncertainty, and what classification artifact does this cause?
3. How does the reference-epoch position convention in `nss_resolved_pair` differ from `nss_acceleration_astro`, and what is the trade-off?
4. Why do distant optical pairs pollute the `LN` class, and what astrophysical inequality removes them?
5. Why do `DA` and `DJ` pairs have 78-85% of their population beyond 500 au, unlike `AC` pairs (53% below 50 au)?
6. How can `nss_multiplicity` be used to find resolved triplets or pairs rejected at post-processing?
7. Why is `fractional_mass_from_acceleration` ($\kappa_{\dot{\mu}}$) biased toward $\kappa \approx 0.5$ for `AC` pairs, and why does it cluster near 0 or 1 for `DA`/`DJ` pairs?
8. What explains the $+0.06$ mas median parallax offset between `resolved_pair_orbit` and `nss_resolved_pair`?

> [!example]- Answers
> 1. In a genuine two-body visual binary, both components' acceleration vectors must point toward each other (the centre of mass). Pairs failing this geometric test are re-labelled `DA` or `DJ`, indicating an unseen third body pulling one component (pp. 3, 5).
> 2. Astrometric jitter (excess noise) is re-derived from the joint fit rather than taken from AGIS, putting pair errors on a more conservative scale (1.25-1.61x primary AGIS). Because the $\varpi/\sigma_\varpi \ge 20$ threshold was calibrated on AGIS errors, genuine accelerating pairs can fall below 20 and be demoted to `FX` or `LN` (pp. 7, 10-12).
> 3. `nss_acceleration_astro` publishes $(a_{0,i}, d_{0,i})$, the midpoint between J2016.0 and J2019.0, decoupling position from acceleration. `nss_resolved_pair` includes $-\frac{1}{2}\dot{\mu}T_A^2$ to publish exact instantaneous positions and separations at $\Delta t = 0$ (J2017.5), at the cost of strong position-acceleration correlations (pp. 2-3).
> 4. At large distances, parallax errors are too large to pass $\lvert\varpi_1-\varpi_2\rvert/\sqrt{\sigma_1^2+\sigma_2^2} \ge 3$ for `OP` (10 params), so the simpler `LN` (9 params) wins. Post-processing rejects `LN` pairs violating $\Delta\mu \le 2\pi(M_1+M_2)^{1/2}\varpi^{3/2}\rho^{-1/2}$ for $M_1+M_2 = 100\,M_\odot$ (pp. 10, 24).
> 5. `AC` captures mutual orbital curvature of the resolved pair itself, which is only measurable at tight separations ($< 50$ au). `DA`/`DJ` capture curvature from an unresolved inner binary inside one component, which is detectable regardless of how wide the outer resolved companion is (pp. 8-9).
> 6. Three entries with `number_of_pairs = 2` identify resolved triplets (AB, BC, AC); any `number_of_pairs = 1` source in `nss_multiplicity` that is absent from both `nss_resolved_pair` and `optical_pair` was rejected at post-processing (p. 17).
> 7. Requiring $\lvert\dot{\mu}_i\rvert/\sigma_{\dot{\mu}_i} \ge 3$ for BOTH components selects similar-mass binaries where both stars accelerate measurably ($\kappa \approx 0.5$). In `DA`/`DJ` triples, only one component typically has a strong acceleration from its inner companion, driving $\kappa$ to 0 or 1 (pp. 9, 15).
> 8. `resolved_pair_orbit` applied the Lindegren et al. (2026) parallax bias correction to the primary, whereas `nss_resolved_pair` applies no parallax-bias correction (p. 16).

## Linked References
- [[Gaia_DR4_MOC]]
- [[07_Non-Single_Stars]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-216_Astrometric_Binaries]]
- [[Resolved pairs in Gaia DR4, common-parallax fits and the nss_resolved_pair table]]
- [[Joint astrometry of resolved pairs and hierarchical triple detection in Gaia DR4]]
- [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]
- [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]
- [[AGIS single-star uncertainty underestimation on Gaia DR4 non-single stars and resolved pairs]]
