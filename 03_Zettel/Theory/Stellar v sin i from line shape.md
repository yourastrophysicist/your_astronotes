---
layout: "default"
title: "Stellar v sin i from line shape"
---
a star rotating at equatorial speed $V$ presents its near limb moving toward the observer (blueshift) and far limb away (redshift). disk-integrated, this distributes the line over a characteristic **two-horned profile** with sharp edges at $\pm v\sin i$. measuring this profile gives $v\sin i$, where $i$ is the unknown inclination.

## the rotational profile

the disk-integrated line profile, including limb darkening:
$$\phi_{\rm rot}(v) = \frac{2}{\pi v\sin i}\left[(1 - \beta)\sqrt{1 - (v/v\sin i)^2} + \beta(1 - (v/v\sin i)^2)\right]$$

with $\beta$ the limb-darkening parameter. dominant feature: **sharp edges at $\pm v\sin i$**, with a cusp profile in between.

## measuring $v\sin i$

three main methods:

### Fourier transform method (Carroll 1933, Gray 2008)
the rotational profile has zeros in Fourier space at predictable locations. measuring these zeros gives $v\sin i$ directly, robust against macroturbulence (which has a different Fourier signature).

modern method of choice for high-precision $v\sin i$ in echelle spectra.

### profile-shape fitting
fit a parameterised rotational + macroturbulence + Gaussian (for thermal + microturbulence) convolution model to a clean line. several parameters; degeneracies.

### cross-correlation function (CCF) width
cross-correlate observed spectrum with a template; CCF width $\propto v\sin i$ (after subtracting other broadening contributions). simpler, less precise.

## requirements

- **high resolution**: $R \gtrsim 30\,000$ for $v\sin i = 5$ km/s; $R \gtrsim 100\,000$ for $v\sin i \lesssim 1$ km/s.
- **sharp lines**: choose lines with low Doppler + microturbulence widths. metal lines in cool stars work well.
- **isolated lines**: avoid blends.

## values for common stars

| star type | typical $v\sin i$ (km/s) |
|---|---|
| O5 V | 100 to 400 |
| B0 V | 100 to 300 |
| A0 V | 100 to 200 |
| F5 V | 10 to 50 |
| G2 V (Sun) | $\sim 2$ |
| K0 V | $\sim 3$ |
| M5 V | $\sim 5$ |
| Be stars | $\sim 200$ to $500$ (near breakup) |
| WR stars | $\sim 100$ to $500$ (winds dominate) |

## the $\sin i$ ambiguity

we measure $v\sin i$, not $V$. for a single star, $i$ is unknown. for ensemble:
- assuming **random orientations**, $\langle V\rangle = (4/\pi)\langle v\sin i\rangle$.
- statistical de-projection valid for large samples.

for individual stars with known $i$ (eclipsing binaries, transiting planets via Rossiter-McLaughlin), $V$ recovered.

## the macroturbulence-rotation degeneracy

both rotation and **macroturbulence** ([[Macroturbulence]]) broaden lines without changing equivalent width. they have **different shapes**:
- rotation: two-horned profile with sharp edges at $\pm v\sin i$.
- macroturbulence: smooth Gaussian-like profile.

separable at high resolution + Fourier method. fit both as free parameters.

## astronomical implications

### stellar evolution
rotation rate evolves: young stars rotate fast, magnetic braking slows them. **gyrochronology** uses rotation rate to age low-mass MS stars from $\sim 100$ Myr to $\sim 5$ Gyr.

### exoplanet host alignment
the **Rossiter-McLaughlin effect**: planet transits occult different velocity components of the rotating star, producing an apparent RV signature whose shape gives the planet-star spin alignment angle. used to discover misaligned (and even retrograde) hot Jupiters.

### Be and WR stars
extreme rotators near critical breakup. used to identify rapidly rotating binaries, primordial fast rotators.

<!-- spec-figures -->
## Figures

![spec_notes_fig4-04_on_the_left_the_stellar_disk.png](../../assets/images/spec_notes_fig4-04_on_the_left_the_stellar_disk.png)
*Figure 4.4 of Ciroi's notes: On the left: the stellar disk projected on the sky. On the right: the pole P view of the star.* (notes p. 50)

![wiki_Achernar.png](../../assets/images/wiki_Achernar.png)
*lead figure of the Wikipedia article [Be star](https://en.wikipedia.org/wiki/Be_star). [Achernar.svg](https://commons.wikimedia.org/wiki/File:Achernar.svg), Fred the Oyster*
<!-- /spec-figures -->

## see also

- [[Rotational broadening]]
- [[Stellar velocity from Doppler shift]]
- [[Macroturbulence]]
- [[Microturbulence]]
- [[Velocity dispersion from line width]]
- [[Echelle spectroscopy]]
- [[Voigt profile]]
- [[Emission line stars]]

## Vault Connections

- **Prof source**: intro_spec.pdf and notes_28Jul2021.pdf


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Stellar rotation|500](https://commons.wikimedia.org/wiki/Special:FilePath/Achernar.svg?width=600)
*Shape of w:en:Achernar. there is a disk of gas near equator* ([Commons file page](https://commons.wikimedia.org/wiki/File:Achernar.svg), Fred the Oyster iThe source code of this SVG is valid. This vector image was created with Adobe Illustrator by v., CC BY-SA 4.0, as used on the Wikipedia article [Stellar rotation](https://en.wikipedia.org/wiki/Stellar_rotation))

- **Stellar rotation**. "Stellar rotation is the angular motion of a star about its axis. The rate of rotation can be measured from the spectrum of the star, or by timing the movements of active features on the surface. The rotation of a star produces an equatorial bulge due to centrifugal force." ([Wikipedia](https://en.wikipedia.org/wiki/Stellar_rotation))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Echelle spectroscopy]]
- [[Macroturbulence]]
- [[Rotational broadening]]
- [[Stellar velocity from Doppler shift]]
- [[Thermal Doppler broadening]]
- [[Velocity dispersion from line width]]
- [[Astronomical_Spectroscopy_MOC]]

