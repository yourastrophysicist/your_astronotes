---
layout: "default"
title: "Rossiter-McLaughlin effect and spin-orbit obliquity"
---
the Rossiter-McLaughlin (RM) effect is a spectroscopic anomaly observed when a transiting exoplanet crosses the disk of a rotating host star.

## physical mechanism

as the star rotates with projected equatorial velocity $v_\star \sin i_\star$:
- one hemisphere rotates toward the observer (blueshifted).
- the opposite hemisphere rotates away (redshifted).

when a planet transits:
1. it first occults a portion of the blueshifted approaching limb, causing the disk-integrated light to appear redshifted.
2. at mid-transit, it crosses the projected stellar rotation axis (zero anomaly for aligned orbits).
3. it occults the redshifted receding limb, causing the net light to appear blueshifted.

this traces a characteristic velocity curve anomaly $\Delta v_{\text{RM}}(t)$ superimposed on the Keplerian motion.

## the velocity anomaly amplitude

for a star with radius $R_\star$ and rotational velocity $v \sin i_\star$:

$$\Delta v_{\text{RM}} \approx \left( \frac{R_p}{R_\star} \right)^2 (v_\star \sin i_\star) \sqrt{1 - b^2}$$

where $b = \frac{a \cos i}{R_\star}$ is the transit impact parameter.

## measuring the sky-projected spin-orbit obliquity

the asymmetry and sign of the RM anomaly directly constrain the **sky-projected obliquity** $\lambda$ (the angle between the stellar spin axis and the planetary orbital angular momentum vector):
- **aligned orbit** ($\lambda \approx 0^\circ$): symmetric redshift-then-blueshift signal (characteristic of gentle disk migration).
- **misaligned / retrograde orbit** ($\lambda \approx 180^\circ$): reversed blueshift-then-redshift signal (characteristic of violent dynamical scattering, Kozai-Lidov cycles, or planet-planet encounters).
- **polar orbit** ($\lambda \approx 90^\circ$): monotonic anomaly.

Winn et al. (2010) discovered that hot Jupiters around hot stars ($T_{\text{eff}} > 6250\text{ K}$, Kraft break) frequently exhibit large misalignments due to thin convective envelopes unable to tidal realign the star.

## In class, 24 Nov 2026 (24 Nov lecture)

- **History.** Discovered in 1924, independently, by Rossiter on Beta Lyrae and McLaughlin on Algol, in eclipsing binaries, where the anomaly is large and clear on top of the orbital sinusoid.
- **Rotation sets the size.** Mean equatorial velocities from the slide table, O5 190, B0 200, B5 210, A0 190, A5 160, F0 95, F5 25, G0 12 km/s. Fast rotators give big anomalies but broad lines that are hard to centre.
- **Amplitude in lecture units** (p. 14 of the 1 Dec 2025 deck),

  $$A_{\rm RV} = 52.8\ \text{m s}^{-1}\left(\frac{V_s}{5\ \text{km s}^{-1}}\right)\left(\frac{r}{R_{\rm Jup}}\right)^{2}\left(\frac{R}{R_\odot}\right)^{-2},$$

  the transit depth times the rotation speed. Radius of the planet, not mass. A star with little rotation shows no effect. For the Sun ($V_s \approx 2$ km/s) Jupiter gives about 21 m/s and the Earth about 0.17 m/s (my numbers from the formula).
- **Two inclinations, stressed twice in class.** $i$, orbit against line of sight, gives the impact parameter and comes from the light curve. $\lambda$, orbit against stellar spin, comes from the Rossiter-McLaughlin effect. Impact parameter changes the shape but keeps an aligned anomaly symmetric. $\lambda = 30°$ already makes it clearly asymmetric, $60°$ completely different.
- **Cases.** Aligned (symmetric), retrograde (reversed, rare), polar crossing one hemisphere only (one sign, even rarer). All are observed.
- **Examples from the slides.** HD 209458, $\lambda = -0.1 \pm 2.4°$ (first measurements were aligned). HD 147506, proposed as a misalignment candidate because of its high eccentricity. Cochran et al. 2008, $9.3 \pm 9.3°$. XO-3 (Hébrard et al. 2008), $70°$. HAT-P-7, $182°$, retrograde.
- Formation argument as given. A collapsing, rotating cloud makes a disk parallel to the stellar equator, so low obliquities are expected, but the paradigm for exoplanets is diversity, and large obliquities constrain formation and later evolution of the planet and its system.

![exo 2025-12-01 p12 rm tracks](../../assets/images/exo_2025-12-01_p12_rm_tracks.png)
*Summary of tracks* (p. 12 of lecture_EP_01_12_2025.pdf).

![exo 2025-12-01 p14 rm amplitude](../../assets/images/exo_2025-12-01_p14_rm_amplitude.png)
*Amplitude of the effect* (p. 14 of lecture_EP_01_12_2025.pdf).

- **Source lecture note**. 2026-11-24 Exoplanetary Astrophysics (sections 2 to 4)

## see also

- [[Exoplanetary_Astrophysics_MOC]]
- [[15_Planetary_Transits_Geometry_and_Rossiter_McLaughlin]]
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Mandel-Agol analytical transit light curve model]]



## Vault Connections

- **Prof source**: lecture_EP_01_12_2025.pdf, slides 5 to 18 (2025/2026 deck)

## Linked References

- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Exoplanetary_Astrophysics_MOC]]


