---
layout: "default"
title: "Asteroid spin and triaxial shape from sparse Gaia photometry by genetic-algorithm inversion"
---
# Asteroid spin and triaxial shape from sparse Gaia photometry by genetic-algorithm inversion

As an irregular asteroid rotates and changes viewing geometry along its orbit, its apparent brightness varies with spin phase, aspect angle and solar phase angle. Although Gaia observes any given asteroid sparsely across the 66-month mission rather than recording dense nightly light curves, those sparse, high-precision $G$-band reduced magnitudes span a wide range of geometries and can be inverted for spin state and overall shape.

New in Gaia DR4, the SSO photometry branch models each asteroid as a triaxial ellipsoid with a Lommel-Seeliger scattering law and fits seven unknowns using a genetic algorithm:

- `spin_period` (negative values denote retrograde rotation),
- spin-pole ecliptic coordinates `pole_long` and `pole_lat`,
- axial ratios `ba_ratio` and `ca_ratio`,
- linear phase slope `mag_phase_slope`,
- initial rotational phase `phi0`.

For every eligible object, the pipeline runs 30 independent genetic-algorithm inversion attempts to guard against local minima in the period-pole parameter space.

Only objects with at least 25 transits having $G$ magnitude uncertainty better than $0.05\ \mathrm{mag}$ are inverted: out of 432 001 numbered asteroids, 77 432 met this threshold. Post-fit filtering rejects solutions with `mag_phase_slope` outside $[0.02, 0.060]\ \mathrm{mag\ deg^{-1}}$, spin periods shorter than $2.4\ \mathrm{h}$, or ambiguous periods, yielding 55 510 accepted shape and spin solutions published in `sso_source`.

![gdr4 doc08 lutetia shape](../../assets/images/gdr4_doc08_lutetia_shape.png)
*Fig. 12.55 of the DR4 documentation, p. 846. Spacecraft reference shape models of (21) Lutetia and (2867) Steins used to validate the triaxial ellipsoid inversion.*

Because Gaia's nominal scanning law keeps the spin axis precessing on a $45^\circ$ cone around the Sun, Gaia never observes asteroids within $45^\circ$ of opposition and therefore never samples the zero-phase-angle opposition surge. Consequently, the published `extrapolated_mag` is a linear extrapolation to zero phase angle from the fitted `mag_phase_slope`, not a direct measurement of the opposition brightness.

## Source
- doc p. 752 to p. 753 (scanning law and lack of zero-phase observations)
- doc p. 791 to p. 793 (triaxial ellipsoid genetic-algorithm inversion, cuts and counts)
- doc p. 846 (Fig. 12.55 reference shapes)

## See Also
- [[08_Solar_System_Objects]]
- [[Gaia DR4 asteroid taxonomy from reflectance spectra, KL divergence, minimum spanning tree and fuzzy K-means]]
- [[Asteroid belt, Kirkwood gaps and near-Earth asteroids]]
- [[Gaia_DR4_MOC]]
