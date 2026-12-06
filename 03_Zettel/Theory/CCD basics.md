---
layout: "default"
title: "CCD basics"
---
a CCD (charge-coupled device) is the workhorse imaging detector of optical astronomy. it converts photons into countable electrons in a pixel array, with high quantum efficiency, low noise, and clean linear response.

Source 2026: [[2026_CCD_and_SNR]] (Deck 4 slides 2 to 14).

## the pixel as a MOS capacitor

each pixel is a **metal-oxide-semiconductor capacitor**: silicon substrate, SiO$_2$ insulating layer, polysilicon gate on top. positive bias on the gate creates a depletion region in the silicon, a potential well that traps electrons.

incoming photon with $E_\gamma > E_{\rm gap}^{\rm Si} = 1.12$ eV (i.e. $\lambda < 1100$ nm) has a chance of producing an electron-hole pair via photoelectric absorption in silicon. the electron drifts into the well. the hole is swept away. **one photon $\to$ one electron** (no internal gain, unlike MCPs or EMCCDs).

at the end of integration, the gate voltages are clocked to shift charge along the columns and through a serial register to the on-chip amplifier.

## quantum efficiency $\eta(\lambda)$

probability that an arriving photon produces a detected electron:
$$\eta(\lambda) = \frac{N_{\rm electrons}}{N_{\rm photons}}$$

modern back-illuminated, thinned, anti-reflection-coated science CCDs: $\eta > 0.9$ across most of the visible. front-illuminated CCDs lose photons to gate absorption, especially in the blue.

QE curve has hard cutoffs:
- **blue edge**: limited by gate / window absorption.
- **red edge** ($> 900$ nm): silicon becomes transparent, photon depth $>$ pixel depth. sometimes recovered by **deep depletion** CCDs.

## key per-pixel parameters

- **full well capacity**: $100$ to $200\text{ ke}^-$ for scientific CCDs ($30$ to $80\text{ ke}^-$ for modern sCMOS, Cassata 2026 slide 8). above this the well saturates and overflows (blooming).
- **pixel size**: typically $10$ to $15\,\mu$m for scientific CCDs ($6$ to $11\,\mu$m for sCMOS). matched to seeing-disk via plate scale (typical: $0.2$ to $0.5''$/pix, several pixels per FWHM for Nyquist sampling).
- **pixel count**: from $4 \times 10^6$ (small science CCDs) to $\sim 10^9$ (DECam, LSST focal plane mosaics).
- **thickness**: $15\,\mu$m for thinned, $\sim 100\,\mu$m for deep-depletion (for red-sensitive applications).
- **fill factor**: fraction of pixel area sensitive to light, close to 1 for back-illuminated CCDs (single piece of silicon, no interpixel gaps, uniform subpixel response; slide 3).
- **fat pixel effect**: while full-field linearity is excellent, single-pixel linearity departs due to charge migration between adjacent pixels (Mellier et al. 1986; slide 11).

## readout architectures

- **frame transfer**: half the chip is exposed. charge is rapidly shifted to a covered storage area, then read out. allows "no shutter" mode.
- **interline transfer**: each pixel column has a paired masked column. charge transferred horizontally then shifted out. used in CMOS but rare in scientific CCDs.
- **drift mode** (LSST): continuously read out while the sky drifts across.

## trade-offs

- **deep wells** vs **small pixels**: bigger pixels store more charge but sample the PSF coarsely.
- **fast readout** vs **low read noise**: faster readout = more electronic noise per pixel.
- **back-illuminated** (high QE) vs **front-illuminated** (cheaper, more robust).
- **thinned** (better blue) vs **deep depletion** (better red).

every science instrument is a specific compromise: e.g. DECam uses $250\,\mu$m thick deep-depletion CCDs for red-band sensitivity at $z$-band.

## worked example

a photon needs more than the band gap, $1.12$ eV, to free an electron. the cutoff wavelength is $1240/1.12 = 1107$ nm, so silicon is blind beyond $1.1\,\mu$m.

an optical photon makes one electron. an X-ray photon of $5.9$ keV makes $5900/3.65 \approx 1600$ electrons, which is why a CCD measures the energy of each X-ray.

a full well of $100\,000$ e$^-$ with a gain of $1.5$ e$^-$/ADU fills a 16-bit converter ($65\,535$ ADU) at $98\,000$ e$^-$.

## where it goes wrong

- a front-illuminated chip has low sensitivity in the blue, because the light must cross the electrodes.
- when a pixel overflows, the charge bleeds along the column. this is blooming.
- thin chips show fringes in the red, from interference of sky lines inside the silicon.

## see also

- [[CCD detectors and SNR]]
- [[CCD readout]]
- [[CCD readout chain]]
- [[CCD noise sources]]
- [[The CCD equation]]
- [[The p-n junction]]
- [[Quantum efficiency]]
- [[Charge-Coupled Device]]
- [[Other detectors]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_ccd-01.png](../../assets/images/obs_ccd-01.png)
*2025 deck slide 1: title slide, Detectors and S/N, Topic 4 (Cassata, Observational Astrophysics 2025).*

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


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Charge-coupled device|500](https://commons.wikimedia.org/wiki/Special:FilePath/Delta-Doped_Charged_Coupled_Devices_%28CCD%29_for_Ultra-Violet_and_Visible_Detection.jpg?width=600)
*Lead figure of the Wikipedia article Charge-coupled device* ([Commons file page](https://commons.wikimedia.org/wiki/File:Delta-Doped_Charged_Coupled_Devices_%28CCD%29_for_Ultra-Violet_and_Visible_Detection.jpg), see file page, Public domain, as used on the Wikipedia article [Charge-coupled device](https://en.wikipedia.org/wiki/Charge-coupled_device))

- **Charge-coupled device**. "A charge-coupled device (CCD) is an integrated circuit containing an array of linked, or coupled, capacitors. Under the control of an external circuit, each capacitor can transfer its electric charge to a neighboring capacitor. CCD sensors are a major technology used in digital imaging." ([Wikipedia](https://en.wikipedia.org/wiki/Charge-coupled_device))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[CCD calibration steps]]
- [[CCD noise sources]]
- [[CCD readout chain]]
- [[Cosmic rays and bad pixels]]
- [[Linearity and saturation]]
- [[Other detectors]]
- [[The CCD equation]]
- [[Observational_Astrophysics_MOC]]

