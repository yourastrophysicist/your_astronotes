---
title: "De-trending exoplanet light curves with independent component analysis and wavelet-ICA"
type: zettel
created: 2026-11-24
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - exoplanets
  - time-series
  - unsupervised-learning
---

# De-trending exoplanet light curves with independent component analysis and wavelet-ICA

> *The planet signal and the instrument systematics are mixed in every pixel. ICA separates them as statistically independent sources without a parametric model of the noise.*

## The problem (slides 9 to 11)
- Instrument systematics in Spitzer/IRAC, Hubble NICMOS and WFC3 are often larger than the planet signal. For IRAC the main one is pointing jitter across a pixel with uneven sensitivity (my check, not on the slides).
- Hubble **WFC3 spatial scanning** spreads the spectrum across the detector and adds geometric distortions, solved with a dedicated pipeline (Tsiaras et al. 2016a), at the time the highest signal-to-noise WFC3 spectrum.
- **Unsupervised de-trending** (Waldmann 2012, 2014; Waldmann et al. 2013): the raw light curves of many pixels or wavelength channels are treated as mixtures, ICA recovers a noise model and the deconvolved planet signal (Spitzer/IRAC eclipses, NICMOS spectra of XO-1b).

## Why ICA works here (my check)
ICA assumes the observed series are linear mixtures $\mathbf x = A\mathbf s$ of sources $\mathbf s$ that are statistically independent and non-Gaussian, and finds the unmixing matrix that maximises non-Gaussianity. Systematics and the transit come from different physical causes, so they are close to independent, and no shape has to be assumed for the noise.

## Medical physics (slides 13 and 14)
Human bodies are noisy and their signals correlated. Wavelet-ICA was built to remove artefacts from EEG recordings (Inuso et al. 2007). Applied to Spitzer/IRS (Waldmann 2014, ACICA code), it filters extreme noise and gives a "tomography" of the noise sources. The wavelet step splits the signal by scale first, so ICA works on each scale (my check).

## How to judge a de-trending method (slide 12)
The Spitzer data challenge (Ingalls et al. 2016) ran seven methods (BLISS, GP, ICA, kernel regression, PLD and others) on repeated XO-3b eclipses. Repeatability against reliability follows $R = 75.4\,r^{-1}$ ppm, close to the photon-limited $R = \sqrt2\,\sigma_{\rm phot}\,r^{-1} = 75\,r^{-1}$.

## Compare (mine)
- [[Gaussian Process Regression in Light Curve Detrending]] models the noise as a correlated process with a kernel.
- [[Running Median and Biweight Light Curve Filters]] remove slow trends but not systematics that share the transit timescale.

## Figures

![comp 2026-11-24 p13 wavelet ica](../../assets/images/comp_2026-11-24_p13_wavelet_ica.png)
*Raw and wavelet-ICA de-trended Spitzer/IRS data* (slide 13 of POD_CA26 Lecture 5)

![comp 2026-11-24 p12 spitzer challenge](../../assets/images/comp_2026-11-24_p12_spitzer_challenge.png)
*Spitzer data challenge, repeatability against reliability* (slide 12)

![comp 2026-11-24 p09 wfc3 scanning](../../assets/images/comp_2026-11-24_p09_wfc3_scanning.png)
*Hubble WFC3 spatial scanning raw data and spectrum* (slide 9)

## Wikipedia definitions

- **Independent component analysis**. Separating a multivariate signal into additive subcomponents assumed to be non-Gaussian and statistically independent. ([Wikipedia](https://en.wikipedia.org/wiki/Independent_component_analysis))

> Paraphrased from Wikipedia (CC BY-SA).

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-24 Computational Astrophysics, Lecture 11
- **Prof source**: POD_CA26_Lecture5_Retrieval_frameworks.pdf, slides 9 to 14
- [[Supervised, unsupervised, self-supervised and reinforcement learning, and anomaly detection]]
- [[Gaussian Process Regression in Light Curve Detrending]]
