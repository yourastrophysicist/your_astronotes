---
layout: "default"
title: "Gaia DR4 epoch astrometry, local plane coordinates w and z and the scan angle theta"
---
# Gaia DR4 epoch astrometry, local plane coordinates w and z and the scan angle theta

In Gaia DR4, the `epoch_astrometry` table (plus `bright_source_epoch_astrometry` and `crowded_field_epoch_astrometry`) publishes individual SM and AF CCD centroids projected onto a tangent plane centred on the source's J2017.5 mean position $(\alpha_0, \delta_0)$. Attitude, geometric calibration, stellar aberration, and solar-system light bending have already been removed, so each row gives a barycentric-aligned coordinate direction rather than a raw proper direction on the focal plane.

Let $\mathbf{r}_0, \mathbf{p}_0, \mathbf{q}_0$ be the radial, local East, and local North unit vectors at $(\alpha_0, \delta_0)$, and $\mathbf{c}$ be the measured unit vector. The gnomonic local plane coordinates $(a, d)$ (East and North, valid to microarcseconds within about 1 arcmin of the tangent point) are

$$a = \frac{\mathbf p_0'\mathbf c}{\mathbf r_0'\mathbf c}, \qquad d = \frac{\mathbf q_0'\mathbf c}{\mathbf r_0'\mathbf c}.$$

Because Gaia's measurement precision is one-dimensional along the scan direction, $(a, d)$ are rotated by the scan position angle $\theta$ (measured from North through East) into scan coordinates $(w, z)$:

$$w = a\sin\theta + d\cos\theta, \qquad z = -a\cos\theta + d\sin\theta,$$

where $w$ is the along-scan (AL) coordinate and $z$ is the across-scan (AC) coordinate.

![gdr4 doc03 lpc scan angle](../../assets/images/gdr4_doc03_lpc_scan_angle.png)
*Fig. 4.16 of the DR4 documentation, p. 377. Celestial local plane coordinates $(a, d)$ (East, North) and scan coordinates $(w, z)$ rotated by the scan position angle $\theta$.*

For a star with parallax, proper motion, and a Keplerian orbit written in Thiele-Innes constants $(A, B, F, G)$ with normalised elliptical coordinates $(X, Y)$, the celestial offsets are (Eq. 4.137):

$$a = a_T + (t_B - T)\mu_{\alpha*} + f_a\varpi + BX + GY, \qquad d = d_T + (t_B - T)\mu_\delta + f_d\varpi + AX + FY.$$

Projecting onto the along-scan direction with $s = \sin\theta$ and $c = \cos\theta$ gives the 1D observation equation (Eq. 4.141):

$$w = s\,a_T + c\,d_T + (t_B - T)(s\,\mu_{\alpha*} + c\,\mu_\delta) + f_w\varpi + X(cA + sB) + Y(cF + sG),$$

where $f_w = s f_a + c f_d$ is the along-scan parallax factor. In `epoch_astrometry`, you fit $w$ directly against this model using `centroid_pos_error_al` as the base uncertainty.

## Source
- DR4 documentation, chapter 4: local plane coordinate definition, gnomonic projection, scan rotation, and Eq. 4.137 to 4.141 pp. 375 to 379.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]
- [[Gaia measures along-scan transit times, why only the one-dimensional AL coordinate carries the astrometry]]
- [[Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements]]
- [[Gaia_DR4_MOC]]
