---
title: "Forward model and inverse retrieval, the transmission and emission equations a retrieval code solves"
type: zettel
created: 2026-11-24
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - exoplanets
  - retrieval
  - radiative-transfer
---

# Forward model and inverse retrieval, the transmission and emission equations a retrieval code solves

> *A forward model turns atmospheric parameters into a spectrum. A retrieval runs it thousands of times inside a sampler to go back from the spectrum to the parameters.*

## Forward and inverse (slide 17)
- **Forward modelling**: parameters, through an atmospheric model, to a spectrum. The fit to the data is often judged by hand.
- **Inverse retrieval**: derive the parameters from the data. The models are usually simpler, but the statistical fit is better constrained.
- Example on the slide, a JWST free retrieval (H$_2$O, CO$_2$, CO, H$_2$S, clouds) with $\chi^2/N_{\rm obs} = 1.06$ and flat residuals (Fu et al. 2024, Nature 632, 752).

## Transmission (slide 19)
Optical depth of molecule $m$ along the limb at impact height $z$,

$$\tau_{\lambda,m}(z) = 2\int_0^{l(z)}\varsigma_m(\lambda)\,\chi_m(z)\,\rho_N(z)\,dl, \qquad I_\lambda(z) = I_\lambda(0)\,e^{-\tau_\lambda(z)},$$

with cross section $\varsigma_m$, mixing ratio $\chi_m$ and number density $\rho_N$. The 2 counts both halves of the chord (my check). Equivalent atmospheric depth and transit depth,

$$\alpha_\lambda = 2\int_0^{z_{\max}}(R_p+z)\left(1-e^{-\tau_\lambda(z)}\right)dz, \qquad \delta_\lambda = \frac{R_p^2+\alpha_\lambda}{R_*^2}.$$

$\alpha_\lambda$ is the area of the annulus $2\pi(R_p+z)\,dz$ weighted by its absorptivity, with the $\pi$ dropped from both terms (my check).

## Emission (slide 19)

$$\mu\frac{dI_\lambda}{d\tau} = I_\lambda - B_\lambda(T), \qquad I_\lambda(0) = B_\lambda(T_s)e^{-\tau_s} + \int_{\tau_s}^0 B_\lambda(\tau)\frac{\partial\mathcal T_\lambda}{\partial\tau}d\tau, \qquad \frac{F_P}{F_*} = \frac{I_\lambda(0,\mu=1)}{I_*}\left(\frac{R_P}{R_*}\right)^2 .$$

$\mathcal T_\lambda = e^{-\tau}$ is the transmittance, so the integral is $\int_0^{\tau_s}B_\lambda e^{-\tau}d\tau$, the Schwarzschild solution (my check, [[Beer-Bouguer-Lambert law and Schwarzschild's equation, extinction and thermal emission along a path]]).

Mean global temperature profile, internal heat plus stellar irradiation,

$$T^4(\tau) = \frac{3T_{\rm int}^4}{4}\left(\frac23+\tau\right) + \frac{3T_{\rm irr}^4}{4}\,\xi_{\gamma_1}(\tau),$$

the Guillot (2010) profile (my attribution).

## Why it matters for computing (mine)
Every term is a numerical integral over a layered atmosphere, and a sampler calls it $10^4$ to $10^6$ times. That cost is why forward models are kept simple and why the deck turns to faster sampling with machine learning ([[Exoplanet atmospheric retrieval and TauREx framework]]).

**Size of the signal (mine).** Five scale heights of $H \approx 500$ km on a hot Jupiter around a Sun-like star add $\Delta\delta \approx 2R_p\cdot5H/R_\ast^2 \approx 7\times10^{-4}$, the few hundred ppm range of the slide 17 spectrum.

## Figures

![comp 2026-11-24 p17 forward inverse](../../assets/images/comp_2026-11-24_p17_forward_inverse.png)
*Forward model and inverse retrieval* (slide 17 of POD_CA26 Lecture 5)

![comp 2026-11-24 p19 forward model equations](../../assets/images/comp_2026-11-24_p19_forward_model_equations.png)
*The atmospheric modelling equations* (slide 19)

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-24 Computational Astrophysics, Lecture 11
- **Prof source**: POD_CA26_Lecture5_Retrieval_frameworks.pdf, slides 17 and 19
- [[Exoplanet atmospheric retrieval and TauREx framework]]
- [[Exoplanet atmospheric scale height and transmission spectroscopy]]
- [[Atmospheric radiative transfer equation and Voigt profile]]
- [[Two routes to exoplanet atmospheres, transmission in transit and emission from young hot planets]]
