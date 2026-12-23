---
layout: "default"
title: "Equivalent vs nonequivalent electrons"
---
a subtle but important distinction in working out the allowed terms of an atomic configuration.

## definitions

- **nonequivalent electrons**: electrons in different $(n, \ell)$ orbitals. Pauli exclusion places no constraint between them. all $(L, S)$ combinations are allowed.
- **equivalent electrons**: electrons in the **same** $(n, \ell)$ orbital. Pauli exclusion forbids two electrons with the same $(m_\ell, s)$, restricting the allowed terms.

## counting microstates

for $n_e$ equivalent electrons in a shell of capacity $t = 2(2\ell+1)$, the number of allowed microstates is

$$N_{\rm states} = \binom{t}{n_e} = \frac{t!}{n_e!(t - n_e)!}$$

each microstate has specific values of $M_L = \sum m_{\ell,i}$ and $M_S = \sum m_{s,i}$. the allowed $(L, S)$ terms are then the unique values of $(M_L, M_S)$ that organise into proper terms.

## the $np^2$ example

two equivalent $p$ electrons. capacity $t = 6$, $n_e = 2$, $N = 15$ microstates.

after listing all and grouping into terms, the allowed terms are:

$$np^2: \quad {}^3P, ^1D, ^1S$$

totalling $9 + 5 + 1 = 15$ states. 

these are the terms of carbon ground configuration. by [[Hund's rules]], $^3P$ is the ground term.

## the $np^3$ example

three equivalent $p$ electrons, $N = 20$ microstates.

allowed terms:

$$np^3: \quad {}^4S, ^2D, ^2P$$

totalling $4 + 10 + 6 = 20$. 

ground state: $^4S_{3/2}$ (nitrogen).

## the $np^4$ example (= $np^2$ holes)

four equivalent $p$ electrons. by **particle-hole symmetry**, $np^4$ has the same allowed terms as $np^2$ (since two empty orbitals have the same coupling structure as two filled ones):

$$np^4: \quad {}^3P, ^1D, ^1S$$

ground: $^3P_2$ (oxygen, since shell more than half-filled).

## why nonequivalent electrons are easier

for nonequivalent electrons in different orbitals, all combinations of $L$ and $S$ are independently allowed. you just compute the vectorial sum. example: $1s^1\,2p^1$ has $L = 1$ from the $p$ electron, $S = 0$ or $1$ from spin coupling, giving $^1P$ and $^3P$ terms (4 + 12 = 16 microstates, all allowed).

## Slater's procedure (general)

for any configuration with both equivalent and nonequivalent groups:
1. compute the allowed terms within each equivalent-electron subset separately.
2. couple the resulting terms vectorially with the nonequivalent groups.
3. the combinatorial count must match the binomial product.

textbooks (Cowan, *Theory of Atomic Structure*, Condon-Shortley) tabulate the allowed-terms tables for $\ell^n$ configurations up to filled shells.

<!-- ciroi-sync -->
## In Ciroi's notes

Ciroi counts the microstates with $N = \binom{t}{n_e}$, $t = 2(2\ell+1)$ (notes p. 9): 15 for $np^2$, 20 for $np^3$, 15 again for $np^4$. Grouping the $(M_L, M_S)$ pairs gives $^1D_2$, $^3P_{2,1,0}$, $^1S_0$ for $np^2$ and $np^4$, and $^2D_{3/2,5/2}$, $^2P_{1/2,3/2}$, $^4S_{3/2}$ for $np^3$.

For two **nonequivalent** $p$ electrons ($np\,mp$) every combination is allowed, $L = 2, 1, 0$ and $S = 1, 0$, giving $^3D_{3,2,1}$, $^1D_2$, $^3P_{2,1,0}$, $^1P_1$, $^3S_1$, $^1S_0$.

> [!note] Typo in the notes
> On notes p. 10 the $np^3$ terms are printed as "$^3P_{1/2}$, $^3P_{3/2}$". Three electrons give half-integer $S$, so the multiplicity must be even: the correct term is $^2P_{1/2,3/2}$.
<!-- /ciroi-sync -->

<!-- spec-figures -->
## Figures

![spec notes fig1-01 ground and low excited levels of](../../assets/images/spec_notes_fig1-01_ground_and_low_excited_levels_of.png)
*Figure 1.1 of Ciroi's notes: Ground and low excited levels of C I. Energy values are in cm$^{-1}$* (notes p. 11)
<!-- /spec-figures -->

## see also

- [[Quantum numbers and atomic states]]
- [[Atomic term symbols]]
- [[Hund's rules]]
- [[Russell-Saunders LS coupling]]
- [[Pauli principle and electron configurations]]
- [[Statistical weight g]]



## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 9, 10, 11

## Linked References

- [[Hund's rules]]
- [[OIII forbidden lines]]
- [[SII forbidden lines]]
- [[Spectroscopic ne diagnostics]]
- [[Astronomical_Spectroscopy_MOC]]


