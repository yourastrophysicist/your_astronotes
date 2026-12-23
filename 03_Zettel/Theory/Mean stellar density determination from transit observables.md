---
layout: "default"
title: "Mean stellar density determination from transit observables"
---
Sara Seager and Gabriela Mallén-Ornelas (2003) demonstrated that a high-precision photometric transit light curve directly determines the mean density of the host star $\bar{\rho}_\star$ independently of stellar models.

## mathematical derivation

for a circular orbit ($e = 0$) with $M_p \ll M_\star$, Kepler's third law relates semi-major axis $a$, period $P$, and stellar mass $M_\star$:

$$a^3 = \frac{G M_\star P^2}{4\pi^2}$$

dividing both sides by $R_\star^3$:

$$\left( \frac{a}{R_\star} \right)^3 = \frac{G P^2}{4\pi^2} \left( \frac{M_\star}{R_\star^3} \right)$$

the mean stellar density is defined as:

$$\bar{\rho}_\star \equiv \frac{M_\star}{\frac{4}{3}\pi R_\star^3}$$

rearranging:

$$\bar{\rho}_\star = \frac{3\pi}{G P^2} \left( \frac{a}{R_\star} \right)^3$$

## extracting a/Rstar from light curve observables

the total transit duration $T_{\text{tot}}$ (first to fourth contact) and flat-bottom duration $T_{\text{flat}}$ (second to third contact) are:

$$T_{\text{tot}} = \frac{P}{\pi} \arcsin\left( \frac{R_\star}{a} \frac{\sqrt{(1 + k)^2 - b^2}}{\sin i} \right)$$

$$T_{\text{flat}} = \frac{P}{\pi} \arcsin\left( \frac{R_\star}{a} \frac{\sqrt{(1 - k)^2 - b^2}}{\sin i} \right)$$

in the small angle approximation ($\arcsin x \approx x$):

$$\frac{a}{R_\star} = \frac{2 P}{\pi} \frac{k^{1/4}}{\sqrt{T_{\text{tot}}^2 - T_{\text{flat}}^2}}$$

substituting $a/R_\star$ into Kepler's relation directly yields $\bar{\rho}_\star$ from purely photometric observables ($P, k, T_{\text{tot}}, T_{\text{flat}}$).

### the lecture shortcut, circular orbit and central transit

with $i = 90°$ the relative duration is $T/P \approx 2R_\star/(2\pi a)$, and Kepler's third law turns it into

$$\frac{T}{P} \approx \frac{1}{\pi}\left(\frac{3\pi}{G\bar{\rho}_\star P^2}\right)^{1/3}, \qquad T \approx 3\ \text{h}\left(\frac{P}{4\ \text{d}}\right)^{1/3}\left(\frac{\bar{\rho}_\star}{\rho_\odot}\right)^{-1/3}$$

(2026 deck pp. 3 and 7, Seager and Mallén-Ornelas 2003). check, the Earth around the Sun gives 13.0 h from the exact form and 13.5 h from the 3 h scaling. so duration and period alone give the density, no stellar model (Exo lecture of 1 Dec 2026).

### diagnostic power
comparing $\bar{\rho}_{\star, \text{transit}}$ to the spectroscopic density $\bar{\rho}_{\star, \text{spec}}$ derived from stellar models provides a sensitive test for orbital eccentricity ($e > 0$, the "photo-eccentric effect") or blended background stars.

## see also

- [[Exoplanetary_Astrophysics_MOC]]
- [[16_Transit_Light_Curve_Modeling_and_Limb_Darkening]]
- [[Mandel-Agol analytical transit light curve model]]
- [[Transit false positive vetting and blending validation]]



## Figures

![exo 2026-12-01 p03 stellar density](../../assets/images/exo_2026-12-01_p03_stellar_density.png)
*Mean stellar density from transit duration and period* (p. 3 of lecture_EP_01_12_2026.pdf, Seager & Mallén-Ornelas 2003).

## Vault Connections

- **Prof source**: lecture_EP_01_12_2026.pdf, pp. 3 and 7 (also lecture_EP_02_12_2025.pdf, slides 9, 18 and 27)
- **Source lecture note**: 2026-12-01 Exoplanetary Astrophysics
- [[Planet surface gravity from the RV amplitude, the period and the transit, without the planet mass]]

## Linked References

- [[Mandel-Agol analytical transit light curve model]]
- [[Exoplanetary_Astrophysics_MOC]]


