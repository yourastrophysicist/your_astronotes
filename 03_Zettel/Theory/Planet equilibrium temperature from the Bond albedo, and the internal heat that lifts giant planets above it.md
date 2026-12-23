---
title: "Planet equilibrium temperature from the Bond albedo, and the internal heat that lifts giant planets above it"
type: zettel
created: 2026-11-03
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - direct-imaging
---

# Planet equilibrium temperature from the Bond albedo, and the internal heat that lifts giant planets above it
> *Measure how much light a planet reflects and you know how warm sunlight alone should make it. Giant planets come out warmer, so they have an inner heat source.*

---

## Derivation
Absorbed power, from a star of luminosity $L_\star$ at distance $a$:

$$P_{\rm in} = (1-A_B)\,\frac{L_\star}{4\pi a^2}\,\pi R_p^2 .$$

Emitted power, as a blackbody over the whole sphere (full heat redistribution):

$$P_{\rm out} = 4\pi R_p^2\,\sigma T_{\rm eq}^4 .$$

Set equal and use $L_\star = 4\pi R_\star^2\sigma T_\star^4$:

$$T_{\rm eq} = T_\star\left(\frac{R_\star}{2a}\right)^{1/2}(1-A_B)^{1/4}.$$

$R_p$ cancels. Earth, $A_B = 0.306$, gives about 254 K (my check), against a mean surface of about 288 K because of the greenhouse effect.

## Equilibrium against effective temperature
$T_{\rm eff}$ comes from the measured emitted spectrum (Planck fit, or images at many wavelengths). In the class table for the Solar System:
- Mercury, Venus, Earth, Moon, Mars: $T_{\rm eff} \approx T_{\rm eq}$, sunlight explains the budget.
- Giant planets: $T_{\rm eff} > T_{\rm eq}$. Jupiter radiates about 1.7 times what it absorbs, Saturn about 2, Neptune about 2.6, Uranus barely above 1 (my check, Voyager-era values).

## Why the giants are warmer
The heat is left from formation and from slow Kelvin-Helmholtz contraction, and in Saturn also from helium rain. In class the excess was attributed to radioactive decay, which is not the accepted explanation (my check).

## Use for exoplanets
A direct image gives the reflected flux, the star gives the incident flux, so $A_B$ and then $T_{\rm eq}$. A spectrum gives $T_{\rm eff}$. The difference, through models, tells about the atmosphere and the interior.

## As written on the slides (2026-11-03 deck)
- **With heat redistribution** (p. 23). For an irradiated planet with no intrinsic heat

  $$T_{\rm eq} = \left[\frac{(1-A_B)\,L_\star}{16\pi\sigma a^2 f}\right]^{1/4},$$

  with $f = 1$ when the whole surface emits (fast rotation, efficient redistribution) and $f = 0.5$ when only the day hemisphere emits (synchronous rotation).
- **A slip on the slide (my check).** The slide then writes this as $T_\star(R_\star/2a)^{1/2}[f(1-A_B)]^{1/4}$, with $f$ in the numerator. The first form has $f$ in the denominator. The two agree only for $f = 1$. The first one is right: a day side that alone re-emits the same power must be hotter, by $2^{1/4} \simeq 1.19$ for $f = 0.5$, so

  $$T_{\rm eq} = T_\star\left(\frac{R_\star}{2a}\right)^{1/2}\left(\frac{1-A_B}{f}\right)^{1/4}.$$

- **Solar System table** (p. 24), $a$ in AU, $T_{\rm eq}$ and $T_{\rm eff}$ in K. Mercury 0.387, 433 and 433. Venus 0.723, 231 and 231. Earth 1.000, 254 and 254. Moon 1.000, 269 and 269. Mars 1.524, 210 and 210. Jupiter 5.203, 110 and 124.4. Saturn 9.543, 81 and 95.0. Uranus 19.19, 58 and 59.1. Neptune 30.07, 46 and 59.3.
- The slide says $T_{\rm eff}$ differs from $T_{\rm eq}$ only when the planet has an internal source of heating. From the table, emitted over absorbed power $(T_{\rm eff}/T_{\rm eq})^4$ is 1.64 for Jupiter, 1.89 for Saturn, 1.08 for Uranus and 2.76 for Neptune (my check), the same pattern as the Voyager values above. The table settles the point heard in class: Uranus has almost no excess, Neptune the largest.

## Figures from the slides

![exo 2026-11-03 p23 teq formula](../../assets/images/exo_2026-11-03_p23_teq_formula.png)
*Equilibrium temperature with the heat redistribution factor $f$* (p. 23 of lecture_EP_03_11_2026.pdf)

![exo 2026-11-03 p24 solar system albedo table](../../assets/images/exo_2026-11-03_p24_solar_system_albedo_table.png)
*Albedos, equilibrium and effective temperatures of the Solar System planets and the Moon* (p. 24 of lecture_EP_03_11_2026.pdf)

---

## Wikipedia definitions

- **Planetary equilibrium temperature**. The theoretical temperature a planet would have as a blackbody heated only by its parent star. ([Wikipedia](https://en.wikipedia.org/wiki/Planetary_equilibrium_temperature))
- **Kelvin-Helmholtz mechanism**. Cooling of a planet or star makes it contract and the released gravitational energy heats its core. Jupiter radiates more energy than it receives from the Sun through this process. ([Wikipedia](https://en.wikipedia.org/wiki/Kelvin%E2%80%93Helmholtz_mechanism))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-03 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_EP_03_11_2026.pdf, slides 23, 24
- [[Reflected light from a planet, phase angle, geometric and Bond albedo]]
- [[Giant planets of the Solar System as reference values for exoplanets]]
- Not to be confused with [[Equilibrium temperature]], the electron temperature of a photoionised nebula.