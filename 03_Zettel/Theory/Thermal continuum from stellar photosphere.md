---
layout: "default"
title: "Thermal continuum from stellar photosphere"
---
a stellar continuum is, to first order, a **modified Planck spectrum**. the modification comes from the wavelength-dependent opacity of the photosphere, which shifts the depth at which $\tau = 1$ (and hence the emergent temperature).

## the simple Planck approximation

at the photospheric temperature $T_{\rm eff}$:
$$F_\nu^{\rm star} \approx \pi B_\nu(T_{\rm eff})$$

(integrated over the visible hemisphere of a star at distance $d$, divided by $d^2$).

this is the **zeroth-order** stellar continuum: a single $T$ Planck curve. it has:
- **Wien peak** at $\lambda_{\rm peak} = 2898\,\mu$m K $/T$. for the Sun ($T = 5800$ K), peak at $\sim 500$ nm.
- **Rayleigh-Jeans tail** at long $\lambda$: $F_\nu \propto \nu^2$.
- **Wien cutoff** at short $\lambda$: $F_\nu \propto \nu^3 e^{-h\nu/k_BT}$.

## the modifications from opacity

real stellar continua deviate from $B_\nu(T)$ for several reasons:

### opacity-dependent emergent depth
each frequency emerges from a different depth (where $\tau_\nu = 1$). different depths have different $T$. so $F_\nu \propto B_\nu(T(\tau_\nu = 1))$ which varies with $\nu$.

modulates the spectrum: bands of higher opacity (e.g. H bound-free at the Balmer edge) emit from cooler upper layers, hence lower flux there.

### bound-free continuum edges
at $\lambda \le 3646$ Å (Balmer edge), H I bound-free opacity kicks in $\to$ light from cooler upper layers $\to$ **continuum drop** (Balmer jump). visible in A and F stars.

similarly: Lyman edge (912 Å), Paschen edge (8203 Å), etc. each is a discontinuity in the emergent continuum.

### line blanketing
in cool stars, millions of metal lines absorb optical-UV photons and re-emit at IR. effectively reduces the visible continuum by $\sim 10\%$ to $50\%$ in the blue. results in a **redder** SED than a pure blackbody.

### H$^-$ ion
in cool stars, the dominant continuum opacity. H$^-$ has a very broad bound-free continuum peaking near $1\,\mu$m, with a smooth wavelength dependence. modulates the optical-NIR slope.

## consequence: stellar continua are NOT simple blackbodies

| star type | dominant deviation from Planck |
|---|---|
| O, B | electron scattering, helium edges |
| A | Balmer + Paschen jumps prominent |
| F-G (Sun) | line blanketing in blue, H$^-$ in red |
| K-M | molecular bands (TiO, VO) carve out optical |

modern stellar atmosphere codes (PHOENIX, MARCS, ATLAS9) include all these effects. the resulting **synthetic spectra** are tabulated in libraries (Castelli-Kurucz, BT-Settl) used by population synthesis codes ([[SPS code families]]).

## bolometric flux

integrating over all $\nu$ gives the bolometric flux:
$$F_{\rm bol} = \int F_\nu d\nu = \sigma_{SB} T_{\rm eff}^4$$

(Stefan-Boltzmann integrated.) this is the basis of $T_{\rm eff}$ definition: temperature of equivalent blackbody producing the same bolometric flux per unit area.

## the consequence for photometry

photometric magnitudes depend on the convolution of $F_\lambda$ with filter throughput. the deviations from Planck contribute to the **bolometric correction** ([[Bolometric correction and effective temperature]]). for the Sun, $BC_V \approx -0.07$, very small. for an O5 star, $BC_V \approx -4.1$ (most light in UV).

<!-- spec-figures -->
## Figures

![spec_notes_fig8-02_black_body_spectrum_of_increasing_temperatures.png](../../assets/images/spec_notes_fig8-02_black_body_spectrum_of_increasing_temperatures.png)
*Figure 8.2 of Ciroi's notes: Black-body spectrum of increasing temperatures. The dashed lines indicate the hydrogen ionization potential ($13.6$ eV) and the helium first ionization potential ($24.6$ eV).* (notes p. 105)

![wiki_Highest_resolution_photo_of_Sun_NSF_as_of_January_20_2020.png](../../assets/images/wiki_Highest_resolution_photo_of_Sun_NSF_as_of_January_20_2020.png)
*lead figure of the Wikipedia article [Photosphere](https://en.wikipedia.org/wiki/Photosphere). [Highest resolution photo of Sun (NSF) as of January 20, 2020.jpg](https://commons.wikimedia.org/wiki/File:Highest_resolution_photo_of_Sun_%28NSF%29_as_of_January_20%2C_2020.jpg), NSO/AURA/NSF, CC BY 4.0, via Wikimedia Commons.*
<!-- /spec-figures -->

## see also

- [[Continuum opacity sources]]
- [[Equation of radiative transfer]]
- [[Eddington-Barbier approximation]]
- [[Source function]]
- [[Stellar atmosphere structure]]
- [[Planck law Wien Stefan-Boltzmann]]
- [[Bolometric correction and effective temperature]]
- [[Hydrogen spectral series]]
- [[Single stellar population SSP]]
- [[SPS code families]]

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 82, 86, 87, 114


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Photosphere|500](https://commons.wikimedia.org/wiki/Special:FilePath/Highest_resolution_photo_of_Sun_%28NSF%29_as_of_January_20%2C_2020.jpg?width=600)
*Lead figure of the Wikipedia article Photosphere* ([Commons file page](https://commons.wikimedia.org/wiki/File:Highest_resolution_photo_of_Sun_%28NSF%29_as_of_January_20,_2020.jpg), NSO/AURA/NSF, CC BY 4.0, as used on the Wikipedia article [Photosphere](https://en.wikipedia.org/wiki/Photosphere))

- **Photosphere**. "The photosphere is a star's outer shell from which light is radiated. It extends into a star's surface until the plasma becomes opaque, equivalent to an optical depth of approximately 2⁄3, or equivalently, a depth from which 50% of light will escape without being scattered. Stars, except perhaps neutron stars, have no solid or liquid surface." ([Wikipedia](https://en.wikipedia.org/wiki/Photosphere))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Astronomical_Spectroscopy_MOC]]

