---
title: "Quadratic limb darkening coefficients from the ExoCTK calculator for batman"
type: zettel
created: 2026-10-16
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - exoplanets
  - limb-darkening
  - batman
  - transits
---

# Quadratic limb darkening coefficients from the ExoCTK calculator for batman

> *batman needs two numbers for the stellar limb, and ExoCTK computes them from the stellar parameters and the band of the instrument.*

## The law

The quadratic limb darkening law, with $\mu = \cos\theta$ the cosine of the angle between the line of sight and the normal to the stellar surface,

$$\frac{I(\mu)}{I(1)} = 1 - u_1(1-\mu) - u_2(1-\mu)^2 .$$

At the centre of the disc $\mu = 1$ and $I = I(1)$. At the limb $\mu = 0$ and $I(0)/I(1) = 1 - u_1 - u_2$. See [[Stellar limb darkening, intensity profile and polynomial laws]].

## Getting the coefficients

1. Open the ExoCTK limb darkening calculator (not the NASA Exoplanet Archive).
2. Give the target or the stellar parameters $T_{\rm eff}$, $\log g$, $[{\rm Fe/H}]$.
3. Choose the stellar model grid and the bandpass of the instrument.
4. Choose the quadratic law and compute.
5. The result table has the two coefficients for each model and band. Those are $u_1$ and $u_2$ for batman (the assistant called the columns c1 and c2, *verify* the exact labels).

## Into batman

```python
params.limb_dark = "quadratic"
params.u = [u1, u2]
```

## My WASP-12 b values (Assignment 1, task F)

$u_1 = 0.272$, $u_2 = 0.257$, ATLAS9 models, TESS band, $T_{\rm eff} = 6265$ K, $\log g = 4.11$, $[{\rm Fe/H}] = 0.12$ (Leonardi et al. 2024). Then $1 - u_1 - u_2 = 0.471$, so the limb is at 47% of the central intensity in this band.

## Traps

- The coefficients depend on the **band**. A TESS value is wrong for a ground-based $R$ filter.
- batman wants `rp` and `a` in **stellar radii** and times in days. Wrong units give a broken light curve.

---

## Wikipedia definitions

- **Limb darkening**. The drop in brightness of a star from the centre of its disc toward the edge, because near the limb the line of sight reaches cooler, higher layers. ([Wikipedia](https://en.wikipedia.org/wiki/Limb_darkening))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-16 Computational Astrophysics, Lecture 05
- **Prof source**: POD_CA25_Laboratory_PyModule.pdf, slides 25 to 30
- [[Transit Modeling with batman]]
- [[Limb Darkening Computation with ldtk]]
- [[Transit contact times T14 and T23 and the circular-orbit duration relation]]
