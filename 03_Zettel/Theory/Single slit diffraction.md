---
layout: "default"
title: "Single slit diffraction"
---
the starting point of grating physics: a single slit of width $b$ illuminated by a plane wave of wavelength $\lambda$ produces a Fraunhofer diffraction pattern at infinity (or at the focus of a lens).

## the intensity pattern

at angle $\theta$ from the slit normal:

$$I(\theta) = A_0^2 \frac{\sin^2\beta}{\beta^2}, \quad \beta = \frac{\pi}{\lambda} b\sin\theta$$

central maximum at $\theta = 0$ (most of the energy). zeros where $\sin\beta = 0$ but $\beta \ne 0$, i.e. $\beta = \pm\pi, \pm 2\pi, \dots, m\pi$:

$$\boxed{\, b\sin\theta = m\lambda \quad m = \pm 1, \pm 2, \dots \quad\text{(zeros)}\,}$$

between consecutive zeros, secondary maxima with rapidly decreasing amplitude (about $4.7\%$ of the central peak for the first secondary).

## the angular width of the central peak

the central peak extends from the first zero on one side to the first zero on the other:

$$\Delta\theta_{\rm central} = 2\lambda/b$$

narrower for wider slits, broader for narrower slits. classical Heisenberg-style position-momentum relation in optics.

## why this matters for spectroscopy

every component of a spectrograph (slit, grating, camera) has a finite aperture, so each contributes a single-slit diffraction envelope to the final image. the slit at the focal plane sets the **slit-image** width on the detector; the dispersing element (grating) introduces the second envelope.

in particular, the **grating envelope**: each individual groove of an N-slit grating diffracts as a single slit of width $b$, modulating the otherwise sharp grating maxima. the result is the [[N-slit interference and gratings]] pattern: sharp principal maxima sitting *under* a single-slit envelope.

this envelope is what makes the **blazed grating** useful: by tilting the groove face you shift the single-slit envelope to peak at a chosen order/wavelength, dramatically increasing throughput there.
## Figures

![spec slide02 b i a0 2 sin](../../assets/images/spec_slide02_b_i_a0_2_sin.png)
*Single slit diffraction, Ciroi's slides* (slide 2)

![wiki Single slit diffraction graph](../../assets/images/wiki_Single_slit_diffraction_graph.png)
*[Single-slit-diffraction-graph.svg](https://commons.wikimedia.org/wiki/File:Single-slit-diffraction-graph.svg), Nmurdoch, Public domain, via Wikimedia Commons.*
<!-- /spec-figures -->

## see also

- [[N-slit interference and gratings]]
- [[Grating equation]]
- [[Blazed gratings]]
- [[Spectrograph design]]
- [[Dispersion and spectral resolution]]
- [[Rayleigh criterion]]



## Vault Connections

- **Prof source**: intro_spec.pdf, slide 2

## Linked References

- [[Blazed gratings]]
- [[Dispersion and spectral resolution]]
- [[Grating equation]]
- [[N-slit interference and gratings]]
- [[Astronomical_Spectroscopy_MOC]]


