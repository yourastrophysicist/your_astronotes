---
layout: "default"
title: "Earth coordinates"
---
to specify a point on the Earth's surface (or, equivalently, on the celestial sphere if I treat Earth as a unit sphere), I need **two angles**.

the Earth's rotation axis defines two **poles**: north (P) and south (P'). perpendicular to the axis, through the center, is the **equatorial plane**. its intersection with the surface is the **equator**.

- a **parallel** of latitude is a small circle parallel to the equator
- a **meridian** is a half-great-circle joining the two poles

![sphereastro-16.png](../../assets/images/sphereastro-16.png)

---

## the two coordinates

**geographical latitude** $\phi$: the angle between the local vertical and the equatorial plane.
- positive in the northern hemisphere, negative in the southern
- $\phi \in [-90°, +90°]$
- *also equals the altitude of the celestial pole on the local horizon* (this is what every navigation table exploits)

**geographical longitude** $\theta$ (sometimes written $\lambda$): the angle between the meridian through the point and the **Greenwich meridian** ($\theta = 0$).
- positive eastward, negative westward
- $\theta \in [-180°, +180°]$ or equivalently $[0°, 360°]$

![sphereastro-17.png](../../assets/images/sphereastro-17.png)

---

## distance between two points on Earth

the great-circle distance between points $1$ and $2$ on the Earth's surface follows directly from the **spherical cosine rule** (see [[Spherical trigonometry]]):
$$\cos a = \cos A \sin b \sin c + \cos b \cos c$$

set up the spherical triangle with the north pole as one vertex, then:
- $b = 90° - \phi_1$ (co-latitude of point 1)
- $c = 90° - \phi_2$ (co-latitude of point 2)
- $A = \lambda_1 - \lambda_2$ (difference in longitude)

so:
$$\cos a = \cos(\lambda_1 - \lambda_2)\sin(90° - \phi_1)\sin(90° - \phi_2) + \cos(90° - \phi_1)\cos(90° - \phi_2)$$
$$\quad = \cos(\lambda_1 - \lambda_2)\cos\phi_1\cos\phi_2 + \sin\phi_1\sin\phi_2$$

then $a$ is in radians, and the surface distance is $d = a R_\oplus$ with $R_\oplus = 6400$ km.

### worked example - Helsinki to La Palma

with $\phi_1 = 60.0°, \lambda_1 = 25.0°$ (Helsinki) and $\phi_2 = 28.7°, \lambda_2 = -17.9°$ (La Palma):

$\Delta\lambda = \lambda_1 - \lambda_2 = 42.9°$

substituting into the spherical cosine rule:
$$\cos\theta = \sin 60.0^\circ\sin 28.7^\circ + \cos 60.0^\circ\cos 28.7^\circ\cos 42.9^\circ \approx 0.7372$$

so $\theta \approx 42.51^\circ \approx 0.7419$ rad, and
$$d = R_\oplus \theta \approx 6400 \times 0.7419 \approx 4748~\text{km}$$
using the mean Earth radius $R = 6371$ km gives $d \approx 4727$ km (on a spherical Earth; precise geodesy uses an oblate reference ellipsoid).

Source 2026: [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) sec 1; 1.1 slides 12-14.

![sphereastro-18.png](../../assets/images/sphereastro-18.png)

---

## why the latitude $\phi$ also gives the altitude of the celestial pole

a quick geometric argument: the Earth's rotation axis is the line on which both the geographic poles and the celestial poles sit. at a point of latitude $\phi$, the local vertical makes an angle $\phi$ with the equatorial plane, so it makes an angle $90° - \phi$ with the rotation axis. this means the celestial pole appears in the local sky at altitude $\phi$ above the horizon.

so by measuring how high Polaris sits above the northern horizon, I directly read off my latitude. before GPS, this was navigation.

---

## where it goes wrong

- one arcminute of latitude is one nautical mile, 1.852 km, everywhere. one degree of longitude shrinks as $\cos\phi$.
- geodetic and geocentric latitude differ by up to $11.5'$ because the Earth is flattened.
- the sign convention of longitude. east positive is the modern standard, but older tables use west positive.

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Spherical_astronomy_complete]]
- [[Celestial sphere and great circles]]
- [[Spherical trigonometry]]
- [[Equatorial system]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_sph1-13.png](../../assets/images/obs_sph1-13.png)
*Geographic coordinates: latitude phi, longitude lambda on Earth.*

![obs_sph1-14.png](../../assets/images/obs_sph1-14.png)
*Parallels of latitude and meridians of longitude.*

![obs_sph1-15.png](../../assets/images/obs_sph1-15.png)
*Spherical distance between two points on Earth surface.*

![obs_sph1-16.png](../../assets/images/obs_sph1-16.png)
*Application of spherical cosine law to terrestrial navigation.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Geographic coordinate system|500](https://commons.wikimedia.org/wiki/Special:FilePath/FedStats_Lat_long.svg?width=600)
*A simple figure explaining latitude and longitude* ([Commons file page](https://commons.wikimedia.org/wiki/File:FedStats_Lat_long.svg), Unknown authorUnknown author, Public domain, as used on the Wikipedia article [Geographic coordinate system](https://en.wikipedia.org/wiki/Geographic_coordinate_system))

- **Geographic coordinate system**. "A geographic coordinate system (GCS) is a spherical or geodetic coordinate system for measuring and communicating positions directly on Earth as latitude and longitude. It is the simplest, oldest, and most widely used type of the various spatial reference systems that are in use, and forms the basis for most others." ([Wikipedia](https://en.wikipedia.org/wiki/Geographic_coordinate_system))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[AU calibration parallax and parsec]]
- [[Atmospheric refraction]]
- [[Celestial sphere and great circles]]
- [[Equatorial system]]
- [[Spherical trigonometry]]
- [[Spherical_astronomy_complete]]
- [[Time keeping in astronomy]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Astrophysics_MOC]]

