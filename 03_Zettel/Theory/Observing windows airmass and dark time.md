---
layout: "default"
title: "Observing windows airmass and dark time"
---
a useful observing window is the intersection of several independent constraints: the target must be geometrically above the horizon, mechanically reachable by the telescope, above the adopted altitude threshold (below the adopted airmass), and observed while the Sun is far enough below the horizon for astronomical darkness.

Source 2026: [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) sec 5 and sec 6; 1.1 slides 40-50, 54-58; 1.2 slides 5-8, 14-18.

---

## airmass: plane-parallel vs spherical atmosphere

the **airmass** $X$ is the atmospheric column traversed along the line of sight normalized to the vertical column at the zenith. in the plane-parallel approximation ($z = 90^\circ - a$):

$$X = \frac{l}{p} = \sec z = \frac{1}{\cos z} = \frac{1}{\sin a} = \frac{1}{\cos h\cos\delta\cos\phi + \sin\delta\sin\phi}$$

practical observing thresholds:
- $X = 1$ at the zenith ($z = 0^\circ, a = 90^\circ$).
- $X < 2$ corresponds to $a > 30^\circ$.
- $X < 1.5$ corresponds to $a \gtrsim 41.8^\circ$ ($\approx 42^\circ$).
- $a = 40^\circ$ corresponds to $X \approx 1.56$.

because $\sec z$ diverges at the horizon ($z \to 90^\circ$), large zenith distances require a spherical-atmosphere formula that accounts for Earth's curvature and the vertical density profile. a standard approximation (Kasten & Young 1989) is:

$$X(z) \approx \left[\cos z + 0.50572\,(96.07995^\circ - z)^{-1.6364}\right]^{-1} \qquad (z \text{ in degrees})$$

which stays finite at the horizon ($X(60^\circ) \approx 1.994$, $X(80^\circ) \approx 5.586$, $X(90^\circ) \approx 37.92$).

---

## airmass impact: seeing vs extinction

increasing airmass degrades observations in two physically distinct ways:
1. **atmospheric seeing** (Kolmogorov turbulence): a longer inclined path samples more turbulent cells and broadens the PSF:

   $$\text{FWHM}(X) \approx \text{FWHM}_0\, X^{3/5} = \text{FWHM}_0 (\cos z)^{-3/5}$$

   where $\text{FWHM}_0$ is the zenith seeing. for $\text{FWHM}_0 = 0.8''$, the expected seeing degrades to $1.21''$ at $X = 2$ and $1.55''$ at $X = 3$.
2. **atmospheric extinction** (absorption and scattering): reduces the total photon flux received:

   $$F_{\rm obs}(X) = F_0\, 10^{-0.4 k X}, \qquad m_{\rm obs}(X) = m_0 + k X$$

   where $k$ is the extinction coefficient in mag/airmass (see [[Atmospheric extinction]]).

distinction: extinction removes photons; seeing redistributes the detected photons over a larger angular area.

---

## airmass nomograms and accessible declinations

plotting $X(h)$ as a function of hour angle $h$ for curves of constant $\delta$ gives an **airmass nomogram** for a site of latitude $\phi$. at mid-latitudes (e.g. Asiago, $\phi \approx 45^\circ$), airmass rises steeply away from the meridian for non-circumpolar stars; at sub-tropical sites (e.g. Paranal, $\phi \approx -25^\circ$), airmass can stay nearly constant for roughly 2 hours around transit.

![obs26 sph1-42](../../assets/images/obs26_sph1-42.png)
*Airmass nomogram for Asiago ($\phi = 45^\circ$) showing curves of constant declination and the high-airmass no-go zone (Cassata, Observational Astrophysics 2026, Deck 1.1 slide 42).*

most large telescopes cannot point below $a_0 \approx 30^\circ$ for mechanical and image-quality reasons. requiring $a_{\max} = 90^\circ - \lvert\phi - \delta\rvert \ge a_0$ gives the **accessible declination range**:

$$|\phi - \delta| \le 90^\circ - a_0$$

examples:
- **Asiago** ($\phi \approx 45^\circ$, $a_0 = 30^\circ$): $-15^\circ \le \delta \le +90^\circ$.
- **Paranal** ($\phi \approx -25^\circ$, $a_0 = 40^\circ$): $-75^\circ \le \delta \le +25^\circ$.
- **TNG** ($\phi \approx 30^\circ$, $a_0 = 40^\circ$): $-20^\circ \le \delta \le +80^\circ$.

---

## time above an altitude threshold $a_0$

solving $\sin a_0 = \cos h_0\cos\delta\cos\phi + \sin\delta\sin\phi$ gives the limiting hour angle $h_0$ and total duration $t$ spent above $a_0$:

$$h_0 = \arccos\left(\frac{\sin a_0 - \sin\phi\sin\delta}{\cos\phi\cos\delta}\right), \qquad t = \frac{2 h_0}{15^\circ\,\text{h}^{-1}}$$

the declination $\delta_{\max}$ that maximizes $t$ is **not** in general the zenith declination $\delta = \phi$, because moving toward the visible celestial pole shrinks the diurnal circle. differentiating $\cos h_0(\delta)$ gives two regimes:

1. **celestial pole below threshold ($\lvert\phi\rvert \le a_0$)**: interior maximum at

   $$\delta_{\max} = \arcsin\left(\frac{\sin\phi}{\sin a_0}\right)$$

   - Paranal ($\phi = -25^\circ, a_0 = 40^\circ$): $\delta_{\max} = -41.1^\circ$, $t_{\max} = 7.7$ h.
   - Mauna Kea ($\phi \approx 19.8^\circ, a_0 = 40^\circ$): $\delta_{\max} = +31.8^\circ$, $t_{\max} = 7.3$ h (note: Cassata's 2026 notes print $\phi \approx 30^\circ$ by typo in the bullet while quoting $\delta_{\max} \approx 32^\circ, t_{\max} \approx 7$ h).
2. **celestial pole above threshold ($\lvert\phi\rvert > a_0$)**: no interior maximum; stars in the observer's hemisphere satisfying

   $$|\delta| \ge 90^\circ + a_0 - |\phi|$$

   stay above $a_0$ for all **24 sidereal hours** (a flat plateau). at Asiago ($\phi \approx 45^\circ$), this occurs for $\delta \ge 75^\circ$ ($a_0 = 30^\circ$) and $\delta \ge 85^\circ$ ($a_0 = 40^\circ$).

---

## astronomical night and annual dark time

**astronomical twilight** ends when the geometric altitude of the center of the Sun drops below $a_\odot = -18^\circ$. integrating $a_\odot < -18^\circ$ over a full year gives the **annual dark time**:
- peaks near **3500 hours/year** at low latitudes, where the Sun crosses the horizon steeply and twilight is short.
- decreases at mid-to-high latitudes because the Sun moves obliquely across the horizon and spends many hours between $0^\circ$ and $-18^\circ$.
- rises slightly near the poles (e.g. Dome C, South Pole Telescope) thanks to continuous polar winter darkness, though offset by polar summer and long twilights.

geometric dark time does not account for clouds, humidity, seeing, wind, or light pollution.

---

## seasonal visibility and midnight-culminating RA

at local apparent solar midnight, $h_\odot = 12^{\rm h}$, so $\Theta_{\rm midnight} = \alpha_\odot + 12^{\rm h} \pmod{24^{\rm h}}$. a star transits when $h = 0$ ($\alpha = \Theta$), so the right ascension culminating at local solar midnight is:

$$\alpha_{\rm midnight} \approx \alpha_\odot + 12^{\rm h} \pmod{24^{\rm h}}$$

because sidereal time advances by $\approx 3^{\rm m}56^{\rm s}$/day ($\approx 2^{\rm h}$/month), $\alpha_{\rm midnight}$ shifts by $\approx 2^{\rm h}$ each month:

| date | $\alpha_\odot$ | $\alpha_{\rm midnight}$ |
|---|---|---|
| autumnal equinox | $12^{\rm h}$ | $0^{\rm h}$ |
| 1 month after autumnal equinox | $14^{\rm h}$ | $2^{\rm h}$ |
| winter solstice | $18^{\rm h}$ | $6^{\rm h}$ |
| vernal equinox | $0^{\rm h}$ | $12^{\rm h}$ |
| summer solstice | $6^{\rm h}$ | $18^{\rm h}$ |

to first order, the transit time relative to local solar midnight is $t_{\rm transit} \approx \alpha - \alpha_{\rm midnight}$ (reduced to $[-12^{\rm h}, +12^{\rm h}]$; positive = after midnight, negative = before midnight).

**example (circumpolar does not mean always observable)**: a star at $\alpha = 0^{\rm h}, \delta = +75^\circ$ observed from Asiago ($\phi = 45^\circ$) with $a > 40^\circ$ and $a_\odot < -18^\circ$ is circumpolar, yet:
- vernal equinox: $t_{\rm dark} \approx 8.5$ h, $t_{\rm obs} = 0$ h (star is near lower culmination during the night, below $40^\circ$).
- summer solstice: $t_{\rm dark} \approx 3.3$ h, $t_{\rm obs} \approx 2.5$ h.
- autumnal equinox (opposition): $t_{\rm dark} \approx 8.5$ h, $t_{\rm obs} \approx 8.5$ h (best season).
- winter solstice: $t_{\rm dark} \approx 11.7$ h, $t_{\rm obs} \approx 6.7$ h (second best, longer night).

![obs26 sph2-05](../../assets/images/obs26_sph2-05.png)
*Night-time observability from Asiago ($\phi = 45^\circ$, star $\alpha = 0^{\rm h}, \delta = +75^\circ$) at vernal equinox and summer solstice with astronomical night $a_\odot < -18^\circ$ (Cassata, Observational Astrophysics 2026, Deck 1.2 slide 5).*

---

## see also

- [[2026_Spherical_astronomy_notes]]
- [[Culmination and rise-set]]
- [[Atmospheric extinction]]
- [[Atmospheric seeing]]
- [[Sidereal vs solar time]]
- [[Ecliptic system]]
- [[Observational_Astrophysics_MOC]]
