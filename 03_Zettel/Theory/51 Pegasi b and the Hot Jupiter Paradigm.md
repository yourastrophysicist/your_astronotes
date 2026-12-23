---
title: "51 Pegasi b and the Hot Jupiter Paradigm"
type: zettel
created: 2026-09-28
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - radial-velocity
---

# 51 Pegasi b and the Hot Jupiter Paradigm

> *The discovery of 51 Pegasi b demonstrated that giant planets can exist in ultra-short orbits, shattering the classical Solar System formation model and establishing planetary migration as an essential physical mechanism.*

---

## Core Physical Intuition

Prior to 1995, planetary formation theory was anchored strictly on the architecture of our Solar System. Under the classical core accretion framework, gas giants were assumed to form exclusively beyond the water-ice snow line ($a \gtrsim 3 - 5\text{ AU}$), where low temperatures allow volatile ice condensation to build solid rocky-icy cores of $\sim 10 M_\oplus$ fast enough to trigger runaway gaseous envelope accretion before the protoplanetary gas disk disperses.

On October 6, 1995, Michel Mayor and Didier Queloz announced the discovery of **51 Pegasi b** (informally named *Dimidium*), a companion with minimum mass $M_p \sin i \approx 0.47 M_{\text{Jup}}$ orbiting the solar-type star 51 Pegasi (G2.5V, $d \approx 15.6\text{ pc}$) with an orbital period of only $P \approx 4.23\text{ days}$ at a semi-major axis of $a \approx 0.0527\text{ AU}$.

Because in-situ formation of a gas giant at $0.05\text{ AU}$ is physically forbidden due to insufficient disk mass and stellar radiation destroying ice grains, 51 Pegasi b proved that giant planets must form in cold outer disk regions and subsequently undergo large-scale **orbital migration** (via gravitational torques in the gaseous disk or dynamical planet-planet scattering). Mayor and Queloz were awarded the 2019 Nobel Prize in Physics for this foundational breakthrough.

---

## Key Derivations & Equations

The detection was accomplished via high-precision Doppler spectroscopy using the **ELODIE spectrograph** at the Observatoire de Haute-Provence (OHP).

The line-of-sight radial velocity of the host star follows the Keplerian formula:

$$v_r(t) = \gamma + K [\cos(\nu(t) + \omega) + e \cos\omega]$$

For 51 Peg b, the orbit is circularized by strong tidal dissipation ($e \approx 0$). The radial velocity semi-amplitude is given by:

$$K = \left( \frac{2\pi G}{P} \right)^{1/3} \frac{M_p \sin i}{(M_\star + M_p)^{2/3}} \frac{1}{\sqrt{1 - e^2}}$$

Evaluating this semi-amplitude for 51 Peg b ($M_\star \approx 1.11 M_\odot$, $P = 4.2308\text{ d}$, $M_p \sin i \approx 0.472 M_{\text{Jup}}$):

$$K_{\text{obs}} \approx 55.9 \pm 3.4\text{ m s}^{-1}$$

The equilibrium temperature under zero Albedo ($A_B = 0$) and uniform heat redistribution:

$$T_{\text{eq}} = T_\star \left( \frac{R_\star}{2a} \right)^{1/2} \approx 5768\text{ K} \left( \frac{1.24 R_\odot}{2 \times 0.0527\text{ AU}} \right)^{1/2} \approx 1280\text{ K}$$

---

## Astrophysical Context

- **Tidal Circularization and Synchronization**: Due to the close orbital proximity, tidal friction rapidly circularizes the orbit ($\tau_{\text{circ}} \sim 10^7 - 10^8\text{ yr}$) and synchronizes planetary rotation with the orbital period, creating permanent day and night hemispheres with strong zonal equatorial eastward jet streams.
- **Migration Mechanisms**: 
  1. *Type II Disk Migration*: The giant planet opens an annular gap in the protoplanetary disk and migrates inwards locked to the viscous accretion timescale of the gas.
  2. *High-Eccentricity Migration*: Gravitational scattering among multiple giant planets or Kozai-Lidov cycles with a distant companion excites high orbital eccentricity, followed by tidal circularization at periastron.
- **Demographic Impact**: Hot Jupiters are rare ($\sim 0.5 - 1.0\%$ of FGK field stars), yet their massive Doppler signals ($K \sim 50 - 100\text{ m/s}$) and high geometric transit probabilities ($\mathcal{P}_{\text{tr}} \sim 10\%$) made them the pioneering vanguard of modern exoplanetary astronomy.

---

## Connections & Zettel Links

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Master Lecture Reference**: [[00_Introduction_and_Course_Overview]], [[02_Exoplanet_Discovery_and_Taxonomy]]
- **Related Zettels**:
  - [[Keplerian radial velocity and Doppler semi-amplitude]]
  - [[Exoplanet demographic distributions and survey completeness]]
  - [[Pebble accretion and planetary orbital migration]]
  - [[Exoplanetary Diversity and Solar System Non-Representativeness]]
