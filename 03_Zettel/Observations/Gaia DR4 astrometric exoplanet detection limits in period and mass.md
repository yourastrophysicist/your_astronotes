---
layout: "default"
title: "Gaia DR4 astrometric exoplanet detection limits in period and mass"
---
# Gaia DR4 astrometric exoplanet detection limits in period and mass

Gaia DR4 astrometric sensitivity to exoplanets is bounded by three physical and operational walls: orbital phase coverage at long periods, the $\alpha \propto M_p a / (M_\star d)$ signal scaling and scan-angle aliasing at short periods, and the per-transit systematic noise floor.

With 66 months (~2 000 days) of data, single-companion astrometric exoplanet candidates peak near $P \approx 1500-2000$ d (median $P = 1511$ d, roughly $a \approx 0.5-3.5$ au around solar-type stars). Completeness drops steeply beyond $P = 2000$ d because less than one full orbit is sampled, creating strong degeneracies among $P$, $e$, and $a_0$. At short periods ($P < 10$ d), the unresolved binary pipeline does not search at all, and the exoplanet pipeline's `OrbitalAlternative` solutions show heavy spurious contamination (peaking sharply at $\cos i \approx 0$).

In amplitude and mass, the smallest detected TBO photocentric semi-major axis is $a_0 = 25\,\mu{\rm as}$ (median $163\,\mu{\rm as}$ overall, $106\,\mu{\rm as}$ for $P_{\rm exo} = 1.0$). In `RvConstrained` MCMC fits of known RV planets, signals with expected $a_0 < 50\,\mu{\rm as}$ pile up near a $\sim 30\,\mu{\rm as}$ per-transit systematic floor (worse at $G < 6$ mag where bright-star residuals exceed formal errors). Consequently, Gaia DR4 detects primarily super-Jupiters and giant planets: the median mass of $P_{\rm exo} = 1.0$ candidates is $6.1\,M_{\rm J}$ (88% have $M_c < 10\,M_{\rm J}$), only 21 TBO candidates have $M_c < 1\,M_{\rm J}$, and completeness in the G9-M1.5 gold sample falls below 0.2 at $3\,M_{\rm J}$ and to $\sim 0.01$ at $1\,M_{\rm J}$.

Pre-release simulations (Lammers & Winn 2026) predicted $7500 \pm 2100$ planets below $13\,M_{\rm J}$ at $\Delta\chi^2 > 50$. The DR4 exoplanet pipeline's published small-$f_m$ orbits instead sit effectively at $\Delta\chi^2 > 100$ (74% of solutions, vs. only 5% in $\Delta\chi^2 = 30-50$) and stop at 200 pc (~20% of mock planets are farther), leaving room for community searches directly on `epoch_astrometry` to push deeper.

![gdr4 p292 completeness 100pc](../../assets/images/gdr4_p292_completeness_100pc.png)
*Fig. 45 of DPACP-292, p. 45. Period-mass completeness map for the 100 pc FGK `Orbital` sample (38.7% average completeness for $1 < M_c < 20\,M_{\rm J}$, $365.25 < P < 3000$ d).*

## Source
- DPACP-292, pp. 6-8, 23, 44-45
- DPACP-223, pp. 9-12
- DPACP-248, p. 13

## See Also
- [[Gaia_DR4_MOC]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- 2026-12-07 Exoplanets L20
