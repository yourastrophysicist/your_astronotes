---
layout: "default"
title: "Dynamical masses from Gaia DR4 binaries and the empirical mass to absolute G magnitude relation"
---
# Dynamical masses from Gaia DR4 binaries and the empirical mass to absolute G magnitude relation

Direct, model-independent stellar masses come from binary orbits via Kepler's third law:
$$M_1 + M_2 = \frac{a^3}{P^2}, \qquad a\,[\mathrm{au}] = \frac{\alpha\,[\mathrm{mas}]}{\varpi\,[\mathrm{mas}]},$$
paired with the mass ratio from either double-lined radial-velocity semi-amplitudes ($K_1, K_2$) or photocentre/relative astrometry. In Gaia DR4 (DPACP-234), three binary routes deliver dynamical masses: combined astrometric and SB2 solutions (`AstroSpectroSB2` in `nss_two_body_orbit` and `nss_masses`), eclipsing SB2 solutions (`EclipsingSpectroSB2`), and visually resolved pairs from `nss_resolved_pair` whose full relative orbits are fitted to Gaia epoch astrometry and published in `resolved_pair_orbit`.

After strict residual-MAD filtering on RV semi-amplitudes and applying `tentative_parallax_bias`-corrected $1/\varpi$ distances, DPACP-234 retains 224 `AstroSpectroSB2` solutions (median mass precision 8%) and 103 well-constrained resolved pairs (median precision 3%, separations $\le 2''$, median 300 mas), yielding 637 stars spanning $30\,M_\mathrm{Jup}$ to $2\,M_\odot$. Fitting a smooth spline to $\log M$ vs $M_G$ defines an empirical solar-neighbourhood mass-$M_G$ relation (Table 2 of DPACP-234, tabulated every 0.1 mag from $M_G = 4.4$ at $1.096\,M_\odot$ down to $M_G = 14.5$ at $0.094\,M_\odot$) and, via G-band bolometric corrections, an empirical mass-luminosity relation with a slope break at $0.49 \pm 0.05\,M_\odot$.

At the low-mass end ($< 0.5\,M_\odot$), the DR4 empirical relation agrees with the standard near-infrared $M_K$ relation of Mann et al. (2019), matches BT-Settl and BaSTI tracks better than PARSEC, and gives slightly higher luminosities than Eker et al. (2018). For exoplanet host characterisation, this table provides a Gaia-native host mass directly from $M_G$ for nearby main-sequence stars, though it assumes mean solar metallicity: a 0.25 dex metallicity shift can change $BC_G$ by up to 0.1 mag in cool dwarfs, and the strong metallicity spread of the Gaia HRD at $9 \lesssim M_G \lesssim 12$ complicates separating equal-mass twin binaries from single planet hosts.

![gdr4 p234 mass mg](../../assets/images/gdr4_p234_mass_mg.png)
*Fig. 14 of DPACP-234, p. 11. Empirical mass-$M_G$ relation from 637 Gaia DR4 binary components (`AstroSpectroSB2` squares and resolved-pair circles).*

## Source
- DPACP-234, pp. 2, 11-14

## See Also
- [[DPACP-234_Mass-Luminosity_Relation]]
- [[Mass-luminosity relation]]
- [[Binary star orbits]]
- [[FLAME masses, radii and ages in Gaia DR4 and their validation]]
- [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]]
- [[Gaia_DR4_MOC]]
