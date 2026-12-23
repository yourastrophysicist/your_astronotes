---
layout: "default"
title: "Celestial sphere and great circles"
---
the stars look like they sit on a sphere whose center happens to be wherever I am standing. I do not know their true distances from me, and for the purposes of pointing I do not care. I just need **two coordinates** to identify a point on this directional sphere.

historically every culture built one. globes, astrolabes, the libri cosmografi.

![sphereastro-06](../../assets/images/sphereastro-06.png)

---

## great circle vs small circle

a **great circle** (massimo cerchio) is the intersection of the sphere with a plane that passes through its **center**. the equator, every meridian, the celestial equator, the ecliptic are all great circles.

a **small circle** (cerchio minore) is the intersection of the sphere with a plane *not* through the center. parallels of latitude (other than the equator itself) are small circles.

the line perpendicular to a great circle through the center pierces the sphere at the two **poles** of that great circle.

![sphereastro-08](../../assets/images/sphereastro-08.png)

---

## arc length and the central angle

on a sphere of radius $r$, a great-circle arc $\lvert AB\rvert$ corresponds to a central angle $c$ (in radians) by

$$\lvert AB\rvert = r c, \qquad [c] = \text{rad}$$

so on a unit sphere ($r = 1$), the angle *is* the arc length. this is why the radius of the celestial sphere never appears in any practical formula. I always work with angles.

![sphereastro-09](../../assets/images/sphereastro-09.png)

---

## spherical triangles

a **spherical triangle** is the region bounded by three arcs of great circles. its three vertices $A, B, C$ have **angles** $A, B, C$ (between the arcs at each vertex), and its three sides $a, b, c$ are great-circle arcs (opposite the corresponding vertex), measured by their central angles.

key fact: the sum of the angles of a spherical triangle is **always greater than $180°$**:

$$A + B + C > 180°$$

the excess

$$E = A + B + C - 180°$$

is called the **spherical excess** ("eccesso sferico"), and it is geometric: the area of the triangle is exactly

$$\text{Area}(ABC) = E\, r^2, \qquad [E] = \text{rad}$$

quick check: an octant of a unit sphere has all three angles equal to $90°$, so $E = 90° = \pi/2$ rad and area $\pi/2$, which is $1/8$ of the full $4\pi$ surface, consistent. for a very small triangle, $E \to 0$, which is why plane trigonometry is an accurate local approximation over small angular scales.

note: the shortest distance between two non-antipodal points on a sphere is always the shorter arc of the unique great circle passing through them.

Source 2026: [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) sec 1; 1.1 slides 1-6.

![sphereastro-10](../../assets/images/sphereastro-10.png)

---

## why this matters for astronomy

every coordinate system I will use (alt-azimuth, equatorial, ecliptic, galactic) is a parametrization of this same celestial sphere. transforming between them means rotating between two great-circle frames. that whole machinery is called **spherical trigonometry**, and it is built directly on the spherical-triangle setup above.

→ next: [[Spherical trigonometry]]

---

## worked example

the angular distance between Betelgeuse ($\alpha = 5^{\rm h}55^{\rm m}$, $\delta = +7.4^\circ$) and Rigel ($\alpha = 5^{\rm h}14.5^{\rm m}$, $\delta = -8.2^\circ$). the difference in right ascension is $40.5^{\rm m} = 10.1^\circ$. with the cosine rule on the triangle pole-star-star:

$$\cos d = \sin\delta_1\sin\delta_2 + \cos\delta_1\cos\delta_2\cos\Delta\alpha = -0.0184 + 0.9664 = 0.9480$$

so $d = 18.6^\circ$, the height of Orion on the sky.

## where it goes wrong

- a parallel of latitude is a small circle, so it is not the shortest path between two points on it.
- the angles of a spherical triangle add up to more than $180^\circ$, and the excess is the area.
- the sides of a spherical triangle are angles too. writing them as lengths only works on the unit sphere.

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Spherical_astronomy_complete]] - the full narrative of the whole block
- [[Spherical trigonometry]]
- [[Earth coordinates]]
---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs sph1-01](../../assets/images/obs_sph1-01.png)
*Lecture 1.1: Spherical astronomy foundations (Prof. Paolo Cassata).*

![obs sph1-02](../../assets/images/obs_sph1-02.png)
*Celestial sphere as a directional sphere of arbitrary radius.*

![obs sph1-03](../../assets/images/obs_sph1-03.png)
*Great circles vs small circles, definition of spherical angles.*

![obs sph1-04](../../assets/images/obs_sph1-04.png)
*Intersection of great circles, poles of a great circle.*

![obs sph1-11](../../assets/images/obs_sph1-11.png)
*Spherical excess E = A + B + C - 180 deg and Girard theorem.*

![obs sph1-12](../../assets/images/obs_sph1-12.png)
*Area of spherical triangle = E * R^2.*



## Linked References

- [[Earth coordinates]]
- [[Ecliptic system]]
- [[Spherical trigonometry]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Astrophysics_MOC]]


