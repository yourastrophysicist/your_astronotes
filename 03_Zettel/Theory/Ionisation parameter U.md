---
layout: "default"
title: "Ionisation parameter U"
---
the **ionisation parameter** $U$ is a dimensionless ratio of ionising photons to atoms, capturing the balance between photoionisation and recombination in a photoionised gas. determines the ionisation state of the gas via a single number.

## the definition

$$\boxed{\, U \equiv \frac{Q_{H,\rm ion}}{4\pi r^2 n_H c} \,}$$

with:
- $Q_{H,\rm ion}$ = ionising-photon production rate of the source (s$^{-1}$).
- $r$ = distance from source.
- $n_H$ = total hydrogen density.
- $c$ = speed of light.

equivalently, $U =$ photon density / atom density. dimensionless.

## interpretation

$U$ measures how many ionising photons are available per H atom in the gas. since each atom is ionised by absorbing one photon, $U$ controls the ionisation rate **per atom** vs the local density:
$$\Gamma/n_e \propto U \cdot c$$

so high $U$ = high ionisation rate per atom = highly ionised gas.

## typical values

| environment | $\log U$ |
|---|---|
| diffuse ionised gas | $-4$ to $-3$ |
| HII regions | $-3$ to $-2$ |
| starburst galaxies | $-2.5$ to $-1.5$ |
| AGN narrow-line regions | $-2$ to $0$ |
| AGN broad-line regions | $0$ to $+1$ |

so $U$ spans $\sim 5$ orders of magnitude across astrophysical environments. AGN are typically more highly ionised than HII regions because their UV/X-ray luminosity is huge for a relatively small target (BLR clouds).

## the relation to ionisation stratification

within a single source, $U$ varies with distance:
$$U(r) = Q/(4\pi r^2 n_H c) \propto 1/r^2$$
so $U$ decreases outward. consequently, the ionisation state stratifies:
- inner region: high $U$, [OIII], He II, [Ne III] dominant.
- middle: $[OIII], [NII]$.
- outer: $[OII], [SII], [NI]$, neutral H.

this is **ionisation stratification** ([[Ionisation stratification]]).

## how to measure $U$

$U$ is not directly observable but can be inferred from line ratios. canonical:
- **$[OIII]\,\lambda 5007/[OII]\,\lambda 3727$**: high-vs-low ionisation species of O. ratio increases monotonically with $U$.
- **He II $\lambda 4686$/H$\beta$**: tracer of very-high-energy photons (54 eV), enhanced at high $U$ from hard ionising sources.
- **$[NeV]/[NeIII]$**: same logic for Ne.

forms one axis of the BPT diagram (roughly orthogonal to abundance/metallicity).

## the role in galaxy spectroscopy

modern HII region modelling uses $U$ as a key parameter alongside metallicity. observed line ratios constrain both:
- $[OII] + [OIII])/H\beta$ (R23) traces metallicity, with a known degeneracy at $\log(O/H) \sim 8.0$.
- $[OIII]/[OII]$ traces $U$ (with a small metallicity dependence).

so a 2D plot of $R_{23}$ vs $[OIII]/[OII]$ separates metallicity and ionisation parameter, both important for stellar / galaxy evolution work.

## the dimensionless conversion

dimensionless $U$ relates to the dimensional **photoionisation rate per H atom**:
$$\Gamma_{\rm per\,atom} = c\,n_\gamma\,\bar\sigma \approx c\,(U \cdot n_H)\,\bar\sigma$$

so $U$ is essentially the dimensionless control parameter. $c$ and atomic constants enter only as overall normalisation.

## see also

- [[Photoionization rate]]
- [[Recombination rate]]
- [[Photoionisation balance]]
- [[Ionisation stratification]]
- Strömgren sphere
- [[BPT diagram]]
- [[Forbidden line diagnostics]]
- [[H II region spectroscopy]]
- [[AGN spectroscopy]]

## Vault Connections

- **Prof source**: intro_spec.pdf, slides 20 to 37


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Photoionization|500](https://commons.wikimedia.org/wiki/Special:FilePath/Hubble_green_filaments_20150402.jpg?width=600)
*Lead figure of the Wikipedia article Photoionization* ([Commons file page](https://commons.wikimedia.org/wiki/File:Hubble_green_filaments_20150402.jpg), NASA, ESA, Galaxy Zoo Team and William Keel (University of Alabama, USA), Public domain, as used on the Wikipedia article [Photoionization](https://en.wikipedia.org/wiki/Photoionization))

- **Photoionization**. "Photoionization is the physical process in which an ion is formed from the interaction of a photon with an atom or molecule." ([Wikipedia](https://en.wikipedia.org/wiki/Photoionization))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[AGN spectroscopy]]
- [[Collisional ionisation rate]]
- [[Equilibrium temperature]]
- [[Heating rate in HII regions]]
- [[Ionisation parameter and ionisation state]]
- [[Ionisation stratification]]
- [[Photoionisation balance]]
- [[Photoionization rate]]
- [[Recombination rate]]
- [[Spectroscopic ne diagnostics]]
- [[Stromgren sphere derivation]]
- [[Stromgren sphere]]
- [[Astronomical_Spectroscopy_MOC]]

