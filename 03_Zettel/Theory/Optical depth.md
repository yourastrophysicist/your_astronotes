---
layout: "default"
title: "Optical depth"
---
the **optical depth** is the dimensionless measure of how much light is absorbed (or scattered) along a path. central to every problem in radiative transfer.

## the definition

along a path from $s_1$ to $s_2$ at frequency $\nu$:
$$\tau_\nu = \int_{s_1}^{s_2} \kappa_\nu(s)\,ds$$

with $\kappa_\nu$ the absorption coefficient (cm$^{-1}$). units: dimensionless.

equivalent forms:
- $d\tau = \kappa\,ds$ (differential).
- $\tau = \kappa\,L$ for uniform medium of length $L$.
- $\tau = \int n\sigma\,ds$ where $n$ is the density of absorbers and $\sigma$ is their cross section.

## physical interpretation

$\tau$ is the **average number of mean free paths** along the line of sight. equivalently, $1/\kappa$ is the photon mean free path; $\tau =$ (path) / (mean free path).

probability that a photon travels a distance $\ge s$ without absorption:
$$P(s) = e^{-\kappa s} = e^{-\tau(s)}$$

so:
- $\tau \ll 1$: optically thin, photons pass freely.
- $\tau \sim 1$: borderline.
- $\tau \gg 1$: optically thick, photons absorbed.

## $\tau$ in two regimes

### atmosphere of a star

depth into the photosphere is parameterised by $\tau$. observers see the layer at $\tau = 1$ ([[Eddington-Barbier approximation]]). the surface ($\tau = 0$) is conventionally the top of the atmosphere where light escapes to vacuum.

the **photospheric temperature** $T_{\rm eff}$ is defined as $T(\tau = 2/3)$ (a Rosseland-mean-weighted definition). the photosphere thus has a $T$-vs-$\tau$ profile.

### nebular cloud

an HII region or molecular cloud has $\tau$ measured from the front face along the line of sight. for hydrogen ionisation: optical depth in the Lyman continuum determines whether ionising photons reach a given depth, setting the Strömgren sphere boundary (Strömgren sphere).

## $\tau$ in spectral lines

at a line center, $\kappa_\nu$ is much larger than in the continuum, so $\tau_{\rm line}$ at a given physical depth is much larger than $\tau_{\rm cont}$. consequence: the line "samples" a higher (cooler) layer of the atmosphere, hence appears in absorption.

curve of growth tracks how $W$ (equivalent width) grows with column density $N$:
- linear regime ($\tau_0 \ll 1$): $W \propto N$.
- saturation ($\tau_0 \sim 1$): $W \propto \sqrt{\ln N}$.
- damping wing regime ($\tau_0 \gg 1$): $W \propto \sqrt{N}$.

see [[Curve of growth]].

## $\tau$ and column density

for a non-resonance transition with line cross section $\sigma_\nu$:
$$\tau_\nu = N \sigma_\nu = N\,\frac{\pi e^2}{m_e c}\,f_{lu}\,\phi(\nu)$$
where $N$ is the column density of absorbers (cm$^{-2}$), $f_{lu}$ is the oscillator strength, and $\phi(\nu)$ is the line profile.

at line center ($\phi(\nu_0) \approx 1/\Delta\nu_D$ for a Doppler profile), $\tau_0 = N\,\pi e^2 f_{lu}/(m_e c \Delta\nu_D)$.

## $\tau$ at different wavelengths

opacity sources differ by wavelength:
- **bound-bound**: line opacity, narrow in $\nu$.
- **bound-free**: ionisation, sets continuum edges (e.g. Balmer at $3646$ Å, Lyman at $912$ Å).
- **free-free**: bremsstrahlung-like, smooth.
- **electron scattering**: Thomson, $\sigma_T = 6.65 \times 10^{-25}$ cm$^2$, smooth.

so the spectrum is the integrated effect of all these contributions, each with its own $\kappa_\nu$.

<!-- spec-figures -->
## Figures

![spec_notes_fig3-03_two_reference_systems_applied_to_describe.png](../../assets/images/spec_notes_fig3-03_two_reference_systems_applied_to_describe.png)
*Figure 3.3 of Ciroi's notes: Two reference systems applied to describe the emission/absorption processes within the gaseous cloud.* (notes p. 37)
<!-- /spec-figures -->

## see also

- [[Equation of radiative transfer]]
- [[Source function]]
- [[Eddington-Barbier approximation]]
- [[Continuum opacity sources]]
- [[Curve of growth]]
- [[Equivalent width]]
- [[Stellar atmosphere structure]]
- [[Photoelectric absorption]]
- [[Atmospheric extinction]] — extinction along atmospheric path

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 36, 38, 39, 40


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Optical depth|500](https://commons.wikimedia.org/wiki/Special:FilePath/Aerosol_Optical_Depth_%28haze%29_at_Geronimo_Creek_Observatory%2C_Texas_%281990-2016%29.jpg?width=600)
*Lead figure of the Wikipedia article Optical depth* ([Commons file page](https://commons.wikimedia.org/wiki/File:Aerosol_Optical_Depth_%28haze%29_at_Geronimo_Creek_Observatory,_Texas_%281990-2016%29.jpg), Forrest M. Mims III, CC BY-SA 4.0, as used on the Wikipedia article [Optical depth](https://en.wikipedia.org/wiki/Optical_depth))

- **Optical depth**. "In physics, optical depth or optical thickness is the natural logarithm of the ratio of incident to transmitted radiant power through a material. Thus, the larger the optical depth, the smaller the fraction of transmitted radiant power through the medium. Spectral optical depth or spectral optical thickness is the natural logarithm of the ratio of incident to transmitted spectral radiant power through a material." ([Wikipedia](https://en.wikipedia.org/wiki/Optical_depth))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Absorption coefficient and oscillator strength]]
- [[Continuum opacity sources]]
- [[Curve of growth]]
- [[Damping wings]]
- [[Eddington-Barbier approximation]]
- [[Equation of radiative transfer]]
- [[Equivalent width]]
- [[Limb darkening]]
- [[Local thermodynamic equilibrium LTE]]
- [[Source function]]
- [[Stellar atmosphere structure]]
- [[Astronomical_Spectroscopy_MOC]]

