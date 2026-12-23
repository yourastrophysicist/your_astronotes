---
layout: "default"
title: "Gravitational microlensing of planetary systems"
---
gravitational microlensing detects exoplanets through the relativistic bending of light from a background source star by the gravitational field of an intervening lens star hosting a planet.

## the point-mass lens and the einstein radius

for a lens of mass $M_L$ at distance $D_L$ from observer and $D_S$ from source ($D_{LS} = D_S - D_L$), the characteristic angular scale is the **angular Einstein radius**:

$$\theta_E = \sqrt{\frac{4 G M_L}{c^2} \frac{D_{LS}}{D_L D_S}}$$

as the source passes at impact parameter $u(t) = \sqrt{u_0^2 + (t - t_0)^2 / t_E^2}$ (where $t_E = \theta_E / \mu_{\text{rel}}$ is Einstein crossing time), the source is magnified according to the Paczyński (1986) light curve:

$$A(u) = \frac{u^2 + 2}{u \sqrt{u^2 + 4}} > 1$$

## planetary perturbations and caustics

when a planet of mass $M_p = q M_L$ ($q \ll 1$) orbits the lens at projected separation $s = d / \theta_E$, it acts as a binary lens. the 2D lens mapping is:

$$\boldsymbol{\zeta} = \mathbf{z} - \frac{1}{1+q}\frac{\mathbf{z} - \mathbf{z}_1}{\lvert \mathbf{z} - \mathbf{z}_1\rvert^2} - \frac{q}{1+q}\frac{\mathbf{z} - \mathbf{z}_2}{\lvert \mathbf{z} - \mathbf{z}_2\rvert^2}$$

where $\boldsymbol{\zeta}$ is source position and $\mathbf{z}$ is image position.
the determinant of the Jacobian $\det J = 0$ defines closed curves in the source plane called **caustics**. when the background source crosses a caustic curve, magnification formally diverges ($A \to \infty$), producing sharp, asymmetric spike anomalies in the light curve lasting hours to days.

## unique observational niche

- **cold planets beyond the snow line**: sensitivity peaks at $s \sim 1$ ($1 - 5\text{ AU}$), exactly where RV and transit methods lose sensitivity.
- **independent of host star luminosity**: detects planets around faint M-dwarfs, brown dwarfs, and even free-floating planets (FFPs) stripped of host stars.
- central pillar of the NASA Nancy Grace Roman Space Telescope microlensing survey (launched 30 August 2026, science commissioning from 22 October 2026).

## lecture view (Piotto, 2026-10-26)

- 386 microlensing planets, updated 19/10/2026 (2026-10-26 deck, p. 13, review Mróz and Poleski 2024 in the Exoplanet Handbook). Thousands of events per year give up to tens of planets per season. Optical depth toward the bulge is about $10^{-6}$, so millions of stars are watched. $t_E$ is typically a few days up to about 20 d, a planetary perturbation on a solar-like source typically lasts 1.4 h, and a few-$M_\oplus$ planet at 2 to 3 AU around an M or K lens gives a deviation above about 4% (Abe et al. 2013) (deck pp. 16 and 19). The point-source point-lens fit has five parameters, $t_0$, $u_0$, $t_E$, $F_s$, $F_b$, with $F = A(t)F_s + F_b$ (deck p. 20). In a planetary event the model gives $q$ and $s$, and $q < 0.01$ almost always means a planet (2026-10-27 deck, p. 2). Also planets down to Earth mass, typically at 1 to 10 AU, and free-floating planets ([[Free-floating planets found by microlensing]]).
- the ring is far below any resolution. what is observed is the brightening of the source, sometimes by magnitudes, plus a short perturbation from the planet.
- typical bulge event (my computation): $M_L = 0.3\,M_\odot$, $D_L = 4$ kpc, $D_S = 8$ kpc give $\theta_E \approx 0.55$ mas, $R_E \approx 2.2$ AU, and $t_E \approx 40$ d for $\mu_{\rm rel} = 5$ mas/yr. $A(0.1) \approx 10$, about 2.5 mag.
- the model gives the **mass ratio** $q$ and the separation in units of $R_E$. the lens mass needs extra information, for example an image years before or after the event, when lens and source are resolved. then $M_p = q M_L$.
- one event, never repeated, so no follow-up of the same planet.
- history in [[Microlensing history from Einstein and Eddington to Paczynski 1986 and the dark matter surveys]], lecture in 2026-10-26 Exoplanetary Astrophysics.

## figures

![exo 2026-10-26 p14 microlensing scheme](../../assets/images/exo_2026-10-26_p14_microlensing_scheme.png)
*A lens star with a planet crossing the line of sight. Lensed images and the magnification with its planetary spike* (p. 14 of lecture_EP_26_10_2026.pdf)

![exo 2026-10-26 p18 lens geometry](../../assets/images/exo_2026-10-26_p18_lens_geometry.png)
*Lens geometry, the lens equation and the Einstein radius* (p. 18 of lecture_EP_26_10_2026.pdf)

![exo 2026-10-26 p19 einstein arcs](../../assets/images/exo_2026-10-26_p19_einstein_arcs.png)
*Einstein arcs as the source passes behind the lens, impact parameter $u_0$* (p. 19 of lecture_EP_26_10_2026.pdf)

![exo 2026-10-26 p20 single lens](../../assets/images/exo_2026-10-26_p20_single_lens.png)
*Single lens magnification $A(u)$, $u(t)$ and the PSPL fit of OGLE-2016-BLG-1165* (p. 20 of lecture_EP_26_10_2026.pdf)

![Geometry of the Einstein ring|600](https://commons.wikimedia.org/wiki/Special:FilePath/Einstein_ring_geometry.svg?width=700)
*Geometry of the Einstein ring, source, lens and observer aligned* ([Commons file page](https://commons.wikimedia.org/wiki/File:Einstein_ring_geometry.svg), Amitchell125, CC BY-SA 4.0)

![Microlensing by a star with a planet|600](https://commons.wikimedia.org/wiki/Special:FilePath/Gravitational_micro_rev.svg?width=700)
*Observer, lens star with its planet, and source star. Light rays passing near the planet are deflected by it too, which adds the short perturbation to the light curve* ([Commons file page](https://commons.wikimedia.org/wiki/File:Gravitational_micro_rev.svg), NASA, public domain)

![Light curve of OGLE-2005-BLG-006|600](https://commons.wikimedia.org/wiki/Special:FilePath/Gravitational.Microlensing.Light.Curve.OGLE-2005-BLG-006.png?width=700)
*Observed light curve of the event OGLE-2005-BLG-006, the shape of the Paczynski curve* ([Commons file page](https://commons.wikimedia.org/wiki/File:Gravitational.Microlensing.Light.Curve.OGLE-2005-BLG-006.png), Jan Skowron, CC BY-SA 2.5)

![Exoplanet discoveries per year, microlensing in black|600](https://commons.wikimedia.org/wiki/Special:FilePath/Exoplanet_Discovery_Method_Bar_ML.png?width=700)
*Discoveries per year to 2015, microlensing in black, a small share of the total* ([Commons file page](https://commons.wikimedia.org/wiki/File:Exoplanet_Discovery_Method_Bar_ML.png), Aldaron, public domain)

![Launch of the Roman Space Telescope|600](https://commons.wikimedia.org/wiki/Special:FilePath/NASA's_Nancy_Grace_Roman_Space_Telescope_Launch_(KSC-20260830-PH-SPX01_0006).jpg?width=700)
*Launch of the Nancy Grace Roman Space Telescope on a Falcon Heavy, 30 August 2026* ([Commons file page](https://commons.wikimedia.org/wiki/File:NASA's_Nancy_Grace_Roman_Space_Telescope_Launch_(KSC-20260830-PH-SPX01_0006).jpg), SpaceX, CC0)

> Figures are embedded from Wikimedia Commons, as used on the Wikipedia articles [Gravitational microlensing](https://en.wikipedia.org/wiki/Gravitational_microlensing), [Einstein ring](https://en.wikipedia.org/wiki/Einstein_ring) and [Nancy Grace Roman Space Telescope](https://en.wikipedia.org/wiki/Nancy_Grace_Roman_Space_Telescope). No slides for the microlensing lectures yet.

## see also

- [[Exoplanetary_Astrophysics_MOC]]
- [[05_Gravitational_Microlensing_Principles_and_Light_Curves]]
- [[Exoplanet demographic distributions and survey completeness]]
- [[General_Relativity_MOC]]



## Vault Connections

- **Prof source**: lecture_EP_26_10_2026.pdf, slide 13 and lecture_EP_27_10_2026.pdf, slide 2

## Linked References

- [[Exoplanetary_Astrophysics_MOC]]


