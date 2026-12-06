---
layout: "default"
title: "Equivalent width"
---
the **equivalent width** $W$ is a single-number summary of an absorption (or emission) line strength: the width of a rectangle with the same area as the line, measured against the local continuum.

## the definition

$$\boxed{\, W_\lambda = \int \left(1 - \frac{F_\lambda}{F_c}\right)\,d\lambda \,}$$

where $F_\lambda$ is the observed flux and $F_c$ is the local continuum. units: Å (or sometimes mÅ).

interpretation: if you took all the absorbed flux and concentrated it into a perfectly black, infinitely deep rectangular line, $W$ is the rectangle's width.

equivalent definition in frequency: $W_\nu = \int (1 - F_\nu/F_c) d\nu$, units of Hz.

## why it's useful

- **insensitive to spectral resolution**: a line resolved at $R = 1000$ vs $R = 100\,000$ has the same $W$, since the integrated absorbed flux is conserved.
- **cleanly compares lines**: line strengths from different instruments are directly comparable via $W$.
- **physical interpretation**: in the optically thin regime, $W \propto N \cdot f$ (column density × oscillator strength).

## the curve of growth

$W$ vs column density $N$ is the **curve of growth** (see [[Curve of growth]]). three regimes:

1. **linear** ($\tau_0 \ll 1$): $W \propto N$. line grows as you add absorbers. depth increases linearly. easy abundance work.
2. **saturation** ($\tau_0 \sim 1$): $W \propto \sqrt{\ln N}$. line core saturates near zero flux. further $N$ deepens the wings only slowly.
3. **damping** ($\tau_0 \gg 1$): $W \propto \sqrt{N}$. damping wings of the Lorentzian take over. line continues to grow but slowly.

practical: if $W$ is small ($< 50$ mÅ), the line is in linear regime, abundance from $W$ is reliable. if $W$ is large ($> 200$ mÅ), saturation, harder to extract $N$ without modelling.

## measuring $W$

practical issues:
- **continuum placement**: a $1\%$ error in continuum level becomes a $\sim 100$ mÅ error in $W$ for shallow lines. central source of error.
- **blends**: nearby lines contribute to the integral. fit and subtract neighbours.
- **rotational broadening**: distributes the absorbed flux, but doesn't change $W$.
- **macroturbulence**: same.
- **thermal broadening**: same.

since broadening only redistributes the absorbed flux without changing the integrated absorption, $W$ is **conserved** under broadening. a strict consequence of the integration.

## sample values

| line | star | $W$ (mÅ) |
|---|---|---|
| H$\alpha$ | F0 V | $\sim 1500$ |
| H$\alpha$ | G2 V (Sun) | $\sim 600$ |
| H$\alpha$ | M0 V | $\sim 400$ |
| Na D | M0 V | $\sim 6000$ |
| Mg I b | G2 V | $\sim 600$ |
| Ca II K | G2 V | $\sim 20\,000$ (very strong, wing-dominated) |

values vary by stellar type and metallicity. line lists like Moore 1972 or NIST tabulate solar $W$ values for thousands of lines.

## emission lines - negative $W$

for an emission line, $F_\lambda > F_c$, so the integrand is negative. by convention, $W$ for emission lines is reported as a positive number with a sign convention. typical: $W(H\alpha) \sim -50$ to $-1000$ Å for emission-line galaxies.

<!-- ciroi-sync -->
## In Ciroi's notes

Ciroi (notes p. 42, notes p. 43):
- The **line depth** is $R_\lambda = [I_c(0) - I_\lambda(0)]/I_c(0)$. With Eddington-Barbier, $I_c(0) \approx B_\lambda(T_{\rm eff})$ and $I_\lambda(0) = B_\lambda(T_1)$, $T_1 = T(\tau_\lambda = 2/3)$, so $R_\lambda = 1 - B_\lambda(T_1)/B_\lambda(T_{\rm eff})$. Weak line, $k_\lambda \approx k_c$, $R_\lambda \approx 0$. Strong line, $k_c \ll k_\lambda$, $R_\lambda \approx 1$. The continuum forms deeper and hotter, the line higher and cooler.
- The **equivalent width** is the width of a rectangle as high as the continuum with the same area as the line (Fig. 4.2). It does not depend on the flux calibration, so it works when the calibration is missing or uncertain.
- EW ratios are only meaningful for lines close in wavelength.
- The EW has nothing to do with the real width of the line, which is measured by the FWHM.
<!-- /ciroi-sync -->

<!-- spec-figures -->
## Figures

![spec_notes_fig4-02_this_sketch_shows_how_the_ew.png](../../assets/images/spec_notes_fig4-02_this_sketch_shows_how_the_ew.png)
*Figure 4.2 of Ciroi's notes: This sketch shows how the EW is calculated. The area inside the absorption line is equal to the area of the rectangle. The height of the rectangle is the continuum at the base of the spectral line, and the width is the EW.* (notes p. 43)

![wiki_Definition_of_equivalent_width.png](../../assets/images/wiki_Definition_of_equivalent_width.png)
*lead figure of the Wikipedia article [Equivalent width](https://en.wikipedia.org/wiki/Equivalent_width). [Definition of equivalent width.svg](https://commons.wikimedia.org/wiki/File:Definition_of_equivalent_width.svg), Д.Ильин: vectorization, CC0, via Wikimedia Commons.*
<!-- /spec-figures -->

## see also

- [[Line profile function phi nu]]
- [[Absorption coefficient and oscillator strength]]
- [[Curve of growth]]
- [[Optical depth]]
- [[Voigt profile]]
- [[Damping wings]]
- [[Curve of growth abundance analysis]]

---

### Astronomical Spectroscopy Diagnostic Panels

![spec_theory_p85.png](../../assets/images/spec_theory_p85.png)
*The Curve of Growth: linear regime ($W_\lambda \propto N f$), flat saturated Doppler core regime ($W_\lambda \propto \sqrt{\ln(N f)}$), and square-root damping wings regime ($W_\lambda \propto \sqrt{N f \gamma}$).*

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 42, 43


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Equivalent width|500](https://commons.wikimedia.org/wiki/Special:FilePath/Definition_of_equivalent_width.svg?width=600)
*Definition of equivalent width* ([Commons file page](https://commons.wikimedia.org/wiki/File:Definition_of_equivalent_width.svg), Д.Ильин: vectorization, CC0, as used on the Wikipedia article [Equivalent width](https://en.wikipedia.org/wiki/Equivalent_width))

- **Equivalent width**. "The equivalent width of a spectral absorption line is the width of the rectangle which has the same area as that between the intensity profile of the absorption line as a function of wavelength, and the continuum level, with the height of the rectangle being the magnitude of the continuum emission. It is a measure of the strength of spectral features that is primarily used in astronomy." ([Wikipedia](https://en.wikipedia.org/wiki/Equivalent_width))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Absorption coefficient and oscillator strength]]
- [[Curve of growth abundance analysis]]
- [[Curve of growth]]
- [[Damping wings]]
- [[Element abundance patterns]]
- [[Line profile function phi nu]]
- [[Macroturbulence]]
- [[Microturbulence]]
- [[Optical depth]]
- [[Spectroscopic determination of Teff]]
- [[Spectroscopic determination of log g]]
- [[Spectroscopic determination of metallicity]]
- [[Stellar rotation v sini]]
- [[Thermal Doppler broadening]]
- [[Voigt profile]]
- [[Astronomical_Spectroscopy_MOC]]

