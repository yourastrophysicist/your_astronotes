---
layout: "default"
title: "Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements"
---
# Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements

An astrometric Keplerian orbit can be parameterised in two equivalent geometric sets alongside $(P, T_P, e)$: the physical **Campbell elements** $(a_0, i, \Omega, \omega)$ and the **Thiele-Innes constants** $(A, B, F, G)$.

The forward transformation from Campbell elements to Thiele-Innes constants is

$$A = a_0(\cos\omega\cos\Omega - \sin\omega\sin\Omega\cos i), \qquad B = a_0(\cos\omega\sin\Omega + \sin\omega\cos\Omega\cos i),$$
$$F = a_0(-\sin\omega\cos\Omega - \cos\omega\sin\Omega\cos i), \qquad G = a_0(-\sin\omega\sin\Omega + \cos\omega\cos\Omega\cos i).$$

Thiele-Innes constants are convenient during least-squares fitting because the projected sky offsets are linear in $(A, B, F, G)$ once the non-linear parameters $(P, T_P, e)$ fix the normalised elliptical coordinates $(X, Y)$:

$$a = a_T + (t_B - T)\mu_{\alpha*} + f_a\varpi + BX + GY, \qquad d = d_T + (t_B - T)\mu_\delta + f_d\varpi + AX + FY.$$

Gaia DR3 published astrometric orbits in Thiele-Innes form, leaving users to invert $(A, B, F, G)$ to Campbell elements themselves. Defining the auxiliary quantities $u = (A^2 + B^2 + F^2 + G^2)/2$ and $v = AG - BF$, the inversion gives

$$a_0 = \sqrt{u + \sqrt{u^2 - v^2}}, \qquad \cos i = \frac{v}{a_0^2},$$
$$\omega + \Omega = \mathrm{atan2}(B - F,\, A + G), \qquad \omega - \Omega = \mathrm{atan2}(-B - F,\, A - G).$$

Note that without radial velocities, astrometry alone leaves a $\pi$ ambiguity: $(\omega, \Omega)$ and $(\omega + \pi, \Omega + \pi)$ produce identical Thiele-Innes constants. (When combined with spectroscopy, the RV curve breaks this ambiguity.)

**What changed in DR4:** Gaia DR4 publishes **Campbell elements directly** (`semi_major_axis` in mas, `inclination`, `pos_ascending_node`, and `arg_periastron` in degrees) with their full covariance matrix in `nss_two_body_orbit` (Table 11.3). Publishing Campbell elements directly avoids non-linear error propagation by users, lets the pipeline define orbital significance directly as $a_0/\sigma_{a_0}$, and allows clean refits of degenerate cases (fixing $e = \omega = 0$ for circular orbits and $i = 0$ or $\pi$, $\Omega = 0$ for face-on orbits).

## Source
- DR4 documentation, chapter 4: Thiele-Innes observation equation Eq. 4.137 p. 378.
- DR4 documentation, chapter 11: switch from Thiele-Innes to Campbell elements, Table 11.3 columns, circular/face-on refits, and $\pi$ ambiguity alignment p. 591, pp. 595 to 597, p. 611.

## See Also
- [[07_Non-Single_Stars]]
- [[Gaia DR4 astrometric orbital solutions, significance a0 over sigma a0 and Orbital versus OrbitalPoorlyConstrained]]
- [[Gaia DR4 epoch astrometry, local plane coordinates w and z and the scan angle theta]]
- [[Keplerian orbital elements, conic sections and the two-body relative and barycentric orbit]]
- [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]]
- [[Gaia_DR4_MOC]]
