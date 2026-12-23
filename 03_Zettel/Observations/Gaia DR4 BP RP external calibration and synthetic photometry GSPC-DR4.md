---
layout: "default"
title: "Gaia DR4 BP RP external calibration and synthetic photometry GSPC-DR4"
---
# Gaia DR4 BP RP external calibration and synthetic photometry GSPC-DR4

Gaia DR4 releases low-resolution BP/RP (XP) mean spectra for ~1.8 billion sources down to $G \lesssim 21.0$ (up from ~220M at $G \le 17.65$ in DR3). External calibration links the internal mean spectrum $n_e(u)$ in pseudo-wavelength $u$ to the physical spectral photon distribution $n_p(\lambda)$ via:
$$n_e(u) = \int A\,C(u)\,L_\lambda\bigl(u - u_d(\lambda)\bigr)\,R(\lambda)\,n_p(\lambda)\,\mathrm{d}\lambda,$$
anchored to 174 SPSS V3.4 stars (~1% CALSPEC accuracy), 60 PVL stars, CALSPEC standards, 32 hot DA white dwarfs, 200 SDSS quasars and 4 compact Euclid planetary nebulae. Replacing Gauss-Hermite functions with cubic B-splines eliminates DR3 continuum ringing, and adding a diffuse Gaussian LSF wing removes spectral-tail systematics. For bright stars ($G < 12$), DR4 fixes the DR3 580 nm flux depression and $\lambda < 450$ nm colour bias, though heavily gated RP spectra ($G \lesssim 8$, $\lambda > 850$ nm) still drop 5-10% at 950 nm, and faint spectra ($G > 18.5$) retain a small non-linearity. Global wavelength accuracy is 1-2 nm, and integrated $G$ vs synthetic $G_\mathrm{syn}$ agrees across the sky within $-8$ to $+2$ mmag.

Using `GaiaXPy`, users can reconstruct absolute SEDs with either the archive Hard Quenching basis or two new Tikhonov-regularised inverse bases (**Fiducial** for sharper narrow-line resolution in BP, **Smooth** for low-noise faint continua), forward-model theoretical SEDs directly into internal XP coefficient space, or compute raw and standardised XP synthetic photometry (XPSP) in any optical passband ($330 \lesssim \lambda \lesssim 1050$ nm). Standardised XPSP uses low-order polynomials in $(G, G_\mathrm{BP}-G_\mathrm{RP})$ to match external systems to within a few millimagnitudes ($\sigma \approx 0.009$-0.014 mag in SDSS $griz$), strictly inside the reference-sample domain (e.g. $G \ge 13.6$ for SDSS).

For ready-to-use in-field photometric standards, the Gaia-DR4 Synthetic Photometry Catalogue (`dr4.synthetic_photometry_gspc`, GSPC-DR4) provides up to 546 million vetted constant single stars (`bp_n_transits >= 30`, `rp_n_transits >= 30`, $0.85 \le \mathrm{RUWE} \le 1.15$, $\lvert C^\ast\rvert < 3\sigma$, $\mathrm{S/N} > 30$) in JKC $UBVRI$, SDSS $ugriz$ and HST F606W/F814W (plus PS1 $grizy$ and DES-Y6 $grizY$ on Zenodo). Note one production bug: $B_\mathrm{JKC}$ is missing for $G_\mathrm{BP}-G_\mathrm{RP} < +0.5$ in GSPC-DR4 and must be retrieved via `GaiaXPy` or Zenodo.

![gdr4 p286 sdss dr4 vs dr3](../../assets/images/gdr4_p286_sdss_dr4_vs_dr3.png)
*Fig. 2 of DPACP-286, p. 4. Raw XPSP residuals vs SDSS $griz$ as a function of $G$ magnitude in Gaia DR4 (red) compared to Gaia DR3 (blue).*

## Source
- DPACP-287, pp. 1-3, 9-11, 16-18
- DPACP-286, pp. 7-10

## See Also
- [[04_Photometric_Processing_G_BP_RP]]
- [[DPACP-287_External_Calibration_BP_RP]]
- [[DPACP-286_Synthetic_Photometry_BP_RP]]
- [[Gaia_DR4_MOC]]
