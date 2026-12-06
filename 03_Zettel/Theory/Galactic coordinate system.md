---
layout: "default"
title: "Galactic coordinate system"
---
the **Galactic coordinate system** uses the fundamental symmetry plane of our own galaxy, the Milky Way, as its primary reference circle. it is the indispensable coordinate frame for studying Galactic structure, stellar kinematics, the interstellar medium (ISM), and the distribution of dark matter in our Galaxy.

![sphereastro2-05.png](../../assets/images/sphereastro2-05.png)

---

## the geometric definition (IAU 1958 standard)

because our solar system is embedded inside the Milky Way disk, the band of the Milky Way traces a great circle across the celestial sphere. the International Astronomical Union (IAU) defined the standard system in 1958 based on neutral hydrogen 21 cm radio observations:

1. **Galactic plane (Galactic equator)**: the plane passing through the Sun parallel to the mean plane of the Milky Way disk ($b = 0^\circ$).
2. **Galactic Center ($l = 0^\circ, b = 0^\circ$)**: located in the constellation Sagittarius, in the precise direction of the compact radio source and supermassive black hole **Sgr A***. equatorial coordinates (J2000.0):
   $$\alpha_{GC} = 17^{\rm h} 45.6^{\rm m}, \quad \delta_{GC} = -28^\circ 56'$$
3. **North Galactic Pole (NGP, $b = +90^\circ$)**: located in Coma Berenices. equatorial coordinates (J2000.0):
   $$\alpha_P = 12^{\rm h} 51.4^{\rm m}, \quad \delta_P = +27^\circ 08'$$
4. **South Galactic Pole (SGP, $b = -90^\circ$)**: located in Sculptor.

the inclination of the Galactic plane to the celestial equator is $i \approx 62.87^\circ$.

Source 2026: not covered in [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) or 2026 decks 1.1/1.2 (the 2026 Spherical Astronomy chapter covers horizontal, equatorial, geographic, and ecliptic systems; this zettel is kept as valid reference).

![sphereastro2-06.png](../../assets/images/sphereastro2-06.png)

---

## the coordinates - longitude and latitude

- **Galactic longitude** $l$ (or $\ell$): measured eastward along the Galactic equator from the direction of the Galactic Center, from $0^\circ$ to $360^\circ$.
  - $l = 0^\circ$: towards the **Galactic Center** (Sagittarius).
  - $l = 90^\circ$: direction of **Galactic rotation** (Cygnus, tangent to the local circular orbit).
  - $l = 180^\circ$: towards the **Galactic Anticenter** (Auriga/Taurus, looking away from the core).
  - $l = 270^\circ$: opposite to Galactic rotation (Vela).
- **Galactic latitude** $b$: the angular distance perpendicular to the Galactic equator, $-90^\circ \le b \le +90^\circ$. positive values point towards the North Galactic Pole (NGP).

![sphereastro2-07.png](../../assets/images/sphereastro2-07.png)

---

## coordinate transformation - equatorial ↔ galactic

from spherical trigonometry on the triangle (NCP - NGP - Star):

### equatorial $(\alpha, \delta) \to$ galactic $(l, b)$
$$\sin b = \sin\delta_P \sin\delta + \cos\delta_P \cos\delta \cos(\alpha - \alpha_P)$$
$$\cos b \sin(l_{CP} - l) = \cos\delta \sin(\alpha - \alpha_P)$$
$$\cos b \cos(l_{CP} - l) = \cos\delta_P \sin\delta - \sin\delta_P \cos\delta \cos(\alpha - \alpha_P)$$
where $\alpha_P = 192.86^\circ$ ($12^{\rm h}51.4^{\rm m}$), $\delta_P = +27.13^\circ$, and $l_{CP} = 122.93^\circ$ is the Galactic longitude of the North Celestial Pole.

---

## observational significance - the zone of avoidance

- **the Galactic plane ($\lvert b\rvert \le 10^\circ$)**: densely packed with stars, molecular clouds, and interstellar dust grains. dust extinction ($A_V$) reaches tens of magnitudes in the visual band, creating the historical **Zone of Avoidance** where optical extragalactic astronomy was historically blind. radio (21 cm, CO) and infrared (2MASS, Spitzer, WISE, JWST) observations penetrate this dust.
- **high galactic latitudes ($\lvert b\rvert > 30^\circ$)**: lines of sight pass quickly out of the thin Galactic disk ($h_z \sim 300$ pc). dust extinction drops to $A_V \lesssim 0.05-0.1$ mag. all major cosmological and deep extragalactic galaxy surveys (Hubble Deep Field, SDSS, DES, COSMOS, Euclid) target these high-$\lvert b\rvert$ windows to avoid Galactic foreground extinction and stellar crowding.

---

## worked example

the galactic latitude of Vega ($\alpha = 279.2^\circ$, $\delta = +38.8^\circ$), with the north galactic pole at $\alpha_G = 192.86^\circ$, $\delta_G = +27.13^\circ$:

$$\sin b = \sin\delta\sin\delta_G + \cos\delta\cos\delta_G\cos(\alpha - \alpha_G) = 0.2856 + 0.0443 = 0.330$$

so $b = +19.3^\circ$. Vega is close to the plane of the Milky Way, which is why its field is so rich in stars.

## where it goes wrong

- the direction $l = 0$, $b = 0$ was fixed in 1958. Sgr A* is a few arcminutes away from it.
- the Sun is not exactly in the plane. it sits about 20 pc above it.
- the galactic plane is tilted by $62.9^\circ$ to the celestial equator, so the two systems have nothing simple in common.

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Milky Way structure]]
- [[Interstellar medium components and gas cycle]]
- [[Spiral arm kinematics]]
- [[Dark matter on galactic scales]]
- [[Galactic Center]]
- [[Equatorial system]]
- [[Ecliptic system]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_sph2-23.png](../../assets/images/obs_sph2-23.png)
*Galactic coordinate system: Galactic longitude l, latitude b.*

![obs_sph2-24.png](../../assets/images/obs_sph2-24.png)
*IAU 1958 Galactic North Pole and Galactic Center definition.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Galactic coordinate system|500](https://commons.wikimedia.org/wiki/Special:FilePath/Artist%27s_impression_of_the_Milky_Way_%28updated_-_annotated%29.jpg?width=600)
*Lead figure of the Wikipedia article Galactic coordinate system* ([Commons file page](https://commons.wikimedia.org/wiki/File:Artist%27s_impression_of_the_Milky_Way_%28updated_-_annotated%29.jpg), NASA/JPL-Caltech/ESO/R. Hurt, Public domain, as used on the Wikipedia article [Galactic coordinate system](https://en.wikipedia.org/wiki/Galactic_coordinate_system))

- **Galactic coordinate system**. "The galactic coordinate system (GCS) is a celestial coordinate system in spherical coordinates, with the Sun as its center, the primary direction aligned with the approximate center of the Milky Way Galaxy, and the fundamental plane parallel to an approximation of the galactic plane but offset to its north." ([Wikipedia](https://en.wikipedia.org/wiki/Galactic_coordinate_system))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Ecliptic system]]
- [[Milky Way structure]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Astrophysics_MOC]]

