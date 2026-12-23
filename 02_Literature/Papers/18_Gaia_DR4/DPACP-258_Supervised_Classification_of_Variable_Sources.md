---
layout: "default"
title: "DPACP-258 Supervised Classification of Variable Sources"
---
# DPACP-258 Supervised Classification of Variable Sources

## Metadata
- Authors: N. Chornay, B. Holl, L. Rimoldini, P. Gavras, P. Huijse, J. Merc, M. Audard, C. Chaudet, G. Jevardat de Fombelle, N. Mowlavi, K. Nienartowicz, P. García-Lario, D. W. Evans, M. Riello, L. Eyer (15 authors).
- Title as printed: "Gaia Data Release 4. Supervised Classification of Variable Sources".
- Journal: A&A, Gaia DR4 special issue; A&A proofs dated 27 November 2026.
- PDF: DR4-DPACP-258-Supervised-classification-of-variable-sources.pdf
- Documentation chapter: [[10_Variability_Processing]] (section 3.2 there, doc section 15.4).

> **Source check (2026-12-02, pass 2).** Read in full: pp. 1-13 (abstract, Sects. 1-8: data, training sets, features, models, validation, calibration, results, known issues, output, conclusions), plus Appendix D (score normalisation and Platt calibration) and Appendix F (sample ADQL) on pp. 18-20. Not read in detail: Appendix A (full feature list), B (literature references per class), C (SOS inputs), E, G (extra completeness plots). All numbers are from the paper.

## Executive summary
The DR4 supervised classification runs **48 independent one-versus-rest XGBoost models** on **158 features** (28 in DR3) from $G$, $G_\mathrm{BP}$, $G_\mathrm{RP}$ time series, mean XP spectra, synthetic photometry, astrometry and sky environment, for all about **278 million** GVD `VARIABLE` sources (p. 1). Raw scores for every class are published in `vari_classifier_result`, with five-fold cross-validation scores (`OvrCv`) for training sources, and a selection of features in the new `vari_classifier_feature`. A single best class is assigned to **26 million** sources from **36 eligible classes**, more than double DR3. A semi-supervised `OTHER` ("anonymous") class, trained by positive-unlabelled learning, absorbs spurious and unknown variability; cutting on `prob_other` removes scanning-law period spikes at little cost in completeness. Scores are not normalised, are overconfident, and are biased for training sources.

## 1. Data (Sect. 2)
- 66 months, nearly twice DR3; about 2 billion sources with at least 5 $G$ FoV transits, on average about 60 FoV transits (p. 1).
- $G$ FoV magnitudes are recomputed from individual CCDs with modified outlier rejection, which lowers scatter and empirical uncertainties; all transit uncertainties are rescaled by an empirical relation (Evans et al. 2026) (p. 2). See [[10_Variability_Processing]] section 2.3.
- Not used: epoch BP/RP spectra and RVS data. Zero points differed slightly from the final ones (no impact without external comparison).
- Photometric **secondary** sources (crowding, blending) are much more likely to show spurious variability; GVD has a separate classifier for them ([[DPACP-244_General_Variability_Detection]]).
- Models are trained on sources meeting processing criteria but executed only on GVD `VARIABLE` sources.

## 2. Training sets (Sect. 3)

### 2.1 Literature labels and their limits
Labels come from the cross-match of Gavras et al. (2023), updated for DR4 (p. 2). Advantages: longer and deeper data, other modalities, real behaviour without simulating the pipeline. Limits: inherited sky and magnitude selection, misclassification in literature, previous Gaia releases are themselves in the cross-match, not every literature variable is detectable in Gaia, and some class boundaries are arbitrary (Mira vs semi-regular amplitude threshold, $\delta$ Sct vs Cepheid period boundary, EB subtypes). Selection per class used reliable catalogues plus source-level cuts; very small classes were inspected visually (Sect. 3.1).

### 2.2 The anonymous class and positive-unlabelled learning (Sect. 3.2)
Not every Gaia variable belongs to a literature type; many are intrinsically constant but look variable (noise, scan-angle effects of extended or multiple sources). A classifier that never sees them behaves unpredictably on them (the out-of-distribution problem): spurious periodic signals can mimic pulsators, and "faint outliers in otherwise constant time series of bright stars may look like exoplanetary transits" (p. 2). DR3 used literature constant stars as a negative class, but such samples are hard to make representative.

> [!math]- Why an unlabelled sample can serve as a negative class (Elkan & Noto 2008, as used on p. 3)
> Let $s = 1$ mean "labelled" and $y = 1$ mean "truly of the class". Positive-unlabelled learning assumes labelled positives are a random subset of true positives, $P(s=1 \mid x, y=1) = c$ constant. Then (my step, standard result) a classifier trained to separate labelled from unlabelled learns $g(x) = P(s=1\mid x) = c\,P(y=1\mid x)$, a monotonic rescaling of the true posterior. Ranking and thresholding still work.
> Here the logic is reversed: a random sample of Gaia sources without labels is the "anonymous" class. It is contaminated by some real variables, but "the number of mislabelled negative instances will be tiny compared to the number of positive instances of any one class" (p. 3), so a model tolerant of label noise is barely affected.

Two versions: a pre-GVD sample (mostly sources GVD later calls constant) and a post-GVD sample (only GVD `VARIABLE`); both downsampled to a flat magnitude distribution, primary and secondary selected separately (p. 3). The flat magnitude prior is unrealistic, acknowledged by the authors.

### 2.3 Classes (Sect. 3.3)
48 classes grouped by origin (Fig. 1). Changes from DR3:
- **Split:** ACV and SXARI separated, remaining chemically peculiar as CP (incl. MCP, ROAM, ROAP); SDOR and WR separated from BE|GCAS; N separated from CV; GDOR separated from DSCT|SXPHE.
- **New:** BLAP, L (slow irregular; expected overlap with LPV), ZZLEP.
- **Subclasses with superclass kept:** RR (RRAB, RRC, RRD, ARRD); CEP (ACEP, DCEP, T2CEP incl. BLHER and WVIR, RV); LPV (M only); ELL (HB); ECL (EW, EA|EB, following Głowacki et al. 2024); AGN (BLAZAR). No models for "non-Mira LPV", "non-blazar AGN" or "non-heartbeat ELL": the hierarchy is incomplete.
- **Unchanged:** ACYG, BCEP, EP (exoplanetary transits), GALAXY, MICROLENSING, RCB, RS, S, SDB, SN, SOLARLIKE (renamed from SOLAR_LIKE; it means spots, flares, rotation, not solar-like oscillations), SPB, SYST, WD, YSO (p. 3).

![gdr4 p258 class tree](../../../assets/images/gdr4_p258_class_tree.png)
*Fig. 1 of DPACP-258, p. 4. The 48 classes grouped by origin (pulsating, rotation, alignment, extragalactic, cataclysmic, eruptive). Bold boxes are classified; greyed boxes are included in training but not published. Note EP sits with ECL under "Eclipsing", and OTHER and S stand outside the tree.*

### 2.4 Building each binary training set (Sect. 3.4)

| Rule | Value | Page |
|---|---|---|
| Positive examples per class and per subclass | at most 100 000 | 4 |
| Each class or subclass in the negative mix | at most 15 000 | 4 |
| Anonymous sources in the negative mix | 30 000 primary + 30 000 secondary = 60 000 (pre-GVD) | 4 |
| Positive set of the OTHER classifier | 50 000 primary + 50 000 secondary = 100 000 (post-GVD) | 4 |
| Literature conflicts across positive/negative boundary | removed (e.g. ECL and RR both: excluded from both sets) | 4 |
| L and S in negative mixes | only when clearly incompatible with the positive timescale (S negative for LPV, not for ECL) | 4 |
| Subclass negatives | siblings and their descendants only (the "inclusive" strategy) | 4 |

With the GVD detection rate, the prior odds of the anonymous class in the new OTHER training set rose by roughly a factor of ten (p. 4).

## 3. Features (Sect. 4)
158 unique features, no dedicated feature selection (tree models select implicitly), but features that encode sky biases are to be avoided (p. 4). Selected environment, period search and modelling features are published in `vari_classifier_feature`.

### 3.1 Source features (Sect. 4.1)
Colours from $G$, BP, RP; synthetic colours from GaiaXPy; the first ten normalised XP coefficients per spectrum (kept at ten so they do not dominate); a secondary-source flag; parallax, proper motion, astrometric goodness-of-fit; absolute magnitude with $2\sigma$ bounds (missing for non-positive parallaxes; no zero-point correction); median colours (rough extinction proxy) and source density within up to 100″ (helps isolate extragalactic objects; in DR3 density was used only in validation) (p. 5).

### 3.2 Time-series features (Sect. 4.2)
Amplitude and scatter, distribution shape, smoothness (Abbe), significance (Stetson), percentile ranges in BP and RP and colour ranges (colour variation marks pulsation; inconsistent band amplitudes mark spurious signals). The time-series duration, a DR3 feature, was **dropped** because it imprinted scanning-law patterns (still used as a supernova cut) (p. 5).

### 3.3 Period search (Sect. 4.3)
GLS (Zechmeister & Kürster 2009), unweighted, no detrending, from 0.0004 to 25 d$^{-1}$ (just under 1 h to 2500 d), step $2.5\times10^{-5}$ d$^{-1}$, split at 0.1 and 1 d$^{-1}$ (p. 5).

> [!math]- Why the step is $2.5\times10^{-5}$ d$^{-1}$ (p. 5)
> A frequency error $\delta f$ accumulates a phase error $\delta\phi = \delta f\,T$ over a baseline $T$. The paper states that the step equals "a phase drift of 5 % over the 66-month DR4 observing baseline". Check (my step): $T \approx 66 \times 30.44 \approx 2009$ d, so $\delta\phi = 2.5\times10^{-5} \times 2009 \approx 0.050$ cycles. The refinement step $5\times10^{-6}$ d$^{-1}$ gives $\approx 0.010$, the "1 % change in phase" quoted on p. 6.

GLS recovers the literature period for **73 %** of the periodic training set. GLS assumes sinusoids; the Lafler-Kinman (LK) statistic, the Abbe value of the folded curve, rewards any smooth shape. The hybrid power of Saha & Vivas (2017) is GLS divided by LK. DR4 modification:

$$P_\mathrm{hyb}(f) = \frac{P_\mathrm{GLS}(f)}{\min\left[\mathrm{LK}(f),\ \mathrm{LK}(f/2)\right]},$$

which favours eclipsing binaries with unequal eclipses or uneven spacing, whose true orbital period is twice the GLS period (p. 5). To save cost: 16 log-spaced bins, highest 16 GLS peaks, hybrid power on 100 steps each side at $5\times10^{-6}$ d$^{-1}$; best overall chosen. Result: **+1.5 percentage points** recovery over GLS, mostly EBs (p. 6). Multi-mode stars (RRd) and aperiodic sources are not well described; many aperiodic sources pile up at scanning-law spikes or near the 2500 d limit.

![gdr4 p258 period recovery](../../../assets/images/gdr4_p258_period_recovery.png)
*Fig. 2 of DPACP-258, p. 5. Gaia dominant GLS period vs literature period for the largest training classes. Diagonals: correct periods and the half-period line where EB and ELL photometric periods are half the orbital period. Curved tracks: ground-based 1 d and half-year aliases. Right histogram: non-periodic sources piling up at short-period spikes.*

### 3.4 Fourier modelling (Sect. 4.4)
Linear three-term Fourier models in $G$ at the GLS frequency and half of it, frequency fixed; amplitudes, amplitude ratios and phase offsets are features and are published in `vari_classifier_feature`. Not regularised, so unphysical values occur for non-periodic sources (p. 6).

## 4. Models (Sect. 5)
One binary XGBoost per class; XGBoost beat Random Forest (DR3) in tests. Benefits of one-vs-rest: class-specific training sets and negatives, fast retraining of single classes. Drawbacks: many models to manage, scores do not sum to 1, no hierarchy, so a subclass can outscore its parent (p. 6).

**Training (Sect. 5.1):** H2O with GPU, fixed seed and ordering; common feature set; only the number of trees tuned, by early stopping on log loss on held-out data; no further independent validation set, so performance estimates are slightly optimistic (p. 7).

**Validation (Sect. 5.2):** five-fold cross-validation. Because training sources are real published sources, their final-model scores reproduce training labels with high certainty (small classes can be "memorised"); wrong labels then propagate. Cross-validation scores are therefore used for training sources everywhere in the paper and are published as `OvrCv`. Metrics: accuracy and AUC are noisy; log loss for early stopping; for science, contamination at given completeness, evaluated both on the training set and on the (more inclusive, less reliable) cross-match (Fig. 3).

### 4.1 Calibration (Sect. 5.3)
A model is calibrated if 90 % of cases scored 0.9 are true. Reliability diagrams in base-10 log-odds:
$$\mathrm{logit}_{10}(p) = \log_{10}\frac{p}{1-p},\qquad \mathrm{logit}_{10} = 1,\,2 \;\Leftrightarrow\; p = 0.91,\,0.99 .$$
The models are **overconfident** (a sinusoid in probability space, a downward slope in log-odds), worst for small classes. Best calibrated: ECL, LPV, L, SOLARLIKE. AGN and RR odds are wrong by a factor of ten at the extremes: 0.999 corresponds to about 99 % purity, and 0.001 to a 1 % false-negative chance (pp. 7-9).

![gdr4 p258 reliability](../../../assets/images/gdr4_p258_reliability.png)
*Fig. 4 of DPACP-258, p. 9. Reliability diagrams from cross-validation, perfect calibration subtracted, one row per class. Left in probability, right in $\mathrm{logit}_{10}$. A downward slope on the right means overconfidence; note AGN and RR drifting below zero at high log-odds.*

> [!math]- Normalising and recalibrating scores (Appendix D, pp. 18-19)
> Normalisation must be done in odds, not by summing scores, or the difference between 0.99 and 0.9999 is lost:
> $$z_i = \ln\frac{p_i}{1-p_i},\qquad p'_i = \frac{e^{z_i}}{\sum_{j=1}^{n} e^{z_j}} .$$
> Since $e^{z_i} = p_i/(1-p_i)$ (my step), this is $p'_i = O_i/\sum_j O_j$ with odds $O_i$. The denominator should be a partition of all types: the 36 best-class classes plus OTHER, minus BLAZAR, HB, L, S (which overlap others). The authors recommend normalising first and cutting on $p'$ of the target class, rather than cutting on `prob_other` separately.
> Platt scaling: $p' = 1/\left(1 + e^{-(a\ln(p/(1-p)) + b)}\right)$, i.e. a straight line $z' = az + b$ in logit space; coefficients per class are in Table D.1 (not copied here, check p. 19). OTHER is "extremely well calibrated". Calibration is only as good as the representativeness of the training set.

## 5. Results (Sect. 6)
- All about 278 million GVD variables scored; over **81 million** have at least one non-OTHER class above 0.5 (p. 9). For some classes the number above 0.5 vastly exceeds the known population, so 0.5 cannot mean 50 % true positives.

### 5.1 Best class (Sect. 6.1)
36 candidate classes; OTHER excluded; subclasses excluded except BLAZAR and HB. Per-class cuts on score (Ovr, OvrCv or both, depending on class), number of observations and other properties, visual inspection for small classes (thresholds in doc section 15.4, Table 15.5). Sources accepted by an SOS module are included. Tie-break: **the class with fewest candidates wins**, regardless of score; L and S always have lowest priority (p. 9). Overlaps are rare, so the effect on totals is small.

| Best class (selected) | Count | Best class | Count |
|---|---|---|---|
| SOLARLIKE | 6 708 821 | RR | 264 174 |
| LPV | 4 954 208 | ELL | 114 163 |
| L | 4 353 042 | CEP | 22 576 |
| ECL | 3 568 981 | RS | 21 581 |
| GALAXY | 2 970 668 | MICROLENSING | 2980 |
| AGN | 2 204 735 | **EP** | **1395** |
| YSO | 369 680 | HB | 615 |
| S | 320 727 | ZZLEP | 9 |

(Read from Fig. 5, p. 10.) Total 26 million, more than double DR3, driven by SOLARLIKE, LPV, ECL, AGN and the new L class. Note the EP best class count (1395) differs from the `vari_planetary_transit` row count (1007, doc Table 18.19); the paper does not discuss this, check before using EP as a sample definition.

![gdr4 p258 best class counts](../../../assets/images/gdr4_p258_best_class_counts.png)
*Fig. 5 of DPACP-258, p. 10. Left: best-class counts (log). Right: fraction already known (orange: literature not in DR3; red: DR3; green: different literature type; hatched black: training sources), and to the left of zero the known variables missed. Look at EP: modest training fraction and a large orange share, so many EP best classes are literature planets or TOIs.*

### 5.2 OTHER scores (Sect. 6.2)
`prob_other` separates sources resembling known types from the general GVD population. High `prob_other` sources concentrate in the lower-right of the $r_\mathrm{ipd}$ vs $r_\mathrm{exf}$ plane, the locus of scan-angle spurious signals of extended or blended sources (Fig. 6) (p. 10). See [[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]]. Period spikes from aliasing of low-frequency signals by the 4 d$^{-1}$ spin frequency and harmonics, and from observation-induced signals, are "dramatically" reduced by `prob_other` cuts "with minimal cost to completeness" (Fig. 7).

![gdr4 p258 prob other periods](../../../assets/images/gdr4_p258_prob_other_periods.png)
*Fig. 7 of DPACP-258, p. 11. Dominant GLS period of variables with at least 20 $G$ points and FAP < 0.01, for different upper limits on `prob_other` (colour). Top: counts; middle: cumulative fraction; bottom: retained fraction. The spikes (dark, high `prob_other`) disappear as the limit tightens, while the smooth continuum is largely kept.*

### 5.3 High-signal periodic sources (Sect. 6.3)
A data-driven test sample (pp. 10-11): top hybrid period < 400 d; GLS power $\ge 0.8$ and LK < 0.2, or $\ge 0.6$ and < 0.1; parallax error better than 20 %; at least 20 $G$ points and 10 in each of BP and RP. Of **455 540** sources, **380 006** have a best class other than L or S (mostly EBs); the remaining one sixth are examined by region in the period-Wesenheit plane:
- **Region A** ($\delta$ Sct PL relation): 1264 unclassified, two thirds with DSCT|SXPHE as top class, rejected by the 0.9 score threshold or by `prob_other` > 0.1; the rest OTHER at satellite-rotation spikes.
- **Region B** (short-period ECL/ELL): plurality top class ELL, faint, near the bottom of the main sequence; the compact-companion SOS minimum orbital period of 6 h (photometric 3 h) creates a sharp cut; several hundred implausible DSCT|SXPHE and a few hundred ECL below threshold.
- **Region C** (rotators): ACV+CP, SOLARLIKE, OTHER; ACV+CP rejected for low score or too red; adding them would nearly double the best-class sample. Extinction is not a feature.
- **Region D** (LPV area): unclassified are ELL and OTHER, rejected by SOS modelling cuts.

![gdr4 p258 period wesenheit](../../../assets/images/gdr4_p258_period_wesenheit.png)
*Fig. 8 of DPACP-258, p. 11. Period vs absolute Wesenheit (coefficient 2, top) and vs trimmed range (bottom) for the 455 540 high-signal sources; left classified (contours 25/50/75 %), right unclassified coloured by top class. Regions A-D as above. The rotator blob near $W = 0$, $P = 0.5$-10 d is where planet hosts with spots would sit.*

### 5.4 Known issues (Sect. 6.4)
- Poor completeness for small classes or classes poorly described by the features. **BLAP**: most pulsation frequencies exceed the 25 d$^{-1}$ search limit (p. 12).
- **GDOR**: about one quarter of training sources from Kepler; candidates cluster around the Kepler field and its antipode (sky location, perhaps via the scanning law, learned as a class feature).
- **RS**: training dominated by the Catalina Sky Survey, which avoids the plane; the classifier learned source density, so candidates avoid the plane.
- Many GDOR and RS training sources get SOLARLIKE as top class. Remedy proposed: smaller feature sets that do not leak sky location.

![gdr4 p258 gdor rs sky](../../../assets/images/gdr4_p258_gdor_rs_sky.png)
*Fig. 9 of DPACP-258, p. 12. Sky maps for GDOR (left) and RS (right): training sources with final scores (top), with cross-validation scores (middle), and all candidates with score > 0.1 (bottom). The RS candidates trace the Catalina footprint and avoid the plane; GDOR candidates bunch near the Kepler field. A lesson on leakage of selection effects into classifiers.*

## 6. Output (Sect. 7)

| Table / column | Meaning | Page |
|---|---|---|
| `vari_classifier_result` | results for all GVD variables; primary key (`source_id`, `classifier_name`) | 12 |
| `classifier_name` | `Ovr` (48 models), `OvrCv` (training sources only), `Multiclass`, `MulticlassCv` (SOS-input traceability, a few columns) | 12 |
| `used_in_training` | new; true for training sources of that classifier | 12 |
| `classifier_best_class_name` | unique per source; filled only in `Ovr` and `OvrCv` rows | 13 |
| `classifier_best_class_prob` | score of the best class from that row's classifier; equals the matching `prob_*`; can be below the usual threshold for SOS-inherited classes | 13 |
| `prob_*` (48 columns) | raw scores, no normalisation; all filled for Ovr and OvrCv | 13 |
| `vari_classifier_feature` | new; environment, period search and Fourier features | 12 |

The DR3 classifier and class definition tables were dropped. (The documentation also writes `classifier_best_class_score` in one place; the paper uses `_prob`.)

## Using it
Adapted from Appendix F (pp. 19-20) and the column list above. Untested.

```sql
-- untested: best-class counts, one row per source
SELECT classifier_best_class_name, COUNT(*)
FROM gaiadr4.vari_classifier_result
WHERE classifier_name = 'Ovr'
GROUP BY 1 ORDER BY 1
```

```sql
-- untested: unbiased exoplanet-transit scores, Query 2 of Appendix F with prob_ep instead of prob_rr
SELECT TOP 1000 source_id, prob_ep, prob_ecl, prob_other
FROM gaiadr4.vari_classifier_result
WHERE (classifier_name = 'OvrCv'
       OR (classifier_name = 'Ovr' AND used_in_training = 'false'))
  AND prob_ep > 0.5
ORDER BY prob_ep DESC
```

```python
# untested: odds-space normalisation of Appendix D.1 for a DataFrame of prob_* columns
import numpy as np
cols = [c for c in df.columns if c.startswith("prob_")
        and c not in ("prob_blazar", "prob_hb", "prob_l", "prob_s")]   # keep a partition
p = df[cols].clip(1e-12, 1 - 1e-12)
odds = p / (1 - p)
df_norm = odds.div(odds.sum(axis=1), axis=0)      # p'_i = O_i / sum_j O_j
```
Note: Appendix D.1 specifies the 36 best-class classes plus OTHER, minus BLAZAR, HB, L, S; the 48 columns include unpublished-as-best subclasses (RRAB, DCEP, ...), which should also be dropped from `cols` to keep a partition.

## Comparison with DR3
| | DR3 | DR4 | Page |
|---|---|---|---|
| Model | Random Forest, multi-model and meta-classifiers | 48 one-vs-rest XGBoost | 6 |
| Features | 28 | 158 | 4 |
| Constant/unknown sources | literature constants as negatives | anonymous OTHER class (PU learning) | 2-3 |
| Output | best class and score only | all 48 scores for all variables, Cv scores, features table | 9, 12 |
| Best class | fewer than half the DR4 count (paper says DR4 is "more than double") | 26 million, 36 classes | 10 |
| Duration feature | used | dropped (scanning-law patterns) | 5 |
| Period range | narrower at low frequency | 0.0004-25 d$^{-1}$ | 5 |

## Caveats
- Scores are raw, unnormalised, overconfident; subclass can exceed superclass (pp. 6-9).
- Training-source `Ovr` scores are biased; use `OvrCv` (p. 7, 12).
- Class priors in training are unrealistic (flat-magnitude anonymous sample, capped classes) (pp. 3-4, 13).
- Best class favours the smallest class, not the highest score; L, S, SOLARLIKE collect rejected candidates (p. 9; doc p. 932).
- GDOR and RS outputs carry sky-selection artefacts; BLAP limited by the 25 d$^{-1}$ ceiling (p. 12).
- No extinction feature; reddened ACV+CP missed (p. 11).
- RVs and epoch XP spectra are unused (p. 13).
- The 3-harmonic Fourier features are unregularised; period features fail for multi-mode stars (p. 6).

## Thesis angle
- For transit work, `prob_ep` is the classifier that seeded `vari_planetary_transit`; but `prob_ep` alone is not a planet probability. Combine normalised `prob_ep` with low `prob_ecl` and `prob_other`, then check the SOS table membership.
- Training sources include known planets: always switch to `OvrCv` for them, or completeness estimates for known hosts will be inflated.
- For astrometric planet hosts, use the best class and `prob_solarlike`, `prob_rs` to flag spotted stars, but remember the RS sky bias.
- Open question: what fraction of the 1395 EP best classes and 1007 transit-table rows are EBs blended or diluted to shallow depths? A spectroscopic or TESS cross-check is a feasible thesis sub-project.

## Points to remember
- 48 classes, one-vs-rest XGBoost, 158 features, about 278 million inputs.
- 26 million best classes from 36 classes; tie-break by smallest class; L and S last.
- `OTHER` = anonymous class from positive-unlabelled learning; high `prob_other` traces scan-angle spurious signals and spin-alias period spikes.
- `OvrCv` rows give unbiased scores for training sources (`used_in_training`).
- Scores overconfident: AGN and RR off by a factor 10 in odds at extremes.
- Normalise in odds (softmax of logits) over a partition of classes before cutting.
- GLS 0.0004-25 d$^{-1}$, step $2.5\times10^{-5}$ (5 % phase drift over 66 months); GLS recovers 73 %, hybrid adds 1.5 points.
- Hybrid power uses $\min[\mathrm{LK}(f), \mathrm{LK}(f/2)]$ to help EBs.
- Duration feature dropped because it encoded the scanning law.
- GDOR and RS show sky leakage from Kepler and Catalina training sets.
- Over 81 million sources have some non-OTHER score > 0.5, far above known populations.

## Questions to check yourself
1. What is positive-unlabelled learning and why is it acceptable to treat unlabelled Gaia sources as a class?
2. Why do Ovr scores of training sources differ from OvrCv scores, and which do you use for completeness estimates?
3. Write the logit and softmax normalisation and explain why summing raw scores is wrong.
4. What does $\mathrm{logit}_{10} = 2$ mean, and what does "off by a factor of ten in odds" do to a 0.999 score?
5. Why divide GLS power by $\min[\mathrm{LK}(f),\mathrm{LK}(f/2)]$?
6. Why was the time-series duration removed as a feature?
7. How is the best class chosen when a source passes several class selections?
8. What do the GDOR and RS failures teach about feature sets and training samples?
9. Which features show that high `prob_other` sources are spurious?
10. Why is there a sharp 3 h photometric-period cut among classified ELL in Region B?

> [!example]- Answers
> 1. Training a classifier against unlabelled data, assuming labelled positives are a random subset; the contamination of the "negative" set by real variables is tiny compared to each positive class (p. 3).
> 2. Final models fit training data almost perfectly, so Ovr scores reproduce labels; OvrCv come from models that did not see the source. Use OvrCv for training sources (p. 7).
> 3. $z_i = \ln[p_i/(1-p_i)]$, $p'_i = e^{z_i}/\sum_j e^{z_j}$; summing scores loses the difference between scores very close to 1 (Appendix D.1, p. 18).
> 4. $p = 0.99$. A 0.999 score (odds 999) is really about 99 % purity (odds about 99) for AGN and RR (p. 9).
> 5. LK rewards smooth folded curves of any shape; the half-frequency term catches EBs whose orbital period is twice the GLS period, including unequal eclipses (p. 5).
> 6. It imprinted scanning-law patterns on certain classes (p. 5).
> 7. The class with the fewest candidates wins; L and S lowest priority (p. 9).
> 8. Many features plus small, sky-biased training sets let the model learn location or density; use fewer features (p. 12).
> 9. Their position in the $r_\mathrm{ipd}$ vs $r_\mathrm{exf}$ plane and their periods at scanning-law spikes (pp. 10-11).
> 10. The compact-companion SOS required orbital periods of at least 6 h, i.e. photometric 3 h (p. 11).

## Linked References
- [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]
- [[Gaia DR4 variability detection with empirical p-values and the phot_variable_flag]]
- [[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]]
- [[Supervised, unsupervised, self-supervised and reinforcement learning, and anomaly detection]]
- [[Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars]]
- [[Decision tree classifier]]
- [[DPACP-244_General_Variability_Detection]], [[DPACP-298_Neural_Network_Organisation_of_Variables]], [[DPACP-304_MACCHININOS]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
