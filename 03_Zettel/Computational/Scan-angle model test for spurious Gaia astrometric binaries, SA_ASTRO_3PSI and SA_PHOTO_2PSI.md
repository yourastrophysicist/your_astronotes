---
layout: "default"
title: "Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI"
---
# Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI

An unresolved or partially resolved double star, or a star contaminated by a nearby neighbour, produces an asymmetric image profile. Because Gaia scans the sky along a changing scan angle $\psi$, the fitted 1D along-scan centroid and flux shift systematically as a function of $\psi$. Coupled with Gaia's scanning law (which repeats on the 63-day spin-axis precession period and the 1-year orbital cycle), this scan-angle modulation generates spurious periodic astrometric signals that mimic real Keplerian orbits.

To detect and filter out these instrumental artefacts, Gaia DR4 NSS introduces an explicit **scan-angle model** fitted to every astrometric binary candidate. For the along-scan position $w(t)$, a $3\psi$ harmonic is added to the standard five-parameter model:

$$w(t) = c_0 + \Delta\alpha^*_0\sin\psi + \Delta\delta_0\cos\psi + \varpi f_w(t) + \mu_{\alpha*}\Delta t\sin\psi + \mu_\delta\Delta t\cos\psi + c_3\cos 3\psi + s_3\sin 3\psi.$$

For the epoch photometry $F(t)$, a $2\psi$ harmonic is fitted:

$$F(t) = F_0 + c_2\cos 2\psi + s_2\sin 2\psi.$$

The detection significances of the pairs $(c_3, s_3)$ and $(c_2, s_2)$ are defined as **`SA_ASTRO_3PSI`** and **`SA_PHOTO_2PSI`**, respectively.

Every candidate in the main astrometric NSS pipeline must pass common validity cuts built on these metrics alongside IPD diagnostics:
- `SA_ASTRO_3PSI < 10` and `SA_PHOTO_2PSI < 10`,
- `SA_ASTRO_3PSI < 5.2` or `gof < 3`,
- `ipd_gof_harmonic_amplitude < 2`, `ipd_frac_multi_peak < 10`, `matchedObsWithMultiPeak < 6`, and `matchedObsWithBlendedPeaks < 6`.

For short-period orbital solutions ($P < 1$ yr), where scanning-law aliases are strongest, even stricter IPD and scan-angle cuts are enforced. Similarly, the exoplanet pipeline (`OrbitalAlternative`) includes robustness against scan-angle signals as one of its five publication filters. In the published `Orbital` period histogram (Fig. 11.4), these anti-spurious cuts leave a visible "frequency comb" pattern below about 200 days, and the documentation notes that a small residue of scan-angle spurious orbits may still survive at short periods.

## Source
- DR4 documentation, chapter 11: common NSS validity cuts pp. 592 to 593, scan-angle model equations and `SA_ASTRO_3PSI` / `SA_PHOTO_2PSI` p. 593, short-period cuts and frequency comb p. 597, pp. 604 to 606, exoplanet pipeline filter p. 614.

## See Also
- [[07_Non-Single_Stars]]
- [[Gaia DR4 astrometric orbital solutions, significance a0 over sigma a0 and Orbital versus OrbitalPoorlyConstrained]]
- [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]]
- [[Gaia measures along-scan transit times, why only the one-dimensional AL coordinate carries the astrometry]]
- [[Gaia_DR4_MOC]]
