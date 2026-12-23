---
title: "Direct imaging limits, angular resolution, contrast and the old and young planet regimes"
type: zettel
created: 2026-11-02
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - direct-imaging
---

# Direct imaging limits, angular resolution, contrast and the old and young planet regimes

> *Direct imaging fights diffraction and, far more, contrast, which is why it favours wide, young, self-luminous planets.*

---

## Resolution

$$\theta = 1.22\,\frac{\lambda}{D}, \qquad a = \theta\,d.$$

A planet must be at least a few $\lambda/D$ from its star. On 8 m telescopes in the near infrared this is 100 to 300 mas, so $a$ is 3 to 9 AU at 30 pc (2026 deck, p. 19).

## Contrast
Reflected light goes as

$$\frac{F_p}{F_\star} \propto \left(\frac{R_p}{a}\right)^2,$$

modulated by albedo and phase function, so a large separation helps resolution and hurts brightness. A mature Earth or Jupiter is 9 to 10 orders of magnitude below a Sun-like star in the visible, read off the spectra figure of the 2026 deck, p. 20 (the 2025 deck gave $10^{-10}$ in the visible and about $10^{-7}$ in the infrared for Earth, 2025, p. 9). Atmospheric turbulence makes this out of reach from the ground, so mature planets are a space job.

## Two regimes
- **Old and cool.** Reflected light at 400 to 800 nm, which allows 2 to 8 m space telescopes. Or the 10 $\mu$m thermal peak of a 300 K Earth, which needs space and a 30 m aperture or interferometer to reach 1 AU (2026 deck, p. 20).
- **Young and hot.** 600 to 2000 K, self-luminous, best seen at 1.4 to 4.8 $\mu$m with contrast $10^{-4}$ to $10^{-6}$ (2026 deck, p. 19). Extreme adaptive optics images a few $M_{\rm Jup}$ at 10 to 30 AU.

## Census
106 planets in 89 systems, 11 of them multiple, for objects up to 13 $M_{\rm Jup}$ (2026 deck, p. 18).

## What it offers
Planets at many AU, and colours, low resolution spectra and polarimetry of the planet itself.

The seven capabilities listed on the 2026-11-03 deck (p. 6): quick identification of the planet (in principle all long period planets of a system), the orbit and from it the mass, the albedo and from spectra the temperature and composition, radii from luminosity and temperature, planets far from the star, the atmosphere from polarisation and spectra, and any kind of star, young and active ones included.

## Warm against cold planets (2026-11-03 deck)
- Contrast $= F_p/F_\star$ (p. 16).
- **Warm planets**: the contrast does not depend on the separation, the light is their own.
- **Cold planets**: the contrast depends on the separation (closer is brighter) and on the orbital phase. It does not depend on the luminosity of the star, the age or the planet mass, since a reflected fraction is the same for any star.
- **Cooling** (p. 17, Burrows et al. 1997). Luminosity against age for stars (blue), brown dwarfs (green) and planets (red, 13 down to 0.3 $M_J$). Planets fade steadily, and a planet is three orders of magnitude fainter at a given age across the range of masses. Young means bright.
- **Which wavelengths** (p. 18): for a G2V star at 10 pc, reflected light in the visible and near infrared is work for the ground, intrinsic emission in the far infrared is work for space.

![exo 2026-11-03 p05 young old spectra](../../assets/images/exo_2026-11-03_p05_young_old_spectra.png)
*Sun, Earth and Jupiter at 5 Gyr and 10 Myr, with the text on resolution and the wavelength windows* (p. 5 of lecture_EP_03_11_2026.pdf)

![exo 2026-11-03 p17 burrows cooling](../../assets/images/exo_2026-11-03_p17_burrows_cooling.png)
*Luminosity of low mass objects against age, Burrows et al. 1997* (p. 17 of lecture_EP_03_11_2026.pdf)

---

## Figures from the slides

![exo 2026-11-02 p18 di census](../../assets/images/exo_2026-11-02_p18_di_census.png)
*Directly imaged planets, 106 in 89 systems* (p. 18 of lecture_EP_02_11_2026.pdf)

![exo 2026-11-02 p20 di spectra](../../assets/images/exo_2026-11-02_p20_di_spectra.png)
*Sun, Earth, and Jupiter at 5 Gyr and 10 Myr. The contrast needed in the visible and the young-planet window in the infrared* (p. 20 of lecture_EP_02_11_2026.pdf)


---

## Wikipedia definitions

- **Direct imaging**. Detecting an exoplanet by its own light, separated from the star's glare with adaptive optics, coronagraphs and image processing. It works best for young, hot, wide-orbit giants. ([Wikipedia](https://en.wikipedia.org/wiki/Methods_of_detecting_exoplanets#Direct_imaging))
- **Angular resolution**. The smallest angle between two sources that an instrument can separate, about $1.22\,\lambda/D$ for a circular aperture (Rayleigh criterion). ([Wikipedia](https://en.wikipedia.org/wiki/Angular_resolution))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-02 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_EP_02_11_2026.pdf, slides 18, 19, 20 and lecture_EP_28_10_2025.pdf, slide 9 and lecture_EP_03_11_2026.pdf, slides 6, 16, 17, 18
- [[High-contrast direct imaging and extreme adaptive optics]]
- [[Coronagraphy and angular differential imaging]]
- [[Two routes to exoplanet atmospheres, transmission in transit and emission from young hot planets]]
