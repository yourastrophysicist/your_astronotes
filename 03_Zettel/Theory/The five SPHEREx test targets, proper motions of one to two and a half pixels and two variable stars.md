---
title: "The five SPHEREx test targets, proper motions of one to two and a half pixels and two variable stars"
type: zettel
created: 2026-11-10
moc:
  - "02_MOC - Planet X and SPHEREx study path"
tags:
  - zettel
  - theory
  - spherex
  - astrometry
  - variable-stars
  - brown-dwarfs
---

# The five SPHEREx test targets, proper motions of one to two and a half pixels and two variable stars
> *The challenge names five targets to test the tool. Three of them move, but by only one to two and a half SPHEREx pixels over the whole data set, so the video has to be honest about sub-pixel motion. Two of them do not move at all, they change brightness.*

---

## The targets
| Target | What | $d$ (pc) | $\mu$ ("/yr) | px/yr | px in 1.5 yr | Magnitudes |
|---|---|---|---|---|---|---|
| Barnard's Star | M4.0V, the largest proper motion | 1.83 | 10.39 | 1.69 | 2.5 | V 9.5, K 4.5 |
| Epsilon Indi Ba/Bb | T1 + T6 brown dwarf pair, orbiting the K5V star Eps Ind A | 3.70 | 4.66 | 0.76 | 1.1 | |
| WISE 0855-0714 | Y4 brown dwarf, 276 K, the coldest known | 2.28 | 8.15 | 1.33 | 2.0 | J 25.0, W2 13.89 |
| RW Aurigae | T Tauri binary (A K1-K3, B K5, 1.45" apart), prototype of its class | 156 | 0.03 | 0 | 0 | V 9.6, dips to 12.5 |
| R Draconis | Mira variable, a pulsating red giant | | | | | to be checked |

Positions, parallaxes and proper motions are Gaia DR3 or Kirkpatrick 2021, as printed on Wikipedia, read 10 Nov 2026. Pixel shifts are my calculation with 6.15" per pixel, and 1.5 yr is about the span from May 2025 to November 2026. R Draconis: the Wikipedia page was not found, so take its period and range from SIMBAD or AAVSO. A Mira typically has a period of hundreds of days and an amplitude of several magnitudes in V, much less in the infrared.

## What each one tests
- **Barnard's Star**. The clearest mover, 2.5 pixels. A good first test, bright in every band. Its parallax is 0.09 pixel, invisible.
- **Epsilon Indi B**. About one pixel in total, so it will look like a "dipole" in a difference image, as in Backyard Worlds. The challenge calls it a pair, but at 3.7 pc the two dwarfs are well under a SPHEREx pixel apart, so one blob. Eps Ind A, a bright K star about 6 arcmin away (to be checked), shares the motion.
- **WISE 0855**. Invisible at short wavelengths ($J = 25$) and bright at 4.6 $\mu$m ($W2 = 13.89$ Vega, about AB 17.2). It should appear only in D6 (4.42 to 5.00 $\mu$m), perhaps D5. A tool that co-adds all six detectors would bury it, which shows why per-detector display matters. A cold brown dwarf is bright at 4.6 $\mu$m and faint elsewhere because methane and water absorb on both sides.
- **RW Aurigae**. Does not move, changes. A dimming began in February 2025, so the SPHEREx epochs may catch it. Tests a light curve, not a video.
- **R Draconis**. Large periodic change, tests the same. SPHEREx has about one visit every six months, so a light curve has few points, and each point is at a different wavelength unless the tool picks one channel.

## Lesson for the tool
1. Measure motion with sub-pixel centroids across many frames, not by eye from two frames, see [[Star Centroiding via Marginal Profiles and 2D Gaussian Fitting]] and [[Flux-weighted photocentre of a defocused star, the donut PSF and the iterative recentring]].
2. Show each detector, or each wavelength range, separately. Co-add within a detector to beat noise, as the challenge suggests.
3. Plot a flux against time panel for variables, at fixed wavelength.

---

## Wikipedia definitions

- **Proper motion**. The angular change in position of a star across the sky per unit time, as seen from the centre of mass of the Solar System. ([Wikipedia](https://en.wikipedia.org/wiki/Proper_motion))
- **Mira variable**. A pulsating red giant with a period longer than 100 days and a visual amplitude larger than one magnitude. ([Wikipedia](https://en.wikipedia.org/wiki/Mira_variable))

> Definitions paraphrased from Wikipedia (CC BY-SA) from my knowledge of the articles, not read today. Check before quoting.

---

## Vault Connections

- **Parent MOC**: 02_MOC - Planet X and SPHEREx study path
- **Project prep**: 01_Prep - Planet X and SPHEREx
- [[Annual stellar parallax]]
- [[Brown dwarf desert between the deuterium and hydrogen burning limits]]
- [[Planetary mass companions, from Gliese 229 B to the first imaged young giants on wide orbits]]
- [[Barnard star astrometric false alarm and telescope systematics]]
- [[Undersampled PSF and pixel phase, a star on the centre of a pixel or on the corner of four]]
- [[SPHEREx, an all-sky spectral survey built from linear variable filters]]
- [[Building a spectrum of one sky position from many SPHEREx exposures]]
