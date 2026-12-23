---
layout: "default"
title: "Grating equation"
---
the workhorse equation of every spectrograph. relates the diffraction angle $\theta$, the incidence angle $i$, the groove spacing $d = 1/\rho$, the wavelength $\lambda$, and the diffraction order $m$.

## the general form

$$\boxed{\, \sin\theta + \sin i = \rho\, m\, \lambda \,}$$

where:
- $\theta$ = diffraction angle (measured from the grating normal),
- $i$ = incidence angle (from the same normal),
- $\rho$ = groove density (lines per mm or per Å),
- $m$ = diffraction order ($\ldots, -2, -1, 0, +1, +2, \ldots$),
- $\lambda$ = wavelength.

for normal incidence $i = 0$, this reduces to $\sin\theta = \rho m\lambda$ or equivalently $d\sin\theta = m\lambda$.

the convention: $\theta$ and $i$ are both measured from the grating normal, with the same sign convention for both (both positive on the same side $\to$ Littrow, opposite signs $\to$ standard).

## the spectrum from a single line

a wavelength $\lambda_0$ sent through a grating produces:
- **$m = 0$**: undispersed, all $\lambda$ at the same angle. just a reflection of the slit image, used for alignment.
- **$m = \pm 1$**: first-order spectra on each side of $m = 0$. red diffracted further than blue (since $\sin\theta \propto \lambda$ at fixed $m$).
- **$m = \pm 2, \pm 3, \dots$**: higher orders, more spread, fainter.

so a multi-wavelength source produces a sequence of spectra at successively higher orders, separated by zero-order images.

## order overlap

the danger: at angle $\theta$, multiple wavelengths satisfy the grating equation simultaneously:

$$\rho\sin\theta = 1 \cdot \lambda_1 = 2 \cdot \lambda_2 = 3 \cdot \lambda_3 = \dots$$

so a given pixel contains $\lambda_1$ from $m = 1$ + $\lambda_1/2$ from $m = 2$ + $\lambda_1/3$ from $m = 3$ + .... example: $\lambda_1 = 6000$ Å in $m = 1$ overlaps with $3000$ Å in $m = 2$. need to **block** the unwanted orders.

solutions:
- **order-sorting filters**: bandpass filters that pass only the wanted order in your wavelength range.
- **cross-disperser** (echelle gratings): a second dispersing element perpendicular to the first separates orders in 2D.

## free spectral range

the wavelength range in a single order before it overlaps with the next:

$$\Delta\lambda_{FSR} = \lambda/m$$

at high $m$ (echelle), the FSR is small and orders pile up densely. needs a cross-disperser. at $m = 1$, FSR $= \lambda$, simpler instrument.

## blaze

the diffraction efficiency peaks where the grating's single-slit envelope is centred on the chosen order. a **blazed grating** (sawtooth groove profile) is engineered so the envelope peaks at a chosen wavelength in a chosen order, the **blaze wavelength** $\lambda_B$. see [[Blazed gratings]].

<!-- spec-figures -->
## Figures

![spec slide06 d sin m m 0](../../assets/images/spec_slide06_d_sin_m_m_0.png)
*Orders m = 0, 1, 2 for one line, Ciroi's slides* (slide 6)

![spec slide08 4400 5500 6500 4400 5500](../../assets/images/spec_slide08_4400_5500_6500_4400_5500.png)
*Orders for three wavelengths, overlap, Ciroi's slides* (slide 8)

![spec slide09 grating orders](../../assets/images/spec_slide09_grating_orders.png)
*Grating orders -2 to +2, Ciroi's slides* (slide 9)

![spec slide10 density of grating lines inclination](../../assets/images/spec_slide10_density_of_grating_lines_inclination.png)
*Grating equation, groove density and incidence angle, Ciroi's slides* (slide 10)
<!-- /spec-figures -->

## see also

- [[Single slit diffraction]]
- [[N-slit interference and gratings]]
- [[Blazed gratings]]
- [[Dispersion and spectral resolution]]
- [[Spectrograph design]]
- [[Echelle spectroscopy]]

---

### Astronomical Spectroscopy Diagnostic Panels

![spec optics p03](../../assets/images/spec_optics_p03.png)
*Diffraction grating geometry: optical path difference $\Delta = d(\sin\alpha + \sin\beta) = m\lambda$ between adjacent grooves of spacing $d$.*


![spec optics p08](../../assets/images/spec_optics_p08.png)
*Angular dispersion $\frac{d\beta}{d\lambda} = \frac{m}{d\cos\beta}$ and linear reciprocal dispersion $P = \frac{d\lambda}{dx} = \frac{d\cos\beta}{m f_{\rm cam}}$ at the detector plane.*



## Vault Connections

- **Prof source**: intro_spec.pdf, slides 6, 8, 9, 10

## Linked References

- [[Blazed gratings]]
- [[Dispersion and spectral resolution]]
- [[Echelle spectroscopy]]
- [[N-slit interference and gratings]]
- [[Single slit diffraction]]
- [[Spectrograph design]]
- [[Spectrograph types]]
- [[Astronomical_Spectroscopy_MOC]]


