---
layout: "default"
title: "Gaia scanning law, six-hour spin and 63-day precession at 45 degrees, and why the number of transits depends on ecliptic latitude"
---
# Gaia scanning law, six-hour spin and 63-day precession at 45 degrees, and why the number of transits depends on ecliptic latitude

Gaia sweeps the full sky by combining three motions: a 6-hour spin about its spin axis (nominal $\omega = 60$ arcsec s$^{-1}$, operational $59.9605$ arcsec s$^{-1}$), a 63-day precession of the spin axis around the Sun direction at a fixed solar-aspect angle $\xi = 45^\circ$ (5.8 revolutions per year), and the annual orbit around the Sun at L2. The two telescopes look perpendicular to the spin axis, separated by the basic angle $\Gamma = 106.5^\circ$.

Because the spin axis stays at $\xi = 45^\circ$ from the ecliptic plane, the great circles swept by the two fields of view always remain tangent to the circles at ecliptic latitude $\lvert\beta\rvert = 45^\circ$. Stars near $\lvert\beta\rvert \approx 45^\circ$ are therefore scanned far more frequently than stars near the ecliptic or the ecliptic poles. Over five years (with 6% dead time), the average number of focal-plane transits is 81 across the sky, but varies strongly with $\beta$: 61 near the ecliptic, a sharp peak of 144 at $44.4^\circ < \lvert\beta\rvert < 48.6^\circ$, and 75 at the poles, where

$$\sin\beta \approx 0.9175\sin\delta - 0.3978\cos\delta\sin\alpha .$$

Two scanning modes appear in DR4: the initial 28-day Ecliptic-Poles Scanning Law (EPSL, 25 July to 22 August 2014, excluded from most astrometric solutions) and the Nominal Scanning Law (NSL), whose precession direction was reversed for one year starting 17 July 2019 to calibrate an across-scan-rate bias in along-scan centroids. The commanded attitude is published in `commanded_scan_law` (accurate to about 30 arcsec).

![gdr4 doc01 scanning law](../../assets/images/gdr4_doc01_scanning_law.png)
*Fig. 1.8 of the DR4 documentation, p. 116. Four-day path of the spin axis (at 45 deg from the Sun) and of one viewing direction sweeping great circles.*

## Source
- Gaia DR4 documentation, release 1.0: sections 1.1.4 and 1.3.2 (doc p. 115 to doc p. 118, doc p. 126 to doc p. 127).

## See Also
- [[01_Introduction_to_Gaia_DR4]]
- [[Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table]]
- [[Gaia_DR4_MOC]]
