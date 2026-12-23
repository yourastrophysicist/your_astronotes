---
layout: "default"
title: "Gaia-only asteroid orbits, weighted least squares with full RA-Dec covariance in TCB and their agreement with JPL"
---
# Gaia-only asteroid orbits, weighted least squares with full RA-Dec covariance in TCB and their agreement with JPL

Gaia DR4 computes heliocentric orbits for Solar System objects using Gaia astrometry alone, without external ground-based observations. Objects with an a priori elliptic orbit and at least 3 transits enter the solver (351 272 asteroids and 320 comets out of 450 013 sources; comet orbits remain unreliable because non-gravitational forces are not modelled).

**Dynamical model and time scale.** The equation of motion integrates planetary perturbations from INPOP19a (upgraded from INPOP10e in DR3), 23 massive asteroid perturbers (including Ceres at $472.0$, Vesta at $130.0$ and Pallas at $103.0$, in units of $10^{-12}\,M_\odot$, Table 12.9) and a relativistic term:

$$\ddot{\mathbf r}_i = -(GM_\odot + Gm_i)\frac{\mathbf r_i}{r_i^3} + \sum_p \mathbf f_p$$

All quantities, including epochs and $GM_\odot$, are expressed in Barycentric Coordinate Time (TCB). The roughly 20 s offset between TCB and TDB is negligible for stars, but critical for asteroids moving tens of $\mathrm{mas\ s^{-1}}$; the small time- and length-scale discrepancy present in the FPR has been fixed in DR4. Note that `sso_observation` epochs are arrival times at Gaia with neither light-time nor light-bending corrections applied (the orbit fitter applies them using the Gaia-asteroid distance).

**Weighted least squares with full covariance.** Because single-CCD RA and Dec errors are strongly correlated, the differential correction to the orbital state $\bar{dq}$ uses the full $2\times 2$ equatorial covariance $\gamma$ per observation ($W = \gamma^{-1}$, Eq. 12.48):

$$\bar{dq} = (A^T W A)^{-1} A^T W\, d\lambda$$

where $d\lambda = (\Delta\alpha\cos\delta, \Delta\delta)$ are the observed-minus-computed residuals. Convergence requires $c_1 = \lvert Q_{k+1}-Q_k\rvert/Q_{k+1} < p$ (starting at $p = 10^{-8}$, $n_\mathrm{max} = 15$). Reliable orbits must satisfy Eq. 12.52:

$$(0<c_1<10^{-7}) \wedge (N_\mathrm{transits}\ge 6) \wedge \big[(W>0.05 \wedge a<5.5) \vee (N_\mathrm{transits}\ge10 \wedge a\ge5.5)\big]$$

with $W$ the observed arc divided by the Keplerian period. This yields 276 921 reliable orbits (119 098 more than the FPR), with main-belt semimajor axis precision reaching $\sigma_a/a \lesssim 10^{-9}$.

![gdr4 doc08 gaia vs jpl](../../assets/images/gdr4_doc08_gaia_vs_jpl.png)
*Fig. 12.90 of the DR4 documentation, p. 878. Distribution of $\Delta a/a$ between Gaia DR4 and JPL2024 for 48 398 of the first 50 000 numbered asteroids: median $1.359\times 10^{-11}$, scatter $1.485\times 10^{-9}$.*

**Validation.** For $G > 11.5$, normalised AL residuals are Gaussian (mean $0.018$, $\sigma = 1.099$); for $G \le 11.5$, photocentre offsets make them non-Gaussian ($\sigma = 2.070$). Against JPL2024, there is no bias or scale difference at the $\sim 2\times 10^{-9}$ level in $\Delta a/a$, though normalised differences exceed $\mathcal{N}(0,1)$, showing formal errors are underestimated by tens of percent in the bulk and up to a factor of two for bright objects.

## Source
- doc p. 803 to p. 812 (TCB, dynamical model, weighted least squares Eq. 12.48, acceptance Eq. 12.52 and residuals)
- doc p. 876 to p. 881 (orbit validation and comparison with JPL2024, Fig. 12.90)

## See Also
- [[08_Solar_System_Objects]]
- [[Gaia SSO astrometry is one-dimensional, the along-scan and across-scan error ellipse and correlated RA-Dec errors]]
- [[Gaia DR4 asteroid astrometric error model, random and systematic covariance per transit]]
- [[Weighted least squares]]
- [[Generalized least squares and correlated measurement errors]]
- [[Gaia_DR4_MOC]]
