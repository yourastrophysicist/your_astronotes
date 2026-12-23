---
layout: "default"
title: "Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts"
---
# Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts

When a binary is independently detected by both astrometry and RVS spectroscopy (or eclipsing photometry and spectroscopy), the DR4 NSS combiner attempts a joint fit. Only two combinations are performed: eclipsing + spectroscopic (`EclipsingSpectroSB1/SB2`, 6 178 systems, periods $< 10$ d) and astrometric + spectroscopic (`AstroSpectroSB1/SB2`, 262 011 SB1 and 1 182 SB2 including 8 804 added by `_supp`). `OrbitalAlternative` solutions and acceleration solutions are excluded from the combiner.

Before attempting an astrometric + spectroscopic joint fit, the periods $P_1 \le P_2$ must satisfy the compatibility condition (Eq. 11.107):

$$\big[(P_2 \bmod P_1) < 5\sigma_\max \ \lor\ (P_2 \bmod P_1) < 0.1 P_1 \ \lor\ (P_2 \bmod P_1) > 0.9 P_1\big] \ \land\ (P_2 / P_1 < 1.15).$$

(For eclipsing + spectroscopic combinations, the relative period difference must be $\le 0.001$.)

The joint model fits the along-scan astrometry and the radial velocities simultaneously, linking the RV semi-amplitude to the orbital semi-major axis and inclination via

$$RV_1(t) = K_1\big[\cos(\nu + \omega_1) + e\cos\omega_1\big], \qquad K_{1,2} = \frac{\kappa}{P}\frac{a_{1,2}\sin i}{\sqrt{1 - e^2}},$$

where $\kappa \approx 10879$ for $K$ in km s$^{-1}$, $P$ in days, and $a_i = \mathring{a}_i / \varpi$ in au. This resolves the $\pi$ ambiguity in the astrometric argument of periastron $\omega$ and breaks the inclination degeneracy of SB1.

![gdr4 doc07 combined ecc period](../../assets/images/gdr4_doc07_combined_ecc_period.png)
*Fig. 11.79 of the DR4 documentation, p. 724. Period-eccentricity distribution of combined solutions: `EclipsingSpectroSBx` sit below 10 days (mostly circular), while `AstroSpectroSBx` start sharply at the $P > 10$ d cut and extend to $10^4$ days.*

To be accepted, an `AstroSpectroSB1` solution must pass Eq. 11.111: $P > 10$ d, visibility periods $> 25$, astrometric F2 improves over the input, $a_0$ significance above the input or $> 5$, $K$ significance $\ge 3$, $\lvert K_\mathrm{AS} - K_\mathrm{spectro}\rvert \le 5\sigma$, $\varpi/\sigma_\varpi > \max(7, 700/P^{2/3})$, $\sigma_e < 0.5$, $\sigma_i < 2\pi/5$, astrometric F2 $< 10$, and spectroscopic F2 $< 10$ (50 for SB2).

Known caveats in DR4: the significance filter was accidentally disabled for `AstroSpectroSB2`; 560 `EclipsingSpectro` solutions with bad spectroscopic F2 should have been rejected; 686 systems (582 SB1, 104 SB2) require a component swap; and bright stars ($G < 5.5$) are mostly missing from the main table and must be taken from `_supp`.

## Source
- DR4 documentation, chapter 11: Table 11.1 counts p. 586, compatibility Eq. 11.107, joint model, acceptance Eq. 11.111, caveats, and `_supp` additions pp. 719 to 724, p. 730, pp. 738 to 739.

## See Also
- [[07_Non-Single_Stars]]
- [[Gaia DR4 astrometric orbital solutions, significance a0 over sigma a0 and Orbital versus OrbitalPoorlyConstrained]]
- [[Spectroscopic binary models in Gaia DR4, SB1, SB2, trends and composite solutions]]
- [[Astrometric and spectroscopic mass functions in Gaia DR4 and how the companion mass follows]]
- [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]
- [[Gaia_DR4_MOC]]
