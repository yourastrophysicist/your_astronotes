---
layout: "default"
title: "Laboratory Report Guidelines and Scientific Writing"
---
# Laboratory Report Guidelines and Scientific Writing


> **Prof sources**: Lecture 02 - Report instructions.pdf (2026/2027, 8 slides) and Report instructions.pdf (2025/2026, 8 slides)

*Astrophysics Laboratory 2, Prof. Luca Malavolta & Prof. Giampaolo Piotto*  
*Index: [[Astrophysics_Laboratory_2_MOC]]*

---

## Manuscript Requirements and Format


The final deliverable for Astrophysics Laboratory 2 is an authentic scientific research paper:
- **Format**: Astronomy & Astrophysics (A&A) 2-column LaTeX manuscript (using the official A&A Overleaf template `aa.cls`), following A&A guidelines (`https://www.aanda.org/for-authors/author-information/paper-organization` and `https://www.aanda.org/for-authors/language-editing/1-introduction`).
- **Length Constraints**: strictly maximum 15 pages (including references) and maximum 10 figures.
- **Report Submission**: by email in PDF format to Prof. Malavolta **5 days before the exam** (**Sun 24 Jan 2027** for the target **Fri 29 Jan 2027** exam, to ask/confirm with Prof. Malavolta; **Sun 14 Feb 2027** for the 19 Feb backup).
- **Oral Presentation**: **15 minutes maximum**. The presentation (PDF or PowerPoint) must be sent by email to Prof. Malavolta **in the morning of the exam, before it begins** (no links to online presentations or online documents).
- **Software Citation**: every data reduction and analysis code must be properly referenced following the instructions on the code webpages and documentation (`astropy`, `batman`, `ldtk`, `emcee`, `corner`, `jplephem`, `wotan`, `scipy`, `numpy`, `matplotlib`).

---

## Structure of the Research Report


Slide 3 suggests six sections (Introduction around 1 page, Dataset description, TASTE data analysis, TESS data analysis, Fit of the light curves, Results and conclusions), noting that you can add sections or rearrange the structure with clear logic. Below is the expanded outline for our WASP-12 b analysis:

### 1. Title, Abstract, and Keywords


- Concise, descriptive title identifying target exoplanet, instrumentation, and core measurement.
- Structured abstract: Context, Aims, Methods, Results, Conclusions.
- Standard A&A keywords (e.g., `planets and satellites: individual: HAT-P-44 b`, `techniques: photometric`, `methods: data analysis`).

### 2. Introduction ($\,\sim 1\text{ page}$)


- Astrophysical motivation: exoplanet demographics, atmospheric scale height, or transit timing variations.
- Discovery history of the target exoplanet.
- Host star properties ($T_{\text{eff}}, \log g, [\text{Fe}/\text{H}], M_\star, R_\star$).
- Published literature parameters and open questions.

### 3. Observations and Datasets


- **Ground-Based Observations (TASTE)**:
	- Telescope: 1.82m Copernico Telescope at Cima Ekar (Asiago, Italy).
	- Detector specifications: CCD format, pixel scale, gain ($e^-/\text{ADU}$), readout noise.
	- Observing log: date, duration, filter (e.g., Sloan $r'$), exposure time, cadence, weather conditions, airmass range.
- **Space-Based Observations (TESS)**:
	- Mission overview, sectors observed, camera and CCD numbers.
	- Cadence (2-minute or 20-second), target pixel files, pipeline data provenance.

### 4. Ground-Based Photometry Pipeline


- Calibration protocol: master bias creation, readout noise measurement, master flat creation, vignetting and dust mapping.
- Science frame reduction and pixel variance propagation equations.
- Cosmic ray rejection with Astro-SCRAPPY.
- Time conversion: UTC to $BJD_{\text{TDB}}$ using `jplephem`.
- Star identification, coordinate alignment, centroiding algorithms, and tracking drift.
- Aperture photometry: sky background estimation, curve of growth, optimal aperture radius selection.
- Differential photometry: comparison stars selection, ensemble weighting, airmass detrending, and light curve extraction.

### 5. TESS Light Curve Extraction and Filtering


- TPF inspection, pipeline aperture mask vs custom threshold mask.
- SAP vs PDCSAP comparison.
- Quality flag filtering (excluding momentum dumps, attitude tweaks).
- Out-of-transit stellar activity detrending and transit masking protocol.

### 6. Transit Modeling and Bayesian MCMC Analysis


- Analytical transit model (`batman`) setup and parameterization.
- Limb darkening coefficients from PHOENIX models (`ldtk`) and prior formulations.
- Joint likelihood definition combining TASTE and TESS.
- MCMC implementation (`emcee`): walker configuration, burn-in removal, autocorrelation time convergence proof.
- Corner plot presentation and discussion of parameter degeneracies ($a/R_\star$ vs $i$).

### 7. Results and Discussion


- Final parameter table: $R_p / R_\star, a / R_\star, i, b, T_{14}, T_0, P$, with $1\sigma$ credible intervals.
- Physical planetary parameters derived using host star mass and radius ($R_p [R_J], M_p [M_J], \bar{\rho}_p [\text{g cm}^{-3}], g_p [\text{m s}^{-2}], T_{\text{eq}} [\text{K}]$).
- Comparison with published discovery papers.
- Transit Timing Variation (TTV) analysis: observed minus calculated ($O - C$) transit epoch diagram.

### 8. Conclusions


- Summary of empirical findings and evaluation of observational precision achieved.

---

## Mistakes to Avoid (Slides 4 to 6)


- **Plots**: always show error bars (semi-transparent as in the notebooks, or for uniform TESS errors a single bottom-right point labelled "representative value for error bars"), always include a residuals panel, and make all axis labels and units explicit.
- **Definitions and units**: define every variable symbol and its unit whenever it appears.
- **Speak science, not code**: write in physical terms (e.g., differential flux as target star flux divided by reference star flux), never script filenames or column indices. Never write "we created a plot" (use plotted, computed, calculated).
- **Quantitative fit evaluation**: never write "the fit looks good". Report residual mean, residual standard deviation relative to the measurement errors, and a statistical normality check such as a Kolmogorov-Smirnov test.
- **Precision and units**: quote 2 significant figures on uncertainties, match decimal places including trailing zeros (e.g., $P = 1.362300 \pm 0.000058\ \text{d}$; exponential notation allowed on the error only if not abused), and always include units. Every value needs an uncertainty except specific cases (BLS period/transit time, peak values such as SDE peak period).

## Correlations and Literature Comparison (Slides 7 to 8)


- **Parameter correlations**: Pearson and Spearman coefficients measure linear and monotonic correlations. Transit parameter posteriors are naturally correlated, so either compute them automatically across combinations or report only the most evident pairs.
- **Sigma tension**: compare our value $x_2 \pm \sigma_2$ with literature $x_1 \pm \sigma_1$ via $s = (x_2 - x_1)/\sqrt{\sigma_2^2 + \sigma_1^2}$. Differences exceeding $\pm 3\sigma$ indicate inconsistency between estimates.

---

## Related Notes


- [[Lesson 00 - Course Overview and Research Methodology]]
- [[Astrophysics Lab 2 Report Specifications and AA Format]]

## Linked References


- [[Astrophysics Lab 2 Report Specifications and AA Format]]
- [[Astrophysics_Laboratory_2_MOC]]
