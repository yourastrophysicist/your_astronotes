---
title: "Vega zero points, from a magnitude to a physical flux and a photon rate"
type: zettel
created: 2026-10-13
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - photometry
  - magnitudes
  - zero-point
  - Vega
  - colour-index
---

# Vega zero points, from a magnitude to a physical flux and a photon rate

> *The Pogson law only gives differences. The constants are fixed by the convention that an A0 V star like Vega has zero colour in every pair of bands, and from there each magnitude has a flux and a number of photons.*

---

## The constant in the colour index
For one star observed at two wavelengths $\lambda_1 < \lambda_2$,

$$m_{\lambda_1} - m_{\lambda_2} = -2.5\log_{10}\frac{F_{\lambda_1}}{F_{\lambda_2}} + c_{\lambda_1\lambda_2}.$$

- The constant is a **definition**. It is chosen so that stars of spectral type A0 V, like Vega, have

  $$U-B = B-V = V-R = R-I = \dots = 0 .$$

- A colour does not depend on the radius of the star, and it does not depend on the distance if there is no interstellar absorption.
- Zero colour does not mean equal fluxes. Vega emits more in B than in V, the constants absorb the difference.

## Flux of a star of magnitude zero
Values of slide 25 (unchanged from last year), flux density above the atmosphere.

| band | $\lambda$ (Å) | $F_\lambda$ at $m = 0$ (erg cm$^{-2}$ s$^{-1}$ Å$^{-1}$) | photons cm$^{-2}$ s$^{-1}$ Å$^{-1}$ at $m = 0$ |
| :--- | :--- | :--- | :--- |
| U | 3700 | $4.4\times10^{-9}$ | 810 |
| B | 4450 | $7.2\times10^{-9}$ | 1600 |
| V | 5556 | $3.44\times10^{-9}$ | 1080 |

For any magnitude,

$$F_\lambda(m) = F_\lambda(0)\,10^{-0.4\,m}, \qquad N_{\rm ph}(m) = N_{\rm ph}(0)\,10^{-0.4\,m}, \qquad N_{\rm ph} = \frac{F_\lambda\,\lambda}{hc},$$

with $hc = 1.986\times10^{-8}$ erg Å.

## Why Piotto calls these relations extremely important
The CCD gives ADU. The gain turns them into electrons and the quantum efficiency into photons. The photon zero point then links that number to a magnitude and to a flux in physical units. It is also the relation used to plan an exposure.

## Worked example
A star with $V = 12$ on a telescope of 1.82 m, filter width about 890 Å.

$$N_{\rm ph} \simeq 1000 \times 10^{-4.8} = 1.6\times10^{-2}\ \mathrm{cm^{-2}\,s^{-1}\,\text{Å}^{-1}}, \qquad A = \pi\,(91\ \mathrm{cm})^{2} = 2.6\times10^{4}\ \mathrm{cm^{2}},$$

$$\dot N \simeq 1.6\times10^{-2}\times 2.6\times10^{4}\times 890 \approx 3.7\times10^{5}\ \mathrm{photons\ s^{-1}}$$

above the atmosphere and before the losses of mirrors, filter and detector.

## Check of the numbers
$4.4\times10^{-9}\times3700/1.986\times10^{-8} = 820$ for U and $7.2\times10^{-9}\times4450/1.986\times10^{-8} = 1610$ for B, in agreement with the slide. For V the same formula gives 960, and the slide gives 1080.

---

## Wikipedia definitions

- **Zero point (photometry)**. The magnitude of an object that produces one count per second on the detector, used to calibrate a system to a standard magnitude system. ([Wikipedia](https://en.wikipedia.org/wiki/Zero_point_(photometry)))
- **Color index**. A numerical expression that determines the colour of an object, the difference of its magnitudes in two bands. ([Wikipedia](https://en.wikipedia.org/wiki/Color_index))
- **Vega**. The brightest star of Lyra, of spectral type A0 V, used as the reference of the photometric scale. ([Wikipedia](https://en.wikipedia.org/wiki/Vega))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slides 24 to 25
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[Pogson magnitudes and flux relation]]
- [[Magnitudes and photometric systems]]
- [[Filter systems and bandpasses]]
- [[Photometric standard stars]]
- [[Flux calibration]]
- [[Operational definition of magnitude, the chain of mirrors, filter, detector and atmosphere]]
- [[Poisson error of a CCD count, converting ADU to electrons before taking the square root]]
- **Verify**: the table is on slide 25 of this year's deck, the numbers were not read aloud. The slide is not self consistent in V, and this year's deck repeats it unchanged. It also writes $S(V) = 10^{-0.4(V+21.08)}$, which gives $3.7\times10^{-9}$ and not $3.44\times10^{-9}$, and neither gives 1080 photons. Modern values for V are near $3.6\times10^{-9}$ and 1000 photons. The transcript says "u equals 0, v equals 0, v equals 0" for U, B, V. The worked example is mine.
