---
layout: "default"
title: "Astrophysics_Laboratory_2_MOC"
---
# Astrophysics Laboratory 2 — Map of Content

My own writing for this course: Astrophysics Laboratory 2, in my words | 00 Start Here

> **Master Year 2 Semester 1** | **Università degli Studi di Padova**
> **Lecturers**: Prof. Luca Malavolta (36h) & Prof. Giampaolo Piotto (12h)
> **Primary Laboratories**: LabP104 (Edificio Ricci Curbastro) and Aula A (Ex Rizzato)
> **Target Project**: End-to-end exoplanet transit characterization combining TASTE ground-based differential photometry and space-based TESS observations


---

The core thread of this laboratory course is empirical measurement and inference:
$$\text{exoplanetary transit} \to \text{photons} \to \text{atmosphere / optics} \to \text{CCD detector} \to \text{ADU counts} \to \text{calibration pipeline} \to \text{differential light curve} \to \text{Bayesian MCMC inference} \to \text{planetary parameters}$$

All lecture notes, observational concepts, data reduction scripts, and theoretical derivations are indexed below.

## Live Lecture Notes 2026/2027

- 2026-09-30 Linux environment and scientific Python setup - First hands-on session in LabP104, the `astrolab2` Conda environment for the reduction pipeline. Prof sources: Lesson 00 - Course Introduction.pdf and Lesson 01 - Linux and Python Introduction.pdf.
- 2026-10-06 Introduction by Prof. Piotto - Detection methods, Kepler, TESS, CHEOPS and PLATO, habitable zone and mass-radius diversity. Slides (2025/2026): lecture_laboratory_30_09_2025.pdf and lecture_laboratory_07_10_2025.pdf.
  - Zettels. [[Exoplanet detection methods compared, mass and semi-major axis coverage and biases]], [[Combining radial velocity and transits, true mass, radius and bulk density]], [[Exoplanet mass-radius and mass-density diagrams and planetary diversity]], [[Habitable zone definition and its limits]], [[Kepler mission results, K2 and the abundance of small planets]], [[Survey design trade-offs, aperture, field of view and target brightness]], [[PLATO mission strategy, input catalogue and ground-based follow-up]], [[Asteroseismology for stellar mass, radius and age, and why the planet age equals the star age]], [[Phase curves, occultations and grazing transits]], [[Precision radial velocity spectrographs HARPS-N ESPRESSO and the 10 cm per second goal]], [[Geometric transit probability R star over a]].
- 2026-10-07 Atmospheres, then photometry and CCDs by Prof. Piotto - Transmission and emission spectra, biosignatures, JWST, ELT and Ariel, history from photographic plates to CCDs, frame transfer and CMOS, and the table of CCD parameters. Slides (2025/2026): lecture_laboratory_07_10_2025.pdf, pp. 58 to 67 and lecture_08_10_2025.pdf.
  - Zettels. [[Two routes to exoplanet atmospheres, transmission in transit and emission from young hot planets]], [[Biosignatures as a combination of molecules, ozone and homochirality]], [[Atmosphere facilities JWST, LBT, ELT and Ariel and the target chain from TESS and PLATO]], [[History of stellar photometry from eye estimates and photographic plates to CCDs]], [[Colour-magnitude sequence width as a test of photometric precision and the Omega Centauri split main sequence]], [[Photometric precision for an 84 ppm Earth transit, isolated versus crowded stars]], [[Full frame CCD, frame transfer CCD and CMOS readout architectures compared]], [[PLATO focal plane, 104 CCDs, normal and fast cameras and on-board photometry]], [[Charge transfer efficiency and radiation damage of CCDs in space]], [[CCD gain as the match between full well and analogue to digital saturation]], [[CCD cosmetics, dead and hot pixels, and what makes a detector scientific grade]], [[CCD readout time, duty cycle and planning exposures at the telescope]], [[CCD parameter table and what each number means for photometry]].
- 2026-10-13 CCD parameters in practice, calibration and photometry by Prof. Piotto - Quantum efficiency, filters, charge transfer, persistence, the two saturations, noise and gain, bias and flat field, the calibration flow with its errors, magnitudes and Vega zero points, the PSF, and aperture, PSF and differential photometry. Slides lecture_13_10_2026.pdf (42 slides).
  - Zettels. [[CCDs are colour blind, filters above the focal plane, the Bayer mask and unfiltered transit surveys]], [[Charge transfer trails and saturation bleeding, how to tell them apart in a CCD image]], [[Persistence in near-infrared detectors, latent images after a bright star]], [[Physical and numerical saturation levels as inputs of the photometry software]], [[Poisson error of a CCD count, converting ADU to electrons before taking the square root]], [[Measuring the readout noise from the scatter of a bias frame]], [[Flat field as a relative efficiency map normalised to one, and why it needs the same filter]], [[Calibration flow of a raw CCD frame, dark and bias subtraction, normalised flat and the error of the master frames]], [[Vega zero points, from a magnitude to a physical flux and a photon rate]], [[Operational definition of magnitude, the chain of mirrors, filter, detector and atmosphere]], [[PSF set by the instrument, the spherical aberration of HST and the defocused triangular PSF of CHEOPS]], [[Undersampled PSF and pixel phase, a star on the centre of a pixel or on the corner of four]], [[Aperture versus PSF photometry, isolated or crowded, unstable or stable PSF, cheap or expensive]].
- 2026-10-14 First hands-on session, FITS files and astropy by Prof. Malavolta - Downloading the TASTE data of each group (ours WASP-12, Asiago, 4 February 2013), the conda environment and Jupyter, FITS structure and header keywords, Julian Date to calendar time, the image as a numpy array, readout windows and the duty cycle, the first plot of a bias with `origin='lower'`. Live coding, matched to lecture01_bias_analysis.pdf, pp. 3 to 11.
  - Zettels. [[FITS file structure, header data units, the primary HDU and its keywords]], [[Reading FITS header keywords, values and comments with astropy]], [[FITS axis order against numpy shape, NAXIS1 counts the columns]], [[Converting a Julian Date to ISO calendar time with astropy Time]], [[Displaying a CCD frame with imshow, origin lower, colour bar and labelled axes]], [[Reading out only a window of the CCD to raise the duty cycle of transit photometry]], [[Jupyter sees only the folder it is launched from, and the matplotlib backends]].
- 2026-10-21 Error propagation and the master bias by Prof. Malavolta - The general propagation rule and its assumptions (exam question), sums, averages, ratios and relative errors, then `bias.list`, frames to electrons, a 3D stack, the median bias and its error $\mathrm{RON}/\sqrt{30}$, the column gradient against the overscan, three estimates of the error. Our frames re-analysed after class, matched to lecture01_bias_analysis.pdf, pp. 11 to 17.
  - Zettels. [[Propagation of independent Gaussian errors, the sum of squared partial derivatives]], [[Relative errors of a product or a ratio add in quadrature]], [[A list file of the frames, ls star fits into bias list, and commenting out bad frames instead of deleting them]], [[Stacking CCD frames in a three dimensional numpy array with np.empty and enumerate]], [[Master bias as the median of the bias stack, and its error RON over root N]], [[A gradient in the bias frame, and why a constant overscan level cannot replace the master bias]], [[Three estimates of the error of a master bias, header RON, pixel by pixel scatter and the scatter of the frame]].
- 2026-11-02 Science frames, metadata and finding the target by Prof. Malavolta - The error of a debiased and flat-corrected frame, saving frames with pickle, JD, exposure, airmass, site and target from the header, the missing `TIMESYS` of old data, the log colour scale, finding the target and the annulus function, matched to lecture03_science_analysis.pdf, pp. 1 to 7 and lecture04_centroid_measurement.pdf, pp. 1 to 5.
  - Zettels. [[Error of a calibrated science frame, readout, photon noise on the debiased frame and the master calibrations]], [[Saving calibrated frames with pickle, the name built from the original, and no header inside]], [[Observation metadata from a FITS header, time scale, site, target, and keywords missing in old data]], [[Finding the target in a defocused frame, contrast, log scale, finding chart and reference stars]], [[Marking a star with a filled annulus in matplotlib, np.outer, and linspace against arange]].
- 2026-11-04 BJD_TDB and the photocentre by Prof. Malavolta - Asiago logistics, the two problems of a JD in UTC (place and scale), the light travel time across the Earth orbit and the ecliptic latitude, SIMBAD coordinates with proper motion and parallax, $\mathrm{BJD_{TDB}}$ in astropy with the mid-exposure time, `np.meshgrid` and a 3D view of the donut star, the flux-weighted photocentre, matched to lecture03_science_analysis.pdf, pp. 8 to 12 and lecture04_centroid_measurement.pdf, pp. 6 to 15.
  - Zettels. [[Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB]], [[Light travel time across the Earth orbit, the Roemer delay, up to 8 minutes, set by the ecliptic latitude of the target]], [[Target coordinates for barycentric correction, ICRS J2000, proper motion, parallax and radial velocity from SIMBAD]], [[BJD_TDB with astropy, EarthLocation, SkyCoord with space motion, mid-exposure time and light_travel_time]], [[Coordinate grids with np.meshgrid and a 3D surface plot of a star cut-out]], [[Flux-weighted photocentre of a defocused star, the donut PSF and the iterative recentring]].
- 2026-11-09 Iterative photocentre and the sky annulus by Prof. Malavolta - The inner radius (15 to 20 px), the photocentre loop with at most 20 passes and a 0.1 % stopping condition on both coordinates, the sky from a ring between the inner and outer radius (enough pixels, no neighbours, median), the sky is local to each star, a Python class next, matched to lecture04_centroid_measurement.pdf, pp. 15 to 18 and lecture05_aperture_photometry.pdf, pp. 1 to 6.
  - Zettels. [[Inner aperture radius for a defocused star, all the star flux inside and nothing from neighbours]], [[Stopping the iterative photocentre, a maximum number of iterations and a 0.1 percent change in both coordinates]], [[Sky background from an annulus, the outer radius, enough pixels and no neighbours, and the median of the ring]], [[Local sky background, valid only around its own star]].
- 2026-11-11 The right star, refined centre and sky annulus - With the Moodle star map our target turned out to be the middle star of the line of three at the bottom, now at (350, 43). Hestia's notebook: refined centre (349.30, 44.55), sky ring 15 to 30 px with median 478.9 e-, curve of growth, matched to lecture04_centroid_measurement.pdf, pp. 15 to 18 and lecture05_aperture_photometry.pdf. Slide-synced 2026-11-25. Star identification is matched to lecture04 pp. 1 to 5, photocentre to pp. 13 to 18, sky annulus to lecture05 pp. 2 to 4 and curve of growth to pp. 5 to 6. Flagged against the slides: threshold 0.01 % vs 0.1 %, 20 vs 30 passes, inner radius 13/15 px vs a single radius, outer radius 30 vs 22 px, mean subtracted while the lectures used the median, and 5/6/7 px for 80/90/95 % look small next to the PDF's 6/7/8.5 px.
- 2026-11-16 Class template homework and TESS data of WASP-12 - Photometry class template due 23 Nov, PDF 7, two TESS 120 s sets (0165-s, 0214-s) from MAST, structure of a target pixel file (PIXELS table, 11 x 11 APERTURE, times already in BJD_TDB). Missed, notes from Hestia; prof PDFs lecture06_python_classes.pdf, lecture07_differential_photometry.pdf (PDF 7), and lecture01_TESS_target_pixel_files.pdf. Slide-synced 2026-11-25, MAST download matched to pp. 1 to 2, TPF structure to pp. 3 to 9. Flagged: the SPOC and TIC filters, `0165`/`0214` are spacecraft configuration IDs not sectors, APERTURE is a bitmask (bit 1 = SAP aperture), 21 arcsec pixels.
- 2026-11-23 Session - Live note still an empty stub. Photometry class template homework was due today.
- 2026-11-25 Light curve filtering, glitches and wotan by Prof. Malavolta - Flattening TESS light curves, cadence-based against time-windowed filters, two-axis selection with Tukey biweight, window-size overfitting and border effects, `wotan` (`biweight` plus a second method such as `hspline`, `window_length` meaning), and Python dictionaries via `pickle`. Matched to Filtering methods.pdf and lecture03_TESS_filtering.pdf; 2026 version lecture03_TESS_lightcurve_filtering.pdf (GJ 3470 b, mask +10 %, STD next to transit vs median error).
  - Zettels. [[Light curve detrending glitches, window size overfitting, border effects and median granularity]], [[Checking a light curve filter, transit mask margin, scatter next to the transit and the median error as the overfitting test]] (2026 notebook, added 2026-11-30), [[Detrending TESS light curves with wotan, biweight against Huber spline and the window_length parameter]]. Updated, [[Running Median and Biweight Light Curve Filters]], [[Savitzky-Golay Filtering for Stellar Time Series]], [[Saving calibrated frames with pickle, the name built from the original, and no header inside]].
- 2026-11-30 Transit shape, limb darkening and forward modelling by Prof. Malavolta - TASTE (without polynomial normalisation) and filtered TESS light curves copied for the fit, trapezoid and four contacts, impact parameter, limb darkening (optical depth one, temperature gradient, wavelength dependence), exposure binning, forward model parameters and $T_c$ as inferior conjunction. Matched to Light curve modelling.pdf, pp. 2 to 7. Notebook part not recorded. Slide-synced 2026-11-30 against the 2025 deck. Contacts and $T$, $\delta$, $\tau$, $b$ matched to pp. 2 to 3, limb darkening to pp. 3 to 5, exposure binning (120, 900, 1800 s, Kipping 2010) to p. 2, forward model parameters and codes to p. 6, $\rho_\star$ from $a/R_\star$ to p. 7. Flagged against the slides: outer photosphere 2000 to 3000 K said in class, 4500 K on p. 4; the "missing" limb darkening figure is on p. 4 of the 2025 deck (Valenti and Piskunov 1996); the slide's $T$ runs from mid-ingress to mid-egress, not $T_{14}$; Winn 2010 is not cited in the deck. Re-verified 2026-11-30 against the same 2025 PDF, nothing changed; added the 2012 Venus transit photo (p. 4) and the isochrone $\log g$ point (p. 7). 2026 deck still to come (checked again 2026-12-02, 2026-12-09 and 2026-12-16, still absent, 2025 sync confirmed unchanged).
  - Zettels. [[Why transit contact times cannot be read off a real light curve, limb darkening and long exposures]], [[Transit forward model and its parameters, period, conjunction time, eccentricity, radius ratio, a over Rstar or stellar density, b or inclination]], [[Time of inferior conjunction against the transit centre, equal only for circular orbits or the apsides along the line of sight]], [[Limb darkening depends on wavelength, strong in the blue and weak in the infrared, so TASTE and TESS transits of the same planet differ]]. Updated, [[Stellar Limb Darkening Laws]], [[Exposure Time Smearing in Transit Photometry]].
- 2026-12-02 Session - Live note still an empty stub (16:30 session).
- 2026-12-07 Session - Live note still an empty stub (08:30 session, slot unticked in 2026-12-07).
- 2026-12-14 Session - Live note still an empty stub (08:30 session, slot ticked in 2026-12-14).
- 2026-12-16 Session - Live note still an empty stub (16:30 session, LabP104).

### Course notebooks of Prof. Malavolta (GJ 3470 example, added 6 November)
- [[Malavolta 01 - Bias Analysis and Detector Calibration]], from lecture01_bias_analysis.pdf (15 Oct, 17 pp.) - noise sources, FITS, list files, stack, median bias, four error estimates, pickle.
  - New zettel. [[Four noise sources of a CCD image, and why no operation on a single frame removes noise]]. Updated with the notebook values, [[FITS file structure, header data units, the primary HDU and its keywords]], [[Three estimates of the error of a master bias, header RON, pixel by pixel scatter and the scatter of the frame]], [[A gradient in the bias frame, and why a constant overscan level cannot replace the master bias]], [[Saving calibrated frames with pickle, the name built from the original, and no header inside]].
- [[Malavolta 02 - Flat Field Analysis and Sensitivity Mapping]], from lecture02_flat_analysis.pdf (27 Oct, 16 pp.) - the flat lecture, which has no live note.
  - New zettels. [[Dome flats and sky flats, high counts below the non-linear regime]], [[Overscan strips, trimming the frames against excluding the edge columns from statistics]], [[Normalisation factor of each flat, the median of a central box with np.median over axis (1,2)]], [[Normalise each flat before the median, a lamp that varies more than photon noise allows]], [[Broadcasting a per-frame factor over a 3D stack with the transpose, checked against machine epsilon]], [[Error of the master flat, readout, bias error and lamp photon noise, divided by the factor and combined as a mean]]. Updated, [[Flat field as a relative efficiency map normalised to one, and why it needs the same filter]].
- [[Malavolta 03 - Science Frame Correction and Error Propagation]], from lecture03_science_analysis.pdf (2 Nov, 12 pp.) - reduction, metadata, BJD_TDB, target and reference stars.
  - New zettels. [[Poisson distribution and its normal limit, and the course rule on the normal distribution]], [[Testing a reduction on a subset of frames, and warnings against errors]]. Updated, [[Error of a calibrated science frame, readout, photon noise on the debiased frame and the master calibrations]], [[BJD_TDB with astropy, EarthLocation, SkyCoord with space motion, mid-exposure time and light_travel_time]].

---

## Block 1 — Research Protocol, Unix Workflow, and Scientific Standards

Foundations of scientific data handling, environment configuration, and A&A publication guidelines.

- [[Lesson 00 - Course Overview and Research Methodology]] — course architecture, timeline, oral examination format, and reproducible research standards
- [[Lesson 01 - Linux Environment and Scientific Python Setup]] — Unix terminal, bash scripting, conda environment configuration, and Python scientific stack
- [[Astrophysics Lab 2 Report Specifications and AA Format]] — Astronomy & Astrophysics manuscript guidelines, error budget documentation, code citation, and presentation standards
- [[Laboratory Report Guidelines and Scientific Writing]] — structuring the final report, required figures, parameter tables, and discussion of systematics
- [[Jupyter sees only the folder it is launched from, and the matplotlib backends]] - `conda activate`, `source ~/.bashrc`, the requirements file, launch folder and `inline`, `notebook`, `widget`

---

## Block 2 — Detector Physics and CCD Operation

Physical processes governing charge generation, transfer, readout, and noise in astronomical detectors.

- [[Piotto 03 - Semiconductor Physics and CCD Detector Fundamentals]] — silicon band structure, photoelectric absorption, MOS capacitors, 3-phase charge transfer, and CTE
- [[Piotto 04 - CCD Photometry and Noise Characterization]] — quantum efficiency, cooling mechanisms, ADC gain conversion, and the complete CCD equation
- [[CCD Readout Noise and Output Amplifier]] — output FET electronics, correlated double sampling, reset noise, and $1/f$ noise
- [[CCD Dark Current and Thermal Generation]] — thermal charge generation, Arrhenius relation, and cryo/Peltier cooling
- [[Four noise sources of a CCD image, and why no operation on a single frame removes noise]] - readout, dark, photon, non-uniformity, why the bias offset exists, noise only falls by combining frames
- [[Bias Frame and Electronic Offset]] — zero-exposure signal, baseline ADC offset, and fixed-pattern electronic structure
- [[Flat Field Frame and Pixel Response Non-Uniformity]] — pixel sensitivity variations, dust rings, and optical vignetting
- [[Dome flats and sky flats, high counts below the non-linear regime]] - what the flat corrects, one per filter, dome preferred, high counts but linear
- [[Janesick Photon Transfer Method for Gain and Readout Noise]] — empirical gain ($e^-/\text{ADU}$) and read noise determination via variance-mean regression
- [[Full Well Capacity and Charge Saturation]] — potential well depth, blooming, and detector non-linearity regimes
- [[Quantum Efficiency in Astronomical Detectors]] — front vs back-illuminated chips, anti-reflective coatings, and NIR fringing
- [[CCD parameter table and what each number means for photometry]] - structure note for the data sheet of a CCD, one line per parameter with the link to its zettel
- [[Full frame CCD, frame transfer CCD and CMOS readout architectures compared]] - where the charge becomes a voltage and the dead time that follows
- [[Charge transfer efficiency and radiation damage of CCDs in space]] - $\mathrm{CTE}^{N}$ over 9000 transfers and the degradation at L2
- [[CCD gain as the match between full well and analogue to digital saturation]] - physical against numerical saturation, $g \simeq N_{\rm FW}/2^{n}$
- [[CCD cosmetics, dead and hot pixels, and what makes a detector scientific grade]] - dead pixels, hot pixels, bad columns and the 1% requirement
- [[CCD readout time, duty cycle and planning exposures at the telescope]] - duty cycle $t_{\rm exp}/(t_{\rm exp}+t_{\rm read})$ and cadence
- [[PLATO focal plane, 104 CCDs, normal and fast cameras and on-board photometry]] - 2.1 gigapixels, 25 s and 2.5 s cadence, photometry on board
- [[History of stellar photometry from eye estimates and photographic plates to CCDs]] - eye, plates, digitised plates, CCDs
- [[Photometric precision for an 84 ppm Earth transit, isolated versus crowded stars]] - photon budget and the aperture against PSF choice
- [[CCDs are colour blind, filters above the focal plane, the Bayer mask and unfiltered transit surveys]] - the band is the filter times the quantum efficiency, white light for transit surveys
- [[Charge transfer trails and saturation bleeding, how to tell them apart in a CCD image]] - a trail on one side against a streak on both sides
- [[Persistence in near-infrared detectors, latent images after a bright star]] - ghost of a bright star in the following exposures
- [[Physical and numerical saturation levels as inputs of the photometry software]] - full well and $2^{16}$, pixels excluded from a PSF fit
- [[Poisson error of a CCD count, converting ADU to electrons before taking the square root]] - $\sigma_{\rm ADU} = \sqrt{N_{\rm ADU}/g}$
- [[Measuring the readout noise from the scatter of a bias frame]] - mean of a zero second frame for the offset, standard deviation for the noise
- [[Flat field as a relative efficiency map normalised to one, and why it needs the same filter]] - $f_i = (F_i - B_i)/\langle F - B\rangle$, one flat for each filter
- [[Reading out only a window of the CCD to raise the duty cycle of transit photometry]] - 5 s exposure, 5 s readout is 50%, half the rows gives 67%, the binned 534 by 225 TASTE window

---

## Block 3 — Ground-Based CCD Reduction and Calibration Pipeline

Deterministic calibration steps converting raw ADU frames into calibrated photon counts with propagated error arrays.

- [[Malavolta 01 - Bias Analysis and Detector Calibration]] — FITS header structure, bias frame stacking, read noise evaluation, and spatial gradient analysis
- [[FITS file structure, header data units, the primary HDU and its keywords]] - HDU, header and data, the one HDU TASTE file against the TESS files, our header in a table
- [[Reading FITS header keywords, values and comments with astropy]] - `fits.open`, `[0].header['GAIN']`, `.comments`, formatted printing
- [[FITS axis order against numpy shape, NAXIS1 counts the columns]] - `(NAXIS1, NAXIS2)` against `shape = (rows, columns)`, `uint16` and `BZERO`
- [[Converting a Julian Date to ISO calendar time with astropy Time]] - `Time(jd, format='jd', scale='utc').iso`, before the BJD of transit timing
- [[Displaying a CCD frame with imshow, origin lower, colour bar and labelled axes]] - every astronomical image with `origin='lower'` and labels
- [[Propagation of independent Gaussian errors, the sum of squared partial derivatives]] - $\sigma_f^2 = \sum_i (\partial f/\partial x_i)^2\sigma_i^2$, independent variables, Gaussian white noise
- [[Relative errors of a product or a ratio add in quadrature]] - absolute errors for sums, relative errors for products and ratios
- [[A list file of the frames, ls star fits into bias list, and commenting out bad frames instead of deleting them]] - `ls *.fits > bias.list`, `np.genfromtxt(..., dtype=str)`, `#` instead of delete
- [[Stacking CCD frames in a three dimensional numpy array with np.empty and enumerate]] - `(frames, rows, columns)`, data times gain, `.close()`
- [[Master bias as the median of the bias stack, and its error RON over root N]] - `np.median(stack, axis=0)`, $7.60/\sqrt{30} = 1.39$ e on our frames
- [[A gradient in the bias frame, and why a constant overscan level cannot replace the master bias]] - row and column profiles, our steep left edge
- [[Three estimates of the error of a master bias, header RON, pixel by pixel scatter and the scatter of the frame]] - 1.39, 1.31 and 1.80 e on our frames, the third is wrong; notebook 1.30, 1.42, 1.75, 1.37 e
- [[Overscan strips, trimming the frames against excluding the edge columns from statistics]] - the covered columns as a local bias, `[:, 12:-12]` instead of trimming
- [[Malavolta 02 - Flat Field Analysis and Sensitivity Mapping]] — the course flat notebook, box normalisation, lamp flicker, broadcasting, error of the master flat
- [[Normalisation factor of each flat, the median of a central box with np.median over axis (1,2)]] - 50 by 50 central box, one factor per frame, tuples
- [[Normalise each flat before the median, a lamp that varies more than photon noise allows]] - factors 56 563 to 56 958 e, odd frames 200 e above even ones
- [[Broadcasting a per-frame factor over a 3D stack with the transpose, checked against machine epsilon]] - `(stack.T / factors).T`, difference against `np.finfo(float).eps`
- [[Error of the master flat, readout, bias error and lamp photon noise, divided by the factor and combined as a mean]] - $\sigma_{\bar f} = \sqrt{\sum\sigma_i^2}/N$, about 0.08% per pixel
- [[Malavolta 03 - Science Frame Correction and Error Propagation]] — the course science notebook, reduction order, metadata, BJD_TDB, target and reference stars
- [[Poisson distribution and its normal limit, and the course rule on the normal distribution]] - variance equals the mean, wrong answers on the Gaussian fail the exam
- [[Testing a reduction on a subset of frames, and warnings against errors]] - ten frames first, empty slices, warnings from the overscan, `pip` from the kernel
- [[Science Frame Calibration and Variance Propagation]] — full error propagation formula tracking photon noise, RON, and master frame uncertainties
- [[Calibration flow of a raw CCD frame, dark and bias subtraction, normalised flat and the error of the master frames]] - the flow of the lecture of 13 October with the errors of master bias and master flat from 30 frames
- [[Cosmic Ray Rejection via Laplacian Edge Detection]] — L.A. Cosmic and Astro-SCRAPPY algorithm for discriminating point sources from high-energy hits
- [[Barycentric Julian Date and Time System Conversions]] — UTC to $BJD_{\text{TDB}}$ time conversions via `jplephem` to eliminate Earth orbit light travel delay
- [[Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB]] - the place and the scale, $\mathrm{BJD_{TDB}}$ as the only standard
- [[Light travel time across the Earth orbit, the Roemer delay, up to 8 minutes, set by the ecliptic latitude of the target]] - $\Delta t = \vec r\cdot\hat n/c$, amplitude $8.3\,\mathrm{min}\cos\beta$
- [[Target coordinates for barycentric correction, ICRS J2000, proper motion, parallax and radial velocity from SIMBAD]] - what to copy from SIMBAD and why, the CfA mirror
- [[BJD_TDB with astropy, EarthLocation, SkyCoord with space motion, mid-exposure time and light_travel_time]] - six steps, `apply_space_motion`, `+ exptime/2`, `tm.tdb + ltt`
- [[Laboratory Exercise - Bias Frame Calibration and RON Measurement]] — processing the 30-frame bias test dataset to extract master bias and noise statistics
- [[Laboratory Exercise - Flat Field Processing and PRNU Mapping]] — building master flat, evaluating vignetting profiles, and mapping pixel non-uniformity
- [[Laboratory Exercise - Science Frame Reduction and Error Tracking]] — executing the complete calibration sequence on raw scientific frames

---

## Block 4 — Aperture, PSF, and Differential Photometry Pipelines

Extracting stellar fluxes from calibrated science frames and correcting for atmospheric transmission variations.

- [[Malavolta 04 - Stellar Centroiding and Coordinate Tracking]] — star identification via SIMBAD, 1D/2D Gaussian fitting, center-of-mass moments, and drift tracking
- [[Malavolta 05 - Local Background Subtraction and Aperture Photometry]] — circular apertures, sky annuli, sigma-clipped background estimation, and growth curves
- [[Malavolta 06 - Python Class Design for Photometry Pipelines]] — object-oriented software engineering for modular, maintainable data reduction pipelines
- [[Malavolta 07 - Differential Photometry and Atmospheric Detrending]] — atmospheric extinction, comparison star selection, artificial ensemble stars, and light curves
- [[Star Centroiding via Marginal Profiles and 2D Gaussian Fitting]] — mathematical centroiding algorithms and sub-pixel coordinate tracking
- [[Coordinate grids with np.meshgrid and a 3D surface plot of a star cut-out]] - `np.meshgrid`, `projection='3d'`, `plot_surface` on a box cut rows first
- [[Flux-weighted photocentre of a defocused star, the donut PSF and the iterative recentring]] - $x_c = \sum x_iF_i/\sum F_i$ within 15 px, repeat until the shift is small
- [[Stopping the iterative photocentre, a maximum number of iterations and a 0.1 percent change in both coordinates]] - stop when both coordinates move less than 0.1 %, at most 20 passes as a safety net
- [[Inner aperture radius for a defocused star, all the star flux inside and nothing from neighbours]] - 15 to 20 px for our defocused stars, never below 10
- [[Sky background from an annulus, the outer radius, enough pixels and no neighbours, and the median of the ring]] - $S = \mathrm{median}$ of the ring, $F_\star = \sum (F_i - S)$
- [[Local sky background, valid only around its own star]] - one ring and one sky value per star
- [[Aperture Photometry and Optimal Aperture Selection]] — aperture summation, local sky background subtraction, and SNR optimization
- [[Curve of Growth in Stellar Photometry]] — flux vs aperture radius curves to determine total stellar flux and aperture corrections
- [[Differential Photometry and Comparison Star Selection]] — ensemble weighting algorithms to eliminate atmospheric transparency variations
- [[Airmass and Atmospheric Extinction Correction]] — Bouguer law, plane-parallel atmospheric extinction, and second-order color terms
- [[Python Class Architecture for Astronomical Pipelines]] — design patterns for encapsulating data arrays, error maps, and photometric methods
- [[Vega zero points, from a magnitude to a physical flux and a photon rate]] - A0 V stars have zero colour by definition, flux and photons for U, B, V equal to zero
- [[Operational definition of magnitude, the chain of mirrors, filter, detector and atmosphere]] - $N_e \propto \int F\,E\,R^{n}\,T\,\mathrm{QE}\,d\lambda$
- [[PSF set by the instrument, the spherical aberration of HST and the defocused triangular PSF of CHEOPS]] - a strange PSF is harmless once it is known
- [[Undersampled PSF and pixel phase, a star on the centre of a pixel or on the corner of four]] - large pixels of the HST cameras and the dependence on the position inside a pixel
- [[Aperture versus PSF photometry, isolated or crowded, unstable or stable PSF, cheap or expensive]] - the comparison table of slide 40, crowding, stability of the PSF and cost
- [[Laboratory Exercise - Star Centroiding and Aperture Photometry Pipeline]] — measuring stellar centroids and extracting aperture fluxes across observing runs
- [[Laboratory Exercise - Ground-Based Differential Photometry with TASTE]] — constructing differential transit light curves for TASTE observational datasets

---

## Block 5 — Space-Based Photometry and Time-Series Detrending

High-precision space photometry from TESS, target pixel files, and systematic detrending algorithms.

- [[Malavolta 08 - TESS Mission Architecture and Target Pixel Files]] — TESS orbital characteristics, cameras, sectors, MAST queries, and Target Pixel Files (TPF)
- [[Malavolta 09 - TESS Light Curve Processing and Systematic Correction]] — SAP vs PDCSAP flux, Cotrending Basis Vectors (CBVs), and quality flag filtering
- [[Malavolta 10 - Light Curve Filtering and Detrending Techniques]] — stellar activity, cadence-based vs time-window filters, biweight, and transit masking
- [[TESS Target Pixel Files and Custom Aperture Masks]] — pixel data structures, World Coordinate System (WCS) overlay, and custom mask definitions
- [[TESS SAP vs PDCSAP Flux and Cotrending Basis Vectors]] — simple aperture extraction vs systematic trend removal using basis vectors
- [[Running Median and Biweight Light Curve Filters]] — robust location estimators for time series flattening without edge degradation
- [[Light curve detrending glitches, window size overfitting, border effects and median granularity]] — window-size overfitting, half-window border transits, gap bridging and median step granularity
- [[Detrending TESS light curves with wotan, biweight against Huber spline and the window_length parameter]] — `wotan` setup, choosing `biweight` plus a second method and the changing meaning of `window_length`
- [[Checking a light curve filter, transit mask margin, scatter next to the transit and the median error as the overfitting test]] — 10 % transit-mask margin, scatter within one $T_{14}$ outside the mask, STD against median error as the overfitting test
- [[Savitzky-Golay Filtering for Stellar Time Series]] — local polynomial least-squares filtering and optimal window selection
- [[Gaussian Process Regression in Light Curve Detrending]] — non-parametric covariance modeling (Matérn, Quasi-Periodic, SHO kernels) for stellar activity
- [[Laboratory Exercise - TESS Target Pixel Extraction and Filtering]] — processing TESS TPFs, extracting light curves, and flattening out-of-transit trends

---

## Block 6 — Exoplanet Demographics, Transit Geometry, and Physical Modeling

Physical mechanisms of planetary transits, limb darkening, and analytical light curve computation.

- [[Piotto 01 - Exoplanet Detection and Demographics]] — detection methodologies, transit geometry, radial velocity complementarity, and planetary populations
- [[Piotto 02 - Atmospheric Characterization and Transit Spectroscopy]] — transmission spectroscopy, occultations, phase curves, and Rossiter-McLaughlin effect
- [[Malavolta 11 - Transit Geometry and Analytical Light Curve Modeling]] — transit parameters ($R_p/R_\star, a/R_\star, i, T_0, P$), Mandel & Agol analytical models, and exposure smearing
- [[Exoplanet Transit Geometry and Impact Parameter]] — geometric derivation of impact parameter $b$, inclination $i$, and orbit orientation
- [[Transit Depth and Ingress-Egress Timescales]] — total transit duration $T_{14}$, ingress/egress duration $T_{12}$, and relation to physical parameters
- [[Why transit contact times cannot be read off a real light curve, limb darkening and long exposures]] - the trapezoid of a uniform star, rounded by limb darkening and stretched by long exposures
- [[Transit forward model and its parameters, period, conjunction time, eccentricity, radius ratio, a over Rstar or stellar density, b or inclination]] - $P$, $T_c$, $e$, $\omega$, $R_p/R_\star$, $a/R_\star$ or $\rho_\star$, $b$ or $i$, limb darkening coefficients
- [[Time of inferior conjunction against the transit centre, equal only for circular orbits or the apsides along the line of sight]] - $T_c$ against $\tfrac12(t_1+t_4)$, equal for $e = 0$ or $\omega = 90^\circ, 270^\circ$
- [[Stellar Limb Darkening Laws]] — linear, quadratic, square-root, and 4-parameter non-linear stellar intensity profiles
- [[Limb darkening depends on wavelength, strong in the blue and weak in the infrared, so TASTE and TESS transits of the same planet differ]] - Planck ratio of hot and cool layers, about 20 in U against 2.4 in H, one set of coefficients per band
- [[Exposure Time Smearing in Transit Photometry]] — finite integration time effects, profile deformation, and Kipping numerical supersampling
- [[Transit Modeling with batman]] — Python implementation of the Mandel & Agol model, parameter structures, and fast light curve generation
- [[Limb Darkening Computation with ldtk]] — synthetic limb darkening calculation via PHOENIX stellar atmosphere grids and filter transmission profiles

---

## Block 7 — Bayesian Parameter Estimation, Likelihood Functions, and MCMC

Statistical parameter inference, Markov Chain Monte Carlo sampling, and convergence diagnostics.

- [[Malavolta 12 - Transit Parameter Estimation and Likelihood Optimization]] — joint likelihood formulation, initial guess optimization, and error scaling
- [[Malavolta 13 - Bayesian Statistics and Markov Chain Monte Carlo Sampling]] — Bayes theorem, prior distributions, emcee affine-invariant sampling, and corner plots
- [[Bayesian Inference and Bayes Theorem in Astronomy]] — posterior probability distribution, prior distributions, likelihood function, and Bayesian evidence
- [[Using scientific code responsibly - documentation, versions and notebook state]] — code is not a substitute for knowledge: documentation, pinned versions, notebook hidden state, tracebacks, and preprint versus published papers
- [[Coin toss binomial posterior and MAP estimate]] — the simplest worked Bayesian estimation: likelihood, flat prior, MAP, and error bar
- [[Marginalization and nuisance parameters]] — integrating out nuisance terms such as jitter and limb darkening from the joint posterior
- [[Laplace quadratic approximation of the posterior]] — curvature-based Gaussian error bars around the optimizer's best fit
- [[Prior wash-out and data domination]] — why informative data make the choice of prior matter less
- [[Uninformative priors and the principle of indifference]] — flat versus log-uniform priors and the parametrisation problem
- [[TASTE project transit timing variations and differential photometry]] — the Asiago TASTE campaign behind the first lab data set
- [[Prior Probability Distributions in Exoplanet Fitting]] — uninformative uniform, log-uniform (Jeffreys), and Gaussian informative priors
- [[Likelihood Function for Photometric Time Series]] — Gaussian likelihood, $\chi^2$ equivalence, and photometric jitter variance terms
- [[Metropolis-Hastings Algorithm]] — proposal distributions, detailed balance, acceptance probability, and Markov chain progression
- [[Goodman-Weare Affine Invariant Ensemble Sampler]] — ensemble walker dynamics, stretch moves, affine invariance, and computational scaling
- [[Affine-Invariant Ensemble MCMC with emcee]] — setting up walkers, log-probability definitions, and sampling execution
- [[MCMC Convergence Diagnostics and Autocorrelation Analysis]] — integrated autocorrelation time $\tau$, burn-in rejection, and Gelman-Rubin $\hat{R}$
- [[Marginalized Posterior Distributions and Corner Plots]] — 1D/2D posterior projections, credible intervals ($16\%, 50\%, 84\%$), and parameter degeneracies
- [[Laboratory Exercise - Joint Transit Modeling and MCMC Analysis]] — simultaneous Bayesian fitting of TASTE ground-based and TESS space-based light curves

---

## WASP-12 b Report Companion & Atomic Zettels (TASTE + TESS, Dec 2026)

Complete walkthrough, derivations, tables, sensitivity tests, 15-minute oral outline, and defense Q&A in WASP-12 b Report Companion, every section and every choice explained (`~/Documents/Projects/Code/Astrolab/5_report/main.pdf`).

- [[Mean period from a joint fit of a decaying orbit, and why it cannot predict later transits]]
- [[Linear against quadratic ephemeris, the O-C diagram and the Delta BIC of a decaying orbit]]
- [[Tidal orbital decay, the constant phase lag model and the modified stellar quality factor Q prime]]
- [[Orbital decay against apsidal precession and the Roemer effect, what occultations and radial velocities tell apart]]
- [[Same night, two pipelines, our Asiago mid-transit time against TASTE V]]
- [[Literature comparison in units of sigma, and what a 3 sigma difference means]]
- [[Limb darkening prior against the radius ratio, why a different table moves k by 1.8 sigma]]
- [[Third light in a transit, CROWDSAP and the M-dwarf pair of WASP-12]]
- [[Degeneracy of scaled semi-major axis, inclination and impact parameter at fixed transit duration]]
- [[Roche lobe filling of a hot Jupiter, the Eggleton formula and WASP-12 b]]
- [[Occultation of WASP-12 b found in the TESS fit residuals]]
- [[Choosing the aperture and the reference stars from the scatter outside the transit]]
- [[Own biweight detrending of TESS SAP flux against PDCSAP, the window and the effect on the depth]]
- [[Noise budget of a ground-based transit, photon noise, scintillation with the Osborn factor and the unexplained part]]
- [[Testing transit residuals, mean, scatter over error, the Kolmogorov-Smirnov test and what it misses]]
- [[Red noise factor beta from binned residuals, and the corrected error of a mid-transit time]]

---

## Literature & Primary Sources

- Course notebooks of Prof. Malavolta (2026), PDF exports in `05_Projects/Astrolab`: lecture01_bias_analysis.pdf, lecture02_flat_analysis.pdf, lecture03_science_analysis.pdf, lecture04_centroid_measurement.pdf, lecture05_aperture_photometry.pdf, lecture06_python_classes.pdf, lecture07_differential_photometry.pdf
- Slides of Prof. Piotto: 2026-10-13 lecture_13_10_2026.pdf, 2026/2027 report guidelines Lecture 02 - Report instructions.pdf, plus 2025/2026 slides and TESS/modelling PDFs in `02_Literature/Book/ASTROPHYSICS LABORATORY 2/`: Lesson 00 - Course Introduction.pdf, Lesson 01 - Linux and Python Introduction.pdf, lecture_laboratory_30_09_2025.pdf, lecture_laboratory_07_10_2025.pdf, lecture_08_10_2025.pdf, lecture01_TESS_target_pixel_files.pdf, lecture02_TESS_lightcurve_file.pdf, lecture03_TESS_filtering.pdf, 2026 notebooks lecture01_TESS_target_pixel_files.pdf and lecture03_TESS_lightcurve_filtering.pdf, Filtering methods.pdf, Light curve modelling.pdf, Lesson 10 - MCMC.pdf, Report instructions.pdf

Canonical and modern arXiv astro-ph.EP / astro-ph.IM benchmark papers underlying the transit modeling, detrending, and limb-darkening techniques above.

- [[Mandel_Agol_2002_Analytic_Transit_Light_Curves\|Mandel & Agol (2002) — Analytic Light Curves for Planetary Transit Searches]] — elliptic-integral transit light curve formalism
- [[Foreman-Mackey_2017_Celerite_Scalable_GP\|Foreman-Mackey et al. (2017) — Fast and Scalable GP Modeling with celerite]] — $\mathcal{O}(N)$ Gaussian Process regression for light-curve detrending
- [[Kipping_2013_Efficient_Limb_Darkening_Sampling\|Kipping (2013) — Efficient, Uninformative Sampling of Limb Darkening Coefficients]] — $(q_1,q_2)$ reparametrization for MCMC limb-darkening priors
- [[Collins_2017_Transit_Timing_WASP-12b_Qatar-1b\|Collins et al. (2017) — TTV Measurements of WASP-12 b & Qatar-1 b]] — 2009–2015 reference ephemeris, 22 timing points, $1''$ M-dwarf pair dilution
- [[Patra_2017_Apparently_Decaying_Orbit_WASP-12b\|Patra et al. (2017) — The Apparently Decaying Orbit of WASP-12 b]] — constant phase-lag decay $\dot{P}=-29\pm3\,\mathrm{ms\,yr^{-1}}$ vs apsidal precession
- [[Yee_2020_Orbit_of_WASP-12b_is_Decaying\|Yee et al. (2020) — The Orbit of WASP-12 b Is Decaying]] — Spitzer occultations + RVs rule out precession & Rømer ($\Delta\mathrm{BIC}=22.3$)
- [[Turner_2021_Decaying_Orbit_WASP-12b_TESS\|Turner et al. (2021) — Decaying Orbit of WASP-12 b with TESS]] — Sector 20 space-based confirmation of orbital decay
- [[Wong_2022_TESS_Revisits_WASP-12\|Wong et al. (2022) — TESS Revisits WASP-12]] — Sectors 20 & 43–45, $\dot{P}=-29.81\pm0.94\,\mathrm{ms\,yr^{-1}}$, $466\pm35\ \mathrm{ppm}$ occultation
- [[Leonardi_2024_TASTE_V_WASP-12b_Orbital_Decay\|Leonardi et al. (2024) — TASTE V Orbital Decay in WASP-12 b]] — 28 TASTE light curves incl. 2013 Feb 4 night 13, HARPS-N $M_\star/R_\star$, $Q'_\star=2.13\times10^5$

---

## Cross-Course Connections

- [[Exoplanetary_Astrophysics_MOC]] — planetary formation, migration, interior structure, and atmospheric dynamics
- [[Observational_Astrophysics_MOC]] — ground-based telescope instrumentation, atmospheric seeing, and optical systems
- [[Lab_High-Energy_MOC]] — X-ray detectors, photon counting, Poisson statistics, and forward folding
- [[Astronomical_Spectroscopy_MOC]] — stellar atmospheric parameters ($T_{\text{eff}}, \log g, [\text{Fe}/\text{H}]$) used to constrain limb darkening
- [[Mathematical_Numerical_Methods_MOC]] — $\chi^2$ minimization, Levenberg-Marquardt, spline interpolation, and Monte Carlo integration


---

## Master Figure Index (Astrophysics Laboratory 2)

> Course assets are pages or crops from the course material (`lab2_*`), and WASP-12 b report figures (`report_*.png`) are exported at 130 dpi from `Astrolab/5_report/figures/` (notebook pipelines plus $O-C$ diagram). Slides that were only section titles or off topic were removed on 2026-10-27.

| Asset | What it shows | Source | Used in |
| :--- | :--- | :--- | :--- |
| `report_field.png` | Calibrated Asiago WASP-12 field & 7 px / 13–20 px apertures | Report Fig. 1 | [[Choosing the aperture and the reference stars from the scatter outside the transit]] |
| `report_night.png` | Asiago observing conditions, airmass, sky, drift, clouds | Report Fig. 2 | [[Noise budget of a ground-based transit, photon noise, scintillation with the Osborn factor and the unexplained part]] |
| `report_differential.png` | Differential light curve per reference star and sum | Report Fig. 3 | [[Choosing the aperture and the reference stars from the scatter outside the transit]] |
| `report_tess_sector.png` | TESS Sector 20 SAP flux and masked biweight detrending | Report Fig. 4 | [[Own biweight detrending of TESS SAP flux against PDCSAP, the window and the effect on the depth]] |
| `report_taste_fit.png` | Asiago joint transit fit and residuals | Report Fig. 5 | [[Testing transit residuals, mean, scatter over error, the Kolmogorov-Smirnov test and what it misses]] |
| `report_tess_fold.png` | Folded 21 TESS transits and residuals | Report Fig. 6 | [[Red noise factor beta from binned residuals, and the corrected error of a mid-transit time]] |
| `report_corner.png` | Joint 5-parameter corner plot vs Collins et al. (2017) | Report Fig. 7 | [[Mean period from a joint fit of a decaying orbit, and why it cannot predict later transits]] |
| `report_oc.png` | $O-C$ orbital decay diagram (own + Collins + Leonardi + Wong) | Report Fig. 8 | [[Linear against quadratic ephemeris, the O-C diagram and the Delta BIC of a decaying orbit]] |
| :--- | :--- | :--- | :--- |
| `lab2_lightcurve_p02.png` | Transit geometry | Light curve modelling.pdf, p. 2 | [[Malavolta 09 - TESS Light Curve Processing and Systematic Correction]] |
| `lab2_filter_p03.png` | A simple median filter | Filtering methods.pdf, p. 3 | [[Malavolta 10 - Light Curve Filtering and Detrending Techniques]] |
| `lab2_transit_model_p01.png` | Transit model notebook, page 1 | analysis01_transit_model.pdf, p. 1 | [[Malavolta 11 - Transit Geometry and Analytical Light Curve Modeling]] |
| `lab2_transit_model_p02.png` | Transit model notebook, page 2 | analysis01_transit_model.pdf, p. 2 | [[Malavolta 11 - Transit Geometry and Analytical Light Curve Modeling]] |
| `lab2_transit_model_p03.png` | Transit model notebook, page 3 | analysis01_transit_model.pdf, p. 3 | [[Malavolta 11 - Transit Geometry and Analytical Light Curve Modeling]] |
| `lab2_transit_fit_p01.png` | Transit fit notebook, page 1 | analysis02_transit_fit.pdf, p. 1 | [[Malavolta 12 - Transit Parameter Estimation and Likelihood Optimization]] |
| `lab2_transit_fit_p02.png` | Transit fit notebook, page 2 | analysis02_transit_fit.pdf, p. 2 | [[Malavolta 12 - Transit Parameter Estimation and Likelihood Optimization]] |
| `lab2_mcmc_p02.png` | Some terminology | Lesson 10 - MCMC.pdf, p. 2 | [[Malavolta 13 - Bayesian Statistics and Markov Chain Monte Carlo Sampling]] |
| `lab2_mcmc_p05.png` | Bayesian formalism | Lesson 10 - MCMC.pdf, p. 5 | [[Malavolta 13 - Bayesian Statistics and Markov Chain Monte Carlo Sampling]] |
| `lab2_mcmc_p08.png` | Computation of the likelihood (2) | Lesson 10 - MCMC.pdf, p. 8 | [[Malavolta 13 - Bayesian Statistics and Markov Chain Monte Carlo Sampling]] |

---

## Professors Luca Malavolta & Giampaolo Piotto Oral Exam Defense Preparation Matrix

| Exam Question | Governing Equation(s) | Blackboard Derivation Flow & Strategy | Professor Trap Points & Pitfalls |
| :--- | :--- | :--- | :--- |
| **1. Contact Times, Transit Geometry, and Stellar Density Inversion** | $b = \frac{a \cos i}{R_\ast} \frac{1-e^2}{1+e\sin\omega}$<br>$\rho_\ast = \frac{3\pi}{G P^2} \left(\frac{a}{R_\ast}\right)^3$ | 1. Draw the projected star-planet disk geometry at 1st ($t_1$), 2nd ($t_2$), 3rd ($t_3$), and 4th ($t_4$) contact.<br>2. Derive total duration $T_{14} = \frac{P}{\pi} \arcsin\left[\frac{R_\ast}{a} \frac{\sqrt{(1+k)^2 - b^2}}{\sin i}\right]$ where $k = R_p/R_\ast$.<br>3. Derive flat bottom duration $T_{23} = \frac{P}{\pi} \arcsin\left[\frac{R_\ast}{a} \frac{\sqrt{(1-k)^2 - b^2}}{\sin i}\right]$.<br>4. Substitute Kepler's third law $a^3 = \frac{G M_\ast P^2}{4\pi^2}$ into $(a/R_\ast)^3$ to prove that transit light curves directly measure mean stellar density $\rho_\ast$ independently of stellar models. | **Trap**: Assuming circular orbits without caveat ($e \ne 0$ dramatically alters contact durations); claiming transit depth is exactly $(R_p/R_\ast)^2$ without correcting for limb darkening. |
| **2. Mandel & Agol Analytic Formulation and Elliptic Integrals** | $F(z, p) = 1 - \frac{1}{4\Omega} \int \int I(r) dA$<br>$I(\mu) = 1 - u_1(1-\mu) - u_2(1-\mu)^2$ | 1. Define projected normalized separation $z = d/R_\ast$ and radius ratio $p = R_p/R_\ast$.<br>2. Divide parameter space into 3 regimes: out of transit ($z > 1+p$), partial occultation ($\lvert 1-p\rvert < z \le 1+p$), and complete immersion ($z \le 1-p$).<br>3. For uniform disk ($u_1 = u_2 = 0$), derive area of intersection using geometric circular segment formulas.<br>4. Introduce quadratic limb darkening and show how green's theorem converts surface integral into line integrals evaluated with complete elliptic integrals $\mathcal{K}(k), \mathcal{E}(k), \Pi(n, k)$.<br>5. Explain exposure time smearing and the necessity of supersampling numerical integration. | **Trap**: Failing to account for exposure time smearing in long-cadence observations (e.g. 30-minute Kepler / TESS FFIs), which artificially suppresses transit depth and smears ingress/egress slopes. |
| **3. Correlated Red Noise and Gaussian Process Modeling** | $K_{ij} = k(t_i, t_j) + \sigma_i^2 \delta_{ij}$<br>$\ln \mathcal{L} = -\frac{1}{2}\mathbf{r}^T K^{-1} \mathbf{r} - \frac{1}{2}\ln\|K\| - \frac{N}{2}\ln(2\pi)$ | 1. Define white noise ($\sigma^2 \delta_{ij}$) vs correlated red noise (time-dependent covariance matrix $K_{ij}$).<br>2. Formulate the Matérn-3/2 kernel $k(\tau) = \sigma^2 (1 + \frac{\sqrt{3}\tau}{\rho})\exp(-\frac{\sqrt{3}\tau}{\rho})$ and Quasi-Periodic kernel.<br>3. Write the GP marginal log-likelihood and explain the inversion cost $\mathcal{O}(N^3)$ and $\mathcal{O}(N)$ acceleration via `celerite`.<br>4. Demonstrate how GP hyperparameters $(\sigma, \rho, P_{\mathrm{rot}})$ are simultaneously sampled with physical transit parameters to avoid absorbing the transit signal. | **Trap**: Allowing GP flexibility to overfit and swallow the transit signal; selecting inappropriate prior bounds on the GP correlation length $\rho$. |
| **4. Affine-Invariant MCMC Sampling and Parameter Degeneracies** | $\theta_j(t+1) = \theta_k(t) + Z [\theta_j(t) - \theta_k(t)]$<br>$g(z) \propto \frac{1}{\sqrt{z}}, z \in [1/a, a]$ | 1. Explain why standard Metropolis-Hastings fails in high-dimensional anisotropic parameter spaces.<br>2. Derive the affine-invariance property: invariance under linear transformations $\theta' = A \theta$, enabling efficient sampling of degenerate parameter valleys.<br>3. Detail the ensemble stretch move implemented in `emcee`.<br>4. Discuss the physical degeneracy between impact parameter $b$ and scaled semi-major axis $a/R_\ast$ (or inclination $i$).<br>5. State convergence criteria: integrated autocorrelation time $\tau_f$ and requirement $N_{\mathrm{steps}} > 50 \tau_f$. | **Trap**: Stopping MCMC before chains have mixed ($N_{\mathrm{steps}} < 10 \tau$); failing to discard the burn-in phase; treating correlated posterior samples as independent points. |
| **5. CCD Calibration Flow and Error Budget (Piotto, 13 October)** | $S^{\rm corr} = \frac{S - B}{f}$, $f = \frac{F - B}{\langle F - B\rangle}$<br>$\sigma_e = \sqrt{g\,N_{\rm ADU} + \sigma_{\rm RON}^{2}}$ | 1. List the frames, science, bias (0 s), dark (same exposure, shutter closed), flat (uniform light, same filter).<br>2. Bias frame gives the offset from its mean and the readout noise from its scatter.<br>3. Subtract, normalise the flat to one, divide.<br>4. Convert ADU to electrons with the gain before the square root.<br>5. Propagate with $\sigma_F^{2} = \sum_i (\partial F/\partial x_i\,\sigma_i)^{2}$, master frames from 30 exposures. | **Trap**: square root of the ADU instead of the electrons. Dividing by a flat that is not normalised. A flat in the wrong filter. Calling a one sided trail saturation (it is charge transfer, saturation bleeds on both sides). |
| **6. From Counts to Magnitudes, PSF and Photometry Method (Piotto, 13 October)** | $m_1 - m_2 = -2.5\log_{10}\frac{F_1}{F_2}$<br>$\theta = 1.22\,\lambda/D$ | 1. Pogson law as a differential definition, colour index and the A0 V convention.<br>2. Zero points link a magnitude to a flux and a photon rate.<br>3. Counts are the integral of $F\,E\,R^{n}\,T\,\mathrm{QE}$.<br>4. A star is the diffraction pattern widened by seeing and by the optics.<br>5. Aperture photometry for isolated stars, PSF fitting for crowded or undersampled images.<br>6. Differential photometry with comparison stars close in position, brightness and colour. | **Trap**: 10 magnitudes are a factor $10^{4}$. Zero colour of Vega is a convention. Aperture sums fail in crowded fields. Comparison stars of a different colour leave a trend with airmass. |
| **7. From a FITS File to a Calibrated Array (Malavolta, 14 October)** | $\eta = \frac{t_{\rm exp}}{t_{\rm exp}+t_{\rm read}}$<br>`shape = (NAXIS2, NAXIS1)` | 1. FITS as HDUs, header and data, the primary HDU.<br>2. Read gain, readout noise, exposure time and JD from the header, with units from the comments.<br>3. Convert JD to calendar time, then to BJD for timing.<br>4. Take the data as a numpy array, convert to float.<br>5. Explain the size of the frame by the readout window and the duty cycle.<br>6. Show the frame with `origin='lower'` and labelled axes. | **Trap**: swapping rows and columns. Subtracting unsigned integers. Using JD instead of BJD for transit times. Showing an image upside down. Keyword names that differ between instruments. |
| **8. Error Propagation and the Master Bias (Malavolta, 21 October)** | $\sigma_f^2 = \sum_i \left(\frac{\partial f}{\partial x_i}\right)^2\sigma_i^2$<br>$\left(\frac{\sigma_{a/b}}{a/b}\right)^2 = \left(\frac{\sigma_a}{a}\right)^2 + \left(\frac{\sigma_b}{b}\right)^2$<br>$\sigma_{\bar B} = \sigma_{\rm RON}/\sqrt{N}$ | 1. Write the general rule and state the two assumptions, independence and Gaussian white noise (he called this an exam question).<br>2. Derive the average, $\frac{1}{n}\sqrt{\sum\sigma_i^2}$, and sums and differences in quadrature.<br>3. Derive the ratio and divide by $f^2$ to get relative errors.<br>4. Apply it to 30 bias frames, $\sigma_{\rm RON}/\sqrt{30}$.<br>5. Explain the median stack, the column profile and why the overscan fails with a gradient.<br>6. Compare the three estimates of the master bias error and say which one is wrong and why. | **Trap**: forgetting the square. Subtracting errors in a difference. Statistics on ADU instead of electrons. `np.median` without `axis=0`. Claiming the master bias lowers the readout noise of the science frames. Using the scatter of the master bias frame as its error when it has a gradient. |
| **9. Barycentric Time and the Photocentre (Malavolta, 4 November)** | $\mathrm{BJD_{TDB}} = t_{\rm mid,TDB} + \frac{\vec r\cdot\hat n}{c}$<br>$\lvert\Delta t\rvert_{\max} \simeq 8.3\,\mathrm{min}\cos\beta$<br>$x_c = \frac{\sum x_iF_i}{\sum F_i}$ | 1. Name the two problems of a header JD, the place (observatory, not barycentre) and the scale (UTC with leap seconds).<br>2. Draw the Earth at two points of the orbit, derive the 16 min difference and the role of the ecliptic latitude.<br>3. Explain TDB as a uniform scale and why $\mathrm{BJD_{TDB}}$ is the standard.<br>4. List the inputs, site, target with proper motion and parallax, mid-exposure time.<br>5. Explain why the star drifts, why a defocused star is a donut, and the iterative flux-weighted centroid. | **Trap**: BJD_UTC, or JD at the start of the exposure. Declination instead of ecliptic latitude for the amplitude. A J2000 position without proper motion. Fitting a Gaussian to a donut. A centroid that starts too far off or includes bright sky. |
| **10. The Master Flat and Its Error (Malavolta, flat notebook)** | $n_i = \mathrm{median}_{\rm box}(D_i)$, $f_i = D_i/n_i$<br>$\sigma_{D_i}^2 = \sigma_{\rm RON}^2 + \sigma_B^2 + D_i$<br>$\sigma_{\bar f} = \frac{1}{N}\sqrt{\sum_i \sigma_{D_i}^2/n_i^2}$ | 1. List what the flat corrects and why one flat per filter, dome against sky flats.<br>2. Debias each flat in electrons, take the median of a central box as the factor.<br>3. Show the factors drift (lamp voltage), so normalise each frame **before** the median.<br>4. Three error terms in quadrature, photon noise on the debiased counts, divide by the factor.<br>5. Approximate the median by the mean and derive $\sqrt{\sum\sigma_i^2}/N$ from the propagation rule.<br>6. Order of magnitude, 0.4% per frame, under 0.1% for 30 frames. | **Trap**: median before normalising. Photon noise with the bias still in. Forgetting the square root of the sum. Comparing the scatter of box medians with $\sqrt{\bar f}$ of one pixel. Any wrong statement about the normal distribution (the professor fails it). |

---

## Essential Formulas Quick Sheet (Astrophysics Lab 2)

- **Impact Parameter**: $b = \frac{a \cos i}{R_\ast} \left(\frac{1-e^2}{1+e\sin\omega}\right)$
- **Transit Depth (approximate)**: $\Delta F \approx \left(\frac{R_p}{R_\ast}\right)^2$
- **Total Duration**: $T_{14} \approx \frac{P}{\pi} \frac{R_\ast}{a} \sqrt{(1 + R_p/R_\ast)^2 - b^2} \frac{1}{\sin i}$
- **Stellar Density**: $\rho_\ast = \frac{3\pi}{G P^2} \left(\frac{a}{R_\ast}\right)^3$
- **Quadratic Limb Darkening**: $\frac{I(\mu)}{I(1)} = 1 - u_1(1-\mu) - u_2(1-\mu)^2$ with $\mu = \cos\theta$
- **Autocorrelation Time Convergence**: $N_{\mathrm{samples}} \ge 50 \tau_{\mathrm{int}}$
- **Photon Noise in ADU**: $N_e = g\,N_{\rm ADU}$, $\sigma_{\rm ADU} = \sqrt{N_{\rm ADU}/g}$
- **Saturation Ceiling**: $N_{\rm sat} = \min\left(N_{\rm FW}/g,\ 2^{n}\right)$ with $2^{16} = 65\,536$
- **Bias and Readout Noise**: $\bar B = \langle B_i\rangle$, $\sigma_{\rm RON}[e^-] = g\,\mathrm{std}(B_i)$, $\sigma_{\rm master\ bias} = \sigma_{\rm RON}/\sqrt{N}$
- **Normalised Flat and Calibrated Pixel**: $f_i = \frac{F_i - B_i}{\langle F - B\rangle}$, $S_i^{\rm corr} = \frac{S_i - B_i}{f_i}$
- **Error Propagation**: $\sigma_F^{2} = \sum_i \left(\frac{\partial F}{\partial x_i}\sigma_i\right)^{2}$
- **Pogson Law**: $m_1 - m_2 = -2.5\log_{10}(F_1/F_2)$, 5 mag is a factor 100
- **Photon Zero Point**: $N_{\rm ph} = F_\lambda\,\lambda/(hc)$, about 1000 photons cm$^{-2}$ s$^{-1}$ Å$^{-1}$ at $V = 0$
- **Diffraction Limit**: $\theta = 1.22\,\lambda/D$
- **Aperture Photometry**: $N_\star = \sum_{\rm aperture} N_i - n_{\rm pix}\langle N_{\rm sky}\rangle$
- **Duty Cycle**: $\eta = t_{\rm exp}/(t_{\rm exp}+t_{\rm read})$, 5 s and 5 s give 50%, half the rows read gives 67%
- **FITS to numpy**: `(NAXIS1, NAXIS2) = (columns, rows)`, `data.shape = (rows, columns)`, pixel `data[y, x]`
- **Error Propagation**: $\sigma_f^2 = \sum_i (\partial f/\partial x_i)^2\sigma_i^2$, sums $\sqrt{\sigma_1^2+\sigma_2^2}$, ratios and products $(\sigma_f/f)^2 = (\sigma_a/a)^2 + (\sigma_b/b)^2$
- **Master Bias Error**: $\sigma_{\bar B} = \sigma_{\rm RON}/\sqrt{N}$, $7.60/\sqrt{30} = 1.39$ e on our frames, 30 to 60 frames gains only $\sqrt 2$
- **Barycentric Time**: $\mathrm{BJD_{TDB}} = (\mathrm{JD_{start}} + t_{\rm exp}/2)_{\rm TDB} + \vec r\cdot\hat n/c$, light travel time up to $499\,\mathrm{s}\cos\beta \simeq 8.3$ min
- **Photocentre**: $x_c = \sum_i x_iF_i/\sum_i F_i$, $y_c = \sum_i y_iF_i/\sum_i F_i$ over pixels within $r$ of the guess, iterated
- **Flat normalisation**: $n_i = \mathrm{median}(D_i[y_0{:}y_1, x_0{:}x_1])$ over a central 50 by 50 box, `np.median(stack[:, y0:y1, x0:x1], axis=(1, 2))`
- **Master Flat Error**: $\sigma_{D_i} = \sqrt{\sigma_{\rm RON}^2 + \sigma_B^2 + D_i}$, $\sigma_{\bar f} = \sqrt{\sum_i(\sigma_{D_i}/n_i)^2}/N$
- **Poisson**: $\langle k\rangle = \mathrm{Var}(k) = \lambda$, normal with $\sigma = \sqrt\lambda$ for large $\lambda$
