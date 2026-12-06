---
layout: "default"
title: "Ecliptic system"
---
the **ecliptic system** uses the plane of Earth's orbit around the Sun as the primary reference great circle. it is the fundamental frame for solar-system dynamics, planetary ephemerides, and interplanetary dust (zodiacal light).

![sphereastro2-02.png](../../assets/images/sphereastro2-02.png)

---

## the orbital geometry and obliquity

Earth's rotational axis is tilted with respect to the normal of its orbital plane by the **obliquity of the ecliptic**:
$$\varepsilon \approx 23^\circ 27' \approx 23.44^\circ$$
(varying slowly over time due to planetary perturbations and precession). 

as Earth orbits the Sun, the Sun appears from Earth to trace an annual path along a great circle on the celestial sphere called the **ecliptic**. the celestial equator and the ecliptic intersect at two points called the **equinoxes**:
1. the **vernal equinox** (first point of Aries, $\gamma$): where the Sun crosses the celestial equator from south to north (declination $\delta$ goes from negative to positive). this occurs around March 20-21 and defines the zero-point for both right ascension $\alpha$ and ecliptic longitude $\lambda$.
2. the **autumnal equinox** (first point of Libra, $\Omega$): where the Sun crosses from north to south around September 22-23.

the points of maximum northern and southern declination are the **solstices**:
- **summer solstice** (Cancer): Sun at $\lambda = 90^\circ, \delta = +\varepsilon = +23^\circ 27'$ (around June 21).
- **winter solstice** (Capricorn): Sun at $\lambda = 270^\circ, \delta = -\varepsilon = -23^\circ 27'$ (around December 21-22).

![sphereastro2-03.png](../../assets/images/sphereastro2-03.png)

---

## coordinates - ecliptic longitude and latitude

any point on the celestial sphere is uniquely specified in this system by two spherical angles:
- **ecliptic longitude** $\lambda \in [0^\circ, 360^\circ)$: measured eastward along the ecliptic from the vernal equinox $\gamma$.
- **ecliptic latitude** $\beta \in [-90^\circ, +90^\circ]$: the angular distance north ($+$) or south ($-$) of the ecliptic plane, measured along a great circle passing through the **ecliptic poles** (NEP: North Ecliptic Pole, SEP: South Ecliptic Pole).

for the Sun, $\beta_\odot \equiv 0$ at all times by definition of the ecliptic, while its longitude advances at approximately $\approx 360^\circ / 365.25 \approx 0.9856^\circ / \text{day} \approx 1^\circ/\text{day}$.

**geocentric vs heliocentric ecliptic coordinates**: ecliptic coordinates can be centered either on Earth (geocentric, $(\lambda, \beta)$) or on the Sun (heliocentric, $(\lambda', \beta')$). because the two origins are separated by $\approx 1$ AU, the difference is significant for Solar System bodies and negligible for distant stars and galaxies. any equatorial-ecliptic transformation must use coordinates referred to the same origin.

Source 2026: [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) sec 6; 1.1 slide 58; 1.2 slides 2-4, 22.

![sphereastro2-04.png](../../assets/images/sphereastro2-04.png)

---

## coordinate transformations - ecliptic ↔ equatorial

transforming between the equatorial system $(\alpha, \delta)$ and the ecliptic system $(\lambda, \beta)$ corresponds to a pure rotation by the obliquity $\varepsilon$ around the axis passing through the vernal equinox $\gamma$.

applying spherical trigonometry to the spherical triangle formed by the North Celestial Pole (NCP), the North Ecliptic Pole (NEP), and the celestial body $X$:

### ecliptic $(\lambda, \beta) \to$ equatorial $(\alpha, \delta)$
$$\sin\delta = \sin\beta \cos\varepsilon + \cos\beta \sin\varepsilon \sin\lambda$$
$$\cos\delta \cos\alpha = \cos\beta \cos\lambda$$
$$\cos\delta \sin\alpha = -\sin\beta \sin\varepsilon + \cos\beta \cos\varepsilon \sin\lambda$$

### equatorial $(\alpha, \delta) \to$ ecliptic $(\lambda, \beta)$
$$\sin\beta = \sin\delta \cos\varepsilon - \cos\delta \sin\varepsilon \sin\alpha$$
$$\cos\beta \cos\lambda = \cos\delta \cos\alpha$$
$$\cos\beta \sin\lambda = \sin\delta \sin\varepsilon + \cos\delta \cos\varepsilon \sin\alpha$$

---

## physical applications in astronomy

- **solar system bodies**: planets, asteroids, and Kuiper belt objects formed from the protoplanetary disk, so their orbital inclinations relative to the ecliptic are small ($i \lesssim \text{few degrees}$). their ecliptic latitudes stay close to zero.
- **zodiacal light & infrared sky**: interplanetary dust grains in the solar system scatter sunlight and emit thermal infrared radiation, concentrated strongly along the ecliptic plane. this is a major foreground component for space-based telescopes (e.g. JWST, Euclid).
- **Milankovitch cycles**: long-term variations in Earth's obliquity $\varepsilon$ (oscillating between $\sim 22.1^\circ$ and $24.5^\circ$ over a $41,000$-year period) drive planetary climate cycles and ice ages.

---

## worked example

the declination of the Sun follows from its ecliptic longitude, because its ecliptic latitude is zero:

$$\sin\delta_\odot = \sin\varepsilon\sin\lambda_\odot$$

in early May, $\lambda_\odot = 45^\circ$: $\sin\delta_\odot = 0.3978 \times 0.7071 = 0.281$, so $\delta_\odot = 16.3^\circ$. at $\lambda_\odot = 90^\circ$ this gives the solstice value $\delta_\odot = \varepsilon = 23.4^\circ$.

## where it goes wrong

- the Sun moves about $1^\circ$ per day in longitude, but not uniformly, because the orbit is eccentric.
- the zodiac signs and the constellations no longer coincide. precession has shifted them by about $30^\circ$ in two thousand years.
- the obliquity is not constant. it decreases by about $47''$ per century.

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Equatorial system]]
- [[Galactic coordinate system]]
- [[Spherical trigonometry]]
- [[Precession and nutation]]
- [[Celestial sphere and great circles]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_sph2-21.png](../../assets/images/obs_sph2-21.png)
*Ecliptic coordinate system: ecliptic longitude lambda, latitude beta.*

![obs_sph2-22.png](../../assets/images/obs_sph2-22.png)
*Transformation between equatorial and ecliptic systems via obliquity epsilon = 23.44 deg.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Ecliptic coordinate system|500](https://commons.wikimedia.org/wiki/Special:FilePath/Ecliptic_grid_globe.png?width=600)
*Diagram of ecliptic coordinates, depicting the ecliptic, equator, ecliptic poles, longitude and latitude, and the vernal equinox direction* ([Commons file page](https://commons.wikimedia.org/wiki/File:Ecliptic_grid_globe.png), Tfr000 (talk) 21:07, 19 June 2012 (UTC), CC BY-SA 3.0, as used on the Wikipedia article [Ecliptic coordinate system](https://en.wikipedia.org/wiki/Ecliptic_coordinate_system))

- **Ecliptic coordinate system**. "In astronomy, the ecliptic coordinate system is a celestial coordinate system commonly used for representing the apparent positions, orbits, and pole orientations of Solar System objects. Because most planets (except Mercury) and many small Solar System bodies have orbits with only slight inclinations to the ecliptic, using it as the fundamental plane is convenient." ([Wikipedia](https://en.wikipedia.org/wiki/Ecliptic_coordinate_system))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Aberration of light]]
- [[Galactic coordinate system]]
- [[Precession and nutation]]
- [[Sky brightness]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Astrophysics_MOC]]

