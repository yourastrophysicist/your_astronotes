---
layout: "default"
title: "Spatial pattern noise and its mitigation"
---
**spatial pattern noise (SPN)** (closely related to pixel response non-uniformity, PRNU) is the multiplicative residual error from pixel-to-pixel sensitivity variations across a detector. because it scales linearly with accumulated counts, it does not average down with exposure time and sets the real ceiling on S/N and limiting magnitude in deep imaging.

Source 2026: [[2026_CCD_and_SNR]] (Deck 4 slides 20, 24 to 38). Worked problems: [[2026_Detectors_SNR_problems]] (Problems 3 and 5).

## how SPN enters the CCD equation

in a CCD, raw pixel-to-pixel sensitivity varies by $\sim 0.5$ to $1\%$; after flat-fielding, residual SPN is typically $0.1$ to $0.5\%$ (higher in CMOS). because absolute fluxes cannot be known better than $\text{flux} \times \mathrm{SPN}$, its $1\sigma$ contribution scales linearly with total accumulated electrons $(s + N_{\rm pix} S_{\rm sky})t$:

$$N^2 = N_{\rm pix}\,\mathrm{RON}^2 + N_{\rm pix}\,\mathrm{Dark}\,t + s\,t + N_{\rm pix}\,S_{\rm sky}\,t + \bigl[\mathrm{SPN}\cdot(N_{\rm pix}\,S_{\rm sky} + s)\,t\bigr]^2$$

in the long-exposure limit ($t \to \infty$), the $t^2$ SPN variance dominates all $\propto t$ shot-noise terms and $t$ cancels:

$$\boxed{\,\left(\frac{S}{N}\right)_{\lim} = \frac{s}{\mathrm{SPN}\cdot(s + N_{\rm pix}\,S_{\rm sky})}\,}$$

two sub-cases:
- **bright source** ($s \gg N_{\rm pix} S_{\rm sky}$, e.g. HST slide 27): $\mathrm{S/N} \to 1/\mathrm{SPN}$ (for $\mathrm{SPN} = 0.3\%$, $\sim 333$ maximum, $\sim 267$ with sky included).
- **faint sky-dominated source** ($s \ll N_{\rm pix} S_{\rm sky}$, e.g. ground slide 29): $\mathrm{S/N} \to s / (\mathrm{SPN}\,N_{\rm pix}\,S_{\rm sky})$.

## systematic floor on limiting magnitude

for a faint source ($F_\ast \ll F_{\rm sky}$) in an aperture of angular area $A$ on a sky of surface brightness $\mu_{\rm sky}$ ($\text{mag arcsec}^{-2}$), setting $\mathrm{S/N} = F_{\rm lim}/(\mathrm{SPN}\,I_{\rm sky}\,A)$ and applying Pogson's law yields a time-independent limiting magnitude:

$$\boxed{\,m_{\rm lim} = \mu_{\rm sky} - 2.5\log_{10}\!\left[(\mathrm{S/N}) \times \mathrm{SPN} \times \left(\frac{A}{1\text{ arcsec}^2}\right)\right]\,}$$

example ([[2026_Detectors_SNR_problems]] Problem 5): $\mu_{\rm sky} = 21.5\text{ mag arcsec}^{-2}$, $A = 1\text{ arcsec}^2$, $\mathrm{SPN} = 0.5\%$, $\mathrm{S/N} = 5$ gives $m_{\rm lim} \approx 25.51\text{ mag}$. in Cassata's ground example (slide 30: $\mu_{\rm sky} = 21.5$, $\text{scale} = 0.2''/\text{pix}$, $N_{\rm pix} = 10$, $\mathrm{SPN} = 0.3\%$), integrating beyond $10^4\text{ s}$ hits a plateau: the $t \to \infty$ limit of the full equation gives $m_{\rm lim} \approx 27.04\text{ mag}$ ($26.84$ at $t = 10^4\text{ s}$).

## mitigation strategies

1. **flat-fielding (slides 31 to 33)**: divide science frames by a normalized uniform illumination frame. dome flats have a different SED from astronomical sources; twilight/night-sky flats match better but cost observing time and vary in time. per Leach et al. (1980), flat-fielding alone rarely reduces SPN below $\sim 0.1\%$ (and $\sim 1\%$ on large spatial scales).
2. **drift scanning (slide 34, Hall & Mackay 1984)**: clock charge across the CCD synchronously with the telescope drift so each source integrates across many physical pixels, averaging SPN from $\sim 1\%$ down to $\sim 0.1\%$ ($0.06\%$ of sky after column correction).
3. **dithering (slide 35)**: split the integration into shifted sub-exposures and align/average in post-processing so the source samples different pixels, averaging down uncorrelated SPN. trade-offs: extra readout overhead and reduced effective field area. sub-pixel dithering also improves PSF sampling (e.g. HST).
4. **defocusing (slide 36)**: intentionally defocus bright stars to spread light over many pixels, averaging out SPN; widely used in exoplanet transit photometry.
5. **stacking with clean optics (slide 38)**: e.g. Dragonfly Telephoto Array (Abraham et al. 2014) combines many small coated lenses to push down low-surface-brightness systematics.

## course figures

![obs26_ccd-25.png](../../assets/images/obs26_ccd-25.png)
*Spatial pattern noise and the master CCD noise variance equation (Cassata, Observational Astrophysics 2026, slide 25).*

![obs26_ccd-30.png](../../assets/images/obs26_ccd-30.png)
*Limiting magnitude at S/N = 5 versus exposure time saturating above 10^4 s due to SPN (Cassata, Observational Astrophysics 2026, slide 30).*

## see also

- [[The CCD equation]]
- [[CCD noise sources]]
- [[CCD calibration steps]]
- [[Aperture photometry]]
- [[2026_CCD_and_SNR]]
- [[2026_Detectors_SNR_problems]]
- [[Observational_Astrophysics_MOC]]
