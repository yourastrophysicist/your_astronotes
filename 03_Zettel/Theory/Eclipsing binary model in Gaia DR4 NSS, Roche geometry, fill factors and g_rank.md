---
layout: "default"
title: "Eclipsing binary model in Gaia DR4 NSS, Roche geometry, fill factors and g_rank"
---
# Eclipsing binary model in Gaia DR4 NSS, Roche geometry, fill factors and g_rank

The eclipsing binary (EB) channel in Gaia DR4 starts from 2 393 191 eclipsing or ellipsoidal candidates supplied by variability processing. About 1.6 million candidates with global ranking $\ge 0.5$ and at least 21 $G$-band epochs were processed, yielding 1 182 252 published `EclipsingBinary` solutions in `nss_two_body_orbit` (plus 5 749 `EclipsingSpectroSB1` and 429 `EclipsingSpectroSB2` combined solutions).

Rather than fitting purely geometric spheres, DR4 uses a physical binary simulator built on an **asynchronous Roche potential** discretised onto a surface mesh. The model includes limb darkening, gravity brightening, and mutual irradiation between the two components, while third light and starspots are omitted. New in DR4, joint $G + G_\mathrm{RP}$ light-curve fits are attempted whenever extinction is low ($E(BP-RP) < 0.1$) and the multi-band fit improves the solution. The orbital period is not fitted by the EB solver; it is fixed to the value measured by variability processing.

![gdr4 doc07 eb roche mesh](../../assets/images/gdr4_doc07_eb_roche_mesh.png)
*Fig. 11.73 of the DR4 documentation, p. 708. Simulated Roche-mesh surfaces at two orbital phases showing emitted flux (top) and temperature variations from gravity brightening and irradiation (bottom) for $T_{\mathrm{eff},1} = 7000$ K, $s_1 = 1$, $T_{\mathrm{eff},2} = 5000$ K, $s_2 = 0.98$, and $q = 0.5$.*

The stellar configuration is parameterised by the **fill factor** $s = r_\mathrm{pole} / r_\mathrm{crit}$, which distinguishes detached, semi-detached, and overcontact binaries. Competing physical models are selected using BIC with the simplest-model rule (fewest parameters among models within $\Delta\mathrm{BIC} \le 10$ of the minimum).

Solution quality is summarised by `g_rank`, computed from the fraction of variance unexplained (FVU) of the light-curve fit:

$$\texttt{g\_rank} = -0.11\log_{10}(\mathrm{FVU}) - 3.45.$$

Three known limitations must be kept in mind when using DR4 eclipsing binaries:
- Formal parameter uncertainties are underestimated.
- Inclination $i$, individual stellar radii, and unmodelled third light are strongly degenerate; consequently, DR4 publishes only sums of radii (`r_pole_sum`, `r_L1_point_sum`, `r_sphere_sum`).
- Spurious eccentric solutions cluster near $\omega \approx 90^\circ$ and $270^\circ$.

## Source
- DR4 documentation, chapter 11: Table 11.1 counts p. 586, EB inputs, Roche geometry, fill factors, BIC selection, `g_rank`, and known issues pp. 705 to 719.

## See Also
- [[07_Non-Single_Stars]]
- [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]
- [[Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts]]
- [[Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair]]
- [[Gaia_DR4_MOC]]
