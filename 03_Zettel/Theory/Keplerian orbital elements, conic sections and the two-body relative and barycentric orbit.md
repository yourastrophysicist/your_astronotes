---
title: "Keplerian orbital elements, conic sections and the two-body relative and barycentric orbit"
type: zettel
created: 2026-10-06
moc:
  - "[[Computational_Astrophysics_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - orbital-elements
  - celestial-mechanics
  - kepler-laws
---

# Keplerian orbital elements, conic sections and the two-body relative and barycentric orbit

> *A two-body orbit is fixed by seven elements, and the radial velocity of the star follows from taking the star's barycentric orbit and projecting it on the line of sight.*

---

## Orbit shape
For an ellipse with the star in one focus, the separation at true anomaly $f$ is

$$r(f)=\frac{a\,(1-e^{2})}{1+e\cos f}.$$

For a circle $e=0$ and $r=a$. In Cartesian form $x^2/a^2+y^2/b^2=1$ with $b=a\sqrt{1-e^2}$.

## Conic sections (quiz)
- $0< e< 1$ ellipse, $e=0$ circle, $e=1$ parabola, $e>1$ hyperbola.
- Only the circle and the ellipse are **closed** orbits. Parabolic and hyperbolic paths belong to bodies from outside the system (interstellar objects). Periodic comets are elliptical with very high but smaller than one eccentricity.

## The seven orbital elements
The semi-major axis $a$, eccentricity $e$, period $P$ (linked to $a$ by the third law), time of periastron passage $T_0$, inclination $i$ to the plane of the sky, longitude of the ascending node $\Omega$ and argument of periastron $\omega$. They fix the orbit and allow prediction of events such as transits, but a precise prediction needs all of them with high precision, which is hard for noisy exoplanet data, so approximations are used.

## Kepler's laws (Newtonian, no relativity needed)
1. Elliptical orbit with the star at one focus.
2. Equal areas swept in equal times.
3. $P^2\propto a^3$, with $P^{2}=4\pi^{2}a^{3}/[G(M_\star+M_p)]$ for the relative orbit.

## Relative versus absolute orbit
- **Relative orbit.** $a$ is the star-planet separation, third law with the sum of masses.
- **Absolute (barycentric) orbit.** The star moves on its own ellipse of semi-major axis $a_\star=a\,M_p/(M_\star+M_p)$ about the barycentre. Its position along the line of sight is $z$. Differentiating, $\dot z$ is the radial velocity, which depends on $i$, $e$, $\omega$ and the phase. For a circular orbit the variation is a sinusoid, for $e>0$ it is distorted.
- With $M_p\ll M_\star$ and the third law the amplitude condenses into

  $$K=\left(\frac{2\pi G}{P}\right)^{1/3}\frac{M_p\sin i}{M_\star^{2/3}\sqrt{1-e^{2}}}.$$

  Fit $P$, $K$, $e$, $\omega$ and $T_0$ from nightly measurements. More data give a better prediction.

Orbits are described the same way in the transit method, see [[Geometric transit probability R star over a]].

---

## Wikipedia definitions

- **Orbital elements**. The parameters needed to uniquely specify a Kepler orbit. ([Wikipedia](https://en.wikipedia.org/wiki/Orbital_elements))
- **Two-body problem**. Predicting the motion of two bodies orbiting each other under their mutual gravity. ([Wikipedia](https://en.wikipedia.org/wiki/Two-body_problem))
- **Barycenter**. The centre of mass about which two bodies orbit. ([Wikipedia](https://en.wikipedia.org/wiki/Barycenter_(astronomy)))
- **Kepler's laws of planetary motion**. Three laws describing elliptical orbits, equal areas and the period-distance relation. ([Wikipedia](https://en.wikipedia.org/wiki/Kepler's_laws_of_planetary_motion))
- **Orbital eccentricity**. A number from 0 (circle) upward that measures how elongated an orbit is. ([Wikipedia](https://en.wikipedia.org/wiki/Eccentricity_(orbit)))
- **True anomaly**. The angle between periastron and the body's position as seen from the focus. ([Wikipedia](https://en.wikipedia.org/wiki/True_anomaly))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Ellipse parameters|600](https://commons.wikimedia.org/wiki/Special:FilePath/Ellipse_Parameter_Diagram.png?width=700)
*Ellipse parameters* ([Commons file page](https://commons.wikimedia.org/wiki/File:Ellipse_Parameter_Diagram.png))

![Periapsis in an orbit animation|600](https://commons.wikimedia.org/wiki/Special:FilePath/Orbit_Animation_Periapsis.gif?width=700)
*Periapsis in an orbit animation* ([Commons file page](https://commons.wikimedia.org/wiki/File:Orbit_Animation_Periapsis.gif))

![Two-body Jacobi coordinates|600](https://commons.wikimedia.org/wiki/Special:FilePath/Two-body_Jacobi_coordinates.svg?width=700)
*Two-body Jacobi coordinates* ([Commons file page](https://commons.wikimedia.org/wiki/File:Two-body_Jacobi_coordinates.svg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-06 Computational Astrophysics
- **Prof source**: POD_CA25_Lecture1_introduction to_Exoplanets.pdf, slides 20 to 27
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Exoplanet Transit Geometry and Impact Parameter]]
- [[Combining radial velocity and transits, true mass, radius and bulk density]]
- **Verify**: the board derivation was partly inaudible, the equations above are the standard forms.
