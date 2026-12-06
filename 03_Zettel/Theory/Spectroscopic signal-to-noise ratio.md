---
layout: "default"
title: "Spectroscopic signal-to-noise ratio"
---
in spectroscopy, the same incoming light that lands on a handful of pixels in broadband imaging is dispersed across $\sim 1000$ spectral pixels. that dilution changes the dominant noise regime and makes detector read-out noise (RON) a primary limitation.

Source 2026: [[2026_CCD_and_SNR]] (Deck 4 slides 40 to 41).

## why read noise matters in spectroscopy

compare broadband imaging and spectroscopy for the same ground-based setup (slide 40: $\mu_{\rm sky} = 21.5\text{ mag arcsec}^{-2}$, $m_\ast = 23\text{ mag}$, $\text{scale} = 0.2''/\text{pix}$, $\mathrm{ZP} = 26$, $N_{\rm pix} = 10$, $\mathrm{Dark} = 0.005\text{ e}^-\text{ s}^{-1}\text{ pix}^{-1}$, $\mathrm{RON} = 3\text{ e}^-$, $t = 1000\text{ s}$):
- **broadband imaging**: the aperture collects $\sim 25\,000\text{ e}^-$ from sky and $\sim 16\,000\text{ e}^-$ from the source. read-noise variance ($10 \times 3^2 = 90\text{ e}^{-2}$) is negligible compared to $25\,000 + 16\,000$.
- **spectroscopy**: dispersing that signal over $\sim 1000$ wavelength pixels leaves on average only $\sim 25\text{ e}^-$ from sky and $\sim 16\text{ e}^-$ from the source per spectral resolution element. now $\mathrm{RON}^2 = 9\text{ e}^{-2}$ per pixel ($90\text{ e}^{-2}$ summed over 10 spatial pixels) is comparable to or larger than the photon shot noise.

consequence: spectroscopic exposures are far more often read-noise-limited than imaging exposures of the same target, which favors longer individual integrations (fewer readouts) and low-RON scientific CCDs.

## emission-line S/N scaling with exposure time

for an emission line of accumulated signal $S_{\rm line}$ sitting on a continuum $S_{\rm cont}$ plus sky background $S_{\rm sky}$, all accumulated counts scale linearly with exposure time $t$ (note: physical flux in $\text{erg cm}^{-2}\text{ s}^{-1}\text{Å}^{-1}$ does not grow with $t$; accumulated photoelectrons do).

in the shot-noise-limited regime, the continuum noise is:
$$\sigma_{\rm cont} = \sqrt{S_{\rm cont} + S_{\rm sky}} \propto \sqrt{t}$$
so the line signal-to-noise ratio scales as:
$$\frac{S}{N} = \frac{S_{\rm line}}{\sigma_{\rm cont}} \propto \frac{t}{\sqrt{t}} = \sqrt{t}$$

example (slide 41): at exposure time $t$, $S_{\rm line} = 200$, $S_{\rm cont} = 80$, $S_{\rm sky} = 20 \implies \sigma_{\rm cont} = \sqrt{80 + 20} = 10$, so $\mathrm{S/N} = 200/10 = 20$. doubling the exposure time ($2t$) gives $S_{\rm line} = 400$, $S_{\rm cont} = 160$, $S_{\rm sky} = 40 \implies \sigma_{\rm cont} = \sqrt{200} \approx 14.1$, so $\mathrm{S/N} = 400/14.1 \approx 28.3 = 20\sqrt{2}$.

## course figure

![obs26_ccd-41.png](../../assets/images/obs26_ccd-41.png)
*Emission-line S/N scaling in accumulated signal when doubling exposure time (Cassata, Observational Astrophysics 2026, slide 41).*

## see also

- [[The CCD equation]]
- [[CCD noise sources]]
- [[CCD readout chain]]
- [[Spectrograph design]]
- [[2026_CCD_and_SNR]]
- [[Observational_Astrophysics_MOC]]
