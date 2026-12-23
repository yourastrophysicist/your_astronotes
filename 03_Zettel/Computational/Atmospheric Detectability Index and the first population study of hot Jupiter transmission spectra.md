---
title: "Atmospheric Detectability Index and the first population study of hot Jupiter transmission spectra"
type: zettel
created: 2026-11-24
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - exoplanets
  - retrieval
  - bayesian-evidence
---

# Atmospheric Detectability Index and the first population study of hot Jupiter transmission spectra

> *Retrieve thirty planets the same way, score how strongly each spectrum prefers an atmosphere over a flat line, and look for trends.*

## The sample (slides 28 and 29, Tsiaras et al. 2018)
Thirty hot Jupiters observed with Hubble WFC3 and retrieved homogeneously. Each panel gives the Bayesian log-evidence $\log E$ and the ADI. The top of the ranking,

| Planet | ADI |
| :--- | :--- |
| HAT-P-26b | 41.79 |
| WASP-76b | 37.26 |
| WASP-39b | 36.70 |
| WASP-12b | 28.27 |
| WASP-52b | 26.59 |
| HAT-P-32b | 20.36 |
| HD 209458b | 16.97 |
| WASP-121b | 13.50 |
| WASP-69b | 12.84 |

## What ADI is (my check, Tsiaras et al. 2018)
The positive log Bayes factor between the best atmospheric model and a flat-line model with no atmosphere,

$$\mathrm{ADI} = \max\!\left(0,\ \ln E_{\rm atm} - \ln E_{\rm flat}\right).$$

On slide 30 the dashed lines mark ADI $\approx 3$ (3σ) and ADI $\approx 11$ (5σ). The evidence comes from nested sampling ([[Nested sampling algorithm and Bayesian evidence computation]]).

## Any correlations yet? (slide 30)
- **ADI against temperature**, coloured by incident flux: the strongest detections include hot, highly irradiated planets (WASP-12b, WASP-121b, WASP-76b), but cool planets such as HAT-P-26b and WASP-39b also score high.
- **ADI against radius**: most planets above 5σ are larger than about 1.2 $R_J$, with HAT-P-26b (about 0.55 $R_J$) as the clear exception.
- No single parameter orders the sample (my reading of the plot). The slide leaves the question open.

## Why it matters (mine)
ADI says how much the data prefer an atmosphere, not which molecule. A large scale height (hot, puffy, low gravity) makes the signal larger, so ADI mixes atmospheric physics with observability. That is the step from single planets to the "taxonomy" asked on slide 46.

## Figures

![comp 2026-11-24 p28 adi spectra](../../assets/images/comp_2026-11-24_p28_adi_spectra.png)
*WFC3 spectra ranked by ADI* (slide 28 of POD_CA26 Lecture 5)

![comp 2026-11-24 p30 adi correlations](../../assets/images/comp_2026-11-24_p30_adi_correlations.png)
*ADI against temperature and radius* (slide 30)

![comp 2026-11-24 p46 exoai population](../../assets/images/comp_2026-11-24_p46_exoai_population.png)
*Population analysis, is a taxonomy possible?* (slide 46)

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-24 Computational Astrophysics, Lecture 11
- **Prof source**: POD_CA26_Lecture5_Retrieval_frameworks.pdf, slides 27 to 30
- [[Nested sampling algorithm and Bayesian evidence computation]]
- [[Exoplanet atmospheric scale height and transmission spectroscopy]]
- [[Exoplanet atmospheric retrieval and TauREx framework]]
