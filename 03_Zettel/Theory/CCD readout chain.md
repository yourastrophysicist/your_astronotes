---
layout: "default"
title: "CCD readout chain"
---
after integration, accumulated charge has to be moved off the pixel array, amplified, and digitised. this **readout chain** introduces three new specifications: gain, bias, and read noise.

Source 2026: [[2026_CCD_and_SNR]] (Deck 4 slides 2, 5 to 9, 18 to 19). Worked problem: [[2026_Detectors_SNR_problems]] (Problem 4).

## the steps

1. **parallel transfer** (slow shifts): charge in each column is shifted one row at a time toward the serial register. controlled by clocked gate voltages.
2. **serial transfer**: charge in the bottom row is shifted along the serial register to the on-chip amplifier, one pixel at a time.
3. **amplifier**: a JFET converts the small charge packet ($\sim 10^4$ electrons typical for a sky pixel) to a voltage signal.
4. **ADC**: voltage is digitised by an analog-to-digital converter, producing **ADU** (analog-to-digital units).

## gain

defined as the conversion factor:
$$g = \frac{\text{electrons}}{\text{ADU}}$$

a $g = 1.5$ e$^-$/ADU CCD records $1500$ electrons as $1000$ ADU. set by the on-chip amplifier and ADC scaling.

crucially, **ADUs do not follow Poisson statistics** ([[2026_CCD_and_SNR]] slides 18 to 19):
$$\mu_{\rm ADU} = \frac{\mu_e}{g}, \qquad \sigma_{\rm ADU} = \frac{\sigma_e}{g} = \frac{\sqrt{\mu_e}}{g} \implies \sigma_{\rm ADU}^2 = \frac{\mu_{\rm ADU}}{g}$$
while $\mathrm{S/N} = \mu_{\rm ADU}/\sigma_{\rm ADU} = \sqrt{\mu_e}$ is independent of $g$. always convert ADU rates to photoelectrons before computing Poisson variances.

practical implications:
- **high gain** (large $g$, fewer ADU per electron): more dynamic range, less precision in low signal.
- **low gain** (small $g$, more ADU per electron): less dynamic range, more precision.

choosing the gain: aim for $\sigma_{\rm RN}/g \approx 1$ ADU so that read noise is just visible at the digitiser level. ADC bit depth: typical $16$-bit ADC = $2^{16} = 65\,536$ levels, sets the upper end of dynamic range with the chosen $g$.

## bias and overscan

the analog electronics are designed so that zero electrons in the pixel produce a non-zero ADU value, called the **bias level** ($\sim 1000$ ADU typically). this avoids problems near the digitiser zero-rail and ensures readout noise is properly digitised.

the bias is measured frame-by-frame from an **overscan** region: a strip of the CCD readout where the serial register clocks past the end of the actual pixels, producing zero-electron readouts whose mean is the bias.

calibration: subtract a master bias (average of many zero-second exposures) and an overscan column from each science frame.

## read noise

the unavoidable electronics noise added to each pixel each readout. it has two main sources:
- **kTC noise** in the reset transistor.
- **white noise** in the JFET amplifier.

quantified as $\sigma_{\rm RN}$ in **electrons per pixel per readout**. typical values:
- top-tier scientific CCDs (e.g. LSST, MUSE): $\sigma_{\rm RN} \approx 2$ to $5$ e$^-$/pix.
- mid-range research CCDs: $5$ to $10$ e$^-$/pix.
- consumer DSLRs: $\sim 10$ to $20$ e$^-$/pix.

**critically, read noise is per readout, not per second**. one exposure = one $\sigma_{\rm RN}$. taking $K$ shorter exposures of the same total time accumulates $K$ readouts, hence $\sqrt{K}$ more read noise than one long exposure.

read-out speed vs read noise: faster readout gives more $\sigma_{\rm RN}$. modern CCDs offer a "slow" mode for low noise and a "fast" mode for transient/imaging surveys.

## charge transfer efficiency (CTE)

each shift is not perfect: some electrons are lost or smeared. CTE is the per-pixel transfer efficiency, typically $> 0.99999$. for a $4 \text{k} \times 4$k chip, total transfers $\sim 8000$, so $\sim 0.99999^{8000} \approx 0.92$ of charge survives, marginal. for very faint sources at the far end of a serial register, CTE losses bias photometry. mitigated by **charge injection** (adding a known signal) and post-processing CTE correction.

## worked example

a charge transfer efficiency of $0.99999$ sounds perfect. over the 4096 transfers from the far corner:

$$0.99999^{4096} = e^{-0.041} = 0.960$$

4% of the charge is left behind. with $0.999999$ the loss is 0.4%.

reading a $4096 \times 4096$ chip through one amplifier at 1 MHz takes 17 s, at 100 kHz it takes 168 s.

## where it goes wrong

- reading faster raises the read noise. the readout speed is a choice between time and noise.
- the gain is in electrons per ADU. a larger number means fewer ADU for the same charge.
- the bias is an electronic offset, not light. it is there even in a zero-second exposure.
- in space the transfer efficiency degrades with radiation damage, and the trails must be modelled.

## see also

- [[CCD basics]]
- [[CCD readout]]
- [[CCD detectors and SNR]]
- [[CCD noise sources]]
- [[The CCD equation]]
- [[Charge-Coupled Device]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_ccd-09.png](../../assets/images/obs_ccd-09.png)
*2025 deck slide 9: CCD vs CMOS: summary of pros and cons (Cassata, Observational Astrophysics 2025).*

![obs_ccd-10.png](../../assets/images/obs_ccd-10.png)
*2025 deck slide 10: CCD efficiency: thinning gives QE near 90% at the peak, silicon transparent above 1 micron (Cassata, Observational Astrophysics 2025).*

![obs_ccd-11.png](../../assets/images/obs_ccd-11.png)
*2025 deck slide 11: CCD linearity in the full field and in single pixels, the fat pixel effect (Mellier et al. 1986) (Cassata, Observational Astrophysics 2025).*

![obs_ccd-12.png](../../assets/images/obs_ccd-12.png)
*2025 deck slide 12: references for the S/N of CCDs and for data calibration (Cassata, Observational Astrophysics 2025).*

![obs_ccd-13.png](../../assets/images/obs_ccd-13.png)
*2025 deck slide 13: preliminary conclusions: no pixel gaps, charge spill, stable gain, passbands differ between CCDs (Cassata, Observational Astrophysics 2025).*

![obs_ccd-14.png](../../assets/images/obs_ccd-14.png)
*2025 deck slide 14: flux losses: most photons are lost in telescope and instrument, not in the detector (Ortolani) (Cassata, Observational Astrophysics 2025).*

![obs_ccd-15.png](../../assets/images/obs_ccd-15.png)
*2025 deck slide 15: S/N definition and the four noise sources: RON, dark, shot noise, SPN (Cassata, Observational Astrophysics 2025).*

![obs_ccd-16.png](../../assets/images/obs_ccd-16.png)
*2025 deck slide 16: S/N as a measure of signal over noise; the sky is the largest noise to beat (Cassata, Observational Astrophysics 2025).*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Charge-coupled device|500](https://commons.wikimedia.org/wiki/Special:FilePath/Delta-Doped_Charged_Coupled_Devices_%28CCD%29_for_Ultra-Violet_and_Visible_Detection.jpg?width=600)
*Lead figure of the Wikipedia article Charge-coupled device* ([Commons file page](https://commons.wikimedia.org/wiki/File:Delta-Doped_Charged_Coupled_Devices_%28CCD%29_for_Ultra-Violet_and_Visible_Detection.jpg), see file page, Public domain, as used on the Wikipedia article [Charge-coupled device](https://en.wikipedia.org/wiki/Charge-coupled_device))

- **Charge-coupled device**. "A charge-coupled device (CCD) is an integrated circuit containing an array of linked, or coupled, capacitors. Under the control of an external circuit, each capacitor can transfer its electric charge to a neighboring capacitor. CCD sensors are a major technology used in digital imaging." ([Wikipedia](https://en.wikipedia.org/wiki/Charge-coupled_device))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[CCD basics]]
- [[CCD calibration steps]]
- [[CCD noise sources]]
- [[Cosmic rays and bad pixels]]
- [[Linearity and saturation]]
- [[The CCD equation]]
- [[Observational_Astrophysics_MOC]]

