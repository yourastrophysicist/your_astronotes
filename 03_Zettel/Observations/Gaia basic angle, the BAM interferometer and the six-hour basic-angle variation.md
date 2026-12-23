---
layout: "default"
title: "Gaia basic angle, the BAM interferometer and the six-hour basic-angle variation"
---
# Gaia basic angle, the BAM interferometer and the six-hour basic-angle variation

Gaia measures absolute parallaxes by observing two fields of view simultaneously, separated by a fixed nominal basic angle $\Gamma = 106.5^\circ$, and recording the difference in along-scan transit times between stars in the preceding and following telescopes. To achieve microarcsecond astrometry, changes in $\Gamma$ must be known to about 1 µas.

Slow variations on timescales longer than half a spin period ($P_\mathrm{rot} = 6$ h) can be self-calibrated from the stars themselves, and fast random jitter averages out. Intermediate-frequency variations synchronised with the spacecraft spin phase relative to the Sun are dangerous because they mimic parallax shifts across the sky. In orbit, thermal variations from solar illumination cause $\Gamma$ to oscillate with an amplitude of about 1 mas and a period close to 6 h:

$$\Delta\Gamma(t) = C_0 + \sum_{k=1}^{K} \big(C_k\cos k\Omega + S_k\sin k\Omega\big),$$

where $\Omega$ is the heliotropic spin phase (increasing at about 60 arcsec/s) and harmonics are detected up to $k=8$ (45 min).

![gdr4 doc03 heliotropic phase](../../assets/images/gdr4_doc03_heliotropic_phase.png)
*Fig. 4.6 of the DR4 documentation, p. 339. Preceding (p) and following (f) viewing directions separated by the basic angle $\Gamma$, with spin axis $z$, solar aspect angle $\xi = 45^\circ$, and heliotropic spin phase $\Omega$.*

Because the $\cos\Omega$ harmonic is degenerate with a global parallax zero point, Gaia carries the Basic-Angle Monitor (BAM), a laser interferometer whose CCD is read every 23 930 TDI periods (23.518404 s). The fringe phase difference between the two FoV interferograms tracks $\Delta\Gamma(t)$ and outputs a cubic spline with about 10 min knots plus a list of jumps; jumps larger than 0.1 mas normally trigger a calibration breakpoint.

![gdr4 doc03 bam fringes](../../assets/images/gdr4_doc03_bam_fringes.png)
*Fig. 4.9 of the DR4 documentation, p. 343. BAM fringe shifts in the two FoVs over the DR4 time span. Large steps occur at decontaminations (grey bars), and jumps do not always appear in both FoVs, so each FoV is analysed separately.*

In AGIS, the BAM corrector is supplemented by a global block model (VBAC) that fits residual basic-angle variations using a B-spline in time and a Fourier series in $\Omega$ scaled by heliocentric distance. The $\delta C_{1,0}\cos\Omega$ term is still left unfitted because of its degeneracy with the parallax zero point, which contributes to the $-46$ µas global parallax offset in DR4.

## Source
- DR4 documentation, chapter 3: basic-angle measurement principle p. 227.
- DR4 documentation, chapter 4: BAM harmonics, readout cadence, and jumps pp. 337 to 347, VBAC and $\delta C_{1,0}$ degeneracy pp. 349 to 350.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[02_Simulated_Data_and_Pre-processing]]
- [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]
- [[Gaia measures along-scan transit times, why only the one-dimensional AL coordinate carries the astrometry]]
- [[Gaia_DR4_MOC]]
