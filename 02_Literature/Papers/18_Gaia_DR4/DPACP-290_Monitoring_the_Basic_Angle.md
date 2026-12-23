---
layout: "default"
title: "DPACP-290 Monitoring the Basic Angle"
---
# DPACP-290 Monitoring the Basic Angle

## Metadata
- **Authors:** A. Mora, Z. Balog, M. Altmann, M. Biermann, U. Bastian, L. Lindegren, W. Loffler, E. Serpell, et al.
- **Publication:** Astronomy & Astrophysics, Gaia DR4 special issue (dated August 21, 2026; status: proofs)
- **PDF:** DR4-DPACP-290-Monitoring-The-Basic-Angle.pdf
- **Reference index:** [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read pages 1 to 22 of DR4-DPACP-290-Monitoring-The-Basic-Angle.pdf in full (Sects. 1 to 6 and Appendices A to D). All numbers, table columns, equations, and model metrics come directly from the PDF.

## Executive Summary
Gaia measures absolute parallaxes by multiplexing two telescopes separated by the Basic Angle (BA, nominal $106.5^\circ$) onto a single focal plane, so any unaccounted spin-synchronous BA variation directly biases parallaxes (p. 1, p. 2). DPACP-290 presents the first public release of raw Level 0 Basic Angle Monitor (BAM) interferograms in `gaiadr4.bam_observation`, together with companion Python software (`bam_processing.py` and `bam_observation_analysis.ipynb`) that performs CCD reduction, cosmic-ray cleaning, and Level 1 fringe fitting via forward modelling (FM) and cross-correlation (CC) (p. 2, p. 3). Comparing BAM against the daily stellar One-Day Astrometric Solution (ODAS) over the full 10.5-year operational lifetime demonstrates their complementarity: BAM resolves sub-minute variations and small jumps down to $\sim 0.62\ \mu\mathrm{as}$ in 5 min, while ODAS tracks week-to-year drifts without BAM's internal optical-bench artefacts (p. 7, p. 9). Finally, a dedicated End Of Operations (EOO) campaign in early 2025 at six fixed Sun Aspect Angles (SAAs) links the unexpected 2-3 mas, 6-hour heliotropic BA oscillation to thermoelastic deformations of the Launcher-Interface Ring (LIR) propagating past the triple bipod support struts (p. 11 to p. 16). See also [[Basic Angle variations in Gaia, BAM vs ODAS vs AVU-BAM, and the LIR thermal origin]] and [[Gaia basic angle, the BAM interferometer and the six-hour basic-angle variation]].

## 1. Introduction and BAM Operating Principle (Sect. 1)
Passive optical rigidity at the sub-$\mu\mathrm{as}$ level is impossible in space: it would require holding Gaia's primary mirrors stable at subatomic (pm) scales (p. 2, p. 16). Gaia therefore carries the BAM, a laser interferometer that injects two collimated, polarised beam pairs from one Optical Source and Electronics (OSE) laser diode via optical fibre and two Opto-Mechanical Assembly (OMA) benches onto the two telescope primary mirrors (p. 2). Each beam pair produces a Young-like interference pattern on a dedicated red-enhanced CCD (same type as RP and RVS), acting as a fixed artificial star. Relative Along-Scan (AL) shifts between the FoV1 (Preceding, P) and FoV2 (Following, F) interferograms serve as a high-precision proxy for Basic Angle variations (BAV) in [[03_Astrometric_Processing_AGIS\|AGIS]] and as a sensitive onboard diagnostic of thermal changes, impacts, and focus events (p. 2).

![gdr4 p290 bam principle](../../../assets/images/gdr4_p290_bam_principle.png)
*Fig. 1 of DPACP-290, p. 2. Operating principle of the Basic Angle Monitor: a single OSE laser feeds two OMA optical benches (blue and red paths), injecting two beam pairs into each telescope to project two Young-like interferograms onto one dedicated CCD.*

## 2. DR4 BAM Data Model (Sect. 2)
The Level 0 BAM data are published in the Gaia Archive TAP table `gaiadr4.bam_observation` and as bulk-download Parquet files (p. 2, p. 3). Every column from Table 1 (p. 2):

| Column | Type | Description | Notes in DR4 |
|---|---|---|---|
| `solution_id` | `long` | Solution identifier | Debugging; can be ignored |
| `bam_id` | `long` | Unique identifier of the BAM measurement | Built with the same rules as `transit_id` |
| `acq_time` | `long` | Acquisition time in OBMT (ns) | Primary time key |
| `sw_cmd_ack` | `byte` | Commands acknowledged | Debugging; can be ignored |
| `num_packets` | `byte` | Number of SP4 packets in this observation | Debugging; can be ignored |
| `ccd_row` | `byte` | Row of BAM CCD | Always `1` in DR4 (nominal laser only) |
| `ac` | `short` | AC position of the readout window | Tracks window recentring |
| `fov` | `byte` | Field of View associated with measurement | `0` = FoV1 (Preceding, P); `1` = FoV2 (Following, F) |
| `samples` | `int[80000]` | 16-bit raw BAM pattern in read-out order | Row by row, lowest AC first; $1000\ \mathrm{AL} \times 80\ \mathrm{AC}$ |

- **Geometry and cadence:** The $x$ and $y$ axes follow AL and AC. Each AC sample is 12 times wider than an AL pixel (4 binned AC pixels of $30\ \mu\mathrm{m}$ vs 1 AL pixel of $10\ \mu\mathrm{m}$), so the $1000 \times 80$ window covers an almost square area on the CCD (p. 3). Nominal cadence is **23.5 s** per FoV (18.9 s integration + 4.6 s TDI read-out).
- **Operational coverage:** BAM ran continuously throughout the mission except during a few spacecraft safe modes when the payload was powered off. As a result, `bam_observation` contains data inside most bad time intervals listed in `gaia_gap` (p. 3).
- **Reference period:** The paper uses the 12-hour quiet window `2018-03-13T00:00:00` to `2018-03-13T12:00:00` UTC as its benchmark for algorithm and precision tests (p. 2).

## 3. Data Analysis: From Level 0 to Level 1 (Sect. 3 & Appendix A)
Pre-launch studies compared Fourier transform, direct forward modelling (FM), and cross-correlation (CC). Fourier transform was discarded early because of large systematic errors (p. 3).

### 3.1 Companion Python Software (Sect. 3.1)
The companion GitHub repository (`https://github.com/alcione-mora`) provides `bam_processing.py` and the Jupyter notebook `bam_observation_analysis.ipynb`, reproducing the 12-hour reference analysis and the 41-hour Sept 2017 solar flare analysis (p. 3). Key classes and functions:
- `BamObservation`: represents one `bam_observation` row with CCD reduction, FM, and CC methods.
- `read_bam_observation_fits_file`: loads Archive FITS output into `BamObservation` objects.
- `bam_observation_cosmics_filter`: cleans cosmic rays across a sequence of `BamObservation` objects.
- `parallel_fit_bam_observations_forward_modeling` and `parallel_fit_bam_observations_cross_correlation`: multithreaded fringe fitters.
- `get_psf_centroid_location_precision`: computes the sampled Cramer-Rao lower bound (CRLB).
- `bam_observations_cosmic_filter_files` and `process_fm_bam_observation_files`: batch processing on bulk-download Parquet files.

### 3.2 Cosmic-Ray Filtering and Radiation Diagnostics (Sect. 3.2)
Every BAM frame records multiple cosmic-ray hits that degrade centroiding precision. The four-step filter runs in $\sim 16\ \mathrm{s}$ for 12 hours of data on a standard laptop (p. 3):
1. Convert ADU samples to electrons using a constant bias and linear gain.
2. Compute a temporal running median per pixel over a radius of $\pm 3$ interferograms ($\pm 70.5\ \mathrm{s}$ without gaps).
3. Estimate per-sample noise as the quadratic sum of Poisson shot noise and Gaussian read-out noise.
4. Replace samples whose absolute difference from the running median exceeds a threshold (default $4.5\sigma$) with the median.

- **Quiescent vs solar flare:** In a regular frame only **0.44%** of samples require replacement. During the peak of the **September 10, 2017** solar flare (the sole entry in `gaia_gap` with `reason = 'Solar flare'`, duration 41 hours), up to **30%** of samples are hit ($\sim 100\times$ more) and many saturate (p. 3, p. 4). Because Poisson shot noise is much larger at fringe maxima than in valleys (spanning roughly an order of magnitude), cosmic-ray tracks appear interrupted across bright fringe peaks, while the running median still recovers the underlying noise floor accurately (p. 3, p. 5).

### 3.3 Forward Modelling (Sect. 3.3 & Appendix A)
Used in daily First Look (FL) monitoring because each frame can be fitted atomically and yields physical nuisance diagnostics, FM fits an 11-parameter analytical model of two interfering Gaussian beams via Levenberg-Marquardt optimisation weighted by Poisson + read-out noise (p. 4, p. 18). It is sensitive to initial guesses: an offset exceeding half a fringe period aliases the fit. The code includes a small look-up table (`BAM_VARIABLES_GUESS_FORWARD_MODELING`) with eight validity-interval guesses (four per FoV) (p. 4).

> [!math]- Derivation: 11-parameter forward model and key partial derivatives (Appendix A, pp. 18-19)
> The TDI read-out background $B(i,j) = B(j)$ is measured empirically as a function of AC index $j$ alone, and both Gaussian beams share a common waist $w$ to prevent unphysical solutions (p. 18). Integrating irradiance over sample $(i,j)$ of room-temperature pixel widths $\Delta x_{\mathrm{AL}}, \Delta y_{\mathrm{AC}}$ gives the electron count $N(i,j)$ (Eqs. A.1-A.3):
> $$N(i,j) = \int_{i\Delta x_{\mathrm{AL}}}^{(i+1)\Delta x_{\mathrm{AL}}} \frac{dx}{\Delta x_{\mathrm{AL}}} \int_{j\Delta y_{\mathrm{AC}}}^{(j+1)\Delta y_{\mathrm{AC}}} \frac{dy}{\Delta y_{\mathrm{AC}}} \left( I_{G1} + I_{G2} + 2\sqrt{I_{G1} I_{G2}} \cos\delta \right) + \mathrm{Sky}$$
> $$I_{G1/2}(x,y) = I_{0,1/2} \exp\!\left( -2 \frac{(x - x_{c1/2})^2 \Delta x_{\mathrm{AL}}^2 + (y - y_{c1/2})^2 \Delta y_{\mathrm{AC}}^2}{w^2} \right)$$
> $$\delta(x,y) = \frac{2\pi}{P} \left[ \cos\theta\,(x - x_{\mathrm{ref}}) + \sin\theta\,\frac{\Delta y_{\mathrm{AC}}}{\Delta x_{\mathrm{AL}}}\,(y - y_{\mathrm{ref}}) \right]$$
> Note: in Eq. A.2 on p. 18, the printed denominator of $(y - y_c)^2$ omits the square on $\Delta y_{\mathrm{AC}}$ in the main formula, whereas Eq. A.5 and Eq. A.7 on p. 19 explicitly write $(y - y_{c1/2})^2 \Delta y_{\mathrm{AC}}^2$.
>
> The **11 fitted parameters** are: peak intensities $I_{0,1}, I_{0,2}$ (electrons), common waist $w$ (m), Gaussian centres $x_{c1}, y_{c1}, x_{c2}, y_{c2}$ (samples), reference fringe AL position $x_{\mathrm{ref}}$ (samples; $y_{\mathrm{ref}}$ is fixed at the window midpoint), fringe tilt angle $\theta$ relative to AC (deg), fringe period $P$ (AL samples), and constant offset $\mathrm{Sky}$ (electrons).
>
> The primary astrometric derivative with respect to $x_{\mathrm{ref}}$ is (Eq. A.8, p. 19):
> $$\frac{\partial N(i,j)}{\partial x_{\mathrm{ref}}} = \iint \frac{dx\,dy}{\Delta x_{\mathrm{AL}}\Delta y_{\mathrm{AC}}} \left( \sqrt{I_{G1} I_{G2}} \sin\delta\,\frac{4\pi}{P}\cos\theta \right)$$
> Similarly, for fringe period $P$ (Eq. A.10, p. 19):
> $$\frac{\partial N(i,j)}{\partial P} = \iint \frac{dx\,dy}{\Delta x_{\mathrm{AL}}\Delta y_{\mathrm{AC}}} \left( \sqrt{I_{G1} I_{G2}}\,\frac{2\delta \sin\delta}{P} \right)$$
> Operations used 3-point Gaussian quadrature in both AL and AC (exact to polynomial order 5, $9\times$ slower), but a posteriori tests show single-point evaluation differs from quadrature by $< 0.1\ \mu\mathrm{as}$ standard deviation (p. 18).

### 3.4 Cross-Correlation and Discontinuities (Sect. 3.4)
Real BAM interferograms depart significantly from ideal Gaussian beams: the AL envelope is non-Gaussian, the fringes are slightly slanted and non-plane-parallel, and low-frequency spatial modulations of unknown origin are present (p. 4, p. 5).

![gdr4 p290 interferogram fm](../../../assets/images/gdr4_p290_interferogram_fm.png)
*Fig. 5 of DPACP-290, p. 5. Real background-subtracted FoV1 BAM interferogram and AL cross-section (top two panels) versus the 11-parameter Gaussian forward model fit (bottom two panels). The real AL envelope shows non-Gaussian asymmetry and low-frequency modulation that FM cannot reproduce.*

To eliminate FM model bias, AGIS adopts **discrete cross-correlation (CC)** against an empirical reference template (p. 5). Partial discrete cross-correlations $(f \star g)(n) = \sum_m f(m) g(n+m)$ (Eq. 2) are computed column by column along AC and summed, avoiding smearing from fringe slant since the AL offset $x_0$ is identical for every line. Because the cross-correlation of two shifted cosines $\cos(2\pi x/L)$ and $\cos(2\pi(x-x_0)/L)$ is itself proportional to $\cos(2\pi(x-x_0)/L)$ (Eqs. 3-5), the central peak is surrounded by decaying harmonic side-lobes and is fitted with a four-parameter cosine (Eq. 6, p. 5):
$$p(x) \simeq A + B \cos\!\left(\frac{2\pi(x - x_0)}{L}\right)$$
yielding both the AL centroid shift $x_0$ and the AL fringe period $L \propto \lambda f / B_I$ (where variations in focal length $f$ are entangled with mK-level laser wavelength $\lambda$ drifts over each revolution) (p. 6).

- **Refocus discontinuities:** CC requires a stable reference pattern. Across disruptive events such as the **August 3, 2015** FoV1 refocus (`reason = 'Refocus (preceding FoV)'` in `gaia_gap`), comparing templates separated by 8 revolutions (2 days) reveals a periodic systematic of $\sim 2\ \mu\mathrm{as}$ plus a large exponential transient ($\tau \sim 1\ \mathrm{rev}$) in FoV1, and a $\sim 0.55\ \mu\mathrm{as}$ thermal transient in FoV2 driven by activating the mirror drive electronics (p. 6). Updating the reference template after the gap removes the periodic systematic.

### 3.5 Algorithm Comparison: Position and Precision (Sects. 3.5 & 3.6)
FM and CC agree to sub-mas scales, but subtracting their outputs over the 12-hour reference interval reveals systematic differences of up to **$6\ \mu\mathrm{as}$ ($\sim 100\ \mu\mathrm{pix}$)** (p. 6, p. 7). AGIS uses CC for its lower bias; First Look used FM for atomic speed and nuisance diagnostics.

![gdr4 p290 fm vs cc](../../../assets/images/gdr4_p290_fm_vs_cc.png)
*Fig. 7 of DPACP-290, p. 7. Forward modelling vs cross-correlation fringe shifts for FoV1 (top) and FoV2 (middle), and their differences (bottom, with arbitrary offset), revealing systematic residuals up to $\sim 100\ \mu\mathrm{pix}$ ($6\ \mu\mathrm{as}$).*

The theoretical centroiding floor is set by the sampled Cramer-Rao lower bound (Eq. 7, p. 6):
$$\sigma_\eta = \left( \sum_{k=0}^{n-1} \frac{(S'_k)^2}{r^2 + S_k} \right)^{-1/2}$$
where $S_k$ is the unsubtracted electron count in sample $k$, $r$ is read-out noise in electrons, and $S'_k$ is the AL derivative approximated by left ($S_k - S_{k-1}$), central ($(S_{k+1} - S_{k-1})/2$), or right ($S_{k+1} - S_k$) finite differences (Eqs. 8-10). Pixels convert to angle via the nominal AL plate scale of **$58.9\ \mu\mathrm{as\ pix}^{-1}$** (p. 7).

Table 2 (p. 7) compares CRLB bounds with measured dispersions (residuals from a low-order polynomial over 36 min):

| Estimator | FoV1 ($\mu\mathrm{as}$) | FoV2 ($\mu\mathrm{as}$) | Notes |
|---|---|---|---|
| CRLB left ($S_k - S_{k-1}$) | 1.72 | 1.13 | Optimistic bound |
| CRLB center ($(S_{k+1}-S_{k-1})/2$) | 2.25 | 1.50 | Pessimistic bound |
| CRLB right ($S_{k+1} - S_k$) | 1.72 | 1.13 | Optimistic bound |
| Forward modelling (cleaned) | 1.59 | 1.18 | Slightly tighter than CC |
| Cross-correlation (cleaned) | 1.69 | 1.41 | Used in AGIS |
| CC with cosmics (uncleaned) | 6.40 | 4.24 | Severe degradation + outliers |

> [!math]- Derivation: 5-minute combined BA precision (p. 7)
> Combining independent FoV1 and FoV2 single-frame CC uncertainties in quadrature gives $\sigma_{\mathrm{BA},1} = \sqrt{1.69^2 + 1.41^2} \approx 2.20\ \mu\mathrm{as}$ per 23.5 s frame (my step). In a 5-minute (300 s) window there are $N = 300 / 23.5 \approx 12.77$ frames, so:
> $$\sigma_{\mathrm{BA}}(5\ \mathrm{min}) = \frac{\sqrt{1.69^2 + 1.41^2}}{\sqrt{300 / 23.5}} \approx 0.62\ \mu\mathrm{as}$$
> This exceeds the original pre-launch requirement of $0.5\ \mu\mathrm{as}$ in 5 min, which was subsequently relaxed to $0.5\ \mu\mathrm{as}$ in 15 min (satisfied by BAM) (p. 7). Note that FoV1's 6-hour oscillation has slopes of $\sim 10\ \mu\mathrm{as}$ per frame, exceeding the single-frame CRLB, so accurate modelling of the signal is required to exploit this precision.

## 4. Basic Angle from Stellar Astrometry: ODAS (Sect. 4)
Because both FoVs share the same Astrometric Field (AF) detectors, the daily One-Day Astrometric Solution (ODAS) also solves directly for the BA from stellar residuals between FoV1 and FoV2 (p. 7).
- **ODAS strengths:** Measures the true astronomical optical path without BAM's extra internal optics, making it far more accurate on week-to-year timescales and for absolute offsets across refocuses.
- **ODAS weakness:** Produces only one BA value per ~24 h run, so it is blind to the 6-hour oscillation (which only increases ODAS residual scatter) and smears out sub-mas jumps (p. 7, p. 12, p. 16).

## 5. Basic Angle Behaviour During Gaia Operations (Sect. 5)

### 5.1 Seasonal Variations (Sect. 5.1)
Solar irradiance varies annually with Earth's orbital eccentricity plus Gaia's L2 Lissajous orbit (maximum in early January, minimum in early July) (p. 8). FoV2 carries the bulk of the seasonal oscillation while FoV1 barely moves. Peak-to-valley annual amplitude is **$\sim 24\ \mathrm{mas}$** in BAM versus **$\sim 14\ \mathrm{mas}$** in ODAS, pointing to thermal expansion in BAM's extra internal optical path (p. 8, p. 9).

### 5.2 Short-Term Thermal Effects and Source Density (Sects. 5.2 & 5.3)
- **Abrupt thermal events:** Moon eclipses, micrometeoroid (MM) impacts, and temporary shutdowns of Proximity Electronic Modules (PEMs) or Video Processing Units (VPUs) produce abrupt BA steps followed by slow thermal relaxation; again FoV2 is much more susceptible than FoV1 (p. 8).
- **Galactic plane scan (GPS) crowding:** High source density increases onboard window-processing electronics heat dissipation. After removing seasonal and long-term trends, BA spikes correlate with GPS source-density spikes and FPA temperature, but **lag behind** both because excess electronics heat takes finite time to conduct into the OMA (p. 8).

### 5.3 Long-Term Evolution: BAM vs ODAS (Sect. 5.4)
Over the full 10.5-year mission, major refocuses appear in both BAM and ODAS, but ODAS records much larger jumps because BAM's harmonic interferogram (period $\sim 5.5\ \mathrm{pix} \approx 320\ \mathrm{mas}$) aliases or under-measures AL shifts near or above half a period (p. 9). During the calm second half of operations (2019 to 2024, OBMT 7500 rev to EOO, with no refocuses or decontaminations), BAM exhibits a **5-year sagging trend** completely absent from ODAS, confirming gradual internal drift in BAM's own optics (p. 9).

![gdr4 p290 ba longterm](../../../assets/images/gdr4_p290_ba_longterm.png)
*Fig. 11 of DPACP-290, p. 9. Full-mission Basic Angle from BAM (green) vs ODAS (purple): top covers the full mission including refocus discontinuities; bottom zooms into the quiet 2019-2025 interval (OBMT > 7500 rev), showing BAM's 5-year sag and larger ($\sim 24$ vs $\sim 14$ mas) seasonal amplitude.*

### 5.4 Basic Angle Jumps (Sect. 5.5)
BA jumps fall into two classes (p. 9, p. 10):
- **Unilateral jumps:** Affect one FoV (or add constructively across both, as in the June 12, 2023 MM impact), producing a net BA step. Most unilateral jumps are **$< 0.2\ \mathrm{mas}$**; jumps **$> 0.5\ \mathrm{mas}$** are rare outside post-decontamination/refocus settling.
- **Bilateral jumps:** Affect both FoVs equally and largely cancel in the BA, interpreted as internal shifts in BAM optical bench #2 (retroreflector).
- **Causes:** Refocuses (largest), decontaminations (frequent small jumps afterward, especially a negative-FoV2 cluster), MM impacts (not all produce attitude signatures), and rare **optical micro-clanks**. The **July 8, 2021** event (Fig. 13, p. 10), one of the largest unilateral jumps of the mission, was not an MM impact: it appeared only in FoV1 scan-rate data and astrometric calibration, indicating a tiny mechanical slip in one of the FoV1-only mirrors (Mirrors 1-4), unlike ordinary clanks from the deployable sunshield array (DSA) (p. 10).
- **Radiation immunity of the BA:** Even the strongest solar flares increase BAM scatter during the event without altering the true BA or noticeably degrading end-of-mission BAM performance (p. 10).

![gdr4 p290 ba jumps](../../../assets/images/gdr4_p290_ba_jumps.png)
*Fig. 12 of DPACP-290, p. 10. Amplitude histogram (top) and mission timeline (bottom, hybrid linear/log y-axis) of unilateral BA jumps $> 0.025$ mas between OBMT 2300 and 11300 rev. Orange dashed lines mark decontaminations; jumps cluster heavily after early interventions and become rare after OBMT $\sim 5000$ rev.*

### 5.5 Stability of the BAM Laser Intensity (Sect. 5.6)
Tracking the total Flux in BAM elementary Windows (FBW) alongside the stellar CRLB (a focus proxy) over the entire mission shows abrupt steps at refocuses, decontaminations, and the OBMT $\sim 3000$ rev FoV2 window recentring, plus seasonal dips and a gentle downward slope (p. 11). Note that the BAM collimator was heavily defocused throughout operations. In the quiet phase (OBMT 7500 to 15200 rev), FBW declined by only **$\sim 4\%$** (an upper limit on laser diode ageing, since focus drift and throughput loss contribute), and over the entire mission laser output declined by **$< 10\%$** (p. 11).

### 5.6 The 6-Hour Heliotropic Oscillation and the 2025 EOO Experiment (Sect. 5.7 & Appendices B, C)
Pre-launch specs required peak-to-valley BA stability $< 4\ \mu\mathrm{as}$. In flight, BAM immediately uncovered a **2 mas** (growing to **3 mas** over the mission) periodic oscillation following the heliotropic spin phase $\Omega$ (~6 h), 150-250 times larger than specified and dominated by FoV1 (p. 11, p. 12).

![gdr4 p290 ba 6h oscillation](../../../assets/images/gdr4_p290_ba_6h_oscillation.png)
*Fig. 15 of DPACP-290, p. 11. Five-revolution view of FoV1 (red), FoV2 (blue), and combined Basic Angle (green) phase-locked to the heliotropic spin phase $\Omega$ (orange), showing the $\sim 3$ mas peak-to-valley 6-hour oscillation dominated by FoV1.*

To test whether thermoelastic deformation of the Launcher-Interface Ring (LIR) propagates past the triple bipod support struts into the SiC torus, ESA ran the **EOO SAA experiment** from **February 10 to March 4, 2025**, holding Gaia for ~48 h at each of six fixed SAAs: **$0^\circ, 5^\circ, 15^\circ, 28^\circ, 43^\circ, 45^\circ$** (OBMT ranges in Appendix C.1, p. 20) while recording BAM fringe phases and three LIR thermistors (`NEI00054`, `NEI00230`, `NEI00321`) (p. 12).

![gdr4 p290 eoo lir](../../../assets/images/gdr4_p290_eoo_lir.png)
*Fig. 16 of DPACP-290, p. 13. Full EOO timeline (left) and zoom on the six fixed-SAA plateaus (right) comparing FoV1 (red) and FoV2 (blue) fringe phases against the three LIR thermistor temperatures (`NEI00054`, `NEI00230`, `NEI00321`). Periodic amplitude grows systematically with SAA.*

- **Feature construction (Sect. 5.7.1):** High-cadence thermistor telemetry was averaged in symmetric windows around each BAM timestamp (`NEI00054_avg`, `NEI00230_avg`, `NEI00321_avg`). A second, stricter detrended dataset removed long-term trends using a hybrid rolling filter (rolling median before OBMT 16515.5 rev, rolling mean of 73 samples = 1.007821 rev afterward) (p. 12).
- **Fourier analysis (Sect. 5.7.2):** Power spectra of both BA and thermistors grow with SAA and peak at the fundamental and first three harmonics ($1/P, 2/P, 3/P, 4/P$), with SAA $5^\circ$ showing much weaker overtones (smaller shadows) and thermistors showing stronger overtones than BA (thermal filtering in the structure). Fitting the first 4 harmonics with real linear coefficients leaves **~50%** power residuals; allowing complex coefficients (phase lags / dephasing) cuts residuals to **~5%** (p. 12, p. 13).
- **Regression models (Sects. 5.7.3, 5.7.4 & Appendix B):** Comparing OLS, ridge regression, random forest (RF), and a shallow MLP on a 70/30 random split (Tables 3 & 4, pp. 13-14):

| Experiment | Model | RMSE (mas) | MAE (mas) | $R^2$ | $N_{\mathrm{test}}$ |
|---|---|---|---|---|---|
| FoV1 full (averaged) | Random forest | 1.075 | 0.333 | 0.967 | 3312 |
| FoV2 full (averaged) | Random forest | 3.488 | 1.180 | 0.982 | 2208 |
| FoV1 EOO (averaged) | Random forest | 0.312 | 0.153 | 0.995 | 1751 |
| FoV2 EOO (averaged) | Random forest | 1.145 | 0.629 | 0.997 | 1167 |
| FoV1 full (detrended) | Linear / RF / MLP | 0.781 / 0.781 / 0.757 | 0.155 / 0.122 / 0.106 | 0.326 / 0.325 / 0.367 | n/a |
| FoV1 EOO (detrended) | Linear | 0.346 | 0.189 | 0.831 | n/a |
| FoV1 EOO (detrended) | Random forest | 0.210 | 0.070 | 0.938 | n/a |
| FoV1 EOO (detrended) | MLP | 0.223 | 0.103 | 0.930 | n/a |

Relative to linear regression on detrended EOO FoV1 residuals, RF cuts RMSE by 39.5% and MAE by 63.2%, capturing curved SAA-dependent non-linearities. Per-SAA fits (Appendix C, Tables C.1 & C.2, pp. 20-21) show negative $R^2$ at SAA $0^\circ$ (tiny noisy signal), linear-nonlinear parity at $5^\circ$ ($R^2 \approx 0.977$), and strong nonlinear advantage from $15^\circ$ to $45^\circ$ (RF $R^2 = 0.998$ at $15^\circ$, MLP $R^2 = 0.992$ at $28^\circ$, RF $R^2 = 0.979$ at $43^\circ$ and $0.939$ at $45^\circ$). Dominant RF feature importance shifts from `NEI00054` (0.79-0.87 at $5^\circ, 15^\circ, 43^\circ, 45^\circ$) to `NEI00230` (0.882 at $28^\circ$).
- **Correlation structure and PCA (Sects. 5.7.5 & 5.7.6, Table 5, pp. 14-16):**
  - Raw thermistors are dominated by a common heating/cooling mode: strongest pair `NEI00230`-`NEI00321` has $r = 0.957$ (max VIF 13.9, full) and $r = 0.939$ (max VIF 10.8, EOO).
  - **PC1** explains **90.8%** (full, loadings $(0.555, 0.585, 0.592)$) and **93.3%** (EOO, loadings $(0.569, 0.579, 0.584)$) of variance: ring-wide common heating.
  - Subtracting the 3-sensor mean reveals a strong anti-correlation between `NEI00054` and `NEI00230` ($r = -0.852$ full, $-0.737$ EOO). Direct correlations with detrended FoV1 fringe phase are $(+0.625, -0.568, \approx 0)$ in full and $(+0.837, -0.768, +0.014)$ in EOO. **PC2** contrasts `NEI00054` against `NEI00230`/`NEI00321`, proving that internal **differential thermal gradients** across the LIR drive the fringe phase, not merely the mean ring temperature.

## 6. Using It (ADQL & Python)
Sub-sampling `gaiadr4.bam_observation` over a long time interval (e.g. 5 min per hour across the Sept 10, 2017 solar flare, printed on p. 3, untested):
```sql
-- Untested (from DPACP-290 p. 3)
SELECT *
FROM gaiadr4.bam_observation
WHERE acq_time BETWEEN 122065200000000000 AND 122212800000000000
  AND (MOD((acq_time / 300 / 1000000000), 12) = 0)
ORDER BY acq_time
```
Processing downloaded FITS observations with the companion `bam_processing.py` library (API names from p. 3, untested):
```python
# Untested (API from DPACP-290 Sect. 3.1, p. 3)
import bam_processing as bp

obs = bp.read_bam_observation_fits_file("bam_subset.fits")
cleaned = bp.bam_observation_cosmics_filter(obs)
cc_results = bp.parallel_fit_bam_observations_cross_correlation(cleaned)
fm_results = bp.parallel_fit_bam_observations_forward_modeling(cleaned)
```

## 7. Caveats and Known Limitations
- **Proxy, not full-focal-plane BA:** BAM samples one corner of the focal plane through extra internal optical benches, so it misses field-dependent BA variations and exhibits internal thermal drifts (5-year sag, $\sim 24$ vs $\sim 14$ mas seasonal amplitude). AGIS must still solve for stellar residual BAV corrections (VBAC) (p. 9, p. 16).
- **Fringe aliasing across large jumps:** Because the fringe period is $\sim 5.5\ \mathrm{pix}$ ($\sim 320\ \mathrm{mas}$), AL discontinuities near or above half a period can alias or under-measure the true jump (p. 9).
- **Refocus template updates:** Cross-correlation requires updating the reference interferogram across refocuses or decontaminations; otherwise a few-$\mu\mathrm{as}$ periodic systematic persists (p. 6).
- **Solar-flare cleaning residuals:** During extreme flares (30% hit pixels), the $\pm 3$-frame running median leaves small residuals and shows border effects on short 5-min chunks (p. 3).
- **Empirical EOO regression limits:** The 70/30 random train/test split tests interpolation within temporally correlated data rather than time-blocked extrapolation to unseen intervals or SAAs; three operational thermistors cannot map the full 3D thermoelastic field of the service module, so causality is strongly supported but not formally proven (p. 16, p. 17).

## 8. Thesis Angle
For an exoplanet or astrometry thesis using `epoch_astrometry` or investigating the $-46\ \mu\mathrm{as}$ DR4 parallax zero point (see [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]):
- DPACP-290 explains the physical source of Gaia's dominant global systematic: the 2-3 mas spin-synchronous 6-hour BAV driven by LIR differential thermal gradients, whose unmodelled $\cos\Omega$ harmonic is degenerate with global parallax.
- When inspecting anomalous residuals in `epoch_astrometry` around specific OBMT revolutions, cross-checking `gaia_gap`, `bam_observation` (for jumps or solar flares), and the event catalogue in [[AVU-BAM_Basic_Angle_Monitoring_66_months]] immediately distinguishes instrumental glitches from astrophysical perturbations.

## Points to remember
- `gaiadr4.bam_observation` releases raw $1000\ \mathrm{AL} \times 80\ \mathrm{AC}$ BAM interferograms every 23.5 s per FoV (`fov=0` Preceding, `1` Following), including inside most `gaia_gap` intervals.
- Cosmic-ray cleaning uses a $\pm 3$-frame ($\pm 70.5\ \mathrm{s}$) temporal running median with a $4.5\sigma$ threshold; quiescent frames have 0.44% hit pixels, rising to 30% during the Sept 10, 2017 solar flare.
- Forward modelling (11 parameters, Gaussian beams) is used in daily First Look; cross-correlation (model-free, column-by-column cosine fit) is used in AGIS to avoid up to $6\ \mu\mathrm{as}$ FM model bias from non-Gaussian envelopes.
- Single-frame cleaned precision is $1.69\ \mu\mathrm{as}$ (FoV1) and $1.41\ \mu\mathrm{as}$ (FoV2) for CC, giving $\sim 0.62\ \mu\mathrm{as}$ combined BA precision in 5 min (meeting the relaxed $0.5\ \mu\mathrm{as}$ in 15 min spec).
- BAM and ODAS are complementary: BAM resolves sub-minute changes and $< 0.2\ \mathrm{mas}$ jumps; ODAS tracks week-to-year drifts without BAM's 5-year sag or inflated ($\sim 24$ vs $\sim 14$ mas) seasonal amplitude.
- Unilateral BA jumps are mostly $< 0.2\ \mathrm{mas}$ and cluster after early decontaminations/refocuses; the large July 8, 2021 FoV1 jump was caused by an internal mirror micro-clank (Mirrors 1-4).
- BAM laser flux declined by $\sim 4\%$ during the quiet 2019-2025 phase and $< 10\%$ over the entire mission.
- The 6-hour heliotropic BA oscillation grew from 2 to 3 mas (150-250x above the $4\ \mu\mathrm{as}$ spec), dominated by FoV1.
- The 2025 EOO campaign (six fixed SAAs from $0^\circ$ to $45^\circ$) shows that 3 LIR thermistors recover FoV1 fringe phases to $R^2 = 0.995$ (averaged) and $R^2 = 0.938$ (detrended, RMSE 0.210 mas) via random forests.
- PCA shows PC1 (90.8-93.3% variance) is common ring heating, while PC2 (`NEI00054` vs `NEI00230`/`NEI00321`) is a differential thermal gradient that drives the fringe phase past the triple bipods.

## Questions to check yourself
1. Why is a 6-hour spin-synchronous Basic Angle oscillation far more damaging to Gaia parallaxes than a slow linear drift?
2. What are the four main columns of `gaiadr4.bam_observation`, and why is an $80 \times 1000$ sample window nearly square on the CCD?
3. Why did AGIS adopt cross-correlation over forward modelling for BAM fringe fitting, and what trade-off does cross-correlation introduce around telescope refocuses?
4. How does the 5-minute combined BA precision ($\sim 0.62\ \mu\mathrm{as}$) follow from the single-frame CC precisions, and how much do uncleaned cosmic rays degrade CC?
5. Why does BAM show a $\sim 24\ \mathrm{mas}$ annual oscillation and a 5-year sag whereas ODAS shows $\sim 14\ \mathrm{mas}$ and no sag?
6. Why can BAM fail to measure the full amplitude of a refocus jump?
7. What caused the large July 8, 2021 unilateral BA jump, and how was it distinguished from a micrometeoroid impact?
8. What did the 2025 EOO campaign, dephased Fourier fits, and PCA of the three LIR thermistors reveal about the origin of the 6-hour oscillation?
9. Why does the paper caution against treating the EOO random-forest $R^2 = 0.995$ as proof of out-of-sample predictability?

> [!example]- Answers
> 1. Spin-synchronous variations (specifically the $\cos\Omega$ harmonic) are directly degenerate with global parallax shifts across the sky, biasing the parallax zero point, whereas slow linear drifts do not mimic the annual parallax signature (p. 2).
> 2. `bam_id`, `acq_time` (OBMT ns), `fov` (0=FoV1, 1=FoV2), and `samples` (`int[80000]`). Each AC sample is 12 times wider than an AL pixel, so 80 AC samples span nearly the same physical CCD length as 1000 AL samples (pp. 2-3).
> 3. Real interferograms have non-Gaussian envelopes and low-frequency modulations that give FM up to $6\ \mu\mathrm{as}$ systematic bias relative to model-free CC. However, CC requires updating the reference template across refocuses or decontaminations to avoid a few-$\mu\mathrm{as}$ periodic systematic (pp. 5-7).
> 4. $\sqrt{1.69^2 + 1.41^2} / \sqrt{300/23.5} \approx 0.62\ \mu\mathrm{as}$. Without cosmic-ray cleaning, single-frame CC degrades from 1.69/1.41 $\mu\mathrm{as}$ to 6.40/4.24 $\mu\mathrm{as}$ (Table 2, p. 7).
> 5. BAM's laser passes through extra internal optical benches that experience their own thermal expansion and gradual long-term drift, whereas ODAS measures the astronomical optical path directly from stars (pp. 8-9).
> 6. The interferogram is periodic with period $\sim 5.5\ \mathrm{pix}$ ($\sim 320\ \mathrm{mas}$), so AL shifts near or above half a period can alias or under-measure the discontinuity (p. 9).
> 7. It showed no attitude signature of an MM impact; instead it appeared only in FoV1 scan-rate data and astrometric calibration, pointing to a micro-clank inside one of the FoV1-only mirrors (Mirrors 1-4) (p. 10).
> 8. Allowing phase lags in 4-harmonic Fourier fits cut residuals from ~50% to ~5%, RF reached $R^2 = 0.938$ on detrended FoV1 residuals, and PCA showed that superposed on the 90.8-93.3% common heating mode (PC1) is a differential gradient (PC2, `NEI00054` vs `NEI00230`/`NEI00321`) propagating past the triple bipods (pp. 13-16).
> 9. The 70/30 random split interpolates between temporally adjacent, correlated samples rather than testing time-blocked extrapolation to unseen intervals or SAAs, and 3 thermistors cannot capture the full 3D thermoelastic field (p. 16).

## Linked References
- [[Basic Angle variations in Gaia, BAM vs ODAS vs AVU-BAM, and the LIR thermal origin]]
- [[Gaia basic angle, the BAM interferometer and the six-hour basic-angle variation]]
- [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]
- [[AVU-BAM_Basic_Angle_Monitoring_66_months]]
- [[03_Astrometric_Processing_AGIS]]
- [[Gaia_DR4_MOC]]
