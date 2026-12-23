---
title: "Sky mask breaks isotropy, the coupling kernel that mixes multipoles on the cut sky"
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

# Sky mask breaks isotropy, the coupling kernel that mixes multipoles on the cut sky

> *Cutting the Galaxy out of the map turns orthonormality into a coupling kernel, and the harmonic covariance stops being diagonal.*

---

## Why a mask
The Galactic plane sends dust, free-free and synchrotron photons that are not primordial. Even after combining the nine Planck channels to separate the black body CMB from the foregrounds, the centre stays too dirty, so about 70 something per cent of the sky is kept. The mask is $M(\hat\gamma) = 0$ in the band and $1$ outside.

## Derivation (class, 2026-11-09)
Full sky, $\frac{\Delta T}{T}(\hat\gamma) = \sum_{\ell_1m_1}a_{\ell_1m_1}Y_{\ell_1m_1}(\hat\gamma)$ and $a_{\ell m} = \int d\Omega\,\frac{\Delta T}{T}Y^\ast_{\ell m}$.

Cut sky, same projection with the mask inside,

$$\tilde a_{\ell m} = \int d\Omega\,\frac{\Delta T}{T}(\hat\gamma)M(\hat\gamma)Y^*_{\ell m}(\hat\gamma) = \sum_{\ell_1m_1}a_{\ell_1m_1}\underbrace{\int d\Omega\,M\,Y_{\ell_1m_1}Y^*_{\ell m}}_{K_{\ell m\ell_1m_1}}.$$

- $M = 1$ everywhere gives $K = \delta_{\ell\ell_1}\delta_{mm_1}$ by orthonormality, and $\tilde a_{\ell m} = a_{\ell m}$.
- A real mask gives a general kernel, computed numerically. The larger the mask, the stronger the coupling.

Covariance, using $\langle a_{\ell_1'm_1'}a^\ast_{\ell_2'm_2'}\rangle = C_{\ell_1'}\delta_{\ell_1'\ell_2'}\delta_{m_1'm_2'}$ to kill one sum,

$$\boxed{\langle\tilde a_{\ell_1m_1}\tilde a^*_{\ell_2m_2}\rangle = \sum_{\ell'm'}K_{\ell_1m_1\ell'm'}K^*_{\ell_2m_2\ell'm'}\,C_{\ell'}}$$

Not zero for $\ell_1\neq\ell_2$. The sum over $\ell'$ runs over every scale, so it links the two outer multipoles.

## Consequences
- The harmonic likelihood of the [[Full sky harmonic space likelihood of the CMB, a product over multipoles\|full sky]] is gone, the covariance is dense again.
- The naive pseudo-$C_\ell$ on the cut sky is biased. Its mean is a convolution of the true spectrum, $\langle\tilde C_{\ell_1}\rangle = \sum_{\ell_2}M_{\ell_1\ell_2}C_{\ell_2}$, with

  $$M_{\ell_1\ell_2} = \frac{2\ell_2+1}{4\pi}\sum_{\ell_3}(2\ell_3+1)W_{\ell_3}\begin{pmatrix}\ell_1&\ell_2&\ell_3\\0&0&0\end{pmatrix}^2, \qquad W_\ell = \frac{1}{2\ell+1}\sum_m|w_{\ell m}|^2,$$

  where $w_{\ell m}$ are the multipoles of the mask (slide 156, 3j algebra skipped in class). The fix is $\hat C_\ell = \sum_{\ell'}M^{-1}_{\ell\ell'}\tilde C_{\ell'}$, a few thousand by a few thousand inversion. This is the MASTER method (Hivon et al. 2002, arXiv:astro-ph/0105302), not named in class.
- The mask is one of three things that couple modes. The others are non white or non uniform noise and an anisotropic beam.

---

## Figures

![astrostat slide150 planck frequency maps](../../assets/images/astrostat_slide150_planck_frequency_maps.png)
*The nine Planck channels, the Galactic plane bright in all of them* (slide 150, ESA and the Planck Collaboration)

![astrostat slide155 gamma and mask coupling](../../assets/images/astrostat_slide155_gamma_and_mask_coupling.png)
*Bottom half, the coupling kernel of the mask* (slide 155)

![astrostat slide156 mask coupling matrix](../../assets/images/astrostat_slide156_mask_coupling_matrix.png)
*The coupling matrix and the corrected estimator* (slide 156)

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-09 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, pp. 150, 155, 156
- [[Gaussian inpainting of a masked sky map by conditioning]]
- [[CMB angular power spectrum estimator and cosmic variance]]
- [[Approximate Gaussian likelihood for the pseudo-C_ell with a covariance from simulations]]
- [[White uniform noise power spectrum, N_ell equal to the pixel variance times the pixel area]]
