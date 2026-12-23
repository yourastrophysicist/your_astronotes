---
layout: "default"
title: "2026_Radiative_mechanisms_photometry"
course: "Observational Astrophysics"
source: "C:\\Users\\user\\Documents\\Projects\\1st_Semester\\OBSERVATIONAL ASTROPHYSICS\\2026-27\\3. Radiative mechanisms, photometric concepts.pdf"
---
# Photometric Concepts and Radiative Mechanisms (Topic 3, 2026/27)


Direct PDF: 3. Radiative mechanisms, photometric concepts.pdf

Lecture 3 of Observational Astrophysics (University of Padova, Prof. Paolo Cassata, A.Y. 2026/27), 134 slides (material from Karttunen, Oja, Poutanen, Donner, *Fondamenti di astronomia*, ch. 4 and 5). Covers radiation field parameters, atomic transitions and Boltzmann/Saha line excitation, blackbody and greybody radiation, Pogson magnitudes and error propagation, Vega and AB photometric systems, color indices and saturation, distance modulus and bolometric corrections, interstellar extinction, galaxy attenuation and Balmer decrement, stellar and gas-phase metallicity indicators, and transformations between photometric systems.

Index: [[Observational_Astrophysics_MOC]] | Problem set: [[2026_Magnitude_flux_problems]]

---

## 1. Radiation field parameters and inverse-square law (slides 1 to 9)


- **Multi-messenger context (slide 2)**: electromagnetic waves carry most astronomical information; gravitational waves and particles now add multi-messenger channels.
- **Vacuum wavelength-frequency Jacobian (slide 3)**:

  $$\lambda = \frac{c}{\nu}, \qquad d\lambda = -\frac{c}{\nu^2}\,d\nu = -\frac{\lambda^2}{c}\,d\nu$$

- **Specific intensity $I_\nu$ (slides 3 to 4)**: energy $dE_\nu = I_\nu \cos\theta\, d\sigma\, d\nu\, dt\, d\omega$ emitted from surface element $d\sigma$ at angle $\theta$ to normal $\vec{n}$ into solid angle $d\omega$. Units: $\text{erg cm}^{-2}\text{ s}^{-1}\text{ sr}^{-1}\text{ Hz}^{-1}$. Total intensity $I = \int_0^\infty I_\nu\, d\nu$. Conserved along a ray in vacuum ($dI_\nu/ds = 0$), so surface brightness does not depend on distance.
- **Specific flux density $F_\nu$ (slides 5 to 6)**: observable integral over solid angle:

  $$F_\nu = \int_\Omega I_\nu(\phi, \theta)\cos\theta\, d\omega, \qquad F = \int_0^\infty F_\nu\, d\nu$$

  Units: $\text{erg cm}^{-2}\text{ s}^{-1}\text{ Hz}^{-1}$ or Jansky ($1\text{ Jy} = 10^{-23}\text{ erg cm}^{-2}\text{ s}^{-1}\text{ Hz}^{-1}$). For isotropic $I_\nu$, integrating over the full sphere gives $0$, while integrating over the outward hemisphere ($\theta \in [0, \pi/2]$) gives $F_\nu = \pi I_\nu$.
- **Surface brightness (slide 7)**: $\mathrm{SB}_\nu = dF_\nu/d\omega = F_\nu/\Omega$. For an isotropic source viewed perpendicularly, $\mathrm{SB}_\nu = I_\nu$, so $d\mathrm{SB}_\nu/ds = 0$ (distance-independent in Euclidean space).
- **Specific and total luminosity (slide 8)**: for a sphere of radius $R$, $L_\nu = \int_S F_\nu\, dS = 4\pi R^2 F_\nu$ ($\text{erg s}^{-1}\text{ Hz}^{-1}$) and $L = \int_0^\infty L_\nu\, d\nu = 4\pi R^2 F$ ($\text{erg s}^{-1}$).
- **Inverse-square law (slide 9)**: energy conservation outside an isotropic source gives $L = 4\pi r^2 F = \text{const}$, hence $F = L/(4\pi r^2)$.

Zettels: [[Specific intensity flux luminosity]] (slides 1 to 9).

---

## 2. Emission, absorption, and Boltzmann/Saha excitation (slides 10 to 15)


- **Atomic transitions (slides 10 to 12)**: emission line spectra vs continuum spectra; bound-bound (absorption/emission), bound-free (ionization/recombination), and free-free transitions.
- **Hydrogen series (slide 13)**: grouped by lower level ($n=1$ Lyman series, $n=2$ Balmer series in the optical), producing absorption lines on a stellar continuum.
- **Boltzmann and Saha equations (slides 14 to 15)**: Boltzmann governs excitation level populations; Saha governs ionization balance. Their competition produces the peak of Balmer H absorption lines near $T \approx 10^4\text{ K}$ (A0 stars).

Zettels: [[Stellar spectra and spectral classification]] (slides 10 to 15).

---

## 3. Blackbody, greybody, and Stefan-Boltzmann law (slides 16 to 31)


- **Continuum emission mechanisms (slide 16)**: free-free, synchrotron, blackbody.
- **Blackbody and Planck law (slides 17 to 19)**: cavity in thermal equilibrium at temperature $T$ is a perfect absorber and emitter:

  $$B_\lambda(T) = \frac{2hc^2}{\lambda^5}\frac{1}{e^{hc/(k\lambda T)} - 1}, \qquad B_\nu(T) = \frac{2h\nu^3}{c^2}\frac{1}{e^{h\nu/(kT)} - 1}$$

  Same units as specific intensity ($\text{erg cm}^{-2}\text{ s}^{-1}\text{ sr}^{-1}\text{ Å}^{-1}$ or $\text{Hz}^{-1}$). Blackbody curves never intersect: a hotter (bluer) star emits more energy per unit area even at red wavelengths.
- **Wien displacement law (slides 20 to 21)**: $\lambda_{\max} T = \text{const}$ ($2.898 \times 10^{-3}\text{ m K}$). At $T = 10^4\text{ K}$, $\lambda_{\max} = 2900\text{ Å}$ (UV, blocked by Earth's atmosphere); the human body peaks near $10\,\mu\text{m}$.
- **Asymptotic regimes (slides 22 to 25)**:
  - **Rayleigh-Jeans ($h\nu \ll kT$)**: $B_\nu^{\rm RJ}(T) = \frac{2\nu^2}{c^2}kT$, $B_\lambda^{\rm RJ}(T) = \frac{2c}{\lambda^4}kT$.
  - **Wien ($h\nu \gg kT$)**: $B_\nu^{\rm W}(T) = \frac{2h\nu^3}{c^2}e^{-h\nu/(kT)}$, $B_\lambda^{\rm W}(T) = \frac{2hc^2}{\lambda^5}e^{-hc/(\lambda kT)}$.
- **Planck law in photons (slide 26)**: dividing by photon energy $h\nu = hc/\lambda$ changes the wavelength/frequency exponents:

  $$N_\lambda(T) = \frac{2c}{\lambda^4}\frac{1}{e^{hc/(\lambda kT)} - 1}, \qquad N_\nu(T) = \frac{2\nu^2}{c^2}\frac{1}{e^{h\nu/(kT)} - 1}$$

- **Greybody (slide 27)**: $G_\lambda = \epsilon(\lambda) B_\lambda(T)$ with emissivity $\epsilon(\lambda) < 1$. Constant emissivity lowers the curve without shifting the peak; decreasing emissivity $\epsilon_\lambda = \epsilon_0 (\lambda/\lambda_0)^{-\beta}$ shifts the peak to shorter $\lambda$.
- **Stars as blackbodies (slides 28 to 29)**: low-resolution solar continuum is well matched by a $5800\text{ K}$ blackbody (deviations strongest in the UV).
- **Stefan-Boltzmann law (slides 30 to 31)**: integrating $B_\nu(T)$ over frequency gives $B(T) = \frac{ac}{4\pi}T^4$; integrating over the outward hemisphere multiplies by $\pi$ to give emittance $F = \pi B(T) = \sigma T^4$ ($\sigma = 5.67 \times 10^{-5}\text{ erg cm}^{-2}\text{ K}^{-4}\text{ s}^{-1}$). For a spherical star:

  $$L = 4\pi R^2 \sigma T^4$$

Zettels: [[Blackbody radiation and Stefan-Boltzmann]] (slides 16 to 31), [[Planck law Wien Stefan-Boltzmann]] (slides 17 to 31), [[Why hot massive stars dominate luminosity]] (slides 19 to 20, 30 to 31).

---

## 4. Pogson magnitudes, error propagation, and worked problems (slides 32 to 40)


- **Pogson's law (slides 32 to 33)**:

  $$\Delta m(\lambda) = m_1(\lambda) - m_2(\lambda) = -2.5\log_{10}\!\left(\frac{F_1(\lambda)}{F_2(\lambda)}\right), \qquad \frac{F_1}{F_2} = 10^{-0.4(m_1 - m_2)}$$

  Differentiating $m = m_0 - \frac{2.5}{\ln 10}\ln F$ gives the small-variation approximation:

  $$dm = -\frac{2.5}{\ln 10}\frac{dF}{F} \approx -1.086\,\frac{dF}{F}$$

- **Asymmetric error propagation (slide 34)**: valid only for small $\sigma_m$. For $\sigma_m = \pm 0.05\text{ mag}$, $\sigma_F/F \approx \pm 5\%$ is nearly symmetric; for $\sigma_m = \pm 1\text{ mag}$, the exact flux interval is strongly asymmetric ($\sigma_F/F = +150\%$ / $-60\%$, exact $+151.2\%$ / $-60.2\%$).
- **Benchmark table (slide 35)**: $\Delta m = -5, -2, -1, 0.5, 1, 2, 5$ corresponds to $F_1/F_2 = 100, 6.3, 2.512, 0.63, 0.398, 0.158, 0.01$; small steps $\Delta m = \pm 0.05, \pm 0.1, \pm 0.2$ give $\sim 5\%, 10\%, 20\%$ flux shifts.
- **Five magnitude-flux problems (slides 36 to 40, new in 2026)**: (1) one magnitude deeper flux ratio ($m_{\rm lim}: 25 \to 26$), (2) Euclidean distance and volume scaling, (3) stellar mass uncertainty from $\sigma_m = 0.10\text{ mag}$ (linear vs exact), (4) luminosity distance uncertainty from $\sigma_m = 0.10\text{ mag}$, (5) observing-time cost of one magnitude (sky-limited vs source-limited). Full Python-verified solutions are in [[2026_Magnitude_flux_problems]].

Zettels: [[Pogson magnitudes and flux relation]] (slides 32 to 40), [[2026_Magnitude_flux_problems]] (slides 36 to 40).

---

## 5. Operational magnitudes, throughput, Vega and AB systems, and filters (slides 41 to 59)


- **Relative calibration and benchmarks (slides 41 to 42)**: $m(\lambda) = m_0(\lambda) - 2.5\log_{10} F(\lambda)$; Polaris $+2.1$, Sirius/Canopus/Vega $-1.5$ to $0$, naked-eye limit $+6$, Venus $-4.5$, full Moon $-12.5$, Sun $-26.8$. In practice astronomy measures flux ratios relative to standard stars.
- **System throughput convolution (slides 43 to 47)**: combining $n$ mirror reflections $R^n(\lambda)$, detector $\mathrm{QE}(\lambda)$, and filter transmission $S(\lambda)$ into total throughput $T(\lambda)$:

  $$m(\lambda_c) = m_0(\lambda_c) - 2.5\log_{10}\!\left(\frac{\int_{\lambda_1}^{\lambda_2} F(\lambda)\,T(\lambda)\,d\lambda}{\int_{\lambda_1}^{\lambda_2} T(\lambda)\,d\lambda}\right)$$

  Multi-band imaging across filters reconstructs the Spectral Energy Distribution (SED).
- **Johnson UBV and Vega zeropoints (slides 48 to 51)**: mean wavelengths $364\text{ nm}$ ($U$), $442\text{ nm}$ ($B$), $540\text{ nm}$ ($V$). Zero point defined by $\mathrm{ZP} = m_0(\lambda) = m(\lambda) + 2.5\log_{10} F(\lambda) = +2.5\log_{10} F_{\rm Vega}$ for $m \approx 0$ (all negative in 2026). Historical Johnson-Cousins calibration leaves Vega slightly non-zero in individual bands.
- **AB magnitude system (slides 52 to 54)**: constant reference flux density per unit frequency across all bands:

  $$F_\nu^{\rm AB} = 3.631 \times 10^{-20}\text{ erg s}^{-1}\text{ cm}^{-2}\text{ Hz}^{-1} = 3631\text{ Jy}, \qquad \mathrm{ZP}_{\nu,\rm AB} = 2.5\log_{10} F_\nu^{\rm AB} \simeq -48.60$$

  Chosen so $m_V^{\rm AB} \approx m_V^{\rm Vega}$ (corresponds to $3.6 \times 10^{-9}\text{ erg s}^{-1}\text{ cm}^{-2}\text{ Å}^{-1}$ at $5500\text{ Å}$; slide 52 has a missing minus sign in the exponent). Conversion between systems:

  $$m_{\rm AB} - m_{\rm Vega} = 2.5\log_{10}\!\left(\frac{F_{\rm AB}}{F_{\rm Vega}}\right) = \mathrm{ZP}_{\rm AB} - \mathrm{ZP}_{\rm Vega}$$

  | Band | $\lambda_{\rm eff}$ ($\text{Å}$) | $F_{\lambda,\rm Vega}$ ($\text{erg cm}^{-2}\text{ s}^{-1}\text{ Å}^{-1}$) | $\mathrm{ZP}_{\lambda,\rm Vega}$ | $F_{\nu,\rm Vega}$ ($\text{erg cm}^{-2}\text{ s}^{-1}\text{ Hz}^{-1}$) | $\mathrm{ZP}_{\nu,\rm Vega}$ | $m_{\rm AB} - m_{\rm Vega}$ (slide 54, $f_\nu$) |
  |---|---|---|---|---|---|---|
  | $U$ | $3735$ | $4.34 \times 10^{-9}$ | $-20.91$ | $2.02 \times 10^{-20}$ | $-49.23$ | $+0.64$ |
  | $B$ | $4443$ | $6.1 \times 10^{-9}$ | $-20.54$ | $4.02 \times 10^{-20}$ | $-48.49$ | $-0.11$ |
  | $V$ | $5483$ | $3.67 \times 10^{-9}$ | $-21.09$ | $3.68 \times 10^{-20}$ | $-48.58$ | $-0.01$ |
  | $R$ | $6855$ | $1.92 \times 10^{-9}$ | $-21.79$ | $3.01 \times 10^{-20}$ | $-48.80$ | $+0.20$ |
  | $I$ | $8637$ | $9.40 \times 10^{-10}$ | $-22.57$ | $2.34 \times 10^{-20}$ | $-49.08$ | $+0.48$ |

  *(Note: slide 53 updates the $F_{\lambda,\rm AB}$ column to $7.8, 5.51, 3.62, 2.32, 1.46 \times 10^{-9}$, which also reproduces $+0.64, -0.11, -0.01, +0.21, +0.48$, though the printed rightmost column on slide 53 still retains the 2025 values $0.69, -0.14, 0, 0.37, 0.64$.)*
- **NIR extension and atmospheric shaping of filters (slides 55 to 59)**: $\lambda_{\rm eff}$ depends on source SED; NIR filters sit in atmospheric transparency windows; the blue cutoff of the $U$ filter is set purely by atmospheric transmission, and nightly/hourly aerosol variations require repeating $U$-band calibration every night (or multiple times per night, slide 58). Filter shapes vary across systems (HST/NICMOS, WFPC2, Washington, ESO/EIS, Johnson-Cousins-Glass, slide 59).

Zettels: [[Magnitudes and photometric systems]] (slides 41 to 54), [[Filter systems and bandpasses]] (slides 43 to 48, 55 to 59).

---

## 6. Color indices and blackbody color saturation (slides 60 to 68)


- **Definition (slides 60 to 61)**: for $\lambda_1 < \lambda_2$, $c_{\lambda_1\lambda_2} = m_{\lambda_1} - m_{\lambda_2} = c_{0\lambda_1\lambda_2} - 2.5\log_{10}[F(\lambda_1)/F(\lambda_2)]$. Independent of stellar radius and (in transparent space) distance. Zero color for A0 V (Vega-like) stars does not mean equal flux in the two bands.
- **Solar colors (slide 62)**: $U-B = +0.195$, $B-V = +0.65$, $V-R = +0.54$, $R-I = +0.34$, $V-K = +1.486$, $V-I = +0.88$, $J-H = +0.31$, $H-K = +0.06$.
- **Blackbody colors and saturation (slides 63 to 68)**: convolving blackbodies with system throughput maps color to temperature (be careful to match ZP units when integrating!). For **low temperatures ($T \le 15\,000\text{ K}$, Wien regime)**, color follows **Russell's law**:

  $$c_{12} = m(\lambda_1) - m(\lambda_2) \approx A_{12} + \frac{B_{12}}{T}$$

  At high $T$ (entering the **Rayleigh-Jeans regime**), the flux ratio becomes independent of $T$ and colors saturate ($U-B \to -1.28$, $B-V \to -0.45$).

Zettels: [[Color indices]] (slides 60 to 68).

---

## 7. Absolute magnitude, distance modulus, and bolometric correction (slides 69 to 78)


- **Absolute magnitude and distance modulus (slides 69 to 72)**: $M$ is the magnitude at $10\text{ pc}$. From $F(\lambda) = L(\lambda)/(4\pi d^2)$ and Pogson's law:

  $$M(\lambda) = m(\lambda) - 5\log_{10} d + 5, \qquad \mathrm{DM}_\lambda = m_\lambda - M_\lambda = 5\log_{10} d - 5$$

  The subscript $\lambda$ is retained because interstellar absorption varies with wavelength, causing apparent distance moduli to differ across bands if dust is not corrected.
- **Bolometric magnitude (slides 73 to 76)**: $m_{\rm bol} = \text{const} - 2.5\log_{10} F$, $M_{\rm bol} = 4.74 - 2.5\log_{10}(L/L_\odot)$ with $m_{\odot,\rm bol} = -26.83$, $L_\odot = 3.85 \times 10^{33}\text{ erg s}^{-1}$ (note slide 74 prints $\mathrm{DM}(1\text{ AU}) = -31.47$; exact $5\log_{10}(1/206265) - 5 = -31.57$, giving $-26.83 - (-31.57) = +4.74$). Comparing with the Sun:

  $$M_{\rm bol} - M_{\odot,\rm bol} = -2.5\log_{10}\!\left(\frac{R^2 T^4}{R_\odot^2 T_\odot^4}\right)$$

- **Bolometric correction (slides 77 to 78)**: $m_{\rm bol} = m_V + \mathrm{BC}$. Zero for F5 stars (peak in $V$); always negative away from F5, reaching $-4$ for O stars and $-3$ for M stars. Explains why the horizontal branch is not horizontal in $M_V$.

Zettels: [[Distance modulus]] (slides 69 to 72), [[Bolometric correction and effective temperature]] (slides 73 to 78).

---

## 8. Interstellar absorption, radiative transfer, galaxy attenuation, and Balmer decrement (slides 79 to 105)


- **Evidence and dust physics (slides 79 to 84)**: Trumpler (1930) showed distant open clusters have larger luminosity distances than angular distances due to intervening dust. Toward the Galactic Center, $A_V = 30\text{ mag}$ (opaque in $V$, transparent in $K$). Dust forms in giant/supergiant atmospheres (silicates/carbonates with water-ice mantles, micron-scale); blue light is scattered/absorbed preferentially (Barnard 68).
- **Radiative transfer equation (slides 85 to 90)**: with extinction coefficient $\alpha_\nu$ and emission coefficient $j_\nu$ (both including scattering), optical depth $\tau_\nu(s) = \int_{s_0}^s \alpha_\nu(s')\,ds'$, and source function $S_\nu = j_\nu/\alpha_\nu$:

  $$\frac{dI_\nu}{ds} = -\alpha_\nu I_\nu + j_\nu \implies \frac{dI_\nu}{d\tau_\nu} = -I_\nu + S_\nu$$

  $$I_\nu(\tau_\nu) = I_\nu(0)e^{-\tau_\nu} + \int_0^{\tau_\nu} e^{\tau'_\nu - \tau_\nu} S_\nu(\tau'_\nu)\,d\tau'_\nu$$

  In thermal equilibrium ($S_\nu = B_\nu(T)$), $I_\nu(\tau_\nu) = I_\nu(0)e^{-\tau_\nu} + B_\nu(T)(1 - e^{-\tau_\nu}) \to B_\nu(T)$ for $\tau_\nu \gg 1$. For pure extinction ($j_\nu = 0$), $I_\nu = I_\nu(0)e^{-\tau_\nu}$ and $m_\nu = m_{\nu,0} + A_\nu$ with $A_\nu = 1.086\,\tau_\nu$.
- **Extinction curves and color excess (slides 91 to 95)**: Whitford (1958) rough scaling $A_\lambda \propto 1/\lambda$, revised by Fitzpatrick (1999). Color excess $E(X-Y) = (X-Y) - (X-Y)_0 = A_X - A_Y = A_X(1 - A_Y/A_X) > 0$. Total-to-selective ratio $R_V = A_V/E(B-V)$ ($\sim 3.1$ in Milky Way, not universal: depends on dust composition, geometry, distribution).
- **Galaxy attenuation laws (slides 96 to 97)**: unresolved galaxies require bulk attenuation models whose curve depends on star-dust geometry (uniform/clumpy screen, scattering slab, internal scattering; Salim & Narayanan 2020).
- **Balmer decrement (slides 98 to 99)**: recombination cascade predicts intrinsic $F(\mathrm{H}\alpha)/F(\mathrm{H}\beta) = 2.86$ (Case B; slide 98 has a `3.86` typo, while slide 121 writes `2.86`). Excess ratio gives $E(B-V)$ (example: $\mathrm{H}\alpha/\mathrm{H}\beta \simeq 5 \implies E(B-V) \simeq 0.5$). Nebular lines suffer stronger dust attenuation than stellar continuum because O/B stars sit in dustier birth clouds (Tsujita+25; Calzetti+2000 $E(B-V)_{\rm star} / E(B-V)_{\rm neb} = 0.44 \pm 0.03$, slide 99 omits the division slash).
- **High-redshift JWST dust attenuation (slides 100 to 101, new in 2026)**:
  - Detection of the $2175\text{ Å}$ UV dust bump at $z \sim 9.3$ (Rodighiero+26c, slide 100): Drude fit gives $A_{\lambda,\max} = 0.21 \pm 0.02\text{ mag}$, $\lambda_{\max} = 2132 \pm 17\text{ Å}$, $\mathrm{FWHM} = 413 \pm 54\text{ Å}$ ($17.6\sigma$ excess).
  - Average JWST attenuation curve at $2 < z < 7$ (Rodighiero+26b, slide 101): stacking SEDs in bins of Balmer optical depth and taking ratios yields the selective attenuation curve and average attenuation curve ($f = 3.762^{+0.427}_{-0.212}$).

![obs26 rad-100](../../../assets/images/obs26_rad-100.png)
*JWST detection of the 2175 A UV dust bump at z ~ 9.3 with power-law plus Drude profile fit (Rodighiero+26c; Cassata, Observational Astrophysics 2026, Deck 3 slide 100).*

![obs26 rad-101](../../../assets/images/obs26_rad-101.png)
*Average attenuation curve at 2 < z < 7 derived by dividing stacked galaxy SEDs across Balmer-decrement bins (Rodighiero+26b; Cassata, Observational Astrophysics 2026, Deck 3 slide 101).*

- **Reddening effects on spectra and color-color diagrams (slides 102 to 105)**: larger $R_V$ flattens the curve; larger $A_V$ makes the SED redder and fainter, while spectral lines do not shift in wavelength (B8/B9 stars: 87 Psc vs HD 204754, HD 105262 vs NGC 1514). On the $(U-B)$ vs $(B-V)$ diagram, dust shifts stars along a fixed reddening slope $\Delta(U-B)/\Delta(B-V) = E(U-B)/E(B-V) = (A_U - A_B)/(A_B - A_V)$.

Zettels: [[Interstellar absorption]] (slides 79 to 97, 100 to 105), [[Balmer decrement]] (slides 98 to 99, 121), [[Dust attenuation and extinction curves]] (slides 96 to 97, 100 to 101).

---

## 9. Metallicity indicators in stars and galaxies (slides 106 to 125)


- **Mass fractions (slides 106 to 109)**: $X + Y + Z = 1$. Primordial: $X = 0.75$, $Y = 0.25$, $Z = \text{traces}$ (H/He number ratio $\simeq 12:1$). Sun: $X = 0.707 \pm 2.5\%$, $Y = 0.27 \pm 6\%$, $Z = 0.0189 \pm 8\%$, $f_{\rm H,burn} = (0.75 - 0.707)/0.75 = 5.7\%$. Caveats: only the photosphere ($\tau_\nu \sim 1$) is observed, heavier elements sediment inward, and nuclear burning occurs in the core.
- **Stellar metallicity indicators (slides 110 to 116)**:
  1. $[\mathrm{Me}/\mathrm{H}]$ and $[\mathrm{Fe}/\mathrm{H}] = \log_{10}(N_{\rm Fe}/N_{\rm H})_\star - \log_{10}(N_{\rm Fe}/N_{\rm H})_\odot$.
  2. $[\alpha/\mathrm{Fe}]$ (O, Mg, Si, Ca, Ti vs Fe) as a star-formation clock: Type II SNe enrich $\alpha$-elements rapidly (thick disk $\alpha$-enhanced), Type Ia SNe add Fe later (thin disk $\sim$ solar).
  3. Lick indices (optical rest-frame absorption features for unresolved populations; require high S/N spectra).
  4. Photometric UV excess from metal line blanketing (Shapiro+23, Bressan+12): low-$Z$ Pop II halo stars show larger UV excess at fixed $B-V$ than metal-rich Pop I disk stars.
- **Challenges for stellar metallicity in distant galaxies (slides 117 to 118, new in 2026)**: (1) age-metallicity degeneracy, (2) weak and velocity-broadened/blended photospheric lines requiring high S/N, (3) multiple stellar populations yielding luminosity-weighted, model-dependent averages, and (4) dust attenuation and star-dust geometry.
- **Gas-phase metallicity indicators (slides 119 to 125)**: expressed as $12 + \log(\mathrm{O}/\mathrm{H})$ (solar $8.69$, primordial $\simeq 7$, metal-rich $\simeq 9$).
  1. **Direct ($T_e$) method (slides 121 to 123, expanded in 2026)**: four-step pipeline:
     - (i) Dust-correct spectrum via Balmer decrement ($\mathrm{H}\alpha/\mathrm{H}\beta = 2.86$).
     - (ii) Measure $T_e$ from auroral-to-nebular line ratio (e.g. $[\mathrm{O\,III}]\lambda 4363 / [\mathrm{O\,III}]\lambda 5007$) and $n_e$ from density-sensitive doublets ($[\mathrm{S\,II}]\lambda 6716/\lambda 6731$ or $[\mathrm{O\,II}]\lambda 3729/\lambda 3726$, or assume $n_e \simeq 100\text{ cm}^{-3}$).
     - (iii) Derive ionic abundances from emissivity ratios:

       $$\frac{I(5007)}{I(\mathrm{H}\beta)} = \frac{n(\mathrm{O}^{++})}{n(\mathrm{H}^+)}\frac{\varepsilon_{5007}(T_e, n_e)}{\varepsilon_{\mathrm{H}\beta}(T_e, n_e)}, \qquad \frac{I(3727)}{I(\mathrm{H}\beta)} = \frac{n(\mathrm{O}^+)}{n(\mathrm{H}^+)}\frac{\varepsilon_{3727}(T_e, n_e)}{\varepsilon_{\mathrm{H}\beta}(T_e, n_e)}$$

     - (iv) Sum $\mathrm{O}/\mathrm{H} \simeq \mathrm{O}^+/\mathrm{H}^+ + \mathrm{O}^{++}/\mathrm{H}^+$ to get $12 + \log_{10}(\mathrm{O}/\mathrm{H})$. First-principles and most accurate, but auroral lines are very weak at high $Z$. Faisst+26 (ALPINE $z \sim 5$, slide 123) contrasts $[\mathrm{O\,II}]$ (more $n_e$-dependent) vs $[\mathrm{O\,III}]$ (less $n_e$-dependent).
  2. **Strong-line method (slides 124 to 125)**: bright nebular line ratios ($[\mathrm{O\,II}]$, $[\mathrm{O\,III}]$, $[\mathrm{N\,II}]$, $[\mathrm{S\,II}]$, $\mathrm{H}\alpha$, $\mathrm{H}\beta$) exploiting implicit $(T_e, n_e, Z)$ relations calibrated against direct-$T_e$ H II regions (Curti+20).

![obs26 rad-123](../../../assets/images/obs26_rad-123.png)
*Direct electron-temperature diagnostics at z ~ 5 comparing density sensitivity of [O II] vs [O III] auroral ratios and the resulting mass-metallicity relation (Faisst+26; Cassata, Observational Astrophysics 2026, Deck 3 slide 123).*

Zettels: [[Metallicity and chemical evolution]] (slides 106 to 125), [[Spectroscopic Te diagnostics]] (slides 121 to 123), [[Lick indices]] (slide 112), [[Age-metallicity degeneracy]] (slide 118).

---

## 10. Transformations among photometric systems (slides 126 to 134)


- **Why a constant offset fails (slides 126 to 128)**:
  - Problem 1: different filter throughputs and $\lambda_{\rm eff}$ (e.g. SDSS-$i$ vs Cousins-$I$).
  - Problem 2: different stellar SEDs ($6000\text{ K}$ star has more flux in SDSS-$i$ than Cousins-$I$, while a $3000\text{ K}$ star has less).
- **Linear color-term system (slides 129 to 131)**: fitting standard stars across spectral types O5 V to M5 V ($B-V$ from $-0.33$ to $+1.70$) in two bands:

  $$V - v = K_V(B - V) + C_V, \qquad B - b = K_B(B - V) + C_B$$

  Eliminating $B-V$ on the left gives the explicit color transformation:

  $$B - V = \frac{b - v}{1 + K_V - K_B} + \frac{C_B - C_V}{1 + K_V - K_B}$$

  The denominator controls color scaling: $1 + K_V - K_B > 1$ **compresses** $B-V$ relative to $b-v$, while $1 + K_V - K_B < 1$ **expands** $B-V$ relative to $b-v$ (fixed in 2026).
- **Worked HST-to-Johnson example (slides 132 to 134)**:

  $$B - \mathrm{F435W} = -0.066\,(B - V) + 0.002, \qquad V - \mathrm{F555W} = -0.111\,(B - V) + 0.002$$

  $$B - V = \frac{\mathrm{F435W} - \mathrm{F555W}}{1 - 0.111 + 0.066} + 0 = \frac{\mathrm{F435W} - \mathrm{F555W}}{0.955}$$

  Linear fitting still leaves residuals $< 0.01\text{ mag}$.

Zettels: [[Photometric system conversion and color terms]] (slides 126 to 134).

---

## What changed vs 2025 deck


The 2026 deck expanded from 123 to 134 slides (+11 net slides) and fixed several physics, sign, and notation errors from 2025:

1. **Five new problem slides (slides 36 to 40)**: added the 5 magnitude/flux application problems (worked in [[2026_Magnitude_flux_problems]]) directly after Pogson's law and error propagation.
2. **Notation standardized from $S$ to $F$ and derivative refined (slides 32 to 35, 41, 60, 69, 73)**: flux symbol standardized to $F$ and small-variation derivative updated from $-1.08\,ds/S$ to $-1.086\,dF/F$.
3. **Vega zeropoint sign fix and new AB $f_\nu$ table (slides 51 to 54)**: fixed Vega zeropoint definition to $\mathrm{ZP} = +2.5\log_{10} F_{\rm Vega}$ (all negative instead of positive), updated $B$-band Vega $f_\lambda$ from $6.4 \times 10^{-9}$ to $6.1 \times 10^{-9}$ ($\mathrm{ZP} = -20.54$), updated AB $f_\lambda$ reference fluxes on slide 53, and added **slide 54** with the complete $f_\nu$ AB vs Vega zeropoint table ($\mathrm{ZP}_{\nu,\rm AB} = -48.60$).
4. **Moved U-band atmospheric cutoff slide (slide 58 vs old slide 123)**: relocated the stray appendix slide on U-band aerosol variability into the atmospheric transmission sequence.
5. **Fixed color-saturation regime (slide 68 vs old slide 61)**: corrected "high temperatures ($T \ge 4000\text{ K}$) in the Wien regime" to **low temperatures ($T \le 15\,000\text{ K}$) in the Wien regime** for Russell's law, and explicitly identified the high-$T$ saturation limit as the **Rayleigh-Jeans regime**.
6. **Radiative transfer notation and Balmer decrement typo fix (slides 85 to 89, 98)**: replaced absorption coefficient $k_\nu/\kappa_\nu$ with extinction coefficient $\alpha_\nu$ in the radiative transfer equation; fixed the inverted Balmer example on slide 98 from $\mathrm{H}\beta/\mathrm{H}\alpha \simeq 5$ to $\mathrm{H}\alpha/\mathrm{H}\beta \simeq 5$ (the `3.86` text typo on slide 98 remains, while slide 121 uses the correct `2.86`).
7. **Two new JWST high-redshift dust slides (slides 100 to 101)**: added the $z \sim 9.3$ $2175\text{ Å}$ bump (Rodighiero+26c) and $2 < z < 7$ average attenuation curve (Rodighiero+26b).
8. **Three new/expanded metallicity slides (slides 117 to 118, 121 to 123)**: added 2 slides on the 4 challenges of measuring stellar metallicity in distant galaxies (117 to 118), expanded the direct $T_e$ method into a 4-step quantitative pipeline with explicit ion-abundance emissivity equations (new slide 122), and updated slide 123 to Faisst+26 with $n_e$-dependence annotations.
9. **Fixed photometric color-stretching inequality (slides 129, 131 to 133 vs old 117, 119 to 121)**: corrected slide 131 so $1 + K_V - K_B > 1$ means $B-V$ is **compressed** (not expanded) relative to $b-v$, and $< 1$ means **expanded**; fixed axis/coefficient/title typos on slides 129, 132, 133.

*(Note: K-correction is not in Deck 3; Cassata covers it in Topic 5, [[2026_Distance_ladder]] slides 70 to 75.)*

---

## Linked References


- [[Observational_Astrophysics_MOC]]
- [[2026_Magnitude_flux_problems]]
- [[Specific intensity flux luminosity]] (slides 1 to 9, 85 to 88)
- [[Stellar spectra and spectral classification]] (slides 10 to 15)
- [[Blackbody radiation and Stefan-Boltzmann]] (slides 16 to 31, 88)
- [[Planck law Wien Stefan-Boltzmann]] (slides 17 to 31)
- [[Why hot massive stars dominate luminosity]] (slides 19 to 20, 30 to 31)
- [[Pogson magnitudes and flux relation]] (slides 32 to 40)
- [[Magnitudes and photometric systems]] (slides 41 to 54)
- [[Filter systems and bandpasses]] (slides 43 to 48, 55 to 59)
- [[Color indices]] (slides 60 to 68, 105)
- [[Distance modulus]] (slides 37, 39, 69 to 72)
- [[Bolometric correction and effective temperature]] (slides 73 to 78)
- [[Interstellar absorption]] (slides 79 to 97, 100 to 105)
- [[Balmer decrement]] (slides 98 to 99, 121)
- [[Metallicity and chemical evolution]] (slides 106 to 125)
- [[Photometric system conversion and color terms]] (slides 59, 126 to 134)
- [[K-correction]] (covered in [[2026_Distance_ladder]] slides 70 to 75, not in Deck 3)
