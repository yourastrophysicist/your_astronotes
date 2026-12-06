---
layout: "default"
title: "Cosmological inflation"
---
**cosmological inflation** is a brief epoch of exponential accelerated expansion ($\ddot a > 0$, $a \propto e^{Ht}$) in the very early universe that simultaneously resolves the horizon, flatness, and monopole problems while stretching quantum fluctuations into the primordial seeds of all cosmic structure.

## definition

Wikipedia ([Inflation (cosmology)](https://en.wikipedia.org/wiki/Inflation_(cosmology))): in physical cosmology, cosmic inflation is a theory of exponential expansion of space in the early universe, lasting from roughly $10^{-36}$ to $10^{-32}$ seconds after the Big Bang.

the professor (course notes, Section 7, pp. 7.1-7.136; Cassata Topic 3, slides 4-6): original Section 7 (replaced by protoclusters in AY 2024/2025) shows how a slow-rolling scalar field $\phi$ with equation of state $w \approx -1$ shrinks the comoving Hubble radius $(aH)^{-1}$ by at least $e^N$ ($N \gtrsim 60$ e-folds).

## three Hot Big Bang puzzles solved

1. **horizon problem:** the comoving particle horizon at recombination subtends only $\sim 1.2^\circ$ on the CMB sky, yet opposite hemispheres share the same $2.7255$ K temperature to $10^{-5}$. Inflation stretches a single causally connected patch to larger than our entire observable universe.
2. **flatness problem:** from Friedmann, $\lvert\Omega(a) - 1\rvert = \lvert k\rvert c^2/(aH)^2$. In radiation and matter eras $(aH)^{-1}$ grows, pushing $\Omega$ away from $1$. During inflation $(aH)^{-1} \propto e^{-Ht}$ shrinks exponentially, driving $\lvert\Omega - 1\rvert \to 0$.
3. **monopole problem:** unwanted GUT topological relics are diluted by $e^{-3N} \lesssim 10^{-78}$.

## slow-roll dynamics and primordial perturbations

a homogeneous scalar inflaton field $\phi$ has energy density $\rho_\phi = \frac{1}{2}\dot\phi^2 + V(\phi)$ and pressure $P_\phi = \frac{1}{2}\dot\phi^2 - V(\phi)$. When kinetic energy is negligible ($\frac{1}{2}\dot\phi^2 \ll V(\phi)$, slow-roll parameters $\epsilon, \lvert\eta\rvert \ll 1$), $w = P_\phi/\rho_\phi \approx -1$ and $H \approx \sqrt{8\pi G V / 3} \approx \text{const}$.

quantum zero-point fluctuations of $\phi$ exit the Hubble horizon and freeze as classical, Gaussian, adiabatic, nearly scale-invariant scalar perturbations with power spectrum $P_{\rm prim}(k) = A_s (k/k_\ast)^{n_s - 1}$, predicting a slight red tilt ($n_s = 1 - 6\epsilon + 2\eta < 1$, confirmed by Planck: $n_s = 0.9649 \pm 0.0042$) and primordial tensor gravitational waves ($r = A_t/A_s = 16\epsilon$, bounded by BICEP/Keck + Planck at $r < 0.036$).

## what the professor stresses

- why inflation is needed not only for flatness and homogeneity, but to generate the nearly scale-invariant Harrison-Zel'dovich primordial power spectrum $P_{\rm prim}(k) \propto k^{n_s}$ (Topic 3, slides 4-6).
- why $n_s < 1$ (measured at $> 8\sigma$ by Planck) is a direct signature that $H$ slowly decreased as inflation rolled toward its end.

## likely oral questions

- *how does inflation solve the flatness problem mathematically?* $\lvert\Omega - 1\rvert \propto (aH)^{-2}$; accelerated expansion ($\ddot a > 0$) means $\frac{d}{dt}(aH) > 0$, so $(aH)^{-1}$ shrinks exponentially and drives $\Omega \to 1$.
- *what observational test would directly confirm the energy scale of inflation?* detecting primordial B-mode polarisation in the CMB, which measures $r = A_t/A_s \propto (E_{\rm inf}/10^{16}\,\text{GeV})^4$.

## where it goes wrong

- saying inflation predicts exact $n_s = 1$: slow-roll inflation predicts a slight red tilt ($n_s \approx 0.96-0.97$) because the inflaton must slowly roll down $V(\phi)$ so that inflation eventually ends.

## sources

- course notes, Section 7 (pp. 389-524 of PDF); Cassata Topic 3, slides 4-6
- Wikipedia, [Inflation (cosmology)](https://en.wikipedia.org/wiki/Inflation_(cosmology))
- Guth 1981, Phys. Rev. D 23, 347; Linde 1982, Phys. Lett. B 108, 389
- Planck Collaboration 2018 X (Inflation), A&A 641, A10, [arXiv:1807.06211](https://arxiv.org/abs/1807.06211)

## changes 2026-11-29

- enriched from Section 7 notes and Topic 3 slides, added slow-roll conditions and primordial tilt $n_s$, Wikipedia definition, verified Planck 2018 X arXiv ID, what the professor stresses, and oral questions.

## see also

- [[CMB power spectrum]]
- [[Polarization E and B modes]]
- [[Mass fluctuation spectrum and the Harrison-Zeldovich spectrum]]
- [[Protocluster detection techniques]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Cosmic inflation**. "In physical cosmology, cosmic inflation, cosmological inflation, or just inflation, is a theory of exponential expansion of space in the very early universe. This enormous expansion supercooled the universe and ended when the energy content of the field driving inflation condensed into hot, dense particles, a process called reheating." ([Wikipedia](https://en.wikipedia.org/wiki/Cosmic_inflation))
- **TASI Lectures on Inflation**. "In a series of five lectures I review inflationary cosmology. I begin with a description of the initial conditions problems of the Friedmann-Robertson-Walker (FRW) cosmology and then explain how inflation, an early period of accelerated expansion, solves these problems." ([arXiv:0907.5424](https://arxiv.org/abs/0907.5424))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[CMB power spectrum]]
- [[Polarization E and B modes]]
- [[Observational_Cosmology_MOC]]
