---
layout: "default"
title: "Transiting exoplanet detection and TESS synergy in Gaia DR4 sparse photometry"
---
# Transiting exoplanet detection and TESS synergy in Gaia DR4 sparse photometry

Although Gaia's scanning law yields sparse, irregular photometry (~70 FoV transits per source over the 66-month DR4 baseline), its all-sky coverage, 2014-2020 temporal leverage, high angular resolution, and three simultaneous bands ($G, G_{\rm BP}, G_{\rm RP}$) make it a strong complement to dedicated transit missions like TESS (DPACP-256).

Because running Box-fitting Least Squares (BLS) on 2 billion stars is infeasible, Gaia DR4 uses a two-stage pipeline:
1. An XGBoost variability classifier pre-selects 7 185 transit-like sources.
2. `SparseBLS` searches normalized, jointly combined $G, G_{\rm BP}, G_{\rm RP}$ light curves over $P \in [0.5, 100]$ d ($\Delta f = 10^{-5}\,{\rm d}^{-1}$), assuming achromatic transits to triple the effective sampling. For new candidates ($G < 15$ mag), selection requires ${\rm S/N}_T = (d/\sigma_{\rm oot})\sqrt{N_{\rm it}} \ge 7$, at least 3 distinct $G$-band transit events with median deficit $> 5\sigma_G$, $\ge 10$ out-of-transit points, and visual vetting.

The published `gaiadr4.vari_planetary_transit` table contains **1 007 sources** (part of a 1 239-source analysis sample: 436 known-planet hosts, 355 previously reported TOIs/candidates, and 448 unmatched sources, of which **362** survive vetting). Representation of known planets peaks at **44-50%** for hot Jupiters ($R_p > 10\,R_\oplus$, $P = 1-4$ d), while remaining $< 10\%$ for small planets. While targeted recovery (using literature ephemerides) reaches 56.7% (75-85% for depths $> 5$ ppt), blind BLS recovers the exact period within 0.1% for only **~18%** of known hosts (~21% including $P/2, 2P$ aliases) because sparse sampling admits competing aliases.

Synergy with TESS is immediate: 155 of 358 inspected new candidates (> 40%) show repeated transit-like dimming in TESS apertures, with 52 matching Gaia's period within 0.1%. Moreover, Gaia epoch photometry extends TESS baselines back to 2014 for ephemeris refinement, while Gaia's high angular resolution and epoch RVs (`EPOCH_PARAMETERS_RVS_SINGLE`, recovering WASP-18 b at $12.2\sigma$) help rule out blended eclipsing binaries. Note that `num_in_transit` counts individual measurements across all three bands (not distinct transit events), and `vari_planetary_transit` periods lack formal uncertainties.

![gdr4 p256 period radius rep](../../assets/images/gdr4_p256_period_radius_rep.png)
*Fig. 5 of DPACP-256, p. 6. Representation fraction (%) of confirmed transiting planets in the period-radius plane.*

## Source
- DPACP-256, pp. 2-7, 10-12
- DPACP-292, pp. 32-33

## See Also
- [[Gaia_DR4_MOC]]
- [[DPACP-256_Transiting_Planets]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[Transit false positive vetting and blending validation]]
- [[Mid-transit time precision and ephemeris drift, why follow-up can miss a transit]]
