---
layout: "default"
title: "Planetary atmospheric escape and evolution"
---
planetary atmospheres are not static relics of formation. Mercury has only a collisionless exosphere, Venus holds a ~92 bar $\mathrm{CO_2}$ atmosphere, Earth has 1 bar of $\mathrm{N_2}$ and biologically maintained $\mathrm{O_2}$, and Mars has a thin ~0.006 bar $\mathrm{CO_2}$ envelope. the outcome depends on gravity, upper-atmosphere temperature, molecular mass, surface chemistry, irradiation, and magnetic/plasma interactions.

Source 2026: [[2026_Earth_atmosphere]] (Deck 2 slides 7-18) / notes sec. 3. Related problems: [[2026_Earth_atmosphere_problems]] (Problems 4, 5, 6, 8).

## dry air composition and partial pressure

near Earth's surface, dry air is approximately 78% $\mathrm{N_2}$, 21% $\mathrm{O_2}$ (maintained against chemical sinks by oxygenic photosynthesis), 0.93% Ar (mostly radiogenic $^{40}\mathrm{Ar}$ from $^{40}\mathrm{K}$ decay), and a few $10^{-4}$ $\mathrm{CO_2}$ by volume. water vapour is excluded from dry air because it varies from trace amounts in cold air to a few per cent in warm humid air.

the partial pressure of species $i$ with volume mixing ratio $x_i$ is $P_i = x_i P$, and its vertical column scales roughly as $P_i / g$. composition must always be read alongside total pressure.

## 1. thermal (Jeans) escape

in thermal equilibrium at temperature $T$, molecular speeds follow the Maxwell-Boltzmann distribution:

$$f(v) = 4\pi \left(\frac{m}{2\pi k_B T}\right)^{3/2} v^2 \exp\!\left(-\frac{m v^2}{2 k_B T}\right)$$

with root-mean-square speed from equipartition ($\frac{1}{2}m\langle v^2\rangle = \frac{3}{2}k_B T$):

$$v_{\rm rms} = \sqrt{\frac{3 k_B T}{m}}$$

comparing against planetary escape speed $v_{\rm esc} = \sqrt{2GM/R}$ (for Earth, $v_{\rm esc} \approx 11.2\ \mathrm{km\,s^{-1}}$), the rule of thumb for long-term retention over Gyr timescales is:

$$\boxed{\, v_{\rm rms} \lesssim 0.2\, v_{\rm esc} \,}$$

for Earth, $0.2\,v_{\rm esc} = 2.24\ \mathrm{km\,s^{-1}}$. at surface temperature $T = 288\ \mathrm{K}$:
- $v_{\rm rms}(\mathrm{N_2}) \approx 0.51\ \mathrm{km\,s^{-1}}$ and $v_{\rm rms}(\mathrm{O_2}) \approx 0.47\ \mathrm{km\,s^{-1}}$: far below threshold, retained efficiently.
- $v_{\rm rms}(\mathrm{H_2}) \approx 1.9\ \mathrm{km\,s^{-1}}$: $\sqrt{28/2} = \sqrt{14} \approx 3.7\times$ faster than $\mathrm{N_2}$, already close to the threshold.

why Earth lost its $\mathrm{H_2}$: thermal escape happens near the **exobase** (where the mean free path becomes comparable to the scale height $H$, so upward-moving particles escape without colliding). near Earth's exobase, $T \sim 1000\ \mathrm{K}$, raising $v_{\rm rms}(\mathrm{H_2}) \approx 3.5\ \mathrm{km\,s^{-1}} \approx 1.56 \times (0.2\,v_{\rm esc})$, pushing a large fraction of the Maxwell-Boltzmann tail above $v_{\rm esc}$. hydrogen is also locked chemically into water and crustal minerals.

## 2. chemical sequestration and the Urey reaction

on Earth, most carbon is not in the atmosphere because it is sequestered into rocks via the **carbonate-silicate cycle**:
1. atmospheric $\mathrm{CO_2}$ dissolves in rainwater to form carbonic acid: $\mathrm{CO_2 + H_2O \rightleftharpoons H_2CO_3}$.
2. mildly acidic water weathers exposed calcium/magnesium silicate rocks, carrying dissolved ions to the oceans.
3. carbonate minerals precipitate (or form marine shells) and accumulate as sediment.

the net schematic balance is the **Urey reaction**:

$$\mathrm{CaSiO_3 + CO_2 \longrightarrow CaCO_3 + SiO_2}$$

burial, subduction, metamorphism, and volcanic outgassing eventually return $\mathrm{CO_2}$ to the atmosphere. because warmer climates accelerate rainfall and weathering (removing $\mathrm{CO_2}$ and cooling the planet) while colder climates slow weathering (letting volcanic $\mathrm{CO_2}$ build up), the cycle acts as a long-term negative feedback thermostat. it requires **liquid water** and exposed silicates, so it does not operate on present-day Venus or Mars. tectonic uplift events such as the rise of the Himalayas ($\sim 50\ \mathrm{Myr}$ ago) exposed fresh silicates and helped draw atmospheric $\mathrm{CO_2}$ down from $\sim 2000\ \mathrm{ppm}$ to $< 500\ \mathrm{ppm}$ (Raymo & Ruddiman 1992; Clift 2017).

![obs26 atm-14](../../assets/images/obs26_atm-14.png)
*Urey reaction and Himalayan silicate weathering (Cassata, Observational Astrophysics 2026, slide 14).*

## 3. isotopic tracers: D/H ratio

deuterium ($^2\mathrm{H}$) is twice as heavy as ordinary hydrogen ($^1\mathrm{H}$), so it escapes less easily. preferential loss of $^1\mathrm{H}$ enriches the remaining reservoir in D and raises the D/H ratio. Earth's ocean D/H is enriched above the protosolar value (which the giant planets still approximate) and overlaps carbonaceous asteroids and some comets, while many Oort-cloud comets have substantially higher D/H. D/H is therefore a diagnostic tracer, not a unique proof of a purely cometary origin.

## 4. non-thermal escape, magnetic fields, and the cosmic shoreline

solar EUV/X-ray photons ionize upper atmospheres, and the stellar wind can strip ions through ion pickup and **sputtering**:
- **Earth** has a strong intrinsic magnetic dipole ($0.2$-$0.4\ \mathrm{G}$), forming a magnetosphere that deflects most of the solar wind except near the poles (aurorae).
- **Venus** lacks a strong global dipole, yet retains a massive atmosphere and forms an **induced magnetosphere** in its ionosphere that partially shields deeper layers.
- **Mars** also lacks a global dipole (only localized crustal fields), and with much weaker gravity and a thin atmosphere has suffered substantial solar-wind erosion.

for close-in terrestrial exoplanets around M dwarfs (easy to detect in transit but hit by intense XUV radiation), the empirical **cosmic shoreline** compares high-energy irradiation against $v_{\rm esc}$. above the shoreline, irradiation strips atmospheres; below it, gravity retains them. JWST/MIRI dayside observations of Gl 486b (Weiner Mansfield et al. 2024) rule out a thick Earth- or Venus-like atmosphere, consistent with strong erosion above the shoreline.

## see also

- [[Earth atmosphere for observations]]
- [[Atmospheric layers]]
- [[Greenhouse effect one-layer and multi-layer models]]
- [[Venus and Mars as comparative planetology, atmosphere, volcanism and tectonics]]
- [[2026_Earth_atmosphere]]
- [[2026_Earth_atmosphere_problems]]
