---
layout: "default"
title: "Partition function"
---
the **partition function** $Z(T)$ of an ion encodes the total weight of all its bound levels at temperature $T$. enters Saha + Boltzmann implicitly when many levels matter, and is tabulated in atomic-data libraries.

## the definition

$$Z(T) = \sum_k g_k\,e^{-E_k/k_BT}$$

sum over all bound levels $k$ of the ion, with $g_k$ the statistical weight ([[Statistical weight g]]) and $E_k$ the energy above the ground state.

## limits

- at $T \to 0$: only ground populated, $Z \to g_{\rm ground}$.
- at high $T$: many excited levels populated, $Z$ grows.

example: H I at $T = 5800$ K (solar). ground at $0$, $n = 2$ at $10.2$ eV ($e^{-20.4} \sim 10^{-9}$), $n = 3$ at $12.1$ eV (smaller still). so $Z_{\rm HI}(5800) \approx g_1 = 2$ to better than $1\%$.

at $T = 20\,000$ K (B5), $k_BT = 1.7$ eV, $e^{-10.2/1.7} = e^{-6} \approx 0.0025$. now $Z_{\rm HI}(20\,000) \approx 2 + 8 \cdot 0.0025 + ...$, only $\sim 1\%$ correction. partition function is *still* close to $g_1$ because Saha takes over before excited levels matter.

## why it appears in Saha

the Saha equation written rigorously uses partition functions, not bare statistical weights:
$$\frac{n_{i+1} n_e}{n_i} = \frac{2 Z_{i+1}(T)}{Z_i(T)}\left(\frac{2\pi m_e k_BT}{h^2}\right)^{3/2}e^{-\chi/k_BT}$$

at most temperatures, $Z_i \approx g_i^{\rm ground}$ to a few percent (because excitation to high levels costs much more than $k_BT$). but in regimes where many levels are populated (large atoms, very high $T$, or near ionisation thresholds), the full $Z$ matters and is tabulated by Irwin 1981, Halenka & Madej, etc.

## practical truncation

the sum $Z = \sum g_k e^{-E_k/k_BT}$ formally diverges for hydrogenic ions because $g_n = 2n^2$ grows polynomially while $e^{-E_n/k_BT}$ approaches $1$ as $n \to \infty$. physically, the ion is ionised before reaching infinite $n$. the **partition-function regularisation**: truncate the sum at the level where the orbit size exceeds the average ion-ion separation (the "Mihalas" or "Hummer-Mihalas" cutoff, depending on density).

at typical stellar densities, this caps $n$ at $\sim 100$ to $300$, producing a finite $Z$.

## tabulated values

modern stellar-atmosphere codes (ATLAS9, MARCS, PHOENIX) have built-in partition functions from Kurucz or NIST data. for hand calculations, Allen's *Astrophysical Quantities* provides $Z_i(T)$ for common species.

quick-and-dirty: for most species below $T = 10^4$ K, $Z_i \approx g_i^{\rm ground}$ within $\sim 10\%$.

<!-- spec-figures -->
## Figures

![spec_notes_fig2-02_partition_function_of_h_i_solid.png](../../assets/images/spec_notes_fig2-02_partition_function_of_h_i_solid.png)
*Figure 2.2 of Ciroi's notes: Partition function of H I (solid red) and Na I (dashed green) according to Irwin (1981).* (notes p. 22)

![spec_notes_fig2-08_the_sodium_partition_functions_calculated_by.png](../../assets/images/spec_notes_fig2-08_the_sodium_partition_functions_calculated_by.png)
*Figure 2.8 of Ciroi's notes: The sodium partition functions calculated by Irwin (1981).* (notes p. 28)
<!-- /spec-figures -->

## see also

- [[Boltzmann equation in spectroscopy]]
- [[Saha ionisation equation]]
- [[Statistical weight g]]
- [[Population of excited levels]]
- [[Number density and energy density at thermal equilibrium]] — analogous in cosmological / photon-gas context

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 28, 30, 32, 33


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Partition function (statistical mechanics)|500](https://commons.wikimedia.org/wiki/Special:FilePath/Gasfas.png?width=600)
*Lead figure of the Wikipedia article Partition function (statistical mechanics)* ([Commons file page](https://commons.wikimedia.org/wiki/File:Gasfas.png), User Rogper on sv.wikipedia, Public domain, as used on the Wikipedia article [Partition function (statistical mechanics)](https://en.wikipedia.org/wiki/Partition_function_%28statistical_mechanics%29))

- **Partition function (statistical mechanics)**. "In physics, a partition function describes the statistical properties of a system in thermodynamic equilibrium. Partition functions are functions of the thermodynamic state variables, such as the temperature and volume. Most of the aggregate thermodynamic variables of the system, such as the total energy, free energy, entropy, and pressure, can be expressed in terms of the partition function or its derivatives." ([Wikipedia](https://en.wikipedia.org/wiki/Partition_function_%28statistical_mechanics%29))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Boltzmann equation in spectroscopy]]
- [[Population of excited levels]]
- [[Saha ionisation equation]]
- [[Statistical weight g]]
- [[Astronomical_Spectroscopy_MOC]]

