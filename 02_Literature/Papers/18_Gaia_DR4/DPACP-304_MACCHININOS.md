---
layout: "default"
title: "DPACP-304 MACCHININOS"
---
# DPACP-304 MACCHININOS

## Metadata
- Authors: L. Monti, A. Garofalo, G. Clementini, T. Murvaveva (Muraveva), and R. Molinaro.
- Title as printed: "Gaia Data Release 4: MACCHININOS: MAchine-learning Cascade Classification via HIerarchical Nested INference On variable Stars".
- Journal: A&A, Gaia DR4 special issue, manuscript no. output.
- Status as printed: A&A proofs, dated 25 November 2026 (placeholder received date "September 30, 20XX").
- PDF: DR4-DPACP-304-MACCHININOS.pdf
- Documentation chapter: [[10_Variability_Processing]]

> **Source check (2026-12-02, pass 2).** Read in full: Abstract, Sect. 1-6, Appendix A, and Appendix B (p. 1-15). All numbers, feature names, and metrics are taken directly from the PDF.

## Executive Summary
MACCHININOS is a hierarchical machine-learning cascade deployed downstream of the Gaia DR4 Specific Object Study (SOS) Cep&RRL pipeline to validate millions of RR Lyrae (RRL) candidates while preserving rare double-mode subtypes (RRd, aRRd59, and aRRd68, which make up $< 0.4\%$ of the full-feature training set; p. 1-2, 7). Its four-stage Funnel Architecture chains an unsupervised Deep Autoencoder anomaly gate, a permissive Balanced Random Forest Gatekeeper, a TabPFN in-context-learning Specialist, and an XGBoost Generalist with an explicit rejection-fallback loop, instantiated in two disjoint branches: Full (17 SOS features) and Light (13 features, dropping third-order Fourier terms without imputation; p. 4-6). On rare subtypes it achieves precision = recall = 0.94 ($F_1 = 0.938$ Full, $0.942$ Light), halving rare-class losses relative to flat baselines on the Full set while rejecting $> 99.8\%$ of contaminants. Processing all 7,258,025 DR4 SOS candidates takes under 2 minutes on 4 NVIDIA A100 GPUs (CINECA Leonardo) and delivers 29,828 Period-Wesenheit-validated RRLs (21,987 known, 7,841 new discoveries, and 16,215 recovered from DR3 `vari_classifier`) into `vari_rrlyrae` ([[DPACP-274_RR_Lyrae]]).

## 1. Introduction
RR Lyrae stars are primary distance indicators and tracers of old Galactic populations ([[Variable stars as standard candles]]). In Gaia DR4 (66 months, nearly double DR3's 34 months, adding $G_{\mathrm{RVS}}$ epoch photometry alongside $G$, $G_{\mathrm{BP}}$, $G_{\mathrm{RP}}$, and radial velocities), the SOS Cep&RRL candidate list reaches 7.26 million sources, far too large for uniform visual inspection (p. 1-2).

Validation effort is strongly skewed: fundamental-mode (RRab) and first-overtone (RRc) stars are abundant and occupy clean loci in period-amplitude and Fourier-parameter diagrams, whereas double-mode pulsators (RRd and anomalous aRRd59/aRRd68) represent a fraction of a percent of candidates. Under class priors spanning more than two orders of magnitude ([[Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars\|base-rate imbalance]]), a single flat classifier must trade completeness against purity through one global decision boundary. MACCHININOS solves this with a modular cascade (open-source at `https://github.com/LorenzoMonti/macchininos`) that separates anomaly filtering, rare-class recall, rare-class precision, and majority-class typing, while recording per-source stage tags so human visual inspection focuses only on genuinely ambiguous objects.

## 2. Data and Feature Engineering

### 2.1 Reference Training Dataset
The reference set combines two Gaia DR3 samples cross-matched into DR4 and re-characterised by the updated DR4 SOS Cep&RRL pipeline (p. 2-3):
1. Confirmed RRLs from DR3 `vari_rrlyrae` (Clementini et al. 2023).
2. ~30,000 additional RRLs from DR3 `vari_classifier` (Rimoldini et al. 2023) that had literature matches but were excluded from DR3 `vari_rrlyrae` due to DR3 period or classification discrepancies, now resolved by DR4's 66-month baseline.
3. Representative Blazhko-modulated RRLs (so amplitude/phase scatter is learned as genuine RRL behaviour rather than noise) and anomalous double-mode pulsators (`aRRd59` and `aRRd68`, Molnar et al. 2022).

Cleaning required $\lvert P_{\mathrm{Lit}} - P_{\mathrm{SOS}}\rvert \le 0.001$ d for literature-matched stars, Bailey-diagram ($A_G$ vs $P$) consistency for unmatched stars, and visual verification in $\phi_{21}$ and $\phi_{31}$ vs period (Fig. 1, p. 3). The final verified set contains **~188,000 RRLs** (**188,126** blacklisted at inference), spanning $G \approx 7.65$ to $21.83$ mag across bulge, disc, and halo.

### 2.2 Feature Extraction (Full 17 vs Light 13)
MACCHININOS uses tabular SOS Cep&RRL descriptors (MinMax-normalised) that mirror the astrophysical diagnostic planes without re-fitting light curves (p. 3-4):

| Feature name | Archive / Physical meaning | Full (17) | Light (13) |
| --- | --- | :---: | :---: |
| `Period` | Dominant primary period ($0.2 < P < 1$ d; released as `pf` or `p1_o` in `vari_rrlyrae`) | Yes | Yes |
| `phi_rise` | Phase extent of the $G$-band rising branch (minimum to maximum light) | Yes | Yes |
| `int_average_g`, `int_average_g_error` | Intensity-averaged $G$ magnitude $\langle G \rangle$ and uncertainty | Yes | Yes |
| `peak_to_peak_g`, `peak_to_peak_g_error` | $G$-band peak-to-peak amplitude $A_G$ and uncertainty | Yes | Yes |
| `r21_g`, `r21_g_error` | 2nd-to-1st harmonic Fourier amplitude ratio $R_{21}$ and error | Yes | Yes |
| `phi21_g`, `phi21_g_error` | 2nd-harmonic Fourier phase difference $\phi_{21}$ and error | Yes | Yes |
| `r31_g`, `r31_g_error` | 3rd-to-1st harmonic Fourier amplitude ratio $R_{31}$ and error | Yes | **No** |
| `phi31_g`, `phi31_g_error` | 3rd-harmonic Fourier phase difference $\phi_{31}$ and error | Yes | **No** |
| `num_clean_epochs_g` | Number of clean $G$-band photometric transits | Yes | Yes |
| `lc_quality_flag_g` | Light-curve quality flag from SOS Cep&RRL | Yes | Yes |
| `nhg1` | Number of harmonics used in the primary-period Fourier fit | Yes | Yes |

Multi-band colour information is deliberately held back from the ML features and applied downstream via [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry\|Period-Wesenheit relations]] (Sect. 5).

### 2.3 Contaminant Injection
To test and calibrate non-RRL rejection, **11,939 catalogued contaminants** (blacklisted at inference alongside the 188,126 training RRLs, total 200,065) were assembled from overlapping short-period classes (p. 4):
- **3,797** ZTF short-period variables ($P < 1$ d, mainly eclipsing binaries and periodic variables; Chen et al. 2020).
- **1,446** SOS Cepheids (first-overtone Classical and Anomalous Cepheids with $P < 1$ d; [[DPACP-275_Cepheids]]).
- **6,696** SOS eclipsing binaries (contact binaries mimicking sinusoidal RRc light curves; [[10_Variability_Processing]]).

## 3. Methodology: The Funnel Architecture
MACCHININOS replaces a single flat multi-class classifier with a sequential, routing-based Funnel Architecture instantiated in two disjoint branches (`PFull` on 17 features, `PBase`/Light on 13 features; p. 4-6).

### 3.1 Dual-Pipeline Strategy Without Imputation
Because Gaia's scanning law yields widely varying transit counts, faint or sinusoidal stars often lack significant 3rd-order Fourier coefficients ($\phi_{31}, R_{31}$). Rather than imputing missing features (which injects synthetic bias), MACCHININOS routes every source with complete 17-feature vectors to `PFull`, and applies `PBase` (Light, 13 features) strictly to sources missing those 4 terms. The two output catalogues are disjoint by construction.

![gdr4 p304 funnel](../../../assets/images/gdr4_p304_funnel.png)
*Fig. 2 of DPACP-304, p. 5. The MACCHININOS Funnel Architecture: Deep Autoencoder anomaly gate, Balanced Random Forest Gatekeeper, TabPFN rare-class Specialist with `Rejected_by_Spec` fallback loop, and XGBoost Generalist.*

### 3.2 Stage 1: Unsupervised Manifold Filter (Anomaly Gate)
Corrupted feature vectors or non-RRL contaminants push supervised classifiers into unsupported regions of feature space. MACCHININOS compares two unsupervised filters trained exclusively on verified RRLs: a [[Deep autoencoder reconstruction error as an unsupervised anomaly gate\|Deep Autoencoder (AE)]] (minimising reconstruction MSE $s(x) = \|x - g_\phi(f_\theta(x))\|_2^2$) and an Isolation Forest (IF). Model selection maximises contaminant recall $\mathrm{CR}(f)$ subject to at least 95% verified-RRL purity (Eq. 1, p. 5):
$$\hat{f} = \arg\max_{f \in \{\mathrm{AE}, \mathrm{IF}\}} \mathrm{CR}(f) \quad \text{subject to} \quad \mathrm{Purity}(f) \ge 0.95$$
The AE wins on both Full and Light branches (Appendix B). Its threshold $\tau_{\mathrm{filter}}$ is fixed at the 95th percentile of training reconstruction error; sources with $s(x) > \tau_{\mathrm{filter}}$ exit immediately as `ANOMALY`.

### 3.3 Stages 2-4: Gatekeeper, Specialist, and Generalist
1. **Gatekeeper (Balanced Random Forest, [[Random forests, bagging, random features, out-of-bag error and feature importance\|Random Forests]]):** binary classifier estimating $P(\mathrm{Rare} \mid x)$ (majority RRab/RRc vs merged minority `all rares` = RRd + aRRd59 + aRRd68) with per-tree class resampling. Uses an intentionally permissive threshold $\tau_{\mathrm{gate}} = 0.05$: if $P(\mathrm{Rare} \mid x) \ge 0.05$, the star goes to the Specialist; otherwise it exits directly to the Generalist (`Generalist_Direct`).
2. **Specialist ([[TabPFN in-context learning for small-sample tabular classification\|TabPFN]], Prior-Data Fitted Network; Hollmann et al. 2025):** operates on a tiny rare support set (**483** rare stars in Full, **958** in Light, vs $> 1.2 \times 10^5$ majority stars). TabPFN is a pre-trained in-context-learning transformer that approximates $P(y \mid x^\ast, \mathcal{S})$ in a single forward pass without iterative overfitting, producing well-calibrated posteriors. Its support set is augmented with a controlled sample of majority stars labelled as a synthetic false-alarm class so it explicitly learns the boundary against Gatekeeper false positives. Stars with $\max_k P(y = k \mid x^\ast, \mathcal{S}) \ge \tau_{\mathrm{spec}}$ exit as `Confirmed_Rare`; uncertain stars fall back (`Rejected_by_Spec`) to the Generalist.
3. **Generalist (XGBoost):** trained on the abundant majority subspace (RRab, RRc). Classifies both `Generalist_Direct` and `Rejected_by_Spec` streams (preserving the stage tag for downstream auditing). Predictions below $\tau_{\mathrm{gen}}$ are flagged `UNCERTAIN` for human inspection.

> [!math]- Derivation: Why a Gatekeeper-Specialist cascade beats a flat classifier at rare prior $\pi < 0.004$
> For a single binary classifier with true-positive rate (recall) $R$, false-positive rate $\mathrm{FPR}$, and rare-class prior $\pi$, Bayes' theorem gives the precision (positive predictive value; my step, see [[Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars]]):
> $$P = \frac{\pi R}{\pi R + (1 - \pi)\,\mathrm{FPR}}$$
> When $\pi = 0.0039$ (Full training set: 483 rare out of ~125,000 stars), even a modest $\mathrm{FPR} = 0.02$ at $R = 0.94$ drags precision down to $P = \frac{0.0039 \times 0.94}{0.0039 \times 0.94 + 0.9961 \times 0.02} \approx 0.155$. Raising a single threshold to drive $\mathrm{FPR}$ below $2 \times 10^{-4}$ sharply cuts $R$.
>
> In the two-stage funnel, the Gatekeeper sets $\tau_{\mathrm{gate}} = 0.05$ to lock $R_{\mathrm{gate}} = 1.00$ while passing $\mathrm{FPR}_{\mathrm{gate}} \approx 0.379$ (Table 2, p. 8). This raises the effective rare prior entering the Specialist to $\pi' \approx \pi / (\pi + 0.379) \approx 0.010$. The Specialist (TabPFN, trained with synthetic false alarms) then achieves $\mathrm{FPR}_{\mathrm{spec}} = 7/11{,}812 = 5.9 \times 10^{-4}$ while keeping $R_{\mathrm{spec}} = 113/121 = 0.934$, giving combined $\mathrm{FPR}_{\mathrm{tot}} = \mathrm{FPR}_{\mathrm{gate}}\,\mathrm{FPR}_{\mathrm{spec}} = 2.2 \times 10^{-4}$ and $P = 113/120 = 0.942$ (my step, numbers from Table 2, p. 8).

### 3.5 Output States (Table 1, p. 7)
| Status | Stage Tag | Label | Interpretation |
| --- | --- | --- | --- |
| `ANOMALY` | Filter | None | Instrumental artifact, corrupted vector, or non-RRL contaminant |
| `OK` | `Generalist_Direct` | Majority (RRab/RRc) | Confidently classified majority-class RRL |
| `OK` | `Confirmed_Rare` | Rare (RRd) | Specialist-confirmed double-mode / anomalous double-mode pulsator |
| `OK` | `Rejected_by_Spec` | Majority (RRab/RRc) | Ambiguous rare candidate returned to Generalist |
| `UNCERTAIN` | Any | Any | Below $\tau_{\mathrm{gen}}$; flagged for manual visual inspection |

## 4. Experimental Validation and Metrics

### 4.1 Baseline Comparison (80/20 Stratified Split, Sect. 4.1-4.2)
MACCHININOS is compared row-for-row against four flat classifiers (RF, BRF, XGBoost with balanced weights, and an MLP with hidden layers `(64, 32)` ReLU) on verified RRLs (p. 6-8):

| Model | Full (17 feat., 0.39% rare) Default $P / R$ | Light (13 feat., 0.68% rare) Default $P / R$ | Notes on rare-class (`all rares`) performance |
| --- | --- | --- | --- |
| Random Forest (100 trees) | $P = 1.00,\; R = 0.63$ (AP = 0.89) | $P = 1.00,\; R = 0.75$ (AP = 0.97) | Misses ~1/3 of rare pulsators at default argmax |
| Balanced RF (100 trees) | $P = 0.14,\; R \approx 0.90$ (AP = 0.78) | $P = 0.48,\; R \approx 0.90$ (AP = 0.90) | Unacceptable false-positive rate |
| XGBoost (100 trees, balanced) | $P = 0.70,\; R = 0.89$ (AP = 0.91) | $P = 0.82,\; R = 0.96$ (AP = 0.97) | Best flat baseline at optimal $F_1$: misses 17/121 (Full) |
| MLP (64, 32, ReLU) | $P = 0.93,\; R = 0.83$ (AP = 0.91) | $P = 0.99,\; R = 0.84$ (AP = 0.95) | Best flat default balance, still lower recall |
| **MACCHININOS Funnel** | **$P = 0.94,\; R = 0.94$** ($F_1 = 0.938$) | **$P = 0.94,\; R = 0.94$** ($F_1 = 0.942$) | Misses only 8/121 (Full, halves XGBoost losses); 99.9% RRab/RRc recall |

- **Specialist threshold asymmetry (Sect. 4.2, Fig. 4, p. 7-9):** recall stays nearly flat across $\tau_{\mathrm{spec}}$ (locked by $\tau_{\mathrm{gate}} = 0.05$), while precision rises monotonically. Full hits $P = R = 0.94$ at $\tau_{\mathrm{spec}}^\ast = 0.95$, whereas Light requires $\tau_{\mathrm{spec}}^\ast = 0.99$ (between 0.95 and 0.99, Light precision jumps from 0.64 to 0.94 because it lacks $\phi_{31}, R_{31}$).

![gdr4 p304 pr curves](../../../assets/images/gdr4_p304_pr_curves.png)
*Fig. 3 of DPACP-304, p. 8. Precision-recall curves on the `all rares` class for four flat classifiers vs the MACCHININOS funnel on Full (a) and Light (b). Stars mark the adopted funnel operating points ($\tau_{\mathrm{spec}}^\ast = 0.95$ Full, $0.99$ Light); the hierarchical gain is largest on the more severely imbalanced Full set.*

### 4.2 Per-Stage Cascade and Contaminant Rejection (Tables 2 & 3, p. 8-9)
- **Held-out test set (Table 2, p. 8):** Full test set = 31,298 (121 rare); Light test set = 35,333 (240 rare). Gatekeeper achieves 100% rare recall (121/121 Full, 240/240 Light) while sending 62.1% (Full) and 64.8% (Light) of ordinary stars directly to the Generalist. Specialist removes **99.9%** of Gatekeeper false positives (11,812 down to 7 in Full; 12,340 down to 14 in Light), confirming 113/121 (93.4%) and 226/240 (94.2%) rares. Generalist attains $F_1 = 1.00$ (RRab/RRc Full) and $0.99/1.00$ (Light).
- **Contaminant rejection (Table 3, p. 9, evaluated at $\tau_{\mathrm{spec}} = 0.90$):**
  - Full (1,328 contaminants): AE blocks 1,212 (91.3%); of 116 passing AE, 58 go to Generalist and 58 to Specialist (58/58 rejected); overall rejection = **100.0%** (1,328/1,328; note the table counts Generalist-absorbed contaminants differently from Specialist false positives, check Table 3 p. 9).
  - Light (4,622 contaminants): AE blocks 4,185 (90.5%); 237/244 Specialist-routed contaminants rejected, 7 (0.2%) survive; overall rejection = **99.8%** (4,615/4,622).

### 4.3 End-to-End Gaia DR4 Source Accounting (Table 4, p. 9)
| Pipeline Stage | Full Branch (17 features) | Light Branch (13 features) |
| --- | ---: | ---: |
| Input SOS DR4 catalog | 7,258,025 | 7,258,025 |
| Blacklisted (188,126 train + 11,939 contam.) | 200,065 (2.8%) | 200,065 (2.8%) |
| NaN-filtered (missing required features) | 6,939,587 (98.3% of 7.06M) | 6,153,304 (87.2% of 7.06M) |
| Already classified by Full (skipped by Light) | - | 118,373 (1.7%) |
| Valid entering Autoencoder | **118,373** (1.7%) | **786,283** (11.1%; 7.6x expansion) |
| AE `ANOMALY` rejected | 95,529 (80.7%) | 774,486 (98.5%) |
| Pass AE (enter Funnel) | **22,844** (19.3%) | **11,797** (1.5%) |
| Gatekeeper $\to$ Direct to Generalist / To Specialist | 10,834 (47.4%) / 12,010 (52.6%) | 2,830 (24.0%) / 8,967 (76.0%) |
| Specialist $\to$ `Confirmed_Rare` / Fallback | 126 (1.0%) / 11,884 (99.0%) | 164 (1.8%) / 8,803 (98.2%) |
| Raw Funnel Output (34,641 total): RRab / RRc / RRd | 18,606 (81.4%) / 4,112 (18.0%) / 126 (0.6%) | 6,528 (55.3%) / 5,105 (43.3%) / 164 (1.4%) |

## 5. Astrophysical Validation and Discussion
The 34,641 raw MACCHININOS candidates were filtered through all-sky, LMC, and SMC [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry\|Period-Wesenheit (PW) relations]] ([[DPACP-274_RR_Lyrae]]), removing 4,813 colour contaminants and leaving **29,828 confirmed RRLs** (**22,756 Full**, **7,072 Light**) published in DR4 `vari_rrlyrae` (p. 9-11):
- **Magnitude and subtype complementarity (Fig. 5, p. 10):** Full dominates bright/intermediate stars ($G \lesssim 18.5$) and asymmetric sawtooth RRab stars (81.4% of raw Full output) that have well-measured 3rd-order harmonics. Light extends into the faint halo/disc/bulge ($G \gtrsim 18.5$) and recovers sinusoidal RRc stars (43.3% of raw Light output vs 18.0% in Full) whose $\phi_{31}, R_{31}$ are missing.
- **Agreement with SOS Cep&RRL labels (Fig. 6, p. 10, 12):**
  - Full: 99.7% RRab (18,525), 99.8% RRc (4,074), 95.3% RRd (41/43), 100.0% aRRd59 (19/19), 97.4% aRRd68 (38/39).
  - Light: 99.7% RRab (3,654), 99.6% RRc (3,257), 98.3% RRd (59/60), 100.0% aRRd59 (24/24), 100.0% aRRd68 (53/53).
  - Total discrepancies across all 29,828 stars: only **84** (0.28%; 56 with literature matches).
- **Literature and DR3 recovery (p. 10):** 21,987 (73.7%: 17,719 Full, 4,268 Light) match known literature RRLs, and **7,841 (26.3%: 5,037 Full, 2,804 Light) are potential new discoveries**. Of the 21,987 known stars, only 5,772 (4,627 Full, 1,145 Light) were in DR3 `vari_rrlyrae`, while **16,215** (13,092 Full, 3,123 Light) were in DR3 `vari_classifier` but missed DR3 `vari_rrlyrae`.
- **Diagnostic pulsation planes (Fig. 7, p. 11-12):** both Full and Light outputs follow the empirical Bailey ($A_G$ vs $P$) and $\phi_{21}$ vs $P$ loci cleanly.

![gdr4 p304 bailey full light](../../../assets/images/gdr4_p304_bailey_full_light.png)
*Fig. 7 of DPACP-304, p. 12. Diagnostic pulsation planes for the 29,828 confirmed RRLs comparing Full (orange) and Light (blue): Bailey diagram $A_G$ vs Period (left), $\phi_{21}$ vs Period (middle), and $\phi_{31}$ vs Period (right, Full only). Notice how Light fills in the short-period sinusoidal RRc locus.*

## Appendices: HPC Deployment and Anomaly Filter Selection

### Appendix A: Computational Scalability on CINECA Leonardo (p. 13-14)
- **Hardware:** single node with 4 NVIDIA A100 GPUs, 32 CPU cores (8 per worker), 123 GB RAM; SLURM job with 4 independent Python workers sharding 13 streaming CSV chunks of 600,000 rows (`k mod 4 = w`, zero inter-process communication, explicit `gc` cleanup).
- **Backends:** TensorFlow/Keras AE on GPU (`batch_size=4096`, ~147 micro-batches/chunk); Joblib Balanced RF and XGBoost on 8 CPU cores; TabPFN (32 estimators) on GPU.
- **Performance (Table A.1, p. 14):**
  - Full (17 features): **1.6 min** wall-clock ($4.5 \times 10^6\;\mathrm{src\,min^{-1}}$).
  - Light (13 features): **1.8 min** wall-clock ($4.0 \times 10^6\;\mathrm{src\,min^{-1}}$).
  - Pipeline is I/O-bound (CSV reading and NaN filtering dominate), so the 6.6x larger Light AE load adds only +0.2 min.

### Appendix B: Autoencoder vs Isolation Forest (p. 14-15)
Evaluating on verified RRLs vs catalogued contaminants (Fig. B.1, p. 15):
- **Text values (p. 14):** AE attains AUC = **0.977** (Full, FPR = 0.051, TPR = 0.915, AP = 0.695, $\tau_{\mathrm{full}} = 3.46 \times 10^{-5}$) and AUC = **0.974** (Light, FPR = 0.051, TPR = 0.907, AP = 0.769, $\tau_{\mathrm{light}} = 3.04 \times 10^{-5}$). Isolation Forest reaches AUC = 0.939 (Full, FPR = 0.010, TPR = 0.212, AP = 0.116) and AUC = 0.943 (Light, FPR = 0.010, TPR = 0.178, AP = 0.266).
- **Proof discrepancy note:** the plotted legend in Fig. B.1 (p. 15) shows slightly different AE numbers (`AUC = 0.967`, `thr = 4.7e-05` for Full; `AUC = 0.973`, `thr = 4.0e-05` for Light; check p. 14 vs Fig. B.1 p. 15). In both versions, AE beats IF decisively because contaminants share path-length density with RRLs in Fourier space but fail manifold reconstruction.

![gdr4 p304 ae vs if](../../../assets/images/gdr4_p304_ae_vs_if.png)
*Fig. B.1 of DPACP-304, p. 15. Anomaly filter selection comparing Deep Autoencoder (solid blue) vs Isolation Forest (dashed orange) ROC curves (top) and AE reconstruction MSE distributions for verified RRLs (green) vs contaminants (red) with threshold $\tau$ (bottom).*

## Comparison with Gaia DR3
- DR3 RRL validation relied heavily on manual visual inspection of light curves and diagnostic planes (Clementini et al. 2023).
- DR4 adds MACCHININOS as an automated, reproducible validation layer downstream of SOS Cep&RRL, recovering **16,215** known RRLs that were in DR3 `vari_classifier` but missed DR3 `vari_rrlyrae`, plus **7,841** new RRL candidates and systematic coverage of newly added Blazhko and anomalous double-mode (`aRRd59`, `aRRd68`) subtypes (p. 2, 10).

## Using It
The confirmed RRLs validated by MACCHININOS are released inside `gaiadr4.vari_rrlyrae` ([[DPACP-274_RR_Lyrae]]), while the open-source pipeline and trained models are distributed at `https://github.com/LorenzoMonti/macchininos`. Example ADQL query inspecting the exact SOS Fourier features used by the Full vs Light branches in `vari_rrlyrae` (untested):

```sql
-- untested
SELECT
    source_id, pf, p1_o,
    int_average_g, int_average_g_error,
    peak_to_peak_g, peak_to_peak_g_error,
    r21_g, phi21_g, r31_g, phi31_g,
    num_clean_epochs_g
FROM gaiadr4.vari_rrlyrae
WHERE r21_g IS NOT NULL
  AND phi21_g IS NOT NULL
  AND (r31_g IS NULL OR phi31_g IS NULL)  -- Light-branch regime (missing 3rd harmonic)
  AND int_average_g > 18.5
```

## Caveats and Known Limitations
- **Optimistic benchmark operating points:** $\tau_{\mathrm{spec}}^\ast$ and the flat-baseline $F_1$-optimal thresholds were chosen on the held-out test set (symmetric comparison, but absolute scores are slightly optimistic; p. 7).
- **Merged rare classes:** `RRd`, `aRRd59`, and `aRRd68` are merged into a single `all rares` / `RRd` label because individual training counts are too small (483 Full / 958 Light combined).
- **Downstream tabular dependency:** MACCHININOS cannot resample raw epoch photometry to synthesise extra rare training examples, and still relies on external Period-Wesenheit colour validation (which removed 4,813 of the 34,641 raw outputs; p. 9-11).
- **Minor cross-paper count difference:** both [[DPACP-274_RR_Lyrae]] and DPACP-304 report 29,828 confirmed MACCHININOS RRLs, but DPACP-274 splits them as 23,063 known + 6,765 new (plus 11,327 from an Ultra-light variant) whereas DPACP-304 reports 21,987 literature + 7,841 new (different cross-match lists; check [[DPACP-274_RR_Lyrae]] p. 7 vs DPACP-304 p. 10).
- **Minor proof discrepancy in Appendix B:** p. 14 text reports AE AUC 0.977/0.974 and $\tau = 3.46\times 10^{-5} / 3.04\times 10^{-5}$, while Fig. B.1 (p. 15) legends print 0.967/0.973 and $4.7\times 10^{-5} / 4.0\times 10^{-5}$ (check p. 14-15).

## Thesis Angle
For an exoplanet or astrometry thesis, MACCHININOS is a directly reusable machine-learning architecture:
- **Extreme class-imbalance vetting:** astrometric exoplanets (`nss_two_body_orbit` / `nss_masses`, [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]) and transiting planets ([[DPACP-256_Transiting_Planets]]) sit at $< 0.1\%$ priors amidst eclipsing binaries and scan-angle false positives, the exact regime where a flat classifier collapses and a Gatekeeper (high recall) + TabPFN Specialist (small-sample calibrated precision) + rejection-fallback cascade excels.
- **No-imputation disjoint branches:** splitting sources by feature availability (e.g. astrometry-only vs astrometry+RV, or full vs partial Fourier descriptors) avoids imputation bias while preserving faint-end completeness.
- **Unsupervised anomaly pre-filtering:** training an autoencoder on verified inliers flags out-of-manifold instrumental artifacts before supervised classification.

## Points to Remember
- MACCHININOS validates Gaia DR4 SOS Cep&RRL candidates downstream without re-fitting light curves, preserving rare double-mode subtypes (`RRd`, `aRRd59`, `aRRd68`, $< 0.4\%$ prior).
- Two disjoint branches avoid feature imputation: Full (17 SOS features) for bright/sawtooth RRab ($G \lesssim 18.5$) and Light (13 features, dropping `r31_g`, `phi31_g` and errors) for faint ($G \gtrsim 18.5$) and sinusoidal RRc stars.
- Stage 1 (Deep Autoencoder) trained only on verified RRLs rejects ~91% of contaminants (vs ~18-21% for Isolation Forest) while retaining ~95% of genuine RRLs ($\tau_{\mathrm{filter}}$ at 95th percentile).
- Stage 2 (Balanced RF Gatekeeper, $\tau_{\mathrm{gate}} = 0.05$) locks 100% rare-class recall while routing 62-65% of ordinary stars straight to the Generalist.
- Stage 3 (TabPFN Specialist, trained with a synthetic false-alarm class) removes 99.9% of Gatekeeper false positives ($\tau_{\mathrm{spec}}^\ast = 0.95$ Full, $0.99$ Light), sending uncertain stars back via `Rejected_by_Spec`.
- Stage 4 (XGBoost Generalist) classifies RRab/RRc with 99.9% recall and flags low-confidence objects `UNCERTAIN` for human inspection.
- On the Full test set, MACCHININOS reaches $P = R = 0.94$ ($F_1 = 0.938$), halving rare-class misses (8/121) compared to the best tuned flat baseline (XGBoost, 17/121).
- Overall contaminant rejection exceeds 99.8% (100% Full, 99.8% Light).
- Full DR4 inference on 7,258,025 candidates finishes in 1.6 min (Full) and 1.8 min (Light) on 4 NVIDIA A100 GPUs (I/O-bound).
- After Period-Wesenheit filtering, 29,828 confirmed RRLs enter `vari_rrlyrae` (21,987 known, 7,841 new, 16,215 rescued from DR3 `vari_classifier`), agreeing with SOS labels at $> 99.6\%$ (RRab/RRc) and 95-100% (RRd/aRRd).

## Questions to Check Yourself
1. Why do flat multi-class classifiers struggle when a rare subtype makes up $< 0.4\%$ of the training set?
2. How does the Gatekeeper-Specialist pair decouple recall from precision, and what is the role of the `Rejected_by_Spec` fallback loop?
3. Why was TabPFN chosen for the Specialist instead of another tree-based model, and why is a synthetic false-alarm class added to its support set?
4. Why does MACCHININOS run two disjoint pipelines (Full 17 features and Light 13 features) instead of imputing missing third-order Fourier terms?
5. Why did the Deep Autoencoder beat Isolation Forest so strongly at the anomaly gate (~91% vs ~18-21% contaminant recall)?
6. Why does the Light model require a stricter Specialist threshold ($\tau_{\mathrm{spec}}^\ast = 0.99$ vs $0.95$) than the Full model?
7. Why does the Light model recover a much higher fraction of RRc stars (43.3%) than the Full model (18.0%)?
8. Why does the Light model take nearly the same wall-clock time as the Full model (1.8 vs 1.6 min) despite sending 6.6x more stars to the Autoencoder?

> [!example]- Answers
> 1. Under a $< 0.4\%$ prior, a single decision boundary couples precision and recall: even a 2% false-positive rate on majority classes floods the rare class with false alarms, while tightening the threshold destroys recall (p. 2, 7).
> 2. The Gatekeeper ($\tau_{\mathrm{gate}} = 0.05$) locks 100% rare recall by casting a wide net, while the Specialist restores 94% precision by filtering 99.9% of Gatekeeper false positives. `Rejected_by_Spec` redirects uncertain candidates to the Generalist instead of forcing them into a rare label (p. 5-6, 8).
> 3. With only 483 (Full) or 958 (Light) rare examples in 13-17 dimensions, standard learners overfit and give poorly calibrated posteriors; TabPFN performs single-pass in-context learning resistant to small-sample overfitting. The synthetic false-alarm majority class teaches it to reject misrouted majority stars (p. 5-6).
> 4. Imputing missing $\phi_{31}, R_{31}$ injects synthetic bias; disjoint feature-complete branches guarantee no duplicate classifications and preserve faint/sinusoidal completeness cleanly (p. 4).
> 5. Contaminants (short-period EBs and Cepheids) overlap the RRL manifold in path-length density (fooling IF at `contamination=0.01`), but violate the nonlinear feature correlations learned by the Autoencoder, producing high reconstruction MSE (Appendix B, p. 14-15).
> 6. Without the four 3rd-order Fourier terms ($\phi_{31}, R_{31}$ and errors), the Specialist has less discriminating power and needs a stricter confidence gate ($\tau_{\mathrm{spec}} = 0.99$) to reach $P = 0.94$ (p. 8).
> 7. RRc light curves are nearly sinusoidal, so their 3rd-order Fourier harmonics are often insignificant or absent; Full drops them as NaN-incomplete, whereas Light classifies them from 2nd-order terms ($\phi_{21}, R_{21}$; p. 10).
> 8. Inference is I/O-bound: reading, parsing, and NaN-filtering all 7.26M CSV rows dominates wall-clock time, while GPU batching (`batch_size=4096`) absorbs the extra AE work in +0.2 min (Appendix A.2, p. 13-14).

## Linked References
- [[MACCHININOS funnel architecture for rare-class validation in Gaia DR4 RR Lyrae]]
- [[TabPFN in-context learning for small-sample tabular classification]]
- [[Deep autoencoder reconstruction error as an unsupervised anomaly gate]]
- [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry]]
- [[Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars]]
- [[Random forests, bagging, random features, out-of-bag error and feature importance]]
- [[Variable stars as standard candles]]
- [[DPACP-274_RR_Lyrae]]
- [[DPACP-275_Cepheids]]
- [[DPACP-258_Supervised_Classification_of_Variable_Sources]]
- [[DPACP-256_Transiting_Planets]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
