---
layout: "default"
title: "CCD noise sources"
---
an exposure produces a count $N$ on a pixel. **four independent sources** contribute to its random variance, each Poisson or Gaussian, plus **spatial pattern noise (SPN)** as a multiplicative systematic floor in Cassata's 2026 taxonomy (RON, Dark, Shot noise, SPN). they are independent, so variances add. understanding which dominates determines exposure planning.

Source 2026: [[2026_CCD_and_SNR]] (Deck 4 slides 15 to 26). Worked problems: [[2026_Detectors_SNR_problems]] (Problems 1 to 4).

## the four sources

### 1. source photon noise (Poisson)

incoming source photons are statistically independent, so their detected count follows Poisson statistics:
$$\sigma_*^2 = N_*$$

irreducible: it is the fundamental quantum-counting noise floor. cannot be lowered without collecting more photons. at SNR $\propto \sqrt{N_\ast}$, doubling SNR requires $4\times$ photons.

### 2. sky photon noise (Poisson)

the sky background ([[Sky brightness]]) contributes photons to every pixel:
$$\sigma_{\rm sky}^2 = N_{\rm sky}\quad\text{per pixel}$$

with $N_{\rm sky} = R_{\rm sky}\, t$ where $R_{\rm sky}$ is the sky count rate (e$^-$/s/pixel) for the given filter and site. Poisson, like source noise.

### 3. dark current (Poisson)

thermal generation of electrons in silicon, even with the shutter closed:
$$\sigma_d^2 = N_d = D\, t\quad\text{per pixel}$$

with $D$ the dark current rate (e$^-$/s/pixel). suppressed exponentially by cooling: at $-100°$C, $D \ll 0.001$ e$^-$/s, negligible. at room temperature, $D \sim 10^4$ e$^-$/s, fatal. all science CCDs are LN2- or thermoelectrically-cooled.

### 4. read noise (Gaussian)

per-pixel per-readout electronics noise:
$$\sigma_{\rm RN}^2\quad\text{per pixel per readout}$$

Gaussian (not Poisson). does not scale with $t$ or with signal. one readout = one $\sigma_{\rm RN}$.

## independence and adding variances

since the four sources are statistically independent, variances add (not standard deviations):
$$\sigma_{\rm total}^2 = N_* + n_{\rm pix}(N_{\rm sky} + N_d + \sigma_{\rm RN}^2)$$

where $n_{\rm pix}$ is the number of pixels in the source aperture (the source noise is already integrated over those pixels). the total noise:
$$\sigma_{\rm total} = \sqrt{N_* + n_{\rm pix}(N_{\rm sky} + N_d + \sigma_{\rm RN}^2)}$$

dividing the source signal by this gives the SNR formula (see [[The CCD equation]]).

## electrons vs ADU (Poisson trap)

Poisson statistics apply strictly to **photoelectrons**, not ADU ([[2026_CCD_and_SNR]] slides 15 to 19). with gain $g = \text{e}^-/\text{ADU}$:
$$\mu_{\rm ADU} = \frac{\mu_e}{g}, \qquad \sigma_{\rm ADU} = \frac{\sqrt{\mu_e}}{g} = \sqrt{\frac{\mu_{\rm ADU}}{g}}, \qquad \sigma_{\rm ADU}^2 = \frac{\mu_{\rm ADU}}{g} \neq \mu_{\rm ADU}$$
the ratio $\mathrm{S/N} = \mu_{\rm ADU}/\sigma_{\rm ADU} = \sqrt{\mu_e}$ is independent of gain, but taking $\sqrt{\mu_{\rm ADU}}$ directly is wrong whenever $g \neq 1$ (e.g. for $1000\text{ e}^-$ and $g = 2\text{ e}^-/\text{ADU}$, $\mu_{\rm ADU} = 500$, $\sigma_{\rm ADU} = 15.81$, whereas $\sqrt{500} = 22.36$ is wrong).

![obs26_ccd-17.png](../../assets/images/obs26_ccd-17.png)
*Poisson histograms across four orders of magnitude in exposure time at fixed photoelectron rate (Cassata, Observational Astrophysics 2026, slide 17).*

![obs26_ccd-18.png](../../assets/images/obs26_ccd-18.png)
*Gain conversion from electrons to ADU and proof that ADU counts do not follow Poisson statistics (Cassata, Observational Astrophysics 2026, slide 18).*

## spatial pattern noise (SPN) and smaller secondary contributions

in Cassata's 2026 lecture (slides 20, 24 to 30), **spatial pattern noise (SPN)** is treated as the fourth major noise source alongside RON, Dark, and Shot noise: its variance $[\mathrm{SPN}\cdot(N_{\rm pix} N_{\rm sky} + N_\ast)]^2$ grows as $t^2$ and sets a hard ceiling on S/N and limiting magnitude. see [[Spatial pattern noise and its mitigation]].

real CCDs also have additional smaller contributions, usually subdominant but worth knowing:
- **flat-field error**: imperfect knowledge of pixel-to-pixel response. typical $\sim 0.5\%$ to $1\%$.
- **digitisation noise**: $\sigma_{\rm dig}^2 \approx (g/\sqrt{12})^2$ from the ADC. usually $\ll \sigma_{\rm RN}$.
- **shot noise on calibration frames**: bias and dark frames themselves have noise, propagated via subtraction. mitigated by averaging many calibration frames.
- **CTE losses** (see [[CCD readout chain]]).
- **fringing** (red wavelengths): NIR thin films on the CCD interfere with sky lines. removed by sky pattern subtraction.
- **fixed-pattern noise**: subtle row/column structure, should be calibrated by flats.

## the regimes (preview)

depending on which source dominates, SNR scales differently with $t$:
- **source-limited** ($N_\ast \gg$ all else): SNR $\propto \sqrt{N_\ast} \propto \sqrt{t}$.
- **sky-limited** ($N_{\rm sky}$ dominates): SNR $\propto N_\ast/\sqrt{N_{\rm sky}} \propto \sqrt{t}$.
- **read-noise-limited** ($\sigma_{\rm RN}^2$ dominates): SNR $\propto N_\ast/\sigma_{\rm RN} \propto t$.

the regime determines whether to take long single exposures or short stacked ones. see [[The CCD equation]] for the full discussion.

## worked example

a star gives $10\,000$ e$^-$ in an aperture of 50 pixels. the sky is 50 e$^-$ per pixel and the read noise 5 e$^-$:

$$\sigma^2 = 10\,000 + 50 \times (50 + 25) = 13\,750 \quad\Longrightarrow\quad \sigma = 117,\quad \mathrm{SNR} = 85$$

the photons of the star alone would give $\mathrm{SNR} = 100$.

## where it goes wrong

- the noise terms add in quadrature, as variances. the read noise enters as $\sigma_{\rm RN}^2$ per pixel and per read.
- flat-field errors are multiplicative. they do not average down with exposure time and set a floor on the precision.
- subtracting the sky adds the noise of the sky estimate, which matters when the sky annulus is small.

## see also

- [[CCD detectors and SNR]]
- [[The CCD equation]]
- [[CCD basics]]
- [[CCD readout chain]]
- [[Sky brightness]]
- [[Signal-Noise Ratio]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_ccd-17.png](../../assets/images/obs_ccd-17.png)
*2025 deck slide 17: shot noise: sky brightness by environment, S/N = (s/sqrt(SKY)) sqrt(t) when SKY >> s (Cassata, Observational Astrophysics 2025).*

![obs_ccd-18.png](../../assets/images/obs_ccd-18.png)
*2025 deck slide 18: shot noise example: s = 5, SKY = 100, t = 1000 s, S/N about 16 (Cassata, Observational Astrophysics 2025).*

![obs_ccd-19.png](../../assets/images/obs_ccd-19.png)
*2025 deck slide 19: can the S/N increase indefinitely with time? (Cassata, Observational Astrophysics 2025).*

![obs_ccd-20.png](../../assets/images/obs_ccd-20.png)
*2025 deck slide 20: spatial pattern noise: total noise equation with the SPN term (Cassata, Observational Astrophysics 2025).*

![obs_ccd-21.png](../../assets/images/obs_ccd-21.png)
*2025 deck slide 21: general case: sky per pixel from mu_SKY, ZP and pixel scale, space vs ground (Cassata, Observational Astrophysics 2025).*

![obs_ccd-22.png](../../assets/images/obs_ccd-22.png)
*2025 deck slide 22: SPN example 1, HST: S/N saturates near 1/SPN (Cassata, Observational Astrophysics 2025).*

![obs_ccd-23.png](../../assets/images/obs_ccd-23.png)
*2025 deck slide 23: SPN example 2, ground, m = 23: S/N saturates near 120 (Cassata, Observational Astrophysics 2025).*

![obs_ccd-24.png](../../assets/images/obs_ccd-24.png)
*2025 deck slide 24: SPN example 3, ground, m = 26: S/N saturates near 13 (Cassata, Observational Astrophysics 2025).*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Dark current (physics)**. "In physics and in electronic engineering, dark current is the relatively small electric current that flows through photosensitive devices such as a photomultiplier tube, photodiode, or charge-coupled device even when no photons enter the device; it consists of the charges generated in the detector when no outside radiation is entering the detector." ([Wikipedia](https://en.wikipedia.org/wiki/Dark_current_%28physics%29))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[CCD basics]]
- [[CCD readout chain]]
- [[The CCD equation]]
- [[Observational_Astrophysics_MOC]]

