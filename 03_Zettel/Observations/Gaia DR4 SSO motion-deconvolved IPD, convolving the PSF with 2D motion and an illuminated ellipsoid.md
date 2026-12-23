---
layout: "default"
title: "Gaia DR4 SSO motion-deconvolved IPD, convolving the PSF with 2D motion and an illuminated ellipsoid"
---
# Gaia DR4 SSO motion-deconvolved IPD, convolving the PSF with 2D motion and an illuminated ellipsoid

Unlike fixed stars whose images move in lockstep with the along-scan (AL) TDI charge transfer, Solar System objects (SSOs) have residual AL and across-scan (AC) velocities $(\mu_{s,x}, \mu_{s,y})$ relative to stars, plus a non-zero angular diameter for the largest bodies. Fitting a fixed-star PSF $\phi_s(x,y)$ (as in IDU) to a motion-smeared SSO image near a window edge introduces systematic centroid and flux biases ($\Delta x_s$, $\Delta f_s$).

In Gaia DR4, the SSO pipeline performs its own Image Parameter Determination (IPD) directly on the electron-count arrays $C_{s,i,j}$ (AF1-AF9). Because AL and AC motions occur simultaneously during the CCD integration time $T_s$, the motion-spread PSF $\Phi_s$ is computed as a line integral along the motion segment of length $L_s = T_s\sqrt{\mu_{s,x}^2 + \mu_{s,y}^2}$ with unit direction $(n_{s,x}, n_{s,y})$:

$$\Phi_s(\mu_{s,x}, \mu_{s,y} \mid x, y) = \frac{1}{L_s}\int_{-L_s/2}^{+L_s/2} \phi_s(x - n_{s,x}u,\, y - n_{s,y}u)\,\mathrm{d}u.$$

Convolving $\Phi_s$ with a scaled Lommel-Seeliger illuminated triaxial-ellipsoid brightness distribution $I(e_s \mid x, y)$ gives the full signal template $\Psi_s$, and the predicted counts in sample $(i,j)$ are $M_{s,i,j} = B_{s,i,j} + T_s f_s \Psi_s(e_s, \mu_{s,x}, \mu_{s,y} \mid i - x_s, j - y_s)$. Maximizing the Poisson likelihood over the window samples yields the centroid $(x_s, y_s)$, flux $f_s$, and angular extension $e_s$. In DR4, final astrometry still assumes a point source (no photocentre-to-barycentre correction), while $e_s$ is estimated with a sphere model as a by-product.

![gdr4 doc08 ipd convolution](../../assets/images/gdr4_doc08_ipd_convolution.png)
*Fig. 12.11 of the DR4 documentation, p. 771. Pure PSF $\phi_s$, motion-spread PSF $\Phi_s$, illuminated ellipsoid $I_s$, and convolved template $\Psi_s$.*

## Source
- Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Section 12.3.2 (doc p. 766 to p. 772) and Section 12.4.1 (p. 816 to p. 818).

## See Also
- [[08_Solar_System_Objects]]
- [[Gaia image parameter determination, maximum-likelihood LSF fit for transit time, flux and background]]
- [[Gaia SSO astrometry is one-dimensional, the along-scan and across-scan error ellipse and correlated RA-Dec errors]]
- [[Gaia_DR4_MOC]]
