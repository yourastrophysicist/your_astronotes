---
layout: "default"
title: "2026_Stars_and_stellar_populations"
course: "Observational Astrophysics"
source: "C:\\Users\\user\\Documents\\Projects\\1st_Semester\\OBSERVATIONAL ASTROPHYSICS\\2026-27\\6. Stars and stellar populations.pdf"
---
# Stars and Stellar Evolution (Topic 6, 2026/27)


Direct PDF: 6. Stars and stellar populations.pdf

Lecture 6 of Observational Astrophysics (University of Padova, Prof. Paolo Cassata, A.Y. 2026/27), **109 slides** (deck title: *Stars and stellar evolution, Topic 6*; primary textbook: Karttunen, Oja, Poutanen, Donner, *Fundamental Astronomy*, Chaps. 9, 11, 12, 15, plus slides courtesy Prof. Ortolani on pre-MS/young star indicators).

Index: [[Observational_Astrophysics_MOC]] (Block 6)

---

## What changed vs 2025 deck


The 2026/27 Topic 6 PDF has **109 slides** (compared with 106 slides `obs_stars-001..106` indexed in the 2025/26 MOC) and substantially reorganizes the second half of the deck:

- **Slides 11 to 23 (NEW / expanded)**: dedicated section on **second-order interstellar reddening effects** in broadband filters ($B, V$, HST F435W/F555W), showing why $A_V$ and $E(B-V)$ depend on stellar intrinsic colour/temperature (Schmidt-Kaler 1961; Fitzpatrick 1999; Casagrande & VandenBerg 2014): $R_V = 3.0 + 0.14(B-V)_0 + 0.025 A_V$, or $R_V = 3.0 + 0.2(B-V)_0 + R_1 E(B-V)$ with $R_1 = 0.026 - 0.007(B-V)_0$, producing **roto-translation-stretching** on the HR/CMD instead of a rigid vector shift.
- **Slides 26 to 36 (expanded)**: explicit breakdown of **how to add masses to HR diagrams**, connecting surface gravity $g = GM/R^2$, Voigt line broadening (Gaussian Doppler core + Lorentzian pressure wings), synthetic spectral fitting (Kurucz/ATLAS, MARCS, PHOENIX), mass error propagation ($\sigma_M/M = \sqrt{(\sigma_g/g)^2 + (\sigma_L/L)^2 + (4\sigma_T/T)^2}$, 20 to 40% errors), and a 4-method precision summary table (Eclipsing binaries 1%, Resolved binaries 1 to 10%, HR diagram 5 to 15%, Spectroscopy 20 to 40%).
- **Slides 38 to 68**: includes chondrite/CAI age of the Solar System ($4.567\text{ Gyr}$, Connelley et al. 2012), $t_{\rm MS} \approx 8 \times 10^9 (M/M_\odot)^{-2.5}\text{ yr}$ (and $\tau_{\rm MS} \approx 10^{10} (M/M_\odot)^{-2.5}\text{ yr}$ table), full derivation of the 4 stellar structure equations, interior convection zones ($< 0.5\,M_\odot$, $0.5\text{--}1.5\,M_\odot$, $>1.5\,M_\odot$), pp-chain vs CNO cycle, advanced nuclear burning, and the dynamical/thermal/nuclear timescales table (O5 to M5).
- **Slides 69 to 109 (major expansion on stellar ages)**: separates **old populations** (M5 CMD, isochrones vs tracks, MS turnoff, multiple-population $[\text{Fe/H}]$ caveat from Bellini+10 $\omega$ Cen and Piotto+07 NGC 2808) from **young stellar populations** (slides 74 to 109): Hayashi & Henyey pre-MS tracks, Vogt-Russell theorem breakdown for pre-MS stars, and **seven young-star age indicators**: (1) PMS isochrones & NIR JHK two-color diagram ($E(J-H)/E(H-K) \simeq 1.94$), (2) disk fraction (with Pfalzner et al. 2022 density bias caveat), (3) lithium 6708 Å depletion (Soderblom+13), (4) rotation / gyrochronology (Gallet & Bouvier 2013, Brun & Browning 2017, Ye+24), (5) chromospheric activity $\log R'_{HK}$ (Ye+24, Rocha Pinto+00), (6) asteroseismology ($\delta\nu$ vs $\Delta\nu$, core H abundance $X_c$), and (7) meteorites for the Sun.
- **Note on IMF, SFH, Pop I/II/III**: topics `obs_stars-077..106` from the 2025 MOC (Baade populations I/II/III, Salpeter/Kroupa/Chabrier IMF, SFH $\tau$-models) are **not** in this 2026 Topic 6 PDF (covered in Topic 7 / SPS or kept from 2025 notes).

---

## 1. Spectral Classification and the HR Diagram (Slides 1 to 10)


- **Stars as blackbody approximations (slides 2 to 6)**: Harvard spectral sequence OBAFGKM (Cannon: 250,000 stars, 10 types OBAFGKMRNS in 1922) reflects photospheric temperature $T_{\rm eff}$, not chemical composition: O ($\ge 33\,000\text{ K}$, $\ge 16\,M_\odot$), B ($10\,000\text{--}33\,000\text{ K}$), A ($7500\text{--}10\,000\text{ K}$, peak H I Balmer), F ($6000\text{--}7500\text{ K}$), G ($5200\text{--}6000\text{ K}$), K ($3700\text{--}5200\text{ K}$), M ($\le 3700\text{ K}$, broad TiO molecular bands).
- **Stefan-Boltzmann & color-color diagram (slides 7 to 8)**: $L = 4\pi R^2 \sigma T_{\rm eff}^4 \implies \sigma T_{\rm eff}^4 \equiv L/(4\pi R^2)$. On the $(U-B)$ vs $(B-V)$ diagram, stars form a curved main sequence differing from the blackbody and gray-body loci (especially near A0/Vega due to the Balmer jump).
- **HR diagram (slides 9 to 10)**: $(B-V)$ proxies color temperature $T_c$; absolute magnitude $M_V$ fixes luminosity (and radius). First-order reddening shift: $A_V = R_V E(B-V)$ with $R_V = 3.1$ in the diffuse Milky Way.

Zettels: [[Stellar spectra and spectral classification]], [[HR diagram]], [[Color indices]].

---

## 2. Second-Order Interstellar Reddening Effects (Slides 11 to 25)


- **Why $R_V$ is not strictly constant in broadband photometry (slides 11 to 16)**: $A_V = R_V E(B-V)$ ignores the stellar SED slope inside broad filters ($B, V$, HST F435W/F555W). Blue stars (e.g. A0V) have more flux at the blue edge of a filter where dust extinction is stronger, while red stars (M0V) have more flux at the red edge. Thus **the same dust column produces different $A_V$ and $E(B-V)$ for stars of different temperatures**.
- **Empirical second-order relations (slides 17 to 18; Schmidt-Kaler 1961; Fitzpatrick 1999; Casagrande & VandenBerg 2014)**:

  $$R_V = 3.0 + 0.14(B-V)_0 + 0.025 A_V$$

  Implies a $\sim 5\%$ shift in $R_V$ at fixed $A_V$: from $R_V \simeq 3$ for hot stars with $(B-V)_0 \simeq 0$ to $R_V \simeq 3.2$ for cool stars with $(B-V)_0 \simeq 1.5$.
  Alternative operational form (slide 18):

  $$R_V = 3.0 + 0.2(B-V)_0 + R_1 \cdot E(B-V), \qquad R_1 = 0.026 - 0.007(B-V)_0$$

  Procedure: derive $(B-V)_0$, measure $E(B-V)$ against models, compute $R_V$ (from $R_V \approx 2.94$ for O stars to $3.32$ for M stars), then obtain $A_V = R_V E(B-V)$.
- **Effect on the HR diagram / CMD (slides 19 to 23)**: instead of a rigid translation (first order), broadband reddening causes **roto-translation-stretching** of the cluster sequence (illustrated with Bressan & Ortolani isochrone/CMD tracks).
- **Four stellar groups and constant-radius lines (slides 24 to 25)**: Main Sequence, Supergiants, Giants, White Dwarfs; from $L = 4\pi R^2 \sigma T^4$:

  $$\log R = \frac{\log L}{2} - 2\log T - c$$

![obs26 stars-17](../../../assets/images/obs26_stars-17.png)
*Second-order dependence of $R_V$ on intrinsic color $(B-V)_0$ and extinction $A_V$ in broadband photometry (Topic 6, slide 17).*

![obs26 stars-18](../../../assets/images/obs26_stars-18.png)
*Operational Schmidt-Kaler parameterization $R_V = 3.0 + 0.2(B-V)_0 + R_1 E(B-V)$ and values across spectral types O to M (Topic 6, slide 18).*

![obs26 stars-20](../../../assets/images/obs26_stars-20.png)
*Roto-translation-stretching of the HR diagram / CMD under second-order broadband reddening (Topic 6, slide 20).*

Zettels: [[Second-order interstellar reddening on the HR diagram]], [[Interstellar absorption]], [[HR diagram]].

---

## 3. Measuring Stellar Masses on the HR Diagram (Slides 26 to 36)


- **Spectroscopic mass via surface gravity (slides 28 to 32)**:
  - Hydrostatic equilibrium links gravity $g = GM/R^2$ to atmospheric pressure, which produces Lorentzian pressure broadening in line wings while thermal Doppler broadening gives a Gaussian core, yielding a **Voigt profile** $V(x;\sigma,\gamma) = \int_{-\infty}^{+\infty} G(x';\sigma) L(x-x';\gamma)\,dx'$.
  - Fitting observed spectra against Kurucz/ATLAS, MARCS, and PHOENIX atmospheric grids yields $T_{\rm eff}$, $\log g$, and $[\text{Fe/H}]$.
  - Combining $g = GM/R^2$ with $L = 4\pi R^2 \sigma T_{\rm eff}^4$ gives:

    $$M = \frac{L\,g}{4\pi G \sigma T_{\rm eff}^4}, \qquad \frac{\sigma_M}{M} = \sqrt{\left(\frac{\sigma_g}{g}\right)^2 + \left(\frac{\sigma_L}{L}\right)^2 + \left(4\frac{\sigma_T}{T}\right)^2}$$

    Large uncertainties on $\log g$ ($0.1\text{--}0.3\text{ dex}$) and $T_{\rm eff}^4$ limit spectroscopic masses to **20 to 40% precision**.
- **Binaries and Mass-Luminosity relation (slides 33 to 36)**:
  - Close/eclipsing binaries (Svechnikov & Bessonova 1998; Eker+18) establish the empirical relation $L/L_\odot \approx (M/M_\odot)^{3.5}$.
  - **Four mass measurement methods compared (slides 35 to 36)**:
    1. **Eclipsing binaries** ($q = K_1/K_2$, $i \approx 90^\circ$, $M_{\rm tot} = a^3/P^2$): **1%** (best precision).
    2. **Resolved binaries** ($a^3/P^2 = M_1 + M_2$): **1 to 10%**.
    3. **HR diagram / isochrone fitting**: **5 to 15%** (model-dependent).
    4. **Spectroscopy** ($T_{\rm eff}, \log g, L$): **20 to 40%** (plus microlensing and asteroseismology).

![obs26 stars-35](../../../assets/images/obs26_stars-35.png)
*Summary comparison of stellar mass determination methods and accuracies (Topic 6, slide 35).*

Zettels: [[Stellar mass determination methods]], [[Mass-luminosity relation]], [[Dynamic parallax and eclipsing binaries]].

---

## 4. Main-Sequence Lifetimes and Solar Age (Slides 37 to 42)


- **Age of the Sun (slide 38)**: Pb-isotope dating of Ca-Al-rich inclusions (CAIs) in primitive carbonaceous chondrites gives **$4.567\text{ Gyr}$** (Connelley et al. 2012).
- **Main-sequence lifetime (slides 39 to 42)**: burning $10\%$ of stellar mass at hydrogen-to-helium efficiency $\eta = 0.007$ releases $E_{\rm MS} = 0.1\,M c^2 \times 0.007$, giving:

  $$t_{\rm MS} = \frac{E_{\rm MS}}{L} \approx 8 \times 10^9 \frac{M/M_\odot}{L/L_\odot}\text{ yr} \approx 8 \times 10^9 \left(\frac{M}{M_\odot}\right)^{-2.5}\text{ yr}$$

  (Order-of-magnitude table on slide 42 uses $\tau_{\rm MS} \approx 10^{10} (M/M_\odot)^{-2.5}\text{ yr}$: O5 $25\,M_\odot \to 7\text{ Myr}$, B0 $15\,M_\odot \to 22\text{ Myr}$, A0 $3\,M_\odot \to 1.9\text{ Gyr}$, G0 $1.1\,M_\odot \to 8.7\text{ Gyr}$, M0 $0.5\,M_\odot \to 56\text{ Gyr}$, M8 $0.1\,M_\odot \to 1780\text{ Gyr}$. Every star with $M < 0.7\,M_\odot$ has $\tau_{\rm MS} > 13.5\text{ Gyr}$ and is still on the MS.)

Zettels: [[Stellar evolution timescales]], [[Stellar scaling relations]].

---

## 5. Stellar Structure Equations, Transport, and Fusion (Slides 43 to 54)


- **The four differential equations (slides 43 to 47)**:
  1. **Hydrostatic equilibrium**: $\frac{dp}{dr} = -\frac{G M_r \rho}{r^2}$
  2. **Mass continuity**: $\frac{dM_r}{dr} = 4\pi r^2 \rho$
  3. **Energy conservation**: $\frac{dL_r}{dr} = 4\pi r^2 \rho \epsilon$ ($\epsilon = 0$ outside the core)
  4. **Temperature gradient**: radiative $\frac{dT}{dr} = -\frac{3}{4ac}\frac{\kappa\rho}{T^3}\frac{L_r}{4\pi r^2}$ ($a = 4\sigma/c$) vs convective $\frac{dT}{dr} = \left(1 - \frac{1}{\gamma}\right)\frac{T}{p}\frac{dp}{dr}$; convection sets in whenever the radiative gradient would exceed the adiabatic gradient (Schwarzschild criterion). Conduction is efficient only in degenerate compact stars.
- **Interior structure by mass (slide 48)**:
  - $M < 0.5\,M_\odot$: fully convective.
  - $0.5\,M_\odot < M < 1.5\,M_\odot$: radiative core, convective envelope.
  - $M > 1.5\,M_\odot$: convective core (steep $T$-dependence of CNO), radiative envelope.
- **Energy sources and ZAMS models (slides 49 to 54)**:
  - Minimum mass for core H ignition: $0.08\,M_\odot$. Binding energy per nucleon rises to $^{56}\text{Fe}$; $4p \to {}^4\text{He}$ converts $0.7\%$ of mass ($4.14 \times 10^{-12}\text{ J}$ per He nucleus, $6.4 \times 10^{14}\text{ J/kg}$).
  - **pp-chain** ($M < 1.5\,M_\odot$, $T < 20\times 10^6\text{ K}$, $91\%$ ppI in Sun) vs **CNO cycle** ($M > 1.5\,M_\odot$, $T > 20\times 10^6\text{ K}$, bottleneck $^{14}\text{N}+{}^1\text{H}\to{}^{15}\text{O}+\gamma$).
  - Advanced stages: triple-$\alpha$ ($T > 10^8\text{ K}$), C burning ($T > 5\text{--}8\times 10^8\text{ K}$), O burning ($T > 10^9\text{ K}$), Si burning to $^{56}\text{Ni}\to{}^{56}\text{Fe}$. Elements heavier than Fe form by neutron capture. ZAMS properties table (Table 11.1, $0.5\text{--}30\,M_\odot$, slide 54).

![obs26 stars-48](../../../assets/images/obs26_stars-48.png)
*Convective and radiative zones inside main-sequence stars across the $0.5\,M_\odot$ and $1.5\,M_\odot$ boundaries (Topic 6, slide 48).*

Zettels: [[Stellar structure equations]], [[Main sequence, giants, supergiants, white dwarfs]].

---

## 6. Evolutionary Timescales and Post-MS Evolution (Slides 55 to 68)


- **Three timescales (slides 56 to 57)**:
  - Dynamical: $t_d = \frac{2\pi}{2}\sqrt{\frac{(R/2)^3}{GM}} \approx \sqrt{\frac{R^3}{GM}}$ (variability/hydrostatic response; $5.05\times 10^{-5}\text{ yr}$ for the Sun).
  - Thermal (Kelvin-Helmholtz): $t_t \approx \frac{0.5\,GM^2/R}{L}$ (pre-MS contraction; $3.14\times 10^7\text{ yr}$ for the Sun).
  - Nuclear: $t_n \approx \frac{0.007 \times 0.1 M c^2}{L}$ (MS lifetime; $1.0\times 10^{10}\text{ yr}$ for the Sun).
- **Main sequence bounds & post-MS phases (slides 58 to 68)**:
  - Mass limits: $M_{\rm inf} \approx 0.08\,M_\odot$ (brown dwarfs below), $M_{\rm sup} \approx 120\,M_\odot$ (radiation pressure limit).
  - Post-MS sequence: SGB $\to$ Hayashi line $\to$ RGB $\to$ He flash $\to$ HB $\to$ AGB & thermal pulses (TP-AGB) $\to$ planetary nebula + degenerate CO white dwarf ($M < 8\,M_\odot$, e.g. Sirius B) or core-collapse supernova ($M > 8\,M_\odot$).
  - Solar timeline (slide 65): leaves MS at $\sim 10\text{ Gyr}$, RGB tip / He flash near $12.1\text{--}12.365\text{ Gyr}$, planetary nebula & white dwarf. Evolution slows in shaded HR regions (where stars pile up, e.g. M5 NGC 5904 CMD on slide 66).

![obs26 stars-57](../../../assets/images/obs26_stars-57.png)
*Dynamical, thermal, and nuclear timescales across spectral types O5 to M5 (Topic 6, slide 57).*

Zettels: [[Stellar evolution timescales]], [[Solar evolution and final stages]], [[Main sequence, giants, supergiants, white dwarfs]].

---

## 7. Ages for Old Stellar Populations (Slides 69 to 73)


- **Isochrones and MS Turnoff (slides 70 to 73)**: a coeval cluster CMD (such as M5) traces an **isochrone** constructed by connecting equal-age points across stellar evolutionary tracks of different masses. The **MS turnoff** (MSTO) yields cluster age directly (e.g. NGC 2362, h+$\chi$ Persei, Pleiades, Hyades, M67).
- **Multiple populations & metallicity caveat (slide 73)**: globular clusters such as $\omega$ Centauri (Bellini+10) and NGC 2808 (Piotto+07) host multiple populations with varying $[\text{Fe/H}]$ and helium $Y$, so $[\text{Fe/H}]$ degeneracy must be controlled when fitting turnoff ages.

Zettels: [[Color-magnitude diagrams of clusters]], [[Cluster ages from CMD turnoff]].

---

## 8. Pre-Main Sequence Evolution and Hayashi/Henyey Tracks (Slides 74 to 81)


- **Protostellar contraction (slides 75 to 80)**: an optically thick collapsing cloud reaches hydrostatic equilibrium as a fully convective star on the **Hayashi line** (constant-temperature vertical descent; Hayashi forbidden zone to the right). As central temperature rises and opacity drops, a radiative core forms and stars with $M \gtrsim 0.5\,M_\odot$ turn horizontally onto the **Henyey track** toward the ZAMS (Sippel 2014). Pre-MS contraction times range from $\sim 60\,000\text{ yr}$ (massive stars) to $\sim 50\text{ Myr}$ ($1\,M_\odot$) and $\sim 10^8\text{ yr}$ ($0.1\,M_\odot$).
- **Vogt-Russell theorem and why pre-MS violates it (slide 81)**: for stars in hydrostatic *and* thermal equilibrium (MS), mass and chemical composition uniquely determine stellar structure and HR position. Pre-MS stars are **not** in thermal equilibrium (they contract under gravity and radiate Kelvin-Helmholtz energy without nuclear equilibrium), so their HR position depends on age as well as mass and composition.

![obs26 stars-79](../../../assets/images/obs26_stars-79.png)
*Schematic Hayashi and Henyey pre-main-sequence tracks and the Hayashi forbidden zone (Sippel 2014; Topic 6, slide 79).*

Zettels: [[Pre-main sequence evolution and protostars]].

---

## 9. Age Indicators for Young Stellar Populations (Slides 82 to 109)


Seven methods listed in the summary (slides 82 and 109):

1. **Pre-MS isochrones and NIR JHK two-color diagram (slides 83 to 92)**:
   - Young stars live in dusty star-forming regions, so **near-IR $(J-H)$ vs $(H-K)$** and $K$ vs $(J-K)$ diagrams are preferred over optical CMDs.
   - Fitzpatrick (1999) NIR extinction ratios give the reddening vector slope:

     $$E(J-H) = (0.88 - 0.53)E(B-V), \quad E(H-K) = (0.53 - 0.36)E(B-V) \implies \frac{E(J-H)}{E(H-K)} = \frac{0.33}{0.17} \simeq 1.94$$

   - Separates the **forbidden region**, **permitted reddening band** (reddened MS/giants), and **IR-excess / disks region** (Classical T Tauri stars, Herbig Ae/Be stars). Also compares L and T brown dwarf spectra ($\text{H}_2\text{O}$, $\text{CH}_4$, CO bands, slide 91) and Taurus-Auriga Kenyon-Hartmann photometry (slide 92).
2. **Circumstellar disk fraction (slides 93 to 100)**:
   - Multi-wavelength disk anatomy (slide 93): magnetospheric accretion ($0.03\text{ AU}$), dust inner rim ($0.1\text{--}1\text{ AU}$, NIR excess), planet-forming region ($10\text{ AU}$, mid-IR), outer disk ($100\text{ AU}$, sub-mm/ALMA).
   - ISO $60\,\mu\text{m}$ and Auriga-Taurus $K/L/N$ excess fraction decline with cluster age ("After 10 Myr, no more disks!", slides 94 to 96).
   - **Modern caveat (Pfalzner, Dehghani & Michel 2022, slide 97)**: dense clusters contain more massive stars whose UV photoevaporation destroys disks early; in lower-density environments disks can survive $>5\text{--}10\text{ Myr}$, giving planets longer to form.
   - Lada & Adams JHK model grids (slides 99 to 100) show how $L_D/L_\ast$, inclination, and temperature separate weak-line vs classical T Tauri and Ae/Be stars.
3. **Lithium abundance (slides 101 to 103)**:
   - Li burns via proton capture at $T \sim 2.5 \times 10^6\text{ K}$ ($p + {}^6\text{Li}$, $p + {}^7\text{Li}$) and cannot be replenished.
   - $M < 0.4\text{--}0.5\,M_\odot$ (M dwarfs, nearly fully convective): destroyed in $< 100\text{ Myr}$.
   - Solar-type ($\sim 1\,M_\odot$): slow depletion (base of convective envelope reaches Li-burning $T$).
   - $M > 1.4\,M_\odot$: shallow convective zones preserve Li, so unsuitable as Li chronometers.
   - Empirical Li I $6708\text{ Å}$ EW vs $(V-I)_0$ progression across ONC ($2\text{--}5\text{ Myr}$), $\gamma$ Vel ($10\text{ Myr}$), IC 2391/2602 ($50\text{ Myr}$), Pleiades ($125\text{ Myr}$) (Soderblom et al. 2013, slide 103).
4. **Rotation / Gyrochronology (slides 104 to 105)**:
   - Magnetic braking spins down solar-type stars with age. Large scatter / bimodality at $< 500\text{ Myr}$; useful chronometer for **$>500\text{ Myr}$** (Denissenkov 2010; Gallet & Bouvier 2013; Brun & Browning 2017). Depends on spectral type and metallicity (Ye+24, slide 105).
5. **Chromospheric activity (slides 106 to 107)**:
   - Ca II H&K ($\log R'_{HK}$), $\text{H}\alpha$, Mg II emission decays with age as magnetic heating declines, though with large intrinsic scatter (Ye+24; Rocha Pinto+00 Galactic disk star-formation history showing 3 to 4 formation peaks).
6. **Asteroseismology (slide 108)**:
   - Global oscillation frequencies act as a seismograph of the internal density profile. Plotting small separation $\delta\nu$ against large separation $\Delta\nu$ (at solar metallicity) traces **core hydrogen abundance $X_c$** (age) and mass, though still metallicity-dependent.
7. **Meteorites for the Sun (slide 109)**: Pb-isotope radiometric dating ($4.567\text{ Gyr}$).

![obs26 stars-87](../../../assets/images/obs26_stars-87.png)
*Near-infrared JHK two-color diagram for young stars with Fitzpatrick (1999) reddening vector slope 1.94 and T Tauri / Herbig Ae/Be disk excess zone (Topic 6, slide 87).*

![obs26 stars-103](../../../assets/images/obs26_stars-103.png)
*Empirical Li I 6708 Å equivalent width vs intrinsic color across young clusters from 2 to 125 Myr (Soderblom et al. 2013; Topic 6, slide 103).*

![obs26 stars-108](../../../assets/images/obs26_stars-108.png)
*Asteroseismic delta-nu vs Delta-nu diagram tracing core hydrogen abundance X_c as a stellar age indicator (Topic 6, slide 108).*

Zettels: [[Young star age indicators]], [[Asteroseismology for stellar mass, radius and age, and why the planet age equals the star age]].

---

## Linked References


- [[Observational_Astrophysics_MOC]]
- [[HR diagram]]
- [[Interstellar absorption]]
- [[Second-order interstellar reddening on the HR diagram]]
- [[Stellar mass determination methods]]
- [[Stellar structure equations]]
- [[Stellar evolution timescales]]
- [[Cluster ages from CMD turnoff]]
- [[Pre-main sequence evolution and protostars]]
- [[Young star age indicators]]
