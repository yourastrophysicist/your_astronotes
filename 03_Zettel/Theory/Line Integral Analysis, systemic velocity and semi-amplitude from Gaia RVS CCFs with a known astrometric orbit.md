---
layout: "default"
title: "Line Integral Analysis, systemic velocity and semi-amplitude from Gaia RVS CCFs with a known astrometric orbit"
---
# Line Integral Analysis, systemic velocity and semi-amplitude from Gaia RVS CCFs with a known astrometric orbit

For faint or low-amplitude binaries, individual RVS epoch spectra may be too noisy to measure a reliable radial velocity at each transit, even though the binary's orbital motion is already detected in Gaia astrometry. Line Integral Analysis (LIA) solves this problem by combining all epoch cross-correlation functions (CCFs) coherently along the known orbital curve.

With the orbital period, eccentricity, argument of periastron and phase fixed from a preliminary astrometric orbit, the radial velocity as a function of orbital phase depends on only two spectroscopic unknowns: the centre-of-mass (systemic) velocity $v_\mathrm{sys}$ and the primary semi-amplitude $K$. LIA stacks the epoch CCFs as a 2D map of velocity versus orbital phase and integrates the correlation signal along trial curves parametrised by $(v_\mathrm{sys}, K)$. The curve that maximises the integrated CCF yields the best-fitting systemic velocity and semi-amplitude without ever needing to extract single-epoch RVs first.

![gdr4 doc05 lia ccf](../../assets/images/gdr4_doc05_lia_ccf.png)
*Fig. 6.18 of the DR4 documentation, p. 520. Epoch CCFs stacked by orbital phase (bright indicates high correlation). The dashed curve marks the best-fitting RV curve whose vertical offset gives $v_\mathrm{sys}$.*

In Gaia DR4, LIA was run inside the NSS mode of STAMTA on about 1.5 million candidate astrometric binaries from a preliminary Non-Single Stars (NSS) run, producing solutions for about 638 966 stars (flagged by `has_systemic_rv` in `gaia_source`). The results are published in `rvs_two_body_orbit`, which provides `center_of_mass_velocity`, `semi_amplitude_primary`, and the orbital elements copied from the preliminary astrometric orbit.

One caveat is important for binary and exoplanet analyses: because LIA used a *preliminary* NSS run as input, some of the 638 966 stars in `rvs_two_body_orbit` were not confirmed as astrometric binaries in the final NSS catalogue. Always cross-check `rvs_two_body_orbit` against the final NSS tables before adopting the copied orbital elements.

## Source
- doc p. 470 (`rvs_two_body_orbit` table description)
- doc p. 478 (NSS mode in STAMTA)
- doc p. 520 (LIA method, candidate counts and Fig. 6.18)

## See Also
- [[05_Spectroscopic_Processing_RVS]]
- [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]
- [[Gaia DR4 epoch radial velocities in rvs_epoch_parameters_single and how to use them for binaries and planets]]
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[Gaia_DR4_MOC]]
