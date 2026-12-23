---
layout: "default"
title: "Specific intensity flux luminosity"
---
these are the four fundamental radiometric quantities, ranked from most local (intensity) to most global (luminosity). every observational measurement is one of them, dressed up in some practical unit.

Source 2026: [[2026_Radiative_mechanisms_photometry]] (Deck 3 slides 1-9) (radiation field parameters and inverse-square law) and slides 85-88 (radiative transfer equation with extinction coefficient $\alpha_\nu$).

## specific intensity $I_\nu$

energy per unit area per unit time per unit solid angle per unit frequency:

$$I_\nu = \frac{dE}{dA\, dt\, d\Omega\, d\nu}$$

units: erg s$^{-1}$ cm$^{-2}$ sr$^{-1}$ Hz$^{-1}$.

the most fundamental: it specifies the radiation field at a point in a direction at a frequency. crucially, **$I_\nu$ is conserved along a ray** in vacuum:

$$\frac{dI_\nu}{ds} = 0\quad\text{in free space}$$

this is why surface brightness of a resolved object is *independent of distance* in Euclidean space (in cosmology, redshift breaks this: $I_\nu^{\rm obs} = I_\nu^{\rm rest}/(1+z)^4$, see [[Surface brightness dimming]]).

## flux $F_\nu$ and bolometric flux $F$

energy per unit area per unit time per unit frequency:

$$F_\nu = \int I_\nu \cos\theta\, d\Omega$$

units: erg s$^{-1}$ cm$^{-2}$ Hz$^{-1}$, or jansky ($1$ Jy $= 10^{-23}$ erg s$^{-1}$ cm$^{-2}$ Hz$^{-1}$).

bolometric flux (integrated over frequency):

$$F = \int_0^\infty F_\nu\, d\nu$$

units: erg s$^{-1}$ cm$^{-2}$ or W m$^{-2}$.

flux is what a small detector measures. it depends on the source distance via $F \propto 1/d^2$ for isotropic emission.

## luminosity $L$

total power radiated by a source:

$$L = \int F\, dA$$

integrated over a closed surface around the source.

units: erg s$^{-1}$ or W.

intrinsic property of the source. the relation to flux:

$$\boxed{\, F = \frac{L}{4\pi d^2} \,}$$

the inverse-square law for isotropic emission. used everywhere.

## radiation density $u_\nu$

energy per unit volume per unit frequency:

$$u_\nu = \frac{4\pi}{c} \langle I_\nu\rangle$$

relevant for thermodynamic problems (CMB, stellar interiors). the bolometric:

$$u = \int u_\nu\, d\nu$$

for a blackbody, $u = aT^4$ with $a = 4\sigma_{SB}/c$. see [[Blackbody radiation and Stefan-Boltzmann]].

## a worked relation

for a uniformly emitting spherical source of radius $R$ at temperature $T$, surface brightness $B_\nu(T)$:

$$L_\nu = 4\pi R^2 \cdot \pi B_\nu(T) = 4\pi^2 R^2 B_\nu(T)$$

$$L = \int L_\nu d\nu = 4\pi R^2 \sigma_{SB} T^4$$

this is **the** stellar luminosity formula. flux at distance $d$:

$$F = \frac{L}{4\pi d^2} = \left(\frac{R}{d}\right)^2 \sigma_{SB} T^4$$

## summary table

| quantity | symbol | units | depends on distance? |
|---|---|---|---|
| specific intensity | $I_\nu$ | erg/s/cm$^2$/sr/Hz | no (in vacuum, no cosmology) |
| flux density | $F_\nu$ | erg/s/cm$^2$/Hz | yes, $\propto 1/d^2$ |
| flux (bolometric) | $F$ | erg/s/cm$^2$ | yes, $\propto 1/d^2$ |
| luminosity | $L$ | erg/s | no, intrinsic |
| radiation density | $u_\nu$ | erg/cm$^3$/Hz | depends |

## see also

- [[Blackbody radiation and Stefan-Boltzmann]]
- [[Magnitudes and photometric systems]]
- [[Distance modulus]]
- [[Luminosity distance]] — the cosmological generalisation
- [[Surface brightness dimming]]
- [[Electromagnetic radiation basics]]
- [[Luminosity and Flux for -Instrumentations]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs rad-001](../../assets/images/obs_rad-001.png)
*Lecture 3: Photometric concepts and radiative mechanisms.*

![obs rad-002](../../assets/images/obs_rad-002.png)
*Specific intensity I_nu: definition per unit area, time, frequency, solid angle.*

![obs rad-003](../../assets/images/obs_rad-003.png)
*Conservation of specific intensity along rays in vacuum: d I_nu / d s = 0.*

![obs rad-004](../../assets/images/obs_rad-004.png)
*Flux F_nu: integral of specific intensity over hemisphere, F_nu = int I_nu cos theta d Omega.*

![obs rad-005](../../assets/images/obs_rad-005.png)
*Luminosity L: total radiated power across closed bounding surface.*

![obs rad-006](../../assets/images/obs_rad-006.png)
*Inverse square law: F = L / (4 pi d^2) for isotropic sources.*

![obs rad-007](../../assets/images/obs_rad-007.png)
*Surface brightness and independence of distance for resolved sources.*

![obs rad-008](../../assets/images/obs_rad-008.png)
*Mean intensity J_nu: angle-averaged intensity.*

![obs rad-009](../../assets/images/obs_rad-009.png)
*Radiation pressure P_rad = (1/c) int I_nu cos^2 theta d Omega.*

![obs rad-010](../../assets/images/obs_rad-010.png)
*Energy density u_nu = (1/c) int I_nu d Omega.*

![obs rad-011](../../assets/images/obs_rad-011.png)
*Radiation field tensors and moments.*

![obs rad-012](../../assets/images/obs_rad-012.png)
*Emission coefficient j_nu and absorption coefficient alpha_nu.*

![obs rad-013](../../assets/images/obs_rad-013.png)
*Source function S_nu = j_nu / alpha_nu.*

![obs rad-014](../../assets/images/obs_rad-014.png)
*Radiative transfer equation: d I_nu / d tau_nu = I_nu - S_nu.*

![obs rad-015](../../assets/images/obs_rad-015.png)
*Formal solution of radiative transfer equation.*

![obs rad-016](../../assets/images/obs_rad-016.png)
*Optically thin (tau << 1) vs optically thick (tau >> 1) limits.*



## Linked References

- [[Bolometric correction and effective temperature]]
- [[Dilution factor]]
- [[Equation of radiative transfer]]
- [[Planck law Wien Stefan-Boltzmann]]
- [[Pogson magnitudes and flux relation]]
- [[Observational_Astrophysics_MOC]]


