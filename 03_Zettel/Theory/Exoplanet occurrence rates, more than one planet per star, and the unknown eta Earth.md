---
title: "Exoplanet occurrence rates, more than one planet per star, and the unknown eta Earth"
type: zettel
created: 2026-10-19
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - demographics
  - statistics
  - occurrence-rates
---

# Exoplanet occurrence rates, more than one planet per star, and the unknown eta Earth

> *On average every star has planets, and for small planets around FGK and M dwarfs the count is above one per star. Giants are rarer than one per star. The fraction of stars with an Earth-size planet in the habitable zone, eta Earth, is still unknown, anywhere from 0 to about 80 percent.*

---

## What the occurrence rate is
- The number of planets per star, as a function of the planet (size or mass, period) and of the star (spectral type, metallicity, age).
- The questions Piotto listed. How many planets around G stars, how many around K and M? How many Earths, super-Earths, Neptunes, Jupiters? Does it depend on metallicity, on the age of the star? Stars formed 13 billion years ago and stars forming now, is the rate of planet formation the same?
- He called this part of the course "a sort of nightmare", because the rate depends on many stellar and planetary parameters at once.

## The naive estimate and why it is wrong

$$f_{\rm naive} = \frac{N_{\rm det}}{N_\star}$$

- No survey is 100% complete, far from it. Each detected planet stands for others that were missed, either because they do not transit or because their signal is below the noise.
- The corrected estimate weights each detection by the inverse of its probability of being found (my notation).

  $$f = \frac{1}{N_\star}\sum_{i=1}^{N_{\rm det}} \frac{1}{p_{ {\rm tr},i}\; p_{ {\rm det},i}}, \qquad p_{ {\rm tr}} \simeq \frac{R_\star}{a}$$

  where $p_{\rm det}$ is the chance that the pipeline recovers a transiting planet of that size and period around that star. The tools for computing it come in the next lecture ([[Exoplanet demographic distributions and survey completeness]]).
- What enters the detection probability, as listed in class. Photometric and radial velocity errors, **stellar activity noise** (a huge contribution), the transit geometry, and the size and mass of the planet, its distance and the size of the star (a planet is harder to see in front of a large star).
- The geometry alone. For an Earth around the Sun $R_\odot / 1\,{\rm AU} = 4.65\times10^{-3}$, about one in 215, so roughly **200 solar-type stars** must be surveyed to catch one Earth transit even if every star had one.

## What can be said today
- **Small planets.** From Kepler (mostly faint FGK stars) and TESS (bright nearby stars, more M dwarfs), the trend gives **more than one small planet per star** for FGK and also for M dwarfs. Not star by star, on average.
- **Larger planets.** The occurrence falls below one per star as the size grows. These surveys are transit based, so they measure radius.

### The benchmark slide (19 October 2026)

![exo 2026-10-19 p13 occurrence benchmarks](../../assets/images/exo_2026-10-19_p13_occurrence_benchmarks.png)

| stellar sample | planet selection | planets per 100 stars | per star |
|---|---|---|---|
| Kepler FGK dwarfs | 0.5 to 16 $R_\oplus$, $P$ = 1 to 400 d | 152 ± 8 | about 1.5 |
| TESS mid-to-late M dwarfs | $R > 1\,R_\oplus$, $P < 30$ d | 110 ± 16 | about 1.1 |
| TESS FGK dwarfs, hot Jupiters | 8 to 20 $R_\oplus$, $P$ = 0.8 to 10 d | 0.39 (+0.03/−0.02) | one in about 260 stars |

- References on the slide. Dattilo et al. (2023), Gillis et al. (2026), Cui et al. (2026), Fulton et al. (2021).
- **The boxes differ, so the totals cannot be compared directly.** The M-dwarf box stops at 30 d, the Kepler box goes to 400 d. Even so the M dwarfs already reach more than one planet per star inside 30 d.
- **Giants from RV.** Giant planets are more common at **1 to 10 AU** than close in, and their occurrence **rises with stellar metallicity and stellar mass**. Hot Jupiters are the rare tail, 0.4%.
- The Kepler number is already a corrected rate (planets per star), the same kind of quantity as the y axis of the Fulton valley plot ([[Small exoplanets and the Fulton radius valley]]).
- **Take home.** In practice, on average, all stars have planets. "Forget the numbers." He said he is not far from the truth with this statement even without the statistics.
- A more careful statement, which he read from the *Handbook of Exoplanets* (Winn and Petigura, 2024 edition, slide 2 of 2026-10-20). Most Sun-like stars have planets, with a wider range of sizes, masses and orbits than the Solar System. **At least a third of Sun-like stars have several Earth-to-Neptune-sized planets, and a tenth have giant planets, orbiting between 0.05 and 1 AU.**
- From the same chapter (slide 9). **About half of Sun-like stars have at least one planet between Earth and Neptune size with $P < 100$ d.** For $P < 50$ d and $M\sin i$ = 3 to 30 $M_\oplus$, Doppler surveys give 15 ± 5% (Howard et al. 2010) and 27 ± 5% (Mayor et al. 2011), and Kepler gives 13.0 ± 0.8% for 2 to 4 $R_\oplus$ (Howard et al. 2012).
- Where the numbers came from. For the summary slide he asked ChatGPT for the general properties and the selection of MGK main-sequence stars. He presented it as questionable and told the class to keep only the trend.

## Eta Earth
- $\eta_\oplus$ is the occurrence rate of planets of about Earth size (below about 2 Earth radii), and usually also in the habitable zone of a Sun-like star.
- "We don't know." Experts quote values between **0 and 80 percent**. Zero because no true Earth analogue has been found yet. 80 percent because of the uncertainty on the completeness for such small, long-period signals.
- Kepler sees Earth twins at a transit depth of about 84 ppm and with one transit per year, so its completeness there is tiny, and $\eta_\oplus$ relies on extrapolation from shorter periods and larger radii (my addition).
- PLATO is designed to measure it ([[PLATO mission strategy, input catalogue and ground-based follow-up]]).

### Added 20 October 2026
- **Definition used in class.** The same density as for the other planets, but in the **flux** $S$ the planet receives from the star and the radius $R$,

  $$\eta_\oplus = \int_{\rm HZ}\int_{R \simeq R_\oplus} \frac{d^2 N}{d\ln S\; d\ln R}\, d\ln S\, d\ln R$$

  Flux and not distance, because the habitable zone is set by the irradiation, which links distance and stellar luminosity. "Earth-like" means a planet of Earth size in the habitable zone of a Sun-like star.
- **Today's range.** "From a very small value to 60 or 70 percent" (yesterday he said 0 to 80). Zero is not really correct, "we have at least the Earth".
- **The slide definitions (2026-10-20).** $\eta_\oplus$ integrates $\partial^2 n/\partial\log S\,\partial\log R$ between flux and radius limits chosen for a solid surface with liquid water, so they depend on the assumed atmosphere and stellar spectrum. A second quantity, $\Gamma_\oplus = \partial^2 n/\partial\log P\,\partial\log R$ evaluated at $P = 1$ yr and $R = R_\oplus$, is a **density**, not a fraction. No Earth analogue has been found and no Earth-like planet has both radius and mass measured, so both are extrapolated from larger, shorter-period planets.
- **Burke et al. (2015), slide 13.** Kepler posteriors for $\Gamma_\oplus$ shift by an order of magnitude once systematics are included (detection efficiency, eccentricity, stellar parameters, weak candidates). The slide quotes "0.04 to 11.5". The Burke abstract instead gives $\zeta_1 = 0.1$, range 0.01 to 2, so the 0.04 to 11.5 needs a source check.
- **A more recent value (my addition).** Bryson et al. (2021, AJ 161, 36), 0.5 to 1.5 $R_\oplus$ around 4800 to 6300 K stars. $\eta_\oplus$ = 0.37 to 0.60 planets per star in the conservative habitable zone and 0.58 to 0.88 in the optimistic one, each with wide error bars. This matches the "up to 60 to 70%" and "0 to 80%" heard in class.
- **PLATO's goal is a number.** Even if it came out zero, it would be zero with a high statistical significance. Piotto does not see why it should be zero, and hopes to show a much better plot in about five years.
- Power-law forms of the rate in mass and period, and the period trends, are in [[Occurrence rate density in log mass and log period, power laws and the giant planet rise beyond the snow line]]. Metallicity in [[Planet-metallicity correlation, strong for giants and weaker for massive companions and small planets]].

---

## Wikipedia definitions

- **Occurrence rate (exoplanets)**. The fraction of stars hosting planets of a given class, corrected for detection biases. ([Wikipedia](https://en.wikipedia.org/wiki/Exoplanet#Occurrence))
- **Drake equation**. The probabilistic argument for the number of communicating civilisations, in which the fraction of stars with planets and the number of habitable planets per system enter as factors. ([Wikipedia](https://en.wikipedia.org/wiki/Drake_equation))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![exo 2026-10-20 p13 burke gamma earth](../../assets/images/exo_2026-10-20_p13_burke_gamma_earth.png)
*Burke et al. 2015, estimates of $\Gamma_\oplus$ from Kepler. The systematics spread the answer over an order of magnitude.*

![Kepler's small habitable zone planets, sizes to scale, against stellar temperature (NASA/JPL)|600](https://commons.wikimedia.org/wiki/Special:FilePath/PIA19827-Kepler-SmallPlanets-HabitableZone-20150723.jpg?width=700)
*Kepler's small habitable zone planets, sizes to scale, against stellar temperature (NASA/JPL)* ([Commons file page](https://commons.wikimedia.org/wiki/File:PIA19827-Kepler-SmallPlanets-HabitableZone-20150723.jpg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-19 Exoplanetary Astrophysics, continued in 2026-10-20
- [[Observed exoplanet distributions in radius, mass, distance and eccentricity, and their biases]]
- [[Kepler mission results, K2 and the abundance of small planets]]
- [[Habitable zone definition and its limits]]
- [[Geometric transit probability R star over a]]
- [[Hot Neptune desert, the missing close-in Neptunes and their link to hot Jupiters]]
- **Slides**. lecture_19_10_2026.pdf slide 13 and lecture_20_10_2026.pdf slides 2, 9, 12, 13. The Handbook quote is settled. The 0 to 80 percent is a voice statement, consistent with Bryson et al. (2021).
