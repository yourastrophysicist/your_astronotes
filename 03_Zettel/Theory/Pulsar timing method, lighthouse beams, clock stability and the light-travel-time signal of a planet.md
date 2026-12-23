---
title: "Pulsar timing method, lighthouse beams, clock stability and the light-travel-time signal of a planet"
type: zettel
created: 2026-10-27
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - pulsars
  - timing
---

# Pulsar timing method, lighthouse beams, clock stability and the light-travel-time signal of a planet

> *A pulsar is a clock good to microseconds or better. A planet moves the pulsar around the barycentre, so the pulses arrive alternately early and late by the light-travel time across that small orbit. The first exoplanets were found this way, in 1992.*

## The pulsar as a clock (Piotto, 2026-10-27)
- A **neutron star** left by the core collapse of a massive star in a supernova. Conservation of angular momentum in the collapse makes it rotate very fast.
- A strong magnetic field drives beamed emission. Each time the beam sweeps the Earth we see a pulse, like a lighthouse.
- **The beam is along the magnetic axis**, which is inclined to the rotation axis. Piotto said the emission is focused along the rotation axis. A beam along the rotation axis would not sweep, so there would be no pulses (Wikipedia, Pulsar).
- Periods from about 1 ms to a few seconds. Arrival times measured to microseconds, in the best cases tens of nanoseconds. Periods known to about $10^{-17}$ (as heard), slowing down by about $10^{-15}$ s/s for ordinary pulsars as they lose energy (millisecond pulsars much less, about $10^{-20}$ s/s). For planet searches the period is effectively constant.
- **Crab pulsar.** At the centre of the Crab Nebula, the remnant of SN 1054, recorded by Chinese astronomers and absent from Western records. Period 33 ms. Piotto called it the first pulsar observed. The first pulsar was **PSR B1919+21**, found by Jocelyn Bell Burnell in 1967. The Crab pulsar was found in 1968 (my check).

## The signal
- The planet and the pulsar orbit their barycentre. When the pulsar is on the far side of its small orbit the pulses travel further and arrive late, half an orbit later they arrive early.
- Amplitude of the delay, the light-travel time across the projected pulsar orbit,

  $$\tau = \frac{a_{\rm psr}\sin i}{c} = \frac{a_p \sin i}{c}\,\frac{M_p}{M_{\rm psr}}$$

- The period of the delay is the orbital period of the planet. With the pulsar mass (about 1.4 $M_\odot$) Kepler's third law gives $a_p$, then $M_p \sin i$, as for radial velocities ([[Millisecond pulsar timing and planetary companions]]).
- **Scale (my computation).** PSR B1257+12 c, $M_p \sin i \approx 4.3\,M_\oplus$, $P = 66.5$ d, $M_{\rm psr} = 1.4\,M_\odot$. Then $a_p = (1.4 \times 0.1821^2)^{1/3}$ AU $= 0.359$ AU, $a_{\rm psr} = 0.359\ {\rm AU} \times 9.2 \times 10^{-6} = 5.0 \times 10^{5}$ m, so $\tau \approx 1.7\,\sin i$ ms. Timing to 1 μs would see, on the same orbit, a body about 1,700 times less massive, about $0.003\,M_\oplus$ or a fifth of the Moon's mass.

## Why it matters
- **First exoplanets.** Wolszczan and Frail (1992), two planets around PSR B1257+12, a third in 1994. Piotto said "five years before 51 Peg b". 51 Peg b was announced in 1995, so three years.
- Errors on the planet parameters are extremely small, "a dream" for transit or RV work. The radius is not measured.
- The puzzle has turned around. At first pulsar planets were a total surprise, hard to explain. Now we know how to search, and the question is why so **few** pulsar planets exist, which must be linked to how they form (a second-generation disk after the supernova).
- Continues next week, with light-travel-time effects on other clocks.

## Figures

![exo 2026-11-02 p04 crab clocks](../../assets/images/exo_2026-11-02_p04_crab_clocks.png)
*The Crab pulsar pulsing at 1 ms intervals ($P = 0.033$ s), the lighthouse model, pulsars as clocks* (p. 4 of lecture_EP_02_11_2026.pdf)

![exo 2026-11-02 p05 pulsar toa](../../assets/images/exo_2026-11-02_p05_pulsar_toa.png)
*The time of arrival shift $\Delta t = r_{\rm pu}\sin i/c$ and the 1.1 ms scaling* (p. 5 of lecture_EP_02_11_2026.pdf)

![Schematic view of a pulsar|500](https://commons.wikimedia.org/wiki/Special:FilePath/Pulsar_schematic.svg?width=600)
*Schematic pulsar. Rotation axis, magnetic field lines, and the emission cones along the magnetic axis* ([Commons file page](https://commons.wikimedia.org/wiki/File:Pulsar_schematic.svg), Mysid and Jm smits, CC BY-SA 3.0, as used on the Wikipedia article [Pulsar](https://en.wikipedia.org/wiki/Pulsar))

![The Crab Nebula in X-rays and optical|500](https://commons.wikimedia.org/wiki/Special:FilePath/Chandra-crab.jpg?width=600)
*The Crab Nebula, X-ray (blue) and optical (red), with the pulsar at its centre* ([Commons file page](https://commons.wikimedia.org/wiki/File:Chandra-crab.jpg), NASA/HST/CXC/ASU/J. Hester et al., public domain)

![Chart of the first identified pulsar|500](https://commons.wikimedia.org/wiki/Special:FilePath/Chart_Showing_Radio_Signal_of_First_Identified_Pulsar.jpg?width=600)
*The chart examined by Jocelyn Bell Burnell in August 1967, the trace of PSR B1919+21* ([Commons file page](https://commons.wikimedia.org/wiki/File:Chart_Showing_Radio_Signal_of_First_Identified_Pulsar.jpg), Billthom, CC BY-SA 4.0)

![Artist's concept of the PSR B1257+12 system|500](https://commons.wikimedia.org/wiki/Special:FilePath/Artist's_concept_of_PSR_B1257+12_system.jpg?width=600)
*Artist's concept of the planets of PSR B1257+12* ([Commons file page](https://commons.wikimedia.org/wiki/File:Artist's_concept_of_PSR_B1257+12_system.jpg), NASA/JPL-Caltech, public domain)

---

## Wikipedia definitions

- **Pulsar**. A highly magnetised rotating neutron star that emits beams of radiation along its magnetic axis, seen as pulses when they sweep the Earth. ([Wikipedia](https://en.wikipedia.org/wiki/Pulsar))
- **Crab Pulsar**. The pulsar at the centre of the Crab Nebula, remnant of SN 1054, with a period of about 33 ms. ([Wikipedia](https://en.wikipedia.org/wiki/Crab_Pulsar))
- **Pulsar planet**. A planet orbiting a pulsar, first found around PSR B1257+12 in 1992. ([Wikipedia](https://en.wikipedia.org/wiki/Pulsar_planet))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-27 Exoplanetary Astrophysics
- **Prof source**: lecture_EP_02_11_2026.pdf
- [[Millisecond pulsar timing and planetary companions]] (Roemer delay and the PSR B1257+12 system in detail)
- [[Pre-1995 exoplanet candidates from Campbell Walker Yang 1988 to PSR B1257+12]]
- [[06_Timing_Methods_and_Pulsar_Planets]]
