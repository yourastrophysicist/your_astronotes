---
layout: "default"
title: "Weak lensing and cosmic shear"
---
**weak lensing** is lensing with $\kappa \ll 1$: no multiple images, only a small coherent distortion (about 1%) of background galaxy shapes. averaging ellipticities over many galaxies measures the shear field, from which the projected mass is reconstructed. **cosmic shear** is the same effect produced by the large-scale structure itself, whose two-point statistics measure the matter power spectrum, $\Omega_m$ and $\sigma_8$.

## definition

Wikipedia ([Weak gravitational lensing](https://en.wikipedia.org/wiki/Weak_gravitational_lensing)): "In astronomy, weak gravitational lensing is a technique to map the mass distribution of astronomical objects." the presence of any mass bends passing light, producing gravitational lensing; in the weak regime the effect is detected statistically.

the professor's framing: weak lensing happens for $\kappa(\theta) < 1$, "a sub-critical surface mass density", producing "only stretching of source shapes and modest flux amplification", with a one-to-one map (notes p. 2.20). Section 2.5.6 (pp. 2.45-2.47): the method maps the mass of the cosmic web, which is "virtually impossible" with virial or X-ray methods, and "is completely unaffected by the uncertainties inherent in the bias parameter b". Enia (Lesson 2, slide 55): "strong lensing is when multiple images are generated, weak lensing is when these are not".

## the formula

a round source becomes an ellipse with axes $a \propto (1-\kappa-\gamma)^{-1}$, $b \propto (1-\kappa+\gamma)^{-1}$ (notes p. 2.19). the observable is the **reduced shear** $g = \gamma/(1-\kappa)$, and for random intrinsic orientations

$$\langle\epsilon\rangle \simeq g \simeq \gamma \quad (\kappa \ll 1)$$

the noise per galaxy is the intrinsic ellipticity dispersion $\sigma_\epsilon$, so with $N$ galaxies

$$\frac{S}{N} \simeq \frac{\gamma\sqrt N}{\sigma_\epsilon}$$

convergence power spectrum (Limber approximation, Enia Lesson 2, slide 57; Bartelmann and Schneider 2001):

$$P_\kappa(\ell) = \frac{9H_0^4\Omega_m^2}{4c^4}\int_0^{w_H}dw\,\frac{\bar W^2(w)}{a^2(w)}\,P_\delta\!\left(\frac{\ell}{f_K(w)}, w\right)$$

with $w$ the comoving distance, $f_K$ the comoving angular distance and $\bar W$ the source-redshift weight. it depends on the growth of structure ($P_\delta$), on $\Omega_m^2$, and on geometry ($f_K$).

## the derivation

1. **local mapping**: the Jacobian $A = (1-\kappa)I - \gamma(\text{trace-free})$ (see [[Lensing potential, convergence and shear]]). for $\kappa, \gamma \ll 1$ a circle of radius $R$ becomes an ellipse with ellipticity $\simeq\gamma$ along angle $\phi$.
2. **average**: galaxies are not round, $\sigma_\epsilon$ is much larger than $\gamma$, but intrinsic orientations are random, so the mean ellipticity in a cell estimates $g$ (Fig. 10: "by local averaging over the ellipticities of galaxy images, a local estimate of the tidal gravitational field can be obtained").
3. **invert**: $\gamma$ and $\kappa$ are both second derivatives of $\psi$, so in Fourier space $\hat\gamma = \frac{(\ell_1^2 - \ell_2^2) + 2i\ell_1\ell_2}{\ell^2}\hat\kappa$ (Kaiser-Squires inversion; standard, not written in the notes). this gives the mass map up to a constant (mass-sheet degeneracy).
4. **cosmic shear**: along every line of sight the deflections of many structures add. neighbouring light beams see similar structures, so ellipticities of nearby galaxies are correlated (Fig. 20). their correlation function or $P_\kappa(\ell)$ measures the projected matter power spectrum.
5. **tomography**: binning sources in redshift (photo-z) gives $P_\kappa$ for several source planes, a 3D view of structure growth (p. 2.47).

checks:
- order of magnitude (my check): with $\sigma_\epsilon \approx 0.3$ (a typical value, my assumption) and $\gamma \approx 0.01$ (Enia slide 58: "signal amplitude is tiny, order of 0.01"), S/N = 1 needs $N \approx (0.3/0.01)^2 = 900$ galaxies. this is why surveys need $10^5$-$10^9$ galaxies.
- tangential alignment around a cluster: images line up perpendicular to the radius vector (Fig. 10).

## worked numbers

- first systematic detection: Abell 1689 (1990, Enia Lesson 1, slide 14).
- CFHT Legacy Survey, about 450,000 galaxies on 6.5 deg$^2$, $\Lambda = 0$ assumed: a banana-shaped contour in the $\Omega_m$-$\sigma_8$ plane, suggesting low density; the largest uncertainty is the redshift distribution of the faint galaxies (notes Fig. 21, p. 2.46).
- the degeneracy direction is roughly $\sigma_8\Omega_m^{0.5} \approx$ const, which is why surveys quote $S_8 = \sigma_8(\Omega_m/0.3)^{0.5}$ (see [[Lensing as a cosmological probe]]).
- Euclid: 1.2 m telescope, visible imager 550-900 nm at 0.1 arcsec, NIR imager and spectrograph; weak lensing of about a billion galaxies with photometric redshifts and spectroscopic redshifts for at least 50 million (notes p. 2.47). launched July 2023 (the notes say "2021", Enia's 2023 slide says "July 2023 (fingers crossed!)").

## figures

![obscos_notes_s2_p131.png](../../assets/images/obscos_notes_s2_p131.png)
*Light rays from distant galaxies crossing a simulated cosmic web are deflected, so the shapes of neighbouring galaxies are distorted in a correlated way; right, the projected matter distribution (course notes, Section 2, Fig. 20, p. 2.46, from CFHT).*

![obscos_notes_s2_p105.png](../../assets/images/obscos_notes_s2_p105.png)
*Simulated weak lensing by a cluster: background galaxy ellipses align tangentially around the centre; local averages of ellipticity (sticks) trace the tidal field, from which the mass is reconstructed (course notes, Section 2, Fig. 10, p. 2.20, from C. Seitz and P. Schneider).*

![obscos_enia_l2_s59.png](../../assets/images/obscos_enia_l2_s59.png)
*Cosmological simulation: (A) effective convergence, (B) shear modulus $\gamma$, (C) and (D) shear components, next to the convergence power spectrum expression and the Euclid and Rubin missions (A. Enia, Lesson 2, slide 59).*

## what the professor stresses

- weak lensing maps total mass with no bias assumption, its "enormous potential" (p. 2.45).
- problems: weak signal; the PSF must be known precisely; solved statistically with large samples (p. 2.45).
- Enia's list of complications (Lesson 2, slide 58): signal of order 0.01, degenerate parameters, intrinsic alignments, photo-z accuracy $\sigma_{\rm NMAD} < 0.01$.
- tomography with spectroscopic and photometric redshifts (Euclid, p. 2.47).

likely oral questions:
- *how do you measure a 1% shear when galaxies are intrinsically elliptical?* average over many randomly oriented galaxies; noise $\sigma_\epsilon/\sqrt N$.
- *why is weak lensing free of bias?* it responds to total mass, not to how galaxies trace it.
- *what does cosmic shear constrain?* $P_\kappa(\ell)$, hence $\sigma_8$ and $\Omega_m$ (mainly $S_8$), and with tomography the growth of structure and dark energy.
- *main systematics?* PSF, intrinsic alignments, photo-z errors, shear calibration.

## where it goes wrong

- treating $\langle\epsilon\rangle$ as $\gamma$ near cluster cores: the estimator gives $g = \gamma/(1-\kappa)$.
- intrinsic alignments: galaxies formed in the same tidal field are aligned physically, mimicking shear.
- the mass-sheet degeneracy in cluster maps.
- the notes' Fig. 20 caption and Fig. 20 (microlensing) share a number; both exist in the PDF (pp. 2.43 and 2.46).

## see also

- [[Gravitational lensing - intro]]
- [[Strong vs weak lensing]]
- [[Lensing potential, convergence and shear]]
- [[Cluster mass from lensing, X-rays and galaxy dynamics]]
- [[Lensing as a cosmological probe]]
- [[Bartelmann_Schneider_2001_Weak_Gravitational_Lensing]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 2, pp. 2.18-2.20, 2.45-2.47; Figs. 9, 10, 20, 21.
- A. Enia, Lesson 1, slide 14; Lesson 2, slides 55-59.
- Wikipedia, [Weak gravitational lensing](https://en.wikipedia.org/wiki/Weak_gravitational_lensing).
- Bartelmann M., Schneider P. 2001, Phys. Rep. 340, 291, [arXiv:astro-ph/9912508](https://arxiv.org/abs/astro-ph/9912508).
