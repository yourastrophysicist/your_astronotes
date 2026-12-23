---
layout: "default"
title: "Astro-Statistics exam, paper list"
---
# Astro-Statistics exam, paper list

> [!abstract] Source
> Prof. Liguori's Dropbox folder, downloaded on 2026-10-12 (12 PDFs, copied to `Exam_Papers/` in this folder). The guidelines say the list can change from session to session, so check the folder again before the exam session. The guidelines themselves are in EXAM - Astro-Statistics and Cosmology (Oral).

The task is to pick one paper and give a talk of at most 25 minutes, with 2 to 3 slides of introduction and the rest on the Bayesian and data analysis method.

## The twelve papers

| # | File | Paper | Pages | Method at the centre | Course lecture it leans on |
|---|---|---|---|---|---|
| 1 | Model_selection_CMB | Liddle 2007, *Information criteria for astrophysical model selection*, MNRAS 377, L74 | 5 | AIC, BIC and DIC compared with the Bayesian evidence, applied to WMAP 3 yr | 11 Model selection |
| 2 | SNIa_model_selection_nested_sampling | Ormondroyd et al. 2025, *Dynamic or Systematic? Bayesian model selection between dark energy and supernova biases*, arXiv 2509.13220 | 8 | Bayes factors from nested sampling, DES-5Y supernovae with DESI BAO, a magnitude offset against dynamical dark energy | 11 Model selection, 9 SNe Ia |
| 3 | model_selection_inflation | Easther and Peiris 2012, *Bayesian Analysis of Inflation II, Model Selection and Constraints on Reheating*, arXiv 1112.0326 | 11 | Evidence with MultiNest, physically motivated priors, WMAP and simulated Planck | 11 Model selection, 10 Priors |
| 4 | parameter_estimation_inflation | Mortonson, Peiris and Easther 2011, *Bayesian analysis of inflation, Parameter estimation for single field models*, PRD 83, 043505 | 17 | MCMC parameter estimation directly on the inflaton potential, choice of priors | 2 Parameter estimation, 5 MCMC, 10 Priors |
| 5 | Information_maximising_NN | Charnock, Lavaux and Wandelt 2018, *Automatic physical inference with information maximising neural networks*, arXiv 1802.03537 | 21 | Neural networks trained to maximise Fisher information, then likelihood-free inference | 6 Fisher matrix |
| 6 | CMB_component_separation_HS_BHM | Grumitt, Jew and Dickinson 2020, *Hierarchical Bayesian CMB Component Separation with the No-U-Turn Sampler*, arXiv 1910.14170 | 20 | Hierarchical model for foreground spectral parameters, NUTS sampling, LiteBIRD and C-BASS simulations | 9 Hierarchical models, 5 MCMC, 7 CMB |
| 7 | LSS_Tegmark_1998 | Tegmark et al. 1998, *Measuring the Galaxy Power Spectrum with Future Redshift Surveys*, ApJ 499, 555 | 22 | Karhunen-Loève and quadratic data compression, Fisher matrix | 6 Fisher matrix, 8 Galaxy clustering |
| 8 | CMB_Gibbs_Eriksen_2008 | Eriksen et al. 2008, *Joint Bayesian Component Separation and CMB Power Spectrum Estimation*, ApJ 676, 10 | 23 | Gibbs sampling of the joint foreground and CMB posterior | 5 MCMC, 7 CMB |
| 9 | galaxy_clustering_parameter_est | Franco, Avila and Bernui 2025, *Probing large-scale structures with the two-point function and the power spectrum*, arXiv 2502.02574 | 25 | Two-point angular correlation function of SDSS blue galaxies, Bayesian fit of the clustering parameter | 8 Galaxy clustering, 2 Parameter estimation |
| 10 | BHM_GW | Mould, Gerosa and Taylor 2022, *Deep learning and Bayesian inference of gravitational-wave populations, Hierarchical black-hole mergers*, arXiv 2203.03651 | 29 | Hierarchical Bayesian population inference with a neural network emulator, LIGO/Virgo catalogue | 9 Hierarchical models |
| 11 | LSS_Tegmark_2004 | Tegmark et al. 2004, *The Three-Dimensional Power Spectrum of Galaxies from the SDSS*, ApJ 606, 702 | 39 | Power spectrum estimation with KL compression and quadratic estimators on 205,443 galaxies | 8 Galaxy clustering, 6 Fisher matrix |
| 12 | SNIa_ABC | Weyant, Schafer and Wood-Vasey 2013, *Likelihood-Free Cosmological Inference with Type Ia Supernovae, Approximate Bayesian Computation*, arXiv 1206.2563 | 40 | Approximate Bayesian Computation, forward simulation in place of a likelihood | 9 SNe Ia, 5 MCMC |

The lecture numbers refer to the syllabus notes in `02_Literature/Lectures/Astrostatistics/`. The method summaries come from the abstracts only, none of the papers has been read in full yet.

## Things to weigh when choosing

> [!tip] My suggestions, not the professor's

- **Shortest reads**. Papers 1, 2 and 3 are 5, 8 and 11 pages and all sit on model selection and the Bayesian evidence. A short paper leaves more time for the rest of the course, which the guidelines say is examined in full.
- **Closest to the course as taught so far**. Papers 4 and 9 are plain parameter estimation with priors and posteriors, the material of the first lectures.
- **Closest to exoplanet and stellar work**. No paper is about exoplanets. Paper 6 (hierarchical model with a gradient-based sampler) and paper 10 (hierarchical population inference) use the methods most common in that field.
- **Heaviest**. Papers 11 and 12 are about 40 pages, and paper 7 is dense in linear algebra.
- A talk on a model selection paper invites questions on evidence, priors and the Savage-Dickey ratio. A talk on a sampling paper invites questions on MCMC convergence. Choose the paper whose follow-up questions you would like to get.
