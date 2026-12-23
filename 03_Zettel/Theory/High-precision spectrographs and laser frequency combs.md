---
layout: "default"
title: "High-precision spectrographs and laser frequency combs"
---
detecting Earth-mass exoplanets in the habitable zones of solar-type stars requires radial velocity precision below $10\text{ cm s}^{-1}$, corresponding to tracking sub-nanometer shifts on the detector ($\sim 1/10000$th of a CCD pixel).

## spectrograph architecture and stabilization

high-precision instruments (HARPS, HARPS-N, ESPRESSO, EXPRES) share key design principles:
1. **fiber-fed double scrambling**: circular-to-octagonal optical fibers scramble near-field and far-field illumination, removing guiding errors and telescope pointing fluctuations.
2. **vacuum and thermal encapsulation**: the entire optical bench is housed in a high-vacuum tank ($p < 10^{-5}\text{ mbar}$) temperature-stabilized to $\Delta T < 1\text{ mK}$ to eliminate refractive index variations of air.
3. **cross-dispersed white-pupil echelle design**: grating operating at high blaze angle (R4 echelle) combined with cross-dispersing prisms to cover the full optical spectrum ($380 - 780\text{ nm}$) across dozens of orders.

## wavelength calibration standards

1. **Thorium-Argon (ThAr) lamps**: traditional emission line sources; limited by line blending, uneven spacing, and isotopic aging shifts ($\sim 0.5 - 1\text{ m s}^{-1}$ floor).
2. **Fabry-Pérot etalons**: passive cavities illuminated by white light producing a dense comb of transmission peaks; excellent short-term interpolation but subject to cavity drift.
3. **Laser Frequency Combs (LFC / Astro-Combs)**: mode-locked femtosecond lasers linked to atomic clocks (GPS/Rubidium). output is a series of equally spaced, phase-coherent delta peaks with absolute accuracy $\Delta\nu / \nu < 10^{-11}$:

   $$f_n = f_0 + n f_{\text{rep}}$$

   where $f_{\text{rep}}$ is repetition rate and $f_0$ is carrier-envelope offset frequency, providing an absolute wavelength calibrator enabling ESPRESSO to achieve $< 10\text{ cm s}^{-1}$ repeatability.

## In class, 17 Nov 2026 (17 Nov lecture)

Piotto compared four wavelength calibration approaches for reaching $10\text{ cm s}^{-1}$ precision.

1. **Thorium-Argon (ThAr) reference lamp.** Light from the lamp is recorded simultaneously on the CCD, displaced from the stellar trace (used on CORALIE, ELODIE, HARPS, HARPS-N and ESPRESSO, p. 10). It provides wide wavelength coverage ($2000\text{--}3000\text{ Å}$, $> 10\,000$ known laboratory lines) and computationally simple reduction, and remains the workhorse on HARPS, HARPS-N and ESPRESSO. Caveats (pp. 11 to 12) are that the lamp is an active powered device whose gas and spectrum age over time (slide 12 compares **1995 against 2002** spectra, misheard as "2022" in the recording), and because it sits displaced on the CCD it can contaminate the stellar spectrum and cannot model the stellar [[Instrumental profile stability in radial velocity spectrographs\|instrumental profile]].
2. **Telluric atmospheric lines (Griffin & Griffin 1973, MNRAS, 162, 243).** Absorption lines imprinted by Earth's atmosphere (such as $\mathrm{O_2}$ bands near $6300\text{ Å}$, visible even in an A0V star like Vega, p. 14) are common-path. However, wavelength coverage is narrow ($\sim 10\text{s}$ of $\text{Å}$) and the atmosphere is unstable (temperature, pressure, winds, and changing airmass over long exposures, p. 15).
3. **Gas absorption cells.** A box filled with calibrated gas is placed in the beam before the focal plane so absorption lines are imprinted directly on the stellar spectrum (p. 16). Campbell and Walker (1979, PASP, 91, 540) first proposed hydrogen fluoride (HF), demonstrating $13\text{ m s}^{-1}$ precision in 1980 on 61 Cygni A and $\gamma$ Cephei (p. 17), but HF had narrow coverage ($\approx 100\text{ Å}$), needed a stabilized temperature of **$100^\circ\text{C}$** (garbled as "1000 T" in the transcript), a $1\text{ m}$ path length, refilling after every run, and was lethal if broken (p. 18). Molecular iodine ($\mathrm{I_2}$, first proposed by Beckers 1979 for solar studies, p. 19) gave $1000\text{ Å}$ coverage, lower operating temperature ($50\text{--}75^\circ\text{C}$), short path length ($\approx 10\text{ cm}$), instrumental profile modelling, $> 10\text{ yr}$ sealed lifetime, and safe handling.
4. **Laser frequency comb (astro-comb).** Hall & Hänsch (2005 Nobel Prize in Physics); a GPS-stabilized femtosecond laser producing $100\,000$ lines, photonic crystal fibre and filter cavity (p. 21) generate equally spaced lines, about **450 per order** on HARPS against about 150 for ThAr, with photon-noise-limited short-term stability of 5 cm/s against 24 cm/s, stabilised at $10^{-11}$ to $10^{-15}$ and tied to an atomic clock (2026 deck, p. 23, the earlier "$>1000$ per order" is not on the slides), (demonstrated alongside an asteroid 4-Vesta test spectrum on TNG HARPS-N at $5400\text{--}5410\text{ Å}$, elaboration A. Harutyunyan, p. 23) and have reached $\le 10\text{ cm s}^{-1}$ during engineering tests. In practice it remains operationally too complex for routine daily use without dedicated engineers on site, as Luca Malavolta confirmed for HARPS-N.

## Figures

![exo 2026-11-17 p23 improved wavelength reference](../../assets/images/exo_2026-11-17_p23_improved_wavelength_reference.png)
*Astro-comb against ThAr on HARPS, lines per order and stability* (p. 23 of lecture_EP_17_11_2026.pdf).

![exo 2025-11-24 p10 thar simultaneous](../../assets/images/exo_2025-11-24_p10_thar_simultaneous.png)
*Simultaneous ThAr calibration trace interleaved beside the stellar spectrum on the echelle CCD* (p. 10 of lecture_EP_24_11_2025.pdf).

![exo 2025-11-24 p12 thar aging](../../assets/images/exo_2025-11-24_p12_thar_aging.png)
*ThAr lamp emission spectrum aging between 1995 and 2002* (p. 12 of lecture_EP_24_11_2025.pdf).

![exo 2025-11-24 p16 absorption cell](../../assets/images/exo_2025-11-24_p16_absorption_cell.png)
*Common-path absorption cell calibration imprinting reference lines directly onto the stellar spectrum* (p. 16 of lecture_EP_24_11_2025.pdf).

![exo 2025-11-24 p19 iodine cell](../../assets/images/exo_2025-11-24_p19_iodine_cell.png)
*Iodine ($\mathrm{I_2}$) absorption spectrum and advantages over HF* (p. 19 of lecture_EP_24_11_2025.pdf).

![exo 2025-11-24 p23 vesta astrocomb](../../assets/images/exo_2025-11-24_p23_vesta_astrocomb.png)
*4-Vesta spectrum on TNG HARPS-N calibrated with the astro-comb compared against a sparse ThAr lamp spectrum* (p. 23 of lecture_EP_24_11_2025.pdf).

## see also

- [[Exoplanetary_Astrophysics_MOC]]
- 2026-11-17 Exoplanetary Astrophysics
- [[11_High_Precision_Spectrographs_and_Doppler_Measurement]]
- [[13_RV_Wavelength_Calibration_and_Error_Budgets]]
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Instrumental profile stability in radial velocity spectrographs]]



## Vault Connections

- **Prof source**: lecture_EP_17_11_2025.pdf and lecture_EP_24_11_2025.pdf, slides 9 to 27 (2025/2026 decks)

## Linked References

- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Exoplanetary_Astrophysics_MOC]]


