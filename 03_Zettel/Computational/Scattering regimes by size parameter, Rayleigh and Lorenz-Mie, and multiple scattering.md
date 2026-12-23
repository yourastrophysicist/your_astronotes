---
title: "Scattering regimes by size parameter, Rayleigh and Lorenz-Mie, and multiple scattering"
type: zettel
created: 2026-11-03
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - radiative-transfer
  - scattering
---

# Scattering regimes by size parameter, Rayleigh and Lorenz-Mie, and multiple scattering

> *Whether a particle scatters like a molecule or like a droplet depends on its size compared with the wavelength, x = 2 pi a / lambda.*

## Size parameter (slides 14 to 15)

$$x = \frac{2\pi a}{\lambda}.$$

- $x \ll 1$, **Rayleigh scattering**, nearly symmetric forward and backward.
- $x \gtrsim 1$, **Lorenz-Mie scattering**, strongly peaked forward.

Atmospheric scatterers (slide 14): gas molecules $\sim10^{-4}\ \mu$m, aerosols $\sim1\ \mu$m, water droplets $\sim10\ \mu$m, ice crystals $\sim100\ \mu$m, raindrops and hail $\sim1$ cm. At 0.5 $\mu$m, a molecule gives $x \approx 10^{-3}$ (Rayleigh) and a 1 $\mu$m aerosol $x \approx 13$ (Mie) (my computation).

Rayleigh scattering goes as $\lambda^{-4}$ (Wikipedia), which is why the sky is blue and sunsets are red. Slide 17 shows two sunsets and asks which planets they are. The second, blue one is usually shown as Mars (a well-known NASA Curiosity image), the slide does not say (my note, unconfirmed).

## Multiple scattering (slide 16)
Light scattered out of a direction can come back into it after two, three or more scatterings. Important when aerosols and clouds are present, and the reason the source function contains a scattering term.

**Exoplanet link (mine).** Clouds and hazes in transmission and reflection spectra are exactly these regimes. Small haze particles give a Rayleigh-like blue slope, large cloud particles a grey, flat spectrum.

## Figures

![comp 2026-11-03 p14 scattering size](../../assets/images/comp_2026-11-03_p14_scattering_size.png)
*Scattering patterns at 0.5 $\mu$m for particles of $10^{-4}$, 0.1 and 1 $\mu$m* (slide 14 of POD_CA26 Lecture 4)

![comp 2026-11-03 p16 multiple scattering](../../assets/images/comp_2026-11-03_p16_multiple_scattering.png)
*First, second and third order scattering into the same direction* (slide 16 of POD_CA26 Lecture 4)

![comp 2026-11-03 p17 sunsets](../../assets/images/comp_2026-11-03_p17_sunsets.png)
*Two sunsets, which planets?* (slide 17 of POD_CA26 Lecture 4)

![Rayleigh scattering of sunlight|500](https://commons.wikimedia.org/wiki/Special:FilePath/Rayleigh_sunlight_scattering.svg?width=600)
*The atmosphere scatters a larger fraction of blue light than red* ([Commons file page](https://commons.wikimedia.org/wiki/File:Rayleigh_sunlight_scattering.svg), Robert A. Rohde, SVG by KES47, CC BY-SA 3.0, as used on the Wikipedia article [Rayleigh scattering](https://en.wikipedia.org/wiki/Rayleigh_scattering))

![Mie scattering|400](https://commons.wikimedia.org/wiki/Special:FilePath/Mie_Scattering.gif?width=500)
*Mie scattering as the particle diameter goes from 0.1 to 1 wavelength, refractive index 1.5* ([Commons file page](https://commons.wikimedia.org/wiki/File:Mie_Scattering.gif), Kate flechner, CC BY-SA 4.0, as used on the Wikipedia article [Mie scattering](https://en.wikipedia.org/wiki/Mie_scattering))

---

## Wikipedia definitions

- **Rayleigh scattering**. Scattering by particles much smaller than the wavelength, with intensity inversely proportional to $\lambda^4$ well below resonance. ([Wikipedia](https://en.wikipedia.org/wiki/Rayleigh_scattering))
- **Mie scattering**. The solution of Maxwell's equations for a plane wave scattered by a homogeneous sphere, needed when the particle size is comparable to the wavelength. ([Wikipedia](https://en.wikipedia.org/wiki/Mie_scattering))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-03 Computational Astrophysics, Lecture 08
- **Prof source**: POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf, slides 14, 16, 17
- [[Atmospheric radiative transfer equation and Voigt profile]]
- [[Exoplanet atmospheric scale height and transmission spectroscopy]]
