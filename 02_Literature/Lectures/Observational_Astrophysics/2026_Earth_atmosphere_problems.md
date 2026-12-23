---
layout: "default"
title: "2026_Earth_atmosphere_problems"
course: Observational Astrophysics
sources:
  - "C:\\Users\\user\\Documents\\Projects\\1st_Semester\\OBSERVATIONAL ASTROPHYSICS\\2026-27\\Earth_Atmosphere_Problems_Student.pdf"
  - "C:\\Users\\user\\Documents\\Projects\\1st_Semester\\OBSERVATIONAL ASTROPHYSICS\\2026-27\\Earth_Atmosphere_Problems_Solutions.pdf"
---
# Earth's Atmosphere - Problems and Worked Solutions (2026/27)


Direct PDFs: Earth_Atmosphere_Problems_Student.pdf | Earth_Atmosphere_Problems_Solutions.pdf

*Observational Astrophysics, University of Padova, Prof. Paolo Cassata. All 21 problems from `Earth_Atmosphere_Problems_Student.pdf`, worked out independently with every numerical value verified in `python -I` and cross-checked against `Earth_Atmosphere_Problems_Solutions.pdf`. Companion lecture note: [[2026_Earth_atmosphere]].*

Index: [[Observational_Astrophysics_MOC]] (Block 2)

---

## Quick reasoning and back-of-the-envelope


### Problem 1. What makes an atmosphere extended?


**Statement.** Two planets have the same surface gravity. Planet A has a hot $\mathrm{H_2}$-dominated atmosphere; Planet B has a cooler $\mathrm{N_2}$-dominated atmosphere. Without calculating exact numbers, which atmosphere should have the larger scale height? Explain which quantities in the scale-height relation control your answer.

**Worked solution.**
From hydrostatic equilibrium and the ideal-gas law, the atmospheric scale height is

$$H = \frac{R T}{\mu g}.$$

Here $g$ is the same on both planets and $R$ is universal. Planet A has both a higher temperature $T$ (numerator) and a much smaller mean molar mass $\mu$ ($\sim 2\ \mathrm{g\,mol^{-1}}$ for $\mathrm{H_2}$ vs $\sim 28\ \mathrm{g\,mol^{-1}}$ for $\mathrm{N_2}$, denominator). Both factors increase $H$, so **Planet A** has the much more vertically extended atmosphere.

*Check vs official solution:* Agrees completely. Related: [[Atmospheric layers]].

---

### Problem 2. Two scale heights above the surface


**Statement.** For an isothermal atmosphere with $H = 8.4\ \mathrm{km}$, estimate the pressure at an altitude of $16.8\ \mathrm{km}$ as a fraction of the surface pressure. Do the same for the density.

**Worked solution.**
The altitude in units of the scale height is $h/H = 16.8 / 8.4 = 2.0$. By the barometric law for an isothermal atmosphere,

$$\frac{P(h)}{P_0} = \exp\!\left(-\frac{h}{H}\right) = e^{-2} = 0.1353 \approx 13.5\% \text{ (about } 14\%\text{)}.$$

Because $P = \rho R T / \mu$ with constant $T$ and $\mu$, density is directly proportional to pressure, so

$$\frac{\rho(h)}{\rho_0} = e^{-2} = 0.1353 \approx 13.5\%.$$

*Check vs official solution:* Agrees ($0.135$, about $14\%$). Related: [[Atmospheric layers]].

---

### Problem 3. Why does the temperature gradient change sign?


**Statement.** Starting at the ground and moving upward, explain qualitatively why temperature: (a) generally decreases through the troposphere; (b) increases through the stratosphere; (c) decreases again through the mesosphere; (d) rises strongly in the thermosphere.

**Worked solution.**
- **(a) Troposphere:** shortwave solar radiation mostly reaches and heats the planetary surface, which heats the lower air via IR emission, sensible heat, and latent heat. Rising air expands into lower pressure and cools approximately adiabatically, so $T$ falls with altitude.
- **(b) Stratosphere:** stratospheric ozone ($\mathrm{O_3}$) absorbs solar ultraviolet radiation directly, heating the gas and inverting the temperature gradient.
- **(c) Mesosphere:** above the stratopause, ozone concentration and UV heating drop sharply while radiative cooling becomes more effective, so $T$ falls again.
- **(d) Thermosphere:** rarefied upper-atmospheric gas absorbs high-energy extreme-ultraviolet (EUV) and X-ray solar photons, driving kinetic temperatures sharply upward.

*Check vs official solution:* Agrees completely. Related: [[Atmospheric layers]].

---

### Problem 4. Hydrogen versus nitrogen escape


**Statement.** At the same temperature, compare the root-mean-square thermal speeds of $\mathrm{H_2}$ and $\mathrm{N_2}$. Use molecular masses of approximately $2$ and $28$ atomic mass units. By what factor is $v_{\rm rms}(\mathrm{H_2})$ larger than $v_{\rm rms}(\mathrm{N_2})$? Why does this matter for atmospheric escape?

**Worked solution.**
Since $v_{\rm rms} = \sqrt{3 k_B T / m} \propto m^{-1/2}$, at fixed $T$:

$$\frac{v_{\rm rms}(\mathrm{H_2})}{v_{\rm rms}(\mathrm{N_2})} = \sqrt{\frac{m(\mathrm{N_2})}{m(\mathrm{H_2})}} = \sqrt{\frac{28}{2}} = \sqrt{14} = 3.742 \approx 3.7.$$

Atmospheric thermal (Jeans) escape is governed by the fraction of molecules in the high-velocity tail of the Maxwell-Boltzmann distribution that exceed $v_{\rm esc}$ near the exobase. Because $\mathrm{H_2}$ has a $3.7\times$ larger characteristic speed, its distribution extends much farther toward $v_{\rm esc}$, making hydrogen far easier to lose than nitrogen.

*Check vs official solution:* Agrees ($\sqrt{14} \approx 3.7$). Related: [[Planetary atmospheric escape and evolution]].

---

### Problem 5. The Urey reaction as a carbon sink


**Statement.** Use the schematic Urey reaction $\mathrm{CaSiO_3 + CO_2 \to CaCO_3 + SiO_2}$. One mole of $\mathrm{CaSiO_3}$ therefore consumes one mole of $\mathrm{CO_2}$. Estimate the mass of $\mathrm{CO_2}$ removed if $1.0\ \mathrm{tonne}$ of $\mathrm{CaSiO_3}$ is completely weathered. Use molar masses $M(\mathrm{CaSiO_3}) \approx 116\ \mathrm{g\,mol^{-1}}$ and $M(\mathrm{CO_2}) \approx 44\ \mathrm{g\,mol^{-1}}$.

**Worked solution.**
With 1:1 molar stoichiometry,

$$m(\mathrm{CO_2}) = m(\mathrm{CaSiO_3})\,\frac{M(\mathrm{CO_2})}{M(\mathrm{CaSiO_3})} = 1.0\ \mathrm{tonne} \times \frac{44}{116} = 0.3793\ \mathrm{tonne} \approx 0.38\ \mathrm{tonne} = 3.8 \times 10^2\ \mathrm{kg}.$$

Note that this is a schematic net balance of silicate weathering and carbonate precipitation, not a single elementary reaction.

*Check vs official solution:* Agrees ($0.38$ tonne, $3.8 \times 10^2$ kg). Related: [[Planetary atmospheric escape and evolution]].

---

### Problem 6. Two clues to atmospheric evolution


**Statement.** (a) Why does preferential escape of ordinary hydrogen tend to increase the D/H ratio of the material left behind? (b) Why does the absence of a strong intrinsic magnetic field not, by itself, imply that a planet must be airless? Use Venus and Mars as qualitative counterexamples.

**Worked solution.**
- **(a)** Deuterium ($^2\mathrm{H}$) has twice the mass of ordinary hydrogen ($^1\mathrm{H}$), so at the same temperature its thermal speed is lower by $\sqrt{2}$ and it escapes less efficiently. Preferential removal of $^1\mathrm{H}$ enriches the remaining reservoir in D, raising D/H. Because different delivery reservoirs overlap and escape/fractionation alters D/H over time, an Earth-like D/H is a tracer rather than a unique fingerprint of a single source.
- **(b)** Atmospheric retention depends on gravity, atmospheric mass, composition, irradiation, replenishment, and plasma interactions, not solely on an intrinsic dipole. Venus has no strong global magnetic field yet retains a massive $\sim 92$ bar atmosphere and develops an induced magnetosphere from solar-wind interaction with its ionosphere. Mars also lacks a global dipole, but its much weaker gravity and thin atmosphere left it far more vulnerable to solar-wind erosion.

*Check vs official solution:* Agrees completely. Related: [[Planetary atmospheric escape and evolution]].

---

## Short calculation problems


### Problem 7. Scale height on a low-gravity planet


**Statement.** Calculate the scale height of an $\mathrm{N_2}$-dominated atmosphere at $T = 250\ \mathrm{K}$ on a planet with $g = 3.7\ \mathrm{m\,s^{-2}}$. Use $\mu = 2.8 \times 10^{-2}\ \mathrm{kg\,mol^{-1}}$ and $R = 8.314\ \mathrm{J\,mol^{-1}\,K^{-1}}$. Compare the result with Earth's representative $H \approx 8.4\ \mathrm{km}$.

**Worked solution.**

$$H = \frac{R T}{\mu g} = \frac{8.314 \times 250}{0.028 \times 3.7}\ \mathrm{m} = 20062.7\ \mathrm{m} \approx 20.1\ \mathrm{km} \text{ (about } 20\ \mathrm{km)}.$$

Comparing with Earth's $H_\oplus \approx 8.4\ \mathrm{km}$:

$$\frac{H}{H_\oplus} = \frac{20.063}{8.4} = 2.388 \approx 2.4.$$

The lower gravity ($3.7$ vs $9.81\ \mathrm{m\,s^{-2}}$) more than compensates for the slightly lower temperature ($250$ vs $288$ K).

*Check vs official solution:* Agrees ($2.0 \times 10^4\ \mathrm{m} \approx 20\ \mathrm{km}$, about $2.4\times$ Earth's). Related: [[Atmospheric layers]].

---

### Problem 8. Does hot $\mathrm{H_2}$ satisfy the retention rule of thumb?


**Statement.** For Earth, $v_{\rm esc} \approx 11.2\ \mathrm{km\,s^{-1}}$ and the rough long-term retention criterion is $v_{\rm rms} \lesssim 0.2\,v_{\rm esc}$. (a) Calculate $0.2\,v_{\rm esc}$. (b) Compare it with $v_{\rm rms}(\mathrm{H_2}) \approx 3.5\ \mathrm{km\,s^{-1}}$ at $1000\ \mathrm{K}$. (c) By what factor does the $\mathrm{H_2}$ value exceed the rule-of-thumb threshold?

**Worked solution.**
- **(a)** $0.2\,v_{\rm esc} = 0.2 \times 11.2 = 2.24\ \mathrm{km\,s^{-1}}$.
- **(b)** At $1000\ \mathrm{K}$, $v_{\rm rms}(\mathrm{H_2}) \approx 3.5\ \mathrm{km\,s^{-1}}$ (exact $\sqrt{3 R \times 1000 / 0.00201588} = 3.517\ \mathrm{km\,s^{-1}}$), which exceeds the $2.24\ \mathrm{km\,s^{-1}}$ retention threshold.
- **(c)** Ratio: $3.5 / 2.24 = 1.5625 \approx 1.56$.

This does not mean every $\mathrm{H_2}$ molecule escapes instantaneously; the actual Jeans escape flux depends on the high-velocity tail at the exobase, collisions, vertical transport, and replenishment.

*Check vs official solution:* Agrees ($2.24\ \mathrm{km\,s^{-1}}$, above threshold, factor $1.56$). Related: [[Planetary atmospheric escape and evolution]].

---

### Problem 9. Recover Earth's effective temperature


**Statement.** Use the solar constant $S = 1361\ \mathrm{W\,m^{-2}}$, Bond albedo $A = 0.30$, and $\sigma = 5.67 \times 10^{-8}\ \mathrm{W\,m^{-2}\,K^{-4}}$. (a) Compute the globally averaged absorbed solar flux, $(1 - A)S/4$. (b) Estimate the radiative-equilibrium temperature $T_{\rm eff}$.

**Worked solution.**
- **(a)** Globally averaged absorbed flux:

  $$F_{\rm abs} = \frac{(1 - A) S}{4} = \frac{0.70 \times 1361}{4} = 238.175\ \mathrm{W\,m^{-2}} \approx 238\ \mathrm{W\,m^{-2}}.$$

- **(b)** Setting $\sigma T_{\rm eff}^4 = F_{\rm abs}$:

  $$T_{\rm eff} = \left(\frac{238.175}{5.67 \times 10^{-8}}\right)^{1/4} = 254.58\ \mathrm{K} \approx 255\ \mathrm{K}.$$

  (Using rounded $238\ \mathrm{W\,m^{-2}}$ gives $254.54\ \mathrm{K} \approx 255\ \mathrm{K}$.) Earth's observed global-mean surface temperature ($\sim 288\ \mathrm{K}$) is $\sim 33\ \mathrm{K}$ warmer because of atmospheric IR opacity and convective heat transport.

*Check vs official solution:* Agrees ($238\ \mathrm{W\,m^{-2}}$, $255\ \mathrm{K}$). Related: [[Greenhouse effect one-layer and multi-layer models]].

---

### Problem 10. Earth in the one-layer greenhouse model


**Statement.** In the one-layer model, $T_s = T_{\rm eff}(1 - \varepsilon/2)^{-1/4}$. (a) Using $T_{\rm eff} = 255\ \mathrm{K}$ and $\varepsilon = 0.77$, estimate $T_s$. (b) What is the maximum $T_s$ allowed by a single layer, obtained for $\varepsilon = 1$?

**Worked solution.**
- **(a)** For $\varepsilon = 0.77$:

  $$T_s = 255 \left(1 - \frac{0.77}{2}\right)^{-1/4} = 255 \times (0.615)^{-1/4} = 287.95\ \mathrm{K} \approx 288\ \mathrm{K}.$$

- **(b)** For $\varepsilon = 1$:

  $$T_{s,\max} = 2^{1/4} T_{\rm eff} = 2^{1/4} \times 255 = 303.25\ \mathrm{K} \approx 303\ \mathrm{K}.$$

Note that part (a) calibrates an effective grey parameter rather than modeling the real non-grey, convective atmosphere.

*Check vs official solution:* Agrees ($288\ \mathrm{K}$, $303\ \mathrm{K}$). Note that Slide 25-26 in the deck used $A = 0.33$ instead of $0.30$ and quoted $285\ \mathrm{K}$ and $300\ \mathrm{K}$; the lecture notes and problem set consistently use $A = 0.30$, $T_{\rm eff} = 255\ \mathrm{K}$. Related: [[Greenhouse effect one-layer and multi-layer models]].

---

### Problem 11. Why Venus breaks the one-layer model


**Statement.** Venus has $T_{\rm eff} \approx 230\ \mathrm{K}$ and a surface temperature $T_s \approx 737\ \mathrm{K}$. (a) What is the hottest surface a completely opaque one-layer atmosphere could produce? (b) In the idealized $N$-layer relation $T_s = (N + 1)^{1/4} T_{\rm eff}$, estimate the number of opaque layers required to reproduce $737\ \mathrm{K}$.

**Worked solution.**
- **(a)** One-layer maximum ($\varepsilon = 1$):

  $$T_{s,\max} = 2^{1/4} \times 230 = 273.52\ \mathrm{K} \approx 274\ \mathrm{K},$$

  far below $737\ \mathrm{K}$.
- **(b)** Inverting $T_s = (N + 1)^{1/4} T_{\rm eff}$:

  $$N + 1 = \left(\frac{737}{230}\right)^4 = 105.43 \implies N = 104.43 \approx 104.$$

  This illustrates a very large infrared optical depth rather than $\sim 104$ literal discrete shells.

*Check vs official solution:* Agrees ($274\ \mathrm{K}$, $N+1 \approx 105$, $N \approx 104$). Note: Slide 27 writes "With $N \sim 105$ layers: $T_s = 230 \times 105^{1/4} \sim 735\ \mathrm{K}$", dropping the $+1$ in $(1+N)^{1/4}$; the official problem solution correctly distinguishes $N+1 \approx 105$ from $N \approx 104$. Related: [[Greenhouse effect one-layer and multi-layer models]].

---

### Problem 12. Optical depth at low altitude


**Statement.** A wavelength has vertical optical depth $\tau_0 = 0.20$ above an observatory. Use the plane-parallel approximation $X \approx 1/\sin(a)$, where $a$ is altitude. (a) Calculate the transmission at the zenith. (b) Calculate the airmass and transmission at altitude $a = 30^\circ$. (c) Why should the plane-parallel approximation not be extrapolated all the way to the horizon?

**Worked solution.**
- **(a)** At zenith ($a = 90^\circ$), $X = 1/\sin 90^\circ = 1$, so

  $$T(X=1) = e^{-\tau_0} = e^{-0.20} = 0.8187 \approx 0.82.$$

- **(b)** At $a = 30^\circ$, $X = 1/\sin 30^\circ = 2.0$, so $\tau = 2 \times 0.20 = 0.40$ and

  $$T(X=2) = e^{-0.40} = 0.6703 \approx 0.67.$$

- **(c)** As $a \to 0^\circ$, $1/\sin a \to \infty$, which is unphysical because the plane-parallel model ignores Earth's curvature and the finite vertical scale height of the atmosphere (on a curved Earth $X$ stays finite: for an exponential atmosphere with $H = 8.4$ km and $R_\oplus = 6371$ km, $X_{\rm hor} \approx \sqrt{\pi R_\oplus/2H} \approx 35$).

*Check vs official solution:* Agrees ($0.82$; $X=2$, $0.67$). Related: [[Atmospheric extinction]].

---

### Problem 13. Why blue light is scattered more strongly


**Statement.** Rayleigh scattering has approximately $\sigma_R \propto \lambda^{-4}$. Compare the scattering cross-section at $400\ \mathrm{nm}$ and $800\ \mathrm{nm}$. How many times larger is it at $400\ \mathrm{nm}$?

**Worked solution.**

$$\frac{\sigma_R(400\ \mathrm{nm})}{\sigma_R(800\ \mathrm{nm})} = \left(\frac{800\ \mathrm{nm}}{400\ \mathrm{nm}}\right)^4 = 2^4 = 16.$$

Blue light at $400\ \mathrm{nm}$ is scattered $16\times$ more strongly than near-IR/red light at $800\ \mathrm{nm}$ in the Rayleigh regime.

*Check vs official solution:* Agrees ($16$). Related: [[Atmospheric extinction]].

---

### Problem 14. Extinction in magnitudes and flux


**Statement.** In a given filter the extinction coefficient is $k = 0.20\ \mathrm{mag}$ per airmass. A target is observed first at $X = 1.0$ and later at $X = 2.0$. (a) How much fainter is it in magnitudes in the second observation? (b) What is the second-to-first flux ratio?

**Worked solution.**
- **(a)** From $m(X) = m_0 + k X$:

  $$\Delta m = k(X_2 - X_1) = 0.20 \times (2.0 - 1.0) = 0.20\ \mathrm{mag}.$$

- **(b)** Using Pogson's relation $F_2 / F_1 = 10^{-0.4\,\Delta m}$:

  $$\frac{F_2}{F_1} = 10^{-0.4 \times 0.20} = 10^{-0.08} = 0.8318 \approx 0.83,$$

  a flux loss of $16.8\%$ (about $17\%$) relative to $X = 1.0$.

*Check vs official solution:* Agrees ($0.20\ \mathrm{mag}$, $0.83$, about $17\%$ loss). Related: [[Atmospheric extinction]].

---

## Observational intuition


### Problem 15. Telluric correction is not sky subtraction


**Statement.** In a near-infrared spectrum you encounter: (i) a broad $\mathrm{H_2O}$ absorption band, (ii) a narrow OH airglow emission line, and (iii) a smooth thermal background from the atmosphere and telescope. For each component, decide whether it is fundamentally multiplicative or additive and state the appropriate type of correction. Why can a saturated telluric band not be reliably recovered by simply dividing by a standard star?

**Worked solution.**
From $F_{\lambda,\rm det} = F_{\lambda,0} T_\lambda(X, t) + F_{\lambda,\rm sky}(t)$:
- **(i) $\mathrm{H_2O}$ absorption band:** **multiplicative** (part of $T_\lambda$). Remove by **telluric correction**: divide by a telluric standard star observed close in time and airmass, or fit a synthetic atmospheric transmission model.
- **(ii) OH airglow line:** **additive** (part of $F_{\lambda,\rm sky}$). Remove by **sky subtraction** (nodding, dedicated sky frames, or simultaneous sky fibres/slit regions).
- **(iii) Smooth thermal background:** **additive** (part of $F_{\lambda,\rm sky}$). Remove by **sky/background subtraction** (e.g. nodding/chopping).

In a saturated telluric band, $T_\lambda \to 0$, so virtually no source photons reach the detector. Dividing by near-zero transmission cannot recreate information that was physically absorbed; it only amplifies detector/sky noise and calibration residuals.

*Check vs official solution:* Agrees completely. Related: [[Atmospheric transparency windows]], [[Sky brightness]].

---

### Problem 16. Which site would you choose?


**Statement.** Consider two hypothetical sites: Site A (altitude $5100\ \mathrm{m}$, $\mathrm{PWV} = 0.5\ \mathrm{mm}$, optical seeing $= 1.0''$) and Site B (altitude $2600\ \mathrm{m}$, $\mathrm{PWV} = 2.3\ \mathrm{mm}$, optical seeing $= 0.6''$). (a) Which site is more attractive for submillimetre observations? (b) Which is more attractive for seeing-limited optical imaging? (c) Why is relative humidity at the telescope not a substitute for PWV?

**Worked solution.**
- **(a) Submillimetre:** **Site A** is strongly preferred because its much lower PWV ($0.5$ vs $2.3\ \mathrm{mm}$) opens sub-mm atmospheric windows, increases transmission, and lowers atmospheric thermal emission ($\propto 1 - e^{-\tau X}$).
- **(b) Seeing-limited optical imaging:** **Site B** is preferred (all else equal) because its optical seeing ($0.6''$ vs $1.0''$) delivers a sharper PSF and better point-source sensitivity.
- **(c) Relative humidity vs PWV:** PWV integrates the total mass of water vapour in the entire vertical column above the telescope, whereas relative humidity is a local thermodynamic ratio at ground level ($e/e_{\rm sat}(T)$). Very cold air has a low saturation vapour pressure, so it can have high relative humidity while still holding a tiny absolute water column.

*Check vs official solution:* Agrees completely. Related: [[Astronomical site selection]], [[Atmospheric transparency windows]].

---

### Problem 17. Seeing versus diffraction


**Statement.** At $500\ \mathrm{nm}$ a site has Fried parameter $r_0 = 15\ \mathrm{cm}$. Consider a $2\ \mathrm{m}$ telescope. (a) Estimate the seeing FWHM using $\theta_{\rm seeing} \approx 0.98\lambda/r_0$. (b) Estimate the Airy radius using $\theta_{\rm Airy} = 1.22\lambda/D$. (c) By roughly what factor is the long-exposure seeing disk broader than the diffraction scale?

**Worked solution.**
Using $1\ \mathrm{rad} = 206264.8''$:
- **(a)**

  $$\theta_{\rm seeing} \approx \frac{0.98 \times 500 \times 10^{-9}\ \mathrm{m}}{0.15\ \mathrm{m}} = 3.267 \times 10^{-6}\ \mathrm{rad} = 0.674'' \approx 0.67''.$$

- **(b)**

  $$\theta_{\rm Airy} = \frac{1.22 \times 500 \times 10^{-9}\ \mathrm{m}}{2.0\ \mathrm{m}} = 3.050 \times 10^{-7}\ \mathrm{rad} = 0.0629'' \approx 0.063''.$$

- **(c)** Ratio:

  $$\frac{\theta_{\rm seeing}}{\theta_{\rm Airy}} = \frac{3.267 \times 10^{-6}}{3.050 \times 10^{-7}} = 10.71 \approx 11.$$

Without wavefront correction, increasing $D$ when $D \gg r_0$ increases light-gathering power ($\propto D^2$) but does not improve long-exposure angular resolution.

*Check vs official solution:* Agrees ($3.27 \times 10^{-6}\ \mathrm{rad} \approx 0.67''$; $3.05 \times 10^{-7}\ \mathrm{rad} \approx 0.063''$; factor $\sim 11$). Related: [[Atmospheric seeing]].

---

### Problem 18. Seeing at K band and the promise of adaptive optics


**Statement.** A site has seeing $0.8''$ at $500\ \mathrm{nm}$. Use $\theta_{\rm seeing} \propto \lambda^{-1/5}$. (a) Estimate the seeing at $2.2\ \mu\mathrm{m}$. (b) For an $8\ \mathrm{m}$ telescope, estimate the Airy radius at $2.2\ \mu\mathrm{m}$. (c) What does the comparison tell you about the potential gain from adaptive optics?

**Worked solution.**
- **(a)** Scaling from $\lambda_1 = 0.5\ \mu\mathrm{m}$ to $\lambda_2 = 2.2\ \mu\mathrm{m}$ ($\lambda_2/\lambda_1 = 4.4$):

  $$\theta_{\rm seeing}(2.2\ \mu\mathrm{m}) = 0.8'' \times 4.4^{-1/5} = 0.5948'' \approx 0.59''.$$

- **(b)** Airy radius for $D = 8\ \mathrm{m}$ at $2.2\ \mu\mathrm{m}$:

  $$\theta_{\rm Airy} = \frac{1.22 \times 2.2 \times 10^{-6}\ \mathrm{m}}{8\ \mathrm{m}} = 3.355 \times 10^{-7}\ \mathrm{rad} = 0.0692'' \approx 0.069''.$$

- **(c)** Even in the K band, the seeing disk is still $0.5948 / 0.0692 = 8.60 \approx 9\times$ broader than the diffraction scale. Adaptive optics can therefore deliver a large gain in angular resolution (and point-source contrast). However, AO only corrects wavefront phase distortions; it does not remove atmospheric absorption, clouds, telluric lines, or sky background.

*Check vs official solution:* Agrees ($0.59''$; $3.36 \times 10^{-7}\ \mathrm{rad} \approx 0.069''$; factor $\sim 9$). Related: [[Atmospheric seeing]], [[Adaptive optics overview]].

---

### Problem 19. Design a near-infrared observation


**Statement.** You want to measure a faint near-infrared emission line. The line lies in a high-transmission window, but close to several OH sky lines and to a variable $\mathrm{H_2O}$ telluric feature. List the main observing choices you would make to reduce atmospheric systematics. Distinguish clearly between strategies for multiplicative transmission and additive sky emission.

**Worked solution.**
- **General / scheduling:** observe at low airmass (minimizing both $\mathrm{H_2O}$ optical depth and sky path), under low PWV if possible, and avoid saturated telluric cores. Choose a spectral setting/resolution that cleanly separates the science line from adjacent OH lines and ensures accurate wavelength calibration and stable LSF (small misregistrations leave large residuals on sharp lines).
- **Multiplicative $\mathrm{H_2O}$ transmission:** observe a telluric standard star close in time and airmass to the science target (or fit a synthetic atmospheric transmission model) to divide out $T_\lambda(X, t)$.
- **Additive OH and thermal sky emission:** use rapid nodding (e.g. ABBA along the slit), dedicated sky frames, or simultaneous sky fibres/slit regions on timescales shorter than OH variability to subtract $F_{\lambda,\rm sky}(t)$ accurately.

*Check vs official solution:* Agrees completely. Related: [[Atmospheric transparency windows]], [[Sky brightness]].

---

### Problem 20. Measure the extinction coefficient from standards


**Statement.** A standard star is measured through the same instrumental setup at two airmasses. Its instrumental magnitude is $15.30$ at $X = 1.0$ and $15.48$ at $X = 2.0$. (a) Assuming a stable night and a linear extinction law, estimate the extinction coefficient $k$. (b) Extrapolate the fitted relation to $X = 0$. What does that intercept represent observationally?

**Worked solution.**
- **(a)** From $m_{\rm inst}(X) = m_{\rm inst,0} + k X$:

  $$k = \frac{m_{\rm inst}(X_2) - m_{\rm inst}(X_1)}{X_2 - X_1} = \frac{15.48 - 15.30}{2.0 - 1.0} = 0.18\ \mathrm{mag/airmass}.$$

- **(b)** Extrapolating to $X = 0$:

  $$m_{\rm inst,0} = 15.30 - 0.18 \times 1.0 = 15.12\ \mathrm{mag}.$$

  Observationally, this intercept is the above-atmosphere magnitude of the star in the instrumental system, combining the star's true exo-atmospheric magnitude with the instrumental zero point.

*Check vs official solution:* Agrees ($0.18\ \mathrm{mag/airmass}$, $15.12$). Related: [[Atmospheric extinction]].

---

### Problem 21. A dark site is not a black sky


**Statement.** Suppose an observatory is so remote that artificial light pollution is negligible. Would the night-sky background vanish? Name the main natural or atmospheric backgrounds that remain, and explain why sky brightness still has to be measured as a function of wavelength, direction, and time.

**Worked solution.**
No, the night sky would not be black. Remaining natural backgrounds include:
- **Airglow** (upper-atmosphere chemiluminescence and recombination: OH Meinel bands in NIR, $\mathrm{[O\,I]}$ 557.7 and 630.0 nm, Na D 589 nm),
- **Zodiacal light** (sunlight scattered by interplanetary dust near the ecliptic, plus thermal dust emission in MIR),
- **Unresolved stars and galaxies** (integrated starlight / diffuse Galactic light),
- **Scattered moonlight** when the Moon is up,
- **Thermal emission** from the atmosphere and telescope at $\lambda \gtrsim 2.5\ \mu\mathrm{m}$.

Each component has a distinct spectrum, angular dependence (ecliptic latitude, Galactic latitude, zenith distance, angular distance from the Moon), and time variability (solar cycle, lunar phase, hourly OH fluctuations, ambient temperature), so sky brightness must always be measured directly rather than inferred from artificial-light maps alone.

*Check vs official solution:* Agrees completely. Related: [[Sky brightness]], [[Astronomical site selection]].

---

## Summary of checks against official solutions


All 21 worked solutions agree with `Earth_Atmosphere_Problems_Solutions.pdf`. No errors were found in the official problem solutions. Minor discrepancies exist only between the **lecture slides** and the **lecture notes / official solutions** (not in the official solutions themselves):
- **Problem 10 vs Slides 25-26:** official solution uses $A = 0.30, T_{\rm eff} = 255\ \mathrm{K}$ (giving $T_s = 288\ \mathrm{K}$ for $\varepsilon = 0.77$ and $T_{s,\max} = 303\ \mathrm{K}$ for $\varepsilon = 1$); Slides 25-26 use $A = 0.33$ (giving $285\ \mathrm{K}$ and $300\ \mathrm{K}$).
- **Problem 11 vs Slide 27:** official solution correctly gives $N+1 = (737/230)^4 \approx 105 \implies N \approx 104$; Slide 27 drops the $+1$ and writes $N \sim 105$ with $230 \times 105^{1/4} \sim 735\ \mathrm{K}$.

## Linked References


- [[2026_Earth_atmosphere]]
- [[Observational_Astrophysics_MOC]]
