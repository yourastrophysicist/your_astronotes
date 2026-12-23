---
layout: "default"
title: "2026_Earth_atmosphere"
course: Observational Astrophysics
sources:
  - "C:\\Users\\user\\Documents\\Projects\\1st_Semester\\OBSERVATIONAL ASTROPHYSICS\\2026-27\\2. Earth atmosphere.pdf"
  - "C:\\Users\\user\\Documents\\Projects\\1st_Semester\\OBSERVATIONAL ASTROPHYSICS\\2026-27\\Earths atmosphere - lecture notes.pdf"
---
# Earth's Atmosphere - Prof. Paolo Cassata (2026/27)


Direct PDFs: 2. Earth atmosphere.pdf | Earths atmosphere - lecture notes.pdf

*Observational Astrophysics, University of Padova, A.Y. 2026/2027. Combined summary of the 60-slide deck (`2. Earth atmosphere.pdf`) and the 42-page lecture notes (`Earths atmosphere - lecture notes.pdf`, v0.1, 14 Oct 2026). Companion problem set: [[2026_Earth_atmosphere_problems]].*

Index: [[Observational_Astrophysics_MOC]] (Block 2)

---

## 1. Atmospheric structure and its observational role


*Slides 1-2; Notes sec. 1.*

Ground-based observing happens through a dynamic, wavelength-dependent optical element. Schematically, the flux density entering an instrument is

$$F_{\lambda,\mathrm{det}} = F_{\lambda,0}\, T_\lambda(X, t) + F_{\lambda,\mathrm{sky}}(t),$$

where $T_\lambda(X,t)$ is the atmospheric transmission at airmass $X$ and $F_{\lambda,\mathrm{sky}}(t)$ is the additive sky background. This separates two distinct calibration steps:
- **Multiplicative attenuation** (extinction, telluric absorption) removes source photons and requires division by transmission (or a standard-star / model telluric correction).
- **Additive emission** (airglow, thermal emission, scattered moonlight/artificial light) adds photons and requires sky subtraction.
- **Spatial convolution**: refractive-index turbulence broadens the PSF (seeing).

The atmosphere sets spectral access (windows), sensitivity, image quality, calibration procedures, site selection, and instrument design, and in high-energy astronomy (Cherenkov telescopes, extensive air showers) acts as part of the detector.

Related zettels: [[Earth atmosphere for observations]].

---

## 2. Vertical structure of the atmosphere


*Slides 3-6; Notes sec. 2.*

Combining the ideal-gas law with mean molar mass $\mu$ (in $\mathrm{kg\,mol^{-1}}$) and universal gas constant $R = 8.314\ \mathrm{J\,mol^{-1}\,K^{-1}}$,

$$P V = n R T, \quad \rho = \frac{\mu n}{V} \implies P = \frac{\rho R T}{\mu},$$

with hydrostatic equilibrium for a cylinder of cross-section $dA$ and height $dh$,

$$dP = -\rho g\, dh,$$

yields the differential equation

$$\frac{dP}{P} = -\frac{\mu g}{R T}\, dh = -\frac{dh}{H}, \qquad H \equiv \frac{R T}{\mu g} = \frac{k_B T}{\mu_{\rm mol} m_u g}.$$

Assuming isothermal $T$ and constant $\mu, g$ (valid to $\sim 90$ km as a first approximation), integration gives the **barometric (Halley) law**:

$$P(h) = P_0 \exp\!\left(-\frac{h - h_0}{H}\right), \qquad \rho(h) = \rho_0 \exp\!\left(-\frac{h - h_0}{H}\right).$$

For Earth's lower atmosphere ($T \approx 288$ K, $\mu \approx 2.897 \times 10^{-2}\ \mathrm{kg\,mol^{-1}}$, $g \approx 9.81\ \mathrm{m\,s^{-2}}$), $H \approx 8.4$ km ($8.425$ km).

Because $H \propto T$, the atmosphere is thicker at the tropics and thinner at the poles; sloping pressure surfaces drive jet streams. Vertically, temperature gradients define four main layers:
- **Troposphere**: $T$ decreases with height (surface heating + adiabatic expansion of rising air).
- **Stratosphere**: $T$ increases (ozone absorbs solar UV).
- **Mesosphere**: $T$ decreases again (ozone drops, radiative cooling dominates).
- **Thermosphere**: $T$ rises strongly (EUV and X-ray absorption by rarefied gas).

**Stellar occultations as atmospheric probes** (Slide 4; Notes sec. 2): as a planet passes in front of a star, refractive defocusing produces a gradual ingress/egress light curve whose slope yields $H$. Knowing $T$ and $g$, one inverts for mean molar mass:

$$\mu = \frac{R T}{g H}.$$

For Jupiter ($H \approx 23.5$ km, $T \approx 165$ K, $g \approx 24.8\ \mathrm{m\,s^{-2}}$), $\mu \approx 2.35\ \mathrm{g\,mol^{-1}}$ ($\approx 2.35\,m_p$), matching an $\mathrm{H_2}+\mathrm{He}$ mixture. (Note: Slide 4 prints $R = 8.314\ \mathrm{mol/K}$ omitting $\mathrm{J}$; the lecture notes give the correct $\mathrm{J\,mol^{-1}\,K^{-1}}$.)

Related zettels: [[Atmospheric layers]].

---

## 3. Atmospheric composition, retention, and evolution


*Slides 7-18; Notes sec. 3.*

Dry terrestrial air near the surface is $\sim 78\%\ \mathrm{N_2}$, $21\%\ \mathrm{O_2}$ (maintained by photosynthesis), $0.93\%\ \mathrm{Ar}$ (radiogenic $^{40}\mathrm{Ar}$), and a few $10^{-4}\ \mathrm{CO_2}$, with variable $\mathrm{H_2O}$ excluded from the dry-air definition. Partial pressure is $P_i = x_i P$. Venus and Mars are both $\mathrm{CO_2}$-dominated yet differ by four orders of magnitude in surface pressure.

Three main atmospheric loss channels:
1. **Thermal (Jeans) escape**: molecular speeds follow the Maxwell-Boltzmann distribution

   $$f(v) = 4\pi \left(\frac{m}{2\pi k_B T}\right)^{3/2} v^2 \exp\!\left(-\frac{m v^2}{2 k_B T}\right), \qquad v_{\rm rms} = \sqrt{\frac{3 k_B T}{m}}.$$

   Comparing against escape velocity $v_{\rm esc} = \sqrt{2GM/R}$ (for Earth, $v_{\rm esc} \approx 11.2\ \mathrm{km\,s^{-1}}$), the rule of thumb for long-term retention is

   $$v_{\rm rms} \lesssim 0.2\, v_{\rm esc} \approx 2.24\ \mathrm{km\,s^{-1}}.$$

   At $T = 288$ K, $v_{\rm rms}(\mathrm{N_2}) \approx 0.51\ \mathrm{km\,s^{-1}}$, $v_{\rm rms}(\mathrm{O_2}) \approx 0.47\ \mathrm{km\,s^{-1}}$, $v_{\rm rms}(\mathrm{H_2}) \approx 1.9\ \mathrm{km\,s^{-1}}$. Hydrogen is absent today because escape occurs near the **exobase** (where mean free path $\sim H$) at $T \sim 1000$ K, where $v_{\rm rms}(\mathrm{H_2}) \approx 3.5\ \mathrm{km\,s^{-1}} > 0.2\,v_{\rm esc}$ (Slide 12 rounds to $\sim 3\ \mathrm{km\,s^{-1}}$; notes eq. 15 gives $3.5\ \mathrm{km\,s^{-1}}$), plus chemical sequestration into $\mathrm{H_2O}$.
2. **Chemical sequestration (Urey reaction and carbonate-silicate cycle)**: $\mathrm{CO_2}$ dissolves in liquid water ($\mathrm{CO_2 + H_2O \rightleftharpoons H_2CO_3}$), weathers silicates, and precipitates as carbonates:

   $$\mathrm{CaSiO_3 + CO_2 \longrightarrow CaCO_3 + SiO_2}.$$

   Volcanism and metamorphism return $\mathrm{CO_2}$ to the atmosphere, creating a long-term climate thermostat. Requires liquid water (absent on present-day Venus and Mars). Slide 14 highlights the Himalayan uplift ($\sim 50$ Myr ago) exposing fresh silicates and driving $\mathrm{CO_2}$ down from $\sim 2000$ ppm to $< 500$ ppm (Raymo & Ruddiman 1992; Clift 2017).
   ![obs26 atm-14](../../../assets/images/obs26_atm-14.png)
   *Urey reaction and Himalayan uplift silicate weathering (Cassata, Observational Astrophysics 2026, slide 14).*
3. **Non-thermal escape (UV, stellar winds, magnetic fields)**: Earth's strong global magnetic dipole ($0.2$-$0.4$ G) creates a magnetosphere deflecting the solar wind (except near the poles, producing aurorae). Venus and Mars lack strong global dipoles; Venus retains a dense atmosphere and forms an induced magnetosphere, while lower-gravity Mars suffered substantial sputtering erosion. For close-in exoplanets around M dwarfs, the empirical **cosmic shoreline** (irradiation vs $v_{\rm esc}$) predicts strong erosion; JWST/MIRI observations of Gl 486b (Weiner Mansfield et al. 2024) rule out a thick atmosphere.

**Isotopic tracers (D/H)** (Slide 15; Notes sec. 3): lighter H escapes more easily than D, raising D/H in the remaining reservoir. Earth's ocean D/H overlaps carbonaceous asteroids and some comets, while many Oort-cloud comets are more D-enriched, so D/H alone does not uniquely prove a purely cometary origin.

Related zettels: [[Planetary atmospheric escape and evolution]].

---

## 4. Radiative equilibrium and the greenhouse effect


*Slides 19-28; Notes sec. 4.*

Planetary spectra split into reflected starlight (peaking near $0.5\ \mu\mathrm{m}$, scaled by Bond albedo $A$) and thermal blackbody emission (Wien's law $\lambda_{\max} T = 2.898 \times 10^3\ \mu\mathrm{m\,K}$, peaking at $\sim 10\ \mu\mathrm{m}$ for Mercury/Earth and $\sim 100\ \mu\mathrm{m}$ for Pluto).

Balancing absorbed stellar power $L_{\rm abs} = (1-A)\pi R_p^2 F_{\rm inc}$ against global thermal emission $L_{\rm em} = 4\pi R_p^2 \sigma T_{\rm eff}^4$ (with $F_{\rm inc} = \sigma T_\odot^4 (R_\odot/d)^2$) gives the **radiative-equilibrium temperature**:

$$T_{\rm eff} = T_\odot \left(\frac{R_\odot}{2d}\right)^{1/2} (1-A)^{1/4} = \left[\frac{(1-A)F_{\rm inc}}{4\sigma}\right]^{1/4}.$$

For Earth, $F_{\rm inc} = S \approx 1361\ \mathrm{W\,m^{-2}}$ (solar constant). With $A = 0.30$ and $\sigma = 5.67 \times 10^{-8}\ \mathrm{W\,m^{-2}\,K^{-4}}$, $(1-A)S/4 = 238.2\ \mathrm{W\,m^{-2}}$ and $T_{\rm eff} \approx 255$ K ($254.6$ K). If energy is emitted only from the dayside (tidally locked, no redistribution), $T_{\rm day} = 2^{1/4} T_{\rm eff}$.

![obs26 atm-22](../../../assets/images/obs26_atm-22.png)
*Equilibrium temperature expressed via the solar constant $S$ (Cassata, Observational Astrophysics 2026, slide 22).*

**One-layer greenhouse model**: an atmosphere transparent to solar shortwave radiation with infrared absorptivity/emissivity $\varepsilon$ obeys atmospheric balance $\varepsilon \sigma T_s^4 = 2 \varepsilon \sigma T_a^4 \implies T_a = 2^{-1/4} T_s$ and top-of-atmosphere balance $(1-A)S/4 = (1-\varepsilon)\sigma T_s^4 + \varepsilon \sigma T_a^4$, yielding

$$T_s = T_{\rm eff} \left(1 - \frac{\varepsilon}{2}\right)^{-1/4}.$$

- $\varepsilon = 0 \implies T_s = T_{\rm eff}$.
- $\varepsilon = 0.77$ with $T_{\rm eff} = 255$ K gives $T_s \approx 288$ K ($288.0$ K, matching Earth's observed global mean). Note: Slide 24 has a unit typo writing $S = 1361\ \mathrm{kW/m^2}$ and average $\sim 240\ \mathrm{kW/m^2}$ instead of $\mathrm{W/m^2}$; Slides 25-26 use $A = 0.33$, giving $T_s \approx 285$ K and maximum $300$ K, whereas the lecture notes use $A = 0.30$, giving $T_s \approx 288$ K and maximum $303$ K.
- $\varepsilon = 1$ gives the maximum single-layer warming $T_s = 2^{1/4} T_{\rm eff}$ ($\approx 303$ K for Earth, $\approx 274$ K for Venus with $T_{\rm eff} \approx 230$ K).

**Multi-layer greenhouse model**: $N$ opaque IR layers give

$$T_s = (N + 1)^{1/4} T_{\rm eff}.$$

Venus ($T_s \approx 737$ K, $T_{\rm eff} \approx 230$ K) requires $N+1 = (737/230)^4 \approx 105$, i.e. $N \approx 104$ ideal layers. This is a visualization of large IR optical depth, not literal shells; real atmospheres saturate because of spectral windows, convection, pressure/temperature-dependent opacity, and clouds/aerosols. Homonuclear diatomics ($\mathrm{N_2, O_2}$) lack permanent electric dipoles and are IR-inactive, whereas $\mathrm{H_2O, CO_2, CH_4, O_3}$ have strong IR-active rotational-vibrational modes.

Related zettels: [[Greenhouse effect one-layer and multi-layer models]], [[Planet equilibrium temperature from the Bond albedo, and the internal heat that lifts giant planets above it]].

---

## 5. Atmospheric transmission and sky background


*Slides 29-42; Notes sec. 5.*

Along a line of sight at zenith distance $\zeta$ from observatory altitude $z_0$, the plane-parallel attenuation law is

$$I_\lambda(z_0) = I_{\lambda,0} \exp\!\left[-\frac{1}{\cos\zeta}\sum_i \tau_i(\lambda, z_0)\right], \qquad \tau_i(\lambda, z_0) = \int_{z_0}^{\infty} r_i(z)\,\rho_0(z)\,\kappa_i(\lambda)\,dz,$$

with airmass $X \approx \sec\zeta = 1/\sin a$ (adequate away from the horizon). Writing $F_\nu(X) = F_{\nu,0} e^{-\tau_{\nu,0} X}$ in instrumental magnitudes yields the **Bouguer law**:

$$m_{\rm inst} = m_{\rm inst,0} + k_\nu X, \qquad k_\nu = \frac{2.5}{\ln 10}\,\tau_{\nu,0} \approx 1.086\,\tau_{\nu,0}\ \mathrm{[mag/airmass]}.$$

Typical optical extinction coefficients (Slide 32): $k_U \approx 0.60$, $k_B \approx 0.40$, $k_V \approx 0.20$, $k_R \approx 0.10$, $k_I \approx 0.08$ mag/airmass. Long-term La Palma monitoring (Slide 34; Notes fig. 16) shows a Rayleigh lower envelope of $\sim 0.10$-$0.15$ mag/airmass (~10-13% flux loss at zenith) plus variable aerosol spikes (e.g. El Chichon 1984, Mount Pinatubo 1991).

![obs26 atm-31](../../../assets/images/obs26_atm-31.png)
*Worked Bouguer-line example relating slope $k$, vertical optical depth $\tau_{\nu,0}$, and flux loss (Cassata, Observational Astrophysics 2026, slide 31).*

![obs26 atm-32](../../../assets/images/obs26_atm-32.png)
*Wavelength dependence of $k(\lambda)$ and comparison of U- and V-band Bouguer lines (Cassata, Observational Astrophysics 2026, slide 32).*

Physical opacity mechanisms:
- **Discrete absorption**: pure rotational (mm/sub-mm/FIR: $\mathrm{H_2O, O_3, CO, NO}$), rotational-vibrational (IR: $\mathrm{CO_2, H_2O, CH_4, CO, NO}$), electronic molecular (vis/UV), electronic atomic (UV: O, N). Closely spaced lines blend into bands.
- **Scattering**: Rayleigh by molecules ($\sigma_R \propto \lambda^{-4}$, dominates blue); Mie by aerosols/droplets ($\sigma_M \propto \lambda^{-p}$ with $0 \le p \le 1$).

**Windows and altitude**: ground-based windows are optical, NIR/MIR up to $\sim 25\ \mu\mathrm{m}$ ($Y, J, H, K_s, L, M, N, Q$ placed between $\mathrm{H_2O}$ bands), sub-mm/mm ($\lambda > 0.35$ mm, with $\mathrm{O_2}$ at 60 and 118 GHz), and radio. Aircraft ($\sim 12$ km) and polar plateaus access IR/sub-mm; balloons ($30$-$40$ km, $10^{-2}$-$10^{-3}$ of column) access near-UV, hard X-ray, and $\gamma$-ray; space accesses the full spectrum.

**Telluric correction vs sky subtraction** (Slide 40; Notes sec. 5):
1. Telluric absorption ($\mathrm{H_2O, CO_2, O_2}$) is **multiplicative**; divide by a telluric standard star close in time and airmass or fit a synthetic transmission model. Saturated bands ($T \to 0$) cannot be recovered by division.
2. Atmospheric emission (**airglow** and thermal continuum) is **additive**; remove via sky subtraction (nodding, sky fibres, dedicated sky frames).

![obs26 atm-40](../../../assets/images/obs26_atm-40.png)
*Near-infrared spectrum of $\gamma$ Cas separating multiplicative telluric absorption from additive atmospheric emission (Cassata, Observational Astrophysics 2026, slide 40).*

**Precipitable water vapour (PWV)**: depth of condensed vertical water column (mm). More relevant than local relative humidity, which can be high in cold air even with tiny PWV. Mean PWV (Notes Table 2): Chajnantor $< 0.5$ mm, South Pole $< 1.0$ mm (summer), Mauna Kea $2.2$ mm, Paranal $2.3$ mm, La Silla $3.9$ mm, Kitt Peak $7.1$ mm.

**Airglow mechanisms** (Slide 42; Notes sec. 5): daytime photoionization recombination ($\mathrm{[O\,I]}$ 557.7 nm green line), upper-atmosphere chemiluminescence (OH Meinel bands $0.7$-$2.5\ \mu\mathrm{m}$, dominant NIR sky forest), and resonant/atomic emission (Na D 589.0-589.6 nm at $\sim 90$ km, $\mathrm{[O\,I]}$ 630.0 nm red line).

Related zettels: [[Atmospheric extinction]], [[Atmospheric transparency windows]], [[Sky brightness]].

---

## 6. Turbulence, seeing, and adaptive optics


*Slides 43-46; Notes sec. 6.*

The Reynolds number $\mathrm{Re} = U L / \nu$ compares inertial to viscous forces ($\mathrm{Re} > 2000$ triggers turbulence). In air ($U = 1\ \mathrm{m\,s^{-1}}$, $\nu = 1.5 \times 10^{-5}\ \mathrm{m^2\,s^{-1}}$, $L = 15$ m), $\mathrm{Re} = 10^6 \gg 2000$, so turbulence develops readily from wind shear, convection, terrain, and domes.

Refractive-index fluctuations corrugate incoming plane waves. For a telescope of diameter $D$, the diffraction Airy radius is

$$\theta_{\rm Airy} = 1.22\frac{\lambda}{D}.$$

For Kolmogorov turbulence with coherence length (Fried parameter) $r_0$, when $D \gg r_0$ the long-exposure seeing FWHM is

$$\theta_{\rm seeing} \approx 0.98\frac{\lambda}{r_0}, \qquad r_0 \propto \lambda^{6/5}, \qquad \theta_{\rm seeing} \propto \lambda^{-1/5}.$$

At $\lambda = 500$ nm, $r_0 = 0.10$ m gives $\theta_{\rm seeing} \approx 1.0''$ ($1.01''$). An 8 m telescope at 500 nm has $\theta_{\rm Airy} \approx 0.016''$, so $0.8''$ seeing is $\sim 50\times$ broader than the diffraction scale.

**Adaptive optics (AO)** measures wavefront distortions in real time using a bright natural or laser guide star and wavefront sensor, and applies the opposite phase with a deformable mirror. AO recovers near-diffraction-limited resolution (especially in NIR), but does not remove absorption, clouds, telluric lines, or sky background.

Related zettels: [[Atmospheric seeing]], [[Atmospheric scintillation]], [[Adaptive optics overview]].

---

## 7. Observatory sites and observing strategy


*Slides 47-60; Notes sec. 7.*

Key requirements for premier sites:
1. **Low cloud cover and dry atmosphere**: high summits above a persistent **temperature inversion layer** trap marine moisture and clouds below. The Atacama Desert (San Pedro de Atacama: $\sim 42$ mm/yr rain vs Asiago $\sim 818$ mm/yr) combines four mechanisms: cold Humboldt Current stabilizing the marine boundary layer, subtropical subsidence, Andes rain shadow, and high elevation ($2000$-$5100$ m).
2. **High sky transparency**: low aerosol/dust load, long sightlines through clean free air (e.g. Paranal to Volcan Llullaillaco 188 km).
3. **Dark sky**: natural sky backgrounds (airglow, zodiacal light, unresolved stars/galaxies, moonlight, IR thermal emission) remain even with zero artificial light. World artificial sky brightness maps (Falchi et al. 2016) show no location in the Mediterranean is $> 100$ km from artificial light sources, whereas northern Chile combines dark skies, dry air, and high terrain (housing VLT, ALMA, Gemini-S, Magellan, Rubin/LSST, GMT, ELT).

![obs26 atm-59](../../../assets/images/obs26_atm-59.png)
*Comparison of artificial night-time light in the Mediterranean and northern Chile (Cassata, Observational Astrophysics 2026, slide 59).*

A practical site-testing programme measures clear/photometric fractions, PWV/humidity/dust, seeing + vertical profile + $\tau_0$ + $\theta_0$, wind, extinction and colour dependence, sky brightness, and seismic/logistical constraints.

Related zettels: [[Astronomical site selection]].

---

## What changed vs 2025 deck


Comparing the 2026 deck (60 slides) against the 2025 deck (55 slides):
- **New slide 14**: Himalayan uplift ($\sim 50$ Myr ago) and silicate weathering via the Urey reaction reducing $\mathrm{CO_2}$ from 2000 ppm to $< 500$ ppm (Raymo & Ruddiman 1992; Clift 2017).
- **New slide 22**: explicit derivation of $T_{\rm eff} = [(1-A)S/(4\sigma)]^{1/4}$ from the solar constant $S = 1361\ \mathrm{W\,m^{-2}}$.
- **New slides 30, 31, 32**: full derivation of the Bouguer law $m_{\rm inst} = m_{\rm inst,0} + k_\nu X$ with $k_\nu = (2.5/\ln 10)\,\tau_{\nu,0} \approx 1.086\,\tau_{\nu,0}$, a worked two-airmass numerical example ($k \approx 0.16$), and a table/plot of $k(\lambda)$ across $UBVRI$ bands.
- **New slide 40**: explicit contrast on the $\gamma$-Cas NIR spectrum between multiplicative telluric absorption removal and additive atmospheric emission subtraction.
- **Merged slide 59**: combines 2025 slides 53 (Mediterranean) and 54 (South America) into one English-language light-pollution comparison slide (and slide 58 adds the Falchi+16 citation).
- **Minor updates**: slide 3 clarifies $\mu$ as "mean molar mass = average mass per mole" (was "average mass per particle"); slide 24 updates $S$ from 1366 to 1361 (retaining a `kW/m^2` unit typo); slide 47 changes "$\mathrm{H_2O}$ is preserved in the atmosphere" to "$\mathrm{H_2O}$ is trapped in the lower atmosphere"; slide 52 translates "corrente di humboldt" to "Humboldt current".
- **New companion materials**: a 42-page LaTeX lecture-notes chapter (`Earths atmosphere - lecture notes.pdf`) and a 21-problem set with official solutions ([[2026_Earth_atmosphere_problems]]).

## Linked References


- [[Observational_Astrophysics_MOC]]
- [[2026_Earth_atmosphere_problems]]
- [[Earth atmosphere for observations]]
- [[Atmospheric layers]]
- [[Atmospheric transparency windows]]
- [[Atmospheric extinction]]
- [[Atmospheric scintillation]]
- [[Atmospheric seeing]]
- [[Sky brightness]]
- [[Adaptive optics overview]]
- [[Planetary atmospheric escape and evolution]]
- [[Greenhouse effect one-layer and multi-layer models]]
- [[Astronomical site selection]]
