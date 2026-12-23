---
title: "RobERt, a deep belief network that flags likely molecules in exoplanet emission spectra"
type: zettel
created: 2026-11-24
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - exoplanets
  - deep-learning
  - retrieval
---

# RobERt, a deep belief network that flags likely molecules in exoplanet emission spectra

> *Before a retrieval, a network trained on simulated spectra says which molecules are probably there, so the retrieval does not have to search every combination.*

## Why emission spectra need help (slide 21)
The temperature profile changes an emission spectrum strongly and is degenerate with composition, so the likelihood space is larger and more correlated than for transmission.

## RobERt (slides 23 to 25, Waldmann 2016)
- **Robotic Exoplanet Recognition**, a deep belief network that identifies spectral signatures over a wide range of temperature profiles and abundances.
- Trained on about 80k simulated emission spectra in two stages:
  1. **unsupervised**, learning the features of many varied spectra (similar to clustering);
  2. **supervised**, attaching labels to the learned features, "telling RobERt what the features are called".
- Layers of 900, 500, 200 and 50 neurons and 15 output labels (for example CH$_4$, H$_2$O, CO).
- Learns non-linear systems, generalises to unseen abundances, profiles and planets, and is robust to noise.
- Output, the probability of each molecule being present, used to pick the composition prior of the retrieval (TauREx "prior composition selection through pattern recognition", slide 18).

## Deep belief network in one line (my check)
A stack of restricted Boltzmann machines trained greedily one layer at a time without labels, then fine-tuned with labels. Slide 22 dates the revival of deep networks to Hinton et al. 2006 (printed as "Hilton").

## Caution (mine)
RobERt is only as good as its training grid. A molecule or a temperature profile outside the simulated set can be missed, which is why its output is a prior and the Bayesian retrieval still decides.

## Figures

![comp 2026-11-24 p24 robert dbn](../../assets/images/comp_2026-11-24_p24_robert_dbn.png)
*RobERt's layers, unsupervised then supervised training* (slide 24 of POD_CA26 Lecture 5)

## Wikipedia definitions

- **Deep belief network**. A generative graphical model of several layers of latent variables, trained layer by layer without supervision and then fine-tuned. ([Wikipedia](https://en.wikipedia.org/wiki/Deep_belief_network))

> Paraphrased from Wikipedia (CC BY-SA).

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-24 Computational Astrophysics, Lecture 11
- **Prof source**: POD_CA26_Lecture5_Retrieval_frameworks.pdf, slides 21 to 25
- [[Deep neural networks and backpropagation for astronomical spectra]]
- [[Feed-forward neural networks, hidden layers, the two-layer network function and universal approximation]]
- [[Exoplanet atmospheric retrieval and TauREx framework]]
