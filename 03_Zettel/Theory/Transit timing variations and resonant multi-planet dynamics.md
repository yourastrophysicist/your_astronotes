---
layout: "default"
title: "Transit timing variations and resonant multi-planet dynamics"
---
in a single-planet system, transits recur with strict periodicity: $t_n = t_0 + n P$. in multi-planet systems, mutual gravitational perturbations cause individual transit times to deviate from a linear ephemeris, producing **Transit Timing Variations (TTVs)**.

## mean motion resonance (mmr) amplification

TTV amplitudes are dramatically enhanced when two planets orbit near a first-order Mean Motion Resonance (MMR), where period ratio $P_2 / P_1 \approx j / (j - 1)$:
- e.g. $2:1$ ($j=2$), $3:2$ ($j=3$).

the mutual conjunctions occur repeatedly at the same orbital longitudes, coherently pumping orbital eccentricities and shifting the time of transit.

## the ttv super-period formula

the perturbations oscillate with a characteristic **super-period** $P_{\text{TTV}}$:

$$P_{\text{TTV}} = \frac{1}{\left\lvert \frac{j}{P_2} - \frac{j - 1}{P_1} \right\rvert} = \frac{P_1}{j \lvert \Delta\rvert}$$

where $\Delta$ is the normalized distance from exact resonance:

$$\Delta \equiv \frac{P_2}{P_1} \left( \frac{j - 1}{j} \right) - 1$$

as $\Delta \to 0$, the super-period becomes long ($P_{\text{TTV}} \sim \text{months to years}$), and the TTV amplitude diverges as:

$$\delta t_{\text{TTV}} \sim P_1 \left( \frac{M_2}{M_\star} \right) \frac{1}{\lvert \Delta\rvert}$$

## measuring true planetary masses without radial velocity

TTVs provide a method to weigh exoplanets that are too small, too distant, or around host stars too faint/active for Doppler spectrographs:
1. the amplitude of the TTV on planet 1 is directly proportional to the mass of the perturber $M_2 / M_\star$.
2. the phase of the TTV waveform constrains the planetary eccentricities $(e_1, e_2)$ and arguments of periastron $(\omega_1, \omega_2)$.
3. this method weighed the TRAPPIST-1 terrestrial planets and confirmed Kepler-90 and Kepler-11 architectures.

## in class, 14 dec 2026 (2026-12-14 lecture)

- **historical origin (`81:56 to 84:53`, `lecture_09_12_2025.pdf p. 35`)**. Newton's law failed to match Keplerian ellipses for Jupiter and Saturn (the "great inequality"), solved by Laplace's perturbation theory. Independently in 1845, Adams and Le Verrier predicted Neptune from gravitational anomalies in Uranus's orbit assuming the Titius-Bode law for its distance (note that in speech at `83:34`, Piotto accidentally swapped the two planet names).
- **observational minimum and Gaia Q&A (`84:53 to 88:54`)**. Unlike Neptune, exoplanet perturbers have no known spacing law, and at least three transits are required to detect a period change (more in practice with measurement noise). Asked whether TTVs suit Gaia DR4, Piotto clarified that Gaia is an astrometric mission rather than a dense transit survey, whereas TTVs apply to Kepler, TESS, CHEOPS, and PLATO light curves.

## in class, 15 dec 2026 (2026-12-15 lecture)

- **the O-C diagram and period-error drift (`08:55 to 16:44`, `lecture_16_12_2025.pdf pp. 6 to 7`)**. Plotting observed minus calculated linear-ephemeris mid-times ($O-C = T_{\rm obs}(N) - [T_0 + NP]$) reveals non-Keplerian perturbations, illustrated via `WASP-47` (`Becker et al. 2015`, `Agol & Fabrycky 2018`). Even without a perturber, a 1-minute error in $P$ on a 5-day hot Jupiter wipes out the predicted transit within a year (`(*computed*)` $73\text{ orbits} \times 1\text{ min} = 73\text{ min}$, half a transit duration).
- **dynamical confirmation equal to RV (`19:15 to 24:10`, `43:41 to 48:45`, `pp. 16 to 20`)**. Because transit light curves suffer from false positives, only a dynamical mass below $12\text{--}13\,M_{\rm J}$ confirms a planet. For faint Kepler hosts unreachable by Doppler spectroscopy, analytical perturbation models or numerical N-body integration such as `TRADES` (`Borsato et al. 2014`, developed in Padova by Luca Borsato) invert the $O-C$ curve (shown on `Kepler-9`'s anticorrelated 2:1 MMR and `KOI-142.01`/`Kepler-88`) to deliver true planet masses as definitive as RV confirmation.
- **the CHEOPS TTV story (`39:57 to 43:41`)**. Piotto recalled arguing strongly with Nobel laureate Didier Queloz (CHEOPS Science Manager), who initially dismissed TTVs as useless, whereas ESA approved CHEOPS largely for its targeted multi-epoch TTV capability, now accounting for most of CHEOPS's ~100 published papers.

![exo 2025-12-16 p07 oc diagram](../../assets/images/exo_2025-12-16_p07_oc_diagram.png)
*Linear ephemeris fit and Observed minus Calculated ($O-C$) diagram modelled after `WASP-47` (lecture_16_12_2025.pdf, p. 7).*

![exo 2025-12-16 p19 kepler9 koi142 ttv](../../assets/images/exo_2025-12-16_p19_kepler9_koi142_ttv.png)
*Anticorrelated $O-C$ timing curves in `Kepler-9` (Holman et al. 2010) and large-amplitude TTVs in `KOI-142.01` / `Kepler-88` (Nesvorný et al. 2013) (lecture_16_12_2025.pdf, p. 19).*

## see also

- [[Exoplanetary_Astrophysics_MOC]]
- [[18_Space_Transit_Surveys_TTVs_and_Resonances]]
- [[22_Case_Study_K2_19_System_and_Atmospheric_Dynamics]]
- [[Mandel-Agol analytical transit light curve model]]
- [[Statistical validation versus radial velocity confirmation of transiting exoplanets]]
- [[Transit duration variations, barycentric velocity and inclination precession from exomoons]]
- [[Mid-transit time precision and ephemeris drift, why follow-up can miss a transit]]



## Vault Connections

- **Prof source**: lecture_16_12_2025.pdf, slides 4 to 20 and lecture_09_12_2025.pdf, slide 35 (2025/2026 decks)
- **Source lecture notes**: 2026-12-14 Exoplanetary Astrophysics, Lecture 21 and 2026-12-15 Exoplanetary Astrophysics, Lecture 22

## Linked References

- [[Millisecond pulsar timing and planetary companions]]
- [[Exoplanetary_Astrophysics_MOC]]


