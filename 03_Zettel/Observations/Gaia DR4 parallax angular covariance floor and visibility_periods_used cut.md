---
layout: "default"
title: "Gaia DR4 parallax angular covariance floor and visibility_periods_used cut"
---
# Gaia DR4 parallax angular covariance floor and visibility_periods_used cut

When averaging Gaia DR4 parallaxes over many stars in a compact sky region (a star cluster or a nearby galaxy), formal random uncertainties shrink as $1/\sqrt{N}$, but spatially correlated parallax systematics act as a common offset that does not average down. This angular covariance $V(\theta) = \langle \Delta\varpi_i \Delta\varpi_j \rangle$ sets an irreducible accuracy floor that depends on ecliptic latitude $\beta$ and magnitude $G$.

## Key numbers in Gaia DR4
- **Bias subtraction is mandatory**: Always apply $\varpi_{\rm corr} = \varpi - Z$ using `tentative_parallax_bias` in `gaia_source`. Without it, the median Large Magellanic Cloud (LMC) parallax is $-34\,\mu$as instead of $+21.5\,\mu$as (DPACP-294, pp. 4-5).
- **LMC systematic floor**: Dropped ~7x from ~7 $\mu$as in DR3 to **~1 $\mu$as** (~5% at 50 kpc) in DR4 at $\beta \simeq -84^\circ$, even with 6.24 million stars (DPACP-294, p. 16). Small-scale ($\sim 1^\circ$) chequerboard fluctuations still have RMS $\simeq 3\,\mu$as at $G = 19$ in the LMC, and exceed $10\,\mu$as for $G > 19$ at $\lvert\beta\rvert < 45^\circ$ (p. 5).
- **Open cluster error underestimation**: Comparing formal random MLE mean parallax errors against Lindegren et al. (2026) full covariance propagation shows that formal errors underestimate total cluster parallax uncertainty by **1.6x** at $\lvert\beta\rvert > 45^\circ$ and **2.2x** at $\lvert\beta\rvert < 45^\circ$ (DPACP-212, p. 10).

## Role and limits of `visibility_periods_used > 42`
A visibility period is a group of observations separated by $\ge 4$ days. Requiring `visibility_periods_used > 42` in the LMC removes ~12% of stars, averages over many scan directions, weakens the chequerboard pattern, and stabilises median $\varpi_{\rm corr}$ across $G < 20$ bins to ~1 $\mu$as (DPACP-294, pp. 5-6). However:
1. It leaves the angular covariance $V(\theta)$ unchanged within uncertainties (p. 22, Fig. C.1).
2. It is **sky-specific** and cannot be used globally: virtually no stars have `visibility_periods_used > 42` at $\lvert\beta\rvert < 35^\circ$ (p. 6).

![gdr4 p294 vpu stability](../../assets/images/gdr4_p294_vpu_stability.png)
*Fig. 3 of DPACP-294, p. 6. Median $\varpi_{\rm corr}$ vs. `NVPU` in $G$-magnitude bins: convergence to ~1 $\mu$as scatter above `NVPU = 42`.*

## Source
- DPACP-294, pp. 4-7, 16, 21-22
- DPACP-212, p. 10

## See Also
- [[DPACP-294_Geometry_of_the_LMC]]
- [[DPACP-212_Star_Clusters]]
- [[Annual stellar parallax]]
- [[Gaia_DR4_MOC]]
