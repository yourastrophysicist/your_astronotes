---
layout: "default"
title: "Gaia SSO astrometry is one-dimensional, the along-scan and across-scan error ellipse and correlated RA-Dec errors"
---
# Gaia SSO astrometry is one-dimensional, the along-scan and across-scan error ellipse and correlated RA-Dec errors

Every Gaia astrometric measurement is fundamentally one-dimensional, and Solar System objects show this geometry in its cleanest form. For sources fainter than $G = 16$, the Astrometric Field (AF) window is $12\times 12$ pixels binned across scan (AC) into a 1D strip, so only along-scan (AL) pixel detail is telemetered (intermediate sources get $18\times 12$ windows, and full 2D windows are sent only for $G < 13$).

As a result, the position uncertainty of an asteroid on a single AF CCD is an extremely elongated error ellipse: often below $1\ \mathrm{mas}$ wide along the scanning direction (AL), but hundreds of milliarcseconds long across scan (AC). When this narrow ellipse is rotated from the focal-plane frame onto the equatorial $(\alpha, \delta)$ axes, both `ra_error` and `dec_error` appear large (typically of order $500\ \mathrm{mas}$) and are strongly correlated. Treating RA and Dec as independent errors throws away the sub-milliarcsecond AL constraint completely.

![gdr4 doc08 error ellipse](../../assets/images/gdr4_doc08_error_ellipse.png)
*Fig. 12.2 of the DR4 documentation, p. 754. The single-observation position uncertainty is a thin ellipse, about 1 mas along scan and hundreds of mas across scan. Projected onto RA and Dec, it produces large, strongly correlated equatorial uncertainties.*

This geometry explains why successive AF1 to AF9 positions of a single transit appear to zigzag back and forth across the scan direction when plotted on the sky, even though their projections along the scan direction trace a smooth linear track.

Asteroids add a second instrumental effect: proper motion during the 4.4 s CCD exposure. An asteroid moving at $13.6\ \mathrm{mas\ s^{-1}}$ AL shifts by one pixel during a single CCD crossing, and its peak reaches the edge of a 12-pixel window between AF1 and AF5, making AF5 or AF6 to AF9 unusable. In DR4, the SSO pipeline computes its own centroids by fitting a PSF convolved with the source motion (deconvolving motion smearing), though no extended-disc photocentre correction is applied and Sky Mapper (SM) positions are always rejected.

## Source
- doc p. 753 to p. 754 (window classes, motion smearing and Fig. 12.2 error ellipse)
- doc p. 772, p. 775 to p. 776 (motion-convolved centroids, SM rejection and transit zigzag)
- doc p. 782 to p. 783 (1 mas AL vs ~500 mas RA/Dec errors)

## See Also
- [[08_Solar_System_Objects]]
- [[Gaia DR4 asteroid astrometric error model, random and systematic covariance per transit]]
- [[Gaia-only asteroid orbits, weighted least squares with full RA-Dec covariance in TCB and their agreement with JPL]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[Gaia_DR4_MOC]]
