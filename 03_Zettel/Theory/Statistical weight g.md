---
layout: "default"
title: "Statistical weight g"
---
the **statistical weight** $g$ of a level is its degeneracy: the number of microscopic states with the same energy. used in Boltzmann + Saha equations to weight populations.

## per multiplet sublevel ($J$)

a given $(L, S, J)$ sublevel has degeneracy:
$$g_J = 2J + 1$$
because $m_J$ takes $2J + 1$ values from $-J$ to $+J$.

## per term ($L, S$)

summing over all $J$ within an $LS$ term:
$$g_{LS} = (2L+1)(2S+1)$$

derivation: $\sum_{J = \lvert L-S\rvert}^{L+S}(2J+1)$. the algebra collapses to $(2L+1)(2S+1)$.

## per shell of given $(n, \ell)$ in a hydrogenic atom

each $(n, \ell)$ holds at most $2(2\ell+1)$ electrons. sum over all $\ell$ for given $n$:
$$g_n = \sum_{\ell=0}^{n-1} 2(2\ell+1) = 2n^2$$
the well-known $2, 8, 18, 32, \dots$ shell capacities.

## how $g$ enters Boltzmann

the Boltzmann distribution between two levels in the same ion:
$$\frac{n_i}{n_j} = \frac{g_i}{g_j}\,e^{-(E_i - E_j)/k_BT}$$
the $g_i/g_j$ factor accounts for level degeneracy. high-$J$ sublevels have proportionally more population just from counting.

## how $g$ enters Saha

between adjacent ionisation stages:
$$\frac{n_{i+1} n_e}{n_i} = \frac{2 g_{i+1}}{g_i}\,\left(\frac{2\pi m_e k_B T}{h^2}\right)^{3/2}\,e^{-\chi/k_BT}$$
the factor of $2$ in the numerator is the spin degeneracy of the free electron. $g_i$ and $g_{i+1}$ are the partition functions of the two ion stages.

## examples

- **H I ground**: $1\,^2S_{1/2}^e$, $g = 2J+1 = 2$.
- **H I $n = 2$**: total $g = 2n^2 = 8$. the level has $2\,^2S_{1/2}^e$ ($g = 2$) and $2\,^2P_{1/2}^o$ ($g = 2$) and $2\,^2P_{3/2}^o$ ($g = 4$), summing to $8$.
- **He I ground**: $1\,^1S_0^e$, $g = 1$.
- **C I ground**: $^3P_0$, $g = 1$ (only $J = 0$ sublevel).
- **Na I ground**: $3\,^2S_{1/2}^e$, $g = 2$.

## partition function

generalisation that includes all populated levels at temperature $T$:
$$Z(T) = \sum_i g_i\,e^{-E_i/k_BT}$$

at low $T$, $Z \approx g_{\rm ground}$ (only ground populated). at high $T$, more excited levels contribute. used in Saha when many levels are populated; tabulated in atomic-data libraries (NIST ASD, VALD).

<!-- spec-figures -->
## Figures

![wiki_Degenerate_energy_levels.png](../../assets/images/wiki_Degenerate_energy_levels.png)
*lead figure of the Wikipedia article [Degenerate energy levels](https://en.wikipedia.org/wiki/Degenerate_energy_levels). [Degenerate energy levels.svg](https://commons.wikimedia.org/wiki/File:Degenerate_energy_levels.svg), Anypodetos, CC BY-SA 4.0, via Wikimedia Commons.*
<!-- /spec-figures -->

## see also

- [[Atomic term symbols]]
- [[Quantum numbers and atomic states]]
- [[Russell-Saunders LS coupling]]
- [[Hund's rules]]
- [[Boltzmann equation in spectroscopy]]
- [[Saha ionisation equation]]
- [[Partition function]]

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 7, 8


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Degenerate energy levels|500](https://commons.wikimedia.org/wiki/Special:FilePath/Degenerate_energy_levels.svg?width=600)
*A visual representation of degenerate energy levels in a quantum system* ([Commons file page](https://commons.wikimedia.org/wiki/File:Degenerate_energy_levels.svg), Anypodetos, CC BY-SA 4.0, as used on the Wikipedia article [Degenerate energy levels](https://en.wikipedia.org/wiki/Degenerate_energy_levels))

- **Degenerate energy levels**. "In quantum mechanics, an energy level is degenerate if it corresponds to two or more different measurable states of a quantum system. Conversely, two or more different states of a quantum mechanical system are said to be degenerate if they give the same value of energy upon measurement." ([Wikipedia](https://en.wikipedia.org/wiki/Degenerate_energy_levels))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Absorption coefficient and oscillator strength]]
- [[Atomic term symbols]]
- [[Boltzmann equation in spectroscopy]]
- [[Equivalent vs nonequivalent electrons]]
- [[Hund's rules]]
- [[Partition function]]
- [[Quantum numbers and atomic states]]
- [[Russell-Saunders LS coupling]]
- [[Saha ionisation equation]]
- [[Astronomical_Spectroscopy_MOC]]

