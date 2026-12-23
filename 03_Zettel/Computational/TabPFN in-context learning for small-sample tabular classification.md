---
layout: "default"
title: "TabPFN in-context learning for small-sample tabular classification"
---
# TabPFN in-context learning for small-sample tabular classification

A **Prior-Data Fitted Network (TabPFN)** (Hollmann et al. 2025) is a pre-trained transformer that performs tabular classification via **in-context learning** rather than iterative gradient-descent training on the target dataset. Given a labelled support set $\mathcal{S} = \{(x_i, y_i)\}_{i=1}^N$ and an unseen query vector $x^\ast$, TabPFN approximates the Bayesian posterior predictive distribution in a single forward pass:
$$P(y \mid x^*, \mathcal{S})$$

## Why it matters in astronomical catalogues
In imbalanced astronomical surveys, rare classes often have only a few hundred verified examples in 10-20 dimensions (for example, 483 double-mode RR Lyrae stars in the Full 17-feature Gaia DR4 training set, or rare exoplanet/compact-object candidates). Conventional supervised learners (trees, MLPs) tend to overfit small support sets and output poorly calibrated posteriors. Because TabPFN is meta-trained on a broad prior over synthetic small-sample tasks, it resists small-sample overfitting and returns well-calibrated probabilities suited to strict confidence gating.

## Usage in Gaia DR4 (MACCHININOS)
In [[DPACP-304_MACCHININOS]], TabPFN (32 estimators on GPU) serves as the **Specialist** stage downstream of a permissive Balanced Random Forest Gatekeeper ($\tau_{\mathrm{gate}} = 0.05$). Its support set of 483 (Full) or 958 (Light) rare pulsators is augmented with a synthetic false-alarm majority class so it learns to reject Gatekeeper false positives rather than defaulting to a rare label. With thresholds $\tau_{\mathrm{spec}}^\ast = 0.95$ (Full) and $0.99$ (Light), TabPFN removes 99.9% of Gatekeeper false positives (11,812 down to 7 in Full) while maintaining 93.4-94.2% rare-class recall (p. 5-8).

## Source
- DPACP-304, Sect. 3.3.2 (p. 5-6) and Sect. 4.1-4.3 (p. 7-8).

## See Also
- [[DPACP-304_MACCHININOS]]
- [[MACCHININOS funnel architecture for rare-class validation in Gaia DR4 RR Lyrae]]
- [[Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars]]
- [[Gaia_DR4_MOC]]
