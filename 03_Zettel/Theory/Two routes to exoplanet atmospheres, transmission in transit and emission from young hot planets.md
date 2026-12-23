---
title: "Two routes to exoplanet atmospheres, transmission in transit and emission from young hot planets"
type: zettel
created: 2026-10-07
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - atmospheres
  - transmission-spectroscopy
  - direct-imaging
---

# Two routes to exoplanet atmospheres, transmission in transit and emission from young hot planets

> *An old planet is studied with starlight filtered through its atmosphere during transit, a young hot planet with its own infrared light.*

---

## Route 1, transmission spectroscopy during a transit
- Take a spectrum of the star **out of transit** and one **in transit**. In transit a small part of the starlight crosses the planet atmosphere, so the two spectra differ.
- The difference carries absorption lines of the atoms and molecules in the atmosphere, and its shape depends on the composition, the temperature and the pressure profile from the top of the atmosphere to the surface.
- In terms of transit depth, the planet looks larger at wavelengths where the atmosphere absorbs,

  $$\delta(\lambda) = \left(\frac{R_p + n(\lambda)\,H}{R_\star}\right)^{2} \simeq \delta_0 + \frac{2 R_p\, n(\lambda)\, H}{R_\star^{2}}, \qquad H = \frac{k_B T}{\mu m_u g},$$

  with $H$ the scale height and $n(\lambda)$ of order a few. For a hot Jupiter the extra depth is about $10^{-4}$, for an Earth twin about $10^{-6}$ (standard estimates, not quoted in the lecture).
- This is the method for planets that are hundreds of millions to billions of years old. They are cold, so we rely only on the light of the star.
- First detected species was **sodium** (the Na doublet in the transit spectrum). Water, $\mathrm{CO_2}$ and CO are now routinely identified.

## Route 2, emission spectroscopy of young planets
- A planet that is a few million to tens of millions of years old is still hot from formation, so it **emits in the infrared**.
- That light is produced inside the planet and passes through its own atmosphere, so the emission spectrum carries the atmospheric lines directly.
- These planets are found by direct imaging surveys of young stars, far from the host star, see [[High-contrast direct imaging and extreme adaptive optics]].

## Why it matters for the lab
The targets for both routes come from the transit and radial velocity work of the course. Radius, mass and density come first, the atmosphere is the next level of characterisation, see [[Combining radial velocity and transits, true mass, radius and bulk density]].

---

## Wikipedia definitions

- **Exoplanet atmosphere**. The study of the gas envelopes of planets outside the Solar System, mostly through spectra taken in transit, in eclipse or by direct imaging. ([Wikipedia](https://en.wikipedia.org/wiki/Extraterrestrial_atmosphere))
- **Transit spectroscopy**. During a transit part of the starlight is filtered by the planet atmosphere, and comparing spectra in and out of transit reveals its composition. ([Wikipedia](https://en.wikipedia.org/wiki/Methods_of_detecting_exoplanets))
- **Hot Jupiter**. A gas giant on a very short orbit, the easiest kind of planet for transmission spectroscopy because of its large scale height. ([Wikipedia](https://en.wikipedia.org/wiki/Hot_Jupiter))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Sodium absorption in the atmosphere of HD 209458 b, the first atmospheric detection|600](https://commons.wikimedia.org/wiki/Special:FilePath/Sodium_in_atmosphere_of_exoplanet_HD_209458.jpg?width=700)
*Sodium absorption in the atmosphere of HD 209458 b, the first atmospheric detection* ([Commons file page](https://commons.wikimedia.org/wiki/File:Sodium_in_atmosphere_of_exoplanet_HD_209458.jpg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]] and [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-07 Astrophysics Laboratory 2, Prof. Piotto
- **Prof source**: lecture_laboratory_07_10_2025.pdf, slides 58 to 63
- [[Exoplanet atmospheric scale height and transmission spectroscopy]]
- [[Exoplanet atmospheric retrieval and TauREx framework]]
- [[Phase curves, occultations and grazing transits]]
- [[Biosignatures as a combination of molecules, ozone and homochirality]]
- [[Atmosphere facilities JWST, LBT, ELT and Ariel and the target chain from TESS and PLATO]]
- **Verify**: the depth numbers $10^{-4}$ and $10^{-6}$ and the formula are standard additions, the lecture stayed qualitative.
