---
title: "LACHESIS Bayesian model averaging of stellar isochrone grids"
type: zettel
created: 2026-10-06
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - stellar-models
  - bayesian
  - isochrones
  - paper-digest
---

# LACHESIS Bayesian model averaging of stellar isochrone grids

> *LACHESIS fits a star with five independent stellar-model grids and mixes the results weighted by the evidence, so the error bar includes the disagreement between grids.*

---

## Problem
Different groups build different stellar-model grids (**MIST, PARSEC, BaSTI, Dartmouth, YaPSI**) with different treatments of convection, mixing, rotation and helium. People pick one grid, so the error bar contains only the data noise and is **narrow but overconfident**. The grids differ by about **5% in mass and 20% in age**, comparable to the error bars.

## Method (Vines and Ware, October 2026, Python package)
1. Input a Gaia ID, collect photometry in about 15 bands and the distance.
2. Build a model star with evolutionary stage, age, metallicity, distance and dust, which predicts the brightness.
3. Fit each of the five grids.
4. **Mix the posteriors** with weights from the Bayesian evidence, so grids that match the data better get more weight. Grids use a common luminosity to magnitude conversion so no grid is favoured for covering a larger range.

## Result
- If the grids agree the answer looks like any of them. If they disagree the posterior **widens**. The error bar is wider but honest, one does not gain precision, one gains an error bar to trust.
- Tests on benchmark stars (asteroseismic stars and eclipsing binaries). Mass and radius are recovered well with a mass bias of about 3%, but **age is poor** (worst case about 48%), and works better for subgiants than for main-sequence stars. The next step is to add asteroseismic data.

## Comparison with PLATO goals
Quoted precisions (radius 2%, mass 4%, age 30%) are optimistic compared with ordinary practice and still far from PLATO targets of 3%, 10% and 10% in age, which come from asteroseismology, see [[Asteroseismology for stellar mass, radius and age, and why the planet age equals the star age]].

## Statistical notes
Posterior, evidence and benchmark are the Bayesian tools used, see [[Bayesian model averaging]] and [[Bayesian evidence and model selection]].

---

## Wikipedia definitions

- **Bayesian model averaging**. A statistical method that combines the predictions of several models weighted by how well each is supported by the data. ([Wikipedia](https://en.wikipedia.org/wiki/Bayesian_model_averaging))
- **Isochrone**. In stellar astrophysics, the curve on the Hertzsprung-Russell diagram for stars of the same age. ([Wikipedia](https://en.wikipedia.org/wiki/Isochrone))
- **Hertzsprung-Russell diagram**. A plot of stellar luminosity against temperature on which stars of different masses and ages occupy characteristic tracks. ([Wikipedia](https://en.wikipedia.org/wiki/Hertzsprung%E2%80%93Russell_diagram))
- **Gaia**. The ESA astrometry mission that supplies parallaxes and photometry for more than a billion stars. ([Wikipedia](https://en.wikipedia.org/wiki/Gaia_(spacecraft)))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Hertzsprung-Russell diagram|600](https://commons.wikimedia.org/wiki/Special:FilePath/HR-diag-no-text-2.svg?width=700)
*Hertzsprung-Russell diagram* ([Commons file page](https://commons.wikimedia.org/wiki/File:HR-diag-no-text-2.svg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-06 Exoplanetary Astrophysics
- [[Bayesian model averaging]]
- [[Bayesian evidence and model selection]]
- [[Bayesian Inference and Bayes Theorem in Astronomy]]
- [[PLATO benchmark stars and the B1 B2 B3 levels]]
- [[Asteroseismic and eclipsing binary benchmark stars]]
- **Verify**: the paper is arXiv 2610.01931, which is in your literature folder. The recording is garbled on some numbers, check the paper before citing them.
