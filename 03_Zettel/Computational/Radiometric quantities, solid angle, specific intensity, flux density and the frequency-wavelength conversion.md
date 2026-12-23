---
title: "Radiometric quantities, solid angle, specific intensity, flux density and the frequency-wavelength conversion"
type: zettel
created: 2026-11-03
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - radiative-transfer
  - radiometry
---

# Radiometric quantities, solid angle, specific intensity, flux density and the frequency-wavelength conversion

> *Intensity is energy per area, time, wavelength and solid angle. Flux density is its normal component summed over a hemisphere, and for isotropic radiation it is just pi times the intensity.*

## Wavelength, frequency, wavenumber (slide 5)
$\lambda = c/\tilde\nu$, and in the infrared the wavenumber $\nu = \tilde\nu/c = 1/\lambda$ is customary. $10\ \mu{\rm m}$ is $1000\ {\rm cm^{-1}}$. Note the deck's notation, $\tilde\nu$ is frequency and $\nu$ is wavenumber, following Liou.

## Solid angle (slides 6 to 7)

$$\Omega = \frac{\sigma}{r^2}, \qquad d\Omega = \sin\theta\,d\theta\,d\phi,$$

in steradians, $4\pi$ sr for the whole sphere.

## Specific intensity (slide 8)
The energy $dE_\lambda$ in $d\lambda$ and $dt$ through $dA$ into $d\Omega$ at angle $\theta$ to the normal,

$$dE_\lambda = I_\lambda\cos\theta\,dA\,d\Omega\,d\lambda\,dt .$$

$\cos\theta\,dA$ is the area seen by the beam.

## Flux density (slides 9 to 11)

$$F_\lambda = \int_\Omega I_\lambda\cos\theta\,d\Omega = \int_0^{2\pi}\!\!\int_0^{\pi/2} I_\lambda\cos\theta\sin\theta\,d\theta\,d\phi, \qquad F_\lambda = \pi I_\lambda \ \text{(isotropic)} .$$

Total $F = \int_0^\infty F_\lambda\,d\lambda$, power $f = \int_A F\,dA$. From $\tilde\nu = c/\lambda$, $\lvert F_{\tilde\nu}\rvert = (\lambda^2/c)F_\lambda$ and the same for $I$. The slides write $F_{\tilde\nu} = -(\lambda^2/c)F_\lambda$, the minus only records that $d\lambda$ and $d\tilde\nu$ have opposite signs, the densities themselves are positive (my check).

Names (slide 11): flux density from a surface is the emittance, intensity is also radiance or brightness, the total flux from an emitting body is its luminosity. Slide 12 tabulates symbols, dimensions and units.

**Check (mine).** $\int_0^{2\pi}\\!\int_0^{\pi/2}\cos\theta\sin\theta\,d\theta\,d\phi = 2\pi\cdot\tfrac12 = \pi$, hence $F = \pi I$.

## Figures

![comp 2026-11-03 p07 solid angle](../../assets/images/comp_2026-11-03_p07_solid_angle.png)
*Solid angle in polar coordinates and a pencil of radiation through $dA$* (slide 7 of POD_CA26 Lecture 4)

![comp 2026-11-03 p12 radiometric units](../../assets/images/comp_2026-11-03_p12_radiometric_units.png)
*Symbols, dimensions and units of the radiometric quantities* (slide 12 of POD_CA26 Lecture 4)

![One steradian|400](https://commons.wikimedia.org/wiki/Special:FilePath/Solid_Angle,_1_Steradian.svg?width=500)
*An area on a sphere equal to the radius squared subtends one steradian from the centre* ([Commons file page](https://commons.wikimedia.org/wiki/File:Solid_Angle,_1_Steradian.svg), Andy Anderson, CC BY-SA 4.0, as used on the Wikipedia article [Solid angle](https://en.wikipedia.org/wiki/Solid_angle))

---

## Wikipedia definitions

- **Solid angle**. How much of the field of view from a point an object covers, the area it projects on a unit sphere, $\Omega = A/r^2$, in steradians. ([Wikipedia](https://en.wikipedia.org/wiki/Solid_angle))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-03 Computational Astrophysics, Lecture 08
- **Prof source**: POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf, slides 5, 6, 7, 8, 9, 11, 12
- [[Specific intensity and flux density]]
- [[Specific intensity flux luminosity]]
- [[Beer-Bouguer-Lambert law and Schwarzschild's equation, extinction and thermal emission along a path]]
