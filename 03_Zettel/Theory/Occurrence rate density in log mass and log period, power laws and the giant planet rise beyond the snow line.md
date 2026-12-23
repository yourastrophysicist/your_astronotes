---
title: "Occurrence rate density in log mass and log period, power laws and the giant planet rise beyond the snow line"
type: zettel
created: 2026-10-20
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - demographics
  - occurrence-rates
---

# Occurrence rate density in log mass and log period, power laws and the giant planet rise beyond the snow line

> *The occurrence rate is written as a density per logarithmic interval of the planet and orbit parameters, usually a power law in mass (or radius) and period. Small planets rise steeply to about 10 days and then flatten. Giant planets are rarer close in and become more frequent beyond 100 to 200 days, which points to the snow line.*

---

## From a count to a density
- The simplest rate is detected planets over observed stars, divided by the probability of detection (transit geometry, noise, stellar activity, data reduction). See [[Exoplanet occurrence rates, more than one planet per star, and the unknown eta Earth]].
- Since the rate depends on many parameters, it is written as a density over the ones that matter most, per **logarithmic** interval,

  $$\frac{d^2 N}{d\ln M\; d\ln P} \quad \text{or} \quad \frac{d^2 N}{d\ln R\; d\ln P}$$

  the number of planets per star with mass (or radius) and period in a small box of $\ln M$ and $\ln P$.
- The integral over a box gives the occurrence in that box. The density is called $\Gamma$, planets per star per log interval. The slides (Winn and Petigura, *Handbook of Exoplanets* 2024) write $\Gamma_{R,P} = \partial^2 n/\partial\log R\,\partial\log P$, with base-10 logs. Base 10 or $e$ changes only the constant $C$, not the exponents.
- The corrected rate for a group $i$ of similar planets is $n_i \approx N_{ {\rm det},i}/\sum_j p_{ {\rm det},ij}$, the sum running over the searched stars $j$ (slide 5). For transits $p_{\rm det}$ includes the transit probability.

## Power-law parameterisation

$$\frac{d^2 N}{d\ln M\; d\ln P} = C\, M^{\alpha} P^{\beta}$$

- $\alpha$ says how the rate changes with mass, $\beta$ with period. More parameters can be added ($\ln a$, metallicity, stellar mass), but with about 6,500 planets each extra dimension leaves fewer planets per bin and lowers the significance.
- **RV giants (Cumming et al. 2008).** For Sun-like stars, $M\sin i > 0.3\,M_J$ and $P < 2000$ d, $\alpha = -0.31 \pm 0.20$ and $\beta = 0.26 \pm 0.10$, normalised so that **10.5%** of Sun-like stars host a planet of 0.3 to 10 $M_J$ with $P$ = 2 to 2000 d (paper abstract). The slide of 2026-10-20 prints "0.31" without the minus sign, and the recording heard "0.96" for $\beta$. Negative $\alpha$, lighter giants are more common. Positive $\beta$, the rate grows with period.
- **An equally good reading.** The same data fit a rate that is flat in $\log P$ from 2 to 300 days ($\beta = 0$) and then jumps by a factor of 4 to 5 (slide 6). Piotto said 100 to 200 days in voice. Kepler agrees with this reading (Santerne et al. 2016). With the present error bars both shapes are acceptable.
- **Giants in total.** RV and transits together, giants with $P$ shorter than a few years orbit about **10%** of Sun-like stars. Here "giant" means $R > 4\,R_\oplus$ or $M > 20\,M_\oplus$ (slide 4).
- **Small planets.** From the transit surveys, the rate per $\log P$ rises up to about 10 days and then flattens, for FGK stars and for M dwarfs alike. The exponents are negative, $dn/d\log m \propto m^{-0.5}$ and $dn/d\log R \propto R^{-2}$ (Howard et al. 2010, 2012), so small planets are the most common. The turnover period is longer for larger planets, which draws the [[Hot Neptune desert, the missing close-in Neptunes and their link to hot Jupiters\|hot Neptune desert]].

## Why the period dependence matters
- The change from low occurrence at short periods to higher occurrence at long periods would be a trace of the **formation** process.
- **Snow line.** Close to the star water stays as vapour. Far enough out the radiation is weaker and water condenses into ice grains, so more solid material is available and cores grow faster. The snow line lies at a different distance for each molecule, water is the reference case.
- Piotto will come back to this in the formation part. For now the warning is to consolidate the numbers before over-interpreting them.

## Where the rates come from
- A simulated survey (Winn and Petigura, *Handbook of Exoplanets* 2024, slide 3) shows how many injected planets are recovered. An RV survey of 100 Sun-like stars, 50 epochs over one year at 1 m/s, and a transit survey of $10^4$ stars observed for one year at 30 ppm in 6 hours. A planet counts as detected above **SNR 10**. The threshold mass grows as $P^{1/3}$ (RV) and the threshold radius as $P^{1/6}$ (transits) for periods shorter than the survey. An Earth transit (84 ppm) gives only about 3 to 4 sigma in one transit, so it is missed. The recovered fraction gives the detection probability.
- Few groups have produced full occurrence maps. Piotto said a 2024 work repeats much of the same group's 2018 work. From the deck this is the Winn and Petigura chapter, 2024 edition of the Handbook updating the 2018 first edition (my reading).

## Figures from the slides of 2026-10-20

![exo 2026-10-20 p03 simulated surveys](../../assets/images/exo_2026-10-20_p03_simulated_surveys.png)
*Idealised Doppler (top) and transit (bottom) surveys. Coloured points are detected planets, grey points are missed.*

![exo 2026-10-20 p06 giants cumming snowline](../../assets/images/exo_2026-10-20_p06_giants_cumming_snowline.png)
*Giant occurrence against period from Cumming et al. 2008, Mayor et al. 2011 and Santerne et al. 2016, with the uptick beyond about 300 days.*

![exo 2026-10-20 p07 giant density period axis](../../assets/images/exo_2026-10-20_p07_giant_density_period_axis.png)
*Giant occurrence per 100 stars against period (Kepler) and semi-major axis (California Legacy Survey), rising towards 1 to 3 AU.*

---

## Wikipedia definitions

- **Frost line (snow line)**. The distance from a young star beyond which volatile compounds such as water condense into solid grains. ([Wikipedia](https://en.wikipedia.org/wiki/Frost_line_(astrophysics)))
- **Power law**. A relation in which one quantity varies as a fixed power of another. ([Wikipedia](https://en.wikipedia.org/wiki/Power_law))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-20 Exoplanetary Astrophysics
- [[Exoplanet occurrence rates, more than one planet per star, and the unknown eta Earth]]
- [[Exoplanet demographic distributions and survey completeness]]
- [[Planet-metallicity correlation, strong for giants and weaker for massive companions and small planets]]
- [[Protoplanetary disk evolution and core accretion paradigm]]
- [[Hot Neptune desert, the missing close-in Neptunes and their link to hot Jupiters]]
- **Slides**. lecture_20_10_2026.pdf, slides 2 to 7. Checked 2026-10-27.
