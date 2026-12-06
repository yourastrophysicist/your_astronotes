---
layout: "default"
title: "Two-level atom"
---
the simplest non-trivial atomic system: just two levels, ground $1$ and excited $2$, connected by one transition. the **two-level atom** is the toy problem that introduces the concept of **critical density** and the structure of forbidden-line emission.

## the rates

processes connecting the two levels:
- collisional excitation: $1 \to 2$ at rate $n_e q_{12}$.
- collisional de-excitation: $2 \to 1$ at rate $n_e q_{21}$.
- radiative spontaneous decay: $2 \to 1$ at rate $A_{21}$.
- (radiative absorption $1 \to 2$ from local radiation field; usually negligible in optically thin nebulae.)

in steady state, the population of level $2$ is set by **rates in $=$ rates out**:
$$n_1 n_e q_{12} = n_2 (A_{21} + n_e q_{21})$$

## solving for $n_2/n_1$

$$\frac{n_2}{n_1} = \frac{n_e q_{12}}{A_{21} + n_e q_{21}}$$

using detailed balance ($q_{12} = (g_2/g_1) e^{-E_{21}/k_BT_e} q_{21}$):
$$\frac{n_2}{n_1} = \frac{g_2}{g_1}\,e^{-E_{21}/k_BT_e}\,\frac{n_e q_{21}}{A_{21} + n_e q_{21}}$$

the first factor is the Boltzmann ratio (LTE result). the second is a correction from non-LTE.

## the two limits: critical density

define the **critical density**:
$$\boxed{\, n_c \equiv A_{21}/q_{21} \,}$$

then:

### low density ($n_e \ll n_c$)
$A_{21} \gg n_e q_{21}$. the second factor reduces to $n_e q_{21}/A_{21}$. so:
$$\frac{n_2}{n_1} \approx \frac{g_2}{g_1}\,e^{-E_{21}/k_BT_e}\,\frac{n_e}{n_c}$$
**every collisional excitation produces a photon**; line emissivity $\propto n_1 n_e q_{12}$, so $\propto n_e$ at fixed $T$.

### high density ($n_e \gg n_c$)
the second factor approaches $1$. so:
$$\frac{n_2}{n_1} \to \frac{g_2}{g_1}\,e^{-E_{21}/k_BT_e}$$
the Boltzmann ratio (LTE). collisional de-excitation removes excited atoms before they radiate. line emissivity saturates: $\propto A_{21}$, **independent of $n_e$**.

so the line "thermalises" at $n_e \sim n_c$.

## the line emissivity

$$j_\nu = n_2\,A_{21}\,h\nu/(4\pi)\,\phi(\nu)$$

at low $n_e$: $j \propto n_e n_1 \propto n_e^2$ in a fully ionised gas, $\propto e^{-E/k_BT_e}$.
at high $n_e$: $j \propto n_1 A_{21} \propto n_e$, no $e^{-E/k_BT_e}$ in the saturating regime.

## the diagnostic structure

### temperature diagnostics

if I take ratios of two transitions in the same atom with **different energy gaps**, the Boltzmann factor doesn't cancel:
$$\frac{j_1}{j_2} \propto \frac{e^{-E_1/k_BT_e}}{e^{-E_2/k_BT_e}} = e^{-(E_1 - E_2)/k_BT_e}$$
so the ratio is highly sensitive to $T_e$. this is the **temperature diagnostic** used by $[OIII]\,\lambda 4363/(\lambda 4959+5007)$ ([[OIII forbidden lines]]).

### density diagnostics

if I take ratios of two transitions from **different upper levels of the same multiplet** with very similar excitation energies but different $A_{21}$ and $q_{21}$, the Boltzmann factor cancels but the $n_e/n_c$ structure differs. this gives a **density diagnostic** like $[SII]\,\lambda 6716/\lambda 6731$ ([[SII forbidden lines]]).

## why forbidden lines are special

forbidden lines have very small $A_{21}$ ($\sim 10^{-2}$ to $10^0$ s$^{-1}$ vs $10^7$ to $10^9$ for permitted). consequence: very low $n_c \sim 10^2$ to $10^7$ cm$^{-3}$. so in nebular conditions ($n_e \sim 10^2$ to $10^5$ cm$^{-3}$), forbidden lines transition between low and high regimes within the observable density range, making them excellent **density diagnostics**.

permitted lines have $n_c \sim 10^{14}$ cm$^{-3}$, so they're always in the low-$n_e$ regime in real nebulae. their ratios depend mostly on populations, not on $n_e$.

<!-- spec-figures -->
## Figures

![spec_notes_fig5-01_an_observer_in_p_receives_the.png](../../assets/images/spec_notes_fig5-01_an_observer_in_p_receives_the.png)
*Figure 5.1 of Ciroi's notes: An observer in P receives the radiation from the star.* (notes p. 60)
<!-- /spec-figures -->

## see also

- [[Statistical equilibrium equations]]
- [[Critical density]]
- [[Collisional excitation rate]]
- [[Forbidden lines]]
- [[OIII forbidden lines]]
- [[SII forbidden lines]]
- [[Forbidden line diagnostics]]
- [[Spectroscopic Te diagnostics]]
- [[Spectroscopic ne diagnostics]]

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 63, 69, 70, 73


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Two-state quantum system|500](https://commons.wikimedia.org/wiki/Special:FilePath/Stern-Gerlach_experiment.svg?width=600)
*Lead figure of the Wikipedia article Two-state quantum system* ([Commons file page](https://commons.wikimedia.org/wiki/File:Stern-Gerlach_experiment.svg), Tatoute, CC BY-SA 4.0, as used on the Wikipedia article [Two-state quantum system](https://en.wikipedia.org/wiki/Two-state_quantum_system))

- **Two-state quantum system**. "In quantum mechanics, a two-state system (also known as a two-level system) is a quantum system that can exist in any quantum superposition of two independent (physically distinguishable) quantum states. The Hilbert space describing such a system is two-dimensional. Therefore, a complete basis spanning the space will consist of two independent states." ([Wikipedia](https://en.wikipedia.org/wiki/Two-state_quantum_system))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Collisional excitation rate]]
- [[Cooling rate in HII regions]]
- [[Critical density]]
- [[Dilution factor]]
- [[Forbidden line diagnostics]]
- [[Forbidden lines]]
- [[Local thermodynamic equilibrium LTE]]
- [[OIII forbidden lines]]
- [[Optically thin recombination lines]]
- [[SII forbidden lines]]
- [[Source function]]
- [[Spectroscopic Te diagnostics]]
- [[Spectroscopic ne diagnostics]]
- [[Statistical equilibrium equations]]
- [[Astronomical_Spectroscopy_MOC]]

