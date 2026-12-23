---
layout: "default"
title: "MACCHININOS funnel architecture for rare-class validation in Gaia DR4 RR Lyrae"
---
# MACCHININOS funnel architecture for rare-class validation in Gaia DR4 RR Lyrae

In large variability surveys, flat multi-class classifiers struggle when rare astrophysical subtypes represent less than 0.4% of the sample (such as double-mode `RRd` and anomalous `aRRd` RR Lyrae stars compared to `RRab` and `RRc`): a single global decision boundary couples precision and recall, forcing either low rare-class completeness or heavy false-positive contamination. MACCHININOS solves this downstream of the Gaia DR4 SOS Cep&RRL pipeline with a four-stage hierarchical Funnel Architecture trained on ~188,000 verified RRLs and 11,939 catalogued contaminants (ZTF short-period EBs, SOS Cepheids, SOS EBs):

1. **Anomaly Gate (Deep Autoencoder):** trained only on verified RRLs; sources with MSE reconstruction error $s(x) = \|x - g_\phi(f_\theta(x))\|_2^2$ above the 95th validation percentile exit as `ANOMALY`. This blocks ~91% of contaminants while keeping ~95% of genuine RRLs.
2. **Gatekeeper (Balanced Random Forest):** a binary macro-classifier estimating $P(\mathrm{Rare} \mid x)$ with a deliberately permissive threshold $\tau_{\mathrm{gate}} = 0.05$, achieving 100% rare-class recall while routing ~62-65% of ordinary RRab/RRc directly to the Generalist.
3. **Specialist (TabPFN):** a pre-trained Prior-Data Fitted Network using in-context learning on the small rare support set (483 Full / 958 Light examples, plus a synthetic false-alarm majority class). Candidates exceeding $\tau_{\mathrm{spec}}^\ast$ (0.95 Full, 0.99 Light) exit as `Confirmed_Rare`; lower-confidence candidates are not forced into a rare label but redirected via a rejection-fallback loop (`Rejected_by_Spec`) to the Generalist, removing 99.9% of Gatekeeper false positives.
4. **Generalist (XGBoost):** assigns majority labels (`RRab`, `RRc`) and flags predictions below $\tau_{\mathrm{gen}}$ as `UNCERTAIN` for human review.

To avoid imputing missing third-order Fourier terms (`phi31_g`, `r31_g`) at faint magnitudes ($G \gtrsim 18.5$) or for sinusoidal RRc stars, MACCHININOS runs two disjoint branches: Full (17 SOS features) and Light (13 features). Both reach precision = recall = 0.94 on rare subtypes (halving flat-classifier rare losses on Full), reject > 99.8% of contaminants overall, and confirm 29,828 RRLs after Period-Wesenheit validation for Gaia DR4 `vari_rrlyrae`.

![gdr4 p304 funnel](../../assets/images/gdr4_p304_funnel.png)
*Fig. 2 of DPACP-304, p. 5. MACCHININOS four-stage funnel flow with rejection-fallback routing.*

## Source
- DPACP-304, p. 3-11

## See Also
- [[DPACP-304_MACCHININOS]]
- [[DPACP-274_RR_Lyrae]]
- [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
