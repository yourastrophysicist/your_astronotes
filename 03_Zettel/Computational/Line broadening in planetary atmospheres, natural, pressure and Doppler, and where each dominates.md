---
title: "Line broadening in planetary atmospheres, natural, pressure and Doppler, and where each dominates"
type: zettel
created: 2026-11-03
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - radiative-transfer
  - spectroscopy
  - line-profiles
---

# Line broadening in planetary atmospheres, natural, pressure and Doppler, and where each dominates

> *Natural width is negligible. Collisions give a Lorentzian that grows with pressure, thermal motion a Gaussian that grows with the square root of temperature, and in between the two convolve into a Voigt profile.*

## Three causes (slide 37)
1. Damping by loss of energy in emission, **natural** broadening, practically negligible here.
2. **Collisions**, pressure broadening.
3. **Doppler** effect of thermal velocities.

On Earth, collisions dominate below about 20 km, Doppler matters above, and both together set the shape between about 20 and 50 km (slides 37 and 46).

## Pressure broadening, Lorentz profile (slides 38 to 42)

$$k_\nu = \frac{S}{\pi}\frac{\alpha}{(\nu-\nu_0)^2+\alpha^2}, \qquad \int k_\nu\,d\nu = S .$$

Derivation: a molecule emits a harmonic wave train, a collision destroys its phase, the times between collisions follow a Poisson law, and averaging the power spectrum of truncated wave trains over the collision times gives the Lorentzian with $1/t_0 = 2\pi\alpha c$. The probability density of the free time is $(1/t_0)e^{-t/t_0}$, the slide prints $e^{t/t_0}$ (my check). Pressure and temperature dependence,

$$\alpha = \alpha_0\,\frac{p}{p_0}\left(\frac{T_0}{T}\right)^n, \qquad p_0 = 1013\ {\rm mb},\ T_0 = 273\ {\rm K},\ n = \tfrac12 \text{ to } 1 .$$

## Doppler broadening (slides 43 to 44)
$\nu = \nu_0(1 \pm v/c)$ with a Maxwell-Boltzmann distribution gives

$$k_\nu = \frac{S}{\alpha_D\sqrt\pi}\exp\!\left[-\left(\frac{\nu-\nu_0}{\alpha_D}\right)^2\right], \qquad \alpha_D = \nu_0\left(\frac{2KT}{mc^2}\right)^{1/2},$$

half-width at half maximum $\alpha_D\sqrt{\ln2}$, proportional to $\sqrt T$. The square in the exponent is missing on slide 44 (my check).

## Voigt (slides 46 to 47)
The convolution of the two. See [[Atmospheric radiative transfer equation and Voigt profile]]. On slide 47 read $x = (\nu-\nu_0)/\alpha_D$ and the prefactor of $K(x,y)$ as $y/\pi$, the slide prints "$(\nu-\nu_0)\alpha_D$" and "$t/\pi$" (my check, standard form).

**Order of magnitude (mine).** Doppler width of a CO line at 2143 cm$^{-1}$ and 300 K, $\alpha_D = 2143\sqrt{2kT/(mc^2)} \approx 2143\times 1.4\times10^{-6} \approx 3\times10^{-3}\ {\rm cm^{-1}}$. Typical pressure half-widths at 1 bar are a few $10^{-2}$ cm$^{-1}$ (order of magnitude from HITRAN, not on the slides), so collisions win at 1 bar.

## Figures

![comp 2026-11-03 p45 lorentz doppler](../../assets/images/comp_2026-11-03_p45_lorentz_doppler.png)
*Lorentz and Doppler shapes for the same intensity and width, the Lorentzian has the broad wings* (slide 45 of POD_CA26 Lecture 4)

![Voigt profile|500](https://commons.wikimedia.org/wiki/Special:FilePath/VoigtPDF.svg?width=600)
*Centred Voigt profiles with the same FWHM, the Gaussian ($\gamma = 0$) and Lorentzian ($\sigma = 0$) as the limits* ([Commons file page](https://commons.wikimedia.org/wiki/File:VoigtPDF.svg), Shiyu Ji, CC BY-SA 4.0, as used on the Wikipedia article [Voigt profile](https://en.wikipedia.org/wiki/Voigt_profile))

---

## Wikipedia definitions

- **Spectral line**. A narrow dark or bright feature in a continuous spectrum from absorption or emission in a narrow frequency range. Its width comes from natural, thermal Doppler, pressure and other broadening. ([Wikipedia](https://en.wikipedia.org/wiki/Spectral_line))
- **Voigt profile**. The convolution of a Lorentzian and a Gaussian, used for lines broadened by both collisions and thermal motion. ([Wikipedia](https://en.wikipedia.org/wiki/Voigt_profile))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-03 Computational Astrophysics, Lecture 08
- **Prof source**: POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf, slides 37, 38, 43, 44, 45, 46, 47
- [[Natural broadening Lorentzian]]
- [[Thermal Doppler broadening]]
- [[Voigt profile]]
- [[Atmospheric radiative transfer equation and Voigt profile]]
- [[Molecular energy levels, rotational and vibrational transitions and the P and R branches]]
