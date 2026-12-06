---
layout: "default"
title: "Spectrograph design"
---
a spectrograph has five essential components in this order: **slit, collimator, dispersing element (grating), camera, detector**. understanding each role is necessary to follow the resolution + dispersion derivations and to build a sensible instrument.

## the optical layout (Boller & Chivens classical layout)

light path:
1. **telescope** focuses an image of the source onto the **slit** at the focal plane.
2. **slit** truncates the angular field to a narrow strip of width $s$.
3. **collimator** (focal length $f_{\rm coll}$, diameter $D_{\rm coll}$) renders the diverging beam parallel.
4. **grating** disperses the parallel beam by wavelength.
5. **camera** (focal length $f_{\rm cam}$, diameter $D_{\rm cam}$) refocuses the dispersed beam.
6. **detector** (CCD) records the image of the slit at each wavelength as a 2D image.

the result on the CCD: along one axis, **wavelength** ($\propto x$); along the orthogonal axis, **spatial position along the slit** ($\propto y$).

## key parameters per element

- **slit width** $s = \alpha\, f_{\rm tel}$ where $\alpha$ is the angular slit width on the sky and $f_{\rm tel}$ is the telescope focal length. typical $\alpha = 1''$ to $3''$, matched to seeing.
- **collimator focal length** $f_{\rm coll}$: fixed by mechanical layout. typical $\sim 200$ to $500$ mm.
- **collimator beam size** $D_{\rm coll} = f_{\rm coll}/F_{\rm tel} \cdot D_{\rm tel}$ where $F_{\rm tel} = f_{\rm tel}/D_{\rm tel}$ is the telescope focal ratio. typical $\sim 50$ to $200$ mm.
- **grating size** $W$: the width of the illuminated grating, $\sim D_{\rm coll}$. determines $R$ via $R = \rho m W$.
- **grating $\rho$**: lines per mm, typical $50$ to $1200$ for first-order; very high for echelle.
- **camera focal length** $f_{\rm cam}$: typical similar to or smaller than $f_{\rm coll}$.
- **detector pixel size** $\Delta x$: typical $15\,\mu$m. pixel scale = $f_{\rm cam}^{-1}$ in radians/pixel.

## sampling the slit on the detector

the slit image at the detector has size:
$$s' = s\,(f_{\rm cam}/f_{\rm coll})$$

this is the **width of a spectral line** on the detector (in mm). divided by the dispersion (in Å/mm), it gives the spectral linewidth $\Delta\lambda$.

Nyquist sampling: $s'$ should span $\ge 2$ pixels. if narrower, the spectrum is undersampled and interpolation can introduce aliasing.

## the F-number matching

an efficient spectrograph has $F_{\rm coll} = F_{\rm tel}$, so the collimator captures the full beam from the telescope. this is the **F-number matching condition**. when satisfied, $D_{\rm coll}$ is just the projected pupil of the telescope at the slit.

## throughput (efficiency)

end-to-end throughput is the product:
$$\eta_{\rm tot} = \eta_{\rm slit} \cdot \eta_{\rm coll} \cdot \eta_{\rm grat} \cdot \eta_{\rm cam} \cdot \eta_{\rm CCD}$$

typical values:
- $\eta_{\rm slit} \approx 0.5$ to $0.8$ (depending on slit width vs seeing).
- $\eta_{\rm coll}, \eta_{\rm cam} \approx 0.8$ each (anti-reflection coatings).
- $\eta_{\rm grat} \approx 0.6$ at blaze.
- $\eta_{\rm CCD} \approx 0.9$ with modern back-illuminated.

so $\eta_{\rm tot} \approx 0.2$ to $0.3$ at peak. spectrographs are inefficient compared to imaging, since the slit alone throws away most of the photons.

## examples

- **Boller & Chivens** at Asiago T120: classical low-resolution longslit, $R \sim 1000$ to $5000$.
- **DOLORES** at TNG: longslit + multi-object, $R \sim 1000$ to $4000$.
- **X-shooter** at VLT: simultaneous UV-VIS-NIR longslit echelle, $R \sim 4000$ to $10\,000$.
- **HARPS** at La Silla: high-resolution echelle for radial velocities, $R = 115\,000$.
- **MUSE** at VLT: panoramic IFU, $R \sim 1700$ to $3500$, $1' \times 1'$ field.

<!-- spec-figures -->
## Figures

![spec_slide11_boller_chivens_spectrograph_t120_asiago.png](../../assets/images/spec_slide11_boller_chivens_spectrograph_t120_asiago.png)
*Boller & Chivens spectrograph of the Asiago T120, Ciroi's slides* (slide 11)
<!-- /spec-figures -->

## see also

- [[Grating equation]]
- [[Dispersion and spectral resolution]]
- [[Spectrograph types]]
- [[Echelle spectroscopy]]
- [[Multi-object spectroscopy MOS]]
- [[Integral-field spectroscopy IFU]]
- [[Wavelength calibration]]
- [[Flux calibration]]
- [[Spectrum reduction pipeline]]
- [[Atmospheric seeing]] — what sets the slit width
- [[CCD detectors and SNR]]

---

### Astronomical Spectroscopy Diagnostic Panels

![spec_optics_p26.png](../../assets/images/spec_optics_p26.png)
*Classical slit spectrograph optical layout: entrance slit, collimator mirror/lens, diffraction grating, camera optics, and detector array.*

![spec_optics_p32.png](../../assets/images/spec_optics_p32.png)
*Echelle spectrograph architecture: high-blaze coarse grating ($R2/R4$) operated in high orders ($m \sim 30-100$) cross-dispersed with a prism or grism.*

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

- [[Blazed gratings]]
- [[Dispersion and spectral resolution]]
- [[Echelle spectroscopy]]
- [[Flux calibration]]
- [[Grating equation]]
- [[Multi-object spectroscopy MOS]]
- [[N-slit interference and gratings]]
- [[Single slit diffraction]]
- [[Spectrograph types]]
- [[Spectrum reduction pipeline]]
- [[Wavelength calibration]]
- [[Astronomical_Spectroscopy_MOC]]
- [[Astrophysics_of_Galaxies_MOC]]

