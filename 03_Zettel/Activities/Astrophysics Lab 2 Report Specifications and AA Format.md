---
layout: "default"
title: "Astrophysics Lab 2 Report Specifications and AA Format"
---
# Astrophysics Lab 2 Report Specifications and AA Format

Official structural and presentation specifications for the final exam research paper for Astrophysics Laboratory 2.

## Formal Guidelines
- **Template**: Astronomy & Astrophysics 2-column LaTeX format (use the A&A Overleaf template `aa.cls`), following A&A guidelines (`https://www.aanda.org/for-authors/author-information/paper-organization` and `https://www.aanda.org/for-authors/language-editing/1-introduction`).
- **Page Budget**: strictly maximum 15 pages total, including references (and any appendices).
- **Figure Limit**: maximum 10 figures.
- **Software Citation**: all codes must be properly referenced, following the instructions on the code webpages and documentation (`astropy`, `batman-package`, `ldtk`, `emcee`, `corner`, `jplephem`, `wotan`, `scipy`, `numpy`, `matplotlib`).
- **Report Submission**: by email in PDF format to Prof. Malavolta **5 days before the exam** (target exam Fri 29 Jan 2027, to ask/confirm with Prof. Malavolta, so report due **Sun 24 Jan 2027**; backup exam Fri 19 Feb 2027 gives Sun 14 Feb 2027).
- **Oral Presentation**: **15 minutes maximum**. The slides (PDF or PowerPoint) must be sent by email to Prof. Malavolta **in the morning of the exam, before it begins** (no links to online presentations or online documents).

## Suggested Structure (2026 Deck, Slide 3)
Prof. Malavolta lists six core sections as a suggestion (additional sections or a reordered structure are allowed if there is clear logic behind it):
1. Introduction (suggested: around 1 page)
2. Dataset description
3. TASTE data analysis
4. TESS data analysis
5. Fit of the light curves
6. Results and conclusions

## Mistakes to Avoid (2026 Deck, Slides 4 to 6)
- **Plots and error bars**: never omit error bars, never omit a residuals plot, and never leave axis labels or units unclear. You can use semi-transparent error bars (see course notebooks); if all points share the same error (as in TESS data), plot a single point with its error bar in the bottom-right corner labelled "representative value for error bars" (follow literature examples).
- **Variable definitions and units**: define every symbol in equations and text, together with its measurement unit (never leave bare numbers like $X_c$, $Y_c$, $R$ unexplained).
- **Speak science, not code**: describe physical quantities (for example, "the differential flux is equal to the flux of the target star divided by the flux of the reference star"), never column numbers or output filenames (`col1/col2`, `sentinel.dat`). Never write "we created a plot"; use "plotted", "computed", or "calculated".
- **Quantitative claims**: back up every claim with statistics, never vague phrases like "the fit looks good" or "nothing seems wrong". Quote the mean and standard deviation of the residuals compared with the associated errors, and run a normality check such as a Kolmogorov-Smirnov test.
- **Significant figures and uncertainties**: traditionally quote 2 significant figures on the error, matching the decimal places in the value and error including trailing zeros (for example $P = 1.362300 \pm 0.000058\ \text{d}$, or exponential notation for the error only without abusing it, $P = 1.362300 \pm 5.8 \times 10^{-6}\ \text{d}$). Always include units. Every number requires an error except specific cases (BLS does not quote errors on period or central transit time; peak values such as the SDE peak period).

## Parameter Correlations and Literature Comparison (2026 Deck, Slides 7 to 8)
- **Posterior correlations**: Pearson's and Spearman's correlation coefficients quantify linear and monotonic relationships between parameters. Because correlations between transit fit parameters are expected, you do not need to compute them for all posteriors; if you include them, compute them automatically across combinations or only for the most evident pairs.
- **Consistency with literature ($\sigma$ tension)**: express the distance between your measurement $x_2 \pm \sigma_2$ and a literature value $x_1 \pm \sigma_1$ in multiples of the combined uncertainty,

  $$s = \frac{x_2 - x_1}{\sqrt{\sigma_2^2 + \sigma_1^2}}.$$

  Within $\pm 1\sigma$ lies $68.27\%$ of a Gaussian ($0.3173$ outside), $\pm 2\sigma$ covers $95.45\%$, and $\pm 3\sigma$ covers $99.73\%$ (note: slide 8 prints $1 - 0.9933 = 0.0067$ for the tail outside $\pm 3\sigma$, whereas the standard normal tail is $0.0027$). Above $\pm 3\sigma$, two values are no longer consistent.

## Manuscript Structure Breakdown

### Abstract
Context, Aims, Methods, Results, and Conclusions in standard A&A paragraph format.

### Section 1 — Introduction ($\,\sim 1\text{ page}$)
Scientific motivation, planetary demographics, discovery context of target exoplanet, host star literature parameters ($M_\star, R_\star, T_{\text{eff}}, \log g, [\text{Fe}/\text{H}]$).

### Section 2 — Observations and Data Sets
- Ground observations with 1.82m Copernico telescope (filter, exposure times, airmass range, observing conditions).
- Space observations with TESS (sectors, cameras, cadences).

### Section 3 — Ground-Based Photometry Pipeline
- Detector calibration (master bias, master flat, error propagation, cosmic ray rejection).
- Time transformation from UTC to $BJD_{\text{TDB}}$ using `jplephem`.
- Centroid tracking and guiding evaluation.
- Local background subtraction and aperture optimization via curve of growth.
- Comparison star selection and differential light curve generation.

### Section 4 — TESS Data Reduction and Filtering
- Custom aperture mask vs pipeline mask.
- SAP vs PDCSAP comparison.
- Quality flag cadence filtering.
- Stellar activity flattening with transit masking.

### Section 5 — Transit Modeling and Bayesian MCMC Analysis
- Analytical model formulation (`batman`).
- Theoretical limb darkening priors from PHOENIX models (`ldtk`).
- Joint likelihood construction.
- MCMC implementation (`emcee`): walker configuration, burn-in removal, autocorrelation time convergence proofs.
- Parameter correlation triangle (corner plot).

### Section 6 — Physical Parameters and Discussion
- Final parameters table ($R_p/R_\star, a/R_\star, i, b, T_{14}, T_0, P$) with $1\sigma$ credible intervals.
- Derived physical properties ($R_p, M_p, \bar{\rho}_p, g_p, T_{\text{eq}}$).
- Comparison with literature values.
- Search for Transit Timing Variations ($O - C$ analysis).

### Section 7 — Conclusions
Summary of empirical measurements and future observational prospects.

### References
Complete formal citations for literature and all Python packages (`astropy`, `batman-package`, `ldtk`, `emcee`, `corner`, `jplephem`, `scipy`, `numpy`, `matplotlib`).

## Related Notes
- WASP-12 b Report Companion, every section and every choice explained
- [[Lesson 00 - Course Overview and Research Methodology]]
- [[Laboratory Report Guidelines and Scientific Writing]]



## Vault Connections

- **Prof sources**: Lecture 02 - Report instructions.pdf (2026/2027, pp. 1 to 8) and Report instructions.pdf (2025/2026, pp. 1 to 8)

## Linked References

- [[Astrophysics_Laboratory_2_MOC]]


