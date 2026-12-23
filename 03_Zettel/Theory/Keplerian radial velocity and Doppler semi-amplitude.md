---
layout: "default"
title: "Keplerian radial velocity and Doppler semi-amplitude"
---
the radial velocity (RV) method measures the periodic Doppler shift of stellar absorption lines induced by the gravitational tug of an orbiting exoplanet around the common center of mass.

## the line-of-sight velocity equation

for a star on a Keplerian orbit with semi-major axis $a_\star$, eccentricity $e$, inclination $i$, and argument of periastron $\omega$, the line-of-sight velocity is:

$$v_r(t) = \gamma + K \left[ \cos(\nu(t) + \omega) + e \cos\omega \right]$$

where $\gamma$ is the systemic barycentric radial velocity, $\nu(t)$ is the true anomaly obtained by solving Kepler's equation:

$$M(t) = \frac{2\pi}{P}(t - t_p) = E(t) - e \sin E(t), \quad \tan\frac{\nu}{2} = \sqrt{\frac{1+e}{1-e}} \tan\frac{E}{2}$$

and $K$ is the **radial velocity semi-amplitude**.

## derivation of the semi-amplitude K

from conservation of orbital angular momentum and Kepler's third law ($P^2 = \frac{4\pi^2 a^3}{G(M_\star + M_p)}$), the semi-amplitude of the star is:

$$K = \left( \frac{2\pi G}{P} \right)^{1/3} \frac{M_p \sin i}{(M_\star + M_p)^{2/3}} \frac{1}{\sqrt{1 - e^2}}$$

in practical astronomical units:

$$K \approx 28.43\text{ m s}^{-1} \left( \frac{M_p \sin i}{M_{\text{Jup}}} \right) \left( \frac{M_\star}{M_\odot} \right)^{-2/3} \left( \frac{P}{1\text{ yr}} \right)^{-1/3} \frac{1}{\sqrt{1 - e^2}}$$

for Earth around the Sun, the reflex semi-amplitude is a minuscule:

$$K_\oplus \approx 8.9\text{ cm s}^{-1}$$

measuring $K$ determines the minimum planetary mass $M_p \sin i$. the $\sin i$ degeneracy is broken if the planet also transits ($i \approx 90^\circ$) or via astrometry.

## In class, 16 Nov 2026 (16 Nov lecture)
- Piotto derived $K$ for a circular orbit from Kepler's third law, $a_p \gg a_\star$ and $M_\star a_\star = M_p a_p$, then wrote it in practical units, $K \simeq 28.4$ m/s $(M_p\sin i/M_J)(M_\star/M_\odot)^{-2/3}(P/1\,{\rm yr})^{-1/3}$.
- Reference values, the Sun seen edge-on: **Earth 8.9 cm/s**, **Jupiter 12.5 m/s** (my check with the formula). Present spectrographs reach about 1 m/s.
- The curve gives $P$, $e$, $\omega$, $K$ and $M_p\sin i$. Examples shown: $e = 0$ (a 0.6 $M_J$ planet, and 51 Peg b), $e = 0.3$ (2.96 $M_J$), and theoretical curves for $e = 0.7$ and 0.9. At high $e$ the signal can be squeezed into a short window near periastron and missed by sparse sampling.
- How close $M_p\sin i$ is to $M_p$ on average: [[Orbital inclination statistics, the mean of sin i and how close a minimum mass is to the true mass]].
- **Deck check (2026 deck, arrived 23 Nov).** The slide writes $V_{\rm obs} = 28.4\,m_p\sin i/(P^{1/3}m_s^{2/3})$ m/s with $m_p$ in $M_J$, $m_s$ in $M_\odot$ and $P$ in years (p. 9). Its Solar System table gives **Jupiter 12.4 m/s** and **Earth 0.089 m/s**, Saturn 2.75, Uranus 0.297, Neptune 0.281 (p. 11). RV gives $P$, $\omega$, $e$, $T$ and $K$, never $\Omega$ or $i$ (p. 15). The two example planets are **HD 11964** ($0.6\,M_J$, $e \approx 0$) and **HD 66428** ($2.96\,M_J$, $e \approx 0.3$), Butler et al. 2006 (p. 16).

![exo 2026-11-16 p11 ss rv amplitudes](../../assets/images/exo_2026-11-16_p11_ss_rv_amplitudes.png)
*Reflex velocity of the Sun from each planet* (p. 11 of lecture_EP_16_11_2026.pdf).

![exo 2026-11-16 p16 eccentricity examples](../../assets/images/exo_2026-11-16_p16_eccentricity_examples.png)
*HD 11964, 51 Peg b and HD 66428* (p. 16 of lecture_EP_16_11_2026.pdf).

## Machine-checked in Lean (2026-11-23)


- `velocity_cubed` proves, from $P^2 G(M_\star + M_p) = 4\pi^2 a^3$ and $M_\star a_\star = M_p a_p$ alone, that the star's speed $V = 2\pi a_\star/P$ satisfies $V^3 = 2\pi G M_p^3/[P(M_\star + M_p)^2]$. It is exact, with none of the slide's approximations $a_p \gg a_\star$ or $M_\star \gg M_p$.
- `velocity_eq` is the same with the real cube root, the usual $K = (2\pi G/P)^{1/3} M_p (M_\star + M_p)^{-2/3}$ for $\sin i = 1$ and $e = 0$.
- `prefactor_28_4` proves that with $G = 6.674\times10^{-11}$, $M_J = 1.898\times10^{27}$ kg, $M_\odot = 1.989\times10^{30}$ kg and 1 yr $= 3.156\times10^7$ s, the prefactor lies between 28.4 and 28.5 m/s.
- Still informal: the eccentric factor $1/\sqrt{1-e^2}$, which needs the Keplerian orbit and the line-of-sight projection.

## see also

- [[Exoplanetary_Astrophysics_MOC]]
- [[10_Radial_Velocity_Foundations_and_Keplerian_Orbits]]
- [[High-precision spectrographs and laser frequency combs]]
- [[Stellar activity signals and radial velocity jitter mitigation]]
- [[Rossiter-McLaughlin effect and spin-orbit obliquity]]



## Vault Connections

- **Prof source**: lecture_EP_16_11_2026.pdf, slides 4 to 19 (this year) and lecture_EP_11_11_2025.pdf, slides 4 to 17 (2025/2026 deck)

## Linked References

- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[High-precision spectrographs and laser frequency combs]]
- [[Millisecond pulsar timing and planetary companions]]
- [[Rossiter-McLaughlin effect and spin-orbit obliquity]]
- [[Stellar activity signals and radial velocity jitter mitigation]]
- [[Exoplanetary_Astrophysics_MOC]]


