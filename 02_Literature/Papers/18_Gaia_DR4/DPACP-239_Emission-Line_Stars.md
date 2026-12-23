---
layout: "default"
title: "DPACP-239 Emission-Line Stars"
---
# DPACP-239 Emission-Line Stars

## Metadata
- **Authors:** Y. Frémat, O. Marchal, R. Blomme, O. L. Creevey, P. Sartoretti, C. A. L. Bailer-Jones, R. Drimmel, A. Guerrier, et al.
- **Title:** Gaia Data Release 4: Processing of emission-line stars by the RVS and Apsis pipelines
- **Journal:** A&A, Gaia DR4 special issue (manuscript no. aa63558-26, dated November 17, 2026)
- **Status:** Accepted 16 November 2026
- **PDF:** DR4-DPACP-239-emission-line-stars.pdf

> **Source check (2026-12-02, pass 2).** Read in full: abstract and Sect. 1 (pp. 1-2), Sect. 2 RVS CNN detection (pp. 2-3), Sect. 3 ESP-ELS pEW, RFC3, labelling (pp. 3-5), Sect. 4 coverage and Tables 1 to 3 (pp. 5-7), Sect. 5 discussion: LAMOST comparison, P(Hα), RVS vs Apsis samples, WR and PN candidates, sky distribution, RVS invalidation (pp. 7-11), Sect. 6 conclusions (pp. 11-12) and the ADQL listings of Appendix C (p. 23). Appendix figures A.1 to A.9 seen only through their captions. Thesis remarks are my own context.

## Executive Summary
Emission lines (chromospheres, winds, discs, mass transfer) break the photospheric templates used by RVS and Apsis. DR4 flags them two ways. The RVS pipeline runs a CNN on every epoch CCD spectrum (846 to 870 nm, Ca II triplet and Paschen lines) for $G_\text{RVS}^\text{ext} \le 13$ and nulls the radial velocity when more than 40% of transits show emission. Apsis ESP-ELS measures the Hα pseudo-equivalent width in the mean RP spectrum for G < 18.3, computes an emission probability with a random forest, and labels emitters into seven classes. The two samples barely overlap: 2132 sources in both, 10 033 RVS only (many carbon stars and Miras), 34 549 Apsis only (mostly Be stars). Chapter context: [[11_Astrophysical_Parameters_Apsis]] (ESP-ELS) and [[05_Spectroscopic_Processing_RVS]].

## 1. Introduction
(pp. 1-2) Emission makes the RV templates fail and biases photospheric APs. DR3 published ESP-ELS results; DR4 adds the RVS CNN and the epoch-level flag. Both pipelines prefer purity to completeness because a flag removes data.

## 2. Detection of emission in the RVS
(pp. 2-3)
- **Network:** three convolutional layers, one fully connected hidden layer, sigmoid output; dropout of one fifth of the neurons. Trained on observed RVS spectra: 564 emission-line stars and 18 359 without emission, standardised (subtract mean, divide by standard deviation).
- **Per CCD (Sect. 2.1):** applied to valid CCD strip spectra of stars with `external_apparent_grvs` ≤ 13 (about 1.532 billion strips); the limit avoids spurious faint detections. Stored as a 3-element float `els_probability` in `rvs_epoch_parameters_single`. The distribution is bimodal at 0 and 1; threshold 0.5. 753 665 strips are at ≥ 0.5 (Fig. 1).
- **Per transit:** the three CCDs are taken within about 13 s, so they see the same phase. `emission_lines` = true only if at least two of three valid CCDs exceed 0.5; then `rv_validity_flag` is set false. A transit with only one valid CCD gets no probability.
- **Per source (Sect. 2.2):** `fraction_emission_lines` in `all_source_rvs`. If > 0.4, all epoch RVs and the source RV are nulled (including transits without emission), and the mean spectrum is published in the solar barycentric frame instead of the stellar rest frame.
- **Precision against SIMBAD:** true positives are Em*, Er*, Y*O, Be*, Ae*, TT*, PN, WR*, plus spectral types containing "e", "WC", "WN"; any other source with SIMBAD bibliography counts as a false positive. Precision = TP/(TP+FP), better than 85% above 0.4.

> [!math]- Derivation: why the two-of-three rule kills random artefacts (my step)
> Let a cosmic or artefact push a single CCD above 0.5 with probability $p$ per CCD, independently. A transit is falsely flagged if at least two of three fire:
> $$P_\text{false} = 3p^2(1-p) + p^3 \approx 3p^2\quad (p\ll 1)$$
> With $p = 10^{-3}$ the rate drops from $10^{-3}$ (single CCD) to about $3\times10^{-6}$. Real emission is persistent over 13 s, so all three CCDs fire together and the rule costs little completeness. The value of $p$ is my illustration, not from the paper.

![gdr4 p239 precision fraction](../../../assets/images/gdr4_p239_precision_fraction.png)
*Fig. 2 of DPACP-239, p. 4. Precision against SIMBAD as a function of `fraction_emission_lines`, for sources with at least 10 or 20 references, with and without ≥ 40 transits. Precision rises from about 0.6 at low fractions to above 0.85 at 0.4; the grey band is the region where RVs are invalidated.*

## 3. Emission in BP/RP from Apsis (ESP-ELS)
(pp. 3-5) Only on epoch-averaged spectra. Steps: pEW(Hα), two RFCs for spectral-type tagging, RFC3 for P(Hα), RFC4 for WR (WC, WN) and PN, RFC5 for `beStar`, `HerbigStar`, `TTauri`, `RedDwarfEmStar`.

### 3.1 Hα pseudo-equivalent width
On the internally calibrated RP spectrum (not corrected for instrument response), linear pseudo-continuum between bins $i$ and $j$ spanning 647.0 to 669.4 nm:
$$p\text{EW}(\text{H}\alpha) = \sum_{k=i+1}^{j-1}\left(1 - \frac{F_k}{F^c_k}\right)\Delta\lambda_k$$
Variance (Eq. 2), keeping the covariance term:
$$\sigma^2_\text{pEW} = \sum_{l}\frac{\Delta\lambda_l}{F^c_l}\sum_k\frac{\Delta\lambda_k}{F^c_k}\sigma_{kl} + \sum_k\left(\frac{\Delta\lambda_k F_k}{(F^c_k)^2}\sigma_{F^c_k}\right)^2$$
In practice inter-bin correlations are neglected, and the continuum variance is (Eq. 3)
$$\sigma^2_{F^c_k} = \Delta\lambda_k^2\lambda_k^2\sigma_m^2 + \Delta\lambda_k^2\sigma_p^2,\quad \sigma_m^2 = \frac{1}{(\lambda_j-\lambda_i)^2}\left(\frac{\sigma_i^2}{\Delta\lambda_i^2}+\frac{\sigma_j^2}{\Delta\lambda_j^2}\right),\quad \sigma_p^2 = \sigma_i^2 + \lambda_i^2\sigma_m^2$$

> [!math]- Derivation: where Eq. 2 comes from (my step)
> Write $W = \sum_k (1 - F_k/F^c_k)\Delta\lambda_k$. First-order error propagation in $F_k$ and $F^c_k$:
> $$\frac{\partial W}{\partial F_k} = -\frac{\Delta\lambda_k}{F^c_k},\qquad \frac{\partial W}{\partial F^c_k} = \frac{\Delta\lambda_k F_k}{(F^c_k)^2}$$
> The flux term with covariance $\sigma_{kl}$ gives $\sum_{k,l}\frac{\Delta\lambda_k}{F^c_k}\frac{\Delta\lambda_l}{F^c_l}\sigma_{kl}$; the continuum term, treated as independent per bin, gives the second sum. The continuum is a line $F^c = m\lambda + p$ through bins $i$ and $j$; the slope error $\sigma_m$ follows from the two end fluxes divided by the lever arm $\lambda_j - \lambda_i$, and Eq. 3 adds slope and intercept errors. The paper ignores the slope-intercept covariance, which is why $\sigma_\text{pEW}$ can come out too small (see the Z-score of 1.29 in Sect. 5.1).

- Same window for all stars: the RP resolution and TiO bands make a Teff-dependent window pointless.
- `ew_espels_halpha_model`: the same measurement on the GSP-Phot synthetic spectrum closest to the GSP-Phot APs (before post-processing). Residual
$$R_\alpha = p\text{EW}(\text{H}\alpha) - p\text{EW}(\text{H}\alpha)_\text{model}$$
Negative pEW or $R_\alpha$ means emission.
- DR3 published $R_\alpha$ instead of pEW for cool stars, with a flag; DR4 keeps raw values, so `ew_espels_halpha_flag` is always '0'.

### 3.2 Hα emission probability (RFC3)
Trained on simulated RP spectra (630 to 750 nm) with an added Gaussian emission of random equivalent width from 0 to 100 nm and fixed FWHM (mode of measured ELS widths). Applied to 30 noise realisations, results averaged. 100 trees (plateau above 60) so probabilities are quantised at 0.01.

### 3.3 ELS labelling (RFC4, RFC5)
Trained on observed BP/RP spectra normalised by a linear pseudo-continuum. About half of each reference sample used for training. RFC5 adds GSP-Phot APs. Training sets (Table 2, p. 6):

| `classlabel_espels` | Short | Size | Origin |
|---|---|---|---|
| RedDwarfEmStar | dMe | 285 | Newton et al. (2017) |
| TTauri | TT | 2564 | SIMBAD TT*, G < 18.3 |
| HerbigStar | HAe | 104 | Guzmán-Díaz et al. (2021) |
| beStar | Be | 1079 | BESS, Neiner et al. (2011) |
| wC | WC | 95 | Galactic WR catalogue, Crowther (2015) |
| wN | WN | 113 | GWRC |
| PlanetaryNebula | PN | 23 | SIMBAD PN, G < 18.3 |

**Threshold for RFC5:** precision measured on 7 641 278 random O to G stars (`flags_espels_spectraltype` ≤ 4) with reference samples built from $z_\alpha = R_\alpha/\sigma_\text{pEW}$: emitters if $z_\alpha < \tilde z_\alpha - 3$, non-emitters if $z_\alpha > \tilde z_\alpha$, the rest excluded. Threshold P(Hα) = 0.90 gives about 99% internal precision.

![gdr4 p239 precision phalpha](../../../assets/images/gdr4_p239_precision_phalpha.png)
*Fig. 3 of DPACP-239, p. 5. Internal precision against the P(Hα) threshold. Precision climbs steeply between 0.6 and 0.85; the shaded region above 0.9 is where RFC5 labels are assigned.*

## 4. Overview and coverage
(pp. 5-7)
- **Known issue:** a DSC-based preselection was too strict. A post-operation run produced data for 77 437 objects, 3035 of them flagged by ESP-ELS, published separately (DR4 known issues, "APMissingESPELS"). About 23% are non-stellar in SIMBAD, but 113 Wolf-Rayet stars were among the dropped. The paper analyses the full set.
- **RVS (4.1):** at $G_\text{RVS}^\text{ext}$ ≤ 13, 18 026 288 sources have no emission transit; 12 164 have at least one; 2607 have `fraction_emission_lines` > 0.4. About 94% of the secondary peak at 12 < $G_\text{RVS}^\text{ext}$ < 13 have only 1 or 2 emission transits (spurious). Discreteness at 0.5 in Fig. 5 comes from small numbers of transits. One star slightly fainter than the limit (13.09) appears because, without external magnitudes, the on-board estimate varies between transits.
- **Apsis (4.2):** pEW for 343 809 416 objects with G < 18.3; P(Hα) for 343 965 514 (difference from missing model values or uncertainty problems). pEW peaks at 8000 to 9000 K and falls to zero at both ends; below 5000 K molecular bands push it away from zero; $R_\alpha$ removes most of the trend but scatter stays larger below 5000 K. The P(Hα) distribution depends on Teff and magnitude (template mismatch, correlated noise wiggles at low flux).

Archive fields (Table 1, p. 3):

| Table | Field | Entries |
|---|---|---|
| `ap_emission` | `classlabel_espels`, `flags_espels_classlabel`, `classlabel_espels_mode`, `classprob_espels_wcstar`, `_wnstar`, `_pne` | 33 646 |
| `ap_emission` | `classprob_espels_bestar`, `_ttauristar`, `_herbigstar`, `_dmestar` | 33 213 |
| `ap_xp` | `ew_espels_halpha`, `_uncertainty`, `_flag` (always '0'), `_model` (nm) | 343 809 416 |
| `ap_xp` | `ew_espels_halpha_probability` | 343 965 514 |
| `all_source_rvs` | `fraction_emission_lines` (non-zero) | 12 765 |
| `rvs_epoch_parameters_single` | `emission_lines` = true | 95 167 |
| `rvs_epoch_parameters_single` | `els_probability` (transits with a finite value) | 546 491 424 |

Labels by quality flag (Table 3, p. 7):

| Label | flag 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| RedDwarfEmStar | 0 | 74 | 579 | 668 | 729 |
| TTauri | 1706 | 2316 | 2452 | 2480 | 2258 |
| HerbigStar | 20 | 74 | 241 | 841 | 1632 |
| beStar | 6822 | 6025 | 2954 | 2307 | 1925 |
| wC | 104 | 22 | 14 | 6 | 8 |
| wN | 113 | 54 | 20 | 37 | 155 |
| PlanetaryNebula | 3 | 11 | 21 | 4 | 6 |

Note the shape: beStar is concentrated in the best flags, HerbigStar and RedDwarfEmStar in the worst.

![gdr4 p239 rvs fraction](../../../assets/images/gdr4_p239_rvs_fraction.png)
*Fig. 5 of DPACP-239, p. 6. Distribution of `fraction_emission_lines` for sources with at least one emission transit. The shaded region above 0.4 is where RVs are invalidated; the spike at 0.5 is from sources with two transits.*

## 5. Discussion
### 5.1 Hα pseudo-equivalent width
(pp. 7-8) Against LAMOST DR11 A-star `halpha70` (70 Å window):
$$\texttt{halpha70} = (3.16696\pm0.00130)\times p\text{EW}(\text{H}\alpha) + (0.05374\pm0.00041),\qquad R^2 = 0.67361$$
pEW is underestimated by about a factor of 3 because of the steep RP efficiency drop in the blue wing, the RP resolution, and the narrow window. For stars without emission in both surveys, the half 15 to 85% interquantile range of $R_\alpha/\sigma_\text{pEW}$ (the "Z-score") has median 1.29 in the A-star regime: uncertainties are slightly underestimated. In the CMD (Fig. 8), median $R_\alpha$ changes sign near $(G_\text{BP}-G_\text{RP})_0 \sim 2.5$ (M and ultracool stars) and deviates at the edges of populated regions (pre-main-sequence stars, white dwarfs).

![gdr4 p239 lamost pew](../../../assets/images/gdr4_p239_lamost_pew.png)
*Fig. 7 of DPACP-239, p. 8. (a) Gaia pEW(Hα) against LAMOST `halpha70`: the fit (magenta) is far flatter than the identity (brown). (b) $R_\alpha$ for non-emitters, centred at zero with IQR lines. (c) Z-score around 1.29, rising near `halpha70` ≈ 1 nm where template mismatch is largest.*

![gdr4 p239 ralpha cmd](../../../assets/images/gdr4_p239_ralpha_cmd.png)
*Fig. 8 of DPACP-239, p. 8. Median $R_\alpha$ in the dereddened CMD (ϖ/σ > 3), with 95% contours of each RFC5 class (solid) and of the reference samples (dashed). Purple means apparent emission, gold means template mismatch; the gold patch at the red end of the main sequence is the M-dwarf problem. HerbigStar contours reach up to the giant branch: misclassified red giants.*

### 5.2 Probability of Hα emission
(pp. 8-9) The single threshold 0.9 flags 1% of the dMe, 9% of the TT, 28% of the HAe and 32% of the Be reference stars. Implied detection limit: pEW(Hα) ≲ −0.5 nm for O, B, A stars and ≲ −1 nm for cooler ones.

### 5.3 RVS versus BP/RP samples
(pp. 9-11) An ELS here is any source with one emission transit or a non-null label.

| Sample | N | Character |
|---|---|---|
| Both | 2132 | G < 13, less reddened, $R_\alpha$ < 0, P(Hα) > 0.5; mostly Be stars with > 40% emission transits |
| RVS only | 10 033 | $R_\alpha$ centred at zero; more variable, < 40% of transits; many carbon stars and Miras |
| Apsis only | 34 549 | about three quarters fainter than G = 13; brighter ones have weaker Hα; dominated by beStar |

- **Carbon stars:** 1419 good carbon-star candidates (Apsis `AGBC`) in the RVS sample, 126 with fraction > 0.4. Stacked epoch spectra show the scatter above the median is the same flagged or not for SIMBAD C*: most detections there are false positives (molecular bands fool the CNN). For "*" stars the flagged stack shows clear Ca II triplet and Paschen emission; for Miras emission appears at the Ca II lines.
- **Apsis sample:** mostly Em* or YSO types in SIMBAD; more than half of Em* have `teff` > 10 000 K and dwarf log g. beStar and TTauri agree with SIMBAD for `flags_espels_classlabel` ≤ 2. HerbigStar becomes unreliable at flags ≥ 2 where long-period variables enter (red giants in the Kiel diagram, absent from the reference sample). Only four reference dMe stars received a label; a lower threshold (e.g. 0.8) may suit M dwarfs.
- **TTauri gap** at $1 < (G_\text{BP}-G_\text{RP})_0 < 2$ (Teff about 4000 to 5000 K), also seen by Lanzafame et al. (2026): circumstellar material amplifies the Teff-extinction degeneracy, and GSP-Phot has no pre-main-sequence tracks.
- **Wolf-Rayet:** RFC4 finds 533 candidates, 7 WC and 48 WN towards the LMC. Reference: 1560 known WR in SIMBAD/GWRC matched within 1″, more than half fainter than 18.3. 326 in common (124 WC, 202 WN); 30 WC and 177 WN only in ESP-ELS, mostly red. Seven candidates brighter than G = 12 include a [WC] PN central star and cataclysmic variables or HMXBs. 408 known WR with G < 18.3 are missed (weak features, correlated noise, hot-star SEDs).
- **PN:** 45 flagged, 21 in training; of the rest 15 in SIMBAD (8 PN or PN?, 6 WR*, 1 HS?); at least half of the unknown ones look like [WC] PNe with C IV emission.
- **Variability crossmatch:** 24% of beStar are BE|GCAS variables, 42% of TTauri are YSO, 64% of wC and 44% of wN are WR variables; 31% of HerbigStar are LPVs.

![gdr4 p239 wr spectra](../../../assets/images/gdr4_p239_wr_spectra.png)
*Fig. 13 of DPACP-239, p. 12. Mean BP/RP spectra of new WC (top) and WN (bottom) candidates by `flags_espels_classlabel` (q, with counts). WC features (C III, C IV) are clear for q = 0 to 3; for WN, q = 4 (142 stars) is almost featureless, so most new WN candidates sit in the lowest-quality flag.*

### 5.4 Sky distribution
(p. 11) Stars with some but < 40% emission transits are more spread around the plane than those above 0.4: older AGB stars (carbon stars as false positives, Miras with genuine Ca II emission). Visual inspection splits RVS emitters into Ca II triplet dominated and Paschen dominated; the Paschen group follows the beStar sky distribution.

### 5.5 RVS invalidation
(p. 11) The 0.4 threshold marks the start of a plateau in Fig. 5. Bit 3 of `rv_invalid_reason` was set for 2607 sources in processing, extended to 9561 in post-processing (relaxed criteria plus visual inspection of outliers). All RVS measurements of these were removed at epoch and source level.

## 6. Conclusions
(pp. 11-12) Each pipeline finds its own sample. ESP-ELS knows only seven classes, so unknown types contaminate (LPVs in HerbigStar), and overlapping classes are confused (Herbig Be with classical Be; T Tauri with Herbig and dMe). $R_\alpha$ probes Hα emission for Teff > 5000 K; cooler stars need AP-dependent empirical corrections. RVS epoch spectra add emission variability for bright stars.

## Comparison with DR3
| Item | DR3 | DR4 |
|---|---|---|
| Cool-star Hα value | $R_\alpha$ published, flag 0/1 | raw pEW plus model pEW; flag always '0' |
| RVS emission detection | not described here (check DR3 docs) | CNN per CCD, `els_probability`, `emission_lines`, `fraction_emission_lines` |
| RV invalidation for emission | not described here | bit 3 of `rv_invalid_reason`, 9561 sources |
| ELS labels | ESP-ELS classes | same seven ELS classes plus RFC5 using GSP-Phot APs (check DR3 for which were already there) |

## Caveats and known limitations
- 77 437 objects (3035 ELS, 113 WR) only in a separate known-issues table (p. 5).
- $R_\alpha$ unreliable below 5000 K; sign flips near BP−RP ≈ 2.5 (p. 8).
- pEW underestimates true EW by about ×3 (LAMOST slope 3.17) (p. 7).
- σ_pEW slightly underestimated (Z-score 1.29) (p. 8).
- Seven classes only: HerbigStar contaminated (31% LPVs), TTauri gap at 4000 to 5000 K (p. 10).
- RVS false positives from carbon stars; faint-end spurious detections (p. 5, p. 9).
- P(Hα) > 0.9 recovers only 1% of known dMe (p. 8).
- Barycentric-frame mean spectra for invalidated sources (p. 2).

## Using it
Untested. Column and table names as printed (Appendix C uses the `dr4.` schema prefix).

Carbon-star candidates with an RVS emission flag (Listing 1, p. 23, as printed):
```sql
-- untested
SELECT COUNT(*) FROM dr4.all_source_rvs AS rvs
INNER JOIN dr4.ap_xp AS xp ON xp.source_id = rvs.source_id
LEFT JOIN dr4.ap_emission AS em ON em.source_id = rvs.source_id
WHERE rvs.fraction_emission_lines > 0
  AND xp.spectraltype_espels = 'AGBC'
  AND xp.flags_espels_spectraltype = '0'
  AND em.classlabel_espels IS NULL
```

Hα residual and emission probability for a target list:
```sql
-- untested
SELECT xp.source_id, xp.ew_espels_halpha, xp.ew_espels_halpha_uncertainty,
       xp.ew_espels_halpha_model,
       xp.ew_espels_halpha - xp.ew_espels_halpha_model AS r_alpha,
       xp.ew_espels_halpha_probability, xp.teff_gspphot,
       em.classlabel_espels, em.flags_espels_classlabel,
       rvs.fraction_emission_lines
FROM dr4.ap_xp AS xp
LEFT JOIN dr4.ap_emission AS em ON em.source_id = xp.source_id
LEFT JOIN dr4.all_source_rvs AS rvs ON rvs.source_id = xp.source_id
WHERE xp.source_id IN (...)
```

Python, flag from the returned table:
```python
# untested
import numpy as np
def els_flags(t):
    z = (t["ew_espels_halpha"] - t["ew_espels_halpha_model"]) / t["ew_espels_halpha_uncertainty"]
    hot = t["teff_gspphot"] > 5000            # R_alpha only meaningful above 5000 K (p. 12)
    emit = (t["ew_espels_halpha_probability"] > 0.9) | (hot & (z < -3))
    rv_nulled = np.nan_to_num(t["fraction_emission_lines"]) > 0.4
    return emit, rv_nulled
```
The $z < -3$ cut is a simplification of the paper's $z_\alpha < \tilde z_\alpha - 3$ (relative to the sample median); compute the median for your own sample.

## Thesis angle
- **Host vetting.** Young or very active hosts (T Tauri, Herbig, dMe) have biased GSP-Phot parameters and possibly nulled RVS radial velocities. Check `ap_emission`, $R_\alpha$, P(Hα) and `fraction_emission_lines`; combine with the Ca II IRT index from [[DPACP-305_Magnetic_Activity]] and the CTTS probability in [[ESP-CS accretion rates in Gaia DR4 need the CTTS probability from two temperature scales before they mean accretion]].
- **M-dwarf hosts.** The P(Hα) > 0.9 threshold is nearly blind to dMe stars (1% of the reference set). For activity on M-dwarf hosts use $R_\alpha$ with caution or the RVS activity index instead. Absence of a label means little.
- **Missing RVs.** A host with `fraction_emission_lines` > 0.4 has no Gaia RV and a barycentric-frame mean spectrum; do not mistake the missing RV for a pipeline failure.
- **Open.** The RVS epoch `els_probability` time series could mark activity cycles or accretion bursts for bright young hosts; nobody in this paper tested that on planet hosts.

## Points to remember
- Two independent detectors: RVS CNN per CCD (G_RVS ≤ 13) and ESP-ELS on mean RP (G < 18.3).
- Transit flagged if 2 of 3 CCDs have `els_probability` ≥ 0.5.
- `fraction_emission_lines` > 0.4: RVs nulled, precision > 85%, 9561 sources with bit 3.
- pEW window 647.0 to 669.4 nm; $R_\alpha$ = pEW − model; negative means emission.
- `ew_espels_halpha_flag` is always '0' in DR4.
- RFC5 runs at P(Hα) > 0.90 (99% internal precision).
- Detection limit about −0.5 nm (OBA) and −1 nm (cooler).
- Overlap: 2132 both, 10 033 RVS only, 34 549 Apsis only.
- Gaia pEW ≈ LAMOST halpha70 / 3.17.
- HerbigStar is 31% LPVs; TTauri gap at 4000 to 5000 K.
- 533 WR candidates, 45 PN candidates; 408 known WR missed.
- 77 437 objects (3035 ELS) in a separate known-issues table.

## Questions to check yourself
1. Why do the RVS CNN and ESP-ELS find largely different emission-line stars?
2. What conditions flag a transit, and what happens above `fraction_emission_lines` = 0.4?
3. How is $R_\alpha$ defined and why does it fail below 5000 K?
4. Why is HerbigStar contaminated, and how does the variability catalogue show it?
5. Why is `ew_espels_halpha_flag` always '0' in DR4?
6. How was the P(Hα) threshold of 0.9 chosen, and what does it cost for M dwarfs?
7. Why is the Gaia pEW about three times smaller than LAMOST `halpha70`?
8. What does a Z-score of 1.29 tell you about `ew_espels_halpha_uncertainty`?
9. Why are carbon stars common in the RVS-only sample?
10. Where are the ESP-ELS results for sources removed by the DSC preselection?

> [!example]- Answers
> 1. Different spectral ranges and limits: the CNN sees the Ca II triplet and Paschen lines at G_RVS ≤ 13, ESP-ELS sees Hα to G < 18.3; carbon stars and Miras trigger RVS, faint Be stars trigger Apsis (p. 9).
> 2. At least two of three CCDs with `els_probability` ≥ 0.5; above 0.4 all RVs are nulled and the mean spectrum is barycentric (p. 2).
> 3. pEW minus the model pEW from the closest GSP-Phot synthetic spectrum; TiO bands and template mismatch below 5000 K (p. 4, p. 12).
> 4. Only seven classes exist, so Hα-emitting red giants (LPVs) land there; 31% of HerbigStar are LPVs in the variability catalogue (p. 11).
> 5. DR4 keeps raw pEW and the model value instead of replacing pEW by $R_\alpha$ for cool stars (p. 4).
> 6. From internal precision on $z_\alpha$-defined reference samples, 99% at 0.9; it flags only 1% of known dMe, and 0.8 may be better for M dwarfs (p. 5, p. 10).
> 7. Steep RP efficiency drop in the blue wing, low resolution, narrow window (p. 7).
> 8. The spread of $R_\alpha/\sigma$ is wider than 1, so uncertainties are slightly underestimated (p. 8).
> 9. Molecular band blends fool the CNN; stacked spectra show no real excess (p. 9).
> 10. In a separate table listed on the DR4 known-issues page (APMissingESPELS) (p. 5).

## Linked References
- [[05_Spectroscopic_Processing_RVS]]
- [[11_Astrophysical_Parameters_Apsis]]
- [[Gaia DR4 magnetic activity indicators from RVS, the Ca II IRT index and the H alpha index]]
- [[ESP-CS accretion rates in Gaia DR4 need the CTTS probability from two temperature scales before they mean accretion]]
- [[DPACP-305_Magnetic_Activity]], [[DPACP-241_RVS_Products]], [[DPACP-237_Astrophysical_Parameters]], [[DPACP-245_Astrophysical_Parameters_Validation]]
- [[Gaia_DR4_MOC]]
