---
layout: "default"
title: "Bartelmann & Schneider (2001), Weak Gravitational Lensing"
---
## Metadata
- **Authors**: Matthias Bartelmann, Peter Schneider
- **Year**: 2001 (arXiv submission December 1999)
- **arXiv ID**: [arXiv:astro-ph/9912508](https://arxiv.org/abs/astro-ph/9912508)
- **ADS Bibcode**: `2001PhR...340..291B`
- **Journal**: *Physics Reports*, 340, 291-472
- **Sub-field**: astro-ph (cosmology, gravitational lensing)
- **Type**: review article

---

## Executive Summary
A long review of the theory and applications of weak gravitational lensing. In the authors' words, it summarises Friedmann-Lemaitre models, presents "the formalism of gravitational lensing and light propagation in arbitrary space-times", discusses "how weak-lensing effects can be measured", and applies the formalism to cluster mass reconstruction, lensing by large-scale structure (cosmic shear), QSO-galaxy correlations from magnification bias, galaxy-galaxy lensing, and weak lensing of the CMB. It became the standard reference for the convergence/shear formalism and the cosmic shear power spectrum used in later surveys (CFHTLS, KiDS, DES, HSC, Euclid).

---

## Key Equations & Theoretical Framework
**Lens mapping and its Jacobian**: with the deflection potential $\psi$, $\beta = \theta - \nabla\psi$ and

$$A = \begin{pmatrix}1-\kappa-\gamma_1 & -\gamma_2\\ -\gamma_2 & 1-\kappa+\gamma_1\end{pmatrix}, \qquad \kappa = \tfrac12\nabla^2\psi = \frac{\Sigma}{\Sigma_{\rm cr}}, \qquad \Sigma_{\rm cr} = \frac{c^2}{4\pi G}\frac{D_s}{D_d D_{ds}}$$

$\gamma_1 = \frac12(\psi_{11}-\psi_{22})$, $\gamma_2 = \psi_{12}$; magnification $\mu = 1/\det A = 1/[(1-\kappa)^2 - \lvert\gamma\rvert^2]$.

**Shear measurement**: image ellipticities are unbiased estimators of the reduced shear $g = \gamma/(1-\kappa)$ for randomly oriented sources; noise per galaxy set by the intrinsic ellipticity dispersion.

**Cluster mass reconstruction**: $\kappa$ from $\gamma$ by the Kaiser-Squires inversion, defined up to the mass-sheet degeneracy $\kappa \to \lambda\kappa + (1-\lambda)$.

**Cosmic shear (Limber approximation)**:

$$P_\kappa(\ell) = \frac{9H_0^4\Omega_m^2}{4c^4}\int_0^{w_H}dw\,\frac{\bar W^2(w)}{a^2(w)}\,P_\delta\!\left(\frac{\ell}{f_K(w)}, w\right)$$

sensitive to $\Omega_m$, $\sigma_8$, the growth of structure and geometry; the shear correlation functions and aperture statistics are integrals of $P_\kappa$.

---

## Use in the Observational Cosmology course
- The course notes (Section 2.4, "The general lensing solution") follow this formalism through Narayan and Bartelmann ([arXiv:astro-ph/9606001](https://arxiv.org/abs/astro-ph/9606001)): lensing potential [2.19], $\nabla\psi = \alpha$ [2.20], $\nabla^2\psi = 2\kappa$ [2.23], shear [2.31], Jacobian [2.32], magnification [2.33].
- A. Enia's Lesson 2 (slides 57-59) shows the convergence power spectrum above and simulated convergence/shear maps; the MACHO likelihood figure in the notes (p. 2.44) is credited to "Bartelmann 2005".
- Note: the printed course formula [2.32] has a sign error in the shear matrix; the matrix above is the correct one.

---

## Critical Findings & Scientific Impact
1. Unified, self-contained derivation of weak lensing from light propagation in perturbed FRW space-times to observables.
2. Set out the cosmic shear statistics later used to measure $S_8 = \sigma_8(\Omega_m/0.3)^{0.5}$.
3. Written just before the first cosmic shear detections (2000), so the observational sections describe expectations more than results.

---

## Vault Cross-References
- Core Theory: [[Lensing potential, convergence and shear]], [[Weak lensing and cosmic shear]], [[Cluster mass from lensing, X-rays and galaxy dynamics]]
- Related: [[Gravitational lensing - intro]], [[Strong vs weak lensing]], [[Lensing as a cosmological probe]]
- Map of Content: [[Observational_Cosmology_MOC]]
