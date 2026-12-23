---
layout: "default"
title: "DPACP-291 Symbiotic Star Candidates"
---
# DPACP-291 Symbiotic Star Candidates

## Metadata
- **Authors:** Jaroslav Merc, Lorenzo Rimoldini, Nicholas Chornay, Panagiotis Gavras, Krzysztof Nienartowicz, Grégory Jevardat de Fombelle, Berry Holl, Marc Audard, Claude Chaudet, Nami Mowlawi, Pedro García-Lario, Dafydd Wyn Evans, Marco Riello, and Laurent Eyer
- **Title:** Gaia Data Release 4: Processing and validation of symbiotic star candidates
- **Journal:** A&A, Gaia DR4 special issue (manuscript no. output, dated November 20, 2026)
- **Status:** Received November 20, 2026 (acceptance date not printed)
- **PDF:** DR4-DPACP-291-Symbiotic_star_candidates.pdf

> **Source check (2026-12-02, pass 2).** Read the entire paper: Sect. 1 introduction (pp. 1-2), Sect. 2 training-set curation (pp. 2-3), Sect. 3 supervised classification, IR/manual vetting, and Ovr vs OvrCv probabilities (pp. 3-6), Sect. 4 NODSV cross-match and new candidates (pp. 6-8), Sect. 5 completeness and contamination (p. 8), Sect. 6 Gaia DR4 light curves (pp. 8-10), Sect. 7 conclusions (pp. 10-11), and Appendix A Table A.1 (p. 12). All numbers, ADQL queries, and column names come from the PDF.

## Executive Summary
Symbiotic stars (`SYST`) are rare long-period interacting binaries made of an evolved cool red giant transferring mass to a hot compact companion, usually a white dwarf (see [[Symbiotic star spectroscopy]]). Gaia DR4 overhauls the `SYST` variability class by manually curating a training set of 336 spectroscopically confirmed systems (eliminating ~9% cross-match errors and unconfirmed candidates present in DR3) and adding XP synthetic photometry, notably IPHAS H$\alpha$, to the CU7 supervised XGBoost classifier across ~2.8 $\times 10^8$ variable sources (pp. 2-3, p. 8). Infrared colour cuts and manual vetting trim 595 initial candidates (`prob_syst > 0.5`) to **468 published `best_class = 'SYST'` sources**, including **75 brand-new candidates** not previously listed in the literature (p. 4, p. 7). Synthetic H$\alpha$ photometry eliminates the pulsating red giants that dominated DR3 contamination, shifting the remaining failure mode to heavily reddened hot emission-line objects (Be stars, planetary nebulae, post-AGB stars). The small all-sky yield of 75 new candidates disfavours the highest binary population synthesis predictions of hundreds of thousands of Galactic symbiotics (p. 8, p. 11).

| Stage / Subset | Count | Notes | Source Page |
|---|---|---|---|
| Initial confirmed symbiotic catalogue | 400 | Mostly from NODSV + ongoing follow-up | p. 2 |
| After Gaia epoch cuts ($\ge 5$ $G$, $\ge 1$ BP/RP) | 360 | Drops faint Galactic & extragalactic objects | p. 2 |
| Final curated DR4 training set | 336 | Confirmed S-type and D-type symbiotics | p. 2 |
| Initial `SYST` candidates (`prob_syst > 0.5`) | 595 | 584 Ovr $\ge 0.5$ + 11 OvrCv $> 0.5$ | p. 3 |
| Rejected by 2MASS/WISE IR cuts | 76 | 3 confirmed symbiotics manually rescued | p. 4 |
| Rejected by manual LC/literature vetting | 51 | Known mimics, reddened Be stars, YSOs, PNe | p. 4 |
| Final published `best_class = 'SYST'` | 468 | 340 confirmed + 53 NODSV cand. + 75 new | pp. 4, 6-7 |

## 1. Context and Comparison with DR3
Population synthesis models predict thousands to hundreds of thousands of symbiotic stars in the Milky Way, yet only a few hundred are spectroscopically confirmed (p. 1). Gaia DR3 introduced `SYST` as a variability class for the first time, providing the first all-sky systematic search. However, post-release audits (Akras et al. 2026; Merc et al. 2026c) found heavy contamination by pulsating red giants (LPVs/Miras), driven by three issues (p. 2):
1. Automated literature cross-matching introduced ~9% wrong Gaia source associations and duplicates.
2. The DR3 training set mixed confirmed symbiotics with unconfirmed literature candidates (some later shown to be non-symbiotic).
3. The DR3 feature space lacked H$\alpha$ information, so orbital/pulsational red-giant variability in symbiotics overlapped heavily with ordinary pulsating red giants in colour-magnitude and variability space.

DR4 fixes all three: manual training-set curation, XP synthetic photometry (including IPHAS H$\alpha$), and manual post-classification validation.

## 2. Training Set of Symbiotic Stars for Gaia DR4
Starting from 400 confirmed symbiotic stars compiled mainly from the New Online Database of Symbiotic Variables (NODSV; Merc et al. 2019a,b, 2026a) plus newly confirmed follow-up discoveries (p. 2):
- **Confirmed systems only:** all unconfirmed literature candidates were excluded.
- **Manual counterpart verification:** every Gaia counterpart was verified individually using external IR catalogues, because the red-giant donor dominates IR emission and prevents matching to an unrelated nearby optical star.
- **Photometric sampling cuts:** $\ge 5$ $G$-band epochs (after CU7 operator filtering) and $\ge 1$ BP and RP epoch reduced 400 to 360 objects.
- **Manual quality cuts:** removed faint extragalactic systems (M31, M33, NGC 205, NGC 6822), heavily dust-obscured Galactic systems with weak Gaia signal, short featureless light curves ($\mathrm{Abbe} \sim 1$), and purely monotonic faders, leaving **336 confirmed symbiotic stars** (p. 2).

The training set retains the full physical diversity of symbiotics (pp. 2-3):
- **S-type (stellar):** optical spectrum shows a clear red-giant continuum with TiO molecular bands plus emission lines (e.g. V443 Her).
- **D-type (dusty):** circumstellar dust from a Mira donor obscures the giant; optical XP spectrum is dominated by nebular emission lines and resembles a planetary nebula (e.g. V835 Cen).
- **Shell-burning vs accretion-powered:** includes weak-emission accretion-powered systems (normally recognised by UV excess, rapid flickering, or X-rays, none of which are Gaia classifier features).

![gdr4 p291 xp spectra](../../../assets/images/gdr4_p291_xp_spectra.png)
*Fig. 1 of DPACP-291, p. 3. Gaia DR4 internal XP spectra (pseudo-wavelength scale) of S-type symbiotic V443 Her (strong red-giant RP continuum with TiO absorption) and D-type symbiotic V835 Cen (nebular emission peaks with weak continuum).*

## 3. Supervised Classification and Selection of the `SYST` Best Class
Symbiotic stars are processed within the CU7 supervised XGBoost variability classifier (48 variability classes and subclasses, applied to ~2.8 $\times 10^8$ sources flagged by general variability detection; no dedicated SOS pipeline for `SYST`) (p. 3, p. 8). See [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]] for the full CU7 architecture.

**Key DR4 feature upgrade:** XP synthetic photometry (see [[DPACP-286_Synthetic_Photometry_BP_RP]] and [[04_Photometric_Processing_G_BP_RP]]) in three external systems (p. 3):
- SDSS ($ugriz$, 4 independent colours)
- Johnson-Kron-Cousins ($UBVRI$, 4 colours)
- **IPHAS ($r, \mathrm{H}\alpha, i$, 2 colours):** directly measures strong H$\alpha$ emission, separating symbiotic stars from ordinary pulsating red giants.

A binary one-versus-rest (`Ovr`) classifier scores `SYST` against all other variable classes; `OvrCv` gives out-of-fold cross-validation scores for training-set objects (p. 3).

### 3.1 Selection and Validation of `best_class = 'SYST'`
1. **Probability threshold (`prob_syst > 0.5`):** yields 584 sources from `Ovr`, plus 11 training objects from other classes that scored `OvrCv > 0.5` (total **595** initial candidates). Lowering the threshold to 0.1 would only grow the sample to ~1 300 while sharply increasing contamination (p. 3).
2. **2MASS/WISE infrared colour filters (removes 76 sources):** exploit the red-giant donor's IR emission, using permissive rules that protect high-confidence (`Ovr >= 0.8`) borderline sources (Fig. 2, p. 4):
   - Reject if no 2MASS counterpart **and** `Ovr < 0.8`
   - Reject if $J - H < 0.60$ mag
   - Reject if $J - H < 0.78$ mag **and** `Ovr < 0.8`
   - Reject if $W1 - W4 > 7$ mag
   - Three previously confirmed symbiotics failed these cuts formally but were retained after manual inspection.
3. **Manual inspection (removes 51 sources):** inspecting Gaia DR4 light curves and literature removes known mimics, reddened Be stars, YSOs, planetary nebulae, and post-AGB stars.

![gdr4 p291 ir colours](../../../assets/images/gdr4_p291_ir_colours.png)
*Fig. 2 of DPACP-291, p. 4. $J-H$ vs $W1-W4$ colour diagram of the 595 initial `SYST` candidates over known Galactic S-type (blue) and D-type (orange) contours; grey-circled points were rejected during validation.*

Comparing the observed and extinction-corrected (`mwdust` 3D dust maps + $1/\varpi$ distances for $\varpi/\sigma_\varpi \ge 3$) Gaia colour-absolute-magnitude diagrams (Fig. 3, pp. 4-5) shows why these contaminants fooled the classifier: they are **intrinsically blue hot emission-line stars** shifted into the red-giant symbiotic locus by heavy interstellar reddening (extinction is not an explicit classifier feature). After dereddening, they move off the symbiotic locus. Observed-only magnitude diagrams ($G$ vs $G_\mathrm{BP}-G_\mathrm{RP}$, $G$ vs $G_\mathrm{BP}$, $G$ vs $J$; Fig. 4, p. 6) independently confirm that rejected sources occupy a separate parameter-space region. On the sky (Fig. 5, p. 7), candidates cluster along the Galactic plane and toward the LMC/SMC (where fainter magnitudes lead to higher rejection fractions).

![gdr4 p291 camd dered](../../../assets/images/gdr4_p291_camd_dered.png)
*Fig. 3 of DPACP-291, p. 5. Observed (left) and `mwdust` extinction-corrected (right) Gaia CAMD for the 595 initial candidates ($\varpi/\sigma_\varpi \ge 3$). Many rejected contaminants (grey circles) are intrinsically hot emission-line stars reddened into the symbiotic region that shift blueward upon dereddening.*

Total removed: $76 + 51 = 127$ objects, leaving **468 unique published `SYST` sources** (note: known symbiotic WRAY 15-1180, Gaia DR4 `5852529218799852288`, is inadvertently missing from the published `SYST` list, footnote 3, p. 4).

### 3.2 Classifier Probabilities (`Ovr` vs `OvrCv`)
For the 336 training symbiotics, ~1/3 receive out-of-fold cross-validation probabilities `OvrCv < 0.5` (Fig. 6, pp. 5, 7). They are retained in the published `SYST` sample because they are confirmed symbiotics. Shifting the threshold to 0.1 would raise completeness by only ~8% while doubling contamination (p. 5).

The confirmed symbiotics with `OvrCv < 0.5` are mostly accretion-powered systems with weak emission lines or D-type systems dominated by large-amplitude Mira pulsations. Their alternative predicted classes are: **70% LPV**, **16% Mira**, **4% L** (slow/irregular), plus 3 AGN, 2 ellipsoidal variables, 2 YSOs, and 1 LMC Cepheid (p. 5). This implies additional hidden symbiotics likely sit inside the Gaia DR4 LPV, Mira, and L classes.

![gdr4 p291 ovr ovrcv](../../../assets/images/gdr4_p291_ovr_ovrcv.png)
*Fig. 6 of DPACP-291, p. 7. Top: cumulative distribution of $P_\mathrm{Ovr} - P_\mathrm{OvrCv}$ for confirmed training symbiotics. Bottom: completeness versus probability threshold for `Ovr` (solid) and `OvrCv` (dashed), with the adopted $P = 0.5$ cut marked.*

## 4. Cross-Match with NODSV and New Candidates
Cross-matching the 595 initial candidates with NODSV accounts for 437 objects, leaving 158 previously unlisted sources (pp. 6-7):

| NODSV Status | Initial (595) | Rejected (127) | Published `SYST` (468) | Notes |
|---|---|---|---|---|
| Confirmed symbiotics | 340 | 0 | 340 | 336 training + 4 non-training confirmed |
| NODSV candidates | 87 | 34 | 53 | Not in training set; still need spectroscopy |
| NODSV misclassified | 10 | 10 | 0 | Previously refuted symbiotics; all excluded |
| Not in NODSV | 158 | 83 | **75** | Rejected: reddened Be, PNe, post-AGB; kept: Table A.1 |

### 4.1 Previously Unlisted Contaminants (83 rejected)
Unlike DR3 (dominated by pulsating red giants), the 83 rejected unlisted sources are almost all **reddened emission-line objects**: primarily reddened Be stars, plus spectroscopically confirmed planetary nebulae and post-AGB stars (p. 6). The authors note that some rejected PNe may still host binary central stars whose variability mimics symbiotics.

### 4.2 New Symbiotic Candidates (75 sources, Table A.1)
Cross-matching the 75 new candidates (listed in Table A.1, p. 12) with SIMBAD finds 61 already in the literature (14 are completely new): 52 are listed as evolved/pulsating stars (LPVs, Miras, AGB stars, including 3 carbon stars/candidates) and 5 as emission-line sources (p. 7).

As an independent check (not used as a classifier feature, which used synthetic IPHAS H$\alpha$ colour instead), the ESP-ELS H$\alpha$ pseudo-equivalent widths (`pEW(Halpha)`, see [[DPACP-239_Emission-Line_Stars]]) show that virtually all 75 new candidates exhibit strong negative `pEW(Halpha)` matching confirmed symbiotics (Fig. 7, pp. 7-8).

![gdr4 p291 halpha pew](../../../assets/images/gdr4_p291_halpha_pew.png)
*Fig. 7 of DPACP-291, p. 8. Distribution of ESP-ELS H$\alpha$ pseudo-equivalent width for confirmed NODSV symbiotics, NODSV candidates, and the 75 new DR4 candidates. Nearly all new candidates show strong H$\alpha$ emission.*

## 5. Completeness, Contamination, and Galactic Population Implications
- **Initial contamination (lower limit):** $127 / 595 = \mathbf{21.3\%}$ rejected during validation. Because the 75 new and 53 NODSV candidates lack spectroscopic confirmation, true initial contamination is $\ge 21.3\%$ (p. 8).
- **Reference-sample recovery (completeness):** $238 / 340 = \mathbf{70.0\%}$ of confirmed NODSV symbiotics are recovered by the unbiased cross-validated `OvrCv` classifier at $P > 0.5$ (p. 8).
- **Galactic population constraint:** because symbiotic donors are luminous red giants, Gaia detects them across a large fraction of the Milky Way (limited mainly by extinction and crowding in the plane/bulge). Finding only 75 new candidates out of ~2.8 $\times 10^8$ all-sky variables matches recent LAMOST spectroscopic yields (Chen et al. 2025: 2 new candidates from ~12M spectra; Zhao et al. 2025: <30 from 13.3M spectra). Together, these independent searches disfavour the highest binary population synthesis estimates of hundreds of thousands of Galactic symbiotic stars and suggest those models need revision (p. 8, p. 11).

## 6. Gaia DR4 Light Curves of Symbiotic Stars
Gaia DR4 epoch photometry combines wide dynamic range with simultaneous $G_\mathrm{BP}-G_\mathrm{RP}$ colour evolution (Figs. 8-9, pp. 8-10):

| Object / Gaia DR4 ID | Category | Phenomenon Revealed in DR4 Epoch Photometry |
|---|---|---|
| StHA 169, V840 Cen | Known symbiotic | 2016 outburst (StHA 169) and recent outburst activity (V840 Cen) |
| KM Vel, IPHAS J205836.43+503307.2 | Known symbiotic | Confirmed Mira pulsations (IPHAS source is a rare carbon Mira symbiotic) |
| V3811 Sgr, BX Mon | Known symbiotic | Confirmed eclipses (V3811 Sgr) and complex eclipse evolution (BX Mon) |
| IGR J17329-2731, SRGA J181414.6-225604 | Symbiotic X-ray binary (NS) | Deep optical fading episodes from circumstellar Mira/M6 dust obscuration |
| Gaia DR4 `2055711024522912000` | New candidate | Gradual early decline (possible outburst fading) + LPV-like variability |
| Gaia DR4 `6053877594828622976` | New candidate | Slow symbiotic-nova-like decline + 3 eclipse dips, string-length $P \approx 602$ d |
| Gaia DR4 `4668711162507220352` (SMP LMC 104A) | New candidate | Listed as PN (confused in literature with SMP LMC 104), shows Mira-like brightenings suggesting a D-type symbiotic |

![gdr4 p291 new lcs](../../../assets/images/gdr4_p291_new_lcs.png)
*Fig. 9 of DPACP-291, p. 10. Gaia DR4 $G$-band light curves of three newly identified symbiotic candidates, colour-coded by contemporaneous $G_\mathrm{BP}-G_\mathrm{RP}$. Middle panel (`6053877594828622976`) shows a slow decline with three ~602 d eclipse dips; bottom panel (`4668711162507220352`, SMP LMC 104A) shows pulsation brightenings inconsistent with a standard PN.*

The conclusions also point out that Gaia DR4's unsupervised neural-network latent space (`vari_unsupervised`, see [[Unsupervised multimodal embeddings of Gaia DR4 variables, two-stage VaDE and the vari_unsupervised table]]) offers a taxonomy-independent way to hunt for hidden symbiotics (p. 11).

## Using It
The three ADQL queries below are printed verbatim in Sect. 3.1 (pp. 3, 5) (untested):

```sql
-- Untested ADQL (p. 5): retrieve all 468 published SYST best-class sources with probabilities and sky positions
SELECT
    v.source_id,
    v.classifier_best_class_name,
    v.classifier_best_class_prob,
    v.prob_syst,
    g.ra,
    g.dec
FROM gaiadr4.vari_classifier_result AS v
JOIN gaiadr4.gaia_source AS g
    ON v.source_id = g.source_id
WHERE v.classifier_best_class_name = 'SYST'
  AND v.classifier_name = 'Ovr'
```

```sql
-- Untested ADQL (p. 3): retrieve all 595 initial candidates (before IR/manual vetting), or lower prob_syst for higher completeness
SELECT DISTINCT(source_id)
FROM gaiadr4.vari_classifier_result
WHERE prob_syst > 0.5
```
Remember to filter on `classifier_name = 'Ovr'` when joining, because training-set objects have an extra `OvrCv` row in `gaiadr4.vari_classifier_result` (p. 5).

## Caveats and Known Limitations
- **Spectroscopic confirmation required:** the 75 new candidates and 53 NODSV candidates are unconfirmed; 21.3% is a lower limit on initial classifier contamination (p. 8).
- **Missed subtypes:** accretion-powered symbiotics (weak optical emission lines) and D-type systems dominated by Mira pulsations often score `OvrCv < 0.5` and fall into LPV (70%), Mira (16%), or L (4%) classes (p. 5).
- **Reddened hot-star mimics:** because extinction is not a classifier input, heavily reddened Be stars, PNe, and post-AGB stars still mimic symbiotics in optical colours + H$\alpha$ unless vetted with 2MASS/WISE IR colours (p. 4).
- **One known omission:** confirmed symbiotic WRAY 15-1180 (`5852529218799852288`) is inadvertently missing from the published `SYST` best class (p. 4).
- **Extinction and crowding:** Galactic plane and bulge completeness remains limited by dust extinction and crowding (p. 8).

## Thesis Angle
Although symbiotic stars are outside exoplanet science, DPACP-291 is a direct methodological blueprint for rare-class candidate vetting in Gaia DR4: (1) automated cross-match errors (~9% in DR3) corrupt ML training sets unless manually verified, (2) adding a physically targeted XP synthetic-photometry feature (IPHAS H$\alpha$) completely changes the classifier's failure mode, (3) `Ovr` vs `OvrCv` gaps expose overfitting on small classes, and (4) external 2MASS/WISE colours catch reddened mimics that fool optical-only classifiers. The same lessons apply directly when vetting rare astrometric exoplanet or compact-object binaries in DR4.

## Points to Remember
- DR4 `SYST` training set was manually curated to 336 spectroscopically confirmed S-type and D-type symbiotics, fixing ~9% DR3 cross-match errors and removing unconfirmed literature candidates.
- CU7 XGBoost `Ovr` classifier runs across 48 classes on ~2.8 $\times 10^8$ variables; adding XP synthetic IPHAS H$\alpha$ photometry eliminates pulsating red giants as the main DR3 contaminant.
- Initial `prob_syst > 0.5` gives 595 candidates (584 `Ovr` + 11 `OvrCv`); 2MASS/WISE cuts remove 76 and manual vetting removes 51, leaving **468 published `SYST` sources**.
- Published 468 sources break down as: 340 confirmed NODSV symbiotics (336 training + 4 non-training), 53 NODSV candidates, and **75 new DR4 candidates** (Table A.1).
- Remaining contaminants in DR4 are heavily reddened hot emission-line objects (Be stars, PNe, post-AGB stars) shifted into the symbiotic optical locus by interstellar extinction.
- Unbiased `OvrCv` recovery of confirmed symbiotics is 70.0% (238/340); initial contamination is $\ge 21.3\%$ (127/595).
- Confirmed symbiotics missed by `OvrCv` are mostly weak-emission accretion-powered or Mira-dominated D-types, misclassified as LPV (70%), Mira (16%), or L (4%).
- Virtually all 75 new candidates independently show strong negative ESP-ELS `pEW(Halpha)`.
- Finding only 75 new all-sky candidates matches LAMOST yields and disfavours binary population synthesis models predicting hundreds of thousands of Galactic symbiotics.
- DR4 epoch photometry with simultaneous $G_\mathrm{BP}-G_\mathrm{RP}$ reveals outbursts, eclipses (e.g. ~602 d in `6053877594828622976`), carbon-Mira pulsations, and dust-obscuration fadings in symbiotic X-ray binaries.

## Questions to Check Yourself
1. What three problems caused heavy pulsating-red-giant contamination in the Gaia DR3 `SYST` catalogue?
2. What single DR4 feature addition eliminated pulsating red giants, and what replaced them as the dominant contaminants?
3. What exact 2MASS/WISE IR cuts were applied to the 595 initial candidates, and how did they protect high-confidence borderline sources?
4. Why do reddened Be stars and planetary nebulae receive high `prob_syst` scores in DR4?
5. What is the difference between `Ovr` and `OvrCv` rows in `gaiadr4.vari_classifier_result`, and why must you filter `classifier_name = 'Ovr'`?
6. Which physical subtypes of symbiotic stars are most likely to be missed by `OvrCv`, and which classes do they fall into?
7. What are the DR4 `SYST` recovery rate and lower-limit contamination rate, and how is each defined?
8. What does the yield of 75 new candidates among ~2.8 $\times 10^8$ variables imply for Galactic symbiotic population models?

> [!example]- Answers
> 1. (a) ~9% wrong Gaia cross-matches and duplicates, (b) unconfirmed literature candidates mixed into the training set, and (c) no H$\alpha$ feature to distinguish symbiotics from pulsating red giants (p. 2).
> 2. XP synthetic IPHAS H$\alpha$ photometry eliminated pulsating red giants; remaining contaminants are reddened emission-line objects (Be stars, planetary nebulae, post-AGB stars) (p. 3, p. 6).
> 3. Reject if: no 2MASS counterpart and `Ovr < 0.8`; $J-H < 0.60$; $J-H < 0.78$ and `Ovr < 0.8`; or $W1-W4 > 7$. High-confidence (`Ovr >= 0.8`) objects are spared the missing-2MASS and intermediate $J-H$ cuts (p. 4).
> 4. Interstellar extinction is not an explicit classifier feature, so heavy reddening shifts intrinsically blue emission-line stars into the red optical colours of symbiotics while preserving H$\alpha$ emission (pp. 4-5).
> 5. `Ovr` is the full-model one-versus-rest score for every source; `OvrCv` is the out-of-fold cross-validation score added only for training-set sources. Filtering `classifier_name = 'Ovr'` avoids duplicate rows for training objects (pp. 3, 5).
> 6. Accretion-powered symbiotics (weak optical emission lines) and Mira-dominated D-type symbiotics; among missed training objects, 70% were classified as LPV, 16% Mira, and 4% L (p. 5).
> 7. Recovery rate is $238/340 = 70.0\%$ of confirmed NODSV symbiotics via `OvrCv`; contamination is $\ge 127/595 = 21.3\%$ (lower limit because the 75 new + 53 NODSV candidates are not yet spectroscopically confirmed) (p. 8).
> 8. Together with similarly modest LAMOST spectroscopic yields (2 to <30 new candidates from 12-13M spectra), it disfavours the highest binary population synthesis predictions of hundreds of thousands of Galactic symbiotics (p. 8, p. 11).

## Linked References
- [[Symbiotic star spectroscopy]]
- [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]
- [[Unsupervised multimodal embeddings of Gaia DR4 variables, two-stage VaDE and the vari_unsupervised table]]
- [[04_Photometric_Processing_G_BP_RP]]
- [[DPACP-286_Synthetic_Photometry_BP_RP]]
- [[DPACP-239_Emission-Line_Stars]]
- [[Gaia_DR4_MOC]]
