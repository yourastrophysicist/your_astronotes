---
layout: "default"
title: "Contact-binary alternative mass-luminosity relation from Roche-lobe geometry"
---
# Contact-binary alternative mass-luminosity relation from Roche-lobe geometry

In detached main-sequence binaries, luminosity rises steeply with mass (for $1$-$3\,M_\odot$, $L_2/L_1 \propto q^{4.329}$ where $q = M_2/M_1$). In W UMa contact binaries, both stars fill or slightly overfill their Roche lobes and share a common convective envelope, forcing nearly equal effective temperatures ($T_1 \approx T_2$) across the surface. As a result, the lower-mass secondary is far more luminous than a single main-sequence star of the same mass, and the binary follows a shallow alternative mass-luminosity relation (DPACP-234, Sect. 2.2.2, p. 4).

Setting each stellar radius equal to its Roche-lobe radius $R_{R,i}$ in Eggleton's (1983) approximation,
$$R_1 = a\,f(1/q), \qquad R_2 = a\,f(q), \qquad f(q) = \frac{0.49\,q^{2/3}}{0.6\,q^{2/3} + \ln(1 + q^{1/3})},$$
the Stefan-Boltzmann law $L_i = 4\pi R_i^2 \sigma T_i^4$ with $T_1 = T_2$ gives
$$\frac{L_2}{L_1} = \left(\frac{R_2}{R_1}\right)^2 = \left(\frac{f(q)}{f(1/q)}\right)^2 \simeq q^{0.92}.$$
Because surface gravity scales as $g \propto M/R^2$, the gravity ratio is $g_2/g_1 \simeq q / q^{0.92} = q^{0.08} \approx 1$. With nearly equal $T_\mathrm{eff}$ and $\log g$, both components share nearly the same $G$-band bolometric correction, so the observed Gaia flux ratio $F_{G,2}/F_{G,1}$ directly traces $q^{0.92}$.

In Gaia DR4 `EclipsingSpectroSB2` solutions (`gaiadr4.nss_masses`), the 27 contact systems with both `fill_factor > 0.9` ($P = 0.3$-0.8 d, $q < 0.68$) cleanly follow this $q^{0.92}$ sequence: primaries sit near the classical main-sequence MLR while secondaries ($0.3$-$0.9\,M_\odot$, peaking near $0.6\,M_\odot$) sit well above it (pp. 4-5).

![gdr4 p234 eb contact mlr](../../assets/images/gdr4_p234_eb_contact_mlr.png)
*Fig. 3 of DPACP-234, p. 4. $G$-band luminosity ratio vs mass ratio for Gaia DR4 `EclipsingSpectroSB2` systems, showing the detached sequence ($q^{4.329}$, dashed) and the contact-binary sequence ($q^{0.92}$, red).*

## Source
- DPACP-234, Sect. 2.2.2, Eqs. 3-5, Figs. 3-4, pp. 4-5

## See Also
- [[DPACP-234_Mass-Luminosity_Relation]]
- [[Mass-luminosity relation]]
- [[Eclipsing binary model in Gaia DR4 NSS, Roche geometry, fill factors and g_rank]]
- [[Gaia_DR4_MOC]]
