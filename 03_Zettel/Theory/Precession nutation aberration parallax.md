---
layout: "default"
title: "Precession nutation aberration parallax"
---
on top of the equatorial coordinate frame ([[Equatorial system]]) sit four small but unavoidable corrections. any precision astrometry, target acquisition, or ephemeris computation has to account for them. each is geometric and well-understood.

## precession of the equinoxes

the Earth's rotation axis is not fixed in space. solar and lunar gravitational torques on Earth's equatorial bulge cause the rotation axis to precess around the ecliptic pole on a $\sim 26\,000$ year cycle. this shifts the vernal equinox $\gamma$ westward along the ecliptic, so the ecliptic longitude of a fixed star increases at $d\lambda/dt \approx 50''/\text{yr}$ while $d\beta/dt = 0$ (in the fixed-ecliptic model).

differentiating the ecliptic-equatorial transformation gives the first-order annual precession rates in equatorial coordinates:
$$\frac{d\alpha}{dt} = m + n_t\sin\alpha\tan\delta \quad [\text{s yr}^{-1}], \qquad \frac{d\delta}{dt} = n\cos\alpha \quad [''\,\text{yr}^{-1}]$$
where $m = \frac{1}{15}\frac{d\lambda}{dt}\cos\varepsilon$, $n_t = \frac{1}{15}\frac{d\lambda}{dt}\sin\varepsilon$, and $n = 15 n_t = \frac{d\lambda}{dt}\sin\varepsilon$. at epoch 2000: $m = 3.07419\text{ s/yr}$, $n_t = 1.33589\text{ s/yr}$, and $n = 20.0383''/\text{yr}$ (so $\dot\delta$ reaches up to $\approx 20''/\text{yr}$, not just a few arcsec/yr).

**consequence**: catalog positions are *epoch-dependent*. I quote a star's coordinates as J2000.0 (or B1950.0 historically); to point a telescope at it tonight I have to precess to the current epoch. modern software uses standard rotation matrices rather than extrapolating the first-order rates over long intervals.

historical detection: Hipparchus, $\sim 130$ BCE, comparing his star catalog with Timocharis's two centuries earlier.

Source 2026: [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) sec 7; 1.2 slides 19-21, 23-28.

![obs26_sph2-21.png](../../assets/images/obs26_sph2-21.png)
*Precession of the equinoxes: stars remain fixed relative to the ecliptic while Earth's rotation axis precesses in 26,000 years, keeping $\beta$ constant and shifting $\lambda$ by $50''/\text{yr}$ (Cassata, Observational Astrophysics 2026, Deck 1.2 slide 21).*

## nutation

a small wobble superimposed on the long-period precession, dominated by the $18.6$-year regression of the lunar nodes (not the Saros, which is $18.03$ yr). principal amplitude $\sim 17''$ in longitude and $\sim 9''$ in obliquity, with shorter-period harmonics.

**consequence**: the ecliptic and equatorial poles are not perfectly fixed even after precession is removed. for arcsecond-level work, nutation must be applied on top of precession.

## stellar aberration

light arriving from a distant source seems displaced toward the direction of the observer's motion. for Earth's orbit (velocity $v \approx 30$ km/s), the aberration angle is
$$\theta_{\rm ab} \approx v/c \approx 20''$$
in the direction of Earth's instantaneous velocity, with annual variation tracing a small ellipse on the sky.

**consequence**: discovered by Bradley (1729) when looking for parallax. it provided the first direct evidence of Earth's orbital motion, predating Bessel's parallax by a century. has nothing to do with the source's distance.

aberration $\neq$ parallax. aberration is geometric (motion of the observer); parallax is geometric (displacement of the observer's location). aberration is $\sim 20''$ for any star, parallax is $\le 1''$ and falls with distance.

## annual stellar parallax

apparent shift of a nearby star against distant background as Earth orbits the Sun. for a star at distance $d$:
$$p = \frac{1\,\text{AU}}{d}$$
maximum amplitude $p \le 0.76''$ (Proxima Centauri, $1.3$ pc). decreases linearly with distance. defines the parsec: $d({\rm pc}) = 1/p({\rm arcsec})$.

**consequence**: must be removed for precision astrometry of background stars; *measured* for foreground stars, where it is the only fully geometric distance method. see [[Distance ladder derivations]] and [[Annual stellar parallax]].

## ordering and magnitudes

| effect | timescale | typical amplitude |
|---|---|---|
| precession | $26\,000$ yr | $50''/$yr |
| nutation | days to 18.6 yr | $\sim 17''$ (longitude), $\sim 9''$ (obliquity) |
| aberration | annual | $20''$ |
| parallax | annual | $\le 1''$ |

the correction chain in the 2026 notes (sec 7): catalog frame and epoch $\to$ proper motion of the source $\to$ precession and nutation of the grid $\to$ parallax and aberration (the moving observer) $\to$ atmospheric refraction at the topocentre. Telescope control systems do this automatically.

## see also

- [[Equatorial system]]
- [[Time keeping in astronomy]]
- [[Annual stellar parallax]]
- [[Distance ladder derivations]]
- [[Atmospheric refraction]]
- [[Spherical trigonometry]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_sph2-17.png](../../assets/images/obs_sph2-17.png)
*General precession of the equinoxes: 50.3 arcsec/yr.*

![obs_sph2-18.png](../../assets/images/obs_sph2-18.png)
*Lunisolar torque on Earth oblate equatorial bulge.*

![obs_sph2-19.png](../../assets/images/obs_sph2-19.png)
*Nutation: periodic 18.6 yr wobble from lunar orbit regression.*

![obs_sph2-20.png](../../assets/images/obs_sph2-20.png)
*Mathematical transformation for precession and nutation matrix.*

![obs_sph2-25.png](../../assets/images/obs_sph2-25.png)
*Stellar aberration: finite speed of light and Earth orbital velocity.*

![obs_sph2-26.png](../../assets/images/obs_sph2-26.png)
*Aberration constant kappa = v_orb / c = 20.4955 arcsec.*

![obs_sph2-27.png](../../assets/images/obs_sph2-27.png)
*Annual aberration ellipse vs diurnal aberration.*

![obs_sph2-28.png](../../assets/images/obs_sph2-28.png)
*Comparison of astrometric displacements: precession vs nutation vs aberration vs parallax.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Axial precession|500](https://commons.wikimedia.org/wiki/Special:FilePath/Earth_precession.svg?width=600)
*Precession of Earth's rotational axis due to the tidal force raised on Earth by the gravity of the Moon and Sun* ([Commons file page](https://commons.wikimedia.org/wiki/File:Earth_precession.svg), NASA, Mysid, Public domain, as used on the Wikipedia article [Axial precession](https://en.wikipedia.org/wiki/Axial_precession))

- **Axial precession**. "In astronomy, axial precession is a gravity-induced, slow, and continuous change in the orientation of an astronomical body's rotational axis. In the absence of precession, the astronomical body's orbit would show axial parallelism. In particular, Earth's axial precession is the gradual shift in the orientation of Earth's axis of rotation." ([Wikipedia](https://en.wikipedia.org/wiki/Axial_precession))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[AU calibration parallax and parsec]]
- [[Time keeping in astronomy]]
- [[Atmospheric refraction]]
- [[Observational_Astrophysics_MOC]]

