---
title: "Kirchhoff's law, emissivity equals absorptivity, grey bodies and local thermodynamic equilibrium"
type: zettel
created: 2026-11-03
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - radiative-transfer
  - thermodynamics
---

# Kirchhoff's law, emissivity equals absorptivity, grey bodies and local thermodynamic equilibrium

> *In equilibrium a medium emits at each wavelength exactly the fraction of the Planck function it absorbs. That is what lets the source function be B(T).*

## The law (slides 27 to 28)
In an insulated black-walled enclosure in equilibrium, the walls absorb all radiation and must emit the same amount, or the second law would be violated. Defining emissivity $\epsilon_\lambda$ (emitted intensity over $B_\lambda$) and absorptivity $A_\lambda$ (absorbed over $B_\lambda$),

$$\epsilon_\lambda = A_\lambda .$$

- **Blackbody**, $A_\lambda = \epsilon_\lambda = 1$ at all wavelengths.
- **Grey body**, $A_\lambda = \epsilon_\lambda < 1$.

## The blackbody cavity (slide 19)
A cavity with a small hole. Light entering is reflected inside until absorbed, the chance of escaping back is tiny, so the hole is black whatever the wall material.

## Where it applies (slide 29)
It needs uniform temperature and isotropic radiation. Earth's atmosphere as a whole is neither, but in a small volume below about 60 to 70 km collisions control the level populations, so **local thermodynamic equilibrium (LTE)** holds and Kirchhoff's law can be used locally. This is what makes $J_\lambda = B_\lambda(T)$ in Schwarzschild's equation.

**Exoplanet link (mine).** Retrieval codes such as TauREx assume LTE layer by layer. Upper atmospheres of hot planets, where densities are low, can break it.

## Figures

![comp 2026-11-03 p19 blackbody cavity](../../assets/images/comp_2026-11-03_p19_blackbody_cavity.png)
*A blackbody radiation cavity* (slide 19 of POD_CA26 Lecture 4)

---

## Wikipedia definitions

- **Kirchhoff's law of thermal radiation**. For a body in thermodynamic equilibrium, emission and absorption at each wavelength are equal, so the ratio of emissive power to absorptivity is the universal blackbody function of wavelength and temperature. ([Wikipedia](https://en.wikipedia.org/wiki/Kirchhoff%27s_law_of_thermal_radiation))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-03 Computational Astrophysics, Lecture 08
- **Prof source**: POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf, slides 19, 27, 29
- [[Planck law Wien Stefan-Boltzmann]]
- [[Blackbody radiation and Stefan-Boltzmann]]
- [[Beer-Bouguer-Lambert law and Schwarzschild's equation, extinction and thermal emission along a path]]
