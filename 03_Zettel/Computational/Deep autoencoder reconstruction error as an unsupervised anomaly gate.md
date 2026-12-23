---
layout: "default"
title: "Deep autoencoder reconstruction error as an unsupervised anomaly gate"
---
# Deep autoencoder reconstruction error as an unsupervised anomaly gate

A **Deep Autoencoder (AE)** trained exclusively on verified inliers compresses an input feature vector $x \in \mathbb{R}^d$ through an encoder $f_\theta$ into a low-dimensional latent manifold and reconstructs it via a decoder $g_\phi$, minimising mean squared error:
$$s(x) = \|x - g_\phi(f_\theta(x))\|_2^2$$
At inference time, $s(x)$ serves as an unsupervised anomaly score. Genuine inliers lie near the learned nonlinear manifold and reconstruct with small error, whereas instrumental artifacts, corrupted feature vectors, and out-of-distribution contaminants violate inter-feature correlations and yield $s(x) > \tau_{\mathrm{filter}}$, exiting as `ANOMALY` before reaching downstream supervised classifiers.

## Autoencoder vs Isolation Forest in Gaia DR4
In [[DPACP-304_MACCHININOS]], an AE is compared against an Isolation Forest (IF) by maximising contaminant recall $\mathrm{CR}(f)$ subject to retaining at least 95% of verified RR Lyrae stars ($\mathrm{Purity}(f) \ge 0.95$, with $\tau_{\mathrm{filter}}$ at the 95th percentile of training reconstruction error; p. 5):
$$\hat{f} = \arg\max_{f \in \{\mathrm{AE}, \mathrm{IF}\}} \mathrm{CR}(f) \quad \text{subject to} \quad \mathrm{Purity}(f) \ge 0.95$$
On 17-feature (Full) and 13-feature (Light) Fourier descriptors, the AE blocks **91.3%** (Full) and **90.5%** (Light) of short-period eclipsing-binary and Cepheid contaminants (AUC = 0.977/0.974 in text), whereas IF flags only **21.2%** and **17.8%** because contaminants share similar path-length densities with RR Lyrae in Fourier space (p. 14-15).

![gdr4 p304 ae vs if](../../assets/images/gdr4_p304_ae_vs_if.png)
*Fig. B.1 of DPACP-304, p. 15. ROC curves comparing Deep Autoencoder vs Isolation Forest (top) and AE reconstruction MSE distributions separating RR Lyrae inliers from contaminants (bottom).*

## Source
- DPACP-304, Sect. 3.2 (p. 4-5) and Appendix B (p. 14-15).

## See Also
- [[DPACP-304_MACCHININOS]]
- [[MACCHININOS funnel architecture for rare-class validation in Gaia DR4 RR Lyrae]]
- [[Gaia_DR4_MOC]]
