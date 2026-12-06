---
layout: "default"
title: "Russell-Saunders LS coupling"
---
**Russell-Saunders coupling** (or **LS coupling**) is the angular-momentum coupling scheme valid when spin-spin and orbit-orbit interactions dominate over spin-orbit. for light atoms ($Z \lesssim 30$) this is the right framework, and it's how astronomical spectra are usually described.

## the construction

for a multi-electron atom in LS coupling:
1. **add up orbital angular momenta**: $\vec L = \sum_i \vec\ell_i$.
2. **add up spins**: $\vec S = \sum_i \vec s_i$.
3. **then couple** $\vec L$ and $\vec S$ to give total: $\vec J = \vec L + \vec S$.

allowed total values:
- $L$: integer between $\lvert \ell_1 - \ell_2\rvert$ and $\ell_1 + \ell_2$, for two electrons. for more, iterate.
- $S$: half-integer or integer, between $\lvert s_1 - s_2\rvert$ and $s_1 + s_2$. for $n$ electrons, $S \in \{0, 1, 2, \dots\}$ if $n$ even, $\{1/2, 3/2, \dots\}$ if odd.
- $J$: integer or half-integer, between $\lvert L - S\rvert$ and $L + S$.

each combination of $(L, S)$ is called a **term**; each combination of $(L, S, J)$ is a **multiplet sublevel** (often just called a "level").

## notation: term symbols

the term symbol is
$$n^{(2S+1)}L_J^{p}$$
- **$n$**: principal quantum number of the active electron.
- **$2S+1$**: multiplicity. $S = 0 \to 1$ (singlet), $S = 1/2 \to 2$ (doublet), $S = 1 \to 3$ (triplet).
- **$L$**: capital letter, S, P, D, F, G, ... for $L = 0, 1, 2, 3, 4, \dots$.
- **$J$**: subscript, the total angular momentum.
- **$p$**: parity, $e$ (even, $(-1)^{\sum\ell_i} = +1$) or $o$ (odd).

example: $2\,^3P_2^o$ means principal $n = 2$, multiplicity $3$ (so $S = 1$), $L = 1$, $J = 2$, odd parity.

## fine structure

a single $(L, S)$ term splits into $r = \min(2S+1, 2L+1)$ sublevels by spin-orbit interaction. the energy splitting is **fine structure**, typically $\sim 10^{-3}$ to $10^{-1}$ eV.

example: the $^2P$ term of Na has $J = 1/2$ and $J = 3/2$, the famous **D-doublet** at $5895.94$ Å and $5889.95$ Å, separated by $\sim 6$ Å.

## Hund's rules for the ground state

among all terms allowed by an electron configuration, the lowest-energy one (the ground state) is selected by:
1. highest $S$.
2. then highest $L$.
3. then $J = \lvert L - S\rvert$ if shell less than half-filled, $J = L + S$ if more than half-filled.

so for $C$ ($2p^2$): possible terms $^3P, ^1D, ^1S$. highest $S = 1$ $\to$ $^3P$. shell less than half $\to$ $J = 0$. ground state $^3P_0$.

see [[Hund's rules]] for the full statement.

## when LS coupling breaks down

for heavy atoms ($Z \gtrsim 80$), spin-orbit becomes comparable to or larger than spin-spin and orbit-orbit. in this case, individual $\vec j_i$ couple first:
$$\vec j_i = \vec\ell_i + \vec s_i$$
then $\vec J = \sum_i \vec j_i$. this is **jj coupling** ([[jj coupling]]).

intermediate-coupling cases are common in mid-$Z$ elements (Fe-peak elements in stars), where neither LS nor jj is strictly valid; the state is a quantum-mechanical mixture.

<!-- spec-figures -->
## Figures

![wiki_LS_coupling.png](../../assets/images/wiki_LS_coupling.png)
*[LS coupling.svg](https://commons.wikimedia.org/wiki/File:LS_coupling.svg), Maschen, Public domain, via Wikimedia Commons.*
<!-- /spec-figures -->

## see also

- [[Quantum numbers and atomic states]]
- [[jj coupling]]
- [[Atomic term symbols]]
- [[Hund's rules]]
- [[Selection rules]]
- [[Statistical weight g]]
- [[Hydrogen spectral series]]
- [[Helium energy levels]]

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 6, 13


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Angular momentum coupling**. "In quantum mechanics, angular momentum coupling is the procedure of constructing eigenstates of total angular momentum out of eigenstates of separate angular momenta. For instance, the orbit and spin of a single particle can interact through spin–orbit interaction, in which case the complete physical picture must include spin–orbit coupling." ([Wikipedia](https://en.wikipedia.org/wiki/Angular_momentum_coupling))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Atomic term symbols]]
- [[Equivalent vs nonequivalent electrons]]
- [[Forbidden vs permitted vs semiforbidden transitions]]
- [[Helium energy levels]]
- [[Hund's rules]]
- [[Quantum numbers and atomic states]]
- [[Selection rules]]
- [[Statistical weight g]]
- [[jj coupling]]
- [[Astronomical_Spectroscopy_MOC]]

