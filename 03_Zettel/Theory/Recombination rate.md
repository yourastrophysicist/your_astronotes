---
layout: "default"
title: "Recombination rate"
---
the rate at which free electrons recombine with ions to form neutral atoms is the **recombination rate coefficient** $\alpha(T_e)$. balances ionisation in steady-state photoionised gas.

## the formula

per ion, the recombination rate is:
$$R_i = n_e \alpha_i(T_e)\quad\text{s}^{-1}$$

with $\alpha_i(T_e)$ the **recombination coefficient** in cm$^3$ s$^{-1}$ for ion stage $i$. depends weakly on $T_e$.

for hydrogenic recombination at $T_e = 10^4$ K:
- **Case A** (sums over all final levels including ground): $\alpha_A \approx 4.2 \times 10^{-13}$ cm$^3$ s$^{-1}$.
- **Case B** (excludes direct-to-ground, applicable in optically thick HII regions): $\alpha_B \approx 2.6 \times 10^{-13}$ cm$^3$ s$^{-1}$.

see [[Case A vs Case B recombination]].

## scaling

$\alpha \propto T_e^{-0.7}$ approximately. at lower $T_e$, electrons are slower and have more time to recombine; recombination rate increases.

at $T_e = 5000$ K: $\alpha_B \sim 4.5 \times 10^{-13}$ cm$^3$ s$^{-1}$.
at $T_e = 10^4$ K: $\alpha_B \sim 2.6 \times 10^{-13}$.
at $T_e = 2 \times 10^4$ K: $\alpha_B \sim 1.6 \times 10^{-13}$.

## the timescale

recombination time = $1/(n_e \alpha)$. for a typical HII region with $n_e = 10^2$ cm$^{-3}$ and $\alpha_B = 2.6 \times 10^{-13}$:
$$t_{\rm rec} = (10^2 \cdot 2.6 \times 10^{-13})^{-1}\,\text{s} \approx 4 \times 10^{10}\,\text{s} \approx 1200\,\text{yr}$$

so each ion takes $\sim$ kyr to recombine on average. compare with the ionisation timescale ($\sim 30$ s for a typical photon density): photoionisation is much faster than recombination, so an HII region maintains a high ionisation fraction.

## the dielectronic recombination

at $T \gtrsim 10^4$ K, an additional channel opens: **dielectronic recombination**, where the captured electron's kinetic energy excites a bound electron, forming a doubly-excited state that then radiatively cascades. dominant for many heavy ions at coronal temperatures.

contributes significantly to the total recombination rate at $T = 10^5$ to $10^7$ K. at HII region temperatures, radiative recombination dominates.

## the inverse of photoionisation

in steady state, balance:
$$n_X^i\,\Gamma_i = n_X^{i+1}\,n_e\,\alpha_i(T_e)$$

solve for the ion fraction:
$$\frac{n_X^{i+1}}{n_X^i} = \frac{\Gamma_i}{n_e\alpha_i}$$

so high $\Gamma$ or low $n_e$ (high $U$) means more ionised; low $\Gamma$ or high $n_e$ means less ionised. see [[Photoionisation balance]] and [[Ionisation parameter U]].

<!-- spec-figures -->
## Figures

![spec_notes_fig7-02_the_j_function_data_have_been.png](../../assets/images/spec_notes_fig7-02_the_j_function_data_have_been.png)
*Figure 7.2 of Ciroi's notes: The $\varphi_j$ function. Data have been taken from Spitzer (2004, Table 5.2).* (notes p. 98)
<!-- /spec-figures -->

## see also

- [[Photoionization rate]]
- [[Collisional ionisation rate]]
- [[Photoionisation balance]]
- [[Ionisation parameter U]]
- [[Optically thin recombination lines]]
- [[Recombination continuum]]
- [[Case A vs Case B recombination]]
- Strömgren sphere

## Vault Connections

- **Prof source**: intro_spec.pdf, slides 20 to 37


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Carrier generation and recombination**. "In solid-state physics of semiconductors, carrier generation and carrier recombination are processes by which mobile charge carriers (electrons and electron holes) are created and eliminated. Carrier generation and recombination processes are fundamental to the operation of many optoelectronic semiconductor devices, such as photodiodes, light-emitting diodes and laser diodes." ([Wikipedia](https://en.wikipedia.org/wiki/Carrier_generation_and_recombination))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Collisional ionisation rate]]
- [[Ionisation parameter U]]
- [[Photoionisation balance]]
- [[Photoionization rate]]
- [[Recombination continuum]]
- [[Stromgren sphere derivation]]
- [[Stromgren sphere]]
- [[Astronomical_Spectroscopy_MOC]]

