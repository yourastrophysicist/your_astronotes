---
title: "Data-driven astrophysics and the computational approach"
type: zettel
created: 2026-09-29
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational
  - data-analysis
  - bayesian-inference
  - philosophy-of-science
---

# Data-driven Astrophysics and the Computational Approach

> *Data analysis, not any single science case, is the core of computational astrophysics: physical models are written as machine-readable code, confronted with observations, and validated, with exoplanet atmospheres serving as the worked example for Bayesian inference.*

---

## Core Idea

Two ways of doing science were contrasted in the opening lecture:

1. **Pen-and-paper theory**, deriving models analytically.
2. **Computational analysis**, telling a computer how to extract information from data and to evaluate models. This is the more common route in modern astrophysics.

A computer is useful because it is more controllable and logical than human intuition, and it scales to data volumes (for example tens of thousands of new exoplanets, each with its own systematics) that cannot be handled by hand.

## The Modelling Loop

$$\text{model} + \text{initial conditions} + \text{rules} \;\xrightarrow{\;\text{code}\;}\; \text{prediction} \;\longleftrightarrow\; \text{data}$$

Goals stated for the course:

- bridge the gap between observed data and physical knowledge,
- **validate** the theory against the data,
- study the **extremes** and feed them back into the model, since a good model must also predict unusual cases and not only average behaviour.

Whether the mapping between nature and a mathematical model is a true isomorphism is a philosophical question, but it is the best interpretive tool available.

## Why Visual Inspection Is Not Enough

In the warm-up, students tried to tell real galaxy images from simulated ones. Modern generative models (diffusion models, GANs) reproduce morphology and realistic background noise, and one image that seemed implausible was a real Hubble image. Validation therefore has to use statistical and physical consistency tests across a population, not appearance alone.

## Link to Bayesian Retrieval

Exoplanet atmospheres are the science case used to apply Bayesian frameworks to a high-dimensional parameter space and converge to a statistically interpretable solution. See [[Exoplanet atmospheric retrieval and TauREx framework]] and [[Nested sampling algorithm and Bayesian evidence computation]].

---

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-09-29 Computational Astrophysics, Lecture 00
- **Prof source**: POD_CA25_Lecture0.pdf, slides 1 to 18
- **Related**: [[Monte Carlo integration and cursed dimensions]], [[Supervised regression basis models and regularization]]
