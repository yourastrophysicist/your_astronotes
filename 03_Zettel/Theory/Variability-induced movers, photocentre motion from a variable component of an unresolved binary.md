---
layout: "default"
title: "Variability-induced movers, photocentre motion from a variable component of an unresolved binary"
---
# Variability-induced movers, photocentre motion from a variable component of an unresolved binary

Even if two stars in an unresolved binary have negligible orbital motion during the Gaia mission, the photocentre still moves across the sky whenever one of the two components varies in brightness. As the variable star brightens, the flux-weighted centroid shifts towards it; as it fades, the centroid shifts back towards the constant companion. Such systems are called **Variability-Induced Movers (VIMs)**.

Because the astrometric displacement is directly tied to the epoch photometry, VIM models in Gaia DR4 NSS are only attempted on sources with genuine photometric variability: fractional flux scatter $\sigma_f > 0.01$ and photometric variability chi-square $\chi^2_F > 2$.

Gaia DR4 expands the VIM model family compared with DR3, spanning three archive tables (Table 11.1 counts):
- **`VIMF`** (2 841 solutions, in `nss_vim_fl`): fixed VIM. The two stars are stationary relative to each other on the sky, so the photocentre shifts strictly along a fixed vector $(D_{\alpha\ast}, D_\delta)$ (published as `vim_d_ra`, `vim_d_dec`) scaled by the relative flux change.
- **`VIML`** (934 solutions, in `nss_vim_fl`): linear VIM. Adds a linear time evolution of the separation vector to account for slow relative motion.
- **`VIMA2`** (38 solutions) and **`VIMA4`** (89 solutions, in `nss_acceleration_astro`): accelerated VIMs that combine brightness-driven photocentre shifts with orbital acceleration or jerk terms.
- **`VIMO`** (200 solutions, in `nss_two_body_orbit`): orbital VIM, fitting a full Keplerian orbit for the variable component together with `flux_factor_cms_vim`. When combined with a primary or secondary mass estimate in `nss_masses`, `VIMO` yields 39 `VIMO_M1` and 150 `VIMO_M2` mass solutions.

In the main astrometric pipeline, VIM models compete on equal footing with acceleration and Keplerian orbital models via BIC selection, preventing brightness-driven centroid shifts in variable binaries from being mistaken for pure orbital wobble.

## Source
- DR4 documentation, chapter 11: Table 11.1 VIM counts p. 586, new VIM models in DR4 p. 591, VIM variability cuts and model definitions pp. 598 to 604, `VIMO_M1` and `VIMO_M2` counts p. 740.

## See Also
- [[07_Non-Single_Stars]]
- [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]]
- [[Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair]]
- [[The nss_masses table in Gaia DR4, m1, m2, flux ratio, m1_ref and combination_method]]
- [[Gaia_DR4_MOC]]
