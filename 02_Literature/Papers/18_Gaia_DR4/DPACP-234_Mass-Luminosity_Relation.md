---
layout: "default"
title: "DPACP-234 Mass-Luminosity Relation"
---
# DPACP-234 Mass-Luminosity Relation

## Metadata
- **Authors:** Gaia Collaboration, C. Babusiaux, A. Jorissen, K. Dsilva, P. Gavras, Y. Damerdji, C. Siopis, J. Portell, et al.
- **Title:** Gaia Data Release 4: Mass-luminosity relation
- **Journal:** A&A, Gaia DR4 special issue (A&A proofs, manuscript no. DPACP234_MassLum, dated November 28, 2026)
- **Status:** check, no received/accepted dates printed
- **PDF:** DR4-DPACP-234-MassLum.pdf
- **Orbit fitter:** BINARYS v4.04 (`https://gricad-gitlab.univ-grenoble-alpes.fr/ipag-public/gaia/binarys`) and bolometric correction tool `gdr4bcg` (`https://www.cosmos.esa.int/web/gaia/dr4-bolometric-correction-tool`)

> **Source check (2026-12-02, pass 2).** Read the entire paper: Sect. 1 introduction (pp. 1-2), Sect. 2 direct masses from AstroSpectroSB2 and EclipsingSpectroSB2 including the contact-binary MLR (pp. 2-5), Sect. 3 resolved-pair DIPD/XM handling, BINARYS/MCMC orbit fitting, epoch/SEAPipe photometry, WDs, triples, and GJ 3522 transit swapping (pp. 5-11), Sect. 4 MLR and literature comparisons (pp. 11-13), Sect. 5 conclusions and Table 2 (pp. 13-14), Appendix A colour/temperature/bolometric/radius relations and ADQL query (pp. 21-22), and Appendix B gallery of extreme resolved orbits (pp. 23-24). All numbers, equations, and column names come from the PDF.

## Executive Summary
This performance-verification paper derives direct dynamical stellar masses from Gaia DR4 binaries alone and builds an empirical mean solar-neighbourhood mass-$M_G$ relation and [[Mass-luminosity relation]] (MLR) from $30\,M_\mathrm{Jup}$ to $2\,M_\odot$ (p. 1, p. 11). Three Gaia DR4 routes are explored: `AstroSpectroSB2` (224 systems, median mass precision **8%**), `EclipsingSpectroSB2` (350 systems, revealing the alternative contact-binary MLR $L_2/L_1 \simeq q^{0.92}$ while detached systems remain degenerate), and full relative orbits fitted to Gaia DR4 epoch astrometry for close resolved pairs (**103** well-constrained pairs with median mass precision **3%**, plus **381** `MROnly` systems with mass-ratio SNR $> 10$, published in `gaiadr4.resolved_pair_orbit`) (p. 13). Combining **637 main-sequence stars** (224 `AstroSpectroSB2`, 93 resolved pairs, 2 outer components of triples, and GJ 3522 B) produces a smooth spline mass-$M_G$ relation (Table 2), mapped into $\log L$ and $R$ via `gdr4bcg` and a 50 pc dwarf calibration. A two-slope $\log M$-$\log L$ fit breaks at **$0.49 \pm 0.05\,M_\odot$**, and BT-Settl and BASTI tracks match the low-mass end better than PARSEC (pp. 12-13).

| Dynamical-Mass Route | Archive Table(s) | Published / Used Sample | Median Mass Precision | Role in Final MLR |
|---|---|---|---|---|
| `AstroSpectroSB2` | `nss_two_body_orbit`, `nss_masses` | 224 systems (448 stars) | 8% (median SNR 13) | Fiducial spline uses $< 70$ pc subset; all 224 used for $1\sigma$ envelope |
| `EclipsingSpectroSB2` | `nss_two_body_orbit`, `nss_masses` | 350 filtered (27 contact with fill $> 0.9$) | Degenerate for detached | Excluded from main-sequence MLR; maps contact-binary MLR |
| Resolved pair orbits | `nss_resolved_pair` -> `resolved_pair_orbit` | 480 total in table (103 well-constrained, 381 `MROnly`) | 3% | 93 MS pairs + 2 triples + GJ 3522 B anchor low-mass end ($< 70$ pc) |

*(Check pp. 7, 13: Sect. 3.4 states 480 solutions in `resolved_pair_orbit`, while Sect. 5 quotes 103 well-constrained + 381 `MROnly` = 484; 93 of the 100 standard pairs enter Fig. 14 after excluding 3 WD pairs, 2 brown-dwarf pairs, and outliers.)*

## 1. Context and Comparison with DR3
Direct dynamical masses require complete orbital parameters from [[Binary star orbits]]: either resolved visual/astrometric orbits or SB2 radial-velocity orbits combined with astrometry or eclipses (p. 1). Relative to Gaia DR3 (where Chevalier et al. 2023 combined 56 DR3 NSS + literature SB2 systems with 6 imaged binaries), Gaia DR4 delivers: (1) more numerous and accurate `AstroSpectroSB2` and `EclipsingSpectroSB2` solutions, (2) the first catalogue of resolved physical pairs with correlated accelerated/jerk sky motion (`gaiadr4.nss_resolved_pair`), and (3) public epoch astrometry, photometry, XP, and RVS data enabling full resolved-pair orbit fitting (pp. 1-2).

## 2. Direct Masses from NSS Tables
Direct dynamical masses live in `gaiadr4.nss_masses` (`combination_method = 'ASTROSPECTROSB2'` or `'ECLIPSINGSPECTROSB2'`) from joint epoch fits in `gaiadr4.nss_two_body_orbit` (the paper does not use the post-hoc `ORBITAL_SB2` or `ECLIPSING_SB2` combinations) (p. 2).

Combined solutions show high goodness of fit (`gof`), indicating underestimated uncertainties from bright-star/$G = 11$-12 mag astrometric error underestimation, photometric errors/outliers in EBs, and SB2 template mismatch in RVS. Even after Halbwachs et al. (2023) error inflation, SB2 semi-amplitude errors remain underestimated, so the authors recompute the RV semi-amplitude SNR from the MAD of the residuals (stricter than `nss_masses`). Distances are $1/\varpi$ after applying `tentative_parallax_bias` (Lindegren et al. 2026) (p. 2).

### 2.1 `AstroSpectroSB2`
Masses and flux ratio $F_2/F_1$ combine the spectroscopic mass function (Eq. 1), the SB2 mass ratio $q = M_2/M_1 = K_1/K_2$, the astrometric inclination $i$, and the astrometric mass function (Eq. 2) (p. 2):
$$\frac{M_2^3 \sin^3 i}{(M_1 + M_2)^2} = 1.0385 \times 10^{-7}\,K_1^3 (1-e^2)^{3/2} P, \qquad (M_1 + M_2)\!\left(\frac{M_2}{M_1+M_2} - \frac{F_2}{F_1+F_2}\right)^3 = \frac{(a_0/\varpi)^3}{(P/365.25)^2},$$
with $P$ in days, $K_1$ in $\mathrm{km\,s^{-1}}$, and $a_0, \varpi$ in mas. See [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]] for the photocentre factor $B - \beta$. Note that the pipeline flag `all_source_rvs.astrometric_motion_corrected` applies a photocentre-based RV correction, which is not strictly valid for SB2s (each star has its own astrometric motion), though the effect is negligible at `nss_masses` precision (pp. 2-3).

**Quality cuts (yielding 224 systems, median mass SNR = 13, Fig. 1):** `gof < 20`, MAD-based RV semi-amplitude SNR $> 10$, SNR of the astrometric-to-spectroscopic mass-function ratio $> 10$, flux-ratio SNR $> 2$, both mass SNRs $> 5$, and giant removal $M_{G,0} > -2.5 + 6(G_\mathrm{BP}-G_\mathrm{RP})_0$ or $M_{G,0} > 5$ (p. 3).

### 2.2 `EclipsingSpectroSB2`
By convention, `EclipsingSpectroSB2` assigns the brightest star as primary, which can swap primary/secondary relative to the SB2-only solution (when using `rvs_epoch_parameters_double`, `is_reordered` flags per-transit swaps, and an extra global swap may be needed to reproduce `EclipsingSpectroSB2`, see Gaia DR4 known issue `NSSEclipsingSpectroSBxComponentSwap`) (p. 3).

Filtering for individual 68%-interval magnitude width $< 0.5$ mag and RV semi-amplitude SNR $> 3$ yields **350 systems** (Fig. 2). Plotting $F_{G,2}/F_{G,1}$ vs $q = M_2/M_1$ colour-coded by Roche-lobe `fill_factor` splits the sample cleanly into two sequences (Fig. 3, pp. 3-4):

1. **Detached systems (Sect. 2.2.1, both `fill_factor < 0.8`, $1$-$3\,M_\odot$):** cluster roughly near Eker et al. (2018)'s intermediate-mass relation $\log(L_2/L_1) = 4.329\,\log(M_2/M_1)$, but with large scatter and overly massive secondaries. Sparse Gaia $G$-band light curves measure the sum of radii $R_1 + R_2$ from total eclipse duration, but cannot resolve ingress/egress to separate $R_1$ and $R_2$ when stars lack tidal distortion, leaving degeneracies between individual radii, $i$, and $T_\mathrm{eff}$. Breaking this degeneracy requires joint multi-band ($G, G_\mathrm{BP}, G_\mathrm{RP}$) and epoch XP/RVS temperature constraints (pp. 3-4).
2. **Contact binaries (Sect. 2.2.2, 27 W UMa systems with both `fill_factor > 0.9`, all actually $> 1$, $q < 0.68$, $0.72 < T_{\mathrm{eff},2}/T_{\mathrm{eff},1} < 1.23$, $P = 0.3$-0.8 d, Fig. 4):** primary stars sit near the classical main-sequence MLR, whereas low-mass secondaries ($0.3$-$0.9\,M_\odot$, peaking at $0.6\,M_\odot$) are far overluminous and follow the **[[Contact-binary alternative mass-luminosity relation from Roche-lobe geometry\|contact-binary alternative MLR]]** (Lucy 1968; Tassoul 2000; Fabry et al. 2023):
   $$\frac{L_2}{L_1} = \left(\frac{f(q)}{f(1/q)}\right)^2 \simeq q^{0.92}, \qquad f(q) = \frac{0.49\,q^{2/3}}{0.6\,q^{2/3} + \ln(1 + q^{1/3})}.$$

![gdr4 p234 eb contact mlr](../../../assets/images/gdr4_p234_eb_contact_mlr.png)
*Fig. 3 of DPACP-234, p. 4. `EclipsingSpectroSB2` $G$-band flux ratio $F_{G,2}/F_{G,1}$ vs mass ratio $q = M_2/M_1$, colour-coded by `fill_factor_primary` (fill) and `fill_factor_secondary` (border). Dashed curve: classical detached MLR ($q^{4.329}$, Eker et al. 2018); red curve: contact-binary MLR ($q^{0.92}$, Eq. 5).*

> [!math]- Derivation: Contact-binary MLR (Eqs. 3-5) and dynamical mass / luminosity equations
> **1. Contact-binary alternative MLR (p. 4):**
> In a W UMa contact binary, both components share a common convective envelope so $T_1 \approx T_2$, and each star fills its Roche lobe radius $R_{R,i}$:
> $$R_1 = a\,f(1/q), \qquad R_2 = a\,f(q), \qquad f(q) = \frac{0.49\,q^{2/3}}{0.6\,q^{2/3} + \ln(1 + q^{1/3})}$$
> (Eggleton 1983), where $q = M_2/M_1$ and $a$ is the relative semi-major axis. From the Stefan-Boltzmann law $L_i = 4\pi R_i^2 \sigma T_i^4$, setting $T_1 = T_2$ cancels $4\pi\sigma T^4$ and $a^2$ (my step):
> $$\frac{L_2}{L_1} = \left(\frac{R_2}{R_1}\right)^2 = \left(\frac{f(q)}{f(1/q)}\right)^2 \simeq q^{0.92}.$$
> Furthermore, surface gravity scales as $g_2/g_1 = (M_2/M_1)(R_1/R_2)^2 = q / q^{0.92} = q^{0.08} \approx 1$ (my step), so both components have nearly identical $T_\mathrm{eff}$ and $\log g$, hence nearly identical $BC_G$, meaning $F_{G,2}/F_{G,1} \approx L_2/L_1 \simeq q^{0.92}$.
>
> **2. Solving `AstroSpectroSB2` for $M_1, M_2, F_2/F_1$ (Eqs. 1-2, p. 2):**
> With $q = K_1/K_2 = M_2/M_1$, substitute $M_2 = q M_1$ into Eq. (1) (my step):
> $$\frac{q^3 M_1 \sin^3 i}{(1+q)^2} = f_\mathrm{spec} \implies M_1 = \frac{(1+q)^2}{q^3 \sin^3 i}\,f_\mathrm{spec}, \qquad M_2 = q M_1.$$
> With $M_1+M_2$ known, Eq. (2) gives $\lvert B - \beta\rvert = \left[\frac{(a_0/\varpi)^3}{(M_1+M_2)(P/365.25)^2}\right]^{1/3}$, where $B = M_2/(M_1+M_2)$ and $\beta = F_2/(F_1+F_2)$, yielding $F_2/F_1 = \beta/(1-\beta)$.
>
> **3. Luminosity and radius from $M_G$ and $T_\mathrm{eff}$ (Eqs. A.1-A.2, pp. 21-22):**
> $$\log_{10}(L/L_\odot) = -\frac{M_G + BC_G - M_{\mathrm{bol},\odot}}{2.5}, \qquad \frac{L}{L_\odot} = \left(\frac{R}{R_\odot}\right)^2 \left(\frac{T_\mathrm{eff}}{T_{\mathrm{eff},\odot}}\right)^4,$$
> with $M_{\mathrm{bol},\odot} = 4.74$ mag and $T_{\mathrm{eff},\odot} = 5772$ K.

## 3. Resolved Pairs
Candidate resolved pairs come from test runs of the new DR4 resolved-pair pipeline (`ResolvedPairAcceleration`, `ResolvedPairJerk`, `DiverseAcceleration`, `DiverseJerk`, published in `gaiadr4.nss_resolved_pair` and `gaiadr4.nss_resolved_pair_supp`) with $\varpi > 10$ mas; 11% of the 103 well-constrained pairs derived here were dropped by the final NSS post-processing filters (p. 5).

### 3.1 Identification and Resolution of Close Source Pairs (DIPD and XM)
In DR3, close pairs appeared only as `ipd_frac_multi_peak`, and IDU switched centroids between the two stars intra- and inter-transit. DR4 introduces two major upgrades (p. 5):
1. **DIPD (Detection and Image Parameters Determination):** aligns and combines AF2-AF9 windows per transit to extract consistent multi-peak detections down to $\sim 0.2''$ (and up to $\Delta G = 5$ mag, Fig. 5; below $\sim 120$ mas AL separation, transits are flagged `blended`). Counts appear in `all_source_astrometry` (`matched_transits`, `verified_transits`), and ~12 million new secondary sources were created from DIPD alone without on-board detections.
2. **Improved Cross-Match (XM):** uses accurate DIPD coordinates instead of coarse on-board positions, linking close pairs via `source_ids_sharing_transits` in `all_source_astrometry`.

### 3.2 Full Astrometric Orbital Fitting (`BINARYS`)
Relative and barycentric orbits are fitted directly to individual CCD AL observations using **BINARYS v4.04** (TMB maximum likelihood + **TMBstan** MCMC for asymmetric 68% quantiles and jitters) (pp. 5-6):
- **17 fitted parameters:** 7 orbital elements ($P, T_P, e, i, \omega_2, \Omega, a_{21}$), mass ratio $q = M_2/M_1$, 5 barycentre astrometric parameters ($\alpha, \delta, \varpi, \mu_{\alpha\ast}, \mu_\delta$), 2 pseudocolours, and 2 astrometric jitters.
- **Parallax bias check:** allowing the secondary parallax zero point to float shows no systematic proximity bias down to 0.01 mas scatter (Fig. 6, p. 6). Perspective acceleration uses `rv_used_in_astrometry` (or SIMBAD RVs for the nearest stars).
- **Per-transit outlier and $\mathrm{TUWE}_j$ handling:** always discards `blended` transits; rejects $5\sigma$ intra-transit CCD outliers; computes per-transit $\mathrm{TUWE}_j$ (see [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]]) from the MAD of CCD AL residuals, inflating transit errors when $\mathrm{TUWE}_j > 1.1$ and dropping transits with $\mathrm{TUWE}_j > 5 \times \mathrm{MAD}(\mathrm{TUWE}_j)$; fits circular then eccentric orbits with AGIS downweighting and iterative $50\sigma \to 10\sigma$ outlier removal; keeps solutions with converged MCMC, `gof < 100`, and mass-ratio SNR $> 10$ (p. 6).

### 3.3 Resolved-Pair Photometry
Because `PhotPipe` (`all_source_photometry`) did not remove blended transits, close pairs often receive identical biased magnitudes (Fig. 7, pp. 6-7). The authors recompute $G$ from epoch CCD photometry after removing blended/unused transits (using `PhotPipe` only if consistent with the clean median; falling back to SEAPipe `gaia_source_environment.phot_g_mean_mag`, or deblending from the primary + blended median, recorded in `phot_g_mag_origin`). SEAPipe residual images (available via DataLink) independently reveal the companion's orbital arc around the subtracted primary (Fig. 8, p. 7).

### 3.4 Resolved-Pair Results, White Dwarfs, Triples, and Transit Swaps
The archive table `gaiadr4.resolved_pair_orbit` (Performance Verification section) publishes 480 converged solutions (`gof < 100`, $q$ SNR $> 10$). Well-constrained masses require both mass SNRs $> 10$, MCMC $\hat{R} < 1.12$, and $P < 60$ yr ($1\sigma$) / $100$ yr ($2\sigma$); the rest are flagged **`MROnly`** (mass ratio only safe, 381 systems) (pp. 7, 13).

![gdr4 p234 resolved params](../../../assets/images/gdr4_p234_resolved_params.png)
*Fig. 9 of DPACP-234, p. 8. Properties of the 100 well-constrained resolved pairs: relative semi-major axis $a_{21}$ (mas, median 300 mas, max $2''$) vs $\Delta G$ (left), $e$ vs $P$ (middle), and $a_{21}$ (au) vs distance (right).*

![gdr4 p234 resolved mass mg](../../../assets/images/gdr4_p234_resolved_mass_mg.png)
*Fig. 10 of DPACP-234, p. 8. Masses and $M_G$ for 200 stars in 100 resolved pairs (green: primary, blue: secondary, red: 4 outliers). Note the 3 resolved double-degenerate WD pairs ~5 mag below the main sequence, the $M_G \sim 17.5$ substellar gap, and the 2 brown-dwarf pairs at bottom right.*

Key benchmark systems and sub-populations (Sect. 3.4 & Appendix B, pp. 7-11, pp. 23-24):
- **Substellar & extreme pairs:** least massive is **Luhman 16** ($M_1 = 34.7^{+0.9}_{-1.1}\,M_\mathrm{Jup}$, $M_2 = 28.9 \pm 0.8\,M_\mathrm{Jup}$); second is **$\epsilon$ Indi B** ($67.1^{+1.1}_{-1.4}$ and $53.0 \pm 0.7\,M_\mathrm{Jup}$); most massive is **$\beta$ CrB** ($2.23^{+0.12}_{-0.11}\,M_\odot$, correcting Hipparcos photocentre parallax bias); highest eccentricity is **GJ 2060** ($e = 0.89^{+0.03}_{-0.01}$); smallest separation is $a_{21} = 112^{+14}_{-0.7}$ mas; longest period is $P = 57^{+2}_{-21}$ yr. A clear gap at $M_G \sim 17.5$ marks the stellar/substellar transition (p. 7).
- **Resolved double-degenerate white dwarfs (Sect. 3.4.1, Table 1, pp. 8-10):** 3 well-constrained WD pairs (+ 1 `MROnly` pair) sit ~5 mag below the main sequence with nearly circular orbits ($e = 0.027$-0.071), periods 12.7-19.5 yr, and masses $0.56$-$0.66\,M_\odot$ (testing the [[White dwarf mass-radius relation]]):

| Gaia ID1 | Gaia ID2 | $M_1$ ($M_\odot$) | $M_2$ ($M_\odot$) | $M_{G1}$ | $M_{G2}$ | $\varpi$ (mas) | $P$ (yr) | $e$ | Flag |
|---|---|---|---|---|---|---|---|---|---|
| `975968340910692608` | `975968340912517248` | $0.616^{+0.005}_{-0.003}$ | $0.584^{+0.005}_{-0.003}$ | 14.83 | 15.01 | $88.54^{+0.06}_{-0.07}$ | $19.5^{+0.8}_{-0.9}$ | $0.05^{+0.03}_{-0.01}$ | `WD` |
| `4485114023716013440` | `4485114023716013568` | $0.663^{+0.006}_{-0.010}$ | $0.559^{+0.008}_{-0.014}$ | 14.89 | 13.90 | $32.35^{+0.07}_{-0.06}$ | $12.7^{+0.5}_{-0.3}$ | $0.027^{+0.014}_{-0.002}$ | `WD` |
| `4938213694539824896` | `4938213694541826304` | $0.636^{+0.004}_{-0.005}$ | $0.626^{+0.004}_{-0.004}$ | 14.99 | 14.91 | $57.82 \pm 0.06$ | $13.4^{+0.4}_{-0.3}$ | $0.071^{+0.006}_{-0.001}$ | `WD` |
| `2326992566348026624` | `2326992566348026496` | $0.7 \pm 0.1$ | $0.6 \pm 0.1$ | 13.61 | 13.92 | $17.30 \pm 0.11$ | $57.7^{+12.8}_{-31.9}$ | $0.122^{+0.480}_{-0.054}$ | `WD MROnly` |

- **Triples & multiple astrometric orbits (Sect. 3.4.2-3.4.3):** 27 pairs have inner `OrbitalAlternativeAcceleration`/`Jerk` entries in `nss_multiple_orbits`. Four high-significance triples (**HD 29803**, **HD 188753**, **HD 157948**, **G 179-30**, flagged `TripleMAO`, Figs. 11-12) were solved jointly; the inner pair gives total inner mass (outlier on MLR), while the outer secondary falls cleanly on the MLR (2 enter Fig. 14).
- **Short-period transit swaps (Sect. 3.4.4, Fig. 13):** pairs with $P <$ DR4 baseline suffer XM transit-assignment swaps. Re-assigning swapped transits in **GJ 3522** ($P = 5.5$ yr) recovers $M_1 = 0.412 \pm 0.001\,M_\odot$ (an unresolved 7.6 d SB2), $M_2 = 0.234 \pm 0.001\,M_\odot$ (enters MLR), and $\varpi = 144.34^{+0.05}_{-0.06}$ mas (vs corrupted `all_source_astrometry` values of $131 \pm 2$ and $161 \pm 2$ mas) (pp. 10-11).

![gdr4 p234 gj3522 swap](../../../assets/images/gdr4_p234_gj3522_swap.png)
*Fig. 13 of DPACP-234, p. 11. Sky trajectories of GJ 3522 ($P = 5.5$ yr): original red/blue transit assignments swap sides in the lower right relative to the dashed orbital paths; reassigning them yields 0.3% mass precision.*

## 4. The Mass-Luminosity Relation and Model Comparisons
Combining **637 main-sequence stars** (224 `AstroSpectroSB2` + 93 resolved pairs + 2 outer triple components + GJ 3522 B; brown-dwarf pairs excluded) via a density-weighted median spline (`COBS`, 10 knots, 100 MCMC/MC draws per star) gives the fiducial mass-$M_G$ relation (green line, using `< 70` pc `AstroSpectroSB2` to stay solar-metallicity and remove sub-giants) and its $1\sigma$ envelope (all stars) (Fig. 14, p. 11).

Because XP ($3.5'' \times 2.1''$) and RVS ($76'' \times 1.8''$) windows are blended for all pairs with separation $< 2''$ (and Apsis assumes single stars for SB2s), Apsis metallicities cannot be used. Instead, Appendix A calibrates $M_G$ to $(G_\mathrm{BP}-G_\mathrm{RP})$, $(G-G_\mathrm{RP})$, and $(G-K_s)$ on 50 pc dwarfs, maps $(G-K_s) \to T_\mathrm{eff}$ via PARSEC (checked against GSP-Spec, GSP-Phot, ESP-UCD in Fig. A.3), applies `gdr4bcg` for $BC_G$ and $\log L$ (Eq. A.1), and checks the resulting Stefan-Boltzmann radii (Eq. A.2) against JMDC interferometric radii (Fig. A.4) (p. 12, pp. 21-22).

![gdr4 p234 mass mg](../../../assets/images/gdr4_p234_mass_mg.png)
*Fig. 14 of DPACP-234, p. 11. Empirical mass-$M_G$ relation from 637 stars: `AstroSpectroSB2` (squares) and resolved pairs (circles). Green line: `< 70` pc fiducial; grey envelope: $1\sigma$ across all stars.*

![gdr4 p234 mlr zoom](../../../assets/images/gdr4_p234_mlr_zoom.png)
*Fig. 15 of DPACP-234, p. 12. Low-mass mass-$M_G$ (left) and mass-$\log L$ (right) from resolved pairs vs Chevalier 2023, Eker 2018, BT-Settl, PARSEC, and BASTI. PARSEC and Eker 2018 diverge below $\sim 0.5\,M_\odot$, while BT-Settl and BASTI match the MLR well.*

![gdr4 p234 mass mk](../../../assets/images/gdr4_p234_mass_mk.png)
*Fig. 16 of DPACP-234, p. 13. Derived mass-$M_K$ relation vs Mann et al. (2019), Delfosse et al. (2000), and Benedict et al. (2016) HST points, with relative mass residuals below.*

Key findings from Sect. 4 (pp. 12-13):
- **Literature & model comparison (Fig. 15):** mass-$M_G$ matches Chevalier et al. (2023). The MLR matches Eker et al. (2018) down to $0.5\,M_\odot$ but predicts higher luminosities below $0.5\,M_\odot$ (same discrepancy with PARSEC). **BT-Settl** and **BASTI** match the low-mass MLR well (BASTI's offset in mass-$M_G$ points to an issue in BASTI's 2023 bolometric correction update). Mass-$M_K$ agrees closely with Mann et al. (2019) and Benedict et al. (2016) (Fig. 16).
- **Slope break at $0.49 \pm 0.05\,M_\odot$:** a piecewise linear fit to $\log M$-$\log L$ finds a single break at $0.49 \pm 0.05\,M_\odot$ (slightly above Eker et al. 2018's $0.45\,M_\odot$), coinciding with the onset of strong metallicity broadening of the Gaia HRD at $9 \lesssim M_G \lesssim 12$. No slope change is detected at the [[The Jao gap and a gradual change in M dwarf magnetic activity at the fully convective boundary\|Jao gap]] ($M_G \sim 10$) or at $\sim 0.2\,M_\odot$.
- **Table 2 excerpt** (p. 14, tabulated every 0.1 mag from $M_G = 1.0$ to $15.9$):

| $M_G$ (mag) | $M$ ($M_\odot$) | $\log_{10}(L/L_\odot)$ | $G_\mathrm{BP}-G_\mathrm{RP}$ | $G-K_s$ | $T_\mathrm{eff}$ (K) | $BC_G$ (mag) | $R$ ($R_\odot$) |
|---|---|---|---|---|---|---|---|
| 1.0 | $2.203^{+0.152}_{-0.075}$ | - | $0.09^{+0.39}_{-0.14}$ | - | 8317 | - | - |
| 4.4 | $1.096^{+0.034}_{-0.229}$ | 0.11 | $0.76^{+0.06}_{-0.04}$ | $1.32^{+0.12}_{-0.06}$ | 5874 | 0.07 | 1.09 |
| 14.5 | $0.094^{+0.004}_{-0.007}$ | -3.09 | $4.46 \pm 0.08$ | $4.98^{+0.11}_{-0.13}$ | 2648 | -2.04 | 0.14 |
| 15.9 | $0.074 \pm 0.003$ | - | - | - | - | - | - |

## Using It
Baseline ADQL query printed in Fig. A.1 (p. 21) to build the clean 50 pc Gaia DR4 HRD (untested; note missing comma/parenthesis typo in the paper's figure text fixed minimally below):

```sql
-- Untested ADQL (from Fig. A.1, p. 21): clean 50 pc dwarf sample for HRD / colour calibration
SELECT
    phot_g_mean_mag + 5 + 5 * LOG10((parallax - tentative_parallax_bias) / 1000.) AS MG,
    (phot_bp_mean_flux + phot_rp_mean_flux) / phot_g_mean_flux AS phot_bp_rp_excess_factor,
    bp_rp
FROM gaiadr4.gaia_source
WHERE parallax > 20
  AND unreliable_astrometry = 'false'
  AND unreliable_g_photometry = 'false'
  AND parallax_over_error > 10
  AND ruwe < 1.4
  AND phot_bp_mean_flux_over_error > 20
  AND phot_rp_mean_flux_over_error > 20
  AND phot_g_mean_flux_over_error > 50
  AND ABS(gaia_phot_bp_rp_excess_factor_corr(
        phot_g_mean_flux, phot_bp_mean_flux, phot_rp_mean_flux, bp_rp, 'DR4')) < 0.5
```
For the resolved-pair orbits, query `gaiadr4.resolved_pair_orbit` (Performance Verification section) and filter out `flag` containing `'MROnly'` or `'WD'` when selecting main-sequence dynamical masses; compute $M_{G1} = \mathrm{phot\_g\_mag\_primary} - 10 + 5\log_{10}(\varpi)$ (Table 1 notes, p. 10).

## Caveats and Known Limitations
- **Mass range & selection blind spots:** `AstroSpectroSB2` misses massive stars (hard SB2 detection + astrometry favours face-on orbits) and cool dwarfs ($T_\mathrm{eff} \lesssim 3800$ K molecular bands, RVS magnitude limit, and SB2 template temperature-ratio cap of 1.3) (pp. 12-13).
- **Underestimated uncertainties:** high `gof` in combined NSS solutions from bright/$G=11$-12 astrometric error underestimation and SB2 template mismatch; MAD-based SNR recomputation is needed (p. 2).
- **No metallicity or age term:** Table 2 is a mean solar-neighbourhood, solar-metallicity relation for $0.1$-$1\,M_\odot$; a 0.25 dex $[\mathrm{Fe/H}]$ shift changes $BC_G$ by up to 0.1 mag in cool dwarfs, and age widens the relation above $0.7\,M_\odot$ and below $0.1\,M_\odot$ (pp. 12-13).
- **Blended photometry & Apsis for close pairs:** `PhotPipe`, XP, and RVS are blended for all pairs $< 2''$; epoch CCD photometry or SEAPipe is required for clean $G$ magnitudes (p. 6, p. 12).
- **Short-period XM swaps:** resolved pairs with $P <$ DR4 baseline can have swapped transits between `source_id` entries, biasing `all_source_astrometry` parallaxes (e.g. GJ 3522) (pp. 10-11).

## Thesis Angle
An astrometric orbit measures the companion mass only once the host mass $M_\star$ is known (see [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]] and [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]]). Table 2 provides a Gaia-native $M_\star(M_G)$ relation for nearby main-sequence planet hosts consistent with Mann et al. (2019) in $M_K$. A concrete thesis test: compare DR4 exoplanet companion masses derived using Table 2, FLAME ([[DPACP-238_Masses_and_Ages_FLAME]]), and Mann et al. (2019), quantifying the systematic shift below $0.5\,M_\odot$ where PARSEC diverges. Second, the paper explicitly flags that strong metallicity broadening at $9 \lesssim M_G \lesssim 12$ blurs the dwarf and twin-dwarf sequences used to reject equal-mass binaries mimicking astrometric exoplanets (p. 13). Third, the 381 `MROnly` resolved pairs can be combined with Hipparcos or ground-based imaging to unlock hundreds of new dynamical masses, and the BINARYS + $\mathrm{TUWE}_j$ recipe (see [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]) is directly reusable for custom astrometric orbit fits.

## Points to Remember
- Three DR4 routes to dynamical masses: `AstroSpectroSB2` (224 systems, 8% median precision), `EclipsingSpectroSB2` (350 filtered; detached degenerate, 27 contact binaries trace $L_2/L_1 \simeq q^{0.92}$), and resolved-pair orbits (`resolved_pair_orbit`: 103 well-constrained at 3% median precision, 381 `MROnly`).
- Combining 637 main-sequence stars ($30\,M_\mathrm{Jup}$ to $2\,M_\odot$, excluding BDs/WDs from the spline) produces Table 2: a Gaia-native mass-$M_G$-$\log L$-$T_\mathrm{eff}$-$BC_G$-$R$ relation for $0.1$-$1\,M_\odot$ solar-neighbourhood dwarfs.
- DR4 DIPD + improved XM resolve close pairs down to $\sim 0.2''$ ($\Delta G$ up to 5 mag) and add ~12 million secondary sources; below ~120 mas AL separation, transits are flagged `blended`.
- `PhotPipe` does not remove blended transits, so close pairs need epoch CCD photometry or SEAPipe; XP ($3.5'' \times 2.1''$) and RVS ($76'' \times 1.8''$) are blended for all pairs $< 2''$.
- Per-transit $\mathrm{TUWE}_j$ inflation (`> 1.1`) and outlier rejection (`> 5 * MAD`) are required when fitting close-pair epoch astrometry with BINARYS/TMBstan.
- Three resolved double-degenerate WD pairs ($0.56$-$0.66\,M_\odot$, $P = 12.7$-19.5 yr, $e = 0.03$-0.07) sit ~5 mag below the main sequence; Luhman 16 ($34.7, 28.9\,M_\mathrm{Jup}$) and $\epsilon$ Indi B anchor the substellar end.
- Short-period resolved pairs ($P <$ DR4 baseline, e.g. GJ 3522 at 5.5 yr) suffer XM transit swaps that corrupt `all_source_astrometry` parallaxes until transits are reassigned.
- The $\log M$-$\log L$ relation has a slope break at $0.49 \pm 0.05\,M_\odot$; BT-Settl and BASTI match better than PARSEC and Eker et al. (2018) below $0.5\,M_\odot$.
- No slope break is seen at the Jao gap ($M_G \sim 10$) or at $0.2\,M_\odot$.
- Strong metallicity spread on the Gaia HRD at $9 \lesssim M_G \lesssim 12$ complicates separating twin binaries from astrometric exoplanets.

## Questions to Check Yourself
1. What are the three Gaia DR4 routes to dynamical masses, which archive table holds each, and what median mass precision do `AstroSpectroSB2` and resolved pairs achieve?
2. Why cannot detached `EclipsingSpectroSB2` solutions from Gaia DR4 be used directly to constrain the main-sequence MLR, and how can that degeneracy be broken?
3. How does the contact-binary alternative MLR ($L_2/L_1 \simeq q^{0.92}$) arise physically, and why does $F_{G,2}/F_{G,1} \approx L_2/L_1$ hold?
4. What two Gaia DR4 pipeline upgrades (DIPD and XM) made close resolved-pair astrometry possible down to $\sim 0.2''$?
5. Why must `PhotPipe` magnitudes be replaced by epoch CCD or SEAPipe photometry for close resolved pairs, and why can Apsis metallicities not be used?
6. What is the `MROnly` flag in `gaiadr4.resolved_pair_orbit`, and how can those 381 systems be turned into full dynamical masses?
7. What happens in `all_source_astrometry` when a resolved binary has an orbital period shorter than the Gaia DR4 baseline (like GJ 3522)?
8. Where is the slope break in $\log M$-$\log L$, which stellar models best match the low-mass end, and what does the $9 \lesssim M_G \lesssim 12$ metallicity spread mean for exoplanet vetting?

> [!example]- Answers
> 1. `AstroSpectroSB2` (`nss_two_body_orbit` / `nss_masses`, 8% median precision), `EclipsingSpectroSB2` (`nss_two_body_orbit` / `nss_masses`, degenerate for detached), and resolved-pair orbits (`resolved_pair_orbit`, 3% median precision) (p. 2, p. 13).
> 2. Sparse Gaia $G$-band light curves measure $R_1 + R_2$ from total eclipse duration but cannot resolve ingress/egress for non-tidally-deformed stars, leaving individual radii, $i$, and $T_\mathrm{eff}$ degenerate. Joint multi-band ($G, G_\mathrm{BP}, G_\mathrm{RP}$) and epoch XP/RVS temperature fits break the degeneracy (pp. 3-4).
> 3. Both stars fill their Roche lobes ($R_2/R_1 = f(q)/f(1/q)$) and share a common convective envelope ($T_1 \approx T_2$), so $L_2/L_1 = (R_2/R_1)^2 \simeq q^{0.92}$. Because $g \propto M/R^2 \propto q^{0.08} \approx 1$, both stars have nearly the same $T_\mathrm{eff}$, $\log g$, and $BC_G$ (p. 4).
> 4. DIPD aligns and combines AF2-AF9 windows per transit to detect multiple peaks consistently, and XM uses accurate DIPD coordinates instead of coarse on-board positions to link transits across scans (p. 5).
> 5. `PhotPipe` does not remove blended transits, giving identical blended magnitudes to both stars. XP ($3.5'' \times 2.1''$) and RVS ($76'' \times 1.8''$) windows are larger than the pairs' $< 2''$ separations, so spectra are blended (p. 6, p. 12).
> 6. `MROnly` marks pairs where the mass ratio has SNR $> 10$ but individual masses fail the SNR $> 10$, $\hat{R} < 1.12$, or $P < 60/100$ yr cuts (often due to $P$-$e$ degeneracy). Combining them with Hipparcos or literature epochs extends the baseline to constrain full masses (p. 7, p. 13).
> 7. Transits get swapped between the two `source_id` entries as the stars cross paths, corrupting parallaxes (131 and 161 mas in GJ 3522 vs the true 144.34 mas after reassigning transits) (pp. 10-11).
> 8. Break at $0.49 \pm 0.05\,M_\odot$; BT-Settl and BASTI match the low-mass MLR better than PARSEC and Eker et al. (2018). The strong metallicity spread at $9 \lesssim M_G \lesssim 12$ blurs the single-dwarf and twin-dwarf HRD sequences needed to reject equal-mass binaries mimicking exoplanets (pp. 12-13).

## Linked References
- [[Dynamical masses from Gaia DR4 binaries and the empirical mass to absolute G magnitude relation]]
- [[Mass-luminosity relation]]
- [[Binary star orbits]]
- [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]]
- [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]]
- [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]
- [[White dwarf mass-radius relation]]
- [[The Jao gap and a gradual change in M dwarf magnetic activity at the fully convective boundary]]
- [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]]
- [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]]
- [[DPACP-238_Masses_and_Ages_FLAME]]
- [[Gaia_DR4_MOC]]
