---
layout: "default"
title: "Unsupervised multimodal embeddings of Gaia DR4 variables, two-stage VaDE and the vari_unsupervised table"
---
# Unsupervised multimodal embeddings of Gaia DR4 variables, two-stage VaDE and the vari_unsupervised table

Supervised variable-star classifiers depend on the completeness and class priors of their training catalogues, which can suppress rare or overlapping populations. Gaia DR4 adds a complementary label-free representation in the new `vari_unsupervised` table for 101,836,005 primary variable sources (GVD probability > 0.5 and >= 40 clean G FoV transits), trained without ever using class labels.

Two independent models are trained and must not be mixed (distinguished by `model_name`): `VADE_BRIGHT` (6,472,477 sources with median $G \le 15$ mag, ingesting G light curves, BP/RP mean spectra, and RVS mean spectra) and `VADE_FAINT` (95,363,528 sources with $G > 15$ mag, dropping RVS). Each uses a two-stage deep architecture:
- **Stage 1 (unimodal autoencoders, 16-D code each):** a recurrent encoder with attention for the G light curve phase-folded at twice the inverse `hybrid_frequency` (to keep both eclipses of binaries); a fully-connected encoder for the 2D conditional $\Delta m \mid \Delta t$ histogram; dual convolutional encoders for BP and RP mean spectra; and a convolutional stack for RVS mean spectra.
- **Stage 2 (multimodal VaDE):** fuses the frozen Stage-1 codes with three log10 scalars ($\sigma_G$, folding frequency $\nu$, amplitude $A_\nu$) into an 18-dimensional latent space (`latent_coordinates`, `latent_coordinates_error`) regularised by a $K = 50$ Gaussian-mixture prior:
$$\mathcal{L} = \mathcal{L}_{\mathrm{rec}} + \beta\,\mathcal{L}_{\mathrm{KL}}$$
with $\beta = 0.25$ (bright) and $0.20$ (faint). Unlike a standard single-Gaussian VAE, the Gaussian mixture lets distinct astrophysical clusters form naturally. A parametric UMAP network projects the 18-D latent means to 2D (`visualization_coordinate1`, `visualization_coordinate2`) for direct ADQL queries.

Even though parallax is never provided as an input, simple rectangular ADQL cuts in 2D visualisation space retrieve non-radial pulsators that fall cleanly on their parallax-derived CMD loci, resolve RR Lyrae subtypes (RRab vs RRc), and recover 79% (3,885/4,931) of known TESS/Gaia $\gamma$ Doradus pulsators (producing 54,906 candidates) where DR4 supervised classification labelled only 21 as `GDOR` because `SOLARLIKE` outnumbered `GDOR` by > 1000x in training. Note that 3 coordinates in `VADE_BRIGHT` (indices 1, 5, 14) and 4 in `VADE_FAINT` (4, 12, 14, 17) are inactive constants.

![gdr4 p298 architecture](../../assets/images/gdr4_p298_architecture.png)
*Fig. 1 of DPACP-298, p. 4. Two-stage multimodal architecture combining modality-specific Stage-1 autoencoders with a Stage-2 Gaussian-mixture VaDE.*

## Source
- DPACP-298, p. 2-5, 9-12

## See Also
- [[DPACP-298_Neural_Network_Organisation_of_Variables]]
- [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]
- [[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
