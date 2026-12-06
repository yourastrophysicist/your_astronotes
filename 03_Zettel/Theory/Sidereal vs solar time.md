---
layout: "default"
title: "Sidereal vs solar time"
---
two natural ways to define a "day," and they are not the same.

---

## sidereal day

the **sidereal day** is the interval after which the stars return to the same position in the sky.

equivalently: one full rotation of the Earth with respect to the fixed stars — i.e. with respect to the $\gamma$ point.

duration: $23$ h $56$ m $4$ s of solar time.

---

## solar day

the **solar day** is the interval after which the Sun returns to the same position in the sky.

duration: $24$ h, by definition.

---

## why the two differ

while the Earth spins on its axis, it is *also* moving around the Sun. so to bring the Sun back to the same apparent position requires the Earth to rotate slightly more than one full sidereal turn — by an extra $\sim 1°$ per day, since Earth advances about $1°$ in its orbit each day ($360°/365.25 \approx 0.986°$).

that extra little rotation takes about $4$ minutes:
$$\text{solar day} - \text{sidereal day} \approx 3\,\text{m}\,56\,\text{s}$$

so **sidereal time runs about 4 minutes faster per day than solar time**. over a year (365.25 solar days), this offset accumulates to exactly $24$ h — which is why the night sky on a given solar date repeats year after year.

---

## time units for $\alpha$ and $h$

both sidereal time and the hour angle $h$ change at the same rate — that's the whole point of measuring along the celestial equator. it is convenient to express them, and right ascension $\alpha$, in **time units**:

$$24\,\text{h} \leftrightarrow 360°, \qquad 1\,\text{h} \leftrightarrow 15°, \qquad 1\,\text{m} \leftrightarrow 15', \qquad 1\,\text{s} \leftrightarrow 15''$$

so $\alpha = 12$ h means $\alpha = 180°$, and the master relation $\Theta = h + \alpha$ adds time-format quantities directly.

![sphereastro-25.png](../../assets/images/sphereastro-25.png)

---

## measuring sidereal time in practice

point the telescope at a star of known $(\alpha, \delta)$. read the hour angle $h$ off the hours wheel of the equatorial mount. then
$$\Theta = h + \alpha$$
gives the local sidereal time at that instant.

a sidereal clock at the observatory then keeps track of $\Theta$ continuously. solar clocks are no good for astronomy because they drift by 4 minutes a day. precise work also distinguishes **apparent sidereal time** (referred to the true equinox) from **mean sidereal time** (referred to the mean equinox, removing short-period nutation).

---

## mean solar time, equation of time, and the analemma

apparent solar time does not run uniformly for two reasons: (1) Earth's elliptical orbit varies its orbital speed (Kepler's second law), and (2) the Sun moves along the ecliptic rather than the celestial equator, so uniform motion in $\lambda$ does not give uniform motion in $\alpha$.

we therefore define a fictitious **mean Sun** moving at constant angular speed along the celestial equator over one tropical year ($365\text{ d }5\text{ h }48\text{ m }46\text{ s}$):
$$T_M = h_M + 12^{\rm h}, \qquad T = h_\odot + 12^{\rm h}$$
where the $12^{\rm h}$ offset starts the civil day at midnight. the **equation of time** is:
$$E.T. = T - T_M$$
- positive $E.T.$: true Sun is ahead of mean Sun; negative $E.T.$: true Sun is behind.
- extrema: $\approx +16$ min in early November, $\approx -14$ min in mid-February.
- four zero crossings: around 15 April, 13 June, 1 September, and 25 December (not at the equinoxes or solstices; at the vernal equinox $E.T. \approx -7.5$ min, at the autumnal equinox $\approx +7.5$ min).

photographing the Sun at the same mean solar time over a year traces the **analemma** (a figure-eight): its north-south height comes from $\delta_\odot \in [-\varepsilon, +\varepsilon]$, its east-west width is the equation of time, and its two lobes are unequal because of orbital eccentricity. civil clocks use **zonal time** (standardized time zones), which generally matches neither local mean nor apparent solar time.

---

## midnight-culminating right ascension

at local apparent solar midnight ($h_\odot = 12^{\rm h}$), $\Theta_{\rm midnight} \approx \alpha_\odot + 12^{\rm h} \pmod{24^{\rm h}}$. since a star culminates when $\alpha = \Theta$, the right ascension crossing the meridian at local solar midnight is:
$$\alpha_{\rm midnight} \approx \alpha_\odot + 12^{\rm h} \pmod{24^{\rm h}}$$
this advances by $\approx 3^{\rm m}56^{\rm s}$/day ($\approx 2^{\rm h}$/month): $0^{\rm h}$ at the autumnal equinox, $6^{\rm h}$ at winter solstice, $12^{\rm h}$ at vernal equinox, $18^{\rm h}$ at summer solstice (see [[Observing windows airmass and dark time]]).

Source 2026: [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) sec 6; 1.1 slide 22; 1.2 slides 9-17.

---

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Spherical_astronomy_complete]]
- [[Equatorial system]]
- Culmination and rise/set

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_sph1-49.png](../../assets/images/obs_sph1-49.png)
*Sidereal day vs solar day: Earth orbital progression around the Sun.*

![obs_sph1-50.png](../../assets/images/obs_sph1-50.png)
*Sidereal day duration: 23h 56m 04.09s (3m 56s shorter than solar day).*

![obs_sph1-51.png](../../assets/images/obs_sph1-51.png)
*Apparent solar time vs mean solar time.*

![obs_sph1-52.png](../../assets/images/obs_sph1-52.png)
*The Equation of Time (EoT) due to orbital eccentricity and obliquity.*

![obs_sph1-53.png](../../assets/images/obs_sph1-53.png)
*Local time vs Universal Time (UT).*

![obs_sph1-54.png](../../assets/images/obs_sph1-54.png)
*Greenwich Mean Time (GMT) and definition of time zones.*

![obs_sph1-55.png](../../assets/images/obs_sph1-55.png)
*Local Sidereal Time (LST) calculation from UTC and longitude.*

![obs_sph1-56.png](../../assets/images/obs_sph1-56.png)
*Solar vs sidereal clock rate difference: 1.0027379.*

![obs_sph1-57.png](../../assets/images/obs_sph1-57.png)
*Practical observation planning using LST and hour angle.*

![obs_sph1-58.png](../../assets/images/obs_sph1-58.png)
*Airmass vs hour angle curves throughout an observing night.*

![obs_sph1-59.png](../../assets/images/obs_sph1-59.png)
*Summary of time systems in observational astronomy.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Sidereal time|500](https://commons.wikimedia.org/wiki/Special:FilePath/Sidereal_Day_poster_%28simple%29.png?width=600)
*This (somewhat low-res) poster is adapted from James O'Donoghue's amazing animation at File:Sidereal Day versus Solar Day.webm. Any efforts to vectorize this picture is highly appreciated* ([Commons file page](https://commons.wikimedia.org/wiki/File:Sidereal_Day_poster_%28simple%29.png), Dr. James O'Donoghue under YouTube alias "Interplanetary", CC BY 3.0, as used on the Wikipedia article [Sidereal time](https://en.wikipedia.org/wiki/Sidereal_time))

- **Sidereal time**. "Sidereal time ("sidereal" pronounced sy-DEER-ee-əl, sə-) is a system of timekeeping used especially by astronomers. Using sidereal time and the celestial coordinate system, it is easy to locate the positions of celestial objects in the night sky. Sidereal time is a "time scale that is based on Earth's rate of rotation measured relative to the fixed stars"." ([Wikipedia](https://en.wikipedia.org/wiki/Sidereal_time))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Equatorial system]]
- [[Time keeping in astronomy]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Astrophysics_MOC]]

