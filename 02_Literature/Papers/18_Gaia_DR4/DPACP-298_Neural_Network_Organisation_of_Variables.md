---
layout: "default"
title: "DPACP-298 Neural Network Organisation of Variables"
---
# DPACP-298 Neural Network Organisation of Variables

## Metadata
- Authors: P. Huijse, J. De Ridder, C. Aerts, L. Rimoldini, B. Holl, N. Chornay, P. Gavras, M. Audard, C. Chaudet, G. Jevardat de Fombelle, N. Mowlavi, K. Nienartowicz, P. García-Lario, D. W. Evans, M. Riello, L. Eyer.
- Title as printed: "Gaia Data Release 4. A neural network's view on organising 100 million variable sources using photometry and spectroscopy".
- Journal: A&A, Gaia DR4 special issue; A&A proofs dated 30 November 2026.
- PDF: DR4-DPACP-298-Organizing_variables_with_neural_networks.pdf
- Documentation chapter: [[10_Variability_Processing]] (section 3.3 there, doc section 15.5).

> **Source check (2026-12-02, pass 2).** Read in full: pp. 1-13 (abstract, Sects. 1-5: input data, training data, architecture, scan-angle filter, class recovery against reference and predicted labels, unlabelled set, atlas, CMD validation, $\gamma$ Dor recovery, conclusions). From the appendices: B.2 (VaDE prior, responsibilities, loss terms, pp. 15-16) and F (ADQL listings, p. 22). Not read in detail: Appendices A, B.1, B.3-B.4, C (filter calibration), D, E (uncertainty derivation). All numbers are from the paper.

## Executive summary
`vari_unsupervised` gives **101 836 005** primary variable sources (GVD probability > 0.5, at least 40 clean $G$ FoV transits) an **18-dimensional latent position** and a **2D visualisation position**, learned without labels (p. 5). Four modality-specific autoencoders compress the folded light curve, a $\Delta m\mid\Delta t$ map, BP/RP mean spectra and (for $G \le 15$) RVS mean spectra; a Variational Deep Embedding (VaDE) with a 50-component Gaussian-mixture prior fuses them. Two independent models: `VADE_BRIGHT` (6 472 477 sources) and `VADE_FAINT` (95 363 528). Known classes form contiguous regions (RR Lyrae even split by mode), a latent-space classifier agrees with the supervised pipeline for 97.4 % (bright) and 82.1 % (faint) of unseen sources, and simple rectangles in the 2D map recover **79 %** of an external TESS sample of $\gamma$ Dor stars that the supervised classifier mostly called SOLARLIKE, yielding **54 906** $\gamma$ Dor and **51 800** $\delta$ Sct candidates.

## 1. Input data (Sect. 2.1)
Sample: primary photometry (bit 1 of `phot_proc_flag`), GVD probability > 0.5, at least 40 valid $G$ FoV transits after cleaning; this is 90 % of primary variables. Points with uncertainty $e_i > \mathrm{median}(e) + 3\times1.4826\,\mathrm{MAD}(e)$ are flagged (p. 2 footnote). The 21 047 sources brighter than $G = 15$ with BP/RP but no RVS mean spectrum were not processed (p. 2).

| Representation | Preprocessing | Page |
|---|---|---|
| Folded light curve | folded at **twice** the inverse of `hybrid_frequency` (from `vari_classifier_feature`; fewer spin-related peaks than plain Lomb-Scargle), so both eclipses of an EB appear; faint outliers removed with a phase-window filter; maximum at phase 0; min-max normalised; 200 epochs in training (subsampled or padded), all epochs for published coordinates | 3 |
| $\Delta m \mid \Delta t$ map | all pairwise $\lvert\Delta m\rvert$, $\Delta t$; $\Delta t$ edges at 2500, 1000, 500, 200, 100, 50, 20, 2, 0.33, 0.13, 0.04 d; $\lvert\Delta m\rvert$ 0-3 mag in 20 bins + overflow; normalised per $\Delta t$ column to $P(\Delta m\mid\Delta t)$; empty columns masked | 3 |
| BP/RP mean spectra | 60 pseudo-wavelengths per band, keep samples 5-54; divide both bands by the 99.5th percentile of joint BP+RP flux (colour kept, flux level removed, but noise still carries magnitude information); sampled domain, not basis coefficients (coefficients are not localised) | 3 |
| RVS mean spectra (bright only) | 961 pixels (846-870 nm) trimmed by 50 blue and 35 red to 876; NaN and $>4\sigma$ positive outliers masked (can clip emission peaks); standardised; continuum slopes kept as information | 3 |
| Scalars | $\log_{10}\sigma_G$, $\log_{10}\nu$ (folding frequency), $\log_{10}A_\nu$ | 4 |

## 2. Training data (Sect. 2.2)
Sources of the literature cross-match (Gavras et al. 2023) passing the same cuts; labels never used in training (p. 3).

| | Bright ($G \le 15$) | Faint ($G > 15$) |
|---|---|---|
| Training sources | 2 047 603 | 6 535 777 |
| Full sample / training | 3.2 | 14.6 |
| Median $G$ training vs full | follows full sample | 17.8 vs 18.7 |
| Low-amplitude-for-magnitude sources | | 0.8 % of training vs 6.8 % of all faint |
| Flagged by scan-angle filter, training vs full | 8.6 % vs 18.2 % | 12.2 % vs 45.0 % |

The faint training set is brighter and cleaner than the population it is applied to: expect worse behaviour on faint, low-amplitude sources.

## 3. Architecture (Sect. 3)

![gdr4 p298 architecture](../../../assets/images/gdr4_p298_architecture.png)
*Fig. 1 of DPACP-298, p. 4. (a) Stage 1: one autoencoder per data product, each with an encoder matched to its structure. (b) Stage 2: the four codes plus three scalars enter a VaDE whose 18-D latent space has a Gaussian-mixture prior. The RVS branch is absent in the faint model.*

### 3.1 Stage 1: unimodal autoencoders (Sect. 3.1)
Each produces a 16-D code; reported uncertainties weight the reconstruction error ("within errors rather than in absolute terms") (p. 3).
- **Light curve:** phase expanded in a Fourier basis (so phases 0 and 1 are neighbours); a recurrent encoder reads irregular points; an attention layer weights informative points such as narrow eclipse minima; the decoder predicts magnitude at any requested phase (a continuous curve).
- **$\Delta m\mid\Delta t$:** fully connected, because bins are tied to physical timescales and are not translation-invariant like image pixels; a convolution would throw that away (p. 4).
- **BP/RP:** two convolutional encoders (different instruments), merged afterwards; captures SED shape and broad features.
- **RVS:** convolutional stack halving length per layer; the code is dominated by the Ca II triplet and continuum shape, so it carries temperature, gravity and broadening information.

### 3.2 Stage 2: multimodal VaDE (Sect. 3.2, Appendix B.2)
Concatenated codes (64-D bright, 48-D faint) plus the three log scalars, not standardised (block weights set by the loss normalisation), mapped to $D = 18$ dimensions with a mixture prior of $K = 50$ Gaussians; $K$ is an upper bound on groups, not a prediction.

> [!math]- The VaDE objective (Eq. 1 and B.2-B.5, pp. 4, 15-16)
> Prior: $p(c) = \pi_c$, $p(\mathbf z\mid c) = \mathcal N(\boldsymbol\mu_c, \mathrm{diag}\,\boldsymbol\sigma_c^2)$, all learned. Means initialised as 50 directions spread on a sphere of radius 3.
> The encoder returns $q(\mathbf z\mid\mathbf x) = \mathcal N(\boldsymbol\mu_q, \mathrm{diag}\,\boldsymbol\sigma_q^2)$. Responsibilities (Jiang et al. 2017):
> $$r_k = p(c=k\mid\mathbf x) \propto \pi_k\,\mathcal N(\mathbf z\mid\boldsymbol\mu_k, \mathrm{diag}\,\boldsymbol\sigma_k^2).$$
> KL term:
> $$\mathcal L_\mathrm{KL} = \frac12\sum_{k=1}^K r_k\sum_{j=1}^D\left[\log\sigma_{k,j}^2 + \frac{\sigma_{q,j}^2}{\sigma_{k,j}^2} + \frac{(\mu_{q,j}-\mu_{k,j})^2}{\sigma_{k,j}^2}\right] - \sum_{k=1}^K r_k\log\frac{\pi_k}{r_k} - \frac12\sum_{j=1}^D\left(1 + \log\sigma_{q,j}^2\right).$$
> Reading it (my step): the first sum is the expected KL between the source's Gaussian and each mixture component, weighted by responsibility; the second is the KL between the responsibilities and the mixture weights; the last is minus the entropy of $q$. Minimising pulls each source towards the component that explains it and keeps the posterior from collapsing.
> Reconstruction: $\mathcal L_\mathrm{rec} = N\sum_b \frac{1}{w_b}\sum_{u\in b}(x_u - \hat x_u)^2$, with block normalisations $w_b$ so each modality contributes equally regardless of its dimension.
> Total: $\mathcal L = \mathcal L_\mathrm{rec} + \beta\,\mathcal L_\mathrm{KL}$. Small $\beta$: detailed but poorly clustered; large $\beta$: compact clusters that lose real structure. $\beta$ scanned 0.1 to 1 in steps of 0.05; chosen as the largest value whose validation reconstruction error exceeds its minimum by less than 1 %: $\beta = 0.25$ (bright), 0.2 (faint) (p. 5).

**What `latent_coordinates_error` means:** the width of $q$, i.e. "the resolution of the latent space at the position of a source", the range of positions whose decoded outputs cannot be told apart at typical reconstruction accuracy, **not the quality of the source's data** (derivation in Appendix E) (p. 4).

### 3.3 Training and visualisation (Sect. 3.3)
PyTorch; 80/10/10 train/validation/test split, same for both stages; Stage 1 trained first, frozen, then Stage 2; validation loss stops training (pp. 4-5). A separate network maps the 18 latent means to 2D by minimising the UMAP cost (parametric UMAP), which preserves neighbourhoods, not distances; being a network, it applies to unseen sources.

## 4. The published table (Sect. 4)

| Field | Content | Page |
|---|---|---|
| `source_id` | identifier | 5 |
| `model_name` | `VADE_BRIGHT` (median $G \le 15$, 6 472 477) or `VADE_FAINT` ($G > 15$, 95 363 528) | 5 |
| `latent_coordinates` | array of 18 latent means | 5 |
| `latent_coordinates_error` | array of 18 standard deviations (latent resolution) | 5 |
| `visualization_coordinate1`, `visualization_coordinate2` | scalar 2D projection for ADQL | 5 |
| `visualization_coordinate1_error`, `visualization_coordinate2_error` | their uncertainties | 5, 22 |

**Inactive dimensions** (constant for all sources, zero-based): bright 1, 5, 14; faint 4, 12, 14, 17 (p. 5). The two models are separate latent spaces.

## 5. Scan-angle filter (Sect. 4.1)
Two artificial families dominate the hybrid-frequency distribution: the precession comb between 0.005 d$^{-1}$ (200 d) and 0.1 d$^{-1}$ (10 d), tied to the 63 d spin-axis precession, and harmonics of the 4 d$^{-1}$ spin frequency, strongest at 12 and 16 d$^{-1}$ (spectral window reproduced in the periodogram) (p. 5). A shallow decision tree, trained per regime on `spurious_signal` statistics only, separates comb-frequency sources unconfirmed in literature from confirmed periods (Appendix C). Result (Table 1), adopted in the documentation as Table 15.11:

| Regime | Flagged as spurious if |
|---|---|
| $G < 15$ | `phot_g_scanangle_sig24 > 7.984`, or `5.469 < sig24 <= 7.984` and `astro_scanangle_sig35 > 3.715` |
| $G \ge 15$ | `phot_g_scanangle_sig24 > 7.206` |

Null significances (below the publication floor) count as 1. Flags 18.17 % of bright and 44.96 % of faint sources, leaving 57 786 405. Bright: retained fraction 0.95-1.0 between comb lines, 0.05-0.3 on them. Faint: also suppressed to 0.5-0.7 across 0.01-1 d$^{-1}$, tentatively the unresolved continuation of the comb into a quasi-continuum. Spin harmonics at 12 and 16 d$^{-1}$ are removed at 50-60 % and 80 % although absent from training, so the filter recognises affected sources, not frequencies. Strongly periodic literature variables are flagged at most 2.2 %, weakly periodic 2-20 %, but 44 % of faint "constant" sources and 62 % of faint galaxies are flagged (p. 6). A dominant period on the comb does not mean the source is not variable, only that this period is meaningless.

![gdr4 p298 scanangle filter](../../../assets/images/gdr4_p298_scanangle_filter.png)
*Fig. 2 of DPACP-298, p. 6. Hybrid-frequency distribution, flagged vs retained, bright (a: 5 296 531 kept, 1 175 801 flagged) and faint (b: 52 489 874 kept, 42 873 654 flagged). Bottom panels: retained fraction per bin; red dotted lines mark the precession comb, black the spin harmonics. Note the broad faint-regime dip between 0.01 and 1 d$^{-1}$.*

## 6. Recovering classes (Sect. 4.2)
All 50 components are used; most are dominated by one class (median share 89 % bright, 76 % faint) (p. 6).

### 6.1 Against reference labels (Sect. 4.2.1)
Reference labels: the about one million training labels of the supervised classifier, subclasses merged into parents, 803 incompatible sources dropped; classes with fewer than 100 members, L (56 592) and S (1257) excluded. Left: 140 227 bright sources in 18 classes and 358 943 faint in 19. Only GALAXY is strongly hit by the filter (19 % retained). One quarter is test set, but almost all test sources were also network training sources, so this measures separability, not generalisation.

| Classifier (input) | Bright $F_1^\mathrm{macro}$ | Bright $F_1^\mathrm{weighted}$ | Faint $F_1^\mathrm{macro}$ | Faint $F_1^\mathrm{weighted}$ |
|---|---|---|---|---|
| KNN (latent) | 75.9 ± 0.8 | 94.7 ± 0.1 | 73.9 ± 0.5 | 94.0 ± 0.1 |
| XGB (latent) | 79.8 ± 0.8 | 95.4 ± 0.1 | 78.2 ± 0.5 | 94.9 ± 0.1 |
| XGB (42 features of `vari_classifier_feature`) | 70.1 ± 0.9 | 94.1 ± 0.1 | 81.9 ± 0.5 | 96.0 ± 0.1 |
| XGB (both) | 81.8 ± 0.8 | 96.1 ± 0.1 | 83.9 ± 0.4 | 96.3 ± 0.1 |
| KNN (2D) | 64.5 ± 0.9 | 93.0 ± 0.1 | 64.4 ± 0.6 | 89.8 ± 0.1 |

(Table 2, p. 7.)

> [!math]- Macro vs weighted $F_1$ (definitions in Appendix D; standard forms, my step)
> Per class $c$: $F_{1,c} = 2\,\mathrm{prec}_c\,\mathrm{rec}_c/(\mathrm{prec}_c + \mathrm{rec}_c)$. Macro: $F_1^\mathrm{macro} = \frac1C\sum_c F_{1,c}$ (all classes equal). Weighted: $F_1^\mathrm{w} = \sum_c (n_c/N)\,F_{1,c}$ (dominated by populous classes). Hence weighted $F_1 \ge 94$ % everywhere while the macro score exposes rare classes.

Readings: KNN is only 3.9 (bright) and 4.3 (faint) macro points below XGB, so most class information is in simple distances. Bright: latent beats features (79.8 vs 70.1), mainly WR, SYST, BCEP, YSO, CP; features better for ELL, RS. Faint: features better (81.9 vs 78.2: ACV, SDB, RS, WD, YSO). Combined is best: each carries information the other lacks. The 2D map loses 2-4 weighted points and 10-11 macro points (EP, WR, YSO bright; CEP, MICROLENSING, WD faint).

Bright KNN recall: LPV, RR, SDB, DSCT|SXPHE, SOLARLIKE, ECL, CEP above 90 %; BCEP, CP, BE|GCAS 73-78 %; SYST 43 %, RS 20 %. Confusions follow physics: SPB as CP 23 %; ACV as SOLARLIKE 17 %; SYST as LPV 47 %; YSO 40 % and RS 45 % as SOLARLIKE; and **45 % of exoplanetary transits (EP) as SOLARLIKE**, because a shallow narrow folded dip is hard to distinguish from quasi-periodic spot modulation at low S/N (p. 7). Faint: RR, AGN, LPV, GALAXY > 95 %; BE|GCAS 50 % (30 % as AGN); BLAZAR 20 % (75 % AGN); RS 5 %; HB 2 % (no own region).

![gdr4 p298 confusion](../../../assets/images/gdr4_p298_confusion.png)
*Fig. 3 of DPACP-298, p. 8. Row-normalised confusion matrices. Left: latent KNN vs reference labels of held-out sources. Right: latent KNN vs supervised best class for sources seen by neither model. Read the EP row in the bright panels: much of it lands in SOLARLIKE.*

### 6.2 Against predicted labels (Sect. 4.2.2)
On 1.45 million bright and 5.68 million faint sources unseen by both methods: agreement **97.4 %** (bright) and **82.1 %** (faint). Bright: SOLARLIKE, LPV, DSCT|SXPHE, RR above 90 %; ECL 74 % (13 % to SOLARLIKE); RS (82 %), ELL (32 %), ACV (29 %) and EP (28 %) predicted as SOLARLIKE. Faint: lower agreement mostly because 19 % of 3.1 million SOLARLIKE go to LPV or YSO; 77 % of blazars to AGN, 30 % of CVs to AGN; 12 % of supervised RR predicted ECL (p. 9). Not fully independent: shared training labels and the folding frequency comes from the supervised feature table.

### 6.3 Unlabelled sources (Sect. 4.2.3)
2.0 million bright sources with no literature or supervised class (after filtering). KNN vote fraction calibrated per class to 95 % purity on the test set: 1.51 million (75 %) pass, mostly SOLARLIKE (732 690, +75 % over supervised) and LPV (681 244, +42 %). They have median $\sigma_G$ = 0.005 mag (vs 0.014 LPV and 0.007 SOLARLIKE classified), a third have FAP > 1 %, GVD medians 0.93 and 0.98. 6-10 % have folding frequency 11.5-12.5 d$^{-1}$ (three times the spin). Periodic classes counted only with FAP < 1 % and outside that window: 20 561 of 60 829 DSCT|SXPHE (+66 %), 7728 ELL (+52 %), 1534 CP (+50 %), 1416 ECL (+1 %), 221 CEP (+7 %), 26 RR (+0.2 %); 2110 BE|GCAS (+58 %) without cuts. True purity may be below 95 % (fainter, lower amplitude, no "constant" class).

## 7. Atlas of the latent space (Sect. 4.3)
Figure 4 excludes the 1 % with largest combined visualisation uncertainty (> 13.31 bright, > 7.51 faint) (p. 9).

| Region | Content (bright) | Region | Content (faint) |
|---|---|---|---|
| A | ECL (92 % of labelled ECL) | G | AGN and BLAZAR (89 %); CV, MICROLENSING at interface |
| B | SOLARLIKE (77 %), YSO (86 %) at SOLARLIKE-LPV interface; two thirds of CEP (redder: BP-RP 2.07 ± 0.85) | H | SOLARLIKE, YSO above LPV; ELL; compact CEP cluster; reddest sources |
| C | LPV (95 %), small ELL and SYST groups | I | WD, SDB, BE\|GCAS (each > 95 %) |
| D | RR (99.5 %), split into RRab and RRc; CEP bordering (BP-RP 1.08 ± 0.31) | J | ECL (94 %) with ELL embedded |
| E | DSCT\|SXPHE (97 %); arc of ACV, SOLARLIKE, CP; 38 labelled GDOR on SOLARLIKE | K | most DSCT\|SXPHE; bluer SOLARLIKE and YSO; an arm near 12 d$^{-1}$ (spin harmonic) |
| F | hot variables: BE\|GCAS, ACYG, SDB, BCEP, SPB, SYST (hot component) | L | RR split by mode, CEP embedded |

![gdr4 p298 latent projection](../../../assets/images/gdr4_p298_latent_projection.png)
*Fig. 4 of DPACP-298, p. 10. 2D projections for `VADE_BRIGHT` (a) and `VADE_FAINT` (b), log density, top 1 % uncertainty removed. Dashed rectangles A-F and G-L are the regions zoomed in Figs. 5-6.*

![gdr4 p298 atlas bright](../../../assets/images/gdr4_p298_atlas_bright.png)
*Fig. 5 of DPACP-298, p. 11. Bright-model regions A-F with labelled sources coloured by class over the grey density of all sources. Region D shows the two RR Lyrae branches; region E shows how GDOR points sit on top of SOLARLIKE, the reason the supervised classifier misses them.*

## 8. CMD validation and $\gamma$ Doradus (Sect. 4.4)
Non-radial pulsators (asteroseismic targets) selected with rectangles in the bright 2D map (Table A.2), after the scan-angle filter, $\varpi/\sigma_\varpi > 5$, FAP < $10^{-3}$, dominant frequency more than 0.05 d$^{-1}$ from a spin harmonic, class frequency ranges (DSCT|SXPHE 5-25, BCEP 3-8, SPB and GDOR 0.7-3.2 d$^{-1}$) and $\lvert f_\mathrm{hyb} - f_\mathrm{LS}\rvert < 1/T$ with $T \simeq 2000$ d (p. 10).

> [!math]- Absolute magnitude and why parallax is an independent test
> $M_G = G + 5\log_{10}\varpi - 10 - A_G$ ($\varpi$ in mas) and $(BP-RP)_0 = (BP-RP) - E(BP-RP)$ from GSP-Phot.
> Derivation (my step): $M = m - 5\log_{10}(d/10\,\mathrm{pc})$ with $d = 1000/\varpi$ pc gives $M = m - 5\log_{10}(100/\varpi) = m + 5\log_{10}\varpi - 10$.
> Colour and extinction share information with the XP input, but the luminosity from parallax never entered the model. Since extinction only makes stars fainter, the luminosity ordering of classes holds even without $A_G$.

| Class | Purity P | Retrieved N | Labelled L | Recovered external | Page |
|---|---|---|---|---|---|
| DSCT\|SXPHE | 0.92 | 51 800 | 22 812 | 7105 of 9956 Hey & Aerts (2024) $\delta$ Sct (71 %) | 11 |
| SPB | 0.74 | 479 | 185 | | 11 |
| BCEP | 0.58 | 293 | 162 | 76 of 186 Fritzewski et al. (2025) (41 %) | 11 |
| GDOR\|SOLARLIKE | 0.86 | 59 474 | 25 928 | 3885 of 4931 Hey & Aerts g-mode (79 %) | 11, 13 |

Completeness against reference labels is limited by the rectangles: 52 % DSCT|SXPHE, 32 % BCEP, 23 % SPB. BCEP sits at $(BP-RP)_0 \in [-0.5,-0.3]$, about three magnitudes brighter than SPB at $[-0.3,-0.05]$.

**$\gamma$ Dor case** (p. 11): only 38 reference GDOR labels and 208 supervised best-class GDOR, "irreconcilable" with the known census. Cause: in the training set GDOR is outnumbered by SOLARLIKE by more than three orders of magnitude and they overlap in colour, amplitude and frequency, so a one-vs-rest classifier gives the majority label. Of 4931 Hey & Aerts g-mode pulsators in the parent sample, the classifier labels 21 GDOR, 3054 SOLARLIKE (62 %), 1560 unlabelled (32 %). Rectangles drawn without those stars capture 3885 (79 %; 84 % of the 4613 passing the frequency cuts). With $(BP-RP)_0 < 0.55$ (median GSP-Phot $T_\mathrm{eff}$ 6610 K): **54 906** candidates; of 5721 with TESS classification, 74.8 % g-mode, 6.3 % hybrid, 15.9 % rotational, 3.0 % binaries and $\delta$ Sct. Label-based selection with the same cuts: 33 562 sources containing 2878 of 4548 g-mode stars (63 %, vs 3837 or 84 % for the map), 26.6 % rotators and binaries (vs 18.9 %); 1291 map-recovered g-mode stars (1153 unlabelled) cannot be reached through labels.

![gdr4 p298 cmd pulsators](../../../assets/images/gdr4_p298_cmd_pulsators.png)
*Fig. 7 of DPACP-298, p. 13. CMD of pulsators selected by rectangles in the bright map. BCEP (brown) and SPB (blue) separate cleanly on the upper main sequence; DSCT|SXPHE (green) and GDOR|SOLARLIKE (purple) overlap on the lower main sequence. None of this luminosity information was a model input.*

## 9. Conclusions and outlook (Sect. 5)
Synchronised photometry and spectroscopy suffice for classes to organise without labels; disagreements follow physical axes; sub-class structure (RR modes) survives (p. 12). Proposed extensions: epoch XP spectra, per-CCD photometry, parallaxes (break luminosity degeneracies), excess noise (binarity), a magnitude-conditioned single model instead of the $G = 15$ split, a learned number of components, secondary sources, latent features for the supervised classifier, novelty detection in sparse regions.

## Using it
From Appendix F (p. 22), untested.

```sql
-- untested: bright-model map without the 1 % most uncertain projections (Listing F.2)
SELECT source_id, visualization_coordinate1, visualization_coordinate2
FROM gaiadr4.vari_unsupervised
WHERE model_name = 'VADE_BRIGHT'
  AND visualization_coordinate1_error*visualization_coordinate1_error
    + visualization_coordinate2_error*visualization_coordinate2_error < 13.31*13.31
```

```sql
-- untested: latent vectors with supervised best class for unseen sources (Listing F.3)
SELECT u.source_id, u.latent_coordinates, s.classifier_best_class_name
FROM gaiadr4.vari_unsupervised AS u
JOIN gaiadr4.vari_classifier_result AS s USING (source_id)
WHERE u.model_name = 'VADE_BRIGHT'
  AND s.classifier_name = 'Ovr' AND s.used_in_training = 'False'
  AND s.classifier_best_class_name IS NOT NULL
```

```python
# untested: nearest latent neighbours of a known planet host, same model only
import numpy as np
X = np.vstack(df_bright["latent_coordinates"].values)      # VADE_BRIGHT rows only
active = [j for j in range(18) if j not in (1, 5, 14)]       # drop inactive dims (bright)
X = X[:, active]
d = np.linalg.norm(X - X[idx_host], axis=1)
neighbours = df_bright.iloc[np.argsort(d)[1:101]]
```
Listing F.4 (the 59 474 $\gamma$ Dor query) joins `vari_unsupervised`, `spurious_signal`, `vari_classifier_feature` (`hybrid_frequency`, `ls_frequency`, `ls_frequency_fap_log10_g_fov`), `gaia_source` and `ap_xp` (`ag_gspphot`, `ebpminrp_gspphot`); see p. 22 for the rectangles.

## Comparison with DR3
The DR3 precursor (Huijse et al. 2025) was not an archive product. DR4 adds the RVS modality, a Gaussian-mixture prior (VaDE instead of a plain autoencoder), and covers all primary variables with enough epochs (doc p. 934).

## Caveats
- Never mix `VADE_BRIGHT` and `VADE_FAINT` coordinates (p. 5).
- Drop inactive dimensions (bright 1, 5, 14; faint 4, 12, 14, 17) (p. 5).
- 2D map preserves neighbourhoods, not distances; use the 18-D coordinates for distances (p. 5).
- `latent_coordinates_error` is latent resolution, not data quality (p. 4).
- No scan-angle filtering in the table: apply Table 1 (p. 5); 45 % of faint sources are flagged.
- Faint training set is brighter and higher-amplitude than the faint population (p. 3).
- Primary sources only; no astrometry input (p. 12).
- Purities from labelled sources are optimistic for unlabelled, fainter samples (p. 9).
- Folding frequencies near 12 d$^{-1}$ are sampling artefacts for many weakly periodic sources (p. 9).

## Thesis angle
- **Hosts and EP confusion.** 45 % of labelled EP sources fall among SOLARLIKE in latent space: the folded Gaia transit is often indistinguishable from spot modulation. For transit candidates, check activity in `vari_rotation_modulation` before trusting the dip ([[DPACP-305_Magnetic_Activity]]).
- **Analogue search.** Take latent neighbours (same model, active dims) of confirmed planet hosts or of `vari_planetary_transit` candidates with clean spurious statistics; compare with neighbours of known EBs to see how separable they are.
- **Control samples.** For an astrometric planet search, pick quiet stars that sit far from rotator and EB regions as controls for jitter studies.
- **Open:** does adding RVS in the bright model separate EP from SOLARLIKE better than the faint model? The paper's macro scores suggest the 2D projection loses EP recall in the bright regime.

## Points to remember
- 101 836 005 sources; bright 6 472 477, faint 95 363 528; split at median $G = 15$.
- Inputs: folded LC (at twice the hybrid period), $\Delta m\mid\Delta t$, BP/RP mean, RVS mean (bright), 3 log scalars.
- Stage 1: four 16-D autoencoders; Stage 2: VaDE, 18-D latent, $K = 50$ mixture.
- $\beta = 0.25$ bright, 0.2 faint: largest value within 1 % of minimum reconstruction error.
- Inactive latent dims: bright 1, 5, 14; faint 4, 12, 14, 17.
- Scan-angle filter flags 18.17 % bright, 44.96 % faint; same cuts as doc Table 15.11.
- Agreement with supervised classes on unseen sources: 97.4 % bright, 82.1 % faint.
- Latent and hand-made features are complementary (combined XGB best).
- $\gamma$ Dor: classifier finds 21 of 4931 known; map rectangles 79 %; 54 906 candidates.
- 51 800 $\delta$ Sct candidates at purity 0.92.
- RR Lyrae split by pulsation mode in both maps.

## Questions to check yourself
1. Why fold at twice the hybrid period?
2. Why is the $\Delta m\mid\Delta t$ encoder fully connected and not convolutional?
3. Write the VaDE loss and explain the role of $\beta$ and how it was chosen.
4. What does `latent_coordinates_error` measure?
5. Why two models, and what must you never do with them?
6. Which fields define the scan-angle filter and what fractions does it flag?
7. Why is the Table 2 test set a measure of separability rather than generalisation?
8. Why does the supervised classifier miss $\gamma$ Dor stars, and how does the map recover them?
9. Why is the CMD of Fig. 7 an independent validation?
10. Why are 45 % of EP sources placed among SOLARLIKE?

> [!example]- Answers
> 1. EB periodograms often return half the orbital period; folding at twice shows both eclipses (p. 3).
> 2. Each bin is a specific timescale and amplitude; translation invariance would discard that (p. 4).
> 3. $\mathcal L = \mathcal L_\mathrm{rec} + \beta\mathcal L_\mathrm{KL}$; small $\beta$ detail, large $\beta$ clustering; largest $\beta$ within 1 % of min validation reconstruction error (p. 5).
> 4. Latent resolution at the source position, not data quality (p. 4).
> 5. RVS availability and data quality change with magnitude; never compare or cluster across `model_name` (p. 5).
> 6. `phot_g_scanangle_sig24` and `astro_scanangle_sig35`; 18.17 % bright, 44.96 % faint (pp. 5-6).
> 7. Almost all test sources were also network training sources (p. 6).
> 8. GDOR is outnumbered by SOLARLIKE by more than 1000 in training and they overlap; map rectangles capture 79 % of Hey & Aerts g-mode stars (p. 11).
> 9. Luminosity from parallax was never a model input (p. 10).
> 10. A shallow narrow folded dip is poorly distinguished from quasi-periodic spot modulation at low S/N (p. 7).

## Linked References
- [[Unsupervised multimodal embeddings of Gaia DR4 variables, two-stage VaDE and the vari_unsupervised table]]
- [[Supervised, unsupervised, self-supervised and reinforcement learning, and anomaly detection]]
- [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]
- [[Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table]]
- [[DPACP-244_General_Variability_Detection]], [[DPACP-258_Supervised_Classification_of_Variable_Sources]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
