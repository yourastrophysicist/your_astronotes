---
layout: "default"
title: "DPACP-284 Diffuse Light Imaging"
---
# DPACP-284 Diffuse Light Imaging

## Metadata
- **Authors:** D. L. Harrison, H. Canovas, S. T. Hodgkin, P. W. Burgess, F. De Angeli, D. W. Evans, P. J. Osborne, F. van Leeuwen, and N. A. Walton
- **Publication:** Astronomy & Astrophysics, Gaia DR4 special issue (dated October 8, 2026; status: proofs)
- **PDF:** DR4-DPACP-284-Diffuse_light_imaging.pdf
- **Reference index:** [[Gaia_DR4_MOC]]
- **Companion notes:** the parent pipeline is in [[DPACP-283_Source_Environment_Analysis]]; the documentation summary is in [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]; the zettel is [[Diffuse light residual images in Gaia DR4 for circumstellar discs and nearly-resolved binaries]].

> **Source check (2026-12-02, pass 2).** Read again pages 1 to 17 of DR4-DPACP-284-Diffuse_light_imaging.pdf (all sections, all 23 figure captions, Appendix A queries); Table B.1 header on p. 18 only. Also read the `residual_image` data model in the documentation (doc p. 2516). Column names use underscores as in the archive. Thesis remarks are my own.

## Executive summary
DR4 adds a product nobody planned when Gaia launched: PSF-subtracted, stacked **residual images** for roughly seven million sources brighter than about $G = 13$, the stars that get two-dimensional AF windows (p. 1, p. 2). The method is close to Reference Differential Imaging: the best-matched Gaia PSF is fitted and subtracted on every single transit, and the residual windows are realigned, derotated and drizzled into one image (p. 3). Coverage reaches a radius of about 1.3 arcsec; inside 0.5 arcsec the PSF FWHM is about 0.1 arcsec (p. 2). It is by far the largest all-sky survey of its kind.

| Quantity | Value | Page |
|---|---|---|
| Sources with residual images | roughly 7 million (≳7 million) | p. 2, p. 14 |
| Image size | 102 x 102 pixels | p. 4 |
| Pixel size (doc) | 30 mas | doc p. 2516 |
| Coverage radius | about 1.3 arcsec | p. 2 |
| PSF FWHM inside 0.5 arcsec | about 0.1 arcsec | p. 2 |
| Mean AF windows per source | 630 | p. 3 |
| Sources with $G > 13$ | about 1.6% | p. 3 |
| Recommended SNR threshold | > 15 | p. 6 |
| Visually confirmed diffuse light candidates | 373 | p. 1 |
| Red sources removed ($\nu_{\rm eff} < 1.24\ \mu$m$^{-1}$) | 201 276 (2.86%) | p. 9 |

Two science results: scattered light from discs and envelopes (373 high-confidence candidates), and nearly-resolved binaries that Gaia's NSS pipeline misses (11.3% overlap) (p. 11).

## 1. Introduction
Circumstellar environments (YSO envelopes, protoplanetary discs, debris discs, dusty shells of evolved stars) are far fainter than their stars in the optical. Small dust grains in the upper layers scatter and polarise the starlight, so polarimetry is the most successful imaging technique; total intensity needs ADI, RDI or SDI (p. 1). Resolved disc samples are now several hundred; for evolved stars far fewer (p. 2).

The binary motivation: an unmodelled companion distorts the single-source astrometric fit. RUWE flags excess noise but does not prove binarity. An NSS orbit needs curvature inside the 5.5 yr baseline, which excludes the widest nearly-resolved pairs. A residual image could show such a companion directly (p. 2). See [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]].

## 2. DiffuseLightPipe
DiffuseLightPipe inherits SEAPipe infrastructure, including input filtering and the processability criteria. A source not processed by SEAPipe is not processed here; the converse does not hold (p. 2).

**Data used.** Each sky position is observed 50 to 250 times over the 5 yr nominal mission, each transit giving up to nine AF windows. For $G \lesssim 13$, AF2 to AF9 windows are 18 AL x 12 AC pixels, about 1.1 arcsec AL by 2.1 arcsec AC on sky. Fainter sources get 1D windows (binned AC on board) (p. 3). The image size is set by the AC window size and by how well windows are centred.

**Colour.** PSF colour dependence is encoded by the effective wavenumber $\nu_{\rm eff}$, from BP/RP spectra, column `nu_eff` in `gaiadr4.all_source_photometry` (footnote 1, p. 3). It correlates with $G_{BP} - G_{RP}$ but there is no one-to-one mapping.

**Who has an image.** About 1.6% of sources have mean $G > 13$, mostly at the red end: the 2D/1D decision is made on board, so a large-amplitude variable crosses the threshold many times. The colour distribution says most are probably Miras. The few with $G \gtrsim 15$ probably received enough 2D calibration faint-star windows by chance (p. 3). The number of windows (mean 630) varies strongly with sky position; low counts at $G < 13$ can come from variability or from more windows being rejected in filtering.

### 2.1 SEAPipe overview (as seen from this paper)
SEAPipe must run on everything, cope with 1D data and be cheap. Its reconstruction (Harrison 2011) suppresses primary flux in the image outskirts and does not preserve flux, which is fine for finding companions (p. 3). In the image subtraction version of SEAPipe (not used in DR4) only most of the primary flux is removed, using the mean flux and positions from the 5-parameter astrometry, to avoid many negative samples that break the weighting. SEAPipe uses a fixed colour (the catalogue median) for all sources, an approximation given the chromatic PSF. It was the sensitivity of the image subtraction SEAPipe that inspired the diffuse light work.

### 2.2 Key differences of DiffuseLightPipe
Table 1 (p. 4):

| Feature | SEAPipe | DiffuseLightPipe |
|---|---|---|
| Primary goal | point-source companions, correct primary astrometry and photometry | detect diffuse emission |
| Input | 1D and 2D windows, plus SM; all sources with enough data | sources processed by SEAPipe, with enough 2D AF windows ($G \lesssim 13$), classified isolated point sources |
| Image processing | faststack with an exponential weighting scheme | Drizzle-like, inverse-variance weighting, outlier rejection |
| Central-source subtraction | not performed in DR4 | per-transit fit of position and flux with the PSF for the source $\nu_{\rm eff}$ |
| Image segregation | finds point sources | modified to find extended emission |
| Astrometric parameters | for all sources present | none |

Fitting position and flux per transit means no assumption on the primary's motion and no reliance on a valid 5-parameter fit (p. 4).

> [!math]- Per-transit PSF subtraction and drizzle stacking (my step, standard formulation)
> **Subtraction.** For transit $t$, window sample $(u_m, v_m)$ (AL, AC), fit flux $F_t$ and position $(u_t, v_t)$ of the primary with the PSF $P(\cdot\,; \nu_{\rm eff})$ of Rowell et al. (2026):
> $$(\hat F_t, \hat u_t, \hat v_t) = \arg\min \sum_m \frac{\left[s_{t,m} - b_{t,m} - F_t\,P(u_m - u_t, v_m - v_t; \nu_{\rm eff})\right]^2}{\sigma_{t,m}^2},$$
> and form the residual $r_{t,m} = s_{t,m} - b_{t,m} - \hat F_t P(u_m - \hat u_t, v_m - \hat v_t; \nu_{\rm eff})$.
>
> **Geometry.** Rotate each residual window by its scan angle $\theta_t$ into $(\Delta\alpha\ast, \Delta\delta)$ centred on $(\hat u_t, \hat v_t)$:
> $$\begin{pmatrix}\Delta\alpha*\\ \Delta\delta\end{pmatrix} = \begin{pmatrix}\sin\theta_t & \cos\theta_t\\ \cos\theta_t & -\sin\theta_t\end{pmatrix}\begin{pmatrix}u - \hat u_t\\ v - \hat v_t\end{pmatrix}$$
> (sign conventions depend on the definition of $\theta$; the paper only says "realigned, derotated").
>
> **Drizzle** (Fruchter and Hook 2002). Each input sample, a 59 x 177 mas rectangle, is dropped onto the 30 mas output grid. With $a_{t,m,k}$ the overlap area of sample $m$ with output pixel $k$, and inverse-variance weight $w_{t,m} = 1/\sigma_{t,m}^2$:
> $$I_k = \frac{\sum_{t,m} a_{t,m,k}\, w_{t,m}\, r_{t,m}/A_{t,m}}{\sum_{t,m} a_{t,m,k}\, w_{t,m}}, \qquad \sigma_{I_k}^2 = \frac{1}{\sum_{t,m} a_{t,m,k}\, w_{t,m}}\ \ \text{(if errors are independent)},$$
> with $A_{t,m}$ the sample area. Outliers are rejected before the sum. Unlike the SEAPipe weighting, nothing depends on the sample value, so flux is preserved. The independence assumption is one reason why reported errors can be too small (Sect. 3.1).

**Why companions exclude a source.** Primaries SEAPipe called extended cannot be PSF-subtracted sensibly. Primaries with companions were excluded pragmatically: the vanilla SEAPipe finds only small-$\Delta G$ companions, whose flux would hide diffuse light (shown by injecting companions into known diffuse light cases), and subtracting them needs their colour, which is unknown; a companion may also corrupt the primary's colour (p. 4).

**Showcase.** Known discs recovered at SNR ≥ 15:

![gdr4 p284 disks example](../../../assets/images/gdr4_p284_disks_example.png)
*Fig. 2 of DPACP-284, p. 5. Face-on protoplanetary disc RXJ1604.3-2130 (Gaia DR4 6243393817024157184; $G = 11.91$, $\nu_{\rm eff} = 1.41\ \mu$m$^{-1}$, top) and the ~40° inclined disc HD 34700 (Gaia DR4 3237512159786454272; $G = 9.05$, $\nu_{\rm eff} = 1.58$, bottom). Dashed circles at 0.5 and 1 arcsec. Compare with Pinilla et al. (2018) and Columba et al. (2024).*

![gdr4 p284 debris edgeon](../../../assets/images/gdr4_p284_debris_edgeon.png)
*Fig. 3 of DPACP-284, p. 5. Edge-on debris discs HD 129590 ($G = 9.19$), HD 146897 ($G = 8.99$) and HD 32297 ($G = 8.11$), SNR ≥ 15. Look at how the disc plane, about 1 arcsec long, is traced right through the inner 0.5 arcsec. Compare with Esposito et al. (2020).*

### 2.3 Residual image data model
Four 102 x 102 arrays in offsets of RA and Dec from the primary at (0,0) (p. 4):

| Array | Content |
|---|---|
| flux | e$^-$ s$^{-1}$ |
| flux error | e$^-$ s$^{-1}$ |
| samples | number of AF window samples contributing to the pixel |
| mask | segregation mask, 1 = pixel belongs to the largest structure |

Plus the primary position. Selection: `has_residual_image` (boolean) in `all_source_flags`. FITS only, through DataLink (p. 4). The documentation adds the WCS (doc p. 2516): `CTYPE = 'RA---TAN' 'DEC--TAN'`, `CRPIX = 51.5 51.5`, `CDELT = 8.333333333333334e-06` deg (that is 30 mas, my check: $8.3\overline{3} \times 10^{-6} \times 3.6 \times 10^{6} = 30$), ICRS with North up and East right in array terms, first index along declination. The table is not in TAP; it comes from the Massive Data service via DataLink, and is listed with known issues.

> Note the image is $102 \times 30$ mas = 3.06 arcsec on a side, so a 1.53 arcsec half width, larger than the about 1.3 arcsec radius that actually has data (my step).

## 3. Properties of the residual images
### 3.1 Image uncertainties and systematics
Method: since every image is centred on its primary, take the median of each pixel over many images. Assuming (a) most images contain no circumstellar signal and (b) real structures are randomly placed, real features average out and systematics remain (p. 5).

- Fig. 4: median images of 1000 sources within ±0.01 mag of $G = 9.5$ and $G = 11.5$ show positive and negative concentric rings. Same pattern at both magnitudes, larger amplitude at $G = 9.5$ (p. 6).
- The dependence is radial only, so they reduce to radial profiles normalised by the subtracted source flux, in a narrow colour bin $1.47 \le \nu_{\rm eff} \le 1.49\ \mu$m$^{-1}$ (about 6.5% of sources, one of the density peaks of Fig. 1).

![gdr4 p284 radial residuals](../../../assets/images/gdr4_p284_radial_residuals.png)
*Fig. 5 of DPACP-284, p. 6. Median residual over source flux versus radius. Top: by $G$ (colour bin fixed); ring amplitude shrinks slowly towards faint $G$, at the $10^{-6}$ level beyond 0.2 arcsec (inset). Bottom: by $\nu_{\rm eff}$ at $G \sim 9.5$; residuals rise steeply towards the centre for red sources, up to about $10^{-4}$. Black line: $\nu_{\rm eff} = 1.24\ \mu$m$^{-1}$, the later colour cut.*

Red-source residuals are attributed to limited knowledge of the PSF model for such colours (p. 6).

**Are the errors right?** Fig. 6 compares the median reported flux error with an error from robust statistics of the scatter of the median residual flux. Same shape with radius and $G$, but the scatter-based error is larger; the inset ratio is above 1 at all radii. Reported errors may be underestimated, so the paper only plots pixels with SNR > 15 (p. 6, p. 7).

### 3.2 Spatial resolution and sensitivity
Point sources were injected into window data before primary subtraction, a standard high-contrast imaging test (Vigan et al. 2015 and others) (p. 7).

- Fig. 7: equal-magnitude injected sources do not look alike. Pixels are about three times larger AC than AL. A source close enough to always fall inside the AF window at any scan angle is circular with FWHM about 0.1 arcsec. Further out it is only seen at some orientations, misses the fine AL sampling in some directions, and is elongated along the AC direction of those scans.
- At low ecliptic latitude two orthogonal scan directions dominate, so parts of the outer image may have no data; visible in the samples array (p. 8).

> [!math]- Why the "always covered" radius is about 0.5 arcsec (my step)
> The AF window is $18 \times 59 \approx 1.06$ arcsec AL and $12 \times 177 \approx 2.1$ arcsec AC. A point at radius $\rho$ and position angle $\phi$ relative to the scan direction has AL offset $\rho\cos\phi$ and AC offset $\rho\sin\phi$. It is inside the window for every orientation only if $\rho \le \min(0.53, 1.06)$ arcsec, the AL half width. Beyond that it falls out of the window whenever the scan direction lies near the line to it, so it is sampled only by scans nearly perpendicular to that line, which measure it with the coarse 177 mas AC pixels in that direction: hence elongation. Window centring errors shrink the always-covered radius a little. Out to the AC half width, about 1.05 arcsec, plus centring offsets, some scans still see the point, which with the scatter of centring gives the about 1.3 arcsec maximum radius.

**Test design.** 11 groups of 100 random primaries, $G = 7.75$ to 12.75 in 0.5 mag steps; injected at 21 contrasts from $\Delta G = 1.5$ in 0.5 mag steps. Success = recovered flux within 10% of the injected-only image (p. 8).

![gdr4 p284 recovery50](../../../assets/images/gdr4_p284_recovery50.png)
*Fig. 9 of DPACP-284, p. 7. $\Delta G$ at 50% recovery versus radius, one curve per primary magnitude group. All groups lie together: from $\Delta G \approx 6$ at 0.2 arcsec to $\Delta G \approx 8.5$ to 9.5 beyond 0.7 arcsec. The two faintest groups have no point at the largest radius.*

Conclusions (p. 8): recovery depends on contrast and separation, not on primary magnitude, so the limit is the subtraction of the primary. The missing outermost point for the two faintest groups comes from more precise on-board window centring there, which shrinks the image area.

Comparison with SEAPipe (my reading of the two papers): SEAPipe at $G \sim 14$ recovers to about $\Delta G \approx 4$ ([[DPACP-283_Source_Environment_Analysis]], Fig. 1); the residual images reach $\Delta G \approx 6$ at 0.2 arcsec, but with a different success criterion (flux within 10%), so the numbers are not strictly comparable.

## 4. Searching for residual images of interest
### 4.1 Searching for scattered light
Residual images contain more than diffuse light. With no central subtraction in SEAPipe DR4, companions at small separation and large $\Delta G$ were missed, so images contain bound and unbound point sources. Since the central source is held fixed during stacking, a moving companion appears as an arc (bound) or a line (unbound) (p. 8). Visual inspection of everything significant is therefore inefficient. Hence the segregation mask and a set of statistics, explored with UMAP, starting from known or suspected (infrared excess) cases and iterated (p. 9).

The statistics (all on pixels with SNR > 15; none are in the archive) (p. 9):

| Statistic | Definition | Purpose |
|---|---|---|
| bar fill-fraction | bar 0.1" high x 2.2" wide through the centre; fraction of observed pixels in the bar that are in the mask with SNR > 15; maximum over 32 rotations | size of extended emission, not biased against edge-on discs |
| flux concentration | sum of the 96 brightest masked SNR > 15 pixels over total masked SNR > 15 flux; = 1 if 96 or fewer such pixels | 1 for a point source, < 1 for spread flux |
| mask fraction | masked SNR > 15 pixels / observed pixels | |
| mask significant fraction | masked SNR > 15 pixels / all SNR > 15 pixels | |
| max_flux_radial_dist | maximum over 50 mas radial bins of total SNR > 15 flux | |
| max_flux_radial_dist_ratio | in that bin, SNR > 15 pixels / all pixels | |

> [!math]- The two main statistics in symbols (my notation)
> Let $M$ be the mask, $S = \{k : I_k/\sigma_k > 15\}$, $O$ the observed pixels, $B_j$ the bar at rotation $j = 1..32$.
> $$f_{\rm bar} = \max_{j} \frac{|B_j \cap M \cap S|}{|B_j \cap O|}, \qquad C = \frac{\sum_{k \in \text{top 96 of } M\cap S} I_k}{\sum_{k \in M \cap S} I_k}.$$
> 32 rotations are enough that every pixel within 1 arcsec lies in at least one bar (p. 9). Check: the bar half-height is 0.05 arcsec, so at radius 1 arcsec adjacent bars must be no more than about $2 \times 0.05/1$ rad = 0.1 rad = 5.7° apart; $180°/32 = 5.6°$ (my step, assuming the bar is symmetric so 180° covers the full turn). The 96 pixels: at 30 mas pixels, 96 pixels is a disc of radius $\sqrt{96/\pi} \times 30 \approx 166$ mas, comfortably containing the core of a 0.1 arcsec FWHM point source (my step).

**Colour cut.** To keep visual inspection manageable, sources with $\nu_{\rm eff} < 1.24\ \mu$m$^{-1}$ were removed: 201 276 sources, 2.86%. The cut is arbitrary: 17 visually confirmed candidates found earlier have $\nu_{\rm eff} < 1.24$, though all have $\nu_{\rm eff} \ge 1.20$ (p. 9).

![gdr4 p284 barfill fluxconc](../../../assets/images/gdr4_p284_barfill_fluxconc.png)
*Fig. 10 of DPACP-284, p. 8. Bar fill-fraction versus flux concentration, coloured by $\nu_{\rm eff}$ (top), RUWE (middle), and density with confirmed diffuse emission cases as red circles (bottom; red sources removed). Look at the two branches: the lower one is dominated by red sources (PSF systematics), the upper one, near flux concentration 0.8, by high RUWE (likely near-resolved binaries). Confirmed discs sit at low flux concentration and high fill-fraction.*

Selection counts: flux concentration < 1.0 and bar fill-fraction > 0.0 leave 13.67% of images; adding $\nu_{\rm eff} \ge 1.24$ leaves 11.92% (p. 9).

### 4.2 Systematics found
- **Red sources** have large residuals on average (Fig. 11, an example with $\nu_{\rm eff} = 1.15\ \mu$m$^{-1}$) (p. 9).
- **Early-mission ELSF.** Visual inspection found suspiciously similar structures in images of sources close together on the sky. They occur where 20 or more transits come from before OBMT revolution 1330, when the ELSF models are known to be degraded; high SNR cases only near the ecliptic poles, which the ecliptic pole scanning law (EPSL) observed heavily at the start. OBMT revolution 1330 corresponds to 2014-09-26T08:14:47.420725562 TCB. Reprocessing without early data removed the structure and revealed a faint companion (p. 10).

![gdr4 p284 early elsf example](../../../assets/images/gdr4_p284_early_elsf_example.png)
*Fig. 12 of DPACP-284, p. 10. Top: a residual image near the north ecliptic pole with spurious extended structure. Bottom: the same source rebuilt without data from before OBMT revolution 1330; only a compact companion remains.*

Fig. 13 (sky map of positions with more than 20 transits before revolution 1330) is embedded in [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]. Users can check a star's early transits with the Gaia Observation Forecast Tool (GOST) (p. 10).

## 5. Binaries
The high-RUWE branch suggested nearly-resolved binaries: companions close enough to perturb the single-source solution but not resolved as two Gaia sources (p. 10). Test: a classifier trained on residual-image statistics only, to separate orbit-confirmed binaries from astrometrically single stars. The aim is to demonstrate binary content, not to publish a catalogue.

**Positive labels.** WDS Sixth Catalog of Orbits (4 051 visual binaries). Gaia positions propagated back to J2000.0 with DR4 proper motions (17.5 yr to the 2017.5 epoch is not negligible). Within 3 arcsec (expected chance alignments ≪ 1), 1 552 systems match the sample of 838 713 sources (p. 10). Kept: orbit grades 1 to 4 and 8; predicted separation at 2017.5 of 0.03 to 0.3 arcsec; period > 10 yr (about twice the 2014.6 to 2020.1 baseline, so at most half an orbit and little smearing). Result: 664 systems, median $P = 46$ yr, interquartile range 22 to 112 yr, tail to several thousand years.

**NSS overlap.** Only 75 of 664 (11.3%) have any DR3 or DR4 NSS solution (DR3 two-body orbits; DR4 two-body, resolved pairs and multiple orbits; DR4 accelerations; DR4 non-linear and RV-trend spectroscopic). They were kept; they are more compact (median bar fill-fraction 0.28 against 0.40; mask fraction 0.044 against 0.080) and have shorter periods (p. 11).

**Negative labels.** From the same 838 713: RUWE < 1.2; `ipd_frac_multi_peak` = 0; `ipd_gof_harmonic_amplitude` < 0.5; no DR3 NSS, DR4 acceleration or SBX solution; DR3 to DR4 proper motion anomaly $\lvert\Delta\mu\rvert < 0.3$ mas yr$^{-1}$. 182 523 sources. No residual-image statistic used, so labels are independent of features (p. 11).

**Volume.** $d < 300$ pc from parallax with $\varpi/\sigma_\varpi > 5$; contains 91% of the orbit-confirmed binaries. 604 positives, 17 756 negatives, 117 050 sources to classify.

**Model.** Random forest on flux concentration, bar fill-fraction, max_flux_radial_dist_ratio, mask fraction, mask significant fraction, max_flux_radial_dist, and a recomputed DR4 equivalent of the DR3 BP/RP flux excess factor. Binaries sit in the high-RUWE branch and at max_flux_radial_dist_ratio ≈ 1 (Fig. 14) (p. 11).

> [!math]- What 0.03 to 0.3 arcsec and $P > 10$ yr mean physically (my step)
> Projected separation $a_\perp[\text{au}] = \rho[\text{arcsec}]\; d[\text{pc}]$. At $d = 100$ pc the window is 3 to 30 au; at 300 pc, 9 to 90 au. Kepler's third law $P^2 = a^3/M_{\rm tot}$ (yr, au, $M_\odot$) gives for $M_{\rm tot} = 1.5\,M_\odot$ and $a = 10$ au, $P = \sqrt{1000/1.5} \approx 26$ yr, consistent with the median 46 yr. Over 5.5 yr such an orbit covers a fraction $5.5/46 \approx 0.12$ of its period, too little curvature for an NSS orbit, which is why only 11.3% overlap.
>
> **Equal-mass binary offset.** Two identical stars give twice the flux: $\Delta M_G = -2.5\log_{10}2 = -0.753$ mag, the dashed sequence at $-0.75$ mag in Fig. 15. For a mass ratio $q < 1$ the offset is $-2.5\log_{10}(1 + L_2/L_1)$, between 0 and $-0.75$, so a population with a spread of $q$ gives a median between the two, here $-0.44$.

**Result.** The top 5% by score, 5 853 of 117 050, form a distinct binary sequence. Against a single-star track from the same volume: reference sample median $\Delta M_G = 0.00$ mag with 31% more than 0.4 mag below the track; ranked sample with RUWE in [1.4, 10) (2 840 of 5 853) median $\Delta M_G = -0.44$ mag with 53% more than 0.4 mag below. The distribution extends to and beyond the equal-mass sequence rather than peaking at $-0.75$, as expected for a spread in mass ratio (p. 11).

![gdr4 p284 binary cmd](../../../assets/images/gdr4_p284_binary_cmd.png)
*Fig. 15 of DPACP-284, p. 11. Single-star reference sample (17 756, greyscale) and the top 5% classified (red), $d < 300$ pc. Solid: Babusiaux et al. (2026) single-star dwarf sequence; dashed: shifted by $-0.75$ mag. The red points sit above the single-star track, towards the binary sequence.*

**Orbits in the images.** 227 well-determined WDS orbits fall in the top 5%; 65 have a residual image. Overlaying the orbit predicted from published elements over 2014.6 to 2020.1, the track follows the residual each time, as a loop matching a ring or a near-straight path between two peaks. No orbits were fitted to the images (p. 11).

![gdr4 p284 wds orbits](../../../assets/images/gdr4_p284_wds_orbits.png)
*Fig. 16 of DPACP-284, p. 12. Ten top-ranked sources with WDS orbits overlaid, colour from 2014.6 (purple) to 2020.1 (yellow); ticks at ±0.2 and ±0.4 arcsec. The residual follows the predicted orbital arc: orbital motion is recorded directly in the stack.*

Per-transit image analysis could recover orbits directly, including for unknown binaries; left for DR5 when the baseline roughly doubles (p. 11).

## 6. Complementary data
**Example 1: XP astrophysical parameters.** `gaiadr4.ap_xp.ew_espels_halpha` is the pseudo-equivalent width of H$\alpha$ from RP spectra, an accretion indicator. Unlike DR3 it is not model-subtracted; negative values mean emission (p. 12). The query below (subset1, 6 828 921 sources) subtracts the model. Subset2 adds bar fill-fraction > 0 and flux concentration < 1 (832 274 sources); subset3 is the 373 visual candidates (Figs. 21, 22).

**Example 2: infrared excess.** No DR4 to ALLWISE cross-match is provided (it exists for DR3), so DR4 sources are linked to DR3 via `gaiadr4.dr3_neighbourhood`, uploaded, and joined to 2MASS and ALLWISE (p. 13). Cuts: W1, W2 quality A; W3, W4 quality A or B; all WISE errors < 0.2 mag; W3, W4 confusion flag not an artefact. 72 820 sources remain. W3/W4 are prone to background and confusion; check each source. Four colour-colour criteria of Polnitzky et al. (2026) select 2 947 sources with circumstellar material. A SIMBAD query (astroquery) shows a mix dominated by "unknown" and emission line stars, plus long period variables, YSOs and T Tauri stars (Figs. 18 to 20).

## Using it
All untested; names exactly as printed in the paper.

From the paper (p. 12), H$\alpha$ and ages for residual-image sources:
```sql
-- untested, from p. 12
SELECT g_source.source_id,
  (ap_xp.ew_espels_halpha - ap_xp.ew_espels_halpha_model) AS ew_espels_halpha_model_sub,
  ap_xp.age_gspphot, ap_xp.age_flame, ap_xp.spectraltype_espels
FROM gaiadr4.gaia_source AS g_source
JOIN gaiadr4.all_source_flags AS as_flags USING (source_id)
JOIN gaiadr4.all_source_photometry AS as_phot USING (source_id)
JOIN gaiadr4.ap_xp AS ap_xp USING (source_id)
WHERE as_flags.has_residual_image = 'True'
  AND as_phot.nu_eff > 1.24
```

Which of my planet hosts have a residual image and a safe colour:
```sql
-- untested
SELECT f.source_id, f.has_residual_image, p.nu_eff
FROM gaiadr4.all_source_flags AS f
JOIN gaiadr4.all_source_photometry AS p USING (source_id)
WHERE f.source_id IN (/* host source_ids */)
```

Reference CMD from Appendix A (about one hour, full `gaia_source`):
```sql
-- untested, from p. 17
SELECT (phot_g_mean_mag - 5*log10(1000./parallax) + 5) AS abs_g, bp_rp
FROM gaiadr4.gaia_source
WHERE parallax_over_error > 10 AND ruwe < 1.25
  AND phot_g_mean_flux_over_error > 50
  AND phot_rp_mean_flux_over_error > 20
  AND phot_bp_mean_flux_over_error > 20
  AND ag < 1
```

Computing the statistics on a downloaded FITS file (my sketch, untested; the official code is the notebook at github.com/dlh40/GaiaDR4ResidualImages):
```python
# untested sketch; flux, err, nsamp, mask are the four 102x102 arrays
import numpy as np
snr = np.where(err > 0, flux / err, 0)
sel = (mask == 1) & (snr > 15)
vals = np.sort(flux[sel])[::-1]
flux_concentration = 1.0 if vals.size <= 96 else vals[:96].sum() / vals.sum()
yy, xx = np.indices(flux.shape) - 50.5            # pixel offsets, CRPIX = 51.5 (1-based)
x, y = xx * 0.030, yy * 0.030                       # arcsec, 30 mas pixels
best = 0.0
for th in np.arange(32) * np.pi / 32:
    along = x * np.cos(th) + y * np.sin(th)
    across = -x * np.sin(th) + y * np.cos(th)
    bar = (np.abs(along) <= 1.1) & (np.abs(across) <= 0.05) & (nsamp > 0)
    if bar.any():
        best = max(best, (bar & sel).sum() / bar.sum())
bar_fill_fraction = best
```

## Comparison with DR3
Residual images are new in DR4; the possibility was only demonstrated after DR3, during cycle 4 processing (p. 14). `ew_espels_halpha` in DR4 is not model-subtracted, unlike DR3 (p. 12). A DR4 to ALLWISE cross-match is not provided, whereas DR3 had one (p. 12).

## Caveats and known limitations
- **Underestimated errors.** Scatter-based errors exceed reported ones; use SNR > 15 (p. 6).
- **Concentric PSF rings** at the $10^{-6}$ of source flux level, larger for brighter stars (p. 6).
- **Red sources** ($\nu_{\rm eff} < 1.24\ \mu$m$^{-1}$) have strong central residuals from PSF model limits (p. 9).
- **Early-mission ELSF.** More than 20 transits before OBMT revolution 1330 (2014-09-26 TCB) can create fake structures, high SNR ones near the ecliptic poles; check with GOST (p. 10).
- **Further localised systematics cannot be excluded** (p. 14).
- **Point sources inside.** Images contain companions missed by SEAPipe; moving companions appear as arcs or lines (p. 8).
- **Selection.** Only isolated point sources per SEAPipe with enough 2D windows, so stars with known SEAPipe companions or extended classification have no image (p. 4).
- **Low ecliptic latitude** images may lack data away from the centre (p. 8).
- **Statistics not in the archive.** Developed after the data model freeze; compute them from FITS (p. 16).
- **Candidate list not exhaustive.** 3C 273 fails the criteria and is shown only at SNR ≥ 5 (p. 14).
- **Uncalibrated flux.** Fig. 16 pixel values are uncalibrated flux (p. 12).

## Thesis angle
- **Host vetting at $G < 13$.** For a bright astrometric planet host, check `has_residual_image`. If true, look at the image (SNR > 15). A compact offset peak or an arc at 0.03 to 0.3 arcsec is a stellar companion that could produce the astrometric signal; Fig. 16 shows such arcs follow real orbits.
- **What a missing image means.** No image may mean SEAPipe found a companion or an extended source; check `sea_env_flag` (see [[DPACP-283_Source_Environment_Analysis]]).
- **Contrast limit.** At 0.2 arcsec, 50% recovery at about $\Delta G = 6$; beyond 0.7 arcsec about 8.5 to 9.5 (Fig. 9). A planet is far below this; brown dwarfs and M dwarfs around nearby FGK hosts are the reachable companions.
- **The NSS gap.** 88.7% of the WDS sample has no NSS solution. Long-period companions that show up as residual-image arcs plus elevated RUWE are exactly the false positives an astrometric planet search must exclude, and the class DR5 per-transit analysis may solve.
- **Debris discs around planet hosts.** Edge-on discs are recovered directly; combining with ALLWISE excess (Sect. 6) gives a disc search around exoplanet hosts.
- **Open:** orbit fitting from per-transit residual images; better ELSF for red stars and early mission.

## Points to remember
- About seven million residual images, for 2D-window stars ($G \lesssim 13$) that SEAPipe classed as isolated point sources.
- Per-transit PSF fit with the source's $\nu_{\rm eff}$, then flux-preserving drizzle with inverse-variance weights.
- 102 x 102 pixels of 30 mas; arrays: flux, flux error, samples, mask; `has_residual_image` in `all_source_flags`; DataLink FITS only.
- Inside about 0.5 arcsec the PSF is round with FWHM about 0.1 arcsec; outside, elongated along AC.
- Reported errors are underestimated: use SNR > 15.
- Systematics: concentric rings, red sources ($\nu_{\rm eff} < 1.24$), early-mission ELSF before OBMT revolution 1330.
- Sensitivity depends on contrast and separation, not on primary magnitude.
- Bar fill-fraction and flux concentration separate discs, red-star artefacts and binaries; not in the archive.
- 373 visually confirmed diffuse light candidates.
- 664 WDS binaries at 0.03 to 0.3 arcsec, $P > 10$ yr; only 11.3% have an NSS solution.
- The top 5% of the binary classifier sits at median $\Delta M_G = -0.44$ mag above the single-star sequence.
- Orbital arcs predicted from WDS elements are visible in the residual images.

## Questions to check yourself
1. Why are residual images limited to $G \lesssim 13$, and why do 1.6% of them have $G > 13$?
2. Name three differences between DiffuseLightPipe and SEAPipe.
3. Why are sources with SEAPipe companions excluded?
4. How did the authors find that reported pixel errors are too small, and what threshold follows?
5. Why is the PSF round inside 0.5 arcsec and elongated outside?
6. What does Fig. 9 show about what limits detection?
7. Define bar fill-fraction and flux concentration. Which object types populate the two branches of Fig. 10?
8. What produces the fake structures near the ecliptic poles, and how can you check a star?
9. How were positive and negative labels chosen for the binary classifier, and why are they independent of the features?
10. Why does $\Delta M_G = -0.44$ rather than $-0.75$ make sense?
11. Which DR4 field gives H$\alpha$ activity, and how does it differ from DR3?
12. Where are the residual-image statistics, and why?

> [!example]- Answers
> 1. Only those stars get 2D AF windows. The 2D/1D decision is made on board, so large-amplitude variables (mostly Miras) with mean $G > 13$ cross the threshold often (p. 3).
> 2. Per-transit PSF subtraction with source colour; drizzle with inverse variance and outlier rejection instead of faststack; segregation tuned to extended emission; no astrometry (Table 1, p. 4).
> 3. Small-$\Delta G$ companions hide diffuse light, and subtracting them needs their unknown colour; a companion can spoil the primary's colour too (p. 4).
> 4. Median stacks over many images; the robust scatter of the median exceeds the median reported error. Plot only SNR > 15 (p. 6).
> 5. Inside, a point is in the AF window at every scan angle and gets fine AL sampling in all directions; outside, only some orientations see it, so the coarse AC pixel dominates one direction (p. 7).
> 6. 50% recovery depends on $\Delta G$ and separation, not on primary $G$: the primary subtraction is the limit (p. 8).
> 7. Max over 32 rotations of masked SNR > 15 pixels / observed pixels in a 0.1 x 2.2 arcsec bar; flux in the brightest 96 masked pixels over total masked flux. Lower branch: red sources; upper branch near 0.8: high RUWE, binaries (p. 9).
> 8. Degraded ELSF before OBMT revolution 1330, with many early EPSL transits near the poles. Check with GOST whether there are more than 20 transits before 2014-09-26 (p. 10).
> 9. Positives: WDS orbits, grade 1 to 4 or 8, 0.03 to 0.3 arcsec, $P > 10$ yr. Negatives: RUWE < 1.2, `ipd_frac_multi_peak` = 0, `ipd_gof_harmonic_amplitude` < 0.5, no NSS/acceleration/SBX, $\lvert\Delta\mu\rvert < 0.3$ mas yr$^{-1}$. Neither uses residual-image statistics (p. 11).
> 10. $-0.75$ is the equal-mass limit; a spread in mass ratio gives offsets between 0 and $-0.75$ (p. 11).
> 11. `ap_xp.ew_espels_halpha`; in DR4 it is not model-subtracted, so subtract `ew_espels_halpha_model` (p. 12).
> 12. Not in the archive; found after the data model freeze. Compute with the GitHub notebook (p. 16).

## Linked references
- [[Diffuse light residual images in Gaia DR4 for circumstellar discs and nearly-resolved binaries]]
- [[SEAPipe source environment analysis, selection function, and secondary error caveats]]
- [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]
- [[DPACP-283_Source_Environment_Analysis]]
- [[DPACP-204_Crowded_Field_Image_Analysis]]
- [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]
- [[Gaia_DR4_MOC]]
