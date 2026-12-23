---
layout: "default"
title: "Gaia DR4 asteroid taxonomy from reflectance spectra, KL divergence, minimum spanning tree and fuzzy K-means"
---
# Gaia DR4 asteroid taxonomy from reflectance spectra, KL divergence, minimum spanning tree and fuzzy K-means

Gaia DR4 publishes BP/RP reflectance spectra for 100 648 Solar System objects and, for the first time, derives a self-contained asteroid taxonomy directly from Gaia spectra without imposing pre-existing ground-based templates. The resulting class labels and membership probabilities appear in `sso_source` under `taxonomic_class` and `taxonomic_class_probability`.

The classification pipeline uses an information-theoretic distance followed by two-stage clustering:

1. **Normalisation and distance**: each reflectance spectrum is normalised across its wavelength bins so it behaves as a discrete probability distribution $s_i = (s_{i1}, \dots, s_{iL})$. The dissimilarity between two spectra $s_i$ and $s_k$ is measured by the symmetrised Kullback-Leibler (KL) divergence:

$$d_{KL}(s_i,s_k) = \sum_{j=1}^{L} (s_{ij}-s_{kj})\log\frac{s_{ij}}{s_{kj}}$$

2. **Cluster discovery via minimum spanning tree (MST)**: to avoid noise blurring class boundaries, only high-quality spectra with $\mathrm{SNR} > 50$ enter the discovery step. Prim's algorithm builds a minimum spanning tree over the KL distance graph. Cutting edges according to a Davies-Bouldin index threshold and requiring at least 20 objects per cluster partitions the high-SNR sample into natural spectral classes. In DR4, this unsupervised step identifies 33 taxonomic classes.
3. **Full-sample assignment via fuzzy K-means**: once the cluster centres are defined from the MST clusters, fuzzy K-means assigns every reflectance spectrum in the catalogue (including those below $\mathrm{SNR} = 50$) to the classes, producing continuous membership probabilities (`taxonomic_class_probability`) rather than hard labels alone.

Because the taxonomy is probabilistic and derived solely from Gaia's broad optical-to-near-IR wavelength coverage, `taxonomic_class_probability` lets users filter for unambiguous class members or identify transitional objects sitting between spectral complexes.

## Source
- doc p. 752 (reflectance spectrum count: 100 648 objects)
- doc p. 801 to p. 802 (KL divergence, Prim's MST, Davies-Bouldin cut and fuzzy K-means)
- doc p. 861 (33 taxonomic classes found)

## See Also
- [[08_Solar_System_Objects]]
- [[Asteroid spin and triaxial shape from sparse Gaia photometry by genetic-algorithm inversion]]
- [[Asteroid belt, Kirkwood gaps and near-Earth asteroids]]
- [[Gaia_DR4_MOC]]
