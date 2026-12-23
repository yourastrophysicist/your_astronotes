---
layout: "default"
title: "DPACP-277 Pulsating Stars"
---
# DPACP-277 Pulsating Stars

## Metadata
- Authors: Gaia Collaboration, G. Clementini, A. Garofalo, V. Ripepi, M. Trabucchi, J. De Ridder, et al. (performance verification paper).
- Title as printed: "Gaia Data Release 4: Classical pulsating stars, a gold mine for exploring the Milky Way in Space and Time".
- Journal: A&A, Gaia DR4 special issue, manuscript no. output.
- Status as printed: A&A proofs, dated 28 November 2026.
- PDF: DR4-DPACP-277-PulsatingStars.pdf
- Documentation chapter: [[10_Variability_Processing]]. Input catalogues: [[DPACP-274_RR_Lyrae]], [[DPACP-275_Cepheids]], [[DPACP-254_Long_Period_Variables]].

> **Source check (2026-12-02, pass 2).** Read: abstract and introduction (p. 2-3), sample selection Sect. 2.6 (p. 5-7), standard candles and parallax tests Sect. 3 (p. 7-13), halo density profile Sect. 4.1 (p. 13-14), legacy products Sect. 5 (p. 23-26), conclusions (p. 26-27), Appendix A DCEP PWZ method (p. 32-34), all figure captions. Skimmed: Sect. 4.2-4.3 kinematics and disc (p. 15-22) through captions and first-pass notes. All numbers are from the paper.

## Executive Summary
This Performance Verification Paper tests DR4 astrometry, photometry and RVS velocities with four classical pulsator classes spanning all stellar ages: high-amplitude $\delta$ Scuti (HADS, about 0.5-1.5 Gyr), classical Cepheids (DCEPs, about 50-500 Myr), Miras (about 1-10 Gyr) and RR Lyrae (RRLs, at least 9-10 Gyr). It calibrates DR4 PL, PW and PWZ relations, gives distances for 221,013 RRLs, 4,154 DCEPs and 5,992 O-rich Miras, compares photometric and trigonometric parallaxes, maps the Milky Way from the bar and spiral arms to the outer halo, and publishes RV templates and LSST/JWST-to-Gaia transformations. Background: [[Variable stars as standard candles]], [[Cepheid period-luminosity relation]].

### Key numbers

| Quantity | Value | Page |
|---|---|---|
| RRL / DCEP / Mira / $\delta$ Sct samples | 221,013 / 4,154 / 5,992 / 5,998 | p. 6 |
| RRL PW calibrators | 11,602 (3,889 fundamentalised RRc) | p. 9 |
| RRL ABL slope, intercept, RMS | -2.6872 ± 0.0063, -1.0898 ± 0.0020, 0.227 mag | p. 9 |
| Mira LMC calibrators | 497 (217 with target-sample cuts) | p. 7 |
| GC parallaxes DR3 minus DR4 | 4 ± 24 µas (151 clusters) | p. 11 |
| Photometric minus trigonometric parallax | -1 ± 9 µas (61,231 RRLs), -2 ± 7 µas (2,449 DCEPs) | p. 26-27 |
| DCEP parallax counter-correction $\epsilon$ | -14 µas | p. 13, p. 33 |
| RRLs with RVs for 6D | 16,111 (209 with \|RV\| > 500 km/s) | p. 15 |

## 1. Introduction
Pulsators combine a period-luminosity law with known ages, so they are tracers of structure (distances) and time (population). DR4 gives about 66 months of photometry, epoch RVs and astrometry. The paper is a performance test, not a new catalogue (p. 2-3).

## 2. Adopted DR4 data and sample selection

### 2.1-2.5 Data products
Photometry (G, BP, RP and intensity averages from the SOS tables), astrometry with `tentative_parallax_bias_correction` ([[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]), RVS velocities, `ap_xp` parameters, and the variability classifications (p. 3-5). Fig. 1 shows astrometric errors against magnitude for the RRLs.

### 2.6 Validation and characteristic parameters
- **HADS**: no SOS for $\delta$ Sct exists, so a multistep filter on the classifier output: drop sources with probability above 30% in any other one-versus-rest classifier, then remove RRLs whose $\nu_1$ is an alias falling in the $\delta$ Sct range; 5,998 stars (p. 5).
- **RRLs**: 221,013 from `vari_rrlyrae` ([[DPACP-274_RR_Lyrae]]).
- **DCEPs**: 4,154 Milky Way disc stars from `vari_cepheid` ([[DPACP-275_Cepheids]]).
- **Miras**: OGLE Miras in Gaia typically have trimmed range above 0.8 in G and RP and above 1.5 in BP. Target cuts: fractional frequency error < 0.02%, G phase error < 0.1% (fundamental) and < 0.5% (first harmonic), amplitude errors < 0.1% (G, fundamental) and < 0.5% (G, harmonic), mean-magnitude error < 0.05 of the amplitude in G, at least 42 epochs per band (p. 6-7).
  - O-rich versus C-rich from RP spectra: C-rich if the longest-wavelength peak is at pseudo-wavelength 36.5-40.5 and the shortest at 28.75-31.25 ([[DPACP-254_Long_Period_Variables]]).
  - LMC calibration sample ($260^\circ < l < 295^\circ$, $-45^\circ < b < -20^\circ$): spectral-quality condition dropped, secondary periods allowed if weaker than the primary, PW box $23 < W_{BP,RP} + 6\log P < 26$, and $P \le 400$ d to avoid hot-bottom-burning Miras: 497 stars.

## 3. Pulsating stars as standard candles

### 3.1 HADS PL relation
The HADS PW relation is not linear in DR4: scatter grows with period only towards brighter W. So the paper fits a PL in $M_G$ from GSP-Phot distances and `ag`, for stars with luminosity error < 10% and $L/L_\odot < 100$. Since $M_G$ uses DR4 parallaxes, this relation cannot give independent distances (p. 7-8).
$$M_G = \theta_0 + \theta_1(\log P - \overline{\log P}),\quad \overline{\log P} \approx -1.07456,\quad \theta_0 = 1.775 \pm 0.005,\ \theta_1 = -3.73 \pm 0.04$$
Student-t likelihood with $\nu = 1$ (Cauchy) because outliers are systematic. With the 20% error cut a broken line fits: break at $\alpha = -1.06 \pm 0.01$, $\beta_0 = 1.943 \pm 0.008$, slopes $-4.78 \pm 0.06$ (short) and $-3.45 \pm 0.08$ (long), with $\overline{\log P} = -1.1172$. No break in the 10% sample (p. 8).

![gdr4 p277 hads pl](../../../assets/images/gdr4_p277_hads_pl.png)
*Fig. 3 of DPACP-277, p. 8. PL relation of HADS with luminosity error < 10%, coloured by pulsation constant Q. Crosses at $M_G$ near -2 are excluded by $L/L_\odot < 100$. Note the colour gradient across the band: low-Q stars (red) lie bright, high-Q (blue) faint, i.e. mode or density changes the PL position.*

> [!math]- Derivation: why a Cauchy likelihood resists outliers (my steps)
> Student-t with $\nu = 1$: $p(r) \propto [1 + (r/s)^2]^{-1}$. The score $\partial \ln p/\partial r = -2r/(s^2 + r^2)$ rises linearly for $\lvert r\rvert \ll s$ and falls as $2/r$ for $\lvert r\rvert \gg s$.
> A Gaussian score is $-r/s^2$, unbounded. So under the Gaussian, one far outlier pulls the line in proportion to its residual; under Cauchy its pull vanishes. This suits contamination by mis-classified or blended stars, which are not random noise.

> [!math]- Derivation: pulsation constant (my steps)
> Period-mean density relation $Q = P\sqrt{\bar\rho/\bar\rho_\odot}$. With $\bar\rho \propto M/R^3$ and $L \propto R^2T^4$: $\log Q = \log P + \tfrac12\log(M/M_\odot) - \tfrac32\log(R/R_\odot)$, and $\log R = \tfrac12\log L - 2\log T + $ const.
> Breger (1990) recasts this in $\log g$, $M_\mathrm{bol}$ and $T_\mathrm{eff}$ (coefficients on p. 8). Radial overtones have smaller Q than the fundamental, so Q colour-codes mode; Fig. 3 shows that Q also tracks position across the PL band.

### 3.2 RR Lyrae: Wesenheit relation and ABL calibration
Astrometric Based Luminosity (p. 9):
$$a = \varpi \cdot 10^{0.2(w - 10)} = 10^{0.2(\alpha \log_{10} P_F + \beta)}$$
with bias-corrected $\varpi$ in mas, Wesenheit $w$ and RRc fundamentalised by $\log P_F = \log P_{1\mathrm{O}} + 0.127$. Asymmetric MAD clipping at $-4.5\sigma$ and $+4.0\sigma$ on $\varpi > 0$; 11,602 stars, $\langle\sigma_\varpi/\varpi\rangle \lesssim 0.07$; $\alpha = -2.6872 \pm 0.0063$, $\beta = -1.0898 \pm 0.0020$, RMS 0.227 mag. Distances for all 221,013 RRLs in Table D.1. See [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry]].

> [!math]- Derivation: why the ABL is linear in parallax (my steps)
> Distance modulus $w - W = 5\log_{10} d_\mathrm{pc} - 5$ and $\varpi_\mathrm{mas} = 1000/d_\mathrm{pc}$. So $W = w + 5\log_{10}\varpi_\mathrm{mas} - 10$.
> Then $10^{0.2W} = \varpi\,10^{0.2(w-10)} = a$. With $W = \alpha\log P_F + \beta$, $a = 10^{0.2(\alpha\log P_F + \beta)}$.
> The left side is linear in $\varpi$, so Gaussian parallax errors stay Gaussian in $a$ and negative parallaxes are usable. Converting $\varpi$ to $W$ via a logarithm instead biases low-S/N stars (Lutz-Kelker type bias) and discards $\varpi \le 0$.
> Predicted parallax: $\varpi_\mathrm{ABL} = 10^{0.2(\alpha\log P_F + \beta)}\,10^{-0.2(w-10)}$, which is what gives each star its distance.

![gdr4 p277 rrl pw abl](../../../assets/images/gdr4_p277_rrl_pw_abl.png)
*Fig. 5 of DPACP-277, p. 9. Absolute Period-Wesenheit relation for the 11,602 calibrating RRLs (RRab in blue, fundamentalised RRc in orange) with the best-fit ABL line in red ($\alpha = -2.6872$, $\beta = -1.0898$, RMS = 0.227 mag).*

Metallicity bias: calibrators average $[\mathrm{Fe/H}] \approx -1.5$; for ultra-faint dwarfs ($[\mathrm{Fe/H}] \lesssim -2$) pure-PW distances are 3.3-5.2% too short versus a PWZ (1.7-2.6 kpc at 50 kpc, 3.3-5.2 kpc at 100 kpc). Using `phot_g_mean_mag` etc. instead of intensity averages partly helps the colour issue (p. 9-10).

### 3.3 Classical Cepheids, PWZ (Appendix A)
$$W = \alpha + \beta(\log P_F - 1.0) + \gamma[\mathrm{Fe/H}]$$
fitted to $\Delta\varpi = \varpi_\mathrm{Gaia} - \varpi_\mathrm{phot} + \epsilon$ with $\varpi_\mathrm{Gaia}$ corrected by `tentative_parallax_bias_correction` and a global counter-correction $\epsilon$. The Wesenheit coefficient is not fixed ($R_G = 1.90$ in DR3 work) but fitted as a dynamic reddening law with parameters $q_0$, $q_1$ (p. 32-34).
- Two-step iteration (10 cycles): Step A fixes $\gamma$ and $\epsilon$, fits $q_0$, $q_1$, $\alpha$, $\beta$, $\sigma_\mathrm{int}$; Step B fixes $q_0$, $q_1$, fits $\gamma$, $\epsilon$, $\alpha$, $\beta$, $\sigma_\mathrm{int}$. Fitting all at once is degenerate and inflates $\gamma$.
- Variance: formal parallax error plus $\sigma_\mathrm{bias} = 5$ µas; absolute-W error includes [Fe/H] error and strip width.
- Result: $\epsilon \approx -14$ µas; raw residuals median +14 µas ($\sigma$ = 19.1 µas). $\gamma \approx -0.27$ mag/dex (first pass, check Table A.x on p. 33), against about -0.53 in DR3-based work; the paper ascribes the smaller $\lvert\gamma\rvert$ to the dynamic Wesenheit and better parallaxes.

> [!math]- Why fitting $\gamma$ and $\epsilon$ together is degenerate (my steps)
> A constant parallax offset $\epsilon$ shifts $W$ by $\delta W \approx -(5/\ln 10)\,\epsilon/\varpi$, larger for distant (small $\varpi$) stars.
> In the disc, distant Cepheids are on average more metal-poor (radial gradient). So a parallax offset correlates with [Fe/H] across the sample, and the optimiser can trade $\epsilon$ against $\gamma$. Alternating the fits breaks the loop only partly; an external constraint on $\epsilon$ (quasars, clusters) is the robust fix.

### 3.4 Miras
$$w(P) = a + b\log_{10}(P/200\,\mathrm{d}),\quad a = 10.550 \pm 0.014,\ b = -6.186 \pm 0.107,\ \sigma_\mathrm{int} = 0.271^{+0.010}_{-0.011}\ \mathrm{mag}$$
on 497 LMC O-rich Miras ($P < 400$ d), $\mu_\mathrm{LMC} = 18.477 \pm 0.026$, errors from 2,000 bootstraps. Distances by 20,000 Monte Carlo draws per star, $\mu = w_\mathrm{obs} - w(P)$, $\log_{10} d_\mathrm{kpc} = (\mu - 10)/5$, median with 16th/84th percentiles (Table D.3) (p. 10).

![gdr4 p277 mira pw](../../../assets/images/gdr4_p277_mira_pw.png)
*Fig. 7 of DPACP-277, p. 10. PW diagram of the 497 LMC O-rich calibrating Miras with the linear fit (red) and its parameter (dark) and intrinsic-scatter (light) bands. Note the few points far below the band near $\log P \approx 2.45$-2.55.*

### 3.5 Testing parallaxes with RRLs and Cepheids
- **Clusters, DR3 versus DR4**: 151 globular clusters (Vasiliev and Baumgardt 2021) give $\Delta\varpi = 4 \pm 24$ µas; per-cluster errors from 15 to 9 µas (factor about 1.7). Nine open clusters: $3 \pm 10$ µas (p. 11).
- **Individual stars in clusters** (2 arcsec match): 1,970 RRLs in 98 clusters, 18 DCEPs in 13 clusters. RRL $\varpi_\star - \varpi_\mathrm{Cl}$: DR4 0.006 ± 0.940 mas versus DR3 -0.001 ± 0.278 mas; without two outliers DR4 gives 0.008 ± 0.203 mas. DCEPs: 0.006 ± 0.021 (DR4) versus -0.002 ± 0.032 mas (DR3); mean parallax S/N 57 (DCEP) against 5 (RRL).

![gdr4 p277 rrl cluster residuals](../../../assets/images/gdr4_p277_rrl_cluster_residuals.png)
*Fig. 9 of DPACP-277, p. 11. Individual RRL parallax minus cluster parallax against G, DR3 (black) and DR4 (red). The DR4 core is visibly tighter at G = 15-18; the large DR4 $\sigma$ in the legend comes from a few outliers, three of them off the plot.*

- **Photometric versus cluster parallax**: clusters with more than 10 RRLs agree; with fewer, contamination and blending degrade it. DCEPs against Cruz Reyes and Anderson (2023): 0.004 ± 0.035 mas, worst SV Vul at about 2.7$\sigma$ (p. 12).
- **Photometric versus trigonometric parallax** (non-calibrators): $z = (\varpi_\mathrm{phot} - (\varpi - Z))/\sigma$ with $\sigma_\varpi$ inflated by 10% and $\sigma_Z$ = 5 µas; DCEP distance errors inflated by 30% and $\epsilon = -14$ µas applied. 61,231 RRLs: -1 ± 9 µas; 2,449 DCEPs: -2 ± 7 µas. DCEPs show $\sigma_z = 1.38$ and a trend of about -7 µas/mag for $G \lesssim 10$ (p. 12-13).

> [!math]- Derivation: what $\sigma_z = 1.38$ means for parallax errors (my steps)
> If errors are right, $z \sim N(0,1)$. If the true error is $k\sigma_\varpi$ (photometric errors negligible), $\sigma_z = k$.
> DCEPs are bright with small formal $\sigma_\varpi$, and the 10% inflation is already in. So $\sigma_z = 1.38$ says the combined error is still about 38% too small for bright stars, or that the 30%-inflated photometric errors are still short. The paper leaves the origin open (p. 13).

## 4. The Milky Way traced by pulsators
Galactocentric frame with $R_\odot = 8.122$ kpc (p. 13).
- **RRL radial profile** (Fig. 14): overdensity at about 20 kpc (GSE apocentre pile-up) and at about 50 kpc (LMC). Power-law slope -2.93 ± 0.05 at 2-15 kpc, -4.4 ± 0.3 beyond, shallower (maybe SMC), then -10.2 ± 0.4 at 100-140 kpc (p. 14).

![gdr4 p277 rrl rgc profile](../../../assets/images/gdr4_p277_rrl_rgc_profile.png)
*Fig. 14 of DPACP-277, p. 14. Galactocentric distance distribution of RRLs with three power-law fits. Look for the bump near 20 kpc (GSE pile-up) and the sharp peak at 50 kpc (LMC), and the steep drop past 100 kpc.*

- **Halo substructures** in 3D/5D: Sagittarius streams and their metallicity gradient, Orphan-Chenab (Fig. 15-17).
- **6D**: 16,111 RRLs with RVs; 209 have |RV| > 500 km/s (174 without epoch RVs, likely spurious). Energy-angular momentum map separates GSE, retrograde Sequoia/Thamnos, outer halo, inner Galaxy and disc (Fig. 18-21) (p. 15-19).
- **Disc**: 3,588 high-reliability DCEPs ($R_\mathrm{GC} \le 20$ kpc) compared with five spiral-arm models; edge-on warp (Fig. 22-23). Miras trace a bar-to-Sun spiral-like structure (Fig. 24). Metal-rich RRLs ($[\mathrm{Fe/H}] > -1$) form a disc population (Fig. 25-27) (p. 19-22).

![gdr4 p277 rrl distance slices](../../../assets/images/gdr4_p277_rrl_distance_slices.png)
*Fig. 15 of DPACP-277, p. 15. Sky distribution of DR4 RR Lyrae stars in 10 kpc Galactocentric distance slices from 0 to 90 kpc, revealing the central bulge/halo, Sagittarius stream arcs, and LMC/SMC out to 50-70 kpc.*

![gdr4 p277 dcep spiral arms](../../../assets/images/gdr4_p277_dcep_spiral_arms.png)
*Fig. 22 of DPACP-277, p. 20. Face-on Galactocentric polar map of 3,588 high-reliability Classical Cepheids ($R_{\mathrm{GC}} \le 20$ kpc) compared against five literature spiral-arm models.*

## 5. Legacy products
- Distances (Tables D.1-D.3); XYZ and heliocentric velocities where `gaia_source` has an RV (Tables D.4-D.6) (p. 23).
- **RV templates**: truncated cosine Fourier series; 3$\sigma$ clipping with asymmetric MAD; harmonics by F-test at 0.01; phase gaps > 0.1 filled to stabilise the fit. Zero mean, unit amplitude: 15 RRc, 31 RRab, 17 DCEP_F (oversampling the 7-13 d Hertzsprung progression), 11 DCEP_1O (Tables 5-6, Fig. 28). Use: fit sparse Gaia or 4MOST/WEAVE RVs to get systemic velocities (p. 23-24).
- **Photometric transformations** from XP synthetic photometry: LSST $(g, r, i)$ on 3,684 HB stars and JWST-NIRCam F070W, F090W on 3,704 HB stars to G, BP, RP, quadratic in colour, residuals < 0.01 mag, $G < 15$ calibrators (p. 25-26). LSST, with col $= r - i$:
$$G = 0.5(r+i) - 0.248\,\mathrm{col}^2 + 0.817\,\mathrm{col} + 0.033$$
$$G_\mathrm{RP} = 0.5(r+i) - 0.086\,\mathrm{col}^2 + 0.493\,\mathrm{col} + 0.348$$
$$G_\mathrm{BP} = g - 0.488\,\mathrm{col}^2 - 0.527\,\mathrm{col} + 0.034$$

## 6. Conclusions
DR4 parallaxes, photometry and RVs pass the pulsator tests: consistent cluster parallaxes, near-zero photometric-trigonometric offsets, a smaller Cepheid metallicity term, and maps from bar to outer halo (p. 26-27).

## Comparison with DR3
- Globular cluster parallaxes consistent (4 ± 24 µas), 1.7 times more precise.
- DCEP individual parallax residuals tighter (0.021 against 0.032 mas); RRL core tighter but with outliers.
- DCEP $\lvert\gamma\rvert$ about halved (dynamic Wesenheit, better parallaxes).
- DR4 adds epoch RVs, enabling templates and 6D RRL kinematics.

## Using it
Photometric parallax test for your own RRL selection (untested):
```python
import numpy as np
alpha, beta = -2.6872, -1.0898          # ABL, p. 9
logPF = np.where(is_rrc, np.log10(P) + 0.127, np.log10(P))
plx_abl = 10**(0.2*(alpha*logPF + beta)) * 10**(-0.2*(w - 10))   # mas
z = (plx_abl - (plx - zp_corr)) / (1.1*plx_err)                   # 10% inflation, p. 12
```
`w` must be the same Wesenheit as in the paper (coefficient: check p. 9). `zp_corr` is `tentative_parallax_bias_correction` with the sign convention of the datamodel.

Mira distance from the LMC-calibrated PW (untested):
```python
mu = w_obs - (10.550 - 6.186*np.log10(P/200.0)) + 18.477   # check whether a already includes mu_LMC, p. 10
```
The intercept 10.550 may be apparent (LMC) or absolute; check Table 1 before use.

## Caveats and Known Limitations
- Pure-PW RRL distances 3.3-5.2% short at $[\mathrm{Fe/H}] \lesssim -2$ (p. 9).
- HADS PL uses DR4 parallaxes, so no independent distances; the PW is non-linear.
- DCEPs: -7 µas/mag trend at $G < 10$, $\sigma_z = 1.38$, $\epsilon = -14$ µas needed.
- 209 RRLs with |RV| > 500 km/s, mostly without epoch RVs.
- Mira PW only for $P < 400$ d; O/C split from RP peaks.
- Transformations valid only in the HB colour range; calibrated at $G < 15$ to avoid XP non-linearity near $G \gtrsim 18$.
- Clusters with fewer than 10 RRLs give unreliable photometric parallax tests.

## Thesis angle
- **Bright-star parallax systematics.** The -7 µas/mag DCEP trend and $\epsilon = -14$ µas matter for astrometric planet searches around bright stars ($G < 10$): parallax and its errors carry a residual systematic; inflate errors by about 1.4 when using formal $\sigma_\varpi$ at the bright end. Related: [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]].
- **ABL as a template** for fitting in parallax space, e.g. companion masses that depend on distance: keep likelihoods in the measured quantity.
- **Cauchy likelihood** for contaminated samples, e.g. population fits to NSS orbits.
- **Validation design.** Clusters, photometric distances and external catalogues together; useful when validating astrometric orbits against RV.

## Points to remember
- Four pulsator classes cover about 50 Myr to more than 10 Gyr.
- ABL: $a = \varpi\,10^{0.2(w-10)}$, linear in parallax, uses negative parallaxes.
- RRL PW: $\alpha = -2.6872$, $\beta = -1.0898$, RMS 0.227; 11,602 calibrators; 221,013 distances.
- RRc fundamentalised with +0.127 in $\log P$.
- HADS: Cauchy-likelihood PL, slope -3.73, no break at 10% errors.
- DCEP PWZ with dynamic Wesenheit; $\epsilon = -14$ µas; $\lvert\gamma\rvert$ smaller than DR3.
- Mira PW from 497 LMC stars, $P < 400$ d, $\sigma_\mathrm{int}$ 0.271.
- GC parallaxes DR3-DR4: 4 ± 24 µas; precision gain 1.7.
- Photometric minus trigonometric: -1 ± 9 (RRL), -2 ± 7 µas (DCEP).
- DCEP bright-end trend -7 µas/mag, $\sigma_z = 1.38$.
- RRL halo profile breaks at about 20 kpc (GSE) and 50 kpc (LMC).
- RV templates (74 stars) and LSST/JWST transformations released.

## Questions to check yourself
1. Why does the ABL method fit in parallax space?
2. How is an RRc period fundamentalised?
3. Why a Student-t likelihood for HADS, and why not a PW?
4. What is $\epsilon$ and how was it found for Cepheids?
5. Why is the DCEP fit done in two alternating steps?
6. How did $\gamma$ change from DR3 and why?
7. What bias affects pure-PW RRL distances in ultra-faint dwarfs?
8. What do the cluster parallax comparisons show?
9. What two anomalies remain for bright Cepheids?
10. Why does the RRL density profile show bumps at 20 and 50 kpc?
11. How are the Mira distances and their errors computed?
12. How are the RV templates built and what are they for?

> [!example]- Answers
> 1. To keep Gaussian errors, use negative parallaxes and avoid $1/\varpi$ bias (p. 9).
> 2. $\log P_F = \log P_{1\mathrm{O}} + 0.127$ (p. 9).
> 3. Outliers are systematic; the PW fans out non-linearly towards bright W at long periods (p. 7-8).
> 4. Global parallax counter-correction in the residual model; fitted at about -14 µas, recovered by the +14 µas median residual (p. 33).
> 5. A simultaneous fit is degenerate and inflates $\gamma$; alternating fixes reddening and metallicity parameters in turn (p. 32).
> 6. From about -0.53 to a smaller value (first pass: -0.27); dynamic Wesenheit and better, bias-corrected parallaxes (p. 33).
> 7. Calibration at [Fe/H] about -1.5; at -2 and below distances 3.3-5.2% too short (p. 9).
> 8. DR3 and DR4 agree (4 ± 24 µas for 151 GCs, 3 ± 10 for 9 OCs), DR4 1.7 times more precise (p. 11).
> 9. -7 µas/mag trend at $G < 10$ and $\sigma_z = 1.38$ (p. 13).
> 10. GSE apocentre pile-up and the LMC (p. 14).
> 11. 20,000 Monte Carlo draws of the PW parameters and photometry; median and 16th/84th percentiles (p. 10).
> 12. Fourier fits with clipping and F-test harmonics, normalised to zero mean and unit amplitude; to get systemic RVs from sparse data (p. 23-24).

## Linked References
- [[Cepheid period-luminosity relation]]
- [[Variable stars as standard candles]]
- [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry]]
- [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]
- [[DPACP-274_RR_Lyrae]]
- [[DPACP-275_Cepheids]]
- [[DPACP-254_Long_Period_Variables]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
