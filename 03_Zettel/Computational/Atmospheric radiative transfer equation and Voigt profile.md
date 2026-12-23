---
layout: "default"
title: "Atmospheric radiative transfer equation and Voigt profile"
---
the radiative transfer equation (RTE) governs the propagation, absorption, and emission of radiation through an exoplanetary or stellar atmosphere.

## the plane-parallel radiative transfer equation

in a 1D plane-parallel atmosphere stratified along vertical depth $z$, specific intensity $I_\nu(z, \mu)$ at frequency $\nu$ and cosine of zenith angle $\mu = \cos\theta$ satisfies:

$$\mu \frac{dI_\nu}{dz} = -\alpha_\nu I_\nu + j_\nu = -\kappa_\nu \rho I_\nu + j_\nu$$

defining vertical optical depth $d\tau_\nu = -\kappa_\nu \rho \, dz$ and source function $S_\nu \equiv j_\nu / (\kappa_\nu \rho)$:

$$\mu \frac{dI_\nu}{d\tau_\nu} = I_\nu - S_\nu$$

under Local Thermodynamic Equilibrium (LTE), Kirchhoff's law equates the source function to the Planck blackbody distribution: $S_\nu = B_\nu(T)$.
the formal solution (Schwarzschild equation) for upward emergent intensity is:

$$I_\nu(0, \mu) = I_\nu(\tau_{\text{max}}, \mu) e^{-\tau_{\text{max}}/\mu} + \int_0^{\tau_{\text{max}}} B_\nu(T(\tau)) e^{-\tau_\nu / \mu} \frac{d\tau_\nu}{\mu}$$

## molecular line broadening profiles

individual spectral lines undergo distinct broadening mechanisms:
1. **Natural (lifetime) & Collisional (pressure) broadening**:
   quantum uncertainty and molecular collisions perturb energy levels, producing a **Lorentz profile**:

   $$\phi_L(\nu) = \frac{1}{\pi} \frac{\gamma_L}{(\nu - \nu_0)^2 + \gamma_L^2}$$

   with wide power-law wings $\propto (\nu - \nu_0)^{-2}$.
2. **Thermal Doppler broadening**:
   Maxwellian velocity distribution of gas molecules produces a **Doppler Gaussian profile**:

   $$\phi_D(\nu) = \frac{1}{\sqrt{\pi} \Delta\nu_D} \exp\left( -\frac{(\nu - \nu_0)^2}{\Delta\nu_D^2} \right), \quad \Delta\nu_D = \frac{\nu_0}{c}\sqrt{\frac{2 k_B T}{m}}$$

   dominating the narrow line core.

## the voigt profile

the convolution of thermal Gaussian motion with collisional Lorentzian damping yields the **Voigt profile**:

$$\phi_V(\nu) = \int_{-\infty}^\infty \phi_D(\nu') \phi_L(\nu - \nu') \, d\nu' = \frac{1}{\sqrt{\pi}\Delta\nu_D} H(a, u)$$

where $u = (\nu - \nu_0)/\Delta\nu_D$ is normalized frequency, $a = \gamma_L / \Delta\nu_D$ is the damping parameter, and $H(a, u)$ is the **Voigt function**:

$$H(a, u) = \frac{a}{\pi} \int_{-\infty}^\infty \frac{e^{-y^2}}{(u - y)^2 + a^2} \, dy$$

evaluated in atmospheric codes (TauREx, petitRADTRANS) via the Faddeeva function $w(z) = e^{-z^2}\text{erfc}(-iz)$.

## as taught on 2026-11-03 (slides 56 to 60 of POD_CA26 Lecture 4, after Liou)

in a plane-parallel atmosphere only the vertical direction varies. with the normal optical depth measured **downward** from the top, $\tau = \int_z^\infty k\rho\,dz'$, and $\mu = \cos\theta$ from the upward normal,

$$\mu\frac{dI(\tau;\mu,\phi)}{d\tau} = I(\tau;\mu,\phi) - J(\tau;\mu,\phi).$$

for a finite atmosphere between $\tau = 0$ (top) and $\tau = \tau^\ast$ (bottom):
- **upward** ($\mu > 0$), multiply by $e^{-\tau/\mu}$ and integrate from $\tau$ to $\tau^\ast$,

  $$I(\tau;\mu,\phi) = I(\tau^*;\mu,\phi)\,e^{-(\tau^*-\tau)/\mu} + \int_\tau^{\tau^*} J(\tau';\mu,\phi)\,e^{-(\tau'-\tau)/\mu}\,\frac{d\tau'}{\mu}.$$

- **downward**, replace $\mu$ by $-\mu$ and integrate from 0 to $\tau$,

  $$I(\tau;-\mu,\phi) = I(0;-\mu,\phi)\,e^{-\tau/\mu} + \int_0^{\tau} J(\tau';-\mu,\phi)\,e^{-(\tau-\tau')/\mu}\,\frac{d\tau'}{\mu}.$$

- **emergent at the top** ($\tau = 0$), surface term plus atmosphere,

  $$I(0;\mu,\phi) = I(\tau^*;\mu,\phi)\,e^{-\tau^*/\mu} + \int_0^{\tau^*}J(\tau';\mu,\phi)\,e^{-\tau'/\mu}\,\frac{d\tau'}{\mu},$$

  and **at the bottom** ($\tau = \tau^\ast$), $I(\tau^\ast;-\mu,\phi) = I(0;-\mu,\phi)\,e^{-\tau^\ast/\mu} + \int_0^{\tau^\ast}J(\tau';-\mu,\phi)\,e^{-(\tau^\ast-\tau')/\mu}\,d\tau'/\mu$.

slide 60 drops the minus signs in the top exponentials and writes the bottom boundary term as $I(\tau^\ast;-\mu,\phi)$, it must be $I(0;-\mu,\phi)$, the downward light entering at the top (my check, follows from the downward solution above). with $J = B(T)$ the emergent formula is the one at the top of this zettel.

## figures

![comp 2026-11-03 p56 plane parallel](../../assets/images/comp_2026-11-03_p56_plane_parallel.png)
*geometry of a plane-parallel atmosphere, zenith angle $\theta$ and azimuth $\phi$* (slide 56 of POD_CA26 Lecture 4)

![comp 2026-11-03 p45 lorentz doppler](../../assets/images/comp_2026-11-03_p45_lorentz_doppler.png)
*Lorentz and Doppler shapes for the same intensity and width* (slide 45)

![Voigt profile|500](https://commons.wikimedia.org/wiki/Special:FilePath/VoigtPDF.svg?width=600)
*centred Voigt profiles with the same FWHM, Gaussian and Lorentzian as the limits* ([Commons file page](https://commons.wikimedia.org/wiki/File:VoigtPDF.svg), Shiyu Ji, CC BY-SA 4.0, as used on the Wikipedia article [Voigt profile](https://en.wikipedia.org/wiki/Voigt_profile))

## wikipedia definitions

- **Radiative transfer**. energy transfer by electromagnetic radiation through a medium, through absorption, emission and scattering. ([Wikipedia](https://en.wikipedia.org/wiki/Radiative_transfer))
- **Voigt profile**. the convolution of a Lorentzian and a Gaussian, used for lines broadened by both collisions and thermal motion. ([Wikipedia](https://en.wikipedia.org/wiki/Voigt_profile))

## see also

- [[Computational_Astrophysics_MOC]]
- [[07_Atmospheric_Radiative_Transfer_and_Line_Profiles]]
- [[Exoplanet atmospheric retrieval and TauREx framework]]
- [[Exoplanet atmospheric scale height and transmission spectroscopy]]
- [[Beer-Bouguer-Lambert law and Schwarzschild's equation, extinction and thermal emission along a path]]
- [[Line broadening in planetary atmospheres, natural, pressure and Doppler, and where each dominates]]
- [[Kirchhoff's law, emissivity equals absorptivity, grey bodies and local thermodynamic equilibrium]]



## Vault Connections

- **Prof source**: POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf, slides 44 to 60

## Linked References

- [[Exoplanet atmospheric retrieval and TauREx framework]]
- [[Exoplanet atmospheric scale height and transmission spectroscopy]]
- [[Computational_Astrophysics_MOC]]


