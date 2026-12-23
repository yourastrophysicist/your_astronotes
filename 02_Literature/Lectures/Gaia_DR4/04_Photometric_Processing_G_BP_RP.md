---
layout: "default"
title: "04_Photometric_Processing_G_BP_RP"
---
# 04_Photometric_Processing_G_BP_RP

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part II, chapter 5 (Photometric data), doc pp. 395-461.
Reference index: [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read in full in GaiaDR4_documentation_1.0.pdf: Sect. 5.1-5.2 introduction, reference system, and PhotPipe architecture (pp. 395-399), Sect. 5.3 BP/RP spectroscopic processing including crowding/deblending/truncation (pp. 399-404), background and straylight (pp. 404-407), geometric calibration and epoch spectra (pp. 408-409), internal calibration (pp. 409-412), external calibration instrument model Eqs. 5.3-5.19 (pp. 412-419), Sect. 5.4 photometric processing, LS1/LS2/SS/DNE/MCT, accumulation Eqs. 5.20-5.25, external calibration v3.4 vs v3.5 and Tables 5.1-5.2 (pp. 419-427), Sect. 5.5 photometric system transformations and CMD splits (pp. 427-432), Sect. 5.6 SPSS and PVL (pp. 432-440), Sect. 5.7 Gaia synthetic photometry GSPC-DR4 (pp. 440-441), and Sect. 5.8 Gaia Photometric Science Alerts including detectors, spurious-alert filtering, salvaging, eyeballing, and PostgreSQL/HEALPix architecture (pp. 441-461). All numbers are from the PDF. Archive column names are written with underscores (the PDF prints spaces). The thesis framing and derivation steps marked "(my step)" are my own context. For `phot_bp_rp_excess_factor` ($C^\ast$) definitions, check the archive data model chapter.

## Why this matters
Every Gaia source carries a $G$ magnitude, and about 1.8 billion carry $G_\mathrm{BP}$, $G_\mathrm{RP}$, and continuous mean BP/RP (XP) spectra. Because Gaia builds a self-calibrated photometric system that shifts discretely between releases, comparing a host star across DR3 and DR4 or converting $G$ into bolometric luminosity requires knowing the exact passband version and zero point. In DR4, **epoch photometry** and **epoch XP spectra** are published for the first time across the full 66-month nominal mission, together with the archive magnitude offset between provisional passbands (v3.4) and the official system (v3.5).

## 5.1 Introduction and What Is New in DR4
Mean photometric products remain $G$ (from Astrometric Field, AF, CCDs), $G_\mathrm{BP}$ and $G_\mathrm{RP}$ (integrated fluxes from the Blue and Red Photometers), and the continuous mean BP/RP spectra. **New in DR4** are the epoch fluxes ($G, G_\mathrm{BP}, G_\mathrm{RP}$) and the partially calibrated epoch BP and RP spectra (p. 395). Quality gains over DR3 come from:
- data span nearly doubled from 34 to **66 months**;
- improved upstream IDU and AGIS solutions, better bad-pixel masking, improved AF and BP/RP background models, and better AF PSF/LSF models;
- crowded-transit handling for BP/RP: **deblending** of overlapping spectra and **truncated-window reconstruction**;
- a new magnitude-and-colour-term (MCT) calibration per across-scan (AC) bin, an AC-rate correction for BP/RP, and synthetic photometry from XP spectra used as the fixed reference in the colour calibration loop (LS2).

The documentation explicitly discourages direct per-source magnitude comparisons between releases: self-calibration defines a new passband set in every release, so small colour terms and offsets between DR3 and DR4 always exist (p. 396).

![gdr4 doc04 phot calib overview](../../../assets/images/gdr4_doc04_phot_calib_overview.png)
*Fig. 5.1 of the DR4 documentation, p. 396. Overview of PhotPipe: instrumental effects enter at the top, internal calibration splits into BP/RP spectra (left) and integrated $G/G_\mathrm{BP}/G_\mathrm{RP}$ photometry (right), and external calibration ties both to ground- and space-based standards.*

## 5.2 Calibration Philosophy, Reference System, and PhotPipe
Photometric calibration has two decoupled stages (p. 397):
1. **Internal calibration** brings every CCD observation across all FoVs, strips, rows, gates, window classes, and times onto a single internal reference system (in $\mathrm{e^-\,s^{-1}}$). No external catalogues are used here, avoiding seasonal and hemispheric systematics from ground-based surveys.
2. **External calibration** ties that internal reference system to physical wavelengths and absolute fluxes (VEGAMAG and AB scales, anchored to CALSPEC and SPSS).

The internal reference system is bootstrapped iteratively from the **INIT period**, revolutions **5658 to 7841**, chosen because it is free of mirror contamination and calibration discontinuities (p. 397, p. 420). See [[Gaia internal photometric calibration, bootstrap reference fluxes and the LS1 LS2 SS chain]].

![gdr4 doc04 internal ref system](../../../assets/images/gdr4_doc04_internal_ref_system.png)
*Fig. 5.2 of the DR4 documentation, p. 397. Bootstrap loop for the internal photometric reference system: uncalibrated data give initial reference fluxes, which feed calibration coefficients that generate cleaner accumulated reference fluxes.*

**PhotPipe** (operated at DPCI, Cambridge) consumes roughly **250 data types**. It relies on AGIS astrometry and the OGA3 attitude to predict exact source positions on the BP/RP CCDs, and uses no external catalogue until external calibration (p. 398).

## 5.3 BP/RP Spectroscopic Processing

### 5.3.1-5.3.2 Crowding, Deblending, and Truncation
Because BP and RP are slitless prism spectrographs with long 60-pixel AL windows, neighbouring stars frequently overlap. Using a precomputed sky scene predicting transit time and AC position for every catalogue source over all 66 months, each transit is classified into four states (pp. 399-400):
- **Isolated:** no neighbour inside the blend or contamination zones;
- **Blended:** a neighbour falls inside the blend box (the BP/RP window extended by **5 pixels each side AL** and **2 pixels each side AC**);
- **Contaminated:** a neighbour lies outside the blend box, but its LSF tail contributes **$> 1\%$ of the target flux** inside the window;
- **Blended and contaminated:** both effects occur simultaneously.

**Deblending (new in DR4):** solves a global non-linear least-squares problem over selected transits, representing each source's spectrum in basis functions. Clean, unblended transits of the same target constrain its spectral shape. Deblended transits enter the mean spectrum *only* when a source lacks enough non-blended transits (p. 401). **Decontamination** (neighbours outside the window) is **not** corrected in DR4.

![gdr4 doc04 xp deblending](../../../assets/images/gdr4_doc04_xp_deblending.png)
*Fig. 5.3 of the DR4 documentation, p. 401. Hard blending case in BP (left) and RP (right). Dots show observed epoch spectra, solid curves the fitted models of blending sources, and crosses the recovered deblended target spectra (only the target spectra are released).*

**Truncation recovery:** occurs when two windows overlap (the brighter source, or the preceding FoV, keeps priority) or when a window crosses the CCD edge.
- **AL truncation** is reconstructed using empirical AL LSF templates (Fig. 5.4, p. 402);
- **AC truncation** is reconstructed using an AC LSF model (Fig. 5.5, p. 403). AC-reconstructed transits yield **only an integrated flux** and are excluded from the mean XP spectrum (p. 402).

![gdr4 doc04 xp truncation](../../../assets/images/gdr4_doc04_xp_truncation.png)
*Fig. 5.6 of the DR4 documentation, p. 404. Left: truncated RP transit (blue) and its reconstructed portion (yellow) overlaid on non-truncated transits (grey). Right: reconstructed total, truncated-part, and non-truncated fluxes compared with normal transits over time.*

### 5.3.3 Background and Straylight
The BP/RP background comprises three components: diffuse astrophysical sky ($\sim 0.2\ \mathrm{e^-\,pixel^{-1}\,s^{-1}}$ average), **straylight** (dominated by solar light leaking past the sunshield, plus bright stars), and CCD terms (dark current and charge release, the latter not yet corrected) (p. 404). Straylight dominates by two orders of magnitude, reaching **$\sim 27\ \mathrm{e^-\,pixel^{-1}\,s^{-1}}$** in BP row 7.

Mitigation uses a two-stage model plus a new wing correction (pp. 405-407):
1. **Straylight map:** 720 bins in heliotropic spin phase ($0.5^\circ$ each) by 500 bins AC ($\sim 4$ pixels each), updated every 2 revolutions.
2. **Local residual correction:** $k$-nearest-neighbours with $k = 30$ removes sharp local spikes from bright stars.
3. **New wing correction:** removes residual target flux leaking into the edges of faint-star windows, which previously biased the background estimate high.

![gdr4 doc04 straylight maps](../../../assets/images/gdr4_doc04_straylight_maps.png)
*Fig. 5.7 of the DR4 documentation, p. 406. Example straylight maps for BP row 3 (top) and RP row 4 (bottom) as a function of spin phase (deg) and AC pixel coordinate. Bright vertical bands show solar straylight peaking around spin phase $220^\circ$-$250^\circ$.*

### 5.3.4 Geometric Calibration and Epoch XP Spectra
After bias, background, differential dispersion, and AL/AC geometric calibrations, epoch spectra are placed on a common pseudo-wavelength grid $u$ and released as **"partially calibrated"** spectra. They are **not flux calibrated** like mean spectra because inverting the calibration for a single noisy transit is non-linear and introduces large systematics (pp. 408-409). See [[Gaia DR4 epoch photometry and epoch XP spectra, what is calibrated and what is not]].

- `xp_epoch_spectrum`: per-transit sample positions, fluxes, calibration reports, and crowding mitigation type.
- `xp_epoch_crowding`: `source_id`s of blending or contaminating neighbours for crowded transits.

![gdr4 doc04 xp epoch spectra wd](../../../assets/images/gdr4_doc04_xp_epoch_spectra_wd.png)
*Fig. 5.9 of the DR4 documentation, p. 409. Partially calibrated BP epoch spectra of a white dwarf SPSS colour-coded by time. Spectral features align in pseudo-wavelength, while time-varying mirror contamination appears as the vertical flux spread.*

### 5.3.5 Internal Calibration of BP/RP Spectra and Mean Spectra
The observed epoch spectrum $h_{s,k}(u_i)$ of source $s$ in calibration unit $k$ is modelled as a discrete convolution of the continuous mean spectrum expressed in basis functions $\varphi_n$ (Eqs. 5.1-5.2, p. 410):

$$h_{s,k}(u_i) = \sum_{n=0}^{N} b_{s,n} \sum_{j=-J}^{J} A_k(u_i, u_{i+j})\, \varphi_n(u_{i+j}), \qquad A_k(u_i, u_{i+j}) = \sum_{l=0}^{L} c_{jl}\,\psi_l(u_i - u_\mathrm{ref})$$

Key DR4 upgrades (pp. 411-412):
- **Basis change:** both the calibration kernel functions $\psi_l$ and the mean-spectrum bases $\varphi_n$ switch from Gauss-Hermite polynomials (DR3) to **cubic B-splines** with a clamped, non-uniform knot sequence tuned separately for BP and RP over pseudo-wavelength $[0, 59]$ (full support $[-13, 73]$ with 51 BP and 55 RP coefficients, PCA-rotated; see [[DPACP-287_External_Calibration_BP_RP]]).
- **AC flux-loss term:** added to the internal calibration model.
- **Internal calibrators:** non-variable, isolated stars with $\ge 90$ good $G$, $\ge 10$ BP, and $\ge 10$ RP observations, $-0.6 < G_\mathrm{BP}-G_\mathrm{RP} < 5.0$, $5.0 < G < 17.0$, flattened in magnitude and colour. DR4 used **14.3 million internal calibrators** ($\sim 120$ billion epoch spectra).
- **Archive table:** `xp_continuous_mean_spectrum` stores the basis coefficients; sampled spectra are generated via `GaiaXPy` ([[Gaia BP RP XP spectra, continuous basis coefficients, pseudo-wavelength and GaiaXPy]]).

### 5.3.6 External Calibration of BP/RP Spectra (Instrument Model)
External calibration builds a physical forward instrument model mapping a source's Spectral Photon Distribution $n_p(\lambda)$ ($\mathrm{photons\,s^{-1}\,m^{-2}\,nm^{-1}}$) to the internally calibrated mean spectrum $n_e(u)$ ($\mathrm{e^-\,s^{-1}}$), then inverts it to reconstruct absolute SEDs (pp. 412-419; full validation in [[DPACP-287_External_Calibration_BP_RP]]). Because the LSF width is large compared to response variations, LSF, dispersion, and response must be solved jointly.

> [!math]- Derivation: Full XP Forward Instrument Model (Eqs. 5.3-5.19)
> 1. **2D dispersed image and 1D collapsed spectrum (Eqs. 5.3-5.4, pp. 412-413):**
> $$\Im(u, w) = P_\tau \int_0^\infty n_p(\lambda)\,P_\lambda\bigl(u - u_d(\lambda), w\bigr)\,R(\lambda)\,\mathrm{d}\lambda \;\xrightarrow{\text{integrate AC } w}\; n_e(u) = P_\tau \int_0^\infty n_p(\lambda)\,L_\lambda\bigl(u - u_d(\lambda)\bigr)\,R(\lambda)\,\mathrm{d}\lambda$$
> where $P_\tau$ is the telescope pupil area ($\mathrm{m^2}$), $P_\lambda$ is the monochromatic 2D PSF, and $L_\lambda$ is the 1D AL LSF.
>
> 2. **GPCA LSF + DR4 diffuse Gaussian halo (Eqs. 5.5-5.8, pp. 414-415):**
> Core LSFs are built from 5000 simulated PSF sets (10000 after AL reversal, 100 wavelengths from $288.4$ to $1153.6$ nm, wings joined at $\alpha = 22$, $\beta = 26$ pixels with $u^{-2}$ tails, Fig. 5.11) decomposed via Generalised PCA:
> $$L(u_i, \lambda_j) = \bar{L}_{u_i,\lambda_j} + \sum_{m=1}^{\ell_1}\sum_{n=1}^{\ell_2} d_{m,n}\,U_{i,m}\,W_{j,n}$$
> interpolated with shift-invariant S-splines in $u$ and cubic splines in $\lambda$. To fix DR3 wing under-prediction, DR4 adds a chromatic diffuse Gaussian halo of width $s_0$ and linear fraction $\eta(\lambda) = s_1 + s_2\lambda$:
> $$L_\mathrm{total}(u, \lambda) = \frac{1}{1 + \eta(\lambda)}\left[L(u, \lambda) + \frac{\eta(\lambda)}{s_0\sqrt{2\pi}}\exp\!\left(-\frac{u^2}{2s_0^2}\right)\right]$$
>
> 3. **Dispersion model and Tukey biweight centroid (Eqs. 5.9-5.12, pp. 415-416):**
> With inverse wavelength $\omega = 1/\lambda$ ($\mathrm{nm}^{-1}$) and $\omega_\mathrm{ref} = (440\ \mathrm{nm})^{-1}$ (BP) or $(800\ \mathrm{nm})^{-1}$ (RP), the AL pixel position is:
> $$u_d(\lambda) = d_0 + \bigl[d_1 + d_2(\omega - \omega_\mathrm{ref})\bigr]\frac{1}{P_\mathrm{AL}}\sum_{i=0}^{N} A_i \lambda^{-i}$$
> with nominal $d_0 = 30$, $d_1 = 1$, $d_2 = 0$. Because asymmetric LSFs decouple origin from centroid, the physical dispersion lookup table defines the centroid $u_0(\lambda)$ via Tukey's biweight ($s = 2.7$):
> $$\int_{-\infty}^{\infty} L(u_0 + u, \lambda)\,w(u/s)\,\mathrm{d}u = 0, \qquad w(z) = z(1-z^2)^2 \text{ for } |z|<1 \text{ (else } 0\text{)}$$
>
> 4. **Response model (Eqs. 5.13-5.16, pp. 416-417):**
> $$R(\lambda) = R^*_\mathrm{Nom}(\lambda, \lambda_c)\,R_d(\lambda), \qquad R^*_\mathrm{Nom}(\lambda, \lambda_c) = T_0(\lambda)\,\rho_\mathrm{att}(\lambda)\,Q(\lambda)\,T_p^*(\lambda, \lambda_c)$$
> where $T_0$ is mirror reflectivity, $\rho_\mathrm{att}$ is rugosity/contamination attenuation, $Q$ is CCD QE, and $T_p^\ast$ is prism transmittance shifted by $\lambda_c$ (capturing $\sim 3$ nm BP cut-off and $\sim 2$ nm RP cut-on coating variations). The distortion $R_d(u) = \sum_i r_i R_i(u)$ uses Hermite polynomials transformed via $R_d(\lambda) = R_d(u_d(\lambda))\,\lvert\mathrm{d}u/\mathrm{d}\lambda\rvert$ (17 response parameters for BP, 18 for RP).
>
> 5. **Discrete projection to coefficient space (Eqs. 5.17-5.19, pp. 417-418):**
> $$M_{ik} = P_\tau\,\Delta\lambda\,C(u_i)\,L(u_i, w_k)\,R(w_k), \qquad \mathbf{f}_\mathrm{pseudo} = \mathbf{M}\mathbf{s}, \qquad \mathbf{b} = \mathbf{D}^{-1}(\mathbf{M}\mathbf{s}) = \mathbf{K}\mathbf{s}$$
> where $C(u_i)$ is an a-posteriori spatial correction absorbing residual AL artefacts and $\mathbf{K} = \mathbf{D}^{-1}\mathbf{M}$ is the Instrument Kernel.

![gdr4 doc04 bp rp response](../../../assets/images/gdr4_doc04_bp_rp_response.png)
*Fig. 5.12 of the DR4 documentation, p. 417. Nominal BP (left) and RP (right) response curves (black), prism transmittance (blue), and base response without prism transmittance (magenta).*

**Optimisation and SED reconstruction (Sects. 5.3.6.2-5.3.6.4, pp. 418-419):** Differential Evolution followed by MCMC produces **1000 accepted instrument models** per photometer, anchored to SPSS and extended with 200 Milliquas/SDSS QSOs, 4 compact Euclid PNe, and PVL stars (iteratively grey-flux rescaled so variability does not bias the SPSS anchor). Inverting $\mathbf{K}$ is ill-conditioned; `GaiaXPy` offers **Calibration mode** (Hard Quenching baseline + two hybrid Tikhonov ridge-regression bases) and **Simulation mode** (forward-modelling any SED into XP coefficients with covariance).

## 5.4 Photometric Processing ($G$, $G_\mathrm{BP}$, $G_\mathrm{RP}$)

### 5.4.1.1 Internal Calibration Chain (LS1, LS2, SS, DNE, MCT)
Inputs are IDU `AstroElementaries` ($G$ fluxes from SM/AF CCDs) and integrated $G_\mathrm{BP}, G_\mathrm{RP}$ fluxes summed from background-corrected window samples. Internal calibration separates smooth CCD-level drifts (**Large Scale**, short time range) from pixel-column sensitivity variations (**Small Scale**, 4-column AC bins, longer time range) (pp. 420-421):

| Step | Scope / Time range | Calibration unit | Modelled terms |
|---|---|---|---|
| **LS1** | $\sim 4$ rev (1 day for full mission) | FoV, CCD row, strip, gate, window shape (1D/2D) | Zero point, AC coordinate, AC rate, time, centring error; 200 iterations monitored via $L_1$ norm |
| **LS2** | $\sim 48$ rev | Same as LS1 | Colour term: spline in $G_\mathrm{BP}-G_\mathrm{RP}$ clamped to $[-0.6, 6.0]$ with knot at $1.0$ (cubic for $G$, quadratic for BP/RP), solved against fixed XP synthetic photometry |
| **SS** | 6 time scopes over DR4 | 4-column AC bins | Small-scale zero point per AC bin, solved on LS1+LS2-calibrated epochs |
| **DNE** | Per non-primary AF $G$ epoch | AF epochs where DIPD used default $\nu_\mathrm{eff}$ | Polynomial in $\nu_\mathrm{eff}$, magnitude, and AC position/rate |
| **MCT** | Per AC bin (AF, BP, RP) | AC bins | Low-order polynomial in magnitude and $G_\mathrm{BP}-G_\mathrm{RP}$ correcting residual serial CTI and SM/AF ELSF terms |

### 5.4.1.2 Epoch Photometry
For every CCD transit, LS1, LS2, SS, DNE, and MCT factors multiply into one per-epoch calibration factor. Because published epoch flux errors still underestimate true scatter, DR4 provides an external error renormalisation (Evans et al. 2026; p. 421).

### 5.4.1.3 Accumulation to Mean Fluxes
Mean fluxes are inverse-variance weighted ($w_k = 1/\sigma_k^2$ from IPD) after a **$5\sigma$ clip using the Median Absolute Deviation (MAD)** (MAD is used instead of IPD formal errors so variable stars are not over-clipped). **Change from DR3:** negative fluxes are **no longer filtered out** (pp. 421-422). See [[Gaia mean flux accumulation, weighted mean, scatter-based error and the excess noise]] and [[Inverse variance weighted mean for measurements with different errors]].

> [!math]- Derivation: Mean Flux, Scatter-Based Error, $c_4(N)$ Bias Correction, and Excess Noise (Eqs. 5.20-5.25)
> 1. **Weighted mean flux (Eq. 5.20, p. 422):**
> $$I_s = \frac{\sum_k I_{sk} w_k}{\sum_k w_k}, \qquad w_k = \frac{1}{\sigma_k^2}$$
>
> 2. **Scatter-based uncertainty (Eq. 5.21, p. 422):** IPD formal errors underestimate modelling errors, so the error scales the formal variance $1/\sum w_k$ by the reduced chi-square $\chi_\nu^2$:
> $$\chi_\nu^2 = \frac{\chi^2}{N_\mathrm{obs}-1} = \frac{\sum_k I_{sk}^2 w_k - I_s^2 \sum_k w_k}{N_\mathrm{obs}-1} \implies \sigma_{I_s} = \sqrt{\frac{\chi_\nu^2}{\sum_k w_k}} = \sqrt{\frac{\sum_k I_{sk}^2 w_k - I_s^2 \sum_k w_k}{N_\mathrm{obs}-1}}\cdot\frac{1}{\sqrt{\sum_k w_k}}$$
> *(Algebraic check, my step: $\sum_k w_k (I_{sk} - I_s)^2 = \sum_k I_{sk}^2 w_k - 2I_s\sum_k I_{sk}w_k + I_s^2\sum_k w_k = \sum_k I_{sk}^2 w_k - I_s^2\sum_k w_k$, matching Eq. 5.23.)*
>
> 3. **Small-$N$ $c_4(n)$ bias correction (Eq. 5.22, p. 422):** because sample standard deviation is biased low for small $n = N_\mathrm{obs}$ (negligible for $n > 10$):
> $$\sigma_{I_s}(\mathrm{corrected}) = \sigma_{I_s}\,\sqrt{\frac{n-1}{2}}\,\frac{\Gamma\!\left(\frac{n-1}{2}\right)}{\Gamma\!\left(\frac{n}{2}\right)}$$
>
> 4. **Variability P-value and sinusoidal excess noise $A$ (Eqs. 5.24-5.25, p. 422):**
> $$P = Q\!\left(\frac{\nu}{2}, \frac{\chi^2}{2}\right), \qquad A = \sqrt{\frac{2(\chi^2 - \nu)}{\sum_k w_k}} \quad (\text{defined only if } \chi^2 > \nu)$$
> Note that because IPD formal errors are underestimated, $P \approx 0$ for almost all sources, making $P$ alone unusable as a raw variability cut, whereas $\sigma_{I_s}$ remains realistic because it uses the actual scatter.

### 5.4.2 External Calibration: Passbands v3.5, Zero Points, and Archive Offset
The broadband passbands ($G, G_\mathrm{BP}, G_\mathrm{RP}$) are derived by fitting multiplicative Legendre perturbations (**12 terms for $G$, 12 for $G_\mathrm{BP}$, 8 for $G_\mathrm{RP}$**) to the nominal pre-launch curves, matching observed integrated fluxes against XP synthetic photometry on the **Passband Sample (PBS)**: single, non-variable stars at $\lvert b\rvert > 20^\circ$, $\varpi/\sigma_\varpi > 10$, and **$11 < G < 16$** (excluding bright gated stars and faint non-linearity) (p. 423). An ensemble of 800 models runs through DE and 1000 MCMC iterations; the mean curve defines the official passband and the ensemble variance gives the $1\sigma$ envelope (Figs. 5.13-5.14, pp. 424-425).

VEGAMAG zero points use the updated CALSPEC Vega spectrum `alpha_lyr_stis_011.fits` normalised to $V = 0.03$ (p. 424).

![gdr4 doc04 passbands v35](../../../assets/images/gdr4_doc04_passbands_v35.png)
*Fig. 5.13 of the DR4 documentation, p. 424. Official v3.5 passbands for $G$ (green), $G_\mathrm{BP}$ (blue), and $G_\mathrm{RP}$ (red) with $1\sigma$ MCMC envelopes, compared to nominal pre-launch curves (dashed grey).*

**Table 5.1 (p. 426), official Gaia DR4 v3.5 photometric system:**

| Parameter | $G$ | $G_\mathrm{BP}$ | $G_\mathrm{RP}$ |
|---|---|---|---|
| VEGAMAG zero point | 25.6273 | 25.3373 | 24.7747 |
| AB zero point | 25.7188 | 25.3228 | 25.1275 |
| $c_\lambda$ [$\mathrm{W\,m^{-2}\,nm^{-1}}$ per $\mathrm{e^-\,s^{-1}}$] | $1.45374 \times 10^{-21}$ | $3.08514 \times 10^{-21}$ | $1.59466 \times 10^{-21}$ |
| $c_\nu$ [$\mathrm{W\,m^{-2}\,Hz^{-1}}$ per $\mathrm{e^-\,s^{-1}}$] | $1.87267 \times 10^{-33}$ | $2.69698 \times 10^{-33}$ | $3.22844 \times 10^{-33}$ |
| FWHM [nm] | 431.30 | 267.90 | 307.40 |
| Pivot wavelength $\lambda_p$ [nm] | 621.37 | 511.93 | 779.13 |
| Mean photon wavelength $\lambda_0$ [nm] | 638.38 | 518.99 | 784.97 |

**Mandatory archive magnitude correction (Table 5.2 and Eqs. 5.26-5.28, pp. 426-427):**
Archive tables were generated with provisional passbands **v3.4** ($ZP_G = 25.6237$, $ZP_{BP} = 25.3313$, $ZP_{RP} = 24.7747$) before the definitive XP calibration finalised **v3.5** (which removes residual colour trends, Fig. 5.15). Convert archive magnitudes to official v3.5 magnitudes via:

$$G_\mathrm{true} = G_\mathrm{archive} + 0.0036, \qquad G_{\mathrm{BP,true}} = G_{\mathrm{BP,archive}} + 0.0060, \qquad G_{\mathrm{RP,true}} = G_{\mathrm{RP,archive}}$$

Raw integrated fluxes in $\mathrm{e^-\,s^{-1}}$ require **no correction**. See [[Gaia DR4 G, BP and RP passbands v3.5, zero points and the archive magnitude offsets]].

![gdr4 doc04 passband residuals](../../../assets/images/gdr4_doc04_passband_residuals.png)
*Fig. 5.15 of the DR4 documentation, p. 425. Observed integrated minus v3.5 synthetic magnitudes vs $G_\mathrm{BP}-G_\mathrm{RP}$ for $G$, $G_\mathrm{BP}$, and $G_\mathrm{RP}$. The flat red median confirms removal of v3.4 colour residuals.*

## 5.5 Photometric Relationships with Other Systems
Polynomial transformations linking Gaia DR4 ($G, G_\mathrm{BP}, G_\mathrm{RP}$) to **Hipparcos, Tycho-2, SDSS DR16** (`cl = 6` stars), **Johnson-Cousins** (Pancino et al. 2022), and **2MASS** (`Qfl = 'AAA'`) were fitted on **5 705 866** non-variable stars with $\ge 10$ transits (pp. 427-432, Tables 5.3-5.5, Figs. 5.17-5.22). Where needed, fits are split by evolutionary class in $(G-G_\mathrm{RP}, M_G)$ with $M_G = G + 5\log_{10}(\varpi/1000) + 5$ ($\varpi$ in mas):
- **Supergiants:** $M_G < 3(G-G_\mathrm{RP}) - 3$
- **Giants:** $3(G-G_\mathrm{RP}) - 3 < M_G < 8(G-G_\mathrm{RP}) - 3$
- **Dwarfs:** $8(G-G_\mathrm{RP}) - 3 < M_G < 6(G-G_\mathrm{RP}) + 9$
- **White dwarfs (WD):** $M_G > 6(G-G_\mathrm{RP}) + 9$

See [[Photometric system conversion and color terms]].

![gdr4 doc04 cmd transform regions](../../../assets/images/gdr4_doc04_cmd_transform_regions.png)
*Fig. 5.16 of the DR4 documentation, p. 428. Absolute $M_G$ vs $G-G_\mathrm{RP}$ diagram showing the four linear boundary cuts separating supergiants, giants, dwarfs, and white dwarfs for Gaia DR4 photometric transformations.*

## 5.6 SpectroPhotometric Standard Stars (SPSS) and PVL
- **SPSS requirements and survey (p. 432, p. 438):** requires $\simeq 1\%$ flux precision, $\simeq 3\%$ tie to Vega, $\sim 200$ all-sky stars at $V \sim 9$-15 with $T_\mathrm{eff} \sim 3500$-80 000 K (neither featureless nor overly crowded with lines, to protect wavelength and continuum calibration). About 300 candidates were observed from 2006 to 2015 (>5000 h, >100 000 frames) at six facilities (DOLORES@TNG, EFOSC2@NTT, ROSS@REM, CAFOS@2.2m, BFOSC@Cassini Loiano, LaRuca@1.5m, plus Meia@TJO), stored in SPSS@SSDC.
- **SPSS V3 (173 stars in doc p. 438; V3.4 has 174 in [[DPACP-287_External_Calibration_BP_RP]]):** achieves $1\%$ absolute accuracy (exceeding the $3\%$ requirement), sits $\sim 0.5\%$ brighter than CALSPEC and $\sim 1\%$ fainter than Landolt, and mitigates second-order contamination and tellurics (Fig. 5.23, p. 439).
- **Passband Validation Library (PVL V1, p. 439):** literature spectra of very hot O/B stars and very red stars/brown dwarfs (flux variations up to a few percent) used to constrain extreme colour trends in the passband and XP calibration (Fig. 5.24, p. 440).

## 5.7 Gaia Synthetic Photometry (GSPC-DR4)
Summarises [[DPACP-286_Synthetic_Photometry_BP_RP]] (pp. 440-441). Archive table `synthetic_photometry_gspc` delivers standardised photometry for up to $\simeq 0.6 \times 10^9$ sources with `phot_bp_n_obs >= 30`, `phot_rp_n_obs >= 30`, and per-band `XFlux / XFluxError > 30` (`> 20` for $U_\mathrm{JKC}$ and $u_\mathrm{SDSS}$). Each band carries `Xflag` (`1` = inside standardisation domain, so a null value means low S/N; `0` = outside colour/magnitude domain). Known issues listed on p. 441:
1. completeness bug in JKC $B$ (missing $G_\mathrm{BP}-G_\mathrm{RP} < +0.5$);
2. PS1 and DES systems are absent from the archive table (released on Zenodo instead);
3. possible contamination from variable and non-single sources (preliminary masks used).

## 5.8 Gaia Photometric Science Alerts (GSA)
GSA was a near-real-time daily transient survey running at DPCI on IDT outputs (independent of Gaia FUN-SSO) (pp. 442-461).
- **DR4 coverage:** **10 856 alerts** from Data Segments 0-6 (**2014-07-25 to 2020-01-20**, OBMT 1078.4 to 9100.29 rev). **130 events** from Segments 0-3 are missing in DR4. The full mission ran until the final alert `Gaia25aeh` (observed 15 Jan 2025, published 16 Jan 2025) (p. 442).
- **Latency and astrometry:** median publication delay is **2.7-2.8 days** (12% > 10 days due to the up-to-40-day two-FoV window; Fig. 5.27, p. 445). IDT alert coordinates have an average Rayleigh offset of **55 mas** vs Gaia DR2 (0.12" vs ZTF/PS1, 1.17" vs ASAS-SN), used as ground truth on TNS (p. 449).
- **Pipeline flow (Fig. 5.26, p. 444):** each daily IDT run processes ~60 million transits (~37M sources, up to >300M in the Galactic plane) -> ~1000 raw alert candidates (~30 per million sources) -> automated environmental/spurious filtering cuts by ~50x to ~20/run -> human **eyeballing** ("Wet Neural Network", 16 contributors, requires $\ge 2$ votes and net score $+2$) -> ~10 published/run via web, TNS, and VOEvents (4 Pi Sky).

![gdr4 doc04 gsa dataflow](../../../assets/images/gdr4_doc04_gsa_dataflow.png)
*Fig. 5.26 of the DR4 documentation, p. 444. GSA data flow from daily IDT runs through AlertPipe, automated filtering, and human eyeballing ("Wet Neural Network") to public alerts.*

### Four transient detectors (Sect. 5.8.2.4, pp. 447-448)
1. **NewSource:** never seen before, reaches $G \le 19$, seen in **both FoVs** within 40 days, position scanned $\ge 10$ times previously without detection (HEALPix $\sim 40''$).
2. **OldSource DeltaMag:** $\ge 2$ transits within 40 days deviating from historic mean by $\ge 1$ mag and $\ge 3\sigma$, with astrometric position scatter $< 0.1''$.
3. **OldSourceMeanRms:** quieter light curves; $\ge 2$ transits deviating by $\ge 0.15$ mag and $\ge 6\sigma$.
4. **OldSourceSkewVonN (from May 2019):** combines skewness with the von Neumann statistic (Eq. 5.29, p. 448):
$$\eta = \frac{\delta^2}{s^2} = \frac{\frac{1}{n-1}\sum_{j=1}^{n-1}(m_{j+1}-m_j)^2}{s^2}$$
Low $\eta$ detects smooth, serially correlated variability (microlensing, AGN, YSOs), immune to single-point artefacts.

### Spurious-alert filters, salvaging, and computing (Sects. 5.8.2.6-5.8.3, pp. 449-461)
- **Major automated rejections (Fig. 5.29, p. 451):** `Environ` (neighbours within $10''$, including $1''$-$2''$ AC alignments that inject flux into 1D windows without changing LSF GoF, Fig. 5.30; must be brightest by $\ge 1$ mag within $1.5''$-$2''$ and no $G < 12$ neighbour within $10''$), `Planet/B*` (exclusion box $\ge 1^\circ$ AL by $>1.5^\circ$ AC within $2^\circ$ of Venus/Jupiter/Saturn or top 30 brightest stars), `BigDipper` (dimming transit offset $>0.3''$ from median position on PSF spikes; brightening offsets kept for supernovae in galaxies), `Attitude excursion` ($< 2$ transits within $0.3''$), `Parasitic` (opposite-FoV star; mitigated by requiring 8 reliable AF CCDs and taking median + MAD), `AmpCol` (Mira cuts: $G_\mathrm{BP}-G_\mathrm{RP} > 4.0$ & $\mathrm{MAD} > 0.3$, or colour $>4.4$ & kurtosis $>0.4$, removing ~40% of LPVs). SSOs (within $2'$ tentative / $2''$ probable) and DR2/DR3 variables were flagged for humans rather than auto-rejected.
- **Salvaging (from June 2017):** rescued 945 alerts (~12% of 7568 published in Jul 2018-Jun 2020) via LEDA galaxies (187), external transient surveys (365), Warsaw `LWfilter` Paczynski microlensing fits (340), and YSO catalogues (53).
- **RVS on alerts:** only 27 RVS spectra for 12 bright alerts were published during operations (most alerts peak near $G \sim 18$-19, Fig. 5.32, fainter than RVS $G_\mathrm{RVS} = 16.2$).
- **Computing (Sect. 5.8.3, pp. 459-461):** PostgreSQL RDBMS (110 TB by Feb 2021, 32-core primary + synchronous replica, 64-core Java data-reduction server) partitioned into **12 288 level-5 HEALPix tables** ($N_\mathrm{side} = 32$, matching the FoV width). In May-Aug 2023, Segments 0-4 (`transitID <= 90528256246478800`) were split into `ancienthistory` tables to keep daily processing under 6 hours.

![gdr4 doc04 gsa mag hist](../../../assets/images/gdr4_doc04_gsa_mag_hist.png)
*Fig. 5.32 of the DR4 documentation, p. 459. Distribution of published GSA alerts by alerting $G$ magnitude (Sep 2014 to end of 2019), peaking sharply near $G \approx 18$-19.*

## Using it
All snippets below are **untested** and use only table/column names and equations printed in Chapter 5 (pp. 409, 426-427, 440-441).

```sql
-- Untested ADQL: query DR4 photometry and apply the mandatory v3.4 -> v3.5 magnitude offsets
SELECT source_id, ra, dec, parallax, parallax_over_error,
       phot_g_mean_mag + 0.0036 AS g_mag_v35,
       phot_bp_mean_mag + 0.0060 AS bp_mag_v35,
       phot_rp_mean_mag AS rp_mag_v35,
       (phot_bp_mean_mag + 0.0060) - phot_rp_mean_mag AS bp_rp_v35,
       phot_g_mean_flux, phot_g_mean_flux_error,
       phot_bp_n_obs, phot_rp_n_obs
FROM gaiadr4.gaia_source
WHERE parallax_over_error > 10
  AND phot_g_mean_mag BETWEEN 11 AND 16
  AND phot_bp_n_obs >= 30
  AND phot_rp_n_obs >= 30
```

```python
# Untested Python: convert Gaia DR4 mean electron rates (e-/s) to physical flux density (Table 5.1, p. 426)
# Integrated fluxes in e-/s need NO v3.4 -> v3.5 correction.
c_lambda = {'G': 1.45374e-21, 'BP': 3.08514e-21, 'RP': 1.59466e-21}  # W m^-2 nm^-1 / (e- s^-1)
zp_vega_v35 = {'G': 25.6273, 'BP': 25.3373, 'RP': 24.7747}

def flux_to_flambda_and_mag(rate_e_per_s, band='G'):
    import numpy as np
    f_lambda = rate_e_per_s * c_lambda[band]
    mag_v35 = -2.5 * np.log10(rate_e_per_s) + zp_vega_v35[band]
    return f_lambda, mag_v35
```

## Caveats and Known Limitations
- **Archive v3.4 vs official v3.5 offset:** always add $+0.0036$ to archive $G$ and $+0.0060$ to archive $G_\mathrm{BP}$ before comparing against v3.5 synthetic photometry or theoretical isochrones (p. 427).
- **No per-source DR3-to-DR4 subtraction:** passbands change with every self-calibrated release (p. 396).
- **Epoch XP spectra are not flux calibrated:** they contain time-dependent mirror contamination and cannot be fed into XPSP (p. 409).
- **No BP/RP decontamination:** neighbours outside the blend box contributing $>1\%$ flux are flagged (`xp_epoch_crowding`) but not subtracted; AC-truncated transits give only integrated fluxes, not mean XP spectra (pp. 401-402).
- **Underestimated epoch flux errors:** IPD formal errors underestimate scatter, causing raw $\chi^2$ P-values to collapse near 0; use the external epoch error renormalisation (Evans et al. 2026) for light-curve fitting (pp. 421-422).
- **Negative fluxes now kept:** unlike DR3, negative epoch fluxes are retained in the weighted mean accumulation (p. 421).
- **GSPC-DR4 issues:** JKC $B$ missing for $G_\mathrm{BP}-G_\mathrm{RP} < +0.5$; PS1 and DES on Zenodo only; preliminary variable/NSS masks (p. 441).
- **GSA incompleteness:** 130 events from Segments 0-3 are missing from the DR4 alert list; once a source alerts, no second alert is ever issued for repeat outbursts (p. 442, p. 459).

## Relevance for a thesis
For an exoplanet and astrometry thesis, three items from Chapter 5 matter daily:
1. **Host-star luminosities and colours:** apply $+0.0036$ ($G$) and $+0.0060$ ($G_\mathrm{BP}$) when placing planet hosts on v3.5 isochrones or converting `phot_g_mean_flux` via $c_\lambda$ (Table 5.1) for bolometric fluxes.
2. **Checking photometric contamination of astrometric hosts:** inspect `xp_epoch_crowding` to see whether a close neighbour blends or contaminates ($>1\%$) the BP/RP window, which can bias the host's colour, effective wavelength $\nu_\mathrm{eff}$, and stellar mass estimate (see [[Unresolved binary flux contamination and Gaia RUWE]]).
3. **Epoch photometry for host variability and transits:** DR4's 66-month epoch $G, G_\mathrm{BP}, G_\mathrm{RP}$ light curves let you check host-star spot modulation, eclipsing binary false positives, or long-term trends, remembering to apply the external epoch error renormalisation before computing $\chi^2$ or periodograms.

## Points to remember
- DR4 photometry spans 66 months and publishes epoch fluxes and partially calibrated epoch XP spectra for the first time.
- Internal calibration is bootstrapped from Gaia data alone using the stable INIT period (revolutions 5658-7841) through LS1 ($\sim 4$ rev), LS2 ($\sim 48$ rev, colour spline against fixed XP synthetic photometry), SS (4-column AC bins), plus DNE and MCT.
- Archive $G$ and $G_\mathrm{BP}$ magnitudes use provisional v3.4 passbands; add $+0.0036$ to $G$ and $+0.0060$ to $G_\mathrm{BP}$ for official v3.5 ($G_\mathrm{RP}$ and fluxes in $\mathrm{e^-\,s^{-1}}$ need no correction).
- Mean flux uncertainty $\sigma_{I_s}$ is scaled by observed scatter ($\sqrt{\chi_\nu^2}$) and corrected for small-$N$ bias by $c_4(n)$; negative fluxes are now kept in the mean.
- BP/RP mean spectra switch to cubic B-splines on $[0, 59]$ (14.3M internal calibrators, $\sim 120$ billion epoch spectra) and add a diffuse Gaussian LSF halo plus $C(u)$ in external calibration.
- BP/RP deblending and AL/AC truncation recovery are new in DR4, but decontamination from neighbours outside the blend box ($>1\%$ flux) is not corrected.
- Epoch XP spectra (`xp_epoch_spectrum`) are aligned in pseudo-wavelength but not flux calibrated.
- Straylight dominates BP/RP background (up to $\sim 27\ \mathrm{e^-\,pix^{-1}\,s^{-1}}$ vs $0.2$ sky) and is removed via 2-rev spin-phase/AC maps, $k=30$ kNN, and a new faint-star wing correction.
- External calibration anchors to SPSS V3/V3.4 ($1\%$ accuracy, CALSPEC Vega `alpha_lyr_stis_011` at $V=0.03$), PVL, 200 QSOs, and 4 compact Euclid PNe via DE + MCMC (1000 models).
- GSPC-DR4 (`synthetic_photometry_gspc`) covers up to $\sim 0.6 \times 10^9$ stars with S/N $>30$ ($>20$ UV) and $\ge 30$ BP/RP transits.
- GSA contributes 10 856 alerts in DR4 (median delay 2.7-2.8 d, 55 mas astrometry) using four detectors including Skewness/von Neumann ($\eta = \delta^2/s^2$).

## Questions to check yourself
1. Why does Gaia avoid ground-based data when building its internal photometric reference system?
2. What do the LS1, LS2, SS, DNE, and MCT calibrations each model, and on what time scale?
3. Write the mean flux error formula $\sigma_{I_s}$ and explain why it uses the observed scatter instead of the IPD formal errors.
4. What is the difference between the v3.4 and v3.5 passbands, and what must you do to archive $G, G_\mathrm{BP}, G_\mathrm{RP}$ magnitudes and fluxes?
5. Why are epoch XP spectra not flux calibrated like the mean spectra?
6. What is the difference between a blended and a contaminated BP/RP transit, and which one does DR4 correct?
7. What two components were added to the XP external calibration instrument model in DR4 (Eqs. 5.7 and 5.17)?
8. Why do raw $\chi^2$ P-values (Eq. 5.24) pile up near zero for almost all stars, even constant ones?
9. What does a low von Neumann statistic $\eta = \delta^2/s^2$ tell you about a light curve in GSA, and why is it resistant to single-point artefacts?
10. How did GSA prevent $1''$-$2''$ AC neighbours and PSF spikes ("Big Dippers") from triggering spurious alerts?

> [!example]- Answers
> 1. Ground-based surveys carry seasonal and hemispheric systematics; bootstrapping purely from Gaia data during the stable INIT period (rev 5658-7841) guarantees all-sky internal homogeneity (p. 397).
> 2. LS1 ($\sim 4$ rev): zero point, AC position/rate, time, centring error; LS2 ($\sim 48$ rev): colour spline against fixed XP synthetic photometry; SS (6 scopes): 4-column AC zero points; DNE: default-$\nu_\mathrm{eff}$ AF correction; MCT: per-AC-bin magnitude/colour terms (pp. 420-421).
> 3. $\sigma_{I_s} = \sqrt{(\sum I_{sk}^2 w_k - I_s^2 \sum w_k)/(N_\mathrm{obs}-1)} / \sqrt{\sum w_k}$ (times $c_4(n)$). IPD formal errors underestimate modelling/systematic errors, so scaling by the empirical scatter yields realistic mean-flux uncertainties (p. 422).
> 4. Archive magnitudes were generated with provisional v3.4 passbands that left small colour residuals; v3.5 uses the final XP calibration. Add $+0.0036$ to $G$, $+0.0060$ to $G_\mathrm{BP}$, and $0$ to $G_\mathrm{RP}$; raw fluxes in $\mathrm{e^-\,s^{-1}}$ need no correction (pp. 426-427).
> 5. Inverting the calibration for a single noisy epoch spectrum is non-linear and can introduce large systematic errors (p. 409).
> 6. A blended transit has a neighbour inside the BP/RP window ($\pm 5$ pix AL, $\pm 2$ pix AC); a contaminated transit has a neighbour outside the window whose tail adds $>1\%$ flux. DR4 deblends overlapping windows but does not decontaminate outside neighbours (pp. 400-401).
> 7. A chromatic diffuse Gaussian halo $L_\mathrm{total}$ (Eq. 5.7) to capture wide-angle scattering in spectral tails, and an a-posteriori spatial correction $C(u)$ (Eq. 5.17) to absorb residual AL systematics (p. 415, p. 417).
> 8. Because individual IPD flux errors are underestimated, $\chi^2$ is inflated above $\nu$ even for constant stars, pushing $P = Q(\nu/2, \chi^2/2)$ toward 0 (p. 422).
> 9. Low $\eta$ means successive magnitude differences are small compared to total variance, indicating smooth, serially correlated variability (microlensing, AGN, YSOs); single outliers inflate $\delta^2$ and yield large $\eta$ (p. 448).
> 10. Environmental filters rejected candidates with brighter neighbours within $1.5''$-$2''$ or $G< 12$ within $10''$ (especially aligned AL/AC), and rejected dimming transits offset $>0.3''$ from the median source position while keeping brightening offsets for supernovae (pp. 452-453).

## Linked References
- [[DPACP-286_Synthetic_Photometry_BP_RP]]
- [[DPACP-287_External_Calibration_BP_RP]]
- [[Gaia internal photometric calibration, bootstrap reference fluxes and the LS1 LS2 SS chain]]
- [[Gaia mean flux accumulation, weighted mean, scatter-based error and the excess noise]]
- [[Gaia DR4 G, BP and RP passbands v3.5, zero points and the archive magnitude offsets]]
- [[Gaia BP RP XP spectra, continuous basis coefficients, pseudo-wavelength and GaiaXPy]]
- [[Gaia DR4 epoch photometry and epoch XP spectra, what is calibrated and what is not]]
- [[Gaia DR4 BP RP external calibration and synthetic photometry GSPC-DR4]]
- [[Photometric system conversion and color terms]]
- [[Vega zero points, from a magnitude to a physical flux and a photon rate]]
- [[Inverse variance weighted mean for measurements with different errors]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[05_Spectroscopic_Processing_RVS]]
- [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]
- [[Gaia_DR4_MOC]]
