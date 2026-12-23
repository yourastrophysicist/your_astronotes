---
layout: "default"
title: "The nss_masses table in Gaia DR4, m1, m2, flux ratio, m1_ref and combination_method"
---
# The nss_masses table in Gaia DR4, m1, m2, flux ratio, m1_ref and combination_method

The `nss_masses` table (with its supplementary twin `nss_masses_supp`, which supersedes the main table for corrected astrometric solutions) converts DR4 NSS orbital parameters into physical component masses (`m1`, `m2`, `m2_lower`, `m2_upper`) and companion-to-primary flux ratios (`fluxratio`, `fluxratio_upper`).

Whenever the orbit alone does not yield $M_1$ directly (everything except `AstroSpectroSB2` and `EclipsingSpectroSB2`), the primary mass $M_1$ is estimated from evolutionary models and recorded in **`m1_ref`**: either from FLAME or from the IsocLum isochrone method (PARSEC v3.6, Chabrier IMF, flat SFR, 3D extinction map). Special prescriptions apply to faint stars (a LowMass track for $M_G > 13.647$, adopting $0.05 \pm 0.025\,M_\odot$ below $M_G = 16.4$) and white dwarfs (fixed at $0.65 \pm 0.16\,M_\odot$).

The column **`combination_method`** identifies which observables produced the mass estimate (Table 11.24):
- `ORBITAL_M1` (3 548 430): astrometric orbit + $M_1$, giving `m2_lower` and `m2_upper`.
- `SB1_M1` (265 031): SB1 orbit + $M_1$, giving a lower limit on $M_2$.
- `ASTROSPECTROSB1_M1` (240 410): combined orbit + $M_1$, giving $M_2$ and flux ratio.
- `ORBITAL_LIA_M1` (169 884) and `ORBITAL_SB1_M1` (83 275): additional orbital/SB1 mass combinations.
- `SB2_M1` (6 200), `ASTROSPECTROSB2` (1 117, direct $M_1$, $M_2$, and flux ratio), `PAIR_M1` (1 123), `VIMO_M1` (39), and `VIMO_M2` (150).

Strict SNR filters are applied before computing masses: SNR $> 3$ on $a_0/(\varpi P^{2/3})$, $K_1 P^{1/3}\sqrt{1-e^2}$, and $K_1/K_2$, and $> 6$ on the inclination term. Uncertainties are derived from the 16th and 84th percentiles of 1000 Monte Carlo draws using the full orbital covariance matrix.

For pure astrometric orbits (`Orbital`), the flux ratio is scanned in steps of 0.01; `fluxratio = 0` is always retained whenever the primary fits the single-star isochrones, so `m2_lower` corresponds to a dark companion.

![gdr4 doc07 m2 fluxratio0](../../assets/images/gdr4_doc07_m2_fluxratio0.png)
*Fig. 11.106 of the DR4 documentation, p. 749. Secondary masses for astrometric orbits with `fluxratio_upper = 0` (no luminous companion allowed). The peak at $0.57 \pm 0.07\,M_\odot$ traces white dwarf companions; the high-mass tail contains compact objects as well as triples and misclassified primaries.*

## Source
- DR4 documentation, chapter 11: Table 11.24 `combination_method` counts, `m1_ref` / IsocLum / LowMass / white dwarf masses, SNR filters, Monte Carlo uncertainties, flux-ratio grid, and Fig. 11.106 pp. 740 to 749.

## See Also
- [[07_Non-Single_Stars]]
- [[Astrometric and spectroscopic mass functions in Gaia DR4 and how the companion mass follows]]
- [[Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged]]
- [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]
- [[Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair]]
- [[Gaia_DR4_MOC]]
