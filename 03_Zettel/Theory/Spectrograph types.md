---
layout: "default"
title: "Spectrograph types"
---
four main families of astronomical spectrograph, each optimised for a different regime: longslit, echelle, multi-object (MOS), and integral-field (IFU). knowing which one to use is half the answer to "how would you measure this object?"

## longslit

the simplest, most common. a long narrow slit lies along the focal plane; everything that falls within the slit is dispersed simultaneously by the grating, producing a 2D image: wavelength along $x$, slit position along $y$.

- **field**: a strip of width $\sim 1''$ to $3''$ and length $\sim 1$ to $10$ arcmin.
- **R**: $\sim 1000$ to $10\,000$ typically.
- **use cases**: single bright targets, point sources at known position; spatially resolved spectroscopy of extended objects (galaxies, planetary nebulae) along the slit.
- **examples**: Boller & Chivens, FOSC (Asiago), DOLORES (TNG), FORS2 (VLT).

best when you have a single target or want to study one cross-section of an extended object.

## echelle

uses **high-density gratings ruled at high blaze angle** ($\theta_B \sim 60°$ to $70°$) operating in **very high orders** ($m \sim 30$ to $100$). high $R$ in a compact instrument because $R = \rho m W$.

cross-disperser (a low-density grating perpendicular) separates the densely overlapping orders so the 2D detector image shows each order as a separate stripe.

- **R**: $\sim 30\,000$ to $200\,000$.
- **use cases**: high-precision radial velocities (exoplanets), stellar abundance analysis (chemical composition to $\sim 0.05$ dex), kinematics of stellar populations.
- **examples**: HARPS, HARPS-N, ESPRESSO, X-shooter (UV-VIS-NIR), HIRES.

cost: complex, expensive, only one target at a time. typical fiber-fed for stability.

## multi-object spectroscopy (MOS)

gets spectra of many targets simultaneously across a field. two main flavours:

- **slit-mask MOS**: a custom-cut mask with multiple short slits at the positions of pre-selected targets. each slit produces a longslit-like spectrum on the detector.
- **fiber-fed MOS**: optical fibers placed at target positions in the focal plane, leading to a row of fibers re-imaged onto a single grating. each fiber = one target.

- **R**: $\sim 1000$ to $5000$ usually, sometimes higher.
- **use cases**: galaxy redshift surveys (SDSS, DESI), cluster spectroscopy, large stellar samples (APOGEE).
- **examples**: SDSS BOSS/eBOSS, DESI, FMOS, 2dF, MOONS, 4MOST.

efficient: $\sim 10^3$ spectra simultaneously. the redshift-survey workhorse.

## integral-field spectroscopy (IFU)

gives a **datacube** $(x, y, \lambda)$: a spectrum at every spatial position in a 2D field. three IFU technologies:

- **lenslet array**: each spatial element is reimaged via a microlens to the spectrograph slit. example: SAURON, OSIRIS.
- **lenslets + fibers**: lenslets concentrate light onto a fiber bundle; fibers reformatted into a single linear pseudoslit. example: VIMOS-IFU, MaNGA, KMOS.
- **image slicer**: a stack of small mirrors slices the 2D field into thin strips; strips are realigned in a single line for the spectrograph. example: MUSE, KCWI, NIRSpec.

- **R**: $\sim 1000$ to $10\,000$ typically.
- **use cases**: kinematics of galaxies, AGN narrow-line regions, planetary nebulae, $z$-mapping of clusters, exoplanet host atmospheres.
- **examples**: MUSE (VLT), KCWI (Keck), MaNGA (SDSS-IV), VIMOS, NIRSpec IFU (JWST).

most powerful for extended sources but complex and heavy on data volume.

## comparison table

| type | targets per pointing | spatial information | typical R |
|---|---|---|---|
| longslit | 1 | strip along slit | $10^3$ to $10^4$ |
| echelle | 1 | none | $3\times 10^4$ to $2\times 10^5$ |
| MOS | $10^2$ to $10^3$ | none per target | $10^3$ to $10^4$ |
| IFU | 1 field | 2D map | $10^3$ to $10^4$ |

each modern observatory has multiple instruments to cover different regimes. a typical PhD-level proposal picks the spectrograph based on (target multiplicity) × (need for $R$) × (need for spatial info) × (wavelength range).

<!-- spec-figures -->
## Figures

![spec_slide16_longslit_spectroscopy.png](../../assets/images/spec_slide16_longslit_spectroscopy.png)
*Longslit spectroscopy, Ciroi's slides* (slide 16)

![spec_slide17_echelle_spectroscopy.png](../../assets/images/spec_slide17_echelle_spectroscopy.png)
*Echelle spectroscopy, Ciroi's slides* (slide 17)

![spec_slide18_multiobject_spectroscopy.png](../../assets/images/spec_slide18_multiobject_spectroscopy.png)
*Multiobject spectroscopy, Ciroi's slides* (slide 18)

![spec_slide19_integral_field_spectroscopy.png](../../assets/images/spec_slide19_integral_field_spectroscopy.png)
*Integral-field spectroscopy, Ciroi's slides* (slide 19)

![wiki_Spectrometer.png](../../assets/images/wiki_Spectrometer.png)
*lead figure of the Wikipedia article [Optical spectrometer](https://en.wikipedia.org/wiki/Optical_spectrometer). [Spectrometer.svg](https://commons.wikimedia.org/wiki/File:Spectrometer.svg), Jooja, CC BY-SA 4.0, via Wikimedia Commons.*
<!-- /spec-figures -->

## see also

- [[Spectrograph design]]
- [[Echelle spectroscopy]]
- [[Multi-object spectroscopy MOS]]
- [[Integral-field spectroscopy IFU]]
- [[Grating equation]]
- [[Dispersion and spectral resolution]]
- [[Survey resources for Obs Astro]]

## Vault Connections

- **Prof source**: intro_spec.pdf, slide 11


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Optical spectrometer|500](https://commons.wikimedia.org/wiki/Special:FilePath/Spectrometer.svg?width=600)
*Created with Inkscape* ([Commons file page](https://commons.wikimedia.org/wiki/File:Spectrometer.svg), Jooja, CC BY-SA 4.0, as used on the Wikipedia article [Optical spectrometer](https://en.wikipedia.org/wiki/Optical_spectrometer))

- **Optical spectrometer**. "An optical spectrometer (spectrophotometer, spectrograph or spectroscope) is an instrument used to measure properties of light over a specific portion of the electromagnetic spectrum, typically used in spectroscopic analysis to identify materials. The variable measured is most often the irradiance of the light but could also, for instance, be the polarization state." ([Wikipedia](https://en.wikipedia.org/wiki/Optical_spectrometer))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Dispersion and spectral resolution]]
- [[Echelle spectroscopy]]
- [[Integral-field spectroscopy IFU]]
- [[Multi-object spectroscopy MOS]]
- [[N-slit interference and gratings]]
- [[Spectrograph design]]
- [[Astronomical_Spectroscopy_MOC]]
- [[Astrophysics_of_Galaxies_MOC]]

