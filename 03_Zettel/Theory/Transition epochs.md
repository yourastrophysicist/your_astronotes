---
layout: "default"
title: "Transition epochs"
---
key cosmic epochs that mark transitions between qualitatively different regimes. these are the **landmarks** of cosmic history, useful for orienting any observational claim.

## the major transitions

| transition | $z$ | $T$ | age | what changes |
|---|---|---|---|---|
| **Planck era ends** | $\sim 10^{32}$ | $10^{32}$ K | $10^{-43}$ s | quantum gravity ends, classical spacetime begins |
| **inflation ends** | $\sim 10^{27}$ | $\sim 10^{16}$ GeV | $\sim 10^{-32}$ s | reheating; standard Hot Big Bang begins |
| **electroweak transition** | $\sim 10^{15}$ | $\sim 100$ GeV | $\sim 10^{-11}$ s | EW + EM differentiate |
| **QCD transition** | $\sim 10^{12}$ | $\sim 200$ MeV | $\sim 10^{-5}$ s | quarks confine into hadrons |
| **neutrino decoupling** | $\sim 10^{10}$ | $\sim 1$ MeV | $\sim 1$ s | neutrinos stop interacting |
| **$e^\pm$ annihilation** | $\sim 10^9$ | $\sim 0.5$ MeV | $\sim 30$ s | $T_\nu/T_\gamma = (4/11)^{1/3}$ established |
| **Big Bang nucleosynthesis** | $\sim 10^{9}$ to $10^8$ | $\sim 100$ keV | $\sim 1$ to $20$ min | $^4$He, D, $^7$Li synthesised |
| **matter-radiation equality** | $\sim 3400$ | $\sim 0.8$ eV | $\sim 50\,000$ yr | matter starts dominating |
| **photon decoupling** | $\sim 1100$ | $\sim 0.26$ eV | $\sim 380\,000$ yr | CMB released, photons free-stream |
| **Dark Ages start** | $\sim 1100$ | | $\sim 380\,000$ yr | no luminous sources |
| **first stars (Pop III)** | $\sim 20$ to $30$ | | $\sim 100$ to $200$ Myr | reionisation begins |
| **reionisation completes** | $\sim 6$ | | $\sim 1$ Gyr | universe becomes transparent again |
| **galaxy formation peak** | $\sim 1$ to $3$ | | $\sim 3$ to $5$ Gyr | most stars form |
| **matter-$\Lambda$ equality** | $\sim 0.3$ | | $\sim 10$ Gyr | $\rho_m = \rho_\Lambda$, transition to dark-energy era |
| **acceleration begins** | $\sim 0.7$ | | $\sim 8$ Gyr | $\ddot a > 0$ |
| **today** | $0$ | $2.725$ K | $13.8$ Gyr | observation epoch |

## the conceptual bins

three big bins:

### early universe ($t < 50\,000$ yr, $z > 3400$)
**radiation-dominated**. $a \propto t^{1/2}$. plasma, opaque to photons. all action at high temperature: BBN, neutrino decoupling, $e^\pm$ annihilation.

### intermediate ($50\,000$ yr $< t < 9$ Gyr, $0.5 < z < 3400$)
**matter-dominated**. $a \propto t^{2/3}$. CMB released at $z = 1100$ marks the beginning of this era's "visible" history. structure forms gravitationally.

### late universe ($t > 9$ Gyr, $z < 0.5$)
**dark-energy-dominated**. $a \propto e^{Ht}$. accelerated expansion. structure formation slows.

## the transitions that matter most for observation

the four most-cited:
1. **BBN** ($t \sim 1$ to $20$ min): produces $\eta = n_b/n_\gamma$, the "freeze-in" of light element abundances.
2. **matter-radiation equality** ($z \sim 3400$): turn-over of the matter power spectrum, observable in galaxy surveys.
3. **recombination** ($z \sim 1100$): CMB last-scattering surface. anisotropies encode early-universe physics.
4. **reionisation** ($z \sim 6$ to $10$): first ionising sources, end of the Dark Ages. CMB optical depth $\tau \sim 0.054$.

## the professor's version of the landmarks

course notes, Section 5, pp. 5.15-5.18, and Rodighiero slides, Chapter 5, slides 30-34, use rounder numbers with $H_0 = 71$ and $\Omega_m = 0.3$:

| landmark | notes value | eq. |
|---|---|---|
| equivalence | $z \simeq 3300$, $T \simeq 8200$ K, $t \simeq 65\,000$ yr | [5.26]-[5.28] |
| recombination | $z \simeq 1100$, $T \simeq 3000$ K, $t \simeq 380\,000$ yr | [5.21], [5.30] |
| neutrino decoupling, n/p freeze-out | $T \simeq 10^{10}$ K, $t \simeq 1$ s | [5.32], [5.36] |
| hadronic era ends | $T \simeq 10^{13}$ K, $t \simeq 10^{-6}$ s | p. 5.20 |
| deuterium bottleneck opens | $T \simeq 10^9$ K, $t \simeq 3$ min | p. 5.21 |
| end of BBN | $t \simeq 15$ min | p. 5.23 |
| reionization | $z \simeq 7$-$10$ | p. 5.10 |
| $\Lambda$ takes over | $z \simeq 0.7$ | Fig. 3C |

the 65 000 yr vs the $\sim 50\,000$ yr in the table above comes from the different $z_{\rm eq}$ and $H_0$; the notes also warn that $a \propto t^{2/3}$ from equivalence does not give $t_{\rm rec}$ correctly, because of $\Lambda$ (p. 5.17).

likely oral question: *order the epochs and give $T$ and $t$ for each.* use the table; the times in the radiation era follow from $t[{\rm s}] \simeq (1\,{\rm MeV}/kT)^2$, see [[Temperature-time relation]].

sources: course notes, Section 5, pp. 5.10, 5.15-5.23; Rodighiero slides, Chapter 5, slides 28-34; ages in the first table cross-checked against Planck 2018 ($t(z = 0.3) \approx 10.3$ Gyr, $t(z_{\rm eq}) \approx 51\,000$ yr, my check with astropy's Planck18).

## see also
- [[Temperature-time relation]]
- [[Adiabatic cooling of radiation and matter]]

- [[Brief thermal history]]
- [[Cosmic eras]]
- [[Matter radiation equality]]
- [[Photon decoupling and CMB]]
- [[Saha equation and recombination]]
- [[BBN_overview]]
- [[Reionization]]
- [[Cosmic_inventory_overview]]
- [[Friedmann equations]]
- [[ΛCDM current parameters]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- matter-$\Lambda$ equality age $\sim 10$ Gyr, not 9 Gyr; the era boundaries now use $t_{\rm eq} \approx 50\,000$ yr consistently (the old text said 100 000 yr in one place).


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Chronology of the universe**. "The chronology of the universe describes the history and future of the universe according to the current understanding of physical cosmology. In this model, the earliest stage that is supported by observational evidence is known as inflation, which occurred 13.8 billion years ago. During this epoch, space underwent a period of extremely rapid expansion in a tiny fraction of a second." ([Wikipedia](https://en.wikipedia.org/wiki/Chronology_of_the_universe))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Big Bang nucleosynthesis]]
- [[Decoupling]]
- [[Phase transitions]]
- [[Recombination]]
- [[Observational_Cosmology_MOC]]

