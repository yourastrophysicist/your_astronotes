---
layout: "default"
title: "Optically thin recombination lines"
---
**recombination lines** are emitted when a free electron recombines with an ion (e.g. H$^+ + e^- \to$ H$^\ast$ + $\gamma$), then cascades down through the atomic energy levels emitting photons. dominant in HII regions and AGN broad-line regions.

## the physical picture

step 1: an ion captures a free electron into some bound level $n$. process: $\rm H^+ + e^- \to \rm H^\ast(n) + h\nu_{\rm recomb}$. probability rate: $n_e n_p \alpha_n(T_e)$ per unit volume.

step 2: the captured electron cascades down through allowed transitions, emitting series-line photons until it reaches the ground state.

step 3: each emitted photon escapes (or doesn't) depending on local optical depth.

## emissivity from a single line

for a transition $u \to l$:
$$j_\nu = n_e n_{i+1}\,\alpha^{\rm eff}_{ul}(T_e)\,h\nu_{ul}$$
where $\alpha^{\rm eff}_{ul}$ is the **effective recombination coefficient** for the line: probability per recombination that the cascade passes through this specific transition.

units: cm$^3$ s$^{-1}$ (similar to recombination coefficient).

$\alpha^{\rm eff}$ has weak temperature dependence, $\propto T_e^{-1}$ approximately. tabulated for H, He, and other species (Storey & Hummer 1995, Pequignot et al. 1991).

## H$\alpha$ emissivity

at $T_e = 10^4$ K, $\alpha^{\rm eff}_{H\alpha} = 1.17 \times 10^{-13}$ cm$^3$ s$^{-1}$ (Case B, see below).
$$j(H\alpha) = n_e n_p\,\alpha^{\rm eff}_{H\alpha}\,h\nu_{H\alpha}$$

so for an HII region with $n_e \sim n_p \sim 100$ cm$^{-3}$:
$j(H\alpha) \sim 10^4 \cdot 1.17 \times 10^{-13} \cdot 3 \times 10^{-12}$ erg/cm$^3$/s $\sim 3.5 \times 10^{-21}$ erg/cm$^3$/s.

integrated over the volume of a Strömgren sphere, this gives a typical HII region $H\alpha$ luminosity, used as an SFR tracer ([[H-alpha SFR tracer]]).

## case A vs case B

ionising recombinations to ground (Lyman continuum and Lyman lines) can re-ionise other H atoms in dense gas. two limiting cases:
- **Case A**: optically thin to Lyman lines, all cascade photons escape. the Lyman alpha is just one line among many.
- **Case B**: **optically thick to Lyman lines**, but optically thin to Balmer and higher series. Lyman photons get re-absorbed and downgraded to higher series. **standard for HII regions**.

case B is the practical standard because real HII regions are usually optically thick to Lyman alpha. Case-B recombination coefficients (excluding direct recombinations to ground, which lead back to ionisation):
$$\alpha_B \sim 2.6 \times 10^{-13}\,\text{cm}^3\,\text{s}^{-1}\,\text{at } T_e = 10^4\,\text{K}$$

## Balmer line ratios in Case B

at $T_e = 10^4$ K, Case B:
$$\frac{F(H\alpha)}{F(H\beta)} = 2.86$$
$$\frac{F(H\gamma)}{F(H\beta)} = 0.466$$
$$\frac{F(H\delta)}{F(H\beta)} = 0.256$$

these are essentially **temperature-independent** (only $T_e^{-0.07}$ scaling), so they are very robust prediction for Balmer line ratios in HII regions.

deviations from these ratios are interpreted as **dust extinction**: the Balmer decrement gives $A_V$ via
$$E(B - V) \approx 2.0\,\log_{10}\left[\frac{F(H\alpha)/F(H\beta)|_{\rm obs}}{2.86}\right]$$

see [[Balmer decrement]].

<!-- spec-figures -->
## Figures

![spec_notes_fig5-02_figure_3_from_prozesky_smits_2018.png](../../assets/images/spec_notes_fig5-02_figure_3_from_prozesky_smits_2018.png)
*Figure 5.2 of Ciroi's notes: Figure 3 from Prozesky & Smits (2018). The departure coefficient $b_n$ is calculated for different temperatures and assuming $N_e = 10^4$ cm$^{-3}$. Solid lines are the results by Prozesky & Smits (2018), while dashed lines from Storey & Hummer (1995).* (notes p. 65)

![wiki_Emission_spectrum_H.png](../../assets/images/wiki_Emission_spectrum_H.png)
*[Emission spectrum-H.svg](https://commons.wikimedia.org/wiki/File:Emission_spectrum-H.svg), Merikanto, Adrignola, CC0, via Wikimedia Commons.*
<!-- /spec-figures -->

## see also

- [[Case A vs Case B recombination]]
- [[Recombination line emissivity]]
- [[H-alpha SFR tracer]]
- [[Balmer decrement]]
- [[Recombination continuum]]
- [[Hydrogen spectral series]]
- [[Two-level atom]]
- [[Statistical equilibrium equations]]

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 63, 65


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Emission spectrum|500](https://commons.wikimedia.org/wiki/Special:FilePath/MHL.png?width=600)
*Emission spectrum of a metal halide lamp* ([Commons file page](https://commons.wikimedia.org/wiki/File:MHL.png), Philips Lighting, CC BY-SA 2.5 nl, as used on the Wikipedia article [Emission spectrum](https://en.wikipedia.org/wiki/Emission_spectrum))

- **Emission spectrum**. "The emission spectrum of a chemical element or chemical compound is the spectrum of frequencies of electromagnetic radiation emitted due to electrons making a transition from a high energy state to a lower energy state. The photon energy of the emitted photons is equal to the energy difference between the two states." ([Wikipedia](https://en.wikipedia.org/wiki/Emission_spectrum))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Balmer continuum]]
- [[Case A vs Case B recombination]]
- [[Dilution factor]]
- [[Dust extinction in nebulae]]
- [[Emission line stars]]
- [[Recombination continuum]]
- [[Recombination line emissivity]]
- [[Recombination rate]]
- [[Rydberg-Ritz formula]]
- [[Two-photon emission]]
- [[Astronomical_Spectroscopy_MOC]]

