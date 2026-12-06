---
layout: "default"
title: "Culmination and rise-set"
---
two extreme moments in a star's daily path:
- **upper culmination**: the highest point, when the star crosses the meridian moving south-to-north (or just due south, depending on hemisphere). $h = 0$.
- **lower culmination** (anti-culmination): the lowest point, $h = 12$ h. for non-circumpolar stars this is below the horizon.

and the boundary moments:
- **rise** and **set**: when the star crosses the horizon, $a = 0$.

all three follow from the third equation of equatorial → alt-az:
$$\sin a = \cos h\cos\delta\cos\phi + \sin\delta\sin\phi$$

---

## upper culmination ($h = 0$)

setting $h = 0$:
$$\sin a = \cos\delta\cos\phi + \sin\delta\sin\phi = \cos(\phi - \delta) = \sin(90° - \phi + \delta)$$

equivalently $= \cos(\delta - \phi) = \sin(90° - \delta + \phi)$.

so:
$$a_{\max} = 90^\circ - |\phi - \delta| = \begin{cases} 90^\circ - \phi + \delta & \text{if } \delta < \phi \text{ (culminates south of zenith)} \\ 90^\circ + \phi - \delta & \text{if } \delta > \phi \text{ (culminates north of zenith)} \end{cases}$$

condition for the star to be visible at all ($a_{\max} > 0$): in the northern hemisphere $\delta > \phi - 90^\circ$ (stars with $\delta < \phi - 90^\circ$ never rise); in the southern hemisphere $\delta < \phi + 90^\circ$ (stars with $\delta > \phi + 90^\circ$ never rise).

![sphereastro-28.png](../../assets/images/sphereastro-28.png)

---

## lower culmination ($h = 12$ h, $\cos h = -1$)

substituting $\cos h = -1$:
$$\sin a = -\cos\delta\cos\phi + \sin\delta\sin\phi = -\cos(\phi + \delta) = \sin(\phi + \delta - 90°)$$

equivalently $= -\cos(-\phi - \delta) = \sin(-\phi - \delta - 90°)$.

so:
$$a_{\min} = |\phi + \delta| - 90^\circ = \begin{cases} \phi + \delta - 90^\circ & \text{anti-culmination north of zenith} \\ -\phi - \delta - 90^\circ & \text{anti-culmination south of zenith} \end{cases}$$

condition for the star to be **circumpolar** (i.e. anti-culmination still above the horizon, $a_{\min} > 0$): $\delta > 90^\circ - \phi$ in the northern hemisphere, or $\delta < -90^\circ - \phi$ in the southern hemisphere.

![sphereastro-29.png](../../assets/images/sphereastro-29.png)

---

## determining $\alpha$ and $\delta$ from observations

for a circumpolar star culminating *north* of the zenith:
$$a_{\min} = \phi + \delta - 90°, \qquad a_{\max} = 90° + \phi - \delta$$

solving:
$$\delta = \tfrac12 (a_{\min} - a_{\max}) + 90°, \qquad \phi = \tfrac12 (a_{\min} + a_{\max})$$

for a northern circumpolar star culminating *south* of the zenith ($a_{\max} = 90^\circ - \phi + \delta$, $a_{\min} = \phi + \delta - 90^\circ$):
$$\delta = \frac{a_{\max} + a_{\min}}{2}, \qquad \phi = 90^\circ - \frac{a_{\max} - a_{\min}}{2}$$
and at upper-meridian transit ($h = 0$), $\alpha = \Theta$.

once you have the latitude and the position of the celestial pole pinned down this way, the celestial equator is fixed, and you can take **the point where the Sun crosses the equator from south to north** as the zero of right ascension. this is where the $\gamma$ point comes from operationally.

![sphereastro-30.png](../../assets/images/sphereastro-30.png)

---

## rise and set ($a = 0$)

setting $a = 0$ in the third equation:
$$0 = \cos h_{s,t}\cos\delta\cos\phi + \sin\delta\sin\phi$$
$$\Rightarrow \boxed{\,\cos h_{s,t} = -\tan\delta\tan\phi\,}$$

defining $H_0 = \arccos(-\tan\delta\tan\phi) \in [0^\circ, 180^\circ]$, the horizon crossings occur at $h_{\rm rise} = -H_0$ (east of meridian, $h < 0$) and $h_{\rm set} = +H_0$ (west of meridian, $h > 0$). the corresponding local sidereal times are $\Theta_{\rm rise} = \alpha - H_0$ and $\Theta_{\rm set} = \alpha + H_0 \pmod{24^{\rm h}}$, and the star is above the horizon for $2 H_0 / (15^\circ\,\text{h}^{-1})$ sidereal hours.

for time spent above a non-zero altitude threshold $a_0$ (airmass limit), see [[Observing windows airmass and dark time]].

Source 2026: [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) sec 4; 1.1 slides 33-39, 53.

note: this calculation **does not include atmospheric refraction**, which lifts apparent positions of objects near the horizon by about $34'$. this means the Sun rises a few minutes earlier and sets a few minutes later than the geometric formula predicts. for precise sunrise/sunset times you need to subtract that.

![sphereastro-31.png](../../assets/images/sphereastro-31.png)

---

## worked examples (latitude $\phi = 40°$ N, the case of Fig. 10 in the 2026 notes; Padova is at $45.4°$)

a quick set of cases to feel out the formula:

- $\delta = -30°$:
$$\cos h = -(-0.577)(0.839) = 0.484$$
wait, let me recompute. $\tan(-30°) = -0.577$, $\tan(40°) = 0.839$. $\cos h = -(-0.577)(0.839) = +0.484$. $h = \pm 61° = \pm 4.07$ h. star above horizon $\sim 8.13$ h.

- $\delta = +30°$:
$\cos h = -(0.577)(0.839) = -0.484$. $h = \pm 119° = \pm 7.93$ h. star above horizon $\sim 15.87$ h.

- $\delta = +50°$:
$\cos h = -(1.192)(0.839) = -1.00$. $h = 180° = 12$ h, so the star is **on the boundary of circumpolarity** ($\delta + \phi = 90°$).

- $\delta = -50°$:
$\cos h = -(-1.192)(0.839) = +1.00$. $h = 0$ h, so the star is **never visible** ($\delta < \phi - 90°$).

- $\delta = 0°$:
$\cos h = 0$, $h = \pm 90° = \pm 6$ h. star above horizon for exactly 12 h, rises exactly E, sets exactly W.

![sphereastro-32.png](../../assets/images/sphereastro-32.png)

---

## where it goes wrong

- the condition $\cos h = -\tan\phi\tan\delta$ is geometric. real sunrise uses $a = -50'$, which adds refraction ($34'$) and the solar radius ($16'$).
- a star is circumpolar when $\delta > 90^\circ - \phi$ and never rises when $\delta < \phi - 90^\circ$, for a northern observer.
- upper culmination is south of the zenith when $\delta < \phi$ and north of it when $\delta > \phi$.

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Spherical_astronomy_complete]]
- [[Equatorial system]]
- [[Alt-azimuth ↔ equatorial transformations]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_sph1-33.png](../../assets/images/obs_sph1-33.png)
*Upper culmination / transit across local meridian.*

![obs_sph1-34.png](../../assets/images/obs_sph1-34.png)
*Culmination altitude formula: $a = 90^\circ - \lvert\phi - \delta\rvert$.*

![obs_sph1-35.png](../../assets/images/obs_sph1-35.png)
*Lower culmination below the celestial pole.*

![obs_sph1-36.png](../../assets/images/obs_sph1-36.png)
*Circumpolar star condition: $\delta > 90^\circ - \phi$.*

![obs_sph1-37.png](../../assets/images/obs_sph1-37.png)
*Never-rising star condition: delta < phi - 90 deg.*

![obs_sph1-38.png](../../assets/images/obs_sph1-38.png)
*Rise and set conditions: altitude a = 0.*

![obs_sph1-39.png](../../assets/images/obs_sph1-39.png)
*Hour angle at rise/set: cos h_rs = - tan delta tan phi.*

![obs_sph1-40.png](../../assets/images/obs_sph1-40.png)
*Duration of visibility above the mathematical horizon.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Culmination|500](https://commons.wikimedia.org/wiki/Special:FilePath/Observers_Sky.png?width=600)
*Shows some important circles like the meridian, the sphere of sky, the horizon; the observer ("Beobachter"), and some important points:* ([Commons file page](https://commons.wikimedia.org/wiki/File:Observers_Sky.png), User:Mathematicus, CC BY-SA 3.0, as used on the Wikipedia article [Culmination](https://en.wikipedia.org/wiki/Culmination))

- **Culmination**. "In observational astronomy, culmination is the passage of a celestial object (such as the Sun, the Moon, a planet, a star, constellation or a deep-sky object) across the observer's local meridian. These events are also known as meridian transits, used in timekeeping and navigation, and measured precisely using a transit telescope." ([Wikipedia](https://en.wikipedia.org/wiki/Culmination))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Astrophysics_MOC]]

