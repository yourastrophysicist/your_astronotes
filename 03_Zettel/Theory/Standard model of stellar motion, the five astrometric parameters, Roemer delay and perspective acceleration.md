---
layout: "default"
title: "Standard model of stellar motion, the five astrometric parameters, Roemer delay and perspective acceleration"
---
# Standard model of stellar motion, the five astrometric parameters, Roemer delay and perspective acceleration

AGIS models an isolated single star as moving with uniform rectilinear velocity relative to the solar-system barycentre in the BCRS (with time in TCB):

$$\mathbf b(t) = \mathbf b_\mathrm{ep} + (t - t_\mathrm{ep})\,\mathbf v,$$

where $t_\mathrm{ep} = \text{J2017.5}$ in Gaia DR4. Introducing the local orthonormal triad $(\mathbf r, \mathbf p, \mathbf q)$ pointing radially, East, and North at the reference epoch, the Gaia-centric coordinate direction to the star at epoch $t$ is (Eq. 4.7):

$$\bar{\mathbf u}(t) = \Big\langle \mathbf r + (t_B - t_\mathrm{ep})(\mathbf p\,\mu_{\alpha*} + \mathbf q\,\mu_\delta + \mathbf r\,\mu_r) - \mathbf b_G(t)\,\frac{\varpi}{A} \Big\rangle,$$

where $\langle\cdot\rangle$ denotes vector normalisation, $\mathbf b_G(t)$ is Gaia's barycentric position, $A$ is the astronomical unit, and the five fitted astrometric parameters are $(\alpha, \delta, \varpi, \mu_{\alpha\ast}, \mu_\delta)$ (with pseudocolour $\hat\nu_\mathrm{eff}$ as the sixth parameter in DR4).

Two subtle physical effects enter Eq. 4.7:
- **Roemer (barycentric) delay**: the barycentric time of the light wavefront is $t_B = t + \mathbf r'\mathbf b_G(t)/c$. The light-travel time correction $t_B - t$ reaches at most about 500 s, during which a fast star like Barnard's star moves by about 160 µas. Remaining neglected light-time effects amount to at most about 10 µas over ten years.
- **Perspective acceleration**: radial motion changes the star's distance over time, which alters its apparent proper motion through the radial proper motion $\mu_r = v_r \varpi / A$. AGIS does not fit $v_r$; it injects radial velocities from Gaia DR3 RVS or the literature (Table 4.1) and sets $\mu_r = 0$ if unknown. For Barnard's star, perspective acceleration produces the largest known shift, $\Delta \simeq 4.9$ mas. In NSS epoch processing, perspective acceleration is corrected explicitly for all stars with $\varpi > 5$ mas.

Relativistic light propagation from BCRS to Gaia's local frame (CoMRS) is handled separately by GREM to about 0.1 µas, covering deflection by the Sun, planets, and Moon (including giant-planet quadrupoles). Stars that violate uniform rectilinear motion, such as binaries, exoplanet hosts, VIMs, and extended objects, leave large residuals against Eq. 4.7, and their poor goodness of fit flags them for downstream Object Processing.

## Source
- DR4 documentation, chapter 4: standard model Eq. 4.7, Roemer delay, perspective acceleration, and GREM pp. 311 to 316, p. 323.
- DR4 documentation, chapter 11: NSS perspective acceleration correction pp. 589 to 590.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[Gaia DR4 acceleration solutions, a 10-parameter model with orthogonalised acceleration and jerk terms]]
- [[Six-parameter and two-parameter solutions in Gaia DR4, pseudocolour prior and Galactic prior fallback]]
- [[Annual stellar parallax]]
- [[Proper motion and stellar kinematics]]
- [[Gaia_DR4_MOC]]
