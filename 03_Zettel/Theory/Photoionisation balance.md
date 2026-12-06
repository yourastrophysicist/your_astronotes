---
layout: "default"
title: "Photoionisation balance"
---
the steady-state ionisation fraction of an element in a photoionised gas is set by **balance** between photoionisations (and possibly collisional ionisations) entering an ionisation stage and recombinations leaving it. central to nebular astrophysics.

## the equilibrium

for a single species $X$ with photoionisation rate $\Gamma$, recombination coefficient $\alpha$, and (often negligible) collisional ionisation rate $C$:
$$n_X^i\,\Gamma_i + n_X^i\,n_e\,C_i = n_X^{i+1}\,n_e\,\alpha_i$$

(rate of leaving stage $i$ = rate of entering stage $i$ from $i+1$).

ignoring $C$ (typical for HII regions at $T_e = 10^4$ K, far below the ionisation temperature):
$$\boxed{\, \frac{n_X^{i+1}}{n_X^i} = \frac{\Gamma_i}{n_e\,\alpha_i(T_e)} \,}$$

## qualitative features

- **high $\Gamma$**: more ionising photons, more atoms are ionised. ratio $\to$ high.
- **high $n_e$**: more recombinations, fewer atoms in the higher ionisation stage. ratio $\to$ low.
- **high $T_e$**: $\alpha$ decreases (slower electrons recombine more efficiently inverse), so ratio shifts toward higher ionisation.

so a **hotter, lower-density, well-illuminated** gas has higher ionisation. specifically:
$$\frac{n_X^{i+1}}{n_X^i} \propto \frac{\Gamma_i}{n_e}$$
the **ionisation parameter** $U \propto \Gamma/n_e$ controls the balance.

## the canonical HII region

for hydrogen at the centre of a Strömgren sphere around an O5 star ($Q_{H,\rm ion} \sim 10^{49}$ s$^{-1}$, $r \sim 1$ pc, $n_H \sim 100$ cm$^{-3}$):
- $\Gamma \sim 10^{-2}$ s$^{-1}$.
- recombination rate $\sim n_e \alpha \sim 10^2 \cdot 2.6 \times 10^{-13} \sim 3 \times 10^{-11}$ s$^{-1}$.

so $\Gamma / (n_e \alpha) \sim 10^9$, hugely in favour of ionisation. **only about 1 part in $10^9$ of hydrogen is neutral** in the bulk of the HII region. it's a fully ionised plasma except at the boundary.

## ionisation fronts

at the **boundary** of the Strömgren sphere, $\Gamma$ drops as the photon flux is consumed by recombinations interior. quantitatively, $\Gamma$ falls to zero at $r = R_S$ (Strömgren radius). the ionisation transitions from $\sim 100\%$ to $\sim 0\%$ over a thin shell:
$$\Delta r/R_S \sim 1/(n_H \sigma_{\rm bound-free} R_S)$$

very narrow ($\sim 10^{-3} R_S$), giving the **sharp Strömgren boundary**.

## ionisation stratification

in any extended ionised gas, **higher-ionisation species sit closer to the source**, **lower-ionisation species sit further out**. example for HII regions:
- **He III** (innermost): only where photons of $h\nu > 54.4$ eV can reach.
- **He II / O III / Ne III**: ionisation potentials $\sim 24$ to $35$ eV.
- **O II / N II / S III**: ionisation potentials $\sim 13$ to $20$ eV.
- **O I / S II / N I** at the boundary, where photons run out.

this is the **ionisation stratification** ([[Ionisation stratification]]).

## photoionisation codes

modern photoionisation codes (Cloudy, MAPPINGS V, MOCASSIN) solve the full ionisation balance for $\sim 30$ elements, $\sim 10$ ionisation stages each, plus thermal balance, line emission, dust, all self-consistently. the gold standard for nebular modelling.

<!-- spec-figures -->
## Figures

![spec_notes_fig8-01_the_ionization_degree_as_a_function.png](../../assets/images/spec_notes_fig8-01_the_ionization_degree_as_a_function.png)
*Figure 8.1 of Ciroi's notes: ionisation degree against distance for an O5 V and a B0 V star, CLOUDY models.* (notes p. 104)
<!-- /spec-figures -->

## see also

- [[Photoionization rate]]
- [[Recombination rate]]
- [[Collisional ionisation rate]]
- [[Ionisation parameter U]]
- Strömgren sphere
- [[Ionisation stratification]]
- [[Saha ionisation equation]] — LTE analogue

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

- [[BPT diagram]]
- [[Case A vs Case B recombination]]
- [[Collisional ionisation rate]]
- [[Dilution factor]]
- [[Equilibrium temperature]]
- [[Heating rate in HII regions]]
- [[Ionisation parameter U]]
- [[Ionisation parameter and ionisation state]]
- [[Ionisation stratification]]
- [[Lyman-alpha forest]]
- [[Photoionization rate]]
- [[Planetary nebula spectroscopy]]
- [[Recombination line emissivity]]
- [[Recombination rate]]
- [[Saha ionisation equation]]
- [[Statistical equilibrium equations]]
- [[Stromgren sphere derivation]]
- [[Stromgren sphere]]
- [[Supernova remnant spectroscopy]]
- [[Astronomical_Spectroscopy_MOC]]

