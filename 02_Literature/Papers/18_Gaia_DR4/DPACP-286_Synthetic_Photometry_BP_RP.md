---
layout: "default"
title: "DPACP-286 Synthetic Photometry BP RP"
---
# DPACP-286 Synthetic Photometry BP RP

## Metadata
- **Authors:** M. Bellazzini, P. Montegriffo, F. De Angeli, R. Andrae, D. Ruz-Mieres, M. Messineo, M. Riello, D. W. Evans, J. M. Carrasco, M. Fouesneau, C. Cacciari, G. Altavilla, P. W. Burgess, G. Busso, S. Marinoni, E. Pancino, M. Rainer, N. Sanna, M. Tsantaki, A. G. A. Brown, M. Davidson, C. Jordi, L. Palaversa, L. M. Sarro, R. Sordo, F. van Leeuwen, and N. A. Walton
- **Title:** Gaia Data Release 4: Synthetic photometry from Gaia BP/RP spectra and the Gaia-DR4 Synthetic Photometry Catalogue
- **Journal:** A&A, Gaia DR4 special issue (manuscript no. output, dated November 17, 2026)
- **Status:** check, received/accepted dates left blank in this version
- **PDF:** DR4-DPACP-286-synthetic_photometry_from_Gaia_BP_RP_spectra.pdf
- **Reference index:** [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read the entire paper, pp. 1 to 19 of DR4-DPACP-286-synthetic_photometry_from_Gaia_BP_RP_spectra.pdf: abstract and Sect. 1 (pp. 1-3), Sect. 2 raw broad-band and medium/narrow-band XPSP (pp. 3-7), Sect. 3 standardisation and UV bands (pp. 7-9), Sect. 4 user guidelines and GSPC-DR4 Table 1 (pp. 9-10), Sect. 5 summary and science demonstrations (pp. 10-12), Appendix A standardised plots and Table A.1 (pp. 13-15), Appendix B faint-end non-linearity trends (p. 16), Appendix C validating/reference samples (pp. 16-17), Appendix D `GaiaXPy` examples (pp. 17-18), and Appendix F acronyms (p. 19). Note: Table A.1 carries a proof note "to be updated before publication" and the Zenodo URL is a placeholder (`https://zenodo.org/record/tbd`, check final published record). The thesis remarks and derivation steps marked "(my step)" are my own context.

## Executive Summary
Gaia DR4 extends BP/RP synthetic photometry (XPSP, covering $330 \lesssim \lambda \lesssim 1050$ nm via `GaiaXPy`) from about 220 million sources ($G \le 17.65$, 34 months) in DR3 to all 1.8 billion sources with valid mean XP spectra down to $G \lesssim 21.0$ (66 months) (p. 1, p. 2). Both accuracy and precision improve substantially over DR3 in the ungated regime ($G > 12$), with faint-end non-linearity cut to $\lesssim 5\%$ at $G \simeq 20.5$ and colour trends negligible for $\lambda \gtrsim 450$ nm. To reproduce external standard systems to a few millimagnitudes, DR4 replaces DR3's tweaked filter curves with low-order polynomial standardisation in synthetic $(G, G_\mathrm{BP}-G_\mathrm{RP})$ and publishes the Gaia-DR4 Synthetic Photometry Catalogue (`dr4.synthetic_photometry_gspc`, GSPC-DR4) with up to 546.3 million secondary standards in JKC $UBVRI$, SDSS $ugriz$, and HST ACS-WFC F606W/F814W, plus PS1 $grizy$ and DES-Y6 $grizY$ catalogues on Zenodo.

## 1. Introduction and Role of XPSP
XP spectra are stored in the Gaia archive as continuous basis-function coefficients (see [[04_Photometric_Processing_G_BP_RP]] and [[Gaia BP RP XP spectra, continuous basis coefficients, pseudo-wavelength and GaiaXPy]]). Synthetic photometry can be integrated from externally calibrated sampled XP spectra or computed directly from the mean XP coefficients and the Gaia instrument model (IM) through `GaiaXPy` (p. 2). Although externally calibrated XP spectra are officially defined over $335 \le \lambda \le 1020$ nm, wide-band XPSP works across the full sensitivity range $330 \lesssim \lambda \lesssim 1050$ nm (footnote 1, p. 2).

XPSP serves three roles (p. 2):
1. **Large-scale validation of XP spectrophotometry:** ground-based spectral libraries have only tens of flux-accurate stars, whereas wide-field surveys (SDSS, PS1, DES) provide millions of multi-band stars across wide colour and magnitude ranges.
2. **All-sky photometric calibration benchmark:** space-based flux-calibrated photometry with spatial homogeneity of a few millimagnitudes across the entire sky, usable as in-field secondary standards for ground and space telescopes (see [[Photometric standard stars]]).
3. **Direct astrophysical extraction:** narrow-, medium-, and wide-band indices (including custom passbands) isolate metallicity, surface gravity, and stellar populations without full spectral fitting.

This paper focuses on the ungated regime ($G > 12.0$); bright gated observations ($G < 12.0$), where BP improved over DR3 while gated RP still shows systematics above 850 nm, are analysed in [[DPACP-287_External_Calibration_BP_RP]] (footnote 3, p. 2). Because XPSP relies on the mean-spectrum IM calibrated on stars, it is strictly defined only for mean XP spectra of isolated, constant point sources; it is undefined for epoch XP spectra and unreliable for extended sources or variable stars with amplitudes exceeding the photometric uncertainty (p. 3).

> [!math]- Derivation: Synthetic Photometry from XP Basis Coefficients
> In photon-counting photometry, the synthetic mean photon flux density in a passband with transmission $T(\lambda)$ is (my step, standard Bessell 2005 definition):
> $$\langle f_\lambda \rangle_T = \frac{\int f(\lambda)\, T(\lambda)\, \lambda\, \mathrm{d}\lambda}{\int T(\lambda)\, \lambda\, \mathrm{d}\lambda}$$
> where $f(\lambda)$ is the externally calibrated SED in $\mathrm{W\,m^{-2}\,nm^{-1}}$ and the extra factor of $\lambda$ converts energy flux to photon rate $n_p(\lambda) \propto \lambda f(\lambda)$.
>
> From [[DPACP-287_External_Calibration_BP_RP]] (Eqs. 11 and 18), the externally calibrated SED on a wavelength grid is a linear map of the archived mean XP coefficient vector $\mathbf{b}$:
> $$\mathbf{f}_\mathrm{obs} = \mathbf{H}\,\mathbf{b}$$
> where $\mathbf{H}$ is the regularised inverse basis matrix (Hard Quenching `basic`, Tikhonov `value`, or `smooth`).
>
> Substituting $\mathbf{f}_\mathrm{obs} = \mathbf{H}\mathbf{b}$ into the passband integral shows that the synthetic flux in band $i$ is a single inner product with pre-integrated passband weights $\mathbf{w}_i$ (my step):
> $$F_i = \mathbf{w}_i^T \mathbf{b}, \qquad \sigma_{F_i}^2 = \mathbf{w}_i^T \boldsymbol{\Sigma}_{bb} \mathbf{w}_i$$
> where $\boldsymbol{\Sigma}_{bb}$ is the coefficient covariance matrix. The synthetic magnitude is then $m_{\mathrm{synth}, i} = -2.5 \log_{10}(F_i) + \mathrm{ZP}_i$ (AB or VEGAMAG; see [[Vega zero points, from a magnitude to a physical flux and a photon rate]]).
>
> In DPACP-286 (Eq. 1, p. 3), validation residuals are defined as:
> $$\Delta\mathrm{mag} = \mathrm{mag}_\mathrm{ref} - \mathrm{mag}_\mathrm{synth}$$
> Accuracy is traced by the running median $P_{50}$ in $0.4$ mag bins, and precision by $\sigma = 0.5\,(P_{84} - P_{16})$ (half the 16th to 84th percentile range). Flux uncertainties for DR4 XPSP undergo the same empirical recalibration as in DR3 (footnote 4, p. 3).

## 2. Raw Gaia DR4 Synthetic Photometry

### 2.1 Broad-band photometry (SDSS and PS1)
Raw XPSP is validated against external wide-band ($\mathrm{FWHM} \gtrsim 50$ nm, typically $\sim 100$ nm) Validating Samples (VS) from SDSS (Thanjavur et al. 2021, 389 179 stars) and PS1 (Magnier et al. 2020b, 342 218 stars) (pp. 3-5).

- **Error budget vs $G$:** in the SDSS VS, individual XPSP errors are smaller than the SDSS reference errors for $G < 16.5$-17.5 (depending on band), so the reference survey limits the observed $\sigma$ at bright magnitudes. XPSP errors dominate the budget for $G \gtrsim 19.5$ (p. 3).
- **SDSS $g, r, i, z$ performance (Fig. 1, p. 3):** for $G \le 18.5$, median $\lvert\Delta\mathrm{mag}\rvert$ is nearly constant in both $G$ and $G_\mathrm{BP}-G_\mathrm{RP}$. Colour trends are nearly zero in $r$ and $z$, $\lesssim 0.03$ mag in $i$, and $\lesssim 0.05$ mag in $g$, with overall scatter $\sigma < 0.02$ mag in all four bands (p. 4).
- **Faint-end non-linearity:** fainter than $G \approx 18.5$, $\mathrm{mag}_\mathrm{synth}$ becomes systematically fainter than $\mathrm{mag}_\mathrm{ref}$ ($\Delta\mathrm{mag} < 0$), reaching $\simeq 0.05$ mag at $G \simeq 20.8$ (the effect called the "hockeystick effect" in DR3, a label dropped in DR4). A weak trend ($\lesssim 0.01$ mag) starts already at $G \gtrsim 16.0$. Integrated Gaia photometry ($G, G_\mathrm{BP}, G_\mathrm{RP}$) does not suffer from this effect (p. 4).
- **Improvement over DR3 (Figs. 2 and 3, p. 4):** the largest gain is in SDSS $g$, where accuracy improves at all $G$, faint-end non-linearity at $G \gtrsim 18.0$ is strongly reduced, $P_{84}-P_{16}$ narrows by a factor of $\sim 2.0$, and the very red colour residual ($G_\mathrm{BP}-G_\mathrm{RP}$) moves closer to zero by $\simeq 0.05$ mag. In $r, i, z$, DR4 improves both accuracy and precision for blue stars ($G_\mathrm{BP}-G_\mathrm{RP} \lesssim 0.5$) and mitigates the faint-end bend.
- **PS1 $g, r, i, z, y$ performance (Figs. 4-6, pp. 5-6):** PS1 $i$ and $z$ are remarkably flat near $\Delta\mathrm{mag} = 0.0$ against colour, suggesting that the tiny colour trends in SDSS $i$ and $z$ partly come from SDSS's own absolute calibration. PS1 $y$ matches well across all colours even though its red tail reaches $1088$ nm, beyond the nominal RP limit. By contrast, DES-Y6 $Y$ (red edge at $1070$ nm) performs much worse, with median $\Delta\mathrm{mag} \gtrsim 0.1$ mag and $\sigma = 0.125$ mag, showing that passbands near the red edge of RP are sensitive to the exact filter profile (footnote 5, p. 4).

![gdr4 p286 sdss dr4 vs dr3](../../../assets/images/gdr4_p286_sdss_dr4_vs_dr3.png)
*Fig. 2 of DPACP-286, p. 4. Running median (solid) and 16th-84th percentile (dashed) residuals of raw XPSP vs SDSS $g, r, i, z$ as a function of $G$, comparing Gaia DR4 (red) with Gaia DR3 (blue). Note the factor of ~2 narrowing in $g$ and the mitigation of the faint-end turn-down at $G \gtrsim 18$.*

### 2.2 Medium/narrow-band XPSP and value-added (VA) inverse bases
Narrow- and medium-band filters ($\mathrm{FWHM} \lesssim 20$ nm) stress-test the local spectral fidelity of XP spectra (pp. 5-7):

- **Pristine CaHK ($\mathrm{FWHM} \simeq 10$ nm, centred on Ca II H & K at $393.3$ and $396.9$ nm):** sits in the $380$-400 nm region where BP transmission drops sharply (Fig. 7, p. 6). Against 175 704 stars from Pristine DR2 (Yuan et al. 2026), raw XPSP reproduces CaHK with a colour trend $\lesssim 0.05$ mag and precision $\lesssim 0.07$ mag at $G \le 16.0$ (worse than broad bands by roughly the factor of 10 in bandwidth). Standardisation reaches median accuracy $\simeq \pm 0.01$ mag over $-0.5 < G_\mathrm{BP}-G_\mathrm{RP} < 2.0$ and $9.0 < G < 18.0$ (p. 5, p. 13).
- **Effect of `basis_type` (`basic` vs `value` vs `smooth`):** `GaiaXPy` selects the inverse basis via `basis_type` (`basic` = Hard Quenching operational basis; `value` = VA hybrid Tikhonov basis optimised for small-scale features; `smooth` = stiffer Tikhonov basis suppressing red-end wiggles; footnote 6, p. 6). Switching from `basic` to `value` cuts the Pristine CaHK overall scatter from $\sigma = 0.047$ mag to $\sigma = 0.034$ mag (Fig. 8, p. 6; note Fig. 8 panel text prints $0.0470$ vs $0.0306$). For broad bands ($g, r, i, z$), `value` makes no noticeable difference, while in UV $u$ `basic` gave higher accuracy (footnote 7, p. 6). Recommendation: use `basis_type='value'` for narrow-band XPSP targeting specific spectral lines.

![gdr4 p286 pristine cahk](../../../assets/images/gdr4_p286_pristine_cahk.png)
*Fig. 8 of DPACP-286, p. 6. Raw XPSP vs Pristine DR2 CaHK residuals against $G$ (left) and $G_\mathrm{BP}-G_\mathrm{RP}$ (right), using `basic` inverse bases (top, $\sigma = 0.047$) and value-added `value` Tikhonov bases (bottom, $\sigma = 0.031$-0.034). Narrow-band scatter drops visibly with VA bases.*

- **J-PAS 54 narrow/medium bands ($\mathrm{FWHM} \simeq 14$ nm) + 6 broad bands:** tested on 30 067 stars from J-PAS EDR (pp. 6-7, p. 17). For $G < 18.0$, all filters except `uJava` ($\mathrm{FWHM} \simeq 36$ nm, blue edge beyond the 330 nm BP cutoff) sit at a consistent median offset of $\simeq 0.06$ mag with passband-to-passband scatter $\simeq \pm 0.02$ mag. Both the large-scale wavelength slope and the filter-to-filter scatter seen in DR3 are strongly reduced in DR4 (Fig. 9, p. 7).

![gdr4 p286 jpas 54bands](../../../assets/images/gdr4_p286_jpas_54bands.png)
*Fig. 9 of DPACP-286, p. 7. Raw XPSP vs J-PAS EDR across 54 narrow/medium bands. Top: median $\Delta\mathrm{mag}$ vs $G$, colour-coded by central wavelength. Bottom: median $\Delta\mathrm{mag}$ vs central wavelength for $G < 18$ (squares) and $G > 18$ (triangles); the single discrepant point at the left is `uJava`, which extends below 330 nm.*

### 2.3 Summary of raw DR4 XPSP performance
For $G > 12.0$ (p. 7):
- **Non-linearity:** maximum residual amplitude $\lesssim 5\%$ at $G \simeq 20.5$.
- **Blue regime ($390 \lesssim \lambda \lesssim 550$ nm, SDSS $g$, PS1 $g$, JKC $B$):** residual discrepancies stay $\lesssim 0.05$ mag, driven mainly by $\lambda \lesssim 450$ nm. Footnote 8 notes that against CALSPEC/SPSS standards the XP flux residuals are flat within $\ll 1.0\%$ over 360-600 nm and $\le 1.5\%$ over the whole XP range, so part of the $g/B$ discrepancy may sit in the ground-based reference catalogues.
- **Redward of $450$ nm:** colour trends are negligible and zero-point offsets are $\lesssim 2.0\%$, comparable to the $\simeq 1.0\%$ fundamental uncertainty of the absolute flux scale.
- **Precision gain over DR3:** limited at best by $\sqrt{2}$ from the nearly doubled mission length (34 to 66 months). In SDSS and PS1 $r$ and $i$ for $G \lesssim 17.5$, $\sigma_\mathrm{DR3} = k\,\sigma_\mathrm{DR4}$ with $k \simeq 1.1$-1.3.

### Appendix B: Faint-end non-linearity across systems
Comparing colour-flat passbands (SDSS/PS1/DES $r, i$ and JKC $V, R, I$, shifted to $\langle\Delta\mathrm{mag}\rangle = 0.0$ in $14.5 < G < 15.5$) reveals two branches (p. 16):
1. **Almost-linear branch ($G \simeq 15.0$ to $18.5$):** $\lvert\Delta\mathrm{mag}\rvert$ drifts from $0.0$ to $0.01$-0.02 mag over 3.5 mag.
2. **Steeper exponential-like branch ($G \simeq 18.5$ to $20.5$):** $\lvert\Delta\mathrm{mag}\rvert$ rises from $0.01$-0.02 to $0.03$-0.07 mag over 2.0 mag.

Amplitude is largest in PS1 and smallest in JKC, and smaller in $i$/$I$ than in $r$/$V$/$R$, showing both reference-scale and wavelength-region dependencies. The exact origin is unknown, but because internal-calibration refinements cut it substantially from DR3 to DR4, it likely stems from low-S/N internal calibration details (see also [[DPACP-287_External_Calibration_BP_RP]]).

![gdr4 p286 nonlinearity g](../../../assets/images/gdr4_p286_nonlinearity_g.png)
*Fig. B.1 of DPACP-286, p. 16. Median $\Delta\mathrm{mag}$ vs $G$ for colour-flat raw XPSP bands across DES, SDSS, PS1, and JKC, anchored to zero in $14.5 < G < 15.5$. Note the gentle slope from $G=15$ to $18.5$ and the steeper turn-down beyond $G=18.5$.*

## 3. Standardisation
Standardisation transforms raw XPSP into magnitudes reproducing a specific external Reference Sample (RS) as faithfully as possible, accepting that the external RS itself has $\gtrsim 1$-2% absolute flux uncertainty (p. 7). See [[Photometric system conversion and color terms]].

- **Change from DR3 to DR4:** DR3 modified the filter transmission curves, which failed over DR4's wider magnitude range. DR4 instead fits **low-order polynomials in synthetic $G$ and $G_\mathrm{BP}-G_\mathrm{RP}$** (specifically the XPSP versions of $G$ and $G_\mathrm{BP}-G_\mathrm{RP}$, so `GaiaXPy` does not need external columns) strictly over the RS domain (p. 8).
- **SDSS $g, r, i, z$ standardisation (Fig. 10, p. 8):** polynomials of order $\le 2$ for $r, i, z$, and two separate 4th-order polynomials in two colour ranges for $g$. Median $\lvert\Delta\mathrm{mag}\rvert$ stays within $\pm 3.0$ mmag across the full magnitude and colour range, and overall scatter drops from $0.011 \le \sigma \le 0.029$ mag (raw) to $0.009 \le \sigma \le 0.014$ mag (standardised). Across wide bands with good RSs, standardised precision runs from $0.5\%$ to $\lesssim 5.0\%$ depending on $G$ and band (tighter in $r, i$ than $g, z$).
- **HST ACS-WFC F606W and F814W:** because HST's small FoV and deep dynamic range overlap poorly with Gaia, the RS is the HUGS globular-cluster sample (Nardiello et al. 2018) with only 723 stars (p. 8, p. 17). Its purpose is providing a uniform all-sky ACS-WFC reference grid to tie separate HST fields onto one zero point.

![gdr4 p286 sdss std](../../../assets/images/gdr4_p286_sdss_std.png)
*Fig. 10 of DPACP-286, p. 8. Standardised XPSP residuals vs SDSS $g, r, i, z$ as a function of $G$ (left) and $G_\mathrm{BP}-G_\mathrm{RP}$ (right), achieving $\lvert\Delta\mathrm{mag}\rvert \le 3$ mmag median accuracy and $\sigma = 0.009$-0.014 mag.*

### 3.1 Standardisation of UV bands ($u_\mathrm{SDSS}$ and $U_\mathrm{JKC}$)
Both $u_\mathrm{SDSS}$ and $U_\mathrm{JKC}$ extend blueward of the $\simeq 330$ nm BP cutoff, and BP transmission falls below $\simeq 20\%$ with an irregular shape for $\lambda \lesssim 390$ nm (Fig. 7, p. 6; pp. 8-9). Red stars ($G_\mathrm{BP}-G_\mathrm{RP} \gtrsim 1.4$) emit very little UV flux, yielding low S/N even when bright.

- **Polynomial fit and domain:** requires higher-order polynomials and strict colour limits: $G_\mathrm{BP}-G_\mathrm{RP} < 1.4$ for $u_\mathrm{SDSS}$ and $G_\mathrm{BP}-G_\mathrm{RP} < 1.3$ for $U_\mathrm{JKC}$ (Fig. 11, p. 9).
- **Accuracy and precision:** median accuracy is better than $1\%$ across the valid domain ($P_{50} = -0.0069$ mag in $u_\mathrm{SDSS}$, $-0.0042$ mag in $U_\mathrm{JKC}$), while scatter is roughly 10x larger than in redder bands ($\sigma = 0.0843$ mag in $u_\mathrm{SDSS}$, $\sigma = 0.0988$ mag in $U_\mathrm{JKC}$). Even so, precision improved by a factor of $\simeq 1.8$-2 from DR3 to DR4 in the overlap range.
- **Error budget:** for $U_\mathrm{JKC}$, XPSP errors are smaller than Landolt RS errors at $G \lesssim 17.5$ and dominate at $G \gtrsim 19.5$; for $u_\mathrm{SDSS}$, XPSP errors exceed SDSS RS errors across the entire $G$ range (p. 9).

![gdr4 p286 uv std](../../../assets/images/gdr4_p286_uv_std.png)
*Fig. 11 of DPACP-286, p. 9. Standardised UV XPSP residuals for $u_\mathrm{SDSS}$ (top, $\sigma = 0.0843$) and $U_\mathrm{JKC}$ (bottom, $\sigma = 0.0988$) vs $G$ (left) and $G_\mathrm{BP}-G_\mathrm{RP}$ (right). Median accuracy is $< 1\%$ inside the blue colour cut.*

## 4. Access, User Recommendations, and GSPC-DR4

### General and standardisation guidelines (Sect. 4, p. 9)
1. Use XPSP only on mean XP spectra of constant, isolated point sources (never epoch spectra).
2. Always cut on `bp_n_transits >= 30` and `rp_n_transits >= 30` to remove most $\Delta\mathrm{mag}$ outliers.
3. Cut on signal-to-noise `flux_i / flux_i_error > 30` for wide-band secondary standards (`> 20` for UV bands).
4. For clean secondary standards, also filter on variability, non-single stars, `RUWE`, and `bprp_flux_excess` / $C^\ast$.
5. Never extrapolate standardised polynomials outside their RS domain. `GaiaXPy` returns standardised magnitudes only inside the valid $(G, G_\mathrm{BP}-G_\mathrm{RP})$ box and attaches a validity flag (`mag_flag`). For bright stars outside DR4's RS bright limit (e.g. $G \le 13.6$ in SDSS), use DR3 standardised XPSP (except UV) or raw DR4 XPSP.

### 4.1 The Gaia-DR4 Synthetic Photometry Catalogue (GSPC-DR4)
Archive table `dr4.synthetic_photometry_gspc` applies the following source selection (p. 10):
- `bp_n_transits >= 30` and `rp_n_transits >= 30`;
- valid $G$, $G_\mathrm{BP}$, and $G_\mathrm{RP}$ magnitudes;
- not flagged as variable or non-single (using preliminary DR4 lists; see Caveats);
- $0.85 \le \mathrm{RUWE} \le 1.15$ and `ipdFracMultiPeak <= 2`;
- $\lvert C^\ast\rvert < 3.0\sigma$;
- per-band `flux_i / flux_i_error > 30` (`> 20` for $U_\mathrm{JKC}$ and $u_\mathrm{SDSS}$), with `mag_flag` recording whether a missing band failed the domain cut or the S/N cut.

| Passband | Archive / Zenodo | $N_\star$ | $G$ range | $G_\mathrm{BP}-G_\mathrm{RP}$ range | Notes |
|---|---|---|---|---|---|
| $U_\mathrm{JKC}$ | `dr4.synthetic_photometry_gspc` | 37 212 069 | $[10.0, 18.8]$ | $[-0.5, 1.15]^\dagger$ | Table 1, p. 10 (colour cut bug; full range in `GaiaXPy`/Zenodo) |
| $B_\mathrm{JKC}$ | `dr4.synthetic_photometry_gspc` | 238 526 848 | $[10.0, 18.8]$ | $[+0.5, 2.8]^\dagger$ | Missing $G_\mathrm{BP}-G_\mathrm{RP} < +0.5$ in archive; fixed on Zenodo |
| $V_\mathrm{JKC}$ | `dr4.synthetic_photometry_gspc` | 301 750 527 | $[10.0, 18.8]$ | $[-0.5, 2.8]$ | Table 1, p. 10 |
| $R_\mathrm{JKC}$ | `dr4.synthetic_photometry_gspc` | 301 766 572 | $[10.0, 18.8]$ | $[-0.5, 2.8]$ | Table 1, p. 10 |
| $I_\mathrm{JKC}$ | `dr4.synthetic_photometry_gspc` | 301 766 208 | $[10.0, 18.8]$ | $[-0.5, 2.8]$ | Table 1, p. 10 |
| $u_\mathrm{SDSS}$ | `dr4.synthetic_photometry_gspc` | 35 597 056 | $[13.6, 18.2]$ | $[-0.5, 1.4]$ | Table 1, p. 10 |
| $g_\mathrm{SDSS}$ | `dr4.synthetic_photometry_gspc` | 359 379 062 | $[13.6, 20.0]$ | $[-0.5, 3.2]$ | Table 1, p. 10 |
| $r_\mathrm{SDSS}$ | `dr4.synthetic_photometry_gspc` | 493 211 560 | $[13.6, 20.0]$ | $[-0.5, 3.2]$ | Table 1, p. 10 |
| $i_\mathrm{SDSS}$ | `dr4.synthetic_photometry_gspc` | 546 299 866 | $[13.6, 20.0]$ | $[-0.5, 3.2]$ | Largest band (DR3 had 194.9M validated) |
| $z_\mathrm{SDSS}$ | `dr4.synthetic_photometry_gspc` | 432 628 161 | $[13.6, 20.0]$ | $[-0.5, 3.2]$ | Table 1, p. 10 |
| F606W (ACS/WFC) | `dr4.synthetic_photometry_gspc` | 294 449 840 | $[11.0, 19.0]$ | $[-0.1, 2.0]$ | Table 1, p. 10 |
| F814W (ACS/WFC) | `dr4.synthetic_photometry_gspc` | 294 448 992 | $[11.0, 19.0]$ | $[-0.1, 2.0]$ | Table 1, p. 10 |
| $g,r,i,z,y_\mathrm{PS1}$ | Zenodo (Table A.1, p. 13) | 144.0M-453.7M | $[13.7, 19.8]$ | $[-0.5, 3.5]$ | Exact counts: $g$ 330.2M, $r$ 439.7M, $i$ 453.7M, $z$ 431.8M, $y$ 144.0M (check proof note) |
| $g,r,i,z,Y_\mathrm{DES-Y6}$ | Zenodo (Table A.1, p. 13) | 59.1M-491.4M | $[13.9, 20.0]$ | $[-0.5, 3.5]$ | Exact counts: $g$ 331.9M, $r$ 454.8M, $i$ 491.4M, $z$ 335.9M, $Y$ 59.1M (check proof note) |

### Validating and Reference Samples (Appendix C, pp. 16-17)

| Sample | External source | Size ($N_\star$) | Key external / Gaia cuts |
|---|---|---|---|
| SDSS VS/RS | Thanjavur et al. (2021) | 389 179 ($griz$); 131 942 ($u$) | $N_j > 6$, $e_u < 0.3, e_g < 0.03, e_r < 0.01, e_i < 0.02, e_z < 0.05$, $G < 21$, $\mathrm{RUWE} < 1.3$, non-variable |
| PS1 VS/RS | Magnier et al. (2020b) | 342 218 | $N_\mathrm{phot} > 6$, PSF-Kron star cut, $e_{g,r,i} < 0.03, e_{z,y} < 0.05$, $\mathrm{RUWE} < 1.3$ |
| JKC VS/RS | Pancino et al. (2022) Landolt | 23 523 ($BVRI$); 10 582 ($U$) | `qual = 0`, `GaiaEDR3 > 0`, DR4 $\mathrm{RUWE} < 1.3$ |
| HST ACS-WFC VS/RS | HUGS (Nardiello et al. 2018) | 723 | DR4 `bp/rp_n_transits >= 10`, $\mathrm{RUWE} < 1.3$, $\lvert C^\ast\rvert < 0.05$ |
| DES-Y6 VS/RS | Rykoff et al. (2023) | 3 218 942 | `NGOOD > 5` ($gri$), `> 1` ($zY$), $e_{g,r,i} < 0.02, e_{z,Y} < 0.04$, $\lvert C^\ast\rvert < 1\sigma$, $G < 21$ |
| J-PAS VS | J-PAS EDR (Nov 2024, $\sim 17\ \mathrm{deg}^2$) | 30 067 | 54 narrow + 2 medium + $i_\mathrm{SDSS}$, no J-PAS flags, `bp/rp_n_transits > 30` |
| Pristine VS/RS | Pristine DR2 (Yuan et al. 2026) | 175 704 | `merged_CASU_flag = -1`, $P_\mathrm{var} < 0.3$, `dCaHK < 0.01`, $\mathrm{RUWE} < 1.4$, $\lvert C^\ast\rvert < 0.1$ |

## 5. Scientific Applications and DR3-to-DR4 Comparison

### Scientific demonstrations (Sect. 5, pp. 11-12)
- **Original Gaia C1 system (Jordi et al. 2006):** raw XPSP on high-latitude ($\lvert b\rvert > 40^\circ$), low-extinction ($E(B-V) < 0.03$), $\varpi/\sigma_\varpi > 10$ stars resolves the red giant branch bimodality, the red clump vs RGB bump crossing at $M_{\mathrm{C1B556}} \simeq 0.0$, $\mathrm{C1B431}-\mathrm{C1B768} = 1.8$, the AGB clump at $M_{\mathrm{C1B556}} \simeq 1.0$, and extreme horizontal branch stars (Fig. 12, p. 11).
- **Gravity-sensitive C1M515 medium band ($\mathrm{FWHM} \simeq 18.0$ nm, Mg triplet at 518 nm):** cleanly separates dwarfs ($M_G \gtrsim 4.0$) from giants ($M_G \lesssim 0.0$) at $(G_\mathrm{BP}-G_\mathrm{RP})_0 \ge 1.2$ (Fig. 13, p. 11).
- **New/upcoming surveys (LSST):** Fig. 14 (p. 11) previews the LSST $(u-g)$ vs $(g-i)$ diagram (DA white dwarfs, BHB, blue main sequence) and enables cross-survey transformations (e.g. Gaia-LSST-JWST RR Lyrae light curves).
- **Unified flux scale and stellar models:** calibrating multi-instrument observations (e.g. supernova light curves or galaxy SEDs) against raw XPSP puts every instrument onto one flux scale. Comparing **raw** XPSP against theoretical isochrones removes filter-curve uncertainty because both data and models integrate over the exact same numerical transmission table (p. 12).

![gdr4 p286 c1m515 gravity](../../../assets/images/gdr4_p286_c1m515_gravity.png)
*Fig. 13 of DPACP-286, p. 11. Colour-colour diagram using the medium-band gravity-sensitive C1M515 filter (Mg triplet at 518 nm), colour-coded by $M_G$. For $(G_\mathrm{BP}-G_\mathrm{RP})_0 \ge 1.2$, dwarfs ($M_G \gtrsim 4$) and giants ($M_G \lesssim 0$) split into two distinct branches.*

### Summary of DR3 vs DR4 differences

| Aspect | Gaia DR3 | Gaia DR4 |
|---|---|---|
| Mission baseline | 34 months | 66 months |
| Sources with XP spectra | $\simeq 220$ million ($G \le 17.65$) | 1.8 billion ($G \lesssim 21.0$, no bright/faint cut) |
| GSPC validated $i_\mathrm{SDSS}$ count | 194 853 547 (mostly $G \le 17.65$) | 546 299 866 ($13.6 \le G \le 20.0$) |
| Standardisation method | Tweaked filter transmission curves | Low-order polynomials in synthetic $(G, G_\mathrm{BP}-G_\mathrm{RP})$ |
| Extrapolation outside RS domain | Allowed (approximate) | Strictly blocked (`mag_flag`; bright cuts e.g. $G \ge 13.6$ for SDSS) |
| Precision gain ($r, i$, $G \lesssim 17.5$) | Baseline | Improved by $k = \sigma_\mathrm{DR3}/\sigma_\mathrm{DR4} \simeq 1.1$-1.3 (UV: $1.8$-2; $g$: $\sim 2$) |
| Narrow-band inverse basis option | `basic` only | `basic`, `value` (VA Tikhonov), and `smooth` via `basis_type` |

## Using it
All snippets below are **untested** and use only table, column, and API names printed in DPACP-286 (Sect. 4.1, p. 10; Appendix D, pp. 17-18).

```sql
-- Untested ADQL: select clean GSPC-DR4 secondary standards in a cone around a target
-- Cross-check against final DR4 variability/NSS tables if strict constancy is required.
SELECT s.source_id, g.ra, g.dec, g.phot_g_mean_mag, g.bp_rp,
       s.g_sdss_mag, s.g_sdss_flux, s.g_sdss_flux_error,
       s.r_sdss_mag, s.i_sdss_mag, s.v_jkc_mag
FROM dr4.synthetic_photometry_gspc AS s
JOIN gaiadr4.gaia_source AS g USING (source_id)
WHERE CONTAINS(POINT('ICRS', g.ra, g.dec), CIRCLE('ICRS', 266.4168, -29.0078, 0.25)) = 1
  AND s.i_sdss_flux / s.i_sdss_flux_error > 30
```
*(Note: exact per-band column suffixes in `dr4.synthetic_photometry_gspc` should be verified in the archive schema; DPACP-286 prints the table name `dr4.synthetic_photometry_gspc` and generic names `flux_i`, `flux_i_error`, `mag_flag`, `bp_n_transits`, `rp_n_transits`.)*

```python
# Untested Python (Appendix D, pp. 17-18): generate raw and standardised DR4 XPSP with GaiaXPy
from gaiaxpy import generate, PhotometricSystem

# Inspect available DR4 systems (prefixed with DR4_)
print(PhotometricSystem.get_available_systems())

input_file = 'xp_continuous_mean_spectra.csv'  # also accepts DataFrame, ADQL, or source_id list
systems = [
    PhotometricSystem.DR4_JKC,
    PhotometricSystem.DR4_JKC_Std,
    PhotometricSystem.DR4_SDSS_Std,
]
xpsp = generate(
    input_file,
    photometric_system=systems,
    truncation=True,
    error_correction=True,
    save_file=False,
)
# For narrow-band passbands targeting specific lines (e.g. CaHK), pass basis_type='value' (p. 6).
```

## Caveats and Known Limitations
- **Mean isolated point sources only:** XPSP cannot be computed for epoch XP spectra and is unreliable for extended sources or variable stars with amplitude larger than the photometric error (p. 3, p. 9).
- **No extrapolation of standardised photometry:** DR4 polynomials are clamped to the RS domain, cutting off bright stars (e.g. no DR4 standardised SDSS photometry for $G \le 13.6$). Use DR3 standardised XPSP (except UV) or raw DR4 XPSP for brighter targets (p. 9).
- **Production bug in GSPC-DR4 $B_\mathrm{JKC}$ (and $U_\mathrm{JKC}$ colour cut):** all stars with $G_\mathrm{BP}-G_\mathrm{RP} < +0.5$ are missing $B_\mathrm{JKC}$ in `dr4.synthetic_photometry_gspc`, and $U_\mathrm{JKC}$ was restricted to $G_\mathrm{BP}-G_\mathrm{RP} < 1.15$ (Table 1 note prints "$< 1.15$ instead of $< 1.15$", likely a proof typo for $< 1.3$ as in Sect. 3.1; check final published table). Retrieve complete JKC photometry via `GaiaXPy` or the Zenodo release (p. 10).
- **Preliminary variable/NSS cleaning in GSPC-DR4:** built before final DR4 variability and NSS tables were frozen; cross-check against final DR4 tables when strict constant standards are needed (footnote 12, p. 10).
- **Faint-end non-linearity ($G > 18.5$):** raw XPSP turns systematically fainter by $0.03$-0.07 mag by $G \simeq 20.5$ (p. 16).
- **Red-edge filter sensitivity:** DES-Y6 $Y$ (red edge 1070 nm) shows $\gtrsim 0.1$ mag bias and $\sigma = 0.125$ mag, unlike PS1 $y$ (footnote 5, p. 4).
- **Bright gated stars ($G < 12$):** gated RP observations still carry 5-10% systematics above 850 nm ([[DPACP-287_External_Calibration_BP_RP]]).

## Relevance for a thesis
For an exoplanet and astrometry thesis, DPACP-286 gives two direct tools. First, `dr4.synthetic_photometry_gspc` supplies dense, in-field secondary standard stars on a single few-millimag all-sky flux scale ($UBVRI$, $ugriz$, HST, plus PS1/DES on Zenodo) for calibrating ground-based transit or follow-up photometry without survey zero-point jumps. Second, raw XPSP via `GaiaXPy` lets you compute uniform host-star magnitudes in space-mission bands (TESS, CHEOPS, PLATO, LSST) or gravity-sensitive narrow bands like C1M515 (dwarf vs giant screening for cool hosts at $(G_\mathrm{BP}-G_\mathrm{RP})_0 \ge 1.2$, using `basis_type='value'`), and compare directly against stellar evolutionary tracks without filter-curve mismatch. Always apply `bp_n_transits >= 30`, `rp_n_transits >= 30`, and `flux_i / flux_i_error > 30`, and watch the $G \ge 13.6$ bright cut on standardised SDSS.

## Points to remember
- DR4 XPSP covers 1.8 billion sources down to $G \lesssim 21.0$ (vs 220M to $G = 17.65$ in DR3), over 66 months.
- Raw XPSP has negligible colour trends and $\lesssim 2\%$ zero-point offsets for $\lambda \gtrsim 450$ nm ($G > 12$), and $\lesssim 0.05$ mag residuals in blue bands ($g, B$).
- Faint-end non-linearity in raw XPSP is reduced to $\lesssim 5\%$ at $G \simeq 20.5$ (two branches: gentle $G=15$-18.5, steeper $G>18.5$).
- Standardisation in DR4 uses low-order polynomials in synthetic $(G, G_\mathrm{BP}-G_\mathrm{RP})$ instead of DR3's tweaked filter curves, reaching $\le 3$ mmag median accuracy and $\sigma = 0.009$-0.014 mag in SDSS $griz$.
- Standardised UV ($u_\mathrm{SDSS}, U_\mathrm{JKC}$) reaches $< 1\%$ median accuracy inside $G_\mathrm{BP}-G_\mathrm{RP} < 1.4$ (or $1.3$), with ~10x larger scatter than redder bands, though 1.8-2x better than DR3.
- Use `basis_type='value'` (VA Tikhonov bases) in `GaiaXPy` for narrow-band filters like Pristine CaHK (cuts $\sigma$ from $0.047$ to $0.034$ mag).
- `dr4.synthetic_photometry_gspc` contains up to 546.3M secondary standards ($i_\mathrm{SDSS}$) selected with `bp/rp_n_transits >= 30`, $0.85 \le \mathrm{RUWE} \le 1.15$, `ipdFracMultiPeak <= 2`, $\lvert C^\ast\rvert < 3\sigma$, and S/N $> 30$ ($>20$ UV).
- GSPC-DR4 is missing $B_\mathrm{JKC}$ for $G_\mathrm{BP}-G_\mathrm{RP} < +0.5$ (bug) and uses preliminary variable/NSS masks; use `GaiaXPy` or Zenodo for complete JKC, PS1, and DES-Y6 catalogues.
- Standardised DR4 XPSP is never extrapolated outside the RS domain (e.g. no SDSS for $G \le 13.6$).
- Raw XPSP is preferred over standardised XPSP when comparing to theoretical stellar models because both use the exact same numerical transmission table.

## Questions to check yourself
1. How did the DR4 standardisation method change compared to DR3, and why does it impose bright magnitude limits like $G \ge 13.6$ for SDSS?
2. What quality cuts define the Gaia-DR4 Synthetic Photometry Catalogue (`dr4.synthetic_photometry_gspc`)?
3. Why is raw XPSP preferred over standardised XPSP when comparing against theoretical stellar evolution models?
4. What is the production bug affecting $B_\mathrm{JKC}$ in GSPC-DR4, and how do you work around it?
5. Why is XPSP ill-defined for epoch XP spectra and large-amplitude variable stars?
6. When should you switch `basis_type` from `basic` to `value` in `GaiaXPy`, and what improvement was seen in Pristine CaHK?
7. What are the two branches of the faint-end non-linearity in raw XPSP as a function of $G$, and which integrated Gaia product is unaffected by it?
8. Why do UV bands ($u_\mathrm{SDSS}, U_\mathrm{JKC}$) require strict blue colour cuts ($G_\mathrm{BP}-G_\mathrm{RP} < 1.4$ or $1.3$) and higher-order polynomials?
9. How does the C1M515 medium-band filter separate dwarfs from giants?

> [!example]- Answers
> 1. DR3 tweaked filter transmission curves, which failed over DR4's wider magnitude range. DR4 fits low-order polynomials in synthetic $(G, G_\mathrm{BP}-G_\mathrm{RP})$ strictly inside the reference sample's domain to avoid polynomial extrapolation errors; since the SDSS RS starts at $G = 13.6$, brighter stars are excluded (pp. 8-9).
> 2. `bp_n_transits >= 30`, `rp_n_transits >= 30`, valid $G, G_\mathrm{BP}, G_\mathrm{RP}$, not flagged variable or non-single (preliminary), $0.85 \le \mathrm{RUWE} \le 1.15$, `ipdFracMultiPeak <= 2`, $\lvert C^\ast\rvert < 3.0\sigma$, and per-band `flux_i / flux_i_error > 30` (`> 20` for UV) (p. 10).
> 3. Raw XPSP and theoretical models can integrate over the exact same numerical transmission table, removing any mismatch with physical laboratory filter curves, whereas standardisation shifts magnitudes toward an external ground-based scale with $\gtrsim 1$-2% absolute uncertainty (p. 7, p. 12).
> 4. All stars with $G_\mathrm{BP}-G_\mathrm{RP} < +0.5$ are missing $B_\mathrm{JKC}$ in `dr4.synthetic_photometry_gspc`. Work around it by generating `DR4_JKC_Std` with `GaiaXPy` or downloading the full JKC catalogue from Zenodo (p. 10).
> 5. The instrument model is calibrated for mean XP spectra of constant, isolated point sources; epoch spectra are only partially calibrated, and variability larger than photometric errors distorts the combined mean spectrum (p. 3, p. 9).
> 6. Use `basis_type='value'` for narrow-band filters targeting specific spectral features; in Pristine CaHK ($\mathrm{FWHM} \simeq 10$ nm) it lowered $\sigma$ from $0.047$ mag to $0.034$ mag (p. 6).
> 7. An almost-linear branch from $G \simeq 15.0$ to $18.5$ ($0$ to $0.01$-0.02 mag) and a steeper branch from $18.5$ to $20.5$ ($0.03$-0.07 mag). Integrated Gaia photometry ($G, G_\mathrm{BP}, G_\mathrm{RP}$) does not show this effect (p. 4, p. 16).
> 8. Both filters extend below the $\simeq 330$ nm BP cutoff where BP transmission drops below $20\%$ with an irregular shape, and red stars ($G_\mathrm{BP}-G_\mathrm{RP} \gtrsim 1.4$) have too little UV flux for usable S/N (pp. 8-9).
> 9. C1M515 ($\mathrm{FWHM} \simeq 18.0$ nm) targets the gravity-sensitive Mg triplet at $518$ nm, splitting dwarfs ($M_G \gtrsim 4$) from giants ($M_G \lesssim 0$) in $(\mathrm{C1M515}-\mathrm{BP})_0$ vs $(G_\mathrm{BP}-G_\mathrm{RP})_0$ for colours $\ge 1.2$ (p. 11).

## Linked References
- [[04_Photometric_Processing_G_BP_RP]]
- [[DPACP-287_External_Calibration_BP_RP]]
- [[Gaia DR4 BP RP external calibration and synthetic photometry GSPC-DR4]]
- [[Gaia BP RP XP spectra, continuous basis coefficients, pseudo-wavelength and GaiaXPy]]
- [[Photometric system conversion and color terms]]
- [[Photometric standard stars]]
- [[Vega zero points, from a magnitude to a physical flux and a photon rate]]
- [[Gaia_DR4_MOC]]
