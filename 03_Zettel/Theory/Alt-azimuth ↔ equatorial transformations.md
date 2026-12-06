---
layout: "default"
title: "Alt-azimuth ↔ equatorial transformations"
---
the spherical triangle linking the zenith $Z$, the celestial pole $P$, and the body has sides $90° - \phi$ (Z to pole, equal to the latitude's complement), $90° - a$ (Z to body), and $90° - \delta$ (pole to body), with internal angles related to $A, h$.

so the alt-azimuth ↔ equatorial transformation is just the master spherical-trig equations applied with specific substitutions.

![sphereastro-26.png](../../assets/images/sphereastro-26.png)

---

## alt-azimuth → equatorial

substitute into the master equations (see [[Spherical trigonometry]]):
$$\psi = 90° - A, \qquad \theta = a, \qquad \chi = 90° - \phi$$
$$\psi' = 90° - h, \qquad \theta' = \delta$$

resulting transformation:

$$\boxed{\,\sin h\cos\delta = \sin A\cos a\,}$$
$$\boxed{\,\cos h\cos\delta = \cos A\cos a\sin\phi + \sin a\cos\phi\,}$$
$$\boxed{\,\sin\delta = -\cos A\cos a\cos\phi + \sin a\sin\phi\,}$$

given $(A, a, \phi)$ I get $(h, \delta)$. then the local sidereal time gives me $\alpha = \Theta - h$.

---

## equatorial → alt-azimuth

now I want to invert. the same triangle, but reading the other way:
$$\psi = 90° - h, \qquad \theta = \delta, \qquad \chi = -(90° - \phi)$$
$$\psi' = 90° - A, \qquad \theta' = a$$

(the sign of $\chi$ flips because we're rotating the *other* way.)

resulting transformation:

$$\boxed{\,\sin A\cos a = \sin h\cos\delta\,}$$
$$\boxed{\,\cos A\cos a = \cos h\cos\delta\sin\phi - \sin\delta\cos\phi\,}$$
$$\boxed{\,\sin a = \cos h\cos\delta\cos\phi + \sin\delta\sin\phi\,}$$

given $(h, \delta, \phi)$ I get $(A, a)$.

![sphereastro-27.png](../../assets/images/sphereastro-27.png)

---

## what each equation is good for

- **first equation** $\sin h\cos\delta = \sin A\cos a$: the basic angular relation. useful when I know $h$ and $\delta$ and want $A$, given $a$.
- **third equation** $\sin a = \cos h\cos\delta\cos\phi + \sin\delta\sin\phi$: this is the workhorse. set $h = 0$ to get the upper-culmination height. set $a = 0$ to get the rise/set hour angle. at the meridian transit it directly tells me how high the star will get.
- **second equation**: needed to disambiguate the quadrant of $A$ once you've found $\sin A$ and $\cos A$.

using $\operatorname{atan2}(y, x)$ avoids quadrant ambiguity directly (with $A = A_S$ clockwise from South; add $360^\circ$ if negative, and $A_N = (A_S + 180^\circ) \bmod 360^\circ$):
$$A_S = \operatorname{atan2}(\sin h\cos\delta,\ \cos h\cos\delta\sin\phi - \sin\delta\cos\phi)$$
$$h = \operatorname{atan2}(\sin A\cos a,\ \cos A\cos a\sin\phi + \sin a\cos\phi)$$
then $\alpha = \Theta - h \pmod{24^{\rm h}}$. at the zenith the azimuth is undefined, and at a celestial pole $h$ and $\alpha$ are singular (geometrical coordinate singularities).

---

## parallactic angle $q$

at the position of the source $S$, the **parallactic angle** $q$ is the angle between the hour circle (toward the celestial pole $P$) and the vertical circle (toward the zenith $Z$). in the spherical triangle $PZS$ (sides $PZ = 90^\circ - \phi$, $PS = 90^\circ - \delta$, $ZS = z = 90^\circ - a$; angle $h$ at $P$, angle $q$ at $S$):
- sine rule: $\dfrac{\sin q}{\sin(90^\circ - \phi)} = \dfrac{\sin h}{\sin z} \implies \sin q = \dfrac{\cos\phi\sin h}{\cos a}$
- cosine rule on side $PZ$: $\sin\phi = \sin\delta\sin a + \cos\delta\cos a\cos q \implies \cos q = \dfrac{\sin\phi\cos\delta - \cos\phi\sin\delta\cos h}{\cos a}$
- ratio:
$$\boxed{\,\tan q = \frac{\sin h}{\tan\phi\cos\delta - \sin\delta\cos h}\,}$$

since $h$ changes during the night, $q(h)$ changes continuously. this drives field rotation on alt-azimuth mounts ([[Telescope mounts tracking and active optics]]) and sets the orientation of [[Atmospheric dispersion]] along the vertical circle.

Source 2026: [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) sec 2 and sec 7; 1.1 slides 23-25, 53-54; 1.2 slide 31.

---

## worked example

a star with $\delta = +20^\circ$ seen from $\phi = 45^\circ$, two hours after culmination ($h = 30^\circ$):

$$\sin a = \sin\phi\sin\delta + \cos\phi\cos\delta\cos h = 0.2418 + 0.5754 = 0.8172 \quad\Longrightarrow\quad a = 54.8^\circ$$

for the azimuth, measured from south toward west:

$$\sin A = \frac{\cos\delta\sin h}{\cos a} = \frac{0.9397 \times 0.5}{0.5764} = 0.815$$

and $\cos A\cos a = \cos h\cos\delta\sin\phi - \sin\delta\cos\phi = +0.334 > 0$, so $A = 54.6^\circ$ and not $125.4^\circ$.

**2026 lecture example**: $\alpha = 5^{\rm h}35^{\rm m} = 83.75^\circ$, $\delta = -5^\circ 27' = -5.45^\circ$, observed from $\phi = 40^\circ$ at $\Theta = 6^{\rm h}00^{\rm m}$. then $h = \Theta - \alpha = 0^{\rm h}25^{\rm m} = 6.25^\circ$, $\sin a = 0.6970 \implies a = 44.19^\circ$. with $Y_A = \sin h\cos\delta = 0.1084$ and $X_A = \cos h\cos\delta\sin\phi - \sin\delta\cos\phi = 0.7088$, we get $A_S = \operatorname{atan2}(0.1084, 0.7088) = 8.69^\circ$ (west of South) and $A_N = (A_S + 180^\circ) \bmod 360^\circ = 188.69^\circ$.

## where it goes wrong

- taking the azimuth from the sine alone. the sign of the cosine expression decides the quadrant.
- forgetting which azimuth convention the formulas assume.
- applying refraction before the transformation. the geometry is done first, the atmosphere after.

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Spherical_astronomy_complete]]
- [[Spherical trigonometry]]
- [[Equatorial system]]
- [[Horizontal alt-azimuth system]]
- Culmination and rise/set

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_sph1-41.png](../../assets/images/obs_sph1-41.png)
*The navigational spherical triangle: Zenith - North Pole - Star.*

![obs_sph1-42.png](../../assets/images/obs_sph1-42.png)
*Applying cosine law to find zenith distance z: cos z = sin phi sin delta + cos phi cos delta cos h.*

![obs_sph1-43.png](../../assets/images/obs_sph1-43.png)
*Applying sine law to find azimuth A: sin A cos a = sin h cos delta.*

![obs_sph1-44.png](../../assets/images/obs_sph1-44.png)
*Transformation equation for cos A cos a.*

![obs_sph1-45.png](../../assets/images/obs_sph1-45.png)
*Inverse transformation: converting (A, a) to (h, delta).*

![obs_sph1-46.png](../../assets/images/obs_sph1-46.png)
*Parallactic angle q definition and derivation.*

![obs_sph1-47.png](../../assets/images/obs_sph1-47.png)
*Field rotation angle for alt-azimuth telescopes: d q / d t.*

![obs_sph1-48.png](../../assets/images/obs_sph1-48.png)
*Summary of alt-azimuth to equatorial transformation formulas.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Astronomical coordinate systems|500](https://commons.wikimedia.org/wiki/Special:FilePath/Ecliptic_equator_galactic_anim.gif?width=600)
*Animated depiction of equatorial, ecliptic, and galactic coordinates on the celestial sphere. Each set of coordinates is displayed for a few seconds* ([Commons file page](https://commons.wikimedia.org/wiki/File:Ecliptic_equator_galactic_anim.gif), Tfr000 (talk) 16:32, 25 June 2012 (UTC), CC BY-SA 3.0, as used on the Wikipedia article [Astronomical coordinate systems](https://en.wikipedia.org/wiki/Astronomical_coordinate_systems))

- **Astronomical coordinate systems**. "In astronomy, coordinate systems are used for specifying positions of celestial objects (satellites, planets, stars, galaxies, etc.) relative to a given reference frame, based on physical reference points available to a situated observer (e.g. the true horizon and north to an observer on Earth's surface)." ([Wikipedia](https://en.wikipedia.org/wiki/Astronomical_coordinate_systems))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Culmination and rise-set]]
- [[Equatorial system]]
- [[Horizontal alt-azimuth system]]
- [[Spherical trigonometry]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Astrophysics_MOC]]

