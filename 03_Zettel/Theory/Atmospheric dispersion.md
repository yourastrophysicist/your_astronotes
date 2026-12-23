---
layout: "default"
title: "Atmospheric dispersion"
---
the atmospheric refractive index $n(\lambda)$ depends on wavelength: blue light is bent slightly more than red light. the consequence at $z > 0$ is that a white-light star image is **stretched into a small spectrum** along the radial direction. for high-resolution imaging or slit spectroscopy at high airmass, this has to be corrected.

## the geometry

refraction angle (see [[Atmospheric refraction]]):

$$R(\lambda) \approx (n_0(\lambda) - 1)\tan z$$

since $n_0(\lambda) - 1$ varies with wavelength, $R(\lambda)$ does too. the differential between two wavelengths $\lambda_1$ and $\lambda_2$:

$$\Delta R = R(\lambda_1) - R(\lambda_2) = [n_0(\lambda_1) - n_0(\lambda_2)]\tan z$$

typical magnitude:
- $z = 30°$: $\Delta R(B \to R) \sim 1''$
- $z = 45°$: $\sim 1.5''$
- $z = 60°$: $\sim 3''$
- $z = 75°$: $\sim 5''$ (very bad)

## the practical impact

### imaging

a single-band image is unaffected (only one $\lambda$ to bend). but a wide-band image, especially in white light or with broad filters at high airmass, has chromatic PSF elongation.

at high airmass and broadband UBV photometry, the PSF becomes asymmetric, with the blue end of the PSF higher in altitude than the red. distorts photometric centroids and contaminates color measurements.

### slit spectroscopy

at fixed slit orientation, light at different wavelengths enters the slit through different paths through the atmosphere. if the slit is **not** aligned with the parallactic angle (the great circle from zenith to source), the blue and red ends of the spectrum vignette differently as they leak past the slit edges.

practical fixes in long-slit spectroscopy (Cassata 2026 sec 7):
1. **observe at high elevation**: low $z$ and low airmass minimize $\Delta R \propto \tan z$ (and also keep atmospheric seeing lower, since $\text{FWHM} \propto X^{3/5}$).
2. **align the slit to the parallactic angle $q$** (modulo $180^\circ$) near mid-exposure, so dispersion falls along the slit rather than across it; see [[Alt-azimuth ↔ equatorial transformations]] for $\tan q = \sin h / (\tan\phi\cos\delta - \sin\delta\cos h)$.
3. **track $q$ for point sources**: adjust slit PA between exposures or continuously. for **extended sources** (e.g. a galaxy aligned along its major axis), rotating the slit changes the physical region sampled, so keep a fixed PA and instead observe at high elevation, use an ADC, or widen the slit.
4. **use a wider slit**: reduces chromatic slit losses, at the cost of lower spectral resolving power $R = \lambda/\Delta\lambda$ and more sky background.
5. **use an ADC**: cancels dispersion before light enters the slit, especially important in the blue/UV and at large $z$.

Source 2026: [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) sec 7; 1.2 slides 30-31.

### IFU spectroscopy

integral-field spectrographs (IFUs) are not vulnerable in the same way (no slit), but the chromatic PSF still complicates spaxel-level extraction.

## atmospheric dispersion correctors (ADCs)

for high-resolution imaging at $z > 30°$, an **ADC** is mandatory. it consists of a counter-rotating prism pair, each prism producing equal and opposite chromatic deviation. by adjusting their relative orientation, the net dispersion of the system equals $-\Delta R(\lambda)$ for the current zenith distance, cancelling the atmospheric dispersion at the focal plane.

modern AO instruments (NACO, SPHERE, KECK NIRC2) all include an ADC.

## sources of $n(\lambda)$

the refractive index of dry air at standard $T, P$:

$$n_0(\lambda) - 1 \approx 287.6 \times 10^{-6} \left[1 + 1.6 \times 10^{-2}/(\lambda^2/\mu m^2)\right]$$

weakly chromatic in the optical, more strongly so in the UV. water vapour adds a small correction.

## see also

- [[Atmospheric refraction]]
- [[Earth atmosphere for observations]]
- [[Adaptive optics overview]]
- [[Point Spread Function (PSF)]]
- [[Filter systems and bandpasses]]
