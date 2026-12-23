---
title: "Starspots, the solar activity cycle, and false positives in planet searches"
type: zettel
created: 2026-10-05
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - stellar-activity
  - starspots
  - false-positives
  - noise
---

# Starspots, the solar activity cycle, and false positives in planet searches

> *Spots on a rotating star modulate its flux, can mimic a transit with the rotation period, and set the noise floor for finding Earth-like planets.*

---

## Why a spot looks dark

A sunspot is slightly cooler than the surrounding photosphere (a few hundred K in the lecture). Since the luminosity scales as $L = 4\pi R^2 \sigma T^4$, the fourth power makes a small temperature difference a large flux deficit, so the spot appears dark.

## Why it matters for planets

- A big spot can be as large as the Earth. An Earth crossing the Sun gives a depth of $(R_\oplus/R_\odot)^2 \approx 84\ \text{ppm}$, so spots are a major noise source for Earth-like planets.
- Because the star rotates, spots going in and out of view create a **periodic modulation**. A transit-like signal with the same period as the stellar rotation, measured independently, is very likely a **false positive** and not a planet.
- Activity also distorts spectral lines and so adds jitter to radial velocities, see [[Stellar activity signals and radial velocity jitter mitigation]].

## What Kepler changed

Before Kepler the Sun was considered a quiet star and spot noise was assumed to be below about $10\ \text{ppm}$. Kepler showed it is at least about $20\ \text{ppm}$, including variations on timescales of hours. Early-type stars are more active still.

## The solar cycle

- Activity follows a cycle of about **11 years**, irregular in length and strength.
- At the start of a cycle spots appear at higher latitudes, then move toward the equator while their number grows. Plotted in time and latitude this is the **butterfly diagram** (Maunder, 1904).
- The sunspot record starts around 1610. Long minima (the Maunder minimum, about 1645 to 1715, and a later one in the first decades of the 19th century) coincide with cold periods and crop failures, although the causal link to the Little Ice Age is debated. The slides quote the Maunder minimum as 1650 to 1700 and the second minimum as around 1825.
- Methods to model and subtract the modulation exist, including work by Prof. Malavolta's group, but they must be applied with care because the Sun itself is not stable.

## Wikipedia definitions

- **Sunspot**. A temporary dark spot on the Sun's surface, cooler than its surroundings because concentrated magnetic flux inhibits convection. Spots usually come in pairs of opposite polarity. ([Wikipedia](https://en.wikipedia.org/wiki/Sunspot))
- **Solar cycle**. The roughly 11-year change in solar activity, seen in the number of sunspots (also called the Schwabe cycle). ([Wikipedia](https://en.wikipedia.org/wiki/Solar_cycle))
- **Maunder Minimum**. A period from about 1645 to 1715 when sunspots almost vanished, with fewer than 50 spots recorded in 1672 to 1699 against the 40,000 to 50,000 typical of modern times. ([Wikipedia](https://en.wikipedia.org/wiki/Maunder_minimum))
- **Little Ice Age**. A cooler climate period in recent centuries. The Maunder Minimum fell inside it, but the link between the two is debated. ([Wikipedia](https://en.wikipedia.org/wiki/Little_Ice_Age))
- **Stefan-Boltzmann law**. The emitted thermal power per unit area of a black body scales as the fourth power of its temperature. ([Wikipedia](https://en.wikipedia.org/wiki/Stefan%E2%80%93Boltzmann_law))
- **Photosphere**. The visible surface layer of a star, where sunspots appear. ([Wikipedia](https://en.wikipedia.org/wiki/Photosphere))
- **Stellar rotation**. The angular motion of a star about its axis, measured from its spectrum or by timing features such as spots. ([Wikipedia](https://en.wikipedia.org/wiki/Stellar_rotation))
- **Kepler space telescope**. The NASA mission that watched a field of stars for transits and found thousands of planets. ([Wikipedia](https://en.wikipedia.org/wiki/Kepler_space_telescope))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![A sunspot group seen by NASA in 2011|600](https://commons.wikimedia.org/wiki/Special:FilePath/Sunspots_1302_Sep_2011_by_NASA.jpg?width=700)
*A sunspot group seen by NASA in 2011* ([Commons file page](https://commons.wikimedia.org/wiki/File:Sunspots_1302_Sep_2011_by_NASA.jpg))

![The sunspot butterfly diagram, latitude of spots against time|600](https://commons.wikimedia.org/wiki/Special:FilePath/Sunspot_butterfly_graph.gif?width=700)
*The sunspot butterfly diagram, latitude of spots against time* ([Commons file page](https://commons.wikimedia.org/wiki/File:Sunspot_butterfly_graph.gif))

![The sunspot number since the 1600s|600](https://commons.wikimedia.org/wiki/Special:FilePath/Sunspot_Numbers.png?width=700)
*The sunspot number since the 1600s* ([Commons file page](https://commons.wikimedia.org/wiki/File:Sunspot_Numbers.png))

![The Maunder Minimum and the Little Ice Age|600](https://commons.wikimedia.org/wiki/Special:FilePath/Maunder_Minimum_and_Little_Ice_Age.tif?width=700)
*The Maunder Minimum and the Little Ice Age* ([Commons file page](https://commons.wikimedia.org/wiki/File:Maunder_Minimum_and_Little_Ice_Age.tif))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-05 Exoplanetary Astrophysics, Lecture 02
- **Prof source**: lecture_05_10_2026.pdf, slides 45 to 52 and lecture_06_10_2026.pdf, slide 2
- [[Stellar activity signals and radial velocity jitter mitigation]]
- [[Transit false positive vetting and blending validation]]
- [[Photometric jitter term as excess noise]]
- [[Mandel-Agol analytical transit light curve model]]
- **Checked against the slides (2026-10-12)**. Slides 51 and 52 of the 2026-10-05 deck give the minima as 1650 to 1700 and the first decades of the 19th century (around 1825), the second one linked to a crisis in agricultural production. Slide 45 says spots are a few hundred kelvin cooler than the 5770 K surface, and slide 47 gives a photospheric rotation of about 28 days, faster at the equator.
