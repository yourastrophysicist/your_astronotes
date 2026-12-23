---
layout: "default"
title: "Greenhouse effect one-layer and multi-layer models"
---
an airless planet in radiative equilibrium with its star has an effective temperature $T_{\rm eff}$ set by its Bond albedo and orbital distance. an atmosphere that lets incoming shortwave starlight reach the ground while absorbing outgoing thermal infrared radiation warms the surface above $T_{\rm eff}$. the one-layer and multi-layer models capture the basic physics and show where idealized grey radiative models break down.

Source 2026: [[2026_Earth_atmosphere]] (Deck 2 slides 19-28) / notes sec. 4. Related problems: [[2026_Earth_atmosphere_problems]] (Problems 9, 10, 11).

## radiative-equilibrium temperature

a planet of radius $R_p$ at distance $d$ from the Sun (radius $R_\odot$, temperature $T_\odot$) intercepts incident flux $F_{\rm inc} = \sigma T_\odot^4 (R_\odot/d)^2$ over its projected disk $\pi R_p^2$ and reflects a fraction $A$ (Bond albedo). balancing absorbed power $L_{\rm abs} = (1-A)\pi R_p^2 F_{\rm inc}$ against global thermal emission $L_{\rm em} = 4\pi R_p^2 \sigma T_{\rm eff}^4$ cancels $R_p$:

$$T_{\rm eff} = T_\odot \left(\frac{R_\odot}{2d}\right)^{1/2} (1 - A)^{1/4} = \left[\frac{(1 - A) F_{\rm inc}}{4\sigma}\right]^{1/4}$$

at Earth's orbit, $F_{\rm inc} = S \approx 1361\ \mathrm{W\,m^{-2}}$ (the solar constant). with $A = 0.30$ and $\sigma = 5.67 \times 10^{-8}\ \mathrm{W\,m^{-2}\,K^{-4}}$:
- globally averaged absorbed flux: $(1-A)S/4 = 238.2\ \mathrm{W\,m^{-2}}$,
- equilibrium temperature: $T_{\rm eff} = 254.6\ \mathrm{K} \approx 255\ \mathrm{K}$.

for a tidally locked airless planet emitting only from its dayside ($2\pi R_p^2$ instead of $4\pi R_p^2$), $T_{\rm day} = 2^{1/4} T_{\rm eff}$.

![obs26 atm-22](../../assets/images/obs26_atm-22.png)
*Planetary radiative-equilibrium temperature in terms of the solar constant $S$ (Cassata, Observational Astrophysics 2026, slide 22).*

| body | Bond albedo $A$ | $T_{\rm eff}$ [K] | representative observed $T$ [K] |
|---|---|---|---|
| Mercury | 0.12 | 440 | 440 mean (huge day-night range) |
| Venus | 0.77 | 230 | 737 at surface (extreme greenhouse) |
| Earth | 0.30 | 255 | 288 global-mean surface (+33 K greenhouse) |
| Mars | 0.25 | 210 | 210 global mean (weak greenhouse) |
| Jupiter | 0.50 | 110 | 125 near cloud tops (internal heat) |

## the one-layer greenhouse model

model the atmosphere as a single thin layer at temperature $T_a$ that is completely transparent to incoming solar shortwave light and has infrared absorptivity (and, by Kirchhoff's law in LTE, emissivity) $\varepsilon$.

1. **atmospheric energy balance** (the layer absorbs $\varepsilon \sigma T_s^4$ from the surface and radiates $\varepsilon \sigma T_a^4$ both upward and downward):

   $$\varepsilon \sigma T_s^4 = 2 \varepsilon \sigma T_a^4 \implies T_a^4 = \frac{T_s^4}{2}, \qquad T_a = 2^{-1/4} T_s$$

2. **top-of-atmosphere energy balance** (absorbed solar flux equals transmitted surface emission plus upward atmospheric emission):

   $$\frac{(1 - A)S}{4} = (1 - \varepsilon)\sigma T_s^4 + \varepsilon \sigma T_a^4 = \sigma T_s^4 \left(1 - \frac{\varepsilon}{2}\right)$$

solving for the surface temperature $T_s$:

$$\boxed{\, T_s = \left[\frac{(1 - A)S}{4\sigma(1 - \varepsilon/2)}\right]^{1/4} = T_{\rm eff}\left(1 - \frac{\varepsilon}{2}\right)^{-1/4} \,}$$

limiting cases for Earth ($T_{\rm eff} = 255\ \mathrm{K}$):
- $\varepsilon = 0$ (IR-transparent): $T_s = T_{\rm eff} = 255\ \mathrm{K}$.
- $\varepsilon = 0.77$ (calibrated effective grey parameter for Earth): $T_s = 288.0\ \mathrm{K} \approx 288\ \mathrm{K}$, matching the observed global mean.
- $\varepsilon = 1$ (completely opaque single layer): $T_{s,\max} = 2^{1/4} T_{\rm eff} = 303.2\ \mathrm{K} \approx 303\ \mathrm{K}$.

(note: slides 25-26 use $A = 0.33$, giving $285\ \mathrm{K}$ and $300\ \mathrm{K}$, whereas the 2026 lecture notes and problem set use $A = 0.30$, giving $288\ \mathrm{K}$ and $303\ \mathrm{K}$; slide 24 also contains a unit typo printing `kW/m^2` instead of `W/m^2`.)

microscopic origin: homonuclear diatomics ($\mathrm{N_2, O_2}$) have no permanent electric dipole and are IR-inactive, whereas $\mathrm{H_2O, CO_2, CH_4, O_3}$ possess IR-active rotational-vibrational transitions that absorb outgoing $\sim 10\ \mu\mathrm{m}$ thermal radiation. because their absorption bands overlap and species interact via humidity and clouds, assigning fixed percentages (such as 70% $\mathrm{H_2O}$ / 30% $\mathrm{CO_2}$) is only a rough diagnostic, not a unique partition.

## why Venus breaks the one-layer model: multi-layer extension

for Venus ($T_{\rm eff} \approx 230\ \mathrm{K}$), even an opaque one-layer model ($\varepsilon = 1$) reaches only $2^{1/4} \times 230 = 273.5\ \mathrm{K} \approx 274\ \mathrm{K}$, nowhere near the observed $737\ \mathrm{K}$.

stacking $N$ idealized shortwave-transparent, IR-opaque radiative layers gives:

$$\boxed{\, T_s = (N + 1)^{1/4} T_{\rm eff} \,}$$

for Venus, $N + 1 = (737/230)^4 = 105.4 \implies N \approx 104$ layers. physically, adding IR optical depth pushes the effective radiating level higher into colder gas, forcing the surface below to warm so the planet still radiates the absorbed solar power.

limitations of the $N$-layer formula: it grows without bound as $N \to \infty$, which is unphysical. real atmospheres saturate because of **convection** (which takes over when the radiative lapse rate becomes unstable), **spectral windows** (non-grey opacity), pressure/temperature-dependent line broadening, and **clouds/aerosols** (which both reflect shortwave light, an anti-greenhouse cooling effect, and absorb/emit longwave IR).

## see also

- [[Planet equilibrium temperature from the Bond albedo, and the internal heat that lifts giant planets above it]]
- [[Planetary atmospheric escape and evolution]]
- [[Atmospheric transparency windows]]
- [[Earth atmosphere for observations]]
- [[2026_Earth_atmosphere]]
- [[2026_Earth_atmosphere_problems]]
