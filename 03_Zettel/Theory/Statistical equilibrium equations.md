---
layout: "default"
title: "Statistical equilibrium equations"
---
in non-LTE plasmas (HII regions, planetary nebulae, AGN narrow-line regions), atomic level populations are not given by Boltzmann + Saha. instead they're set by balance of all microscopic rates entering and leaving each level. the **statistical equilibrium (SE) equations** are this balance:

## the equation

for each level $i$:
$$n_i \sum_{j \ne i} R_{ij} = \sum_{j \ne i} n_j R_{ji}$$

where $R_{ij}$ is the transition rate from $i$ to $j$ (sum of all processes: radiative, collisional, recombinations into level $i$ from continuum, ...).

interpretation: in steady state, the total rate of leaving level $i$ equals the total rate of entering level $i$.

at fixed temperature $T_e$ and density $n_e$, this is a **linear system** in $n_i$: solve simultaneously for all levels.

## the rate matrix

practical form: for $K$ levels, the SE matrix is $K \times K$. each row balances populations into / out of one level. one row (the normalisation) is replaced by $\sum n_i = n_{\rm tot}$.

## the rates included

each transition can have multiple physical channels:
- **collisional** (electron-impact): $C_{ij} = n_e q_{ij}(T_e)$.
- **radiative permitted**: $A_{ji}$ for spontaneous emission, $B_{ij} u_\nu$ for absorption + stimulated emission.
- **radiative forbidden** (M1, E2): same form, much smaller $A$.
- **photoionisation / photorecombination**: connecting bound levels to continuum.
- **dielectronic recombination**: in highly ionised plasmas.
- **autoionisation**: relevant in some species.

modern codes (Cloudy, MAPPINGS, MOCASSIN) include all of these and solve the full SE for tens to hundreds of levels per ion.

## simplification: two-level atom

for many practical questions (forbidden line emission, single-doublet ratios), the **two-level atom** approximation (one ground + one excited) gives a useful closed-form solution. see [[Two-level atom]] for the full derivation.

## the LTE limit

if collisions dominate and detailed balance holds, the SE equations reduce to Boltzmann + Saha at $T_e$. this is the LTE limit. away from LTE, populations are set by the radiation field as well as the collision rates.

## why this matters

the line emissivity depends on the **upper-level population**:
$$j_\nu = n_u\,A_{ul}\,h\nu_{ul} \cdot \phi(\nu)/(4\pi)$$

so to predict line strengths in non-LTE, you **must** solve SE rather than just use Boltzmann.

key examples:
- **forbidden lines** in HII regions: $A_{ul}$ is small, so the upper level is depopulated only by collisional de-excitation; SE links the population to $T_e$ and $n_e$.
- **chromospheric lines** in cool stars: radiation pumping competes with collisions; explicit NLTE.
- **stellar wind lines**: photon-driven, strongly NLTE.

## the SE algorithm in nebular codes

most photoionisation codes iterate:
1. assume an initial $T_e(r), n_e(r)$ profile.
2. solve SE for each species at each radius.
3. compute heating + cooling from the resulting line + continuum emission.
4. update $T_e(r)$ to balance heating + cooling.
5. update $n_e(r)$ from charge conservation.
6. iterate until convergence.

this is the photoionisation equilibrium calculation (Cloudy, MAPPINGS V).

<!-- spec-figures -->
## Figures

![spec_notes_fig5-05_scheme_of_a_3_level_atom.png](../../assets/images/spec_notes_fig5-05_scheme_of_a_3_level_atom.png)
*Figure 5.5 of Ciroi's notes: Scheme of a 3–level atom: electrons at level 3 decay to level 2 and 1, electrons at level 2 decay to level 1.* (notes p. 69)
<!-- /spec-figures -->

## see also

- [[Two-level atom]]
- [[Collisional excitation rate]]
- [[Critical density]]
- [[Forbidden lines]]
- [[Local thermodynamic equilibrium LTE]]
- [[Boltzmann equation in spectroscopy]]
- [[Saha ionisation equation]]
- [[Photoionisation balance]]
- [[Source function]]

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 59, 60, 61, 64


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Detailed balance**. "In thermodynamics, the principle of detailed balance says that every process of energy transfer in one direction must also allow energy transfer in the opposite direction, and in equilibrium, the flux in both directions must be equal. For example, the principle can be used in kinetic systems which are decomposed into elementary processes (collisions, or steps, or elementary reactions)." ([Wikipedia](https://en.wikipedia.org/wiki/Detailed_balance))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Collisional excitation rate]]
- [[Critical density]]
- [[Dilution factor]]
- [[Forbidden line diagnostics]]
- [[Local thermodynamic equilibrium LTE]]
- [[Optically thin recombination lines]]
- [[Source function]]
- [[Two-level atom]]
- [[Astronomical_Spectroscopy_MOC]]

