---
layout: "default"
title: "Atmospheric layers"
---
the Earth's atmosphere is a vertical stack of layers with very different physical properties. each one matters differently for astronomy.

Source 2026: [[2026_Earth_atmosphere]] (Deck 2 slides 3-6) / notes sec. 2. Related problems: [[2026_Earth_atmosphere_problems]] (Problems 1, 2, 3, 7).

## the layers from the ground up

| layer | altitude | $T$ profile | mass fraction | astronomical role |
|---|---|---|---|---|
| **troposphere** | 0 to 10-15 km | decreases with height | $\sim 80\%$ | most of the seeing, most of the weather, most of the H$_2$O |
| **stratosphere** | 12 to 50 km | increases (ozone heating) | $\sim 19\%$ | ozone layer cuts off UV ($\lambda < 300$ nm) |
| **mesosphere** | 50 to 85 km | decreases | tiny | Na layer at $\sim 90$ km used by laser guide stars |
| **thermosphere** | 85 to 600 km | rises sharply (UV-EUV from Sun) | tiny | aurorae, ionosphere |
| **exosphere** | $> 600$ km | very thin | negligible | escape regime |

## scale height and pressure profile

in hydrostatic equilibrium ($dP = -\rho g\,dh$) with an isothermal ideal gas ($P = \rho R T / \mu$), pressure and density decrease exponentially (barometric or Halley law, valid up to $\sim 90$ km as a first approximation):

$$P(h) = P_0 \exp(-h/H), \qquad \rho(h) = \rho_0 \exp(-h/H), \qquad H = \frac{R T}{\mu g} = \frac{k_B T}{\mu_{\rm mol} m_u g}$$

with Earth's representative lower-atmosphere values $T \approx 288$ K, mean molar mass $\mu \approx 2.897 \times 10^{-2}\ \mathrm{kg\,mol^{-1}}$ ($\mu_{\rm mol} \approx 29$), $R = 8.314\ \mathrm{J\,mol^{-1}\,K^{-1}}$, and $g \approx 9.81\ \mathrm{m\,s^{-2}}$:

$$H \approx 8.4\,\text{km}$$

because $H \propto T$, the atmosphere is thicker at the tropics and thinner at the poles; sloping pressure surfaces drive jet streams.

**planetary occultations**: measuring $H$ from a stellar occultation light curve (dominated by refractive defocusing) and knowing $T, g$ lets one invert $\mu = R T / (g H)$. for Jupiter ($H \approx 23.5$ km, $T \approx 165$ K, $g \approx 24.8\ \mathrm{m\,s^{-2}}$), this gives $\mu \approx 2.35\ \mathrm{g\,mol^{-1}}$ ($\approx 2.35\,m_p$), matching an $\mathrm{H_2}+\mathrm{He}$ mixture.

so for every $\sim 8$ km of altitude, the air pressure (and roughly the column density) drops by $1/e$. doubles the importance of going up:
- sea level (0 m): $P = 1013$ hPa, $X = 1.0$ at zenith.
- Mauna Kea (4200 m): $P \approx 615$ hPa, $X \approx 0.6$ at zenith.
- airborne (12 km): $P \approx 200$ hPa.
- balloon (35 km): $P \approx 5$ hPa.
- space ($> 600$ km): $P \approx 0$.

## the ionosphere

the upper atmosphere ($> 60$ km) contains free electrons produced by solar UV and X-ray ionisation. it reflects radio waves with $\lambda > 30$ m, which is why long-wavelength radio astronomy from the ground requires careful frequency choice (e.g. LOFAR low band at $\sim 30$ MHz works only when the F-layer plasma frequency is below the observing frequency).

the ionosphere also introduces phase delays that distort wide-field radio interferometry, especially at low frequencies. ionospheric calibration is a major part of LOFAR/SKA-Low data reduction.

## why high mountain tops

an observatory at $4200$ m sits above $\sim 40\%$ of the atmosphere by mass and **most of the troposphere's water vapour and turbulence**. the simultaneous gains:
- transparency improves (less H$_2$O in the NIR + sub-mm).
- extinction drops (less Rayleigh + Mie path).
- seeing improves (less turbulent air column).
- sky brightness drops (less airglow scatter).
- thermal sky drops (cooler ambient).

practical pre-2020 list: Mauna Kea ($4200$ m), Cerro Paranal ($2600$ m), Cerro Pachón ($2700$ m), La Palma ($2400$ m), San Pedro Mártir ($2800$ m), Cerro Tololo ($2200$ m). future ELTs: Cerro Armazones ($3000$ m), Maunakea-South.

## see also

- [[Earth atmosphere for observations]]
- [[Atmospheric transparency windows]]
- [[Atmospheric extinction]]
- [[Atmospheric seeing]]
- [[Sky brightness]]
- [[Adaptive optics overview]]
