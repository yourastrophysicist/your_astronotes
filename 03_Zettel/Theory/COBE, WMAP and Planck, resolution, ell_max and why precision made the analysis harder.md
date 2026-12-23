---
title: "COBE, WMAP and Planck, resolution, ell_max and why precision made the analysis harder"
type: zettel
created: 2026-11-09
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - cosmology
  - statistics
---

# COBE, WMAP and Planck, resolution, ell_max and why precision made the analysis harder

> *Each satellite measured smaller scales, and each one made the likelihood harder to evaluate.*

---

## The three satellites (slide 148)

| | $N_{\rm pix}$ | FWHM | $\ell_{\max}$ | What it reached |
| :--- | :--- | :--- | :--- | :--- |
| COBE (NASA, 1990s) | $\sim10^4$ | $\sim7°$ | $\sim30$ | the large scale plateau only, first detection of the anisotropies (Nobel Prize) |
| WMAP (NASA, 2000s) | $\sim3\times10^6$ | $\sim12'$ | $\sim1000$ | up to the third acoustic peak |
| Planck (ESA) | $\sim5\times10^7$ | $\sim5'$ | $\sim3000$ | temperature spectrum signal dominated to small scales |

- Between COBE and WMAP, ground and balloon experiments. The Italian balloon BOOMERanG was the first with the resolution to measure the first peak, and so the curvature, nearly flat.
- Peak ratios. The second to first peak height gives $\Omega_b$, the third to second gives the dark matter density. This is why WMAP aimed at the third peak.

## Why precision makes analysis harder (class, 2026-11-09)
1. More pixels. The pixel likelihood needs $C^{-1}$ of size $N_{\rm pix}\times N_{\rm pix}$, at $\mathcal O(N_{\rm pix}^3)$. Fine for COBE, impossible for Planck. See [[CMB pixel space likelihood, signal plus noise covariance and the inversion problem]].
2. Systematics surface. A systematic error is harmless while it sits under the statistical noise. Lower the noise and it shows, so the model must grow.
3. So statistics moved to the centre of cosmology. MCMC became standard with WMAP, see [[Two step CMB inference, power spectrum estimation then cosmological parameters]].

## Polarisation and B modes (class)
- Thomson scattering of an anisotropic radiation field polarises about one photon in ten, so polarisation is about ten times below the $10^{-5}$ temperature anisotropies. Planck measured it, still not signal dominated.
- The polarisation pattern splits into a curl free part and a curl part. Scalar perturbations make only the first. The curl part (B mode) needs gravitational waves present at last scattering, the primordial waves of inflation. A detection would be a smoking gun for inflation and would give its energy scale. The scale is unknown, so experiments push the noise down and set upper bounds. Details in [[Polarization E and B modes]] and [[Tensor perturbations and primordial gravitational waves]].

---

## Figures

![astrostat slide148 cobe wmap planck](../../assets/images/astrostat_slide148_cobe_wmap_planck.png)
*COBE, WMAP and Planck maps with pixels, beam and $\ell_{\max}$* (slide 148)

![astrostat slide147 beam](../../assets/images/astrostat_slide147_beam.png)
*The beam smears small scales, $b_\ell^2C_\ell + N_\ell$* (slide 147)

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-09 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, pp. 147, 148
- [[White uniform noise power spectrum, N_ell equal to the pixel variance times the pixel area]]
- [[CMB anisotropies]]
- [[CMB power spectrum]]
