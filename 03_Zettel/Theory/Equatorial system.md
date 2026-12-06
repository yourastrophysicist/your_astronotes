---
layout: "default"
title: "Equatorial system"
---
if I want a coordinate system that does *not* depend on the observer or the time, I must hook into something that is fixed relative to the stars. the Earth's rotation axis is (almost) constant, so the **celestial pole** and **celestial equator** are fixed.

reference plane: the **celestial equator** (the projection of the Earth's equator onto the celestial sphere).

key reference point: the $\gamma$ **point** (vernal equinox, "punto gamma"), the spring intersection of the celestial equator with the ecliptic. equivalently, the apparent position of the Sun on the celestial sphere on March 21, when it crosses the equator going from south to north.

![sphereastro-21.png](../../assets/images/sphereastro-21.png)

---

## the two catalog coordinates

**right ascension** $\alpha$ or RA: the angular distance from the $\gamma$ point along the celestial equator, measured eastward.
- usually expressed in **hours**: $\alpha \in [0\text{h}, 24\text{h}]$, with $1$ h $\to 15°$
- analogue of geographic longitude on the celestial sphere

**declination** $\delta$: the angular height of the body above (positive) or below (negative) the celestial equator.
- $\delta \in [-90°, +90°]$
- analogue of geographic latitude

both $\alpha$ and $\delta$ are **independent of the Earth's rotation and of the observer's position**. so they can be tabulated in star catalogs (Hipparcos, Gaia, etc.).

---

## what stars do over a night

during the night the stars *appear* to rotate around the celestial pole. the height of the pole on the local horizon is the **observer's latitude** $\phi$.

![sphereastro-22.png](../../assets/images/sphereastro-22.png)

four categories, depending on declination $\delta$ and latitude $\phi$:

| condition | what the star does |
|---|---|
| $\delta + \phi > 90°$ | **circumpolar**: always above the horizon, visible 24 h |
| $\phi - 90° < \delta$ and not circumpolar | rises and sets, visible some hours each night |
| $\delta = 0$ | rises exactly at E, sets exactly at W, visible exactly 12 h |
| $\delta < \phi - 90°$ | **never visible** from that latitude |

---

## three views from different latitudes

extreme cases give clean intuition:

![sphereastro-23.png](../../assets/images/sphereastro-23.png)

- **at the north pole** ($\phi = 90°$): the celestial pole is at the zenith. only half the celestial sphere is visible. all visible stars are circumpolar and visible for 24 h. the celestial equator coincides with the horizon.
- **at $30°$ S**: a generic latitude. some circumpolar stars (around the south pole), some rise/set. the celestial equator is tilted relative to the horizon by $90° - \lvert \phi\rvert = 60°$.
- **at the equator** ($\phi = 0°$): you see the whole celestial sphere over a year. there are no circumpolar stars. all stars are visible exactly 12 h each day.

### fraction of accessible sky over 24 h

excluding the anti-circumpolar spherical cap of half-angle $\lvert\phi\rvert$ (solid angle $\Omega_{\rm cap} = 2\pi(1 - \cos\lvert\phi\rvert)$) from the full $4\pi$ sphere gives the fraction of sky that ever rises above the horizon from latitude $\phi$:
$$f_{\rm visible} = \frac{4\pi - 2\pi(1 - \cos|\phi|)}{4\pi} = \frac{1 + \cos|\phi|}{2}$$
so $f_{\rm visible} = 1$ at the equator ($\phi = 0^\circ$), $0.883$ at $\phi = 40^\circ$, $0.854$ at $\phi = 45^\circ$, and $0.5$ at the poles ($\lvert\phi\rvert = 90^\circ$).

Source 2026: [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) sec 2; 1.1 slides 17-22, 52.

---

## hour angle - the local cousin of right ascension

declination $\delta$ tells me **which circle of declination** the body sits on. but the $\gamma$ point itself moves across the sky during the night because of Earth's rotation, so I cannot use $\alpha$ alone to find the body in real time. I need a *local* coordinate paired with $\alpha$.

definition: the **hour angle** $h$ is the angle measured along the celestial equator clockwise from the south meridian to the body's hour circle (the great circle through the celestial poles and the body).

![sphereastro-24.png](../../assets/images/sphereastro-24.png)

so $h$ tells me how far past the meridian the star has gone. at the moment of upper culmination, $h = 0$. six hours after that, $h = 6$ h. when the star sets, $h = h_{s,t}$ given by Culmination and rise/set.

---

## sidereal time and the master relation

the **local sidereal time** (LST or $\Theta$) is the hour angle of the $\gamma$ point itself. once I know $\Theta$ at my location, I can find any star whose $\alpha$ and $\delta$ I have:
$$\boxed{\,\Theta = h + \alpha\,}$$

practical use: I point my telescope at a star with known $(\alpha, \delta)$, read $h$ off the hour wheel, and that gives me the LST.

equivalent statement: $\alpha = \Theta - h$. so a star is at the meridian (its highest point) when $h = 0$, i.e. when $\alpha = \Theta$.

---

## worked example

Sirius has $\alpha = 6^{\rm h}45^{\rm m}$. it crosses the meridian when the local sidereal time is $\Theta = 6^{\rm h}45^{\rm m}$. if my sidereal clock reads $\Theta = 4^{\rm h}00^{\rm m}$, then

$$h = \Theta - \alpha = -2^{\rm h}45^{\rm m}$$

the star is east of the meridian and will culminate in 2 hours 45 minutes of sidereal time.

## where it goes wrong

- right ascension grows eastward, hour angle grows westward. the sign of $h$ tells me on which side of the meridian the star is.
- right ascension is given in hours, declination in degrees. I convert before any trigonometry.
- a pair $(\alpha, \delta)$ means nothing without the equinox it refers to, J2000.0 today.

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Spherical_astronomy_complete]]
- [[Earth coordinates]]
- [[Sidereal vs solar time]]
- [[Alt-azimuth ↔ equatorial transformations]]
- Culmination and rise/set

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_sph1-17.png](../../assets/images/obs_sph1-17.png)
*Equatorial coordinate system: celestial equator, vernal equinox gamma.*

![obs_sph1-18.png](../../assets/images/obs_sph1-18.png)
*Right ascension alpha and declination delta definitions.*

![obs_sph1-19.png](../../assets/images/obs_sph1-19.png)
*Hour angle h and local celestial meridian.*

![obs_sph1-20.png](../../assets/images/obs_sph1-20.png)
*Relation between Local Sidereal Time, hour angle, and right ascension: Theta = h + alpha.*

![obs_sph1-21.png](../../assets/images/obs_sph1-21.png)
*Declination delta determines visibility from observer latitude phi.*

![obs_sph1-22.png](../../assets/images/obs_sph1-22.png)
*Polar distance p = 90 deg - delta.*

![obs_sph1-23.png](../../assets/images/obs_sph1-23.png)
*Equatorial coordinate grid on the celestial sphere.*

![obs_sph1-24.png](../../assets/images/obs_sph1-24.png)
*Apparent daily motion of celestial objects along diurnal circles.*

![obs_sph1-25.png](../../assets/images/obs_sph1-25.png)
*Equatorial mount vs alt-azimuth mount tracking.*

![obs_sph1-26.png](../../assets/images/obs_sph1-26.png)
*German equatorial mount and fork mount configurations.*

![obs_sph1-27.png](../../assets/images/obs_sph1-27.png)
*Cataloging coordinates: why (alpha, delta) is observer-independent.*

![obs_sph1-28.png](../../assets/images/obs_sph1-28.png)
*Standard epochs (B1950, J2000.0) for equatorial catalogs.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Equatorial coordinate system|500](https://commons.wikimedia.org/wiki/Special:FilePath/Celestial_Sphere_-_Equatorial_Coordinate_System.png?width=600)
*A 3D depiction of the celestial sphere with the sky "wrapped" around Earth at the center. The full equatorial coordinate system is shown, along with locations of the Sun in the sky at equinoxes and solstices* ([Commons file page](https://commons.wikimedia.org/wiki/File:Celestial_Sphere_-_Equatorial_Coordinate_System.png), ChristianReady, CC BY-SA 4.0, as used on the Wikipedia article [Equatorial coordinate system](https://en.wikipedia.org/wiki/Equatorial_coordinate_system))

- **Equatorial coordinate system**. "The equatorial coordinate system is a celestial coordinate system widely used to specify the positions of celestial objects." ([Wikipedia](https://en.wikipedia.org/wiki/Equatorial_coordinate_system))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Aberration of light]]
- [[Alt-azimuth equatorial transformations]]
- [[Alt-azimuth ↔ equatorial transformations]]
- [[Culmination and rise-set]]
- [[Earth coordinates]]
- [[Ecliptic system]]
- [[Galactic coordinate system]]
- [[Horizontal alt-azimuth system]]
- [[Precession and nutation]]
- [[Precession nutation aberration parallax]]
- [[Sidereal vs solar time]]
- [[Spherical_astronomy_complete]]
- [[Time keeping in astronomy]]
- [[Atmospheric refraction]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Astrophysics_MOC]]

