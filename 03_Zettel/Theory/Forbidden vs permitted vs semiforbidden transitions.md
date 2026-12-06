---
layout: "default"
title: "Forbidden vs permitted vs semiforbidden transitions"
---
a tier list of atomic transitions by their Einstein $A$ coefficients (radiative decay rates), driven by which selection rules they satisfy.

## the three tiers

| type | symbol | typical $A$ rate | naming convention |
|---|---|---|---|
| permitted | E1 | $10^7$ to $10^9$ s$^{-1}$ | bare wavelength: $H\alpha\,\lambda 6563$, He I $\lambda 5876$ |
| semi-forbidden (intersystem) | E1 with $\Delta S \ne 0$ | $10^2$ to $10^5$ s$^{-1}$ | single bracket: $\mathrm{C}\,{\scriptstyle\mathrm{III}}]\,\lambda 1909$ |
| forbidden | M1 or E2 | $10^{-5}$ to $10^0$ s$^{-1}$ | square brackets: $[\mathrm{O}\,{\scriptstyle\mathrm{III}}]\,\lambda 5007$ |

ratio of total strengths: permitted $\gg$ semi-forbidden $\gg$ forbidden, by factors of $\sim 10^3$ each.

## permitted transitions

satisfy all electric dipole (E1) selection rules:
- parity changes.
- $\Delta\ell = \pm 1$ for the jumping electron.
- $\Delta L = 0, \pm 1$ (not $0\to 0$).
- $\Delta J = 0, \pm 1$ (not $0\to 0$).
- $\Delta S = 0$.

the bulk of stellar absorption / emission spectroscopy is permitted. Balmer lines, He I lines, Na D doublet, all permitted.

## semi-forbidden (intersystem) transitions

violate $\Delta S = 0$ but otherwise satisfy E1 rules. spin-orbit coupling mixes singlet and triplet states slightly, so what looks pure-singlet has a small triplet admixture. transitions between "different" multiplicities then proceed at small but non-zero rate.

notation: square bracket on the right side of the species, e.g.
$$\mathrm{C}\,{\scriptstyle\mathrm{III}}]\,\lambda 1909, \quad \mathrm{N}\,{\scriptstyle\mathrm{IV}}]\,\lambda 1486, \quad \mathrm{C}\,{\scriptstyle\mathrm{II}}]\,\lambda 2326$$
(the "]" originally from typewriter notation for "intersystem.")

importance: prominent in the **UV spectra of AGN broad-line regions and starburst galaxies**, where they coexist with strong permitted lines and provide independent diagnostics.

## forbidden transitions

violate parity-change requirement. proceed only by **magnetic dipole** (M1) or **electric quadrupole** (E2), $10^5$ to $10^8$ times weaker than E1.

notation: square brackets on both sides of the species:
$$[\mathrm{O}\,{\scriptstyle\mathrm{III}}]\,\lambda 4959, 5007, \quad [\mathrm{S}\,{\scriptstyle\mathrm{II}}]\,\lambda 6716, 6731, \quad [\mathrm{N}\,{\scriptstyle\mathrm{II}}]\,\lambda 6548, 6584$$

at terrestrial-laboratory densities, forbidden states are collisionally de-excited before they radiate (lifetime $\sim 1$ s vs collision timescale $\sim 10^{-9}$ s). they were dubbed "nebulium" lines for decades until Bowen 1927 identified them as forbidden $[OIII]$ transitions in low-density nebulae.

## why both forbidden and permitted matter

the **two together** give complementary diagnostics:
- **permitted lines** are reliable column-density indicators (always at full strength).
- **forbidden lines** are reliable density indicators (suppressed above $n_c$, so their ratios discriminate $n_e$ over $\sim 10^2$ to $10^7$ cm$^{-3}$).
- **forbidden line ratios from different upper levels of the same ion** (e.g. $[OIII]\,\lambda 4363/(\lambda 4959+5007)$) measure $T_e$.

so the entire framework of nebular diagnostics ($T_e$, $n_e$, abundances) hinges on knowing which lines are permitted, which forbidden, and how each behaves.

<!-- spec-figures -->
## Figures

![spec_notes_fig5-06_the_grotrian_diagram_of_o_iii.png](../../assets/images/spec_notes_fig5-06_the_grotrian_diagram_of_o_iii.png)
*Figure 5.6 of Ciroi's notes: The Grotrian diagram of [O III]λ2321, λ4363, λ4959, λ5007.* (notes p. 70)
<!-- /spec-figures -->

## see also

- [[Selection rules]]
- [[Atomic term symbols]]
- [[Russell-Saunders LS coupling]]
- [[jj coupling]]
- [[Forbidden lines]]
- [[OIII forbidden lines]]
- [[SII forbidden lines]]
- [[Forbidden line diagnostics]]
- [[Critical density]]

---

### Astronomical Spectroscopy Diagnostic Panels

![spec_theory_p62.png](../../assets/images/spec_theory_p62.png)
*Transition probabilities: E1 permitted ($A_{ki} \sim 10^7-10^9\,{\rm s}^{-1}$), M1 magnetic dipole ($A_{ki} \sim 10^{-2}-10^2\,{\rm s}^{-1}$), and E2 electric quadrupole ($A_{ki} \sim 10^{-4}-10^0\,{\rm s}^{-1}$) forbidden transitions.*

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, p. 70


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Selection rule**. "In physics and chemistry, a selection rule, or transition rule, formally constrains the possible transitions of a system from one quantum state to another. Selection rules have been derived for electromagnetic transitions in molecules, in atoms, in atomic nuclei, and so on. The selection rules may differ according to the technique used to observe the transition." ([Wikipedia](https://en.wikipedia.org/wiki/Selection_rule))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[AGN spectroscopy]]
- [[Absorption coefficient and oscillator strength]]
- [[Atomic term symbols]]
- [[Forbidden lines]]
- [[Selection rules]]
- [[jj coupling]]
- [[Astronomical_Spectroscopy_MOC]]

