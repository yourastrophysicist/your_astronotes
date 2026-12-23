---
title: "Beer-Bouguer-Lambert law and Schwarzschild's equation, extinction and thermal emission along a path"
type: zettel
created: 2026-11-03
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - radiative-transfer
  - radiative-transfer-equation
---

# Beer-Bouguer-Lambert law and Schwarzschild's equation, extinction and thermal emission along a path

> *Without emission a beam dies off exponentially in optical depth. With thermal emission in LTE, each layer adds its Planck function, dimmed by everything between it and the observer.*

## The general equation (slides 49 to 50)
Extinction, $dI_\lambda = -k_\lambda\rho I_\lambda\,ds$, with $k_\lambda$ the mass extinction cross section (absorption plus scattering). Emission and scattering into the beam, $dI_\lambda = j_\lambda\rho\,ds$. With the source function $J_\lambda \equiv j_\lambda/k_\lambda$,

$$\frac{dI_\lambda}{k_\lambda\rho\,ds} = -I_\lambda + J_\lambda .$$

## Beer-Bouguer-Lambert (slides 51 to 52)
No emission and no diffuse light (e.g. direct sunlight, 0.2 to 5 $\mu$m),

$$I_\lambda(s_1) = I_\lambda(0)\exp\!\left(-\int_0^{s_1}k_\lambda\rho\,ds\right) = I_\lambda(0)\,e^{-k_\lambda u}, \qquad u = \int_0^{s_1}\rho\,ds,$$

for a homogeneous medium. The minus sign in the exponent is missing on slide 52 (my check). No direction appears, so it holds for intensity, flux density and flux.

## Schwarzschild's equation (slides 53 to 55)
Non-scattering medium in LTE, so $J_\lambda = B_\lambda(T)$ (Kirchhoff). With the optical thickness $\tau_\lambda(s_1,s) = \int_s^{s_1}k_\lambda\rho\,ds'$,

$$I_\lambda(s_1) = I_\lambda(0)\,e^{-\tau_\lambda(s_1,0)} + \int_0^{s_1}B_\lambda[T(s)]\,e^{-\tau_\lambda(s_1,s)}\,k_\lambda\rho\,ds .$$

First term, the source attenuated (Beer). Second, emission of every layer, attenuated on the way out. With $T(s)$, $\rho(s)$ and $k_\lambda(s)$ known, it is integrated numerically.

**Check (mine).** For an isothermal layer with $I(0) = 0$, the integral gives $I = B(1 - e^{-\tau})$, so $I \to B$ when $\tau \gg 1$ (blackbody) and $I \approx B\tau$ when $\tau \ll 1$ (optically thin).

**Exoplanet link (mine).** Transmission spectroscopy is Beer's law along the slant path through the limb. Emission (eclipse) spectra are Schwarzschild's equation on a $T(p)$ profile.

## Figures

![comp 2026-11-03 p49 extinction](../../assets/images/comp_2026-11-03_p49_extinction.png)
*Depletion of a pencil of radiation crossing an extinction layer $ds$* (slide 49 of POD_CA26 Lecture 4)

---

## Wikipedia definitions

- **Beer-Lambert law**. Absorbance proportional to path length and concentration, so the transmitted intensity falls exponentially with optical depth. ([Wikipedia](https://en.wikipedia.org/wiki/Beer%E2%80%93Lambert_law))
- **Radiative transfer**. Energy transfer by electromagnetic radiation through a medium, through absorption, emission and scattering, described by the equation of radiative transfer. ([Wikipedia](https://en.wikipedia.org/wiki/Radiative_transfer))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-03 Computational Astrophysics, Lecture 08
- **Prof source**: POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf, slides 49, 51, 52, 53
- [[Equation of radiative transfer]]
- [[Optical depth]]
- [[Kirchhoff's law, emissivity equals absorptivity, grey bodies and local thermodynamic equilibrium]]
- [[Atmospheric radiative transfer equation and Voigt profile]]
- [[Exoplanet atmospheric scale height and transmission spectroscopy]]
