---
layout: "default"
title: "Gaia DR4 astrometric_params bit code, from 2-parameter to orbital, acceleration and VIM solutions"
---
# Gaia DR4 astrometric_params bit code, from 2-parameter to orbital, acceleration and VIM solutions

In Gaia DR4, `gaia_source.astrometric_params` (a `short` integer bitmask) replaces DR3's `astrometric_params_solved` and records which astrometric parameters were fitted in AGIS or in a Non-Single Star (NSS) model. Each bit corresponds to one parameter or model flag, starting from bit 0 = $\alpha$ (`ra`):

- Bits 0-4: $\alpha$, $\delta$, $\varpi$, $\mu_{\alpha\ast}$, $\mu_\delta$ (values 1, 2, 4, 8, 16)
- Bit 5: radial proper motion $\mu_r$ (32; reserved, in practice not set in AGIS)
- Bit 6: astrometric pseudocolour $C$ (64)
- Bits 7-8: acceleration $\dot{\mu}_{\alpha\ast}, \dot{\mu}_\delta$ (128, 256)
- Bits 9-10: jerk $\ddot{\mu}_{\alpha\ast}, \ddot{\mu}_\delta$ (512, 1024)
- Bits 11-13: NSS model indicators: Orbital (2048), Variability-Induced Mover / VIM (4096), Resolved binary (8192).

The most common values encountered in `gaia_source` (Table 18.15, p. 1357 and p. 1652):

| `astrometric_params` | Binary | Meaning | Typical `astrometry_origin` |
|---|---|---|---|
| `3` | `0000000000000011` | 2p ($\alpha, \delta$) | `all_source_astrometry`, `crowded_field_source` |
| `31` | `0000000000011111` | 5p ($\alpha, \delta, \varpi, \mu_{\alpha\ast}, \mu_\delta$) | `gaia_source_environment` (SEAPipe) |
| `95` | `0000000001011111` | 6p (5p + pseudocolour $C$) | `all_source_astrometry`, `crowded_field_source` |
| `479` | `0000000111011111` | 6p + acceleration (8p) | `nss_acceleration_astro` |
| `2015` | `0000011111011111` | 6p + acceleration + jerk (10p `JerkColour`) | `nss_acceleration_astro` |
| `2079` | `0000100000011111` | 5p + Orbital | `nss_two_body_orbit`, `nss_multiple_orbits` |
| `2463` | `0000100110011111` | 5p + Orbital + acceleration | `nss_multiple_orbits` |
| `3999` | `0000111110011111` | 5p + Orbital + acceleration + jerk | `nss_multiple_orbits` |
| `4127` | `0001000000011111` | 5p + VIM (`VIMFL`) | `nss_vim_fl` |
| `4575` / `6111` | VIM + accel / jerk | `VIMA2` / `VIMA4` | `nss_acceleration_astro` |
| `6175` | VIM + Orbital | `VIMO` | `nss_two_body_orbit` |

Always filter on `astrometric_params` (or `astrometry_origin`) if you want a uniform astrometric model, for example `astrometric_params = 95` for standard AGIS/CF 6-parameter single-star solutions.

## Source
- Gaia DR4 documentation, release 1.0: Table 18.15 (doc p. 1357) and datamodel 25.1.1 (doc p. 1652).

## See Also
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[15_Datamodel_Key_Tables]]
- [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]]
- [[Variability-induced movers, photocentre motion from a variable component of an unresolved binary]]
- [[Gaia_DR4_MOC]]
