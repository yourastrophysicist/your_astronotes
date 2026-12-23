---
layout: "default"
title: "DPACP-287 External Calibration BP RP"
---
# DPACP-287 External Calibration BP RP

## Metadata
- **Authors:** P. Montegriffo, F. De Angeli, R. Andrae, M. Bellazzini, L. Delchambre, M. Messineo, D. Ruz-Mieres, M. Riello, D. W. Evans, E. Pancino, N. Sanna, M. Tsantaki, M. Fouesneau, R. Sordo, G. Busso, C. Cacciari, J. M. Carrasco, C. Jordi, G. Altavilla, M. A. Barstow, A. G. A. Brown, P. W. Burgess, M. Davidson, N. C. Hambly, D. L. Harrison, S. Marinoni, M. Rainer, N. Rowell, L. M. Sarro, and N. A. Walton
- **Title:** Gaia Data Release 4: External calibration of BP/RP low-resolution spectroscopic data
- **Journal:** A&A, Gaia DR4 special issue (manuscript no. output, dated November 23, 2026)
- **Status:** check, received/accepted dates left blank in this version
- **PDF:** DR4-DPACP-287-external_calibration_of_BP_RP_low-resolution_spectroscopic_data.pdf
- **Reference index:** [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read the entire paper, pp. 1 to 21 of DR4-DPACP-287-external_calibration_of_BP_RP_low-resolution_spectroscopic_data.pdf: abstract and Sect. 1 (pp. 1-2), Sect. 2 calibrators (pp. 2-3), Sect. 3 instrument model and discrete formulation (pp. 3-4), Sect. 4 optimisation (pp. 4-5), Sect. 5 basis inversion and SED reconstruction (pp. 5-6), Sect. 6 results and spatial/SED-space diagnostics (pp. 6-9), Sect. 7 validation and improvements over DR3 (pp. 9-17), Sect. 8 `GaiaXPy` and Sect. 9 conclusions (pp. 17-18), Appendix B value-added Tikhonov inverse bases (p. 20), and Appendix C acronyms (p. 21). The remarks on host-star SED fitting and derivation steps marked "(my step)" are my own context.

## Executive Summary
Gaia DR4 releases low-resolution Blue and Red Photometer (BP/RP, or XP) mean spectra for about 1.8 billion sources over 66 months of nominal mission data with no brightness cut (pp. 1-2). External calibration maps the internally calibrated mean spectra (in pseudo-wavelength $u$ and $\mathrm{e^-\,s^{-1}}$) onto absolute physical wavelength ($\lambda$) and flux ($f(\lambda)$ in $\mathrm{W\,m^{-2}\,nm^{-1}}$) anchored to CALSPEC. Major DR4 upgrades include switching from Gauss-Hermite polynomials to cubic B-splines (51 BP and 55 RP coefficients, removing continuum ringing), adding a diffuse Gaussian wing to the Line Spread Function (LSF) and an a-posteriori correction $C(u)$, expanding secondary calibrators with 200 SDSS quasars and 4 compact Euclid planetary nebulae, and releasing both the 1000-model MCMC instrument-model ensemble (for forward simulation) and two value-added Tikhonov-regularised inverse bases ("Fiducial" and "Smooth") in `GaiaXPy`.

## 1. Introduction: The Abstract Mean Instrument
Calibration of Gaia XP spectra is split into two stages ([[04_Photometric_Processing_G_BP_RP]]; p. 2):
1. **Internal calibration** removes spatial, temporal, gate, and window-class variations across epochs to build a single mean reference system.
2. **External calibration** maps that mean reference system onto physical wavelength and absolute flux units.

A central conceptual point: published mean spectra represent an **abstract mean instrument**, a convolution of physical hardware and the calibration algorithms used in that release. Because each release updates the calibration models and bootstrap dataset, the mean reference system undergoes a discrete shift between releases. Comparing passbands, zero points, or dispersion relations directly between DR3 and DR4 is therefore invalid; only residuals against external standards or derived physical quantities should be compared (p. 2).

## 2. Calibrators and Validation Libraries
Because gated observations ($G \lesssim 11$) retain residual inhomogeneities in internal calibration, the external instrument model is calibrated primarily on ungated sources ($G > 11$), totaling about 330 calibrators for BP and 280 for RP (p. 5, p. 6). Unlike DR3, the DR4 calibrator database provides complete spectral coverage across both BP and RP, allowing model predictions to be projected directly into coefficient space for full covariance weighting.

| Dataset | Role | Count / range | Key properties and constraints |
|---|---|---|---|
| SPSS V3.4 (Tsantaki et al. 2026) | Primary flux calibrator | 174 stars | Calibrated to CALSPEC at $\sim 1\%$ flux accuracy across spectral types (p. 2) |
| PVL (Pancino et al. 2021) | Primary calibrator (extended spectral types) | 60 stars | Adds bright O, B, and late M stars missing from SPSS ($\le 5\%$ accuracy, $\sim 0.05$ mag stability) |
| CALSPEC (Bohlin et al. 2014, 2020) | Primary absolute flux anchor | Standard stars | Shared UV-optical-NIR reference scale of HST, JWST, and Roman |
| Hot DA White Dwarfs (Axelrod et al. 2023) | Primary faint calibrator | 32 DAWDs, $V = 16.5$-19.5 | Smooth hot continua anchoring the faint ungated end |
| Milliquas 7.2 / SDSS-DR16Q QSOs | Secondary dispersion & LSF calibrator | 200 brightest QSOs ($G < 19$) | Emission lines across 330-1100 nm; supplemented with models for full coverage |
| Compact Euclid PNe | Secondary monochromatic LSF & dispersion anchor | 4 PNe ($< 0.15''$: SMP LMC 58, SMP LMC 104a, SMP SMC 1, SMP SMC 20) | Near-zero continuum and narrow intrinsic lines; $< 0.15''$ avoids slitless blurring |
| NGSL, UVES-POP, XSL | Independent spectral validation | Stellar libraries | Used to check bright/faint SED residuals (Figs. 11-12) |

## 3. The Instrument Model and Discrete Projection
The forward integral connects a source's Spectral Photon Flux Distribution (SPD) $n_p(\lambda)$ (in $\mathrm{photon\,m^{-2}\,s^{-1}\,nm^{-1}}$) to its internally calibrated mean spectrum $n_e(u)$ (in $\mathrm{e^-\,s^{-1}}$) at pseudo-wavelength $u$ (roughly a CCD pixel coordinate centred near $u = 30$; BP dispersion is inverted, so $\lambda$ decreases as $u$ increases) (Eqs. 1-3, p. 3):

$$n_e(u) = \int I(u,\lambda)\,n_p(\lambda)\,\mathrm{d}\lambda, \qquad n_p(\lambda) = \frac{10^{-8}\lambda}{hc}\,f(\lambda)$$

$$I(u,\lambda) = A\,C(u)\,L_\lambda\!\bigl(u - u_d(\lambda)\bigr)\,R(\lambda)$$

- $A$: telescope pupil area;
- $C(u)$: new semi-empirical a-posteriori correction absorbing small-scale systematic residuals in pseudo-wavelength;
- $L_\lambda$: monochromatic 1D LSF, modelled as a linear combination of 2D generalised-PCA basis functions from synthetic wavefront-error maps, **augmented in DR4 with a diffuse Gaussian wing** to model scattered light in the spectral tails;
- $u_d(\lambda)$: dispersion model linking $\lambda$ to pseudo-wavelength $u$;
- $R(\lambda)$: photon response function, non-zero over $\sim 330$-675 nm ($u \in [50, 14]$) for BP and $\sim 620$-1060 nm ($u \in [10, 51]$) for RP. Outside these ranges, observed flux consists purely of scattered photons from the extended LSF tails.

### 3.1 Discrete matrix formulation and B-spline basis
On a discrete wavelength grid $\mathbf{w}$ (step $\Delta\lambda$) and AL sampling grid $\mathbf{u}$, the Instrument Matrix $\mathbf{M} \in \mathbb{R}^{n_u \times n_w}$ and predicted coefficient vector $\mathbf{c}$ are (Eqs. 4-6, p. 4):

$$M_{ik} = A\,\Delta\lambda\,C(u_i)\,L(u_i, w_k)\,R(w_k), \qquad \mathbf{f}_\mathrm{pseudo} = \mathbf{M}\mathbf{s}, \qquad \mathbf{c} = \mathbf{D}^{-1}(\mathbf{M}\mathbf{s}) = \mathbf{K}\mathbf{s}$$

where $\mathbf{s}$ is the sampled SPD, $\mathbf{D}^{-1}$ is the pseudo-inverse of the mean-spectrum basis design matrix $\mathbf{D}$, and $\mathbf{K} = \mathbf{D}^{-1}\mathbf{M}$ is the Instrument Kernel.

In DR4, the underlying internal basis switches from Gauss-Hermite polynomials to **cubic B-splines** with full support over $u \in [-13, 73]$, using **51 coefficients for BP** and **55 for RP** (p. 4). The distributed coefficients are PCA-rotated into an orthogonal space ordered by variance, so the first 3-4 coefficients capture the broadband shape and higher indices capture fine features (p. 6).

## 4. Optimisation (DE + MCMC)
The global objective function minimises total-least-squares Mahalanobis distance in coefficient space times a regularisation penalty (Eq. 7, p. 4):

$$\chi^2(\mathbf{p}) = \left(\sum_{k=1}^{N_\mathrm{obs}} \bigl\|\mathbf{y}_k - \alpha_k \mathbf{M}_k(\mathbf{p}_\mathrm{global}, \mathbf{s}_k)\bigr\|_{\mathbf{W}_k}^2\right) \left[1 + \sum_i \omega_i P_i(\mathbf{p}_\mathrm{global})\right]$$

where $\mathbf{y}_k$ is the observed coefficient vector, $\mathbf{W}_k$ is the inverse covariance matrix, $\alpha_k$ is a per-source flux-scale nuisance parameter fixed to $1.0$ for primary standards (SPSS, CALSPEC) and solved linearly for QSOs/PNe/PVL, and $P_i$ enforces physical constraints (LSF non-negativity, PN emission-line dispersion anchors including H$\alpha$ in BP, Fig. 2, p. 4).

Optimisation proceeds in two stages over **44 parameters for BP** and **45 for RP** (pp. 4-5):
1. **Differential Evolution (DE):** progressive walker populations from $\sim 1000$ walkers up to $10^4$ walkers for $10^3$ iterations in the final cycle.
2. **Affine-Invariant MCMC (`emcee`):** initialised from the best 1000 of the $10^4$ DE walkers, outputting an ensemble of **$10^3$ instrument models** per photometer, released in `GaiaXPy` (and averaged by Apsis to build mean model spectra).

To prevent bright calibrators (dominated by systematics rather than photon noise) from overpowering faint stars, DR4 uses a **"smooth knee" weighting** (Eq. 15, pp. 6-7):

$$W_{\mathrm{sys}, j} = \frac{\sigma_{\mathrm{Poisson}, j}^2}{\sigma_{\mathrm{Poisson}, j}^2 + \sigma_{\mathrm{sys}, j}^2}, \qquad \sigma_{\mathrm{sys}, j}^2 = \gamma F_j$$

with $\gamma \approx 0.05$ for BP and $\gamma \approx 0.04$ for RP, capped at the gating trigger flux ($G \approx 10$). This flattens the reduced $\chi^2$ across $G > 11$ to a plateau of $\chi^2 \approx 4$-5 (Fig. 4, p. 6).

## 5. Basis Inversion, SED Reconstruction, and Tikhonov Regularisation
Projecting the internal coefficients $\mathbf{b}$ into an externally calibrated SED requires inverting the forward basis projection $\mathbf{K}_\mathrm{basis}$. Because the LSF and non-linear prism dispersion attenuate high frequencies, $\mathbf{K}_\mathrm{basis}$ is ill-conditioned (rapid singular-value decay) and cannot be inverted directly without exploding noise (p. 5).

> [!math]- Derivation: Forward Basis Projection, Hard Quenching, Hybrid Tikhonov, and Covariance
> 1. **High-resolution basis projection (Eqs. 8-9, p. 5):** map a dense wavelength grid $\lambda$ to AL space via $u_w = u_0(\lambda)$, evaluate the basis matrix $\boldsymbol{\Phi}_w$, convolve with LSF $\mathbf{L}$ and diagonal correction $\mathbf{C}$ ($C_{ii} = C(u_i)$), and project to coefficient space:
> $$\mathbf{M}_\mathrm{basis} = \mathbf{C}\,\mathbf{L}\,\boldsymbol{\Phi}_w\,(\Delta\lambda \cdot A), \qquad \mathbf{K}_\mathrm{basis} = \mathbf{D}^{-1}\mathbf{M}_\mathrm{basis}$$
>
> 2. **Option A: Pipeline Hard Quenching (Eqs. 10-11, p. 5):** compute the SVD of $\mathbf{K}_\mathrm{basis}$ and drop the $q$ smallest singular values to form $\mathbf{K}_\mathrm{reg}^{-1}$, then set:
> $$\mathbf{H} = (\mathbf{K}_\mathrm{reg}^{-1})^T, \qquad \mathbf{D}_\mathrm{xp} = \mathbf{H}\,\mathbf{D}$$
>
> 3. **Option B: Value-added Hybrid Tikhonov Regularisation (Appendix B.1, p. 20):** first select the smoothing parameter $f > 0$ from the corner ("knee") of the L-curve of a second-order derivative penalty; second, solve zeroth-order Tikhonov (ridge) regression:
> $$\hat{\mathbf{s}} = \arg\min_{\mathbf{s}} \bigl(\|\mathbf{K}_\mathrm{basis}\mathbf{s} - \mathbf{b}\|^2 + f\|\mathbf{s}\|^2\bigr)$$
> Differentiating with respect to $\mathbf{s}$ and setting the gradient to zero gives $2\mathbf{K}_\mathrm{basis}^T(\mathbf{K}_\mathrm{basis}\mathbf{s} - \mathbf{b}) + 2f\mathbf{s} = 0$ (my step), yielding the closed-form inverse matrix:
> $$\mathbf{H} = (\mathbf{K}_\mathrm{basis}^T \mathbf{K}_\mathrm{basis} + f\mathbf{I})^{-1}\mathbf{K}_\mathrm{basis}^T$$
> supplemented by dynamic Savitzky-Golay spatial filtering in the far red.
>
> 4. **Empirical additive response correction (Eqs. 12-13, p. 5):** because $\mathbf{f}_\mathrm{eff} = \mathbf{D}_\mathrm{xp}\mathbf{b} \approx f_\mathrm{true} R_\mathrm{actual}$, residual systematics are absorbed by median-smoothing $t = (f_\mathrm{eff}/f_\mathrm{true}) - R_\mathrm{nom}$ over window $W$ to get $\Delta R(\lambda)$.
>
> 5. **Covariance propagation and rank deficiency (Eqs. 14 and B.1, pp. 5-6, 20):**
> $$\mathbf{C}_f = \mathbf{D}_\mathrm{xp}\,\boldsymbol{\Sigma}_{cc}\,\mathbf{D}_\mathrm{xp}^T \qquad (\text{or } \mathbf{C}_\mathrm{out} = \mathbf{H}\,\boldsymbol{\Sigma}_{cc}\,\mathbf{H}^T)$$
> Because the sampled wavelength grid has more pixels ($\sim 300$) than coefficients (51 BP / 55 RP), $\mathbf{C}_f$ is **rank-deficient and non-invertible**. Any $\chi^2$ fit must be done in coefficient space; using only the diagonal $\sigma(\lambda)$ ignores strong inter-pixel correlations and biases parameter estimates.
>
> 6. **Merging BP and RP (p. 6):** in the overlap zone $[\lambda_{o\_\mathrm{lo}}, \lambda_{o\_\mathrm{hi}}]$ around 640 nm, BP weight tapers linearly from 1 to 0 while RP weight rises from 0 to 1, producing a continuous SED without variance spikes.

### Comparison of the three `GaiaXPy` inverse bases

| Basis name (`GaiaXPy`) | Method & penalty | Best use case | Trade-off / caveat |
|---|---|---|---|
| **Hard Quenching** (`basic`) | SVD dropping $q$ smallest singular values | Operational archive baseline (frozen early for downstream GSPC/Apsis) | Broadens effective FWHM at $\lambda \lesssim 400$ nm; leaves blue-edge and far-red RP ringing ($\rho_\mathrm{RP} = 0.42$) (pp. 11-12) |
| **Fiducial** (`value`) | Hybrid Tikhonov, $f \simeq 0.017$ (BP), $f \simeq 0.042$ (RP) | Direct SED analysis, narrow spectral features (TiO, WR N IV lines), narrow-band XPSP (CaHK $\sigma$: $0.043 \to 0.028$ mag) | Cuts RP autocorrelation $\rho$ from $0.42 \to 0.18$; slightly raises BP $\rho$ ($0.25 \to 0.39$); propagates realistic Poisson errors (p. 12, p. 20) |
| **Smooth** (`smooth`) | Stiffer Tikhonov, $f = 0.080$ (RP) | Faint ($G > 17.5$) or featureless continua (e.g. white dwarfs) to suppress B-spline noise ringing | Artificially shrinks propagated formal errors $\mathbf{C}_\mathrm{out}$; applying it to bright lined stars causes normalised residuals to explode (Appendix B.4, p. 20) |

## 6. Spatial and SED-Space Diagnostics
Evaluating whitened spatial residuals $r_{i,j} = (\mathbf{D}\Delta\mathbf{c}_i)_j / \sqrt{(\mathbf{D}\boldsymbol{\Sigma}_{cc,i}\mathbf{D}^T)_{jj}}$ (Eq. 16, p. 7) with a **dynamic lag-$k_j$ autocorrelation index** $\rho$ (Eq. 17, p. 7, where $k_j$ is the local impulse-response FWHM) separates mathematical oversampling from real physical underfitting (pp. 7-9):

- **Internal sample space (Fig. 5, p. 8):** exhibits periodic vertical banding tied to the B-spline knots (minima at knots, variance bulges between knots). Median $\rho \approx 0.42$-0.46 in both channels, but RP shows a tail of high-autocorrelation outliers ($\rho > 0.7$) caused by thick-CCD charge-diffusion halos and $\lambda/D$ diffraction sidelobes not captured by the LSF basis.
- **Absolute SED space (Fig. 6, p. 8):** applying $\mathbf{H}$ washes out the spline-knot vertical banding. BP approaches statistical independence ($\tilde{\rho} \approx 0.29$), while RP stays stiffer ($\tilde{\rho} \approx 0.40$).
- **Effective spectral resolution (Fig. 7, p. 9; Fig. 13, p. 11):** across most wavelengths, basis inversion acts as a regularised deconvolution, making the absolute SED FWHM narrower than the intrinsic optical LSF. At the extreme blue edge ($\lambda \lesssim 400$ nm), coarse B-spline knots plus Hard Quenching degrade resolution below the optical LSF. Switching to **Hybrid Tikhonov** recovers resolution across both channels, especially below 400 nm (Fig. 13), resolving narrow emission lines like N IV $\lambda 4058$ (WN6b) and N IV $\lambda 3480$ (WN4b) that Hard Quenching buries in ringing (Fig. 14, p. 12). Note footnote 10 (p. 9): internal coefficients are deliberately *not* regularised so that they remain pure likelihoods rather than priors, allowing combination with astrometry and RVS.

![gdr4 p287 tikhonov fwhm](../../../assets/images/gdr4_p287_tikhonov_fwhm.png)
*Fig. 13 of DPACP-287, p. 11. Effective spectral resolution (FWHM in AL samples) vs wavelength for Hard Quenching (open circles) vs Hybrid Tikhonov (filled triangles). Hybrid Tikhonov removes the steep blue-edge broadening below 400 nm and sharpens RP across 640-1010 nm.*

![gdr4 p287 wr tikhonov](../../../assets/images/gdr4_p287_wr_tikhonov.png)
*Fig. 14 of DPACP-287, p. 12. Reconstructed absolute SEDs of two WN Wolf-Rayet stars using Hard Quenching (yellow, strong blue-edge ringing) vs Hybrid Tikhonov (cyan), which cleanly recovers N IV $\lambda 4058$ (top) and N IV $\lambda 3480$ (bottom).*

## 7. Validation and Improvements over Gaia DR3

### 7.1 Faint ungated regime ($G > 12$)
- The diffuse Gaussian LSF wing eliminates the structured DR3 residuals in the spectral tails of both BP (Fig. 8, p. 9) and RP (Fig. 9, p. 10), and reduces colour-dependent trends.
- A localised scatter increase and colour term remain at the extreme blue BP edge ($\lambda \lesssim 400$ nm), likely from uncorrected Field-of-View (FoV) disparities in internal calibration (slated for DR5).
- In absolute SED space (Fig. 16, p. 13), replacing Gauss-Hermite polynomials with cubic B-splines removes continuum ringing and recovers the H$\alpha$ (656 nm) profile; minor negative residuals remain at H$\beta$ (486 nm) and H$\gamma$ (434 nm).

![gdr4 p287 faint bp residuals](../../../assets/images/gdr4_p287_faint_bp_residuals.png)
*Fig. 8 of DPACP-287, p. 9. Percentage flux residuals for faint ungated ($G > 12$) BP SPSS calibrators in DR3 (top) vs DR4 (bottom), showing removal of structured tail systematics and colour trends.*

### 7.2-7.3 Bright gated regime ($G < 12$) and residual gate effects
- **BP fixes (Figs. 10-11, pp. 10-11; Fig. 17, p. 13):** DR4 eliminates the DR3 5-10% colour-dependent BP bias at $\lambda < 450$ nm and completely removes the DR3 artificial flux depression at 560-600 nm (580 nm residuals are now flat down to $G \approx 5$, where CCD saturation begins). A small upward trend below 500 nm stays below 2% median.
- **RP gated issue (Figs. 10 and 12, pp. 10-11):** for heavily gated bright stars ($G \lesssim 8$) at $\lambda > 850$ nm (e.g. 950 nm), observed RP fluxes drop **5-10% below model predictions**. This comes from incomplete convergence of the shortest gate configurations to the ungated reference system during internal calibration.

![gdr4 p287 bright residuals](../../../assets/images/gdr4_p287_bright_residuals.png)
*Fig. 10 of DPACP-287, p. 10. Bright-star ($G < 12$) BP and RP flux residuals in DR3 (top) vs DR4 (bottom). The DR3 blue-edge and 580 nm artefacts vanish, while gated RP systematics appear above 850 nm.*

![gdr4 p287 rp 950nm gated](../../../assets/images/gdr4_p287_rp_950nm_gated.png)
*Fig. 12 of DPACP-287, p. 11. RP mean flux residuals at 950 nm vs $G$ magnitude in DR4 across six spectral libraries. Residuals stay flat for $G > 10$ but drop by 5-10% for heavily gated stars at $G \lesssim 8$.*

### 7.5 Wavelength calibration validation
Cross-validated against **27 506 Milliquas 7.2 quasars** ($\sim 23\,000$ emission-line centroids across Ly$\alpha$, C IV, C III, Mg II, H$\beta$, H$\alpha$, Fig. 18) and **204 Galactic Wolf-Rayet stars** (WC and WN subtypes, comparing directly to atomic rest wavelengths to avoid circularity) (pp. 13-14):
- Global wavelength accuracy is **$\pm 1$-2 nm** across the optical domain.
- Both QSOs and WC stars trace a shared physical dispersion residual at $\lambda > 800$ nm: an upward bump near 840 nm followed by a downward drift toward 950 nm ($\sim 1$-2 nm).
- WN stars show positive centroid shifts of several nm from astrophysical P-Cygni blue absorption and electron-scattering red wings, not instrumental error.
- Rapid oscillations of $\Delta\lambda \sim 1$-2 nm between 520 and 640 nm in the QSO median are B-spline knot ringing.

![gdr4 p287 wavelength residuals](../../../assets/images/gdr4_p287_wavelength_residuals.png)
*Fig. 19 of DPACP-287, p. 14. Wavelength calibration residuals $\Delta\lambda$ vs wavelength for redshift-targeted QSO emission lines (dots and yellow median) and WC (red) / WN (pink) Wolf-Rayet stars. QSOs and WC stars jointly trace a 1-2 nm dispersion residual above 800 nm.*

### 7.6 White-dwarf continuum tilt and faint-end error check
Using featureless hot white dwarfs from Cooke et al. (2026, mostly $G > 16.5$) reconstructed with the `smooth` RP basis ($f = 0.080$), masking Balmer lines (Fig. 20, p. 15; pp. 14-15):
- **Continuum tilt (335-1000 nm):** flat at $2.08 \times 10^{-5}\ \mathrm{nm}^{-1}$ ($\sim 0.2\%$ per 100 nm).
- **MAD fractional scatter:** $2.43\%$ (BP) and $2.66\%$ (RP) for the full faint sample, dropping to $1.20\%$ (BP) and $1.36\%$ (RP) for $G < 16$.
- **Normalised residuals $(f_\mathrm{obs}-f_\mathrm{exp})/e_\mathrm{obs}$:** standard deviation $\sigma = 1.133$ ($\tilde{\chi}^2 \approx 1.28$), confirming formal error spectra $e_\mathrm{obs}$ underestimate true faint-end variance by only $\sim 13\%$.

### 7.7 Synthetic photometry validation and all-sky homogeneity
| Benchmark | Sample size | Magnitude / colour performance | Spatial homogeneity |
|---|---|---|---|
| Landolt JKC $B, V, R, I$ (Fig. 21, p. 15) | Vetted Pancino+22 ($G \sim 9$-19) | Linear over $11 < G < 18$, flat colour terms over $-0.5 \lesssim G_\mathrm{BP}-G_\mathrm{RP} \lesssim 3.0$, near-zero offsets | Ground-based |
| DES-Y6 $g, r, i$ (Fig. 22, p. 16) | $\sim 3.2$ million stars | Flat colour terms at $G < 18$ (mild $g$ colour trend); non-linearity emerges at $G > 18.5$ (plus small linear $g, r$ drift from $G \sim 16$) | Ground-based |
| Integrated $G$ vs $G_\mathrm{syn}$ (Fig. 23, p. 16) | 1.03 million stars ($\lvert b\rvert > 20^\circ$, $+0.003585$ mag ZP offset applied) | Colour term $< 5$ mmag over $-0.5 < G_\mathrm{BP}-G_\mathrm{RP} < 3.0$; deviations at $G \lesssim 8.4$ and minor AF window-class bump at $G \approx 13$ | Bounded in $[-8, +2]$ mmag ($G > 9$), showing a $\sim 1$ mmag scanning-law imprint |
| Hipparcos $H_p$ & Tycho-2 $B_T, V_T$ (Figs. 24-25, pp. 17-18) | 54 336 ($H_p$, $G > 4$); 284 400 ($B_T$); 403 800 ($V_T$, $4.5 < G < 11$) | Slight colour/mag offsets vs legacy systems due to DR4 scale update and gated RP systematics | $\sim 3$-4 mmag in $H_p$; $\pm 15$ mmag in $B_T, V_T$ (uncorrelated patterns trace legacy Tycho-2 systematics) |

![gdr4 p287 g vs gsyn](../../../assets/images/gdr4_p287_g_vs_gsyn.png)
*Fig. 23 of DPACP-287, p. 16. Internal consistency of integrated $G$ (with $+0.003585$ mag v3.5 offset) minus synthetic $G_\mathrm{syn}$ vs $G$ (top left), $G_\mathrm{BP}-G_\mathrm{RP}$ (top right), and across the sky (bottom, $-8$ to $+2$ mmag).*

## 8. Using it (`GaiaXPy`)
All code below is **untested**; API capabilities follow Sect. 8 (p. 17) and [[DPACP-286_Synthetic_Photometry_BP_RP]] (footnote 6, p. 6). Check exact function arguments in the `GaiaXPy` DR4 documentation (`https://gaia-dpci.github.io/GaiaXPy-website/`).

```python
# Untested Python: calibrate mean XP spectra to absolute SEDs with value-added Tikhonov basis
# and remember NOT to run diagonal-only chi2 on sampled SEDs (fit in coefficient space instead!).
from gaiaxpy import calibrate, simulate

# 1. Calibrate downloaded continuous mean XP spectra using the Fiducial ('value') basis
#    Use basis_type='smooth' for faint (G > 17.5) featureless targets like WDs.
calibrated_spectra, sampling = calibrate(
    'xp_continuous_mean_spectra.csv',
    basis_type='value',   # 'basic' (Hard Quenching), 'value' (Fiducial), or 'smooth'
    save_file=False,
)

# 2. Forward-model a theoretical stellar atmosphere SED into internal XP coefficients + covariance
#    (uses the released DR4 MCMC instrument model ensemble; verify exact simulate() signature in GaiaXPy docs)
# synthetic_xp = simulate(theoretical_sed, save_file=False)
```

## Caveats and Known Limitations
- **No direct DR3-vs-DR4 model comparison:** each release defines a new abstract mean instrument; compare only residuals or derived physical quantities (p. 2).
- **Heavily gated bright RP spectra ($G \lesssim 8$, $\lambda > 850$ nm):** observed fluxes drop 5-10% below model predictions at 950 nm due to incomplete gate convergence in internal calibration; saturation affects $G \lesssim 5$ (p. 11).
- **Faint-end non-linearity ($G > 18.5$):** DES-Y6 comparison shows non-linear drift from asymmetric low-S/N flux errors during internal mean-spectrum fitting, plus an unexplained mild linear drift in $g, r$ starting at $G \sim 16$ (p. 16).
- **Extreme blue BP edge ($\lambda \lesssim 400$ nm):** coarse B-spline knots and Hard Quenching broaden effective resolution below the optical LSF, and uncorrected FoV disparities leave a colour term (pp. 9-10).
- **Rank-deficient sampled covariance:** $\mathbf{C}_f$ is non-invertible on sampled wavelength grids, and diagonal-only $\chi^2$ fits are systematically biased; fit models in coefficient space using the `GaiaXPy` forward simulator (p. 6).
- **Do not use `smooth` basis on bright lined stars:** artificially dampened formal errors make normalised residuals explode across absorption lines (Appendix B.4, p. 20).
- **Archive vs official $G$ zero point:** integrated archive $G$ needs $+0.003585$ mag (rounded $+0.0036$ in [[04_Photometric_Processing_G_BP_RP]]) to match the official v3.5 passband used in $G_\mathrm{syn}$ (footnote 11, p. 16).

## Relevance for a thesis
Host-star SED fitting (to get bolometric flux $F_\mathrm{bol}$, stellar radius, and extinction for exoplanet hosts) depends directly on this external calibration. For intermediate hosts ($11 < G < 18$), DR4 absolute SEDs are stable to $< 2\%$ across 335-1000 nm with a $0.2\%$ per 100 nm continuum tilt and $\sim 3$-8 mmag all-sky homogeneity. For bright planet hosts ($G < 8$), mask or inflate errors above 850 nm because of the 5-10% gated RP flux drop. Best practice for fitting stellar atmosphere grids to a planet host is to forward-model theoretical SEDs into internal XP coefficient space with `GaiaXPy`'s new simulator and evaluate the full-covariance Mahalanobis $\chi^2$ there, avoiding deconvolution noise and rank-deficient sampled covariances.

## Points to remember
- External calibration maps internal mean XP spectra ($u$, $\mathrm{e^-\,s^{-1}}$) onto physical $\lambda$ and $f(\lambda)$ anchored to CALSPEC, using $\sim 330$ BP and $\sim 280$ RP ungated ($G > 11$) calibrators (including 200 QSOs and 4 compact Euclid PNe $< 0.15''$).
- Published mean spectra represent an abstract mean instrument that shifts discretely between releases; never compare passbands or dispersion models directly across DR3 and DR4.
- DR4 replaces Gauss-Hermite polynomials with cubic B-splines (51 BP, 55 RP coefficients, PCA-rotated) and adds a diffuse Gaussian LSF wing plus $C(u)$, eliminating DR3 continuum ringing, tail systematics, and the bright 580 nm dip.
- Optimisation uses Differential Evolution (up to $10^4$ walkers) + MCMC (1000-model ensemble released in `GaiaXPy`) with smooth-knee weighting ($\gamma \approx 0.05$ BP, $0.04$ RP).
- Sampled SED covariance $\mathbf{C}_f = \mathbf{D}_\mathrm{xp}\boldsymbol{\Sigma}_{cc}\mathbf{D}_\mathrm{xp}^T$ is rank-deficient; $\chi^2$ fitting must be done in coefficient space.
- `GaiaXPy` ships three inverse bases: Hard Quenching (`basic`), Hybrid Tikhonov Fiducial (`value`, $f \simeq 0.017$ BP / $0.042$ RP, best for lines and narrow bands), and Smooth (`smooth`, $f = 0.080$ RP, for faint featureless continua only).
- Global wavelength accuracy is $\pm 1$-2 nm (validated on 27 506 QSOs and 204 WR stars), with a 1-2 nm dispersion residual above 800 nm and B-spline ringing at 520-640 nm.
- Continuum tilt on faint white dwarfs is $2.08 \times 10^{-5}\ \mathrm{nm}^{-1}$ ($\sim 0.2\%$ per 100 nm), and formal errors underestimate faint-end variance by only $\sim 13\%$ ($\sigma = 1.133$).
- Bright heavily gated RP spectra ($G \lesssim 8$) drop 5-10% below models at $\lambda > 850$ nm due to incomplete internal gate convergence.
- All-sky $G - G_\mathrm{syn}$ homogeneity is within $[-8, +2]$ mmag ($G > 9$), with a $\sim 1$ mmag scanning-law imprint.

## Questions to check yourself
1. Why is it invalid to compare Gaia DR3 and DR4 passbands or dispersion models directly?
2. What two changes in the DR4 XP representation and LSF eliminated the DR3 continuum ringing and spectral-tail residuals?
3. What is the difference between the Hard Quenching, Fiducial, and Smooth inverse bases in `GaiaXPy`, and why must you not use Smooth on bright lined stars?
4. What systematic remains for bright stars ($G \lesssim 8$) at $\lambda > 850$ nm, and what causes it?
5. Why does `GaiaXPy` now include a forward-modelling simulator, and why is a diagonal-only $\chi^2$ on sampled SEDs invalid?
6. Why were only 4 compact Euclid planetary nebulae ($< 0.15''$) added to the calibrators, and what do they constrain?
7. What is the purpose of the "smooth knee" weighting scheme during optimisation?
8. What three physical/algorithmic effects appear in the QSO + Wolf-Rayet wavelength calibration residuals (Fig. 19)?

> [!example]- Answers
> 1. Each release's mean spectra represent an abstract mean instrument combining hardware and that release's calibration algorithms and bootstrap dataset, so the reference system shifts discretely between releases (p. 2).
> 2. Replacing Gauss-Hermite polynomials with cubic B-splines (51 BP, 55 RP coefficients) removed continuum ringing, and adding a diffuse Gaussian wing to the LSF removed structured tail residuals (pp. 3-4, p. 10).
> 3. Hard Quenching truncates small SVD singular values (broadening $\lambda < 400$ nm and leaving ringing); Fiducial uses Tikhonov ridge regression ($f \simeq 0.017$ BP / $0.042$ RP) to preserve spectral resolution and realistic errors; Smooth uses $f = 0.080$ in RP to smooth faint continua. On bright lined stars, Smooth fails to track deep lines while artificially shrinking propagated errors, making normalised residuals explode (pp. 11-12, p. 20).
> 4. Observed RP fluxes drop 5-10% below model predictions at 950 nm for $G \lesssim 8$ because the shortest gate configurations did not fully converge to the ungated reference system during internal calibration (p. 11).
> 5. Sampled spectra have more pixels ($\sim 300$) than underlying coefficients (51/55), so $\mathbf{C}_f = \mathbf{D}_\mathrm{xp}\boldsymbol{\Sigma}_{cc}\mathbf{D}_\mathrm{xp}^T$ is rank-deficient and non-invertible, and diagonal-only $\chi^2$ ignores strong inter-pixel correlations. The forward simulator projects theoretical SEDs into coefficient space where the full covariance is invertible (p. 6, p. 17).
> 6. Compact PNe ($< 0.15''$ to avoid slitless blurring) have narrow emission lines and nearly zero continuum, anchoring the monochromatic LSF and dispersion relation even at the spectral edges (e.g. H$\alpha$ in BP) (p. 2, p. 4).
> 7. It adds a systematic variance floor $\sigma_\mathrm{sys}^2 = \gamma F_j$ ($\gamma \approx 0.05$ BP, $0.04$ RP) so bright calibrators do not dominate the global $\chi^2$ over photon-noise-limited faint stars, flattening reduced $\chi^2$ to $\approx 4$-5 across $G > 11$ (pp. 6-7).
> 8. A 1-2 nm physical dispersion drift above 800 nm (shared by QSOs and WC stars), redward astrophysical wind shifts in WN stars (P-Cygni + electron scattering), and 1-2 nm B-spline knot ringing at 520-640 nm (p. 14).

## Linked References
- [[04_Photometric_Processing_G_BP_RP]]
- [[DPACP-286_Synthetic_Photometry_BP_RP]]
- [[Gaia DR4 BP RP external calibration and synthetic photometry GSPC-DR4]]
- [[Gaia BP RP XP spectra, continuous basis coefficients, pseudo-wavelength and GaiaXPy]]
- [[Photometric standard stars]]
- [[Gaia_DR4_MOC]]
