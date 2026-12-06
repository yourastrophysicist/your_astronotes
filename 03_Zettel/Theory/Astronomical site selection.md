---
layout: "default"
title: "Astronomical site selection"
---
no single metric defines the best observatory site for every wavelength. optical/NIR imaging, thermal-IR, submillimetre, and radio facilities weight cloud cover, precipitable water vapour (PWV), seeing, aerosols, and sky darkness differently. premier sites combine favourable large-scale meteorology, altitude, and isolation from artificial light.

Source 2026: [[2026_Earth_atmosphere]] (Deck 2 slides 47-60) / notes sec. 7. Related problems: [[2026_Earth_atmosphere_problems]] (Problems 16, 21).

## 1. low cloud cover, inversion layers, and dry air

high altitude reduces the integrated airmass and water column, but local meteorology is decisive. on isolated coastal or oceanic mountains (Mauna Kea, La Palma, Paranal), a persistent **temperature inversion layer** creates a statically stable warm cap above cooler marine air, trapping low clouds and moisture below the summit so the telescope sits in dry free atmosphere.

for IR and sub-mm astronomy, the controlling metric is **precipitable water vapour (PWV)**, the depth of liquid water obtained if all water vapour in the vertical column were condensed (in mm). local relative humidity at ground level is not a substitute for PWV: very cold air has low saturation vapour pressure and can have high relative humidity even with a tiny total water column.

| site | altitude [m] | mean PWV [mm] |
|---|---|---|
| Chajnantor (ALMA, Chile) | 5100 | $< 0.5$ |
| South Pole (Antarctica) | 3000 | $< 1.0$ (summer) |
| Kardung La (India) | 5200 | 1.5 |
| Mauna Kea (Hawaii) | 4200 | 2.2 |
| Cerro Paranal (VLT, Chile) | 2660 | 2.3 |
| La Silla (Chile) | 2440 | 3.9 |
| Kitt Peak (Arizona) | 2130 | 7.1 |

## why the Atacama Desert is exceptionally dry

northern Chile hosts a large fraction of the world's premier optical/IR and sub-mm facilities (VLT, ALMA, Gemini-S, Magellan, Rubin/LSST, GMT, ELT) because four mechanisms reinforce each other:
1. the cold **Humboldt Current** stabilizes the Pacific marine boundary layer and suppresses evaporation and convection;
2. **subtropical subsidence** brings dry descending air;
3. the **Andes rain shadow** blocks moist air arriving from the east;
4. **high elevation** ($2000$-$5100$ m) places summits above most of the remaining water vapour.

climatic contrast: San Pedro de Atacama receives $\sim 42$ mm of annual precipitation, compared with $\sim 818$ mm at Asiago. however, different Chilean sites serve different science: VLT and GMT at $\sim 2500$-$3000$ m optimize optical/IR seeing and dark skies, whereas ALMA at $5100$ m on Chajnantor sacrifices oxygen availability and logistical ease for $< 0.5$ mm PWV.

## 2. sky transparency and low aerosols

altitude alone does not guarantee low extinction if a peak sits above a dusty or polluted plain. clean free-air sightlines minimize Mie aerosol scattering (which varies strongly with dust, smoke, and volcanic eruptions like Pinatubo 1991). at Cerro Paranal, horizontal visibility regularly reaches Volcan Llullaillaco $188$ km away.

## 3. dark sky and artificial light pollution

artificial light is scattered back into the telescope beam by air molecules and aerosols. the world atlas of artificial night-sky brightness (Falchi et al. 2016) shows that in the Mediterranean region no location lies more than $100$ km from artificial light sources, whereas northern Chile remains exceptionally dark.

![obs26_atm-59.png](../../assets/images/obs26_atm-59.png)
*Artificial night-time light in the Mediterranean versus northern Chile (Cassata, Observational Astrophysics 2026, slide 59).*

even with zero artificial light, the sky is not black: natural airglow, zodiacal light, unresolved stars and galaxies, scattered moonlight, and thermal IR emission remain and vary with wavelength, direction, and time. satellite light-pollution maps are a screening tool, not a replacement for calibrated ground-based sky monitoring.

## practical site-testing programme

before committing to a site, multi-year on-site measurements are required for:
- clear-sky and photometric-night fractions (with seasonal statistics),
- PWV, relative humidity, frost risk, precipitation, and airborne dust,
- integrated seeing, vertical turbulence profile ($C_n^2$), coherence time $\tau_0$, and isoplanatic angle $\theta_0$,
- wind-speed and direction distributions (including gusts),
- optical extinction and its colour dependence,
- optical/IR sky brightness and artificial lighting spectra,
- seismic, environmental, oxygen/safety, and logistical constraints.

## see also

- [[Earth atmosphere for observations]]
- [[Atmospheric layers]]
- [[Atmospheric transparency windows]]
- [[Atmospheric extinction]]
- [[Atmospheric seeing]]
- [[Sky brightness]]
- [[2026_Earth_atmosphere]]
- [[2026_Earth_atmosphere_problems]]
