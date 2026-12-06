---
layout: "default"
title: "Bolometric correction and effective temperature"
---
a single filter only catches part of a star's light. the rest of the SED is invisible to that band. the **bolometric correction** is the offset to convert a filter magnitude to a bolometric magnitude. the **effective temperature** is the temperature of the equivalent blackbody that would produce the star's total luminosity at its actual radius.

Source 2026: [[2026_Radiative_mechanisms_photometry]] (Deck 3 slides 73-78) (bolometric magnitude $M_{\rm bol} = 4.74 - 2.5\log_{10}(L/L_\odot)$, $R^2 T^4$ scaling, $BC = 0$ at F5, $-4$ for O and $-3$ for M stars, and why the horizontal branch is not horizontal in $M_V$).

## bolometric magnitude

defined from the total radiative output:
$$M_{\rm bol} = -2.5 \log_{10}(L/L_0)$$
with $L_0 = 3.0128 \times 10^{28}$ W (IAU 2015) so that $M_{\rm bol,\odot} = +4.74$.

bolometric magnitudes are **directly comparable to total power**, unlike single-band magnitudes which depend on filter and SED.

## bolometric correction

definition:
$$\boxed{\, BC_X \equiv M_{\rm bol} - M_X \,}$$

so $BC_V$ converts $M_V$ to $M_{\rm bol}$. by convention, $BC$ is **negative** for stars whose energy output peaks outside the V-band (e.g. very hot stars peak in UV, very cold stars in IR. in both cases $M_{\rm bol}$ is *more negative* than $M_V$, hence $BC < 0$).

values for V-band:
- O5 V: $BC_V \approx -4.1$ (peak is in UV).
- B0 V: $BC_V \approx -2.7$.
- A0 V (Vega): $BC_V \approx -0.3$.
- G2 V (Sun): $BC_V \approx -0.07$ (V is very close to bolometric peak).
- M0 V: $BC_V \approx -1.2$ (peak in NIR).
- M5 III: $BC_V \approx -1.7$.

so the Sun is a special case where V is very close to bolometric. for very hot or very cold stars, V misses most of the light.

bolometric corrections are tabulated as a function of $T_{\rm eff}$ and surface gravity. standard refs are Bessell, Castelli, Plez 1998.

## effective temperature

defined by the Stefan-Boltzmann formula:
$$\boxed{\, L = 4\pi R^2 \sigma_{SB}\, T_{\rm eff}^4 \,}$$

so $T_{\rm eff}$ is the temperature of a blackbody that would produce the **same bolometric flux per unit surface area** as the actual star. it is **not** the surface temperature in any literal thermodynamic sense. the photosphere has a $T(\tau)$ profile and $T_{\rm eff}$ is just the integral.

for the Sun: $T_{\rm eff} = 5772$ K, but the visible-light photosphere temperature ranges from $4400$ to $6600$ K depending on optical depth.

## linking $T_{\rm eff}$, $L$, $R$, and color

three observables and three unknowns:
- if you know $T_{\rm eff}$ and $L$, you get $R$.
- if you know $L$ and $R$, you get $T_{\rm eff}$.
- if you know $T_{\rm eff}$ and $R$, you get $L$.

practical chain:
1. **spectral type** $\to$ $T_{\rm eff}$ via empirical calibrations (e.g. de Jager-Nieuwenhuijzen 1987 for OB, Casagrande 2010 for FGK).
2. **distance** + **apparent magnitude** $\to$ $M_X$.
3. **$BC_X(T_{\rm eff})$** $\to$ $M_{\rm bol}$ $\to$ $L$.
4. $L$ + $T_{\rm eff}$ $\to$ $R$ via Stefan-Boltzmann.

this is the standard way to populate the [[HR diagram]] with both luminosity and radius.

## modern alternative - SED fitting

instead of using $BC$, fit a model spectrum (Kurucz, PHOENIX, BT-Settl) to multi-band photometry directly. recovers $T_{\rm eff}$, $\log g$, $[Fe/H]$, and integrated $L$ in one Bayesian step. requires good filter throughput knowledge and reliable model atmospheres.

## worked example

the Sun has $M_V = 4.83$ and $BC_V = -0.09$, so $M_{\rm bol} = 4.74$.

a B star with $M_V = 0.0$ and $BC_V = -2.0$ has $M_{\rm bol} = -2.0$, and

$$\frac{L}{L_\odot} = 10^{0.4\,(4.74 + 2.0)} = 10^{2.70} \approx 500$$

without the correction I would have said 85.

## where it goes wrong

- the correction is close to zero for F and G stars and strongly negative for both very hot and very cool stars.
- the sign convention. here $M_{\rm bol} = M_V + BC_V$ with $BC_V \le 0$.
- $T_{\rm eff}$ is not the temperature of a particular layer. it is the temperature of the blackbody with the same $L$ and $R$.

## see also

- [[Magnitudes and photometric systems]]
- [[Stellar scaling relations]]
- [[HR diagram]]
- [[Stellar spectra and spectral classification]]
- [[Planck law Wien Stefan-Boltzmann]]
- [[Specific intensity flux luminosity]]
- [[Filter systems and bandpasses]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_rad-073.png](../../assets/images/obs_rad-073.png)
*Bolometric magnitude m_bol and absolute bolometric magnitude M_bol.*

![obs_rad-074.png](../../assets/images/obs_rad-074.png)
*Bolometric correction BC definition: BC = m_bol - m_V = M_bol - M_V (IAU sign convention).*

![obs_rad-075.png](../../assets/images/obs_rad-075.png)
*Solar values: M_bol,Sun = 4.74 mag, L_Sun = 3.828 x 10^33 erg/s.*

![obs_rad-076.png](../../assets/images/obs_rad-076.png)
*Bolometric correction as function of spectral type and effective temperature.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Bolometric correction|500](https://commons.wikimedia.org/wiki/Special:FilePath/Bolometrische_Korrektur_versus_Spektraltyp.png?width=600)
*Lead figure of the Wikipedia article Bolometric correction* ([Commons file page](https://commons.wikimedia.org/wiki/File:Bolometrische_Korrektur_versus_Spektraltyp.png), Michael Oestreicher, CC BY-SA 4.0, as used on the Wikipedia article [Bolometric correction](https://en.wikipedia.org/wiki/Bolometric_correction))

- **Bolometric correction**. "In astronomy, the bolometric correction is the correction made to the absolute visual magnitude of an object in order to convert it to an absolute bolometric magnitude. It is large for stars which radiate most of their energy outside of the visible range. A uniform scale for the correction has not yet been standardized." ([Wikipedia](https://en.wikipedia.org/wiki/Bolometric_correction))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Color indices]]
- [[Continuum opacity sources]]
- [[Eddington-Barbier approximation]]
- [[Filter systems and bandpasses]]
- [[Limb darkening]]
- [[Planck law Wien Stefan-Boltzmann]]
- [[Thermal continuum from stellar photosphere]]
- [[Why the Sequence OBAFGKM]]
- [[Observational_Astrophysics_MOC]]

