---
layout: "default"
title: "2026_CCD_and_SNR"
course: "Observational Astrophysics"
source: "C:\\Users\\user\\Documents\\Projects\\1st_Semester\\OBSERVATIONAL ASTROPHYSICS\\2026-27\\4. CCD and SNR.pdf"
---
# Detectors and S/N (Topic 4, 2026/27)


Direct PDF: 4. CCD and SNR.pdf

Lecture 4 of Observational Astrophysics (University of Padova, Prof. Paolo Cassata, A.Y. 2026/27), 41 slides. Covers modern optical detectors (CCD vs CMOS), quantum efficiency and linearity, Poisson counting statistics, the electrons-to-ADU conversion, the master CCD signal-to-noise equation including spatial pattern noise (SPN), SPN mitigation strategies, practical S/N measurement, and spectroscopic S/N.

Index: [[Observational_Astrophysics_MOC]] | Problem sets: [[2026_Detectors_SNR_problems]], [[2026_Magnitude_flux_problems]]

---

## 1. Modern detectors: CCD vs CMOS (slides 1 to 9)


- **Architecture (slide 2, 5)**:
  - **CCD (Charge-Coupled Device)**: photons generate photoelectrons in a single piece of silicon; charge is shifted pixel-to-pixel through shift registers to one (or a few) output amplifier(s) and ADC. Single amplifier gives uniform gain $g$ in $\text{e}^-/\text{ADU}$, high linearity, and stability, at the cost of slower serial readout. Typically back-illuminated for science.
  - **CMOS (Complementary Metal-Oxide-Semiconductor)**: each pixel converts charge to voltage locally with its own transistor/amplifier, enabling parallel readout (fast, random access, ROI readout), lower power, and cheaper mass fabrication, at the cost of lower fill factor (amplifier takes area), higher fixed-pattern noise (FPN), and pixel-to-pixel gain/offset variations requiring calibration.
- **Subpixel sensitivity (slide 3)**: CCDs are fabricated from a single silicon wafer with no interpixel gaps and uniform pixels, though response is color-dependent.
- **Laboratory comparison (slide 4, Peng Qiu et al. 2013)**: compares CMOS, EMCCD (electron-multiplying CCD), and FFCCD (full-frame CCD) flat-field non-uniformity ($0.95\%$, $0.81\%$, $0.52\%$). CMOS is noisier with lower fill factor.
- **Design consequences and numbers (slides 6, 8, 9)**:
  - **Pixel size**: $10$ to $15\,\mu\text{m}$ (scientific CCD) vs $6$ to $11\,\mu\text{m}$ (modern sCMOS).
  - **Read noise**: $1$ to $3\text{ e}^-$ typical ($2$ to $5\text{ e}^-$ broad range, $< 1\text{ e}^-$ specialized) for scientific CCD vs $1$ to $2\text{ e}^-$ for modern sCMOS (historically $10$ to $50\text{ e}^-$).
  - **Dark current at $-100^\circ\text{C}$**: $< 0.001\text{ e}^-\text{ pix}^{-1}\text{ s}^{-1}$ (CCD) vs $0.01$ to $0.05\text{ e}^-\text{ pix}^{-1}\text{ s}^{-1}$ (sCMOS).
  - **Full well**: $100$ to $200\text{ ke}^-$ (CCD) vs $30$ to $80\text{ ke}^-$ (sCMOS).
  - **Peak QE**: $90$ to $95\%$ (deep-depletion back-illuminated CCD) vs $70$ to $90\%$ (BSI CMOS).
  - **Frame rate**: $1$ to $10\text{ Hz}$ full frame (CCD, $0.1$ to $10\text{ Mpix/s}$) vs $10^2$ to $10^3\text{ Hz}$ with ROI (sCMOS, $10^7$ to $10^9\text{ pix/s}$).
  - **PRNU**: $0.1$ to $0.5\%$ (CCD) vs a few percent (CMOS).
  - **Cons**: CCD suffers from slow readout, high power, CTI, and blooming; CMOS suffers from FPN, gain variation, lower full well, and complex calibration.
- **Astronomical applications (slide 7)**: CCD preferred for precision photometry, spectroscopy, space telescopes (HST, Euclid VIS), and wide-field surveys (LSST/Rubin); CMOS/sCMOS preferred for high-speed imaging (lucky imaging, AO), planetary/solar video, and transient detection / wavefront sensing.

Zettels: [[CCD basics]], [[CCD readout chain]], [[CCD detectors and SNR]], [[Full frame CCD, frame transfer CCD and CMOS readout architectures compared]].

---

## 2. CCD efficiency, linearity, and flux losses (slides 10 to 14)


- **Quantum efficiency (slide 10)**: CCD thinning pushes peak QE near $90\%$. Silicon becomes transparent at $\lambda > 1\,\mu\text{m}$ ($E_g = 1.12\text{ eV}$).
- **Linearity and fat pixel effect (slide 11, Mellier et al. 1986)**: full-field linearity is excellent, but single-pixel linearity departs due to charge migration between neighbouring pixels, now called the **fat pixel effect** (brighter-fatter effect).
- **References (slide 12)**: Mackay (1986), Leach et al. (1980), Gudehus et al. (1985), Mellier et al. (1986), Amelio (1974); calibration: Bessell (1979), Cousins (1980), Beckert et al. (1989), Ortolani (1992).
- **Preliminary conclusions (slide 13)**: no pixel gaps in CCDs; charges can spill and the PSF can vary with wavelength; gain is stable and weakly temperature-dependent; wide-band passband systems still vary between different CCDs even when the same filters are used (because the system bandpass is the product of filter and detector QE).
- **Flux losses (slide 14, Ortolani)**: most photons are lost in the telescope plus instrument optics, not in modern detectors.

Zettels: [[CCD basics]], [[Magnitudes and photometric systems]], [[Filter systems and bandpasses]].

---

## 3. Poisson statistics and electrons to ADU (slides 15 to 19, new in 2026)


- **Counting setup (slide 15)**: uniform constant illumination with photon rate $s$ per pixel gives photoelectron rate $s_e = \mathrm{QE} \cdot s$. Over $n$ independent exposures of duration $t$, each pixel does not register the same integer count.
- **Binomial to Poisson limit (slide 16)**: for $\nu$ successes in $n$ trials with probability $p$ ($q = 1-p$), $B_{n,p}(\nu) = \binom{n}{\nu} p^\nu q^{n-\nu}$. As $n \to \infty$ with $\mu = pn$ finite:

  $$P_\mu(\nu) = e^{-\mu}\frac{\mu^\nu}{\nu!}, \qquad \mu = s_e t, \qquad \sigma_\nu^2 = \mu$$

![obs26 ccd-16](../../../assets/images/obs26_ccd-16.png)
*Binomial-to-Poisson limit and 50-exposure histogram for a single pixel (Cassata, Observational Astrophysics 2026, slide 16).*

- **Scaling with exposure time (slide 17)**: for constant $s_e = 5\text{ e}^-\text{ s}^{-1}\text{ pix}^{-1}$ over 120 exposures at $t = 1, 10, 100, 1000\text{ s}$ ($\mu = 5, 50, 500, 5000$), the mean grows as $\langle N \rangle = \mu = s_e t$, the absolute shot noise grows as $\sigma = \sqrt{\mu} = \sqrt{s_e t}$, and the relative noise $\sigma/\mu = 1/\sqrt{\mu}$ drops ($44.7\%, 14.1\%, 4.5\%, 1.4\%$).

![obs26 ccd-17](../../../assets/images/obs26_ccd-17.png)
*Poisson histograms across four orders of magnitude in exposure time at fixed photoelectron rate (Cassata, Observational Astrophysics 2026, slide 17).*

- **From electrons to ADU (slide 18)**: with gain $g = \text{e}^-/\text{ADU}$:

  $$\mu_{\rm ADU} = \frac{\mu_e}{g}, \qquad \sigma_{\rm ADU} = \frac{\sigma_e}{g} = \frac{\sqrt{\mu_e}}{g}, \qquad \frac{S}{N} = \frac{\mu_{\rm ADU}}{\sigma_{\rm ADU}} = \frac{\mu_e/g}{\sqrt{\mu_e}/g} = \sqrt{\mu_e}$$

  The S/N is independent of gain. Crucially, the variance in ADU is:

  $$\sigma_{\rm ADU}^2 = \frac{\sigma_e^2}{g^2} = \frac{\mu_e}{g^2} = \frac{\mu_{\rm ADU}}{g} \neq \mu_{\rm ADU}$$

  Therefore, **the number of ADU does not follow Poisson statistics**.
- **Worked example (slide 19)**: $\mu_e = 1000\text{ e}^-$ with $g = 2\text{ e}^-/\text{ADU}$ gives $\mu_{\rm ADU} = 500\text{ ADU}$, $\sigma_e = \sqrt{1000} = 31.62\text{ e}^-$, $\sigma_{\rm ADU} = \sqrt{500/2} = 15.81\text{ ADU}$, and $S/N = 31.62$ in both units. Applying $\sqrt{500} = 22.36\text{ ADU}$ is wrong.

![obs26 ccd-18](../../../assets/images/obs26_ccd-18.png)
*Gain conversion from photoelectrons to ADU and proof that ADU counts are not Poissonian (Cassata, Observational Astrophysics 2026, slide 18).*

Zettels: [[CCD noise sources]], [[CCD readout chain]], [[Poisson error of a CCD count, converting ADU to electrons before taking the square root]].

---

## 4. Signal-to-noise ratio and noise sources (slides 20 to 23)


- **Four noise sources (slide 20)**:
  1. **Read-out noise (RON)**: constant per pixel per readout (handful of $\text{e}^-$); matters for faint sources, short exposures, or spectroscopy.
  2. **Thermal / dark noise (Dark)**: generated with shutter closed; grows with $t$, suppressed by cooling.
  3. **Shot noise**: Poisson fluctuation $\propto \sqrt{S_{\rm tot}}$, where $S_{\rm tot}$ includes both source and sky.
  4. **Spatial pattern noise (SPN)**: pixel-to-pixel sensitivity variations ($\sim 1\%$ raw, $\sim 0.1$ to $0.5\%$ after flat-fielding); sets the real ceiling on S/N and limiting magnitude.
  Convention (slide 20 footnote): examples are in photoelectrons; when ADU are used, $g = 1\text{ e}^-/\text{ADU}$ unless stated otherwise.
- **Sky background is never zero (slides 21 to 22)**: $V$-band sky surface brightness ranges from $17$ to $19\text{ mag arcsec}^{-2}$ (urban), $21.8$ to $22.0$ (Paranal, Mauna Kea: airglow + zodiacal), $22.0$ to $22.5$ (HST LEO: zodiacal), $22.2$ to $22.6$ (Euclid/JWST L2: zodiacal), to $24$ to $25$ (outer Solar System $>5\text{ AU}$: Galactic + extragalactic).
  With source and sky shot noise added in quadrature, $N = \sqrt{(s + S_{\rm sky})t}$. When $S_{\rm sky} \gg s$:

  $$\frac{S}{N} \approx \frac{s t}{\sqrt{S_{\rm sky} t}} = \frac{s}{\sqrt{S_{\rm sky}}}\sqrt{t}$$

- **Shot-noise example (slide 23)**: $1\text{ arcsec}^2$ aperture, $\mu_{V,\text{sky}} = 21.5\text{ mag arcsec}^{-2}$, $m_{V,\text{source}} \approx 24.75$ ($\Delta m = 3.25\text{ mag} \implies$ flux ratio $20$), illustrative rates $s = 5\text{ ADU s}^{-1}$, $S_{\rm sky} = 100\text{ ADU s}^{-1}$ ($g = 1\text{ e}^-/\text{ADU}$), $t = 1000\text{ s}$. Total counts on source $= 105\,000$ ($N_S = \sqrt{105\,000} \approx 324$), sky alone $= 100\,000$ ($N_{\rm sky} \approx 316$), giving $S/N \approx 5000/324 \approx 15.4$ (or $5\sqrt{1000/100} \approx 15.8 \approx 16$).

Zettels: [[CCD noise sources]], [[Sky brightness]], [[The CCD equation]].

---

## 5. Master CCD equation with SPN and limiting regimes (slides 24 to 30)


- **General CCD equation (slides 25 to 26)**: for an aperture containing $N_{\rm pix} \approx \pi (r_{\rm ap}/\text{scale})^2$ pixels, signal $S = s\,t$ and total noise variance:

  $$N^2 = N_{\rm pix}\,\mathrm{RON}^2 + N_{\rm pix}\,\mathrm{Dark}\,t + s\,t + N_{\rm pix}\,S_{\rm sky}\,t + \bigl[\mathrm{SPN}\cdot(N_{\rm pix}\,S_{\rm sky} + s)\,t\bigr]^2$$

  where the per-pixel sky rate from sky surface brightness $\mu_{\rm sky}$ (in $\text{mag arcsec}^{-2}$) and zero point $\mathrm{ZP}$ is:

  $$s_{\rm bkg} = 10^{-0.4(\mu_{\rm sky} - \mathrm{ZP})}\cdot\text{scale}^2, \qquad s = 10^{-0.4(m_* - \mathrm{ZP})}$$

  Space vs ground (slide 26): a smaller PSF (HST $0.1$ to $0.2''$, scale $0.05''/\text{pix}$, $\mu_{\rm sky} = 22.5$) allows a smaller physical aperture on the sky than ground ($0.6$ to $1''$, scale $0.2''/\text{pix}$, $\mu_{\rm sky} = 21.5$): for $N_{\rm pix} = 10\text{ pix}$, collected sky flux is $\sim 0.6\text{ e}^-/\text{s}$ in space vs $\sim 25\text{ e}^-/\text{s}$ on the ground.

![obs26 ccd-25](../../../assets/images/obs26_ccd-25.png)
*Spatial pattern noise and the general CCD noise variance equation (Cassata, Observational Astrophysics 2026, slide 25).*

- **Three S/N vs exposure-time slopes (slides 27 to 29)**:
  1. **RON-limited** (short $t$): $\mathrm{S/N} \propto t$.
  2. **Shot-noise-limited** (intermediate $t$, source or sky): $\mathrm{S/N} \propto t^{0.5}$.
  3. **SPN-limited** (large $t \to \infty$):

     $$\frac{S}{N} \to \frac{s}{\mathrm{SPN}\cdot(s + N_{\rm pix}\,s_{\rm bkg})} = \text{const}$$

     - Bright-source limit ($s \gg N_{\rm pix} s_{\rm bkg}$, slide 27 HST, $m_\ast = 25$, $\mathrm{SPN} = 0.3\%$): $\mathrm{S/N} \to 1/\mathrm{SPN}$ (exact value $267$, slide notes $\sim 250$).
     - Intermediate ground case (slide 28, $m_\ast = 23$, $s = 15.85$, $N_{\rm pix} s_{\rm bkg} = 25.2$): $\mathrm{S/N} \to 129$ (slide notes $\sim 120$).
     - Faint sky-dominated ground case (slide 29, $m_\ast = 26$, $s = 1.0\text{ e}^-/\text{s}$): $\mathrm{S/N} \to s/(\mathrm{SPN}\,N_{\rm pix}\,s_{\rm bkg}) \approx 13$.

![obs26 ccd-27](../../../assets/images/obs26_ccd-27.png)
*S/N vs exposure time showing the RON-limited ($t$), shot-noise-limited ($t^{0.5}$), and SPN-limited (constant) regimes (Cassata, Observational Astrophysics 2026, slide 27).*

- **Limiting magnitude plateau (slide 30)**: at fixed $\mathrm{S/N} = 5$ for the ground setup ($\mu_{\rm sky} = 21.5$, $\text{scale} = 0.2''/\text{pix}$, $\mathrm{ZP} = 26$, $\mathrm{SPN} = 0.3\%$, $N_{\rm pix} = 10$), integrating beyond $t \sim 10^4\text{ s}$ reaches a hard floor near $m_{\rm lim} \approx 27.05\text{ mag}$ and does not go fainter.

![obs26 ccd-30](../../../assets/images/obs26_ccd-30.png)
*Limiting magnitude at S/N = 5 versus exposure time, saturating near 27.04 mag above 10^4 s due to SPN (Cassata, Observational Astrophysics 2026, slide 30).*

Zettels: [[The CCD equation]], [[Spatial pattern noise and its mitigation]].

---

## 6. Reducing SPN and practical imaging S/N (slides 31 to 39)


- **Flat-fielding (slides 31 to 33)**: dome flats have a different SED from astronomical sources; sky flats match better but cost observing time and vary in time. Per Leach et al. (1980), flat-fielding alone rarely beats $\mathrm{SPN} \sim 0.1\%$ (and $\sim 1\%$ on large spatial scales).
- **Drift scanning (slide 34, Hall & Mackay 1984)**: charge is clocked across the CCD at the same rate the sky drifts, so each source accumulates charge across many physical pixels, averaging SPN from $\sim 1\%$ down to $\sim 0.1\%$ (or $0.06\%$ of sky after column removal).
- **Dithering (slide 35)**: split exposure into shifted sub-exposures and align/average in post-processing so the source falls on different pixels, averaging down SPN. Disadvantages: higher readout overhead and reduced effective survey area. Sub-pixel dithering improves PSF sampling (e.g. HST).
- **Defocusing (slide 36)**: spread a bright star over many pixels to average out SPN; standard technique in exoplanet transit photometry.
- **Need for flux accuracy (slide 37)**: $1$ to $5\%$ photometry matters astrophysically, e.g. in old star clusters, $\Delta V \approx 0.1\text{ mag}$ at the main-sequence turnoff shifts the inferred age by $\sim 1.5\text{ Gyr}$, and $E(B-V) = 0.03$ produces $\Delta V \approx 0.1\text{ mag}$.
- **Stacking (slide 38)**: Dragonfly Telephoto Array (Abraham et al. 2014) achieves ultra-deep low-surface-brightness ground imaging by stacking many small ($15\text{ cm}$) coated telephoto lenses.
- **Practical S/N measurement in imaging (slide 39)**: measure $\sum f_{\rm pix} = S + \mathrm{bkg}$ in an aperture around the source; place $N$ identical apertures at random empty sky positions to measure the mean $\mathrm{bkg}$ and empirical scatter $\mathrm{rms}$; compute $\mathrm{S/N} = S/\mathrm{rms}$. This naturally captures correlated noise and residual background structure.

Zettels: [[Spatial pattern noise and its mitigation]], [[CCD calibration steps]], [[Aperture photometry]].

---

## 7. Signal-to-noise ratio in spectroscopy (slides 40 to 41)


- **Dispersion makes RON important (slide 40)**: using the same ground example ($\mu_{\rm sky} = 21.5$, $m_\ast = 23$, $N_{\rm pix} = 10$, $t = 1000\text{ s}$), total electrons are $\sim 25\,000$ (sky) and $\sim 16\,000$ (source). Spreading the light over $\sim 1000$ spectral pixels leaves only $\sim 25\text{ e}^-$ (sky) and $\sim 16\text{ e}^-$ (source) per spectral pixel. With $\mathrm{RON} = 3\text{ e}^-$ ($\mathrm{RON}^2 = 9$ per pixel, $90$ across 10 spatial pixels), read noise becomes comparable to sky and source shot noise.
- **Emission-line S/N scaling (slide 41)**: in accumulated signal (not flux), doubling exposure time doubles $S_{\rm line}$ ($200 \to 400$), $S_{\rm cont}$ ($80 \to 160$), and $S_{\rm sky}$ ($20 \to 40$). The continuum noise $\sigma_{\rm cont} = \sqrt{S_{\rm cont} + S_{\rm sky}}$ grows by $\sqrt{2}$ ($10 \to \sqrt{200} \approx 14.1$), so $\mathrm{S/N} = S_{\rm line}/\sigma_{\rm cont}$ grows by $\sqrt{2}$ ($20 \to 28.3 \approx 20\sqrt{2}$).

![obs26 ccd-41](../../../assets/images/obs26_ccd-41.png)
*Spectroscopic emission-line S/N in accumulated signal when exposure time is doubled (Cassata, Observational Astrophysics 2026, slide 41).*

Zettels: [[Spectroscopic signal-to-noise ratio]].

---

## What changed vs 2025 deck


The 2026 deck expanded from 36 to 41 slides and fixed several quantitative and conceptual issues from 2025:

1. **Five new slides on Poisson statistics and ADU conversion (slides 15 to 19)**: added explicit binomial-to-Poisson derivation, 120-exposure histograms at $\mu = 5, 50, 500, 5000$, and the proof that ADU counts do not follow Poisson statistics ($\sigma_{\rm ADU}^2 = \mu_{\rm ADU}/g$) with the $1000\text{ e}^-$, $g = 2$ worked example.
2. **Explicit gain convention (slide 2, slide 20)**: slide 2 writes $g = \mathrm{GAIN}\ [\text{e}^-/\text{ADU}]$ and slide 20 adds a footnote stating that examples are in photoelectrons (or ADU with $g = 1\text{ e}^-/\text{ADU}$).
3. **Corrected shot-noise example magnitude (slide 23 vs old slide 18)**: fixed source magnitude from $m_V = 22.4$ to $m_V \approx 24.75$ so it matches the $20\times$ flux ratio ($s = 5$ vs $S_{\rm sky} = 100$ at $\mu_{\rm sky} = 21.5$, since $21.5 + 2.5\log_{10}(20) = 24.75$), and stated the $1\text{ arcsec}^2$ aperture and $g = 1$ assumption.
4. **Aperture notation and SPN quadrature fix (slides 25 to 30, 40 vs old slides 20 to 25, 35)**: replaced area symbol $A$ with $N_{\rm pix} \approx \pi (r_{\rm ap}/\text{scale})^2$, fixed the missing quadrature square on the SPN term in the RON=Dark=0 formula on slide 25, and added explicit space ($0.6\text{ e}^-/\text{s}$) vs ground ($25\text{ e}^-/\text{s}$) sky flux numbers on slide 26.
5. **Corrected spectroscopy numbers and y-axis (slides 40 to 41 vs old slides 35 to 36)**: slide 40 updated total source counts from $15\,000$ to $16\,000\text{ e}^-$ ($15.85 \times 1000$) and per-pixel source counts from $10$ to $16\text{ e}^-$. Slide 41 replaced `Flux [erg/cm2/s/A]` (which does not double with exposure time) with `Accumulated signal` ($S_{\rm line} = 200 \to 400$, $S_{\rm cont} = 80 \to 160$, $S_{\rm sky} = 20 \to 40$, $\sigma_{\rm cont} = 10 \to 14$).

---

## Linked References


- [[Observational_Astrophysics_MOC]]
- [[2026_Detectors_SNR_problems]]
- [[2026_Magnitude_flux_problems]]
- [[CCD detectors and SNR]]
- [[CCD basics]]
- [[CCD readout chain]]
- [[CCD noise sources]]
- [[The CCD equation]]
- [[Spatial pattern noise and its mitigation]]
- [[Spectroscopic signal-to-noise ratio]]
- [[Aperture photometry]]
- [[CCD calibration steps]]
