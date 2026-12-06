---
layout: "default"
title: "Wavelength calibration"
---
to convert a spectrum's $x$ axis from "pixels" to "Å" you need a known reference: a **comparison lamp** with bright lines at well-tabulated wavelengths.

## the procedure

1. **expose a comparison lamp** through the same optical path as the science target. typical lamps:
   - **HeAr** (helium + argon): coverage $3500$ to $9000$ Å.
   - **NeAr** (neon + argon): denser line forest in red, $5500$ to $10\,000$ Å.
   - **ThAr** (thorium + argon): standard in echelle for high-$R$ stability ($\sim$ thousand lines per order).
   - **CuAr**, **HgArXe**: specific instruments.
2. **identify lines** in the lamp spectrum: take a published lamp atlas with wavelengths and visually match prominent peaks.
3. **fit a polynomial** $\lambda(x) = \sum a_n x^n$ to the (pixel, wavelength) pairs. typical degree 3 to 5; higher-order needed for echelle covering wide $\lambda$.
4. **apply the polynomial** to convert science target's $x$-axis to wavelengths.
5. **check residuals**: for $R = 1000$, residuals should be $\lesssim 0.5$ Å. for $R = 50\,000$, $\lesssim 0.01$ Å.

## sources of error

- **flexure** between lamp and science exposures: instrument bends slightly under gravity as the telescope tracks. a $\sim 1$ pixel shift over a night is common in moderate-$R$ longslit. lamps must be taken **next to** science exposures in time.
- **temperature drift**: refractive-index variations over the night.
- **wrong line identification**: lamp atlas error, blend rejection.
- **fiber position scrambling** in MOS / IFU: each fiber needs its own calibration, slight differences in $\lambda$ vs pixel.

## strategies

- **stable instruments** (HARPS, ESPRESSO): vacuum-sealed and temperature-controlled to $0.001$ K. flexure negligible.
- **simultaneous calibration** (HARPS, NEID): a separate fiber illuminated by a lamp during science exposure to track drifts.
- **sky lines as wavelength reference**: the night-sky OH lines and $[OI]\,\lambda 5577$ provide secondary wavelength checks. especially useful in NIR where atmospheric features are dense.
- **gas absorption cells**: an iodine cell in the light path imprints absorption lines on the science spectrum, simultaneously calibrating wavelength to $0.1$ m/s precision (HIRES original RV technique).

## radial velocity precision

for radial-velocity measurements, wavelength calibration is the dominant systematic. modern echelles target $0.1$ m/s precision over years (Earth-mass exoplanets in habitable zones). this requires:
- ThAr or laser-frequency-comb (LFC) calibration.
- vacuum-stable spectrograph.
- heavy software pipeline correcting for instrument drift, barycentric motion, telluric absorption.

LFC: a femtosecond laser locked to an atomic clock provides a regular forest of "ruler" lines. used in HARPS, ESPRESSO. the gold standard for high-precision RV.

<!-- spec-figures -->
## Figures

![spec_slide16_longslit_spectroscopy.png](../../assets/images/spec_slide16_longslit_spectroscopy.png)
*Longslit spectroscopy, Ciroi's slides* (slide 16)

![wiki_Star_Spectroscope.png](../../assets/images/wiki_Star_Spectroscope.png)
*lead figure of the Wikipedia article [Astronomical spectroscopy](https://en.wikipedia.org/wiki/Astronomical_spectroscopy). [Star-Spectroscope.jpg](https://commons.wikimedia.org/wiki/File:Star-Spectroscope.jpg), Julius Scheiner, Public domain, via Wikimedia Commons.*
<!-- /spec-figures -->

## see also

- [[Spectrograph design]]
- [[Spectrum reduction pipeline]]
- [[Flux calibration]]
- [[Echelle spectroscopy]]
- [[Stellar velocity from Doppler shift]]
- [[Spectroscopic redshift from line shifts]]

## Vault Connections

- **Prof source**: intro_spec.pdf, slides 2 to 19


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Astronomical spectroscopy|500](https://commons.wikimedia.org/wiki/Special:FilePath/Star-Spectroscope.jpg?width=600)
*Lead figure of the Wikipedia article Astronomical spectroscopy* ([Commons file page](https://commons.wikimedia.org/wiki/File:Star-Spectroscope.jpg), Julius Scheiner, Public domain, as used on the Wikipedia article [Astronomical spectroscopy](https://en.wikipedia.org/wiki/Astronomical_spectroscopy))

- **Astronomical spectroscopy**. "Astronomical spectroscopy is the study of astronomy using the techniques of spectroscopy to measure the spectrum of electromagnetic radiation, including visible light, ultraviolet, X-ray, infrared and radio waves that radiate from stars and other celestial objects. A stellar spectrum can reveal many properties of stars, such as their chemical composition, temperature, density, mass, distance and luminosity." ([Wikipedia](https://en.wikipedia.org/wiki/Astronomical_spectroscopy))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Flux calibration]]
- [[Multi-object spectroscopy MOS]]
- [[Spectrograph design]]
- [[Spectroscopic redshift from line shifts]]
- [[Spectrum reduction pipeline]]
- [[Stellar velocity from Doppler shift]]
- [[Astronomical_Spectroscopy_MOC]]

