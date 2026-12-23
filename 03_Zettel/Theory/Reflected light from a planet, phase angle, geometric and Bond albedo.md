---
title: "Reflected light from a planet, phase angle, geometric and Bond albedo"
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

# Reflected light from a planet, phase angle, geometric and Bond albedo
> *An old planet is seen by the starlight it reflects, which depends on its size, its distance, its albedo and the phase angle.*

---

## Reflected flux

$$\frac{F_p}{F_\star}(\alpha) = A_g\left(\frac{R_p}{a}\right)^2\Phi(\alpha), \qquad \Phi(0) = 1.$$

The received light falls as $1/a^2$ and the reflecting area grows as $R_p^2$, so wide orbits help resolution and hurt brightness. Jupiter at 5.2 AU with $A_g \approx 0.5$ gives about $4\times10^{-9}$, Earth about $7\times10^{-10}$ (my check), the $10^{-9}$ to $10^{-10}$ of class.

## Phase angle
$\alpha$ is the angle star, planet, observer. At $\alpha = 0$ the full day side faces us. For a Lambertian sphere

$$\Phi(\alpha) = \frac{\sin\alpha + (\pi-\alpha)\cos\alpha}{\pi}.$$

Along the orbit $\alpha$ changes (any inclination), so the reflected flux changes. In the infrared the night side's own emission adds, and the phase curve maps the day to night temperature contrast, hence circulation, clouds and heat transport.

## Two albedos
- **Geometric albedo** $A_g$: brightness at $\alpha = 0$ over that of a flat Lambertian disk of the same size. At one wavelength or band.
- **Bond albedo** $A_B$: total reflected power over total incident power, all wavelengths and directions. It sets the energy budget, see [[Planet equilibrium temperature from the Bond albedo, and the internal heat that lifts giant planets above it]].
- Linked by the phase integral $q$, $A_B = q\,A_g$, with $q = 3/2$ for a Lambert sphere.

In class: Venus has a high albedo (thick clouds), Mercury a low one (dark surface, no atmosphere). Through models the albedo says what kind of atmosphere there is.

## As written on the slides (2026-11-03 deck)
- **Reflected and intrinsic flux** (p. 10). An irradiated planet reflects $F_p = a(\lambda,t)\,\varphi(t)\,\dfrac{r_p^2}{4d^2}\,B(\lambda,T_s)\,r_s^2$, with $a$ the albedo, $\varphi$ the phase function and $d$ the star to planet distance. A self-luminous planet emits $F_p = \varepsilon_{\rm IR}\,B(\lambda,T_p)\,r_p^2$. Seen from 10 pc, Earth over Sun is about $10^{-10}$ (25 mag) in the visible and about $10^{-7}$ in the infrared (p. 11).
- **Phase function** (p. 19). The slide writes $\Phi(\alpha) = \dfrac{F(\alpha)}{F(\alpha=0)} = [\sin\alpha + (\pi-\alpha)\cos\alpha]/\pi$, plotted against two atmosphere models that fall faster than the Lambert curve up to about 110°. A planet with rings follows a very different curve.
- **Phase angle and phase integral** (pp. 20-21). $i$ is the incidence angle, $\vartheta$ the emergence angle, both from the surface normal. The phase angle $\Phi$ has the planet at the vertex. The drawing on p. 21 shows Mars and Mercury seen from the Earth: an outer planet never shows a large phase angle, an inner one goes through all of them.

  $$q_{\rm ph} = 2\int_0^\pi \frac{F(\Phi)}{F(\Phi=0)}\,\sin\Phi\,d\Phi$$

- **Albedos** (p. 22). Geometric albedo

  $$A_g = \frac{1}{\pi I_{\rm INC}}\int_{\phi=-\pi/2}^{\pi/2}\int_{\vartheta=0}^{\pi} I(\phi,\vartheta,\Phi=0)\cos\phi\,\sin\vartheta\,d\Omega,$$

  the planet against a flat Lambertian disk of the same solid angle. A Lambertian surface looks equally bright from every viewing angle. Bond albedo

  $$A_B = \frac{\int_0^\infty A_{S,\lambda}\,I_{ {\rm INC},\lambda}\,d\lambda}{\int_0^\infty I_{ {\rm INC},\lambda}\,d\lambda}, \qquad A_S = q_{\rm ph}A_g,$$

  where $A_S$ is the spherical albedo at one wavelength, so $A_B$ is $A_S$ weighted by the stellar spectrum.
- **Solar System values** (p. 24). Geometric (visible) and Bond albedo: Mercury 0.138 and 0.119, Venus 0.84 and 0.75, Earth 0.367 and 0.306, Moon 0.113 and 0.123, Mars 0.15 and 0.25, Jupiter 0.52 and 0.343, Saturn 0.47 and 0.342, Uranus 0.51 and 0.290, Neptune 0.41 and 0.31.
- **Contrast against distance** (p. 25). A Jupiter-size planet around a G star at 0.5, 1, 1.5, 2.5, 4 and 8 AU, 0.5 to 2.5 $\mu$m. From about $10^{-7}$ to $10^{-6}$ in the bands at 0.5 AU down to $10^{-10}$ at 8 AU. The model curves change shape with distance as well as level, because the atmosphere changes with temperature.

## Figures from the slides

![exo 2026-11-03 p10 solar system 10pc](../../assets/images/exo_2026-11-03_p10_solar_system_10pc.png)
*The Solar System from 10 pc, reflected and intrinsic flux, $10^{-10}$ in the visible against $10^{-7}$ in the infrared* (p. 10 of lecture_EP_03_11_2026.pdf)

![exo 2026-11-03 p19 phase function](../../assets/images/exo_2026-11-03_p19_phase_function.png)
*Normalised flux against phase angle, two models and the Lambert sphere* (p. 19 of lecture_EP_03_11_2026.pdf)

![exo 2026-11-03 p21 phase angle](../../assets/images/exo_2026-11-03_p21_phase_angle.png)
*Incidence and emergence angles, phase angle, phase integral* (p. 21 of lecture_EP_03_11_2026.pdf)

![exo 2026-11-03 p22 albedo definitions](../../assets/images/exo_2026-11-03_p22_albedo_definitions.png)
*Geometric and Bond albedo* (p. 22 of lecture_EP_03_11_2026.pdf)

---

## Wikipedia definitions

- **Geometric albedo**. Ratio of a body's brightness at zero phase angle to that of an idealised flat, fully reflecting, diffusely scattering disk of the same cross-section. ([Wikipedia](https://en.wikipedia.org/wiki/Geometric_albedo))
- **Bond albedo**. Fraction of the total power of incident electromagnetic radiation that a body scatters back into space, over all wavelengths and phase angles. ([Wikipedia](https://en.wikipedia.org/wiki/Bond_albedo))
- **Phase angle**. The angle between the light incident on an observed object and the light reflected from it, star to object to observer. ([Wikipedia](https://en.wikipedia.org/wiki/Phase_angle_(astronomy)))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-03 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_EP_03_11_2026.pdf, slides 10, 11, 19, 20, 22, 24, 25
- [[Direct imaging limits, angular resolution, contrast and the old and young planet regimes]]
- [[Phase curves, occultations and grazing transits]]