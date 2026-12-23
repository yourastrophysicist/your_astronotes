---
title: "Solar granulation, faculae and supergranulation as noise sources"
type: zettel
created: 2026-10-06
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - stellar-activity
  - granulation
  - noise
---

# Solar granulation, faculae and supergranulation as noise sources

> *The Sun boils, so its surface is a mosaic of rising and sinking gas that adds noise to radial velocities and, to a lesser degree, to transits.*

---

## The features
- **Granulation.** Convection cells in the photosphere. Hot gas rises in bright granule centres and cooler gas sinks in dark lanes, like water boiling in a pot, with cells as large as the Earth. Convection brings the energy of the nuclear core out through the outer envelope.
- **Faculae and plages.** Bright spots in the canyons between granules, linked to magnetic activity, together with flares and larger explosions.
- **Supergranulation.** A larger pattern of convection cells (about 30,000 km, lifetime about a day, discovered with Doppler velocity maps in the 1950s).
- **Chromospheric network** and giant cells in the convection zone (from the live notes).
- **Sunspots**, see [[Starspots, the solar activity cycle, and false positives in planet searches]].

## Consequences for detection
- **Radial velocity.** Parts of the surface move up (bright) and down (dark), so the integrated velocity of the star has convective noise on top of the barycentric motion. A Doppler map of the Sun shows the rotation (blue approaching, red receding) plus the granulation and supergranulation patterns.
- **Transits.** A transit is not a clean square, the stellar surface is not homogeneous, so the shape is distorted and any luminosity variation is noise. The Earth takes about 13 hours to cross the Sun, so the hour timescale matters.
- Both methods need a **noise model**, see [[Stellar activity timescales, the R prime HK index, and choice of target stars]].

## Who handles it
Prof. Luca Malavolta is an expert in removing activity noise and wrote several pipelines for it, so he is the person to approach for projects on it.

---

## Wikipedia definitions

- **Granulation**. Convection cells in the Sun's photosphere, formed by plasma currents in the convection zone below. ([Wikipedia](https://en.wikipedia.org/wiki/Granulation_(solar_physics)))
- **Solar facula**. Bright spots in the photosphere that form in the canyons between granules. ([Wikipedia](https://en.wikipedia.org/wiki/Solar_facula))
- **Supergranulation**. A pattern of larger convection cells in the photosphere, discovered with Doppler measurements. ([Wikipedia](https://en.wikipedia.org/wiki/Supergranulation))
- **Chromosphere**. The layer of the solar atmosphere above the photosphere. ([Wikipedia](https://en.wikipedia.org/wiki/Chromosphere))
- **Sunspot**. A temporary dark region on the Sun cooler than its surroundings because of strong magnetic flux. ([Wikipedia](https://en.wikipedia.org/wiki/Sunspot))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Highest resolution image of the solar surface showing granulation|600](https://commons.wikimedia.org/wiki/Special:FilePath/Highest_resolution_photo_of_Sun_%28NSF%29_as_of_January_20,_2020.jpg?width=700)
*Highest resolution image of the solar surface showing granulation* ([Commons file page](https://commons.wikimedia.org/wiki/File:Highest_resolution_photo_of_Sun_%28NSF%29_as_of_January_20,_2020.jpg))

![Solar faculae|600](https://commons.wikimedia.org/wiki/Special:FilePath/Faculae.jpg?width=700)
*Solar faculae* ([Commons file page](https://commons.wikimedia.org/wiki/File:Faculae.jpg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-06 Exoplanetary Astrophysics
- **Prof source**: lecture_06_10_2026.pdf, slides 3 to 5
- [[Stellar activity signals and radial velocity jitter mitigation]]
- [[Gaussian Process Regression in Light Curve Detrending]]
- [[Photometric jitter term as excess noise]]
