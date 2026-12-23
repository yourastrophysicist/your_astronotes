---
layout: "default"
title: "Two-phase pyUPMASK cluster membership and LOWESS CCD cleaning in Gaia DR4"
---
# Two-phase pyUPMASK cluster membership and LOWESS CCD cleaning in Gaia DR4

To build homogeneous Gaia DR4 membership lists for 3 336 open clusters, 131 globular clusters, and 50 new anti-centre clusters without tuning hyper-parameters by hand, DPACP-212 extends `pyUPMASK` with a BIC-based astrometric refinement (`phase_1`) and a model-free colour-colour photometric flag (`is_removed_lowess`) (DPACP-212, pp. 5-9).

## Algorithm
1. **`phase_0` (`probs_final_0`)**: Run 25 independent realisations resampling $(\mu_{\alpha^\ast}, \mu_\delta, \varpi)$ from Gaussian errors. Partition astrometric space with a Gaussian Mixture Model into $N_{\rm components} = N_{\rm input} // N_{\rm membs}$ groups ($N_{\rm membs} = 15$ for OCs, $10$ or $7$ for dense GCs) and iteratively reject groups that fail an orthographic sky-concentration spatial veto (p. 6).
2. **`phase_1` (`probs_final_1`)**: Fit multi-component GMMs to the `phase_0` survivors and select the component count by BIC. If $>1$ component is preferred, compute the normalised offset of each component centroid from the catalogued cluster across $(x, y, \mu_{\alpha^\ast}, \mu_\delta, \varpi)$:
   $$Z_x = \frac{x_{\rm centroid} - x_{\rm catalogued}}{s_x}, \qquad D = \left(\sum_x Z_x^2\right)^{1/2}$$
   Remove components with $D > 2$ (applied to centroids, not individual stars) to eliminate residual field stars or overlapping neighbouring clusters, then resume cleaning (p. 7).
3. **Jaccard diagnostic**: $J = \lvert M_0 \cap M_1\rvert / \lvert M_0 \cup M_1\rvert$ for $p > 0.5$. High $J \gtrsim 0.8$ indicates `phase_0` and `phase_1` agree; low $J$ warns of heavy contamination or a neighbour in `phase_0` (p. 8).
4. **LOWESS CCD cleaning (`is_removed_lowess`)**: Fit a LOWESS curve to $(G - G_{\rm RP})$ vs. $(G_{\rm BP} - G_{\rm RP})$ in overlapping 0.25 mag windows ($\ge 5$ stars/window) and iteratively flag stars $>5\sigma$ or $>0.5$ mag away. Being model-free, it preserves blue stragglers and white dwarfs (p. 7).

## Recommended cuts and caveats
- General use (retains astrometric members with `NaN` photometry): `probs_final_1 > 0.5` and `is_removed_lowess != True`.
- Strict photometry: `probs_final_1 > 0.5` and `is_removed_lowess = False`.
- **Caveats**: In crowded clusters (e.g. `IC_1311`), blending widens the CCD beyond formal errors and causes `is_removed_lowess` to flag genuine astrometric members; the spatial veto also loses reliability below ~30 candidate members (pp. 8-9).

## Source
- DPACP-212, Sect. 3, pp. 5-9

## See Also
- [[DPACP-212_Star_Clusters]]
- [[Open clusters]]
- [[Isochrones and isochrone fitting]]
- [[Gaia_DR4_MOC]]
