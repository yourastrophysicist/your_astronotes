---
title: "Stellar limb darkening, intensity profile and polynomial laws"
type: zettel
created: 2026-10-06
moc:
  - "[[Computational_Astrophysics_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - limb-darkening
  - radiative-transfer
  - transit
---

# Stellar limb darkening, intensity profile and polynomial laws

> *The stellar disk looks darker toward the limb because we see higher, cooler layers there, and the transit light curve must model this with coefficients specific to each star.*

---

## Physical origin
- Stars (and giant planets such as Jupiter) are spheres. Looking at the **centre** of the disk we see deep, hot layers, looking toward the **limb** the line of sight reaches optical depth one higher in the atmosphere, where the gas is cooler.
- Each layer is roughly a blackbody at its temperature, so the emitted intensity falls from the centre to the limb. The effect depends on the temperature-pressure profile of the atmosphere, so it depends on the star type.

## Mathematical law
With $\mu=\cos\theta$, where $\theta$ is the angle between the surface normal and the line of sight, the intensity is expanded in a series. A common four-coefficient (nonlinear) law is

$$\frac{I(\mu)}{I(1)}=1-\sum_{n=1}^{4}c_n\left(1-\mu^{n/2}\right),$$

and a simpler quadratic law is $1-u_1(1-\mu)-u_2(1-\mu)^2$. The lecturer called the Taylor-series form a good compromise between accuracy and computing cost and cited Claret (2000) for the coefficient tables, which depend on the effective temperature, gravity and metallicity of the star.

## Why it matters
- For an Earth-like planet the depth is about $10^{-4}$, so ignoring limb darkening biases the fit.
- Without darkening the transit would be a flat-bottomed box. With it the bottom is curved, the shape changes with the coefficients, and the contact times are less sharp.
- Coefficients can be taken from tables or computed on the fly, see [[Limb Darkening Computation with ldtk]].

## In the transit model
The Mandel and Agol model computes the flux from overlap functions $\lambda(p,z)$ with $p=R_p/R_\star$ and $z$ the separation in stellar radii. The Python package `batman` includes all of it.

## Csizmadia (2018) limb darkening laws and quadratic flux drop (Exoplanets, 2026-12-01)
From 1 Dec p. 15 (citing Csizmadia 2018 and Kallrath & Milone 2009), the five common laws in $\mu = \cos\gamma = \sqrt{1 - (d/R_s)^2}$ are linear ($1 - u(1-\mu)$), quadratic ($1 - u_a(1-\mu) - u_b(1-\mu)^2$), square-root ($1 - u_c(1-\mu) - u_d(1-\sqrt{\mu})$), four-parameter nonlinear, and exponential. For the quadratic law, the relative flux drop during transit is

$$\frac{\Delta F}{F} = \left(\frac{R_p}{R_s}\right)^2 \frac{1 - u_a(1-\mu) - u_b(1-\mu)^2}{1 - \frac{u_a}{3} - \frac{u_b}{6}}.$$

---

## Wikipedia definitions

- **Limb darkening**. The effect by which the centre of a star's disk looks brighter than its edge. ([Wikipedia](https://en.wikipedia.org/wiki/Limb_darkening))
- **Photosphere**. The visible surface layer of a star, where limb darkening arises. ([Wikipedia](https://en.wikipedia.org/wiki/Photosphere))
- **Stefan-Boltzmann law**. Emitted power grows as the fourth power of temperature, so cooler layers are fainter. ([Wikipedia](https://en.wikipedia.org/wiki/Stefan%E2%80%93Boltzmann_law))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Geometry of limb darkening|600](https://commons.wikimedia.org/wiki/Special:FilePath/Limb_darkening_geometry.svg?width=700)
*Geometry of limb darkening* ([Commons file page](https://commons.wikimedia.org/wiki/File:Limb_darkening_geometry.svg))

![Layers seen at different angles in limb darkening|600](https://commons.wikimedia.org/wiki/Special:FilePath/Limb_darkening_layers.svg?width=700)
*Layers seen at different angles in limb darkening* ([Commons file page](https://commons.wikimedia.org/wiki/File:Limb_darkening_layers.svg))

![Limb darkening visible in the transit of Venus, 2012|600](https://commons.wikimedia.org/wiki/Special:FilePath/2012_Transit_of_Venus_from_SF.jpg?width=700)
*Limb darkening visible in the transit of Venus, 2012* ([Commons file page](https://commons.wikimedia.org/wiki/File:2012_Transit_of_Venus_from_SF.jpg))

![exo 2026-12-01 p15 limb darkening laws](../../assets/images/exo_2026-12-01_p15_limb_darkening_laws.png)
*Limb darkening laws and quadratic flux drop expression* (p. 15 of lecture_EP_01_12_2026.pdf, Csizmadia 2018; Kallrath & Milone 2009).

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-06 Computational Astrophysics and 2026-12-01 Exoplanetary Astrophysics
- **Prof source**: POD_CA25_Lecture1_introduction to_Exoplanets.pdf, slides 40 to 42 and lecture_EP_01_12_2026.pdf, p. 15
- [[Mandel-Agol analytical transit light curve model]]
- [[Limb Darkening Computation with ldtk]]
- [[Transit contact times T14 and T23 and the circular-orbit duration relation]]
- **Verify**: the formula above is the standard Claret four-coefficient law, the recording does not show it explicitly.
