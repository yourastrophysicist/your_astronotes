---
title: "Transiting exoplanets as double-lined spectroscopic eclipsing binaries, model-independent mass ratio and true masses"
type: zettel
created: 2026-12-22
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - radial-velocity
  - masses
  - binary-stars
---

# Transiting exoplanets as double-lined spectroscopic eclipsing binaries, model-independent mass ratio and true masses

> *Measuring the radial velocity curve of both the star and the planet turns the system into the planetary analogue of a double-lined spectroscopic binary, cancelling $\sin i$ in the mass ratio and yielding model-independent masses when the planet also transits.*

---

## Cancelling the inclination ambiguity
In standard single-lined radial velocity surveys, only the stellar semi-amplitude $K_\star$ is measured, leaving the minimum-mass degeneracy $M_p \sin i$. When high-resolution atmospheric spectroscopy also yields the planetary radial velocity semi-amplitude $K_p$ from the same spectrum, the inclination $i$ is identical for both bodies and cancels in the ratio:

$$
\frac{K_\star}{K_p} = \frac{M_p}{M_\star}
$$

If the stellar mass $M_\star$ is known from independent astrophysics (spectral type, stellar models, or asteroseismology such as PLATO), this immediately gives the **true** planetary mass $M_p$ without assuming an inclination.

## Non-transiting inclination from orbital speed
For a non-transiting planet, knowing the planetary orbital velocity $V_{\mathrm{orb}}$ (from Kepler's third law and $M_\star$) together with the measured $K_p$ yields the orbital inclination:

$$
\sin i = \frac{K_p}{V_{\mathrm{orb}}}
$$

(Note: lecture_23_12_2025.pdf, p. 15 prints the typo `Kp=Vorb`.)

## The eclipsing double-lined binary analogue
When the planet **also transits**, the inclination $i$ and the relative radii are constrained by the transit light curve. The star-planet system is then completely analogous to a double-lined spectroscopic eclipsing binary, which serves as the fundamental mass calibrator in stellar astrophysics. Combining $K_\star$, $K_p$, the period $P$, and the transit inclination solves for both $M_\star$ and $M_p$ directly from Newton's law of gravity and Kepler's third law, **without** passing through stellar evolutionary models.

## Practical limitations
This method requires a very bright host star (for sufficient photons at high spectral resolution) and a planetary atmosphere rich enough in absorption lines to produce a detectable Doppler trail.

## Vault Connections
- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-22 - Exoplanetary Astrophysics (Lecture 24, Prof. Piotto)
- **Prof source**: lecture_23_12_2025.pdf, p. 15 (2025/2026 reference deck)
- [[High-resolution spectroscopy of exoplanet atmospheres, Doppler trails and the square root of N lines gain]]
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Combining radial velocity and transits, true mass, radius and bulk density]]
- [[Orbital inclination statistics, the mean of sin i and how close a minimum mass is to the true mass]]
