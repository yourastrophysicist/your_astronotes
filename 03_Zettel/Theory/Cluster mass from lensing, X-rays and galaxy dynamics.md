---
layout: "default"
title: "Cluster mass from lensing, X-rays and galaxy dynamics"
---
the total mass of a galaxy cluster can be measured three ways: from the **galaxy velocity dispersion** (virial theorem), from the **hot X-ray gas** (hydrostatic equilibrium), and from **gravitational lensing** of background galaxies. the first two need the cluster to be relaxed; lensing measures the projected total mass directly, whatever the dynamical state, and is the least model-dependent.

## definition

Wikipedia ([Galaxy cluster](https://en.wikipedia.org/wiki/Galaxy_cluster)): dark matter is the "most massive component but cannot be detected optically and is inferred through gravitational interactions"; "galaxy clusters are also used for their strong gravitational potential as gravitational lenses". Wikipedia ([Bullet Cluster](https://en.wikipedia.org/wiki/Bullet_Cluster)): "The Bullet Cluster (1E 0657-56) consists of two colliding clusters of galaxies."

the professor's framing (course notes, Section 2.5.1, pp. 2.24-2.29): clusters are "the largest existing virialized objects". kinematics suffer from few test particles and the relaxation assumption; X-rays need a thermodynamic model (inflows, outflows, cooling flows, temperature gradients); "a completely model independent estimate, instead, is provided by the lensing analysis of background galaxies".

## the formula

| method | observable | key relation | assumption |
|---|---|---|---|
| dynamics | $\sigma_v$, radius $R$ | $M \sim \sigma_v^2 R/G$ (virial) | relaxed, isotropic orbits, membership |
| X-ray | $T(r)$, $n_{\rm gas}(r)$ | $M(< r) = -\frac{kTr}{G\mu m_p}\left(\frac{d\ln n}{d\ln r} + \frac{d\ln T}{d\ln r}\right)$ | hydrostatic equilibrium, spherical |
| strong lensing | arc radius $\theta_E$ | $M(<\theta_E) = \pi\Sigma^\ast(D_D\theta_E)^2$ | none on dynamics; projected mass |
| weak lensing | mean tangential shear | $\kappa$ map from $\gamma$ | none on dynamics; mass-sheet degeneracy |

isothermal link between lensing and kinematics (notes [2.39], corrected normalisation, see [[Singular isothermal sphere lens]]): $\theta_E = 4\pi(\sigma_v/c)^2\,D_{DS}/D_S$.

the X-ray formula is the standard hydrostatic mass (not written in the lensing chapter; my addition).

## the derivation

1. **critical density reached in cores**: $10^{14}\,M_\odot$ within 350 kpc gives $\Sigma \sim \Sigma^\ast \approx 0.1$ g cm$^{-2}$ (p. 2.25). rich clusters are therefore strong lenses at their centres.
2. **Einstein radius** of a $10^{15}\,M_\odot$ cluster at cosmological distance: tens of arcsec ([2.33]). first giant arcs: Lynds and Petrosian 1986, Soucail et al. 1987 (Abell 370).
3. **mass inside the arc**: for any circularly symmetric lens the mean convergence inside the Einstein ring is 1 (my check from $\alpha(\theta_E) = \theta_E$ and [2.6]), so $M(<\xi_E) = \pi\xi_E^2\Sigma^\ast$. one arc radius gives one mass.
4. **isothermal model** of a relaxed cluster ([2.35]-[2.39]): $\theta_E \propto \sigma_v^2$. comparing the arc radius with the spectroscopic $\sigma_v$ tests the two methods against each other. for relaxed clusters they agree within 10% (p. 2.27).
5. **beyond the core**: weak lensing of many background galaxies (tangential alignment, Fig. 10) gives $\gamma$, then $\kappa$ by the inversion of [2.24]: the full projected mass map (Fig. 13, CL0024+17).
6. **free-form models** (Enia Lesson 2, slide 11): either "light traces mass" parametric models, or pixel/radial-basis-function models with no assumption that light traces mass.

## worked numbers

- notes [2.33]: $\theta_E \simeq 3\times10^{-6}(M/M_\odot)^{1/2}D_{\rm Gpc}^{-1/2}$ arcsec; $M = 10^{15}\,M_\odot$, $D = 1$ Gpc gives about 90 arcsec (my check), the upper end of observed arcs.
- $\sigma_v = 1000$ km/s isothermal: $\hat\alpha \approx 29''$ (my check), $\theta_E \approx 15''$ for $D_{DS}/D_S = 0.5$.
- Bullet Cluster, $z = 0.296$: lensing mass peaks offset from the X-ray gas peaks at $8\sigma$ (Clowe et al. 2006).

## the Bullet Cluster

1E 0657-56 is the case where kinematics and X-rays fail and lensing wins. after the collision the X-ray gas (most of the baryons) is slowed by ram pressure and sits between the two clusters; the galaxies and the lensing mass peaks have passed through. the potential "does not trace the plasma distribution, the dominant baryonic mass component, but rather approximately traces the distribution of galaxies", an offset that "cannot be explained with an alteration of the gravitational force law" (Clowe et al. 2006 abstract). details in [[Bullet Cluster and dark matter mapping]].

## figures

![obscos_notes_s2_p110.png](../../assets/images/obscos_notes_s2_p110.png)
*Deep HST image of the cluster Abell 2218 with many arcs and arclets of background galaxies; the incomplete, elliptical arcs reflect a non-spherical potential and imperfect alignment (course notes, Section 2, p. 2.25).*

![obscos_notes_s2_p113.png](../../assets/images/obscos_notes_s2_p113.png)
*Mass reconstruction of CL0024+17: orientation of background galaxy images (left) and the resulting surface mass density contours (right) (course notes, Section 2, Fig. 13, p. 2.28).*

## what the professor stresses

- lensing is "in principle the most direct and robust way of determining the total matter content" (p. 2.25), and for irregular clusters "the lensing measure remains as the most robust way" (p. 2.28).
- strong lensing in the cores plus weak lensing at large radii (p. 2.26).
- the Bullet Cluster as "direct evidence that dark matter exists and a triumph of the gravitational lensing theory" (Fig. 4 caption, p. 2.29).
- lensing sees total mass, so it bypasses the bias problem of galaxy tracers (pp. 2.1, 2.45).
- Enia (Lesson 2, slides 3-13): same three methods, "lensing analysis of the whole system is the least model-dependent method"; strong lensing gives the total (light + DM + gas) mass and galaxy scaling relations.

likely oral questions:
- *compare the three ways to weigh a cluster.* table above, with assumptions.
- *what does one giant arc tell you?* the projected mass inside its radius, $\pi\Sigma^\ast\xi_E^2$.
- *why is the Bullet Cluster evidence for dark matter?* lensing mass follows the collisionless galaxies, not the dominant baryonic gas.

## where it goes wrong

- lensing gives **projected** mass: structures along the line of sight add in. X-ray and dynamical masses are three-dimensional. comparing them needs a deprojection or a model.
- hydrostatic X-ray masses are biased low when the gas has non-thermal pressure (turbulence, bulk motions), typical of merging clusters.
- the mass-sheet degeneracy in weak lensing: a uniform sheet is invisible in shear.

## see also

- [[Gravitational lensing - intro]]
- [[Singular isothermal sphere lens]]
- [[Lensing potential, convergence and shear]]
- [[Weak lensing and cosmic shear]]
- [[Bullet Cluster and dark matter mapping]]
- [[Coma cluster]]
- [[Galaxy clusters and overview of evolution]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 2, pp. 2.24-2.29, eqs. [2.33]-[2.39], Figs. 4, 10, 13.
- A. Enia, Lesson 2, slides 3-13.
- Wikipedia, [Galaxy cluster](https://en.wikipedia.org/wiki/Galaxy_cluster); [Bullet Cluster](https://en.wikipedia.org/wiki/Bullet_Cluster).
- Clowe D. et al. 2006, ApJ 648, L109, *A direct empirical proof of the existence of dark matter*, [arXiv:astro-ph/0608407](https://arxiv.org/abs/astro-ph/0608407).
- Bartelmann M., Schneider P. 2001, [arXiv:astro-ph/9912508](https://arxiv.org/abs/astro-ph/9912508), chapter on weak lensing by galaxy clusters.
