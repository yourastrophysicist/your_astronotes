---
title: "Stellar activity timescales, the R prime HK index, and choice of target stars"
type: zettel
created: 2026-10-06
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - stellar-activity
  - R-prime-HK
  - target-selection
---

# Stellar activity timescales, the R prime HK index, and choice of target stars

> *Activity acts on timescales from hours to decades, the R prime HK index measures it from the Ca II H and K lines, and the best targets are late F to K dwarfs and M dwarfs.*

---

## Timescales of stellar noise
| timescale | source |
| :--- | :--- |
| years | the **11 year cycle**, 22 years including the reversal of the magnetic field, that restarts from low activity |
| weeks | rotation and the evolution of active regions and spots |
| days | active region changes, rotation harmonics |
| hours | granulation and flares (an Earth transit lasts about 13 hours) |

The transit curve is therefore not a clean square, and any luminosity or velocity variation is noise.

## The activity index
- $\log R'_{HK}$ is derived from the intensity of the **Ca II H and K lines** in the stellar spectrum, corrected for the photospheric contribution. It is a good indicator of the activity level.
- Plotted against colour or spectral type, it shows how the activity changes with temperature.

## Which stars to observe
- Best targets, late F (about F5) to K dwarfs, temperatures from about **6000 K down to 3800 K**.
- **M dwarfs** are wonderful, the small radius makes transits deeper and the small mass gives a larger radial velocity amplitude for a Jupiter, which allows small planets. They are also active, so noise is a problem.
- **Early F, A and B stars** are a nightmare, they are very active and have large masses and radii.
- Wanting to know all planets, M dwarfs matter even though they are not Sun-like.

## The planet timescales to compare with (2026-11-23)
- For an Earth analogue the orbital period is 365 d, the transit lasts about 13 h, and ingress or egress lasts $\tau \approx T_{14}R_p/R_\star \approx 7$ min for a central transit (the lecture said "of the order of ten minutes"). Active regions, supergranulation and granulation have power at all of these, so they affect both transits and radial velocities.
- The cycle is 11 yr, or 22 yr for the full magnetic cycle because the field reverses every 11 yr. The HARPS-N solar data show the mean radial velocity changing from cycle 24 to cycle 25, see [[The Sun as a star with the HARPS-N solar telescope, a decade of activity radial velocities against the Earth signal]].
- The promised follow-up on the index came in the 23 Nov lecture, Ca II H and K emission cores as a test of RV signals in [[HD 166435, an activity signal that mimics a planet, and the checks with Ca II, photometry, colour and bisectors]].

## Link
See [[Solar granulation, faculae and supergranulation as noise sources]] and [[Stellar activity signals and radial velocity jitter mitigation]].

---

## Wikipedia definitions

- **Red dwarf**. A small, cool, low-mass main-sequence star, which makes up most stars. ([Wikipedia](https://en.wikipedia.org/wiki/Red_dwarf))
- **Stellar classification**. The scheme of spectral types O, B, A, F, G, K and M. ([Wikipedia](https://en.wikipedia.org/wiki/Stellar_classification))
- **Solar cycle**. The roughly 11 year change in solar activity seen in the sunspot number. ([Wikipedia](https://en.wikipedia.org/wiki/Solar_cycle))
- **Spectral line**. A narrow feature in a spectrum from absorption or emission of light at a specific wavelength. ([Wikipedia](https://en.wikipedia.org/wiki/Spectral_line))
- **Stellar rotation**. The angular motion of a star about its axis, which sets the period of spot modulation. ([Wikipedia](https://en.wikipedia.org/wiki/Stellar_rotation))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Sunspot butterfly diagram|600](https://commons.wikimedia.org/wiki/Special:FilePath/Sunspot_butterfly_graph.gif?width=700)
*Sunspot butterfly diagram* ([Commons file page](https://commons.wikimedia.org/wiki/File:Sunspot_butterfly_graph.gif))

![Sunspot number record|600](https://commons.wikimedia.org/wiki/Special:FilePath/Sunspot_Numbers.png?width=700)
*Sunspot number record* ([Commons file page](https://commons.wikimedia.org/wiki/File:Sunspot_Numbers.png))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-06 Exoplanetary Astrophysics
- **Prof source**: lecture_06_10_2026.pdf, slides 6 to 7 and lecture_EP_25_11_2025.pdf, slide 7
- [[Starspots, the solar activity cycle, and false positives in planet searches]]
- [[Photometric jitter term as excess noise]]
- **Verify**: the lecture promises more on the index when radial velocity activity is covered, check that lecture.
