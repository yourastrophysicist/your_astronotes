---
layout: "default"
title: "Blackbody radiation and Stefan-Boltzmann"
---
a **blackbody** (corpo nero) is an idealized physical object that absorbs 100% of all incident electromagnetic radiation, reflecting and transmitting none. when in thermodynamic equilibrium at temperature $T$, a blackbody emits a continuous spectrum whose shape and intensity depend **solely on its temperature $T$**, completely independent of the composition or shape of the emitter.

Source 2026: [[2026_Radiative_mechanisms_photometry]] (Deck 3 slides 16-31) (Planck law, photon form, greybody, Stefan-Boltzmann) and slide 88 (thermal equilibrium $S_\nu = B_\nu(T)$).

![radiative-15.png](../../assets/images/radiative-15.png)

---

## Kirchhoff's law of thermal radiation

Gustav Kirchhoff proved in 1859 that for any body in thermodynamic equilibrium, the ratio between the emission coefficient $j_\nu$ and absorption coefficient $\alpha_\nu$ is a universal function of frequency and temperature:
$$\boxed{\, \frac{j_\nu}{\alpha_\nu} = B_\nu(T) \,}$$
where $B_\nu(T)$ is the Planck function. a good absorber is necessarily an equally good emitter.

![radiative-16.png](../../assets/images/radiative-16.png)

---

## Planck's radiation law

Max Planck solved the ultraviolet catastrophe in 1900 by hypothesizing that energy states of atomic oscillators are quantized in units of $E = h\nu$. 

the specific intensity of blackbody radiation as a function of frequency $\nu$ is:
$$\boxed{\, B_\nu(T) = \frac{2h\nu^3}{c^2} \frac{1}{e^{\frac{h\nu}{k_B T}} - 1} \qquad [\text{W m}^{-2}\text{ Hz}^{-1}\text{ sr}^{-1}] \,}$$

in terms of wavelength $\lambda$ (using $\lvert B_\lambda d\lambda\rvert = \lvert B_\nu d\nu\rvert$ with $\nu = c/\lambda$):
$$\boxed{\, B_\lambda(T) = \frac{2hc^2}{\lambda^5} \frac{1}{e^{\frac{hc}{\lambda k_B T}} - 1} \qquad [\text{W m}^{-2}\text{ m}^{-1}\text{ sr}^{-1}] \,}$$

![radiative-17.png](../../assets/images/radiative-17.png)

### properties of Planck curves
1. **continuous**: smoothly defined across all wavelengths.
2. **non-intersecting**: as temperature increases, the Planck curve at higher $T$ sits strictly above the curve at lower $T$ at **all** wavelengths. a hotter body emits more radiation per unit area at every wavelength than a colder body.
3. **peak shift**: as temperature increases, the peak of the emission shifts toward higher frequencies / shorter wavelengths.

![radiative-18.png](../../assets/images/radiative-18.png)

---

## Wien's displacement law

the peak wavelength $\lambda_{\text{max}}$ of the Planck function $B_\lambda(T)$ is obtained by setting $\frac{dB_\lambda}{d\lambda} = 0$. defining $x \equiv \frac{hc}{\lambda k_B T}$, the extremum satisfies $5(1 - e^{-x}) = x$, whose numerical root is $x \approx 4.9651$.

this yields **Wien's displacement law**:
$$\boxed{\, \lambda_{\text{max}} \, T = b \approx 2.89777 \times 10^{-3} \text{ m K} \approx 2898 \, \mu\text{m K} \,}$$

### astrophysical benchmarks
- **the Sun ($T \approx 5800$ K)**: $\lambda_{\text{max}} \approx 2.9 \times 10^{-3} / 5800 \approx 500$ nm (green-yellow visible light).
- **hot O-star ($T \approx 30,000$ K)**: $\lambda_{\text{max}} \approx 97$ nm (far ultraviolet).
- **cool M-dwarf ($T \approx 3000$ K)**: $\lambda_{\text{max}} \approx 970$ nm (near infrared).
- **cosmic microwave background (CMB, $T = 2.725$ K)**: $\lambda_{\text{max}} \approx 1.06$ mm (microwave/sub-mm).

![radiative-19.png](../../assets/images/radiative-19.png)

---

## Stefan-Boltzmann law and stellar luminosity

integrating the Planck intensity over all angles and frequencies gives the total flux emitted by a blackbody surface:
$$F = \pi \int_0^\infty B_\nu(T) \, d\nu = \sigma T^4$$

where the **Stefan-Boltzmann constant** $\sigma$ is:
$$\sigma = \frac{2\pi^5 k_B^4}{15 c^2 h^3} \approx 5.6704 \times 10^{-8} \text{ W m}^{-2}\text{ K}^{-4}$$

for a spherical star of radius $R$:
$$\boxed{\, L = 4\pi R^2 \sigma T_{\text{eff}}^4 \,}$$

this defines the star's **effective temperature** $T_{\text{eff}}$: the temperature of an ideal blackbody that would radiate the same total luminosity per unit surface area as the real star.

![radiative-20.png](../../assets/images/radiative-20.png)

![radiative-21.png](../../assets/images/radiative-21.png)

---

## asymptotic limits of the Planck distribution

### 1. Rayleigh-Jeans law (low frequencies / long wavelengths - $h\nu \ll k_B T$)
expanding the exponential $e^x \approx 1 + x$:
$$B_\nu(T) \approx \frac{2\nu^2 k_B T}{c^2} = \frac{2 k_B T}{\lambda^2}$$
- linear in temperature $T$ and quadratic in frequency $\nu^2$.
- fundamental in **radio astronomy**, allowing radio astronomers to define the **brightness temperature** $T_b \equiv \frac{c^2 I_\nu}{2 k_B \nu^2}$.

![radiative-22.png](../../assets/images/radiative-22.png)

### 2. Wien's approximation (high frequencies / short wavelengths - $h\nu \gg k_B T$)
neglecting the $-1$ in the denominator:
$$B_\nu(T) \approx \frac{2h\nu^3}{c^2} e^{-\frac{h\nu}{k_B T}}$$
- exponential cutoff describing the high-energy photon tail.

### 3. photon form and greybody (Cassata 2026 slides 26-27)
- dividing by photon energy $h\nu = hc/\lambda$ changes the power-law prefactor: $N_\lambda(T) = \frac{2c}{\lambda^4}(e^{hc/\lambda k_B T}-1)^{-1}$ and $N_\nu(T) = \frac{2\nu^2}{c^2}(e^{h\nu/k_B T}-1)^{-1}$.
- a **greybody** has $G_\lambda = \epsilon(\lambda) B_\lambda(T)$ with emissivity $\epsilon(\lambda) < 1$: constant $\epsilon$ leaves the peak unchanged, whereas $\epsilon_\lambda = \epsilon_0 (\lambda/\lambda_0)^{-\beta}$ shifts the peak to shorter wavelengths.

![radiative-23.png](../../assets/images/radiative-23.png)

---

## color temperature vs effective temperature

real stars are not perfect blackbodies because their atmospheres have wavelength-dependent opacities (absorption lines, bound-free edges, dust). astronomers define:
- **effective temperature** $T_{\text{eff}}$: derived from total integrated bolometric flux ($F = \sigma T_{\text{eff}}^4$).
- **color temperature** $T_c$: temperature of a blackbody whose spectrum best matches the observed slope/color across a specific bandpass (e.g. $B-V$).
- **brightness temperature** $T_b$: temperature from the Rayleigh-Jeans equation for monochromatic intensity.

![radiative-24.png](../../assets/images/radiative-24.png)

---

## where it goes wrong

- a star is not a perfect blackbody. lines and the Balmer jump remove flux, so $T_{\rm eff}$ is defined through $L$ and $R$, not through the shape.
- the peak of $B_\lambda$ and the peak of $B_\nu$ are at different wavelengths. $\lambda_{\max}T = 2.898 \times 10^{-3}$ m K holds for $B_\lambda$ only.
- the Rayleigh-Jeans form is valid only for $h\nu \ll k_BT$. using it in the optical for a cool star is wrong.

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Electromagnetic radiation basics]]
- [[Radiation quantities and inverse square law]]
- [[Stellar spectra and spectral classification]]
- [[HR diagram]]
- [[Cosmic_inventory_photons]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_rad-017.png](../../assets/images/obs_rad-017.png)
*Blackbody radiation: thermodynamic equilibrium cavity radiation.*

![obs_rad-018.png](../../assets/images/obs_rad-018.png)
*Planck radiation law B_nu(T) and B_lambda(T).*

![obs_rad-019.png](../../assets/images/obs_rad-019.png)
*Rayleigh-Jeans law at low frequencies (h nu << k_B T).*

![obs_rad-020.png](../../assets/images/obs_rad-020.png)
*Wien approximation at high frequencies (h nu >> k_B T).*

![obs_rad-021.png](../../assets/images/obs_rad-021.png)
*Stefan-Boltzmann law: integration over all frequencies, F = sigma T^4.*

![obs_rad-022.png](../../assets/images/obs_rad-022.png)
*Stefan-Boltzmann constant sigma = 2 pi^5 k_B^4 / (15 c^2 h^3).*

![obs_rad-023.png](../../assets/images/obs_rad-023.png)
*Stellar luminosity formula: L = 4 pi R^2 sigma T_eff^4.*

![obs_rad-024.png](../../assets/images/obs_rad-024.png)
*Effective temperature T_eff definition for stars.*

![obs_rad-025.png](../../assets/images/obs_rad-025.png)
*Blackbody radiation curves across stellar temperatures (3000 K to 30000 K).*

![obs_rad-026.png](../../assets/images/obs_rad-026.png)
*Brightness temperature T_b and color temperature T_c.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Stefan–Boltzmann law|500](https://commons.wikimedia.org/wiki/Special:FilePath/Stefan_Boltzmann_001.svg?width=600)
*Lead figure of the Wikipedia article Stefan–Boltzmann law* ([Commons file page](https://commons.wikimedia.org/wiki/File:Stefan_Boltzmann_001.svg), Netheril96, CC BY-SA 3.0, as used on the Wikipedia article [Stefan–Boltzmann law](https://en.wikipedia.org/wiki/Stefan%E2%80%93Boltzmann_law))

- **Stefan–Boltzmann law**. "The Stefan–Boltzmann law, also known as Stefan's law, describes the intensity of the thermal radiation emitted by matter in terms of that matter's temperature. It is named for Josef Stefan, who empirically derived the relationship, and Ludwig Boltzmann who derived the law theoretically." ([Wikipedia](https://en.wikipedia.org/wiki/Stefan%E2%80%93Boltzmann_law))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Cosmic_inventory_photons_derivation]]
- [[Electromagnetic radiation basics]]
- [[Magnitudes and photometric systems]]
- [[Planck law Wien Stefan-Boltzmann]]
- [[Radiation quantities and inverse square law]]
- [[Specific intensity flux luminosity]]
- [[Stellar spectra and spectral classification]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Astrophysics_MOC]]

