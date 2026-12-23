---
layout: "default"
title: "09_Extragalactic_Surface_Brightness_and_Quasar_Environment"
---
# 09_Extragalactic_Surface_Brightness_and_Quasar_Environment

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part III, chapters 13 (Surface brightness profiles of extragalactic sources) and 14 (The environment of quasars and search for gravitational lenses).
Reference index [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read in full in the PDF: chapter 13, doc p. 882 to p. 896 including Table 13.1, and chapter 14, p. 897 to p. 904 including all flag lists. Also read for this pass: the validation sections 19.14 and 19.15 (pp. 1404 to 1406), the summary statistics Tables 22.56 to 22.65 (pp. 1503 to 1509), the QSOC text on `grav_lens_redshift` with Fig. 16.148 (p. 1284, pp. 1289 to 1292), Fig. 22.95 (p. 1621), the `gaia_source` field `lens_num_components` and the data models 25.9.1 to 25.9.9 (pp. 2133 to 2158), the sampling classes of Fig. 1.3 (p. 102), and Figs. 1, 2 and 4 of DPACP-221 (pp. 5 to 8). Equations 14.7 to 14.9 are partly garbled in the text extraction; I rebuilt them from the surrounding definitions and mark that. Page links are PDF pages. Column names use underscores as in the archive. Thesis comments are my own.

## Why this matters
Gaia was built for point sources, yet it records the light profiles of galaxies and quasar hosts, and the close neighbours of quasars. Chapter 13 explains how many 1D windows taken at different scan angles become a 2D morphology (a Radon-space problem). Chapter 14 explains how DPAC redoes source detection within 7 arcsec of 4.6 million quasar candidates and compares BP/RP spectra to flag multiply imaged quasars. For an astrometry thesis the relevance is indirect but real: extended hosts and close companions perturb the photocentres of the quasars that define the reference frame and the parallax zero point, and the GravLens approach (cluster raw transits with looser cuts than the catalogue) is a recipe for finding faint close companions. Links: [[Gaia morphology of galaxies and quasar hosts from one-dimensional windows via a Radon-transform forward model]], [[Gaia GravLens search for multiply imaged quasars, DBSCAN components and BP-RP spectral similarity]], [[Integrated extragalactic tables in Gaia DR4, qso_candidates and galaxy_candidates and how to filter purer samples]].

| Product | Entries | Chapter | Statistics |
|---|---|---|---|
| `galaxy_candidates` | 8 120 093 | 13 (morphology columns) | Table 22.56, p. 1503 |
| `galaxy_morphology_input_list` | 6 622 629 | 13 | Table 22.57 |
| `qso_candidates` | 5 370 820 | 13 (host columns) | Table 22.58, p. 1505 |
| `qso_morphology_input_list` | 4 580 317 | 13 | Table 22.59, p. 1506 |
| `grav_lens_input_list` | 4 583 376 | 14 | Table 22.62 |
| `grav_lens_component` | 7 286 992 | 14 | Table 22.61 |
| `grav_lens_combination` | 4 016 822 | 14 | Table 22.60, p. 1506 |
| `grav_lens_observation` | 329 166 843 | 14 | Table 22.63 |
| `grav_lens_outlier` | 35 712 643 | 14 | Table 22.64 |
| `grav_lens_redshift` | 6 109 832 | 14 and 16 | Table 22.65 |
| `grav_lens_xp_mean_spectrum` | (count not printed in Tables 22.60 to 22.65; check p. 1509) | 14 | |

---

## Chapter 13. Surface brightness profiles of extragalactic sources

### 13.1 Introduction
Gaia processing is optimised for point sources, but it also observes unresolved galaxies and quasar host galaxies, and can resolve their structure with dedicated treatment (p. 882). The DR3 method is in Ducourant et al. (2023); DR4 improvements are described in the chapter. Results go to `qso_candidates` and `galaxy_candidates`.

**Selection function.** The on-board video processing unit only transmits windows whose light profile is "steep" enough, so not all extended objects reach the ground. Expected: mainly ellipticals; a few discs if they have a bright bulge or an AGN (de Bruijne et al. 2015; de Souza et al. 2014) (p. 882). This is a hard bias in any morphology statistics from Gaia.

### 13.2 Lists of sources
**Galaxies** (p. 883). Same procedure as DR3: a fully unsupervised stochastic iterative method. Each iteration randomly samples data points and data-space dimensions, clusters with HDBSCAN, and uses the result to train an RBF support vector machine. Data: Gaia DR3 mostly combined with AllWISE. 6.6 million candidates, in `galaxy_morphology_input_list` (6 622 629 rows, with `galaxy_probability` between 0.98 and 1, Table 22.57).

**Quasars** (p. 883). Union of: AllWISE C75 and R90 (Assef et al. 2018), DESI EDR (Chaussidon et al. 2023), Gaia plus unWISE AGN (Shu et al. 2019), Milliquas 6.4 to 8.0, Quaia (Storey-Fisher et al. 2024), VST ATLAS (Eltvedt et al. 2024), DESI EDR quasars (Wu and Shen 2023), and all DR3 sources in the cross-match with the 18 external Gaia-CRF3 catalogues before filtering. 4.6 million sources; `qso_morphology_input_list` gives each source's catalogue of origin (`catalogue_id` 1 to 17, Table 22.59).

![gdr4 doc09 gmag gal qso](../../../assets/images/gdr4_doc09_gmag_gal_qso.png)
*Fig. 13.1 of the DR4 documentation, p. 884. $G$ distribution of galaxies (top) and QSOs (bottom; blue all, pink those with a detected host). Note how the pink host-detected quasars sit at the bright end: host detection needs signal.*

![gdr4 doc09 sky gal qso](../../../assets/images/gdr4_doc09_sky_gal_qso.png)
*Fig. 13.2 of the DR4 documentation, p. 885. Sky density in Galactic coordinates of galaxies (top) and QSOs (bottom). The empty Galactic plane and the scanning-law arcs come from the input lists and the transit and coverage cuts.*

### 13.3 Input data treatment
Most of these sources are fainter than $G = 16$, so their windows are (p. 883):

| Window | Size (AL x AC samples) | Sample (AL x AC pixels) | On sky |
|---|---|---|---|
| AF1 | 6 x 1 | 1 x 12 | |
| AF2 to AF9 | 12 x 1 | 1 x 12 | 707 mas x 2121 mas |
| SM | 20 x 3 | 4 x 4 | 4715 mas x 2121 mas |

Pixel 58.9 mas x 176.8 mas.

![gdr4 doc01 window classes](../../../assets/images/gdr4_doc01_window_classes.png)
*Fig. 1.3 of the DR4 documentation, p. 102. Sampling classes by magnitude. The relevant column is the rightmost, $16 < G \le 21$: SM 20 x 3 samples of 4 x 4 pixels, AF1 6 x 1 and AF2 to AF9 12 x 1 samples of 1 x 12 pixels. All AF data for these faint sources are 1D.*

> [!math]- Window sizes from pixels (my step)
> AF2 to AF9: AL $12 \times 1 \times 58.9 = 706.8$ mas; AC $1 \times 12 \times 176.8 = 2121.6$ mas, matching 707 x 2121 mas. SM: AL $20 \times 4 \times 58.9 = 4712$ mas (the doc prints 4715, so the exact pixel is slightly larger than 58.9 mas, about 58.94); AC $3 \times 4 \times 176.8 = 2121.6$ mas. So the AF window is a 0.7 arcsec x 2.1 arcsec strip, summed AC into one number per AL sample.

The AF data are 1D and model the core accurately; the SM windows are wider but coarser, and constrain the wings (p. 886). The outer profile is therefore mostly extrapolated. Many transits at well-spread angles are required.

#### 13.3.1 Flux correction and filtering
DR3 showed a small difference between average AF and SM fluxes of point-like quasars, interpreted as a disc extension. DR4 corrects SM fluxes to agree with AF (p. 886):

| Chain | Before date | After date |
|---|---|---|
| Quasars (date 3750 days) | SM − 1.91 e$^-$ s$^{-1}$ | SM − 3.02 e$^-$ s$^{-1}$ |
| Galaxies (date 3750.56 days) | SM − 2.04 e$^-$ s$^{-1}$ | SM − 3.13 e$^-$ s$^{-1}$ |

Samples above 10 000 e$^-$ s$^{-1}$ or below −30 e$^-$ s$^{-1}$ are ignored, as are windows whose two sides of the centre behave very differently.

#### 13.3.2 Angular coverage
Angular coverage = area of the union polygon of all windows (SM or AF) over all transits, divided by the area of a circle whose diameter is the diagonal of the largest window (p. 886). Sources with fewer than 20 transits or AF coverage below 80% are dropped, leaving **5 792 589 galaxies and 4 062 397 quasars**. Table 22.56 confirms `angular_coverage_af` ranges 0.8 to 0.992 for galaxies with values (mean 0.905).

> [!math]- Why coverage is a ratio to a circle (my step)
> One window is a rectangle $w \times h$ (AF: 0.707 x 2.121 arcsec). Rotated by scan angles $\theta_k$, the union approaches a disc of diameter $\sqrt{w^2 + h^2}$ as the angles fill $[0, \pi)$. Coverage $= A(\cup_k R_{\theta_k}) / [\pi (w^2 + h^2)/4]$. With only one scan direction it is $wh / [\pi(w^2+h^2)/4] \approx 0.39$ for AF. So 80% demands several well-separated directions, which is exactly what the Radon inversion needs.

#### 13.3.3 AF windows: the median-AF window
Used only in the first (global) fitting step (pp. 886 to 887):
1. Cubic-spline resample each of the nine AF windows to 144 pixels AL x 1 AC, pixel 4.91 mas x 2121 mas.
2. Recentre each on its local plane coordinates (LPC). If the LPC and the flux maximum differ by at least 14.7 mas (quasars) or 68.7 mas (galaxies), the typical RMS, drop the window.
3. Median of the nine per transit, rebinned to 12 samples.
4. Iterative sigma clipping per sample over all transits: 4σ for the six central samples (to keep signal), 3σ elsewhere. If too many samples or the two central samples are clipped, drop the median window.

($144 \times 4.91 = 707$ mas, the AF window length; my check.)

#### 13.3.4 SM windows
Bin the 3 AC samples into one; resample to 240 pixels x 1, pixel 19.6 mas x 2121 mas; recentre on LPC; drop if more than 126 mas off; rebin to 20 samples; sigma-clip as for AF (p. 887).

### 13.4 Surface brightness profile fitting
#### 13.4.1 Light profile models
**Galaxies**, three models fitted in turn (pp. 887 to 888):
$$\text{Sersic:}\quad I(r) = I_{R_e}\exp\left\{-b_n\left[(r/R_e)^{1/n}-1\right]\right\} \quad (13.1)$$
$$\text{de Vaucouleurs:}\quad I(r) = I_{R_e}\exp\left\{-7.6697\left[(r/R_e)^{1/4}-1\right]\right\} \quad (13.2)$$
$$\text{bulge + disc:}\quad I(r) = I_{R_e}\exp\left\{-7.6697\left[(r/R_e)^{1/4}-1\right]\right\} + I_C\exp(-r/r_d) \quad (13.3)$$
with $b_n = 1.9992\,n - 0.3271$ (Capaccioli 1989; Graham et al. 2005), valid for $0.5 < n < 10$. $R_e$ is the major-axis effective radius enclosing half the flux.

> [!math]- Where 7.6697 and $b_n$ come from (my step)
> $b_n$ is defined so that $R_e$ encloses half the light. For a Sersic profile the enclosed flux is $L(< r) \propto \gamma(2n, x)$ with $x = b_n (r/R_e)^{1/n}$, so the condition is $\gamma(2n, b_n) = \tfrac{1}{2}\Gamma(2n)$. Solving numerically gives $b_n \approx 2n - 1/3$ for large $n$; the linear fit used here is $1.9992n - 0.3271$. For $n = 4$: $1.9992 \times 4 - 0.3271 = 7.6697$, exactly the constant in Eqs. 13.2 and 13.3. For $n = 1$: $b_1 = 1.672$, so an exponential disc with scale length $r_d$ has $R_e = 1.672\,r_d$. See [[Sersic profile]].

**Quasars** (p. 888): nucleus $I_q(r) = I_C\exp(-r/r_d)$ with fixed $r_d = 32.65$ mas (about the Gaia LSF, so effectively a point source), plus a free Sersic host $I_g(r)$.

Field mapping: $n$ = `n_sersic`; $I_{R_e}$ = `intensity_sersic`, `intensity_de_vaucouleurs`, `intensity_bulge_combined`, `intensity_hostgalaxy`; $R_e$ = `radius_sersic`, `radius_de_vaucouleurs`, `radius_bulge_combined`, `radius_hostgalaxy`; $I_C$ = `intensity_disc_combined` or `intensity_quasar`; $r_d$ = `radius_disc_combined`.

**Ellipticity and position angle** (Athanassoula et al. 1990), Eq. 13.4:
$$r(x_p, y_p) = \left[x_p^2 + \left(\frac{y_p}{1-e}\right)^2\right]^{1/2},\quad x_p = x\cos PA - y\sin PA,\ y_p = x\sin PA + y\cos PA,\ e = 1 - b/a .$$
Fields: `ellipticity_sersic`, `ellipticity_de_vaucouleurs`, `posangle_sersic`, `posangle_de_vaucouleurs` (and `_combined`); for hosts `ellipticity_hostgalaxy`, `posangle_hostgalaxy` (p. 889). PA from North to East.

> [!math]- Why $y_p/(1-e)$ (my step)
> Isophotes are ellipses with semi-axes $a$ (along $x_p$) and $b = (1-e)a$ (along $y_p$). The point $(0, b)$ must have the same intensity as $(a, 0)$, so the elliptical radius must give $r(0, b) = a$: $b/(1-e) = a$. Hence dividing $y_p$ by $1 - e$ stretches the minor axis to the major-axis scale.

**Search domains** (Table 13.1, p. 891; intensities in e$^-$ pixel$^{-1}$ s$^{-1}$ on 14.733 mas pixels, radii in mas, PA in degrees):

| Profile | $I_C$ | $I_{R_e}$ | $R_e$ | $e$ | PA | $n$ |
|---|---|---|---|---|---|---|
| Galaxy Sersic | | 0 to 20 | 30 to 400 000 | 0 to 0.99 | 0 to 180 | 0.1 to 12 |
| Galaxy de Vaucouleurs | | 0 to 20 | 30 to 400 000 | 0 to 0.99 | 0 to 180 | |
| Galaxy bulge+disc | 0 to 50 | 0 to 20 | 30 to 400 000 | 0 to 0.99 | 0 to 180 | |
| Host Sersic | | 0 to 100 | 34 to 400 000 | 0.01 to 0.99 | 0 to 180 | 0.1 to 12 |
| Quasar exponential | 0.1 to 45 000 | | | | | |

#### 13.4.2 Pre-selection of quasars
A source is rejected as too faint or too point-like if
$$\mathrm{flux(SM)} < 1.07 \times \mathrm{flux(AF)} + 10,$$
with mean integrated fluxes over all SM and all median-AF windows. **467 665 quasars remain** for host fitting (p. 889), from 4 062 397 after the coverage cut, about 11.5% (my ratio).

> [!math]- Reading the pre-selection cut (my step)
> For a point source both windows should collect almost the same total flux (after the 13.3.1 SM correction), so flux(SM) ≈ flux(AF). The SM window is 6.7 times longer AL (4715 vs 707 mas), so extended light outside the AF strip shows up as SM excess. Requiring SM to exceed AF by 7% plus 10 e$^-$ s$^{-1}$ keeps only sources with measurable extended flux; the additive term protects faint sources from noise.

#### 13.4.3 Profile fitting with the Radon transform
Forward modelling (Krone-Martins et al. 2013). The Radon transform describes how rectangular pixels and windowing turn a 2D sky image into 1D Gaia data: Gaia observations of an extended object are samples of its Radon transform (p. 889). With the rotation
$$\begin{pmatrix}x\\y\end{pmatrix} = \begin{pmatrix}\cos\phi & -\sin\phi\\ \sin\phi & \cos\phi\end{pmatrix}\begin{pmatrix}\rho\\ s\end{pmatrix} \quad (13.5)$$
$$\check f(\rho,\phi) = \int_{-\infty}^{\infty} f(\rho\cos\phi - s\sin\phi,\ \rho\sin\phi + s\cos\phi)\,ds \quad (13.6)$$
$(\rho, \phi)$ is Radon space; its sampling is a sinogram.

> [!math]- Why a Gaia AF sample is a Radon sample (my step)
> An AF sample integrates the image over 1 pixel AL (58.9 mas) and 12 pixels AC (2121 mas). Take $\rho$ along scan and $s$ across scan. If the source is much smaller than 2121 mas, the AC integral over the sample is effectively $\int f\,ds$ over the whole line, so the sample is $\check f(\rho, \phi)$ convolved with a 58.9 mas box in $\rho$ (and with the PSF). Each transit gives one slice $\phi$ = scan angle; many transits fill the sinogram. By the projection-slice theorem, the 1D Fourier transform of $\check f(\cdot, \phi)$ is the 2D Fourier transform of $f$ along the line at angle $\phi$, so good angular coverage means good 2D frequency coverage. Gaps in $\phi$ leave wedges of unknown frequencies, which is why coverage is cut at 80%.

**Forward model** (p. 890): random 2D profile parameters in the Table 13.1 domain; oversampled synthetic image with 58.933 mas square pixels; numerical Radon transform at the observed scan angles; bin into synthetic AF and SM windows; compare with the median-AF and recentred SM windows in two Radon spaces. Solve $\min_p \|f(p) - d\|^2$ with a hybrid optimiser:

1. **Global step**: 10 000 parameter sets drawn uniformly; keep the 30 with the lowest L2 norm; compute mean, standard deviation and covariance; redraw 10 000 sets from that multivariate normal; repeat until convergence (stops after fewer than 500 iterations, or after several iterations without improvement). L2 norm (Eq. 13.7):
$$\mathrm{norm} = \frac{\sqrt{\sum_i (SM_i - d_{SM,i})^2}}{N_{SM}} + \frac{\sqrt{\sum_i (AF_i - d_{AF,i})^2}}{N_{AF}} .$$
2. **Local step**: Newton method with partial derivatives on the 9 original AF windows and the SM window (10 Radon spaces), not median windows; synthetic pixels 14.733 mas, centred by LPC, images only as large as the window. Usually converges in fewer than 20 iterations.

> [!math]- The global step is a cross-entropy method (my step)
> Keeping the best 30 of 10 000 (elite fraction 0.3%) and refitting a Gaussian to them is the cross-entropy optimisation method: the sampling distribution shrinks around the basin of the global minimum without needing gradients, which matters because the L2 surface over $(I, R_e, e, PA, n)$ has degeneracies (for example $R_e$ and $n$). The Newton step then polishes the solution on the full-resolution data. The 14.733 mas pixel is $58.933/4$, a 4x oversampling of an AF pixel.

### 13.5 Post-processing and flagging
**Galaxies** (p. 891): flags `flags_sersic`, `flags_de_vaucouleurs`, `flags_combined`; non-converged sources removed.

**Quasars**: every processed quasar is fitted as if a host were measurable, which is not true. Post-processing keeps convincing hosts and drops non-robust fits or parameters. If `host_galaxy_detected` is False, `host_galaxy_flag` = 4 and all fitted parameters are 0, except `ellipticity_hostgalaxy` = 1.

### 13.6 Data products and flags
Only a sub-sample of processed sources have published profile parameters (p. 892).

`galaxy_candidates` morphology columns (pp. 892 to 894): `n_transits_af`, `n_transits_sm`, `angular_coverage_af`, `angular_coverage_sm`; per model the position angle, intensity, radius, ellipticity with errors, an L2 norm (`l2_sersic`, `l2_de_vaucouleurs`, `l2_combined`) and a flag; `n_sersic` and `n_sersic_error` for the free Sersic; for bulge+disc `intensity_bulge_combined`, `radius_bulge_combined`, `intensity_disc_combined`, `radius_disc_combined`. (The doc list repeats `radius_bulge_combined_error` for the disc scale length error on p. 894; the data model has `radius_disc_combined_error`, p. 2138.)

**Galaxy flags** (p. 894):

| Value | Meaning | Parameters given |
|---|---|---|
| 0 | optimal, no problem | yes |
| 1 | good, but a neighbour enters the SM at < 2.3 arcsec, solution may be perturbed | yes |
| 2 | not converged, at domain bounds, or parameters smaller than errors | no |
| 3 | low S/N at the effective radius | no |

`qso_candidates` host columns (pp. 895 to 896): `intensity_quasar`, `intensity_hostgalaxy`, `radius_hostgalaxy`, `n_sersic`, `ellipticity_hostgalaxy`, `posangle_hostgalaxy` (all with `_error`), `host_galaxy_detected`, `l2_norm`, `host_galaxy_flag`.

**Quasar host flag** (p. 896):

| Value | Meaning | Host detected |
|---|---|---|
| 0 | reliable | yes |
| 1 | probably reliable; secondary source within 2.3 arcsec may perturb | yes |
| 2 | not reliable, low S/N at effective radius | no |
| 3 | not reliable, not converged, at bounds, or parameters smaller than errors | no |
| 4 | `host_galaxy_detected` False (set in post-processing, p. 891) | no |

`host_galaxy_detected` = False means either no host, or no convergence so presence cannot be judged.

### 13.7 What the statistics tables add (Tables 22.56 and 22.58)
From the null counts in the summary statistics (pp. 1503 to 1505; subtractions are mine):

| Table, column | Null | Non-null (my step) | Range | Mean |
|---|---|---|---|---|
| `galaxy_candidates` (8 120 093 rows), `flags_sersic` | 4 707 189 | 3 412 904 | 0 to 3 | 0.481 |
| `radius_sersic` [mas] | 5 265 982 | 2 854 111 | 60.8 to 58 800 | 2 170 |
| `n_sersic` | 5 265 982 | 2 854 111 | 0.648 to 10.8 | 4.17 (std 1.15) |
| `ellipticity_sersic` | 5 265 982 | 2 854 111 | 0.000294 to 0.945 | 0.274 |
| `radius_de_vaucouleurs` [mas] | 4 707 781 | 3 412 312 | 99 to 22 600 | 1 820 |
| `radius_bulge_combined` [mas] | 5 456 088 | 2 664 005 | 260 to 22 700 | 4 830 |
| `radius_disc_combined` [mas] | 5 456 088 | 2 664 005 | 30 to 1 500 | 128 |
| `n_transits_af` | 0 | all | 0 to 225 | 15.8 |
| `qso_candidates` (5 370 820 rows), `host_galaxy_flag` | 2 463 668 | 2 907 152 | 0 to 4 | 3.71 |
| `radius_hostgalaxy`, `n_sersic` and other host fits | 2 645 896 | 2 724 924 | `n_sersic` 0 to 9.56 | `n_sersic` 0.22 |
| `ellipticity_hostgalaxy` | 2 645 896 | 2 724 924 | 0.01 to 1 | 0.957 |

Reading: a non-null host column does not mean a host was measured. About 2.7 million rows carry host fields but the mean `ellipticity_hostgalaxy` is 0.957 and the mean flag 3.71, so nearly all are the "not detected" placeholders (zeros, ellipticity 1) of Section 13.5. Only up to 467 665 quasars were fitted at all. Always filter on `host_galaxy_detected` and `host_galaxy_flag` in (0, 1). The exact number with a detected host is not printed in the chapter; check with a count query.

Note also the bulge+disc fits: bulge radii (mean 4 830 mas) are larger than disc scale lengths (mean 128 mas). For a real bulge+disc galaxy the bulge is the compact part, so the "combined" model is often fitting something other than a classical bulge plus disc. This is my reading; the chapter does not comment on it.

---

## Chapter 14. The environment of quasars and search for gravitational lenses

### 14.1 Introduction
The GravLens chain looks for multiply imaged quasars around candidate quasars, in two steps (p. 897): (1) detect all sources around each target; (2) build and compare their BP/RP spectra to find similarity that would show they are images of one quasar.

Why redo the detection: some faint sources detected by Gaia are not published because of astrometric quality filters. GravLens does not aim for excellent astrometry, only to detect lens components, so it uses lower quality filters than the data release. Each input source keeps only one origin catalogue name in `grav_lens_input_list`, chosen at random.

| Step | Outputs |
|---|---|
| 1. Clustering: all detections within 7 arcsec, DBSCAN, at least 3 detections per component | `grav_lens_component`, `grav_lens_observation`, `grav_lens_outlier` |
| 2. Spectral analysis: mean BP/RP per component, published only when 2 to 6 components are found; compared by $\chi^2$ and Wasserstein distance | `grav_lens_combination`, `grav_lens_xp_mean_spectrum`, `grav_lens_redshift` |

### 14.2 Lists of sources
Input = published candidate-quasar catalogues, plus 400 published lenses (component A) and about 2000 central stars of planetary nebulae identified in DR3 "for alternative purposes" (p. 898). The 19 catalogues: Ducourant et al. 2026b; Assef C75; Assef R90; Chaussidon et al. 2023; Shu et al. 2019; Milliquas v6.4, v7.0, v7.1b, v7.4c, v7.5, v7.5b, v7.7, v7.7c, v8.0; Storey-Fisher et al. 2024; S. Klioner (private communication, 2022); Eltvedt et al. 2024; Wu and Shen 2023; Gonzalez-Santamaria et al. 2021. (`catalogue_id` 1 to 19 in Table 22.62.)

### 14.3 Search of the surroundings
**Clustering** (p. 899): all transits within 7 arcsec of the quasar position, clustered with DBSCAN into components. The Gaia releases are not complete at small separations because of severe pre-publication filtering, so GravLens aims at completeness, accepting that some components are artefacts (bright sources split into several fake sources).

> [!math]- DBSCAN in two lines (my step)
> A point is a core point if at least `minPts` points lie within distance $\varepsilon$; clusters are the connected sets of core points plus their neighbours; the rest are noise. Here noise points become `grav_lens_outlier` rows, clusters with at least 3 detections become components. Neither $\varepsilon$ nor `minPts` beyond "at least 3 detections" is given in the chapter (check Galluccio et al.). DBSCAN needs no number of clusters in advance, which suits an unknown number of lensed images.

**Flags** (p. 899):

| Field | Bit | Raised when |
|---|---|---|
| `flag` (multiplet) | 0 | brightest minus faintest component > 5 mag |
| | 1 | outlier observations outnumber valid observations |
| `component_flag` | 0 | `ra_std` > 100 mas or `dec_std` > 100 mas |
| | 1 | `g_mag_std` > 0.4 mag |

In DR4, 4 424 988 of 4 550 480 multiplets (97.2%) have `flag` = 0, and 7 203 054 of 7 286 992 components (98.8%) have `component_flag` = 0.

Table 22.61 adds: component `g_mag` mean 20.2 (range 4.89 to 34.7; 111 399 nulls), `g_mag_std` mean 0.0961, `ra_std` mean 51 mas (max 389 mas), `n_components` per multiplet 1 to 32 with mean 3.54 (p. 1507). A `g_mag` of 34.7 is unphysical; treat extremes with care.

![gdr4 doc09 lens multi qso map](../../../assets/images/gdr4_doc09_lens_multi_qso_map.png)
*Fig. 22.95 of the DR4 documentation, p. 1621. Fraction of `qso_candidates` sources with `lens_num_components` > 1, in Galactic coordinates. Look at the higher fractions near the plane and bulge edges and around the Magellanic Clouds (white holes): most "multiple components" are field stars, not lensed images.*

`gaia_source` carries `lens_num_components`, the number of components found by GravLens around the source (data model; check page).

### 14.4 Spectral analysis
#### 14.4.1 Mean spectra
Input: partially calibrated epoch BP and RP spectra per transit of each component. They differ because of variability and because of the calibration unit (FoV, OBMT, CCD row, AC coordinate, gate, window class, AC rate, AL and AC centring errors), so they are normalised to a common unit and combined (p. 900):
$$\min_{\mathbf c, F}\ \chi^2 = \sum_{i=1}^{N}\left\| W_i\left(\mathbf f_i - A_i B_i\,\mathbf c\,F_i\right)\right\|^2 \quad\text{s.t.}\quad \sum_{i=1}^N F_i = N \quad (14.1)$$
$W_i = \mathrm{diag}(1/\sigma_i)$; $A_i$ the calibration matrix of epoch $i$ (discrete convolution for flux and LSF, Montegriffo et al. 2023); $B_i$ the basis matrix (63 cubic cardinal B-splines with knots $t = -3, -2, \dots, 63$); $\mathbf c$ the mean-spectrum coefficients; $F_i$ the relative flux of epoch $i$. The solver returns $\Sigma_c$ and $\sigma_{F_i}$.

> [!math]- Why the constraint $\sum F_i = N$ (from p. 900, worked out)
> The model depends on $\mathbf c$ and $F_i$ only through the product $\mathbf c F_i$. For any $\alpha \neq 0$, $(\alpha\mathbf c, F_i/\alpha)$ gives the same $\chi^2$: a scale degeneracy. Fixing the mean of $F_i$ to 1 removes it and gives $F_i$ the meaning "epoch flux relative to the mean". The free $F_i$ is what absorbs quasar variability, so the spectral shape is averaged while the time-variable normalisation is not forced to be constant. For a lens, the images vary with a time delay, so their $F_i$ series are shifted copies, which is what [[DPACP-221_Time_Delays_in_Lensed_Quasars]] exploits with G light curves.

**Rejected epochs** (p. 900): no data or calibration, or calibration fails; satellite event; truncation or multiple gate configuration; predicted position failed or outside the window.

**Outliers** (p. 901). Normalised residuals $\mathbf r_i = W_i(\mathbf f_i - A_iB_i\mathbf cF_i)$ (Eq. 14.2). Reject fluxes with $\lvert r_i\rvert > 5\sigma_r$,
$$\sigma_r = \frac{\mathrm{med}|r|}{\sqrt 2\,\mathrm{erf}^{-1}(1/2)} \approx 1.4826\,\mathrm{med}|r| \quad (14.3).$$
Fluxes outside pseudo-wavelength 0 to 60 are rejected because $A_i$ has values up to $10^7$ there. Whole epochs are rejected if $\lvert F_i - \mathrm{med}(F)\rvert > 10\sigma_F$, with $\sigma_F \approx 1.4826\,\mathrm{med}\lvert F - \mathrm{med}(F)\rvert$ (Eq. 14.4). The looser $10\sigma$ allows for large intrinsic quasar variability.

> [!math]- The 1.4826 factor (my step)
> If $r \sim \mathcal N(0, \sigma^2)$ then $\lvert r\rvert$ is half-normal with median $\sigma\sqrt 2\,\mathrm{erf}^{-1}(1/2)$. Since $\mathrm{erf}^{-1}(0.5) = 0.476936$, the median is $0.674490\,\sigma$, so $\sigma = \mathrm{med}\lvert r\rvert / 0.674490 = 1.4826\,\mathrm{med}\lvert r\rvert$. This is the MAD estimator: unaffected by up to half the points being outliers.

**S/N and integrated flux** (p. 901):
$$\mathrm{S/N} = \left(\frac{\|\mathbf c\|^2}{E[\|\epsilon\|^2]}\right)^{1/2} = \left(\frac{\|\mathbf c\|^2}{\mathrm{trace}(\Sigma_c)}\right)^{1/2},\ \epsilon \sim \mathcal N(0, \Sigma_c) \quad (14.5)$$
$$F_{xp} = \sum_i c_i,\qquad \sigma^2_{F_{xp}} = \sum_{i,j}[\Sigma_c]_{i,j} \quad (14.6)$$

> [!math]- Why the flux is the sum of coefficients (my step)
> Each cardinal B-spline integrates to 1 over pseudo-wavelength, so $\int \sum_i c_i B_i(x)\,dx = \sum_i c_i$. The sum is a linear map $\mathbf 1^T \mathbf c$, so its variance is $\mathbf 1^T \Sigma_c \mathbf 1 = \sum_{ij}[\Sigma_c]_{ij}$, including all covariances. And $E\|\epsilon\|^2 = \mathrm{trace}(\Sigma_c)$ for a zero-mean Gaussian vector.

#### 14.4.2 Comparison of spectra
All combinations of 2 to 6 components are tested, because a lens can be a subset of a multiplet (for example 4 images plus the lens galaxy or a star). Multiplets with 7 or more components are skipped as likely dense stellar fields (p. 901).

**Chi-square approach.** For $N$ coefficient sets $\mathbf c^{(i)}_{xp}$, find a mean shape $\mathbf m_{xp}$ and scalings $s^{(i)}_{xp}$ minimising (Eq. 14.7; rebuilt from the garbled extraction)
$$\chi^2_{xp} = \sum_{i=1}^N \left\| W^{(i)}_{xp}\left(\mathbf c^{(i)}_{xp} - \mathbf m_{xp}\,s^{(i)}_{xp}\right)\right\|^2 \quad\text{s.t.}\quad \|\mathbf m_{xp}\|^2 = 1,$$
with $W^{(i)}_{xp}$ the inverse Cholesky factor of $\Sigma^{(i)}_{xp}$, so $[\Sigma^{(i)}_{xp}]^{-1} = W^{(i)T}_{xp}W^{(i)}_{xp}$ (implementation: Gaia Collaboration et al. 2023b, Appendix C). BP and RP are fitted separately because absorption by the lens galaxy mostly affects BP, then combined:
$$\chi^2_\nu = \frac{\chi^2_{BP} + \chi^2_{RP}}{\nu_{BP} + \nu_{RP}} \quad (14.8),$$
$\chi^2_\nu \approx 1$ for similar spectra. Wilson and Hilferty (1931) cube-root transform (Eq. 14.9, rebuilt):
$$\mathrm{gof} = \sqrt{\frac{9\nu}{2}}\left(\sqrt[3]{\chi^2_\nu} + \frac{2}{9\nu} - 1\right),$$
approximately standard normal for large $\nu = \nu_{BP} + \nu_{RP}$, here $124 \le \nu \le 620$ when all covariances are full rank and all coefficients present (p. 902).

> [!math]- Where $124 \le \nu \le 620$ comes from (my step)
> Per band: data $63N$ coefficients. Parameters: $\mathbf m$ has 63 entries with one norm constraint, so 62 free, plus $N$ scalings. $\nu_{xp} = 63N - 62 - N = 62(N - 1)$. Both bands: $\nu = 124(N-1)$. For $N = 2$: 124; for $N = 6$: 620. This matches the printed range exactly, which confirms the reconstruction of Eq. 14.7 (63 coefficients, unit-norm mean, one scale per component).

> [!math]- Wilson-Hilferty in one step (my step)
> If $X \sim \chi^2_\nu$, then $(X/\nu)^{1/3}$ is approximately normal with mean $1 - 2/(9\nu)$ and variance $2/(9\nu)$. Standardising: $z = [(\chi^2_\nu)^{1/3} - (1 - 2/(9\nu))]/\sqrt{2/(9\nu)}$, which is Eq. 14.9. A gof near 0 means "as similar as noise allows"; large positive gof means different spectra.

**Wasserstein distance** (Kantorovich 1942). $f^{(i)}_{xp}(x)$ = linear interpolation of $\mathbf c^{(i)}_{xp} \in \mathbb R^K$ on $x = (0, \dots, K-1)/(K-1)$; $F^{(i)}_{xp}(z) = \int_0^z f^{(i)}_{xp}(x)\,dx$:
$$d^{(i,j)}_{xp} = \int_0^1\left|\frac{F^{(i)}_{xp}(z)}{F^{(i)}_{xp}(1)} - \frac{F^{(j)}_{xp}(z)}{F^{(j)}_{xp}(1)}\right|dz \quad (14.10).$$
$d \ll 1$ means similar SEDs. For a combination, the value is the maximum of $d$ over all pairs and both bands (p. 902). (The data model describes `wasserstein_distance` as "the minimal Wasserstein distance between any two pair of components", p. 2142: maximum in the text, minimal in the data model. Check which one is stored.)

> [!math]- Why normalised CDFs (my step)
> In 1D the 1-Wasserstein distance between two probability densities equals the $L^1$ distance between their CDFs. Dividing $F(z)$ by $F(1)$ turns each spectrum into a unit-area distribution, so overall brightness (different magnification of each image) drops out and only the shape compares. Values range from 0 (identical) up to 1 (all flux at opposite ends).

#### 14.4.3 Flags
Epoch fluxes: `bp_flux`, `rp_flux` $= F_{xp}F_i$ (Eq. 14.11), errors $= F_{xp}\sigma_{F_i}$ (Eq. 14.12), deliberately not propagating the error on $F_{xp}$, because the product of two correlated normals is not normal; the errors are those of the relative epoch fluxes (p. 902).

Epoch flags `bp_flag`, `rp_flag` (in `grav_lens_observation`): 0 nothing; 1 all samples masked; 2 negative integrated flux ($F_i < 0$); 4 more than 10% of samples rejected; 8 mean square error > 2 ($\|r_i\|^2/\mathrm{rank}(W_i) > 2$).

Mean-spectrum flags `bp_flags`, `rp_flags` (in `grav_lens_xp_mean_spectrum`) (p. 903):

| Bit value | Meaning |
|---|---|
| 1 | some epochs all masked |
| 2 | some epochs negative flux |
| 4 | some epochs > 10% rejected |
| 8 | some epochs MSE > 2 |
| 16 | $\chi^2/\nu > 2$ |
| 32 | noise level > 2 ($1.4826\,\mathrm{med}\lvert r\rvert > 2$) |
| 64 | $\nu = 0$ |
| 128 | > 10% of samples rejected in the fit |
| 256 | fewer than 5 epoch transits |
| 512 | S/N < 2 |
| 1024 | negative total flux $F_{xp} < 0$ |
| 2048 | internal calibration did not converge |

Comparison flag `flag` in `grav_lens_combination`: 0 nothing; 1 some spectra raised 1, 2, 4 or 8 (presumably good, minor attention); 2 some raised 16 to 1024 (potentially wrong); 4 some raised 2048 (high probability wrong); 8 chi-square did not converge (chi-square comparison wrong).

Table 22.60 (p. 1506): `n_components` 2 to 6 (mean 2.53); `flag` 0 to 3 (mean 0.0605); `gof` from −20.7 to 862 (mean 8.65, 12 113 null); `dof` from −13 to 620 (mean 188). A negative `dof` is not explained in the text; check before using those rows.

### 14.5 Data products
(p. 904)
- `grav_lens_input_list`: origin catalogue of each input quasar.
- `grav_lens_combination`: multiplet level, including the BP/RP comparison (`name`, `lens_source_id`, `flag`, `n_components`, `components`, `chi2r`, `dof`, `gof`, `wasserstein_distance`).
- `grav_lens_component`: component level, positions, fluxes and `gaia_source` cross-match (`n_obs`, `component_flag`, `ra`, `ra_std`, `dec`, `dec_std`, `g_flux`, `g_mag`, `g_mag_std`, `bp_flux`, `rp_flux`, `raw_g_flux`, `matched_source_id`, `matched_distance`, `hesiod_score_mean`, `hesiod_score_mode`, `hesiod_score_std`, `is_quasar`).
- `grav_lens_observation`: transit level (`transit_id`, `component_id`, `ra`, `dec` with errors, `g_flux`, `g_mag`, `bp_flux`, `bp_flag`, `rp_flux`, `rp_flag`, `epoch`).
- `grav_lens_outlier`: observations not associated with any component.
- `grav_lens_redshift`: QSOC redshifts of components with a valid `matched_source_id` (`redshift_qsoc` with limits, `redshiftalt_qsoc`, `zscore_qsoc`, `flags_qsoc`).
- `grav_lens_xp_mean_spectrum`: internally calibrated mean BP/RP spectrum of a component, continuous representation.

### 14.6 Redshifts and validation (chapters 16 and 19)
**QSOC on GravLens components** (p. 1284, p. 1289): against Milliquas v8 within 1 arcsec, 558 400 common sources, 76.7% with $\lvert\Delta z\rvert < 0.1$. Sources from `grav_lens_redshift` reach 77.3%, against 92.5% for QSOC-eligible `qso_candidates` sources (bit 7 of `source_selection_flags`, or `zscore_qsoc` > 0.5 and `redshift_qsoc_logprob` > 3). The two tables come from two separate QSOC runs, so common sources differ slightly (99% with relative error below $10^{-6}$).

`zscore_qsoc` separates stars from quasars in `grav_lens_redshift`: `zscore_qsoc` > 0.5 discards 64.8% of stars and keeps 93.7% of quasars. Of the stars that pass, 37.5% have predicted redshift in 0.4 to 0.6 or 0.9 to 1.1 (p. 1289).

![gdr4 doc09 gravlens zscore](../../../assets/images/gdr4_doc09_gravlens_zscore.png)
*Fig. 16.148 of the DR4 documentation, p. 1292. `zscore_qsoc` for `grav_lens_redshift` sources (grey), stars with parallax or proper motion above 5σ (blue) and Milliquas 8 quasars (red). Note the two spikes at 0 and 1: stars pile up at 0, quasars at 1, so a cut at 0.5 does most of the work. Most GravLens components are stars.*

**Validation** (pp. 1405 to 1406): `grav_lens_component` positions and photometry were compared with `all_source_astrometry` and `all_source_photometry` (via `matched_source_id` or an independent positional cross-match). `grav_lens_combination` was checked by visually inspecting multiplet spectra against the test statistics. In `grav_lens_observation`, some lens candidates whose seed has a high proper motion turned out to be one moving star: the observations of all components follow the seed's predicted path. Mean spectra were checked against `xp_continuous_mean_spectrum` of their matched sources.

**Galaxy and QSO candidates** (p. 1404): purity and completeness via density maps and parallax and proper motion histograms (should be near zero); derived quantities via 1D histograms in TopCat and HEALPix level 6 comparisons of colours and redshifts with GOG simulations in $G$ bins between 17 and 20.

### 14.7 Related science: lensed quasar time delays
GravLens finds candidates; DPACP-221 uses DR4 epoch photometry of confirmed lenses to measure time delays (see [[DPACP-221_Time_Delays_in_Lensed_Quasars]] and [[Time-delay cosmography with Gaia DR4 lensed quasar light curves, spline shifting and GPR cross-correlation]]).

![gdr4 p221 sample properties](../../../assets/images/gdr4_p221_sample_properties.png)
*Fig. 1 of DPACP-221, p. 5. Properties of the 576 Gaia DR4 images (404 pairs) of 256 confirmed lensed quasars: separations (left), mean $G$ (middle), and colour-colour diagram (right). Note the separations: many pairs are close to or below 2 arcsec, where the main catalogue is least complete.*

![gdr4 p221 delay vs literature](../../../assets/images/gdr4_p221_delay_vs_literature.png)
*Fig. 2 of DPACP-221, p. 7. DPACP-221 time delays versus the latest literature values, in an inverse hyperbolic sine representation (which shows positive and negative delays on one axis). Points follow the one-to-one line.*

![gdr4 p221 desj0340 delay](../../../assets/images/gdr4_p221_desj0340_delay.png)
*Fig. 4 of DPACP-221, p. 8. Time delay for DESJ0340−2545, no microlensing correction: spline-shifted light curves (left) and GPR, DCF and FR/RSS estimates (right). Shows what a Gaia-only lens light curve can deliver.*

---

## Comparison with DR3
- Morphology: the DR3 method is Ducourant et al. (2023); in DR4 the galaxy input list uses the same procedure, the quasar input list is larger (4.6 million from many catalogues), and the SM flux correction (13.3.1) was introduced because of an AF/SM difference seen in DR3 (p. 886). The chapter says "substantial advancements" but does not tabulate the changes; check the DR4 morphology paper for a list.
- GravLens: the chapter does not compare with DR3. The `grav_lens_*` tables and `lens_num_components` are described as DR4 products; whether DR3 had equivalents is not stated here (check the DR3 documentation before claiming novelty).
- Redshifts for GravLens components come from a separate QSOC run (p. 1289).

## Using it
All untested; column names as printed in Chapters 13, 14 and 25.

Reliable quasar hosts:
```sql
-- untested
SELECT source_id, radius_hostgalaxy, n_sersic, ellipticity_hostgalaxy,
       posangle_hostgalaxy, intensity_quasar, intensity_hostgalaxy,
       n_transits_af, angular_coverage_af, host_galaxy_flag
FROM gaiadr4.qso_candidates
WHERE host_galaxy_detected = 'true'
  AND host_galaxy_flag IN (0, 1)
```

Galaxy Sersic fits with clean flags:
```sql
-- untested
SELECT source_id, radius_sersic, radius_sersic_error, n_sersic,
       ellipticity_sersic, posangle_sersic, l2_sersic
FROM gaiadr4.galaxy_candidates
WHERE flags_sersic = 0
```

Lens candidates with similar spectra and no warning:
```sql
-- untested
SELECT c.lens_source_id, c.name, c.n_components, c.chi2r, c.gof,
       c.wasserstein_distance, c.flag
FROM gaiadr4.grav_lens_combination AS c
WHERE c.flag = 0 AND c.dof > 0
ORDER BY c.wasserstein_distance ASC
```

Components of one multiplet, with stars removed by significant motion (Python, untested):
```python
# untested
from astroquery.gaia import Gaia
q = """
SELECT k.lens_source_id, k.component_id, k.ra, k.dec, k.g_mag, k.matched_source_id,
       k.component_flag, g.parallax_over_error, g.pmra, g.pmdec, g.pmra_error, g.pmdec_error
FROM gaiadr4.grav_lens_component AS k
LEFT JOIN gaiadr4.gaia_source AS g ON g.source_id = k.matched_source_id
WHERE k.lens_source_id = {lsid}
"""
t = Gaia.launch_job_async(q.format(lsid=1234567890)).get_results()  # placeholder id
# a component with significant parallax or proper motion (e.g. > 5 sigma, as in Fig. 16.148) is a star
```

Which of my targets have GravLens neighbours:
```sql
-- untested
SELECT source_id, lens_num_components, in_qso_candidates
FROM gaiadr4.gaia_source
WHERE source_id IN (/* targets */) AND lens_num_components > 1
```

## Caveats (collected)
- Selection: only windows with steep profiles were transmitted, so the morphology sample favours ellipticals and bulge-dominated or AGN galaxies (p. 882).
- Outer profiles are largely extrapolated from SM; radii much larger than the SM window (4.7 arcsec) are model extrapolations (p. 886).
- Host parameters are zero placeholders (with `ellipticity_hostgalaxy` = 1) when no host is detected; non-null is not enough (p. 891).
- Flag 1 (galaxy or host): a neighbour within 2.3 arcsec may perturb the solution.
- GravLens components may be artefacts (bright sources split), stars (most of them, Fig. 16.148), or one high-proper-motion star split along its path (19.15.4).
- No spectral comparison for multiplets with 7 or more components; mean spectra only published for 2 to 6 components.
- Epoch flux errors in GravLens are relative errors, not absolute (p. 902).
- `wasserstein_distance`: text says maximum over pairs, data model says minimal; `dof` can be negative in `grav_lens_combination` (Table 22.60). Both: check.
- `grav_lens_redshift` redshifts are less reliable (77.3% within 0.1) than QSOC-eligible `qso_candidates` (92.5%); use `zscore_qsoc` > 0.5.
- `grav_lens_input_list` keeps only one random origin catalogue per source.

## Thesis angle
- **Reference frame and parallax zero point.** A quasar with a detectable host or a close companion has a photocentre that can depend on scan direction. Gaia-CRF4 and the quasar-based parallax zero point (−46 µas from quasars, see [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]) rely on quasars being point-like. When I use quasars to check the zero point for my exoplanet host parallaxes, I can drop those with `host_galaxy_detected` true or `lens_num_components` > 1 and see whether the result moves. See [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]].
- **Close companions.** GravLens is the clearest example in DR4 of "the catalogue is incomplete at small separations because of quality filters" (p. 899). For exoplanet hosts, an unlisted faint companion within a few arcsec can bias astrometry and transit depths. The same logic (cluster epoch detections with loose cuts) appears in SEAPipe and the crowded-field pipeline ([[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]).
- **Background galaxies in faint samples.** Brown dwarf and planet-host samples near $G = 20$ can be contaminated by compact galaxies; `in_galaxy_candidates` and the morphology flags help remove them. Combine with base-rate thinking: [[Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars]].
- **Radon thinking for astrometric binaries.** The projection-slice argument (13.4.3) is the same geometry behind 1D AL astrometry: each transit constrains only one direction. This is why scan-angle coverage matters for orbit solutions too.

## Points to remember
- Gaia AF windows of faint sources are 1D strips (707 x 2121 mas); each transit samples the Radon transform of the source at one scan angle.
- Profiles need at least 20 transits and at least 80% AF angular coverage: 5 792 589 galaxies and 4 062 397 quasars pass.
- DR4 corrects SM fluxes down by about 2 to 3 e$^-$ s$^{-1}$ so that point sources have equal AF and SM flux.
- Galaxies: Sersic, de Vaucouleurs ($b_4 = 7.6697$) and bulge plus disc. Quasars: 32.65 mas exponential nucleus plus Sersic host.
- Quasar pre-selection flux(SM) < 1.07 flux(AF) + 10 leaves 467 665 for host fitting.
- Fitting: cross-entropy-like global search (10 000 sets, best 30, fewer than 500 iterations) then Newton on 10 Radon spaces (fewer than 20 iterations).
- Flags: galaxy 0 and 1 usable; quasar host 0 and 1 usable, 4 = not detected with zero placeholders.
- GravLens: 7 arcsec, DBSCAN, at least 3 detections; 4 550 480 multiplets, 7 286 992 components, 97.2% and 98.8% unflagged.
- Mean BP/RP per component: 63 B-splines, free relative flux per epoch, MAD-based 5σ and 10σ rejection.
- Similarity: $\chi^2_\nu$ with Wilson-Hilferty gof ($\nu = 124(N-1)$) plus Wasserstein distance between normalised cumulative coefficients; only 2 to 6 components.
- `zscore_qsoc` > 0.5 discards 64.8% of stars and keeps 93.7% of quasars among GravLens components.
- Most GravLens components are stars, artefacts or single moving stars; a candidate is not a lens.

## Questions to check yourself
1. Why is the Radon transform the natural description of Gaia windows of an extended source?
2. What do the AF and SM windows each constrain, and which part of the profile is extrapolated?
3. Why must angular coverage be high, and how is it defined?
4. Show that $b_4 = 7.6697$ follows from the $b_n$ approximation.
5. What does the quasar pre-selection cut test physically, and how many quasars survive?
6. What does `host_galaxy_flag` = 4 mean, and what values do the host columns then hold?
7. Why does GravLens redo detection rather than use the published source list?
8. Why does Eq. 14.1 need the constraint $\sum F_i = N$, and what does $F_i$ absorb?
9. Derive the range $124 \le \nu \le 620$.
10. Why are fluxes normalised by $F(1)$ in the Wasserstein distance?
11. How can you remove most stellar contaminants among GravLens components?
12. Name two ways a GravLens multiplet can be fake.

> [!example]- Answers
> 1. A 1D sample integrates the image along the AC direction, which is a line integral at the scan angle: one slice of the Radon transform per transit (p. 889).
> 2. AF: the core at high resolution; SM: the wings at low resolution; the outer profile is mostly extrapolated (p. 886).
> 3. Without many directions the 2D shape is unconstrained (missing Radon slices). Coverage = union area of all rotated windows over a circle with the window diagonal as diameter; cut at 80% with at least 20 transits (p. 886).
> 4. $1.9992 \times 4 - 0.3271 = 7.6697$, the de Vaucouleurs constant in Eq. 13.2 (p. 888).
> 5. Whether the longer SM window collects more flux than AF, i.e. extended light; 467 665 remain (p. 889).
> 6. No host detected; all fitted parameters are 0 except `ellipticity_hostgalaxy` = 1 (p. 891).
> 7. The releases are incomplete at small separations because of astrometric quality filters; GravLens needs completeness, not precise astrometry (p. 897, p. 899).
> 8. $\mathbf c$ and $F_i$ only appear as a product, so a scale is degenerate; $F_i$ absorbs quasar variability (p. 900).
> 9. Per band $63N - 62 - N = 62(N-1)$; two bands $124(N-1)$; $N = 2$ to 6 (p. 902).
> 10. To compare shapes independent of the different magnifications of the images (p. 902).
> 11. Cut `zscore_qsoc` > 0.5, and reject components whose matched source has significant parallax or proper motion (p. 1289).
> 12. A bright source split into fake components (p. 899); a high-proper-motion seed whose positions over time form several components (p. 1406); also unrelated field stars in dense regions.

## Linked References
- [[Gaia morphology of galaxies and quasar hosts from one-dimensional windows via a Radon-transform forward model]]
- [[Gaia GravLens search for multiply imaged quasars, DBSCAN components and BP-RP spectral similarity]]
- [[Integrated extragalactic tables in Gaia DR4, qso_candidates and galaxy_candidates and how to filter purer samples]]
- [[Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars]]
- [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]]
- [[Time-delay cosmography with Gaia DR4 lensed quasar light curves, spline shifting and GPR cross-correlation]]
- [[DPACP-221_Time_Delays_in_Lensed_Quasars]]
- [[12_Integrated_Extragalactic_Tables]]
- [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]
- [[Sersic profile]]
- [[Lensing time delays and H0]]
- [[Strong vs weak lensing]]
- [[Lens equation and Einstein radius]]
- [[Gaia_DR4_MOC]]
