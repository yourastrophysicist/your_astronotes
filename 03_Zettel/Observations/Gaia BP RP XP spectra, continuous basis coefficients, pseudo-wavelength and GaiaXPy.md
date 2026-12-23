---
layout: "default"
title: "Gaia BP RP XP spectra, continuous basis coefficients, pseudo-wavelength and GaiaXPy"
---
# Gaia BP RP XP spectra, continuous basis coefficients, pseudo-wavelength and GaiaXPy

Gaia's Blue and Red Photometers (BP and RP) disperse light into low-resolution spectra called XP spectra. Rather than publishing flux arrays on a fixed wavelength grid, Gaia DR4 publishes each mean spectrum in `xp_continuous_mean_spectrum` as a vector of continuous basis coefficients.

In the internal calibration, an observed spectrum $h_{s,k}$ of source $s$ in calibration unit $k$ is modelled as a discrete convolution of the mean spectrum written as a sum of basis functions $\varphi_n$ on a pseudo-wavelength grid $u$ (Eq. 5.1):

$$h_{s,k}(u_i) = \sum_{n=0}^{N} b_{s,n} \sum_{j=-J}^{J} A_k(u_i, u_{i+j})\, \varphi_n(u_{i+j}), \qquad A_k(u_i,u_{i+j}) = \sum_{l=0}^{L} c_{jl}\, \psi_l(u_i - u_\mathrm{ref})$$

In DR4, the mean spectra use cubic B-splines on the pseudo-wavelength range $[0, 59]$, and the calibration functions $\psi_l$ also became cubic B-splines with a non-uniform knot sequence plus an across-scan (AC) flux-loss term. The internal calibration used 14.3 million non-variable, isolated calibrators with $5.0 < G < 17.0$ and $-0.6 < G_{BP}-G_{RP} < 5.0$, covering about 120 billion epoch spectra.

To connect internal coefficients to physical spectral energy distributions (SEDs), the external instrument model maps an SED vector $\mathbf{s}$ through the line spread function, dispersion and response via a linear kernel $\mathbf{K}$:

$$\mathbf{b} = \mathbf{D}^{-1}(\mathbf{M}\cdot\mathbf{s}) = \mathbf{K}\cdot\mathbf{s}$$

The model parameters are fitted by Differential Evolution and MCMC against spectrophotometric standard stars (SPSS), supplemented by quasars, planetary nebulae and very red PVL stars, yielding 1000 accepted instrument models per photometer. Because inverting $\mathbf{K}$ to recover an SED is ill-conditioned, DR4 provides both a standard "Hard Quenching" inverse and value-added Tikhonov-regularised inverse bases.

Users work with the coefficients through the Python package GaiaXPy. It provides a simulation mode (converting an input SED into XP coefficients with covariance) and a calibration mode (converting published XP coefficients into externally calibrated sampled spectra).

## Source
- doc p. 410 to p. 412 (internal XP calibration and cubic B-spline mean spectra)
- doc p. 418 to p. 419 (external instrument model, inversion bases and GaiaXPy)

## See Also
- [[04_Photometric_Processing_G_BP_RP]]
- [[Gaia DR4 epoch photometry and epoch XP spectra, what is calibrated and what is not]]
- [[Gaia internal photometric calibration, bootstrap reference fluxes and the LS1 LS2 SS chain]]
- [[GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones]]
- [[Gaia_DR4_MOC]]
