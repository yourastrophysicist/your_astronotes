---
layout: "default"
title: "Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class"
---
# Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class

Gaia DR4 replaces the DR3 Random Forest meta-classifier with 48 independent binary (one-versus-rest) XGBoost models trained on GPUs via H2O and applied to all ~278 million GVD `VARIABLE` sources. Each model uses 158 features (up from 28 in DR3) derived from G, GBP, and GRP epoch photometry, mean XP spectra, astrometry, and local environment, including a hybrid Generalised Lomb-Scargle (GLS) and Lafler-Kinman (LK) period search from 0.0004 to 25 $\mathrm{d}^{-1}$ (~1 h to 2500 d) that boosts eclipsing-binary period recovery by taking $\min(\mathrm{LK}(f), \mathrm{LK}(f/2))$ in the denominator.

Training uses an updated literature cross-match plus an unlabelled "anonymous" class (`OTHER`) in a positive-unlabelled learning setup so the classifiers see spurious scan-angle signals and out-of-distribution variables during training. Positive sets are capped at 100,000 instances per class/subclass and negative sets at 15,000 per class/subclass (plus 60,000 pre-GVD anonymous sources; `OTHER` itself trains on 100,000 post-GVD anonymous sources).

All 48 raw `prob_*` scores are published in `vari_classifier_result`, alongside selected period and Fourier features in `vari_classifier_feature`. Key archive usage rules:
- The primary key of `vari_classifier_result` is (`source_id`, `classifier_name`), taking up to four values: `Ovr`, `OvrCv`, `Multiclass`, and `MulticlassCv`. Always filter on `classifier_name`, and substitute `OvrCv` for rows where `used_in_training = true` to avoid optimistic memorisation bias on training stars.
- Because the 48 `Ovr` models are independent, their scores do not sum to 1, are not hierarchically constrained (a subclass can score higher than its parent), and can be overconfident (for AGN and RR, a raw score of 0.999 corresponds to ~99% purity).
- Over 81 million sources have at least one non-`OTHER` score > 0.5, and 26 million receive a unique `classifier_best_class_name` across 36 eligible classes (more than double DR3). When a source passes cuts for multiple classes, the rarest class (fewest total candidates) wins, except `L` and `S` which have lowest priority.
- Combining a target class score with an upper cut on `prob_other` cleanly removes scanning-law frequency spikes. Watch out for sky-distribution leakage in small classes (`GDOR` clusters near the Kepler field; `RS` avoids the Galactic plane).

![gdr4 p258 period recovery](../../assets/images/gdr4_p258_period_recovery.png)
*Fig. 2 of DPACP-258, p. 5. Gaia G GLS dominant period vs literature period for the periodic training set (73% recovery with GLS, +1.5 percentage points with hybrid GLS/LK refinement).*

## Source
- DPACP-258, p. 2-13

## See Also
- [[DPACP-258_Supervised_Classification_of_Variable_Sources]]
- [[Gaia DR4 variability detection with empirical p-values and the phot_variable_flag]]
- [[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]]
- [[Unsupervised multimodal embeddings of Gaia DR4 variables, two-stage VaDE and the vari_unsupervised table]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
