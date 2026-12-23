---
layout: "default"
title: "Singular isothermal sphere lens"
---
the **singular isothermal sphere (SIS)** is the lens model with $\rho \propto r^{-2}$. its deflection angle does not depend on the impact parameter, so its Einstein radius is fixed by the velocity dispersion alone:

$$\hat\alpha = 4\pi\frac{\sigma_v^2}{c^2}, \qquad \theta_E = 4\pi\frac{\sigma_v^2}{c^2}\frac{D_{DS}}{D_S}$$

## definition

Wikipedia ([Singular isothermal sphere profile](https://en.wikipedia.org/wiki/Singular_isothermal_sphere_profile)): "The singular isothermal sphere (SIS) profile is the simplest parametrization of the spatial distribution of matter" in astronomical systems, with $\rho(r) = \sigma_V^2/(2\pi G r^2)$.

the professor's framing (course notes, Section 2.5.1, pp. 2.26-2.27): a relaxed rich cluster treated as "an isothermal self-gravitating gas sphere (where galaxies are test particles)", Maxwellian velocities with the same dispersion everywhere, in hydrostatic equilibrium. Enia (Lesson 2, slides 5-10) uses the same model, and the singular isothermal ellipsoid (SIE: $\theta_E$ from $\sigma_v$, axis ratio $q$, position angle) for galaxy-galaxy lenses (slide 21).

## the formula

$$\rho(r) = \frac{\sigma_v^2}{2\pi G r^2}, \quad \Sigma(\xi) = \frac{\sigma_v^2}{2G\xi}, \quad M(<\xi) = \frac{\pi\sigma_v^2\,\xi}{G}, \quad \boxed{\,\hat\alpha = \frac{4GM(<\xi)}{c^2\xi} = 4\pi\frac{\sigma_v^2}{c^2}\,}$$

with $\sigma_v$ the one-dimensional (line-of-sight) velocity dispersion. images: for $\beta < \theta_E$ two images at $\theta = \beta \pm \theta_E$, separated by $2\theta_E$; for $\beta > \theta_E$ only one.

## the derivation

the notes' route, [2.35]-[2.39]:

1. **hydrostatic equilibrium**: $dp/dr = -GM\rho/r^2$ with $dM/dr = 4\pi r^2\rho$ ([2.35]). multiply by $r^2/\rho$ and differentiate.
2. **isothermal equation of state**: $p = \rho kT/\mu$, with $kT/\mu = \sigma_v^2$ (notes: $kT = \mu\langle v_\parallel^2\rangle$). this gives the Lane-Emden form ([2.36])

   $$\frac{d}{dr}\left(r^2\frac{d\ln\rho}{dr}\right) = -\frac{4\pi G}{\sigma_v^2}\,r^2\rho .$$

3. **power-law solution** valid at large $r$ ([2.37]): try $\rho = K_0/r^2$. the left side is $d(-2r)/dr = -2$, the right side $-4\pi G K_0/\sigma_v^2$, so $K_0 = \sigma_v^2/(2\pi G)$ (my check).
4. **project** along the line of sight with $z = p\tan\vartheta$: $\Sigma(p) = 2\int_0^\infty \rho\,dz = \pi K_0/p = \sigma_v^2/(2Gp)$.
5. **enclosed mass**: $M(< p) = \int_0^p 2\pi p'\Sigma\,dp' = \pi\sigma_v^2 p/G$. it grows linearly, so $M/p$ is constant.
6. **deflection**: $\hat\alpha = 4GM(< p)/(c^2p) = 4\pi\sigma_v^2/c^2$, independent of $p$ ("a remarkable result", p. 2.27).
7. **lens equation**: $\alpha = \hat\alpha D_{DS}/D_S = \theta_E$ for $\theta>0$, so $\beta = \theta - \theta_E\,\mathrm{sign}(\theta)$.

checks:
- units: $\sigma_v^2/c^2$ is dimensionless, the angle is in radians.
- convergence $\kappa = \Sigma/\Sigma^\ast = \theta_E/(2\theta)$ (my check from step 4 and [2.11]): $\kappa = 1/2$ on the Einstein ring, not 1. the mean convergence inside $\theta_E$ is 1, as for any symmetric lens.
- the model fails at $r \to 0$ (density diverges, real clusters have a core radius $r_C$) and at $r \to \infty$ (mass diverges linearly; real clusters are truncated at the tidal radius $r_T$), notes p. 2.26.

## worked numbers

my check, $c = 2.998\times10^5$ km/s:

| lens | $\sigma_v$ | $\hat\alpha$ | $\theta_E$ for $D_{DS}/D_S = 0.5$ |
|---|---|---|---|
| rich cluster | 1000 km/s | 28.8 arcsec | 14 arcsec |
| massive elliptical | 250 km/s | 1.8 arcsec | 0.9 arcsec |

this matches the scale of cluster arcs (Abell 2218, notes p. 2.25) and of galaxy-scale rings (SLACS, notes Fig. 1).

## figures

![obscos notes s2 p091](../../assets/images/obscos_notes_s2_p091.png)
*Strong lensing by massive elliptical galaxies: a nearly complete Einstein ring, the quadruply imaged quasar G2237+0305, and an arc; blue structures are the background sources (course notes, Section 2, Fig. 3, p. 2.6).*

## what the professor stresses

- the deflection angle "is independent on the impact parameter" ([2.39]), so arcs of a few tens of arcsec are expected around clusters with $\sigma_v \sim 1000$ km/s.
- [2.39] lets one compare the lensing mass with the kinematic mass; for relaxed clusters they agree within 10%, for irregular clusters "the kinematic measure is practically impossible" (pp. 2.27-2.28).
- the isothermal profile is why most lenses are massive ellipticals (p. 2.6, "for reasons that we will see later").
- Enia (Lesson 2, slide 27): lens modelling finds that the total (dark plus baryonic) density of ellipticals is close to isothermal, $\rho \propto r^{-2}$ (Koopmans et al. 2009; Bolton et al. 2012), the "bulge-halo conspiracy".

likely oral questions:
- *why is the SIS deflection constant?* $M(< \xi) \propto \xi$, so $M/\xi$ is constant.
- *give $\theta_E$ for a cluster with $\sigma_v = 1000$ km/s.* about 15-30 arcsec depending on $D_{DS}/D_S$.
- *how many images?* two (for $\beta < \theta_E$); a non-singular core adds a faint third central image, consistent with the odd-number theorem.

## where it goes wrong

- the printed notes write $K_0 = \langle v_\parallel^2\rangle/(4\pi G)$ ([2.38]) and $M(< p) = \pi\langle v_\parallel^2\rangle p/(4G)$, ending with $\hat\alpha = \pi\langle v_\parallel^2\rangle/c^2 \approx 6''$ for 1000 km/s ([2.39]). inserting $\rho = K_0/r^2$ into [2.36] requires $K_0 = \sigma_v^2/(2\pi G)$, and the projection then gives $\hat\alpha = 4\pi\sigma_v^2/c^2 \approx 29''$ (my check, and the standard result in Narayan & Bartelmann). the notes' value is low by a factor 4. use the standard formula at the exam and mention the scaling $\hat\alpha \propto \sigma_v^2$, which is what the notes want to show.
- using the three-dimensional dispersion $\langle v^2\rangle = 3\sigma_v^2$ in place of $\sigma_v^2$.
- thinking $\kappa = 1$ at the Einstein ring for the SIS.

## see also

- [[Gravitational lensing - intro]]
- [[Lens equation and Einstein radius]]
- [[Cluster mass from lensing, X-rays and galaxy dynamics]]
- [[Strong lensing probability, cross-section and the cosmological constant]]
- [[Lensing time delays and H0]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 2, pp. 2.6, 2.25-2.28, eqs. [2.35]-[2.39], [2.48].
- A. Enia, Lesson 2, slides 5-10, 21, 27.
- Wikipedia, [Singular isothermal sphere profile](https://en.wikipedia.org/wiki/Singular_isothermal_sphere_profile).
- Narayan R., Bartelmann M., [arXiv:astro-ph/9606001](https://arxiv.org/abs/astro-ph/9606001), section on the singular isothermal sphere.
