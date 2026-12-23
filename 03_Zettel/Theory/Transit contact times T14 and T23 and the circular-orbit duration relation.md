---
title: "Transit contact times T14 and T23 and the circular-orbit duration relation"
type: zettel
created: 2026-10-06
moc:
  - "[[Computational_Astrophysics_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit
  - contact-times
  - stellar-density
  - mono-transit
---

# Transit contact times T14 and T23 and the circular-orbit duration relation

> *The four contact times of a transit fix the duration relations that give the impact parameter, the scaled semi-major axis and, for a circular orbit, the stellar density.*

---

## Observables
- Period $P$ (needs two transits, or a mono-transit with a stellar model).
- Depth $\delta\simeq k^{2}$, $k=R_p/R_\star$.
- $T_{14}$, the time between the first and fourth contacts, the **total** duration.
- $T_{23}$, between the second and third contacts, the **flat-bottom** duration, when the planet is fully inside the disk.

## Relation for a circular orbit (standard form)
The planet moves at angular velocity $2\pi/P$, so the angle swept from first contact to mid-transit is $\pi T_{14}/P$. Geometry gives

$$\sin\!\left(\frac{\pi T_{14}}{P}\right)=\frac{R_\star}{a}\,\frac{\sqrt{(1+k)^{2}-b^{2}}}{\sin i},\qquad \sin\!\left(\frac{\pi T_{23}}{P}\right)=\frac{R_\star}{a}\,\frac{\sqrt{(1-k)^{2}-b^{2}}}{\sin i}.$$

For $a\gg R_\star$ these reduce to $T_{14}\simeq\frac{P}{\pi}\frac{R_\star}{a}\sqrt{(1+k)^2-b^2}$.

## Impact parameter

$$b=\frac{a\cos i}{R_\star}.$$

Edge-on ($i=90^\circ$) gives $b=0$. $b=1$ is the planet grazing the limb, and $0< b< 1$ are the intermediate cases.

## b and a over R star from depth, duration and ingress (Exoplanets, 2026-11-30)
For $R_p \ll R_\star \ll a$ and ingress $\tau \ll T$, with $T$ between mid-ingress and mid-egress (Winn 2011, eqs. 21 and 22),

$$b^2 = 1 - \frac{\sqrt{\delta}\,T}{\tau},\qquad \frac{a}{R_\star} = \frac{P}{\pi}\,\frac{\delta^{1/4}}{\sqrt{T\tau}}\,\frac{\sqrt{1-e^2}}{1+e\sin\omega}.$$

$\delta$, $T$, $\tau$ and $P$ come from the light curve, $e$ and $\omega$ from radial velocities. Then $i$ follows from $b = (a\cos i/R_\star)(1-e^2)/(1+e\sin\omega)$. For a trapezoid light curve, 1 Dec p. 9 also gives $(t_{\rm flat}/t_{\rm total})^2 = ([R_\star - R_p]^2 - d^2\cos^2 i)/([R_\star + R_p]^2 - d^2\cos^2 i)$, reducing to $t_{\rm flat}/t_{\rm total} = (R_\star - R_p)/(R_\star + R_p)$ at $i = 90°$. Note that 30 Nov pp. 14 to 15 still print `$T \ll \tau$` by slip instead of `$\tau \ll T$`. Piotto will not ask the derivation in the exam but advises doing it once. Source: 2026-11-30 Exoplanets, lecture_EP_30_11_2026.pdf, pp. 13 to 15, and lecture_EP_01_12_2026.pdf, pp. 6 and 9.

## Stellar density and mono-transits
From $P$, $T_{14}$, $T_{23}$ and $\delta$ one solves for $a/R_\star$, $b$ and $k$, and

$$\rho_\star=\frac{3\pi}{GP^{2}}\left(\frac{a}{R_\star}\right)^{3}$$

(with $M_p\ll M_\star$). With a good stellar model the density gives a **period estimate from a single transit**, which is why many people study mono-transits in TESS data, although predicting the next transit has large errors.

## Real light curves
Limb darkening and stellar activity modify the shape, see [[Stellar limb darkening, intensity profile and polynomial laws]].

---

## Wikipedia definitions

- **Impact parameter**. The distance between the star and planet centres at mid-transit, in stellar radii. ([Wikipedia](https://en.wikipedia.org/wiki/Impact_parameter))
- **Astronomical transit**. The passage of a smaller body across a larger one, with four contact points. ([Wikipedia](https://en.wikipedia.org/wiki/Planetary_transit))
- **Mandel-Agol model**. The analytic transit light curve model with limb darkening (implemented in packages such as batman). ([Wikipedia](https://en.wikipedia.org/wiki/Planetary_transit))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Geometry of a transit and its contact points|600](https://commons.wikimedia.org/wiki/Special:FilePath/Transit_diagram_angles.png?width=700)
*Geometry of a transit and its contact points* ([Commons file page](https://commons.wikimedia.org/wiki/File:Transit_diagram_angles.png))

![exo 2026-11-30 p14 impact parameter curves](../../assets/images/exo_2026-11-30_p14_impact_parameter_curves.png)
*Impact parameter $b$ and scaled semi-major axis $a/R_\star$ from $T$, $\tau$ and $\delta$, with parameter-sweep curves* (p. 14 of lecture_EP_30_11_2026.pdf).

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-06 Computational Astrophysics
- **Prof source**: POD_CA25_Lecture1_introduction to_Exoplanets.pdf, slides 38 to 40 and 47 to 50
- [[Exoplanet Transit Geometry and Impact Parameter]]
- [[Transit Depth and Ingress-Egress Timescales]]
- [[Mean stellar density determination from transit observables]]
- [[Mandel-Agol analytical transit light curve model]]
- **Verify**: the board derivation was inaudible in the recording, the equations are the standard circular-orbit forms.
