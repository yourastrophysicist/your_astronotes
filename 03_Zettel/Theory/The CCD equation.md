---
layout: "default"
title: "The CCD equation"
---
the master equation that tells me whether my observation is going to detect anything. derived from [[CCD noise sources]] by dividing source signal by total noise.

## the equation

$$\boxed{\, \mathrm{SNR} = \frac{N_*}{\sqrt{\,N_* + n_{\rm pix}(N_{\rm sky} + N_d + \sigma_{\rm RN}^2)\,}} \,}$$

with:
- $N_\ast = R_\ast\, t$: source counts (e$^-$) integrated over the aperture.
- $n_{\rm pix}$: number of pixels in the aperture.
- $N_{\rm sky} = R_{\rm sky}\, t$: sky counts per pixel.
- $N_d = D\, t$: dark current per pixel.
- $\sigma_{\rm RN}^2$: read-noise variance per pixel per readout.

in Cassata's 2026 notation (`Npix`, `s`, `Sky`, `Dark`, `RON`, `SPN`), including residual **spatial pattern noise (SPN)** and writing $N_{\rm pix} \approx \pi (r_{\rm ap}/\text{scale})^2$:
$$\boxed{\, \mathrm{SNR} = \frac{s\,t}{\sqrt{\,N_{\rm pix}\,\mathrm{RON}^2 + N_{\rm pix}\,\mathrm{Dark}\,t + s\,t + N_{\rm pix}\,S_{\rm sky}\,t + \bigl[\mathrm{SPN}\cdot(N_{\rm pix}\,S_{\rm sky} + s)\,t\bigr]^2\,}} \,}$$
where $S_{\rm sky} = 10^{-0.4(\mu_{\rm sky} - \mathrm{ZP})}\cdot\text{scale}^2$ and $s = 10^{-0.4(m_\ast - \mathrm{ZP})}$ (in $\text{e}^-/\text{s}$, assuming $g = 1\text{ e}^-/\text{ADU}$ if rates are quoted in ADU). for $N_{\rm exp}$ independent exposures of total time $t$, replace $N_{\rm pix}\mathrm{RON}^2$ by $N_{\rm exp} N_{\rm pix}\mathrm{RON}^2$.

Source 2026: [[2026_CCD_and_SNR]] (Deck 4 slides 20 to 30). Worked problems: [[2026_Detectors_SNR_problems]] (Problems 1 to 5), [[2026_Magnitude_flux_problems]] (Question 5).

every exposure-time calculator on every observatory's website is running this calculation under the hood.

## the three regimes

depending on which term in the noise dominates, SNR scales differently with $t$:

### source-limited
$$N_* \gg n_{\rm pix}(N_{\rm sky} + N_d + \sigma_{\rm RN}^2)$$
$$\mathrm{SNR} \approx \sqrt{N_*} = \sqrt{R_*\, t}\quad\Rightarrow\quad \mathrm{SNR} \propto \sqrt{t}$$
to double SNR, $4\times$ exposure time. typical for bright stars, photometric standards.

### sky-limited
$$n_{\rm pix} N_{\rm sky} \gg N_*\,,\, N_d\,,\, \sigma_{\rm RN}^2$$
$$\mathrm{SNR} \approx \frac{N_*}{\sqrt{n_{\rm pix} N_{\rm sky}}} = \frac{R_*\, t}{\sqrt{n_{\rm pix} R_{\rm sky}\, t}} = R_*\sqrt{\frac{t}{n_{\rm pix} R_{\rm sky}}}$$
$$\mathrm{SNR} \propto \sqrt{t}$$
the typical regime for faint extragalactic and faint-star science. SNR still grows as $\sqrt{t}$ but with a worse prefactor than source-limited.

### read-noise-limited
$$\sigma_{\rm RN}^2 \gg N_{\rm sky}, N_d$$
(typical for short exposures, NIR with cold instrument, narrow-band imaging, photon-counting):
$$\mathrm{SNR} \approx \frac{N_*}{\sqrt{n_{\rm pix}}\,\sigma_{\rm RN}} = \frac{R_*\, t}{\sqrt{n_{\rm pix}}\,\sigma_{\rm RN}}$$
$$\mathrm{SNR} \propto t$$
crucially, **SNR scales linearly with $t$** here, not $\sqrt{t}$. consequence: for $K$ short exposures of total time $t$:
$$\mathrm{SNR}_K \approx \frac{R_*\, t}{\sqrt{K\, n_{\rm pix}}\,\sigma_{\rm RN}}$$
which is $\sqrt{K}$ **worse** than one long exposure of duration $t$.

**this is why you take long exposures**: in the read-noise-limited regime, fewer reads = more SNR for the same total integration time. limit: avoid saturating the brightest sources, avoid cosmic-ray pile-up.

### SPN-limited (very long exposures)
$$\bigl[\mathrm{SPN}\cdot(N_{\rm pix}\,S_{\rm sky} + s)\,t\bigr]^2 \gg N_{\rm pix}\,\mathrm{RON}^2 + (s + N_{\rm pix}\,S_{\rm sky} + N_{\rm pix}\,\mathrm{Dark})\,t$$
$$\mathrm{SNR} \to \frac{s}{\mathrm{SPN}\cdot(s + N_{\rm pix}\,S_{\rm sky})} = \text{const}$$
at large $t$, SPN grows linearly with $t$ just like the signal, so $t$ cancels and SNR saturates at a hard ceiling (for bright sources $s \gg N_{\rm pix} S_{\rm sky}$, $\mathrm{SNR} \to 1/\mathrm{SPN}$; for faint sky-dominated sources, it sets a time-independent limiting magnitude floor). see [[Spatial pattern noise and its mitigation]] and [[2026_Detectors_SNR_problems]] (Problems 3 and 5).

![obs26_ccd-27.png](../../assets/images/obs26_ccd-27.png)
*S/N vs exposure time showing the RON-limited ($t$), shot-noise-limited ($t^{0.5}$), and SPN-limited (constant) regimes (Cassata, Observational Astrophysics 2026, slide 27).*

## a worked numerical example

target: galaxy with $R_\ast = 5$ e$^-$/s, $R_{\rm sky} = 10$ e$^-$/s/pix, $D = 0.01$ e$^-$/s/pix, $\sigma_{\rm RN} = 5$ e$^-$/pix, aperture $n_{\rm pix} = 20$, exposure $t = 600$ s.

- $N_\ast = 3000$
- $N_{\rm sky} = 6000$
- $N_d = 6$
- $\sigma_{\rm RN}^2 = 25$

$$\mathrm{SNR} = \frac{3000}{\sqrt{3000 + 20 \cdot (6000 + 6 + 25)}} = \frac{3000}{\sqrt{123\,620}} \approx 8.5$$

interpretation: sky-limited (sky $\gg$ source, $20 \times 6000 \gg 3000$). doubling SNR requires $\sim 4\times$ time, or smaller aperture, or darker sky.

## the master decision tree

ask three questions:
1. is $N_\ast \gg n_{\rm pix} N_{\rm sky}$? if yes, **source-limited**, take whatever exposure works.
2. is $N_{\rm sky} \gg \sigma_{\rm RN}^2/t$? if yes, **sky-limited**, prefer many medium exposures (cosmic-ray rejection) at moderate read noise penalty.
3. otherwise **read-noise-limited**, prefer few long exposures.

planning rule: aim for $N_{\rm sky} \gtrsim 10\sigma_{\rm RN}^2$ per pixel per exposure to cleanly transition into the sky-limited regime; below that, longer exposures help.

## extensions

- **aperture optimisation**: for a Gaussian PSF on flat sky, the aperture radius maximising SNR is $\sim 1.4\,$FWHM. larger collects more flux but more sky; smaller cuts sky but loses source.
- **PSF photometry**: see [[PSF photometry]]. equivalent to weighting pixels by the PSF, recovers some SNR vs aperture in crowded fields.
- **stacking**: $K$ identical exposures of fixed duration $t_{\rm exp}$ (total time $T = K t_{\rm exp}$) combined optimally give $\sqrt{K}$ improvement in SNR in both sky/source-limited and read-noise-limited regimes (signal scales as $K$, independent noise scales as $\sqrt{K}$). by contrast, splitting a *fixed* total time $T$ into $K$ exposures gives no penalty in sky/source-limited regimes, but degrades SNR by $1/\sqrt{K}$ in the read-noise-limited regime.

## see also

- [[CCD detectors and SNR]] — the comprehensive companion
- [[CCD noise sources]]
- [[CCD basics]]
- [[CCD readout chain]]
- [[Aperture photometry]]
- [[PSF photometry]]
- [[Sky brightness]]
- [[Signal-Noise Ratio]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_ccd-25.png](../../assets/images/obs_ccd-25.png)
*2025 deck slide 25: limiting magnitude at S/N = 5 vs exposure time, flat above 10^4 s (Cassata, Observational Astrophysics 2025).*

![obs_ccd-26.png](../../assets/images/obs_ccd-26.png)
*2025 deck slide 26: reducing SPN: flat fields, hard to do better than 1:100 on large scales (Cassata, Observational Astrophysics 2025).*

![obs_ccd-27.png](../../assets/images/obs_ccd-27.png)
*2025 deck slide 27: reducing SPN: dark, cosmic rays and pattern noise in a deep V image (Cassata, Observational Astrophysics 2025).*

![obs_ccd-28.png](../../assets/images/obs_ccd-28.png)
*2025 deck slide 28: CCD pattern noise and flat-field residuals (Leach et al. 1980), floor near 0.1% (Cassata, Observational Astrophysics 2025).*

![obs_ccd-29.png](../../assets/images/obs_ccd-29.png)
*2025 deck slide 29: drift scanning (Hall and Mackay 1984) (Cassata, Observational Astrophysics 2025).*

![obs_ccd-30.png](../../assets/images/obs_ccd-30.png)
*2025 deck slide 30: dithering (Cassata, Observational Astrophysics 2025).*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Signal-to-noise ratio (imaging)**. "Signal-to-noise ratio (SNR) is used in imaging to characterize image quality. The sensitivity of a (digital or film) imaging system is typically described in the terms of the signal level that yields a threshold level of SNR." ([Wikipedia](https://en.wikipedia.org/wiki/Signal-to-noise_ratio_%28imaging%29))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Aperture photometry]]
- [[CCD basics]]
- [[CCD calibration steps]]
- [[CCD noise sources]]
- [[CCD readout chain]]
- [[Cosmic rays and bad pixels]]
- [[Linearity and saturation]]
- [[PSF photometry]]
- [[Sky brightness]]
- [[Observational_Astrophysics_MOC]]

