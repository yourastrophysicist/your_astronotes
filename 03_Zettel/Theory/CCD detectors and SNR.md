---
layout: "default"
title: "CCD detectors and SNR"
---
the CCD is the workhorse detector of optical astronomy from the late 1970s onward. it converts photons into countable electrons with high quantum efficiency, low noise, and a clean linear response, then reads them out as a digital image. this note collects everything from the silicon physics through the master equation that tells me whether my observation is going to detect anything.

source: Lecture 4 ("CCD and SNR") of the Obs Astrophysics course at U Padua, with reference text Howell, *Handbook of CCD Astronomy*. companion to [[Observational_Astrophysics_MOC]] Block 4. Source 2026: [[2026_CCD_and_SNR]] (Deck 4 slides 1 to 41); worked problems: [[2026_Detectors_SNR_problems]].

---

## CCD basics, the physics

a CCD pixel is a **MOS capacitor**: a silicon substrate with an insulating SiO$_2$ layer and a metal electrode on top. when the electrode is biased positive, it creates a depletion region in the silicon underneath, a potential well for electrons.

a photon with energy $E_\gamma > E_{\rm gap}^{\rm Si} = 1.12$ eV (i.e. $\lambda < 1100$ nm) has a chance of producing an electron-hole pair. the electron drifts into the well, the hole is swept away. each detected photon gives **one electron** in the well. CCD silicon is not good at counting visible photons twice.

the probability that a photon produces an electron and that the electron survives to be counted is the **quantum efficiency** $\eta(\lambda)$:
$$\eta(\lambda) \equiv \frac{N_{\rm electrons}}{N_{\rm photons}}$$

modern back-illuminated thinned scientific CCDs have $\eta > 0.9$ across most of the visible. front-illuminated CCDs lose photons to the polysilicon gate, especially in the blue. the QE curve has hard cutoffs: at the blue end from the gate absorption (or from glass in the optics), at the red end from silicon transparency past $\sim 1100$ nm.

other key per-pixel parameters (Cassata 2026, slide 8):
- **full well capacity**: how many electrons before the well overflows ($100$ to $200\text{ ke}^-$ for scientific CCDs; $30$ to $80\text{ ke}^-$ for modern sCMOS). beyond this the pixel saturates and overflows (blooming).
- **pixel size**: typically $10$ to $15\,\mu$m for scientific CCDs ($6$ to $11\,\mu$m for modern sCMOS). matches the seeing-disk through the chosen plate scale.
- **fill factor**: fraction of pixel area that is sensitive ($\to 1$ for back-illuminated CCDs, no interpixel gaps; lower in CMOS because per-pixel amplifiers occupy area).

---

## the readout chain

once the integration ends, charge is shifted along the columns and through a serial register to the **on-chip amplifier**, which converts charge to voltage. the voltage is digitised by an ADC. this sequence introduces three new specifications:

- **gain** $g$: the conversion factor in **electrons per ADU** (analog-to-digital unit). a $g = 1.5$ e$^-$/ADU CCD records $1500$ electrons as $1000$ ADU. set by the on-chip amplifier and the ADC.
- **bias level**: a small constant offset added to every pixel so that zero photons read out as $\sim 1000$ ADU rather than zero (avoids issues at the lower digitisation rail). measured from an **overscan** region at the edge of the chip during every readout.
- **read noise** $\sigma_{\rm RN}$: the electronics noise in the amplifier and ADC, in electrons per pixel per readout. typical: $1$ to $3$ e$^-$/pixel ($2$ to $5$ e$^-$ broad range) for scientific CCDs, and $1$ to $2$ e$^-$ in modern sCMOS. it does **not** scale with exposure time. one read = one $\sigma_{\rm RN}$.

other systematics in the chain:
- **charge transfer efficiency** (CTE): each pixel-to-pixel shift is not perfect. modern science CCDs have CTE $> 0.99999$, so loss is negligible except for very faint targets and many shifts.
- **linearity**: $\mathrm{ADU} = N_{e^-}/g$ holds to better than $1\%$ over the full field up to near saturation; at the single-pixel level, charge migration between neighbouring pixels produces the **fat pixel effect** (Mellier et al. 1986; [[2026_CCD_and_SNR]] slide 11).

---

## the noise sources

an exposure produces a count $N$ on a pixel. four independent sources contribute to its variance, all roughly Gaussian (Poisson where appropriate):

1. **photon noise from the source**, $\sigma_\ast^2 = N_\ast$. fundamental Poisson fluctuation of the detected source photons.
2. **photon noise from the sky**, $\sigma_{\rm sky}^2 = N_{\rm sky}$ per pixel. Poisson on the integrated sky brightness in the aperture.
3. **dark current**, $\sigma_d^2 = N_d = D \cdot t$ where $D$ is the dark rate (e$^-$/pixel/s) and $t$ is exposure time. thermally generated electrons, suppressed by cooling. at $-100°$C, $D$ is negligible. at room temperature, fatal.
4. **read noise**, $\sigma_{\rm RN}^2$ per pixel per readout. independent of exposure time.

each source is independent of the others (good approximation), so variances add:
$$\sigma_{\rm total}^2 = N_* + n_{\rm pix}(N_{\rm sky} + N_d + \sigma_{\rm RN}^2)$$
where $n_{\rm pix}$ is the number of pixels in the source aperture. (the source noise term $N_\ast$ already integrates over the aperture. the per-pixel terms get multiplied by $n_{\rm pix}$.)

---

## the master CCD equation

signal-to-noise ratio of a source measured in an aperture of $n_{\rm pix}$ pixels:

$$\boxed{\, {\rm SNR} = \frac{N_*}{\sqrt{\,N_* + n_{\rm pix}\!\left(N_{\rm sky} + N_d + \sigma_{\rm RN}^2\right)}\,} \,}$$

with $N_\ast = R_\ast t$ where $R_\ast$ is the source count rate (e$^-$/s) and $t$ is the exposure time. similarly $N_{\rm sky} = R_{\rm sky} t$ per pixel, and $N_d = D t$ per pixel.

this is the most-used equation in observational astronomy. every exposure-time calculator on every observatory's website is doing this calculation under the hood. in Cassata's 2026 deck (slides 25 to 30), residual **spatial pattern noise (SPN)** is added in quadrature as $[\mathrm{SPN}\cdot(n_{\rm pix} N_{\rm sky} + N_\ast)]^2$, which introduces a fourth asymptotic regime (SPN-limited, $\mathrm{SNR} \to \text{const}$ as $t \to \infty$); see [[Spatial pattern noise and its mitigation]] and [[The CCD equation]].

---

## the three regimes

the CCD equation has three asymptotic regimes, each with a different scaling of SNR with exposure time. recognising which one you are in is the first move on any oral.

### source-limited (bright objects)

$N_\ast \gg n_{\rm pix}(N_{\rm sky} + N_d + \sigma_{\rm RN}^2)$. the source itself dominates the noise.
$${\rm SNR} \approx \sqrt{N_*} = \sqrt{R_* t}$$
to double SNR, quadruple exposure time. typical for bright stars, photometric standards.

### sky-limited (most science)

$N_\ast \ll n_{\rm pix} N_{\rm sky}$, which is the case for most extragalactic and faint-star science.
$${\rm SNR} \approx \frac{N_*}{\sqrt{n_{\rm pix} N_{\rm sky}}} = \frac{R_* t}{\sqrt{n_{\rm pix} R_{\rm sky} t}} \propto \sqrt{t}$$
SNR still grows as $\sqrt{t}$, but with a worse prefactor than source-limited. you can also improve by reducing $n_{\rm pix}$ (smaller aperture, but then you lose source flux too) or going to a darker site.

### read-noise-limited (short exposures, IR, photon-counting)

$\sigma_{\rm RN}^2 \gg N_{\rm sky} + N_d$, typical when sky is very low (NIR with cold instrument, narrow-band imaging) or the exposure is short (high-speed photometry).
$${\rm SNR} \approx \frac{N_*}{\sqrt{n_{\rm pix}}\,\sigma_{\rm RN}} \propto t$$
SNR scales **linearly** with $t$ here, not $\sqrt{t}$. so if you take $K$ short exposures of total time $t$, you accumulate $K$ independent reads of read noise:
$${\rm SNR}_K \approx \frac{R_* t}{\sqrt{K n_{\rm pix}}\,\sigma_{\rm RN}}$$
which is $\sqrt{K}$ worse than one long exposure of duration $t$. **this is why you take long exposures**: in the read-noise-limited regime, fewer reads = more SNR for the same shutter-open time.

---

## a worked example on the board

target: a galaxy with rate $R_\ast = 5$ e$^-$/s in your aperture, sky $R_{\rm sky} = 10$ e$^-$/s/pixel, dark current $D = 0.01$ e$^-$/s/pixel, read noise $\sigma_{\rm RN} = 5$ e$^-$/pixel, aperture $n_{\rm pix} = 20$, exposure $t = 600$ s.

- $N_\ast = 5 \cdot 600 = 3000$ e$^-$
- $N_{\rm sky} = 10 \cdot 600 = 6000$ e$^-$/pixel
- $N_d = 0.01 \cdot 600 = 6$ e$^-$/pixel (negligible)
- $\sigma_{\rm RN}^2 = 25$ e$^-$/pixel (negligible)

$${\rm SNR} = \frac{3000}{\sqrt{3000 + 20(6000 + 6 + 25)}} = \frac{3000}{\sqrt{3000 + 120620}} = \frac{3000}{\sqrt{123620}} \approx \frac{3000}{352} \approx 8.5$$

interpretation: this is sky-limited (sky $\gg$ source). to double SNR I would need $4\times$ the integration time, or a darker site, or a smaller aperture (tighter PSF).

---

## CCD calibration steps (the standard pipeline)

raw frames are not science-ready. the calibration sequence:

1. **bias subtraction**. take many zero-second exposures, average to make a master bias, subtract from every frame. removes the constant pedestal.
2. **dark subtraction**. take long exposures with the shutter closed, scale to your science exposure time, subtract. removes the per-pixel thermal offset. usually negligible for cooled science CCDs, important for room-temperature ones.
3. **flat-fielding**. illuminate uniformly (twilight sky or dome lamp), divide your science frame by the normalised flat. corrects pixel-to-pixel QE variations and vignetting.
4. **fringing correction** (NIR or red imaging only): an interference pattern from sky lines reflecting between thin layers in the CCD. subtract a scaled fringe frame.
5. **defect masking**: bad columns, hot pixels, cosmic-ray hits.

after this, your image is in counts per pixel and is calibrated for instrumental systematics.

---

## aperture vs PSF photometry

once calibrated, you measure flux. two main strategies:

- **aperture photometry**: sum all pixel counts inside a chosen aperture, subtract a sky estimate from a surrounding annulus. simple, robust, but bad in crowded fields and suboptimal SNR if the aperture is too big or too small. the optimal aperture radius for SNR is $\sim 1.4\,$FWHM for a Gaussian PSF on a flat sky.
- **PSF photometry**: fit a model PSF (Moffat, empirical) at the source location simultaneously across blended sources. DAOPHOT, ALLFRAME, DOLPHOT, daofind+phot. wins in crowded fields like globular clusters. requires a well-characterised PSF.

a third option for resolved galaxies: **surface photometry** with isophote fitting (galfit, profit), which fits a Sérsic or multi-component model and extracts integrated magnitudes.

---

## cosmic rays and bad pixels

every $\sim$ minute a cosmic ray hits the CCD and dumps thousands of electrons into a pixel cluster. mitigations:
- take **multiple shorter exposures** and combine with sigma-clipping or median. cosmic rays appear in only one frame.
- for single deep exposures: detection algorithms (lacosmic, astroscrappy) flag and replace.

dithering (small pointing offsets between frames) also helps: bad pixels and CR hits land on different sky positions in each frame, so the median rejects them.

---

## linearity, saturation, and bright stars

as the well fills, the per-electron output voltage starts to depart from linear. at full well, the response saturates and additional charge spills into adjacent pixels (**blooming**). bright stars create vertical bleed columns and ghost halos.

practical exposure planning: keep peak source flux at $\sim 50\%$ of full well to stay safely linear and away from blooming. for very bright targets, use shorter exposures, narrower filters, or neutral-density.

---

## other detectors, where CCDs lose

- **CMOS** sensors: each pixel has its own amplifier, faster readout, lower power, but historically higher read noise and worse uniformity. sCMOS now competitive for science.
- **photon-counting detectors**: EMCCD (electron multiplication on-chip), MCP (microchannel plate), MKID (microwave kinetic inductance). useful when read noise dominates and you have very few photons per pixel per second.
- **HgCdTe (Hawaii arrays), InSb**: NIR detectors where silicon is transparent. JWST NIRCam, HST WFC3-IR, ground-based NIR cameras.
- **photographic plates**: historical only. nonlinear, low QE ($\sim 1\%$), but they covered huge areas before CCDs got big.
- **bolometers** (sub-mm), **photomultipliers** (UV, photon counting), **proportional counters** (X-ray): different physical detectors for different bands. see [[Lab_High-Energy_MOC]] for X-ray equivalents.

---

## what this block buys me on the exam

the spine of any oral question on CCDs is:
1. **physics of the pixel**: photon $\to$ electron via silicon photoelectric absorption, stored in MOS well, shifted out and amplified. QE, full well, gain.
2. **the four noise sources**: source Poisson, sky Poisson, dark Poisson, read noise (Gaussian per readout). independent, variances add.
3. **write the CCD equation**: SNR $= N_\ast/\sqrt{N_\ast + n_{\rm pix}(N_{\rm sky} + N_d + \sigma_{\rm RN}^2)}$.
4. **identify the three regimes**: source-limited (SNR $\propto \sqrt{N_\ast}$), sky-limited (SNR $\propto N_\ast/\sqrt{n_{\rm pix} N_{\rm sky}}$, $\propto \sqrt{t}$), read-noise-limited (SNR $\propto N_\ast/\sigma_{\rm RN}$, $\propto t$, prefer fewer long exposures over many short ones).
5. **calibration sequence**: bias, dark, flat, defects/CRs.
6. **a worked numerical example** if asked: pick reasonable numbers, identify which regime, compute SNR.

## where it goes wrong

- Poisson statistics apply to electrons. I multiply the ADU by the gain before taking any square root.
- near full well the response is no longer linear, and the photometry of bright stars is wrong before the image looks saturated.
- cosmic rays are sharper than the PSF. splitting the exposure is the only clean way to remove them.

## see also

- [[Observational_Astrophysics_MOC]] - Block 4 lives here
- [[Earth atmosphere for observations]] - what the photons go through *before* the CCD
- [[Aperture photometry]]
- [[PSF photometry]]
- [[CCD calibration steps]]
- [[Magnitudes and photometric systems]] - converts CCD counts into a magnitude
- [[Distance ladder derivations]] - what the magnitudes are for
- [[Lab_High-Energy_MOC]] - X-ray detectors (CCDs, microcalorimeters), the same SNR logic with different noise sources

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_ccd-01.png](../../assets/images/obs_ccd-01.png)
*2025 deck slide 1: title slide, Detectors and S/N, Topic 4 (Cassata, Observational Astrophysics 2025).*

![obs_ccd-02.png](../../assets/images/obs_ccd-02.png)
*2025 deck slide 2: CCD vs CMOS structure: electrodes, channel stops, one amplifier and ADC for a CCD, one amplifier per pixel for CMOS, gain in e-/ADU (Cassata, Observational Astrophysics 2025).*

![obs_ccd-03.png](../../assets/images/obs_ccd-03.png)
*2025 deck slide 3: CCD subpixel sensitivity: a single piece of silicon, no gaps between pixels, colour-dependent response (Cassata, Observational Astrophysics 2025).*

![obs_ccd-04.png](../../assets/images/obs_ccd-04.png)
*2025 deck slide 4: CCD vs CMOS non-uniformity (Peng Qiu et al. 2013): CMOS 0.95%, EMCCD 0.81%, FFCCD 0.52% (Cassata, Observational Astrophysics 2025).*

![obs_ccd-05.png](../../assets/images/obs_ccd-05.png)
*2025 deck slide 5: CCD vs CMOS: basic design and readout concept (Cassata, Observational Astrophysics 2025).*

![obs_ccd-06.png](../../assets/images/obs_ccd-06.png)
*2025 deck slide 6: CCD vs CMOS: consequences of design (speed, read noise, uniformity, dark current, PRNU) (Cassata, Observational Astrophysics 2025).*

![obs_ccd-07.png](../../assets/images/obs_ccd-07.png)
*2025 deck slide 7: CCD vs CMOS: applications in astronomy (Cassata, Observational Astrophysics 2025).*

![obs_ccd-08.png](../../assets/images/obs_ccd-08.png)
*2025 deck slide 8: CCD vs CMOS: some numbers (pixel size, read noise, dark current, full well, QE, frame rate) (Cassata, Observational Astrophysics 2025).*

![obs_ccd-31.png](../../assets/images/obs_ccd-31.png)
*2025 deck slide 31: de-focusing to average out SPN, used for transit photometry (Cassata, Observational Astrophysics 2025).*

![obs_ccd-32.png](../../assets/images/obs_ccd-32.png)
*2025 deck slide 32: need for 1 to 5% photometry: old clusters, turn-off and reddening (Cassata, Observational Astrophysics 2025).*

![obs_ccd-33.png](../../assets/images/obs_ccd-33.png)
*2025 deck slide 33: stacking: Dragonfly (Abraham et al. 2014) (Cassata, Observational Astrophysics 2025).*

![obs_ccd-34.png](../../assets/images/obs_ccd-34.png)
*2025 deck slide 34: practical S/N of a detection: random empty apertures give bkg and rms (Cassata, Observational Astrophysics 2025).*

![obs_ccd-35.png](../../assets/images/obs_ccd-35.png)
*2025 deck slide 35: S/N in spectroscopy: light spread over about 1000 spectral pixels, RON becomes a factor (Cassata, Observational Astrophysics 2025).*

![obs_ccd-36.png](../../assets/images/obs_ccd-36.png)
*2025 deck slide 36: S/N of a spectral line and its sqrt(2) gain when the time is doubled (Cassata, Observational Astrophysics 2025).*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Signal-to-noise ratio|500](https://commons.wikimedia.org/wiki/Special:FilePath/Sini_13_4_2012.png?width=600)
*Lead figure of the Wikipedia article Signal-to-noise ratio* ([Commons file page](https://commons.wikimedia.org/wiki/File:Sini_13_4_2012.png), Heikkihyvinkaa, CC BY-SA 3.0, as used on the Wikipedia article [Signal-to-noise ratio](https://en.wikipedia.org/wiki/Signal-to-noise_ratio))

- **Signal-to-noise ratio**. "Signal-to-noise ratio (SNR or S/N) is a measure used in science and engineering that compares the level of a desired signal to the level of background noise. SNR is defined as the ratio of signal power to noise power, often expressed in decibels. A ratio higher than 1:1 (greater than 0 dB) indicates more signal than noise." ([Wikipedia](https://en.wikipedia.org/wiki/Signal-to-noise_ratio))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Atmospheric scintillation]]
- [[CCD basics]]
- [[CCD calibration steps]]
- [[CCD noise sources]]
- [[CCD readout chain]]
- [[Dispersion and spectral resolution]]
- [[Distance ladder derivations]]
- [[Earth atmosphere for observations]]
- [[Obs_astro_course_intro]]
- [[Other detectors]]
- [[Photon noise and statistics]]
- [[Sky brightness]]
- [[Spectrograph design]]
- [[The CCD equation]]
- [[Observational_Astrophysics_MOC]]

