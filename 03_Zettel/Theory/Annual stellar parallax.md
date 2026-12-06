---
layout: "default"
title: "Annual stellar parallax"
---
the second rung of the cosmic distance ladder, calibrated entirely by Euclidean geometry. **annual stellar parallax** is the only direct, assumption-free geometric method for measuring distances to stars outside the solar system. every subsequent rung of the distance scale rests upon it.

![sphereastro2-21.png](../../assets/images/sphereastro2-21.png)

---

## the geometric definition

as Earth orbits the Sun, an observer's position shifts by a baseline of $2$ AU over six months. nearby stars therefore appear to shift periodically against the distant, essentially fixed background of distant stars and quasars.

the **annual parallax** $p$ (denoted $\pi$ in Cassata's 2026 notes) is defined as the semi-angle subtended by Earth's mean orbital radius ($1$ AU) as seen from the star:
$$\tan\pi = \frac{1\,\text{AU}}{d} \implies \pi(\text{rad}) \approx \frac{1\,\text{AU}}{d}$$
distinction: **diurnal parallax** uses Earth's radius as the baseline (topocentric vs geocentric direction); it matters for the Moon, planets, and Solar System bodies, and is negligible for stars.

in real astrometry, proper motion (linear drift), annual parallax (periodic ellipse), and annual aberration (periodic, distance-independent) are superposed and must be fitted or removed simultaneously.

Source 2026: [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) sec 7; 1.2 slides 26-27, 32.

![sphereastro2-22.png](../../assets/images/sphereastro2-22.png)

---

## the definition of the parsec

the parallax angle is so small that astronomers define a dedicated unit of astronomical distance: the **parsec** (parallax-arcsecond, pc). 
one parsec is defined as the distance at which a baseline of $1$ AU subtends an angle of exactly $1$ arcsecond ($1''$):
$$1\text{ pc} = \frac{1\,\text{AU}}{1''\text{ in radians}} = \frac{1.4959787 \times 10^{11}\text{ m}}{\frac{1}{3600} \times \frac{\pi}{180}} \approx 3.0857 \times 10^{16}\text{ m} \approx 3.26\,\text{light-years}$$

this yields the celebrated relation:
$$\boxed{\, d(\text{pc}) = \frac{1}{p(\text{arcsec})} \,}$$

### key benchmark distances
- **nearest star**: Proxima Centauri: $p = 0.7687'' \implies d = 1.30$ pc ($4.24$ ly).
- **historical landmark**: in 1838, **Friedrich Bessel** measured the first stellar parallax for $61$ Cygni ($p = 0.286'' \implies d = 3.5$ pc), ending a 2000-year search since Aristotle.
- $d = 10$ pc $\implies p = 0.1'' = 100$ mas.
- $d = 100$ pc $\implies p = 0.01'' = 10$ mas.
- $d = 1000$ pc ($1$ kpc) $\implies p = 0.001'' = 1$ mas.
- $d = 8$ kpc (Galactic Center) $\implies p = 0.125$ mas $= 125\,\mu$as.

![sphereastro2-23.png](../../assets/images/sphereastro2-23.png)

---

## the parallactic ellipse

similar to aberration, the annual motion of Earth causes a star to trace out a **parallactic ellipse** on the sky over one year:
- **semi-major axis**: equal to $p$, parallel to the ecliptic plane.
- **semi-minor axis**: equal to $p\sin\beta$, where $\beta$ is the ecliptic latitude.
  - at the ecliptic pole ($\beta = 90^\circ$): a circle of radius $p$.
  - in the ecliptic plane ($\beta = 0^\circ$): an oscillating straight line segment of length $2p$.

![sphereastro2-24.png](../../assets/images/sphereastro2-24.png)

---

## the space astrometry revolution - Hipparcos to Gaia

ground-based telescopes are fundamentally limited by atmospheric turbulence (seeing, $\theta \sim 0.5''-1''$), restricting ground parallax measurements to $d \lesssim 20-50$ pc with accuracies of $\sim 5-10$ mas.

space astrometry removed the atmosphere:
1. **ESA Hipparcos (1989-1993)**: measured $\sim 118,000$ stars with $1$ mas precision, reaching reliably to $\sim 100$ pc.
2. **ESA Gaia (2013-present)**: measured parallaxes, proper motions, and photometry for over **1.8 billion stars** across the entire Milky Way, with astrometric precision reaching **$10-20\,\mu\text{as}$** for bright stars. Gaia directly calibrates Cepheids, RR Lyrae, and open cluster isochrones across the Galactic disk.

### positional error scaling (Cassata slide 7)

a rough estimate of astrometric positional error is $\sigma \approx \text{FWHM}_{\rm PSF} / (\text{S/N})$. assuming $\text{S/N} \sim 5$ and evaluating the illustrative distance where $p = \sigma$ (not instrumental distance limits):
- **Asiago**: $\text{FWHM} = 1'' \implies \sigma = 0.2''$, $d_{\max} = 5$ pc (~50 stars).
- **Paranal**: $\text{FWHM} = 0.3'' \implies \sigma = 0.06''$, $d_{\max} = 17$ pc (~500 stars).
- **HST**: $\text{FWHM} = 0.1'' \implies \sigma = 0.02''$, $d_{\max} = 50$ pc (~80,000 faint stars).
- **Gaia**: $\sigma = 10^{-4}{}''$, $d_{\max} = 10$ kpc.

long-baseline demonstration (slide 9): New Horizons observed Proxima Centauri from $7 \times 10^9$ km ($\sim 50$ AU), producing a directly visible shift against background stars.

Source 2026: [[2026_Distance_ladder]] (Deck 5 slides 7-9)

---

## where it goes wrong

- the parallax is the angle for a baseline of 1 AU, half of the full annual shift.
- $d = 1/p$ is biased when the error is large. for $\sigma_p/p$ above about 20% the inversion overestimates the distance on average.
- ground-based parallaxes are relative to background stars that have their own small parallax. space missions measure absolute ones.
- Gaia parallaxes carry a zero-point offset of a few tens of microarcseconds that must be corrected.

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Parallax and standard candles]]
- [[Distance ladder derivations]]
- [[Cepheids and supernovae]]
- [[Proper motion and stellar kinematics]]
- [[Aberration of light]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_dist-07.png](../../assets/images/obs_dist-07.png)
*Trigonometric parallax geometry: d(pc) = 1 / p(arcsec).*

![obs_dist-08.png](../../assets/images/obs_dist-08.png)
*Historical breakthrough: Bessel 1838 measurement of 61 Cygni (p = 0.314 arcsec).*

![obs_dist-09.png](../../assets/images/obs_dist-09.png)
*Space astrometry missions: Hipparcos (1 mas) and Gaia (10 micro-arcsec).*

![obs_dist-10.png](../../assets/images/obs_dist-10.png)
*Lutz-Kelker statistical bias in parallax distance inversion d = 1/p.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Stellar parallax|500](https://commons.wikimedia.org/wiki/Special:FilePath/Stellarparallax_parsec1.svg?width=600)
*Lead figure of the Wikipedia article Stellar parallax* ([Commons file page](https://commons.wikimedia.org/wiki/File:Stellarparallax_parsec1.svg), Srain at English Wikipedia, Public domain, as used on the Wikipedia article [Stellar parallax](https://en.wikipedia.org/wiki/Stellar_parallax))

- **Stellar parallax**. "Stellar parallax is the apparent shift of position (parallax) of any nearby star (or other object) against the background of distant stars. By extension, it is a method for determining the distance to the star through trigonometry, the stellar parallax method." ([Wikipedia](https://en.wikipedia.org/wiki/Stellar_parallax))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[AU calibration parallax and parsec]]
- [[Aberration of light]]
- [[Atmospheric refraction]]
- [[Cepheid period-luminosity relation]]
- [[Moving cluster method]]
- [[Parallax and standard candles]]
- [[Precession and nutation]]
- [[Precession nutation aberration parallax]]
- [[Proper motion and stellar kinematics]]
- [[Radial velocity from stellar spectra]]
- [[Spectroscopic parallax and main-sequence fitting]]
- [[Stellar velocity from Doppler shift]]
- [[Variable stars as standard candles]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Astrophysics_MOC]]

