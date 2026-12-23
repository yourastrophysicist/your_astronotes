---
title: "Planet surface gravity from the RV amplitude, the period and the transit, without the planet mass"
type: zettel
created: 2026-12-01
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-photometry
  - radial-velocity
  - planet-properties
---

# Planet surface gravity from the RV amplitude, the period and the transit, without the planet mass

> *The star's radial acceleration at conjunction, $2\pi K/P$, is the planet's pull at distance $a$. Scaling it by $(a/R_p)^2$ gives the planet's surface gravity from observables alone, with no stellar model.*

---

## The relation
Southworth, Wheatley and Sams 2007 (MNRAS 379, L11). For a circular orbit seen edge-on the slope of the RV curve at conjunction is the star's acceleration,

$$\frac{dv_r}{dt} = \frac{2\pi K}{P} = \frac{GM_p}{a^2} = g_p\,\frac{R_p^2}{a^2},$$

so

$$\frac{2\pi K}{P} = g_p\left(\frac{R_p}{R_\star}\right)^2\left(\frac{R_\star}{a}\right)^2.$$

In general

$$g_p = \frac{2\pi}{P}\,\frac{\sqrt{1-e^2}\,K}{(R_p/a)^2\sin i}.$$

## Where each piece comes from
- $K$ and $P$ from the radial velocity curve.
- $R_p/R_\star$ from the transit depth, $\delta \simeq (R_p/R_\star)^2$.
- $R_\star/a$ from the transit duration and shape, see [[Mean stellar density determination from transit observables]].
- $i$ (and $e$, $\omega$ if eccentric) from the light curve and the RVs.

## Derivation
$K = 2\pi a M_p\sin i/(P M_\star\sqrt{1-e^2})$ for $M_p \ll M_\star$, and $GM_\star = 4\pi^2a^3/P^2$. Then

$$g_p = \frac{GM_p}{R_p^2} = \frac{GM_\star}{R_p^2}\,\frac{K P\sqrt{1-e^2}}{2\pi a\sin i} = \frac{2\pi}{P}\,\frac{\sqrt{1-e^2}\,K}{(R_p/a)^2\sin i}.$$

## Why it matters
- The product $(R_p/R_\star)(R_\star/a) = R_p/a$ is a pure light curve quantity, so $g_p$ needs **no stellar radius or mass** (*computed*, this is the point of the paper). $R_\star$ is needed only when $R_p$ and $M_p$ are wanted separately, and hence the planet bulk density.
- It needs the **same planet** in transit and in RV. "If not, this doesn't work" (Piotto).
- $g_p$ sets the atmospheric scale height $H = k_BT/(\mu g_p)$, see [[Exoplanet atmospheric scale height and transmission spectroscopy]].

## From surface gravity to bulk density
Once $R_\star$ is inferred from stellar models or from stellar angular diameter and Gaia parallax, $R_p = (R_p/R_\star)R_\star$ gives the planetary bulk density (1 Dec p. 7),

$$\rho_p = \frac{3g_p}{4\pi G R_p}.$$

Note that 1 Dec p. 5 omits the $4\pi/3$ factor and writes $R_\star = \theta/\pi$, giving $\rho_p = \frac{g_p\pi}{G\theta}(R_\star/R_p)$; p. 7 prints the exact relation.

---

## Wikipedia definitions

- **Surface gravity**. The gravitational acceleration at the surface of a body, $g = GM/R^2$. ([Wikipedia](https://en.wikipedia.org/wiki/Surface_gravity))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![exo 2026-12-01 p04 surface gravity](../../assets/images/exo_2026-12-01_p04_surface_gravity.png)
*Planetary surface gravity from RV slope at conjunction and transit observables* (p. 4 of lecture_EP_01_12_2026.pdf, Southworth, Wheatley & Sams 2007).

![exo 2026-12-01 p07 summary density gravity](../../assets/images/exo_2026-12-01_p07_summary_density_gravity.png)
*Summary of stellar mean density, planetary surface gravity and planetary bulk density* (p. 7 of lecture_EP_01_12_2026.pdf).

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-01 Exoplanetary Astrophysics
- **Prof source**: lecture_EP_01_12_2026.pdf, pp. 4 to 5 and 7
- [[Combining radial velocity and transits, true mass, radius and bulk density]]
- [[Mean stellar density determination from transit observables]]
