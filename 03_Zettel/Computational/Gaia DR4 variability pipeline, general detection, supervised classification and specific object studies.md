---
layout: "default"
title: "Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies"
---
# Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies

The CU7 variability pipeline in Gaia DR4 processes ~2.0 billion sources with at least 5 finite $G$-band field-of-view transits over 66 months, scaling up from 14.2 million variables in DR3 to **281.1 million `VARIABLE`** and **110.8 million `POSSIBLE`** sources (46.5 million with a best class). Its architecture has four stages:

1. **Global pre-processing (15.2):** converts OBMT to BJD(TCB) $- 2\,455\,197.5$ d, recomputes FoV $G$ photometry from per-CCD data to drop outliers, and chains cleaning operators (removing row-5 AF2 points at $\mathrm{AC}>1200$, NaNs/zeros, double detections within 105 min, and saturated/hot-column BP/RP transits).
2. **General Variability Detection (GVD, 15.3):** replaces DR3's fixed 25% cut with two supervised classifiers trained on empirically calibrated $p$-values, one for photometric Primary sources and one for Secondary sources. Outputs `vari_gvd_classifier_feature` (~392M sources with `gvd_probability > 0.045`; `VARIABLE` at $\ge 0.5$, `POSSIBLE` at $0.045 < p < 0.5$), supplemented by ~13M Special Variability Detection (SVD) sources.
3. **Supervised and unsupervised classification (15.4 to 15.5):** ~278M GVD variables get scores for 48 classes in `vari_classifier_result` (~26M get a unique best class). Separately, `vari_unsupervised` embeds 101.8M primary variables ($\ge 40$ transits) into an 18-dimensional Variational Deep Embedding (VaDE) latent space via two incompatible models (`VADE_BRIGHT` at $G \le 15$, `VADE_FAINT` at $G > 15$).
4. **Specific Object Studies (SOS, 15.6 to 15.18):** 13 dedicated astrophysical pipelines (`vari_agn`, `vari_cepheid`, `vari_compact_companion`, `vari_eclipsing_binary`, `vari_long_period_variable`, `vari_microlensing`, `vari_planetary_transit`, `vari_pms_oscillator`, `vari_rrlyrae`, `vari_short_timescale`, `vari_rotation_modulation`, `vari_flaring_star`, and new `vari_yso`), with `vari_microlensing` using `epoch_astrometry` for the first time.

![gdr4 doc10 vari pipeline](../../assets/images/gdr4_doc10_vari_pipeline.png)
*Fig. 15.1 of the DR4 documentation, p. 909. Gaia DR4 variability processing pipeline and its published archive tables (yellow boxes).*

## Source
- Gaia DR4 documentation, release 1.0: sections 15.1 to 15.5 (doc p. 905 to doc p. 935).

## See Also
- [[10_Variability_Processing]]
- [[Planetary transit detection in sparse Gaia photometry and the vari_planetary_transit table]]
- [[Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table]]
- [[Gaia_DR4_MOC]]
