---
layout: "default"
title: "01_Introduction_to_Gaia_DR4"
---
# 01_Introduction_to_Gaia_DR4

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Executive Summary, Data Release Overview, and Part I, Chapter 1.
Reference index [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read: executive summary and data release overview (doc pp. 2-9, including Table 1 of DataLink products), and Chapter 1 in full: sections 1.1.1 to 1.1.5 (pp. 92-121), 1.2.1 to 1.2.3 (pp. 121-125), and 1.3.1 to 1.3.6 (pp. 125-164). The `source_id` and DR3 neighbourhood summaries draw on the datamodel (p. 1646) and Chapter 21 (pp. 1425-1426). Page numbers in links are PDF pages; printed page number equals PDF page minus 8. Every number comes from the PDF; comparisons with DR3 not printed in Chapter 1 are marked "(context)".

## Why this matters
Chapter 1 defines the physical instrument, the observing baseline, the scanning geometry, the on-board data selection, and the spacecraft/detector health history that underlie every single table in Gaia DR4. For an astrometry or exoplanet thesis, these details are not background trivia: the scanning law sets the number of transits and position-angle coverage of your host star, the TDI gates and window classes explain why bright stars ($G< 13$) behave differently from faint stars, the mid-mission VPU changes alter the faint-end selection function, and the BAM/thermal history explains the residual parallax zero point. Chapter 1 also introduces the structural shift of DR4: `gaia_source` is now consolidated across multiple pipelines, and all underlying epoch observations are public via DataLink.

## 1. Executive summary and data release overview (pp. 2-9)

- **Observing baseline:** Gaia DR4 covers the nominal five-year mission (25 July 2014 to 16 July 2019) plus the first six months of the extended mission, up to 20 January 2020, for a total of 66 months of science data (doc p. 3).
- **Completeness of products:** DR4 is "the release corresponding to the nominal five year mission and the first release to contain all data products that were originally foreseen" (doc p. 2).
- **Full source list:** Unlike earlier releases that filtered out unreliable sources before publication, DR4 publishes products for all processed sources, about 2.8 billion, and flags rather than drops questionable entries in the `all_source_*` tables (doc p. 3).
- **Total volume:** Approximately 426 TB across all archive tables and DataLink products (doc p. 3).
- **Reference epoch:** J2017.5 = JD 2457 936.875 (TCB) = 2017 July 2, 09:00:00 (TCB) (doc p. 4). DR3 used J2016.0 (context).

### 1.1 Main catalogue tables and consolidation
DR4 separates a curated, multi-pipeline primary table from homogeneous per-pipeline tables covering the full 2.8 billion source list (doc p. 3). See [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]] and [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]].

| Table | Scope and content (doc p. 3) |
|---|---|
| `gaia_source` | High-quality subset of about 2 billion sources with both good astrometry and good photometry; 85 million with a valid radial velocity; basic astrophysical parameters for about 1 billion; classifications for 1.6 billion. Parameters are consolidated across pipelines so the best-suited model (e.g., binary orbit instead of single star) is shown. |
| `all_source_astrometry` | Astrometric results for all 2.8 billion processed sources, mostly from the core astrometric pipeline (AGIS). |
| `all_source_photometry` | Photometric results for all sources from the core photometry pipeline (PhotPipe) only. |
| `all_source_rvs` | Spectroscopic results for all sources from the core RVS pipeline only. |
| `all_source_flags` | Selection of flags per source, including booleans indicating which DataLink products are available. |

### 1.2 Epoch data and DataLink products
For the first time, DR4 publishes the individual observations underlying every catalogue entry: epoch astrometry, epoch photometry, epoch radial velocities, epoch BP/RP spectra, epoch RVS spectra, and epoch images (CCD samples) (doc p. 3). Because of their size and array structure, these products are served through the IVOA DataLink protocol rather than plain TAP tables (doc p. 6). See [[Gaia ESA Archive access in DR4, TAP and ADQL for tables, DataLink for epoch products and bulk Parquet download]] and [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]].

Table 1 of the overview (doc p. 9) lists all 21 DataLink products:

| Group | DataLink product names |
|---|---|
| Time series astrometry | `epoch_astrometry`, `bright_source_epoch_astrometry`, `crowded_field_epoch_astrometry` |
| Time series images | `epoch_image`, `crowded_field_image` |
| Time series photometry | `epoch_photometry`, `epoch_photometry_ccd`, `crowded_field_epoch_photometry` |
| RV time series | `rvs_epoch_parameters_single`, `rvs_epoch_parameters_double` |
| Spectra | `xp_epoch_spectrum`, `sso_xp_epoch_spectrum`, `rvs_epoch_spectrum`, `rvs_mean_spectrum`, `xp_continuous_mean_spectrum`, `grav_lens_xp_mean_spectrum` |
| Processing flags | `xp_epoch_crowding`, `nss_epoch_flags`, `vari_epoch_flags` |
| Other | `mcmc_samples_gsp_phot`, `residual_image` |

### 1.3 Headline science content
- **Non-single stars and exoplanets:** NSS solutions span "from stars with substellar or exoplanet companions, to stars orbiting massive dark companions such as neutron stars or black holes"; transiting exoplanet candidates are also extracted from photometric light curves (doc p. 4).
- **Parallax systematics:** Parallaxes still carry a zero-point bias; a zero-point model by Lindegren et al. (2026) is provided (doc p. 4) and stored in the archive as `tentative_parallax_bias` (see [[15_Datamodel_Key_Tables]]).
- **Variability:** 27 million stars classified into 36 variability types, out of some 281 million stars identified as variable in the general variability detection step (doc p. 5).
- **Astrophysical parameters:** Basic APs for about 1 billion sources, plus chemical abundances for 20 species (doc p. 5).
- **Diffuse light:** Stacked 2D epoch images reveal diffuse light around 7 million bright sources ($G < 13$) (doc p. 5).
- **Auxiliary and simulated tables:** DR4 includes the commanded scanning law (`commanded_scan_law`) and simulated catalogues (`gum_qso`, `gum_mw`, `gum_galaxy`, `gaia_source_simulation`) for selection-function and validation work (doc p. 6).

## 2. The Gaia mission: history and science case (1.1.1-1.1.2)
Hipparcos (1989 to 1993) proved space-based global astrometry. Gaia was proposed in 1993 by Perryman and Lindegren originally as an interferometer before evolving into a dual-telescope direct-imaging mission (doc p. 93). It surveys roughly 1% of the Milky Way's stellar population, nearly 2000 million stars, measuring positions, parallaxes, proper motions, multi-band photometry, and radial velocities (doc p. 94).

For exoplanet science, the documentation highlights that Gaia delivers "an unbiased, volume-limited sample of Jupiter-mass planets in multi-year orbits", "for the first time exemplified in Gaia DR4", and that astrometry measures "actual masses (rather than lower limits)" because it breaks the $\sin i$ inclination degeneracy (doc p. 95). See [[Astrometric exoplanet detection and Gaia astrometry]] and [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]].

## 3. The spacecraft and instruments (1.1.3)

### 3.1 Telescopes and optical layout (1.1.3.3)
Gaia carries two nominally identical off-axis Korsch three-mirror anastigmats (TMAs, concave-convex-concave) sharing a single focal plane (doc p. 97). Their lines of sight are separated by the basic angle $\Gamma = 106.5^\circ$. A beam combiner at the exit pupil merges the two optical paths and two flat folding mirrors direct the combined beam onto the focal plane (10 mirrors in total). Five-degree-of-freedom mechanisms on both secondary mirrors (M2) allow in-flight refocusing and alignment (everything except rotation about the optical axis) (p. 97, p. 107).

| Instrument parameter | Value | Doc page |
|---|---|---|
| Basic angle $\Gamma$ | $106.5^\circ$ | 97 |
| Primary mirror (entrance pupil) | $1.45 \times 0.50\ \mathrm{m}^2$ | 97 |
| Focal length | 35 m | 97 |
| Plate scale (AL $\times$ AC) | $58.9 \times 176.8\ \mathrm{mas\ pixel}^{-1}$ | 97 |
| Field of view per telescope | $1.8^\circ \times 0.7^\circ$ | 97 |
| Wavelength range ($G$ band) | 330 to 1050 nm | 97, 109 |
| Total CCDs in focal plane | 106 (14 SM, 62 AF, 14 BP/RP, 12 RVS, 2 BAM, 2 WFS) | 98 |
| CCD geometry | 4500 TDI lines (AL, 45.00 mm) $\times$ 1966 columns (AC, 58.98 mm) | 99, 104 |
| Pixel physical size | $10\ \mu\mathrm{m}$ (AL) $\times$ $30\ \mu\mathrm{m}$ (AC) | 104 |
| TDI line period | 0.9828 ms (on-board time) | 105 |
| BP passband and dispersion | 330 to 680 nm; 3 to 27 nm pixel$^{-1}$ | 109 |
| RP passband and dispersion | 630 to 1050 nm; 7 to 15 nm pixel$^{-1}$ | 109 |
| RVS passband and resolving power | 845 to 872 nm (Ca II triplet); $R \approx 11\,700$ | 98, 110 |

### 3.2 Focal-plane assembly and CCD architecture (1.1.3.4, 1.1.3.10-1.1.3.12)
Because Gaia spins continuously, all 106 CCDs run in time-delayed integration (TDI) mode: charge is clocked along the scan direction at the rate stars cross the focal plane (doc p. 97). Astrometry is fundamentally a 1D along-scan (AL) timing measurement of the line-spread function (LSF); for faint stars, across-scan (AC) pixels are binned on-chip to cut readout noise and telemetry volume (p. 98). See [[Gaia measures along-scan transit times, why only the one-dimensional AL coordinate carries the astrometry]].

![gdr4 doc01 focal plane](../../../assets/images/gdr4_doc01_focal_plane.png)
*Fig. 1.2 of the DR4 documentation, p. 99. The focal plane has 17 strips and 7 rows. Stars cross from left to right: sky mappers SM1/SM2 (one per FoV), nine astrometric strips AF1-AF9 (AF9 is missing on row 4 where WFS2 sits, causing a null tenth element in row-4 epoch astrometry arrays), BP, RP, and RVS (4 rows, 3 strips).*

![gdr4 doc01 ccd layout](../../../assets/images/gdr4_doc01_ccd_layout.png)
*Fig. 1.4 of the DR4 documentation, p. 104. Single Gaia CCD layout: 4500 TDI lines AL by 1966 columns AC, with the charge-injection structure on the left, 12 TDI blocking gates (vertical green lines), 9x2 stitch-block boundaries, summing well, and serial readout register (1982 pixels including 14 prescan and 1 postscan) on the right. Each pixel has a supplementary buried channel (SBC) inside the main buried channel to reduce CTI for faint signals.*

### 3.3 On-board video processing, window classes, and TDI gates (1.1.3.5)
Seven video-processing units (VPUs), one per CCD row, run the video-processing algorithms (VPAs) that handle autonomous detection, confirmation, windowing, conflict resolution, binning, and packetisation (doc p. 99).

1. **Object detection (1.1.3.5.1):** SM1 and SM2 are read full-frame with $2\times 2$ on-chip binning. Local flux maxima in a $3\times 3$ sample working window (after subtracting a background estimate taken as the 5th-ranked value of the surrounding 16-sample ring) pass AL and AC spatial-frequency filters to reject prompt-particle events (PPEs, too sharp) and bright-star PSF ripples (too smooth) (pp. 99-101). At most 5 objects per TDI line per FoV are kept (sorted brightest first). A small random fraction of faint stars (Table 1.1, p. 100, 0.02% to 0.36% depending on $G$) are upgraded to **calibration faint stars (CFSs)** with full 2D class-0 windows for PSF and CCD-cosmetic calibration. Empty-sky **virtual objects (VOs)** are injected for bias and background calibration.
2. **Detection confirmation (1.1.3.5.2):** AF1 confirms each SM detection at the predicted time and position, rejecting cosmic rays and allocating AF2-AF9 windows by magnitude priority (p. 100).
3. **On-board magnitude estimation (1.1.3.5.3):** For unsaturated SM detections, the on-board integer magnitude `g_mag` is $\lfloor -263 + 69.5 \ln(\mathrm{flux}) \rceil$, mapped to $G_{\mathrm{VPU}} = 21 - \mathrm{g\_mag}/64$ on 10 bits (5.016 to 21.0 mag, precision a few tenths of a mag) (p. 101). For $G>13$, AF1 refines it via the weighted flux $(128\cdot \mathrm{sm\_flux} + 83\cdot \mathrm{af1\_flux})/256$, where $83/128$ reflects the $2900/4494$ TDI-line integration ratio of SM to AF1 (p. 102). Saturated stars ($G_{\mathrm{VPU}}< 13$) use a saturated-area look-up table (~1 mag precision).
4. **Window classes and macro-samples (1.1.3.5.5-1.1.3.5.6):** Windows are assigned by sampling class (`g_class`), shown in Table 1.2 (p. 101) and Fig. 1.3 (p. 102). To save VPU CPU, BP/RP windows are phased in 15 macro-samples of 4 AL pixels each, and RVS windows in 12 macro-samples of 108 AL pixels each (1296 AL pixels total after April 2015, up from 1260) (p. 103, p. 105).

| Instrument | Sampling class | `g_class` | Mag range | Window (AL $\times$ AC samples) | Sample size (AL $\times$ AC pixels) |
|---|---|---|---|---|---|
| SM | 0A / 0B | 0 / 1 | 5.0-11.5 / 11.5-13.0 | $40 \times 6$ | $2 \times 2$ |
| SM | 1 / 2 | 2 / 3 | 13.0-16.0 / 16.0-21.0 | $20 \times 3$ | $4 \times 4$ |
| AF1 | 0A / 0B | 0 / 1 | 5.0-11.5 / 11.5-13.0 | $18 \times 6$ | $1 \times 2$ |
| AF1 | 1 / 2 | 2 / 3 | 13.0-16.0 / 16.0-21.0 | $12 \times 1$ / $6 \times 1$ | $1 \times 12$ |
| AF2-9 | 0A / 0B | 0 / 1 | 5.0-11.5 / 11.5-13.0 | $18 \times 12$ | $1 \times 1$ |
| AF2-9 | 1 / 2 | 2 / 3 | 13.0-16.0 / 16.0-21.0 | $18 \times 1$ / $12 \times 1$ | $1 \times 12$ |
| BP/RP | 0A | 0 | 5.0-11.5 | $60 \times 12$ | $1 \times 1$ |
| BP/RP | 0B / 1 / 2 | 1 / 2 / 3 | 11.5-21.0 | $60 \times 1$ | $1 \times 12$ |
| RVS | 0 | N/A | $G_{\mathrm{RVS}} < 7.0$ | $1296 \times 10$ | $1 \times 1$ |
| RVS | 1 | N/A | $7.0 \le G_{\mathrm{RVS}} \le 21.0$ | $1296 \times 1$ | $1 \times 10$ |

![gdr4 doc01 window classes](../../../assets/images/gdr4_doc01_window_classes.png)
*Fig. 1.3 of the DR4 documentation, p. 102. Sampling (window) classes across SM, AF1, AF2-9, BP/RP, and RVS. Notice the sharp 2D-to-1D transitions at $G=13$ for AF, $G=11.5$ for BP/RP, and $G_{\mathrm{RVS}}=7$ for RVS, which drive discontinuities in astrometric and photometric calibration.*

5. **TDI gates (Table 1.3, p. 105):** Twelve blocking gates shorten the effective exposure time for bright stars by blocking charge from earlier TDI lines. SM runs permanently on gate $g=12$ (2900 active TDI lines); RVS uses no gates and no charge injection; AF uses gates 0, 4, 5, 7, 8, 9, 10, 11, 12; BP/RP uses gates 0, 7, 9, 11, 12. Ungated ($g=0$) exposure is 4494 TDI lines ($\approx 4.42$ s); the shortest active AF gate ($g=4$) is 16 TDI lines ($\approx 15.7$ ms). Note that TDI lines 1, 2, 5, 6, 9, and 10 are permanently masked by an opaque shield.
6. **SIF, bright stars, and crowded fields (1.1.3.5.4, 1.1.3.5.7-1.1.3.5.8):** The Service-Interface Function (SIF) snapshots raw VPU memory non-invasively to downlink full-frame SM images or post-scan serial-CTI pixels (pp. 105-106). Very bright stars ($G \lesssim 2\text{-}3$, VBS) fail normal SM detection and are observed via SM SIF images, augmented from 11 November 2017 (OBMT 5897.0 rev) by timed virtual objects ("VO Sync") for the 50 brightest stars ($G < 1.75$) (p. 103, p. 131). Nominal crowding limits are a few $10^5\ \mathrm{obj\ deg}^{-2}$ for AF/XP and $\sim 35\,000\ \mathrm{obj\ deg}^{-2}$ for RVS; nine dense fields receive dedicated SM SIF imaging (Table 1.4, p. 106):

| Crowded field | Start date | Area [deg$^2$] | `crowded_field_source.region_name` |
|---|---|---|---|
| $\omega$ Cen (NGC 5139) | 01-01-2015 | 1.8 | `NGC5139` |
| Baade's bulge window | 01-01-2015 | 1.0 | `BAADE_S_WINDOW` |
| Sgr I bulge window | 01-07-2016 | 1.1 | `SGR_I` |
| Small Magellanic Cloud | 01-07-2016 | 1.6 | `SMC` |
| Large Magellanic Cloud | 01-07-2016 | 2.2 | `LMC` |
| M22 (NGC 6656) | 01-07-2016 | 0.8 | `NGC6656` |
| M4 (NGC 6121) | 01-07-2016 | 1.0 | `NGC6121` |
| 47 Tuc (NGC 104) | 01-07-2016 | 1.7 | `NGC104` |
| NGC 4372 | 01-07-2016 | 1.1 | `NGC4372` |

### 3.4 PDHU, atomic clock, WFS, BAM, and telemetry packets (1.1.3.6-1.1.3.15)
- **PDHU (1.1.3.6):** Stores star packets in up to 256 prioritised files (File IDs). During Galactic-plane scans (GPSs), storage fills up and low-priority (faint-star) packets are deleted on board (p. 106).

![gdr4 doc01 data rate](../../../assets/images/gdr4_doc01_data_rate.png)
*Fig. 1.5 of the DR4 documentation, p. 107. Daily science data rate (compressed by ~2.5x) over the DR4 baseline: acquired (green), transmitted (blue), and deleted on board (red). Every red spike aligns with a Galactic-plane scan.*

- **CDU / atomic clock (1.1.3.7):** A rubidium atomic frequency standard (RAFS) clocks all CCDs and timestamps science data in free-running On-Board Time (OBT), stable to a few ns over a 6 h revolution (p. 107).
- **WFS (1.1.3.8):** Two Shack-Hartmann wave-front sensors ($3 \times 9$ micro-lens arrays) monitor optical quality on bright stars to guide M2 refocusing (pp. 107-108).
- **BAM (1.1.3.9):** A laser interferometer (850 nm, inside the RVS bandpass) injects two collimated beams into each primary mirror, producing two fringe patterns on a dedicated BAM CCD (p. 108, p. 132). Relative fringe shifts track basic-angle variations $\delta\Gamma$ at the $\mu$as level every $\le 15$ min, stored in `bam_observation`. Slow variations ($f < 1/(2 P_{\mathrm{rot}})$) self-calibrate in AGIS; fast random variations average out; intermediate-frequency variations locked to the 6 h spin phase are fundamentally degenerate with the global parallax zero point and require BAM metrology (p. 108). See [[Basic Angle variations in Gaia, BAM vs ODAS vs AVU-BAM, and the LIR thermal origin]].

![gdr4 doc01 bam](../../../assets/images/gdr4_doc01_bam.png)
*Fig. 1.6 of the DR4 documentation, p. 109. Optical layout of the Basic-Angle Monitor (BAM): two optical benches (OMA 1 and OMA 2) feed paired laser beams into M1-ASTRO 1 and M1-ASTRO 2 to form interference fringes on the BAM CCD.*

- **Raw science telemetry (1.1.3.13-1.1.3.15):** Science telemetry consists of 9 Star Packet types (`SP1` for SM/AF/BP/RP, `SP2` for RVS, `SP3` for suspected moving objects with AC motion, `SP4` for BAM, `SP6`/`SP7` for AOCS non-nominal modes) plus 7 Auxiliary Science Data packets (`ASD1`-`ASD7`, including `ASD4` PPE counters and `ASD7` complete object logs). Every `SP1` and `SP2` detection is logged in `ASD7` even if deleted before downlink; those logs are published in `onboard_detection_af_xp` and `onboard_detection_rvs` for selection-function modelling (p. 103, p. 105, pp. 110-111). Roughly 42 000 housekeeping parameters include 1 Hz raw AOCS attitude quaternions (p. 115).

## 4. Scanning law and ESA ground segment (1.1.4-1.1.5, 1.3.2-1.3.3)

### 4.1 Scanning geometry and avoidance cones (1.1.4)
Three motions combine (doc p. 115):
1. A 6-hour spin about the spin axis $z$ at operational rate $\omega = 59.9605\ \mathrm{arcsec\ s}^{-1}$ (nominal design $60\ \mathrm{arcsec\ s}^{-1}$) (p. 126).
2. A 63-day precession (5.8 revolutions yr$^{-1}$) of $z$ around the Sun direction at fixed solar-aspect angle $\xi = 45^\circ$.
3. The annual orbit of Earth/L2 around the Sun.

Precession induces a sinusoidal across-scan image drift with period 6 h and amplitude $173\ \mathrm{mas\ s}^{-1}$ ($\approx 1$ AC pixel s$^{-1}$), phase-shifted between the two FoVs by 106.5 min (p. 115). Because $\xi = 45^\circ$ is fixed, the scan plane always intersects the ecliptic at solar elongations between $45^\circ$ and $135^\circ$, creating two $45^\circ$-radius avoidance cones around the Sun and around opposition (pp. 116-117).

![gdr4 doc01 scanning law](../../../assets/images/gdr4_doc01_scanning_law.png)
*Fig. 1.8 of the DR4 documentation, p. 116. Path of the spin axis ($z$) and the preceding viewing direction over four days. The spin axis precesses at $45^\circ$ around the Sun (phase $\nu$) while the telescopes sweep great circles.*

![gdr4 doc01 scan avoidance](../../../assets/images/gdr4_doc01_scan_avoidance.png)
*Fig. 1.9 of the DR4 documentation, p. 117. Intersection of allowable scan planes with the ecliptic in the Sun-Gaia rotating frame. The grey cones within $45^\circ$ of the Sun and opposition are unobservable, meaning asteroids are never seen at zero phase angle.*

### 4.2 Transit counts vs ecliptic latitude (Table 1.6)
The nominal five-year design yields ~70 usable AF/XP transits and ~40 usable RVS transits (assuming ~20% loss from deletion/dead time; conservative for bright stars) (p. 117). Because the scan circles pile up near $\lvert\beta\rvert \approx 90^\circ - \xi = 45^\circ$, transit coverage peaks sharply there (Table 1.6, p. 118, assuming 6% dead time):
- Near the ecliptic ($\lvert\beta\rvert < 5^\circ$): ~61 transits.
- Peak band ($44.4^\circ < \lvert\beta\rvert < 48.6^\circ$): 144 transits.
- Ecliptic poles ($\lvert\beta\rvert > 71.8^\circ$): 75 transits.
- Sky average: 81 transits.

Ecliptic latitude $\beta$ is related to equatorial $(\alpha, \delta)$ by (Table 1.6, p. 118):
$$\sin\beta \approx 0.9175\sin\delta - 0.3978\cos\delta\sin\alpha .$$

> [!math]- Derivation: ecliptic latitude formula (my step)
> Rotating from ICRS equatorial coordinates $(\alpha, \delta)$ to ecliptic coordinates $(\lambda, \beta)$ around the $x$-axis (vernal equinox) by the obliquity of the ecliptic $\varepsilon \approx 23.439^\circ$ gives:
> $$\sin\beta = \cos\varepsilon\sin\delta - \sin\varepsilon\cos\delta\sin\alpha.$$
> Substituting $\cos(23.439^\circ) = 0.91748 \approx 0.9175$ and $\sin(23.439^\circ) = 0.39778 \approx 0.3978$ recovers the exact relation in Table 1.6.

See [[Gaia scanning law, six-hour spin and 63-day precession at 45 degrees, and why the number of transits depends on ecliptic latitude]].

### 4.3 Operational scanning laws and ground segment (1.1.5, 1.3.2-1.3.3)
The commanded scanning law is published in `commanded_scan_law`; actual attitude tracks it within ~30 arcsec (p. 126). Table 1.10 (p. 127) lists the five scanning-law regimes in DR4:

| Start date | Start OBMT [rev] | Scanning law and purpose |
|---|---|---|
| 25-07-2014 | 1078.4 | **EPSL following** ($\nu=180^\circ$, no precession, zero AC drift; 28 days to bootstrap calibrations; omitted from most astrometry) |
| 22-08-2014 | 1192.1 | **NSL** (nominal forward precession, 5.8 rev yr$^{-1}$) |
| 25-09-2014 | 1326.7 | NSL spin- and precession-phase jump (optimised for Jupiter quadrupole light-deflection GAREQ experiment) |
| 08-02-2017 | 4795.4 | NSL spin-phase jump (GAREQ optimisation) |
| 17-07-2019 | 8348.7 | **NSL reverse precession** (1 yr reversal started after WEAM to calibrate AC-rate-dependent AL centroid bias from saturation/CTI) |

Brief interruptions occurred on 30 Aug 2017 (OBMT 5606.4, MPS EEPROM patch, 1 rev) and 8-9 Oct 2018 (OBMT 7221.9-7225.1, Draconid meteoroid-storm safe-attitude manoeuvre) (p. 127).

ESA operates the Mission Operations Centre (MOC, ESOC Darmstadt) and Science Operations Centre (SOC, ESAC Madrid), using three 35-m ESTRACK deep-space dishes (Malargüe, Cebreros, New Norcia) plus NASA DSN support from May 2018 during the 22 Galactic-plane scans (GPSs) in DR4 (Table 1.7, p. 120). Typical downlink is ~12.5 h day$^{-1}$ (~40 GB day$^{-1}$ compressed, ~100 GB day$^{-1}$ uncompressed); switching off 7/8 convolutional encoding on 22 Jan 2018 (OBMT 6187.5) increased downlink rate by ~14% (pp. 120-121). Six partial lunar eclipses (0.4% to 5% depth, Table 1.11, p. 128) caused mild thermal ripples, and 34 station-keeping manoeuvres (SKMs 9-41 plus the 9-burn Whitehead Eclipse-Avoidance Manoeuvre WEAM on 16 July 2019, OBMT 8345.8, Table 1.12, pp. 128-129) maintained the L2 orbit.

## 5. DPAC organisation and data processing centres (1.2, 1.3.6)
DPAC started in 2006 and is funded through the Multi-Lateral Agreement (MLA) up to the final catalogue Gaia DR5 (doc p. 121). It comprises nine Coordination Units (CU1-CU9, with CU4 covering SSOs, NSS, and extended objects) and six Data Processing Centres (DPCs) handling ~26 billion FoV transits yr$^{-1}$ (~100 TB published yr$^{-1}$) (p. 122, p. 153):

| DPC | Location | Key pipelines and roles (pp. 153-164) |
|---|---|---|
| **DPCE** | ESAC, Madrid | Central hub: daily MIT/IDT/FL; cyclic AGIS, Main Database (MDB), Integrator (INT), Source Consolidator (SCON), Consolidation Integrator (COIN), Archive conversion. |
| **DPCB** | Barcelona (UB/ICCUB/BSC) | MareNostrum HPC: cyclic IDU (AttAc, Scene, DC, XM, Bias-NU, CI/CR, APB, LSF/PSF, DIPD close-source pairs, spurious-source ID, raw $G$); backup MDB; GASS and GOG simulators. |
| **DPCC** | CNES, Toulouse | RVS spectroscopy, CU4 object processing (NSS, SSO, EO), CU8 Apsis (astrophysical parameters). |
| **DPCI** | IoA, Cambridge | Cyclic PhotPipe (with new BP/RP blend-cleaning module in DR4), SIF-Phot (crowded fields), SEAPipe (source environment), and daily Gaia Science Alerts (GSA). |
| **DPCG** | Univ. of Geneva | Cyclic Integrated Variability Pipeline (IVP): cleaned multi-band time series, >100 statistics, GPU periodograms (TornadoVM), supervised/unsupervised classifiers, 12 SOS modules (incl. PlanetaryTransits, CompactCompanions). |
| **DPCT** | Torino | Astrometric Verification Unit (AVU): daily AVU/AIM and AVU/BAM (H24 mode since Dec 2015), cyclic Global Sphere Reconstruction (GSR, independent check on AGIS) and BAM Fourier/fringe analysis. |

## 6. Time coverage, spacecraft health, and focal-plane status (1.3.1, 1.3.4-1.3.5)

### 6.1 Data segments and OBMT conversion (1.3.1)
Table 1.9 (doc p. 126) defines the seven data segments included in DR4 (nearly doubling DR3's 34-month baseline of segments 0-3):

| Segment | Start date | End date | In DR3 | In DR4 |
|---|---|---|---|---|
| 0 | 25-07-2014 | 03-06-2015 | yes | yes |
| 1 | 04-06-2015 | 16-09-2015 | yes | yes |
| 2 | 16-09-2015 | 23-05-2016 | yes | yes |
| 3 | 23-05-2016 | 28-05-2017 | yes | yes |
| 4 | 28-05-2017 | 23-04-2018 | no | yes |
| 5 | 23-04-2018 | 16-07-2019 | no | yes |
| 6 | 16-07-2019 | 20-01-2020 | no | yes |

On-Board Mission Timeline (OBMT) counts 6-hour revolutions since launch (19 Dec 2013). The conversion to TCB (accurate to ~1 s, eq. 1.1, p. 126) is:
$$\mathrm{TCB} \simeq \mathrm{J2015.0} + \frac{\mathrm{OBMT} - 1717.6256\ \mathrm{rev}}{1461\ \mathrm{rev\ yr}^{-1}}.$$
Excluded bad time intervals are published in `gaia_gap` (p. 129).

### 6.2 Major anomalies, straylight, focus, and decontamination (1.3.4.1-1.3.4.4)
- **Anomalies (1.3.4.1):** Three major solar flares struck the focal plane: 12 Sep 2014 (X1.6, OBMT 1272.6), 21 Jun 2015 (M2.0/M2.6, OBMT 2403.4), and 10-12 Sep 2017 (X8.2, OBMT 5651.4). Two spacecraft safe modes occurred: 5-8 Jun 2017 (OBMT 5263.8, MPS ESD trip) and 18-28 Feb 2018 (OBMT 6293.4, permanent failure of nominal transponder, switched to redundant). Seven PAA switch-offs caused thermal ripples affecting the basic angle. VPU7 tripped off on 17-18 Jun 2018 (OBMT 6771.3, SEU); VPU resets ended after ASW v2.8 deployment in April 2015. Micro-meteoroid impacts averaged ~2 per week. Quasi-periodic rate excursions (QPREs, up to 3-5 mas s$^{-1}$, every 16-18 min, linked to MMH/MON propellant sloshing) appeared in Jul/Oct-Dec 2019 with negligible science impact (pp. 130-131).
- **Straylight (1.3.4.2):** In-orbit straylight is 1-2 orders of magnitude above pre-launch models and modulated at 6 h, caused by sunlight scattering off Nomex fibres on the sunshield perimeter plus unbaffled Galactic/bright-star paths (p. 132). Background Poisson noise dominates faint RVS spectra; VPU v2.8 (April 2015) lengthened RVS windows to 1296 AL pixels and made the RVS faint limit adaptive with heliotropic spin phase, varying from $G_{\mathrm{RVS}}=15.5$ (high straylight) to 16.2 (low straylight) (pp. 138-139).
- **Focus and Cramer-Rao metric (1.3.4.3):** Daily First Look monitors telescope focus via the theoretical minimum AL centroid uncertainty (Cramer-Rao bound, eq. 1.2, p. 133):
$$\sigma = \left[ \sum_{k=0}^{n-1} \frac{(S'_k)^2}{r^2 + b + S_k} \right]^{-1/2},$$
where $S_k = N_{e^-} L_k$ is the stellar photoelectron count in AL sample $k$, $S'_k = dS_k/dk$, $r$ is RMS readout noise ($e^-$), and $b$ is sky background ($e^-$). For bright Poisson-dominated stars ($S_k \gg r^2 + b$), this reduces to the flux-independent relative metric (eq. 1.3, p. 133):
$$\sigma_0 \equiv \sigma\sqrt{N_{e^-}} \simeq \left[ \frac{N_{e^-}}{\sum_{k=0}^{n-1} (S'_k)^2 / S_k} \right]^{1/2}.$$

> [!math]- Derivation: from absolute to relative Cramer-Rao bound (my step)
> Start from eq. 1.2 and take the bright-star limit $r^2 + b \ll S_k$:
> $$\sigma \simeq \left[ \sum_{k=0}^{n-1} \frac{(S'_k)^2}{S_k} \right]^{-1/2}.$$
> Multiply both sides by $\sqrt{N_{e^-}}$:
> $$\sigma\sqrt{N_{e^-}} \simeq \left[ \frac{N_{e^-}}{\sum_{k=0}^{n-1} (S'_k)^2 / S_k} \right]^{1/2}.$$
> Because $S_k = N_{e^-} L_k$ and $S'_k = N_{e^-} L'_k$, the factor $N_{e^-}$ cancels: $\sigma_0 = [\sum (L'_k)^2/L_k]^{-1/2}$, which depends only on the sharpness of the LSF $L_k$. Smaller $\sigma_0$ means sharper focus; near-diffraction-limited optics give $\sigma_0 \lesssim 1$ AL pixel.

![gdr4 doc01 focus](../../../assets/images/gdr4_doc01_focus.png)
*Fig. 1.11 of the DR4 documentation, p. 134. Focus evolution (relative Cramer-Rao metric $\sigma_0$ in AL pixels, lower is sharper) for Telescope 1 (red, preceding) and Telescope 2 (blue, following). Dotted lines mark decontaminations/safe modes; dashed lines mark M2 refocus operations (Table 1.13). The drift slope flattens over time.*

- **Decontamination and throughput (1.3.4.4):** Water-ice build-up on mirrors degraded throughput (strongest in the blue), causing the fixed-electron on-board faint threshold to brighten slightly. Three decontaminations (heating FPA to $-82^\circ\mathrm{C}$) and four M2 refocusing operations took place in the DR4 window (Table 1.13, p. 132):

| Date | OBMT [rev] | Operation |
|---|---|---|
| 23-09-2014 | 1317.3 | Decontamination run 4 |
| 24-10-2014 | 1444.0 | Re-focus following FoV |
| 03-06-2015 | 2330.8 | Decontamination run 5 |
| 03-08-2015 | 2574.7 | Re-focus preceding FoV |
| 22-08-2016 | 4112.8 | Decontamination run 6 |
| 11-07-2017 | 5406.2 | Re-focus both FoVs |
| 03-12-2018 | 7447.7 | Re-focus both FoVs |

![gdr4 doc01 throughput loss](../../../assets/images/gdr4_doc01_throughput_loss.png)
*Fig. 1.13 of the DR4 documentation, p. 136. Large-scale $G$-band throughput loss vs OBMT for both FoVs. Decontaminations (dotted lines) reset the steep early ice build-up; after June 2015 the faint-limit shift stayed below 0.1 mag.*

### 6.3 Basic-angle variations, VPU/PDHU changes, and micro-clanks (1.3.4.5-1.3.4.8)
- **Basic-angle variations (1.3.4.5):** Periodic $\delta\Gamma$ fluctuations measured by BAM are 2 orders of magnitude larger than pre-launch expectations and asymmetric: $\pm 1000\ \mu$as in the preceding FoV vs $\pm 200\ \mu$as in the following FoV, dominated by the 6 h heliotropic spin phase $\Omega$ plus a 24 h downlink-power modulation and $\sim 30\ \mu$as Galactic-plane-crossing ripples (VPU thermal coupling $\sim 500\ \mu\mathrm{as\ K}^{-1}$) (p. 137). BAM is reliable to at least $\sim 10\ \mu$as. In addition, BAM detects discrete jumps following a power law of exponent $-0.8$, averaging ~1 jump day$^{-1}$ above $30\ \mu$as (more frequent after thermal perturbations) (p. 137).
- **VPU detection changes (1.3.4.6):** The faint SM limit started at $G=20.3$, moved to 21.0 on 15 Sep 2014, and settled at $G=20.7$ on 27 Oct 2014. On **23 May 2016** (OBMT 3750.6 rev, boundary of Segments 2 and 3), the on-board low-frequency PSF filter was tightened to cut false detections in bright-star wings, reducing faint-end single-star completeness to ~75% at $G\approx 21$ (p. 138).

![gdr4 doc01 detection efficiency](../../../assets/images/gdr4_doc01_detection_efficiency.png)
*Fig. 1.14 of the DR4 documentation, p. 138. Simulated single-star detection efficiency before and after 23 May 2016. Selection functions must account for this mid-mission change at $G > 20$.*

- **PDHU on-board deletion (1.3.4.7, Table 1.14, p. 140):** Bright stars ($G < 16$ for SP1, $G_{\mathrm{RVS}} < 10.5$ for SP2) have 0% on-board deletion. Deletion rises to 1-3% for $16 < G < 19$, 7-12% for $19 < G < 20.5$, and 18-25% for $20.5 < G < 21.0$ (narrow calibration bins like 19.00-19.05 and 19.95-20.00 are protected at 2%).
- **Micro-clanks (1.3.4.8):** Sudden structural stress releases cause quasi-instantaneous discontinuities in the spacecraft inertia tensor, appearing as AL/AC rate spikes of up to a few mas s$^{-1}$ roughly once per minute (often repeating with the 6 h spin phase). Unlike micro-meteoroids, they conserve angular momentum and do not permanently alter spin rate; they are calibrated out in AGIS attitude processing (p. 141). See [[Gaia attitude model, quaternion B-splines, micro-clanks and the corrective attitude]].

### 6.4 Focal-plane health, radiation, CTI, and bias calibration (1.3.5)
- **FPA status and temperature (1.3.5.1-1.3.5.2):** All 106 CCDs operated nominally through DR4 (only Row 1 AF3 slightly exceeds readout-noise spec). The FPA sits stably near $-110^\circ\mathrm{C}$ with a few-degree static gradient across sensors and a mild annual modulation from Earth's 1.67% orbital eccentricity (pp. 141-142).

![gdr4 doc01 fpa temperature](../../../assets/images/gdr4_doc01_fpa_temperature.png)
*Fig. 1.15 of the DR4 documentation, p. 142. Focal-plane temperatures near Row 4 AF5 (black), Row 1 SM1 (blue), and Row 5 RVS3 (red). Upward spikes to $-82^\circ\mathrm{C}$ are the three decontaminations; downward dips are the 2017/2018 safe modes and VPU7 switch-off.*

- **Cosmetic defects (1.3.5.3):** Only three new hot columns above 5 ADU appeared in the DR4 window (Table 1.15, p. 143: Row 7 AF5 col 278, Row 1 AF8 col 1549, Row 6 AF9 col 1358), plus one on-board DSNU table update for SM2 Row 4 on 16 Dec 2014.
- **Prompt-particle events (1.3.5.4):** Background PPE count rate at L2 follows $R_{\mathrm{CCD}} = F_{\mathrm{CCD}} A / 2$ (eq. 1.4, p. 144). For SM ($A = 17.1\ \mathrm{cm}^2$) and typical L2 flux $F_{\mathrm{CCD}} \approx 5\ \mathrm{protons\ cm}^{-2}\ \mathrm{s}^{-1}$, $R_{\mathrm{CCD}} \simeq 42.75\ \mathrm{counts\ s}^{-1}$, matching measured ~40 counts s$^{-1}$ within 10%. Launching near the weak Solar Cycle 24 maximum yielded a benign radiation environment.
- **Parallel CTI (1.3.5.5):** Periodic 4-line charge injections every ~2 s in AF and ~5 s in BP/RP keep slow traps filled and provide the First-Pixel Response (FPR) diagnostic. In-flight parallel CTI is ~1 order of magnitude lower than pre-launch worst-case fears (pp. 148-149).

![gdr4 doc01 cti fpr](../../../assets/images/gdr4_doc01_cti_fpr.png)
*Fig. 1.20 of the DR4 documentation, p. 148. Daily mean fractional charge loss (FPR) across AF2-9 CCDs. The steady linear slope is Galactic cosmic-ray damage; the three sharp steps correspond to the Sep 2014, Jun 2015, and Sep 2017 solar proton events.*

- **Serial CTI (1.3.5.6):** Monitored every 3-4 months via 18 SIF post-scan calibration runs (Table 1.16, p. 150); still dominated by pre-flight manufacturing traps, with radiation adding only a few dozen percent.
- **Flat-band voltage shift (1.3.5.7):** Five annual calibration runs (Table 1.17, p. 153) found a mean shift of $+0.0035 \pm 0.0212\ \mathrm{V}$ relative to pre-launch ($15.574 \pm 0.258\ \mathrm{V}$), negligible compared to the ~0.5 V tolerance.
- **Bias non-uniformity (1.3.5.8):** Calibrated via 17 VO runs (Table 1.18, p. 154); Run 13 (20 Dec 2016, using updated VO patterns covering late readout times) was backdated and used for all SM/AF/XP processing in DR4, while RVS used the nearest run in time.

## 7. Source identifiers and linking to DR3
The 64-bit `source_id` encodes a HEALPix level-12 pixel, a DPC code, a running number, and a component number (doc p. 1646). It is not guaranteed to remain fixed across releases: about 3% of DR3 sources with a probable DR4 match changed `source_id` (p. 1426). DR4 ships no external cross-matches; link to 2MASS, Pan-STARRS, or AllWISE via `dr3_neighbourhood` and the DR3 best-neighbour tables (p. 1422). See [[Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases]], [[The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3]], and [[13_Catalogue_Consolidation_Validation_and_Crossmatch]].

## 8. Comparison with Gaia DR3
- **Time baseline:** 66 months (segments 0-6, Jul 2014 to Jan 2020) vs 34 months in DR3 (segments 0-3, Jul 2014 to May 2017) (p. 126). Reference epoch moved from J2016.0 (context) to J2017.5 (p. 4).
- **Reverse precession:** Segment 6 includes 6 months of reversed NSL precession to break AC-rate centroid biases (p. 127).
- **Catalogue architecture:** DR4 publishes all 2.8 billion processed sources in `all_source_*` and introduces a multi-pipeline consolidated `gaia_source` (~2 billion rows), whereas DR3 published only filtered single-pipeline values in `gaia_source` (p. 3).
- **Epoch products:** Full epoch astrometry, photometry, RVs, XP/RVS spectra, and CCD images are public for the first time via DataLink (p. 3, p. 9).
- **New pipeline features:** Independent IDU reset (AttAc), multi-object DIPD for close pairs, BP/RP blend cleaning, VO-Sync bright stars, 9 SIF crowded fields, and diffuse-light stacks (p. 5, pp. 156-160).

## 9. Using it
Basic ADQL checks (untested) using exact table and column names from Chapter 1 and the datamodel:

```sql
-- (untested) Inspect scan-law coverage and check for bad time intervals around a target epoch
SELECT obmt, jd, ra, dec
FROM gaiadr4.commanded_scan_law
WHERE obmt BETWEEN 8345.0 AND 8360.0
ORDER BY obmt;
```

```sql
-- (untested) Check which DataLink epoch products exist for a bright exoplanet host
SELECT gs.source_id, gs.ra, gs.dec, gs.parallax, gs.tentative_parallax_bias,
       gs.phot_g_mean_mag, gs.astrometry_origin
FROM gaiadr4.gaia_source AS gs
WHERE gs.phot_g_mean_mag < 13.0
  AND gs.parallax > 10.0
LIMIT 50;
```

```python
# (untested) Convert OBMT (rev) to TCB Julian year (eq. 1.1, doc p. 126)
# and compute ecliptic latitude beta (Table 1.6, doc p. 118)
import numpy as np

def obmt_to_tcb_year(obmt_rev):
    return 2015.0 + (obmt_rev - 1717.6256) / 1461.0

def ecliptic_lat_deg(ra_deg, dec_deg):
    a, d = np.deg2rad(ra_deg), np.deg2rad(dec_deg)
    sin_b = 0.9175 * np.sin(d) - 0.3978 * np.cos(d) * np.sin(a)
    return np.rad2deg(np.arcsin(np.clip(sin_b, -1.0, 1.0)))
```

## 10. Caveats and known limitations
- **Residual parallax zero point:** Spin-phase-locked basic-angle variations leave a global/regional parallax zero-point bias; apply `tentative_parallax_bias` (p. 4, p. 137).
- **Inhomogeneous `gaia_source`:** Parameters come from mixed pipelines; always inspect `astrometry_origin` and other `*_origin` columns (p. 3).
- **Mid-mission selection-function change:** On 23 May 2016 (OBMT 3750.6), on-board faint-end detection efficiency dropped at $G > 20$; Galactic-plane scans also delete up to 25% of $G > 20.5$ packets (p. 138, p. 140).
- **Window-class and gate transitions:** Bright stars switch from 1D to 2D windows at $G=13$ (AF) and $G=11.5$ (BP/RP) and activate TDI gates, introducing magnitude-dependent calibration regimes (p. 101, p. 105).
- **Straylight in RVS:** Elevated 6 h straylight makes the RVS faint limit oscillate between $G_{\mathrm{RVS}}=15.5$ and 16.2 (p. 139).
- **Unstable `source_id` and no external cross-matches:** Always bridge to DR3/external surveys via `dr3_neighbourhood` (p. 1422, p. 1426).
- **Living known-issues list:** Consult the Cosmos known-issues page and Chapter 18 (see [[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]) (p. 7).

## 11. Thesis angle (exoplanets and astrometry)
For an astrometric exoplanet thesis, Chapter 1 establishes four operational constraints to build into your target selection and orbit-fitting pipeline:
1. **Baseline and period reach:** 66 months (5.5 yr) allows full orbital phase coverage for cold Jupiters with periods $P \lesssim 5$ yr and strong curvature/acceleration constraints out to ~10 yr.
2. **Sky-dependent sensitivity:** A target near $\lvert\beta\rvert \approx 45^\circ$ gets more than twice as many transits (up to ~144) as one near the ecliptic (~61), directly improving orbital S/N and scan-angle diversity. Check `commanded_scan_law` and `gaia_gap` when computing completeness maps.
3. **Bright-star regime ($G < 13$):** Nearby exoplanet hosts are mostly bright, gated, 2D-window stars (`g_class` 0A/0B) with zero PDHU deletion, but they sit across multiple TDI-gate calibration boundaries and require checking `bright_source_astrometry` for $G \lesssim 2\text{-}3$.
4. **Epoch refitting:** Use `epoch_astrometry` (via DataLink) to combine Gaia AL transit times with ground-based RVs, remembering that row-4 transits lack AF9 (occupied by WFS2) and that EPSL (first 28 days) is excluded from standard astrometry.

## Points to remember
- DR4 spans 66 months (25 July 2014 to 20 January 2020, segments 0-6) with reference epoch J2017.5 (TCB) and ~426 TB total volume.
- All 2.8 billion processed sources appear in `all_source_*`; `gaia_source` is a consolidated, filtered subset of ~2 billion sources.
- All epoch observations (21 DataLink products: astrometry, images, photometry, RVs, XP/RVS spectra) are public for the first time.
- Two off-axis TMA telescopes ($\Gamma = 106.5^\circ$, focal length 35 m) share 106 TDI CCDs; AL pixel scale is 58.9 mas, AC is 176.8 mas.
- Faint stars ($G>13$ in AF, $G>11.5$ in BP/RP) are binned on-chip to 1D AL profiles; bright stars get 2D windows and TDI gates ($g=4\text{-}12$) to prevent saturation.
- Scanning law: 6 h spin ($\omega = 59.9605\ \mathrm{arcsec\ s}^{-1}$), 63-day precession at $\xi=45^\circ$, reversed precession in Segment 6; transits peak at $\lvert\beta\rvert\approx 45^\circ$ (144) and dip near the ecliptic (61).
- BAM tracks $\pm 1000\ \mu$as (FoV1) / $\pm 200\ \mu$as (FoV2) thermo-elastic basic-angle variations locked to the 6 h spin phase, which are degenerate with the parallax zero point.
- Three decontaminations (2014-2016) cleared mirror ice; four M2 refocuses kept the Cramer-Rao focus metric $\sigma_0 \lesssim 1$ AL pixel.
- Radiation damage (parallel/serial CTI and flat-band shift) is ~10x milder than pre-launch worst-case models, with three solar-flare steps (Sep 2014, Jun 2015, Sep 2017).
- On 23 May 2016 the on-board detection filter changed, lowering $G>20$ completeness; Galactic-plane scans delete up to 25% of $G>20.5$ telemetry.
- `source_id` changed for ~3% of matched DR3 sources; always cross-match via `dr3_neighbourhood`.

## Questions to check yourself
1. Which time segments and dates define Gaia DR4, and what is its reference epoch?
2. What is the structural difference between `gaia_source` and `all_source_astrometry`?
3. Why does Gaia bin faint stars across scan into 1D windows, and at what $G$ magnitudes do AF and BP/RP switch from 2D to 1D?
4. Why does the focal-plane layout cause a null tenth element in row-4 epoch astrometry arrays?
5. Why does the number of focal-plane transits peak near $\lvert\beta\rvert\approx 45^\circ$, and why can Gaia never observe an asteroid at opposition?
6. Why was the precession direction reversed during Segment 6 (starting 17 July 2019)?
7. Why can spin-phase-locked basic-angle variations bias the global parallax zero point, and what instrument monitors them?
8. What is the relative Cramer-Rao focus metric $\sigma_0$, and does a smaller value mean better or worse focus?
9. What changed on 23 May 2016, and which science cases does it affect?
10. How do micro-clanks differ physically from micro-meteoroid impacts?

> [!example]- Answers
> 1. Segments 0-6, 25 July 2014 to 20 January 2020 (66 months); reference epoch J2017.5 (TCB) (p. 3, p. 4, p. 126).
> 2. `all_source_astrometry` holds homogeneous AGIS astrometry for all 2.8 billion processed sources (flagged rather than filtered); `gaia_source` holds ~2 billion reliable sources with parameters consolidated from the best-suited pipeline (AGIS, NSS, SEAPipe, CF) (p. 3).
> 3. Astrometry comes from 1D AL transit timing, so binning AC cuts readout noise and telemetry with minimal astrometric loss. AF switches 2D to 1D at $G=13.0$; BP/RP at $G=11.5$ (p. 98, p. 101).
> 4. On CCD row 4, strip AF9 is replaced by wave-front sensor WFS2, so stars on row 4 cross only 8 AF strips instead of 9 (p. 99, p. 108).
> 5. Because the spin axis stays at $\xi=45^\circ$ from the Sun, scan great circles pile up tangent to $\lvert\beta\rvert=90^\circ-\xi=45^\circ$. The same fixed $\xi=45^\circ$ limits scan-plane ecliptic intersections to $45^\circ\text{-}135^\circ$ solar elongation, leaving $45^\circ$ avoidance cones around the Sun and opposition (pp. 116-118).
> 6. To calibrate an AC-rate-dependent bias in AL centroids caused by non-linearity of saturation and CTI effects (p. 127).
> 7. Periodic $\delta\Gamma$ variations synchronised with the 6 h heliotropic spin phase are degenerate with parallactic displacement and cannot be self-calibrated in AGIS; the Basic-Angle Monitor (BAM) laser interferometer tracks them at $\mu$as precision (p. 108, p. 137).
> 8. $\sigma_0 = \sigma\sqrt{N_{e^-}} \simeq [N_{e^-}/\sum (S'_k)^2/S_k]^{1/2}$ is the flux-independent AL centroid precision bound in AL pixels; smaller $\sigma_0$ means a sharper LSF and better focus (p. 133).
> 9. On-board low-frequency PSF rejection parameters were tightened to cut false detections in bright-star wings, reducing faint-end completeness ($G>20$, down to ~75% at $G\approx 21$), fast NEAs, and unresolved bulge galaxies (p. 138).
> 10. Micro-clanks are internal structural stress releases that change the inertia tensor while conserving angular momentum (transient rate spike); micro-meteoroids impart external impulse and permanently change angular momentum and spin rate (p. 141).

## Linked References
- [[Gaia_DR4_MOC]]
- [[02_Simulated_Data_and_Pre-processing]]
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[14_Gaia_ESA_Archive_and_Performance_Verification]]
- [[15_Datamodel_Key_Tables]]
- [[DPACP-297_Content_and_Properties]]
- [[What is new in Gaia DR4 compared with DR3, 66 months, epoch data for everything and a consolidated gaia_source]]
- [[Gaia scanning law, six-hour spin and 63-day precession at 45 degrees, and why the number of transits depends on ecliptic latitude]]
- [[Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases]]
- [[The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3]]
- [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]]
- [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]]
- [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]]
- [[Gaia ESA Archive access in DR4, TAP and ADQL for tables, DataLink for epoch products and bulk Parquet download]]
- [[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]
- [[Basic Angle variations in Gaia, BAM vs ODAS vs AVU-BAM, and the LIR thermal origin]]
- [[Gaia attitude model, quaternion B-splines, micro-clanks and the corrective attitude]]
- [[Gaia measures along-scan transit times, why only the one-dimensional AL coordinate carries the astrometry]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]]
- [[Annual stellar parallax]]
- [[Proper motion and stellar kinematics]]
