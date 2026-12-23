---
layout: "default"
title: "DPACP AVU-BAM Basic Angle Monitoring 66 months"
---
# DPACP AVU-BAM Basic Angle Monitoring 66 months

## Metadata
- **Authors:** Alberto Riva, Mario G. Lattanzi, Mario Gai, Ronald Drimmel, Deborah Busonero, Raffaella Buzzi, Enrico Licata, Lorenzo Bramante, Rosario Messineo, Luigi Squillante, Roberto Morbidelli, and Maria Sarasso (INAF-OATo & ALTEC, Torino)
- **Publication:** Astronomy & Astrophysics, Gaia DR4 special issue (manuscript no. 260922AvuBam9.1, dated September 23, 2026; status: proofs)
- **PDF:** 260922AvuBam9.1.pdf
- **Reference index:** [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read pages 1 to 13 of 260922AvuBam9.1.pdf in full (Sects. 1 to 7 and Tables 1 and 2). All numbers, equations, and event timestamps come directly from the PDF.

## Executive Summary
The Astrometric Verification Unit Basic Angle Monitor pipeline (AVU/BAM) at the Italian Data Processing Centre (DPCT, Torino) provides a double-blind, independent verification of Gaia's Basic Angle Variation (BAV) across the full 66-month DR4 science baseline, from **OBMT 1078.3795 Rev** (2014 July 25, 10:30:00 UTC) to **OBMT 9100.2963 Rev** (2020 January 20, 22:00:00 UTC) (p. 1 to p. 3). Operated completely independently of AGIS and AVU-GSR, AVU/BAM cleans cosmic rays by across-scan spike cutting, bins each frame to 1D for non-parametric cross-correlation against a 1-revolution median template (Raw Data Processing, RDP), and characterises BAV with sliding 10-revolution Discrete Fourier Transforms (DFTs) (p. 2, p. 4, p. 5). It independently confirms that BAV is governed by the ~6-hour fundamental spin frequency and its first three harmonics, modulated by Gaia's 62.97-day spin precession (with a clean step at Rev 8346 when reverse precession began) and the annual $1/r_\odot^2$ solar irradiance cycle (p. 5 to p. 7). It achieves an a-posteriori single-measurement RMS of **$\sim 14\ \mu\mathrm{as}$** ($\sim 2\ \mu\mathrm{as}$ over 15 min), diagnoses the Rev 2330 to 3020 noisy "cloud" as FOV2 window mis-centring, and publishes a chronological catalogue of all major spacecraft disturbances and VPU resets in DR4 (p. 7, p. 9, pp. 12-13). See also [[Basic Angle variations in Gaia, BAM vs ODAS vs AVU-BAM, and the LIR thermal origin]] and [[DPACP-290_Monitoring_the_Basic_Angle]].

## 1. Operational Role and Double-Blind Verification (Sect. 1)
Gaia's two telescopes (Astro1 / Preceding FOV1 and Astro2 / Following FOV2) are separated by the nominal Basic Angle of **$106.5^\circ$** in the plane orthogonal to the spin axis, spinning with a mean period of **6 hours and 75 seconds** (~4 revolutions per day), so most stars cross both FOVs within ~2 hours (p. 1). Because the BA is the fundamental angular gauge enabling absolute parallax, any uncalibrated BAV degrades the global sphere reconstruction.

Within DPAC, the Astrometric Verification Unit (AVU) at DPCT (one of six DPAC data processing centres) was built to provide double-blind verification of elements affecting the astrometric error budget (p. 2). AVU/BAM has run continuously since launch in both daily 24-hour monitoring (~4 revolutions/day) and cyclic long-term analysis. Its outputs have **never** been fed into [[03_Astrometric_Processing_AGIS\|AGIS]] or AVU-GSR, guaranteeing statistical and algorithmic independence from the main BAM pipeline in [[DPACP-290_Monitoring_the_Basic_Angle\|DPACP-290]] (p. 2).

## 2. Basic Angle Monitor Device and Observations (Sects. 2 & 3)
A single **850 nm** diode laser feeds two interferometers mounted on the common SiC torus, splitting the light into four beams (one pair per telescope) with fixed geometry and known phase relationship (p. 2). Key instrument and sampling parameters:

| Parameter | Value | Page |
|---|---|---|
| Laser wavelength $\lambda$ | 850 nm (single diode laser) | p. 2 |
| Individual beam diameter $D$ | 9 mm | p. 3 |
| Interferometer baseline $b$ | 0.54 m (540 mm, AL direction) | pp. 2-3 |
| Number of fringes in central diffraction lobe | $\sim 2.44\,b/D = 146$ fringes | p. 3 |
| AL fringe period $\mathrm{FP} = \lambda/b$ | 325 mas ($55\ \mu\mathrm{m}$, 5.5 AL pixels of $10\ \mu\mathrm{m}$) | p. 3 |
| Window format | $80 \times 1000$ samples (AC $\times$ AL) | p. 3 |
| Sample binning | AC: 4 pixels of $30\ \mu\mathrm{m}$; AL: 1 pixel of $10\ \mu\mathrm{m}$ | p. 3 |
| Integration + TDI read-out time | $18.681\ \mathrm{s} + 4.837\ \mathrm{s}$ | p. 3 |
| Sampling period $P_s$ / frequency $f_s$ / Nyquist $f_{\mathrm{Ny}}$ | $23.518\ \mathrm{s}$ / $\sim 42\ \mathrm{mHz}$ / $\simeq 21.3\ \mathrm{mHz}$ | p. 3 |
| DR4 time span (OBMT / TCB / UTC) | 1078.3795 to 9100.2963 Rev (J2014.5624599 to J2020.0531628 TCB; 2014 Jul 25 to 2020 Jan 20) | p. 3 |

- **1D approximation:** Strictly speaking, the BA is a 2D function of focal-plane position, whereas BAM samples only one dedicated detector location. For verification, AVU/BAM treats BAV as a 1D AL angular separation between LOS1 and LOS2, leaving focal-plane dependence to AGIS geometric calibration (p. 2).
- **Flux asymmetry and fringe tilt:** By design, LOS1 has more folding mirrors (~95% efficiency per reflection), so FOV1 receives roughly half the photon flux of FOV2 ($\sim 2 \times 10^9$ vs $\sim 4 \times 10^9\ \mathrm{ADU}$ per frame), and LOS1 fringes are slightly tilted (p. 4, p. 10).
- **Data flow:** Raw windows are downlinked to ESAC (DPCE, Madrid), passed through IDT, and then sent to DPCT for independent AVU/BAM reduction (p. 3).

## 3. AVU/BAM Data Analysis Pipeline (Sect. 4)

### 3.1 Cosmic-Ray Cleaning and Raw Data Processing (Sect. 4.1)
Because of a known defocus at the laser source, the single-beam diffraction envelope is closer to a Gaussian than a Bessel Airy function, illustrated by the ideal 1D interferogram (Eq. 1, p. 3):
$$E(x) = A \exp\!\left(-\frac{(x - \mu)^2}{2\sigma^2}\right) \sin\!\left(\frac{2\pi x}{\mathrm{FP}} + \alpha\right)$$
where $A, \mu, \sigma$ are the Gaussian envelope amplitude, centre, and width, $\mathrm{FP}$ is the spatial fringe period, and $\alpha$ is the fringe phase. Eq. 1 is illustrative only and is not fitted directly because optical aberrations distort both envelope and phase (p. 3).

Instead, AVU/BAM runs three stages:
1. **AC spike-cutting cosmic-ray cleaning:** Along AC, the interferogram envelope is smooth and unmodulated. A charged-particle hit turns an AC column profile into a "hill with a spike"; the filter cuts the spike and preserves the hill (pp. 3-4). Near-vertical particle tracks aligned with the fringes cannot be separated from real fringes; during normal operations these affect **$< 1\%$** of frames and are discarded in daily processing.
2. **1D AC binning and empirical template cross-correlation (RDP):** Each cleaned 2D frame is binned along AC to 1D to maximise signal-to-noise. A non-parametric 1D cross-correlation then measures the AL displacement of LOS1 and LOS2 relative to empirical reference templates built as the median stack of one complete revolution ($\sim 922$ images in 6 hours) (p. 4). The LOS1 minus LOS2 difference gives the BAV.
3. **Uncertainty propagation:** Formal uncertainties are validated via a dedicated signal simulation package using average error (AVE), normalised average error (NAE), and normalised standard deviation (NSD), combining analytical propagation with numerical error estimation where the model is complex (pp. 4-5).

### 3.2 Sliding-Window Fourier Analysis and Outlier Filtering (Sects. 4.2 & 4.3)
Before Fourier analysis, BAV measurements departing by more than **3 mas** from the main ~6-hour modulation are clipped (note: this simple filter breaks down near decontaminations where perturbations are huge) (p. 5). The 66-month series is then analysed in **10-revolution windows (60 h / 2.5 days)** stepped by **2 revolutions**. Each window is quadratically detrended and reconstructed via DFT using the fundamental and its first three harmonics (Eq. 2, p. 5):
$$\mathrm{BAV}(t) = (m t^2 + n t + q) + \sum_{i=0}^{3} A_i \sin(\omega_i t + \phi_i)$$
where $t$ is OBMT, $(m, n, q)$ are least-squares quadratic detrending coefficients, and $(A_i, \omega_i, \phi_i)$ are the amplitude, angular frequency, and phase of harmonic $i$. All DFT peaks with $i > 3$ are indistinguishable from noise (p. 5).

## 4. Results: Period, Amplitude, Noise, and Satellite Events (Sect. 5)

### 4.1 BAV Period and Spin-Axis Precession (Sect. 5.1)
The fundamental (~6 h, $46\ \mu\mathrm{Hz}$) and first three harmonics (~1/2, 1/3, 1/4 of the spin period) show a clear sinusoidal period modulation with a cycle of **~62.5 days**, closely matching Gaia's **62.97-day** spin-axis precession period (p. 5). As precession rotates the spin axis relative to the Sun, the solar illumination phase on any thermal coupling "hot spot" advances or delays slightly from revolution to revolution, lengthening or shortening the apparent BAV period (p. 6).

At **Rev 8346** (July 16, 2019, start of the extended mission's reverse-precession scanning law), all four harmonic periods exhibit a clean step discontinuity (dropping from ~21 675 s to ~21 555 s for the fundamental) with no disturbance to the payload itself (p. 6).

![gdr4 pavubam periods](../../../assets/images/gdr4_pavubam_periods.png)
*Fig. 6 of AVU-BAM, p. 5. Evolution of DFT-estimated periods (in seconds) for the fundamental and first three harmonics across DR4 (10-Rev windows). Visible features: the ~62.5-day precession cycle, the noisy Rev 2330-3020 cloud, and the sharp reverse-precession step at Rev 8346.*

### 4.2 BAV Amplitude and Solar Irradiance (Sect. 5.2)
The fundamental amplitude (~1 mas, rising smoothly over the 66 months from ~1.0 to ~1.4 mas) and harmonics $i=1,2,3$ show **six annual cycles** of length $\simeq 1500\ \mathrm{Rev}$ (~1460 Rev/yr), tracking the inverse-square solar irradiance $1/r_\odot^2$ along Gaia's L2 Lissajous orbit and the service-module nitrogen-oxide tank thermistor `NEI00056` (pp. 6-7). Presence of harmonics up to $i=3$ points to non-linear thermal diffusion inside the spacecraft (p. 10).

![gdr4 pavubam amplitudes](../../../assets/images/gdr4_pavubam_amplitudes.png)
*Fig. 7 of AVU-BAM, p. 6. Evolution of DFT amplitudes ($\mu\mathrm{as}$) for the fundamental and first three harmonics over 66 months, showing six annual cycles, decontamination spikes, and the Rev 2330-3020 anomaly.*

![gdr4 pavubam amp vs irradiance](../../../assets/images/gdr4_pavubam_amp_vs_irradiance.png)
*Fig. 8 of AVU-BAM, p. 7. Fundamental BAV amplitude (blue) compared against orbit-driven solar irradiance ($\propto 1/r_\odot^2$, red), confirming solar heating as the primary driver.*

### 4.3 A-Posteriori Random Noise (Sect. 5.3)
To measure real-world single-frame precision, AVU/BAM takes a typical quiet 10-Rev segment (**Rev 3541 to 3550**), subtracts the 4-harmonic Fourier fit (Eq. 2), and applies a Savitzky-Golay filter (polynomial order 3, window 21 samples) to remove remaining slow unmodelled payload drifts (pp. 6-7).

> [!math]- Derivation: 15-minute RMS precision scaling (p. 7)
> Subtracting the Savitzky-Golay curve from the Eq. 2 residuals yields a zero-mean Gaussian distribution with single-measurement $\sigma_1 \simeq 14\ \mu\mathrm{as}$ at cadence $P_s = 23.518\ \mathrm{s}$. Over $\Delta T = 900\ \mathrm{s}$ (15 min), the number of independent frames is $N = 900 / 23.518 \approx 38.27$ (my step), giving:
> $$\sigma_{900\mathrm{s}} = \frac{\sigma_1}{\sqrt{N}} \approx \frac{14\ \mu\mathrm{as}}{\sqrt{38.27}} \approx 2.26\ \mu\mathrm{as} \sim 2\ \mu\mathrm{as}$$
> This meets the requirement to monitor BAV at the $\mu\mathrm{as}$ level on ~15-minute timescales, and establishes BAM reliability to at least the $\simeq 10\ \mu\mathrm{as}$ level against the 1 mas thermoelastic oscillation (p. 7, p. 10).

### 4.4 Quiet vs Turbulent Intervals and the Rev 2330-3020 Anomaly (Sects. 5.4 & 5.5)
The first two years of DR4 were **turbulent** (frequent VPU resets until onboard SW patch v2.8.1 at Rev 2170 / SKM #17, plus early decontaminations and refocuses), whereas the second half of DR4 is mostly **quiet** (exemplified by Rev 3280-3330 vs turbulent post-decontamination Rev 2610-2710) (pp. 8-9).

![gdr4 pavubam events timeline](../../../assets/images/gdr4_pavubam_events_timeline.png)
*Fig. 12 of AVU-BAM, p. 8. Fundamental BAV amplitude with major DR4 satellite events overlaid: black bands mark decontaminations and safe modes; yellow vertical lines show early VPU resets (eliminated after SW patch v2.8.1); green = refocuses; red = Moon eclipses; magenta = FOV2 BAM window recentring.*

- **The Rev 2330 to 3020 "cloud" (Sect. 5.5.3):** After the second decontamination at **Rev 2330.617**, higher harmonics vanished into a noisy scatter cloud. Running the 10-Rev DFT separately on LOS1 and LOS2 proved that **LOS1 remained completely clean** while **LOS2 alone** produced the cloud (p. 9). The cause was that FOV2's BAM readout window was mis-centred after the decontamination, cropping part of the fringe pattern and reducing contrast until it was shifted by **52 AC pixels (13 binned samples)** at **Rev 3018.714** (22 Nov 2015) (p. 9, p. 12).

![gdr4 pavubam per fov](../../../assets/images/gdr4_pavubam_per_fov.png)
*Fig. 15 of AVU-BAM, p. 9. Separate DFT fundamental amplitudes for LOS1 (top) and LOS2 (bottom), demonstrating that the Rev 2330-3020 scatter cloud occurred strictly in LOS2 due to window mis-centring before Rev 3018.714.*

## 5. Fringe Period and Fringe Flux Diagnostics (Sect. 6)
- **Fringe Period (Sect. 6.0.1):** For an ideal interferometer, $\mathrm{FP} = \lambda f / b$ (Eq. 3, p. 9). Across DR4, FP stays nearly constant (~5.4825 pix for FOV1, ~5.4970 pix for FOV2; 1 pix = $10\ \mu\mathrm{m}$) except for sharp excursions during the three decontaminations (~1316, ~2330, ~4112 Rev), refocuses (~1443, ~2574, ~5406, ~7447 Rev), safe modes (~1047, ~5263, ~6293 Rev), and the early VPU/PEM switch-offs at ~1088 and ~1221 Rev (lower power dissipation causing a focal-length $f$ excursion) (pp. 9-10).

![gdr4 pavubam fringe period](../../../assets/images/gdr4_pavubam_fringe_period.png)
*Fig. 16 of AVU-BAM, p. 9. Spatial fringe period (in AL pixels of $10\ \mu\mathrm{m}$) for FOV1 (blue) and FOV2 (red) across DR4. Spikes mark focal-length and thermo-mechanical excursions at decontaminations, refocuses, safe modes, and early VPU/PEM switch-offs.*

- **Fringe Flux (Sect. 6.0.2):** Summed ADU per $80 \times 1000$ window is $\sim 2 \times 10^9\ \mathrm{ADU}$ for FOV1 and $\sim 4 \times 10^9\ \mathrm{ADU}$ for FOV2 (p. 10). Fringe Flux is even more sensitive than Fringe Period: it shows clear downward slopes before all three decontaminations (mirror contamination build-up) and a clean upward step in FOV2 alone at **Rev 3018.714** (window recentring), which is invisible in Fringe Period (p. 10).

![gdr4 pavubam fringe flux](../../../assets/images/gdr4_pavubam_fringe_flux.png)
*Fig. 17 of AVU-BAM, p. 10. Total fringe flux (ADU) for FOV1 (blue) and FOV2 (red) across DR4, tracing contamination decline before each decontamination and the FOV2-only step at Rev 3018.714 window recentring.*

## 6. Chronological Reference of Major DR4 Spacecraft Events (Tables 1 & 2, pp. 12-13)
Summary of the high-impact non-SKM events from Table 1 (p. 12; 32 Station Keeping Manoeuvres SKM #10 to #41 and 30+ early VPU resets in Table 2, p. 13, are also catalogued):

| Date (dd/mm/yy) | Start (Rev) | End (Rev) | Event | Notes |
|---|---|---|---|---|
| 17/07/14 | 1047.742 | 1066.329 | Safe Mode | 8 days before DR4 start; long thermal settling |
| 22/09/14 | 1316.492 | 1324.101 | Decontamination #1 | 7.609 Revs; followed by GareQ scan-law change (1325.520) |
| 24/10/14 | 1443.950 | 1443.975 | Refocus | Mirror focus adjustment |
| 24/04/15 | 2170.676 | 2186.379 | VPU SW patch v2.8.1 | All VPUs (Table 2); ended recurring VPU resets |
| 03/06/15 | 2330.617 | 2338.962 | Decontamination #2 | 8.345 Revs; triggered FOV2 window mis-centring |
| 03/08/15 | 2574.644 | 2574.728 | Refocus | Telescope 1 (FoV1) |
| 06/11/15 | 2954.029 | 2955.742 | Moon eclipse | 5% occultation |
| 22/11/15 | 3018.714 | 3018.714 | BAM window recentring | FOV2 only (+52 AC pix / 13 samples); ended noisy cloud |
| 16/04/16 | 3603.253 | 3605.257 | MPS anomaly | Electrostatic discharge |
| 27/04/16 & 01/05/16 | 3646.726 / 3663.442 | 3647.930 / 3665.188 | Moon eclipses | 6% and 5% occultations |
| 22/08/16 | 4112.292 | 4121.292 | Decontamination #3 | 9 Revs |
| 08/02/17 | 4795.374 | 4795.842 | GareQ event | Spin phase update |
| 05/06/17 | 5263.753 | 5271.822 | Spacecraft Safe Mode | ~8 Revs |
| 11/07/17 | 5406.215 | 5406.283 | Refocus | Both telescopes |
| 18/02/18 | 6293.367 | 6335.171 | Spacecraft Safe Mode | ~42 Revs |
| 03/05/18 | 6591.136 | 6591.444 | Moon eclipse | 2% occultation |
| 02/12/18 | 7447.699 | 7447.784 | Refocus | Both telescopes |
| 16/07/19 | 8345.814 | 8348.511 | NSL Reverse precession | Step in BAV period (Fig. 6); payload unaffected |

## 7. Comparison with DPACP-290 (Main BAM Pipeline)
| Aspect | AVU/BAM (this paper) | Main DPAC BAM (DPACP-290) |
|---|---|---|
| Role | Double-blind verification at DPCT (never fed into AGIS) | Feeds AGIS (CC) and daily First Look (FM) |
| Time span | 66 months (DR4: Rev 1078 to 9100) | Full 10.5-year mission + 2025 EOO campaign |
| Cosmic-ray cleaning | Spatial AC spike cutting per column (misses vertical tracks, $< 1\%$ discarded) | Temporal $\pm 3$-frame running median ($4.5\sigma$ threshold) |
| Fringe fitting | 1D AC-binned non-parametric CC vs 1-rev median template | 2D column-by-column CC (AGIS) or 11-param 2D FM (FL) |
| Reported single-frame precision | $\sim 14\ \mu\mathrm{as}$ a-posteriori RMS ($\sim 2\ \mu\mathrm{as}$ in 15 min, includes unmodelled payload noise) | $1.69 / 1.41\ \mu\mathrm{as}$ CC per FoV ($\sim 0.62\ \mu\mathrm{as}$ BA in 5 min, photon-noise CRLB regime) |

## 8. Caveats and Known Limitations
- **Independent verification only:** Never feeds AGIS or AVU-GSR, and treats BAV as a 1D AL quantity at the BAM detector position, ignoring 2D focal-plane variation (p. 2).
- **Higher a-posteriori RMS:** The $\sim 14\ \mu\mathrm{as}$ single-frame RMS reflects both 1D AC binning and residual unmodelled payload disturbances, larger than the photon-noise CRLB of $\sim 1$-$2\ \mu\mathrm{as}$ in DPACP-290 (p. 7).
- **Cosmic-ray and outlier limits:** AC spike cutting cannot clean vertical cosmic-ray tracks aligned with the fringes ($< 1\%$ of normal frames discarded), and the 3 mas outlier cut fails near decontaminations (p. 4, p. 5).

## 9. Thesis Angle
Tables 1 and 2 (pp. 12-13) are a ready-made lookup table for diagnosing epoch-astrometry outliers in DR4. When fitting orbits to `epoch_astrometry`, flag or inspect transits falling near the three decontaminations (Rev 1316, 2330, 4112), the two safe modes (Rev 5263, 6293), the four refocuses (Rev 1443, 2574, 5406, 7447), and the FOV2 BAM window mis-centring interval (Rev 2330 to 3018.7) before attributing a residual spike to an astrophysical companion.

## Points to remember
- AVU/BAM at DPCT (Torino) is a double-blind verification pipeline never fed into AGIS or AVU-GSR, covering all 66 months of DR4 (OBMT 1078.38 to 9100.30 Rev).
- BAM uses an 850 nm diode laser, $D = 9\ \mathrm{mm}$ beams, $b = 0.54\ \mathrm{m}$ baseline, giving ~146 fringes of period 325 mas (5.5 AL pix) sampled every $23.518\ \mathrm{s}$ ($f_{\mathrm{Ny}} \simeq 21.3\ \mathrm{mHz}$).
- Cosmic-ray cleaning cuts spikes along the smooth AC envelope (missing $< 1\%$ near-vertical tracks, which are discarded); RDP bins in AC to 1D and cross-correlates against a 1-rev (~922-frame) median template.
- Sliding 10-Rev (step 2-Rev) DFTs confirm that only the fundamental (~6 h) and first three harmonics ($i = 0,1,2,3$) rise above noise.
- The BAV period oscillates on a ~62.5-day cycle matching Gaia's 62.97-day spin precession, and steps cleanly at Rev 8346 when reverse precession starts.
- The fundamental amplitude shows six ~1500-Rev annual cycles tracking $1/r_\odot^2$ solar irradiance and SVM thermistor `NEI00056`.
- A-posteriori single-frame precision on quiet data (Rev 3541-3550) is $\simeq 14\ \mu\mathrm{as}$ RMS, scaling to $\sim 2\ \mu\mathrm{as}$ over 15 min (900 s).
- The noisy "cloud" in BAV harmonics from Rev 2330 to 3020 was caused solely by FOV2's BAM readout window being mis-centred after Decontamination #2 until shifted by 52 AC pixels at Rev 3018.714.
- Fringe Period ($\mathrm{FP} = \lambda f / b$) traces focal-length excursions during decontaminations, refocuses, safe modes, and early VPU/PEM switch-offs; Fringe Flux ($\sim 2\times10^9$ ADU FOV1, $\sim 4\times10^9$ ADU FOV2) also tracks mirror contamination and window recentring.

## Questions to check yourself
1. How does the AVU/BAM pipeline differ operationally and algorithmically from the main DPAC BAM pipeline in DPACP-290?
2. What are the physical dimensions ($D, b, \lambda$) of the BAM interferometer, and how do they set the AL fringe period and number of fringes?
3. Why does the BAV fundamental period oscillate on a ~62.5-day timescale, and what caused the step at Rev 8346?
4. What caused the noisy "cloud" in BAV harmonics between Rev 2330 and Rev 3020, and how did per-FoV Fourier analysis diagnose it?
5. Why is the AVU/BAM single-measurement RMS ($\sim 14\ \mu\mathrm{as}$) larger than the theoretical CRLB ($\sim 1$-$2\ \mu\mathrm{as}$) quoted in DPACP-290, and does it still meet the 15-min requirement?
6. Why does FOV2 receive twice as much BAM fringe flux as FOV1, and which diagnostic (Fringe Period or Fringe Flux) detected the Rev 3018.714 window recentring?
7. What eliminated the recurring early-mission VPU resets listed in Table 2, and why did the first two VPU switch-offs (~1088 and ~1221 Rev) show up in Fringe Period?
8. What physical limitation of AC spike-cutting cosmic-ray cleaning causes $< 1\%$ of normal frames to be discarded?

> [!example]- Answers
> 1. AVU/BAM runs double-blind at DPCT and never feeds AGIS or AVU-GSR; algorithmically it uses spatial AC spike cutting and 1D AC-binned CC against a 1-rev median template, whereas DPACP-290 uses temporal $\pm 3$-frame median cleaning and 2D column-by-column CC or 11-parameter FM (p. 2, p. 4).
> 2. $\lambda = 850\ \mathrm{nm}$, $D = 9\ \mathrm{mm}$, $b = 0.54\ \mathrm{m}$; these give $\mathrm{FP} = \lambda/b = 325\ \mathrm{mas}$ (5.5 AL pixels) and $\sim 2.44\,b/D = 146$ fringes inside the central diffraction lobe (p. 3).
> 3. Gaia's 62.97-day spin-axis precession shifts the Sun-aspect illumination phase on thermal coupling points, slightly shortening or lengthening the apparent BAV period. The step at Rev 8346 marks the start of the extended mission's reverse-precession scanning law (pp. 5-6).
> 4. Decontamination #2 (Rev 2330.617) left FOV2's BAM readout window mis-centred, cutting part of the interferogram and lowering contrast until it was shifted by 52 AC pixels at Rev 3018.714. Separate LOS1 and LOS2 DFTs showed LOS1 stayed clean while LOS2 alone carried the cloud (p. 9).
> 5. The a-posteriori $14\ \mu\mathrm{as}$ RMS includes unmodelled payload disturbances and 1D AC binning on top of photon noise. Over 900 s (~38.3 frames) it scales to $\sim 2\ \mu\mathrm{as}$ RMS, meeting the $\mu\mathrm{as}$-level 15-min monitoring requirement (p. 7).
> 6. FOV1's optical path has more folding mirrors (~95% efficiency each), halving its flux ($\sim 2\times 10^9$ vs $\sim 4\times 10^9\ \mathrm{ADU}$). Fringe Flux showed a sharp FOV2 step at Rev 3018.714, whereas Fringe Period did not (p. 10).
> 7. Onboard software patch v2.8.1 (Rev 2170.676, 24 Apr 2015) solved the VPU resets. The early VPU switch-offs also switched off PEMs, reducing electronics power dissipation and causing a thermo-mechanical focal-length $f$ excursion seen in $\mathrm{FP} = \lambda f/b$ (p. 10, p. 13).
> 8. Near-vertical cosmic-ray tracks aligned with the AC-oriented fringes cannot be distinguished from real fringes by an AC spike cutter, so those frames are discarded (p. 4).

## Linked References
- [[Basic Angle variations in Gaia, BAM vs ODAS vs AVU-BAM, and the LIR thermal origin]]
- [[Gaia basic angle, the BAM interferometer and the six-hour basic-angle variation]]
- [[DPACP-290_Monitoring_the_Basic_Angle]]
- [[03_Astrometric_Processing_AGIS]]
- [[Gaia_DR4_MOC]]
