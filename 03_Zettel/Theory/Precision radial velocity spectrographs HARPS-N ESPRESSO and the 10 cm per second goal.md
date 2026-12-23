---
title: "Precision radial velocity spectrographs HARPS-N ESPRESSO and the 10 cm per second goal"
type: zettel
created: 2026-10-06
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - radial-velocity
  - instrumentation
  - HARPS
  - ESPRESSO
---

# Precision radial velocity spectrographs HARPS-N ESPRESSO and the 10 cm per second goal

> *Detecting an Earth analogue by radial velocity needs about 10 cm per second, and HARPS, HARPS-N and ESPRESSO are the instruments getting closest to it.*

---

## Signals to reach
Effect of planets on the Sun, from the Solar System table.
- Jupiter, about $12.5\ \text{m/s}$, easily measurable.
- Earth, about $0.09\ \text{m/s}$ (9 cm per second), **not yet reachable**.
- 51 Pegasi b, about $50\ \text{m/s}$ (Jupiter-like and very close to its star).

## Instruments
- **HARPS** on the ESO 3.6 m telescope at La Silla (Chile), installed in 2002, first light 2003. It is the most successful planet finder after Kepler, with over 130 planets.
- **HARPS-N** on the Italian **TNG**, 3.58 m telescope at La Palma, the northern twin. It is used full time.
- Both come from the Geneva group of Michel Mayor, who led the first radial velocity discoveries.
- **ESPRESSO** on the VLT 8 m telescopes, with a mode that combines the four units (light of a 16 m equivalent mirror). It is the last step toward the $10\ \text{cm/s}$ needed for Earth analogues.
- Later, a spectrograph on the **ELT** for rocky planet masses, see [[PLATO mission strategy, input catalogue and ground-based follow-up]].

## Limits
Instrumental precision is not enough, the **stellar activity** noise is of similar size, see [[Stellar activity timescales, the R prime HK index, and choice of target stars]] and [[Proxima Centauri b and d and the HARPS-N solar telescope benchmark]].

## In class, 16 Nov 2026 (16 Nov lecture)
- A Cassegrain spectrograph mounted on the telescope (such as AFOSC in Asiago) bends and drifts with temperature, pressure and telescope pointing. Even spectrographs placed in a separate room drift if not isolated.
- Observing the science star and then a radial-velocity standard star of similar spectral type at a different time, and cross-correlating line by line to calibrate pixel coordinates into wavelengths, fails at planetary precision because spectrograph drift moves the lines by several $\text{m s}^{-1}$ over minutes. That method sufficed for binaries and brown dwarfs, not for Jupiter ($12.5\ \text{m s}^{-1}$) or smaller planets.
- **HARPS-N** at the TNG on La Palma sits in a former basement garage fed by an optical fibre from the Nasmyth focus, inside a vacuum tank held at about $10^{-3}\ \text{mbar}$ and temperature constant to about $10^{-3}\ \text{K}$ (as heard, verify against slide deck). Its southern twin HARPS on the ESO $3.6\ \text{m}$ at La Silla had its vacuum chamber closed and kept sealed without reopening.
- Long-term stability over years and decades is required alongside night-to-night stability, because outer gas giants have orbital periods of many years (Jupiter $12\ \text{yr}$, Saturn $30\ \text{yr}$).

## In class, 17 Nov 2026 (17 Nov lecture)
- Re-emphasized why standard-star cross-correlation before and after target observations fails at planetary precision. Unstabilized spectrographs drift by tens to hundreds of $\text{m s}^{-1}$ in under $10\ \text{min}$, whereas faint host stars require exposures of $30\ \text{min}$ or longer.
- HARPS-N (TNG, La Palma, first light 2012; transcript mentions 2013 for vacuum closure, whereas HARPS at La Silla had its vacuum sealed in 2003) sits in a vacuum chamber on a floor completely separated from the telescope, fed by octagonal optical fibres. Reference slides (pp. 8 to 9) list $R = 115\,000$, $383\text{--}690\ \text{nm}$ range, $3.3\ \text{px}$ per FWHM, $15\ \mu\text{m}$ pixels on a monolithic $4096\times 4096$ CCD, $0.001\ \text{K}$ thermal stability, $0.3\ \text{m s}^{-1}$ short-term and $< 0.6\ \text{m s}^{-1}$ long-term precision, and $80$ guaranteed nights per year. This year's slide (16 Nov deck, p. 46) adds total efficiency 8% at 550 nm, $S/N = 50$ per pixel for $M_V = 8$ in one minute, ThAr plus a simultaneous reference fed by two fibres, and 60 m/s on a single line. It gives the vacuum and 0.001 K, but no pressure. The 2026 deck (p. 23) also notes the RV precision forecast of 10 cm/s by 2023, "getting close, thanks to ESPRESSO@VLT, but not there, yet". ESPRESSO on VLT Unit 3 ($8\ \text{m}$) at Paranal can also combine all four $8\ \text{m}$ Unit Telescopes into a $16\ \text{m}$ equivalent collecting area for very faint targets.
- Stability is also required to keep the [[Instrumental profile stability in radial velocity spectrographs\|instrumental line profile]] invariant in time.

## In class, 24 Nov 2026 (24 Nov lecture)
- Many spectrographs, on many telescopes, now work mostly on exoplanets, in the visible and more and more in the near infrared (NIRPS on the ESO 3.6 m).
- HARPS and HARPS-N are the Geneva descendants of the spectrograph of 51 Peg b. The HARPS vacuum vessel was closed in 2003 and never reopened. Stability is needed for decades because Jupiter analogues need well over 10 years of data. For the Italian side of HARPS-N see [[HARPS-N at the TNG, the Italian agreement, GAPS and GIARPS]].
- **ESPRESSO** is designed for 10 cm/s. It usually takes the light of UT3, occasionally of all four UTs (16 m equivalent). It was also built to test the constancy of the fine-structure constant and the proton-to-electron mass ratio on quasars. As stated, published RV curves reach 20 to 30 cm/s, close but not there, and the activity correction is still needed.
- **ANDES** at the ELT, a high-resolution echelle spectrograph aimed at Earth-like planets, 10 cm/s, laser frequency comb calibration, not a first-light instrument and difficult before 2035 (date from the audio). This year's slide (lecture_EP_24_11_2026.pdf p. 37) gives ArmazoNes high Dispersion Echelle Spectrograph (formerly HIRES), planned second-phase instrument, $R \approx 100\,000$, 0.40 to 1.80 µm simultaneous (a 2026 design paper has 0.35 to 2.45 µm), RV specification 1.0 m/s baseline and 0.1 m/s goal, calibration stability 1 m/s over 24 h and 0.02 m/s over 10 yr, astrocomb, Phase B with PDR documents submitted June 2026. The first-light ELT instruments (p. 38, MICADO, METIS, MORFEO, HARMONI) target imaging and spectroscopy, not precision RV. The optical list (p. 23) now adds "ESPRESSO-N @LBT?". ELT radial velocities matter for confirming PLATO planets and measuring their masses.
- The Alpha Cen Bb story is the reminder that instrument precision is not enough, see [[Alpha Centauri Bb, a half metre per second planet that turned out to be a ghost of the time sampling]].

---

## Wikipedia definitions

- **HARPS**. A high-precision echelle planet-finding spectrograph on ESO's 3.6 m telescope at La Silla, first light in 2003. ([Wikipedia](https://en.wikipedia.org/wiki/HARPS))
- **HARPS-N**. The northern-hemisphere twin of HARPS, installed on the 3.58 m Telescopio Nazionale Galileo at La Palma. ([Wikipedia](https://en.wikipedia.org/wiki/HARPS-N))
- **ESPRESSO**. A third-generation fibre-fed echelle spectrograph on the VLT. ([Wikipedia](https://en.wikipedia.org/wiki/ESPRESSO))
- **Michel Mayor**. The Swiss astronomer who with Didier Queloz discovered 51 Pegasi b. ([Wikipedia](https://en.wikipedia.org/wiki/Michel_Mayor))
- **Extremely Large Telescope**. The 39 m ESO telescope that will host a high-resolution spectrograph. ([Wikipedia](https://en.wikipedia.org/wiki/Extremely_Large_Telescope))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![The HARPS spectrograph and the ESO 3.6 m telescope|600](https://commons.wikimedia.org/wiki/Special:FilePath/HARPS_Spectrograph_and_the_3.6m_Telescope.jpg?width=700)
*The HARPS spectrograph and the ESO 3.6 m telescope* ([Commons file page](https://commons.wikimedia.org/wiki/File:HARPS_Spectrograph_and_the_3.6m_Telescope.jpg))

![ESPRESSO with all four VLT unit telescopes|600](https://commons.wikimedia.org/wiki/Special:FilePath/ESPRESSO_instrument_achieves_first_light_with_all_four_Unit_Telescopes.jpg?width=700)
*ESPRESSO with all four VLT unit telescopes* ([Commons file page](https://commons.wikimedia.org/wiki/File:ESPRESSO_instrument_achieves_first_light_with_all_four_Unit_Telescopes.jpg))

![exo 2025-11-24 p09 harpsn specs](../../assets/images/exo_2025-11-24_p09_harpsn_specs.png)
*HARPS-N@TNG vacuum vessel and technical specifications ($R = 115\,000$, $0.001\text{ K}$ thermal stability, $0.3\text{ m s}^{-1}$ short-term precision)* (p. 9 of lecture_EP_24_11_2025.pdf).

![exo 2025-11-17 p02 rv precision](../../assets/images/exo_2025-11-17_p02_rv_precision.png)
*Evolution of radial velocity precision with time toward $10\text{ cm s}^{-1}$* (p. 2 of lecture_EP_17_11_2025.pdf).

> Slide figures from the 2025/2026 reference decks; Wikimedia Commons photos carry authors and licences on their file pages.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]] and [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-06 Astrophysics Laboratory 2, Prof. Piotto, 2026-11-16 Exoplanetary Astrophysics, Prof. Piotto and 2026-11-17 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_laboratory_07_10_2025.pdf, slides 12 to 13, lecture_EP_17_11_2025.pdf, slide 2 and lecture_EP_24_11_2025.pdf, slides 8 to 9, this year lecture_EP_16_11_2026.pdf, slides 23, 45 to 46 and lecture_EP_17_11_2026.pdf, slides 9 to 10
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Stellar activity signals and radial velocity jitter mitigation]]
- [[Radial velocity from stellar spectra]]
