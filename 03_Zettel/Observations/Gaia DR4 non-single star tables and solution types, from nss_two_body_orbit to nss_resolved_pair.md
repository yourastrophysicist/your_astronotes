---
layout: "default"
title: "Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair"
---
# Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair

Every DR4 binary solution sits in one of six archive tables, and the column `nss_solution_type` says which model was fitted. The table tells you how much of the orbit is known.

| Table | When used | Main solution types |
|---|---|---|
| `nss_two_body_orbit` | full orbit known | Orbital, OrbitalPoorlyConstrained, OrbitalAlternative, SB1, SB2, EclipsingBinary, AstroSpectroSB1/SB2, EclipsingSpectroSB1/SB2, VIMO, Pulsation |
| `nss_multiple_orbits` | two signals | OrbitalAlternativeAcceleration, OrbitalAlternativeJerk, OrbitalAlternativeMultiple, SB1SB1, SB2SB1, SB1TrendSB1, SB2TrendSB1, PulsationSB1 |
| `nss_acceleration_astro` | astrometric trend only | JerkColour, VIMA2, VIMA4 |
| `nss_non_linear_spectro` | RV trend only | TrendSB1, TrendSB2 and scan-angle variants |
| `nss_vim_fl` | variability-induced mover | VIMF, VIML |
| `nss_resolved_pair` | resolved pairs (new in DR4) | ResolvedPairFixed, Linear, Acceleration, Jerk, DiverseAcceleration, DiverseJerk, OpticalPair |

Masses and flux ratios are in a seventh table, `nss_masses`. Each of the astrometric tables has a `_supp` twin from a corrected rerun.

Some counts (Table 11.1): Orbital 3 421 010, OrbitalPoorlyConstrained 551 418, OrbitalAlternative 135 859, JerkColour 3 365 820, SB1 350 915, AstroSpectroSB1 262 011, EclipsingBinary 1 182 252, ResolvedPairFixed 20 032 214 (astrometric counts include `_supp`).

Two practical points. First, an NSS solution supersedes the single-star values in `gaia_source` where it improves them (parallax of an astrometric binary, systemic RV of an SB). Second, a source can have several NSS solutions; this does not imply a triple system.

For exoplanet work the relevant rows are `Orbital` and `OrbitalAlternative` in `nss_two_body_orbit`, the three `OrbitalAlternative*` types in `nss_multiple_orbits`, and `JerkColour` accelerations for long-period companions.

## Source
- DR4 documentation, chapter 11: table list p. 582 to p. 585, Table 11.1 p. 586, multiple solutions caveat p. 720.

## See Also
- [[07_Non-Single_Stars]]
- [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]
- [[The nss_masses table in Gaia DR4, m1, m2, flux ratio, m1_ref and combination_method]]
- [[Gaia DR4 astrometric orbital solutions, significance a0 over sigma a0 and Orbital versus OrbitalPoorlyConstrained]]
- [[Gaia_DR4_MOC]]
