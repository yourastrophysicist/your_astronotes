---
layout: "default"
title: "High-accuracy nearby-star astrometry and light-travel-time false positives in Gaia DR4"
---
# High-accuracy nearby-star astrometry and light-travel-time false positives in Gaia DR4

Within 10 pc of the Sun, Gaia DR4 individual-CCD `epoch_astrometry` reaches extreme kinematic precision (e.g. $\pm 33\,{\rm cm\,s}^{-1}$ on Proxima Centauri's tangential velocity in DPACP-226), but extracting sub-milliarcsecond exoplanet signals requires modelling second-order relativistic and geometric effects that are negligible at larger distances.

In DPACP-226 (the 359-star Nearest Stars Dynamics catalogue), three subtle corrections prove essential:
1. **Light travel time (LTT)**: As a nearby star moves radially at $v_{ {\rm rad},0}$, the changing distance shifts the light arrival time by $\delta t \approx (v_{ {\rm rad},0}/c)(t - t_0)$, modifying the apparent 3D trajectory $\mathbf{r}(t) = \mathbf{r}_0 + \boldsymbol{\mu}_0(\Delta t + \delta t) + \dots$. Omitting LTT on high-velocity stars like **Barnard's Star** ($v_{\rm rad} \approx -111\,{\rm km\,s}^{-1}$, $\mu \approx 10.3''\,{\rm yr}^{-1}$) leaves strong residuals that mimic a **spurious $1.43\,M_{\rm J}$ planet at $P = 32$ d** ($\chi^2_{\rm red} = 13.63$); including LTT completely eliminates the signal ($\chi^2_{\rm red} = 1.56$). On Proxima Cen, omitting LTT shifts the tentative planet period from $5.8$ yr to $4.8$ yr.
2. **Kinematic vs. spectroscopic radial velocity**: Perspective acceleration requires the true kinematic radial velocity $v_{\rm kin} = v_{\rm obs} - v_{\rm grav} - v_{\rm conv}$, removing gravitational redshift ($v_{\rm grav} = GM/(Rc)$, $+636\,{\rm m\,s}^{-1}$ for the Sun) and convective blueshift ($v_{\rm conv,\odot} = -250 \pm 60\,{\rm m\,s}^{-1}$, negligible for $T_{\rm eff} < 4000$ K).
3. **Epoch-level parallax bias and bright-star saturation**: Subtracting `tentative_parallax_bias` ($\Delta\varpi \approx -60\,\mu{\rm as}$) directly at each epoch via $w_{\rm corr}(t_i) = w(t_i) - f_w(t_i)\Delta\varpi$ improves parallax accuracy. For very bright stars ($\tau$ Ceti, $\delta$ Pav, $\beta$ Hyi, Tabit, Rana), CCD core saturation induces spurious 1-year orbits correlated with parallax (requiring parallax to be fixed in the orbital fit for $\epsilon$ Eri b).

Accounting for these effects yields photocentric planet candidates around **19 single stars** within 10 pc ($5.2\,M_\oplus$ to $2.3\,M_{\rm J}$, $P = 60-5200$ d), including Proxima Cen ($5.2 \pm 3.9\,M_\oplus$, $5.8 \pm 2.0$ yr), $\epsilon$ Eri b ($1.20 \pm 0.27\,M_{\rm J}$), GJ 832 b ($0.882 \pm 0.057\,M_{\rm J}$), and the white dwarf EGGR 41.

![gdr4 p226 ltt impact](../../assets/images/gdr4_p226_ltt_impact.png)
*Fig. 18 of DPACP-226, p. 22. Photocentric orbit fits without (left) vs. with (right) light travel time for Proxima Cen, $\epsilon$ Eri, and Barnard's Star.*

## Source
- DPACP-226, pp. 2-6, 15-22 (Figs. 16, 18)

## See Also
- [[Gaia_DR4_MOC]]
- [[DPACP-226_High-Accuracy_Dynamics]]
- [[Barnard star astrometric false alarm and telescope systematics]]
- [[Astrometric reduction, the corrections between a measured position and a planet signal]]
- [[Proxima Centauri b and d and the HARPS-N solar telescope benchmark]]
- 2026-12-07 Exoplanets L20
